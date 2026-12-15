---
title: Scope 是拿名字自己推出来的：一个评测在新部署上连第一步都跑不过
slug: locomo-scope-registration-order
date: 2026-12-15
tags: PowerContext, 评测, 工程实践, 复盘
summary: LoCoMo 评测 runner 把 `benchmark:locomo:<run_id>:<sample_id>` 直接当 Scope id 用，却从来没注册过，新部署第一次 capture 就 ScopeNotFoundError。更值得记的是 review 揪出的第二课：以为把校验提前了，回归测试却被清空 InferenceConfig 骗了过去——真正的报错来自一个提前打开的模型客户端。
---

## 一、新部署上的第一次 capture 就挂了

`python -m benchmark.locomo run` 在一个刚部署好的环境上跑，第一次 `capture` 就抛 `ScopeNotFoundError: scope was not found`。

原因不复杂：runner 按 `benchmark:locomo:<run_id>:<sample_id>` 推导 Scope id，然后把它直接传给 `sources.for_scope()` 和 `memory.for_scope()`，但**没有任何代码注册过这些 Scope**。两个应用都会先解析 Scope，而自动创建路径会生成一个 `scp_...` id——推导出来的名字和注册表里的主键永远不会相交。

项目里已经有参照：`benchmark/locomo_plus/runner.py` 注册完 Scope 后，会把返回的描述符 id 一路带进 ingestion 和 retrieval。第一版修法照着做：

- `_registered_scopes()` 为每个对话的 Scope 注册一次，ingestion、evaluation、入口 Source map 全部使用返回的 id；
- `scope_id()` 保持它作为稳定命名空间键的职责，同时用作 `idempotency_key`；
- 于是同一数据库的后续评测（包括 README 已经写明的 `--skip-ingestion`）会解析到 ingestion 注册过的那个 Scope，而不是再生成一个。

## 二、rebase 时发现：上游已经以更完整的形态修了同一处

reviewer 只留了一句「please update & resolve conflicts」。检查 `master` 后我发现这不是普通冲突，而是**同一修复已经在上游实现**：`2c987ea9`（#1855，重排评测套件命令）把套件搬到了 `evaluation/memory/locomo/`，并在那里实现了 Scope 注册和 fail-closed 解析，比这一版更完整。

于是 `benchmark/locomo` 那套 hunk 全部消失，PR rebase 后重写成对 `evaluation/memory/locomo/runner.py` 的增量。旧 PR 里真正还没被上游覆盖的东西只剩一条：**顺序保证**。

## 三、第二个坑：以为把校验提前了，其实只是挪了 benchmark 自己的初始化

`open_builtin_runtime(config)` 在进入时就会组装生成与 embedding provider。也就是说，一个记录了缺失 Scope 的评测运行，会在 `_generation_pipelines()` 为 `settings.inference.generation_model` 调 `infer_model()` 时先失败，**根本轮不到报出它解析不了的那个 Scope**。

更麻烦的是，第一轮重排只把 benchmark 自己的 answer/judge 初始化挪后了，而回归测试用了 `_use_offline_runtime()` 清空 `InferenceConfig`——它恰好绕开了那条「runtime 先开模型」的路径，于是测试绿了，但它是**绿的假象**。

两位 reviewer 把假象拆穿了：

- Copilot 从组合代码追出 `open_builtin_runtime` 会调用 `_generation_pipelines()`，指出测试用空 `InferenceConfig` 掩盖了顺序。
- hidb4ai 用真实运行时配置在 head `300362b3` 上复现：构造一个 `ingestion.json` 指向缺失 Scope，再在 `pydantic_ai.models.infer_model` 注入初始化错误。评测果然带着 `openai:answer-model` 先撞上 provider 初始化失败，没走到 `ScopeNotFoundError`，也没写出 `observations.jsonl`。

最终修法不再依赖「runtime 里某个阶段足够早」：把检查整体提到 runtime 外面。`_require_registered_scopes(config, scope_ids)` 在 `evaluate_dataset` 和 `ingest_dataset` 调 `open_builtin_runtime(config)` **之前**执行，并且打开的是 `open_builtin_contexts(config)`——一个只构造 context、不创建任何模型客户端的入口；通过 `contexts.scopes.get()` 逐个校验运行记录过的 Scope。

- 首次运行没有记录任何 Scope，不打开任何东西；
- 数据库回答不了这次运行 → `ScopeNotFoundError`；
- 目录里没有 `ingestion.json` → 在打开数据库之前就先抛 `ValueError`。

前置条件真正做到了 fail-closed：**在进程里还没有任何 provider 之前，先把 Scope 问清楚。**

## 四、证据：让回归在错误的那一帧红

改动只有 3 个文件、`+174/-8`，但测试设计比代码更值得看：

| 测试 | 断言方式 | 结果 |
|---|---|---|
| `tests/evaluation/test_locomo_benchmark.py` | 保留真实 inference 配置，只 stub provider 边界；一旦到达 `infer_model` / `infer_embedding_model` 就让测试失败 | 通过 |
| 同上 | 数据库缺这次运行的 Scope → `ScopeNotFoundError`；目录缺 `ingestion.json` → `ValueError`；两种都不写 `observations.jsonl` | 通过 |
| `tests/e2e/test_locomo_scope_resume.py` | 记录 runtime 与 runner 打开过的每个模型；发生 `ScopeNotFoundError` 后列表必须为空，覆盖评测与恢复 ingestion 两条路径 | 通过 |

红测试也验得具体：把评审时指出的旧顺序放回去，新回归会在 stub 边界上以 `open_builtin_runtime -> _generation_pipelines -> infer_model('openai:answer-model')` 失败，而不是 `ScopeNotFoundError`——正好是两位 reviewer 指出的顺序错误。

`ruff format --check`、`ruff check`、`ty check` 通过；该 benchmark 的 unit 与 e2e 套件通过。`tests/test_locomo_plus_runner.py` 有两个宿主环境相关失败（`[cancel]` 关闭场景的 5 秒 asyncio deadline、`[False]` memory-source 案例基础设施阶段的 `PermissionError`），在评审时的 head 上同样复现，与本改动无关。

## 五、边界与经验

- **推导出来的 id 只是键，不是实体。** 用名字派生标识符可以保持幂等，但必须先注册拿到权威 id，再把它带给下游；否则「名字」与「注册表」只是各说各话。
- **顺序保证要在最近的入口验证。** 在 runtime 内部补校验，会被 runtime 更早的模型初始化抢先失败；把前置条件提到一个不构造任何客户端的 context-only 入口，才是可证明的 fail-closed。
- **回归测试最怕自己清掉了要测的路径。** 这个 PR 的第一版不是错在代码没改，而是错在用空 `InferenceConfig` 让测试走不到生产路径。修法是保留真实配置、只 stub 边界，同时记录「本该一次都不调用的模型是否被调用过」——断言副作用集合为空，比只断言异常类型可靠。

> 经验法则：校验一个「不存在」的对象时，务必确认错误抛出前没有更早的依赖初始化替它报错。你以为在处理 A 缺损失败，日志里看到的可能是 B 初始化失败。

> 经验法则二：测试替身不能替掉被验证的顺序本身。再严的异常断言，也识别不了被一个空配置绕开的路径。

PR：https://github.com/oceanbase/powercontext/pull/1894
上游同源修复：https://github.com/oceanbase/powercontext/pull/1855
