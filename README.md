### Hi, I'm Church Zheng 👋

大三在读（2028 届），方向是 **AI Agent 的应用与平台工程**。

我关心的问题大多在模型之外：工具调用失败了怎么恢复、上下文超了怎么裁、
什么操作该让用户确认、以及怎么评测一个 Agent 到底行不行。
平时用 AI 编码代理当主力开发环境——**并且不止于使用，还给它们写插件扩展能力边界**。

---

#### 🔭 在做的东西

| 项目 | 一句话 | 技术栈 |
|---|---|---|
| **[paopao](https://github.com/xsnj-9527/paopao)** | 安卓原生 **AI Agent Harness** —— 自研「模型 → 工具调用 → 执行 → 上下文回填」循环，含手写 SSE 流式解析、JSON Schema 工具注册中心、Token 预算与滚动摘要、记忆抽取。57 个 Kotlin 文件 / 约 7,600 行 / 18 个 Compose 界面 | Kotlin · Compose · Hilt · Room · OkHttp |
| **[dsh-global-plugins](https://github.com/xsnj-9527/dsh-global-plugins)** | 给 AI 编码代理写的三个用户级插件。其中上传器把「五层嵌套命令、单次 280 秒、超时后状态未知导致反复重试」的手工流程，收敛成**一条幂等命令**，并用结构化收尾协议保证「重跑绝对安全」 | Node.js · 策略 + 技能 + 脚本 |
| **[cyber-bazi](https://github.com/xsnj-9527/cyber-bazi)** | 赛博算命：八字排盘、本命炁由日主强弱完整推导、炼炁修真登仙系统 | JavaScript · 纯前端 |
| **[VerveDoPlus](https://github.com/xsnj-9527/VerveDoPlus)** | VerveDo 第三方增强分支：自定义字号体系与桌面小组件（GPL-3.0） | Kotlin · Compose · Glance |

**没放上来的两个**：给 DeepSeek Harness 写的宿主插件（Word / PDF 文档工具，核心约 3,000 行——docx 包不引任何运行期依赖，ZIP 容器用 `node:zlib` 自研，未修改的包内分片逐字节透传以保证改完格式不乱）；以及《饥荒联机版》创意工坊上线的三个 Lua 模组（累计 6,800+ 行，含自建的 DST API 桩件测试台架）。

---

#### 🛠 技术栈

- **语言**：Kotlin / Java · TypeScript / JavaScript (Node.js ESM) · Lua · Python
- **AI Agent**：Function Calling / Tool Use 全链路实现 · ReAct 循环编排 · 上下文预算与滚动摘要 · 记忆抽取与注入 · MCP · SSE 流式解析 · Prompt 工程与结构化输出
- **客户端**：Jetpack Compose · Room · Hilt · WorkManager · OkHttp · Android Keystore
- **工程素养**：Git 分支与提交规范 · 桩件测试与回归验证 · 原子写与幂等重试协议 · 沙箱路径策略 · 技术设计文档撰写

---

#### 📌 一点工作方法

> 模糊需求 → 拆成可验证的任务 → 交给代理批量实现 → **逐行审读产出并做回归验证** → 用测试台架兜底。

上面几个项目的每一行代码，我都能讲清设计取舍和踩过的坑。

<!-- 想加联系方式的话，在这里补一行，例如：
📮 your-email@example.com
-->
