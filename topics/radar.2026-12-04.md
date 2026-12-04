# Curio 趋势雷达 · 2026-12-04

> 你的私人主编 · 今日跨域精选 5 条头条 + 16 条备选

_今天最重的信号只有一个：Jensen Huang 在参议院银行委员会被两党轮番质询，Warren 直接说他在国会作伪证、应被移交司法部，Trump 却公开支持国会调查——Nvidia 的政治护城河第一次出现裂缝。第二个信号是资本端仍在加速：Baseten 半年内估值翻倍到 300 亿美元，Cognition 三个月从 480 亿冲到 780 亿，Anthropic IPO 已跌破 83 美元发行价。产业基本面和政治风险正在分叉。_

---

## 🌟 大厂 AI 动态

### 1. Huang 在参议院听证会上被指"故意视而不见"，Warren 称其作伪证、应移交司法部

**[大厂 AI 动态]** · ⭐⭐⭐⭐⭐ · _TechCrunch_

12 月 3 日，Jensen Huang 出席参议院银行委员会听证，这是他与中国籍前 Megaspeed 高管关系曝光后的首次公开作证，历时约三小时。两党议员集中追问对华芯片走私、与 Trump 的关系，以及他是否知情 Megaspeed 转售。Warren 会后表示将与同僚讨论把 Huang 移交司法部。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 听证持续约三小时，Huang 首次承认对芯片被转运至中国"有一定了解" | Warren 的刑事移送目前只是表态，是否正式提交、DOJ 是否受理均未确定 |
| 参议院银行委员会首席民主党人 Warren 称将与同僚讨论向 DOJ 提交刑事移送 | "秘密协议"指控来自众议院委员会单方面说法，Nvidia 未逐条回应 |
| Trump 公开表态支持对 Nvidia 进行"强硬、有力、简洁"的国会调查 | 听证对 Nvidia 实际业务（尤其对华销售许可）的短期影响尚不明朗 |
| 众议院中国特别委员会指控 Nvidia 与中方存在"秘密协议" | Trump 一边支持调查一边称 Huang 是盟友，行政分支的真实立场存疑 |
| Huang 提交了五页书面陈述，主张开放权重 AI 与 CUDA 的长期相关性 | GPU 租赁价格目前仍稳定，市场尚未把政治风险计入算力定价 |

**📖 主编点评**

这条对你不是"看热闹"：Nvidia 的政治风险会直接传导到算力价格和模型 API 定价。建议你盯住两个先行指标——GPU 租赁现货价（TechCrunch 今天那篇说还没转红）和 Nvidia 下一份财报的对华收入口径。如果你在做 Agent 项目依赖第三方推理 API，趁现在把供应商备份方案列出来，别等涨价才动手。

📺 [打开原文](https://techcrunch.com/2026/12/03/jensen-huang-lied-to-congress-and-should-be-prosecuted-warren-says/)

---

### 2. Baseten 融资 30 亿美元、估值 300 亿，距上轮仅六个月估值翻倍

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _TechCrunch_

推理基础设施公司 Baseten 完成 30 亿美元融资，估值 300 亿美元，距离上一轮巨额融资只过了六个月，估值翻了一倍多。同一周 Cognition 从 480 亿冲到 780 亿，T. Rowe Price 募了 8.8 亿美元专门买 Anthropic、Databricks 这类晚期标的。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Baseten 本轮融资 30 亿美元，投后估值 300 亿美元 | Baseten 未披露收入与毛利率，300 亿估值缺乏可验证的基本面锚点 |
| 距上一轮融资仅六个月，估值涨幅超过 100% | 推理层竞争激烈（Together、Fireworks、Groq 及云厂商自建），护城河是否成立待观察 |
| Cognition 同日披露估值 780 亿美元，三个月前为 480 亿，年化收入 14 亿美元 | 晚期资本集中涌入是否意味着 IPO 窗口正在关闭，尚无定论 |
| T. Rowe Price 募集约 8.8 亿美元，用于在 Anthropic、Databricks 上市前买入 | Anthropic 破发与一级市场狂热并存，两个信号互相矛盾，暂无法判断哪边是领先指标 |
| Anthropic IPO 后已跌破 83 美元发行价 |  |

**📖 主编点评**

推理层是 AI 工程里最实际的一环——你部署 RAG 或 Agent 后端时迟早要在 Baseten、Together、自建 vLLM 之间选。这类公司估值暴涨通常伴随定价策略变化，建议你现在就去读 Baseten 的定价页和 cold start 文档，把"如果它涨价 50% 我换谁"这个问题提前答完，写进你的项目 README。

📺 [打开原文](https://techcrunch.com/2026/12/03/inference-startup-baseten-raises-3b-at-30b-valuation/)

---

## 🌟 AI 算力 / 半导体

### 3. Rust 写的开源 Nvidia Linux 驱动 nvdriver：V100 显存带宽提升 26%，解锁 SR-IOV 与 P2P

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Tom's Hardware_

一个 clean-room 实现的开源 Nvidia Linux 内核驱动 nvdriver 出现在 GitHub，用 Rust 写成。实测在 Tesla V100 上带来 26% 的显存带宽提升，并解锁了官方驱动长期不开放给消费级/旧卡的 SR-IOV vGPU 和 PCIe peer-to-peer。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| nvdriver 为 clean-room 开源实现，代码托管在 github.com/QuixiAI/nvdriver | 26% 带宽提升的具体测试条件（负载类型、驱动版本对比）尚未公开，可能不适用于所有工作负载 |
| 驱动使用 Rust 编写，面向 Linux 内核 | clean-room 实现的法律风险未明，Nvidia 官方态度未知 |
| Tesla V100 上实测显存带宽提升 26% | 对 H100/B200 等新卡的支持程度未披露，目前证据集中在 V100 |
| 解锁 SR-IOV vGPU 支持与 PCIe peer-to-peer 通信 | 生产环境稳定性未经大规模验证，不建议直接上生产 |
| 提供完整遥测能力 |  |

**📖 主编点评**

这条对你是硬件+软件交叉的甜点区：电子信息背景 + AI 工程实践。V100 是二手市场最便宜的 32GB 显存卡，26% 带宽提升意味着本地跑 7B-13B 模型的性价比又上一档。周末可以拿一台带 V100 的机器试装，重点验证两件事：SR-IOV 能不能真的切出多个 vGPU 给不同容器，以及 P2P 对多卡张量并行的实际收益。这类一手实测写出来就是简历素材。

📺 [打开原文](https://www.tomshardware.com/pc-components/gpus/new-open-source-linux-nvidia-gpu-driver-unlocks-hidden-performance-and-features-26-percent-vram-bandwidth-boost-on-tesla-v100-cards-unlocks-sr-iov-vgpu-and-peer-to-peer-pcie-driver-written-in-rust)

---

## 🌟 金融

### 4. Claude 上线 Personal Finance：把银行账户、消费数据接进对话，Agent 开始碰钱

**[金融]** · ⭐⭐⭐⭐ · _Hacker News_

Anthropic 在 Claude 里推出 Personal Finance 功能，用户可以把个人财务数据接入对话，让 Claude 做预算分析、消费归类和财务问答。这是 Claude 从"通用助手"向"持有敏感凭证的垂直 Agent"迈出的明确一步。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Anthropic 官方发布 Personal Finance in Claude 功能 | 数据接入方式（Plaid 类聚合、手动上传还是 OAuth 直连）官方页面未详细说明 |
| 功能定位为在 Claude 内处理个人财务数据与问答 | 数据留存、是否用于训练、加密与访问控制策略尚不清晰 |
| 发布渠道为 claude.com 官方资源页 | 与 Claude 此前"订阅用户对话仍可能进入训练"的争议如何协调，未见说明 |
|  | 金融数据接入后的责任边界（错误建议导致损失）无公开条款 |

**📖 主编点评**

这是你该重点拆的产品案例：一个 Agent 要接敏感数据，就必须回答"凭证怎么存、权限怎么收、出错谁负责"三个问题。建议你把 Claude 的授权流程完整走一遍并截图记录——它怎么引导用户授权、怎么展示数据范围、怎么撤销。这套交互设计直接可以搬进 content-curator 未来接你个人数据（阅读记录、RSS 订阅）的场景。

📺 [打开原文](https://claude.com/resources/articles/introducing-personal-finance-in-claude)

---

## 🌟 AI

### 5. 从 ChatBot 到 Super Agent：三年演进史把 ReAct、MCP、Skills、Subagent、Harness 串成一条线

**[AI]** · ⭐⭐⭐ · _程序员鱼皮_

程序员鱼皮昨天发布一条梳理视频，把 AI Agent 这三年的演进按 ReAct → MCP → Skills → Loop → Subagent → Agent Teams → Harness → Personal Agent 的顺序串起来讲。不是教程，是概念地图。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 视频发布于 2026-12-03，时长覆盖完整概念链 | 概念划分是否准确、有无过度简化，需对照原始论文与官方文档核实 |
| 覆盖 ReAct、MCP、Skills、Loop、Subagent、Agent Teams、Harness、Personal Agent 八个概念 | 视频未提供代码或配置示例，工程价值有限 |
| 定位为概念串联而非实操教学 | "三年演进"的叙事框架属于作者个人归纳，非行业共识 |

**📖 主编点评**

你已经在做 content-curator，缺的不是再学一个概念，而是一张能自检的地图。建议用这条视频当索引，但别当教材——看完后拿它列的八个概念逐个对照你自己的项目：你的 Agent 用了几层？缺哪层？把答案写成一段项目架构说明，比看十遍视频有用。

📺 [打开原文](http://www.bilibili.com/video/av117723006768526)

---

## 📋 备选池

### AI 算力 / 半导体

- [Nvidia 与 SpaceX 合作，把数据中心送上太空](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) —— 556 分，但细节太少、时间表不明，更像 PR 而非可评估的工程计划，放备选观察后续。
  _The Next Platform_
- [腾讯、阿里、字节在美管制后把 Nvidia 预算转向国产芯片](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) —— 中国三家最大买家的采购转向是结构性信号，但 HN 只有 22 分、原文细节有限，值得知道不必深读。
  _Reuters_
- [四起联邦案件追出 9.74 亿美元 Nvidia 芯片与服务器流向中国](https://ailately.com/articles/chip-smuggling-route-to-china) —— 给今天听证会提供事实底座的具体数字，但单一来源、未经交叉验证，等主流媒体跟进再升级。
  _Hacker News_
- [Nvidia 据报 Q4 游戏 GPU 供应再砍 20-30%](https://videocardz.com/newz/nvidia-reportedly-cuts-gaming-gpu-supply-by-another-20-30-for-q4) —— 对想攒机器跑本地模型的人是实际影响，但属传闻级别，且与 AI 主线关系较弱。
  _VideoCardz_
- [AMD CTO：内存涨价会让更多内存流向服务器，客户端收入将下滑](https://www.tomshardware.com/pc-components/cpus/amd-cto-says-high-ram-prices-will-free-up-for-memory-for-servers-as-desktop-pc-market-declines-warns-of-decline-across-its-entire-set-of-skus-due-to-memory-shortage) —— 内存短缺正在重塑 PC 与服务器的资源分配，对自建推理机器的人是成本预警。
  _Tom's Hardware_

### 大厂 AI 动态

- [CellGemma：DeepMind 发布预测细胞反应、加速癌症疗法的模型](https://deepmind.google/models/gemma/cellgemma/) —— 本周少见的"AI 用于真科学"的发布，576 分，但离你的工程实践较远，备选。
  _Google DeepMind_
- [Gemini 4 Live 与 Live Translate 上线](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) —— 实时语音+翻译是 Agent 语音入口的关键拼图，但官方博客信息密度低，等实测再说。
  _Google_
- [vibe-coding 创业公司转向广告增长，垃圾信息风险浮现](https://techcrunch.com/2026/12/03/vibe-coding-startups-look-to-advertising-for-growth-but-spam-risks-loom/) —— Replit、Emergent 开始接 Google Ads，说明 vibe coding 赛道已进入获客战，对判断工具选型有参考。
  _TechCrunch_
- [OpenAI 因气候污染被提交联合国人权理事会投诉](https://www.theverge.com/ai-artificial-intelligence/1049817/openai-chatgpt-human-rights-complaint-climate) —— 数据中心能耗第一次被抬到人权框架下，是长期监管信号，短期无实质动作。
  _The Verge_

### 金融

- [Goldman Sachs 称已看到 AI 取代美国岗位的初步迹象](https://finance.yahoo.com/markets/article/goldman-sachs-is-seeing-the-first-signs-of-ai-taking-american-jobs-191438734.html) —— 就业冲击从预测变成观测，但"初步迹象"缺乏可量化口径，作为趋势背景记录。
  _Yahoo Finance_
- [Aschenbrenner 的 Situational Awareness 告知投资者三季度亏损 65%](https://www.wsj.com/finance/investing/aschenbrenners-situational-awareness-tells-investors-it-lost-65-in-third-quarter-de8e9797) —— AI 主题基金单季亏 65%，是"AI 泡沫"叙事里最硬的一个反例数字，值得记住。
  _WSJ_
- [美联储担心 AI Agent 可能触发银行挤兑](https://gizmodo.com/the-fed-is-worried-ai-agents-could-trigger-a-bank-run-2000840566) —— Agent 自主执行金融操作的系统性风险第一次进入央行视野，和 Claude Personal Finance 对照看很有意思。
  _Gizmodo_

### 股票

- [Anthropic 跌破 83 美元 IPO 发行价，上市后涨势瓦解](https://www.reuters.com/business/anthropic-breaks-below-83-ipo-price-debut-rally-unravels-2026-11-24/) —— 一级市场狂热与二级市场破发的对照样本，是判断 AI 估值周期最直接的一个价格信号。
  _Reuters_
- [Anthropic IPO 承销银行关闭了本用于稳定股价的头寸](https://www.reuters.com/markets/us/anthropics-ipo-bank-closed-position-meant-stabilize-stock-removing-source-2026-11-20) —— 稳定机制撤出解释了破发为何这么快，属于金融技术细节，对理解 IPO 结构有用。
  _Reuters_

### 电子信息与芯片

- [Polymarket 上 Huang 复职相关的内幕交易调查](https://deucalionn.vercel.app/polymarket-delit-initie-jensen-huang-nvidia/) —— 两个可疑账户在 Huang 复职事件上赚超 34 万美元，483 分，是预测市场有效性的反面案例。
  _Hacker News_
- [WSJ 社论：让 Huang 复任 CEO 将付出重大国家安全与政治代价](https://www.wsj.com/opinion/nvidia-jensen-huang-donald-trump-130e644c) —— 建制派对 Huang 复职的公开反对，是今天听证会的舆论前奏，可与头条对照阅读。
  _WSJ_

---

## 💬 反馈

觉得选稿好/不好？想多看/少看哪类？[提一条 GitHub Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
