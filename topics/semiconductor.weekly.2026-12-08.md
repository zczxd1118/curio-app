# Curio · AI 算力 / 半导体 · 2026-12-08

> 今日 2 条头条 + 5 条备选

_今天最重要的信号是 Nvidia 的治理危机从合规问题升级为财务问题：季度财报因内控重大缺陷延期，同时国会、FBI、投资者诉讼、出口走私四条线同时压过来。另一条是 Anthropic IPO 后跌破发行价、纳指回吐全年涨幅，AI 泡沫叙事第一次有了可量化的价格。工程侧值得看的是 Qwen4 把 20B 参数卸载到 SSD/RAM，本地跑大模型的门槛又被拉低一档。_

---

## 🌟 今日精选

### 1. Nvidia 因内控重大缺陷推迟季报，Huang 危机从合规问题升级为财务可信度问题

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _recsv-heredoc_

WSJ 报道 Nvidia 推迟发布季度财报，理由是内部控制存在 material weaknesses。这是本周最重的一条：此前围绕 Huang 的争议还停留在出口管制和国会听证层面，一旦内控缺陷进入财报口径，性质就变成审计与披露问题。叠加同周国会指其"willful blindness"、投资者起诉董事会、FT 报道法务负责人与 Huang 在 Megaspeed 销售上口径不一，市场对这家 AI 算力唯一锚点公司的信任开始出现裂缝。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 推迟季度财报发布，官方理由为内部控制存在重大缺陷（material weaknesses） | 内控缺陷的具体范围未披露，是否涉及收入确认或关联交易尚不清楚 |
| 同一周 NPR 报道国会议员用"willful blindness"形容 Huang 对国家安全问题的态度 | 推迟财报是否会演变为重述（restatement），目前无任何官方信号 |
| 有投资者起诉 Nvidia 董事会，指控其在重新聘用 Huang 一事上受外部压力影响 | Huang 的职位稳定性未被董事会公开表态，诉讼结果难以预判 |
| FT 报道 Nvidia 法务负责人 Tim Teter 在 Megaspeed 销售问题上与 Huang 的证词不一致 | 出口走私的规模数字来自不同信源，口径未统一，不能直接相加 |
| 四起联邦案件追踪到约 9.74 亿美元 Nvidia 芯片与服务器流向中国 | 对下游云厂商和 AI 创业公司的芯片交付节奏影响，尚无一手信息 |
| 另有报道称至少 300 家公司将 1.08 亿美元 GPU 转运至俄罗斯 |  |

**📖 主编点评**

你不需要交易这只股票，但需要把它当作 AI 行业的基础设施风险读：算力供给的唯一锚点公司正在同时承受治理、合规、财务三重压力。如果你在做任何依赖 GPU 配额的项目规划，现在应该假设 2027 上半年的交付存在不确定性，提前准备多供应商或国产卡（Ascend 950DT 那条也值得看）的备选路径。

📺 [打开原文](https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645)

---

### 5. MiniMax 称 M4 在华为 Ascend 950DT 上单芯片 1589 tokens/s，追平 Nvidia GB300

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Shane Downing_

MiniMax 公布 M4 模型在华为 Ascend 950DT 上的解码性能为单芯片 1589 tokens/s，称与 Nvidia GB300 上的竞品持平。关键手法是把 KV cache 卸载到 SSD 以绕开 HBM 容量限制——这和 Qwen4 的 n-gram 卸载是同一类思路：用存储层级换显存。如果数字成立，这是国产算力在推理侧第一次有可对标的公开指标。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| MiniMax 称 M4 在 Ascend 950DT 上达到 1589 tokens/s per chip | 1589 tokens/s 的测试条件（batch size、序列长度、量化精度）未完整披露 |
| 对比对象为 Nvidia GB300 上的同类模型 | "matches rivals"的对比模型未明确是哪一款，可比性存疑 |
| M4 通过将 KV cache 卸载到 SSD 来突破 HBM 容量限制 | SSD 卸载 KV cache 在高并发下的稳定性未经第三方验证 |
| 消息来源为 Tom's Hardware 报道 | Ascend 950DT 的实际供货量未知，性能数字与可获得性是两件事 |
| 同期有报道称中国走私渠道因 Nvidia 停止对东南亚出货而转向欧洲 | 该结果是否可复现，需要等 MiniMax 放出技术报告 |

**📖 主编点评**

这条值得你放进"国产算力"的观察清单，但先别当成结论。真正该学的是它的工程手法：KV cache 卸载到 SSD 这个思路，你在本地跑长上下文 Agent 时同样适用——当显存不够时，把历史对话的 KV 落到磁盘比截断上下文更划算。这是一个可以立刻在你自己的推理实验里复用的技巧。

---

## 📋 备选阅读

- [Nvdriver：面向 Nvidia GPU 的 clean-room 开源 Rust Linux 内核驱动](https://github.com/QuixiAI/nvdriver) —— HN 956 分，clean-room 实现意味着法律风险更低，对关心开源驱动生态的人是本周最硬的技术条目。
  _rreyes1979_
- [Nvidia 与 SpaceX 合作将数据中心送入太空](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) —— 570 分，听起来像科幻但确实是官方合作，值得知道方向，短期对你没有可操作含义。
  _jonbaer_
- [SK Hynix 为何搁置在纽约建 NAND 工厂的计划](https://www.eetimes.com/why-sk-hynix-shelved-plan-to-build-nand-fab-in-new-york/) —— 450 亿美元项目取消，存储市场周期与地缘政治共同作用，是理解 2027 内存供给的关键背景。
  _Majeed Ahmad_
- [AI 数据中心将使明年新车均价上涨约 300 美元](https://www.tomshardware.com/tech-industry/data-centers/ai-data-centers-will-add-an-average-of-usd300-to-the-cost-of-new-cars-next-year-automakers-spending-hundreds-of-millions-of-dollars-scrambling-to-source-semiconductors-and-dram) —— AI 算力挤占车规芯片和 DRAM 供给的第一个可量化外溢效应，说明算力短缺已经传导到消费端。
  _Stephen Warwick_
- [工程师用 842,843 个方块在 Minecraft 里编译出可运行的 RISC-V CPU](https://www.tomshardware.com/software/programming/engineers-compile-working-risc-v-cpu-in-minecraft-with-842-843-blocks-automated-software-compiles-core-design-into-redstone-circuits-without-hand-wiring) —— 用自定义编译器走标准 EDA 流程生成红石电路，对你这种电子信息背景的人是很好的"编译到硬件"直觉训练。
  _Jake Roach_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
