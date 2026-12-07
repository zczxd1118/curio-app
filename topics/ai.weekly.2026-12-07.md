# Curio · AI · 2026-12-07

> 今日 1 条头条 + 0 条备选

_今天最重要的信号有两个：一是 Nvidia 的治理危机从"人事八卦"升级成财务问题——延迟季报、称 PwC 审计不再可靠、披露内控重大缺陷，这比黄仁勋复任本身严重得多；二是 TSMC 的 C.C. Wei 当面把全球算力短缺的锅甩给 ASML、Lam、AMAT 的设备供给，说明瓶颈已从晶圆需求转到设备产能。AI 应用侧则是另一条线：vibe coding 创业公司 Anything 在估值 1 亿美元一年后关停产品，泡沫开始出清。_

---

## 🌟 今日精选

### 5. DeepSeek 开源 Super-agent（Harness 团队），鱼皮实测：和传统 Agent 的差别到底在哪

**[AI]** · ⭐⭐⭐⭐ · _程序员鱼皮_

DeepSeek Harness 团队开源了 Super-agent，鱼皮这期做了实测拆解：它和传统 Agent 的架构差异、工作方式、以及是否真能提升效率。这是近期国产开源 Agent 框架里信息密度较高的一条，且带实测而非纯介绍。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| DeepSeek Harness 团队开源了 Super-agent | "Super"的具体技术定义（是否指多 Agent 编排/自反思循环）需看源码确认 |
| 视频对其架构与传统 Agent 的差异做了拆解 | 开源协议的商用限制未在视频中说明 |
| 内容含实际使用效果评估，非纯概念介绍 | 实测结论受单一人任务影响，泛化性待验证 |
| 同期另有开发者用同一 DeepSeek Pro 模型在 Claude Code 与 DeepSeek Harness 中做同任务对比 | 与 Claude Code 的差距是模型差距还是 harness 差距，仍需更多对照实验 |

**📖 主编点评**

你正在搭 Agent，这条的价值不在结论而在对照方法：同一个模型换 harness，效果差多少。建议你自己复现一次——用同一个 prompt 在 Claude Code 和 DeepSeek Harness 各跑一遍你的 curator 任务，记录工具调用次数和失败点。这个对照实验本身就是简历上很硬的一段。

📺 [打开原文](http://www.bilibili.com/video/av117564076202051)

---

---

## 💬 觉得 AI 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
