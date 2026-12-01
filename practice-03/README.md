# 实践课3：Pi Agent 源码获取、依赖安装与本地编译

> 姓名拼音：**luoweicheng** ｜ GitHub 登录名：**xiangsi-max** ｜ 所属小组组织：**WeLikeVibeCoding**
> 作业文档：https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/03-Pi-Agent-source-build.md
> 小组代码仓库：https://github.com/WeLikeVibeCoding/pi-hunnu-2026
> 本地源码路径：`D:\pi-hunnu-2026`（分支 `main`，提交号 `c3cc91632d0a1950fb122605b190233f2aa0006e`）

---

## 截图索引 S1–S6

| 序号 | 对应任务与内容 | 文件 |
| :-: | --- | --- |
| S1 | 检查 Node.js、npm、Git 本地版本 | [`screenshots/S1-env-versions.png`](screenshots/S1-env-versions.png) |
| S2 | 本地仓库路径、远端地址、分支与提交编号校验 | [`screenshots/S2-clone-verify.png`](screenshots/S2-clone-verify.png) |
| S3a | 根 `package.json` 的 `engines.node` 版本要求 | [`screenshots/S3a-package-engines.png`](screenshots/S3a-package-engines.png) |
| S3b | 根 `package.json` 的 `scripts.build` 与子包串联命令 | [`screenshots/S3b-package-scripts-build.png`](screenshots/S3b-package-scripts-build.png) |
| S4 | `npm install --ignore-scripts` 安装结果与警告辨析 | [`screenshots/S4-npm-install.png`](screenshots/S4-npm-install.png) |
| S5a | `npm run build` 末尾构建输出（`Built packages\coding-agent\dist\bundle (84 files, 9.3 MiB)`） | [`screenshots/S5a-build-complete.jpg`](screenshots/S5a-build-complete.jpg) |
| S5b | 编译产物入口校验（`Test-Path` 为 `True`、`--version` 输出 `1.5.2`） | [`screenshots/S5b-dist-verify.png`](screenshots/S5b-dist-verify.png) |
| S6a | `.\pi-test.bat --version` 与 `.\pi-test.bat` 源码启动 | [`screenshots/S6a-pi-test-launch.png`](screenshots/S6a-pi-test-launch.png) |
| S6b | 本地源码版 Pi 交互界面与上下文/扩展/模型状态栏就绪 | [`screenshots/S6b-pi-tui-ready.png`](screenshots/S6b-pi-tui-ready.png) |
| S6c | 本地源码会话提问与模型回复（`qwen3.8-max • medium`） | [`screenshots/S6c-pi-conversation.png`](screenshots/S6c-pi-conversation.png) |
| 排错 | 在 CMD 误执行 PowerShell 命令 `Get-Location` 的报错截图 | [`screenshots/troubleshoot-cmd-get-location.png`](screenshots/troubleshoot-cmd-get-location.png) |

---

## 任务一：实验准备——检查和安装开发工具（S1）

在 PowerShell 中逐条核对当前开发工具版本：

```powershell
node --version
npm --version
git --version
```

实测环境结果：

| 工具 | 实际版本 | 是否满足要求 |
| --- | --- | --- |
| Node.js | `v26.13.1` | 满足根 `package.json` 中 `engines.node >=22.19.0` 的要求 |
| npm | `11.20.0` | 随 Node.js 附带，可正常执行 workspaces 安装与脚本 |
| Git for Windows | `git version 2.56.1.windows.1` | 可正常管理与校验源码仓库 |

![S1 开发工具环境版本检查](screenshots/S1-env-versions.png)

---

## 任务二：下载课程仓库源码与来源校验（S2）

沿用实践课 2 从小组组织仓库克隆的本地源码目录 `D:\pi-hunnu-2026`（纯英文路径，避免嵌套在个人作业仓库下），在 PowerShell 中执行校验命令：

```powershell
Set-Location D:\pi-hunnu-2026
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

核对结果：
- 当前路径：`D:\pi-hunnu-2026`
- 远端 `origin`：`https://github.com/WeLikeVibeCoding/pi-hunnu-2026.git`（fetch / push 均指向小组组织仓库）
- 当前分支：`main`
- 完整提交编号：`c3cc91632d0a1950fb122605b190233f2aa0006e`
- 工作区状态：干净

![S2 本地源码来源与版本校验](screenshots/S2-clone-verify.png)

---

## 任务三：阅读配置，确认安装与编译的依据（S3a / S3b）

打开仓库根目录 `package.json` 与 `packages/coding-agent/package.json` 等配置后，核对结果如下：

1. **Node.js 版本要求在哪里？**
   - 来自仓库根目录 `package.json`（第 69–71 行）的 `"engines"` 字段，明确声明 `"node": ">=22.19.0"`；本机为 `v26.13.1`，高于最低要求。
   - 同时需要注意：`engines.node` 是根项目声明的最低门槛，而 workspaces 下某些第三方包或开发依赖可能声明更高的引擎约束，因此需要结合安装日志核对是否触发 `EBADENGINE`。
2. **`npm run build` 实际从哪里读取命令？**
   - 运行 `npm run build` 时，npm 首先读取**当前目录根 `package.json` 中的 `"scripts"."build"`**（第 15 行）。
   - 该命令通过 `&&` 依次切换进入 11 个子包目录（`telemetry` → `schema` → `chord` → `tui` → `codemode` → `mcp` → `ai` → `durable` → `env` → `agent` → `coding-agent`），并分别读取**每个子包自身 `package.json` 里的 `"scripts"."build"`** 执行具体任务（`tsc -p tsconfig.build.json`、AI 模型目录生成与校验、`coding-agent` 静态资源复制与 `esbuild` 打包）。`&&` 保证只有前一个子包构建成功（退出码为 0）才会继续下一个。

![S3a 根 package.json engines.node](screenshots/S3a-package-engines.png)

![S3b 根 package.json scripts.build](screenshots/S3b-package-scripts-build.png)

---

## 任务四：安装项目依赖（S4）

在包含根 `package.json` 的 `D:\pi-hunnu-2026` 根目录执行：

```powershell
npm install --ignore-scripts
```

终端输出显示共安装 **`added 333 packages in 1m`**，未出现阻断安装或编译的 `npm error`（错误）。

- **命令作用**：根据根 `package.json` 与 `package-lock.json` 一次性解析并安装整个 npm workspaces 的依赖树，建立 `node_modules` 并把 `packages/*` 本地子包互相链接起来（包含 `typescript`、`esbuild`、`vitest` 等编译与测试工具）。
- **`--ignore-scripts` 的含义**：跳过依赖安装过程中自动触发的包生命周期脚本（如 `prepare` / `postinstall`），避免潜在脚本阻塞或环境副作用；它不影响后续手动运行 `npm run build`。
- **为何不覆盖全局 `pi`**：命令中没有使用 `-g`，所有依赖只安装在 `D:\pi-hunnu-2026\node_modules` 中，不会修改第一次实践课全局安装的 `pi` 命令。
- **安装警告辨析**：截图中出现的两条 `npm warn deprecated`（`prebuild-install@7.1.3`、`node-domexception@1.0.0`）仅表示部分传递依赖上游已标记弃用，属于非致命警告而非安装失败；按实验要求不盲目执行 `npm audit fix --force`，以免破坏 `package-lock.json` 锁定的依赖版本。

![S4 依赖安装结果](screenshots/S4-npm-install.png)

---

## 任务五：本地编译与构建产物验证（S5a / S5b）

### 1. 执行根构建与检查产物

在 `D:\pi-hunnu-2026` 根目录执行首次完整构建：

```powershell
npm run build
```

构建依次完成全部 11 个工作区子包的编译，最终输出：

```text
> @earendil-works/pi-coding-agent@1.5.2 build
> npm run build:unbundled && node ../../scripts/build-coding-agent-bundle.mjs
...
Built packages\coding-agent\dist\bundle (84 files, 9.3 MiB)
```

核对磁盘产物：11 个构建子包（`telemetry`、`schema`、`chord`、`tui`、`codemode`、`mcp`、`ai`、`durable`、`env`、`agent`、`coding-agent`）均已生成 `dist/` 目录（不参与根 `build` 的 `evals` 无 `dist/`），其中 `packages/coding-agent/dist/bundle/` 共包含 **84 个文件（9.3 MiB）**。

![S5a 编译完成最后一段输出](screenshots/S5a-build-complete.jpg)

### 2. 验证本地 CLI 编译产物入口

随后执行检查命令验证 `packages/coding-agent/package.json` 中 `"bin": { "pi": "dist/bundle/cli.js" }` 对应的编译产物入口：

```powershell
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

实测第一条返回 `True`，第二条返回当前源码对应版本号 **`1.5.2`**。

![S5b 入口文件与版本号验证](screenshots/S5b-dist-verify.png)

> **关于 `src` 与 `dist` 及后续重新构建**：
> - `src/` 存放原始 TypeScript 源码，是开发修改的唯一入口；`dist/` 存放编译和打包后的产物，再次构建会被覆盖，不应直接手改 `dist/`。
> - 首次运行 `npm run build` 会联网执行 `packages/ai` 的 `generate-models` 拉取并生成模型目录配置数据（非大模型权重）；后续本地模型数据有效时，可使用 `npm run build:offline` 跳过联网生成步骤以加快重编。

---

## 任务六：启动本地源码版本并完成一次会话（S6a / S6b / S6c）

### 1. 验证源码入口并启动交互界面

在仓库根目录执行源码入口脚本：

```powershell
.\pi-test.bat --version
.\pi-test.bat
```

`.\pi-test.bat --version` 正常输出 `1.5.2`；随后 `.\pi-test.bat` 成功启动本地源码版 Pi `v1.5.2` 交互界面，加载当前仓库根目录上下文 `[Context] AGENTS.md`、本地技能 `[Skills]`、提示词 `[Prompts]` 及扩展 `[Extensions]`，底部状态栏显示当前工作目录 `D:\pi-hunnu-2026 (main)` 与模型 `qwen3.8-max • medium`。

![S6a 源码入口启动](screenshots/S6a-pi-test-launch.png)

![S6b 本地 Pi 交互界面就绪](screenshots/S6b-pi-tui-ready.png)

### 2. 完成一次真实对话验证

在本地源码版 Pi 中发送问题：

```text
请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。
```

模型（`qwen3.8-max • medium`）正常返回回答（共耗时 `4.4s`，输出 `68` tokens，吞吐 `15.4 tok/s`）：

> 源码是人编写、用于维护的原始程序文本（如 `src/*.ts`），编译产物是编译器由源码生成、用于运行或分发的机器可读输出（如 `dist/*.js`），可由源码重新生成而不需手工修改。

![S6c 提问与模型回复](screenshots/S6c-pi-conversation.png)

### 3. 机制与使用场景说明

1. **本次如何确保运行的是本地源码（而不是全局安装版或旧 `dist`）？**
   - `.\pi-test.bat` 调用根目录 `pi-test.ps1`，其核心启动命令为：
     `node --import <source-resolver.ts 的 file URL> <D:\pi-hunnu-2026\packages\coding-agent\src\cli.ts>`。
   - 预加载的 `packages/coding-agent/src/experimental/source-resolver.ts` 通过 `node:module` 的 `registerHooks` 读取根 `tsconfig.json` 中的 `compilerOptions.paths`，在运行时直接把所有 `@earendil-works/*` 包名解析映射到 `D:\pi-hunnu-2026\packages\*\src\*.ts` 源码，结合 Node 原生 TypeScript 类型剥离能力直接运行 `.ts` 源码，既不会调用第一次实践课全局安装的 `pi.cmd`，也不会静默回落到 `dist/` 产物。
   - 启动后未重新 `/login` 即可直接对话，是因为本地源码版与全局 Pi 共用了用户目录 `~/.pi/agent` 中的模型与凭据配置，这只代表配置复用，运行的代码主体仍完全来自 `D:\pi-hunnu-2026\packages/*/src/`。
2. **源码入口与 `dist/bundle/cli.js` 入口分别适合什么场景？**
   - **源码入口（`.\pi-test.bat`）**：适合**日常开发与调试阶段**。修改任意子包 `src/` 下的 `.ts` 文件后无需重新执行完整的 `npm run build` 即可立刻验证改动，配合源码解析器还能杜绝引用到过期 `dist` 文件的问题。
   - **编译产物入口（`node .\packages\coding-agent\dist\bundle\cli.js`）**：适合**构建验收、发布前集成测试与实际分发运行**。它运行的是经过 `tsc` 完整类型编译和 `esbuild` 打包、包含静态资源与懒加载 chunk 的最终交付形态（启用了 Node compile cache），可用于确认打包配置、资源路径和 `bin` 入口是否完好。

---

## 遇到的困难与解决过程

1. **在 CMD 窗口误执行 PowerShell 命令 `Get-Location` 报错**
   - **现象**：打开终端后在 `D:\pi-hunnu-2026>` 下直接输入 `Get-Location`，终端报错 `'Get-Location' is not recognized as an internal or external command, operable program or batch file.`。
   - **原因**：提示符为 `D:\pi-hunnu-2026>` 说明当前是 Windows 传统 **CMD（命令提示符）**，而 `Get-Location` 是 **PowerShell** 命令，CMD 下无法识别（CMD 查看当前路径的命令是不带参数的 `cd`）。
   - **解决方式**：切换为 Windows PowerShell（提示符变为 `PS D:\pi-hunnu-2026>`）后重新执行 5 条校验命令，全部正常输出（见图 `S2`）。

   ![CMD 执行 Get-Location 报错](screenshots/troubleshoot-cmd-get-location.png)

2. **首次直连 GitHub HTTPS 克隆仓库时网络连接重置与超时**
   - **现象**：从小组仓库执行 `git clone --branch main https://github.com/WeLikeVibeCoding/pi-hunnu-2026.git D:\pi-hunnu-2026` 时，首次报错 `fatal: unable to access '...': Recv failure: Connection was reset`，重试时一直卡在无进度状态。
   - **原因**：直连 GitHub HTTPS 443 端口链路不稳定，而本机代理客户端监听在 `127.0.0.1:7890`，全局 Git 配置中未设置代理。
   - **解决方式**：清理未完成克隆的 `.git` 残留目录后，在单次命令中临时传入 `-c http.proxy=http://127.0.0.1:7890 -c https.proxy=http://127.0.0.1:7890` 完成克隆（共拉取 4613 个文件），不修改全局 Git 配置，同时保持本地 `origin` 为规范的 `https://` 地址。

3. **依赖安装阶段出现 `npm warn deprecated` 警告的处理**
   - **现象**：执行 `npm install --ignore-scripts` 时出现两条 `npm warn deprecated`（`prebuild-install@7.1.3` 与 `node-domexception@1.0.0`）。
   - **原因与处理**：安装末尾输出 `added 333 packages in 1m` 且无 `npm error`，这两条只是传递依赖包的弃用提示，不影响编译和运行；按作业要求未运行 `npm audit fix --force`，以免改变 `package-lock.json` 锁定的依赖版本，随后直接执行 `npm run build` 顺利完成全部 11 个包构建。
