# 实践课 4：Pi Agent 的模型调用与运行流程

> 姓名拼音：**luoweicheng** ｜ GitHub 登录名：**xiangsi-max** ｜ 所属小组组织：**WeLikeVibeCoding**
> 作业文档：https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/04-Pi-Agent-run.md
> 小组代码仓库：https://github.com/WeLikeVibeCoding/pi-hunnu-2026
> 本地源码目录：`D:\pi-hunnu-2026`（分支 `main`，基准提交 `c3cc91632d0a1950fb122605b190233f2aa0006e`）
> 实验代号文件：`practice4.txt`（内容：`EXP-LUOWEICHENG-P4-20261201`）

---

## 一、源码修改（任务一，S1 / S2）

修改文件为 [`packages/agent/src/agent-loop.ts`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/main/packages/agent/src/agent-loop.ts)，在两处关键节点加入 `console.error` 日志：

### 1. 在模型调用前打印日志（原第 412 行上方）

在函数 `streamAssistantResponse` 中 `const response = await streamFunction(...)` 上方（插入后位于第 412 行，原第 412 行语句顺移至第 413 行）插入：

```ts
	console.error("[P4] Agent 即将请求模型"); // 新增
	const response = await streamFunction(config.model, llmContext, {
```

![S1 在模型调用前插入日志](screenshots/S1-agent-loop-model-log.jpg)

### 2. 在工具结果加入上下文后打印日志（原第 284 行下方）

在函数 `runLoop` 的 `for (const result of toolResults)` 循环内、`currentContext.messages.push(result);` 下方（插入后位于第 285 行）插入：

```ts
				for (const result of toolResults) {
					currentContext.messages.push(result);
					console.error("[P4] 工具结果已加入上下文"); // 新增
					newMessages.push(result);
				}
```

![S2 在工具结果加入上下文后插入日志](screenshots/S2-agent-loop-tool-log.png)

### 实际代码差异（`git diff packages/agent/src/agent-loop.ts` 核心修改部分）

```diff
@@ -282,6 +282,7 @@ async function runLoop(
 
 				for (const result of toolResults) {
 					currentContext.messages.push(result);
+					console.error("[P4] 工具结果已加入上下文"); // 新增
 					newMessages.push(result);
 				}
 			}
@@ -409,6 +410,7 @@ async function streamAssistantResponse(
 	const resolvedApiKey =
 		(config.getApiKey ? await config.getApiKey(config.model.provider) : undefined) || config.apiKey;
 
+	console.error("[P4] Agent 即将请求模型"); // 新增
 	const response = await streamFunction(config.model, llmContext, {
 		...config,
 		apiKey: resolvedApiKey,
```

---

## 二、重新编译与启动（任务二，S3a / S3b / S4）

### 1. 根目录重新构建（S3a / S3b）

保存源码后，在仓库根目录 `D:\pi-hunnu-2026` 执行：

```powershell
npm run build
$LASTEXITCODE
```

11 个工作区子包按依赖顺序重新编译完成，最终打包生成 `packages\coding-agent\dist\bundle (84 files, 9.3 MiB)`，紧接着查询 `$LASTEXITCODE` 返回 **`0`**。核对编译产物 `packages/agent/dist/agent-loop.js`（第 175、277 行），两处 `[P4]` 日志已写入编译后的 JS 文件。

![S3a 根构建开始执行](screenshots/S3a-build-start.png)

![S3b 根构建完成与退出码 0](screenshots/S3b-build-done-exit0.jpg)

### 2. 启动编译产物（S4）

在仓库根目录直接启动编译产物：

```powershell
node .\packages\coding-agent\dist\cli.js
```

![S4 启动编译产物与交互界面](screenshots/S4-cli-launch.png)

---

## 三、对比两次运行（任务三，S5 / S6）

在项目根目录创建 `D:\pi-hunnu-2026\practice4.txt`，写入一行自定义实验代号：

```text
EXP-LUOWEICHENG-P4-20261201
```

使用同一模型 `qwen3.8-max • medium` 分别运行两个新会话，记录终端界面截图及命令行日志（[`logs/session-a.log`](logs/session-a.log)、[`logs/session-b.log`](logs/session-b.log)）。

### 会话 A：直接问答（S5）

- **输入指令**：`请直接用一句话解释什么是 Git 分支。`
- **是否调用工具**：否（0 次工具调用）。
- **按顺序记录的 `[P4]` 日志**：
  ```text
  [P4] Agent 即将请求模型
  ```
- **模型调用轮数**：**1 轮**。
- **最终回复（交互终端实录 / 标准输出日志）**：
  - 交互终端（S5）：`Git 分支是一条独立的开发线：它本质上只是一个指向某个提交的可移动指针，让你在同一个仓库里并行开发不同功能，互不干扰，之后再通过合并把改动整合到一起。`（`TPS 18.6 tok/s. out 66, in 152, cache r/w 14,336/0, total 14,554, 3.5s`）
  - 原始日志存档：[`logs/session-a.log`](logs/session-a.log)

![S5 会话 A 直接问答终端界面与日志](screenshots/S5-session-a.png)

### 会话 B：读取文件（S6）

- **输入指令**：`请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。`
- **是否调用工具**：是（调用了 1 次内置 `read` 工具，界面显示 `read practice4.txt:1`）。
- **按顺序记录的 `[P4]` 日志**：
  ```text
  [P4] Agent 即将请求模型
  [P4] 工具结果已加入上下文
  [P4] Agent 即将请求模型
  ```
- **模型调用轮数**：**2 轮**。
- **最终回复（交互终端实录 / 标准输出日志）**：
  - 交互终端（S6）：`文件中的实验代号是 EXP-LUOWEICHENG-P4-20261201 (practice4.txt 仅有这一行)。`（`TPS 13.3 tok/s. out 97, in 411, cache r/w 28,672/0, total 29,180, 7.3s`）
  - 原始日志存档：[`logs/session-b.log`](logs/session-b.log)

![S6 会话 B 读取文件终端界面与两类日志](screenshots/S6-session-b.png)

### 两次运行对比汇总

| 对比维度 | 会话 A（直接问答） | 会话 B（读取文件） |
| --- | --- | --- |
| 输入指令 | `请直接用一句话解释什么是 Git 分支。` | `请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。` |
| 是否调用工具 | 否 | 是（`read practice4.txt`） |
| `[P4]` 日志顺序 | 1. `[P4] Agent 即将请求模型` | 1. `[P4] Agent 即将请求模型`<br/>2. `[P4] 工具结果已加入上下文`<br/>3. `[P4] Agent 即将请求模型` |
| 模型调用轮数 | **1 轮** | **2 轮** |
| 实验结果 | 模型直接给出回答后结束循环 | 模型先产出 `read` 工具调用，拿到结果后进入第 2 轮才输出代号 `EXP-LUOWEICHENG-P4-20261201` |

---

## 四、运行流程分析与简图

### 1. 结合会话 B 的日志回答

1. **谁实际读了文件？**
   - 不是远程大模型自己去读本地磁盘，而是本地运行的 **`coding-agent`（内置 `read` 工具）** 读取了本机 `D:\pi-hunnu-2026\practice4.txt`。
   - 远程模型在第 1 轮响应中只返回了一个结构化的工具调用请求（`toolCall: read("practice4.txt")`，`stopReason: "toolUse"`）；随后本地 `agent`（`agent-loop.ts`）收到工具调用后调度 `coding-agent` 的 `read` 工具读盘，再把结果封装为 `ToolResultMessage` 压入上下文（触发第 285 行 `[P4] 工具结果已加入上下文`）。
2. **下一轮模型请求多带了什么？**
   - 对比第 1 轮请求，第 2 次打印 `[P4] Agent 即将请求模型` 并调用 `streamFunction` 时，`currentContext.messages`（经 `convertToLlm` 与 `normalizeContext` 转换后）**多了两段消息**：
     1. 第 1 轮远程模型返回的 **`AssistantMessage`**（包含模型发出的 `toolCall` 声明）；
     2. 本地 `read` 工具执行完、通过 `currentContext.messages.push(result)` 写入的 **`ToolResultMessage`**（携带 `practice4.txt` 的文件内容 `EXP-LUOWEICHENG-P4-20261201` 及对应 `toolCallId`）。
   - 正因为第 2 轮请求带上了文件读取结果，远程模型才能看到实验代号并直接回答问题。

### 2. 运行流程简图（`coding-agent`、`agent`、`ai` 与远程模型服务）

![Pi Agent 模型调用与工具循环运行流程简图](assets/runtime-flow.svg)

```mermaid
sequenceDiagram
    autonumber
    actor User as 用户
    participant CA as coding-agent<br/>(CLI / Session / 内置 read 工具)
    participant AG as agent<br/>(packages/agent/src/agent-loop.ts)
    participant AI as ai<br/>(packages/ai · streamFunction)
    participant LLM as 远程模型服务<br/>(qwen3.8-max)

    rect rgb(239, 246, 255)
        Note over User,LLM: 会话 A：直接问答（0 次工具调用，1 轮模型请求）
        User->>CA: 输入“请直接用一句话解释什么是 Git 分支。”
        CA->>AG: 启动 agentLoop，传入上下文与模型配置
        Note over AG: console.error("[P4] Agent 即将请求模型") [第 1 次]
        AG->>AI: streamFunction(model, llmContext)
        AI->>LLM: 发送第 1 轮请求
        LLM-->>AI: 流式返回文本回答（stopReason: stop）
        AI-->>AG: AssistantMessage
        AG-->>CA: 结束循环并输出最终回复
    end

    rect rgb(245, 243, 255)
        Note over User,LLM: 会话 B：读取文件（1 次 read 工具调用，2 轮模型请求）
        User->>CA: 输入“请用 read 工具读取 practice4.txt，并告诉我实验代号。”
        CA->>AG: 启动 agentLoop
        Note over AG: console.error("[P4] Agent 即将请求模型") [第 1 次]
        AG->>AI: streamFunction(model, llmContext)
        AI->>LLM: 发送第 1 轮请求（仅含系统/用户提示与工具声明）
        LLM-->>AI: 返回 toolCall: read("practice4.txt")（stopReason: toolUse）
        AI-->>AG: AssistantMessage（含 toolCall）
        AG->>CA: 调度执行本地内置 read 工具
        CA-->>AG: 读取 D:\pi-hunnu-2026\practice4.txt 返回 EXP-LUOWEICHENG-P4-20261201
        AG->>AG: currentContext.messages.push(result)
        Note over AG: console.error("[P4] 工具结果已加入上下文")
        Note over AG: console.error("[P4] Agent 即将请求模型") [第 2 次]
        AG->>AI: streamFunction(model, llmContext')（多带 toolCall 与 ToolResultMessage）
        AI->>LLM: 发送第 2 轮请求
        LLM-->>AI: 流式返回包含实验代号的最终答案（stopReason: stop）
        AI-->>AG: AssistantMessage
        AG-->>CA: 结束循环并在终端展示最终回复
    end
```

> 可编辑流程图源文件：[`assets/runtime-flow.mmd`](assets/runtime-flow.mmd) ｜ 矢量图：[`assets/runtime-flow.svg`](assets/runtime-flow.svg)
