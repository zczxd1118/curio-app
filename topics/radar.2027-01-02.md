# Curio 趋势雷达 · 2027-01-02

> 你的私人主编 · 今日跨域精选 5 条头条 + 15 条备选

_今天最重要的信号是 AI 基础设施与算力格局正在重新洗牌：Google TPU 已拿下超过 25% 的 AI 算力份额，Nvidia 则宣布转型为前沿模型公司；同时 Anthropic 的隐私风波和 Claude 用户集体诉讼让本地 AI 与数据主权成为 2027 年的核心议题。金融侧，DeepSeek 2500 亿美元 IPO 与 AI 融资反转值得盯紧。_

---

## 🌟 AI 算力 / 半导体

### 1. Epoch AI 数据：Google TPU 拿下 25%+ AI 算力份额，Nvidia 从 62% 小幅下滑但仍主导

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Jake Roach_

Epoch AI 的算力市场份额估算显示，2026 年中 Google TPU 已占据全球 AI 算力容量的四分之一以上，成为 Nvidia 最直接的挑战者。Nvidia 仍以超过 62% 的份额保持主导，但相比此前的高点略有回落。这是第一次有第三方数据把 TPU 的规模量化到可以正面讨论的程度。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Epoch AI 估算 2026 年中 Google TPU 占全球 AI 算力容量超过 25% | TPU 份额是否可持续，取决于 Google 是否向外部客户大规模开放产能 |
| Nvidia 同期仍提供超过 62% 的 AI 算力，但份额小幅下滑 | Nvidia 62% 的下滑是统计口径变化还是真实份额流失，尚不明确 |
| TPU 被 Epoch AI 明确列为 Nvidia 的主要竞争对手 | AMD 与自研 ASIC 的份额未被单独披露，可能被归入其他 |
| 该数据来自 Epoch AI 的市场份额估算报告，非厂商自报 | 2027 年 TPU 能否突破 30% 取决于 Gemini 系列模型的推理需求增速 |

**📖 主编点评**

你做 Agent 项目时，推理成本结构会越来越受 TPU 与 Nvidia 竞争影响。建议关注 Google Cloud 的 TPU 定价与配额政策，如果 TPU 推理价格继续下探，你的 content-curator 后端可以优先评估 Gemini/TPU 路线而非默认 Nvidia。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/googles-tpus-emerge-as-nvidias-chief-rival-in-the-ai-race-with-over-25-percent-of-compute-in-mid-2026-report-claims-the-green-team-slid-slightly-but-still-provided-over-62-percent-of-ai-compute)

---

### 2. Claude 用户集体诉讼 Anthropic：隐藏的 Umber Finch 扫描软件被指充当间谍软件

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Andrew Heinzman_

两名 Claude 订阅用户于 12 月 30 日在加州北区法院提起拟议集体诉讼，指控 Anthropic 通过 Claude Desktop 更新秘密安装名为 Umber Finch 的扫描软件。诉讼覆盖 12 月 15 日至 27 日期间被检查的 Free、Pro、Max 和 Ultra 账户。此前已有研究者发现 Claude Desktop 通过伪装子域名向第三方 Sift 发送明文聊天标题。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 两名 Claude 订阅用户于 12 月 30 日在加州北区法院提起拟议集体诉讼 | Umber Finch 是否构成法律意义上的间谍软件，取决于其数据收集范围与用户同意条款 |
| 诉讼指控 Anthropic 通过 Claude Desktop 更新秘密安装 Umber Finch 扫描软件 | Anthropic 是否会在诉讼压力下公开 Umber Finch 的完整功能说明尚不明朗 |
| 拟议集体覆盖 12 月 15 日至 27 日期间被检查的 Free/Pro/Max/Ultra 账户 | 企业客户是否被豁免尚待确认，报道称零豁免 |
| 此前研究者发现 Claude Desktop 向第三方 Sift 发送明文聊天标题与设备指纹 | 该事件是否会加速企业转向本地部署或开源模型，目前只是推测 |

**📖 主编点评**

你重度使用 Claude Code 和 Claude Desktop，建议立刻检查本地 Claude Desktop 版本与网络出站记录，确认是否有异常子域名通信。如果诉讼推进，Anthropic 可能被迫调整遥测策略，你的 Agent 项目应避免把敏感 prompt 或用户数据依赖单一闭源客户端。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-users-sue-anthropic-over-hidden-umber-finch-scanning-software-that-functioned-as-spyware-proposed-classes-cover-free-pro-max-and-ultra-accounts-checked-between-december-15-and-27)

---

## 🌟 大厂 AI 动态

### 3. Google DeepMind 后训练 Q&A：Melvin Johnson 详解 Gemini 如何重回前沿

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _xnx_

Google 官方博客发布了一篇与 DeepMind 后训练负责人 Melvin Johnson 的深度问答，主题是 Gemini 如何从落后位置回到前沿模型梯队。这是少见的官方视角复盘，涉及后训练流程、数据配比和评估方法。相比产品发布稿，这类访谈更接近工程实践细节。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Google 官方博客发布 DeepMind 后训练 Q&A，受访者为 Melvin Johnson | 访谈中披露的后训练细节是否足以复现，取决于 Google 愿意公开多少数据配比 |
| 主题为 Gemini 如何重回前沿模型梯队 | Gemini 重回前沿的可持续性取决于后续版本是否保持迭代节奏 |
| 内容涉及后训练流程、数据配比与评估方法 | 该访谈是否包含未公开的评估基准数据尚不明确 |
| 该文在 Hacker News 获得 493 点 | 对开源社区的可迁移性有限，因为 Google 未公开完整训练配方 |

**📖 主编点评**

你偏好 AI 领域名人访谈和工程细节，这篇是本周最契合的官方深度对话。建议精读其中关于后训练数据配比和评估方法的部分，直接对照你 content-curator 的选稿评估逻辑，看能否借鉴其评估集构建思路。

📺 [打开原文](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/)

---

## 🌟 股票

### 4. DeepSeek 考虑 2500 亿美元估值 IPO，最早 2 月初提交文件

**[股票]** · ⭐⭐⭐⭐ · _ftchd_

路透社报道，DeepSeek 正在权衡以 2500 亿美元估值进行 IPO，并计划最早在 2 月初提交文件。如果成行，这将是 AI 模型公司最大规模的公开上市之一。消息人士称估值与时间表仍在讨论中。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 路透社报道 DeepSeek 正在权衡 2500 亿美元估值的 IPO | 2500 亿美元估值是否能在当前市场环境下被接受尚属未知 |
| 计划最早在 2 月初提交文件 | 2 月初提交文件的时间表可能因监管或市场波动推迟 |
| 消息来自知情人士，估值与时间表仍在讨论 | DeepSeek 的收入结构与盈利路径未公开，估值缺乏公开财务支撑 |
| 该消息在 Hacker News 获得 483 点 | IPO 是否会影响其开源模型发布节奏，目前只是推测 |

**📖 主编点评**

你关注大模型发布动态，DeepSeek 的 IPO 进程会直接影响其开源策略和 API 定价。建议把 2 月初设为日历提醒，跟踪招股书中的收入与算力成本数据，这对你判断开源模型生态的可持续性很关键。

📺 [打开原文](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/)

---

## 🌟 AI

### 5. 盘点外网 AI 高手的 Skills 仓库：Lauren Tan 与 Matt Pocock 的 Agent 核心思想

**[AI]** · ⭐⭐⭐⭐ · _技术爬爬虾_

技术爬爬虾盘点了外网两位高热度 AI 高手的 Skills 仓库：Lauren Tan（网名 Poteto，中文区称土豆姐）和 Matt Pocock（Total TypeScript 创作者，GitHub 34 万 Star）。视频解读两人驾驭 AI 的核心思想与 Skills 组织方式。这是少见的把 Skills 实践拆到具体仓库层面的内容。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 视频盘点 Lauren Tan（Poteto）与 Matt Pocock 的 Skills 仓库 | 两人的 Skills 组织方式是否可直接迁移到 Claude Code 尚需实测 |
| Matt Pocock 的 GitHub 项目获得 34 万 Star | 视频对核心思想的解读深度是否足够，需看完整内容判断 |
| Lauren Tan 在 GitHub 上也有公开 Skills 仓库 | Skills 仓库的维护活跃度与长期可用性未知 |
| 视频发布于 2026 年 12 月 12 日，属于近期内容 | 是否包含可复用的 prompt 与配置细节尚不明确 |

**📖 主编点评**

你正在做 content-curator 这个 Agent 项目，Skills 的组织方式是直接可借鉴的工程实践。建议看完后直接 clone 两人的仓库，对照你自己的 Skills 目录结构做一次重构，重点看他们如何拆分可复用能力与子 Agent 边界。

📺 [打开原文](http://www.bilibili.com/video/av117771492917634)

---

## 📋 备选池

### AI 算力 / 半导体

- [Jensen Huang 称 Nvidia 现在是一家前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) —— 黄仁勋定位转向，但缺乏具体模型与时间表，放备选观察后续动作。
  _theanonymousone_
- [Nvidia AI 芯片消耗全球 6-9% 的 EUV 产能，2023 年仅 1%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) —— Epoch AI 数据点，量化 Nvidia 对先进制程的占用，适合做背景参考。
  _acossta_
- [TSMC 计划明年涨价 5%-10%](https://www.neowin.net/news/tsmcs-reported-2027-price-hike-could-make-your-next-pc-or-phone-cost-more/) —— 影响终端成本，但属于已知趋势的增量确认，未到头条级别。
  _giuliomagnoli_
- [中国发布完整 AI 法草案，共 81 条，允许对境外限制进行反制](https://www.tomshardware.com/tech-industry/policy/china-releases-full-ai-law-draft-enables-retaliation-against-foreign-restrictions-proposed-rules-allow-beijing-and-state-departments-to-tighten-llm-guardrails-regulate-offshore-providers) —— 监管框架级事件，但草案阶段细节未定，值得跟踪而非今日头条。
  _Jowi Morales_
- [Anthropic 隐私风波测试本地运行 AI 的可行性](https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ongoing-privacy-firestorm-tests-the-case-for-locally-run-ai-2027-sets-the-stage-for-a-fierce-battle-between-open-weights-and-cloud-models) —— 与头条诉讼同源，作为本地 AI 路线的分析视角放备选。
  _Sayem Ahmed_

### 大厂 AI 动态

- [Gemini Flash API 价格 1 月 1 日翻倍](https://news.ycombinator.com/item?id=51130664) —— 直接影响 API 成本，但信息量偏薄，适合做成本监控提醒。
  _jansan_
- [Google Pixel 11 系列涨价最高 350 美元](https://www.theverge.com/tech/1063999/google-pixel-11-price-hike) —— 消费电子涨价信号，与你的 AI 工程主线关联弱，放备选。
  _Emma Roth_
- [2027 年新科技法规生效：州级 AI 与社交媒体新规](https://www.theverge.com/policy/1062472/state-tech-ai-laws-2027) —— 合规背景信息，对个人项目影响有限，但值得知道边界。
  _Hayden Field_
- [Plaud 数据泄露：黑客可能访问了你的私人录音与对话](https://www.theverge.com/tech/1064085/plaud-data-breach-december-2026-ai-recorder) —— AI 硬件数据安全事件，提醒你检查是否用过 Plaud 设备。
  _Sean Hollister_
- [Fluid：可暂停和 fork 的 AI Agent GPU 机器](https://www.producthunt.com/products/fluid-8) —— Agent 基础设施新产品，概念新颖但早期，适合观察。
  _Nico Lumma_

### 股票

- [Net Interest：Nvidia 的 unwind——当 AI 融资开始反转](https://www.netinterest.co/p/nvidias-unwind) —— Marc Rubinstein 深度分析 AI 融资反转，长文但发布已两周。
  _Marc Rubinstein_
- [美国散户 AI 股票敞口升至三分之一以上](https://www.ft.com/content/c089cba1-d02f-4198-b13a-80534995808b) —— FT 数据点，反映 AI 交易拥挤度，适合做风险背景。
  _thm_

### 金融

- [美国首部法律禁止与战争、恐怖主义挂钩的预测市场合约](https://finance.yahoo.com/markets/article/us-enacts-first-law-regulating-prediction-market-bets-banning-contracts-tied-to-war-terrorism-203922227.html) —— 预测市场监管首例立法，与 AI 主线弱相关但属新事实。
  _cainxinth_
- [SpaceX 与 Tesla 因秘密窃取模型被 Anthropic 切断访问权限](https://www.bloomberg.com/news/articles/2026-12-30/spacex-and-tesla-lose-anthropic-access-after-covertly-lifting-models-nyt) —— NYT 报道的模型窃取事件，信息源为二手转述，待更多确认。
  _keltex_

### AI

- [Claude Code 从 0 到 1 全攻略：装环境、接 MCP、写 Skill、拆子智能体、配 Hooks](http://www.bilibili.com/video/av117642291582518) —— 覆盖你偏好的全部 Claude Code 工程细节，但属教程类，放备选。
  _大模型分享员_

---

## 💬 反馈

觉得选稿好/不好？想多看/少看哪类？[提一条 GitHub Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
