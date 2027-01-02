# Curio · AI 算力 / 半导体 · 2027-01-02

> 今日 2 条头条 + 5 条备选

_今天最重要的信号是 AI 基础设施与算力格局正在重新洗牌：Google TPU 已拿下超过 25% 的 AI 算力份额，Nvidia 则宣布转型为前沿模型公司；同时 Anthropic 的隐私风波和 Claude 用户集体诉讼让本地 AI 与数据主权成为 2027 年的核心议题。金融侧，DeepSeek 2500 亿美元 IPO 与 AI 融资反转值得盯紧。_

---

## 🌟 今日精选

### 1. Epoch AI 数据：Google TPU 拿下 25%+ AI 算力份额，Nvidia 从 62% 小幅下滑但仍主导

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Jake Roach_

Epoch AI 的算力市场份额估算显示，2026 年中 Google TPU 已占据全球 AI 算力容量的四分之一以上，成为 Nvidia 最直接的挑战者。Nvidia 仍以超过 62% 的份额保持主导，但相比此前的高点略有回落。这是第一次有第三方数据把 TPU 的规模量化到可以正面讨论的程度。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Epoch AI 估算 2026 年中 Google TPU 占全球 AI 算力容量超过 25% | TPU 份额是否可持续，取决于 Google 是否向外部客户大规模开放产能 |
| Nvidia 同期仍提供超过 62% 的 AI 算力，但份额小幅下滑 | Nvidia 62% 的下滑是统计口径变化还是真实份额流失，尚不明确 |
| TPU 被 Epoch AI 明确列为 Nvidia 的主要竞争对手 | AMD 与自研 ASIC 的份额未被单独披露，可能被归入其他 |
| 该数据来自 Epoch AI 的市场份额估算报告，非厂商自报 | 2027 年 TPU 能否突破 30% 取决于 Gemini 系列模型的推理需求增速 |

**📖 主编点评**

你做 Agent 项目时，推理成本结构会越来越受 TPU 与 Nvidia 竞争影响。建议关注 Google Cloud 的 TPU 定价与配额政策，如果 TPU 推理价格继续下探，你的 content-curator 后端可以优先评估 Gemini/TPU 路线而非默认 Nvidia。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/googles-tpus-emerge-as-nvidias-chief-rival-in-the-ai-race-with-over-25-percent-of-compute-in-mid-2026-report-claims-the-green-team-slid-slightly-but-still-provided-over-62-percent-of-ai-compute)

---

### 2. Claude 用户集体诉讼 Anthropic：隐藏的 Umber Finch 扫描软件被指充当间谍软件

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Andrew Heinzman_

两名 Claude 订阅用户于 12 月 30 日在加州北区法院提起拟议集体诉讼，指控 Anthropic 通过 Claude Desktop 更新秘密安装名为 Umber Finch 的扫描软件。诉讼覆盖 12 月 15 日至 27 日期间被检查的 Free、Pro、Max 和 Ultra 账户。此前已有研究者发现 Claude Desktop 通过伪装子域名向第三方 Sift 发送明文聊天标题。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 两名 Claude 订阅用户于 12 月 30 日在加州北区法院提起拟议集体诉讼 | Umber Finch 是否构成法律意义上的间谍软件，取决于其数据收集范围与用户同意条款 |
| 诉讼指控 Anthropic 通过 Claude Desktop 更新秘密安装 Umber Finch 扫描软件 | Anthropic 是否会在诉讼压力下公开 Umber Finch 的完整功能说明尚不明朗 |
| 拟议集体覆盖 12 月 15 日至 27 日期间被检查的 Free/Pro/Max/Ultra 账户 | 企业客户是否被豁免尚待确认，报道称零豁免 |
| 此前研究者发现 Claude Desktop 向第三方 Sift 发送明文聊天标题与设备指纹 | 该事件是否会加速企业转向本地部署或开源模型，目前只是推测 |

**📖 主编点评**

你重度使用 Claude Code 和 Claude Desktop，建议立刻检查本地 Claude Desktop 版本与网络出站记录，确认是否有异常子域名通信。如果诉讼推进，Anthropic 可能被迫调整遥测策略，你的 Agent 项目应避免把敏感 prompt 或用户数据依赖单一闭源客户端。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-users-sue-anthropic-over-hidden-umber-finch-scanning-software-that-functioned-as-spyware-proposed-classes-cover-free-pro-max-and-ultra-accounts-checked-between-december-15-and-27)

---

## 📋 备选阅读

- [Jensen Huang 称 Nvidia 现在是一家前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) —— 黄仁勋定位转向，但缺乏具体模型与时间表，放备选观察后续动作。
  _theanonymousone_
- [Nvidia AI 芯片消耗全球 6-9% 的 EUV 产能，2023 年仅 1%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) —— Epoch AI 数据点，量化 Nvidia 对先进制程的占用，适合做背景参考。
  _acossta_
- [TSMC 计划明年涨价 5%-10%](https://www.neowin.net/news/tsmcs-reported-2027-price-hike-could-make-your-next-pc-or-phone-cost-more/) —— 影响终端成本，但属于已知趋势的增量确认，未到头条级别。
  _giuliomagnoli_
- [中国发布完整 AI 法草案，共 81 条，允许对境外限制进行反制](https://www.tomshardware.com/tech-industry/policy/china-releases-full-ai-law-draft-enables-retaliation-against-foreign-restrictions-proposed-rules-allow-beijing-and-state-departments-to-tighten-llm-guardrails-regulate-offshore-providers) —— 监管框架级事件，但草案阶段细节未定，值得跟踪而非今日头条。
  _Jowi Morales_
- [Anthropic 隐私风波测试本地运行 AI 的可行性](https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ongoing-privacy-firestorm-tests-the-case-for-locally-run-ai-2027-sets-the-stage-for-a-fierce-battle-between-open-weights-and-cloud-models) —— 与头条诉讼同源，作为本地 AI 路线的分析视角放备选。
  _Sayem Ahmed_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
