# Curio · 大厂 AI 动态 · 2026-12-09

> 今日 1 条头条 + 3 条备选

_今天最值得盯的是两条线：一是 Google 一天内把 Gemini Agent 推向 Workspace 全量、又放出 Gemini minis，Agent 从"能聊"正式进入"能替你干活"的交付阶段；二是 Nvidia 的麻烦从芯片走私升级到内控失效、财报延期、董事会诉讼，AI 算力的政治与财务风险同时抬头。工程侧还有一个被低估的信号：MiniMax 开源 MFlashKV，把 KV 缓存从 HBM 挪到 SSD，成本降 176 倍。_

---

## 🌟 今日精选

### 1. Google 全球推送 Workspace Gemini Agent，同时发布 Dots、Muse 等 Gemini minis 小助手

**[大厂 AI 动态]** · ⭐⭐⭐⭐⭐ · _Jay Peters_

Google 今天把面向工作的 Gemini Agent 推向全球，能在 Workspace 以及 Slack 等已连接服务里直接执行任务；同一批还上线了 Dots、Muse 这类"迷你助手"。这不是又一个聊天入口，而是把 Agent 塞进你每天已经在用的工作流里——对做 Agent 产品的人来说，这是最直接的竞品形态。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Gemini Agent 面向 Workspace 全球推送，覆盖 Gmail、Docs 等原生应用 | Agent 在 Workspace 内的实际任务成功率与权限边界尚未公开 |
| 可连接 Slack 等第三方服务执行跨应用任务 | minis 与主 Agent 的分工逻辑（何时调用哪个）Google 未说明 |
| 同日发布 Gemini minis，首批包括 Dots、Muse 等轻量助手 | 对第三方 Agent 创业公司是挤压还是接口机会，取决于是否开放 API |
| Google Antigravity 此前已宣布周活 500 万并重置 Gemini 配额 | 企业数据在 Agent 执行链路中的留存策略仍不清晰 |

**📖 主编点评**

你应该把 Gemini Agent 当成 content-curator 的"官方对照组"：它证明了 Agent 的价值不在对话，而在接入用户已有的工具链。你的项目下一步值得补的是"跨应用执行 + 权限最小化"这一层，而不是再堆一个聊天界面。

📺 [打开原文](https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis)

---

## 📋 备选阅读

- [Nano Banana 3 发布](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) —— HN 1215 分今日最高，图像模型迭代，但与你关注的 Agent 工程主线关联较弱。
  _ollin_
- [AgentPhone 融资 450 万美元，给 AI Agent 发专属电话号码](https://techcrunch.com/2026/12/09/agentphone-raises-4-5m-to-give-ai-agents-their-own-phone-numbers/) —— YC 项目，让 Agent 自行注册号码并跨消息平台通信，是 Agent 身份层的小而具体切口。
  _Sarah Perez_
- [Concept 融资 1800 万美元，教 AI Agent 如何当好同事](https://techcrunch.com/2026/12/08/concept-raises-18m-to-teach-ai-agents-how-to-be-good-coworkers/) —— 把"理解公司使命与角色边界"做成 Agent 能力，思路和你的项目定位接近。
  _Russell Brandom_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
