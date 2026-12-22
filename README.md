### Hi, I'm Church Zheng👋

计算机科学与技术本科在读（**2028 届**），专注 **AI Agent 应用与全栈 AI 产研**。

日常高强度使用 **Antigravity、Codex、Grok Bot、DeepSeek Harness（DSH）** 等 AI Agent 工具进行从需求拆解、`DESIGN.md` 视觉规范到前后端/桌面端完整交付的 Vibe Coding 实践——**并且不止于使用，还自研插件生态与多 bot 应用**。

---

#### 🚀 核心开源 AI 作品（含在线 Demo 与桌面安装包）

| 项目 | 一句话简介 | 体验 / 产物 | 技术栈 |
| :--- | :--- | :--- | :--- |
| **[Foreman](https://github.com/xsnj-9527/Foreman)** | Coding agent 的独立验收监督层：检查在模型改不了的契约里预登记，diff 查篡改与越界写入，预算逼停、失败有界修复，终态只由监督层签发，不让模型给自己打分；真实任务 23/23 交付合并 | [源码与文档](https://github.com/xsnj-9527/Foreman) | Python · OpenCode adapter · Git Worktree |
| **[TasteOS](https://github.com/xsnj-9527/TasteOS)** | 本地优先的个人审美操作系统：把视觉参考与校准过的偏好，沉淀成可移植的 `DESIGN.md` 设计简报，让 AI 生成有品味依据而不是模板感 | [源码](https://github.com/xsnj-9527/TasteOS) | TypeScript |
| **[Lumina Reader](https://github.com/xsnj-9527/lumina-reader)** | 极简专注的本地文档阅读与低侵扰 AI 伴读应用（零向量库 BM25 + 中文双字 n-gram 混合检索，20/20 命中、省 70.8% 上下文，内置小米 MiMo 路由预设） | [**在线 Web 体验**](https://xsnj-9527.github.io/lumina-reader/) · [桌面端](https://github.com/xsnj-9527/lumina-reader/releases/latest) | React 19 · TypeScript · Tailwind v4 · Tauri v2 · IndexedDB |
| **[plugins](https://github.com/xsnj-9527/plugins)** | 插件 / 技能 / MCP monorepo：含零运行期依赖的 42 工具 DSH 工作流三件套（无限画布白板、110 个 Excel 函数与原生图表 xlsx 导出的表格、SQL 可追溯认证看板）、ui-studio 多主题视觉系统与 style-mimic 参考风格模仿技能 | [源码与文档](https://github.com/xsnj-9527/plugins/tree/main/dsh-claude-plugins) | Node.js ESM · Canvas/SVG · OOXML · SQLite |
| **[paopao](https://github.com/xsnj-9527/paopao)** | 泡泡 · 安卓原生 AI Agent 聊天应用：每个角色由用户自己创建、接入 API 后可拉群多 bot 对话；自研工具调用循环 / 手写 SSE 流式解析 / 上下文预算与记忆系统 | [源码](https://github.com/xsnj-9527/paopao) | Kotlin · Jetpack Compose · Room · Hilt |

---

#### 📸 作品实机预览

| Lumina Reader · 低侵扰 AI 伴读（[在线体验](https://xsnj-9527.github.io/lumina-reader/)） | plugins · 白板 / 表格 / 可追溯数据看板 |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/xsnj-9527/lumina-reader/main/docs/screenshots/02-reader-light-ai.png" alt="Lumina Reader" width="420" /> | <img src="https://raw.githubusercontent.com/xsnj-9527/plugins/main/dsh-claude-plugins/docs/screenshots/03-data-dashboard.png" alt="DSH Data Dashboard" width="420" /> |

---

#### 🛠 技术与工具栈

- **AI 工具与 Vibe Coding**：Antigravity · Codex · Grok Bot · DeepSeek Harness（DSH）· Claude Code · OpenCode · Cursor
- **Agent 与应用工程**：Tool Calling / MCP Server · Prompt 与工作流编排 · 上下文预算控本 · 本地 BM25 混合检索 · Badcase 拆解与自动化评测
- **开发语言与跨端交付**：TypeScript / JavaScript（React 19 · Vite · Node.js · Express · Tailwind CSS）· Python · SQLite / IndexedDB · Electron · Tauri v2 · Git Worktree · Google Labs `DESIGN.md`
