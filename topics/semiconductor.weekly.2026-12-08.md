# Curio · AI 算力 / 半导体 · 2026-12-08

> 今日 2 条头条 + 4 条备选

_今天最值得关注的是 Nvidia 的治理危机：Huang 复职风波、内控重大缺陷导致季报延期、对华秘密协议被曝光，多条线索同时指向同一件事——AI 算力供应链的合规风险正在从传闻变成法律事实。另一条线是 Anthropic IPO 后跌破发行价、纳指抹平 2026 全年涨幅，AI 泡沫叙事第一次有了价格证据。工程侧则有一条实用信号：Qwen4 用 n-gram 表把 20B 参数卸载到 SSD/RAM，本地跑大模型的门槛又被压低一档。_

---

## 🌟 今日精选

### 1. Nvidia 因内控存在重大缺陷推迟季报，Huang 复职风波从人事问题升级为财务合规问题

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _recsv-heredoc_

WSJ 报道 Nvidia 以「内部控制存在重大缺陷」为由推迟季度报告发布。这不是一次普通的会计延迟——同期还有投资者起诉董事会、国会听证会上被指「故意视而不见」、以及对华秘密协议被 CBS 和 TechCrunch 接连曝光。四条线指向同一个结论：Nvidia 的问题已经从「卖不卖芯片给中国」变成了「公司治理还能不能自证清白」。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 官方以内部控制存在重大缺陷（material weaknesses）为由推迟季报，消息由 WSJ 首发 | 「重大缺陷」具体涉及哪些科目、是否影响已披露营收，目前没有细节，不能直接等同于财务造假 |
| 投资者已就 Huang 复职一事起诉董事会，诉状称董事会「按其意志行事」 | 推迟季报是否会被 SEC 升级为正式调查，尚无迹象 |
| 国会议员在听证会上用「willful blindness」形容 Huang 对国家安全问题的态度 | 对华秘密协议的法律性质（是否违反出口管制）取决于协议文本，目前只有媒体转述 |
| CBS 与 TechCrunch 报道 Nvidia 与北京监管方存在未向美方披露的秘密协议 | Huang 是否会因此失去 CEO 职位，目前只有诉讼层面的压力，没有董事会动作 |
| Nvidia 法务负责人 Teter 在国会作证时，就 Megaspeed 销售问题的说法与 Huang 本人相矛盾 | 供应链端（台积电、OEM）是否会因合规审查出现交付延迟，尚未有厂商表态 |

**📖 主编点评**

如果你在做任何依赖 Nvidia 供货节奏的判断——无论是买卡、租算力还是评估推理成本——现在要把「合规审查导致交付不确定性」当成一个真实变量写进假设里。更实际的动作是：关注下周季报是否如期发布，那是这条线能否从「治理丑闻」降级为「一次性事件」的分水岭。

📺 [打开原文](https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645)

---

### 4. 阿里 Qwen4-35B-A3B 用 20B 参数的 n-gram 查表卸载到 SSD/RAM，让 57B 模型跑在普通硬件上

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Shane Downing_

Tom's Hardware 报道 Qwen4-35B-A3B 带了一张 200 亿参数的 n-gram 查找表，可以放在系统内存甚至 SSD 上而不是显存里，从而让 57B 规模的模型在消费级硬件上跑起来。这是「用存储换显存」思路的一次具体工程实现，对本地部署的成本结构影响直接。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Qwen4-35B-A3B 包含一张 20B 参数的 n-gram 表，可驻留 RAM 或 SSD | 实际 tokens/s 与首 token 延迟在 SSD 路径上会退化多少，报道未给数据 |
| 该设计使 57B 参数规模的模型能装入普通硬件 | n-gram 查表对生成质量的折损程度，需要独立评测 |
| 来源为 Tom's Hardware，属产品发布期报道 | 「57B 能跑」与「57B 好用」之间差距多大，取决于具体任务 |
| 同周 MiniMax 也披露 M4 模型把 KV cache 卸载到 SSD 以绕开 HBM 限制 | 这套方案对 Agent 长上下文场景是否友好，尚未验证 |

**📖 主编点评**

如果你在给 content-curator 这类项目做本地化备选方案，这条值得跟进：它意味着「不上云也能跑一个够用的模型」这件事的成本曲线又往下走了一格。等社区放出实测 tokens/s 再决定要不要换，但先把模型卡和仓库收藏起来。

---

## 📋 备选阅读

- [MiniMax 称 M4 模型在华为 Ascend 950DT 上单芯片 tokens/s 追平 Nvidia GB300](https://www.tomshardware.com/tech-industry/artificial-intelligence/huaweis-ascend-950dt-reportedly-matches-nvidia-gb300-decode-speeds-on-minimax-m4-new-chinese-ai-model-offloads-kv-cache-to-ssds-to-overcome-hbm-limits) —— 1,589 tokens/s/chip 的国产替代数据点，但为厂商自述，缺第三方复现，所以没进头条。
  _Shane Downing_
- [中国走私者转向欧洲，Nvidia 停止对东南亚出货](https://www.tomshardware.com/tech-industry/semiconductors/chinese-smugglers-turn-to-europe-as-nvidia-ends-shipments-to-southeast-asia-ai-gpu-shortage-in-china-threatening-to-slow-ai-development) —— 出口管制收紧后的路线迁移，与头条 1 的合规线互为背景，单独看信息增量有限。
  _Jowi Morales_
- [SK Hynix 为何搁置纽约 450 亿美元 NAND 工厂计划](https://www.eetimes.com/why-sk-hynix-shelved-plan-to-build-nand-fab-in-new-york/) —— 存储市场周期与地缘政治共同作用下的产能决策，对理解明年的内存价格有参考价值。
  _Majeed Ahmad_
- [AI 数据中心将让明年新车均价上涨约 300 美元](https://www.tomshardware.com/tech-industry/data-centers/ai-data-centers-will-add-an-average-of-usd300-to-the-cost-of-new-cars-next-year-automakers-spending-hundreds-of-millions-of-dollars-scrambling-to-source-semiconductors-and-dram) —— AI 算力挤占车规芯片与 DRAM 供给的具体价格传导，是个少见的「算力成本外溢」实证。
  _Stephen Warwick_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
