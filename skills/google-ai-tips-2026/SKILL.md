---
name: google-ai-tips-2026
description: >-
  Complete reference and prompt library for Google's official 2026 guide
  "70 of our most helpful tips and prompts of 2026" (@NewsFromGoogle).
  Use this skill when the user asks about Google's 2026 AI features, wants a
  ready-to-use prompt from the 70 Google tips (resume polishing, Gmail
  subscription audit, budget travel comparison, room decor, leftover recipes,
  Nano Banana 3 image editing, Gemini Canvas, Google AI Studio, Gemma 4,
  Gemini Docs MCP, Search AI Mode, Ask Maps, Family Link, etc.), or asks to
  recommend which Google AI tool fits a workflow.
---

# Google 2026 70 条 AI 实用技巧与提示词库

本 Skill 收录了 `@NewsFromGoogle` 于 2026 年 12 月 23 日发布的官方年度合集
*70 of our most helpful tips and prompts of 2026* 的全部 70 条技巧、中英文可复用
Prompt 模板以及官方文档链接。

## 使用工作流

1. **按场景定位技巧**：先根据下方 9 大板块速查表确定相关编号。
2. **按需加载完整参考**：需要某条技巧的完整中英文 Prompt、具体用法或官方链接时，
   读取 [all-70-tips.md](./references/all-70-tips.md)。
3. **定制化输出 Prompt**：当用户要套用某条提示词（例如简历优化、查订阅、预算
   旅行对比、剩菜食谱、送礼建议、局部改图）时，用用户的真实信息自动替换模板中的
   `[占位符]`，直接给出开箱即用的成品提示词。
4. **开发类场景联动**：涉及 Gemini API 编程（Tip 31/32）时，优先结合已安装的
   `gemini-api-dev`、`gemini-api-cli` 等官方技能和 `gemini-api-docs` MCP 服务。

## 9 大板块速查索引

| 板块 | 编号 | 核心工具 / 高频能力 |
| :--- | :--- | :--- |
| 职场办公（Work） | #1–#9 | Gemini 改简历、Workspace 语音、Meet 63 语同传与 Quick notes、Sheets `=AI` 3000 单元格引用、Docs 原生 Markdown、Chrome Skills、Gmail AI 搜索、Google Vids Omni 1.2 |
| 日常效率（Everyday productivity） | #10–#19 | Gemini Notebooks、导入旧 AI 记忆、Gemini Live 镜头/录屏指导与语音理收件箱、Pixel 自定义组件、Chrome Auto Browse、Gemini Agent、Rambler、Search Live、AI Mode 盯盘提醒 |
| 学习与研究（Learning and research） | #20–#27 | Gemini Canvas 闪卡测验、Notebook 录音与共创 PPT/视频、对话内 3D 交互仿真、Search 备考刷题、Circle to Search 多目标提问、Translate 发音练习、Google Antigravity & `/swarm` |
| 编程与构建（Coding and building） | #28–#33 | Canvas 草图转 App、Google AI Studio 全栈 Web & 原生 Android、Project Genie 交互世界、Gemini Docs MCP + Agent Skills、API 文件切片计费、Gemma 4 本地开源模型 |
| 购物与理财（Shopping and money） | #34–#41 | Personal Intelligence 联动、Chrome 侧边栏比价摘要、Gmail 排查自动续费订阅、Lens 淘古着、预算送礼、Universal Cart、Price Insights、Gemini for Home 连续对话 |
| 居家与健康（Home, style, and wellness） | #42–#47 | AI Mode 拍房间出软装、Gemini 虚拟穿搭、Photos 电子衣橱试穿、厨房缺料替代与剩菜食谱、Google Health Coach、Ask YouTube & Ask Music |
| 旅行规划（Travel） | #48–#55 | AI Mode Canvas 行程面板、智能眼镜 70+ 语同传导航、Flight Deals 特价机票、Ask Maps 实时问答与收藏夹查空位、导航免提问答、多风格预算行程对比、机票降价监控 |
| 相册与修图（Photos and image editing） | #56–#61 | Photos Video Remix 风格重塑、Video Maker 自动卡点、Ask Photos 对话修图、2026 Recap、Nano Banana 个性化生图、Nano Banana 3 局部精修与 Hex 改色 |
| 安全与家庭（Online safety and family） | #62–#70 | Ask Family Link 语音管孩子设备、SynthID AI 水印检测、My Ad Center、Security Checkup & Passkeys、防诈骗广告、Pixel 11 对话式代接、短信防骗识别、Android 17 家长控制、Recovery Contacts |

## 高频直接复用 Prompt 速览

- **#1 简历要点打磨**：将原始工作笔记转为 4 条强动词、量化、ATS 友好要点。
- **#36 排查遗忘订阅**：扫描近 6 个月 Gmail 周期性账单并列出服务、月费与下次续费日。
- **#38 严格预算送礼**：限定预算上限 + 对象爱好，跳过泛泛清单生成 5 个精准礼物方案。
- **#45 冰箱剩菜快手菜**：输入 3 种剩菜食材，输出 3 道 30 分钟内可做的美味菜谱。
- **#54 预算旅行多风格对比**：给定日预算，输出常规版 + 独旅疗愈版 + 穷游背包版并排对比。
- **#61 局部精准改色/改图**：锁定单一物品并用精确 Hex 色值改色，其余画面保持不变。

完整 70 条技巧、中英文 Prompt 与官方原文链接请查阅：[all-70-tips.md](./references/all-70-tips.md)。
