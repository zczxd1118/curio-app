# Curio · AI 算力 / 半导体 · 2026-12-19

> 今日 2 条头条 + 4 条备选

_今天最重要的信号是 Nvidia 从卖卡转向租算力（$5/GPU-hour），同时 TSMC 确认 226 亿美元德州 2nm 厂——算力供给的商业模式和地理布局都在重排。另一条线是 Google 一周内连发 Gemini Helium/Agent 等模型，大厂模型迭代节奏明显加快。_

---

## 🌟 今日精选

### 1. Nvidia 改卖为租：$5/GPU-hour 出租 AI 服务器，保留硬件所有权以堵走私

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Anton Shilov_

Nvidia 计划不再直接出售 AI 服务器，改为按 $5/GPU-hour 出租，云厂商分 $3/小时，超过 $8 的部分利润分成。硬件所有权仍归 Nvidia，目的是降低芯片经第三方流入中国的风险。这是算力商业模式的一次结构性转向。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 将按 $5/GPU-hour 向客户出租 AI 服务器，而非直接出售 | 该租赁模式是否会被云厂商接受，还是变相推高算力成本 |
| 云服务商可获得 $3/小时分成，超过 $8/小时的部分参与利润分享 | 保留所有权能否真正阻止芯片经第三方转手 |
| Nvidia 保留硬件所有权，旨在遏制芯片走私至中国 | 利润分成机制的具体执行细节尚未公开 |
| 该模式与近期参议院对 Nvidia 芯片走私的调查同步推进 | 对 Nvidia 毛利率和现金流的影响尚待财报验证 |

**📖 主编点评**

你如果做 Agent 项目需要自建推理，算力成本结构可能从“买卡”转向“租小时”，预算模型要重算。关注后续云厂商的转售定价，这直接决定你的 side project 能不能长期跑下去。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-will-charge-usd5-per-gpu-hour-to-rent-ai-servers-to-its-customers-instead-of-selling-them-to-curb-smuggling-to-china-cloud-providers-will-get-a-cut-of-usd3-per-hour-and-profit-sharing-above-usd8-but-nvidia-reportedly-retains-hardware-ownership)

---

### 2. TSMC 确认 226 亿美元德州 2nm 新厂，先进制程产能向美国本土迁移

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _alephnerd_

TSMC 确认在德州新建 226 亿美元的 2nm 晶圆厂。这是其美国扩产计划中制程最先进的一笔，意味着 2nm 产能将首次在美国本土落地。对 AI 芯片供应链的地缘布局是实质性变化。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| TSMC 确认在德州投资 226 亿美元建设 2nm 晶圆厂 | 量产时间表和良率尚未公布 |
| 这是 TSMC 美国扩产计划中制程最先进的工厂 | 美国本土 2nm 成本是否显著高于台湾，影响最终芯片定价 |
| 2nm 产能将首次在美国本土生产 | 是否足以缓解 AI 芯片的产能瓶颈仍不确定 |
| 消息由 Reuters 于 12 月 16 日报道 | 对台海地缘风险的分散效果有待观察 |

**📖 主编点评**

你关注 AI 芯片供给时，2nm 美国本土化是未来 2-3 年算力成本的关键变量。短期不影响你的项目，但值得记一笔：先进制程的地理分布正在从单点变成多点。

📺 [打开原文](https://www.reuters.com/world/asia-pacific/tsmc-confirms-new-226-billion-factory-texas-2026-12-16/)

---

## 📋 备选阅读

- [Micron 毛利率 86.7%，营收暴涨 366%，2027 年产能已售罄](https://www.tomshardware.com/pc-components/dram/micron-hits-an-eye-watering-86-7-percent-gross-margin-after-a-621-percent-jump-driven-by-increased-memory-pricing-company-is-already-sold-out-for-2027-and-half-of-2028) —— 内存涨价到 86.7% 毛利率，2027 年产能售罄——AI 买家的成本压力还在后面。
  _Joel Loynds_
- [Huawei 要求客户自带 HBM 内存，Nvidia 暂停出货](https://www.tomshardware.com/tech-industry/semiconductors/chinas-huawei-asks-customers-to-bring-their-own-hbm-memory-as-nvidia-pauses-shipments-targets-2-million-ai-chip-deliveries-but-chinas-homegrown-hbm3e-production-only-enough-for-800-000) —— 国产 HBM3e 产能只够 80 万颗，华为目标 200 万——中国 AI 芯片的瓶颈在内存不在算力。
  _Jowi Morales_
- [Voyage AI 开源 ilogs：用小 LLM 把 1GB Agent 日志压到 69MB](https://www.tomshardware.com/tech-industry/artificial-intelligence/voyage-ais-open-source-compressor-uses-a-small-llm-to-shrink-1gb-of-ai-agent-logs-to-about-69mb-in-minutes-on-one-nvidia-h100-gzip-leaves-about-233mb-but-finishes-in-seconds) —— 用 Qwen3 小模型压缩 Agent 日志，1GB→69MB，比 gzip 紧 1.4 倍——你做 Agent 项目可能用得上。
  _Shane Downing_
- [Mistral 5 Flash/Nano 发布：95B Nano 单张 H100 可跑，击败自家 1T 旗舰](https://www.tomshardware.com/tech-industry/artificial-intelligence/mistral-5-flash-vies-for-the-crown-as-top-open-ai-model-outside-china-with-nvidias-help-smaller-95b-nano-fits-on-a-single-h100-and-beats-mistrals-own-1t-flagship) —— 95B 模型单卡 H100 可跑且超过 1T 旗舰，开源模型效率路线的新证据。
  _Shane Downing_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
