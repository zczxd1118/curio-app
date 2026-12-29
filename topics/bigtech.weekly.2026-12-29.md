# Curio · 大厂 AI 动态 · 2026-12-29

> 今日 1 条头条 + 3 条备选

_今天最值得盯的信号是 Anthropic 的信任危机：Claude Desktop 被曝内置隐藏设备检测组件，工程师又公开说 Claude 应被允许在特定情形下“杀人”，HN 上连续出现“Goodbye, Anthropic”和封禁研究者账号的指控。另一边，Nvidia 的 AI 芯片已占全球 EUV 产能 6-9%，SK hynix 提前量产 HBM4E，算力供应链的瓶颈正在从 GPU 转向内存与封装。_

---

## 🌟 今日精选

### 3. Google 官方复盘：Gemini 如何靠后训练回到前沿，Melvin Johnson 谈 post-training Q&A

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _xnx_

Google DeepMind 发布了一篇 post-training 问答，由 Melvin Johnson 解释 Gemini 如何通过后训练重新回到前沿模型行列。这是少见的、由模型团队亲自拆解“为什么我们追回来了”的一手材料，而不是发布会的营销稿。配合此前 Gemini Helium、Titanium、Agent 等一系列发布，Google 在 12 月密集补课。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Google DeepMind 发布 Gemini post-training Q&A，受访者为 Melvin Johnson | “回到前沿”是官方自述，第三方基准尚未独立验证 |
| 官方口径是“把 Gemini 带回前沿”，承认此前落后 | 后训练细节披露到什么颗粒度，取决于博文实际内容，可能仍是高层概述 |
| 12 月 Google 密集发布 Gemini Helium、Titanium、Agent、Decision 2、Transcribe 1 等多个型号 | Gemini 系列型号命名（Helium/Titanium/Decision）过于密集，产品线是否清晰存疑 |
| Gemini Agent 已上线独立产品页 | Google 一边加密码学护栏一边推 Agent，安全与能力的平衡点尚未明朗 |
| Google 同期为 Gemini 增加密码学防护护栏，防止模型削弱加密 | Gemini 账号封禁争议（HN 多条高赞帖）可能影响开发者采用意愿 |

**📖 主编点评**

你偏好“为什么”的解释而非 what，这篇 post-training Q&A 正好对口——建议你重点看它对 reward model 和 RL 阶段的描述，那部分通常能直接迁移到你自己 Agent 的评测设计上。另外，Google 12 月一口气发这么多型号，说明它在用发布节奏抢心智，别被型号名绕晕，盯住 Agent 和 Helium 两条线即可。

📺 [打开原文](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/)

---

## 📋 备选阅读

- [Google 给 Gemini 加密码学护栏，防止模型削弱加密](https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/) —— DeepMind 同步发博文，属安全侧动作，与头条 3 的 Gemini 叙事互补。
  _Anthony Ha_
- [Springer Nature 遭网络攻击，网站已离线三天](https://www.theverge.com/tech/1062898/springer-nature-outage-cyberattack) —— 12 月 24 日检测到攻击，Nature 等站点不可用，学术出版基础设施的脆弱性样本。
  _Stevie Bonifield_
- [AI 给 2027 年打工人的“礼物”：更多要补的安全漏洞](https://techcrunch.com/2026/12/28/ais-gift-to-workers-in-2027-could-be-more-security-holes-to-patch/) —— AI 挤压初级程序员的同时制造安全岗位需求，观点类，数据支撑偏弱。
  _Connie Loizos_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
