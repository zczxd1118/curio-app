# Curio · AI 算力 / 半导体 · 2027-01-02

> 今日 2 条头条 + 5 条备选

_今天最重要的信号是 AI 算力格局松动：Google TPU 已占 AI 算力 25%+，Nvidia 份额首次明显下滑；同时 Anthropic 隐私风波升级为集体诉讼，本地 AI 与开源权重重新被认真讨论。对你来说，Agent 工具链的工程细节（Claude Code 配置、MCP 实战）仍是最高性价比的阅读方向。_

---

## 🌟 今日精选

### 1. Google TPU 拿下 AI 算力 25%+，Nvidia 份额首次明显下滑

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Jake Roach_

Epoch AI 的估算显示，2026 年中 Google TPU 已占全球 AI 算力超过四分之一，Nvidia 从绝对垄断滑落到 62%。这是第一次有第三方数据把 TPU 列为 Nvidia 的主要竞争对手，而不是“备选方案”。算力供给从单极走向双极，会直接改变模型训练成本和云厂商议价能力。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Epoch AI 估算 2026 年中 Google TPU 占 AI 算力 25% 以上 | TPU 份额是否可持续，取决于 Google 是否向外部客户大规模开放 |
| Nvidia 同期仍提供 62% 以上 AI 算力，但份额较此前下滑 | Nvidia 62% 的份额是否已触底，还是继续被侵蚀 |
| 报告将 TPU 定位为 Nvidia 的主要竞争对手而非补充 | Epoch AI 的估算方法未完全公开，绝对值可能有偏差 |
| 数据覆盖全球 AI 算力容量，非单一客户口径 | AMD MI 系列与自研 ASIC 是否会在 2027 年加入同一量级竞争 |

**📖 主编点评**

你做 Agent 项目时，推理成本会越来越受“用哪家算力”影响。建议关注 Gemini API 与 TPU 的定价联动——如果 TPU 份额继续涨，Google 有空间打价格战，你的 side project 可以优先把 Gemini 作为低成本推理后端。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/googles-tpus-emerge-as-nvidias-chief-rival-in-the-ai-race-with-over-25-percent-of-compute-in-mid-2026-report-claims-the-green-team-slid-slightly-but-still-provided-over-62-percent-of-ai-compute)

---

### 5. Anthropic 隐私风波把“本地跑 AI”推上台面：2027 开源权重 vs 云端模型之战

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Sayem Ahmed_

Anthropic 的隐私争议正在变成一场关于“AI 该跑在哪”的公开辩论。文章把本地 AI 的成本、监管和实际可行性摆在一起，认为 2027 年会是开源权重与云端模型正面竞争的一年。这不是技术路线之争，是信任和合规之争。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Anthropic 隐私风波持续发酵，引发本地 AI 讨论 | 本地模型的性能差距在 2027 年能否缩小到可接受范围 |
| 文章将 2027 年定位为开源权重与云端模型的关键竞争年 | 企业客户的实际迁移意愿尚未有数据支撑 |
| 本地 AI 的可行性受监管和成本双重约束 | 开源权重模型的合规责任归属仍不清晰 |
| 讨论背景是 Claude Desktop 遥测争议 | 硬件成本（消费级 GPU）是否足以支撑本地推理 |

**📖 主编点评**

你手上有电子信息工程的硬件背景，本地推理对你不是黑盒。建议花一个周末实测一个 4B-8B 开源模型在你机器上的推理速度和效果，作为 content-curator 的备用后端——既练手，也是简历上“端侧 AI”的实锤。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ongoing-privacy-firestorm-tests-the-case-for-locally-run-ai-2027-sets-the-stage-for-a-fierce-battle-between-open-weights-and-cloud-models)

---

## 📋 备选阅读

- [Nvidia 的 AI 芯片用了全球 6-9% 的 EUV 产能，2023 年才 1%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) —— Epoch AI 的数据洞察，量化了 Nvidia 对 EUV 产能的占用，是理解算力瓶颈的好素材。
  _acossta_
- [TSMC 计划明年涨价 5%-10%](https://www.neowin.net/news/tsmcs-reported-2027-price-hike-could-make-your-next-pc-or-phone-cost-more/) —— 代工涨价会传导到消费电子和 AI 芯片成本，影响面广但属预期内消息。
  _giuliomagnifico_
- [中国发布完整 AI 法草案：81 条，含对外国限制的反制条款](https://www.tomshardware.com/tech-industry/policy/china-releases-full-ai-law-draft-enables-retaliation-against-foreign-restrictions-proposed-rules-allow-beijing-and-state-departments-to-tighten-llm-guardrails-regulate-offshore-providers) —— 81 条草案覆盖 LLM 护栏和境外服务商监管，对国内 AI 产品合规有长期影响，但尚属草案阶段。
  _Jowi Morales_
- [NSA、CISA、NIST 确认 AI 发现了公钥密码学弱点](https://www.tomshardware.com/tech-industry/cyber-security/nsa-cisa-and-nist-confirm-ai-discovered-weaknesses-in-public-key-cryptography-us-government-urges-immediate-mitigation-as-chrome-and-firefox-prepare-to-drop-p-256-certificates-by-march-2027) —— Chrome 和 Firefox 计划 2027 年 3 月前弃用 P-256 证书，安全领域的大事，但离你的日常项目较远。
  _Andrew Heinzman_
- [Oracle 430 亿美元密歇根数据中心 12 年免税被法院叫停](https://www.tomshardware.com/tech-industry/data-centers/oracles-usd43-billion-michigan-data-center-has-12-year-tax-break-halted-judge-orders-freeze-just-two-days-before-it-would-have-taken-effect) —— AI 数据中心的地方补贴开始遭遇司法阻力，是“数据中心 backlash”的延续。
  _Oliver Haslam_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
