# Google 2026 最实用的 70 条 AI 技巧与提示词完整参考

> 来源：`@NewsFromGoogle` X 长文 *70 of our most helpful tips and prompts of 2026*（2026-12-23）
> 原文链接：https://x.com/newsfromgoogle/status/2135763894199050439

## 💼 职场办公（Work）

### #1 用 Gemini 将零散笔记打磨成高含金量简历
- **英文原标题**：Turn rough notes into a polished resume with Gemini.
- **涉及产品**：`Gemini App`
- **核心用法**：把原始工作成果与目标岗位 JD 发给 Gemini，让它优化强动词、量化业绩并贴合岗位要求，生成高管级、易过 ATS 筛选的简历要点。
- **官方示例 Prompt（中文）**：
  ```text
  请你担任专业简历撰写顾问。根据我过去工作的原始笔记，为 [目标岗位] 提炼 4 条高含金量简历要点。每条以强有力的行为动词开头，尽量量化结果，语气干练专业且符合 ATS 简历筛选要求。
  ```
- **Official Prompt (EN)**：
  ```text
  Act as a professional resume writer. Use my raw, unedited notes about my past work and turn it into four high-impact resume bullets for a [Target Role] role. Start each bullet with a strong action verb. Keep the tone executive, clear, and ATS-friendly.
  ```
- **官方链接**：[Gemini App](https://gemini.google.com/) | [官方教程](https://blog.google/innovation-and-ai/products/gemini-app/update-resume-with-gemini/)

### #2 用 Workspace 语音功能免手起草文档和搜邮件
- **英文原标题**：Draft docs and search your inbox hands-free with Workspace voice features.
- **涉及产品**：`Google Workspace`
- **核心用法**：在 Gmail、Google Docs 和 Google Keep 中自然口述，即可随时随地听写草稿、从收件箱提取关键信息或记录灵感。
- **官方链接**：[官方介绍](https://blog.google/products-and-platforms/products/workspace/voice-features-gmail-docs-keep/)

### #3 Google Meet 63 种语言实时双向语音翻译
- **英文原标题**：Speak across 63 languages in real time during Google Meet calls.
- **涉及产品**：`Google Meet`
- **核心用法**：基于 Gemini 4 Live Translate，支持任意 63 种语言组合的实时语音翻译和字幕。参会者可单独开启偏好语言，互不干扰。
- **官方链接**：[Google Meet](https://meet.google.com/) | [技术博客](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)

### #4 Google Sheets 单次填充 3,000 个带网页引用的单元格
- **英文原标题**：Fill up to 3,000 spreadsheet cells with clickable web citations in Google Sheets.
- **涉及产品**：`Google Sheets`
- **核心用法**：使用 Fill with Gemini 和 =AI 函数，单次请求即可批量填充、分类或调研最多 3,000 个单元格，并附带可点击的单元格级网页来源引用以便核查。
- **推荐用法 / Prompt 模板（中文）**：
  ```text
  =AI("查询该公司总部所在地和成立年份", A2)
  ```
- **Quick Template (EN)**：
  ```text
  =AI("Research the headquarters and founding year for this company", A2)
  ```
- **官方链接**：[Google Sheets](https://sheets.google.com/)

### #5 在 Google Docs 和 Drive 中原生协作编辑 Markdown
- **英文原标题**：Coauthor AI prompts and docs in Markdown in Google Docs and Drive.
- **涉及产品**：`Google Docs & Drive`
- **核心用法**：无需格式转换，直接在 Docs 和 Drive 中预览、编辑和多人协作 .md 文件，支持实时评论、版本历史和渲染预览，非常适合团队共创 AI Prompt 与技术文档。
- **官方链接**：[Google Drive](https://workspace.google.com/products/drive/) | [更新详情](https://workspace.google.com/blog/product-announcements/october-workspace-drops-edit-markdown-talk-to-gmail-and-docs-translate-meetings-and-more)

### #6 把常用 AI 提示词保存为 Chrome 一键 Skills
- **英文原标题**：Turn your best AI prompts into one-click Skills in Chrome.
- **涉及产品**：`Gemini in Chrome`
- **核心用法**：在桌面版 Chrome 中，可将历史常用提示词保存为 Skill（或选用内置库），之后在任意网页输入 / 或点击 + 即可一键复用，如算食谱蛋白质或跨标签对比商品参数。
- **官方链接**：[Skills in Chrome](https://blog.google/products-and-platforms/products/chrome/skills-in-chrome/) | [Gemini in Chrome](https://gemini.google/overview/gemini-in-chrome/)

### #7 用自然语言搜邮箱并总结超长邮件串
- **英文原标题**：Search your inbox in plain language and summarize long threads with Gemini in Gmail.
- **涉及产品**：`Gmail`
- **核心用法**：不必再拼凑关键词，直接在 Gmail 搜索框用大白话提问即可获得邮件 AI 概览，个人 Gmail 账号也支持一键生成长邮件串摘要。
- **官方链接**：[功能公告](https://workspaceupdates.googleblog.com/2026/09/gmail-searchs-ai-overviews-now-available-globally.html)

### #8 Meet 单页精简纪要（Quick notes）与一键会后跟进
- **英文原标题**：Wrap up calls faster with Quick notes and one-click follow-ups in Google Meet.
- **涉及产品**：`Google Meet`
- **核心用法**：“Take notes for me”默认输出一页精华决策与下一步（完整逐字稿仍保留在标签页）；散会界面支持通过 Workspace Studio 一键草拟跟进邮件并同步待办到 Google Tasks。
- **官方链接**：[Quick notes 公告](https://workspaceupdates.googleblog.com/2026/09/quick-notes-in-take-notes-for-me.html) | [Workspace Studio](https://workspace.google.com/studio/)

### #9 Google Vids 集成 Omni 1.2，生成更长高清 AI 视频
- **英文原标题**：Generate longer and more AI video clips with Omni 1.2 in Google Vids.
- **涉及产品**：`Google Vids`
- **核心用法**：由 Gemini Omni 1.2 Flash 驱动，支持精准剪辑与 1080p 超分。即日起至 2027 年 1 月 31 日，所有 Google 账号每月免费生成额度由 4 条提升至 25 条。
- **官方链接**：[Google Vids](https://workspace.google.com/products/vids/) | [官方博客](https://blog.google/products-and-platforms/products/workspace/omni-1-2-flash-google-vids/)

## ⚡ 日常效率（Everyday productivity）

### #10 用 Gemini Notebooks 统一管理项目聊天与资料
- **英文原标题**：Keep track of projects, files, and ongoing chats with notebooks in the Gemini app.
- **涉及产品**：`Gemini App`
- **核心用法**：在侧边栏点击“new notebook”为课程、求职或旅行建专属空间：拖入历史对话、上传 PDF 与笔记并设专属指令，结合联网搜索保持项目上下文一致。
- **官方链接**：[功能介绍](https://blog.google/innovation-and-ai/products/gemini-app/notebooks-gemini-notebooklm/)

### #11 一键导入其他 AI 助手的聊天记录与偏好
- **英文原标题**：Bring your chat history and preferences with you when you switch to Gemini.
- **涉及产品**：`Gemini App`
- **核心用法**：进入 Gemini 导入设置，将内置偏好提取提示词复制到旧 AI 助手，再上传导出的 ZIP 聊天记录，即可无缝延续个人习惯与历史背景。
- **官方链接**：[Gemini 导入设置](https://gemini.google/import-memory/) | [迁移教程](https://blog.google/innovation-and-ai/products/gemini-app/switch-ai-assistants-transfer-history)

### #12 Gemini Live 摄像头/录屏实时求助并后台产出文档
- **英文原标题**：Get help with anything you can see using Gemini Live.
- **涉及产品**：`Gemini Live`
- **核心用法**：对准复杂说明书、报错代码或共享手机屏幕获取分步指导；还可边逛边把对比商品整理进 Google Docs/Sheets，挂断后仍会在后台完成并通知你。
- **官方链接**：[使用指南](https://blog.google/products-and-platforms/products/gemini/gemini-live-camera-how-to/)

### #13 语音听取今日简报并免手整理 Gmail 收件箱
- **英文原标题**：Hear a rundown of your day and sort your inbox by voice in Gemini Live.
- **涉及产品**：`Gemini Live`
- **核心用法**：在 Gemini Live 中直接用语音听取 Gmail 和 Calendar 的核心日程摘要，并口头完成搜索、总结、加星、归档或删除邮件。
- **官方示例 Prompt（中文）**：
  ```text
  今天有哪些重要邮件和日程需要我了解？
  
  今天有来自 [发件人或主题] 的紧急邮件吗？
  ```
- **Official Prompt (EN)**：
  ```text
  What emails and events do I need to know about today?
  
  Are there any urgent emails from [Sender or Topic] today?
  ```
- **官方链接**：[官方博客](https://blog.google/innovation-and-ai/products/gemini-app/productivity-features-gemini-live/)

### #14 在 Pixel 桌面用一句话定制专属小组件
- **英文原标题**：Create custom widgets right on your Pixel home screen.
- **涉及产品**：`Pixel`
- **核心用法**：长按 Pixel 桌面 → Widgets → Create，直接描述想要的个性化小组件（如月度消费追踪、旅行倒计时或 2027 目标打卡），即可自动生成。
- **推荐用法 / Prompt 模板（中文）**：
  ```text
  帮我创建一个 2027 年度目标追踪小组件，支持里程碑提醒并记录每周进度。
  ```
- **Quick Template (EN)**：
  ```text
  Create a 2027 goal tracker widget that sends milestone reminders and logs my weekly progress.
  ```
- **官方链接**：[Google Pixel](https://store.google.com/category/phones)

### #15 用 Chrome Auto Browse 代办多步骤网页杂活
- **英文原标题**：Delegate multi-step web tasks with auto browse in Gemini in Chrome.
- **涉及产品**：`Gemini in Chrome`
- **核心用法**：把预订停车位、修改周期订单或整理度假行程等繁琐网页操作交给 Auto Browse，涉及支付或敏感步骤前会自动征求你的确认。
- **官方链接**：[功能介绍](https://blog.google/products-and-platforms/products/chrome/gemini-in-chrome-android-auto-browse) | [帮助文档](https://support.google.com/chrome/answer/16821166)

### #16 用全新的 Gemini Agent 标签页统筹日常与后台事务
- **英文原标题**：Keep up with your day using the new Gemini agent.
- **涉及产品**：`Gemini Agent`
- **核心用法**：打开 Gemini 左侧“Agent”标签，在一条连续对话中处理快问、长期计划与后台代办（同步截止日到日历、起草邮件回复、晨间简报），随时在 Activity 查看进度并一键审批。
- **官方链接**：[Gemini Agent 概览](https://gemini.google/overview/agent/) | [发布博客](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/)

### #17 用 Rambler 自动去除语音输入口癖并润色消息
- **英文原标题**：Clean up voice-typed messages automatically with Rambler on Pixel.
- **涉及产品**：`Pixel / Android`
- **核心用法**：在 Pixel 10/11 及 motorola signature 27 上，Rambler 可将自然口述内容自动剔除“嗯、啊”等冗余词，排版为清晰易读、可直接发送的短信或邮件。
- **官方链接**：[Gemini Intelligence 更新](https://blog.google/products-and-platforms/platforms/android/gemini-intelligence-november-features-devices)

### #18 用 Search Live 边说边看进行实时搜索
- **英文原标题**：Talk through your questions with Search Live.
- **涉及产品**：`Google Search`
- **核心用法**：在 Android/iOS 的 Google App 点击搜索栏下方 Live 图标开启实时语音，还可开摄像头展示眼前画面，屏幕上会同步出现分步指引、附近门店和网页链接。
- **官方链接**：[Search Live 全球扩展](https://blog.google/products-and-platforms/products/search/search-live-global-expansion/) | [视觉回答升级](https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/)

### #19 让 Search AI Mode 持续盯盘并推送最新动态提醒
- **英文原标题**：Ask Search to keep you updated on topics you care about.
- **涉及产品**：`Search AI Mode`
- **核心用法**：告诉 AI Mode 你关注的目标（稀缺门票开售、周末新活动、商品降价），Search 会持续巡检网站、论坛与零售商，一旦有新消息立刻在 Google App 推送提醒。
- **官方链接**：[演示帖子](https://x.com/rmstein/status/2104720139971404016)

## 📚 学习与研究（Learning and research）

### #20 用 Gemini Canvas 生成复习测验、报价计算器与精修文档
- **英文原标题**：Build study quizzes, pricing calculators, and polished docs in Gemini Canvas.
- **涉及产品**：`Gemini Canvas`
- **核心用法**：在对话旁打开交互式 Canvas 工作区，把课程 PDF 变成闪卡/选择题，把表格做成交互计算器，或选中段落即时润色语气。
- **推荐用法 / Prompt 模板（中文）**：
  ```text
  请把我上传的课堂笔记转换成一份交互式选择题测验，并为每道题附上详细解析。
  ```
- **Quick Template (EN)**：
  ```text
  Turn my uploaded lecture notes into an interactive multiple-choice quiz with explanations for each answer.
  ```
- **官方链接**：[Gemini Canvas](https://gemini.google/overview/canvas/) | [使用技巧](https://blog.google/innovation-and-ai/products/gemini-app/gemini-canvas-tasks)

### #21 用 Gemini Notebook 移动端录音随时记课堂与灵感笔记
- **英文原标题**：Take notes on the go with the audio recorder in Gemini Notebook.
- **涉及产品**：`Gemini Notebook`
- **核心用法**：除了拍照上传手写笔记和资料外，现在可在手机端直接录制讲座和想法；录音会与你的资料库并存，随时对话提问、溯源引用并持续编辑。
- **官方链接**：[Gemini Notebook](https://notebook.google.com/) | [新学习工具](https://blog.google/innovation-and-ai/products/gemini-notebook/new-study-tools-september-2026/)

### #22 在 Gemini Notebook 中共创定制幻灯片与解说视频
- **英文原标题**：Co-create custom slide decks and video overviews in Gemini Notebook.
- **涉及产品**：`Gemini Notebook`
- **核心用法**：让 Gemini Notebook 把上传的资料转为演示文稿或旁白解说视频，并支持在正式渲染前自定义修改大纲与视觉风格。
- **官方链接**：[官方介绍](https://blog.google/innovation-and-ai/products/gemini-notebook/co-create-slides-videos/)

### #23 在 Gemini 对话内用交互式 3D 模型与仿真理解复杂概念
- **英文原标题**：Explore complex concepts with interactive 3D models and simulations in Gemini.
- **涉及产品**：`Gemini App`
- **核心用法**：想直观搞懂月相变化、分子结构或物理规律？直接让 Gemini 在聊天窗口中生成可自由旋转、交互演示的 3D 模型与动画仿真。
- **推荐用法 / Prompt 模板（中文）**：
  ```text
  请生成一个可旋转和交互控制的 3D 仿真模型，直观演示月相变化原理。
  ```
- **Quick Template (EN)**：
  ```text
  Visualize how lunar phases work with an interactive 3D simulation that I can rotate and control.
  ```
- **官方链接**：[官方博客](https://blog.google/innovation-and-ai/products/gemini-app/3d-models-charts/)

### #24 在 Google Search 里随时生成任意学科练习测验
- **英文原标题**：Quiz yourself on any subject in Search.
- **涉及产品**：`Google Search`
- **核心用法**：支持为任意科目乃至 SAT 等标化考试生成带逐题解析的交互式刷题测验。
- **官方示例 Prompt（中文）**：
  ```text
  请为我生成一份包含最高频考点的交互式测验，帮我备考 [考试或学科，如 SAT / 雅思]，每题附解析。
  ```
- **Official Prompt (EN)**：
  ```text
  create a quiz with the most commonly tested vocab words to help me prep for the [Exam or Subject, e.g. SAT].
  ```
- **官方链接**：[学习工具博客](https://blog.google/products-and-platforms/products/search/back-to-school-study-tools/)

### #25 Circle to Search 单张画面同时圈选多个物体一起问
- **英文原标题**：Ask about several things in one image with Circle to Search.
- **涉及产品**：`Circle to Search`
- **核心用法**：在 Android 屏幕上一次圈出多个物体并合并提问，比如识别水族箱里的多种鱼类及其共生关系。
- **官方示例 Prompt（中文）**：
  ```text
  画面里圈出的这些鱼分别是什么品种，它们是如何共生的？
  ```
- **Official Prompt (EN)**：
  ```text
  what are all these fish, and how do they coexist?
  ```
- **官方链接**：[更新介绍](https://blog.google/products-and-platforms/products/search/circle-to-search-february-2026/)

### #26 用 Google Translate 进行定制外语听说与发音私教练习
- **英文原标题**：Learn and practice a new language with Google Translate.
- **涉及产品**：`Google Translate`
- **核心用法**：点击 Translate 中的“practice”设定水平与目标即可开启定制听说练习；Android 端还支持 AI 实时分析发音并给出改进反馈。
- **官方链接**：[Google Translate](https://translate.google.com/about/) | [20周年功能博客](https://blog.google/products-and-platforms/products/translate/fun-facts-google-translate-20-years)

### #27 用 Google Antigravity 运行编程、测试与多智能体工作流
- **英文原标题**：Run coding, testing, and multi-agent workflows in Google Antigravity.
- **涉及产品**：`Google Antigravity`
- **核心用法**：覆盖桌面 App 与 CLI。支持云端 Remote Agents 在虚拟机异步重构并提 PR（手机/浏览器随时看进度）；复杂任务可用 /swarm 协调多智能体在隔离工作区并行开发。
- **官方链接**：[Google Antigravity](https://antigravity.google/) | [Remote Agents 博客](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/) | [Antigravity Mobile](https://antigravity.google/blog/antigravity-mobile/)

## 🛠️ 编程与构建（Coding and building）

### #28 拍照上传手绘草图，用 Gemini Canvas 秒变可运行 Web 应用
- **英文原标题**：Turn a hand-drawn sketch into a working app with Canvas in Gemini.
- **涉及产品**：`Gemini Canvas`
- **核心用法**：在纸上画出习惯打卡、记账工具或棋盘游戏草图，拍照上传到 Gemini 并选中 Canvas，就能生成高保真可交互应用并实时改配色与功能。
- **官方示例 Prompt（中文）**：
  ```text
  你能根据这张手绘草图帮我把这款交互式应用写出来吗？
  ```
- **Official Prompt (EN)**：
  ```text
  Can you code this app?
  ```
- **官方链接**：[官方教程](https://blog.google/innovation-and-ai/products/gemini-app/turn-drawings-into-apps-gemini)

### #29 在 Google AI Studio 零本地环境构建全栈 Web 或原生 Android 应用
- **英文原标题**：Build web or native Android apps in Google AI Studio.
- **涉及产品**：`Google AI Studio`
- **核心用法**：内置 Firebase 鉴权与数据库、多人联机与 Workspace 集成；还支持用 Kotlin + Jetpack Compose 构建原生 Android 应用并在浏览器内置模拟器中实时预览，符合条件的新开发者可免费部署到 Google Cloud。
- **官方链接**：[Google AI Studio](https://aistudio.google.com/) | [全栈 Vibe Coding](https://blog.google/innovation-and-ai/technology/developers-tools/full-stack-vibe-coding-google-ai-studio/) | [原生 Android 开发](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-studio-io-2026/)

### #30 用 Project Genie 从文字或照片生成可实时探索的交互世界
- **英文原标题**：Build and explore interactive worlds from text or photos in Project Genie.
- **涉及产品**：`Project Genie`
- **核心用法**：输入感官描述或上传照片，配合 Nano Banana 3 微调世界与角色设定，随后以第一或第三人称视角实时漫游探索。
- **官方示例 Prompt（中文）**：
  ```text
  一个布满绚丽珊瑚的海底世界，以一条金鱼作为我的操控角色。
  ```
- **Official Prompt (EN)**：
  ```text
  An underwater scene with lots of coral, with a goldfish as my character.
  ```
- **官方链接**：[Prompt 指南](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/tips-prompt-writing-project-genie) | [Nano Banana 3](https://deepmind.google/models/nano-banana/nano-banana-3/)

### #31 接入 Gemini Docs MCP 与 Agent Skills，大幅提升编程 Agent 准确率
- **英文原标题**：Improve coding agents’ performance with Gemini Docs Model Context Protocol (MCP) and Agent Skills.
- **涉及产品**：`Gemini API MCP & Skills`
- **核心用法**：解决大模型训练知识过时问题：Docs MCP 实时检索最新 SDK 文档，Agent Skills 注入最佳实践。官方评测显示通过率达 96.3%，单次正确答案 token 消耗减少 63%。
- **推荐用法 / Prompt 模板（中文）**：
  ```text
  npx add-mcp "https://gemini-api-docs-mcp.dev"
  npx skills add google-gemini/gemini-skills --skill gemini-api-dev --global
  ```
- **Quick Template (EN)**：
  ```text
  npx add-mcp "https://gemini-api-docs-mcp.dev"
  npx skills add google-gemini/gemini-skills --skill gemini-api-dev --global
  ```
- **官方链接**：[接入文档](https://aistudio.google.com/docs/coding-agents) | [评测博客](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-docsmcp-agent-skills/)

### #32 用 Gemini API 文件切片控制，按需精准读取并节省 Token 费用
- **英文原标题**：Request only the parts of a file you need with Gemini API file slicing controls.
- **涉及产品**：`Gemini API`
- **核心用法**：直接传入 PDF、Office/OpenDocument 文档、音视频，仅指定读取所需页码、表格区域、媒体时间段或内容层，聚焦上下文且只按实际检查部分计费。
- **官方链接**：[技术博客](https://blog.google/innovation-and-ai/technology/developers-tools/file-slicing-controls/)

### #33 在自有硬件离线运行 Apache 2.0 开源模型 Gemma 4
- **英文原标题**：Run Gemma 4 open models offline on your own hardware.
- **涉及产品**：`Gemma 4`
- **核心用法**：支持离线编程、复杂推理与 Agent 工作流：E2B/E4B 适合手机与树莓派，12B 适合 16GB 显存/统一内存笔记本，量化版 26B MoE 与 31B 可在消费级 GPU 驱动代码助手。可从 Hugging Face/Kaggle/Ollama 获取。
- **官方链接**：[Gemma 4 发布](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/) | [Gemma 4 12B](https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemma-4-12b/)

## 🛍️ 购物与理财（Shopping and money）

### #34 将 Wallet、Drive 与 Photos 接入 Personal Intelligence 获取私人定制建议
- **英文原标题**：Connect Wallet, Drive, and Photos to Personal Intelligence in the Gemini app and Search.
- **涉及产品**：`Personal Intelligence`
- **核心用法**：授权连接后，Gemini 与 Search AI Mode 可结合你的个人财务记录或分散在 Drive 的报税材料，提供高度贴合个人情况的整理与建议。
- **官方链接**：[AI Mode](https://google.com/ai) | [Personal Intelligence](https://blog.google/products-and-platforms/products/search/personal-intelligence-expansion/)

### #35 在 Chrome 侧边栏不切窗口总结长报告与横向对比商品
- **英文原标题**：Summarize reports and compare tabs without switching windows using Gemini in Chrome.
- **涉及产品**：`Gemini in Chrome`
- **核心用法**：点击工具栏 Ask Gemini 图标打开侧边栏，一边浏览一边拆解复杂说明、解释术语，或直接提炼退换货政策中的隐藏费用与截止日期。
- **推荐用法 / Prompt 模板（中文）**：
  ```text
  帮我提炼当前页面的核心步骤，并清晰列出退换货政策中的所有相关费用与截止日期。
  ```
- **Quick Template (EN)**：
  ```text
  Summarize the main steps from this page, and clearly list all fees and deadlines tied to the return policy.
  ```
- **官方链接**：[使用技巧](https://blog.google/innovation-and-ai/products/gemini-app/research-with-gemini-in-chrome)

### #36 让 Gmail 中的 Gemini 一键揪出遗忘的自动续费订阅
- **英文原标题**：Find subscriptions you forgot about with Gemini in Gmail.
- **涉及产品**：`Gmail`
- **核心用法**：在 Gmail 侧边栏调用 Gemini 扫描近半年账单邮件，快速列出所有周期性扣费服务、月费及下次续费日，轻松止损省钱。
- **官方示例 Prompt（中文）**：
  ```text
  帮我找出 Gmail 里最近 6 个月所有的自动续费订阅收据，按表格列出服务名称、每月费用和下次续费日期。
  ```
- **Official Prompt (EN)**：
  ```text
  Find all recurring subscription receipts in my Gmail from the last 6 months. List the service, the monthly cost and the next renewal date.
  ```
- **官方链接**：[预算规划技巧](https://blog.google/innovation-and-ai/products/gemini-app/gemini-budget-planning-tips/)

### #37 逛二手古着店时用 Google Lens 拍照鉴年代与查行情
- **英文原标题**：Check vintage finds while thrifting with Google Lens.
- **涉及产品**：`Google Lens`
- **核心用法**：打开 Google App 的 Lens 拍下古着单品，现场追问年代、设计师背景、常规二手价以及穿搭灵感。
- **官方示例 Prompt（中文）**：
  ```text
  这件 [单品，如毛衣] 大概是什么年代的？能介绍一下这位设计师以及它的常见市场价吗？
  ```
- **Official Prompt (EN)**：
  ```text
  What decade is this [item, e.g. sweater] from? Can you tell me more about this designer and typical prices?
  ```
- **官方链接**：[Google Lens](https://search.google/ways-to-search/lens/) | [淘货攻略](https://blog.google/products-and-platforms/products/search/thrifting-tips/)

### #38 在严格预算内让 Gemini 构思不落俗套的个性化礼物
- **英文原标题**：Brainstorm personalized gifts on a strict budget in Gemini.
- **涉及产品**：`Gemini App`
- **核心用法**：写明收礼人特点、2-3 个爱好以及硬性预算上限，避免泛泛的礼物清单，获取真正有巧思的方案。
- **官方示例 Prompt（中文）**：
  ```text
  请在 [预算上限，如 500 元] 以内，为喜欢 [爱好1] 的 [对象1] 推荐 5 个有创意的礼物；再为喜欢 [爱好2] 的 [对象2] 推荐 5 个贴心礼物。
  ```
- **Official Prompt (EN)**：
  ```text
  Give me 5 creative gift ideas under $[Budget, e.g. 100] for [Person 1 & hobbies], and 5 thoughtful gift ideas under $[Budget, e.g. 100] for [Person 2 & hobbies].
  ```
- **官方链接**：[节日提示词合集](https://blog.google/innovation-and-ai/products/gemini-app/holiday-trends-tips-prompts-2026/)

### #39 用 Universal Cart 跨店统一管愿望单、优惠码与刷卡返现
- **英文原标题**：Keep track of wish lists, promo codes, and card perks across stores with Universal Cart.
- **涉及产品**：`Universal Cart`
- **核心用法**：把不同电商的心仪商品统一收入 Google Universal Cart，追踪降价/补货和商家折扣码，并用 Google Wallet 挑选返现权益最优的支付卡。
- **官方链接**：[Universal Cart 介绍](https://blog.google/products-and-platforms/products/shopping/universal-cart-launch/) | [Google Pay](https://pay.google.com/about/)

### #40 用 Price Insights 全网比价并开启实时降价通知
- **英文原标题**：Compare prices across stores and track deal alerts with Price Insights.
- **涉及产品**：`Google Shopping`
- **核心用法**：点击商品查看当前价格处于低位、常态还是高位，点击“Track price”即可主动接收降价推送提醒，不再漏看邮件。
- **官方链接**：[Price Insights 说明](https://support.google.com/faqs/answer/10675605) | [省钱技巧](https://blog.google/products-and-platforms/products/shopping/black-friday-cyber-monday-shopping-tips-2026)

### #41 开启 Gemini for Home 连续对话，不必每次喊“Hey Google”
- **英文原标题**：Keep chatting hands-free with Continued Conversation in Gemini for Home.
- **涉及产品**：`Gemini for Home`
- **核心用法**：在 Google Home 中开启 Continued Conversation 后，设备会记住上下文并过滤背景闲聊，全家人都能自然追问。
- **官方示例 Prompt（中文）**：
  ```text
  Hey Google，今天有什么新闻？
  （直接追问）：详细说说第二条新闻。
  ```
- **Official Prompt (EN)**：
  ```text
  Hey Google, what’s the news today?
  (Follow-up): Tell me more about the second story.
  ```
- **官方链接**：[开启指南](https://blog.google/products-and-platforms/devices/how-to-use-gemini-continued-conversation/) | [Gemini for Home](https://blog.google/products-and-platforms/devices/google-nest/gemini-for-home-launch/)

## 🏡 居家与健康（Home, style, and wellness）

### #42 上传一张房间照片，用 AI Mode 定制家具配色与软装改造
- **英文原标题**：Refresh a room’s decor from a single photo in AI Mode.
- **涉及产品**：`Search AI Mode`
- **核心用法**：拍下房间上传到 Search AI Mode，附上尺寸限制即可获取契合空间风格的沙发、漆色与布局建议。
- **官方示例 Prompt（中文）**：
  ```text
  根据我上传的 [客厅/卧室] 照片，你会推荐什么款式和配色的 [沙发/家具]？这面墙的宽度是 [尺寸，如 2.2 米]。
  ```
- **Official Prompt (EN)**：
  ```text
  Based on my [room, e.g. living room], what kind of [furniture, e.g. couch] would you recommend? The wall is [dimension, e.g. 84 inches] wide.
  ```
- **官方链接**：[软装灵感博客](https://blog.google/products-and-platforms/products/search/home-decor-tips/)

### #43 让 Gemini 当你的私人穿搭顾问，下单前预览整套上身效果
- **英文原标题**：Preview complete outfits with Gemini as your personal stylist.
- **涉及产品**：`Gemini App`
- **核心用法**：同时上传本人照片与心仪服饰截图，一键预览整套穿搭效果，还能继续要求微调单品颜色或风格。
- **推荐用法 / Prompt 模板（中文）**：
  ```text
  请把这些单品搭配在我身上预览整套穿搭效果，再帮我生成一版把上衣换成 [颜色] 的版本。
  ```
- **Quick Template (EN)**：
  ```text
  Show me wearing these clothing items together as a complete outfit. Then show a second version with the top in [color].
  ```
- **官方链接**：[穿搭技巧博客](https://blog.google/products-and-platforms/products/gemini/stylist-outfit-tips-gemini/)

### #44 在 Google Photos 自动建立电子衣橱并虚拟试穿
- **英文原标题**：Build a digital wardrobe and try on outfits virtually in Google Photos.
- **涉及产品**：`Google Photos`
- **核心用法**：Google Photos 可自动从历史照片中分类归档你的上衣、下装与配饰，自由拼贴穿搭灵感板并点击“Try it on”虚拟试穿。
- **官方链接**：[Google Photos](https://photos.google.com/) | [电子衣橱功能](https://blog.google/products-and-platforms/products/photos/google-photos-wardrobe-feature)

### #45 做饭缺料紧急替代，或把冰箱剩菜 30 分钟变美味晚餐
- **英文原标题**：Make emergency kitchen swaps and remix leftovers in real time.
- **涉及产品**：`Gemini App`
- **核心用法**：炒菜中途发现缺鸡蛋、高汤或酪乳？直接问 Gemini 应急替代方案，或报出冰箱余料秒出快手菜谱。
- **官方示例 Prompt（中文）**：
  ```text
  我冰箱里剩下 [食材1]、[食材2] 和 [食材3]。请给我 3 道做法简单、大家都爱吃、且 30 分钟内能搞定的快手菜谱。
  ```
- **Official Prompt (EN)**：
  ```text
  I have leftover [ingredient 1], [ingredient 2], and [ingredient 3] in the fridge. Give me 3 easy, crowd-pleasing recipes I can make with that combination in under 30 minutes.
  ```
- **官方链接**：[厨房提示词](https://blog.google/innovation-and-ai/products/gemini-app/holiday-trends-tips-prompts-2026/)

### #46 用 Google Health Coach 获取动态适配的健身、睡眠与健康指导
- **英文原标题**：Get personalized fitness, sleep, and wellness guidance with Google Health Coach.
- **涉及产品**：`Google Health Coach`
- **核心用法**：根据你的目标、作息、器材与伤病动态调整周计划，支持 Pixel Watch、Fitbit 及第三方穿戴设备，随时点击“Ask Coach”答疑。
- **官方链接**：[Google Health Coach](https://blog.google/products-and-platforms/products/google-health/google-health-coach/)

### #47 用 Ask YouTube 和 Ask Music 按心情定制首页与每周播客精选
- **英文原标题**：Curate your YouTube feed by mood and find picks with Ask YouTube and Ask Music.
- **涉及产品**：`YouTube`
- **核心用法**：按当下心情重塑 YouTube 首页推荐流、通过 Ask Music 发现新歌，并用 Podcast Lineup 自动生成每周播客摘要。
- **官方链接**：[YouTube](https://www.youtube.com/) | [Made on YouTube 2026](https://blog.google/products-and-platforms/products/youtube/made-on-youtube-updates-2026/)

## ✈️ 旅行规划（Travel）

### #48 把旅行想法一股脑倒给 AI Mode Canvas，生成可迭代完整行程
- **英文原标题**：Build a custom trip itinerary from a brain dump with Canvas in AI Mode.
- **涉及产品**：`Search AI Mode Canvas`
- **核心用法**：在 AI Mode 点 + 打开 Canvas，说明同行人数、预算、节奏和宠物友好等偏好，右侧面板即刻产出含机酒与每日路线的方案并支持多轮微调。
- **官方链接**：[旅行规划指南](https://blog.google/products-and-platforms/products/search/tips-prompts-ai-mode-canvas-travel-planning)

### #49 戴上 Google 智能眼镜，在耳边听 70+ 语言实时同传与导航
- **英文原标题**：Get translations and directions in your ear with Intelligent Eyewear.
- **涉及产品**：`Intelligent Eyewear`
- **核心用法**：长按镜腿触控板说“start live translation”即可听见 70 余种语言的实时译音；也能语音设目的地，听 Google Maps 步行/骑行/驾车语音指引。
- **官方示例 Prompt（中文）**：
  ```text
  开启实时翻译（start live translation）
  ```
- **Official Prompt (EN)**：
  ```text
  start live translation
  ```
- **官方链接**：[智能眼镜发布](https://blog.google/innovation-and-ai/technology/xr-ar/google-intelligent-eyewear-on-shelf/)

### #50 日期/目的地灵活？用 Google Flights 的 Flight Deals 挖特价机票
- **英文原标题**：Find airfare bargains with Flight Deals in Google Flights.
- **涉及产品**：`Google Flights`
- **核心用法**：打开左上角 Flight Deals，用一句话描述理想假期，系统实时检索数百家航司与订票网站，帮你发现意想不到的高性价比直飞特价。
- **官方示例 Prompt（中文）**：
  ```text
  今年 [季节，如冬季] 为期一周的旅行，目的地美食丰富，只要直飞航班。
  ```
- **Official Prompt (EN)**：
  ```text
  week-long trip this [season, e.g. winter] to a city with great food, nonstop only.
  ```
- **官方链接**：[Flight Deals 入口](https://www.google.com/travel/flights/deals) | [功能介绍](https://blog.google/products-and-platforms/products/search/google-flights-ai-flight-deals/)

### #51 用 Ask Maps 对话查询 3 亿地点的实时复杂问题与行前须知
- **英文原标题**：Get answers to real-world questions with Ask Maps.
- **涉及产品**：`Google Maps`
- **核心用法**：基于 Gemini 与 3 亿地点最新信息，直接口语询问带条件限制的出行问题，并附带“Know Before You Go”行前贴士、天气与停车信息。
- **官方示例 Prompt（中文）**：
  ```text
  今晚附近有没有 [带条件的场所，如带夜间照明的公共网球场] 可以去？
  ```
- **Official Prompt (EN)**：
  ```text
  Is there a [place with condition, e.g. public tennis court with lights on] that I can visit tonight?
  ```
- **官方链接**：[Ask Maps 介绍](https://blog.google/products-and-platforms/products/maps/ask-maps-immersive-navigation/) | [假日出行功能](https://blog.google/products-and-platforms/products/maps/ask-maps-holiday-travel-features-2026/)

### #52 秒搜 Google Maps 收藏夹并直接查看餐厅实时空位
- **英文原标题**：Search what you’ve saved to your Google Maps Lists in seconds.
- **涉及产品**：`Google Maps`
- **核心用法**：不用再翻几百个收藏图钉，直接让 Ask Maps 检索你的收藏列表并核对当下空位，挑完直接出发。
- **官方示例 Prompt（中文）**：
  ```text
  我收藏夹里有哪些店在接下来 30 分钟内有 [人数，如 5 人] 的空位？
  ```
- **Official Prompt (EN)**：
  ```text
  Which spots saved in my lists have availability for [number, e.g. five] people in the next 30 minutes?
  ```
- **官方链接**：[功能详情](https://blog.google/products-and-platforms/products/maps/ask-maps-holiday-travel-features-2026/)

### #53 驾车、步行或骑行导航途中免手呼叫 Gemini 查沿途好去处
- **英文原标题**：Get hands-free answers on a drive, walk, or bike ride with Gemini in Google Maps navigation.
- **涉及产品**：`Google Maps`
- **核心用法**：无需停车打字，导航过程中直接开口寻找沿途停靠点、周边高分餐厅或分享预计到达时间。
- **官方示例 Prompt（中文）**：
  ```text
  OK Google，我现在在哪个街区？
  
  附近评分最高的餐厅有哪些？
  ```
- **Official Prompt (EN)**：
  ```text
  OK Google, what neighborhood am I in?
  
  What are top-rated restaurants nearby?
  ```
- **官方链接**：[驾车导航](https://blog.google/products-and-platforms/products/maps/gemini-navigation-features-landmark-lens/) | [步行/骑行导航](https://blog.google/products-and-platforms/products/maps/gemini-navigation-biking-walking/)

### #54 设定每日/总预算，让 Gemini 并排对比不同旅行风格方案
- **英文原标题**：Compare trip styles and keep travel on budget in Gemini.
- **涉及产品**：`Gemini App`
- **核心用法**：给出明确花费上限，让 Gemini 一次性生成多个不同风格（如露营、独旅疗愈、穷游背包）的并排对比行程，快速权衡取舍。
- **官方示例 Prompt（中文）**：
  ```text
  请为我规划一份 [目的地] 的 [天数] 天 [旅行主题] 行程，预算控制在每天约 [日预算]；并同时提供“独自疗愈度假”和“省钱背包客”两套对比变体方案。
  ```
- **Official Prompt (EN)**：
  ```text
  Create a [N]-day [trip style, e.g. camping and national park] itinerary in [Destination] for around $[Daily Budget] a day — and give me variations for a solo wellness retreat and for budget backpacking.
  ```
- **官方链接**：[旅行提示词](https://blog.google/innovation-and-ai/products/gemini-app/holiday-trends-tips-prompts-2026/)

### #55 在 Search AI Mode 中一句话开启机票价格监控
- **英文原标题**：Track flight prices in AI Mode.
- **涉及产品**：`Search AI Mode`
- **核心用法**：说明出发地、目的地和日期后直接让 AI Mode 帮你盯价格，一旦票价波动就会发邮件通知你。
- **官方示例 Prompt（中文）**：
  ```text
  帮我监控这些航班的机票价格，有变动请通知我。
  ```
- **Official Prompt (EN)**：
  ```text
  track these flight prices for me.
  ```
- **官方链接**：[AI Mode 订票博客](https://blog.google/products-and-platforms/products/search/book-travel-ai-mode/)

## 🎨 相册与修图（Photos and image editing）

### #56 用 Video Remix 数秒将日常视频重塑为电影光影或油画风
- **英文原标题**：Restyle everyday clips in seconds with Video Remix in Google Photos.
- **涉及产品**：`Google Photos`
- **核心用法**：在 Google Photos 的 Create 标签体验基于 Gemini Omni 的 Video Remix，几下点击即可实现电影级重打光、替换背景或转成水彩/素描/油画风格。
- **官方链接**：[Create 编辑工具](https://blog.google/products-and-platforms/products/photos/google-photos-create-tab-editing-tools/) | [Video Remix](https://blog.google/products-and-platforms/products/photos/video-remix) | [Gemini Omni](https://deepmind.google/models/gemini-omni/)

### #57 用 Google Photos Video Maker 一键生成音乐卡点集锦视频
- **英文原标题**：Turn clips into beat-matched videos with Google Photos.
- **涉及产品**：`Google Photos`
- **核心用法**：在 Create 标签点击“video maker”，描述你想要的集锦氛围、选定素材和模板，智能卡点会自动把转场精准踩在配乐节拍上。
- **官方链接**：[Video Maker 介绍](https://blog.google/products-and-platforms/products/photos/google-photos-video-maker/)

### #58 动动嘴就能修图：用 Ask Photos 进行多步骤对话式精修
- **英文原标题**：Edit photos just by asking.
- **涉及产品**：`Google Photos`
- **核心用法**：无论是笼统地说“修好看点”，还是要求去除玻璃反光并把闭着的眼睛睁开，Ask Photos 都能按描述完成多步精细修图。
- **官方示例 Prompt（中文）**：
  ```text
  去掉画面里的反光，并帮我把闭着的眼睛睁开。
  ```
- **Official Prompt (EN)**：
  ```text
  remove the reflections and open my eyes.
  ```
- **官方链接**：[Ask Photos 修图技巧](https://blog.google/products-and-platforms/products/photos/ask-button-ask-photos-tips/)

### #59 用 Google Photos 2026 Recap 生成带趣味主题的年度回忆
- **英文原标题**：Look back on your year with Google Photos Recap.
- **涉及产品**：`Google Photos`
- **核心用法**：开启 Gemini 功能后，年度回顾会自动编排精选故事、趣味主题与个性文案，并支持自由替换/隐藏照片和更换配乐后再分享。
- **官方链接**：[2026 Recap 介绍](https://blog.google/products-and-platforms/products/photos/google-photos-recap-2026/)

### #60 用 Nano Banana 结合个人偏好与相册，免手动上传生成专属图像
- **英文原标题**：Create images that reflect your own life with Nano Banana in the Gemini app.
- **涉及产品**：`Nano Banana`
- **核心用法**：开启 Personal Intelligence 并连接 Google 应用后，一句简短提示词即可自动结合你的生活偏好与相册元素生成高度个性化的插画或图片。
- **官方示例 Prompt（中文）**：
  ```text
  根据我的生活偏好与相册，画一张“我的荒岛求生必备好物”主题插图。
  ```
- **Official Prompt (EN)**：
  ```text
  Create a picture of my desert island essentials.
  ```
- **官方链接**：[功能介绍](https://blog.google/innovation-and-ai/products/gemini-app/personal-intelligence-nano-banana/)

### #61 用 Nano Banana 3 精准局部改图、指定 Hex 色值改色与做透明贴纸
- **英文原标题**：Change one part of an image with Nano Banana 3.
- **涉及产品**：`Nano Banana 3`
- **核心用法**：精准锁定画面里的单个对象（外套、招牌或商品）进行修改而保持其余画面纹丝不动；还支持按精确十六进制色值换色及直接生成透明背景贴纸。
- **推荐用法 / Prompt 模板（中文）**：
  ```text
  仅将画面中的 [物体，如外套] 改色为 #[十六进制色值，如 2563EB]，保持其他所有细节完全不变。
  ```
- **Quick Template (EN)**：
  ```text
  Recolor only the [object, e.g. jacket] to #[HEX, e.g. 2563EB] while keeping everything else unchanged.
  ```
- **官方链接**：[Nano Banana 3 发布](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)

## 🛡️ 安全与家庭（Online safety and family）

### #62 用 Ask Family Link 一句话远程调整孩子设备的家长控制
- **英文原标题**：Change parental controls just by asking with Ask Family Link.
- **涉及产品**：`Google Family Link`
- **核心用法**：直接在 Family Link 对话中查看孩子数字习惯并即时生效设置，如晚饭锁机、调整休息时间或临时奖励屏幕时长。
- **官方示例 Prompt（中文）**：
  ```text
  吃晚饭了，先锁定 [孩子名字] 的手机。
  把停机休息时间调整到晚上 8 点。
  额外奖励 30 分钟屏幕使用时间。
  ```
- **Official Prompt (EN)**：
  ```text
  Lock [Child's Name]’s phone for dinner.
  Adjust downtime to 8 p.m.
  Grant 30 minutes of bonus screen time.
  ```
- **官方链接**：[Google Family Link](https://families.google/familylink/) | [功能介绍](https://blog.google/innovation-and-ai/technology/families/ask-family-link-parental-controls/)

### #63 用 SynthID Detector 快速鉴别图片、视频与音频的 AI 水印
- **英文原标题**：Spot AI-generated or altered media with SynthID Detector.
- **涉及产品**：`SynthID Detector`
- **核心用法**：上传可疑图像、视频或音频片段，一键检测是否包含来自 Google 或合作 AI 工具嵌入的 SynthID 数字水印。
- **官方链接**：[SynthID Detector](https://synthid.com/) | [技术博客](https://blog.google/technology/ai/google-synthid-ai-content-detector/)

### #64 查看广告背后的认证主体、是否使用 AI 生成并自定义广告偏好
- **英文原标题**：Customize the ads you see — and learn who’s behind them.
- **涉及产品**：`My Ad Center`
- **核心用法**：点击 Search、YouTube 或 Discover 广告上的三点菜单，可查广告主身份与“How this ad was made”（含生成式 AI 披露），并可在 My Ad Center 限制敏感类别。
- **官方链接**：[My Ad Center](https://myadcenter.google.com/) | [AI 广告透明度](https://blog.google/products/ads-commerce/google-ads-ai-transparency-labels/)

### #65 两分钟完成账号安全体检、清理第三方授权并切换通行密钥（Passkeys）
- **英文原标题**：Audit third-party Google Account access and switch to passkeys.
- **涉及产品**：`Google Account`
- **核心用法**：运行 Google Security Checkup 检查登录设备、撤销闲置第三方应用权限，并启用 Passkeys 彻底防钓鱼网站窃取密码。
- **官方链接**：[立即安全体检](https://myaccount.google.com/security-checkup) | [Passkeys 设置指南](https://blog.google/innovation-and-ai/technology/safety-security/how-to-set-up-passkey/)

### #66 识别新型诈骗广告并一键举报可疑内容
- **英文原标题**：Spot modern ad scams and report anything suspicious.
- **涉及产品**：`Google Safety`
- **核心用法**：警惕“好得不真实”的优惠、仔细核对域名网址，发现疑似仿冒或欺诈广告时立即通过三点菜单举报。
- **官方链接**：[防骗指南](https://blog.google/products/ads-commerce/how-to-spot-scam-ads/)

### #67 Pixel 11 让 Gemini 自然对话式代接陌生来电
- **英文原标题**：Let Gemini screen unknown callers conversationally on Pixel 11.
- **涉及产品**：`Pixel 11`
- **核心用法**：接到陌生号码时点击筛选，Gemini 会与对方自然往返询问来意并在屏幕实时显示文字转写，你随时决定接听还是挂断。
- **官方链接**：[Android 安全更新](https://blog.google/security/new-android-security-features-dec-2026/)

### #68 用 Circle to Search 或 Lens 圈选可疑短信，秒辨是否为诈骗
- **英文原标题**：Check whether a text message is a scam with Circle to Search or Lens.
- **涉及产品**：`Circle to Search / Lens`
- **核心用法**：Android 长按导航栏圈选可疑短信（或 iOS/Android 截图用 Lens 识别），点击链接前先看 AI 风险研判与防骗建议。
- **官方链接**：[防诈骗说明](https://blog.google/innovation-and-ai/technology/safety-security/circle-to-search-android-text-message-scams/)

### #69 在 Android 17 系统设置中直接配置屏幕时长与夜间锁机
- **英文原标题**：Set screen time limits and downtime right in Android Settings.
- **涉及产品**：`Android 17`
- **核心用法**：Android 17 原生内置带 PIN 保护的家长控制，支持设每日屏幕限额、定时夜间停机、按年龄分级过滤 Play 下载及限制单个 App。
- **官方链接**：[家长控制更新](https://blog.google/products-and-platforms/platforms/android/new-expanded-android-parental-controls/)

### #70 提前设置信任的账号恢复联系人（Recovery Contacts）防锁号
- **英文原标题**：Choose someone you trust to help you get back into your Google Account.
- **涉及产品**：`Google Account`
- **核心用法**：最多可添加 10 位亲友作为恢复联系人；手机丢失或账号被锁时由他们协助核验你的身份，且他们永远无法查看你的账号与隐私数据。
- **官方链接**：[设置恢复联系人](https://myaccount.google.com/signinoptions/recoverycontacts) | [安全博客](https://blog.google/innovation-and-ai/technology/safety-security/world-password-day-2026/)
