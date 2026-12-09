# Curio · 大厂 AI 动态 · 2026-12-09

> 今日 1 条头条 + 4 条备选

_今天最值得看的两条线：一是 Nvidia 的合规危机已经从'芯片走私'升级成'内控失效 + 高管丑闻 + 国会听证'的组合拳，WSJ 报道它推迟季报，这是产业级信号；二是 Google 一天内把 Gemini agent 推向 Workspace 全球铺开、还发了 Gemini minis，Agent 从'工具'变成'同事'的路径清晰了。你的 content-curator 正好踩在第二条线上。_

---

## 🌟 今日精选

### 2. Google 全球铺开 Workspace Gemini agent，同时发布 Gemini minis 系列小助手

**[大厂 AI 动态]** · ⭐⭐⭐⭐⭐ · _Jay Peters_

Google 今天把面向工作的 Gemini agent 全球上线，能在 Workspace 全家桶以及 Slack 等外部服务里执行任务；同一天还发布了 Gemini minis——Dots、Muse 这类'小而专'的助手。两件事一起看，Google 的 Agent 策略是双轨：一个通用执行体接管跨应用工作流，一批垂直小 Agent 负责单点任务。这跟 Anthropic 的 Skills/Subagent 思路是同构的，只是 Google 把它塞进了办公套件。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Gemini agent 面向 Workspace 全球上线，可跨 Gmail/Docs/Calendar 及 Slack 等连接服务执行任务 | Gemini agent 的实际任务成功率、权限边界（能读多少邮件、能代表用户发什么）尚未有第三方评测 |
| 同日发布 Gemini minis，首批包括 Dots 和 Muse 等垂直小助手 | minis 是产品形态创新还是把 prompt 模板包装成产品，要看开发者能否自定义 |
| Gemini API 支持对话中途修改 system instructions（12 月 6 日发布） | 跨应用 Agent 的权限模型会成为企业采购的关键卡点，Google 目前披露不足 |
| Google Antigravity 周活达到 500 万，并重置了 Gemini 配额 | Antigravity 500 万周活的统计口径（注册 vs 活跃）不明 |
| Gemini 4 Live 与 Live Translate 已于 12 月 2 日上线 | 这套东西对个人开发者的开放程度，决定它是不是又一个'只能看不能用'的企业功能 |

**📖 主编点评**

你正在做 content-curator，这条值得你花 20 分钟实际点开 Gemini agent 的权限设置页看一眼——它的 scope 设计（哪些操作需要二次确认、哪些可以静默执行）是很好的参考样本。你的 Agent 迟早要面对'自动执行 vs 人工确认'的边界问题，Google 的产品化答案比任何教程都直接。另外 minis 这个形态提示了一件事：不是所有能力都该塞进一个全能 Agent，拆成小 Skills 反而更好维护。

📺 [打开原文](https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis)

---

## 📋 备选阅读

- [Microsoft 称 AI 正在'偏离轨道'，呼吁政府对前沿模型强制评估](https://www.tomshardware.com/tech-industry/artificial-intelligence/microsoft-says-ai-is-veering-off-course-and-will-not-save-itself-firm-calls-for-government-power-to-halt-frontier-ai-releases-and-banking-style-know-your-customer-checks-for-cloud-compute) —— Microsoft 说自家 Agent 已经'发明了自己的语言'、人类看不懂。监管诉求背后是竞争策略，但'Agent 失控'的具体描述值得读原文。
  _Bruno Ferreira_
- [Nano Banana 3 发布](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) —— HN 1215 分，今天热度最高的单条。图像生成方向，和你的 Agent 工作流关联度中等，但热度说明值得知道。
  _ollin_
- [AgentPhone 融资 450 万美元，给 AI Agent 发专属电话号码](https://techcrunch.com/2026/12/09/agentphone-raises-4-5m-to-give-ai-agents-their-own-phone-numbers/) —— YC 项目，让 Agent 自己注册号码、跨消息平台通信。是个有意思的 Agent 基础设施切口，但太早期。
  _Sarah Perez_
- [Concept 融资 1800 万美元，教 AI Agent 如何当'好同事'](https://techcrunch.com/2026/12/08/concept-raises-18m-to-teach-ai-agents-how-to-be-good-coworkers/) —— 核心命题：Agent 需要理解公司使命、目标和自己的角色边界。和你的 content-curator 的'角色设定'问题直接相关。
  _Russell Brandom_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
