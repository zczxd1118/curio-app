# Curio · AI 算力 / 半导体 · 2026-12-03

> 今日 2 条头条 + 3 条备选

_今天两条主线：一是 Nvidia 的权力与合规地震——黄仁勋被董事会重新任命为 CEO 后，国会听证上被指"故意视而不见"，同时腾讯、阿里、字节把 Nvidia 预算转向国产芯片；二是 Google 一天内连发 Gemini 4 Live / Live Translate，语音模型速度提升 3 倍。前者是产业级风险信号，后者是产品级新事实。_

---

## 🌟 今日精选

### 1. 黄仁勋国会听证被指"故意视而不见"，承认芯片流向中国但称不知情

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _blinding-streak_

Nvidia CEO 黄仁勋在众议院特别委员会作证 11 小时，议员用"willful blindness"（故意视而不见）形容他对 Megaspeed 转口与 Alice Huang 间谍案的回应。他承认知道部分芯片被转道中国，但对关键细节"记不清"。同期 Nvidia 宣布新设首席合规官、首席安全官、全球情报副总裁三个直接向 CEO 汇报的岗位。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 黄仁勋出席众议院特别委员会听证，历时约 11 小时，发布 5 页书面陈述 | "故意视而不见"目前是议员措辞，尚无司法定性，是否触发正式调查未明 |
| 他承认知晓部分芯片被转道中国，但否认参与走私、否认知道 Alice Huang 是间谍 | 合规岗位增设是危机公关还是实质治理改革，要看后续人事与授权 |
| Nvidia 新设三个合规岗位：CCO、CSO、全球情报/国家安全 VP，均直接向 CEO 汇报 | 芯片转口规模 9.74 亿美元来自检方文件，是否覆盖全部灰色渠道存疑 |
| 四起联邦案件已追踪到 9.74 亿美元 Nvidia 芯片与服务器流向中国 | 黄仁勋 CEO 职位刚被董事会恢复，治理稳定性本身仍是变量 |
| 前 Nvidia 合作方 Megaspeed 已被美国商务部列入出口禁令 |  |

**📖 主编点评**

这条不是让你追 Nvidia 股价，而是提醒你：算力供应链的合规风险正在从"出口管制"升级到"高管个人责任"。如果你在做依赖海外 API 或算力的项目，应该开始把"供应商合规风险"写进架构假设里——比如预留国产芯片/国产模型的降级路径。

📺 [打开原文](https://www.npr.org/2026/12/01/nx-s1-6059384/congress-nvidia-jensen-huang-hearings)

---

### 3. 腾讯、阿里、字节把 Nvidia 采购预算转向国产芯片

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _yogthos_

路透报道，在美国出口管制收紧后，腾讯、阿里、字节跳动正把原本给 Nvidia 的预算转向国产芯片。这是中国三家最大云/模型买家的采购结构性转移，不是单笔订单调整。对做模型训练与推理的人来说，这意味着国内可用的算力栈会更快向国产方案倾斜。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 路透 12 月 2 日报道，涉及腾讯、阿里、字节三家 | 转向的具体国产芯片型号、规模、时间表未披露 |
| 转移原因是美国出口管制收紧 | 国产芯片在训练侧的实际替代能力仍受软件栈成熟度制约 |
| 调整的是采购预算分配，非一次性订单 | 是否影响三家已规划的模型训练节奏，尚无官方说明 |

**📖 主编点评**

这条对你做 AI 工程实践有直接含义：未来一年国内可用的推理/训练硬件会更多是国产方案，CUDA 之外的软件栈（如各家自研框架、算子库）会成为新的工程门槛。如果你要写部署/推理优化的内容，提前摸一遍国产芯片的适配文档，会比追 Nvidia 新闻更有差异化。

📺 [打开原文](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/)

---

## 📋 备选阅读

- [Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs](https://github.com/QuixiAI/nvdriver) —— 净室实现的开源 Rust Nvidia 内核驱动，HN 945 分，工程硬核，但离你的 Agent 主线较远。
  _rreyes1979_
- [Nvidia partners with SpaceX to launch datacenters into space](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) —— Nvidia 联手 SpaceX 把数据中心送上太空，12 月 2 日新消息，话题性强但细节少。
  _jonbaer_
- [Vibe-coded AI project brings native Corsair iCUE Link RGB support to Fan Control](https://www.tomshardware.com/pc-components/case-fans/vibe-coded-ai-project-brings-native-corsair-icue-link-rgb-support-to-fan-control-no-background-apps-required-unifies-corsair-cooling-and-rgb-management) —— 用 vibe coding 做的硬件控制项目，含硬件分析与反复测试，是"AI 编程做真实工具"的小样本，契合你的偏好。
  _Kunal Khullar_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
