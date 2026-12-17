# 你唯一需要的简历制作工作台

*The only resume workbench you need.*

> **宗旨：人不打字不动手，只回答 Agent 的问题。**
> 人只回答问题，Agent 全包——Agent 逐题采访、自己整理成结构化答案并回填生成简历，调好版式后只把成品和待确认项给人过目。人不需要填表，不需要调版式。采访表单只是没有 Agent 时的兜底。

一个**隐私优先、离线可用、零运行时依赖的单文件简历编辑器**：整个工具就是一个 `index.html`，双击打开即可用，不需要账号、不需要联网、不会主动上传任何内容。支持结构化采访填表、精细排版、本地文档导入，以及可选的 Agent 集成。

*A privacy-first, offline, zero-dependency single-file resume editor. One HTML file, no account, no network requests, no built-in cloud upload. The owner only answers an agent's questions; the agent does everything else.*

## 快速开始

1. 下载 `index.html`（或克隆本仓库后打开它）。
2. 双击用浏览器打开——默认打开**示例版**：虚构人物 Alex Chen 的完整模拟简历（学校、公司、经历均为虚构，邮箱 example.com、电话 000 占位），纸面带斜向「演示数据 DEMO」水印，只用来看版面效果；旁边可切换**空白板**（EDUCATION / EXPERIENCE / PROJECTS / SKILLS & LANGUAGES 骨架）写你自己的。首次打开有 6 步卡片导览带你认识各功能，可跳过或完全关闭，侧栏底部可重看。默认强调色为黑色，顶栏 A文图标切换中英文界面，「导入简历」胶囊按钮在顶栏最右边。
3. 三种用法任选：
   - **让 Agent 做**（推荐）：把这个文件交给你的 AI Agent，让它读文件内嵌的 `#agent-manifest` 说明，逐题采访你，再把答案回填生成简历。见下方「Agent 集成」。
   - **自己填采访表**：点顶栏「采访」，按问题填写，生成「采访版」。
   - **直接改**：点任意一行文字即可编辑；或导入已有的 DOCX / PDF / JSON。

> The example version is a fictional person (Alex Chen) with a DEMO watermark, shown by default to demonstrate layout. No real person's data ships in this repository.

## 隐私优先

- **零主动外部请求**：无 CDN、无统计、无错误上报、无内置云端 AI 调用；字体只用系统字体栈，图标为内联 SVG。页面带 CSP，禁止主动联网。
- **数据只在本机**：编辑与采访草稿保存在浏览器 `localStorage`（本工具自己的键），导入的 DOCX / PDF / JSON 只在本机浏览器内解析。
- **但请注意**：`localStorage` 不是加密保险箱——同一浏览器配置文件的使用者可能看到你的简历；共用电脑请用无痕窗口，或用完后清除浏览器站点数据。详见 [PRIVACY.md](PRIVACY.md)。
- **Agent / MCP 警告**：本地运行的 Agent 或 MCP server 不等于数据不出本机——只要 Agent 背后是云端大模型，它读到的简历内容就可能被发送给模型服务商。详见 [PRIVACY.md](PRIVACY.md) 与 [SECURITY.md](SECURITY.md)。

## 功能

- **多版本**：示例版（默认打开，虚构人物 Alex Chen，带「演示数据 DEMO」水印）/ 空白版，外加导入生成的「导入版」和采访生成的「采访版」，各版独立保存、一键切换；水印只在示例版出现，导出示例版时保留防误用。旧版本地数据会自动迁移清理，不残留旧版内容。
- **首次导览**：6 步卡片聚光带看主要功能，可上一步/下一步/跳过/完全关闭，关掉后不再自动出现，侧栏底部有重看入口。
- **中英界面**：顶栏 A文图标切换中文 / English，简历内容本身不动。
- **行级编辑**：点选任意一行直接改；浮动工具条支持加粗、斜体、文字颜色、每行分割线开关；撤销 / 重做。
- **精细排版**：A4 一页，字体、字号、行高、板块/条目间距、页边距、主题色可调；实时占满率指示；「适配一页」自动收紧版式。
- **待补标记**：`[待补: …]` 在编辑时高亮并计数，可逐个定位——没确认的事实不编造，先占位。
- **禁用 JS 也能看**：简历以静态 HTML 内嵌在文件里，关掉脚本打开也能读到内容。

## 采访（Interview）

点顶栏「采访」打开结构化表单：基本信息、教育、经历（experience）、项目（projects）、技能与语言等通用板块，逐项填写后生成「采访版」简历，再在编辑器里精修。草稿自动保存在本机浏览器。让 Agent 采访时，Agent 应先确认目标岗位 / 行业 / 投递对象，再因地制宜定制问题——内置问题只是通用骨架，不是固定问卷。

原则：**没有数字不补数字，没有日期不猜日期，团队成果不写成个人独立成果**；不记得的先留 `[待补]`，不要为了占满一页编造经历。

## Agent 集成

文件内嵌机器可读说明（`<script type="application/json" id="agent-manifest">`）：采访问题清单、answers / resume 两套 schema、示例答案和 API 说明。Agent 的标准流程：

1. 先确认目标岗位 / 行业 / 投递对象，再读 manifest 里的 `interviewQuestions` 通用骨架，**按目标定制问题**后逐题采访（语音转文字也可以），不要照本宣科念固定问卷。示例答案格式见 [examples/answers.example.json](examples/answers.example.json)（与示例人物 Alex Chen 一致的虚构数据，给 Agent 看格式用）。
2. 把答案整理成结构化 JSON（不确定的标 `[待补]`，不要编造）。
3. 通过下面任一通道回填，页面生成「采访版」简历。
4. 调好版式，只把成品和待确认项给人过目。

回填通道：

- `window.ResumeTool`：`getManifest()` / `getInterviewQuestions()` / `getSchema()` / `submitAnswers(answers)` / `getResume(version)` / `setResume(doc, version)` / `listVersions()` / `switchVersion(version)` / `fitOnePage()` / `exportJSON(version)` / `importJSON(json)`。
- `postMessage`：发送 `{type: "resume-tool:<action>", payload?, requestId?}`，action 包括 `submit-answers`、`get-questions`、`get-schema`、`get-manifest`、`list-versions`、`fit-one-page`；读取或替换已有简历内容（`get-resume`、`set-resume`、`export-json`）**只限同源发送方**。
- URL 参数：`?agent=1` 打开时显示 Agent 面板；`?data=<base64url JSON>` 预填采访答案或简历文档并生成采访版。

注意：当前 Agent 写入是**直接生效**的（可撤销），尚无「变更提案 + 逐项确认」流程；把文件交给 Agent 前请先读 [SECURITY.md](SECURITY.md)。本仓库不包含 MCP server——如需 MCP，请把它当作独立可选组件，并牢记上面的数据外发警告。

## 导入与导出

| 方向 | 格式 | 说明 |
|---|---|---|
| 导入 | DOCX | 本地解析正文结构；复杂表格、多栏、文本框可能丢失顺序 |
| 导入 | PDF | 只提取文字层；扫描件（无文字层）不支持，无 OCR |
| 导入 | JSON | 本工具导出的 JSON，或符合 schema 的简历文档 / 采访答案 |
| 导入 | 粘贴文本 | 在导入对话框粘贴纯文本生成导入版 |
| 导出 | HTML | 把当前各版内容打包进单文件，换电脑打开不丢；禁用 JS 也能读 |
| 导出 | 开源版 HTML | 只带空白板 + Alex Chen 示例版（带水印）、剥掉导入/采访与编辑痕迹的脱敏单文件 |
| 导出 | JSON | 当前版本的简历数据 |
| 导出 | PDF | Canvas 栅格化生成；文字不可搜索/复制，ATS 系统可能无法解析——投递前请确认目标系统要求 |
| 复制 | Markdown | 一键复制当前版为 Markdown |

导出前请检查：`[待补]` 是否清零、是否溢出一页、导出的是不是你想要的版本。

## 数据与存储

- 编辑、版式设置和采访草稿保存在当前浏览器配置文件的 `localStorage` 中，刷新保留；浏览器存储**不是可靠备份**，重要版本请用「下载 HTML / JSON」留存文件。
- 直接双击文件（`file://`）打开时，不同浏览器的存储行为不一致，文件改名或移动后可能读不到旧数据。
- 「恢复原文」只把当前版还原为内嵌原文，**不等于清除个人数据**；目前没有一键清除全部本地数据的按钮，清除方法见 [PRIVACY.md](PRIVACY.md)。

## 已知限制

- PDF 导出为栅格图，文字不可搜索（见上表）。
- DOCX / PDF 导入只支持常见子集，复杂排版会丢结构；加密文档不支持。
- 不同操作系统的字体不同，同一文件在不同电脑上的占满率可能略有差异。
- Agent 写入无逐项确认流程（见上）；导入文件尚无大小/页数上限，异常大文件可能让页面卡顿。

## 贡献

欢迎 issue 和 PR。**请勿在 issue、PR、截图或测试文件里放入任何真实简历、电话或邮箱**——一律使用虚构数据（如示例人物 Alex Chen）。

## 安全与隐私

- 隐私说明：[PRIVACY.md](PRIVACY.md)
- 安全说明与漏洞报告：[SECURITY.md](SECURITY.md)

## License

[MIT](LICENSE)。本工具的许可证不主张你自行输入的简历内容归项目所有——你的简历内容始终是你的。
