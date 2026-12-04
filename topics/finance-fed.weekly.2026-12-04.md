# Curio · 金融 · 2026-12-04

> 今日 1 条头条 + 2 条备选

_今天全网只有一个真正的信号：Jensen Huang 在参议院银行委员会的三小时听证会，把 Nvidia 从「AI 算力唯一供给方」拉进了政治与合规风险区——两党同时质疑其可信度，Warren 直接提到刑事移送。另一条被低估的线是资本端：Cognition 三个月内估值从 480 亿跳到 780 亿、Baseten 半年内估值翻倍到 300 亿，推理层正在成为新的估值高地。_

---

## 🌟 今日精选

### 5. Claude 上线 Personal Finance：把银行账户、支出与预算接进对话式 Agent

**[金融]** · ⭐⭐⭐⭐ · _Hacker News_

Anthropic 在 12 月 4 日发布 Claude 的 Personal Finance 功能，允许用户把个人财务数据接入 Claude 进行查询、分类与预算规划。这是 Claude 从「通用助手」向「有状态个人 Agent」延伸的一步，也是 MCP 类工具连接真实账户数据的消费级落地。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 功能名为 Personal Finance in Claude，官方文档已上线 | 具体接入哪些银行/数据源、是否走 Plaid 类聚合商，官方文档未完整披露 |
| 支持个人财务数据的查询、分类与预算规划 | 数据留存与模型训练使用的边界尚不清晰 |
| 由 Anthropic 官方发布，非第三方插件 | 与 Gemini 此前被曝「个人 Drive 文件流向人工标注员」的隐私争议形成对照 |
| HN 发布数小时内获得 92 分讨论 | 是否开放 MCP 接口供第三方扩展，目前未知 |

**📖 主编点评**

这条对你做 Agent 项目最有实操价值：Personal Finance 本质是一个「有状态 + 真实数据源 + 权限边界」的 Agent 样板。你可以在 content-curator 里借鉴它的结构——把「读什么源」和「写什么结论」拆成两个权限层，而不是让一个 Agent 全权处理。另外提醒一句：任何把真实账户数据接进模型的方案，先想清楚数据留存条款再动手。

📺 [打开原文](https://claude.com/resources/articles/introducing-personal-finance-in-claude)

---

## 📋 备选阅读

- [Goldman Sachs is seeing the first signs of AI taking American jobs](https://finance.yahoo.com/markets/article/goldman-sachs-is-seeing-the-first-signs-of-ai-taking-american-jobs-191438734.html) —— 高盛观察到 AI 替代岗位的早期信号，与你「AI 编程工具替代工时」的判断直接相关，但缺数据细节。
  _Yahoo Finance_
- [The Fed Is Worried AI Agents Could Trigger a Bank Run](https://gizmodo.com/the-fed-is-worried-ai-agents-could-trigger-a-bank-run-2000840566) —— 美联储担心 Agent 并发操作引发挤兑，是 Agent 权限设计的反面教材，做项目时值得想一层。
  _Gizmodo_

---

## 💬 觉得 金融 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
