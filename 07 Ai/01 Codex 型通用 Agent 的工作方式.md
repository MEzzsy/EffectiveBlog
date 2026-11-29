# 从一次修复请求看 Agent Loop

在设置页关闭通知，点击保存，页面提示成功，刷新后开关却又打开了。如果把这个故障交给 Codex，它怎样判断该改前端还是后端？决定下一步的是工具带回的证据。抓到的请求里如果缺了开关值，就要检查前端如何构造请求。如果请求已经带上 `false`，就要继续查服务端写入和随后的读取。

本文以截至 **2026 年 11 月 28 日**的最新公开稳定版 **Codex CLI 0.172.0** 为基准。OpenAI 于 11 月 24 日发布此版本。这个版本号标识开源客户端及其运行时，模型可以单独选择。下文中的斜杠命令以交互式 CLI 为例。[官方发布记录](https://github.com/openai/codex/releases/tag/rust-v0.172.0) · [Codex CLI 指南](https://learn.chatgpt.com/docs/codex/cli)

## 模型与运行时怎样分工

**模型决定下一步，运行时负责让这一步发生。** OpenAI 把组织上下文、调用模型、调度工具和处理结果的这层软件称为 *harness*。例如，模型可以生成一条运行测试的工具请求。运行时根据当前权限启动命令，取得退出码和输出，再把结果交给模型。模型据此定位失败断言，决定再读哪个函数。这个“请求工具、取得结果、再次推理”的过程就是 **Agent Loop**。[OpenAI 对 Agent Loop 的拆解](https://openai.com/index/unrolling-the-codex-agent-loop/)

```mermaid
flowchart TD
    A["用户给出目标和约束"] --> B["运行时组织本次输入"]
    B --> C["模型决定下一步"]
    C -->|需要证据或修改| D["请求工具调用"]
    D --> E["运行时检查权限，执行或返回拒绝"]
    E --> F["调用及其结果进入上下文"]
    F --> C
    C -->|可以作答或需要澄清| G["向用户回复"]
```

在 0.172.0 的源码里，可以从 `run_turn` 读起。一次模型推理可以返回一项或多项输出。工具的执行结果可触发下一次推理，所以一次用户请求就能串起“搜索 → 阅读 → 修改 → 测试”。用 ReAct 的“行动、观察、再决策”可以理解这条回路。想知道 Codex 实际何时继续或结束一轮，应看运行时怎样处理工具结果、新输入和中断。[0.172.0 的回合实现](https://github.com/openai/codex/blob/rust-v0.172.0/codex-rs/core/src/session/turn.rs)

## 一次故障怎样沿着证据收敛

下面用一条**假设的排查记录**说明循环如何改变判断。每一行都可以问同一个问题：“这项观察把故障范围缩小到了哪里？”

| 工具带回的观察 | 此时可以判断什么 | 下一步 |
| --- | --- | --- |
| 点击保存后，发出的 `PATCH /settings` 包含 `{"notificationsEnabled": false}`，响应为 200 | 这次请求确实携带了关闭操作。200 只表明接口报告成功 | 单独发起新的 `GET /settings`，检查服务端返回值 |
| 新的 GET 仍返回 `true`。绕过页面、直接调用接口也能复现 | 服务端读写链路本身就能复现故障 | 写一个从 `true` 更新为 `false`、再读取的接口测试 |
| 测试失败。更新代码用 `if (input.notificationsEnabled)` 决定是否写入 | 该判断把合法的 `false` 和未传字段送进了同一分支 | 依据接口约定区分“字段缺省”和“显式传入布尔值” |
| 修改后，更新为 `false` 的测试通过 | 已经验证关闭操作能持久化 | 再测缺省字段保留原值，然后重复“保存 → 刷新”的用户路径 |

如果第二步的 GET 已经返回 `false`，调查方向就应该转向页面初始化，例如加载设置时是否用 `value || true` 覆盖了合法的 `false`。同一句报错可以导向不同补丁，选择依据就在两次请求之间。

# 会话记录、上下文与工作区

## Thread、Turn 和 Item

读懂 Codex 的运行记录，需要区分三个层次。App Server 用它们向客户端报告进度、展示命令和文件变更，并支持中途补充要求。[App Server 的会话设计](https://openai.com/index/unlocking-the-codex-harness/) · [App Server 协议](https://learn.chatgpt.com/docs/app-server)

| 术语 | 表示什么 | 在设置页案例中 |
| --- | --- | --- |
| Thread（会话） | 可以继续或恢复的一段工作历史，容纳多个回合 | 先排查故障，之后回到同一会话审查补丁 |
| Turn（回合） | 围绕一次输入开展的一轮工作，可以包含多次推理和工具调用 | 从收到“修复保存问题”到交付本轮结果 |
| Item（记录项） | 回合里有类型的输入或输出，例如用户消息、命令执行、文件变更、Agent 消息 | 一次接口测试的命令、退出码和输出属于同一个命令执行项 |

回合进行中发现新线索，可以直接补充“只有从开启切到关闭才会复现”。App Server 的 `turn/steer` 可把补充送进当前回合。`turn/interrupt` 可以中断执行。看到界面显示回合结束时，还要看它是正常结束、失败还是被中断，以及验收所需的检查实际执行了哪些。[回合控制与状态](https://learn.chatgpt.com/docs/app-server#steer-an-active-turn)

想在终端看到这些记录，可以在本仓库根目录运行下面的只读示例。CLI 的 `--json` 会逐行输出 JSON 事件。沿着 `thread.started`、`turn.started` 和 `item.*` 找到实际读取文件的命令，再把最终回答与文件内容对照。[非交互模式与事件格式](https://learn.chatgpt.com/docs/non-interactive-mode#make-output-machine-readable)

```bash
codex exec --sandbox read-only --json '请用 shell 读取根目录的 AGENTS.md，找出 Markdown 一级标题的约定并引用原文。'
```

## 模型在做决定时能看到什么

一次推理的输入包括当前指令、用户消息、相关历史和可用工具的说明。仓库路径能告诉 Codex 去哪里找，文件的具体内容则要由客户端提供，或由工具读出。CLI 里给出复现路径和报错原文，通常比让它从项目根目录猜入口更有效。[模型输入的组成](https://openai.com/index/unrolling-the-codex-agent-loop/) · [Codex 提示指南](https://learn.chatgpt.com/docs/prompting#use-editor-context)

有两类上下文特别容易混淆。

- **项目约定**在启动时按路径发现。Codex 先读用户级指令，再沿项目根目录到当前工作目录逐层查找。项目内每层依次查 `AGENTS.override.md`、`AGENTS.md` 和已配置的备用文件名，最多选一个。越靠近工作目录的约定越具体。本仓库把“文件名承担文档标题”写在根目录，因此从根目录启动就可以获得这条约定。[AGENTS.md 加载规则](https://learn.chatgpt.com/docs/agent-configuration/agents-md) · [本系列的上下文工程详解](<./02 上下文工程和 AGENTS.md>)
- **历史工具结果**会随工作积累。接近上下文预算时，运行时可以压缩此前的输入，用更短的一组记录继续推理。要核对精确字段、行号或失败断言，可以再次读取当前文件或重跑测试。压缩作用于后续推理所用的输入，磁盘上的代码仍由文件操作改变。[上下文压缩机制](https://openai.com/index/unrolling-the-codex-agent-loop/#performance-considerations) · [0.172.0 的压缩实现](https://github.com/openai/codex/blob/rust-v0.172.0/codex-rs/core/src/compact.rs)

## 恢复会话会恢复什么

交互式 CLI 用 `codex resume` 继续已有会话，脚本可用 `codex exec resume "$SESSION_ID" '重新运行设置接口的回归测试'` 续接指定会话，其中 `SESSION_ID` 取前一次运行的 `thread_id`。**0.172.0 修复了非交互恢复时的权限继承**。未显式覆盖设置时，后者沿用原会话的工作目录、工作区根目录和沙箱权限。上游回归测试专门覆盖了只读会话恢复后的第一次 shell 写入仍会被拒绝。[恢复命令说明](https://learn.chatgpt.com/docs/non-interactive-mode#resume-a-non-interactive-session) · [修复与回归测试](https://github.com/openai/codex/pull/62194)

会话历史记录的是上次观测。假如同事在两次运行之间改了设置接口，恢复后应重新查看工作区差异、读取当前实现，再决定旧测试结果是否仍适用。如果把排查转交给 Codex Cloud，还要核对检出的代码版本和依赖。每个云端任务有自己的工作区，你电脑上尚未同步的修改可能正是复现故障的条件。[云端执行环境](https://learn.chatgpt.com/docs/environments/cloud-environments)

# 工具能做什么，由谁批准

“能找到一个工具”“允许执行这次操作”“操作执行成功”是三个需要分别确认的事实。以运行设置接口的集成测试为例，Codex 可能有 shell 工具，也能读写项目，但测试需要下载依赖，命令网络又受限。此时有用的输出是具体失败原因，而通过与否要等测试真正运行后判断。[本地权限与审批](https://learn.chatgpt.com/docs/agent-approvals-security)

| 控制 | 决定什么 | 例子 |
| --- | --- | --- |
| 沙箱与权限配置 | 本地命令能读写哪些路径、能否访问网络 | `read-only` 下仍可运行读取命令。常见的 `workspace-write` 配置允许编辑工作区，命令网络另行控制 |
| 审批策略（approval policy） | 哪些动作需要申请批准、是否允许提出申请 | `on-request` 允许为需要的操作申请批准。`never` 关闭审批请求，超出既有权限的操作仍会失败 |
| 审批方（approvals reviewer） | 符合审批条件的请求交给谁判断 | 可交给用户，或在配置允许时交给自动审核。0.172.0 支持为已连接应用中的单个工具单独指定审批方 |

交互式 CLI 可用 `/permissions` 查看或调整当前权限。本地沙箱由操作系统机制执行，例如 macOS 的 Seatbelt。内置网页搜索、远程 MCP 服务和本地 shell 各有自己的访问路径，成功搜索网页也不能据此推断测试进程能下载依赖。[沙箱实现](https://openai.com/index/inside-the-codex-sandbox/) · [命令网络的适用范围](https://learn.chatgpt.com/docs/agent-approvals-security#traffic-outside-the-command-network-proxy) · [按应用工具指定审批方](https://github.com/openai/codex/pull/62360)

# 复杂任务怎样组织

## 先定方案与持续执行

验收条件已经清楚时，默认模式就可以在一个回合里调查、修改和验证。涉及接口语义的变更，则值得先把约定定下来。在交互式 CLI 输入 `/plan`，可以让 Codex 先调查并提出实施方案。对设置页故障，计划应回答“客户端省略通知字段时，服务端应保留原值吗？”这个答案会同时改变补丁和回归测试。约定清楚后就可以进入实施。[CLI 的 Plan 模式](https://learn.chatgpt.com/docs/developer-commands?surface=cli#switch-to-plan-mode-with-plan)

工作需要跨多个回合时，`/goal` 可以给当前会话设置持续目标。例如“把三个客户端迁移到新的设置接口，每个都通过关闭通知后重新读取的回归测试”。目标文字给后续回合提供完成条件，用户可以查看、暂停或恢复目标。一个能在当前回合完成的小修复，直接给出验收条件即可。[长期任务与 Goal 模式](https://learn.chatgpt.com/docs/long-running-work)

## Skills、MCP 与子 Agent

| 能力 | 在执行循环中的作用 | 何时用得上 |
| --- | --- | --- |
| Skill | 封装可重复执行的流程。初始目录提供名称、描述和路径，选用时再加载完整的 `SKILL.md` | 团队经常排查“保存后刷新丢失”，可把核对请求、重新读取、验证缺省语义写成一个 Skill。[Skills 指南](https://learn.chatgpt.com/docs/build-skills) |
| MCP（Model Context Protocol） | 让 Codex 发现并调用外部系统提供的工具，工具结果可以带回当前回合 | 若错误仅在 CI 出现，可通过已授权的连接读取失败日志。0.172.0 中，已有工具列表缓存的可选 stdio MCP 服务默认等到首次调用才启动进程。[MCP 指南](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) · [延迟启动实现](https://github.com/openai/codex/pull/62366) |
| 子 Agent | 在各自的会话中运行推理和工具调用，主 Agent 收集结果并决定怎样整合 | 可以明确要求两个子 Agent 分别追踪前端请求和服务端更新逻辑，各自带回文件位置和测试证据，再由主 Agent 验证交界处。并行调查会增加 token 消耗，共用工作目录时还要协调写入。[子 Agent 指南](https://learn.chatgpt.com/docs/agent-configuration/subagents) |

# 怎样交付一项可验收的任务

把目标、线索、约束和完成条件写在同一条请求里。下面这段可以替换成自己项目里的实际目录和接口。

```text
修复设置页关闭通知后，刷新又变成开启的问题。

复现时先确认通知已开启，然后关闭并保存。页面提示成功，但刷新后开关又打开。
前端入口在 apps/web/settings，后端处理 PATCH /settings。请检查保存请求和下一次读取。

沿用现有接口和权限校验。调用方省略通知字段时，应保留该用户原有的值。
验收时请验证显式传 false 能持久化、缺省字段保留原值，并重走一次页面保存和刷新。
请给出根因、改动位置、实际执行的检查，以及仍未验证的路径。
```

审阅结果时，对照三份证据就能判断这个修复到了哪一步。

1. **复现证据**。修改前，哪个请求或测试能稳定观察到期望值与实际值不同？
2. **改动证据**。从 diff 能否看出补丁区分了显式 `false` 和缺省字段？其他调用方还能否按原约定更新设置？
3. **验收证据**。修改后，哪些断言通过了？有没有从页面重新保存并刷新？如果环境只支持接口测试，结论就应明确到“接口重新读取已验证，页面刷新待验证”。

这个案例中，最有价值的观察是保存后**重新读取**的结果。它既能在调查时决定去查哪一层，也能在交付时独立证明用户的设置得到了保留。
