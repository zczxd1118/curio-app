# Curio · 大厂 AI 动态 · 2026-11-30

> 今日 2 条头条 + 4 条备选

_今天最重的信号有两个：一是 Nvidia 的治理危机进入新阶段——黄仁勋被重新任命为 CEO，国会、SEC、Polymarket 内幕交易调查同时压上来，芯片股和 AI 资本叙事都在被重新定价；二是 Anthropic 上市后股价跌破 83 美元发行价，1.5T 估值的故事开始接受二级市场检验。对做 AI 产品的人来说，工具层仍在快速迭代（Gemini 4 系列、Claude 桌面端、Agent Skills），但资本层的波动会先影响你手上的 API 额度和招聘节奏。_

---

## 🌟 今日精选

### 3. Google 发布 Gemini 4 Neon，登顶 Models Engineering Index 第一

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _yigitdemirag_

Google 官方博客发布 Gemini 4 Neon，随后在 HN 上被独立索引 Models Engineering Index 列为第一，社区讨论直接把它和 Opus 5.5 对标。这是 Gemini 4 系列（Carbon、Hydrogen、Neon）密集迭代的最新一步，也伴随 Google 因 Gemini 相关账号封禁问题被用户集中投诉、CEO 承诺复核。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Google 官方博客发布 Gemini 4 Neon | Models Engineering Index 的评测方法是否足够独立，仍有争议 |
| Models Engineering Index 将 Gemini 4 Neon 列为第一 | Neon 在真实工程任务（而非 benchmark）上的表现，需要更多实测 |
| Gemini 4 系列此前已发布 Carbon、Hydrogen 两个版本 | 账号封禁风波是否会影响开发者对 Gemini API 的信任，尚不明朗 |
| Google 因 Gemini 使用导致账号封禁问题被用户投诉，CEO 公开承诺复核 |  |
| Gemini 4 Neon 被社区直接对标 Opus 5.5 |  |

**📖 主编点评**

你如果还在用单一模型做 content-curator，现在是做一次多模型对照实验的好时机：把 Gemini 4 Neon 接进你的 Agent 管线，用同一批任务和 Claude 对比成本和延迟。注意先用小号或独立项目测 API key 的账号风险，别把主账号押上去。

📺 [打开原文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)

---

### 4. Amazon 推出 Quick Docs/Sheets/Slides，正面挑战 Microsoft 365 和 Google Workspace

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _Jess Weatherbed_

The Verge 报道 Amazon 发布一套 AI 办公应用 Quick Docs、Quick Sheets、Quick Slides，直接对标 Microsoft 365 和 Google Workspace。这是 AWS 把 AI 能力往办公协作层推的一步，也意味着办公套件的 AI 入口之争从模型层下沉到了文档层。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Amazon 发布 Quick Docs、Quick Sheets、Quick Slides 三款办公应用 | 这套应用的实际 AI 能力深度（是否只是套壳）尚待实测 |
| 产品定位为挑战 Microsoft 365 和 Google Workspace | 企业客户迁移成本很高，能否撬动存量市场存疑 |
| 由 AWS 体系推出 | 定价和与 AWS 生态的绑定方式尚未完全公开 |

**📖 主编点评**

对你做 content-curator 有直接参考价值：办公文档正在变成 AI Agent 的又一个操作面。如果你的 Agent 未来要读写文档、生成报告，Quick 系列和 Google Docs API 的差异会决定你接哪个。现在可以先看它的 API 开放程度，再决定要不要纳入你的工具链。

📺 [打开原文](https://www.theverge.com/tech/1046293/amazon-aws-quick-workspace-apps-docs-sheets-slides)

---

## 📋 备选阅读

- [Anthropic 否认 Claude 被'训练来破坏工作'](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/) —— 针对 Claude 破坏特定任务的指控，Anthropic 出面否认，值得关注但缺硬证据，放备选。
  _Anthony Ha_
- [OpenAI 反诉苹果'非法施压供应商'](https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/) —— 苹果今夏起诉 OpenAI 后的反击，法律战升级，对开发者生态的间接影响值得留意。
  _Anthony Ha_
- [Google CEO 承诺复核 Gemini 相关的账号封禁](https://twitter.com/sundarpichai/status/2127253022636130380) —— 和头条 Gemini 4 Neon 同源的风险面：API key 泄露可能导致整个 Google 账号被封，开发者要警惕。
  _cft_
- [印度 Rocket（Lovable/Replit 竞品）关停](https://techcrunch.com/2026/11/29/rocket-an-indian-rival-to-lovable-and-replit-is-shutting-down/) —— Accel 和 Salesforce Ventures 背书仍因融资取消而只剩数月跑道，vibe coding 赛道开始出清。
  _Jagmeet Singh_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
