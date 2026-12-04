# Curio · 大厂 AI 动态 · 2026-12-04

> 今日 2 条头条 + 4 条备选

_今天最重的信号只有一个：Jensen Huang 在参议院银行委员会被两党轮番质询，Warren 直接说他在国会作伪证、应被移交司法部，Trump 却公开支持国会调查——Nvidia 的政治护城河第一次出现裂缝。第二个信号是资本端仍在加速：Baseten 半年内估值翻倍到 300 亿美元，Cognition 三个月从 480 亿冲到 780 亿，Anthropic IPO 已跌破 83 美元发行价。产业基本面和政治风险正在分叉。_

---

## 🌟 今日精选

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

## 📋 备选阅读

- [CellGemma：DeepMind 发布预测细胞反应、加速癌症疗法的模型](https://deepmind.google/models/gemma/cellgemma/) —— 本周少见的"AI 用于真科学"的发布，576 分，但离你的工程实践较远，备选。
  _Google DeepMind_
- [Gemini 4 Live 与 Live Translate 上线](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) —— 实时语音+翻译是 Agent 语音入口的关键拼图，但官方博客信息密度低，等实测再说。
  _Google_
- [vibe-coding 创业公司转向广告增长，垃圾信息风险浮现](https://techcrunch.com/2026/12/03/vibe-coding-startups-look-to-advertising-for-growth-but-spam-risks-loom/) —— Replit、Emergent 开始接 Google Ads，说明 vibe coding 赛道已进入获客战，对判断工具选型有参考。
  _TechCrunch_
- [OpenAI 因气候污染被提交联合国人权理事会投诉](https://www.theverge.com/ai-artificial-intelligence/1049817/openai-chatgpt-human-rights-complaint-climate) —— 数据中心能耗第一次被抬到人权框架下，是长期监管信号，短期无实质动作。
  _The Verge_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
