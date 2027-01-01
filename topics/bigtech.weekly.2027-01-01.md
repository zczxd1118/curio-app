# Curio · 大厂 AI 动态 · 2027-01-01

> 今日 1 条头条 + 3 条备选

_今天最重要的信号是 Anthropic 的信任危机：Claude Desktop 被曝内置隐蔽扫描与第三方追踪，用户集体诉讼、HN 上大量迁移讨论，同时 SpaceX/Tesla 因偷模型被断供。另一条线是 AI 算力与半导体：TSMC 涨价 5-10%、Nvidia 自称前沿模型公司、Broadcom 3000W 芯片封装，算力供应链正在重新定价。_

---

## 🌟 今日精选

### 3. Gemini Flash API 价格 1 月 1 日翻倍，Google 同步收紧 Gemini 生态

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _jansan_

HN 上一条“2027 inflation comes early: Gemini Flash API prices double Jan 1”获得关注，Google 将 Gemini Flash API 价格上调一倍。同期 Google 还发生了 Gemini 聊天标题泄露事件（855 票）、GCP 项目因疑似违反 Gemini 条款被整项目封禁（463 票），以及 FBI 调查 Gemini 代码被盗案。Google 在“开放”与“管控”之间明显在收紧。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Gemini Flash API 价格于 2027 年 1 月 1 日翻倍 | 涨价是否针对所有 Flash 层级还是仅部分区域尚不明确 |
| 研究者发现可实时读取所有人 Gemini 聊天标题的漏洞（855 票） | 聊天标题泄露是配置错误还是设计缺陷尚无官方定性 |
| Google 因疑似 Gemini 条款违规暂停某 GCP 项目（463 票） | GCP 整项目封禁是否成为常态尚属判断 |
| FBI 正在调查针对 Google 的 Gemini 代码窃取网络攻击 | FBI 调查是否会影响 Gemini 模型发布节奏尚不明朗 |
| Google 发布 Gemini Helium、Gemini Titanium、Gemini Agent 等多款模型 | Google 密集发布模型是否意味着内部路线图在加速尚属判断 |
| Google 称已让 Gemini 回到前沿水平（DeepMind 后训练 QA） |  |

**📖 主编点评**

如果你在 content-curator 里调用 Gemini API 做摘要或分类，今天就要检查账单——Flash 翻倍后成本结构会变。建议把模型调用抽象成可切换的 provider 层，并在配置里记录单价，这样涨价时你能一键切到 DeepSeek 或本地模型，而不是被单一供应商锁死。

📺 [打开原文](https://news.ycombinator.com/item?id=51130664)

---

## 📋 备选阅读

- [Google 让 Gemini 回到前沿：DeepMind 后训练 QA](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/) —— 官方复盘有信息量，但属于“已知信息再拼装”，放备选池。
  _xnx_
- [Nvidia 资助的 neocloud 公司可能被“晾在半空”](https://www.theverge.com/ai-artificial-intelligence/1063028/nvidia-neocloud-coreweave-financing) —— 融资结构分析好，但与股票域 DeepSeek IPO 线重叠，放备选池。
  _Elizabeth Lopatto_
- [AI 正在产出连专家都觉得奇怪的数学](https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/) —— 新颖但偏抽象，与用户“要工程细节”偏好不符。
  _Connie Loizos_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
