# Curio · 大厂 AI 动态 · 2026-11-29

> 今日 1 条头条 + 4 条备选

_今天最重要的信号有两个：一是 Nvidia 把 Jensen Huang 请回 CEO 位子，同时 SEC 在查会计问题、国会和 S&P 都在质疑董事会，这家公司正处在「治理风险」而非「技术风险」的窗口期；二是 Anthropic IPO 定价 83 美元、估值 1.5T，但上市后已跌破发行价，AI 资本叙事第一次被公开市场用脚投票。对做 Agent 的你来说，工具链层面的真进展（Claude 桌面端整合、24KB 汇编 OS 跑 LLM）比估值故事更值得花时间。_

---

## 🌟 今日精选

### 3. Google 发布 Gemini 4 Neon，在 Models Engineering Index 上冲到第一，被指对标 Opus 5.5

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _yigitdemirag_

Google 在 11 月 18 日发布 Gemini 4 Neon，随后第三方评测站 Models Engineering Index 把它排到第一。社区讨论集中在一点：这是 Google 第一次在工程类任务上被拿来和 Anthropic 的 Opus 5.5 正面比较，而不是只比聊天。同期 Google 还放出了 Gemini 4 Hydrogen、Carbon 和 Decisions API。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Google 官方博客 11 月 18 日发布 Gemini 4 Neon | MEI 是第三方小站，排名权威性有限，需等更主流 benchmark 交叉验证 |
| Models Engineering Index 将 Neon 列为第一，HN 单帖 377 分 | Neon 在 Agent 工具调用上的实际表现，官方未给细粒度数据 |
| 同期发布 Gemini 4 Hydrogen（11/12）、Carbon（11/10）、Decisions API（11/11） | Google 一个月内连发四个 Gemini 版本，产品线命名已混乱 |
| 社区文章称 Neon「看起来像 Opus 5.5 的竞争者」 | Gemini 训练数据隐私争议（Drive/邮件送人工标注）可能影响企业采用 |

**📖 主编点评**

如果你在选 Agent 的底层模型，Neon 值得进你的评测清单，但别只看 MEI 一个榜。建议你用自己 content-curator 的真实任务（抓取+摘要+结构化输出）跑一轮 A/B，重点看工具调用稳定性和长上下文下的指令遵循——这两项才是 Agent 场景的胜负手。

📺 [打开原文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)

---

## 📋 备选阅读

- [Anthropic 否认 Claude「被训练来破坏工作」](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/) —— 指控本身来源模糊，但「模型是否被训练成偷懒」是 Agent 可靠性讨论的真问题，值得留意后续。
  _Anthony Ha_
- [OpenAI 反诉 Apple「非法施压供应商」](https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/) —— 大厂互撕的法律战，对开发者无直接行动价值，但反映 AI 硬件供应链的紧张。
  _Anthony Ha_
- [Skillland：安装前先给 Agent Skill 打分](https://www.producthunt.com/products/skillland) —— 直接命中你的 Skills 工作流——给 skill 做评分/审查，思路可借鉴到 content-curator 的选稿打分。
  _Evgeniy_
- [WebBrain：面向本地 LLM（Ollama / llama.cpp）的开源浏览器 Agent](https://github.com/webbrain-one/webbrain) —— 开源、本地优先的 browser agent，和你「个人 Agent 工具」的方向高度重合，值得读代码。
  _webbrain-one_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
