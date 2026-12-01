# 实践 05｜Pi Agent 源码泛读与功能定位

> 姓名拼音：**luoweicheng** ｜ GitHub 登录名：**xiangsi-max** ｜ 所属小组组织：**WeLikeVibeCoding**
> 作业文档：https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/05-Pi-Agent-source-reading.md
> 小组代码仓库：https://github.com/WeLikeVibeCoding/pi-hunnu-2026
> 本地源码与实验目录：`D:\pi-hunnu-2026`（分支 `main`，基准提交 `c3cc91632d0a1950fb122605b190233f2aa0006e`）

---

## A. 单轮交互与工具调用

### 1. 运行记录

在工作目录 `D:\pi-hunnu-2026` 创建 `handoff.txt`，写入两行内容（随机标识为 `vibe-408`）：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile vibe-408
```

启动本地构建产物 `node .\packages\coding-agent\dist\cli.js`（默认持久化会话，模型 `qwen3.8-max • medium`），在新会话输入：

> 请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

运行结果：
- Pi 触发 1 次工具调用 `read handoff.txt:1-200`，成功读取本地文件；
- 结合实践课 4 的日志输出可以看到两类 `[P4]` 轨迹（`[P4] 工具结果已加入上下文` 与 `[P4] Agent 即将请求模型`），共经历 **2 轮**模型请求；
- 最终输出回复（`TPS 19.9 tok/s. out 119, in 427, cache r/w 28,672/0, total 29,218, 6.0s`）：
  - `待办：补充 README 的启动说明`
  - `启动命令：npm run demo -- --profile vibe-408`
- 截图存档：[`screenshots/A-read-handoff.png`](screenshots/A-read-handoff.png) ｜ 屏幕实录：[`logs/stage-a-screen.txt`](logs/stage-a-screen.txt)

![阶段 A：单轮交互调用 read 读取 handoff.txt](screenshots/A-read-handoff.png)

---

### 2. 图 1：单轮工具调用的代码级时序图

![图 1：单轮工具调用的代码级时序图](assets/fig1-single-turn-sequence.svg)

```mermaid
sequenceDiagram
    autonumber
    actor User as 用户
    participant UI as 交互与会话层<br/>(interactive-mode.ts / agent-session.ts)
    participant AG as Agent 执行层<br/>(agent.ts / agent-loop.ts)
    participant AI as 模型请求层<br/>(sdk.ts / packages/ai / 远端模型)
    participant RT as read 工具<br/>(core/tools/read.ts)

    User->>UI: 1. 输入提问并回车提交
    Note over UI: interactive-mode.ts:3325 defaultEditor.onSubmit<br/>-> :3517 onInputCallback(text) -> :1294 getUserInput()<br/>-> agent-session.ts:2175 AgentSession.prompt()<br/>-> :2215 _preparePrompt() -> :1956 _startRun()

    UI->>AG: 2. this.agent.prompt(messages) (agent-session.ts:1982)
    Note over AG: agent.ts:382 Agent.prompt()<br/>-> :441 runPromptMessages() -> :446 runAgentLoop()<br/>-> agent-loop.ts:172 runLoop() -> :391 streamAssistantResponse()

    AG->>AI: 3. await streamFunction(model, llmContext) (agent-loop.ts:414)
    Note over AI: sdk.ts:412 streamFn -> modelRuntime.streamSimple()<br/>-> models.ts:958 streamSimple()<br/>-> openai-completions.ts:720 -> :385 chat.completions.create()
    AI-->>AG: 4. 远端模型返回 AssistantMessage<br/>(toolCall: read("handoff.txt"), stopReason: "toolUse")

    AG->>RT: 5. executeToolCalls() -> read.execute() (agent-loop.ts:520)
    Note over RT: read.ts:245 execute() -> :267 resolveReadPathAsync()<br/>-> :270 ops.access() -> :272 detectImageMimeType()<br/>-> :301 ops.createReadStream && isStreamableRange()<br/>-> 命中流式读取: :81 readLocalFileChunks(fsOpen + createReadStream)<br/>+ :142 selectLinesFromStream()<br/>(图片或非整行区间才回退 :308 ops.readFile + selectLinesFromBuffer)
    RT-->>AG: 6. 返回文件内容（待办 + npm run demo -- --profile vibe-408）

    Note over AG: agent-loop.ts:284 currentContext.messages.push(result)<br/>进入第 2 轮 streamAssistantResponse()
    AG->>AI: 7. 携带 toolCall 与 toolResult 再次请求模型
    AI-->>AG: 8. 远端模型返回最终文本（stopReason: "stop"）

    AG-->>UI: 9. 派发 message_update / message_end 事件<br/>(agent-session.ts:1232 appendMessage 写入 .jsonl)
    Note over UI: interactive-mode.ts:3526 session.subscribe()<br/>-> :3649 case "message_update": updateContent(msg, true) + requestRender()<br/>-> :3685 case "message_end": updateContent(msg, false) + footer.invalidate() + requestRender()
    UI-->>User: 10. 终端界面展示完整回复（待办与启动命令）
```

> 可编辑图源：[`assets/fig1-single-turn-sequence.mmd`](assets/fig1-single-turn-sequence.mmd) ｜ SVG 矢量图：[`assets/fig1-single-turn-sequence.svg`](assets/fig1-single-turn-sequence.svg)

---

### 3. 关键调用路径与源码定位说明

1. **输入入口（`interactive-mode.ts` → `agent-session.ts`）**：
   - 在 `packages/coding-agent/src/modes/interactive/interactive-mode.ts` 中，`setupEditorSubmitHandler()` 注册 `this.defaultEditor.onSubmit`（第 3325 行）；非 `/` 命令和 `!` 命令走第 3516–3517 行的 `this.onInputCallback(text)`，唤醒主交互循环第 1294 行 `await this.getUserInput()`（定义于第 4430 行）。
   - 随后进入 `packages/coding-agent/src/core/agent-session.ts` 的 `AgentSession.prompt()`（第 2175 行），依次经过 `_preparePrompt()`（第 2215 行，扩展输入钩子、技能/模板展开与模型鉴权检查）和 `_startRun()`（第 1956 行），在第 1982 行调用 `await this.agent.prompt(messages)`。
2. **启动循环（`agent.ts` → `agent-loop.ts`）**：
   - `packages/agent/src/agent.ts` 的 `Agent.prompt()`（第 382 行）经 `runPromptMessages()`（第 441 行）调用 `runAgentLoop()`（第 446 行），最终在 `packages/agent/src/agent-loop.ts` 的 `runLoop()`（第 172 行）进入核心模型–工具循环，并由 `streamAssistantResponse()`（第 391 行）于第 414 行执行 `await streamFunction(config.model, llmContext, ...)`。
3. **模型请求边界（`sdk.ts` → `packages/ai` → 远端模型）**：
   - `packages/coding-agent/src/core/sdk.ts`（第 412–422 行）为 `Agent` 注入 `streamFn`，内部调用 `modelRuntime.streamSimple(model, context, requestOptions)`；
   - 进入 `packages/ai/src/models.ts` 的 `Models.streamSimple()`（第 958 行）按 Provider 分发至具体适配器（如阿里云百炼兼容模式使用的 `packages/ai/src/api/openai-completions.ts` 第 720 行 `streamSimple`，在第 385 行通过 `client.chat.completions.create(params, requestOptions).withResponse()` 向远端模型发送 HTTPS 请求并流式读取响应）。
4. **`read` 工具与文件系统边界（`packages/coding-agent/src/core/tools/read.ts`）**：
   - `agent-loop.ts` 的 `executeToolCalls()`（第 520 行）调度到 `read.ts` 的 `execute()`（第 245 行），先经 `resolveReadPathAsync()`（第 267 行）解析路径、`ops.access()`（第 270 行）检查权限、`ops.detectImageMimeType()`（第 272 行）检测是否为图片。
   - **流式读取 vs 缓冲区读取（源码核对结论）**：对于本次的文本文件 `handoff.txt`（无图片 MIME 且 `offset`/`limit` 为标准整数或未指定），第 301 行 `ops.createReadStream && isStreamableRange(offset, limit)` 为 `true`，**实际走流式分块读取**：调用 `readLocalFileChunks()`（第 81–92 行，内部通过 `fsOpen(path, "r")` 与 `handle.createReadStream(...)` 分块输出字节流）并由 `selectLinesFromStream()`（第 142 行）按行截断计数，只把将要展示的行留在内存中；仅当文件为图片（第 277 行）或传入小数/负数 `limit` 等非流式区间、或自定义操作未提供 `createReadStream` 时（第 308 行），才回退到 `ops.readFile()`（即 `fsReadFile`）整文件缓冲读取配合 `selectLinesFromBuffer()`（第 130 行）。
   - 工具结果返回后，`agent-loop.ts` 第 284 行执行 `currentContext.messages.push(result)`，开启第 2 轮 `streamAssistantResponse()` 请求模型并生成最终文本。
5. **显示回复与持久化（`interactive-mode.ts` & `agent-session.ts`）**：
   - `interactive-mode.ts` 第 3526 行通过 `this.session.subscribe(...)` 订阅事件：
     - `case "message_update"`（第 3649–3683 行）：在流式生成过程中不断调用 `this.streamingComponent.updateContent(this.streamingMessage, true)` 与 `this.ui.requestRender()` 实时刷新屏幕内容（若含 `toolCall` 会同时创建/更新 `ToolExecutionComponent`）；
     - `case "message_end"`（第 3685–3725 行）：最终消息结束时调用 `this.streamingComponent.updateContent(this.streamingMessage, false)`、清空流式引用、`this.footer.invalidate()` 刷新底部状态栏并调用 `this.ui.requestRender()`，用户在终端看到完整回复。
   - 同时，`agent-session.ts` 第 1232 行通过 `this.sessionManager.appendMessage(event.message)` 把用户消息、助手工具调用、工具结果和最终回复逐条写入 `~/.pi/agent/sessions/` 下的 `.jsonl` 会话文件。
6. **适合修改或扩展的位置定位**：
   - 增加自定义斜杠命令或 UI 交互反馈：修改 `interactive-mode.ts` 的 `setupEditorSubmitHandler()` 与 `subscribeToAgent()`；
   - 拦截/修改发往模型的上下文或工具行为：优先通过 `AgentSession` 的扩展机制（`transformContext`、`before_tool_call`、`after_tool_call`）或在 `sdk.ts` / `agent-session.ts` 接入；
   - 修改模型调用循环次数限制、重试或上下文推送逻辑：位于 `packages/agent/src/agent-loop.ts`；
   - 修改 `read` 工具截断阈值、远端文件系统适配：替换 `ReadToolOptions.operations`（`ReadOperations` 接口，`read.ts:53-66`）。

---

## B. 恢复上次会话与新建会话对比

### 1. 恢复原会话（`-c` / `--continue`）

退出阶段 A 的 Pi 后，在同一目录 `D:\pi-hunnu-2026` 执行：

```powershell
node .\packages\coding-agent\dist\cli.js -c
```

1. 启动后终端直接还原了阶段 A 的完整聊天记录（含 `read handoff.txt:1-200` 及读出的两行内容），截图见 [`screenshots/B1a-continue-loaded.png`](screenshots/B1a-continue-loaded.png)。
2. 输入指令：
   > 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。
3. **实测结果**：
   - **是否调用工具**：**未调用任何工具**（底部仅触发 1 次 `[P4] Agent 即将请求模型`，无 `read` 记录、无 `[P4] 工具结果已加入上下文`）。
   - **模型回复（节选主要正文，完整截图见 `B1b`）**：
     - `命令已有，以下是可直接加入 README 的草稿：`
     - `npm run demo -- --profile vibe-408`
     - 并补充说明了 `-- --profile vibe-408` 中 `--` 的透传作用（`TPS 27.8 tok/s. out 166, in 464, cache r/w 14,336/0, total 14,966, 6.0s`）。
   - 截图：[`screenshots/B1b-continue-reply.png`](screenshots/B1b-continue-reply.png) ｜ 屏幕实录：[`logs/stage-b1-screen.txt`](logs/stage-b1-screen.txt)

![阶段 B-1a：使用 -c 启动后自动恢复 A 阶段聊天历史](screenshots/B1a-continue-loaded.png)

![阶段 B-1b：恢复会话后未调用工具直接写出完整启动命令](screenshots/B1b-continue-reply.png)

---

### 2. 新建会话（`/new`）

在同一个 Pi 界面中输入 `/new`（终端提示 `✓ New session started`），使用同一模型 `qwen3.8-max • medium` 输入**完全相同**的提问：

> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

**实测结果**：
- **是否调用工具**：**未调用任何工具**（仅触发 1 次 `[P4] Agent 即将请求模型`）。
- **模型回复**：
  > 这次会话里没有交接单，也没有任何之前的上下文或启动命令记录——当前对话从你这条消息开始，之前没有可参考的信息。
  > 因此我无法写出完整的启动命令。请提供交接单内容或命令本身（例如启动脚本、端口、环境变量等），我再据此起草 README 的启动说明。
  （`TPS 31.5 tok/s. out 234, in 182, cache r/w 14,336/0, total 14,752, 7.4s`）
- 截图：[`screenshots/B2-new-session-reply.png`](screenshots/B2-new-session-reply.png) ｜ 屏幕实录：[`logs/stage-b2-screen.txt`](logs/stage-b2-screen.txt)

![阶段 B-2：/new 新建空会话后模型明确说明缺少启动命令](screenshots/B2-new-session-reply.png)

---

### 3. 两次对比记录汇总

| 对比维度 | B-1：`-c` 恢复旧会话 | B-2：`/new` 新建会话 |
| --- | --- | --- |
| 是否恢复 A 阶段聊天记录 | 是（启动即显示 A 阶段提问、`read` 与回复） | 否（`✓ New session started`，历史消息为空） |
| 是否调用工具 | 否 | 否 |
| 回复中是否包含 `npm run demo -- --profile vibe-408` | **是**（完整写出，并据此起草 README 启动说明） | **否**（直接说明当前会话没有交接单和启动命令） |
| 说明 | `-c` 从磁盘会话文件恢复了 A 阶段历史消息并随本次提问一并发给模型 | `/new` 重建了空 `SessionManager`，发给模型的上下文不含 A 阶段读到的信息 |

---

### 4. 图 2：恢复旧会话与新建会话的对照图

![图 2：恢复旧会话与新建会话的对照图](assets/fig2-resume-vs-new-flow.svg)

```mermaid
flowchart TD
    START["A 阶段已结束<br/>Pi 已读取 handoff.txt 并回答了启动命令<br/>（会话记录已通过 sessionManager.appendMessage 写入 .jsonl）"]

    L1["退出 Pi 后执行<br/>node .\packages\coding-agent\dist\cli.js -c"]
    L2["打开 A 阶段保存的会话文件<br/>main.ts:479 if (parsed.continue)<br/>-> SessionManager.continueRecent() (session-manager.ts:1811)"]
    L3["从文件中恢复历史消息<br/>sdk.ts:210 sessionManager.buildSessionContext()<br/>-> sdk.ts:409 new Agent({ initialState: { messages: existingSession.messages } })"]
    L4["用户输入：<br/>接着上次的待办，给 README 起草一条启动说明...（禁止调用工具）"]
    L5["发送给模型的消息列表：<br/>[恢复出的 A 阶段历史消息（含启动命令） + 本次提问]<br/>-> agentLoop 请求模型"]
    L6["结果：未调用工具，<br/>直接利用恢复的历史上下文写出完整命令<br/>npm run demo -- --profile vibe-408"]

    R1["在会话中输入 /new<br/>interactive-mode.ts:3429 handleClearCommand() (:7117)"]
    R2["创建聊天历史为空的新会话<br/>agent-session-runtime.ts:226 newSession()<br/>-> SessionManager.create() (:239) -> initialState.messages = []"]
    R3["用户输入完全相同的提问：<br/>接着上次的待办，给 README 起草一条启动说明...（禁止调用工具）"]
    R4["发送给模型的消息列表：<br/>[仅本次提问（历史消息为空，不含 A 阶段启动命令）]<br/>-> agentLoop 请求模型"]
    R5["结果：未调用工具，<br/>因上下文缺少 A 阶段读到的命令，模型直接说明缺少启动命令"]

    START --> L1 --> L2 --> L3 --> L4 --> L5 --> L6
    START --> R1 --> R2 --> R3 --> R4 --> R5
```

> 可编辑图源：[`assets/fig2-resume-vs-new-flow.mmd`](assets/fig2-resume-vs-new-flow.mmd) ｜ SVG 矢量图：[`assets/fig2-resume-vs-new-flow.svg`](assets/fig2-resume-vs-new-flow.svg)

#### 源码对照定位

- **恢复旧会话（`-c`）**：`packages/coding-agent/src/main.ts` 第 479–480 行检测到 `parsed.continue` 时调用 `SessionManager.continueRecent(cwd, sessionDir)`（`session-manager.ts:1811`），找到当前工作目录最近保存的 `.jsonl` 会话文件并载入条目；接着 `packages/coding-agent/src/core/sdk.ts` 第 210 行调用 `sessionManager.buildSessionContext()`（`session-manager.ts:577, 1515`）把磁盘条目还原为 `existingSession.messages`，并在第 403–410 行传入 `new Agent({ initialState: { messages: existingSession.messages } })`。因此用户在 B-1 提问时，`agentLoop` 会将恢复出来的 A 阶段历史消息与新提问一并发给模型。
- **新建会话（`/new`）**：`interactive-mode.ts` 第 3429–3432 行匹配 `/new` 后调用 `handleClearCommand()`（第 7117 行），进而调用 `this.runtimeHost.newSession()`（`packages/coding-agent/src/core/agent-session-runtime.ts:226-260`）；该方法通过 `SessionManager.create(this.cwd, sessionDir)`（第 239 行）创建一个全新空白会话文件并重建 `AgentSession` 运行时，此时 `buildSessionContext().messages` 为空数组 `[]`，发给模型的上下文中不再包含 A 阶段读到的任何信息。
