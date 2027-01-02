# Curio 趋势雷达 · 2027-01-02

> 你的私人主编 · 今日跨域精选 5 条头条 + 16 条备选

_今天最重要的信号是 AI 算力格局松动：Google TPU 已占 AI 算力 25%+，Nvidia 份额首次明显下滑；同时 Anthropic 隐私风波升级为集体诉讼，本地 AI 与开源权重重新被认真讨论。对你来说，Agent 工具链的工程细节（Claude Code 配置、MCP 实战）仍是最高性价比的阅读方向。_

---

## 🌟 AI 算力 / 半导体

### 1. Google TPU 拿下 AI 算力 25%+，Nvidia 份额首次明显下滑

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Jake Roach_

Epoch AI 的估算显示，2026 年中 Google TPU 已占全球 AI 算力超过四分之一，Nvidia 从绝对垄断滑落到 62%。这是第一次有第三方数据把 TPU 列为 Nvidia 的主要竞争对手，而不是“备选方案”。算力供给从单极走向双极，会直接改变模型训练成本和云厂商议价能力。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Epoch AI 估算 2026 年中 Google TPU 占 AI 算力 25% 以上 | TPU 份额是否可持续，取决于 Google 是否向外部客户大规模开放 |
| Nvidia 同期仍提供 62% 以上 AI 算力，但份额较此前下滑 | Nvidia 62% 的份额是否已触底，还是继续被侵蚀 |
| 报告将 TPU 定位为 Nvidia 的主要竞争对手而非补充 | Epoch AI 的估算方法未完全公开，绝对值可能有偏差 |
| 数据覆盖全球 AI 算力容量，非单一客户口径 | AMD MI 系列与自研 ASIC 是否会在 2027 年加入同一量级竞争 |

**📖 主编点评**

你做 Agent 项目时，推理成本会越来越受“用哪家算力”影响。建议关注 Gemini API 与 TPU 的定价联动——如果 TPU 份额继续涨，Google 有空间打价格战，你的 side project 可以优先把 Gemini 作为低成本推理后端。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/googles-tpus-emerge-as-nvidias-chief-rival-in-the-ai-race-with-over-25-percent-of-compute-in-mid-2026-report-claims-the-green-team-slid-slightly-but-still-provided-over-62-percent-of-ai-compute)

---

### 5. Anthropic 隐私风波把“本地跑 AI”推上台面：2027 开源权重 vs 云端模型之战

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Sayem Ahmed_

Anthropic 的隐私争议正在变成一场关于“AI 该跑在哪”的公开辩论。文章把本地 AI 的成本、监管和实际可行性摆在一起，认为 2027 年会是开源权重与云端模型正面竞争的一年。这不是技术路线之争，是信任和合规之争。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Anthropic 隐私风波持续发酵，引发本地 AI 讨论 | 本地模型的性能差距在 2027 年能否缩小到可接受范围 |
| 文章将 2027 年定位为开源权重与云端模型的关键竞争年 | 企业客户的实际迁移意愿尚未有数据支撑 |
| 本地 AI 的可行性受监管和成本双重约束 | 开源权重模型的合规责任归属仍不清晰 |
| 讨论背景是 Claude Desktop 遥测争议 | 硬件成本（消费级 GPU）是否足以支撑本地推理 |

**📖 主编点评**

你手上有电子信息工程的硬件背景，本地推理对你不是黑盒。建议花一个周末实测一个 4B-8B 开源模型在你机器上的推理速度和效果，作为 content-curator 的备用后端——既练手，也是简历上“端侧 AI”的实锤。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ongoing-privacy-firestorm-tests-the-case-for-locally-run-ai-2027-sets-the-stage-for-a-fierce-battle-between-open-weights-and-cloud-models)

---

## 🌟 大厂 AI 动态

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

## 🌟 AI

### 3. Claude Code 从 0 到 1 全攻略：装环境、接 MCP、写 Skill、拆子智能体、配 Hooks

**[AI]** · ⭐⭐⭐⭐ · _大模型分享员_

这条视频把 Claude Code 的完整工程链路拆成了可跟做的步骤：环境安装、权限与控制模式、内置命令、MCP 接入、Skill 复用、Hooks 自动化、子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。对正在做 content-curator 的你来说，这是一份可以直接对照自己项目缺哪一环的清单。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 视频覆盖 Claude Code 安装、权限模式、内置命令的完整流程 | 视频中的配置是否适配最新版 Claude Code，需自行验证 |
| 演示了 MCP 接入外部工具、Skill 复用、Hooks 自动化、子智能体拆分 | SDD 规范是否适合个人 side project 的轻量场景 |
| 用 SDD 规范把需求到代码的流程固定下来 | 子智能体拆分在单人项目里是否过度设计 |
| 全程按真实操作演示，每集可跟做 | Hooks 自动化的边界与安全风险未在视频中展开 |

**📖 主编点评**

你的 content-curator 正好卡在“工具链怎么搭”这一步。建议直接拿这条视频的目录当 checklist，逐项对照你的项目：MCP 接了吗？Skill 复用了吗？Hooks 配了吗？缺哪补哪，比看十个“10 个最强工具”合集有用。

📺 [打开原文](http://www.bilibili.com/video/av117642291582518)

---

## 🌟 金融

### 4. 美国首部预测市场立法落地：禁止与战争、恐怖主义挂钩的合约

**[金融]** · ⭐⭐⭐⭐ · _cainxinth_

美国通过了第一部专门监管预测市场的联邦法律，明确禁止与战争、恐怖主义相关的合约。这是预测市场从“灰色地带”走向“被立法承认但被划红线”的标志性一步。对 AI 行业来说，预测市场是模型评测和事件驱动交易的重要场景，监管边界一旦清晰，产品形态会跟着变。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 美国通过首部专门监管预测市场的联邦法律 | 具体执法口径和处罚力度尚未明确 |
| 法律禁止与战争、恐怖主义挂钩的预测合约 | 其他类别合约（政治、体育、AI 事件）是否会被后续立法覆盖 |
| 这是预测市场首次被联邦立法明确纳入监管框架 | 各州监管与联邦法律如何衔接 |
| HN 讨论热度 443 点，关注度高 | 预测市场平台是否会因此调整产品线 |

**📖 主编点评**

你如果考虑用预测市场数据做 Agent 的信号源，现在要开始留意合规边界。建议先别把战争/地缘类合约写进任何自动化策略，等执法细则出来再评估。

📺 [打开原文](https://finance.yahoo.com/markets/article/us-enacts-first-law-regulating-prediction-market-bets-banning-contracts-tied-to-war-terrorism-203922227.html)

---

## 📋 备选池

### AI

- [盘点外网 AI 高手的 Skills：Matt Pocock 与土豆姐的核心思想](http://www.bilibili.com/video/av117771492917634) —— 拆解两位外网高手的 Skills 仓库和驾驭 AI 的思路，对做 Agent 项目有直接参考，但偏观点输出，放备选。
  _技术爬爬虾_
- [从 0 到 1 上手多 Agent 协作工具 Orca](http://www.bilibili.com/video/av117728140597336) —— 多 Agent 协作工具的实操上手，工具较新、样本少，先放备选观察。
  _oil欧呦_
- [把 Gemini 网页端变成 Coding Agent：GemLatch 开源网关](http://www.bilibili.com/video/av117725355576219) —— 单文件 Rust 网关把 Gemini 网页端接成 Coding Agent，工程细节足，但项目较新需自行验证稳定性。
  _最魔最奶の龙_
- [2027 年 AI 学习指南：换个视角掌握所有 AI Agent](http://www.bilibili.com/video/av117861989221779) —— 把 Agent 工具定义为“元工具”的视角有启发，但偏框架性，适合周末翻。
  _Topbook_

### AI 算力 / 半导体

- [Nvidia 的 AI 芯片用了全球 6-9% 的 EUV 产能，2023 年才 1%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) —— Epoch AI 的数据洞察，量化了 Nvidia 对 EUV 产能的占用，是理解算力瓶颈的好素材。
  _acossta_
- [TSMC 计划明年涨价 5%-10%](https://www.neowin.net/news/tsmcs-reported-2027-price-hike-could-make-your-next-pc-or-phone-cost-more/) —— 代工涨价会传导到消费电子和 AI 芯片成本，影响面广但属预期内消息。
  _giuliomagnifico_
- [中国发布完整 AI 法草案：81 条，含对外国限制的反制条款](https://www.tomshardware.com/tech-industry/policy/china-releases-full-ai-law-draft-enables-retaliation-against-foreign-restrictions-proposed-rules-allow-beijing-and-state-departments-to-tighten-llm-guardrails-regulate-offshore-providers) —— 81 条草案覆盖 LLM 护栏和境外服务商监管，对国内 AI 产品合规有长期影响，但尚属草案阶段。
  _Jowi Morales_
- [NSA、CISA、NIST 确认 AI 发现了公钥密码学弱点](https://www.tomshardware.com/tech-industry/cyber-security/nsa-cisa-and-nist-confirm-ai-discovered-weaknesses-in-public-key-cryptography-us-government-urges-immediate-mitigation-as-chrome-and-firefox-prepare-to-drop-p-256-certificates-by-march-2027) —— Chrome 和 Firefox 计划 2027 年 3 月前弃用 P-256 证书，安全领域的大事，但离你的日常项目较远。
  _Andrew Heinzman_
- [Oracle 430 亿美元密歇根数据中心 12 年免税被法院叫停](https://www.tomshardware.com/tech-industry/data-centers/oracles-usd43-billion-michigan-data-center-has-12-year-tax-break-halted-judge-orders-freeze-just-two-days-before-it-would-have-taken-effect) —— AI 数据中心的地方补贴开始遭遇司法阻力，是“数据中心 backlash”的延续。
  _Oliver Haslam_

### 大厂 AI 动态

- [Gemini Flash API 价格 1 月 1 日翻倍](https://news.ycombinator.com/item?id=51130664) —— 直接影响你的推理成本，但信息量偏小，放备选提醒你查一下自己的账单。
  _jansan_
- [Google Pixel 11 全系涨价，最高涨 350 美元](https://www.theverge.com/tech/1063999/google-pixel-11-price-hike) —— 消费电子涨价信号，和 AI 算力成本传导有关，但对你项目无直接影响。
  _Emma Roth_
- [Plaud 数据泄露：黑客可能访问了你的私人录音和对话](https://www.theverge.com/tech/1064085/plaud-data-breach-december-2026-ai-recorder) —— AI 录音设备的数据泄露，提醒你注意 AI 硬件的隐私风险。
  _Sean Hollister_

### 股票

- [DeepSeek 考虑 2500 亿美元 IPO，2 月初前提交文件](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/) —— 2500 亿美元估值的 IPO 是产业级信号，但消息发布于 12 月 10 日，时效性偏旧。
  _ftchd_
- [美国散户对 AI 股票的敞口已超过三分之一](https://www.ft.com/content/c089cba1-d02f-4198-b13a-80534995808b) —— FT 数据：散户 AI 敞口超 1/3，是泡沫讨论的量化注脚，但偏宏观。
  _thm_

### 金融

- [AI 可能不是泡沫，但融资方式可能是](https://finance.yahoo.com/technology/ai/articles/ai-may-not-bubble-way-052200550.html) —— 把“AI 技术”和“AI 融资结构”分开看的角度有价值，但属观点文，放备选。
  _cybermango_
- [SpaceX 和 Tesla 因秘密获取模型被 Anthropic 切断访问](https://www.bloomberg.com/news/articles/2026-12-30/spacex-and-tesla-lose-anthropic-access-after-covertly-lifting-models-nyt) —— NYT 报道的模型窃取事件，和 Anthropic 隐私风波同源，但细节未完全公开。
  _keltex_

---

## 💬 反馈

觉得选稿好/不好？想多看/少看哪类？[提一条 GitHub Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
