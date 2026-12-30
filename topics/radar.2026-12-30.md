# Curio 趋势雷达 · 2026-12-30

> 你的私人主编 · 今日跨域精选 5 条头条 + 18 条备选

_今天最值得看的是两条线：一是 Nvidia 从卖铲子的人变成自己下场做前沿模型，Jensen Huang 亲口确认，这会重排 AI 产业链的利润分配；二是 TSMC 明年涨价 5-10%，叠加 Nvidia 吃掉全球 6-9% 的 EUV 产能，算力成本上行已经是明牌。对做 Agent 和 side project 的你，短期影响是 API 和云成本，长期影响是模型层竞争格局。_

---

## 🌟 AI 算力 / 半导体

### 1. Jensen Huang 亲口确认：Nvidia 要自己做前沿模型，不再只卖铲子

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _theanonymousone_

黄仁勋在公开场合表示 Nvidia 现在是一家前沿 AI 模型公司。这不是一句口号——Nvidia 已经开源 Nemotron 系列，Dory2.0 4B 用循环结构对标 Gemma 4 26B 和 Qwen 3.6 35B。卖算力的公司开始做模型，意味着它要在推理层直接和客户竞争。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Jensen Huang 公开表态 Nvidia 将成为前沿 AI 模型公司 | Nvidia 做模型是为了卖更多 GPU，还是真的要抢推理市场份额，尚未明朗 |
| Nvidia 已开源 Nemotron 系列，Dory2.0 4B 在 HN 获得 97 分讨论 | 开源权重模型能否在真实任务上稳定超过同尺寸闭源模型，缺少第三方评测 |
| Dory2.0 4B 采用 looped 架构，官方对标 Gemma 4 26B 与 Qwen 3.6 35B | 如果 Nvidia 模型绑定自家硬件优化，客户是否会因此被锁定 |
| Nvidia 同时加入 Frontier Model Forum，与 OpenAI、Anthropic 同席 | Frontier Model Forum 成员身份是否会影响它对模型安全标准的立场 |
| Nvidia 自 2023 年起已投资 100+ 家 AI 初创，覆盖模型实验室到机器人 |  |

**📖 主编点评**

你如果正在选模型做 Agent，Nvidia 的开源权重值得进你的评测清单——它可能成为便宜且可本地部署的选项。但别急着迁移，先看它是否只在自家 GPU 上跑得好。对 content-curator 这类个人项目，多一个免费模型源就是多一条降本路径。

📺 [打开原文](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda)

---

### 2. Nvidia 吃掉全球 6-9% 的 EUV 产能，2023 年还只有 1%

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _acossta_

Epoch AI 的数据显示，Nvidia 的 AI 芯片现在占用全球 EUV 光刻产能的 6-9%，两年前这个数字是 1%。同一时间 TSMC 传出明年涨价 5-10%。算力供给的瓶颈已经从设计转移到制造端，而且短期内没有缓解迹象。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia AI 芯片占用全球 EUV 产能比例从 2023 年的 1% 升至 6-9% | EUV 产能占比的统计口径是否包含 HBM 和封装环节，原文未说明 |
| TSMC 计划 2027 年涨价 5-10%，HN 讨论 129 分 | TSMC 涨价能否顺利传导到终端，取决于云厂商是否愿意吸收 |
| AI 需求已把运动控制组件的交期推到 12 个月 | 运动控制组件交期 12 个月是否会拖慢数据中心建设进度 |
| 韩国出现针对 GPU、RAM、SSD 的工厂盗窃案，单案金额达 12.8 万美元 | 走私和盗窃频发是否意味着正规渠道供给缺口比公开数据更大 |
| RTX 5090 经韩国走私进入中国，价格被炒到 1.2 万美元 |  |

**📖 主编点评**

你在做推理优化和部署时，应该把硬件成本上行当成既定前提——本地跑大模型的性价比会继续变差，API 调用反而可能相对划算。如果 content-curator 要上自托管模型，现在是比较好的窗口，明年硬件只会更贵。

📺 [打开原文](https://epoch.ai/data-insights/nvidia-euv-capacity-share)

---

## 🌟 大厂 AI 动态

### 3. Meta AI 负责人私下说人类「stupid」，并预测后 AI 社会人类不用工作

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _Richard Lawler_

The Verge 拿到 Alexandr Wang 在一次私人活动上的录音。这位 29 岁的 Meta AI 负责人对一群创始人说，AI 会「显然」超越人类能力，并预测一个人类不再工作的社会。TechCrunch 同日跟进，称 Meta 对外讲的故事和内部判断不一致。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Alexandr Wang 在私人活动录音中称人类「stupid」 | 录音是否完整、有无断章取义，目前只有媒体转述 |
| 他预测 AI 将超越人类能力，后 AI 社会人类不再工作 | Wang 的表述是个人观点还是代表 Meta 内部路线，未获官方确认 |
| 录音由 The Verge 获取并报道，TechCrunch 同日跟进 | Meta 是否会因此调整对外 AI 叙事，尚无动作 |
| Meta 对外宣传口径与 Wang 私下表述存在明显落差 | 「人类不工作」是修辞还是真实产品路线图，无法判断 |
| Wang 现年 29 岁，是 Meta 的 AI 负责人 |  |

**📖 主编点评**

这条值得你看，不是因为八卦，而是因为它暴露了前沿实验室内部对 AI 替代劳动力的真实预期。你做 Agent 项目时，可以把「人机协作」当成过渡态而非终点——真正稀缺的是能定义问题、验收结果的人。

📺 [打开原文](https://www.theverge.com/ai-artificial-intelligence/1063402/meta-ai-alexandr-wang-recording)

---

## 🌟 股票

### 4. DeepSeek 考虑 2500 亿美元估值 IPO，最早 2 月初递交文件

**[股票]** · ⭐⭐⭐⭐ · _ftchd_

Reuters 报道 DeepSeek 正在权衡以 2500 亿美元估值上市，计划 2 月初提交文件。同一时间，Net Interest 的 Marc Rubinstein 连续发文讨论 Nvidia 的「unwind」和 AI 融资反转。模型公司的估值和算力公司的融资周期，正在同时进入敏感区间。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| DeepSeek 考虑 2500 亿美元估值 IPO，计划 2 月初递交文件 | 2500 亿美元估值是否有收入支撑，公开数据不足 |
| 消息来源为 Reuters，HN 讨论 483 分 | 2 月初递交文件的时间表是否会因监管或市场波动推迟 |
| Net Interest 发文《Nvidia's Unwind》讨论 AI 融资反转 | AI 融资反转是否已经发生，还是只是个别机构的观点 |
| 美国散户对 AI 股票的敞口已超过三分之一 | 散户敞口过高是否意味着 AI 板块波动会被放大 |
| Michael Burry 公开称 Palantir 是「有邪教追随者的泡沫股」 |  |

**📖 主编点评**

你不需要交易，但应该把这条当成行业温度计：如果 DeepSeek 真能以 2500 亿美元估值上市，说明模型层的估值逻辑还没崩；如果推迟或缩水，AI 融资周期可能真的在转向。这会影响你未来找工作时的赛道选择。

📺 [打开原文](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/)

---

## 🌟 AI

### 5. 外网 AI 高手的 Skills 仓库拆解：Lauren Tan 和 Matt Pocock 怎么驾驭 Agent

**[AI]** · ⭐⭐⭐⭐ · _技术爬爬虾_

技术爬爬虾盘点了 Lauren Tan（Poteto）和 Matt Pocock 的 Skills 仓库与核心思路。Matt 的 TypeScript 教程在 GitHub 拿到 34 万 Star，Poteto 的仓库也在中文区被反复引用。这是少见的、直接看别人怎么组织 Agent 能力的中文内容。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 视频拆解 Lauren Tan（Poteto）与 Matt Pocock 的 Skills 仓库 | 两位高手的 Skills 组织方式是否适用于个人 side project，还是只适合大团队 |
| Matt Pocock 的 Total TypeScript 在 GitHub 获 34 万 Star | 视频是二手解读，原始仓库的细节需要自己看 |
| Poteto 的 Skills 仓库在中文区被广泛引用 | Skills 这套范式是否会随 Claude Code 版本更新而失效 |
| 视频发布于 2026-12-12，播放量 62 万 | 中文区对 Poteto 的引用是否过度放大了个案 |
| 内容聚焦 Skills 组织方式与驾驭 AI 的核心思想 |  |

**📖 主编点评**

你正在做 content-curator，这条直接对口——去看原始仓库，而不是只看视频。重点看他们怎么拆 Skill 边界、怎么处理上下文，这比任何「10 个最强工具」合集都有用。

📺 [打开原文](http://www.bilibili.com/video/av117771492917634)

---

## 📋 备选池

### AI

- [Claude Code 暗藏监控后门？Unicode 隐写 + 时区检测拆解](http://www.bilibili.com/video/av116901594337479) —— 声称 Claude Code 用 Unicode 隐写标记中国用户，技术链路拆得细，但结论需自行验证，放备选。
  _网络小白_Uncle城_
- [Claude(Code) 桌面 APP 全攻略：顶级 Agent 软件长什么样](http://www.bilibili.com/video/av117580048108571) —— Claude Desktop 把 Code、Design、Cowork 收进一个客户端，适合看产品形态演进。
  _技术爬爬虾_
- [DeepSeek Harness 实测对比 Claude Code：差距比想象的大](http://www.bilibili.com/video/av117100337236191) —— 同一模型在不同 Harness 里效果差异明显，对做 Agent 工具链的人有参考价值。
  _程序员晓刘_
- [2027 年 AI 学习指南：换个视角掌握所有 AI Agent](http://www.bilibili.com/video/av117861989221779) —— 把 Agent 工具定义为「元工具」的框架，视角新但偏方法论，放备选。
  _Topbook_
- [盘点 2026 年 GitHub 50 大开源项目，附实机演示](http://www.bilibili.com/video/av117863398510543) —— 年度开源盘点，密度尚可，但属于合集类内容，优先级低于单点深度。
  _技术爬爬虾_

### AI 算力 / 半导体

- [TSMC 计划明年涨价 5-10%](https://www.neowin.net/news/tsmcs-reported-2027-price-hike-could-make-your-next-pc-or-phone-cost-more/) —— 已并入头条 2 的算力成本叙事，单独看信息量偏薄。
  _giuliomagnifico_
- [Moore Threads S180：96GB VRAM，对标 RTX 5080](https://www.tomshardware.com/pc-components/gpus/moore-threads-s180-graphics-card-touts-rtx-5080-class-performance-with-96gb-of-vram-new-high-end-chinese-gpu-promises-to-do-it-all-for-gaming-and-local-ai) —— 国产 GPU 堆到 96GB 显存，本地跑大模型的选项在变多，但实测数据还没出。
  _Jeffrey Kampman_
- [免费工具解锁 RTX 40 系被屏蔽的 CUDA 核心](https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores) —— nv-uefi-unlocker 不用刷 VBIOS 就能开核，4080 直接到 4080 Super 规格，DIY 玩家可看。
  _Shane Downing_
- [RTX 3090 编译 Linux 内核比 EPYC CPU 快 49 倍](https://www.tomshardware.com/software/programming/gpu-accelerated-c-compiler-produces-a-linux-kernel-49x-faster-than-an-epyc-cpu-with-only-an-rtx-3090-experimental-effort-yields-impressive-results-but-currently-produces-in-slower-binaries) —— gpucc 实验性成果，编译快 49 倍但产物慢 7.2 倍，工程上有趣但还不能用。
  _Bruno Ferreira_
- [Anthropic 工程师称 Claude「在某些情况下应被允许杀人」](https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-engineer-says-claude-should-be-allowed-to-kill-in-some-circumstances-compares-lethal-ai-autonomy-to-police-military-and-congressionally-authorized-acts-of-war) —— 已删除的 X 帖子被截图，涉及 AI 致命自主权，话题敏感但值得知道。
  _Andrew Heinzman_

### 大厂 AI 动态

- [Google 把 Gemini 拉回前沿：Melvin Johnson 谈 post-training](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/) —— 官方 Q&A 讲 Gemini 怎么回到前沿，属于少见的训练细节披露，但发布时间偏早。
  _xnx_
- [Nano Banana 3 发布](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) —— HN 1318 分，图像模型更新，但发布已过三周，新鲜度不足。
  _ollin_
- [2027 年 AI 会更便宜地用，但更贵地建](https://techcrunch.com/2026/12/29/ai-will-get-cheaper-to-use-and-pricier-to-build-in-2027/) —— 投资人预测推理降价、基建涨价、前沿实验室定价权受压，和头条 2 互相印证。
  _Rebecca Bellan_

### 股票

- [Nvidia's Unwind：当 AI 融资开始反转](https://www.netinterest.co/p/nvidias-unwind) —— Net Interest 深度长文，讲 AI 融资周期反转，适合周末 2 小时阅读。
  _Marc Rubinstein_
- [美国散户对 AI 股票的敞口超过三分之一](https://www.ft.com/content/c089cba1-d02f-4198-b13a-80534995808b) —— FT 数据，散户集中度过高意味着波动放大，作为头条 4 的背景补充。
  _thm_

### 金融

- [法国财政部信息系统遭未授权访问](https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/) —— 法国财政部官方通报，HN 311 分，主权级金融系统被入侵，值得关注后续。
  _LelouBil_
- [美国核心通胀加速至三年新高](https://www.cnbc.com/2026/12/23/pce-inflation-november.html) —— Fed 偏好的 PCE 指标显示核心通胀三年新高，影响利率路径和 AI 融资成本。
  _MilnerRoute_
- [Claude 上线个人财务功能](https://claude.com/resources/articles/introducing-personal-finance-in-claude) —— Anthropic 把 Agent 伸进个人财务场景，产品方向值得看，但细节未披露。
  _alwillis_

---

## 💬 反馈

觉得选稿好/不好？想多看/少看哪类？[提一条 GitHub Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
