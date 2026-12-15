---
title: 同一段正文送了三遍：压缩原子记忆抽取输入里的重复副本
slug: atomic-memory-repeated-body-compaction
date: 2026-12-15
tags: PowerContext, Token 优化, LLM, 工程实践
summary: 原子记忆抽取的输入里，同一份 Source 正文会被 content、payload、额外 projections 各带一份，观测类 Source 最多出现 4 次，吃掉 24,000 token 上限的 40–60%。#2163 做的是只删「规范化后完全等于正文」的副本——review 用真实 SQLite 证明，按字段名删会顺手删掉独立事实。
---

## 一、同一段正文，在输入里出现了二到四次

`project_atomic_memory_evidence()` 为每个 Source 生成一份 `AtomicMemoryEvidence`，里面有两条各自独立的正文载体：

```python
content = _JSON.validate_python(content)
source_metadata = _JSON.validate_python(value.model_dump(mode="json", by_alias=True))
```

`source_metadata` 是整份 Source 的 dump，正文自然又在里面出现一次：

| 表示形态 | 正文重复位置 | 副本数 |
|---|---|---:|
| `native`（HTTP `capture_source` 产出的 `ContentSource`） | `content` + `source_metadata.content` | 2 |
| `observation`（Python SDK transport 产出的 `SourceObservation`） | `content` + `source_metadata.payload.content` + `source_metadata.projections[].value.content` | 3（带 `wire_content` 时 4） |

按 issue #2137 的测算，这相当于把 `atomic_memory_input_tokens_limit`（24,000）的 **40–60%** 花在模型已经收到过的字节上。#2139 先压掉了 wire 载体；#2163 接着处理其余 projections。最终改动很小：2 个文件、`+322/-16`，其中新增测试文件 11 条用例。

## 二、规则：只删规范化后完全相等的副本

#2163 的核心判据不是「字段名像正文」，而是「值经规范化后等于本次实际抽取的正文」：

- 额外 projection 里的 `content`，只有其规范文本等于实际抽取正文时才移除；其它字段保留，不同内容的 `content` 保留；
- 已消费的 text-evidence projection 只有在它的值就等于所选 evidence 对象时才移除；
- 无法规范化的值（抛 `TypeError` / `ValueError`）一律保留，宁可多占 token，也不冒险删证据；
- 能识别 native adapter 返回纯字符串的读取路径；adapter 给出的正文不同时，两份都留。

最终实现把比较收进一个函数：

```python
def _duplicates_body(value: JsonValue, body: JsonValue) -> bool:
    if not isinstance(body, str) or value is None:
        return False
    try:
        return _canonical_source_text(value) == body
    except (TypeError, ValueError):
        return False
```

public API、数据库 schema、迁移和已持久化的 Source 格式**都不变**；唯一变化是抽取输入里的重复正文副本变少。

## 三、review 抓出的两个洞：按名字删，删掉了独立事实

这个 PR 描述写得很清楚，但第一版实现仍被两位 reviewer 用可复现的探针打回两次：

1. **结构化 `wire_content` 一次都没被删。** 第一版判据是 `dumped.get("wire_content") == body`，可是真实写入路径里 `wire_content` 是原始结构化 JSON，`content` 才是规范文本——dict 和 str 比较恒为 `False`。探针 `wire_content = {"text": <body>, "kind": "note"}` 显示正文仍出现 **2** 次，整份输入 738 bytes。改成把 `wire_content` 经 `_canonical_source_text` 归一化后再和正文比较，结构化承载也覆盖到了。
2. **独立事实被连带删掉。** 第一版按字段名删除每个 projection 的 `content` 和 `payload.content`，不管它们是不是和正文相等。hidb4ai 构造了一个合法注册的 Source：text projection 是 `Use canary deployment.`，原始 payload 的 content 是 `The deployment region must be eu-west-1.`，另一个 projection 的 content 是 `The deployment budget is 37 units.`。提交到 SQLite 并 flush 后，**两条独立事实都从抽取输入里消失了，游标却推进到了 1**。修法回到「相等才删」：三份文本各自保留一份，对应测试 `test_a_projection_content_that_differs_from_the_body_is_not_a_copy`。

这两条指向同一个病：**压缩的条件必须是「内容相等」，不能是「字段该叫这个名字」。** 名字是结构信息，相等才是内容事实。

## 四、证据

新增测试文件共 11 条用例，覆盖的场景本身就说明了需要守住的边界：

| 用例方向 | 验证内容 |
|---|---|
| 正文只出现一次 | native Source；带 wire 字节的重复；结构化 wire 正文编码；无 text projection 的 observation |
| 不重复的不删 | wire 字节承载了别的内容；adapter 读到的正文与存储正文不同；projection 的 content 与正文不同 |
| 其它元数据保留 | native Source 的其它 provenance 字段；observation 的 metadata 与 payload 其余字段；额外 projection 保留键但去掉重复正文 |

验证结果：聚焦测试 **157 passed, 3 skipped**；SQLite 提交与 flush 探针确认独立的事实与不同的 adapter 正文存活、结构化 wire 正文只出现一次。`ruff` lint/format 与类型检查同步通过。

## 五、边界与经验

- **只压精确重复，不压语义重复。** 同一个意思换种说法写两遍，本 PR 不会动它；那是摘要或去重模型该做的事，不是序列化层该猜的事。
- **数据保存归数据层。** 改动集中在构造抽取输入的那一个函数里，没有改持久化格式，因此不存在迁移与回滚问题。
- **同一插入点的方案是竞品，不是增量。** #2139 与本 PR 修改的是同一个函数、同一段 `source_metadata=...` 表达式，只是边界集合不同；谁后合入谁要解冲突。合并顺序本身没有技术高低，边界定义清楚才是重点。

> 经验法则：优化 prompt 体积前，先列出「同一事实有几条序列化路径」。重复往往不在模型侧，而在你自己把整份对象 dump 进字符串字段的那一行。

> 经验法则二：任何「删副本」的规则都要有反向用例——一份看起来该删、实际承载独立内容的数据。没有这条测试，去重就是一个延迟发作的数据丢失 bug。

PR：https://github.com/oceanbase/powercontext/pull/2163
关联 issue：https://github.com/oceanbase/powercontext/issues/2137
前一步压缩：https://github.com/oceanbase/powercontext/pull/2139
