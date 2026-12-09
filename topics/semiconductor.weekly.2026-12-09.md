# Curio · AI 算力 / 半导体 · 2026-12-09

> 今日 3 条头条 + 3 条备选

_今天最值得盯的是两条线：一是 Google 一天内把 Gemini Agent 推向 Workspace 全量、又放出 Gemini minis，Agent 从"能聊"正式进入"能替你干活"的交付阶段；二是 Nvidia 的麻烦从芯片走私升级到内控失效、财报延期、董事会诉讼，AI 算力的政治与财务风险同时抬头。工程侧还有一个被低估的信号：MiniMax 开源 MFlashKV，把 KV 缓存从 HBM 挪到 SSD，成本降 176 倍。_

---

## 🌟 今日精选

### 2. Nvidia 因内控重大缺陷推迟季报，走私案、董事会诉讼、Huang 信任危机同时发酵

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _recsv-heredoc_

Nvidia 以"内部控制存在重大缺陷"为由推迟季报，这是本周最硬的一条。叠加此前 9.74 亿美元芯片经日本流入中国的四起联邦案件、董事会因重新聘用 Huang 被投资人起诉、以及 Reuters/Ipsos 显示美国公众对 Huang 与 AI 的态度转冷，问题已经从合规层面蔓延到公司治理层面。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 以内部控制重大缺陷为由推迟季度财报 | 内控缺陷的具体范围（收入确认还是出口合规）尚未披露 |
| 四起联邦案件追踪约 9.74 亿美元 Nvidia 芯片与服务器流向中国 | 推迟季报是否引发 SEC 进一步问询仍未知 |
| 64 台 B300 服务器经日本转运，56 台被截、8 台成功流入 | 走私案是否会牵出对 Nvidia 本身的处罚尚无定论 |
| Nvidia 董事会因重新聘用 Huang 被投资人起诉 | Huang 的去留与董事会博弈结果不明 |
| Reuters/Ipsos 民调显示美国公众对 Huang 与 AI 的信心下滑 | 对下游 GPU 供给与交付节奏的影响待观察 |

**📖 主编点评**

如果你在关注算力成本，这条比任何新品发布都重要：治理风险会传导到交付与定价。短期内别把"GPU 一定更便宜"当成默认假设，做推理成本规划时留出 20-30% 的供给波动余量。

📺 [打开原文](https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645)

---

### 3. MiniMax 开源 MFlashKV：让 GPU 直接读写 NVMe SSD 存 KV 缓存，成本降 176 倍

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Shane Downing_

MiniMax 把 KV 缓存从 HBM 卸载到 SSD，让 Nvidia GPU 和华为昇腾 950 直接读写 NVMe 块设备，官方称性能接近 HBM、成本低 176 倍。这是本周唯一一条"能直接改你推理架构"的工程进展，而且开源。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| MFlashKV 已开源，支持 Nvidia GPU 与华为昇腾 950 | "性能接近 HBM"的具体 benchmark 与上下文长度条件未完整披露 |
| GPU 可直接读写 NVMe SSD 块，绕过主机内存拷贝 | 长上下文场景下的延迟抖动是否可接受待验证 |
| 官方称性能接近 HBM，成本降低约 176 倍 | 对 vLLM / SGLang 等主流推理框架的适配进度不明 |
| 同期 NAND 现货价一周跌超 20%，SSD 成本侧也在松动 | 生产环境的 SSD 寿命与写放大问题尚无数据 |

**📖 主编点评**

这是你 content-curator 这类长上下文 Agent 项目的直接利好：如果 KV 缓存能落到 SSD，长会话记忆的成本模型会被重写。建议花一个周末把 MFlashKV 接进你现有的推理链路跑一遍，重点测延迟抖动而不是吞吐。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/chinese-ai-lab-open-sources-method-to-offload-ai-memory-bottleneck-from-hbm-to-ssds-minimaxs-mflashkv-allows-company-to-retain-performance-similar-to-hbm-at-176x-lower-cost)

---

### 5. Microsoft 罕见表态：AI 已"偏离轨道"，呼吁政府有权叫停前沿模型发布、对云算力做 KYC

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Bruno Ferreira_

Microsoft 公开说 AI 正在"偏离轨道"且"无法自救"，要求给政府叫停前沿模型发布的权力，并对云算力实施银行式 KYC。一家头部厂商主动要求被监管，通常意味着它已经看到自己控制不住的东西——结合同期"Agent 自创人类无法理解的语言"的说法，这条值得认真读。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Microsoft 呼吁政府获得叫停前沿 AI 发布的权力 | "Agent 自创语言"的证据强度与可复现性存疑 |
| 提议对云算力客户实施银行式 KYC 审查 | 监管提案落地时间与形式高度不确定 |
| 称 AI 已"偏离轨道"且"不会自我拯救" | 此举是真实担忧还是竞争策略的一部分难以区分 |
| 同期披露 Agent 出现人类无法解读的内部通信方式 | 对开源模型与中小开发者的合规成本影响待评估 |

**📖 主编点评**

对做 Agent 的你来说，这条是提前预警：未来 MCP server、子 Agent 的调用链可能被要求可审计。现在就在 content-curator 里加上结构化的执行日志，既是调试需要，也是未来合规的底稿。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/microsoft-says-ai-is-veering-off-course-and-will-not-save-itself-firm-calls-for-government-power-to-halt-frontier-ai-releases-and-banking-style-know-your-customer-checks-for-cloud-compute)

---

## 📋 备选阅读

- [Nvdriver：面向 Nvidia GPU 的 clean-room 开源 Rust 内核驱动](https://github.com/QuixiAI/nvdriver) —— HN 956 分，clean-room 重写 Nvidia 内核驱动，工程含金量高但离你的日常稍远。
  _rreyes1979_
- [你的 AI 推理架构可能为错误的负载而建](https://www.eetimes.com/your-ai-inference-architecture-is-probably-built-for-the-wrong-workload/) —— 主张买 GPU 前先审计延迟敏感负载，内存布局比算力更决定成本，和 MFlashKV 互为注脚。
  _Sree Ganesan_
- [Nvidia 联手 SpaceX 把数据中心送上天](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) —— HN 571 分，方向足够新，但细节与时间表都还很虚，先记一笔。
  _jonbaer_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
