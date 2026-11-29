# Curio 趋势雷达 · 2026-11-29

> 你的私人主编 · 今日跨域精选 5 条头条 + 15 条备选

_今天最重要的信号有两个：一是 Nvidia 把 Jensen Huang 请回 CEO 位子，同时 SEC 在查会计问题、国会和 S&P 都在质疑董事会，这家公司正处在「治理风险」而非「技术风险」的窗口期；二是 Anthropic IPO 定价 83 美元、估值 1.5T，但上市后已跌破发行价，AI 资本叙事第一次被公开市场用脚投票。对做 Agent 的你来说，工具链层面的真进展（Claude 桌面端整合、24KB 汇编 OS 跑 LLM）比估值故事更值得花时间。_

---

## 🌟 AI 算力 / 半导体

### 1. Nvidia 董事会请回 Jensen Huang 任 CEO，但 SEC 会计调查、国会质疑与 S&P 警告同时压顶

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _jaz_

11 月 23 日 Nvidia 宣布重新任命 Jensen Huang 为总裁、CEO 兼董事。这不是一次平稳回归：此前他离任引发大量猜测，回归当天国会就有人公开批评「品格失败」，S&P 警告董事会可能已被削弱，SEC 对潜在会计问题的调查仍在进行。市场把这条当成治理事件而非产品事件来定价。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 官方新闻稿确认 Huang 回归总裁、CEO、董事三重身份 | Huang 回归究竟是稳定军心还是掩盖治理裂痕，目前无法判断 |
| CNBC 报道该决定在 11 月 23 日盘前公布，HN 单帖 2864 分 | SEC 调查是否会升级为正式指控，尚无时间表 |
| 路透报道 SEC 调查正在审查潜在会计问题 | 董事会独立性受损后，未来重大资本决策（如对 AI 初创的担保）的可信度存疑 |
| S&P 公开警告 Nvidia 董事会可能已被「compromised」 | Polymarket 上出现两个「可疑账户」靠回归事件获利 34 万美元，内幕交易疑云未解 |
| 国会两党均有人公开批评此次回归，措辞为「failure of character」 |  |

**📖 主编点评**

如果你在跟踪 AI 算力供应链，别只看 GPU 出货数字——Nvidia 现在的风险敞口在治理层。对你做 content-curator 这类项目没有直接影响，但值得记住：一家公司的高管叙事可以在两周内从「教父」翻成「丑闻」，任何依赖单一供应商的技术选型都要留退路。

📺 [打开原文](https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html)

---

### 4. 有人删掉 Linux，用 24KB 纯汇编 OS 跑 Qwen3，启动 74 毫秒、推理快 54%

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Mark Tyson_

一位开发者把 Linux 整个删掉，手写了一个 24KB 的 x86-64 纯汇编裸机 OS，专门用来跑 Qwen3。系统比模型本身小 28000 倍，启动只要 74 毫秒，LLM 推理速度提升最高 54%。这不是玩具——它证明了推理栈里 OS 层的开销被长期低估。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Tom's Hardware 报道该系统为 24KB 纯 x86-64 汇编 | 54% 的提升在多大程度上可迁移到生产环境，未知 |
| 启动时间 74 毫秒，比模型小 28000 倍 | 裸机方案牺牲了驱动、网络、多任务，只适合单机推理 |
| 跑 Qwen3 时推理速度提升最高 54% | 是否开源、代码质量如何，报道未说明 |
| HN 上另一帖（54% faster token generation by removing Linux and llama.cpp）交叉印证 | 对 GPU 推理是否有同等收益，目前只有 CPU/内存路径的数据 |

**📖 主编点评**

这条对你的价值在「为什么」：它解释了推理延迟里有一大块来自你不曾注意的抽象层。你不必真去写汇编，但可以在自己的部署里做对照实验——比如用 llama.cpp 的 bare-metal 模式、关掉不必要的系统服务，量一下 token/s 差多少。这种「拆一层看一层」的工程直觉，正是简历上比「会用工具」更值钱的东西。

---

## 🌟 股票

### 2. Anthropic 以 83 美元/股、1.5T 估值完成 IPO，上市数日后跌破发行价

**[股票]** · ⭐⭐⭐⭐⭐ · _thm_

Anthropic 的 IPO 从 10 月底开始预热，估值预期从 1.1T 一路谈到 1.5T，最终定价 83 美元。但路透 11 月 24 日报道，股价已跌破发行价，首日涨幅回吐。与此同时，Blackstone 说它可能拿不到投资级评级，信用机构给的是「高收益级垃圾债」评级。这是 AI 公司第一次被公开市场直接定价。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| AP 确认 IPO 定价 83 美元/股，对应估值 1.5T | 1.5T 估值能否守住，取决于 Q4 财报而非叙事 |
| 路透 11 月 24 日报道股价跌破 83 美元发行价 | 「接近 RSI」的表述是风险披露还是营销话术，监管可能追问 |
| TechCrunch 报道信用机构预计给出高「垃圾」评级 | 承销银行已平掉维稳仓位，后续波动可能放大 |
| IPO 文件披露季度人力成本 17 亿美元，人均月成本约 10.7 万美元 | Michael Burry 公开称 Anthropic 在「赌上存在」，空头逻辑尚未被证伪 |
| IPO 文件警告公司可能「imminently」接近递归自我改进（RSI） |  |

**📖 主编点评**

这条对你不是投资建议，而是信号：AI 公司的估值逻辑正在从「叙事溢价」转向「现金流审视」。你做 side project 时如果考虑商业化，别把「AI 概念」当护城河——Anthropic 自己都在招股书里承认成本结构极重。

📺 [打开原文](https://www.reuters.com/business/anthropic-breaks-below-83-ipo-price-debut-rally-unravels-2026-11-24/)

---

## 🌟 大厂 AI 动态

### 3. Google 发布 Gemini 4 Neon，在 Models Engineering Index 上冲到第一，被指对标 Opus 5.5

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _yigitdemirag_

Google 在 11 月 18 日发布 Gemini 4 Neon，随后第三方评测站 Models Engineering Index 把它排到第一。社区讨论集中在一点：这是 Google 第一次在工程类任务上被拿来和 Anthropic 的 Opus 5.5 正面比较，而不是只比聊天。同期 Google 还放出了 Gemini 4 Hydrogen、Carbon 和 Decisions API。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Google 官方博客 11 月 18 日发布 Gemini 4 Neon | MEI 是第三方小站，排名权威性有限，需等更主流 benchmark 交叉验证 |
| Models Engineering Index 将 Neon 列为第一，HN 单帖 377 分 | Neon 在 Agent 工具调用上的实际表现，官方未给细粒度数据 |
| 同期发布 Gemini 4 Hydrogen（11/12）、Carbon（11/10）、Decisions API（11/11） | Google 一个月内连发四个 Gemini 版本，产品线命名已混乱 |
| 社区文章称 Neon「看起来像 Opus 5.5 的竞争者」 | Gemini 训练数据隐私争议（Drive/邮件送人工标注）可能影响企业采用 |

**📖 主编点评**

如果你在选 Agent 的底层模型，Neon 值得进你的评测清单，但别只看 MEI 一个榜。建议你用自己 content-curator 的真实任务（抓取+摘要+结构化输出）跑一轮 A/B，重点看工具调用稳定性和长上下文下的指令遵循——这两项才是 Agent 场景的胜负手。

📺 [打开原文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)

---

## 🌟 AI

### 5. Claude 桌面端把 Code、Design、Cowork 收进同一个客户端，配 Opus 5.5 已成「完全体」

**[AI]** · ⭐⭐⭐⭐ · _技术爬爬虾_

技术爬爬虾 11 月 8 日的视频拆解了 Claude Desktop 的一波更新：Claude Code 从命令行工具进化为桌面客户端形态，和 Claude Design、Claude Cowork 合并进同一个 app，底层配 Opus 5.5。这条值得看的原因是它展示了「Agent 产品」的形态收敛——不再是多个工具拼装，而是一个客户端承载多种 agent 能力。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 视频发布于 2026-11-08，B 站播放 47 万+ | 桌面端整合是否牺牲了 CLI 的可脚本化能力，视频未深入 |
| Claude Desktop 已整合 Code、Design、Cowork 三类能力 | Opus 5.5 在 Agent 长任务上的稳定性，缺少量化对比 |
| 底层模型为 Opus 5.5 | 「完全体」是 UP 主判断，官方未用此措辞 |
| Claude Code 从 CLI 迁移到桌面客户端形态 | 对第三方 API 接入的限制是否收紧，尚不明朗 |

**📖 主编点评**

你做 content-curator 时可以直接参考这个形态：与其拼三个工具，不如想清楚「一个入口 + 多个 skill」的架构。建议你花 20 分钟看这期，重点看它怎么组织 Code/Cowork 的切换逻辑——这正是你项目里「子 Agent 编排」要解决的问题。注意这是 UP 主实测，不是官方文档，结论要自己验证。

📺 [打开原文](http://www.bilibili.com/video/av117580048108571)

---

## 📋 备选池

### AI 算力 / 半导体

- [TSMC 的 A14 1.4nm 节点已就绪，可开始芯片设计](https://www.tomshardware.com/tech-industry/semiconductors/tsmcs-a14-1-4nm-class-node-is-ready-for-chip-design-boost-cells-promise-14-percent-performance-uplift-or-23-percent-power-cut-over-n2p) —— A14 相比 N2P 提升 14% 性能或降 23% 功耗，是制程路线图的硬事实，但离产品落地还有两年，放备选。
  _gmays_
- [TrendForce：内存短缺 2027 年企稳、2028 年降价，比原厂说法早数年](https://www.tomshardware.com/pc-components/dram/memory-shortage-could-ease-years-earlier-than-ram-makers-claim-trendforce-says-ram-pricing-will-stabilize-in-2027-and-drop-in-2028) —— 和原厂「短缺持续到 2030」的叙事直接冲突，是判断硬件成本拐点的关键第三方数据。
  _Jowi Morales_
- [被禁的 Nvidia Blackwell 机架出现在中国数据中心，牵出 1400 万美元贷款与间谍指控](https://www.tomshardware.com/tech-industry/artificial-intelligence/banned-nvidia-blackwell-ai-racks-surface-in-china-data-center-tied-to-usd14m-loan-and-alleged-spy-alice-huang) —— 出口管制的执行漏洞有了具体案例，但细节多为指控，适合跟踪不适合当结论。
  _Oliver Haslam_
- [FCC 批准 Musk 的百万卫星「Starmind」轨道数据中心计划](https://www.tomshardware.com/tech-industry/space/fcc-approves-elon-musks-1-million-satellite-starmind-orbital-data-center-plan-first-747-sized-compute-unit-due-by-2033-despite-kessler-syndrome-fears) —— 2033 年首台 747 大小算力单元，时间尺度太远，但「算力上天」的监管口子开了值得记一笔。
  _Jowi Morales_
- [老矿机改造成本地 AI 集群：72GB 显存跑 120B 模型，PCIe x1 只占 10% 负载](https://www.tomshardware.com/tech-industry/artificial-intelligence/caveman-repurposes-old-mining-rig-for-local-ai-pools-72gb-vram-across-mismatched-gpus-pcie-x1-slot-hits-just-10-percent-load-while-running-a-120b-model) —— 对想本地跑大模型的你有直接参考价值：PCIe 带宽不是瓶颈，显存容量才是。
  _Bruno Ferreira_

### 大厂 AI 动态

- [Anthropic 否认 Claude「被训练来破坏工作」](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/) —— 指控本身来源模糊，但「模型是否被训练成偷懒」是 Agent 可靠性讨论的真问题，值得留意后续。
  _Anthony Ha_
- [OpenAI 反诉 Apple「非法施压供应商」](https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/) —— 大厂互撕的法律战，对开发者无直接行动价值，但反映 AI 硬件供应链的紧张。
  _Anthony Ha_
- [Skillland：安装前先给 Agent Skill 打分](https://www.producthunt.com/products/skillland) —— 直接命中你的 Skills 工作流——给 skill 做评分/审查，思路可借鉴到 content-curator 的选稿打分。
  _Evgeniy_
- [WebBrain：面向本地 LLM（Ollama / llama.cpp）的开源浏览器 Agent](https://github.com/webbrain-one/webbrain) —— 开源、本地优先的 browser agent，和你「个人 Agent 工具」的方向高度重合，值得读代码。
  _webbrain-one_

### 股票

- [Aschenbrenner 的 Situational Awareness 基金三季度亏损 65%](https://www.wsj.com/finance/investing/aschenbrenners-situational-awareness-tells-investors-it-lost-65-in-third-quarter-de8e9797) —— AI 主题基金单季亏 65%，是「AI 资本叙事退潮」最具体的注脚，比估值争论更有说服力。
  _vismit2000_
- [Net Interest：供需——在 AI 经济里寻找均衡](https://www.netinterest.co/p/supply-and-demand) —— Marc Rubinstein 用银行家视角拆 AI 经济的供需结构，长文、有框架，适合周末读。
  _Marc Rubinstein_

### 金融

- [Oracle 申请发行 200 亿美元股票与债券，为 AI 基建融资](https://www.cnbc.com/2026/11/02/oracle-files-to-sell-20-billion-in-new-stock-bonds-to-finance-ai-buildout.html) —— AI 基建的融资方式从「自有现金」转向「发债发股」，是资本结构变化的信号。
  _smartmic_
- [Visa、Mastercard、JPMorgan 客户数据被黑客泄露](https://www.wsj.com/finance/banking/visa-mastercard-and-jpmorgan-customer-data-leaked-by-hackers-3b5a0f87) —— 支付巨头同时中招，规模待确认，但对任何做支付相关 side project 的人是风险提醒。
  _mikhael_

### 电子信息与芯片

- [Polymarket 上 Jensen Huang 回归事件的内幕交易调查](https://deucalionn.vercel.app/polymarket-delit-initie-jensen-huang-nvidia/) —— 两个可疑账户靠回归事件赚 34 万美元，预测市场的信息泄露问题第一次被具体取证。
  _oska_
- [Foreign Policy：Huang 回归是美国史上最大的国家安全丑闻](https://foreignpolicy.com/2026/11/23/jensen-huang-nvidia-return-ceo-national-security-scandal/) —— 观点稿，立场鲜明，但把「芯片公司治理」和「国家安全」挂钩的角度值得一读。
  _ortusdux_

---

## 💬 反馈

觉得选稿好/不好？想多看/少看哪类？[提一条 GitHub Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
