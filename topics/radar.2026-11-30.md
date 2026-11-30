# Curio 趋势雷达 · 2026-11-30

> 你的私人主编 · 今日跨域精选 5 条头条 + 15 条备选

_今天两条主线：一是 Nvidia 的权力戏码——Jensen Huang 被董事会重新任命为 CEO，同时本周要赴国会作证，SEC 会计调查、Polymarket 内幕交易、对华走私芯片四起联邦案件全缠在一起，这是产业级不确定性；二是 Anthropic IPO 从 1.5T 定价一路跌破 83 美元发行价，AI 资本周期第一次出现真实的定价裂缝。你的 AI 工程线今天偏弱，候选池里几乎全是教程类，只有 Claude Code 桌面端整合和 DeepSeek Harness 实测值得看。_

---

## 🌟 AI 算力 / 半导体

### 1. Nvidia 董事会重新任命 Jensen Huang 为 CEO，本周他将赴国会两院作证

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _alanwong_

官方新闻稿确认董事会已恢复 Huang 的总裁、CEO 与董事身份，距他辞职不到两周。同一周他要在参众两院接受质询，Nvidia 总法律顾问 Tim Teter 也将面对众议院部分委员会。这不是一次普通的人事回摆——它把一个公司治理问题直接升级成了国家安全议题。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 官方新闻稿确认董事会重新任命 Huang 为总裁、CEO 及董事 | 董事会为何在两周内反转，公开文件没有给出完整理由 |
| Huang 本周将分别在参议院与众议院作证，总法律顾问 Tim Teter 同场 | 国会质询是否会演变为对华出口管制的进一步收紧，尚不明朗 |
| 此前 SEC 已就潜在会计问题对 Nvidia 展开调查 | SEC 会计调查的实质指向（收入确认还是关联交易）未披露 |
| 四起联邦案件已追踪到约 9.74 亿美元的 Nvidia 芯片与服务器流向中国 | Polymarket 上两个账户靠这次回归获利 34 万美元，是否构成内幕交易仍在调查 |
| 前 Nvidia 合作方 Megaspeed 被美国商务部列入出口禁令 | Huang 回归后对华销售策略是否调整，公司未表态 |

**📖 主编点评**

你如果关注算力供应链，这周的关键不是看新闻标题，而是盯国会听证会的问答记录——出口管制的口径变化会直接决定明年国内可拿到的卡型。别把它当八卦看，这是你判断推理成本曲线的一个输入变量。

📺 [打开原文](https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director)

---

## 🌟 股票

### 2. Anthropic 跌破 83 美元发行价，1.5T 估值叙事在上市一周内瓦解

**[股票]** · ⭐⭐⭐⭐⭐ · _thm_

Reuters 报道 Anthropic 股价已跌破 83 美元的 IPO 发行价，此前它以接近 2T 的估值挂牌。承销银行据报已关闭了原本用于稳定股价的仓位。从 1.1T 到 1.7T 的估值预期在几周内反复下修，这是这一轮 AI 资本周期第一次出现公开的定价裂缝。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Anthropic IPO 定价 83 美元/股，对应约 1.5T 估值 | 跌破发行价是短期流动性问题还是估值逻辑重估，尚无定论 |
| 上市首日一度冲至接近 2T 估值 | 9000 亿支出承诺与收入增速能否匹配，招股书未给明确路径 |
| 股价随后跌破发行价，Reuters 称首日涨势已瓦解 | Michael Burry 称其"拿存在性赌乐观"，这类空头观点是否成立待验证 |
| 承销银行关闭了用于稳定股价的仓位 | 承销稳定仓关闭后股价下限在哪里，市场没有共识 |
| IPO 文件披露季度人力成本 17 亿美元，人均月成本约 10.7 万美元 | 对下游 AI 创业公司融资环境的传导幅度尚不清晰 |
| IPO 前已披露 9000 亿美元的 AI 支出承诺 |  |

**📖 主编点评**

这条对你做 content-curator 有间接但真实的含义：如果 AI 资本进入收缩期，免费额度和 API 价格战会先变，你依赖的模型成本结构可能上移。建议现在就把项目里对单一模型供应商的硬依赖抽成可切换层，别等到涨价再改。

📺 [打开原文](https://www.reuters.com/business/anthropic-breaks-below-83-ipo-price-debut-rally-unravels-2026-11-24/)

---

## 🌟 大厂 AI 动态

### 3. Amazon 推出 Quick Docs / Sheets / Slides，正式向 Microsoft 365 与 Google Workspace 开火

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _Jess Weatherbed_

Amazon 发布了一套办公应用：Quick Docs、Quick Sheets、Quick Slides，挂在 AWS 之下。这是 Amazon 第一次正面进入文档协作市场，对手是已经跑了十几年的 Microsoft 365 和 Google Workspace。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Amazon 发布 Quick Docs、Quick Sheets、Quick Slides 三件套 | AI 能力是内嵌在编辑器里还是走独立 API，报道未展开 |
| 产品归属 AWS 体系 | 定价与是否捆绑 AWS 客户，官方未公布细节 |
| 定位明确对标 Microsoft 365 与 Google Workspace | 企业迁移成本极高，短期内难以撼动现有格局 |
|  | 是否支持开放格式与第三方模型接入，尚不清楚 |

**📖 主编点评**

你如果做 Agent 类 side project，值得留意它的 API 形态——办公套件是 Agent 落地最现实的场景之一，Amazon 若开放文档读写接口，会是一个比 Google Docs 更容易接入的入口。先加进观察列表，别急着迁移。

---

## 🌟 AI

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

## 🌟 金融

### 5. Aschenbrenner 的 Situational Awareness 向投资人承认三季度亏损 65%

**[金融]** · ⭐⭐⭐⭐ · _vismit2000_

WSJ 报道，Leopold Aschenbrenner 的基金 Situational Awareness 告知投资人第三季度亏损 65%。这只基金此前以重仓 AI 基础设施与算力叙事著称，是这一轮 AI 多头最激进的代表之一。65% 的单季回撤，比 Anthropic 破发更能说明 AI 交易拥挤度的问题。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Situational Awareness 向投资人披露三季度亏损 65% | 亏损具体来自哪些持仓，披露未细化 |
| 该基金以重仓 AI 与算力相关标的闻名 | 是杠杆放大还是单纯方向错误，尚不清楚 |
| 亏损数据由 WSJ 报道，来自对投资人的披露 | 是否触发赎回条款与后续清盘风险，未公开 |
|  | 对同类 AI 主题基金的传染效应待观察 |

**📖 主编点评**

这条和 Anthropic 破发放一起看，是一个信号：AI 资产的定价正在从叙事驱动回到现金流驱动。你不用去抄底，但应该把"AI 融资环境收紧"当成一个前提假设，重新审视你项目里对免费额度和低价 API 的依赖。

📺 [打开原文](https://www.wsj.com/finance/investing/aschenbrenners-situational-awareness-tells-investors-it-lost-65-in-third-quarter-de8e9797)

---

## 📋 备选池

### AI 算力 / 半导体

- [TSMC 的 A14 1.4nm 级节点已准备好接设计](https://www.tomshardware.com/tech-industry/semiconductors/tsmcs-a14-1-4nm-class-node-is-ready-for-chip-design-boost-cells-promise-14-percent-performance-uplift-or-23-percent-power-cut-over-n2p) —— 比 N2P 提升 14% 性能或降 23% 功耗，是制程路线图的硬事实，但离你太远，放备选。
  _gmays_
- [三星将于 2 月展示 500+ 层 NAND，单 die 1.5Tb](https://www.tomshardware.com/pc-components/ssds/samsung-to-reveal-500-plus-layer-nand-with-1-5tb-per-die-in-february-50-percent-more-capacity-per-chip-and-21-percent-faster-i-o-than-its-400-plus-layer-design) —— ISSCC 2027 议题，密度 42 Gb/mm²、每 pin 6.8 Gb/s，存储成本曲线的长期变量。
  _Shane Downing_
- [Nvidia 据报再砍 Q4 游戏 GPU 供应 20-30%](https://videocardz.com/newz/nvidia-reportedly-cuts-gaming-gpu-supply-by-another-20-30-for-q4) —— 算力优先挤压消费级产能，如果你近期要装机或买卡，这是价格信号。
  _extasetoi12_
- [nvdriver：面向 Nvidia GPU 的 clean-room 开源 Rust 内核驱动](https://github.com/QuixiAI/nvdriver) —— 工程向，Rust 写内核驱动，和你电子信息背景相关，但今天只有 56 分，先记着。
  _rreyes1979_

### 大厂 AI 动态

- [Google CEO 承诺复核因 Gemini 导致的账号封禁](https://twitter.com/sundarpichai/status/2127253022636130380) —— 多起 Gemini 相关账号封禁引发反弹，Sundar 亲自回应，说明大厂 AI 风控误伤已成规模问题。
  _cft_
- [泄露的 Gemini API Key 可能导致整个 Google 账号被封](https://twitter.com/edandersen/status/2127012038471987306) —— 和上一条同源，对你直接有用：别把 API Key 硬编码进 side project 的公开仓库。
  _nomilk_
- [Anthropic 否认 Claude 被"训练来破坏工作"](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/) —— 针对 Claude 故意搞坏特定任务的指控，Anthropic 出面否认，值得留意后续是否有实证。
  _Anthony Ha_
- [OpenAI 反诉苹果"非法施压供应商"](https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/) —— 苹果今夏起诉 OpenAI 后的反击，两家在硬件供应链上的博弈开始公开化。
  _Anthony Ha_
- [Rocket：印度版 Lovable / Replit 关停](https://techcrunch.com/2026/11/29/rocket-an-indian-rival-to-lovable-and-replit-is-shutting-down/) —— Accel 与 Salesforce Ventures 投过，融资轮被取消后只剩几个月跑道，vibe coding 赛道开始出清。
  _Jagmeet Singh_

### 股票

- [纳斯达克抹平 2026 年全部涨幅](https://www.cnbc.com/2026/11/19/stock-market-today-live-updates.html) —— 和 Anthropic 破发、Situational Awareness 巨亏是同一条线，AI 交易的宏观背景板。
  _mv4_
- [Net Interest：供需之间——在 AI 经济里寻找均衡](https://www.netinterest.co/p/supply-and-demand) —— Marc Rubinstein 用银行视角拆 AI 经济的供需结构，长文，适合周末读。
  _Marc Rubinstein_

### 金融

- [美联储担心 AI Agent 可能触发银行挤兑](https://gizmodo.com/the-fed-is-worried-ai-agents-could-trigger-a-bank-run-2000840566) —— Agent 规模化后的系统性风险讨论，概念阶段但方向值得记一笔。
  _pera_
- [Visa、Mastercard 与 JPMorgan 客户数据被黑客泄露](https://www.wsj.com/finance/banking/visa-mastercard-and-jpmorgan-customer-data-leaked-by-hackers-3b5a0f87) —— 支付链路的集中式数据风险，规模待确认，先关注后续披露。
  _mikhael_

### 电子信息与芯片

- [Polymarket 上 Jensen Huang 回归事件的内幕交易调查](https://deucalionn.vercel.app/polymarket-delit-initie-jensen-huang-nvidia/) —— 两个账户靠这次人事变动赚超 34 万美元，预测市场的信息泄露问题第一次被具体追踪。
  _oska_

### AI

- [DeepSeek Harness 与 Claude Code 同模型实测对比](http://www.bilibili.com/video/av117100337236191) —— 同一个 DeepSeek Pro 0813 模型在两个 harness 里跑同样任务，看工具链对结果的影响，工程向但发布于 8 月，新颖度不足。
  _程序员晓刘_

---

## 💬 反馈

觉得选稿好/不好？想多看/少看哪类？[提一条 GitHub Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
