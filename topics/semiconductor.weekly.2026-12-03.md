# Curio · AI 算力 / 半导体 · 2026-12-03

> 今日 2 条头条 + 4 条备选

_今天最重的信号有两个：一是 Nvidia 的权力与合规危机全面爆发——黄仁勋被国会指为'willful blindness'、芯片经 Megaspeed 流向中国、SEC 查账、SpaceX 合作把数据中心送上太空，同一家公司同时被当成国家资产和国家风险；二是中国三大云厂把 Nvidia 预算转向国产芯片，算力供应链的分叉正在从政策变成采购事实。AI 侧 Gemini 4 Live 与 CellGemma 落地，Anthropic IPO 后跌破发行价，估值叙事开始被债务和现金流检验。_

---

## 🌟 今日精选

### 1. 黄仁勋 11 小时国会听证被指'蓄意视而不见'，承认芯片经 Megaspeed 流向中国

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _blinding-streak_

Nvidia CEO 黄仁勋在众议院特别委员会做了长达 11 小时的闭门与公开作证，议员用'willful blindness'形容他对 Megaspeed 转口、Alice Huang 身份等关键细节的'记不清'。他最终承认对芯片被转运有一定知情，但否认参与走私。这不是一次公关事故，而是 Nvidia 从'卖铲子'变成'地缘政治主体'后必须付的合规成本。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 黄仁勋出席众议院 select committee 作证，历时约 11 小时，提交 5 页书面陈述 | '知情程度'的边界仍由国会与 SEC 各自定义，刑事风险尚未明朗 |
| 议员公开指控其对 Megaspeed 转口与 Alice Huang 关系'蓄意视而不见' | Megaspeed 已被商务部列入出口禁令，但转口链条是否被真正切断没有公开证据 |
| 黄仁勋承认对芯片被转运至中国'有一定知情'，但否认参与走私 | 新增三个合规高管岗是姿态还是实权，取决于是否独立于黄仁勋本人 |
| Nvidia 同期宣布扩编合规体系，新设 CCO、CSO、全球情报/国家安全 VP 三个直接向 CEO 汇报的岗位 | SEC 的会计问题调查与出口调查是否合并，将决定这是合规事件还是财务事件 |
| 联邦四起案件已追踪到约 9.74 亿美元 Nvidia 芯片与服务器流向中国 |  |

**📖 主编点评**

你如果关注 AI 基础设施，别只盯 GPU 出货数字——Nvidia 的估值现在同时被'需求'和'合规折价'两条线拉扯。做 content-curator 这类项目时，把'供应链/政策'作为一个独立信源维度加进去，比只追模型发布更能提前看到拐点。

📺 [打开原文](https://www.npr.org/2026/12/01/nx-s1-6059384/congress-nvidia-jensen-huang-hearings)

---

### 2. 腾讯、阿里、字节把 Nvidia 预算转向国产芯片，算力分叉从政策变成采购

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _yogthos_

路透报道，在美方新一轮管制后，腾讯、阿里、字节已开始把原本给 Nvidia 的采购预算转向国产 AI 芯片。这条的分量不在'又一家转单'，而在于三家最大买家同时动手——意味着国产替代第一次有了真实的规模订单支撑，而不是样品和补贴。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 路透 12 月 2 日报道三家中国云厂调整 Nvidia 采购预算 | 转单比例与时间表未披露，'预算转向'不等于'出货完成' |
| 转向对象为国产 AI 芯片，发生在美方最新一轮出口管制之后 | 国产芯片在互联、软件栈（CUDA 生态）上的差距仍是实际瓶颈 |
| 三家均为中国 AI 算力采购量最大的买家之一 | 是否会有第二批互联网公司跟进，取决于首批集群的训练稳定性 |
| 同期 Nvidia 对华合规压力处于国会听证高峰 | 对 Nvidia 中国营收的实际冲击要等下一季财报才能量化 |

**📖 主编点评**

这条对你是'产业信号'而非'投资信号'：如果你以后做 AI 工程，国产算力栈的适配（推理框架、算子、显存优化）会变成一项稀缺技能。现在花两小时读一遍 vLLM/SGLang 在非 CUDA 后端的适配文档，比追概念股有用得多。

📺 [打开原文](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/)

---

## 📋 备选阅读

- [Nvidia 与 SpaceX 合作，把数据中心送上太空](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) —— 12 月 2 日新消息，但细节极少、更像 PR，放备选观察后续是否有工程参数。
  _jonbaer_
- [nvdriver：面向 Nvidia GPU 的开源 Rust 内核驱动（clean-room）](https://github.com/QuixiAI/nvdriver) —— HN 945 分，工程含金量高，但与你当前 Agent 主线距离较远，值得收藏不必今天读。
  _rreyes1979_
- [Nvidia 再砍 Q4 游戏 GPU 供应 20-30%](https://videocardz.com/newz/nvidia-reportedly-cuts-gaming-gpu-supply-by-another-20-30-for-q4) —— 消费级显卡涨价信号，影响你买卡但不影响判断，标题级知晓即可。
  _extasetoi12_
- [SEC 对 Nvidia 的调查聚焦潜在会计问题](https://www.marketscreener.com/news/us-sec-s-nvidia-probe-is-examining-potential-accounting-issues-sources-say-ce785ed3dd8ff627) —— 与头条 1 同源但更偏财务，若后续与出口调查合并会升级，先记一笔。
  _ftchd_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
