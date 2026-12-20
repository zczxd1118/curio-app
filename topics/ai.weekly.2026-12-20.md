# Curio · AI · 2026-12-20

> 今日 1 条头条 + 5 条备选

_今天最重要的信号有两个：Nvidia 从卖卡转向按 GPU-小时出租服务器（$5/小时），同时内存价格推高 Micron 毛利率到 86.7%、2027 年产能已售罄——算力与内存的定价权正在重排。另一条是 Google 一周内连发 Gemini Helium/Titanium/Agent，大厂模型迭代进入周更节奏，你的 Agent 项目选型需要重新评估。_

---

## 🌟 今日精选

### 5. 14K Star 开源 Claude Code 桌面端 cc-haha：5 个 AI Agent 分工做开发，队长拆任务

**[AI]** · ⭐⭐⭐⭐ · _程序员阿江-Relakkes_

开源项目 cc-haha（14K Star）演示了 Agent Teams：一个开发需求进来，队长 Agent 拆任务，前端、后端、测试、Code Review 四个成员分工推进，成员做完可继续领任务并直接给队友发消息。这是目前少见的、有真实任务演示的多 Agent 协作工程实现，不是概念图。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| cc-haha 是开源 Claude Code 桌面端，GitHub 14K Star | 多 Agent 协作的实际 token 消耗与失败率未在视频中量化 |
| Agent Teams 模式：队长拆任务，前端/后端/测试/Code Review 分工 | 队长拆任务的 prompt 模板是否开源、可复现，尚不明确 |
| 成员完成工作后可继续领取可执行任务，并直接给队友发消息 | 与 Claude Code 官方子 Agent 能力的差异是互补还是重复，需对比 |
| 视频用真实开发任务演示从组队到共享任务的完整流程 | 14K Star 项目的长期维护性存疑，个人维护者风险需评估 |
| 项目由 UP 主持续维护，上一期演示的是自动操作电脑 |  |

**📖 主编点评**

你的 content-curator 如果要做多 Agent 编排，cc-haha 的“队长拆任务 + 成员领任务 + 队友直连消息”是一个可直接借鉴的架构，比抽象的方法论有用。建议先 clone 看它的任务队列和消息传递实现，再决定要不要在自己的项目里复刻——重点看它怎么处理 Agent 之间的上下文隔离。

📺 [打开原文](http://www.bilibili.com/video/av117276346946735)

---

## 📋 备选阅读

- [Claude Code 从 0 到 1 全攻略：装环境、接 MCP、写 Skill、拆子智能体、配 Hooks](http://www.bilibili.com/video/av117642291582518) —— 覆盖 MCP/Skill/Hooks/子 Agent 全链路，工程细节密度高，适合当参考手册而非头条。
  _大模型分享员_
- [Vibe Coding 时代，绝对不要逐行读 AI 写的代码](http://www.bilibili.com/video/av117805064198008) —— 12 月 18 日新发：测试保证外部行为、review 保证内部实现，观点鲜明但时长偏短。
  _子时以后_
- [把 Gemini 网页端变成 Coding Agent：单文件 Rust 网关 GemLatch](http://www.bilibili.com/video/av117725355576219) —— MIT 协议开源、0 插件、官方 MCP，省 90% 主力额度的思路有工程巧思。
  _最魔最奶の龙_
- [Claude Code 接入微信：一行命令 cc-connect 远程开发](http://www.bilibili.com/video/av116350093694897) —— 手机端发消息让 AI 写代码修 Bug，远程开发工作流的一个具体实现。
  _下班学AI_
- [AI Agent 初体验：用 STM32C5DevSkills 让 Agent 完成工程创建到烧录](http://www.bilibili.com/video/av117529699682124) —— 嵌入式场景的 Agent 实践，对电子信息工程背景的你比纯 Web 教程更对口。
  _keysking_

---

## 💬 觉得 AI 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
