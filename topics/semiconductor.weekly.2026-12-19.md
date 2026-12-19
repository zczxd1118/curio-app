# Curio · AI 算力 / 半导体 · 2026-12-19

> 今日 2 条头条 + 4 条备选

_今天最重要的信号是 AI 基础设施的商业模式正在变形：Nvidia 从卖卡转向按 GPU 小时出租，Micron 内存毛利率冲到 86.7% 且 2027 产能售罄，说明算力与内存的定价权仍在上游。与此同时，Anthropic 公开主张放慢开发节奏，而华尔街押注加速，安全与商业的张力会成为未来半年的主线。_

---

## 🌟 今日精选

### 1. Nvidia 改卖为租：$5/GPU 小时出租 AI 服务器，保留硬件所有权以堵走私

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Anton Shilov_

Nvidia 计划不再直接出售 AI 服务器，而是以每 GPU 小时 5 美元的价格出租给数据中心客户，云厂商分得 3 美元/小时，超过 8 美元的部分再分成。Nvidia 保留硬件所有权，核心动机是降低芯片经第三方流入中国的风险。这标志着 GPU 从一次性资本支出变成持续运营收入，对云厂商的现金流模型和 Nvidia 的资产负债表都是结构性改变。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 将按 $5/GPU 小时向客户出租 AI 服务器，而非直接出售 | 出租模式能否被超大规模云厂商接受，还是会被视为变相锁定 |
| 云服务提供商获得 $3/小时分成，超过 $8/小时的部分参与利润分成 | 保留所有权后，Nvidia 的折旧与残值风险如何计入财报 |
| Nvidia 保留硬件所有权，目的是遏制芯片走私至中国 | 该模式是否真能堵住走私，还是只是把风险从销售端转移到租赁端 |
| 该模式已在部分数据中心客户中推进，具体合同条款未公开 | 对 GPU 二级市场和租赁价格的影响尚不明朗 |

**📖 主编点评**

如果你在评估 AI 基础设施成本，别再只按买卡算 TCO——租赁模式会让 GPU 小时价格成为新的基准单位。做 Agent 或推理服务时，把单位 token 成本与 GPU 小时价格挂钩，会比看整机报价更接近真实。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-will-charge-usd5-per-gpu-hour-to-rent-ai-servers-to-its-customers-instead-of-selling-them-to-curb-smuggling-to-china-cloud-providers-will-get-a-cut-of-usd3-per-hour-and-profit-sharing-above-usd8-but-nvidia-reportedly-retains-hardware-ownership)

---

### 3. Micron 毛利率冲到 86.7%，营收涨 366%，2027 年产能已售罄

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Joel Loynds_

Micron 最新财报显示毛利率达到 86.7%，营收同比增长 366%，主要受内存定价上涨驱动。公司表示 2027 年产能已全部售罄，2028 年也卖出了一半。这对 AI 买家不是好消息：HBM 和 DRAM 的供应紧张会持续推高推理与训练成本，而且短期内看不到缓解。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Micron 毛利率达到 86.7%，营收同比增长 366% | 如此高的毛利率是否可持续，还是周期顶部的信号 |
| 增长主要由内存定价上涨驱动，而非出货量 | AI 买家是否会因此加速转向替代方案或减少内存配置 |
| 2027 年产能已全部售罄，2028 年已售出一半 | 中国 CXMT 与 YMTC 的扩产能否在 2027 年前缓解紧张 |
| HBM 与 DRAM 供应紧张预计持续到 2028 年 | 内存涨价对消费级 SSD 和 PC 的传导幅度尚不明确 |

**📖 主编点评**

如果你在规划任何需要 GPU 或大内存的 side project，现在就把内存成本按 2027 年价格做预算，别按今天的报价。本地跑大模型的话，HBM 紧张意味着二手卡和消费级 GPU 的性价比会进一步分化。

📺 [打开原文](https://www.tomshardware.com/pc-components/dram/micron-hits-an-eye-watering-86-7-percent-gross-margin-after-a-621-percent-jump-driven-by-increased-memory-pricing-company-is-already-sold-out-for-2027-and-half-of-2028)

---

## 📋 备选阅读

- [TSMC 确认在德州新建 $226 亿 2nm 晶圆厂](https://www.reuters.com/world/asia-pacific/tsmc-confirms-new-226-billion-factory-texas-2026-12-16/) —— 重要产能新闻，但 HN 讨论仅 21 分，细节有限，放备选。
  _alephnerd_
- [Huawei 要求客户自带 HBM 内存，Nvidia 暂停出货](https://www.tomshardware.com/tech-industry/semiconductors/chinas-huawei-asks-customers-to-bring-their-own-hbm-memory-as-nvidia-pauses-shipments-targets-2-million-ai-chip-deliveries-but-chinas-homegrown-hbm3e-production-only-enough-for-800-000) —— 中国 HBM 自给率不足的硬数据，值得关注但非今日头条。
  _Jowi Morales_
- [Voyage AI 开源日志压缩器：1GB Agent 日志压到 69MB，比 gzip 紧 1.4 倍](https://www.tomshardware.com/tech-industry/artificial-intelligence/voyage-ais-open-source-compressor-uses-a-small-llm-to-shrink-1gb-of-ai-agent-logs-to-about-69mb-in-minutes-on-one-nvidia-h100-gzip-leaves-about-233mb-but-finishes-in-seconds) —— 对 Agent 开发者有直接工程价值，但场景较窄，放备选。
  _Shane Downing_
- [Mistral 5 Flash 与 Nano 发布：Nano 95B 单卡 H100 可跑](https://www.tomshardware.com/tech-industry/artificial-intelligence/mistral-5-flash-vies-for-the-crown-as-top-open-ai-model-outside-china-with-nvidias-help-smaller-95b-nano-fits-on-a-single-h100-and-beats-mistrals-own-1t-flagship) —— 开源模型新进展，Nano 单卡可跑有吸引力，但评测数据尚少。
  _Shane Downing_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
