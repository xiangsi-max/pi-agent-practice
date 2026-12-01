# 实践课2：组织建仓与 Pi Agent 源码分析

> 姓名拼音：**luoweicheng** ｜ GitHub 登录名：**xiangsi-max** ｜ 所属小组组织：**WeLikeVibeCoding**
> 作业文档：https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/02-Pi-Agent-fork.md
> 小组代码仓库：https://github.com/WeLikeVibeCoding/pi-hunnu-2026
> 实际克隆地址：`https://github.com/WeLikeVibeCoding/pi-hunnu-2026.git`
> 本人重点分析模块：`telemetry`、`schema`、`ai`、`agent`、`coding-agent`（其余模块结合源码与配置整理补全）

---

## 一、小组组织建仓与源码获取

### 1. 小组组织仓库核对（任务一）

| 核对项目 | 实际状态 / 值 |
| --- | --- |
| 小组 Organization | `WeLikeVibeCoding` |
| 组织成员（5 人） | `CirnoNine9`、`fugory`、`seteor-re`、`um-rs`、`xiangsi-max` |
| 小组 Fork 仓库 | `WeLikeVibeCoding/pi-hunnu-2026`（https://github.com/WeLikeVibeCoding/pi-hunnu-2026） |
| Fork 来源 | `hunnuOpenSourceSoftware2026/pi-hunnu-2026` |
| 默认分支与同步状态 | `main`，与上游教师仓库 `main` 分支完全一致（`identical`，ahead 0 / behind 0） |
| 个人账号权限 | `xiangsi-max` 在组织内状态为 `active`，对该仓库拥有 `pull` / `push` / `admin` 权限 |

![组织仓库截图](screenshots/org-repo.jpg)

### 2. 本地克隆与源码版本校验（任务二）

在全英文独立路径 `D:\pi-hunnu-2026` 下从小组组织仓库克隆 `main` 分支，并执行任务二要求的 5 条校验命令：

```powershell
git clone --branch main https://github.com/WeLikeVibeCoding/pi-hunnu-2026.git D:\pi-hunnu-2026
Set-Location D:\pi-hunnu-2026
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

实测校验结果如下：

| 校验命令 | 实际输出 |
| --- | --- |
| `Get-Location` | `D:\pi-hunnu-2026` |
| `git remote -v` | `origin  https://github.com/WeLikeVibeCoding/pi-hunnu-2026.git (fetch)`<br/>`origin  https://github.com/WeLikeVibeCoding/pi-hunnu-2026.git (push)` |
| `git branch --show-current` | `main` |
| `git rev-parse HEAD` | `c3cc91632d0a1950fb122605b190233f2aa0006e` |
| `git status --short` | 无输出（工作区干净） |

![S1 本地源码校验](screenshots/S1-clone-verify.png)

![本地源码目录结构](screenshots/source-tree.png)

---

## 二、子模块构建顺序与版本差异说明

在根目录 [`package.json`](https://github.com/WeLikeVibeCoding/pi-hunnu-2026/blob/main/package.json) 的 `"scripts"."build"`（第 15 行）中，明确定义了 11 个子包的串联构建顺序：

```text
1. telemetry  ->  2. schema  ->  3. chord  ->  4. tui  ->  5. codemode  ->  6. mcp
   ->  7. ai  ->  8. durable  ->  9. env  ->  10. agent  ->  11. coding-agent
```

同时，`package.json` 第 16 行提供了离线构建入口 `"build:offline"`，与 `"build"` 的唯一区别在于第 7 步将 `packages/ai` 的 `npm run build` 替换为 `npm run build:offline`（跳过重新生成模型目录，直接校对已有数据并编译）。

### 与任务三表格清单的版本差异核对

经检查 `D:\pi-hunnu-2026` 实际目录结构：
1. **`packages/` 目录下共有 12 个子目录**：除题目表格列出的 11 个模块外，还多出一个 **`evals`**（`@earendil-works/pi-evals`）。`evals` 是行为评测工具包，自身没有 `build` 脚本（其 `tsconfig.json` 设置了 `"noEmit": true`），不参与根目录 `npm run build`，但在 `devDependencies` 中依赖 `@earendil-works/pi-ai` 和 `@earendil-works/pi-coding-agent`。
2. **其余工作区目录**：根 `workspaces` 还包含 `apps/*`（`p2`、`p2-mac`、`p3`）及若干示例包（`packages/chord/test/examples/61-tutorial`、`packages/coding-agent/examples/extensions/*`），这些也不在根 `npm run build` 链条内。

---

## 三、子模块功能、构建与内部依赖分析表

> 说明：以下 11 个构建模块的 `dependencies` 已逐一核对各 `package.json` 与 `src/` 源码；这 11 个模块均**未声明任何内部的** `devDependencies`、`peerDependencies` 或 `optionalDependencies`（它们的开发依赖均为 `vitest`、`@types/node`、`ajv`、`react` 等第三方包）。额外附带第 12 个目录 `evals` 作为差异补充。

| 顺序 | 子文件夹（包名） | 代码主要实现什么功能 | 本模块 `build` 执行什么、生成什么 | 直接依赖哪些内部模块 | 依据文件或代码位置 |
| :-: | --- | --- | --- | --- | --- |
| 1 | `telemetry`<br/>(`@earendil-works/pi-telemetry`) | 提供与厂商解耦的可观测性契约与类型化 Schema 工具：包括 `TelemetryContext`/`TelemetrySpan`、跨进程传播载体 `TelemetryCarrier`、`NOOP_TELEMETRY_CONTEXT`、基于内存的参考实现 `InMemoryTelemetryContext`、指标（Counter/Histogram）及渲染/测试辅助模块。 | 执行 `tsc -p tsconfig.build.json`（继承根 `tsconfig.base.json`）。<br/>将 `src/**/*.ts` 编译输出到 `./dist/`，生成 `.js`、`.d.ts`、`.js.map`、`.d.ts.map`（对应导出 `.`、`./render`、`./testing`）。 | 无 | `packages/telemetry/package.json`<br/>`packages/telemetry/tsconfig.build.json`<br/>`packages/telemetry/src/index.ts:1-45`<br/>`packages/telemetry/README.md:1-20` |
| 2 | `schema`<br/>(`@earendil-works/pi-schema`) | 实现不依赖 `eval` / `new Function` 的 JSON Schema（Draft 2020-12 与 Draft 7）验证器：提供带 TypeScript 静态类型推导的构建器（`obj`/`str`/`int`/`union`/`oneOf` 等），通过 `compile()` 将 Schema 预编译为普通闭包，支持 JSON Pointer 错误路径定位、类型强制转换（`CoercingValidator`）及可选格式校验（`./formats`）。 | 执行 `tsc -p tsconfig.build.json`。<br/>将 `src/**/*.ts` 编译输出到 `./dist/`，生成主入口 `./dist/index.js`、格式子入口 `./dist/formats/index.js` 及配套 `.d.ts`、sourcemap。 | 无 | `packages/schema/package.json`<br/>`packages/schema/tsconfig.build.json`<br/>`packages/schema/src/index.ts:1-34`<br/>`packages/schema/README.md:1-16` |
| 3 | `chord`<br/>(`@earendil-works/chord`) | 跨进程分布式对象应用运行时：通过 JSON Schema 契约（`local`/`remote`/`method`）定义对象，提供宿主 `createHost`、可热重载的插件面 `defineFacet`/`createPlugins`、事务化文档状态 `defineState`、后台作业 `defineJob`、进程间通信链接（内存/IPC/WebSocket）、SQLite 存储、遥测采集，以及 HTTP/Workers/React/Web/TUI 客户端入口。 | 执行 `tsc -p tsconfig.build.json`。<br/>将 `src/**/*.ts` 编译输出到 `./dist/`，生成主入口及 `/context`、`/delta`、`/json`、`/sqlite/*`、`/http`、`/workers`、`/plugins`、`/app`、`/web`、`/react`、`/tui` 等 20 余个子路径的 `.js` 与 `.d.ts`。 | `@earendil-works/pi-schema`<br/>`@earendil-works/pi-telemetry` | `packages/chord/package.json`<br/>`packages/chord/tsconfig.build.json`<br/>`packages/chord/src/index.ts:1-45`<br/>`packages/chord/src/contracts/schema.ts:5-23`<br/>`packages/chord/src/context/index.ts:1-16` |
| 4 | `tui`<br/>(`@earendil-works/pi-tui`) | 面向 CLI 的终端 UI 框架：提供基于差量更新（Differential Rendering）和同步输出（CSI 2026）的无闪烁主屏/备用屏渲染器（`TuiMainScreen`/`TuiAltScreen`）、括号粘贴、键盘解析与快捷键映射、内置组件（`Editor`、`Markdown`、`SelectList`、`Box`、`Image` 等）、OKLab 色彩混合以及 Kitty/iTerm2 内联图片渲染。 | 执行 `tsc -p tsconfig.build.json`。<br/>将 `src/**/*` 编译输出到 `./dist/`（主入口 `./dist/index.js` 及组件、`.d.ts`、sourcemap）。<br/>*注：另有独立的 `build:native:darwin/linux/win32` 脚本编译系统原生辅助库，不在 `npm run build` 中默认执行。* | 无 | `packages/tui/package.json`<br/>`packages/tui/tsconfig.build.json`<br/>`packages/tui/src/index.ts:1-45`<br/>`packages/tui/native/win32/build.mjs:1-30`<br/>`packages/tui/README.md:1-20` |
| 5 | `codemode`<br/>(`@earendil-works/pi-codemode`) | 基于 `quickjs-wasi`（WebAssembly 沙箱）的受控 JS 执行环境：允许模型编写脚本并通过 `tools`/`ALL_TOOLS`/`store`/`load`/`text`/`image` 调用宿主注入的工具，中间嵌套调用不进入 LLM 上下文，仅返回脚本输出与结果；同时支持生成工具类型声明（`renderDeclarations`）并兼容 Node/Bun Worker 线程与 Cloudflare Workers。 | 执行 `tsc -p tsconfig.build.json`（显式包含 `src/cloudflare-modules.d.ts` 环境声明）。<br/>输出到 `./dist/`，生成主入口 `./dist/index.js` 及 `./declarations`、`./source`、`./portable`、`./cloudflare`、`./worker` 等子路径的 `.js` 与 `.d.ts`。 | 无 | `packages/codemode/package.json`<br/>`packages/codemode/tsconfig.build.json`<br/>`packages/codemode/src/index.ts:1-45`<br/>`packages/codemode/README.md:1-18` |
| 6 | `mcp`<br/>(`@earendil-works/pi-mcp`) | 独立、轻量的 Model Context Protocol (MCP) 客户端：不依赖官方 MCP SDK，内置 JSON-RPC 协议收发、工具名命名空间映射、输入 Schema 规整化、输出字节限流截断、`StdioTransport`（通过 `cross-spawn` 拉起子进程）与 Streamable HTTP 传输、OAuth 认证流程及测试桩传输。 | 执行 `tsc -p tsconfig.build.json`。<br/>输出到 `./dist/`，生成主入口 `./dist/index.js`、OAuth 入口 `./dist/oauth/index.js`、测试入口 `./dist/testing/index.js` 及配套 `.d.ts`。 | 无 | `packages/mcp/package.json`<br/>`packages/mcp/tsconfig.build.json`<br/>`packages/mcp/src/index.ts:1-45`<br/>`packages/mcp/README.md:1-16` |
| 7 | `ai`<br/>(`@earendil-works/pi-ai`) | 统一多厂商 LLM 接入与目录管理层：抽象 Anthropic、OpenAI、Google、Bedrock、Mistral 等流式 API 与 OAuth/API Key 凭据解析，支持上下文持久化、Token/费用统计、自动重试与缓存预热、工具参数基于 `pi-schema` 的强转与校验，以及基于 `pi-telemetry` 的请求链路埋点；另附 `pi-ai` CLI。 | 分两步：<br/>1. `generate-models`：运行 `node catalog/generate.ts --strict` 生成各 Provider 模型目录与 `src/models.generated.ts` 及 `src/providers/data/` JSON 数据；<br/>2. `build:offline`：先运行 `check-model-data.ts` 校验生成数据一致性，再执行 `tsc -p tsconfig.build.json`（`NodeNext`）编译 `src/**/*.ts` 到 `./dist/`，随后清空并复制 `src/providers/data` 到 `./dist/providers`。 | `@earendil-works/pi-schema`<br/>`@earendil-works/pi-telemetry` | `packages/ai/package.json`<br/>`packages/ai/tsconfig.build.json`<br/>`packages/ai/catalog/generate.ts:210-264`<br/>`packages/ai/scripts/check-model-data.ts:1-16`<br/>`packages/ai/src/utils/validation.ts:1-60`<br/>`packages/ai/src/telemetry.ts:1-60` |
| 8 | `durable`<br/>(`@earendil-works/pi-durable`) | 可恢复（Durable）的实验性 Agent 运行时：把会话日志、模型轮次、工具调用、上下文压缩、定时器、图片处理与 CodeMode 嵌套调用日志持久化到底层存储（支持 Memory/JSONL/SQLite/IndexedDB/Cloudflare），进程意外中断重启后可从断点恢复执行或安全重试。 | 执行 `tsc -p tsconfig.build.json`（配置 `paths` 读取 `../chord/dist/*.d.ts` 与 `../ai/dist/index.d.ts`，并显式包含 `src/images/photon-wasm.d.ts`）。<br/>将 `src/**/*.ts` 编译输出到 `./dist/`，生成主入口、`/env`、`/codemode`、`/images/*`、`/storage/*`、`/testing` 等子路径的 `.js` 与 `.d.ts`。 | `@earendil-works/chord`<br/>`@earendil-works/pi-ai`<br/>`@earendil-works/pi-codemode`<br/>`@earendil-works/pi-schema`<br/>`@earendil-works/pi-telemetry` | `packages/durable/package.json`<br/>`packages/durable/tsconfig.build.json`<br/>`packages/durable/src/harness/harness.ts:1-45`<br/>`packages/durable/src/codemode/codemode.ts:37-50`<br/>`packages/durable/README.md:1-16` |
| 9 | `env`<br/>(`@earendil-works/pi-env`) | 面向 `pi-durable` 的远程执行环境客户端与守护程序：通过 SSH 将小型 Rust 守护进程 `pi-env`（位于 `daemon/`）部署到远端机器，经标准输入输出帧协议提供文件读写、目录遍历、文件监听、进程执行与伪终端等 `RemoteExecutionEnv` 实现，对齐 `NodeExecutionEnv` 语义。 | 执行 `tsc -p tsconfig.build.json`（配置 `paths` 引用 `../chord/dist/context/index.d.ts` 和 `../durable/dist/env/index.d.ts`）。<br/>编译 `src/**/*.ts` 输出 `./dist/index.js` 与 `.d.ts`。<br/>*注：Rust 守护进程需通过独立脚本 `build:daemon`（`cargo build --manifest-path daemon/Cargo.toml --locked`）编译，不包含在 `npm run build` 内。* | `@earendil-works/chord`<br/>`@earendil-works/pi-durable` | `packages/env/package.json`<br/>`packages/env/tsconfig.build.json`<br/>`packages/env/daemon/Cargo.toml:1-30`<br/>`packages/env/src/remote-env.ts:1-35`<br/>`packages/env/src/list-files.ts:1-16`<br/>`packages/env/src/errors.ts:1-10` |
| 10 | `agent`<br/>(`@earendil-works/pi-agent-core`) | 有状态的通用 Agent 核心引擎：封装 `Agent` 状态管理、多轮 `agentLoop` 主循环、流式事件派发（`EventStream`）、工具串行/并行调度执行与前后置拦截钩子、消息队列排空模式（`all`/`one-at-a-time`）及代理传输抽象，位于 `pi-ai` 之上、具体应用之下。 | 执行 `tsc -p tsconfig.build.json`（配置 `paths` 读取 `../ai/dist/*.d.ts`）。<br/>将 `src/**/*.ts` 编译输出到 `./dist/`，生成 `./dist/index.js`、`agent-loop.js`、`agent.js`、`proxy.js`、`types.js` 等及对应 `.d.ts`（注：仅依赖 `pi-schema` 的 `Static` 类型导出，由 TypeScript 类型检查消费）。 | `@earendil-works/pi-ai`<br/>`@earendil-works/pi-schema` | `packages/agent/package.json`<br/>`packages/agent/tsconfig.build.json`<br/>`packages/agent/src/agent-loop.ts:1-34`<br/>`packages/agent/src/types.ts:1-18`<br/>`packages/agent/README.md:1-10` |
| 11 | `coding-agent`<br/>(`@earendil-works/pi-coding-agent`) | 面向终端用户的 Pi Coding Agent 主程序（提供可执行命令 `pi`）：基于 `AgentSession` 实现会话生命周期与持久化、分支摘要与上下文压缩、内置 `read`/`bash`/`edit`/`write`/`codemode` 等工具、扩展（`jiti` 动态加载）与 Skill/Theme/MCP 集成，以及交互式 TUI 模式、打印/JSON 模式、RPC 模式和 TypeScript SDK。 | 分两阶段：<br/>1. `build:unbundled`：`tsc -p tsconfig.build.json`（`paths` 指向 `agent/dist`、`ai/dist`、`tui/dist`，排除 `src/experimental`）编译到 `./dist/`；标记 `dist/cli.js` 和 `dist/rpc-entry.js` 可执行；运行 `copy-assets` 复制主题 JSON、资源 PNG、HTML 导出模板及 vendor JS 到 `dist/`；<br/>2. `node ../../scripts/build-coding-agent-bundle.mjs`：使用 `esbuild` 将 `cli.js`/`index.js`/`rpc-entry.js`、11 个 OAuth/Bedrock/Resize 懒加载入口及内嵌 `codemode-worker.js` 打包到 `dist/bundle/`，最后生成轻量入口 `dist/bundle/cli.js`（启用 Node compile cache）。 | `@earendil-works/pi-agent-core`<br/>`@earendil-works/pi-ai`<br/>`@earendil-works/pi-tui`<br/>`@earendil-works/pi-codemode`<br/>`@earendil-works/pi-mcp` | `packages/coding-agent/package.json`<br/>`packages/coding-agent/tsconfig.build.json`<br/>`scripts/build-coding-agent-bundle.mjs:140-259`<br/>`packages/coding-agent/src/core/agent-session.ts:18-60`<br/>`packages/coding-agent/src/extensions/codemode/execute.ts:17-26`<br/>`packages/coding-agent/src/core/extensions/loader.ts:10-12`<br/>`packages/coding-agent/src/modes/interactive/interactive-mode.ts:10-40` |
| 差异补充 | `evals`<br/>(`@earendil-works/pi-evals`) | Pi Coding Agent 的行为评估套件（基于 `vitest-evals`）：负责编排宿主冒烟评测、文档审计及 Docker 隔离容器中的文档增益对比评测（`without_docs` vs `with_docs`）。 | **无 `build` 脚本，不参与根 `npm run build`**；其 `tsconfig.json` 配置 `"noEmit": true`，评测直接通过 Vitest 与 `node --experimental-strip-types src/cli.ts` 运行源码。 | 仅 **`devDependencies`**：<br/>`@earendil-works/pi-ai`<br/>`@earendil-works/pi-coding-agent` | `packages/evals/package.json`<br/>`packages/evals/tsconfig.json`<br/>`packages/evals/README.md:1-25`<br/>`packages/evals/src/harness.ts:8,20` |

---

## 四、模块层级与依赖关系图

### 1. 层级划分依据

按各模块最长内部依赖路径深度自底向上分成 4 层，另外单独列出不参与根构建的 `evals`：

- **Layer 0 · 零内部依赖基础与独立能力层（DAG 深度 0）**：`telemetry`、`schema`、`tui`、`codemode`、`mcp`。它们在 `dependencies` 中不引用任何仓库内部包，可独立编译，既包含全局底座（`telemetry`、`schema`），也包含独立能力组件（`tui`、`codemode`、`mcp`）。
- **Layer 1 · 模型协议与跨进程对象运行时层（DAG 深度 1）**：`ai`、`chord`。二者仅直接依赖 Layer 0 的 `schema` 与 `telemetry`，分别向上层提供统一大模型调用抽象与跨进程状态对象运行时。
- **Layer 2 · Agent 核心循环与持久化运行时层（DAG 深度 2）**：`agent`、`durable`。该层出现两条架构主线分化——`agent` 基于 `ai` 与 `schema` 构建无持久化前提的实时工具循环；`durable` 组合 `chord`、`ai`、`codemode`、`schema`、`telemetry` 提供可中断恢复的持久化执行引擎。
- **Layer 3 · 应用与远程执行环境层（DAG 深度 3）**：`coding-agent`、`env`。顶层直接面向上层交付——`coding-agent` 聚合 `agent`、`ai`、`tui`、`codemode`、`mcp` 构成完整 CLI/SDK 产品；`env` 基于 `durable` 与 `chord` 将工具执行延伸至远端 SSH 宿主。
- **非根 build 评测层（开发依赖隔离展示）**：`evals` 通过 **虚线箭头（`devDependencies`）** 指向 `coding-agent` 与 `ai`，与主运行时的 **实线箭头（`dependencies`）** 明确区分。

### 2. 依赖关系图（箭头方向：使用方 → 被依赖方）

#### 渲染图（SVG）

![pi-hunnu-2026 模块层级与内部直接依赖关系图](assets/module-dependencies.svg)

#### 内嵌 Mermaid 图

```mermaid
flowchart TB
    %% 箭头方向：使用方 --> 被依赖方（实线：dependencies；虚线：devDependencies）

    subgraph L_EVAL["非根 build 评测层（仅 devDependencies，不参与根 npm run build）"]
        evals["evals<br/>@earendil-works/pi-evals"]
    end

    subgraph L3["Layer 3 · 应用与远程执行环境层（DAG 深度 3）"]
        coding_agent["coding-agent (#11)<br/>@earendil-works/pi-coding-agent"]
        env["env (#9)<br/>@earendil-works/pi-env"]
    end

    subgraph L2["Layer 2 · Agent 核心循环与持久化运行时层（DAG 深度 2）"]
        agent["agent (#10)<br/>@earendil-works/pi-agent-core"]
        durable["durable (#8)<br/>@earendil-works/pi-durable"]
    end

    subgraph L1["Layer 1 · 模型协议与跨进程对象运行时层（DAG 深度 1）"]
        ai["ai (#7)<br/>@earendil-works/pi-ai"]
        chord["chord (#3)<br/>@earendil-works/chord"]
    end

    subgraph L0["Layer 0 · 零内部依赖基础与独立能力层（DAG 深度 0）"]
        telemetry["telemetry (#1)<br/>@earendil-works/pi-telemetry"]
        schema["schema (#2)<br/>@earendil-works/pi-schema"]
        tui["tui (#4)<br/>@earendil-works/pi-tui"]
        codemode["codemode (#5)<br/>@earendil-works/pi-codemode"]
        mcp["mcp (#6)<br/>@earendil-works/pi-mcp"]
    end

    evals -. "devDependencies" .-> coding_agent
    evals -. "devDependencies" .-> ai

    coding_agent --> agent
    coding_agent --> ai
    coding_agent --> tui
    coding_agent --> codemode
    coding_agent --> mcp

    env --> durable
    env --> chord

    agent --> ai
    agent --> schema

    durable --> chord
    durable --> ai
    durable --> codemode
    durable --> schema
    durable --> telemetry

    ai --> schema
    ai --> telemetry

    chord --> schema
    chord --> telemetry
```

> **可编辑图源与高清矢量图文件**：
> - Mermaid 源码：[`assets/module-dependencies.mmd`](assets/module-dependencies.mmd)
> - draw.io 可编辑源文件：[`assets/module-dependencies.drawio`](assets/module-dependencies.drawio)
> - SVG 矢量图：[`assets/module-dependencies.svg`](assets/module-dependencies.svg)

---

## 五、问题分析与回答

### 问题 1：根目录与子模块中的 `npm run build` 分别读取什么配置、执行什么工作？

1. **根目录 `npm run build`**：
   - **读取配置**：只读取仓库根目录 `package.json`（第 15 行的 `"scripts"."build"`）以及各目标目录自身的 `package.json`。它**并不使用**根 `tsconfig.json`（根 `tsconfig.json` 设了 `"noEmit": true` 并把 `@earendil-works/*` `paths` 直接映射到 `./packages/*/src/*.ts`，专门服务于 `npm run check` 的全仓 `tsc --noEmit` 类型检查，而非产物构建）。
   - **执行工作**：通过 `cd packages/<name> && npm run build` 的链式命令，按固定顺序串行调用 11 个子模块的构建脚本（`telemetry` → `schema` → `chord` → `tui` → `codemode` → `mcp` → `ai` → `durable` → `env` → `agent` → `coding-agent`），只要任一模块失败即中止后续构建。
2. **子模块 `npm run build`**：
   - **公共读取配置**：所有 11 个子模块的 `tsconfig.build.json` 均继承根目录 `tsconfig.base.json`（统一设定 `target/lib: ES2024`、`module/moduleResolution: Node16`、`strict: true`、`verbatimModuleSyntax: true`、`declaration/declarationMap/sourceMap/inlineSources: true`，以及允许并重写 `.ts` 相对导入扩展名）。此外各子包在自身 `tsconfig.build.json` 中设定 `rootDir: "./src"`、`outDir: "./dist"`，部分下游包（`durable`、`env`、`agent`、`coding-agent`）还会通过 `paths` 将上游内部包显式指向 `../<dep>/dist/*.d.ts`，部分包按需覆盖选项（如 `ai` 使用 `NodeNext`、`codemode` 和 `durable` 通过 `files` 显式纳入 `.d.ts` 环境声明）。
   - **执行工作分为三类**：
     - **标准 TS 编译型（9 个包：`telemetry`、`schema`、`chord`、`tui`、`codemode`、`mcp`、`durable`、`env`、`agent`）**：直接运行 `tsc -p tsconfig.build.json`，将 `src` 编译成 `dist/` 下的 `.js`、`.d.ts` 和 sourcemap（注：`tui` 的原生扩展 `build:native:*` 和 `env` 的 Rust 守护进程 `build:daemon` 均是独立脚本，不在 `npm run build` 中自动运行）。
     - **模型目录生成 + 校验 + 编译型（`ai`）**：先执行 `catalog/generate.ts --strict` 生成模型列表源码和 `src/providers/data/` 数据文件，再用 `scripts/check-model-data.ts` 校验生成结果，随后 `tsc -p tsconfig.build.json` 编译并调用 `scripts/package-files.mjs` 将 `src/providers/data` 复制到 `dist/providers`（若执行 `build:offline` 则跳过第一步重新生成）。
     - **TS 编译 + 静态资源复制 + esbuild 打包型（`coding-agent`）**：先通过 `build:unbundled` 完成 `tsc` 编译、赋予 `dist/cli.js` 与 `dist/rpc-entry.js` 可执行权限，并复制主题 JSON、图片 PNG、HTML 导出模板和前端脚本到 `dist/`；再执行根目录 `scripts/build-coding-agent-bundle.mjs`，调用 `esbuild` 将主入口、11 个 OAuth/Bedrock/图片缩放懒加载模块以及内嵌 `codemode-worker.js` 打包到 `dist/bundle/` 并生成启用 Node compile cache 的 `dist/bundle/cli.js`。

---

### 问题 2：构建顺序和模块依赖有什么关系？相邻构建的模块是否一定互相依赖？

1. **构建顺序与模块依赖的关系**：
   - 根 `npm run build` 的串行顺序是内部依赖有向无环图（DAG）的**一种合法拓扑排序**：只要 A 直接依赖 B，B 必然排在 A 之前完成构建。
   - 这不仅是逻辑分层要求，也是**工程构建上的硬性前置条件**：
     - 例如 `durable/tsconfig.build.json`、`env/tsconfig.build.json`、`agent/tsconfig.build.json`、`coding-agent/tsconfig.build.json` 都在 `paths` 中显式引用上游的 `../<dep>/dist/*.d.ts`（同时 npm workspaces 解析已编译包的 `exports` 也指向 `./dist/*.js` 和 `./dist/*.d.ts`）。若上游尚未 `build`，下游编译会找不到声明文件或模块入口。
     - 再如 `scripts/build-coding-agent-bundle.mjs`（第 140–152 行）明确校验 `packages/ai/dist/api/bedrock-converse-stream.js` 与 `packages/ai/dist/auth/oauth/anthropic.js` 等产物必须存在，否则直接抛错终止打包。
2. **相邻构建的模块不一定互相依赖（甚至可以完全无直接依赖）**：
   - **反例 1（Layer 0 内部相邻零依赖模块）**：顺序 `1. telemetry -> 2. schema` 相邻，但二者均无任何内部依赖；同理 `4. tui -> 5. codemode -> 6. mcp` 连续相邻，三者之间互不依赖。
   - **反例 2（跨主线相邻模块）**：`3. chord -> 4. tui` 相邻，两者完全无关（`tui` 不依赖 `chord`，`chord` 也不依赖 `tui`）；`9. env -> 10. agent` 相邻，但 `agent` 属于经典 CLI 主线，`env` 属于远程执行主线，两者同样没有任何直接依赖关系。
   - **跨位次直接依赖正例**：相反，排在最后的 `11. coding-agent` 不仅依赖相邻的 `10. agent`，还跨越多位直接依赖更早构建的 `7. ai`、`6. mcp`、`5. codemode` 和 `4. tui`。因此构建顺序只需保证“被依赖方出现在使用方之前”，相邻位置仅反映同一拓扑序列的排列选择，并不代表存在依赖边。

---

### 问题 3：选择一条涉及至少三个模块的依赖路径，说明这些模块如何分工

选取核心运行链路上的四模块依赖路径：**`coding-agent` → `agent` → `ai` → `schema`**。

在一次带工具调用（例如模型请求读取文件或执行命令）的对话轮次中，这四个模块按各自职责分层配合：

1. **`coding-agent`（`@earendil-works/pi-coding-agent`）—— 应用入口、会话托管与交互呈现**：
   - 在 `src/core/agent-session.ts`（第 18–60 行）中组装 `Agent` 实例、系统提示词、内置文件/Bash 工具与扩展加载器（`src/core/extensions/loader.ts`）；
   - 负责会话历史（JSONL）、上下文自动压缩（`compact`）、模型/思考级别切换、认证引导，并通过 `src/modes/interactive/interactive-mode.ts` 等模式层把事件流渲染到终端或输出为 JSON/RPC。它只消费抽象好的会话事件和工具定义，不手写各家大模型 HTTP 请求，也不直接实现底层 JSON Schema 校验引擎。
2. **`agent`（`@earendil-works/pi-agent-core`）—— 多轮 Agent 循环与工具执行调度**：
   - 在 `src/agent-loop.ts`（第 6–70 行）中驱动“发送上下文 → 接收助手流式事件 → 收集工具调用 → 串行/并行执行工具 → 回填工具结果并继续下一轮”的完整循环；
   - 维护排队消息注入（`all`/`one-at-a-time`）和中断信号传播，并通过 `src/types.ts`（第 1–38 行）把模型通信抽象为 `StreamFn` 契约，在循环边界调用 `pi-ai` 提供的 `normalizeContext`、`toToolDeclaration` 和 `validateToolArguments`，自身不耦合具体厂商 SDK 和 CLI 界面。
3. **`ai`（`@earendil-works/pi-ai`）—— 统一大模型协议、模型目录与参数强转入口**：
   - 屏蔽 Anthropic、OpenAI、Google、Bedrock 等不同供应商在流式分片、思考过程、鉴权/OAuth 刷新、重试退避和费用统计上的差异，向 `agent` 统一输出 `AssistantMessageEventStream`；
   - 当模型产出 `ToolCall` 后，`agent` 调用 `ai` 暴露的 `validateToolArguments`（`packages/ai/src/utils/validation.ts:1-60`），由 `ai` 对工具参数做防御性深拷贝与缓存管理。
4. **`schema`（`@earendil-works/pi-schema`）—— 无 `eval` 的 Schema 编译、类型强转与错误定位**：
   - 在上述 `packages/ai/src/utils/validation.ts:1-18` 中，`ai` 直接调用 `pi-schema` 的 `compile(schema, { formats, coerce: true, unresolvedRefs: "reject" })` 生成 `CoercingValidator` 并缓存于 `WeakMap`；
   - `pi-schema` 在不依赖 `eval` 的前提下将工具的 JSON Schema 编译为纯闭包校验器，自动纠正模型偶发输出的字符串数字（如 `"42"`）或单值数组，并在失败时返回精确到 `/edits/0/oldText` 的 JSON Pointer 错误路径，由 `ai` 格式化为模型可读错误返回给上一层继续处理。
