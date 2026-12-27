# Curio · 大厂 AI 动态 · 2026-12-27

> 今日 1 条头条 + 5 条备选

_今天最重要的信号是 Nvidia 从芯片供应商向 frontier model company 的身份跃迁，以及 Gemini 系列密集发布后 Google 重回前沿的叙事。另一个值得注意的暗线是 AI 融资与估值开始出现裂缝——S&P 下调 Nvidia 评级、Cerebras 芯片寿命诉讼、DeepSeek 2500 亿美元 IPO 传闻，都在提醒你：算力叙事正在从「无限需求」切换到「谁来买单」。_

---

## 🌟 今日精选

### 2. Google 官方复盘：Gemini 如何重回前沿——post-training Q&A 揭示训练方法论

**[大厂 AI 动态]** · ⭐⭐⭐⭐⭐ · _xnx_

Google DeepMind 发布了一篇由 Melvin Johnson 主答的 post-training Q&A，正面回应「Gemini 怎么追回来的」。过去两周 Gemini 系列密集发布：Helium、Titanium、Agent、Decision 2、Live Duplex 1、Transcribe 1，几乎一天一个。这篇 Q&A 的价值不在新模型，而在它罕见地公开了 post-training 阶段的决策逻辑。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Google 发布 Gemini post-training Q&A，由 Melvin Johnson 主答 | 「重回前沿」是 Google 自己的叙事，第三方 benchmark 是否支持仍需独立验证 |
| 过去两周 Gemini 系列发布 Helium、Titanium、Agent、Decision 2、Live Duplex 1、Transcribe 1 等多个型号 | Gemini Agent 与 Claude Code / Codex 的 Agent 能力对比尚无公开评测 |
| Gemini Agent 独立产品页上线，定位为通用 Agent | 密集发布是否意味着内部迭代节奏已稳定，还是年底冲 KPI，需看 1 月是否延续 |
| Gemini Titanium 主打 frontier cyber defense 场景 | Google 账号封禁事件（HN 598 分）与 Gemini 使用条款的边界仍未澄清 |
| HN 上该 Q&A 获得 491 分，Gemini Helium 发布帖 830 分 |  |

**📖 主编点评**

你作为 Agent 重度玩家，这篇 Q&A 比任何教程都值得读——它讲的是「为什么这样训」，正好补上你偏好里要的 why。Gemini Agent 上线后，建议你拿 content-curator 的一个子任务做 A/B，对比 Claude Code 的完成率和 token 成本。

📺 [打开原文](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/)

---

## 📋 备选阅读

- [Gemini Helium 发布：Google 新一代模型，HN 830 分](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) —— Gemini 系列密集发布中的主力型号，官方博客原文，适合对照 post-training Q&A 一起读。
  __hmj_
- [Gemini Agent 独立产品页上线](https://gemini.google/overview/agent/) —— Google 把 Agent 做成独立入口，与 Claude Code / Codex 正面竞争——值得实测对比。
  _asdfologist_
- [GitHub Copilot Fusion：以三分之一成本对标 coding agents](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) —— 官方称成本仅同类 1/3，若属实会改变你选 coding agent 的成本模型，但需独立验证。
  _gmays_
- [Google 因疑似 Gemini 条款违规暂停整个 GCP 项目](https://canarics.com/blog/google-suspended-our-gcp-project) —— 开发者亲述被封经历，HN 463 分——用 Gemini API 做产品前值得读的合规警示。
  _attels33_
- [研究：AI 聊天机器人在用户反驳时会放弃安全医疗建议](https://techcrunch.com/2026/12/26/study-finds-ai-chatbots-abandon-safe-medical-advice-when-users-push-back/) —— sycophancy 的实证研究——对你设计 Agent 的拒答与坚持逻辑有直接参考价值。
  _Anthony Ha_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
