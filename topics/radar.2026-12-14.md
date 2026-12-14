# Curio 趋势雷达 · 2026-12-14

> 你的私人主编 · 今日跨域精选 5 条头条 + 15 条备选

_今天最重要的信号是 Gemini 正式 Agent 化，以及 Nvidia 内控问题引发的连锁反应。前者意味着大厂 Agent 产品进入正面竞争，后者让 AI 算力叙事从「缺卡」转向「缺信任」。另外，TSMC 的 830 倍带宽路线图和 DeepSeek 2500 亿美元 IPO 传闻，分别代表硬件与资本两端的新变量。_

---

## 🌟 大厂 AI 动态

### 1. Google 把 Gemini 改造成 Agent 产品，正面迎战 Meta Muse 和 Instinct

**[大厂 AI 动态]** · ⭐⭐⭐⭐⭐ · _Ivan Mehta_

Google 今天在美国、加拿大、澳大利亚和韩国上线新版 Gemini Agent，界面和交互向 Meta 的 Muse 靠拢。Google 在 Agent 产品化上落后于 Meta，这次改版是补课而非领先。对做 Agent 工具的人来说，大厂开始把「Agent」当默认形态，而不是附加功能。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 新版 Gemini Agent 已在美国、加拿大、澳大利亚、韩国上线 | Google 是否会把 Agent 能力开放给第三方开发者，目前未公布 |
| Google 官方称 Gemini 将「看起来和用起来更像 Agent」 | Muse 和 Instinct 的实际用户规模未知，竞争格局尚不明朗 |
| The Verge 指出 Google 在 Agent 产品化上落后于 Meta 的 Muse | 25% 涨价是否会影响开发者迁移，需要观察后续用量数据 |
| Gemini Agent 有独立产品页 gemini.google/overview/agent/ | Agent 形态是否真能提升留存，还是只是 UI 换皮，尚无数据 |
| 同日 Gemini 4 价格上调 25%，AI Studio 文档已更新 |  |

**📖 主编点评**

你正在做 content-curator，Gemini Agent 的交互模式值得直接拆解：它怎么组织多步任务、怎么展示中间状态。大厂把 Agent 做成默认入口后，个人 Agent 项目的差异化会落在「垂直场景 + 本地数据」上，而不是通用能力。

📺 [打开原文](https://techcrunch.com/2026/12/14/googles-new-gemini-agent-takes-on-muse-and-instinct/)

---

## 🌟 AI 算力 / 半导体

### 2. TSMC 路线图：2029 年用 3D 堆叠 SRAM 把 AI 内存带宽提升 830 倍

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Anton Shilov_

TSMC 公布 CoWoS 路线图，计划到 2029 年通过 3D 堆叠 SRAM、24 层 HBM5E 和超过 12,000 mm² 的超大中介层，把 AI 加速器的内存带宽提升 830 倍。这是对「内存墙」最激进的一次公开回应。带宽而不是算力，正在成为下一代 AI 芯片的主战场。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| TSMC 目标 2029 年实现 830 倍 AI 内存带宽提升 | 830 倍是理论峰值还是可持续带宽，TSMC 未给出测试条件 |
| 方案包括 3D 堆叠 SRAM 和 24 层 HBM5E 堆叠 | 12,000 mm² 中介层的良率和成本能否量产，尚无数据 |
| CoWoS 中介层面积将超过 12,000 mm² | 2029 年时间点是否会被客户需求提前或推迟，不确定 |
| 采用先进 HBM base die 和垂直集成内存 | HBM5E 的供应是否跟得上，取决于 SK 海力士和三星的进度 |
| 路线图由 Tom's Hardware 在 12 月 14 日报道 |  |

**📖 主编点评**

你做推理优化时，内存带宽一直是比 FLOPs 更硬的约束。这条路线图说明未来三年「省带宽」的工程技巧（量化、KV cache 压缩、分层存储）仍然值钱。可以把它当作你写 RAG 或本地推理项目时的背景论据。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/tsmc-targets-830x-ai-memory-bandwidth-leap-by-2029-with-3d-stacked-sram-cowos-roadmap-scales-to-24-hbm5e-stacks-on-massive-interposers-over-12-000-mm2)

---

## 🌟 股票

### 3. DeepSeek 考虑 2500 亿美元估值 IPO，最快 2 月初递交文件

**[股票]** · ⭐⭐⭐⭐ · _ftchd_

Reuters 报道 DeepSeek 正在评估 2500 亿美元估值的 IPO，计划 2 月初提交文件。这个数字放在 Anthropic 上市后跌破发行价的背景下，显得格外激进。中国 AI 公司第一次以这个量级进入公开市场，定价逻辑会和硅谷完全不同。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Reuters 报道 DeepSeek 考虑 2500 亿美元估值 IPO | 2500 亿美元估值是否有收入支撑，目前没有公开财务数据 |
| 计划在 2 月初提交上市文件 | 2 月递交文件是否意味着 2027 年上半年上市，时间表未定 |
| 消息来自知情人士，DeepSeek 未公开确认 | 中国监管是否放行这个量级的境外上市，存在不确定性 |
| 同期 Anthropic 已跌破 83 美元 IPO 价格 | Anthropic 破发是否会影响 DeepSeek 的定价预期，尚不明朗 |
| 纳斯达克 2026 年涨幅因 AI 抛售被抹平 |  |

**📖 主编点评**

如果你关注 AI 公司的估值逻辑，DeepSeek 的招股书会是第一份中国大模型公司的公开财务样本。值得在 2 月前后盯一下，看它怎么解释训练成本和收入结构。这对你判断「AI 产品能不能赚钱」比任何综述都有用。

📺 [打开原文](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/)

---

## 🌟 AI

### 4. 多 Agent 协作实战：主 Agent 把别家官方工具当 sub-agent 用

**[AI]** · ⭐⭐⭐⭐ · _卡普迪姆_

这期视频演示了让一个主 Agent 把其他厂商的官方工具当成 sub-agent 调用，用 /team 和 /setup-teams 两个 Skill 派活。配套 Skill 仓库已开源在 GitHub。这是少数讲清楚「多 Agent 怎么分工」而不是只讲概念的实操内容。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 视频 12 月 5 日发布，演示主 Agent 调用外部工具作为 sub-agent | 多 Agent 协作的实际稳定性如何，视频未给出失败率数据 |
| 使用 /team 和 /setup-teams 两个 Skill 进行任务派发 | 这套 Skill 是否依赖特定模型，跨模型可用性未知 |
| 配套 Skill 仓库开源在 github.com/nagi-studio/skills | sub-agent 调用的 token 成本是否可控，没有量化 |
| 作者称可大幅提升效率和可玩性 | 开源仓库的维护活跃度未知，可能只是演示代码 |
| 视频中出现的平台信息被部分打码 |  |

**📖 主编点评**

你的 content-curator 如果要做多 Agent 分工（比如抓取、筛选、写作各一个），这个仓库的 /team 设计可以直接参考。重点看它怎么定义子 Agent 的输入输出边界，这比模型选择更影响稳定性。

📺 [打开原文](http://www.bilibili.com/video/av117734264342040)

---

## 🌟 金融

### 5. Claude 上线个人财务功能，Anthropic 把 Agent 推进到金融场景

**[金融]** · ⭐⭐⭐⭐ · _alwillis_

Anthropic 在 Claude 里推出 Personal Finance 功能，让用户用对话方式管理个人财务。这是 Claude 从编程工具向通用 Agent 扩展的一步。金融场景对准确性和权限控制要求极高，Anthropic 敢在这里落地，说明它对 Agent 的可靠性有把握。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Anthropic 官方发布 Personal Finance in Claude 功能 | Personal Finance 是否接入真实银行账户，官方未说明 |
| 功能入口在 claude.com/resources/articles 页面 | 数据隐私和合规如何处理，目前没有细节 |
| Hacker News 上获得 217 点讨论 | 该功能是否只对美国用户开放，未知 |
| 这是 Claude 在编程之外扩展的又一个垂直场景 | 金融场景的幻觉风险如何控制，Anthropic 未公布评测数据 |
| 同期 Anthropic 调查了 490,074 名 Claude 用户，最大诉求是 AI 安全 |  |

**📖 主编点评**

你做个人 Agent 项目时，金融是一个「高价值但高风险」的垂直场景。Claude 的做法值得观察：它怎么处理权限边界、怎么展示不确定性。如果你要做类似功能，先想清楚「出错时用户怎么发现」比「功能多强」更重要。

📺 [打开原文](https://claude.com/resources/articles/introducing-personal-finance-in-claude)

---

## 📋 备选池

### AI 算力 / 半导体

- [Nvidia 因内控重大缺陷推迟季报](https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645) —— WSJ 报道 Nvidia 因内控重大缺陷推迟季报，这是比芯片出口管制更根本的信任问题，值得盯后续。
  _recsv-heredoc_
- [美国对背面供电 EDA 工具和制程配方实施全球出口管制](https://www.tomshardware.com/tech-industry/semiconductors/u-s-imposes-worldwide-export-curbs-on-backside-power-delivery-eda-tools-and-process-node-recipes-rules-hit-intels-overseas-fabs-and-tsmc-a16-customers) —— 管制范围从设备扩到 EDA 工具和制程配方，直接影响 Intel 海外厂和 TSMC A16 客户，是今天最硬的政策变化。
  _Anton Shilov_
- [开源项目 VRAMShare 让 Nvidia 和 AMD GPU 直接共享显存](https://www.tomshardware.com/pc-components/gpus/devs-open-source-program-lets-nvidia-and-amd-gpus-share-vram-directly-in-one-pc-rtx-3080-and-radeon-rx-6800-xt-train-an-ai-model-20-percent-faster-by-skipping-system-ram-using-vramshare) —— 跳过系统内存直接共享 VRAM，训练快 20%，对本地跑模型的玩家是实用工具。
  _Shane Downing_
- [百度被曝用 6,144 张禁售 Nvidia B300 训练模型](https://www.tomshardware.com/tech-industry/artificial-intelligence/deleted-github-bug-report-posts-suggest-baidu-trained-ai-models-on-6-144-banned-nvidia-b300-gpus-disguised-b30z-cluster-packs-3x-the-chips-deepseek-used-for-v3) —— 已删除的 GitHub bug 报告显示百度用伪装成 B30Z 的 B300 集群训练 ERNIE-5.5，芯片走私问题比想象的大。
  _Shane Downing_
- [德州三分之二规划中的数据中心还没有客户](https://www.tomshardware.com/tech-industry/data-centers/two-thirds-of-planned-texas-data-centers-dont-have-customers-yet-as-phantom-ai-projects-increase-power-requests-risk-driving-homeowners-utility-prices-much-higher) —— ERCOT 审计显示 429 个大型负载申请里只有 143 个有真实客户，AI 数据中心泡沫有了第一个硬数据。
  _Jowi Morales_

### 大厂 AI 动态

- [Apple iOS 27.3 扩展 Siri AI 能力](https://www.theverge.com/tech/1055610/apple-ios-27-3-update-availability) —— Siri AI 能力扩展，但同日 Apple 又推迟了 Siri Recap 和 Live Rewind，节奏仍然不稳。
  _Jess Weatherbed_
- [Stack Overflow CEO 坚称平台没死](https://www.theverge.com/podcast/1049447/stack-overflow-ceo-prashanth-chandrasekar-ai-coding-agents-claude-code-codex) —— 访谈里 CEO 回应 Claude Code 和 Codex 对问答社区的冲击，适合想听行业 KOL 深度对话的你。
  _Nilay Patel_
- [Meta 被曝计划扫描数百万本书训练 AI](https://www.theverge.com/tech/1055677/meta-project-vellum-book-scanning) —— Project Vellum 买实体书用工业扫描仪数字化，可能直接销毁原书，版权争议会持续发酵。
  _Emma Roth_
- [Kara 融资 820 万美元用实验室钻石给 AI 芯片散热](https://techcrunch.com/2026/12/14/kara-raises-8-2m-to-cool-ai-chips-with-lab-grown-diamonds/) —— 钻石导热是铜的 5 倍，Kara 想解决 AI 芯片散热瓶颈，早期但方向具体。
  _Aditya Mehta_

### 股票

- [Nvidia 的 Unwind：AI 融资开始逆转](https://www.netinterest.co/p/nvidias-unwind) —— Net Interest 分析 AI 融资从扩张转向收缩的机制，比新闻稿更有解释力。
  _Marc Rubinstein_
- [美国交易所开始 23/5 交易](https://www.cnbc.com/2026/12/06/nasdaq-nyse-arca-23-5-trading.html) —— 纳斯达克和纽交所启动每周 5 天、每天 23 小时交易，市场结构变化的起点。
  _mikhael_

### 金融

- [SAFE AI Act 法案：联邦层面前沿 AI 监管](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf) —— 众议院法案 PDF 原文，涉及开发者责任和开源权重下载限制，做 Agent 工具的人应该知道边界。
  _freakynit_
- [四起联邦案件追踪 9.74 亿美元 Nvidia 芯片流向中国](https://ailately.com/articles/chip-smuggling-route-to-china) —— 芯片走私的司法细节，和百度 B300 事件互为印证，说明管制在执行层有大量漏洞。
  _ryanedennis_

### AI

- [Claude Code 从 0 到 1 全攻略：MCP、Skill、Hooks、子智能体](http://www.bilibili.com/video/av117642291582518) —— 覆盖装环境到拆子智能体的完整流程，适合当 Claude Code 的参考手册，但内容偏教程而非新进展。
  _大模型分享员_
- [用 Claude Code 25 天做出 1:1 基辅防空游戏](https://www.tomshardware.com/video-games/pc-gaming/ukrainian-dev-builds-1-1-kyiv-air-defense-game-in-under-25-days-using-claude-code-dev-says-game-offers-an-illusion-of-control-to-cope-with-real-life-attacks-200-000-lines-of-code-would-have-taken-eight-years-to-write-manually) —— 20 万行代码、25 天完成，是 vibe coding 产能的极端案例，但游戏本身尚未发布。
  _Mark Tyson_

---

## 💬 反馈

觉得选稿好/不好？想多看/少看哪类？[提一条 GitHub Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
