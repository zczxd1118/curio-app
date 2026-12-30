# Curio 趋势雷达 · 2026-12-30

> 你的私人主编 · 今日跨域精选 5 条头条 + 18 条备选

_今天最值得盯的两条线：Nvidia 一边被传要自己做 frontier 模型、一边 EUV 产能占比从 1% 涨到 6–9%，算力链的定价权在往上游和模型层两头挤；另一头 Meta AI 负责人 Alexandr Wang 的私下录音被曝，把「AI 后人类不工作」的产业叙事撕开一个口子。工程侧，Claude Code 的 Skills/Subagent 生态仍在快速迭代，值得你花周末时间补课。_

---

## 🌟 AI 算力 / 半导体

### 1. Jensen Huang 称 Nvidia 将转型为 frontier AI 模型公司，从卖铲子走向自己下场挖矿

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _theanonymousone_

黄仁勋在公开场合表示 Nvidia 现在要成为一家 frontier AI model company，而不再只是算力供应商。这条表态和同期 Nemotron 4 开源权重模型被报「击败 Claude Fable 5.2」、Dory2.0 4B 以 4B 参数对标 Gemma 4 26B 的消息叠在一起，说明 Nvidia 正在把模型层当作新的护城河。对做 Agent 和推理优化的人来说，这意味着未来可选的底座模型会多一个强玩家，但也会更绑定 CUDA 生态。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 黄仁勋公开表态 Nvidia 将成为 frontier AI model company，不再只定位为硬件供应商 | 「frontier model company」是战略宣示还是营销话术，要看 Nemotron 4 是否真能在第三方评测中稳定压过 Claude/Gemini 同级 |
| Nvidia 已开源 Nemotron 系列权重模型，Dory2.0 4B 在 HuggingFace 上以 4B 参数对标 26B/35B 级模型 | Nvidia 做模型是否会与自己的大客户（OpenAI、Anthropic、Google）形成直接竞争，尚无明确边界 |
| Nvidia 同期加入 Frontier Model Forum，与主流前沿实验室同台 | 开源权重策略能否持续，还是会在某个版本后转为闭源 API |
| Nvidia 自 2023 年起已投资 100+ 家 AI 初创，覆盖 AI 实验室到机器人 | 模型层收入能否在财报中被单独披露，目前没有口径 |
| Nvidia 的 AI 芯片已占全球 EUV 产能 6–9%，2023 年仅为 1% |  |

**📖 主编点评**

你如果还在选底座模型做 Agent，别只盯 OpenAI/Anthropic 两家——Nemotron 系列值得进你的评测清单，尤其是 4B 级小模型在本地部署和成本敏感场景。同时注意：Nvidia 下场做模型意味着 CUDA 生态的绑定会更深，做推理优化时要把「换卡成本」算进去。

📺 [打开原文](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda)

---

### 3. Nvidia AI 芯片已吃掉全球 6–9% 的 EUV 产能，2023 年还只有 1%

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _acossta_

Epoch AI 的数据显示，Nvidia 的 AI 芯片对全球 EUV 光刻产能的占用从 2023 年的 1% 涨到现在的 6–9%。同期 TSMC 传出明年要涨价 5–10%，两条消息合起来说明先进制程的产能正在被 AI 需求结构性挤占。对做推理部署的人来说，这不是抽象宏观——它意味着未来 12 个月 GPU 和 HBM 的供给会更紧。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Epoch AI 数据：Nvidia AI 芯片占全球 EUV 产能 6–9%，2023 年为 1% | 6–9% 的统计口径是否包含 HBM 与 CoWoS 封装，Epoch 未在摘要中说明 |
| TSMC 被报道计划 2027 年涨价 5–10% | TSMC 涨价能否顺利传导到终端，取决于 2027 年 AI 资本开支是否持续 |
| AI 需求已把运动控制元件的交期推到 12 个月 | EUV 产能挤占是否会反过来限制非 AI 芯片（手机、PC）的供给，尚无定论 |
| 韩国出现针对 GPU/RAM/SSD 的工厂盗窃案，SK Hynix 内存被窃价值约 12.8 万美元 | 涨价周期会持续几个季度，目前只有「明年」这一个时间锚 |

**📖 主编点评**

如果你在做推理优化或本地部署，现在就该把「硬件成本上行」写进你的方案假设里——别默认明年 GPU 会更便宜。做 side project 的话，优先考虑能跑在消费级卡或云上按需计费的架构，别把预算押在自购高端卡上。

📺 [打开原文](https://epoch.ai/data-insights/nvidia-euv-capacity-share)

---

## 🌟 大厂 AI 动态

### 2. Meta AI 负责人 Alexandr Wang 私下录音曝光：称人类「愚蠢」、预测 AI 后社会人类不再工作

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _Connie Loizos_

The Verge 和 TechCrunch 同时拿到 Alexandr Wang 在一次私人创业者活动上的录音，他在其中称人类「stupid」，并预测 AI 能力「显然」会超过人类、社会将进入人类不工作的状态。Meta 对外一直讲的是 AI 提效的温和叙事，这段录音把台面下的判断暴露了出来。29 岁的 Wang 是 Meta AI 的实际掌舵人，这类表态会直接影响监管和公众对 Meta 的信任。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Alexandr Wang 在私人活动录音中称人类「stupid」，并预测 AI 将超越人类能力 | 录音是否完整、有无断章取义，目前只有媒体转述，原始音频未公开 |
| 录音由 The Verge 与 TechCrunch 在 12 月 29 日同日报道，Wang 未公开否认内容 | Meta 是否会因此调整对外沟通口径或内部人事，尚无信号 |
| Wang 现年 29 岁，是 Meta 首席 AI 官，直接负责 Meta 的 AI 战略 | 这类表态对 Meta 的 AI 监管游说和招聘的实际影响，需要观察后续反应 |
| Meta 对外公开叙事与录音内容存在明显落差 | 「人类不工作」是个人观点还是 Meta 内部路线图，无法确认 |

**📖 主编点评**

这条对你做 content-curator 有直接参考价值：大厂高管的私下表态往往比官方博客更能反映真实路线。你可以把「高管访谈/录音/播客」加进你的信号源，比追官方发布更能提前 1–2 个季度看到方向。

📺 [打开原文](https://techcrunch.com/2026/12/29/meta-has-been-selling-a-sunny-story-about-ai-but-in-private-its-chief-ai-officer-painted-a-different-picture/)

---

## 🌟 AI

### 4. 外网 AI 高手 Skills 仓库拆解：Lauren Tan（土豆姐）与 Matt Pocock 的 Agent 驾驭思路

**[AI]** · ⭐⭐⭐⭐ · _技术爬爬虾_

技术爬爬虾这期把 Lauren Tan（Poteto）和 Matt Pocock 两位外网高手的 Skills 仓库和核心思想做了盘点。Matt 的 TypeScript 教程仓库在 GitHub 已有 34 万 Star，土豆姐的 Skills 仓库也是近期外网讨论度最高的之一。这类内容稀缺的地方在于：它讲的是「怎么组织 Agent 的工作流」，而不是又一个工具清单。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 视频盘点 Lauren Tan（Poteto）与 Matt Pocock 的 Skills 仓库与核心思想 | 视频对 Skills 仓库的拆解深度是否足够到可直接复用，需看完整版 |
| Matt Pocock 的 TypeScript 教程项目在 GitHub 获约 34 万 Star | 两位高手的实践是否适用于个人 side project 规模，还是只适合团队工程 |
| 两位是近期外网 AI 社区讨论度最高的 Skills 实践者之一 | Skills 生态仍在快速变化，仓库内容可能几周后就过时 |
| 内容发布于 2026-12-12，属于近三周内的新内容 | 中文区对这套方法论的适配性（工具链、模型差异）尚未验证 |

**📖 主编点评**

你正在做 content-curator 这个 Agent 项目，这期正好是「别人怎么组织 Skills/Subagent」的一手参考。建议周末花 2 小时看完，重点抄他们的目录结构和 prompt 组织方式，而不是抄具体工具。

📺 [打开原文](http://www.bilibili.com/video/av117771492917634)

---

## 🌟 股票

### 5. DeepSeek 考虑 2500 亿美元估值 IPO，最早 2 月初递交文件

**[股票]** · ⭐⭐⭐⭐ · _ftchd_

Reuters 报道 DeepSeek 正在权衡以 2500 亿美元估值 IPO，最早 2 月初递交文件。这个估值放在全球 AI 实验室里属于第一梯队，而 DeepSeek 一直以低成本训练和开源权重著称。如果成真，它会是第一家以 frontier 模型公司身份上市的中国 AI 公司，对国内 AI 融资环境是个标志性事件。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Reuters 报道 DeepSeek 考虑 2500 亿美元估值 IPO | 2500 亿美元估值是否已与承销商敲定，报道只说「weighs」 |
| 最早 2 月初递交文件，消息源为知情人士 | 上市地（港股/美股/其他）尚未披露 |
| DeepSeek 以低成本训练和开源权重模型著称 | 开源权重策略与上市公司披露义务之间如何平衡，没有先例 |
| 同期 OpenAI 被 WSJ 报道年末收入未达内部目标 | 2 月初递交文件的时间点是否会被监管或市场窗口推迟，存在变数 |

**📖 主编点评**

这条和你关系不大但值得记一笔：如果 DeepSeek 真上市，国内 AI 人才和资本的流向会再变一次。你做 Agent 项目选底座模型时，DeepSeek 的开源权重会更有动力持续更新——可以把它当作长期可依赖的选项之一。

📺 [打开原文](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/)

---

## 📋 备选池

### AI 算力 / 半导体

- [TSMC 计划明年涨价 5–10%](https://www.neowin.net/news/tsmcs-reported-2027-price-hike-could-make-your-next-pc-or-phone-cost-more/) —— 和 EUV 产能挤占是同一条线，单独放备选避免头条重复。
  _giuliomagnifico_
- [Moore Threads S180：96GB VRAM，号称 RTX 5080 级性能](https://www.tomshardware.com/pc-components/gpus/moore-threads-s180-graphics-card-touts-rtx-5080-class-performance-with-96gb-of-vram-new-high-end-chinese-gpu-promises-to-do-it-all-for-gaming-and-local-ai) —— 国产 GPU 冲高端，96GB 显存对本地跑大模型有吸引力，但「号称」二字要打折扣。
  _Jeffrey Kampman_
- [免费工具解锁 RTX 40 系被屏蔽的 CUDA 核心，无需刷 VBIOS](https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores) —— nv-uefi-unlocker 让 4080 跑到 4080 Super 的核心数，折腾党可看，稳定性未知。
  _Shane Downing_
- [RTX 3090 编译 Linux 内核比 AMD EPYC 快 49 倍](https://www.tomshardware.com/software/programming/gpu-accelerated-c-compiler-produces-a-linux-kernel-49x-faster-than-an-epyc-cpu-with-only-an-rtx-3090-experimental-effort-yields-impressive-results-but-currently-produces-in-slower-binaries) —— gpucc 实验性编译器，编译快 49 倍但产物慢 7.2 倍，属于「有意思但还不能用」。
  _Bruno Ferreira_
- [日本研究者把 48 层 DRAM 立起来，目标 336GB 显存直贴 GPU](https://www.tomshardware.com/pc-components/dram/researchers-stand-48-dram-dies-on-edge-aim-to-put-336gb-of-memory-directly-atop-a-gpu-rivals-hbm4e-without-tsvs-targets-84gb-and-3-1-tb-s-per-stack-at-less-than-half-the-energy) —— 无 TSV 的 HBM 替代方案，84GB/3.1TB/s，论文阶段但方向值得记。
  _Anton Shilov_
- [韩国成为 RTX 5090 走私中国的新通道，价格炒到 1.2 万美元](https://www.tomshardware.com/pc-components/gpus/south-korea-emerges-as-a-new-route-for-rtx-5090-smuggling-into-china-gpus-reportedly-surface-with-korean-market-warranty-stickers) —— 深圳出现带韩国保修贴的 5090，出口管制的灰色地带在扩大。
  _Kunal Khullar_

### 大厂 AI 动态

- [Google 发布 Nano Banana 3，HN 1318 分](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) —— 12 月初发布，热度已过峰值，但仍是 Gemini 图像线的重要节点。
  _ollin_
- [Gemini Helium 发布，HN 830 分](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) —— Google 12 月中旬的模型更新，和「Gemini 回到 frontier」的叙事配套。
  __hmj_
- [Google 因疑似 Gemini 条款违规，直接停掉整个 GCP 项目](https://canarics.com/blog/google-suspended-our-gcp-project) —— 开发者视角的警示：平台条款的执行力度比想象中硬，做 Agent 产品要留后路。
  _attels33_
- [PlayStation 被曝已用用户个人数据训练 AI 数月，上周才通知](https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training) —— 先上车后补票的典型，做产品时数据合规的时间线值得对照。
  _Jess Weatherbed_
- [Claude 推出办公套件（Docs/Slides），The Verge 称之为「workplace slopification」](https://www.theverge.com/ai-artificial-intelligence/1058674/claude-docs-slides-office-suite-ai-slop) —— Anthropic 往办公场景扩张，和 OpenAI 的路线正面撞上。
  _Allison Johnson_

### 股票

- [OpenAI 年末收入冲刺未达内部目标](https://www.wsj.com/tech/ai/anthropic-ipo-openai-funding-a98add56) —— WSJ 报道，和 DeepSeek 2500 亿估值形成对照，AI 融资叙事在分化。
  _vinayakborkar_
- [美国散户对 AI 股的敞口已超过三分之一](https://www.ft.com/content/c089cba1-d02f-4198-b13a-80534995808b) —— FT 数据，集中度风险在累积，但还没到触发点。
  _thm_
- [Michael Burry 称 Palantir 是「有邪教追随者的泡沫股」并做空](https://247wallst.com/investing/2026/12/17/michael-burry-calls-palantir-a-bubble-stock-with-a-cult-following-and-is-betting-against-it-shares-have-climbed-44-in-six-months/) —— Burry 的空头观点，Palantir 六个月涨 44%，属于观点型内容。
  _mgh2_

### 金融

- [美国国会提出 frontier AI 联邦监管法案（Safe AI Act）](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf) —— 法案 PDF 原文，和 Sam Altman 呼吁设联邦 AI 机构是同一条线。
  _freakynit_
- [法国财政部信息系统遭未授权访问](https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/) —— 官方通报，主权级金融系统被入侵，安全侧的重要事实。
  _LelouBil_
- [Claude 上线个人理财功能](https://claude.com/resources/articles/introducing-personal-finance-in-claude) —— Anthropic 往消费金融场景延伸，和办公套件是同一条扩张线。
  _alwillis_
- [美国核心通胀升至三年高位，Fed 首选指标显示](https://www.cnbc.com/2026/12/23/pce-inflation-november.html) —— 宏观背景，和 AI 资本开支的融资成本直接相关。
  _MilnerRoute_

---

## 💬 反馈

觉得选稿好/不好？想多看/少看哪类？[提一条 GitHub Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
