# Curio · 大厂 AI 动态 · 2027-01-02

> 今日 1 条头条 + 3 条备选

_今天最重要的信号是 AI 算力格局松动：Google TPU 已占 AI 算力 25%+，Nvidia 份额首次明显下滑；同时 Anthropic 隐私风波升级为集体诉讼，本地 AI 与开源权重重新被认真讨论。对你来说，Agent 工具链的工程细节（Claude Code 配置、MCP 实战）仍是最高性价比的阅读方向。_

---

## 🌟 今日精选

### 2. Claude 用户集体诉讼 Anthropic：隐藏的 Umber Finch 扫描软件被指间谍行为

**[大厂 AI 动态]** · ⭐⭐⭐⭐⭐ · _Andrew Heinzman_

两名 Claude 订阅者 12 月 30 日在北加州联邦法院提起集体诉讼，指控 Anthropic 通过 Claude Desktop 更新秘密安装名为 Umber Finch 的扫描软件。同期另一项调查发现 Claude Desktop 把明文聊天标题发给了第三方反欺诈公司 Sift。两件事叠加，把“AI 助手到底在本地读什么”推到了法律层面。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 12 月 30 日北加州联邦法院收到针对 Anthropic 的拟议集体诉讼 | Umber Finch 的实际功能边界尚未由法院或独立审计确认 |
| 诉讼覆盖 Free、Pro、Max、Ultra 账户，检查窗口为 12 月 15-27 日 | Anthropic 是否会在诉讼压力下公开完整遥测清单 |
| 研究者发现 Claude Desktop 通过伪装子域名向 Sift 发送明文聊天标题 | 企业客户是否会因此转向本地部署或自托管方案 |
| 遥测数据包含硬件指纹、时间戳和聊天 URL，企业客户无豁免 | 同类桌面 AI 客户端（Copilot、Gemini）是否存在类似遥测行为 |

**📖 主编点评**

你天天用 Claude Code 和 Claude Desktop 做项目，这件事值得你花 10 分钟检查自己的隐私边界。建议把敏感项目（简历、个人 Agent 代码）放到本地模型或至少确认 Anthropic 的遥测开关，别把“方便”当成默认。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-users-sue-anthropic-over-hidden-umber-finch-scanning-software-that-functioned-as-spyware-proposed-classes-cover-free-pro-max-and-ultra-accounts-checked-between-december-15-and-27)

---

## 📋 备选阅读

- [Gemini Flash API 价格 1 月 1 日翻倍](https://news.ycombinator.com/item?id=51130664) —— 直接影响你的推理成本，但信息量偏小，放备选提醒你查一下自己的账单。
  _jansan_
- [Google Pixel 11 全系涨价，最高涨 350 美元](https://www.theverge.com/tech/1063999/google-pixel-11-price-hike) —— 消费电子涨价信号，和 AI 算力成本传导有关，但对你项目无直接影响。
  _Emma Roth_
- [Plaud 数据泄露：黑客可能访问了你的私人录音和对话](https://www.theverge.com/tech/1064085/plaud-data-breach-december-2026-ai-recorder) —— AI 录音设备的数据泄露，提醒你注意 AI 硬件的隐私风险。
  _Sean Hollister_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
