# Curio · AI 算力 / 半导体 · 2026-11-30

> 今日 2 条头条 + 3 条备选

_今天最大的信号是 Nvidia 的权力剧变：黄仁勋被董事会重新任命为 CEO，同时面临 SEC 会计调查、国会听证、芯片走私案和 Polymarket 内幕交易调查四条线同时压来。另一条是 Anthropic IPO 定价 $83 后迅速跌破发行价，AI 泡沫叙事第一次有了可量化的裂口。这两件事合起来说明：AI 资本周期的转折点可能已经出现，但基础设施层的需求还没停。_

---

## 🌟 今日精选

### 1. Nvidia 董事会重新任命黄仁勋为 CEO，但 SEC 会计调查与国会听证同时压来

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _alanwong_

Nvidia 官方新闻稿确认董事会重新任命黄仁勋为总裁、CEO 及董事。这不是一次平稳回归：他此前离任的原因至今没有公开解释，而回归发生在 SEC 对其会计问题展开调查、国会两院要求其作证的同一周。公司同时被曝停止披露新加坡销售额，而该地区收入已到 $104B 量级。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 官方新闻稿确认黄仁勋重新出任总裁、CEO 和董事 | 黄仁勋离任的真实原因仍未公开，回归是否意味着董事会与白宫达成了某种交易尚不清楚 |
| SEC 正在调查 Nvidia 潜在的会计问题，消息源来自多家媒体 | SEC 会计调查是否会升级为正式指控，目前只有匿名消息源 |
| 黄仁勋本周被安排在国会两院作证，Nvidia 总法律顾问 Tim Teter 也将接受众议院委员会质询 | 国会听证是走过场还是真会推动立法限制，取决于两党对芯片出口管制的分歧程度 |
| Nvidia 已停止披露新加坡地区销售额，该地区收入规模达 $104B | 新加坡销售额停披是合规调整还是规避审查，公司没有给出解释 |
| 四起联邦案件追踪到 $974M 的 Nvidia 芯片和服务器流向中国 | Polymarket 内幕交易调查是否会牵出 Nvidia 内部人员，目前只有链上数据推断 |
| 两名 Polymarket 账户在黄仁勋回归事件上获利超 $340K，被标记为可疑集群 |  |

**📖 主编点评**

你不需要交易 Nvidia 股票，但需要理解一件事：AI 算力供应链的政治风险已经和财务风险绑在一起。如果你在做任何依赖 GPU 成本假设的项目规划，把「供应不确定性」当成一个真实变量写进假设里，而不是默认算力会一直便宜。

📺 [打开原文](https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director)

---

### 4. 三星将在 ISSCC 2027 展示 500+ 层 NAND，单 die 容量 1.5Tb、密度提升 50%

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Shane Downing_

三星计划在明年 2 月的 ISSCC 2027 上展示 500 层以上的 TLC 3D NAND，单 die 容量 1.5Tb，密度 42 Gb/mm²，每 pin I/O 速率 6.8 Gb/s。相比现有 400+ 层设计，单芯片容量提升约 50%，I/O 快 21%。这是存储密度竞赛里一个具体的数字节点。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 三星将在 ISSCC 2027 展示 500+ 层 TLC 3D NAND | 量产时间表未公布，ISSCC 展示通常领先量产 12-18 个月 |
| 单 die 容量 1.5Tb，密度 42 Gb/mm² | 良率能否在 500 层维持是核心问题，官方没有数据 |
| 每 pin I/O 速率 6.8 Gb/s，比 400+ 层设计快 21% | 对 AI 推理侧的实际影响取决于控制器和封装配套，不只是 die 本身 |
| 单芯片容量比上一代提升约 50% |  |

**📖 主编点评**

你是电子信息工程的，这条值得你从器件角度读一遍：层数堆叠的边际收益在递减，密度提升 50% 但 I/O 只快 21%，说明瓶颈正在从存储单元转向接口和控制器。如果你以后做硬件方向，这个瓶颈转移就是机会点。

---

## 📋 备选阅读

- [TSMC 的 A14 1.4nm 级节点已准备好用于芯片设计](https://www.tomshardware.com/tech-industry/semiconductors/tsmcs-a14-1-4nm-class-node-is-ready-for-chip-design-boost-cells-promise-14-percent-performance-uplift-or-23-percent-power-cut-over-n2p) —— A14 相对 N2P 提升 14% 性能或降 23% 功耗，是制程路线图上的具体数字，但离量产还远。
  _gmays_
- [Nvidia 据报将 Q4 游戏 GPU 供应再砍 20-30%](https://videocardz.com/newz/nvidia-reportedly-cuts-gaming-gpu-supply-by-another-20-30-for-q4) —— 游戏卡供应继续让位给数据中心，和今天头条的算力政治风险是同一条线的下游表现。
  _extasetoi12_
- [CIM 芯片出货破百万：Actions Technology 在边缘 AI 上超越对手](https://www.eetimes.com/cim-chips-hit-millions-shipped-actions-technology-overtakes-rivals-in-edge-ai/) —— 存内计算（CIM）首次商业化出货破百万，对做边缘推理硬件的人来说是个值得记的节点。
  _Jimmy Zhang_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
