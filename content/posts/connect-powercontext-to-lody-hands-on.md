---
title: 把 PowerContext 接进 Lody：MCP 路线的一次完整实操，和六个真机坑
slug: connect-powercontext-to-lody-hands-on
date: 2026-12-15
tags: PowerContext, Lody, MCP, 工程实践, 踩坑
summary: 官方文章里 Lody 从 v0.121.0 起把 PowerContext 当记忆提供方接入，靠的是 PowerContext 1.6.2+ 的 doctor/setup 三条 CLI 命令。这篇记录另一条同样落地的路线——把本地 PowerContext Server 的 MCP 端点挂进 Lody workspace，从零装到一次真实的工具调用，附耗时、实测输出和六个只会在真机上出现的坑。
---

官方那篇《Switch agents in Lody without restating your project conventions》讲的是 Lody 的 Memory provider 路线：Lody 调 `powercontext doctor`、`setup <host>`、`setup <host> --remove` 三条命令，把 Claude Code、Codex、Pi 等 agent 的插件装进各自全局配置，让不同 agent 共享同一个 PowerContext Server 里的项目约定。读完会想自己跑一遍，但真到机器上，第一关往往不是“记忆有没有共享”，而是“服务到底起没起来、MCP 到底连没连上”。

这篇记录另一条同样能工作的接入方式：**不经过 Memory 设置页，而是把本地 PowerContext Server 的 MCP 端点挂进 Lody workspace**。全程在一台 Apple Silicon Mac、单连接下载只有几十 KB/s 的网络下完成，所有耗时和输出都是这次实操里量到的。

## 一、先对齐版本：两条路线的入口不是一回事

| 组件 | 本次版本 | 说明 |
|---|---|---|
| Lody CLI | 0.121.0 | daemon 常驻，机器通过 `lody login` 设备授权绑定到 workspace |
| PowerContext | 1.3.0 | `uv tool` 安装，本地 HTTP Server = `http://127.0.0.1:8000` |
| MCP 端点 | `http://127.0.0.1:8000/mcp/` | 注意末尾斜杠；`/mcp` 会先 307 |
| Agent | 内置 Claude Code（`claude-code-2.1.341`） | 由 Lody 托管运行时提供 |

这里要先把边界说清楚：**官方文章的 Memory provider 路线要求 PowerContext 1.6.2+**，因为 Lody 是通过 `doctor --json` 和 `setup` 判断连接状态、注册插件的；本次装的 1.3.0 没有这些子命令。所以这篇走的是 **MCP 路线**——PowerContext Server 自带 MCP 端点，把每个 agent 会话需要的记忆工具直接暴露给 agent。两条路的差别在最后一节说。

## 二、三步接入

### 1. PowerContext Server 起来，并确认 MCP 在听

```bash
uv tool install --force "powercontext[cli,server]==1.3.0"
mkdir -p ~/powercontext-config && cd ~/powercontext-config
powercontext config init --template --language zh --output .env
powercontext config validate --env-file .env
powercontext server run --env-file .env
```

验证时有两个小坑：

- `powercontext ready` 在 Server 刚启动的几秒内可能还没就绪，循环重试到不是 `not_ready` 即可；
- 对 `http://127.0.0.1:8000/mcp/` 发 `GET` 会返回 `406`，这不是挂——MCP 要求 `POST` 初始化握手；能返回 406 说明 HTTP 层已经通了。真正要确认的是 `POST` `initialize` 能拿到 200 和 `Mcp-Session-Id`。

### 2. 装 Lody、登录并确认 daemon 在线

官方安装脚本可以只装不启动：`curl -fsSL https://api.lody.ai/install.sh | sh -s -- --no-start --channel stable`。之后：

```bash
lody login          # 打开 https://lody.ai/device?user_code=XXXXXXXX
lody daemon status  # 确认 running / online / Backend connected
```

设备码大约 10 分钟过期，过期就重新跑 `lody login` 拿新码。登录后 `lody workspace list` 能看到目标 workspace 和 owner 身份。

### 3. 把 PowerContext 作为一个默认 MCP 加上

```bash
lody mcp add powercontext \
  --url "http://127.0.0.1:8000/mcp/" \
  --default \
  --description "PowerContext: local project context and long-term memory"

lody mcp list --json
```

`--json` 输出里应看到 `"transport": "http"`、`"configured": true`、`"enabledByDefault": true`。注意 URL 一定要带尾斜杠——这和官方文档保持一致，`/mcp` 会多一跳重定向，某些客户端对重定向并不友好。

## 三、验证：让 agent 真的调一次工具

只看到 `mcp list` 里有条目不算数，要建一个最小会话让模型实际调用。这里用 CLI 跑：

```bash
lody session create --workspace deng-jason --agent "Claude Code" --mode auto \
  --title "MCP 联调验证" \
  --prompt "只调用一次 powercontext MCP 里的工具，不要读写任何本地文件，把工具名和结果摘要告诉我。" \
  --wait --timeout 120 --json
```

本次真实返回（3.8 秒完成）：

- 工具调用：`mcp__powercontext__list_scopes`
- 返回：`{"items":[{"scope_id":"scp_…","title":"Default","summary":"Default context","parent_scope_id":null}],"next_cursor":null}`
- Agent 最终复述了 Scope 的 id、标题、摘要和版本，并确认没有碰本地文件。

这一步同时验证了三件事：Lody 能把 MCP 配置下发给会话、PowerContext MCP 握手正常、工具返回的 JSON 能被模型正确消费。如果这一步能过，说明链路是通的。

## 四、六个只在真机上出现的坑

| # | 现象 | 根因 | 处理 |
|---|---|---|---|
| 1 | 官方安装脚本下载超时 | 单连接约 20KB/s，`daemon.gz` 77.5MB + `node.gz` 46MB，共约 123.5MB | 改 12 并发分片下载并用官方元数据核对 SHA-256，再执行 `daemon __sea-install-node` 和 `daemon install` |
| 2 | daemon 显示 running，但 `Workspaces: 0`，日志里 `convex.lody.ai/.../sync` 无限重连、`BROKER_OUTCOME_UNKNOWN` | daemon 从受限 shell 启动时继承了临时 HTTP 代理（`127.0.0.1:<随机端口>`）和沙箱变量 | 用干净环境重启：只保留 `HOME/USER/SHELL/TMPDIR/LANG/PATH`，不继承代理变量；之后机器注册成功、workspace Backend connected |
| 3 | `lody agent-config ...` 一直没结果，以为卡死 | Lody 自动为 agent 配置下载托管运行时 `claude-code-2.1.341`（>96MB，约 100KB/s），刷新能力花了约 **19 分 33 秒** | 耐心等它在后台下完；看 `~/.lody/agent-binaries/.downloads/*.part` 是否在增长判断是否还活着 |
| 4 | 第一次会话报 MCP `HTTP 503: MCP connection unavailable. Check this service in Lody Settings.` | PowerContext Server 进程已经退出，8000 没有监听；之前用的是前台/会话内进程 | 先确认 `curl -m 5 -o /dev/null -w "%{http_code}" http://127.0.0.1:8000/mcp/` 不是 `000`；重启 Server 后再开会话 |
| 5 | 会话状态停在 `requestPermission`，`--wait` 超时 | Claude Code 在 `default` 模式下调用 MCP 工具前要人工批准，CLI 侧没有审批界面 | 自动化验证用 `--mode auto`；网页端在权限弹窗点允许 |
| 6 | 注册了自启服务，但重启后 8000 还是不通 | `powercontext service install` 生成了 LaunchAgent，但当前沙箱 shell 里 `launchctl bootstrap gui/501` 报 `5: Input/output error`（连空白测试 plist 都失败），服务处于 `not_loaded` | 在自己 Terminal 里执行 `powercontext service start` 并看 `powercontext service status` 的 `manager: running`、`server liveness: ready`；或用任意进程管理器保证 `powercontext server run` 常驻 |

坑 2 和坑 6 是这次花时间最多的两类：**一类是进程继承了不该继承的环境，另一类是进程根本没被系统托管起来**。它们都不报“配置错误”，只表现为后台服务看起来活着、实际对外不可用。

## 五、边界、耗时与一点提醒

- **总耗时的大头是下载，不是配置。** daemon/node 约 123.5MB、托管运行时 >96MB，在慢网下分别约 10 分钟级和约 19 分 33 秒级；账号登录、MCP 添加、会话验证都是秒级。
- **本文验证到「MCP 工具可调用」为止。** 没有声称已经实现“跨 agent 自动记忆共享”：参考文章里的 capture、recall、周期抽取记忆，依赖 Memory provider 和 `powercontext setup` 给每个 agent 装插件/hook；那需要上游 PowerContext ≥1.6.2、并在 Lody Settings 里连接，和这里的 MCP 路线是两条不同的入口。
- **MCP 路线适合的场景**：已经有一个 PowerContext Server 和 MCP 客户端能力的 agent，想先把“能在会话里调用记忆工具”跑通；它不修改 agent 的全局配置，不会替你装插件，也不用每连一个 host 确认一次全局变更。
- **Memory provider 路线的取舍**（参考文章已详述）：连接是全局的，连上后每条 prompt 会被捕获进本机 owner 的 PowerContext；Lody 的隔离会话 worktree 没有 Scope 绑定，会落到默认 Scope；disconnect 需要 `setup --remove`。如果只需要验证或临时调试，先走 MCP 更轻。

> 实践顺序建议：先确认 8000 的 MCP 端点活着 → 再确认 daemon `online / Backend connected` → 再确认 `lody mcp list` 里 `enabledByDefault: true` → 最后建 `--mode auto` 的最小会话调一次工具。任何一步没确认，后面的报错都可能是假象。

参考文章：https://powercontext.oceanbase.io/en/blog/lody-powercontext-shared-memory/
PowerContext 安装文档：https://powercontext.oceanbase.io/en/docs/get-started/install-and-run/
Lody 集成 PR（蔡蔡实现）：https://github.com/LodyAI/Lody/pull/3699
