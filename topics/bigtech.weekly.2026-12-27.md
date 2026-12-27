# Curio · 大厂 AI 动态 · 2026-12-27

> 今日 1 条头条 + 3 条备选

_今天最重要的信号有两个：Nvidia 宣布转型为前沿模型公司，同时 S&P 将其评级下调至 AA-，AI 算力叙事正在从硬件转向模型与金融风险；另一边，Google 用 Gemini Helium / Titanium / Agent 密集发布，把“前沿模型”重新拉回竞争中心。对做 Agent 的你来说，模型层和工具层的迭代速度都在加快，值得盯紧。_

---

## 🌟 今日精选

### 2. Google 一周内连发 Gemini Helium、Titanium、Agent 和 Decision 2，前沿模型竞争重新升温

**[大厂 AI 动态]** · ⭐⭐⭐⭐⭐ · __hmj_

Google 在 12 月中旬密集发布 Gemini 系列新模型：Helium、Titanium、Agent、Decision 2、Live Duplex 1 和 Transcribe 1。其中 Gemini Agent 直接对标 Agent 编排场景，Gemini Titanium 主打前沿网络安全防御。Google 官方博客称“把 Gemini 拉回了前沿”，这是自 Gemini 4 以来最密集的一次模型发布。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Gemini Helium 和 Gemini Titanium 在 12 月 16-18 日先后发布，HN 分别获得 830 和 744 分 | Gemini Agent 的实际编排能力与 Claude Code / Cursor 的差距尚未有第三方评测 |
| Gemini Agent 于 12 月 14 日上线，定位为 Agent 编排产品 | Helium 和 Titanium 的定价与速率限制未在发布公告中明确，影响开发者选型 |
| Gemini Decision 2 和 Gemini Live Duplex 1 同期发布 | Google 账号因 Gemini 使用被封的案例（HN 598 分）是否会影响开发者信任，尚不明朗 |
| Google 官方博客发布 Gemini post-training Q&A，称“把 Gemini 拉回了前沿” | Gemini 系列密集发布是否意味着 Google 内部模型迭代节奏已稳定，需观察下个季度 |
| Gemini API 新增对话中途更新 system instructions 的能力 |  |

**📖 主编点评**

你做 Agent 项目时，Gemini Agent 和 Gemini API 的 mid-conversation system instructions 值得直接试。后者对多轮 Agent 编排很实用——可以在对话中途切换角色或约束，不用重开 session。建议这周花 30 分钟跑一个 Gemini Agent 的 demo，对比你现有的 Claude Code 工作流，看是否值得作为子 Agent 的备选模型。

📺 [打开原文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)

---

## 📋 备选阅读

- [Google 因 Gemini 使用违规封禁整个 GCP 项目](https://canarics.com/blog/google-suspended-our-gcp-project) —— 开发者账号因 Gemini 条款被封的案例，做 Agent 产品前值得读一遍避坑。
  _attels33_
- [T3 Code v0.1.18：在一个开源应用里跑所有 coding agent](https://www.producthunt.com/products/t3-code) —— 多 Agent 统一入口的开源尝试，和你的 content-curator 工作流可能互补。
  _Nico Lumma_
- [Google Stitch Skills：给 AI coding agent 接入 Google Stitch 能力](https://www.producthunt.com/products/stitch-by-google) —— Google 把设计工具做成 Skill 给 coding agent 用，Skills 生态在扩展。
  _Shivam👾_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
