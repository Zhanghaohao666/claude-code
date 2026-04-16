# Claude Code 源码还原

> 从 `@anthropic-ai/claude-code` npm 包的 source map 中还原的完整 TypeScript 源码，**可本地运行**，并补充了对 Claude Code 提示词工程、工具调用机制、Agent Loop 与隐藏功能的源码分析

<p align="center">
  <img src="preview.png?raw=true" alt="Claude Code CLI" width="700">
</p>

> [!WARNING]
> 本仓库为**非官方**版本，基于公开 npm 发布包 source map 还原，**仅供研究学习**。源码版权归 [Anthropic](https://www.anthropic.com) 所有。

---

## 快速开始

```bash
bun install       # 安装依赖（需要 Bun ≥ 1.3.5、Node.js ≥ 24）
bun run dev       # 启动 CLI
bun run version   # 验证版本
```

---

## 这份仓库适合研究什么

这份代码最有价值的地方，不只是“把 Claude Code 跑起来”，而是可以直接研究一个成熟代码 Agent 是怎么组织起来的：

- **系统提示词（System Prompt）怎么分层拼装**
- **工具（Tools）怎么定义 schema，怎么引导模型正确调用**
- **模型回合循环（Agent Loop）怎么执行 `tool_use -> tool_result -> continue`**
- **为什么同一个本地模型，接进 agent 壳子后会突然显得更聪明**
- **Anthropic 内部版和外部发布版之间到底被哪些 feature gate 裁剪了**

如果你最近也在用 Ollama、本地开源模型、OpenCode、OpenClaw 这类工具做网站或写代码，这份源码尤其值得看。

---

## 先说结论：Claude Code 不是靠一条“神秘 Prompt”变强的

很多人第一次看 Claude Code，最容易误会成：

> “它是不是藏了一条特别厉害的提示词，所以模型 suddenly 变聪明了？”

我的结论是：**不是单条 prompt 的问题，而是一个完整 agent runtime 在托着模型工作。**

Claude Code 的“聪明”，主要来自这 4 层一起配合：

1. **分层系统提示词**
   不是一句“你是编程助手”，而是把身份、任务边界、工具选择原则、风险控制、输出格式、环境信息、压缩提醒等全部拼成一个动态 prompt。
2. **严格的工具 schema**
   每个工具不是只给名字，而是把参数、类型、用途边界、补充说明一起提供给模型，模型更像是在“填表”，而不是自由发挥。
3. **持续运行的 agent loop**
   不是用户问一句、模型答一句，而是模型先决定要不要调用工具，runtime 真正执行，再把结果回喂给模型继续推理，直到任务结束。
4. **上下文治理与纠错**
   包括 tool result 总结、消息修复、并发调度、历史压缩、权限系统、sandbox 适配、MCP 接入，这些都在替模型兜底。

换句话说，**Claude Code 更像“模型 + 提示词 + 工具协议 + 执行引擎 + 记忆/压缩/权限系统”的组合体**，而不是一个单独的大 prompt。

---

## Claude Code 的提示词工程是怎么写的

从源码看，Claude Code 的提示词工程并不是写死的一整块长字符串，而是通过 [`src/constants/prompts.ts`](src/constants/prompts.ts) 里的 `getSystemPrompt()` **动态组装**出来的。

它至少包含这些层次：

- **身份与职责**：把模型定位成代码 agent，而不是泛聊天机器人
- **工具选择策略**：优先 `Read / Edit / Write / Glob / Grep`，而不是默认乱用 `Bash`
- **并行调用原则**：多个互不依赖的工具调用要并行，提高效率
- **表达风格约束**：什么时候简短汇报、什么时候直接动手、不要在工具调用前写奇怪的格式化文本
- **环境动态信息**：操作系统、shell、cwd、是否在 Git 仓库、可用 MCP / connectors / session 信息
- **上下文压缩提醒**：工具结果未来可能被 compact 掉，所以模型要主动总结关键信息

这意味着 Claude Code 的 system prompt 本质上是：

> **基础人格 + 任务边界 + 工具规约 + 环境注入 + 长会话治理**

而不是普通应用里常见的：

> “你是一个专业编程助手，请帮助用户完成任务。”

这也是很多本地模型裸跑时容易乱掉的原因之一：**提示词没有把“怎么工作”讲清楚，只把“你是谁”讲了一遍。**

---

## 它是怎么让模型合理使用工具的

这部分是 Claude Code 最值得抄作业的地方。

### 1. 工具不是“描述性文案”，而是结构化协议

Claude Code 会在 [`src/utils/api.ts`](src/utils/api.ts) 里把工具转换成 API 可消费的 schema。模型看到的不是一句模糊的“你可以使用 Bash”，而是：

- 工具名
- 参数名
- 参数类型
- 必填/可选关系
- 参数语义说明
- 使用边界

因此模型调用工具时，行为更像是“根据 schema 填参数”，而不是“自己凭感觉输出一段 JSON”。

### 2. 每个工具还有自己的专属提示词

除了总 system prompt 之外，工具本身也有额外的 prompt 约束。

例如 [`src/tools/BashTool/prompt.ts`](src/tools/BashTool/prompt.ts) 里的 Bash 工具提示词会强调：

- **能用专用工具就不要用 Bash**
- **独立命令要并行调用**
- **有顺序依赖才用串行**
- **不要把 shell 当成万能文件编辑器**
- **sandbox 与权限限制是工具行为的一部分**

这会显著减少弱模型“凡事都想一把梭进 shell”的冲动。

### 3. 真正执行工具的是 runtime，不是模型自己

Claude Code 的调用链大致是（核心逻辑在 [`src/query.ts`](src/query.ts) 和 [`src/QueryEngine.ts`](src/QueryEngine.ts)）：

1. 发送 system prompt + 对话消息 + 工具 schema 给模型
2. 模型返回文本或者 `tool_use`
3. runtime 执行真实工具
4. 把 `tool_result` 回填给模型
5. 模型根据结果继续下一步
6. 直到任务完成

这也是 Claude Code 和“单轮问答型聊天机器人”最大的区别。

### 4. runtime 会替模型修格式、补状态、做调度

源码里可以看到大量针对工具调用稳定性的兜底逻辑，例如 [`src/services/tools/toolOrchestration.ts`](src/services/tools/toolOrchestration.ts) 中的调度逻辑，以及 `query.ts` 内部的大量消息修复与回放处理：

- 修复 `tool_use / tool_result` 配对
- 防止 orphan tool result 泄漏到下一轮
- 对只读工具做并发调度
- 对有副作用的工具改为串行
- 对消息内容做 normalize / compact / retry

很多时候模型不是不会思考，而是**容易死在格式不合法、状态丢失、工具结果关联失败**这种工程问题上。Claude Code runtime 替它扛掉了这部分复杂度。

---

## 为什么本地 Ollama 模型接进 OpenCode / OpenClaw 后会突然“变聪明”

如果你最近正好在本地用 Ollama 模型做网站，这个现象非常典型：

- 裸聊时：格式乱、不会分步骤、工具调用不稳定
- 接进 agent 框架后：突然会规划、会读文件、会改代码、会逐步执行任务

根本原因不是模型突然升级了，而是它被一个更强的外部框架托住了。

这些框架通常至少做了下面几件事：

- 给模型一个更清晰、更强约束的 system prompt
- 用 schema 把工具调用格式钉死
- 只暴露少量高价值工具，避免动作空间过大
- 把“先看代码、再改、再验证”的流程写进 runtime
- 工具结果回来后继续循环，而不是一轮就结束
- 出现格式错误时自动修复、重试或降级
- 管理上下文、记忆、压缩与权限

所以你看到的“变聪明”，很多时候并不是参数量提升，而是：

> **模型能力被更好的 scaffolding、prompting 和 runtime 组织起来了。**

这也是为什么同一个开源模型，在“纯聊天界面”和“成熟代码 agent 壳子”里表现可能像两个不同物种。

---

## 这份源码里最关键的调用链

如果你的重点是“Claude Code 到底怎么把模型变成代码 agent”，建议优先按下面顺序读：

1. **`src/entrypoints/cli.tsx`**
   最外层入口。处理 `--version`、daemon、bridge、remote-control、worker 等快路径。
2. **`src/main.tsx`**
   启动总控。负责程序初始化、命令注册、日志、迁移、环境设置。
3. **`src/setup.ts`**
   进入会话前的基础设施预热，包括 cwd、session、hooks、worktree、tmux 等。
4. **`src/commands.ts`**
   把内建命令、skills、plugins、workflow 命令统一组装进命令系统。
5. **`src/constants/prompts.ts`**
   Claude Code 提示词工程的核心文件，system prompt 在这里动态生成。
6. **`src/query.ts` + `src/QueryEngine.ts`**
   Agent 主循环。这里能看到工具调用、结果回填、重试、压缩、回合状态管理。
7. **`src/utils/api.ts`**
   工具 schema 转 API 协议的关键层。
8. **`src/services/tools/toolOrchestration.ts`**
   并发/串行工具调度逻辑。
9. **`src/utils/permissions/` + `src/utils/sandbox/`**
   为什么它既能做事，又不会无脑乱执行危险操作。
10. **`src/services/mcp/`**
    Claude Code 和外部资源、外部工具生态集成的核心接口。

---

## 这份还原仓库和 npm 发布包的关系

这份仓库更像一个**适合阅读和二次研究的“还原仓库”**，而不是 npm 包里直接解出来的最终发布形态。

两者的差异大致是：

- **npm 发布包**更像运行产物切片，通常只保留运行所需目录
- **这份仓库**额外补齐了更适合阅读的工程文件，例如 `README.md`、`package.json`、`tsconfig.json`、`AGENTS.md`
- 核心 agent 逻辑（例如命令系统、QueryEngine、提示词与工具编排）与发布包主线基本一致

因此，**如果你的目标是研究 Claude Code 的设计思路，这份仓库通常比直接解 npm 包更适合阅读。**

---

## 从源码中发现的 7 大隐藏功能

通过阅读还原后的 1,987 个 TypeScript 源文件，我们发现了大量未公开的隐藏功能。这些功能通过**编译开关**（`feature()`）和**用户类型**（`USER_TYPE`）进行门控，外部发布版中大部分被裁剪。

---

### 1. [BUDDY — AI 电子宠物](docs/01-buddy.md)

> 源码位置：`src/buddy/` · [查看完整分析 →](docs/01-buddy.md)

终端里的拓麻歌子！一个完整的虚拟宠物系统。

- **18 种物种**：鸭子、鹅、猫、龙、章鱼、猫头鹰、企鹅、乌龟、蜗牛、幽灵、六角恐龙、水豚、仙人掌、机器人、兔子、蘑菇、果冻、胖猫
- **5 级稀有度**：普通(60%) → 非凡(25%) → 稀有(10%) → 史诗(4%) → 传说(1%)
- **1% 闪光概率**：独立于稀有度，任何宠物都有 1% 概率成为闪光个体
- **确定性生成**：使用账号 UUID + 固定盐值 `'friend-2026-401'` 经 FNV-1a 哈希 → Mulberry32 PRNG，每人只会得到一只固定的宠物，改配置也没用
- **外观系统**：6 种眼睛样式 + 8 种帽子（皇冠、巫师帽、光环等），common 稀有度没有帽子
- **交互**：`/buddy pet` 抚摸（爱心动画）、`/buddy hatch` 孵化、`/buddy card` 查看卡片
- **动画**：500ms 帧率的 ASCII 精灵动画，气泡对话，窄终端自动退化为表情文字脸（如 `=·ω·=`）
- **编译开关**：`feature('BUDDY')`

---

### 2. [KAIROS — 永不关机的 Claude](docs/02-kairos.md)

> 源码位置：`src/assistant/`、`src/proactive/`、`src/services/autoDream/` · [查看完整分析 →](docs/02-kairos.md)

关掉终端 Claude 还在运行的持久助手模式。

- **跨会话持久运行**：通过 `.claude/settings.json` 的 `assistant: true` 激活，会话状态持久化到磁盘
- **每日日志**：自动在 `<autoMemPath>/logs/YYYY/MM/YYYY-MM-DD.md` 记录工作日志
- **自动做梦（Dream）**：距上次整合超 24 小时且有 5+ 新会话时，后台自动启动记忆整合子代理，分四阶段运行：Orient → Gather → Consolidate → Prune
- **锁机制**：`.consolidate-lock` 文件 + PID 存活检查，防止多进程同时做梦
- **主动模式（Proactive）**：没人说话时自己找活干，没活就调用 `SleepTool` 等着。接收周期性 `<tick>` 提示来检查是否有事可做
- **后台任务**：命令超 15 秒自动丢后台，支持持久 cron 任务（`permanent: true` 不受 7 天过期限制）
- **编译开关**：`feature('KAIROS')`、`feature('KAIROS_BRIEF')`、`feature('KAIROS_CHANNELS')`
- **远程开关**：GrowthBook `tengu_kairos`、`tengu_onyx_plover`（Dream 阈值配置）

---

### 3. [ULTRAPLAN — 云端深度规划](docs/03-ultraplan.md)

> 源码位置：`src/commands/ultraplan.tsx`、`src/utils/ultraplan/` · [查看完整分析 →](docs/03-ultraplan.md)

把难题甩给云端 Opus 独立研究最长 30 分钟。

- **流程**：`/ultraplan <prompt>` → 创建远程 CCR 会话 → Opus 模型独立研究 → 后台轮询等待（30 分钟超时）→ 浏览器查看/修改方案 → 批准执行或传送回本地
- **关键词触发**：消息中包含 "ultraplan" 自动触发，智能排除引号/路径/标识符中的误触发
- **传送（Teleport）**：`src/utils/teleport.tsx` 实现本地 ↔ 远程会话传输，支持 Git Bundle 打包代码上下文
- **完全内部限定**：`isEnabled: () => "external" === 'ant'`，外部版永远不可用
- **编译开关**：`feature('ULTRAPLAN')`
- **远程开关**：`tengu_ultraplan_model`（控制使用的模型）

---

### 4. [Coordinator — 多 Agent 编排模式](docs/04-coordinator.md)

> 源码位置：`src/coordinator/` · [查看完整分析 →](docs/04-coordinator.md)

主 Claude 变成纯指挥官，Worker 并行执行任务。

- **角色分离**：Coordinator 只有三个工具——派活（Agent）、通信（SendMessage）、停工（Shutdown）
- **Worker 机制**：Worker 在独立子进程中运行，各自拥有完整工具集
- **核心铁律**：系统提示中明确规定"禁止甩锅式委派"——不能把不清楚的需求直接丢给 Worker
- **任务追踪**：基于文件的共享任务列表（`~/.claude/tasks/`），Coordinator 和 Worker 共同读写
- **编译开关**：`feature('COORDINATOR_MODE')`
- **环境变量**：`CLAUDE_CODE_COORDINATOR_MODE`

---

### 5. [26+ 隐藏命令 & 秘密开关](docs/05-hidden-commands.md)

> 源码位置：`src/commands.ts`、`src/commands/` · [查看完整分析 →](docs/05-hidden-commands.md)

#### Feature-gated 命令（编译开关控制）

| 命令 | 功能 | 开关 |
|------|------|------|
| `/buddy` | 宠物系统 | `BUDDY` |
| `/proactive` | 主动自主模式 | `PROACTIVE` / `KAIROS` |
| `/assistant` | 助手模式 | `KAIROS` |
| `/brief` | 简报模式 | `KAIROS` / `KAIROS_BRIEF` |
| `/bridge` | 远程控制桥接 | `BRIDGE_MODE` |
| `/voice` | 语音模式 | `VOICE_MODE` |
| `/ultraplan` | 云端深度规划 | `ULTRAPLAN` |
| `/fork` | 子代理分叉 | `FORK_SUBAGENT` |
| `/peers` | 对等通信 | `UDS_INBOX` |
| `/workflows` | 工作流脚本 | `WORKFLOW_SCRIPTS` |
| `/torch` | Torch 功能 | `TORCH` |
| `/force-snip` | 强制历史截断 | `HISTORY_SNIP` |

#### 仅内部用户（`USER_TYPE === 'ant'`）命令

| 命令 | 功能 |
|------|------|
| `/teleport` | 传送会话到远程/本地 |
| `/bughunter` | 内部 Bug 猎人 |
| `/mock-limits` | 模拟速率限制 |
| `/ctx_viz` | 上下文可视化 |
| `/break-cache` | 强制缓存清除 |
| `/ant-trace` | 内部追踪工具 |
| `/good-claude` | 内部反馈 |
| `/agents-platform` | 智能体平台 |
| `/autofix-pr` | 自动修复 PR |
| `/debug-tool-call` | 调试工具调用 |
| `/reset-limits` | 重置速率限制 |

#### 隐藏 CLI 参数

```
--teleport [session]    恢复传送会话
--remote [description]  创建远程会话
--proactive             主动模式
--assistant             助手模式
--brief                 简报模式
--remote-control        远程控制
--hard-fail             硬失败模式
--agent-teams           多代理团队
```

---

### 6. [Bridge — 远程遥控终端](docs/06-bridge.md)

> 源码位置：`src/bridge/`（33 个文件） · [查看完整分析 →](docs/06-bridge.md)

从 claude.ai 或手机直接操控本地 CLI。

- **WebSocket 实时连接**：本地 CLI 通过 WebSocket 与 claude.ai 建立双向通道
- **完整远程控制**：远程端可以发送消息、批准权限、查看输出
- **进程间通信**：跨 Claude 会话的消息传递机制
- **状态同步**：`bridgeStatusUtil.ts` 实时同步运行状态
- **权限回调**：`bridgePermissionCallbacks.ts` 远程权限审批
- **编译开关**：`feature('BRIDGE_MODE')`、`feature('DAEMON')`

---

### 7. [50 个编译开关 + 远程门控](docs/07-feature-gates.md)

外部发布版是**阉割版**。Anthropic 通过三层门控控制功能。[查看完整分析 →](docs/07-feature-gates.md)

#### 第一层：编译时开关（`feature()`，约 50 个）

构建时决定代码包含/排除，以下是完整列表：

<details>
<summary>点击展开全部 50 个编译开关</summary>

| 开关 | 说明 |
|------|------|
| `BUDDY` | 宠物伴侣系统 |
| `KAIROS` | 持久助手模式 |
| `KAIROS_BRIEF` | 简报模式 |
| `KAIROS_CHANNELS` | 通道通知 |
| `KAIROS_GITHUB_WEBHOOKS` | GitHub Webhook |
| `ULTRAPLAN` | 云端深度规划 |
| `COORDINATOR_MODE` | 多 Agent 编排 |
| `BRIDGE_MODE` | 远程控制桥接 |
| `VOICE_MODE` | 语音交互 |
| `PROACTIVE` | 主动自主模式 |
| `FORK_SUBAGENT` | 子代理分叉 |
| `DAEMON` | 守护进程模式 |
| `UDS_INBOX` | Unix Socket 收件箱 |
| `WORKFLOW_SCRIPTS` | 工作流脚本 |
| `TORCH` | Torch 功能 |
| `MONITOR_TOOL` | 监控工具 |
| `HISTORY_SNIP` | 历史截断 |
| `ANTI_DISTILLATION_CC` | 反蒸馏保护 |
| `BASH_CLASSIFIER` | Bash 命令分类器 |
| `BG_SESSIONS` | 后台会话 |
| `CACHED_MICROCOMPACT` | 缓存微压缩 |
| `CCR_REMOTE_SETUP` | Web 远程设置 |
| `CHICAGO_MCP` | MCP 扩展（Computer Use） |
| `COMMIT_ATTRIBUTION` | 提交归属标注 |
| `CONNECTOR_TEXT` | 连接器文本 |
| `CONTEXT_COLLAPSE` | 上下文折叠 |
| `COWORKER_TYPE_TELEMETRY` | 协作者遥测 |
| `DOWNLOAD_USER_SETTINGS` | 下载用户设置 |
| `EXPERIMENTAL_SKILL_SEARCH` | 实验性技能搜索 |
| `EXTRACT_MEMORIES` | 自动提取记忆 |
| `FILE_PERSISTENCE` | 文件持久化 |
| `HARD_FAIL` | 硬失败模式 |
| `LODESTONE` | Lodestone 功能 |
| `MCP_SKILLS` | MCP 技能系统 |
| `MEMORY_SHAPE_TELEMETRY` | 记忆形状遥测 |
| `MESSAGE_ACTIONS` | 消息操作 |
| `NATIVE_CLIENT_ATTESTATION` | 客户端证明 |
| `PROMPT_CACHE_BREAK_DETECTION` | 缓存中断检测 |
| `QUICK_SEARCH` | 快速搜索 |
| `REACTIVE_COMPACT` | 响应式压缩 |
| `SLOW_OPERATION_LOGGING` | 慢操作日志 |
| `STREAMLINED_OUTPUT` | 精简输出 |
| `TEAMMEM` | 团队记忆同步 |
| `TEMPLATES` | 模板/分类器 |
| `TERMINAL_PANEL` | 终端面板 |
| `TOKEN_BUDGET` | Token 预算 |
| `TRANSCRIPT_CLASSIFIER` | 转录分类器 |
| `UNATTENDED_RETRY` | 无人值守重试 |
| `UPLOAD_USER_SETTINGS` | 上传用户设置 |
| `BREAK_CACHE_COMMAND` | 缓存清除注入 |

</details>

#### 第二层：用户类型（`USER_TYPE`）

- **`ant`**（Anthropic 内部）— 解锁全部功能、20 分钟 GrowthBook 刷新、调试工具、200+ 处专属检查
- **`external`**（外部用户）— 裁剪版，6 小时 GrowthBook 刷新

#### 第三层：GrowthBook 远程 A/B 测试

| 开关 | 控制内容 |
|------|---------|
| `tengu_kairos` | KAIROS 助手模式开关 |
| `tengu_onyx_plover` | 自动做梦阈值（间隔/会话数） |
| `tengu_cobalt_frost` | 语音识别（Nova 3）开关 |
| `tengu_ultraplan_model` | Ultraplan 使用的模型 |
| `tengu_ant_model_override` | 内部用户模型覆盖 |
| `tengu_session_memory` | 会话记忆功能 |
| `tengu_max_version_config` | 自动更新 Kill Switch |
| `tengu_frond_boric` | 数据接收器 Kill Switch |
| `tengu_herring_clock` | 团队记忆路径 |
| `tengu_sm_config` | 会话记忆配置 |

---

## 隐藏环境变量速查

<details>
<summary>点击展开完整环境变量列表</summary>

| 环境变量 | 说明 |
|----------|------|
| `ANTHROPIC_MODEL` | 模型覆盖 |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | 最大输出 token |
| `CLAUDE_CODE_DISABLE_THINKING` | 禁用思考 |
| `CLAUDE_CODE_PROACTIVE` | 主动模式 |
| `CLAUDE_CODE_COORDINATOR_MODE` | 协调器模式 |
| `CLAUDE_CODE_BRIEF` | 简报模式 |
| `CLAUDE_CODE_USE_BEDROCK` | 使用 AWS Bedrock |
| `CLAUDE_CODE_USE_VERTEX` | 使用 Google Vertex |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | 禁用自动记忆 |
| `CLAUDE_CODE_EXTRA_BODY` | API 附加 JSON |
| `CLAUDE_CODE_SYNTAX_HIGHLIGHT` | 语法高亮主题 |
| `CLAUDE_CODE_IDLE_THRESHOLD_MINUTES` | 空闲阈值（默认 75 分钟） |
| `CLAUDE_INTERNAL_FC_OVERRIDES` | GrowthBook 覆盖（仅 ant） |

</details>

---

## 项目结构

```
src/                    # 核心源码（1,987 个 TS/TSX）
├── tools/              # 53 个工具（Bash/FileEdit/Agent/MCP...）
├── commands/           # 87 个斜杠命令
├── services/           # API / MCP / analytics / autoDream
├── components/         # 148 个终端 UI 组件（React + Ink）
├── hooks/              # 87 个自定义 Hooks
├── buddy/              # 宠物伴侣系统
├── assistant/          # KAIROS 助手模式
├── coordinator/        # 多 Agent 协调器
├── bridge/             # 远程控制桥接（31 文件）
├── proactive/          # 主动模式
├── vim/                # Vim 模式引擎
├── voice/              # 语音交互
└── ...
shims/                  # 原生模块兼容替代
vendor/                 # 原生绑定源码
```

---

## 数据来源

- npm 包：[@anthropic-ai/claude-code](https://www.npmjs.com/package/@anthropic-ai/claude-code)
- 还原方式：提取 `cli.js.map` 中的 `sourcesContent`

## 声明

- 源码版权归 [Anthropic](https://www.anthropic.com) 所有
- 仅用于技术研究与学习，请勿用于商业用途
