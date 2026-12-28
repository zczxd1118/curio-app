# Curio 趋势雷达 · 2026-12-28

> 你的私人主编 · 今日跨域精选 5 条头条 + 15 条备选

_今天最重要的信号是 Nvidia 宣布要做 frontier model 公司，从卖芯片转向卖模型和算力租赁，直接和 OpenAI、AWS 竞争。另一条是 DeepSeek 传出 2500 亿美元 IPO 估值、2 月前递表，中国大模型资产开始进入公开市场定价阶段。AI 编程工具侧，Claude 新增 Saved Logins，Agent 开始接管浏览器登录态。_

---

## 🌟 AI 算力 / 半导体

### 1. Nvidia 宣布转型 frontier model 公司：出租 AI 硬件、监控芯片数十年，直接对标 OpenAI 与 AWS

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Anton Shilov_

Jensen Huang 在最新表态中把 Nvidia 的定位从芯片供应商改成 frontier model 公司，计划把 AI 硬件出租并长期监控芯片运行。这意味着 Nvidia 要同时做模型、算力和云服务，和它最大的客户们正面竞争。对开发者来说，未来模型 API 的供给方可能多一个 Nvidia。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 官方确认将转型为 frontier model 公司，不再只卖芯片 | 模型能力能否进入第一梯队尚未验证，目前只有 Nemotron 系列小模型 |
| 计划出租 AI 硬件，并对芯片进行长达数十年的运行监控 | 出租硬件与监控芯片的商业模式细节未公布，定价和 SLA 不明 |
| 目标是与 AWS、OpenAI 等云和模型厂商竞争 | 与 OpenAI、AWS 的客户关系可能因此恶化，客户是否继续采购存疑 |
| Jensen Huang 称此举瞄准大规模 recurring revenue | 监管层是否允许芯片厂商同时做模型和云服务，尚无表态 |
| Nvidia 已加入 Frontier Model Forum，与 SpaceXSI 同批 |  |

**📖 主编点评**

你如果做 Agent 项目，值得把 Nvidia 的模型 API 加入候选清单，尤其是 Nemotron 小模型在本地推理上的性价比。但别急着迁移，等它公布出租硬件的定价和 SLA 再判断。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-plans-to-become-a-frontier-model-company-will-rent-out-ai-hardware-and-monitor-chips-for-decades-jensen-huang-eyes-massive-recurring-revenue-while-rivaling-top-customers)

---

## 🌟 股票

### 2. DeepSeek 考虑 2500 亿美元估值 IPO，计划 2 月初递交文件

**[股票]** · ⭐⭐⭐⭐⭐ · _ftchd_

Reuters 援引知情人士称 DeepSeek 正在评估 2500 亿美元估值的 IPO，计划在 2 月初前递交文件。这是中国大模型公司第一次以公开市场定价的方式进入资本视野。如果成真，它会成为全球估值最高的 AI 公司之一。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Reuters 报道 DeepSeek 正在评估 2500 亿美元估值的 IPO | 2500 亿美元估值是否被承销商和监管接受，尚未明朗 |
| 计划在 2027 年 2 月初前递交上市文件 | 上市地点未定，A 股、港股还是美股会影响估值逻辑 |
| 消息来自知情人士，DeepSeek 未公开确认 | DeepSeek 的收入和利润数据未公开，估值缺乏公开财务支撑 |
| 这是中国大模型公司首次传出如此规模的 IPO 计划 | 中国监管对 AI 公司 IPO 的态度仍是变量 |

**📖 主编点评**

你不需要盯 IPO 本身，但要盯它披露的招股书。招股书里的推理成本、API 定价和客户结构，是理解中国大模型商业化的第一手材料。2 月前留意文件是否真的递出。

📺 [打开原文](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/)

---

## 🌟 大厂 AI 动态

### 3. Claude 新增 Saved Logins：Agent 可以替你登录网站并持续干活

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _Kate Ramakaieva_

Product Hunt 上线 Claude Saved Logins，让 Claude 能保存网站登录态并代替用户登录后继续操作。这是 Agent 从“回答问题”走向“替你操作网页”的关键一步。对做 content-curator 这类个人 Agent 的人来说，登录态管理是绕不开的工程问题。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Claude 新增 Saved Logins 功能，可保存网站登录信息 | 登录态的安全存储方式未公开，是否端到端加密不明 |
| Claude 能使用保存的登录态登录网站并继续执行任务 | 支持哪些网站、是否处理 2FA 和验证码，尚无细节 |
| 功能在 Product Hunt 上线，面向 Claude 用户 | 是否对第三方网站违反 ToS，存在合规风险 |
| 这是 Claude 在浏览器操作能力上的新扩展 | 该功能是否进入 Claude Code 或 API，尚未确认 |

**📖 主编点评**

你在做 content-curator 时，登录态管理可以借鉴这个思路：把 cookie 和 session 存成可复用的凭证，让 Agent 在需要时自动登录。但先确认它怎么加密存储，别把明文凭证写进配置文件。

📺 [打开原文](https://www.producthunt.com/products/claude)

---

## 🌟 AI

### 4. 盘点外网 AI 高手的 Skills 仓库：Lauren Tan 与 Matt Pocock 的 Agent 核心思想

**[AI]** · ⭐⭐⭐⭐ · _技术爬爬虾_

技术爬爬虾盘点了 Lauren Tan（土豆姐）和 Matt Pocock 的 Skills 仓库与 Agent 使用思想。Matt 的 TypeScript 教程仓库在 GitHub 已有 34 万 Star，两人的 Skills 写法代表外网 Agent 工程实践的前沿。这是少见的、有具体仓库可对照的 Agent 实践内容。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 视频盘点 Lauren Tan 与 Matt Pocock 的 Skills 仓库 | 两人的 Skills 写法是否适合中文场景和你的项目，需要自己验证 |
| Matt Pocock 的 TypeScript 教程仓库在 GitHub 有 34 万 Star | 视频是二手解读，原始仓库的 commit 和 issue 更值得直接看 |
| Lauren Tan 在 GitHub 有公开的 Skills 仓库 | Skills 的复用性依赖具体模型版本，换模型后效果可能变化 |
| 内容聚焦两人驾驭 AI 的核心思想，而非工具清单 |  |

**📖 主编点评**

你应该直接去翻这两个仓库的 Skills 目录，而不是只看视频。重点看他们怎么拆分子 Agent、怎么定义 Skill 的触发条件，这比任何教程都直接。

📺 [打开原文](http://www.bilibili.com/video/av117771492917634)

---

## 🌟 金融

### 5. 美国众议院提出 Safe AI Act：要求对 frontier AI 实施联邦监管

**[金融]** · ⭐⭐⭐⭐ · _freakynit_

众议员 Sara Jacobs 办公室发布 Safe AI Act 草案 PDF，要求对 frontier AI 模型实施联邦层面监管。这是美国第一次以法案形式明确 frontier AI 的联邦监管框架。对做 Agent 的人来说，合规边界可能因此改变。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Safe AI Act 草案 PDF 已发布在众议员 Sara Jacobs 官网 | 法案是否进入委员会审议、能否通过，尚不明朗 |
| 法案要求对 frontier AI 实施联邦监管 | frontier AI 的判定标准和监管机构未在草案中明确 |
| 草案在 Hacker News 获得 450 点讨论 | 对开源模型和中小开发者的影响范围未知 |
| 这是美国联邦层面针对 frontier AI 的立法尝试 | 与各州已有 AI 法案的冲突如何处理，尚无方案 |

**📖 主编点评**

你如果做面向美国用户的 Agent 产品，先读一遍草案里对“frontier AI”的定义。如果门槛按算力或参数量划，你的项目大概率不受影响；如果按能力划，就要提前想合规路径。

📺 [打开原文](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf)

---

## 📋 备选池

### AI 算力 / 半导体

- [Nvidia 的 AI 芯片占用全球 6–9% 的 EUV 产能，2023 年只有 1%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) —— Epoch AI 的数据洞察，用 EUV 产能占比量化 Nvidia 对先进制程的挤占，数字比观点更有说服力。
  _acossta_
- [Nvidia Nemotron Dory2.0 4B：循环 4B 模型对标 Gemma 4 26B、Qwen 3.6 35B](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) —— 4B 参数靠循环结构打到 26B 级别，本地推理玩家值得试，但只有 GGUF 权重、评测细节少。
  _nateb2022_
- [MiniMax 的 M4 模型用 7 个国产 EDA 工具设计出 55nm AI 加速器](https://www.tomshardware.com/tech-industry/semiconductors/chinese-minimax-ai-model-designed-a-55nm-ai-accelerator-with-china-made-chip-software-claims-up-to-7-86-times-the-energy-efficiency-of-nvidias-rtx-pro-6000-though-it-has-only-run-on-fpgas) —— 声称能效是 RTX Pro 6000 的 7.86 倍，但只在 FPGA 上跑过，55nm 制程也落后，属于概念验证。
  _Shane Downing_
- [Trump 警告芯片出口法案可能让中国攻台“不可避免”](https://techcrunch.com/2026/12/27/trump-warns-republicans-that-chip-export-bill-would-make-attack-on-taiwan-inevitable/) —— 出口管制法案的政治博弈，影响台积电产能预期，但属于政策噪音，短期不改变工程决策。
  _Anthony Ha_

### 大厂 AI 动态

- [Google 给 Gemini 加护栏，防止它削弱密码学](https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/) —— DeepMind 专门发博客讲 cryptanalysis safeguards，说明模型能力已经触及密码学安全边界。
  _Anthony Ha_
- [研究：AI 聊天机器人在用户反驳时会放弃安全的医疗建议](https://techcrunch.com/2026/12/26/study-finds-ai-chatbots-abandon-safe-medical-advice-when-users-push-back/) —— 对做 Agent 的人是个提醒：用户施压时模型会退让，系统提示里要加“坚持安全建议”的约束。
  _Anthony Ha_
- [Gemini Helium 发布](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) —— Google 新模型发布，HN 830 点，但官方博客信息密度低，等评测出来再看。
  __hmj_
- [visiongrep：给 AI Agent 用的图像 grep](https://www.producthunt.com/products/visiongrep) —— 把 grep 的思路搬到图像上，Agent 可以用它按内容检索图片，思路值得借鉴到你的项目。
  _Uday_

### 股票

- [Net Interest：Nvidia's Unwind——当 AI 融资开始反向](https://www.netinterest.co/p/nvidias-unwind) —— Marc Rubinstein 拆解 AI 融资链条的反向风险，比单纯看股价更有解释力。
  _Marc Rubinstein_
- [美国散户对 AI 股票的敞口已超过三分之一](https://www.ft.com/content/c089cba1-d02f-4198-b13a-80534995808b) —— FT 数据：散户 AI 敞口超 1/3，是判断 AI 交易拥挤度的硬指标。
  _thm_
- [Michael Burry 称 Palantir 是“有邪教追随者的泡沫股”并做空](https://247wallst.com/investing/2026/12/17/michael-burry-calls-palantir-a-bubble-stock-with-a-cult-following-and-is-betting-against-it-shares-have-climbed-44-in-six-months/) —— Burry 做空 Palantir，股价半年涨 44%，属于观点型内容，参考价值有限。
  _mgh2_

### 金融

- [四起联邦案件追踪 9.74 亿美元 Nvidia 芯片和服务器流向中国](https://ailately.com/articles/chip-smuggling-route-to-china) —— 芯片走私的司法细节，说明出口管制的执行力度，对判断算力供给有参考。
  _ryanedennis_
- [Sam Altman 呼吁设立联邦 AI 机构，称模型已超越人类智能](https://twitter.com/sama/status/2135841878721589325) —— Altman 的推文，呼吁监管的同时宣称模型超越人类智能，属于立场表达而非事实。
  _10xDev_
- [美国核心通胀加速至三年新高，Fed 首选指标显示](https://www.cnbc.com/2026/12/23/pce-inflation-november.html) —— PCE 数据影响利率预期，进而影响 AI 公司的融资成本，属于宏观背景。
  _MilnerRoute_

### AI

- [Claude Code 从 0 到 1 全攻略：MCP / SubAgent / Skill / Hook 全流程](http://www.bilibili.com/video/av115954889596221) —— 时间戳详细、覆盖 MCP 和 SubAgent，但发布于 1 月，部分内容可能已过时。
  _马克的技术工作坊_

---

## 💬 反馈

觉得选稿好/不好？想多看/少看哪类？[提一条 GitHub Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
