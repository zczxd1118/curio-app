# Curio · AI 算力 / 半导体 · 2026-12-20

> 今日 2 条头条 + 5 条备选

_今天最重要的信号有两个：Nvidia 从卖卡转向按 GPU-小时出租服务器（$5/小时），同时内存价格推高 Micron 毛利率到 86.7%、2027 年产能已售罄——算力与内存的定价权正在重排。另一条是 Google 一周内连发 Gemini Helium/Titanium/Agent，大厂模型迭代进入周更节奏，你的 Agent 项目选型需要重新评估。_

---

## 🌟 今日精选

### 1. Nvidia 改卖为租：$5/GPU-小时出租 AI 服务器，保留硬件所有权以堵走私

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Anton Shilov_

Nvidia 正在把 AI 服务器的商业模式从一次性销售改为按小时出租：向客户收 $5/GPU-小时，云厂商分 $3/小时，超过 $8 的部分利润分成，硬件所有权仍归 Nvidia。配套动作是要求 AI 云追踪实际租户身份，目标直指中国远程访问风险。这不是定价调整，是 Nvidia 在监管压力下把渠道控制权收回自己手里。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 向客户收取 $5/GPU-小时出租 AI 服务器，而非直接出售硬件 | 该模式是否会被其他 GPU 厂商（AMD、华为）跟进，尚不明朗 |
| 云服务提供商分得 $3/小时，超过 $8/小时的部分与 Nvidia 利润分成 | 利润分成条款的实际执行力度与审计机制未公开 |
| Nvidia  reportedly 保留硬件所有权，客户只获得使用权 | 对中小 AI 创业公司的算力成本影响是升是降，取决于租期与折扣结构 |
| 新规要求 AI 云追踪实际租用 GPU 的终端用户身份 | 监管是否认可“保留所有权”足以规避出口管制，仍待观察 |
| 该模式明确针对中国远程访问与硬件走私风险 |  |

**📖 主编点评**

如果你在 content-curator 里跑推理或做 Agent 评测，算力成本模型要按“租用小时数”重算，而不是按买卡折旧。更值得关注的是租户追踪条款——它意味着未来调用云端 GPU 可能需要实名，你的个人项目如果依赖第三方算力，要提前想好合规路径。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-will-charge-usd5-per-gpu-hour-to-rent-ai-servers-to-its-customers-instead-of-selling-them-to-curb-smuggling-to-china-cloud-providers-will-get-a-cut-of-usd3-per-hour-and-profit-sharing-above-usd8-but-nvidia-reportedly-retains-hardware-ownership)

---

### 3. Micron 毛利率飙到 86.7%、营收涨 366%，2027 年产能已售罄至 2028 年中

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Joel Loynds_

Micron 财报显示毛利率 86.7%、营收同比涨 366%，驱动因素是内存定价上涨 621%。公司称 2027 年产能已全部售出，2028 年上半年也已锁定。内存短缺已经传导到消费端——有厂商开始用翻新 DDR4 组装新游戏 PC。这是 AI 算力扩张对上游供应链的挤压，不是短期波动。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Micron 毛利率达 86.7%，营收同比涨 366% | 内存价格何时见顶，取决于 AI 数据中心建设节奏，目前无明确信号 |
| 内存定价上涨 621% 是主要驱动因素 | 消费级 PC 与服务器内存的产能分配是否会进一步倾斜，尚不明朗 |
| Micron 2027 年产能已全部售罄，2028 年上半年也已锁定 | 翻新内存进入新机是否成为行业惯例，还是个别厂商的权宜之计 |
| Unitcom 开始用翻新 16GB DDR4 组装新游戏 PC，起价 $1,112 | HBM 与 DDR5 的价差扩大是否会改变 AI 芯片的 BOM 结构 |
| Tom's Hardware 报道称这对 AI 买家不是好消息 |  |

**📖 主编点评**

如果你近期要升级本地开发机或买 GPU 跑本地模型，内存价格只会更贵——现在下单比等 2027 年更理性。更长期的判断是：内存成为 AI 算力的新瓶颈，任何“本地跑大模型”的方案都要把内存容量和带宽放在显存之前考虑。

📺 [打开原文](https://www.tomshardware.com/pc-components/dram/micron-hits-an-eye-watering-86-7-percent-gross-margin-after-a-621-percent-jump-driven-by-increased-memory-pricing-company-is-already-sold-out-for-2027-and-half-of-2028)

---

## 📋 备选阅读

- [TSMC 确认在德州建 $22.6B 的 2nm 晶圆厂](https://www.reuters.com/world/asia-pacific/tsmc-confirms-new-226-billion-factory-texas-2026-12-16/) —— 2nm 先进制程落地美国，$22.6B 投资额是产业级信号，但 HN 仅 21 分，讨论度低。
  _alephnerd_
- [Tesla R&D Terafab 芯片厂成本 8 个月内涨 167% 至 $80 亿](https://www.tomshardware.com/tech-industry/semiconductors/teslas-r-and-d-terafab-chip-fab-cost-jumps-167-percent-to-usd8-billion-in-under-eight-months-massive-2-million-square-foot-fab-is-larger-than-americas-largest-chip-research-complex) —— 200 万平方英尺、比 Albany NanoTech 还大，但成本失控 167% 说明自建晶圆厂的门槛。
  _Anton Shilov_
- [华为要求客户自带 HBM 内存，Nvidia 暂停出货](https://www.tomshardware.com/tech-industry/semiconductors/chinas-huawei-asks-customers-to-bring-their-own-hbm-memory-as-nvidia-pauses-shipments-targets-2-million-ai-chip-deliveries-but-chinas-homegrown-hbm3e-production-only-enough-for-800-000) —— 国产 HBM3e 产能只够 80 万颗，目标 200 万——内存短缺在中国同样致命。
  _Jowi Morales_
- [Nvidia 新规要求 AI 云追踪实际 GPU 租户身份](https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidias-new-rules-force-ai-clouds-to-track-who-really-rents-their-ai-gpus-move-targets-chinese-remote-access-risks-shipment-delays) —— 与头条同源但侧重合规执行面，适合关注云算力租用合规的读者。
  _Anton Shilov_
- [后量子时代提前到来：你的硅片准备好了吗](https://www.eetimes.com/the-post-quantum-era-arrived-early-is-your-silicon-ready/) —— EE Times 深度：AI 驱动的密码学警告让 PQC 硬件变得紧迫，需审计信任根与安全启动。
  _Moshe Zalcberg_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
