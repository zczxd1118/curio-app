# Curio · AI 算力 / 半导体 · 2026-12-31

> 今日 1 条头条 + 5 条备选

_今天最值得盯的是两件事：Nvidia 从卖铲子转向亲自做前沿模型，以及 Gemini 4 代码被窃后 FBI 介入——AI 竞争正从算力与模型层蔓延到安全与法律层。同时，AI 对就业的冲击开始有硬数据（英国毕业生岗位近 80% 下滑），这不是远虑。_

---

## 🌟 今日精选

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

## 📋 备选阅读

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

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
