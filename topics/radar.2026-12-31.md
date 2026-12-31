# Curio 趋势雷达 · 2026-12-31

> 你的私人主编 · 今日跨域精选 5 条头条 + 15 条备选

_今天最值得盯的是两件事：Nvidia 从卖铲子转向亲自做前沿模型，以及 Gemini 4 代码被窃后 FBI 介入——AI 竞争正从算力与模型层蔓延到安全与法律层。同时，AI 对就业的冲击开始有硬数据（英国毕业生岗位近 80% 下滑），这不是远虑。_

---

## 🌟 AI 算力 / 半导体

### 1. 黄仁勋宣布 Nvidia 要做前沿模型公司：卖铲子的要亲自下场挖矿

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _theanonymousone_

黄仁勋在最新表态中称 Nvidia 将转型为前沿 AI 模型公司，不再只做芯片供应商。结合 Nvidia 已投资 100+ AI 初创、并加入 Frontier Model Forum，这不是一句口号，而是从基础设施向模型层延伸的明确信号。对开发者来说，未来模型选择里会多一个自带算力优势的玩家。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 黄仁勋公开表示 Nvidia 将成为前沿 AI 模型公司，定位从芯片供应商扩展至模型层 | Nvidia 是否真的会发布自有前沿闭源模型，还是以开源模型 + 生态绑定为主，尚未明确 |
| Nvidia 自 2023 年起已投资超过 100 家 AI 初创公司，覆盖模型、机器人与基础设施 | 模型业务与芯片客户（OpenAI、Anthropic、Google）之间的利益冲突如何平衡，没有公开方案 |
| Nvidia 与 SpaceXSI 一同加入 Frontier Model Forum，参与前沿模型治理讨论 | Nemotron 4 的基准成绩来自单一推特来源，缺乏第三方复现 |
| Nvidia 开源模型 Nemotron 4 被报道在部分基准上超过 Claude Fable 5.2 | Nvidia 是否会把模型能力与 CUDA 生态深度捆绑，从而改变开发者的迁移成本，仍属推测 |
| Nvidia 的 Nemotron Dory2.0 4B 以 4B 参数对标 Gemma 4 26B 与 Qwen 3.6 35B |  |

**📖 主编点评**

你正在做 content-curator 这类 Agent 项目，模型选型是长期决策。Nvidia 下场意味着未来可能出现“算力-模型-工具链”打包的方案，值得在架构上保持模型可替换（抽象一层 provider 接口），别把业务逻辑写死在某个 SDK 上。

📺 [打开原文](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda)

---

## 🌟 大厂 AI 动态

### 2. Gemini 4 代码被窃，FBI 介入调查：前沿模型的攻击面已经不只是权重

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _Jess Weatherbed_

Google 确认黑客通过一名员工凭证从测试环境窃取了 Gemini 4 Hydrogen 与 Carbon 两个模型的代码副本，FBI 已介入调查。Google 未说明模型权重是否泄露。这件事的意义在于：即使权重没丢，训练与推理代码本身就是高价值资产，前沿实验室的安全边界正在被重新定义。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Google 报告黑客从测试环境窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的代码副本 | 代码泄露对模型复现的实际帮助有多大，取决于代码与权重、数据的耦合程度，目前无法评估 |
| 攻击入口是一名员工的凭证，属于内部权限被滥用 | 是否会有更多前沿实验室披露类似事件，还是选择沉默，尚不明朗 |
| FBI 正在调查此次针对 Google 的网络攻击 | FBI 介入是否意味着 AI 模型资产被正式纳入关键基础设施保护范畴，仍属判断 |
| Google 未确认模型权重是否被窃，只承认代码副本泄露 | 对普通开发者的间接影响（如 API 风控收紧、合规审查加码）可能在未来数月显现，但尚无具体政策 |
| The Verge 将 2026 年称为“AI 安全灾难之年”，Hugging Face、OpenAI、Anthropic 均出现过安全事件 |  |

**📖 主编点评**

你在搜狗实习、也在做个人 Agent 项目，只要接第三方模型 API，就要意识到账号与凭证是攻击面。建议把 API key 放进环境变量或密钥管理，别硬编码进仓库；同时关注各家在安全事件后的风控策略变化，避免自己的项目被误伤。

📺 [打开原文](https://www.theverge.com/tech/1063534/google-gemini-hydrogen-carbon-ai-code-theft-fbi)

---

## 🌟 AI

### 3. 外网 AI 高手的 Skills 仓库拆解：Matt Pocock 与“土豆姐”怎么驾驭 Agent

**[AI]** · ⭐⭐⭐⭐ · _技术爬爬虾_

技术爬爬虾盘点了 Lauren Tan（Poteto，土豆姐）和 Matt Pocock 的 Skills 仓库与核心思路。两人都是外网热度最高的 AI 工程实践者，Matt 的 TypeScript 教程在 GitHub 拿到 34 万 Star。这类内容稀缺在于它展示的是“别人怎么组织 Agent 能力”，而不是又一个工具清单。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 视频拆解了 Lauren Tan（Poteto）与 Matt Pocock 的 Skills 仓库结构 | 这些 Skills 仓库的实践是否可直接迁移到 Claude Code / Cursor 的 Skills 机制，视频未做完整验证 |
| Matt Pocock 是 TypeScript 教程 Total TypeScript 创作者，GitHub 约 34 万 Star | 两位作者的思路是否代表社区主流，还是个人风格，缺乏横向对比 |
| Lauren Tan 在 GitHub 上维护公开的 Skills 仓库，被中文社区称为“土豆姐” | Skills 的复用边界（哪些能力适合写成 Skill、哪些不适合）没有统一结论 |
| 内容聚焦 Skills 的组织方式与驾驭 AI 的核心思想，而非工具罗列 | 对国内网络环境下的可用性，视频未涉及 |
| 视频发布于 2026-12-12，属于近期内容 |  |

**📖 主编点评**

你的 content-curator 项目正好在做 Agent 能力组织，这类“别人怎么拆 Skills”的一手材料比教程更值钱。建议看完后对照自己的项目，把重复出现的 prompt 片段抽成 Skill，并记录哪些 Skill 真正被复用——这本身就是简历里可讲的工程细节。

📺 [打开原文](http://www.bilibili.com/video/av117771492917634)

---

## 🌟 股票

### 4. DeepSeek 考虑 2500 亿美元估值 IPO，最早 2 月初递交文件

**[股票]** · ⭐⭐⭐⭐ · _ftchd_

路透社报道 DeepSeek 正在权衡以 2500 亿美元估值进行 IPO，最早 2 月初提交文件。这个估值放在全球 AI 实验室里也属第一梯队，且时间点紧接 Nvidia 宣布做前沿模型。中国 AI 资产的定价正在被重新锚定，但 2500 亿是否站得住，要看收入与算力成本能否撑住。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 路透社报道 DeepSeek 正在权衡 IPO，估值约 2500 亿美元 | 2500 亿美元估值对应的收入与利润基础未披露，是否合理无法判断 |
| 文件最早可能在 2 月初提交 | IPO 时间表可能因监管或市场环境变化而推迟 |
| 消息来源为知情人士，DeepSeek 未公开确认 | DeepSeek 的模型商业化路径（API、企业服务、开源生态）能否支撑该估值，尚不明朗 |
| 同期 Nvidia 宣布转型前沿模型公司，AI 资产定价环境正在变化 | 中美 AI 资产估值差是否会因这次 IPO 收敛，属于中长期判断 |
| 美国零售投资者对 AI 股票的敞口已超过三分之一（FT 报道） |  |

**📖 主编点评**

你不需要去炒概念股，但 DeepSeek 的 IPO 会直接影响国内 AI 工具链的定价与生态。如果你在项目里用了 DeepSeek API，关注其上市后的定价策略变化；同时这也是一个观察“中国 AI 公司如何讲商业化故事”的窗口，对做产品有参考价值。

📺 [打开原文](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/)

---

## 🌟 金融

### 5. SpaceX 与 Tesla 被曝暗中提取模型，Anthropic 切断访问权限

**[金融]** · ⭐⭐⭐⭐ · _keltex_

Bloomberg 援引 NYT 报道称，SpaceX 和 Tesla 在暗中提取 Anthropic 模型后被切断访问权限。这件事把“模型访问权”变成了可被收回的商业筹码，也说明大厂之间的模型依赖关系比表面更脆弱。对开发者而言，单一模型供应商的风险再次被摆上台面。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Bloomberg 援引 NYT 报道，SpaceX 和 Tesla 失去 Anthropic 访问权限 | “暗中提取模型”具体指蒸馏、越狱还是其他方式，报道未说明 |
| 原因是两家公司被指暗中提取（covertly lifting）模型 | Anthropic 切断访问是永久还是临时，尚不清楚 |
| Anthropic 未公开评论具体细节 | 此事是否会引发其他模型厂商收紧企业客户条款，属于推测 |
| 同期 Nvidia 宣布自己做前沿模型，模型层竞争加剧 | 对普通 API 用户的影响有限，但企业级合同可能加入更严的审计条款 |
| 美国参议员已警告 Meta、Google、OpenAI、SpaceX 不得报复举报人 |  |

**📖 主编点评**

你做 content-curator 时如果依赖单一模型 API，这就是一个提醒：把模型调用抽象成可切换的层，至少准备一个备用 provider。另外，这件事也说明“模型访问权”本身是谈判筹码，个人项目别把关键流程绑死在一家。

📺 [打开原文](https://www.bloomberg.com/news/articles/2026-12-30/spacex-and-tesla-lose-anthropic-access-after-covertly-lifting-models-nyt)

---

## 📋 备选池

### AI 算力 / 半导体

- [Nvidia AI 芯片占用全球 EUV 产能 6–9%，2023 年仅为 1%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) —— Epoch AI 数据：Nvidia 对 EUV 产能的占用三年涨了 6 倍，是算力扩张的硬约束证据。
  _acossta_
- [TSMC 计划明年涨价 5%–10%](https://www.neowin.net/news/tsmcs-reported-2027-price-hike-could-make-your-next-pc-or-phone-cost-more/) —— 代工涨价会传导到 PC 与手机，但消息源为报道而非官方公告，先放备选。
  _giuliomagnifico_
- [Broadcom 下一代 AI 芯片封装功耗达 3000W，Frore 液冷方案进场](https://www.tomshardware.com/pc-components/liquid-cooling/broadcoms-upcoming-ai-chip-packages-to-consume-3-000w-ai-xpus-pack-6-000-mm2-of-stacked-silicon-and-12-hbm-stacks-frores-multistage-liquidjet-coldplates-step-in-to-cool-extreme-hotspots) —— 3000W 封装 + 12 层 HBM，散热正在成为 AI 芯片的下一道门槛。
  _Anton Shilov_
- [AI 研究员称“完全解决”KV cache 问题，内存省 10 倍](https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype) —— LastKV 把 128K token 的 KV cache 从 36GiB 压到 3.75GiB，但报道自己都提醒有 hype 成分。
  _Shane Downing_
- [英国招聘公司报告毕业生岗位近 80% 下滑，编程岗受冲击最大](https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-is-destroying-the-job-market-in-the-uk-a-recruitment-firm-reports-a-near-80-drop-in-jobs-for-graduates-and-programming-roles-are-among-the-most-impacted) —— Reed 的数据是 AI 冲击就业的第一批硬数字，对正在找工作的你直接相关。
  _Monica J White_

### 大厂 AI 动态

- [Google 发布 Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) —— HN 1318 分，但发布已过三周，新鲜度不足，放备选。
  _ollin_
- [Google 称 Gemini 已回到前沿：Melvin Johnson 谈后训练 Q&A](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/) —— 后训练细节的一手 Q&A，工程密度高，适合周末深读。
  _xnx_
- [Meta AI 负责人 Alexandr Wang 私下称人类“愚蠢”，预测后 AI 社会人类不工作](https://www.theverge.com/ai-artificial-intelligence/1063402/meta-ai-alexandr-wang-recording) —— 录音曝光类新闻，信息量在“大厂 AI 负责人真实想法”，但偏八卦。
  _Richard Lawler_
- [Nvidia 资助的 neocloud 们可能在 2027 年失去支撑](https://www.theverge.com/ai-artificial-intelligence/1063028/nvidia-neocloud-coreweave-financing) —— CoreWeave 类公司的融资结构分析，与 Nvidia 转型模型公司互为镜像。
  _Elizabeth Lopatto_
- [2027 年 AI 会更便宜用、更贵建](https://techcrunch.com/2026/12/29/ai-will-get-cheaper-to-use-and-pricier-to-build-in-2027/) —— 投资人与创始人对 2027 的预测合集，观点密度一般，但方向值得参考。
  _Rebecca Bellan_

### 股票

- [Net Interest：Nvidia 的 unwind——当 AI 融资开始反向](https://www.netinterest.co/p/nvidias-unwind) —— Marc Rubinstein 对 AI 融资循环的拆解，长文深度，适合周末读。
  _Marc Rubinstein_
- [美国零售投资者 AI 股票敞口超过三分之一](https://www.ft.com/content/c089cba1-d02f-4198-b13a-80534995808b) —— FT 数据：散户对 AI 的集中度创新高，是泡沫讨论的硬指标。
  _thm_

### 金融

- [Claude 上线个人理财功能](https://claude.com/resources/articles/introducing-personal-finance-in-claude) —— Anthropic 把 Agent 能力伸向个人金融，是模型公司做垂直场景的信号。
  _alwillis_
- [美国参议员警告 Meta、Google、OpenAI、SpaceX 不得报复举报人](https://www.reuters.com/business/finance/us-senator-warns-meta-google-openai-spacex-against-whistleblower-retaliation-2026-12-23/) —— AI 公司的内部治理开始进入国会视野，监管信号。
  _xqcgrek2_
- [Sam Altman 呼吁设立联邦 AI 机构，称模型已超越人类智能](https://twitter.com/sama/status/2135841878721589325) —— Altman 的监管表态，与 Nvidia 转型、Gemini 代码被窃同属一个监管收紧周期。
  _10xDev_

---

## 💬 反馈

觉得选稿好/不好？想多看/少看哪类？[提一条 GitHub Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
