---
title: 空结果不说为什么：给上下文准备加一个「按需开启」的降级理由
slug: prepared-context-degradation-reason
date: 2026-12-15
tags: PowerContext, API 设计, 可观测性, 工程实践
summary: prepare_context 的语义召回通道超时或不可用时，会退回纯词法检索，但响应里的 status: "empty" 分不清「没有命中」和「语义通道根本没跑」。给响应加一个 reason 看起来只是加个字段，review 却指出：多一个 key 会让九个 Host 的严格校验器拒收整份上下文。
---

## 一、`status: "empty"` 背后的两种命运

`prepare_context` 会对查询向量做预算限制（`recall_embedding_timeout_seconds`）。预算耗尽时，准备流程不会失败，而是继续走纯词法检索。问题出在回执上：`status: "empty"` 看起来一模一样——**要么是什么都没命中，要么是语义召回那条路根本没走**。

#2042 先加了运行时设置和服务端 WARNING 日志；#2144 收尾 issue #2039 剩下的那件事：让准备结果自己说出为什么降级。

调用方在请求里显式带 `"explain": true`，响应才会多出 `reason`：

| `reason` | 何时出现 |
|---|---|
| `inference_timeout` | `recall_embedding_timeout_seconds` 预算耗尽 |
| `inference_unavailable` | 向量 provider 调用失败 |
| 字段缺失 | 没有丢失任何通道，包括从未请求向量的纯关键词部署 |

这里的词表对着 RFC 1435 的 `SearchGroup.fallback_reason`：它一共四个值——`none`、`inference_unavailable`、`inference_timeout`、`reused_fts_fallback`。本层只承载两个推理失败值：`none` 用「字段缺失」表达；`reused_fts_fallback` 不属于这一层，由失败那一轮的 `inference_*` 决定。同一原因只能有一种拼写，所以响应里的 `reason` 和 `memory.search.embedding_fallback` 事件的 `error_code` 改成由同一个函数产出，删掉了两张互相翻译的字典。

## 二、第一个坑：第五个字段会让所有 Host 拒收

最自然的写法是把 `reason` 无条件加进 `PreparedContext`，哪怕是 `reason: null`。但这会直接打死默认路径。

PowerContext 的每个 Host 都会校验准备好的上下文封套，而且大多数要求 key 集合**完全相等**：`zcode`、`opencode`、`dsh`、`pi`、`claude-code`、`codex`、`workbuddy`、`kimi-code`、`openclaw`。多一个字段，哪怕值是 `null`，校验器也会判定整份响应非法，然后把注入的上下文整个丢掉。

PR 第一版就是这么挂的：`controlled-cli` 在 `fresh_session_failed_to_recall` 上失败，原因是 ZCode 校验器拒绝了第五个 key。RFC 1435 其实已经把规则写在了前面——`status`、`content`、`content_bytes` 的封套之外，可解释性必须放在显式开关后面。

**修法是把字段变成 opt-in，并且真正「不发送」而不是发 `null`：**

- `PrepareContextRequest.explain`：布尔值，默认 `false`，非必填；
- `PreparedContext.reason`：可空、不在 spec 的 `required` 列表里，只在确实丢失通道时才发布；
- 两个会返回准备的入口（`/v1/context/prepare` 和 `/v1/handoff/hint`）注册 `response_model_exclude_unset=True`；
- `mapping.py` 逐字段构造响应，而不是 dump 整个模型——因为对「精确 key 集合」校验器来说，`null` 和缺省不等价；
- 不解释的请求拿到的仍是逐字节相同的四字段封套；空准备里 `content: null` 依然保留，丢掉它同样会从另一边击穿校验器。

## 三、第二个坑：客户端替你把 `explain: false` 发了出去

字段在服务端默认关闭还不够。Python 客户端对 `PREPARE_CONTEXT` 这个操作特意序列化默认值——因为旧 Server 需要它已经认识的字段。于是调用方只是写了：

```python
prepare_context(PrepareContextRequest(scope_id=..., query=...))
```

客户端就不声不响地发出了 `"explain": false`。**新客户端连旧 Server 时，这个新键会被旧 Server 判为非法，普通准备直接变成 HTTP 422。**

这个洞是 hidb4ai 实测出来的：用当前 head 的 SDK 打一个目标版本为 `30e3f1b1` 的本地 Server，得到 422 `invalid_request`；把 payload 里的 `explain` 去掉重放，立刻 200。修法只有几行：对 `PREPARE_CONTEXT`，只有当 `payload.get("explain", False)` 为真时才保留这个键，否则在发送前 `pop` 掉。`false` 和「不出现」请求语义相同，那就让它等于不存在。

## 四、第三个坑：同一原因的两套拼写与一段错描述

review 还揪出两处「说得和做的不一致」：

- **词表漂移。** 最初 `reason` 用 `embedding_timeout` / `embedding_unavailable`，而 fallback 事件的 `error_code` 用 `inference_timeout` / `inference_unavailable`，中间靠两张字典翻译。现在两者由同一个函数产生，事件和字段不可能再对同一个原因说两种话。多个通道同时丢失时，超时优先于 provider 不可用——前者能靠调预算解决，后者不能，报错要指向有用的旋钮。
- **文档把 RFC 1435 写成了「四值减 none」。** 实际上漏掉的是 `reused_fts_fallback`。五个位置（OpenAPI 描述、中英文 `prepare-context-text` 文档及生成副本）统一改成「只发布 RFC 1435 四个拼写里的两个推理失败值」，并写明另两个为什么分别以缺省和不属于本层表达。

## 五、证据与边界

PR #2144 共改 26 个文件、`+644/-46`，2026-10-23 合并。测试覆盖：

| 测试 | 结果 |
|---|---|
| 新增 `test_prepared_context_degradation.py`（优先级折叠、默认值、序列化、双向映射、非法原因拒绝） | 14 passed |
| `test_recall_embedding_timeout.py`（超时、provider 失败、预算足够、无模型部署、未 explain 仍写事件） | 6 passed |
| API 契约 / server / client / transport / prepared_context / topic_memory_search 一组 | 304 passed |
| `test_handoff_hints.py` | 1 passed |

特意没做的两件事也写在了 PR 里：`#2042` 留下的 0.25 秒默认预算没动（issue 的表格显示调到 2 秒后同一请求 10/10 变成 `ready`，但那是产品决策）；统计口径里区分「没命中」和「没用语义通道」的那一项也没做，它需要单独的 schema 决策。

还有一个仍未定案的问题：`explain` / `reason` 是该留在顶层，还是并进 RFC 1435 更完整的 Receipt。目前没有官方 Host 发送 `explain`，所以在发布前改设计仍然是**非破坏性的**；一旦发布，再挪就是断代变更。这也是为什么 PR 描述里把两种方案并列写出来，而不是假装已经定了。

> 经验法则：在严格封套校验的生态里，加字段是协议变更，不是加一列。**可选字段要能真正「不出现」，而且请求侧的新默认值也不能默认发送。**

> 经验法则二：跨层复用的枚举值，先数清楚源头有几个值。少一个值比多一个值更隐蔽——因为接口测试永远是绿的，只有文档和运营的系统日志会对不上。

PR：https://github.com/oceanbase/powercontext/pull/2144
关联 issue：https://github.com/oceanbase/powercontext/issues/2039
