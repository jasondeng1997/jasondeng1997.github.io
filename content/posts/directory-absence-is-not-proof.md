---
title: 「目录不在了」推不出「行可以删」：一个发布窗口里被打回两次的推断
slug: directory-absence-is-not-proof
date: 2026-11-12
tags: 数据库, 并发, 工程实践, 复盘
summary: 代码发布缓存用一个 64 槽的 publication journal 记住每条提交的清理句柄。reviewer 用真实 SeekDB 复现出两个 P1：reader 钉住的行被 recover 删掉、窗口把正在发布的提交当成 stale 回收。回头看，两轮打回指向同一个病——拿"目录缺失"当"行已回收"的证据。修完之后实测：同一组回归，旧代码 6 挂 9 过，新代码 15 过。
---

## 一、背景：一份靠"记得住"活下来的日志

这个 PR（oceanbase/powercontext#2096）给代码索引做发布缓存：每次索引产出一个不可变的 `generation-*` 目录，图数据行以 identifier 落在 SeekDB 里。发布完成后把 staging 目录 `os.replace` 成终名，再更新 `current.json` 指针。并发下目录可能被读者用文件锁钉住不能删，于是引出一个经典难题：**行的删除句柄存在哪？**

答案是 `publication.json`——一个 journal，每个 attempt 一条记录，正常装在 `PUBLICATION_WINDOW = 64` 个槽里。目录没了但行还在（比如缓存被外部清掉），journal 是唯一还记得 identifier 的地方；窗口满了要腾槽，也是从它身上腾。

问题在于： journal 是状态机，而它描述的发布过程横跨两个不可原子化的写（`os.replace` 和 journal 自身）。reviewer hidb4ai 不看逻辑描述，直接用真实嵌入式 SeekDB 1.4.0 复现：把系统按崩溃时序摆好，读者查询返回 `status="ok"`、指纹相同、`items=[]`——数据没了，接口还说一切正常。

## 二、第一个 P1：reader 钉住的行，被恢复流程亲手删了

`recover()` 的判定原来是一句话：记录里的目录不存在，且 identifier 不在 `current.json` 能 reach 到的集合里 → 回收。看起来两道保险。但 reach 集合的来源只有一个——指针。

```
崩溃点：rename 已完成，journal 还指着已消失的 staging 名
    ↓
recover()："目录缺失" → 走 identifier 回收
    ↓
identifier 恰是 current.json 正在引用的那代 → 活数据的行被删
```

更隐蔽的是另一条时序：读者 lease 可以把一个旧 generation 钉在指针之外活很久。三代发布之后它离开 `current/previous`，指针集合自然不再包含它——但它的目录和 reader.lock 都还在，读者还握着它。这时任何一次触发恢复的 `index()` 都会把它当孤儿回收。hidb4ai 的第二个复现正是这个：钉住前 64 代，第 65 次 `index()` 依然返回 `ready`，而 identifier 在 `pc_code_generations` 里已经没有行了。

修法把"谁拥有行"的答案从指针搬到目录本身：`_retained_identifiers()` 现在遍历每个仍存在的 `generation-*` 目录，读它自己的 manifest 取 identifier。合法性靠一条不变量撑着——只有 `collect()` 能删目录，而它在读者锁之下。**所以"目录此刻存在"就是"行此刻有人要"的证明。**

## 三、第二个 P1：窗口把正在写的记录当成了 stale

这一轮更有意思，是 AlexStocks 在第一轮修复之后补的刀，他的确定性探针输出（无需数据库）把荒谬感拍在脸上：

```
crash: reclaimed=1 rows=[('aaaa…', 'bbbb…')] still_current='generation-cccc…' exists=True
crash: reclaimed id == live generation id -> True   # 回收的正是活着的那代
```

机制：`publish()` 先写记录（指向终名 `generation-…`），再 `os.replace`。两步之间，这条 in-flight 记录是整个 journal 里**唯一**目录缺失的条目。而窗口谓词仍然是"目录缺失 → stale"——第一轮修复只是给 `recover()` 换了证据来源，`_write_publications()` 里那条推断原封未动。窗口恰好空一格、其余 64 条目录都健在时，唯一的 stale 候选就是它自己，回收它等于删掉这次发布刚刚提交的行。

这次修法不是再换证据来源，而是承认窗口语义只能单向出错：`_write_publications(..., protected=frozenset({attempt}))`。记录先写终名，错误只可能落在"指向一个从未创建的目录"这个无害方向——此时它回收的行恰好是本次 attempt 自己提交的，删了也不产生外部破坏……不，这句不对，是删了也**等价于没发布过**，而不是删掉别人的活数据。把状态机设计成"只允许朝无害方向不一致"，比枚举所有坏时序便宜得多。

## 四、证据：同一组回归在两个 head 上的表现

修复附带 6 条新回归，命名直接复述因果而非复述接口：`test_the_window_never_recalls_the_publication_it_is_writing_for`、`test_recovery_cannot_reclaim_rows_a_reader_pinned_generation_still_owns` 等。我在本机对两个 head 各跑一遍（同一个测试文件，只换 `src/`）：

| head | 结果 | 用时 |
|---|---|---|
| 旧代码（parent `b5027a03`）+ 新测试 | **6 failed / 9 passed** | 16.1s |
| 新代码（`59bdca68`）+ 新测试 | **15 passed** | 18.5s |

AlexStocks 还有一条更狠的批评值得记下来：旧用例的测试替身没有断言"记录键 == 提交行的 generation_id"，而 SQLite store 把 `generation_id` 直接丢弃——若 create 忽略了这个参数，所有删除都会命中 0 行且不报错，**六条测试全绿、泄漏原样存在**。测试替身必须钉住"写入用的键"这个不变量，否则回归保护是纸糊的。同批还有 seekdb 侧的两处加固：identifier 先过 32 位 hex 校验，node/edge 的 DELETE 经 `pc_code_generations` 按 binding 限定，损坏或伪造的记录删不到别人的行。

## 五、同一推断的三个下游：顺手修掉的小伤

主刀口缝上之后，review 又顺藤摸出三处同源的次生伤，每一处都值得单独立案：

**一处是空名。** 旧的 `_recorded_directory()` 把缺失字段 coerce 成 `""`，而 `self.directory / ""` 恰好等于缓存根——它永远存在。于是一条损坏的记录在所有存在性检查里都"健在"，永远回收不掉，窗口腾不出槽。返回 `None` 而不是空串，让"没写名字"和"目录消失"走进同一条回收路径。

**一处是排序。** `started_at` 从 JSON 读回来，可能是任何东西；排序键直接 `.get("started_at", 0)` 会在 `TypeError` 里炸掉一次正在腾空间的发布。归一化成"读不懂的时间戳排最老"，宁可让回收顺序保守，也不让崩溃蔓延。

**一处最有教学价值：一个不可达的 `except`。** `remove_generation()` 想放行 MySQL 1146（表不存在，首建中断后可重试），但 `connection()` 在自己的 `except pymysql.MySQLError` 里已经把异常转成了 `CodeError`——所以外面那个 `except pymysql.MySQLError` 永远不会命中，1146 实际以 `code_storage_unavailable` 的面目冒出来，两次重试都死在恢复里。hidb4ai 对转换顺序的诊断一针见血。`try` 挪进 `with self.connection(...)` 内部，在上下文管理器转换任何东西之前消费掉 1146。**包装异常的边界就是 catch 的边界**——在错误的层写对异常类型，写出来也是死代码。

## 六、复盘：缺失是观察，不是意图

两个 P1、两轮打回，归因到一句话：**"目录不在了"是观察结果，"行已经回收"是意图判断，从前者推后者需要额外的并发论证，缺了就是 bug。** journal 里目录缺失至少有四种成因——本次发布还没 rename、崩溃后指针已更新、外部清理、真回收完成——只看这一个字段，四种成因共享同一个假证据。

> 经验法则一：拿状态 X 做判定前，列出所有能把系统带进 X 的交错路径。只要有一条路径的语义和你要做的动作冲突，这个判定就不成立。

> 经验法则二：修并发 bug 时，"换证据来源"不等于"换推理"。第一轮我改了 `recover()` 的集合来源，自以为关掉了这条推断，第二轮 review 证明它还活在窗口谓词里。审自己的修复时，把那条推断在代码里 grep 一遍，而不是凭记忆认为"已经修过了"。

还有一个诚实的尾巴：PR 在 2026-10-30 合并进 1.5.0，但 hidb4ai 的一个 P2 仍开着——保留超多带 lease 的代会让 journal 超过 64 KiB 的读取上限（他的复现在第 447 次发布时写出 65,628 字节，随后 `index()` 和 `clear()` 都报 `index_integrity_failed`）。合并不等于收敛，这个尾巴我认领。

PR：https://github.com/oceanbase/powercontext/pull/2096
