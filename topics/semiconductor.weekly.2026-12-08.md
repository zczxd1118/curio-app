# Curio · AI 算力 / 半导体 · 2026-12-08

> 今日 2 条头条 + 5 条备选

_今天最值得盯的两条主线：一是 Nvidia 的治理与合规危机全面发酵——财报延期、董事提前套现近 10 亿美元、国会指控黄仁勋『故意视而不见』、对华秘密协议曝光，这已经不是单点负面而是系统性风险；二是 Anthropic IPO 破发后 AI 泡沫叙事持续扩散，纳斯达克年内涨幅被抹平。对做 AI 产品的人来说，模型侧反而有实料：Qwen4 把 20B 参数卸载到 SSD、华为 Ascend 950DT 在 MiniMax M4 上追平 GB300，本地跑大模型的成本门槛正在被重新定义。_

---

## 🌟 今日精选

### 1. Nvidia 因内控重大缺陷推迟季报，叠加董事套现近 10 亿美元与国会听证，治理危机从单点变成系统性

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _recsv-heredoc_

Nvidia 向监管提交文件，称因内部控制存在『重大缺陷』（material weaknesses）而推迟季度财报发布。同一周内，一位董事被曝在黄仁勋丑闻爆发前数周抛售近 10 亿美元股票，国会听证会上议员用『故意视而不见』形容黄仁勋对国家安全问题的态度，CBS 又曝出公司与北京监管机构存在未向美方披露的『秘密协议』。一家市值最高的芯片公司同时出现财报可信度、内幕交易、出口合规三条线的问题，这不是公关事件。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 官方文件确认因内控『重大缺陷』推迟季度财报，属公司主动披露 | 『重大缺陷』具体涉及哪条业务线尚未披露，可能只是会计流程问题，也可能是收入确认口径 |
| 一名董事在丑闻爆发前数周出售近 10 亿美元股票，交易记录可查 | 董事套现是否构成内幕交易，目前只有时间线巧合，SEC 未立案 |
| 国会听证记录中议员明确使用『willful blindness』指控黄仁勋 | 对华秘密协议的真实范围不明，TechCrunch 称其帮助中国 AI 实验室追赶上进度，但缺乏一手文件 |
| CBS 报道称 Nvidia 与北京监管机构存在此前未向美国政府披露的协议 | 财报延期会不会演变成重述（restatement），这是估值层面的分水岭，目前无法判断 |
| 四起联邦案件追踪到 9.74 亿美元 Nvidia 芯片与服务器流向中国 |  |

**📖 主编点评**

你不需要交易 Nvidia 股票，但需要理解一件事：算力供给的『确定性』正在下降。如果你在规划 content-curator 的推理成本，别把长期价格曲线建立在『Nvidia 供给稳定扩张』的假设上，多留一条国产卡或本地小模型的退路。另外，这类治理危机通常先冲击采购决策再冲击股价，云厂商的 GPU 报价未来一个季度值得盯。

📺 [打开原文](https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645)

---

### 2. 阿里 Qwen4-35B-A3B 把 20B 参数做成 n-gram 查表卸载到 SSD/内存，57B 模型能塞进普通硬件

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Shane Downing_

阿里发布 Qwen4-35B-A3B，核心不是参数量而是架构：模型带一张 200 亿参数的 n-gram 查找表，可以放在系统内存甚至 SSD 上而不是显存里，从而让 570 亿参数级别的模型跑在『modest hardware』上。这跟 MoE 的思路不同——它把一部分『记忆』从 GPU 里搬出来，用存储换显存。对个人开发者来说，这是本地部署门槛被实质性拉低的一次尝试。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Qwen4-35B-A3B 采用 35B 总参数、3B 激活参数的 MoE 结构 | 『普通硬件』的具体配置未给出，实际体验可能仍需 32GB 以上内存 |
| 模型附带 20B 参数的 n-gram 查找表，可运行于系统 RAM 或 SSD | n-gram 查表对生成质量的影响有多大，目前只有官方口径，缺第三方评测 |
| 官方称 57B 参数级模型可在普通硬件上运行 | SSD 卸载带来的延迟在交互式场景是否可接受，需要实测 |
| 由 Tom's Hardware 报道，属产品发布事实 | 这套架构是否会被其他厂商跟进，决定它是不是路线级创新 |

**📖 主编点评**

这条对你直接有用：content-curator 如果要做本地推理兜底，Qwen4 这类『存储换显存』的模型是低成本选项。建议你花一个周末实测——重点看 SSD 卸载下的首 token 延迟和长上下文表现，把数据记进项目 README，这本身就是简历上很硬的一笔工程记录。

---

## 📋 备选阅读

- [MiniMax 称 M4 模型在华为 Ascend 950DT 上每芯片 token 吞吐追平 Nvidia GB300](https://www.tomshardware.com/tech-industry/artificial-intelligence/huaweis-ascend-950dt-reportedly-matches-nvidia-gb300-decode-speeds-on-minimax-m4-new-chinese-ai-model-offloads-kv-cache-to-ssds-to-overcome-hbm-limits) —— 1589 tokens/s/芯片的国产替代信号，但只有厂商自测数据，缺第三方复现，放备选等验证。
  _Shane Downing_
- [Nvidia 与 SpaceX 合作把数据中心送上太空](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) —— 570 票的 HN 热帖，但工程细节极少，更像 PR 而非可评估的技术路线。
  _jonbaer_
- [SK Hynix 放弃在纽约建 450 亿美元 NAND 工厂的计划](https://www.eetimes.com/why-sk-hynix-shelved-plan-to-build-nand-fab-in-new-york/) —— 存储扩产踩刹车，跟 AI 数据中心抢 DRAM 的叙事互为因果，值得放进宏观背景。
  _Majeed Ahmad_
- [AI 数据中心明年将让每辆新车平均涨价 300 美元](https://www.tomshardware.com/tech-industry/data-centers/ai-data-centers-will-add-an-average-of-usd300-to-the-cost-of-new-cars-next-year-automakers-spending-hundreds-of-millions-of-dollars-scrambling-to-source-semiconductors-and-dram) —— AI 算力挤占车规芯片与 DRAM 的具体数字，是『算力通胀』传导到消费端的少见量化案例。
  _Stephen Warwick_
- [工程师用 84 万方块在 Minecraft 里编译出可运行的 RISC-V CPU](https://www.tomshardware.com/software/programming/engineers-compile-working-risc-v-cpu-in-minecraft-with-842-843-blocks-automated-software-compiles-core-design-into-redstone-circuits-without-hand-wiring) —— 纯好玩但工程味十足——用 EDA 工作流自动生成红石电路，电子信息专业看着会心一笑。
  _Jake Roach_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
