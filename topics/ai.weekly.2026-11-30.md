# Curio · AI · 2026-11-30

> 今日 1 条头条 + 1 条备选

_今天两条主线：一是 Nvidia 的权力戏码——Jensen Huang 被董事会重新任命为 CEO，同时本周要赴国会作证，SEC 会计调查、Polymarket 内幕交易、对华走私芯片四起联邦案件全缠在一起，这是产业级不确定性；二是 Anthropic IPO 从 1.5T 定价一路跌破 83 美元发行价，AI 资本周期第一次出现真实的定价裂缝。你的 AI 工程线今天偏弱，候选池里几乎全是教程类，只有 Claude Code 桌面端整合和 DeepSeek Harness 实测值得看。_

---

## 🌟 今日精选

### 4. Claude 桌面端把 Code、Design、Cowork 收进同一个客户端，配 Opus 5.5 已成完整形态

**[AI]** · ⭐⭐⭐⭐ · _技术爬爬虾_

技术爬爬虾这期拆的是 Claude Desktop 最近一轮更新：Claude Code 从纯命令行工具变成了桌面客户端的完整形态，同时把 Claude Design 和 Claude Cowork 的办公能力并进来，底层跑 Opus 5.5。这是 Anthropic 在"Agent 作为产品"这条路上最具体的一次形态收敛。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Claude Desktop 已整合 Claude Code 的编程能力 | 桌面端与 CLI 版本在权限模型上是否一致，视频未完整覆盖 |
| 同一客户端内包含 Claude Design 与 Claude Cowork 办公能力 | Cowork 的实际任务边界（能操作哪些本地文件）尚不明确 |
| 底层模型为 Opus 5.5 | Opus 5.5 在长任务上的稳定性缺乏量化数据 |
| Claude Code 从 CLI 演进为桌面 GUI 形态 | 多能力塞进一个客户端后的资源占用未测试 |

**📖 主编点评**

你的 content-curator 如果还在 CLI 里跑，值得花 20 分钟看这期，重点看它的权限与后台任务部分——桌面端的常驻形态可能比 CLI 更适合做定时抓取 + 摘要这种长驻 Agent。看完直接在自己的项目里试一次 hook 配置。

📺 [打开原文](http://www.bilibili.com/video/av117580048108571)

---

## 📋 备选阅读

- [DeepSeek Harness 与 Claude Code 同模型实测对比](http://www.bilibili.com/video/av117100337236191) —— 同一个 DeepSeek Pro 0813 模型在两个 harness 里跑同样任务，看工具链对结果的影响，工程向但发布于 8 月，新颖度不足。
  _程序员晓刘_

---

## 💬 觉得 AI 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
