# Curio 趋势雷达 · 2026-11-29

> 你的私人主编 · 今日跨域精选 5 条头条 + 15 条备选

_今天最重要的信号有两个：一是 Nvidia 把黄仁勋请回 CEO 位子，同时 SEC 在查会计问题、国会和标普在质疑董事会，这家公司进入「治理风险 > 技术叙事」的阶段；二是 Anthropic IPO 定价 83 美元、估值 1.5 万亿，但上市后已跌破发行价，AI 资产的信用定价开始被市场重新审视。对你来说，今天值得读的不是教程，而是这两条产业级事实背后的机制。_

---

## 🌟 AI 算力 / 半导体

### 1. Nvidia 董事会重新任命黄仁勋为 CEO，SEC 会计调查与国会质疑同时压顶

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _jaz_

11 月 23 日 Nvidia 董事会宣布恢复黄仁勋的总裁兼 CEO 与董事职务，结束了他短暂离任的窗口期。同一周内，SEC 对 Nvidia 潜在会计问题的调查被曝出，标普警告董事会可能已被削弱，国会则公开批评这次回归是「性格的失败」。这不是一次普通的人事回调，而是把公司治理问题摆到了台面上。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 官方新闻稿确认董事会重新任命黄仁勋为总裁、CEO 及董事 | 黄仁勋离任的真实原因至今没有官方完整说明，市场传闻与「国家安全」叙事混在一起 |
| CNBC 报道该消息于 2026-11-23 发布，HN 讨论 2864 分 | SEC 会计调查是否会升级为正式执法行动，目前无法判断 |
| 路透报道 SEC 调查正在审查 Nvidia 潜在会计问题 | 董事会独立性是否真的受损，还是只是政治压力下的表态，需要看后续独立董事变动 |
| 标普警告 Nvidia 董事会可能已被削弱 | 黄仁勋回归后能否稳住客户与供应链关系，尚无实证 |
| 国会多名议员公开批评这次回归，称其为「性格的失败」 | 1040 亿美元营收里有多少来自受出口管制影响的区域，披露口径已不透明 |
| Nvidia 已停止披露新加坡地区销售数据，同期营收达 1040 亿美元 |  |

**📖 主编点评**

你在做 content-curator 这类个人项目，短期不受影响；但如果你打算长期把 AI 工具链当职业方向，应该开始跟踪「算力供给的治理风险」这条线——它决定的不只是显卡价格，还有你未来依赖的模型 API 会不会因为合规问题突然限流。建议把 Nvidia 的 10-Q 和 SEC 调查进展加进你的信息源，而不是只看发布会。

📺 [打开原文](https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html)

---

### 4. 有人删掉 Linux，用 24KB 纯汇编 OS 跑 Qwen3，启动 74 毫秒、推理快 54%

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Mark Tyson_

一位开发者把 Linux 换成一个 24KB 的纯 x86-64 汇编裸机系统，专门用来跑 Qwen3。系统比模型本身小 28000 倍，启动只要 74 毫秒，LLM 推理速度提升最高 54%。这是极端的工程实验，但它把「推理栈开销」这件事量化了。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 开发者用纯 x86-64 汇编写了 24KB 的裸机 OS | 54% 的提升有多少来自去掉 OS、多少来自去掉 llama.cpp 的抽象层，没有拆分 |
| 系统启动时间 74 毫秒 | 这个方案只适合单模型固定部署，通用性极低 |
| 在 Qwen3 上推理速度提升最高 54% | 裸机方案缺少内存保护、驱动生态，生产环境基本不可用 |
| 系统体积比模型小约 28000 倍 | Qwen3 的具体量化版本和硬件配置未完整披露，复现门槛高 |
| 该实验被 Tom's Hardware 报道，HN 上另有「去掉 Linux 和 llama.cpp 后 token 生成快 54%」的讨论 | 这类实验对云端推理成本的实际影响，短期内接近于零 |

**📖 主编点评**

你不需要去写汇编，但应该记住这个数字：推理栈的抽象层可能吃掉一半性能。如果你以后做 RAG 或本地部署优化，先量一下你的 pipeline 里框架开销占多少，再决定要不要换推理后端——这比盲目换模型更能出活。

---

## 🌟 股票

### 2. Anthropic 以 83 美元定价、1.5 万亿估值上市，四天后跌破发行价

**[股票]** · ⭐⭐⭐⭐⭐ · _thm_

Anthropic 的 IPO 以每股 83 美元定价，对应约 1.5 万亿美元估值，是今年最大的科技上市事件。但路透 11 月 24 日报道，股价已跌破发行价，首日涨幅回吐。更早的报道显示，承销银行已平掉原本用于稳定股价的仓位。市场对「AI 公司值多少钱」的定价，正在从叙事转向信用。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| AP 报道 Anthropic IPO 定价每股 83 美元，估值约 1.5 万亿美元 | 1.5 万亿估值里有多少是模型能力溢价、多少是算力资产重估，招股书没有拆清楚 |
| 路透 11 月 24 日报道股价跌破 83 美元发行价 | 跌破发行价是短期情绪还是长期重定价的开始，需要看下一个季度财报 |
| 路透报道承销银行已关闭用于稳定股价的仓位 | 「接近 RSI」的表述是风险披露还是营销话术，监管尚未表态 |
| Blackstone 此前表示 Anthropic 上市后可能拿不到投资级评级 | 承销银行撤掉稳定仓位后，股价波动会放大，散户承接力未知 |
| IPO 文件披露季度人力成本 17 亿美元，人均月成本约 10.7 万美元 | Michael Burry 等做空者的质疑是否成立，目前只有观点没有数据 |
| IPO 文件警告公司可能「即将」接近递归自我改进（RSI） |  |

**📖 主编点评**

你不需要交易这只股票，但应该把它当成一个信号：AI 公司的估值逻辑正在从「模型榜单」转向「现金流和信用评级」。如果你在简历里写 AI 产品经历，面试官可能会问你怎么看这类公司的商业模式——提前想清楚「Agent 产品的单位经济模型」，比背模型参数更有用。

📺 [打开原文](https://www.reuters.com/business/anthropic-breaks-below-83-ipo-price-debut-rally-unravels-2026-11-24/)

---

## 🌟 大厂 AI 动态

### 3. Google 发布 Gemini 4 Neon，在 Models Engineering Index 上登顶第一

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _yigitdemirag_

Google 在 11 月 18 日发布 Gemini 4 Neon，随后第三方评测站 Models Engineering Index 把它排到第一，HN 上有开发者称它「看起来像 Opus 5.5 的竞争对手」。这是 Gemini 4 系列在一个月内的第三次迭代（Carbon、Hydrogen、Neon），发布节奏明显加快。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Google 官方博客发布 Gemini 4 Neon | Models Engineering Index 是第三方榜单，评测方法未公开，排名第一的说服力有限 |
| Models Engineering Index 将 Gemini 4 Neon 列为第一 | 「对标 Opus 5.5」目前只有博客作者的主观判断，缺少同任务对照数据 |
| HN 讨论 1072 分，另有独立评测文章称其对标 Opus 5.5 | 一个月三次迭代是否意味着模型版本管理混乱，还是正常的快速迭代，尚不清楚 |
| 同月内 Google 还发布了 Gemini 4 Carbon 与 Gemini 4 Hydrogen | Neon 在 Agent 工具调用、长上下文上的实际表现，需要你自己跑一遍才知道 |
| Google 同期推出 Gemini Decisions API 与免费的 Tasks 个人助理功能 | Google 同时被曝 Gemini 把个人 Drive 文件和邮件路由给人工标注员，产品信任度是变量 |

**📖 主编点评**

你在做 Agent 项目，最实际的动作是：拿你 content-curator 里最难的子任务（比如跨源去重、摘要生成）在 Neon 和 Claude 上各跑一遍，记录 token 成本和延迟。榜单第一不等于你的场景第一，一周内做一次小规模对照，比看十篇评测有用。

📺 [打开原文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)

---

## 🌟 金融

### 5. Aschenbrenner 的 Situational Awareness 基金三季度亏损 65%，AI 多头开始承压

**[金融]** · ⭐⭐⭐⭐ · _vismit2000_

WSJ 报道，前 OpenAI 研究员 Leopold Aschenbrenner 的 Situational Awareness 基金在第三季度亏损 65%，已向投资者披露。这只基金是今年最激进的 AI 主题多头之一，它的回撤与 Anthropic 跌破发行价、纳斯达克回吐全年涨幅是同一件事的不同侧面。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| WSJ 报道 Situational Awareness 基金三季度亏损 65% | 65% 的亏损是集中持仓还是杠杆导致，报道未披露细节 |
| 该基金由前 OpenAI 研究员 Leopold Aschenbrenner 管理 | 这是单只基金的回撤还是 AI 主题整体去杠杆的开始，需要看四季度数据 |
| 同期纳斯达克已回吐 2026 年全部涨幅 | Aschenbrenner 的公开叙事（AGI 临近）与基金表现之间的反差，会削弱其观点影响力 |
| 美国对冲基金此前被报道已卖出 2025 年以来买入的全部 AI 股票 | AI 基础设施类公司的信用利差是否同步走阔，目前只有零散信号 |
| Anthropic IPO 跌破发行价，承销稳定仓位已关闭 | 散户通过 ETF 间接持有的 AI 敞口有多大，缺少统计 |

**📖 主编点评**

这条和你的项目没有直接关系，但它解释了一个你可能感受到的现象：AI 工具公司的融资环境在收紧，免费额度会越来越少。如果你在 content-curator 里依赖某个 API 的免费层，现在就该准备一个降级方案，别等到限流那天再改架构。

📺 [打开原文](https://www.wsj.com/finance/investing/aschenbrenners-situational-awareness-tells-investors-it-lost-65-in-third-quarter)

---

## 📋 备选池

### AI

- [Claude(Code) 桌面 APP 全攻略：Code 编程、Design 设计、Cowork 办公收进同一客户端](http://www.bilibili.com/video/av117580048108571) —— 11 月 8 日发布，是目前对 Claude 桌面端整合形态讲得最细的一条，含 Opus 5.5 实测；放备选是因为它是教程不是新事实。
  _技术爬爬虾_
- [Claude Code 零基础终极教程：Hooks、Skills、Subagents、实战项目一次讲透](http://www.bilibili.com/video/av116529475622752) —— 覆盖 Skills 和 Subagents 的系统教程，工程细节密度高，适合你补 Claude Code 的进阶用法。
  _木子不写代码_
- [认真用 Claude Code 的人，迟早会遇见 Everything Claude Code（116K star 配置项目）](http://www.bilibili.com/video/av116319122885806) —— 讲 GitHub 上 116K star 的 Claude Code 配置项目，斜杠命令、子代理、Hooks 都有拆解，对你的项目直接可用。
  _极客魔导师_
- [DeepSeek Harness 实测：同一模型在 Claude Code 和 Harness 里差距比想象大](http://www.bilibili.com/video/av117100337236191) —— 用同一模型对比两套工具链，结论是 Harness 的插件化和缓存命中影响很大，对理解 Agent 工程有参考价值。
  _程序员晓刘_
- [从 LLM 到 Agent Skill，一期打通底层逻辑](http://www.bilibili.com/video/av116227955497963) —— 把 Token、Context、MCP、Agent Skill 串成一条线，适合当概念地图，但发布时间较早，新颖度一般。
  _马克的技术工作坊_

### AI 算力 / 半导体

- [TSMC 的 A14 1.4nm 级节点已准备好做芯片设计](https://www.tomshardware.com/tech-industry/semiconductors/tsmcs-a14-1-4nm-class-node-is-ready-for-chip-design-boost-cells-promise-14-percent-performance-uplift-or-23-percent-power-cut-over-n2p) —— A14 相比 N2P 提升 14% 性能或降 23% 功耗，是本周最硬的制程事实，但离你的日常较远。
  _gmays_
- [TrendForce：内存价格 2027 年企稳、2028 年回落，比原厂说法早数年](https://www.tomshardware.com/pc-components/dram/memory-shortage-could-ease-years-earlier-than-ram-makers-claim-trendforce-says-ram-pricing-will-stabilize-in-2027-and-drop-in-2028) —— 对装机党和本地跑模型的人是利好信号，但只是预测，没有厂商确认。
  _Jowi Morales_
- [被禁的 Nvidia Blackwell 机架出现在中国数据中心，牵出 1400 万美元贷款与间谍指控](https://www.tomshardware.com/tech-industry/artificial-intelligence/banned-nvidia-blackwell-ai-racks-surface-in-china-data-center-tied-to-usd14m-loan-and-alleged-spy-alice-huang) —— 出口管制的执行漏洞有了具体案例，和 Nvidia 治理风波是同一条线，但细节仍属指控阶段。
  _Oliver Haslam_

### 大厂 AI 动态

- [Anthropic 否认 Claude 被「训练来破坏工作」](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/) —— 针对社区指控的官方回应，值得知道，但缺少第三方验证，信息量有限。
  _Anthony Ha_
- [OpenAI 反诉 Apple「非法施压供应商」](https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/) —— Apple 今夏起诉 OpenAI 后的反击，属于法律战进展，对你没有直接行动价值。
  _Anthony Ha_
- [Sakana AI CEO：自研模型不只是为了日本国家安全](https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/) —— 符合你「AI 名人访谈」偏好的一条，但内容偏产业政策，工程细节少。
  _Kate Park_

### 股票

- [Net Interest：Anthropic 的 IPO 是一场信用事件](https://www.netinterest.co/p/a-bankers-guide-to-anthropic) —— 从银行家视角拆 Anthropic IPO 的信用结构，比新闻稿深，但发布时间是 11 月 13 日，略早。
  _Marc Rubinstein_

### 金融

- [巴西税务机关在 GitHub 以 MIT 协议开源其税务计算器](https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2026/novembro/receita-federal-publica-primeiro-codigo-fonte-aberto-no-github-e-amplia-transparencia-da-reforma-tributaria) —— 政府级开源项目，HN 790 分，工程上值得一看，但和你的方向关联弱。
  _dvaplima_
- [Visa、Mastercard、JPMorgan 客户数据被黑客泄露](https://www.wsj.com/finance/banking/visa-mastercard-and-jpmorgan-customer-data-leaked-by-hackers-3b5a0f87) —— 影响面大的安全事件，提醒你个人项目的密钥管理别图省事，但细节被 WSJ 付费墙挡住。
  _mikhael_

### 电子信息与芯片

- [Polymarket 上两个「可疑集群」靠黄仁勋回归赚了 34 万美元](https://deucalionn.vercel.app/polymarket-delit-initie-jensen-huang-nvidia/) —— 预测市场内幕交易的调查，和 Nvidia 治理风波互为注脚，属于有趣但非必读。
  _oska_

---

## 💬 反馈

觉得选稿好/不好？想多看/少看哪类？[提一条 GitHub Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
