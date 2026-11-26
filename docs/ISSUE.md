# 实践课1： Pi Agent安装与使用 luoweicheng

## 基本信息

| 项目 | 内容 |
| --- | --- |
| 姓名拼音 | **luoweicheng** |
| 姓名 | 罗伟城 |
| GitHub 登录名 | [xiangsi-max](https://github.com/xiangsi-max) |

## 仓库地址

https://github.com/xiangsi-max/pi-agent-practice

> 完整报告见该仓库的 [README.md](https://github.com/xiangsi-max/pi-agent-practice/blob/main/README.md)，
> 截图见 [docs/screenshots](https://github.com/xiangsi-max/pi-agent-practice/tree/main/docs/screenshots)，
> 早期终端实测日志存档见 [docs/logs](https://github.com/xiangsi-max/pi-agent-practice/tree/main/docs/logs)。

## 完成情况总览

| 任务 | 要求 | 状态 | 证据 |
| --- | --- | --- | --- |
| 一 | 本地安装并启动 Pi | ✅ | `S1` ｜ `docs/logs/task1-install-and-version.log` |
| 二 | 配置模型 + 最简单会话 | ✅ | `S2` ｜ `docs/logs/task2-model-and-session.log` |
| 三 | 切换模型 + 思考级别 | ✅ | `S3a / S3b`（结合 `S1 / S2` 模型切换前后状态） ｜ `docs/logs/task3-model-and-thinking.log` |
| 四 | @ 引用代码 + 粘贴小图片 | ✅ | `S4a / S4b`、`S5a / S5b`（Alt+V 剪贴板粘贴） ｜ `docs/logs/task4a-*.log`、`task4b-*.log` |
| 五 | 安装并试用一个插件 | ✅ | `S6a / S6b / S6c` ｜ `docs/logs/task5-*.log` |
| 六 | PPT Skill（选做） | ✅ 已完成 | `S7`、`S8` ｜ `pi-test/skills/pptx/SOURCE.md`、`docs/logs/task6-skill.log` |

## 环境信息

- 操作系统：Windows（PowerShell）
- Node.js：v26.13.1 ／ npm：11.20.0
- **Pi：1.5.2**（安装路径 `C:\Users\20349\.pi\agent\bin\pi.cmd`）
- 模型提供商：
  - `qwen-token-plan-cn`（阿里云百炼兼容端点，使用 `qwen3.8-max` 与 `deepseek-v4.1-flash-1017`）——本次实机截图使用
  - 通过 `~\.pi\agent\models.json` 将 `qwen-token-plan-cn` 的 `baseUrl` 指向 `https://dashscope.aliyuncs.com/compatible-mode/v1`（不含密钥，未收入仓库）
  - 早期 CLI 实测日志亦验证过 DeepSeek provider（`deepseek-flash`、`deepseek-v4-pro`）

## 各任务说明

### 任务一 安装并启动（S1）

```powershell
powershell -c "irm https://pi.dev/install.ps1 | iex"
```

安装完成输出 `Managed Pi install complete`，`pi --version` 返回 `1.5.2`。
实机截图 `S1` 显示 Pi `v1.5.2` 已在 `D:\Github course (main)` 成功启动，底部状态栏显示当前模型 `qwen3.8-max • medium`。

> 遇到的问题：本机 PowerShell 执行策略为 `Restricted`，直接运行 `pi` 会提示
> `因为在此系统上禁止运行脚本`。改为调用 `pi.cmd`，或执行
> `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` 后恢复正常。

### 任务二 配置模型并完成会话（S2）

采用 **API Key** 方式，在 Pi 中通过 `/login qwen-token-plan-cn` 配置阿里云百炼 API Key，并在 `models.json` 指向国内兼容端点。
实机截图 `S2` 显示：上半部分核对默认配置为 `qwen-token-plan-cn` / `qwen3.8-max`，随后发送 `hello` 并正常收到模型回复，底部状态栏显示当前模型 `deepseek-v4.1-flash-1017 • max`。

### 任务三 切换模型与思考级别（S3a / S3b）

- **模型切换**：实机截图显示从 `qwen3.8-max`（`S1` 状态栏及 `S2` 上半部分默认配置）切换为 `deepseek-v4.1-flash-1017`（`S2` 底部状态栏，且切换后发送 `hello` 正常收到回复）；早期 `deepseek-flash` / `deepseek-v4-pro` 的 CLI 切换也均正常返回。
- **思考级别切换**：交互界面中实机切换并截取了切换前后状态：
  - `S3a`：`Thinking level: low`
  - `S3b`：`Thinking level: max`
  - 早期亦通过 Pi 会话文件 `~\.pi\agent\sessions\<项目>\*.jsonl` 中的 `thinking_level_change` 与 `thinkingLevel` 字段验证 `off / low / high` 真实落盘生效。

**选择说明**：简单问题（解释名词、算术）用 `deepseek-v4.1-flash-1017` + `low/medium`，响应快且省额度；多文件重构、复杂排错用 `qwen3.8-max` + `high/max`，推理更稳健。由于较高思考级别会增加等待与用量，日常默认保持 `medium`。

### 任务四 引用代码并粘贴小图片（S4a / S4b、S5a / S5b）

- **A. @ 引用代码文件（S4a / S4b）**：在 `D:\Github course\pi-test` 中用 `@hello.py` 提问「请解释 @hello.py 的功能，说明运行后输出什么。只解释，不修改文件。」Pi 调用 `read D:/Github course/pi-test/hello.py:1-100`，逐行解释 `add(a, b)` 与 `print(add(2, 3))`，正确给出输出 `5`，并确认未修改文件（两张连续截图 `S4a` / `S4b` 完整展示全过程）。
- **B. 粘贴小图片（S5a / S5b）**：使用自制 200×200 测试图（[`pi-test/seven.png`](../pi-test/seven.png)，白底蓝色方块 + 白色数字 `7`）。将图片内容截取到剪贴板后在 Pi 输入区按 **Alt+V**，生成临时附件路径 `C:\Users\20349\AppData\Local\Temp\pi-clipboard-1ff2650a-f799-4456-b691-640348fe5b4c.png`，随后附加提示词「请描述图片中的颜色、形状和数字」。模型执行 `read` 读取附件后准确识别出 `#1177CC` 亮蓝色正方形、白色数字 `"7"`、白色背景及 `"seven.png"` 标签（由 `S5a` / `S5b` 两张截图完整记录）。

### 任务五 安装并试用插件（S6a / S6b / S6c）

- 已安装插件与技能：**`pi-web-access`**、**`billion-context`**（来自 https://pi.dev/packages ）及 **`find-skills`**；
- **重启后加载（S6a）**：重启 Pi 后在启动界面清晰显示 `[Extensions]` 中的 `billion-context:dist/agent/billion-context.js, pi-web-access:dist` 与 `[Skills]` 中的 `find-skills, hindsight-coding-agent`；
- **技能调用（S6b）**：实机截图中显式触发 `[skill] find-skills (ctrl+o to expand)` 并提问「帮我找一个做ppt的插件」；
- **联网功能实测（S6c）**：调用 `pi-web-access` 的 `fetch_content` 工具（界面渲染为 `fetch https://example.com`，`response id: mwx8ve444itu4c`），在 `readable` 模式失败后自动改用 `mode: raw` 获取 HTML 原文（577 chars），准确返回 `页面标题：Example Domain`（与 `docs/logs/task5-plugin.log` 一致）。

### 任务六 PPT Skill（选做，已完成，S7 / S8）

- **源 commit 记录**：`anthropics/skills` 的 `skills/pptx`，commit **`e4bb5d960d87126ff3b3a8af1a104b7db67560ba`**（`2026-11-16 09:22:47 -0500`，`Update docx, pptx and xlsx skills: zipfile unpack, zip -y, validate.py and soffice.py fixes (#2221)`），记录于 `pi-test/skills/pptx/SOURCE.md`；
- **目录结构（S7）**：安装到 `D:\Github course\pi-test\skills\pptx`（共 59 个文件），资源管理器地址栏清晰显示完整路径及 `scripts/`、`LICENSE.txt`、`SKILL.md`、`SOURCE.md`；
- **启动发现与调用（S8）**：在 `D:\Github course\pi-test\skills\pptx` 启动 Pi 后返回 `Skill 说明：pptx`，完整说明名称 `pptx`、用途及目录路径；
- **PPT 生成与校验**：在 `study/`（含 `.pi/skills/pptx` 副本，58 个文件）补齐 `pptxgenjs` 与 `python-pptx` 后生成两页演示文稿 `study/pi-agent-report.pptx`，Skill 自带 `validate.py` 校验输出 `All validations PASSED!`，并用 PowerPoint 打开导出两页图片确认显示正常。

### 关于截图

`docs/screenshots/` 中的全部 13 张截图（`S1`、`S2`、`S3a/S3b`、`S4a/S4b`、`S5a/S5b`、`S6a/S6b/S6c`、`S7`、`S8`）均为本次在本机 Windows 终端与资源管理器中实际操作获得的**人工实机截图**；部分包含长输出或前后状态对比的任务使用多张截图组合证明。早期命令行实测日志保留在 `docs/logs/` 中作为补充佐证。

## 未提交的敏感信息

- 未提交 `auth.json`、`models.json`
- 未提交任何 API Key、授权回调链接
- 报告中密钥一律以 `<你的密钥>` 占位
