# Curio 趋势雷达 · 2026-12-26

> 你的私人主编 · 今日跨域精选 5 条头条 + 15 条备选

_今天最重要的信号是 Nvidia 从芯片供应商转向前沿模型公司，同时 AI 融资开始出现反向信号：S&P 下调 Nvidia 评级、二手芯片市场出现 glut。对做 Agent 的你来说，模型能力扩散到 48GB 笔记本的速度比预期快，本地跑 Agent 的窗口正在打开。_

---

## 🌟 AI 算力 / 半导体

### 1. Jensen Huang 宣布 Nvidia 将转型为前沿 AI 模型公司，同时加入 Frontier Model Forum

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _theanonymousone_

Nvidia CEO Jensen Huang 公开表示 Nvidia 不再只是卖 GPU 的公司，而要成为前沿 AI 模型公司。同期 Nvidia 与 SpaceXSI 加入 Frontier Model Forum。这个转向发生在 S&P 下调 Nvidia 评级至 AA-、二手 AI 芯片市场出现 glut 的同一周，信号很密集。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Jensen Huang 公开表态 Nvidia 将定位为 frontier AI model company，不再只是芯片供应商 | Nvidia 做前沿模型是防御性动作还是真要跟 OpenAI 竞争，目前没有产品路线图 |
| Nvidia 与 SpaceXSI 同期加入 Frontier Model Forum，与 OpenAI、Anthropic 等并列 | 模型公司身份是否会与客户（云厂商、模型公司）产生渠道冲突，尚未明朗 |
| S&P 在 12 月 22 日将 Nvidia 信用评级下调至 AA- | S&P 下调评级与芯片 glut 是否意味着 AI 资本开支周期见顶，需要看下季度财报 |
| 二手 AI 芯片市场出现 glut，因美国新出口限制导致订单取消 | Frontier Model Forum 的成员资格是否带来监管话语权，还是只是公关姿态 |
| Nvidia 已发布 Nemotron Dory2.0 4B 等自研模型，4B 参数对标 Gemma 4 26B |  |

**📖 主编点评**

你该把 Nvidia 当成模型供应商来跟踪，而不只是硬件风向标。如果 Nvidia 真把 Nemotron 系列推到前沿水平，本地 Agent 的推理成本会再降一档。关注 Dory2.0 的 looped 架构论文，4B 对标 26B 的思路对你在 48GB 笔记本上跑 Agent 有直接参考价值。

📺 [打开原文](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda)

---

## 🌟 大厂 AI 动态

### 2. Google DeepMind 复盘 Gemini 如何回到前沿：post-training Q&A 首次公开训练细节

**[大厂 AI 动态]** · ⭐⭐⭐⭐⭐ · _xnx_

Google DeepMind 发布与 Melvin Johnson 的 post-training Q&A，解释 Gemini 如何从落后回到前沿。这是少见的官方训练细节披露，不是产品发布稿。同期 Gemini Helium、Titanium、Agent 等模型密集发布，Google 在 12 月明显加速。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Google DeepMind 官方发布 Gemini post-training Q&A，由 Melvin Johnson 回答训练细节 | post-training 细节披露是否足够具体到可复现，还是只停留在高层叙事 |
| 12 月内 Gemini 系列密集发布：Helium、Titanium、Agent、Decision 2、Transcribe 1、Live Duplex 1 | Gemini Agent 与 Claude Code / Codex 的 Agent 能力差距是否已缩小，缺少第三方评测 |
| Gemini Agent 产品页已上线，定位为 agent 能力入口 | Helium / Titanium 的命名体系是否对应不同能力档位，官方未给统一说明 |
| Gemini Titanium 定位 frontier cyber defense，面向安全场景 | Google 12 月密集发布是否为了赶在年底前锁定企业客户，动机尚不明确 |
| Nano Banana 3 在 HN 获得 1318 点，为 12 月最高热度 AI 发布之一 |  |

**📖 主编点评**

你应该读这篇 Q&A 的 post-training 部分，它比大多数 Gemini 发布稿更有工程价值。如果你在做 content-curator 的模型选型，Gemini Agent 值得开一个测试分支对比 Claude Code。注意 Google 12 月发布节奏异常密集，别被发布数量带偏，只看有训练细节的那几篇。

📺 [打开原文](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/)

---

## 🌟 AI

### 3. 盘点外网 AI 高手的 Skills 仓库：Lauren Tan 与 Matt Pocock 的 Agent 驾驭思路

**[AI]** · ⭐⭐⭐⭐ · _技术爬爬虾_

技术爬爬虾拆解了 Lauren Tan（土豆姐）和 Matt Pocock 的 Skills 仓库与核心思想。Matt 的 TypeScript 教程 Total TypeScript 在 GitHub 有 34 万 Star。这是中文区少见的、直接看外网高手 Skills 仓库结构的内容，不是工具合集。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Lauren Tan（Poteto）与 Matt Pocock 是近期外网热度最高的 AI 高手 | 两人的 Skills 仓库是否可直接复用到 Claude Code / Codex 工作流，视频未给完整配置 |
| Matt Pocock 的 Total TypeScript 在 GitHub 获得 34 万 Star | 34 万 Star 是 Total TypeScript 项目还是 Skills 仓库，需核实 |
| 视频拆解两人的 Skills 仓库结构与驾驭 AI 的核心思想 | Skills 思路是否适用于个人 Side Project 规模，还是只适合大团队 |
| 发布时间 2026-12-12，属于近期内容 | 视频是否包含具体 prompt 与目录结构截图，还是停留在思想层面 |
| 技术爬爬虾同期还有 Claude Code 桌面端全攻略等 Agent 实操内容 |  |

**📖 主编点评**

你正在做 content-curator，Skills 仓库结构是最直接的参考。建议直接去 GitHub 看两人的仓库目录，而不是只看视频。重点看他们怎么组织 Skill 的触发条件与复用边界，这比工具评测更有长期价值。

📺 [打开原文](http://www.bilibili.com/video/av117771492917634)

---

## 🌟 股票

### 4. DeepSeek 考虑 2500 亿美元估值 IPO，最早 2 月初递交文件

**[股票]** · ⭐⭐⭐⭐ · _ftchd_

Reuters 报道 DeepSeek 正在权衡 2500 亿美元估值的 IPO，最早 2 月初递交文件。同期 OpenAI 被曝年底收入冲刺未达内部目标。两家头部模型公司的资本动作在同一周出现，方向相反。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Reuters 报道 DeepSeek 考虑 2500 亿美元估值 IPO | 2500 亿美元估值是否包含 DeepSeek Harness 等工具链业务，报道未拆分 |
| 递交文件时间最早为 2027 年 2 月初 | 2 月初递交是否会被监管或市场窗口推迟，目前只是 people say |
| OpenAI 年底收入冲刺未达内部目标（WSJ 报道） | OpenAI 收入未达标是否影响其下一轮融资估值，尚无官方回应 |
| Anthropic IPO 被 Net Interest 定义为 credit event | DeepSeek IPO 对国内 AI 工具生态（Harness、Super Agent）是利好还是分心，需观察 |
| 美国散户对 AI 股票的敞口已超过三分之一（FT 报道） |  |

**📖 主编点评**

你用的 DeepSeek Harness 和 Super Agent 如果随 IPO 被拆分或商业化，工具链的免费窗口可能收窄。建议现在把 content-curator 的模型依赖做成可切换的，别锁死在单一供应商。同时关注 2 月初的递交文件，那是第一个能看清 DeepSeek 收入结构的时点。

📺 [打开原文](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/)

---

## 🌟 金融

### 5. 美国众议院提出 Safe AI Act：对前沿 AI 模型实施联邦监管

**[金融]** · ⭐⭐⭐⭐ · _freakynit_

众议员 Sara Jacobs 办公室发布 Safe AI Act 草案 PDF，要求对 frontier AI 实施联邦监管。同期 Sam Altman 公开呼吁设立联邦 AI 机构。监管从讨论进入立法文本阶段，这是本周最实质的政策进展。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Safe AI Act 草案 PDF 已由 Sara Jacobs 众议员办公室发布 | Safe AI Act 是否能在本届国会进入委员会审议，目前只是草案 |
| 草案要求对 frontier AI 模型实施联邦监管 | 联邦 AI 机构的职权范围与现有 NIST / FTC 如何划分，文本未明确 |
| Sam Altman 在 12 月 23 日公开呼吁设立联邦 AI 机构 | Altman 呼吁监管是否与 OpenAI 自身合规成本有关，动机需观察 |
| 美国参议员警告 Meta、Google、OpenAI、SpaceX 不得报复举报人 | 出口法案与 Safe AI Act 是否形成组合拳，还是各自独立推进 |
| Trump 将签署 AI 芯片与工具出口法案，尽管有经济警告 |  |

**📖 主编点评**

你做的是个人 Agent 项目，短期不受联邦监管影响，但长期看 MCP / Skills 这类工具链如果被纳入监管范围，接口标准会变。建议关注 Safe AI Act 对“frontier model”的定义阈值，那决定了你的项目是否会被划入监管对象。

📺 [打开原文](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf)

---

## 📋 备选池

### AI

- [Claude Code 从 0 到 1 全攻略：装环境、接 MCP、写 Skill、拆子 Agent、配 Hooks](http://www.bilibili.com/video/av117642291582518) —— 覆盖 Claude Code 全链路配置，含 MCP、Skill、Hooks、子 Agent，工程细节密度高，但发布时间稍早，放备选。
  _大模型分享员_
- [14K Star Claude Code 开源桌面端 cc-haha：5 个 AI Agent 分工做开发](http://www.bilibili.com/video/av117276346946735) —— Agent Teams 实战演示，队长拆任务、前后端测试分工，对多 Agent 编排有参考，但项目本身是个人维护。
  _程序员阿江-Relakkes_
- [Claude 桌面端全攻略：Claude Code、Design、Cowork 收进同一客户端](http://www.bilibili.com/video/av117580048108571) —— Claude Desktop 功能整合的完整梳理，适合快速了解桌面端形态，但偏产品介绍而非工程细节。
  _技术爬爬虾_
- [DeepSeek Harness 实测对比 Claude Code：同一模型下工具链差距有多大](http://www.bilibili.com/video/av117100337236191) —— 用同一 DeepSeek Pro 模型对比两个 Harness，结论是插件化与缓存命中影响大，实测有价值但样本少。
  _程序员晓刘_

### AI 算力 / 半导体

- [Frontier AI 能力到达 48GB 笔记本平均只需 11.2 个月](https://www.tomshardware.com/tech-industry/artificial-intelligence/a-macbook-pro-could-run-ai-as-capable-as-claude-fable-5-by-mid-2027-laptop-sized-models-are-five-to-seven-months-behind-on-coding-and-science-but-more-than-two-years-behind-on-facts) —— Epoch AI 数据：48GB MacBook Pro 可跑的前沿模型平均滞后 11.2 个月，编码与科学差 5-7 个月，事实性差 2 年。
  _Shane Downing_
- [Nvidia Nemotron Dory2.0 4B：looped 架构 4B 对标 Gemma 4 26B](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) —— 4B 参数 looped 模型对标 26B，GGUF 已上 HuggingFace，本地 Agent 推理成本可能再降一档。
  _nateb2022_
- [Cerebras 最大 AI 芯片被诉寿命远低于 IPO 文件所述](https://www.tomshardware.com/tech-industry/artificial-intelligence/worlds-largest-chip-is-wearing-out-far-faster-than-cerebras-told-investors-lawsuit-alleges-short-seller-pegs-real-lifespan-at-1-5-to-2-5-years-wafer-scale-system-measured-idling-at-80-percent-of-its-rated-power-versus-20-percent-for-nvidia-gpus) —— 诉讼称 wafer-scale 芯片实际寿命 1.5-2.5 年，空载功耗达额定 80%，对 Cerebras 叙事是实质打击。
  _Shane Downing_
- [AI 公司开始签 7 年长期内存供应协议](https://www.tomshardware.com/tech-industry/semiconductors/ai-tech-companies-now-seek-up-to-7-year-long-term-memory-supply-agreements-report-says-customers-from-mobile-automotive-industries-also-locking-down-multi-year-contracts-to-secure-memory-chips) —— 内存供应紧张到要签 7 年长约，说明 AI 数据中心扩张对 DRAM 的挤压已传导到供应链。
  _Jowi Morales_

### 大厂 AI 动态

- [Google Stitch Skills：给 AI 编程 Agent 加上 Google Stitch 能力](https://www.producthunt.com/products/stitch-by-google) —— Google 把 Stitch 做成 Agent Skill 形态，是 Skills 生态被大厂正式接纳的信号，值得试。
  _Shivam👾_
- [荷兰法院禁止 Meta 智能眼镜销售，指其侵犯公共隐私](https://techcrunch.com/2026/12/24/dutch-court-bans-sale-of-meta-pervert-glasses-citing-public-privacy-risks/) —— 法院认定 Meta 未提供他人可退出录制的机制，这是可穿戴 AI 设备隐私监管的第一个判例。
  _Zack Whittaker_
- [2026 年 AI 研究者开始 pace-quitting：因安全担忧离职](https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/) —— AI 研究者因担心开发速度超过安全而离职，正在推动监管诉求，是行业情绪的结构性变化。
  _Rebecca Bellan_

### 股票

- [美国散户对 AI 股票的敞口已超过三分之一](https://www.ft.com/content/c089cba1-d02f-4198-b13a-80534995808b) —— FT 数据：散户 AI 敞口超 1/3，集中度风险在上升，与 Nvidia 评级下调形成对照。
  _thm_
- [Michael Burry 称 Palantir 是“有邪教追随者的泡沫股”并做空](https://247wallst.com/investing/2026/12/17/michael-burry-calls-palantir-a-bubble-stock-with-a-cult-following-and-is-betting-against-it-shares-have-climbed-44-in-six-months/) —— Burry 做空 Palantir，股价六个月涨 44%，是 AI 概念股分歧的典型样本。
  _mgh2_

### 金融

- [四起联邦案件追踪 9.74 亿美元 Nvidia 芯片与服务器流向中国](https://ailately.com/articles/chip-smuggling-route-to-china) —— 出口管制下的芯片走私路径被联邦案件具体化，与二手芯片 glut 是同一件事的两面。
  _ryanedennis_
- [Claude 上线 Personal Finance 功能](https://claude.com/resources/articles/introducing-personal-finance-in-claude) —— Anthropic 把个人财务做成 Claude 内置功能，是 Agent 切入垂直场景的又一例，值得看交互设计。
  _alwillis_

---

## 💬 反馈

觉得选稿好/不好？想多看/少看哪类？[提一条 GitHub Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
