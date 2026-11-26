# 实践课1：Pi Agent 安装与基础使用

> 姓名拼音：**luoweicheng** ｜ GitHub 登录名：**xiangsi-max** ｜ 完成日期：2026-11-16（2026-11-25 更新人工实机截图）
> 作业文档：https://github.com/hunnuOpenSourceSoftware2026/assignments/blob/main/practice/01-Pi-Agent-start.md

本仓库记录本次实践课的全部操作过程与可核验证据。所有任务均在本机真实执行，[`docs/screenshots/`](docs/screenshots/) 中全部 13 张截图均为 Windows 终端与资源管理器中的**人工实机截图**；早期命令行实测日志另存于 [`docs/logs/`](docs/logs/) 供交叉核对。

## 环境

| 项目 | 版本 / 值 |
| --- | --- |
| 操作系统 | Windows（PowerShell） |
| Node.js | v26.13.1 |
| npm | 11.20.0 |
| Pi | **1.5.2** |
| 安装路径 | `C:\Users\20349\.pi\agent\bin\pi.cmd` |
| 模型提供商 | `qwen-token-plan-cn`（阿里云百炼兼容端点，使用 `qwen3.8-max`、`deepseek-v4.1-flash-1017`；早期日志亦验证过 DeepSeek） |

## 截图索引 S1–S8（共 13 张人工实机截图）

全部截图位于 [`docs/screenshots/`](docs/screenshots/)，均为本机实际交互过程的人工截图。对于需要对比前后状态（`S3a/S3b`、`S6a/S6b/S6c`）或完整呈现较长回复（`S4a/S4b`、`S5a/S5b`）的任务，分别采用多张截图组合展示：

| 截图 | 对应任务 | 文件 |
| --- | --- | --- |
| S1 | 安装与启动（Pi v1.5.2、工作目录与初始模型） | [`S1-安装与启动.png`](docs/screenshots/S1-安装与启动.png) |
| S2 | 配置模型与基础会话（`qwen-token-plan-cn`、`hello` 回复） | [`S2-配置模型与会话.png`](docs/screenshots/S2-配置模型与会话.png) |
| **S3a** | **思考级别切换：`Thinking level: low`** | [`S3a-思考级别切换-low.png`](docs/screenshots/S3a-思考级别切换-low.png) |
| **S3b** | **思考级别切换：`Thinking level: max`** | [`S3b-思考级别切换-max.png`](docs/screenshots/S3b-思考级别切换-max.png) |
| **S4a** | **@ 引用代码文件（上：`@hello.py` 提问与 `read` 读取）** | [`S4a-引用代码文件-上.png`](docs/screenshots/S4a-引用代码文件-上.png) |
| **S4b** | **@ 引用代码文件（下：逐行解释与输出 `5`）** | [`S4b-引用代码文件-下.png`](docs/screenshots/S4b-引用代码文件-下.png) |
| **S5a** | **Alt+V 粘贴图片识别（上：临时附件路径与 `read`）** | [`S5a-粘贴图片识别-上.png`](docs/screenshots/S5a-粘贴图片识别-上.png) |
| **S5b** | **Alt+V 粘贴图片识别（下：颜色、形状与数字 `7` 完整回复）** | [`S5b-粘贴图片识别-下.png`](docs/screenshots/S5b-粘贴图片识别-下.png) |
| **S6a** | **重启后 `[Extensions]` 与 `[Skills]` 加载界面** | [`S6a-插件加载Extensions.png`](docs/screenshots/S6a-插件加载Extensions.png) |
| **S6b** | **技能调用试用（`[skill] find-skills`）** | [`S6b-插件调用试用.png`](docs/screenshots/S6b-插件调用试用.png) |
| **S6c** | **`pi-web-access` 联网抓取 `example.com` 实测结果** | [`S6c-插件调用-pi-web-access.jpg`](docs/screenshots/S6c-插件调用-pi-web-access.jpg) |
| S7 | Skill 目录结构（`D:\Github course\pi-test\skills\pptx`） | [`S7-Skill目录结构.png`](docs/screenshots/S7-Skill目录结构.png) |
| S8 | Skill 调用与回复（`pptx` 名称、用途与所在目录） | [`S8-Skill调用回复.png`](docs/screenshots/S8-Skill调用回复.png) |

> 模型切换前后对比：切换前为 `S1` 中的 **`qwen3.8-max • medium`**（以及 `S2` 上半部分 `settings.json` 默认配置），切换后为 `S2` 底部状态栏中的 **`deepseek-v4.1-flash-1017 • max`**，并已实际发送 `hello` 收到回复。

---

## 任务一 本地安装并启动（截图 S1）

按官方 README 给出的 Windows 命令执行安装：

```powershell
powershell -c "irm https://pi.dev/install.ps1 | iex"
```

安装器自动完成「下载 managed 发行版 → 校验 → 激活」三个阶段，输出 `Managed Pi install complete`，
并把 `C:\Users\20349\.pi\agent\bin` 加入用户 PATH。

在项目目录启动 `pi` 后，实机截图 **S1** 清晰展示了：
- 客户端版本：**`v1.5.2`**
- 当前工作目录：**`D:\Github course (main)`**
- 已发现与加载的 `[Skills]` / `[Extensions]`
- 底部状态栏当前模型与思考级别：**`qwen3.8-max • medium`**

补充命令行证据日志：[`docs/logs/task1-install-and-version.log`](docs/logs/task1-install-and-version.log)

```text
## pi --version
1.5.2

## 启动工作目录
Get-Location: D:\Github course

## 运行时版本
node v26.13.1
npm  11.20.0
```

> **补充说明（真实遇到的坑）**：本机 PowerShell 执行策略为 `Restricted`，直接运行 `pi` 会报
> `因为在此系统上禁止运行脚本`，因为 `pi.ps1` 是脚本文件。解决办法是调用 `pi.cmd`，或为当前用户放开策略：
>
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
> ```
>
> 这属于环境问题，不是安装失败。

![S1 安装与启动](docs/screenshots/S1-安装与启动.png)

---

## 任务二 配置模型并完成一次会话（截图 S2）

采用 **API Key** 方式，在 Pi 中通过 `/login qwen-token-plan-cn` 配置阿里云百炼国内版 API Key（本地凭据保存于 `~\.pi\agent\auth.json`，并通过 `~\.pi\agent\models.json` 将 `qwen-token-plan-cn` 的 `baseUrl` 指向 `https://dashscope.aliyuncs.com/compatible-mode/v1`）。

实机交互截图 **S2** 显示：
- 上半部分模型核对 `~\.pi\agent\settings.json` 中的默认配置为 `"defaultProvider": "qwen-token-plan-cn"`、`"defaultModel": "qwen3.8-max"`；
- 接着发出提示词 **`hello`**，模型正常返回 **`Hello! 👋`** 及文件工具状态说明；
- 底部状态栏显示当前工作目录 `D:\Github course (main)`、上下文用量与当前模型信息 **`deepseek-v4.1-flash-1017 • max`**。

早期 DeepSeek API（通过 `$env:DEEPSEEK_API_KEY` 注入）的 CLI 会话日志另存于 [`docs/logs/task2-model-and-session.log`](docs/logs/task2-model-and-session.log)：

```text
provider  model            context  max-out  thinking  images
deepseek  deepseek-flash   1M       384K     yes       yes
deepseek  deepseek-v4-pro  1M       384K     yes       no
```

> 本次未提交 `auth.json`、`models.json`、授权回调链接或任何完整密钥。

![S2 配置模型与会话](docs/screenshots/S2-配置模型与会话.png)

---

## 任务三 切换模型与模型思考级别（截图 S3a / S3b）

### 3.1 切换模型

在实机交互会话中完成了可用模型的切换与实际对话验证（结合 **S1** 与 **S2** 底部状态栏及配置核查）：

| 阶段 | 模型 | 验证截图 / 说明 |
| --- | --- | --- |
| 切换前 | `qwen3.8-max` | **S1** 底部状态栏显示 `qwen3.8-max • medium`；**S2** 上半部分确认默认配置为 `qwen-token-plan-cn` / `qwen3.8-max` |
| 切换后 | `deepseek-v4.1-flash-1017` | **S2** 切换后发送 `hello` 并正常收到回复，底部状态栏更新为 `deepseek-v4.1-flash-1017 • max` |

早期通过 `--model` 在 `deepseek-flash` 与 `deepseek-v4-pro` 之间切换回答「请用一句话解释持续集成」的 CLI 实测也均正常返回（日志见 [`docs/logs/task3-model-and-thinking.log`](docs/logs/task3-model-and-thinking.log)），证明切换是真正生效的，而不是仅打开选择器。

### 3.2 切换思考级别

通过 `Shift+Tab` / `/thinking` 在交互界面中切换思考级别，分别截取切换前后状态 **S3a** 与 **S3b**：
- 切换前（**S3a**）：提示 **`Thinking level: low`**
- 切换后（**S3b**）：提示 **`Thinking level: max`**

![S3a 思考级别切换：low](docs/screenshots/S3a-思考级别切换-low.png)

![S3b 思考级别切换：max](docs/screenshots/S3b-思考级别切换-max.png)

此外，为验证思考级别确实被 Pi 写入底层配置而不仅是界面提示，早前还核查了会话文件 `~\.pi\agent\sessions\--D--Github course-pi-test--\*.jsonl` 中的 `thinking_level_change` 条目与 assistant 消息的 `thinkingLevel` 字段（见 [`docs/logs/task3-model-and-thinking.log`](docs/logs/task3-model-and-thinking.log)）：

```text
请求级别   Pi记录级别   模型              回答
--------   ----------   ---------------   ------------------------------------------
off        off          deepseek-flash    持续集成（CI）是指开发者频繁地把代码合并到共享主干……
low        low          deepseek-flash    持续集成（CI）是一种开发实践：开发者频繁把代码合并到主干……
high       high         deepseek-flash    持续集成（CI）是指开发者频繁地把代码合并到共享主干……
```

> **踩坑记录**：最初尝试用 `pi --mode json` 直接读 `thinkingLevel`，但实测 `message_end` / `turn_end` 事件的 `message` 对象里并没有这个字段，真正的落点在**会话文件**里。

**注意**：`thinkingLevel` 是模型推理设置，不是更换模型，也不是显示或隐藏思考文本。

### 3.3 我的选择与理由

- **简单问题**（如解释名词、日常问答、单文件小修改）：用 **`deepseek-v4.1-flash-1017`**（或 `deepseek-flash`）配合 **`low` / `medium`**。响应快、成本低，这类任务不需要很长的推理链。
- **需要深度推理的任务**（多文件重构、架构设计、排查复杂 bug）：用 **`qwen3.8-max`**（或 `deepseek-v4-pro`）配合 **`high` / `max`**。更长的推理链能减少「表面正确但漏掉边界条件」的失误。
- **日常折中**：较高思考级别并不保证每次答案都更好，且会明显增加等待时间和 token 消耗，因此平时默认保留 **`medium`**（如 S1/S4/S5/S8 状态栏所示）。

---

## 任务四 引用代码并粘贴小图片（截图 S4a / S4b、S5a / S5b）

### A 使用 @ 引用代码文件

在 `pi-test` 目录创建 [`pi-test/hello.py`](pi-test/hello.py)：

```python
def add(a, b):
    return a + b

print(add(2, 3))
```

在 `D:\Github course\pi-test` 启动 Pi（`qwen3.8-max • medium`），使用 `@hello.py` 引用该文件并发送提示词：

```text
@hello.py 请解释 @hello.py 的功能，说明运行后输出什么。只解释，不修改文件。
```

由于回复较长，分 **S4a**（上：提问、`read D:/Github course/pi-test/hello.py:1-100` 与代码结构）与 **S4b**（下：逐行说明、输出 `5` 与补充说明）两张实机截图完整记录：
- 模型先读取 `D:/Github course/pi-test/hello.py:1-100`，准确解释了 `add(a, b)` 与 `print(add(2, 3))`；
- 给出运行后输出 **`5`**；
- 说明了文件开头存在 UTF-8 BOM（`\ufeff`）及未修改原文件。

![S4a 引用代码文件（上：@hello.py 提问与读取）](docs/screenshots/S4a-引用代码文件-上.png)

![S4b 引用代码文件（下：逐行解释与输出 5）](docs/screenshots/S4b-引用代码文件-下.png)

补充命令行对照日志：[`docs/logs/task4a-at-file-reference.log`](docs/logs/task4a-at-file-reference.log)

> **踩坑记录**：如果写成 `pi --print "@hello.py 请解释..."`（把 `@文件` 和提示词放进同一个参数字符串），Pi 会把整串当成文件名报错；在 CLI 传参时须让 `@文件` 单独占一个参数。

### B 粘贴小图片并测试

制作了一张 **200×200** 的测试图：白色背景 + 蓝色方块 + 白色数字 `7`（原图见 [`pi-test/seven.png`](pi-test/seven.png)，便于对照识别结果）。

在 `D:\Github course\pi-test` 中使用支持视觉输入的模型 **`qwen3.8-max • medium`**，先将图片内容截取到 Windows 剪贴板（而非复制文件路径），再在 Pi 输入区按 **`Alt+V`** 粘贴图片内容并输入提示词：

```text
C:\Users\20349\AppData\Local\Temp\pi-clipboard-1ff2650a-f799-4456-b691-640348fe5b4c.png 请描述图片中的颜色、形状和数字
```

Pi 将剪贴板位图写入临时路径 `pi-clipboard-<uuid>.png` 作为图片附件提示，随后调用 `read ~\AppData\Local\Temp\pi-clipboard-1ff2650a-f799-4456-b691-640348fe5b4c.png:1-10` 读取图像并给出完整识别（分 **S5a** 与 **S5b** 两张实机截图展示）：
- **颜色**：主体为亮蓝色（接近 `#1177CC`）正方形色块，正方形内部为白色数字，背景为白色/浅灰白色；
- **形状**：中心为一个蓝色填充的正方形；
- **数字**：蓝色正方形中央是一个白色的阿拉伯数字 **`"7"`**（并识别出卡片预览下方标注的文件名 `"seven.png"`）。

原始输入测试图片（用于对照核对）：

![任务 4B 的输入图片：白底蓝色方块 + 白色数字 7](pi-test/seven.png)

![S5a 粘贴图片识别（上：附件路径与读取）](docs/screenshots/S5a-粘贴图片识别-上.png)

![S5b 粘贴图片识别（下：颜色形状数字完整回复）](docs/screenshots/S5b-粘贴图片识别-下.png)

补充历史剪贴板采集与 `@文件` 对照日志：
[`docs/logs/task4b-clipboard.log`](docs/logs/task4b-clipboard.log)、
[`docs/logs/task4b-image-input.log`](docs/logs/task4b-image-input.log)。

---

## 任务五 安装并使用一个插件（截图 S6a / S6b / S6c）

### 5.1 选型与安装

从 https://pi.dev/packages 安装了联网插件 **`pi-web-access`**（以及长上下文插件 **`billion-context`**），并配置了 **`find-skills`** 技能：

| 项目 | 内容 |
| --- | --- |
| 插件名称 | **pi-web-access** / **billion-context** |
| 来源 | https://pi.dev/packages ｜ npm：`pi-web-access`、`billion-context` |
| 安装命令 | `pi install npm:pi-web-access` |
| 作用 | `pi-web-access` 提供网页搜索与 URL 内容抓取；`billion-context` 提供大上下文扩展；`find-skills` 用于发现与检索可用 Skill/插件 |

安装记录于 `~\.pi\agent\settings.json`，本地 CLI 安装与 `fetch_content` 抓取 `https://example.com`（返回 **Example Domain**）的完整日志见 [`docs/logs/task5-plugin.log`](docs/logs/task5-plugin.log) 与 [`docs/logs/task5-extension-loaded.log`](docs/logs/task5-extension-loaded.log)。

### 5.2 重启后加载与调用试用

完全退出原会话后重新启动 Pi，实机截图 **S6a** 显示启动界面的 **`[Extensions]`** 与 **`[Skills]`** 区域已实际加载对应插件与技能：

```text
[Skills]
  find-skills, hindsight-coding-agent

[Extensions]
  billion-context:dist/agent/billion-context.js, pi-web-access:dist
```

接着在交互界面中进行了两项实机调用验证：
- **技能触发（S6b）**：显式触发 **`[skill] find-skills (ctrl+o to expand)`** 并发送需求 **`帮我找一个做ppt的插件`**；
- **插件联网抓取（S6c）**：调用 `pi-web-access` 插件的 `fetch_content` 工具抓取 `https://example.com`（TUI 界面渲染为 `fetch https://example.com`，`response id: mwx8ve444itu4c`），插件在 `readable` 模式失败后自动切换至 **`mode: raw`** 抓回 577 chars HTML 原文，并准确提取返回页面标题 **`Example Domain`**（`<title>Example Domain</title>`）。

![S6a 重启后加载 Extensions 与 Skills](docs/screenshots/S6a-插件加载Extensions.png)

![S6b 插件与技能调用试用](docs/screenshots/S6b-插件调用试用.png)

![S6c pi-web-access 联网抓取 example.com 结果](docs/screenshots/S6c-插件调用-pi-web-access.jpg)

---

## 任务六 让 AI 安装一个 PPT Skill（选做 · 已完成，截图 S7 / S8）

### 6.1 安装与目录结构（截图 S7）

在 `pi-test/skills/pptx`（完整路径 `D:\Github course\pi-test\skills\pptx`）安装了 `anthropics/skills` 仓库中的 `skills/pptx` 完整目录（共 **59 个文件**，包含 `SKILL.md`、`LICENSE.txt`、`SOURCE.md` 与 `scripts/` 子目录）。

**源 commit 记录（来自 [`pi-test/skills/pptx/SOURCE.md`](pi-test/skills/pptx/SOURCE.md)）**：

| 项 | 值 |
| --- | --- |
| 仓库 | `https://github.com/anthropics/skills` |
| 子目录 | `skills/pptx` |
| **commit** | **`e4bb5d960d87126ff3b3a8af1a104b7db67560ba`** |
| commit 日期 | `2026-11-16 09:22:47 -0500` |
| commit 标题 | `Update docx, pptx and xlsx skills: zipfile unpack, zip -y, validate.py and soffice.py fixes (#2221)` |

> 另：`study/.pi/skills/pptx` 目录也保留了一份按项目级 `.pi/skills/pptx` 规范放置的早期版本（commit `1780c5e5a552fd4d1c9d6a7b0cab26b0c2bef064`，58 个文件），用于下文 6.3 生成两页演示文稿。

Windows 资源管理器实机截图 **S7** 地址栏可清晰辨认路径 `Data (D:) > Github course > pi-test > skills > pptx`，目录内完整包含 `scripts` 文件夹、`LICENSE.txt`（12 KB）、`SKILL.md`（28 KB）与 `SOURCE.md`（1 KB）：

![S7 Skill 目录结构](docs/screenshots/S7-Skill目录结构.png)

### 6.2 启动发现与实际调用（截图 S8）

在 `D:\Github course\pi-test\skills\pptx` 启动 Pi（`qwen3.8-max • medium`）并说明 Skill 信息，实机截图 **S8** 完整展示了 `Skill 说明：pptx` 的返回结果：
- **名称**：`pptx`（定义于 `D:/Github course/pi-test/skills/pptx/SKILL.md` 的 frontmatter `name: pptx`）
- **用途**：创建幻灯片（`pptxgenjs`）、读取/解析（`scripts/slide_text.py`、`scripts/thumbnail.py`）、编辑现有 `.pptx`、主题应用与校验（`scripts/apply_theme.js`、`scripts/office/validate.py`、`scripts/office/soffice.py`）
- **所在目录**：`D:/Github course/pi-test/skills/pptx`（内含 `SKILL.md`、`LICENSE.txt`、`SOURCE.md`、`scripts/`）

补充项目级 `.pi/skills/pptx` 调用日志：[`docs/logs/task6-skill.log`](docs/logs/task6-skill.log)。

![S8 Skill 调用与回复](docs/screenshots/S8-Skill调用回复.png)

### 6.3 生成两页 PPT 并核查可打开

按 Skill 的指引补齐依赖后在 [`study/`](study/) 生成两页演示文稿：

| 依赖 | 状态 |
| --- | --- |
| Node.js + `pptxgenjs` | 已装（`npm install pptxgenjs`） |
| Python + `python-pptx` | 已装（`pip install python-pptx`，走官方 PyPI） |

产物：[`study/pi-agent-report.pptx`](study/pi-agent-report.pptx)（生成脚本 [`study/make_deck.js`](study/make_deck.js)）

**四层验收全部通过**：

1. **安装成功** — 完整 Skill 目录与支持脚本落盘（含 `SOURCE.md` 与源 commit 记录）
2. **发现成功** — `/skill:pptx` 与 `SKILL.md` 可被 Pi 发现读取
3. **调用成功** — 模型正确说明名称、用途与所在目录
4. **生成 PPT 成功 + 能打开** — 见下方校验

结构校验（Skill 自带的 `validate.py`，基于 ECMA/ISO XSD）：

```text
All validations PASSED!
```

可打开性验证：用 PowerPoint 实际打开并导出全部 2 页图片，`Slides.Count = 2`。
渲染结果：

![第 1 页](docs/assets/幻灯片1.PNG)

![第 2 页](docs/assets/幻灯片2.PNG)

> **踩坑记录**：
> - Skill 的 `thumbnail.py` 依赖 LibreOffice 且用到了 `AF_UNIX` 套接字，Windows 下不可用，因此改用 PowerPoint COM 导出图片做可视化核查。
> - 第一次生成时第 2 页表格超出页面右边缘，调整 `colW` 后重新导出确认修好。

---

## 踩坑与结论汇总

| # | 现象 | 原因 | 解决 |
| --- | --- | --- | --- |
| 1 | `pi : 因为在此系统上禁止运行脚本` | PowerShell 执行策略为 `Restricted`，`pi.ps1` 无法加载 | 调用 `pi.cmd`，或 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| 2 | `/login` 后仍提示 `No API key found` | Windows 终端下 `Ctrl+V` 未将密钥粘进输入框，`auth.json` 中 `key` 为空；且百炼国内版应选 `qwen-token-plan-cn` | 在 `/login qwen-token-plan-cn` 中用右键/Shift+Insert 粘贴，或直接写入 `auth.json` |
| 3 | `pi --model qwen-token-plan-cn/...` 报 `401 Invalid API-key provided` | 内置该 provider 的 `baseUrl` 不是 DashScope 兼容端点 | 在 `~\.pi\agent\models.json` 里覆盖 `baseUrl` 为 `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| 4 | `File not found: ...hello.py 请解释...` | CLI 传参时把 `@文件` 与提示词写在同一个参数里 | 让 `@文件` 单独占一个参数（或在交互界面用 `@` 选择文件） |
| 5 | 图片识别失败 | 部分纯文本模型不支持图像输入（`images: no`） | 切换至支持视觉的模型（如 `qwen3.8-max`、`deepseek-v4.1-flash-1017`） |
| 6 | `ModuleNotFoundError: No module named 'pptx'` | Skill 假设 `python-pptx` 已预装 | 手动 `pip install python-pptx` |
| 7 | `thumbnail.py` 报 `module 'socket' has no attribute 'AF_UNIX'` | 该脚本面向 Unix + LibreOffice | 改用 PowerPoint COM 导出 PNG 核查 |
| 8 | `--mode json` 取不到 `thinkingLevel`（读到空字符串） | `message_end.message` 里根本没有该字段 | 改读会话文件 `sessions\<项目>\*.jsonl` 的 `thinking_level_change` |
| 9 | 项目级 Skill 不出现，卡在 `Trust project folder?` | 首次启动需信任项目目录才会加载 `.pi` | 选择 `Trust` 后重启 |

**核心体会**：「安装成功」「发现成功」「调用成功」「产出成功」是四个不同层次，必须逐层验证。
仅仅看到 `pi install` 打印成功，不等于插件在重启后真的加载了 —— 要看启动后的 `[Extensions]`/`[Skills]` 列表和实际调用结果。

---

## 仓库结构

```text
.
├── README.md                      本报告
├── pi-test/                       任务 1–6 练习目录
│   ├── hello.py                   任务 4A 的示例代码
│   ├── seven.png                  任务 4B 的 200x200 测试图
│   └── skills/pptx/               任务 6 实机截图对应的 PPT Skill 目录（59 个文件，含 SOURCE.md）
├── study/                         任务 6 演示文稿生成目录
│   ├── .pi/skills/pptx/           项目级 .pi/skills/pptx 副本（58 个文件）
│   ├── make_deck.js               生成 PPT 的脚本
│   └── pi-agent-report.pptx       两页成果 PPT
├── docs/
│   ├── ISSUE.md                   用于提交 GitHub Issue 的作业摘要
│   ├── logs/                      早期命令行实测日志存档
│   ├── screenshots/               S1–S8 全部人工实机截图（含 S3a/b、S4a/b、S5a/b、S6a/b/c 组合图）
│   └── assets/                    PPT 渲染出的页面图片
└── tools/                         早期用于自动化采集命令行日志的辅助脚本
```

## 命令行复现辅助脚本（可选）

仓库内保留了早期命令行测试使用的辅助脚本（[`tools/capture-evidence.ps1`](tools/capture-evidence.ps1) 等），如需补充采集纯文本日志，可在配置好 API Key 环境变量后运行：

```powershell
# 1. 准备密钥（不落盘）
$env:DEEPSEEK_API_KEY = "<你的密钥>"

# 2. 安装 Pi
powershell -c "irm https://pi.dev/install.ps1 | iex"

# 3.（可选）重跑命令行证据采集脚本
powershell -ExecutionPolicy Bypass -File .\tools\capture-evidence.ps1
```
