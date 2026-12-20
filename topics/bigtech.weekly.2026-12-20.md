# Curio · 大厂 AI 动态 · 2026-12-20

> 今日 1 条头条 + 6 条备选

_今天最重要的信号有两个：Nvidia 从卖卡转向按 GPU-小时出租服务器（$5/小时），同时内存价格推高 Micron 毛利率到 86.7%、2027 年产能已售罄——算力与内存的定价权正在重排。另一条是 Google 一周内连发 Gemini Helium/Titanium/Agent，大厂模型迭代进入周更节奏，你的 Agent 项目选型需要重新评估。_

---

## 🌟 今日精选

### 2. Google 一周连发 Gemini Helium、Titanium、Agent：模型迭代进入周更节奏

**[大厂 AI 动态]** · ⭐⭐⭐⭐⭐ · __hmj_

Google 在 12 月 14-18 日连续发布 Gemini Agent、Decision 2、Titanium（前沿网络安全防御）、Helium 四个模型/产品，HN 单条最高 818 分。Helium 的官方文档同步上线 Google Cloud，说明这不是预览而是可调用产品。大厂模型发布从季度节奏压缩到周更，选型窗口正在变短。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Gemini Helium 于 12 月 18 日发布，HN 818 分，Google Cloud 文档同步上线 | Helium 与 Titanium 的具体能力边界（上下文长度、工具调用、定价）尚未在公开材料中完整披露 |
| Gemini Titanium 定位前沿网络安全防御，12 月 16 日发布，743 分 | 周更节奏是否可持续，还是年末冲量，需观察 1 月发布频率 |
| Gemini Agent 产品页 12 月 14 日上线，636 分 | Gemini Agent 与 Claude Code / OpenAI 的 Agent 产品在 MCP 兼容性上的差异未确认 |
| Gemini Decision 2 与 Gemini Transcribe 1 同周发布 | Titanium 的“网络安全防御”定位是否面向企业 API 还是仅内部使用，尚不明确 |
| Gemini Live 1 / Live Duplex 1 于 12 月 16 日发布 |  |

**📖 主编点评**

你的 content-curator 如果绑定了某个模型做摘要或分类，现在应该把模型层做成可切换的抽象——Google 一周四个模型，硬编码任何一个都会在两周内过时。优先读 Helium 的 Cloud 文档，看它是否支持 MCP 或工具调用，这直接决定你的 Agent 能不能复用现有 Skills。

📺 [打开原文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)

---

## 📋 备选阅读

- [Anthropic 限制 AI 研究：为安全还是为削弱竞争对手](https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/) —— Anthropic 自己说“这个做法不会受欢迎”，安全与竞争动机的边界值得追问。
  _Anthony Ha_
- [OpenAI 给 ChatGPT 加上实时视频通话](https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/) —— 手机摄像头实时看环境问答，多模态交互从文本走向视觉，但未提延迟与隐私。
  _Ivan Mehta_
- [ChatGPT 的 Skydive 语音控制登陆 Windows](https://www.theverge.com/ai-artificial-intelligence/1059712/openai-chatgpt-skydive-windows-voice-control) —— macOS 之后一周内上 Windows，语音控制电脑的入口战开打。
  _Jay Peters_
- [FTC 与 DOJ：反向 acquihire 必须走反垄断审查](https://www.theverge.com/policy/1059671/ftc-doj-reverse-acquihires-antitrust) —— 大厂“买人不买公司”的 AI 人才收割路径被堵，影响初创退出策略。
  _Jay Peters_
- [Stratechery：Widgets and Workbenches（2026.51）](https://stratechery.com/2026/widgets-and-workbenches/) —— Ben Thompson 周报：AI 世界的设备未来、Skydive 与 Claude Widgets、Jassy 谈 Agent。
  _Ben Thompson_
- [Google 因疑似 Gemini 条款违规暂停整个 GCP 项目](https://canarics.com/blog/google-suspended-our-gcp-project) —— HN 460 分：一个团队整个 GCP 项目被停，AI 服务条款的执行边界值得警惕。
  _attels33_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
