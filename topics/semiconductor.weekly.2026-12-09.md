# Curio · AI 算力 / 半导体 · 2026-12-09

> 今日 1 条头条 + 5 条备选

_今天最值得看的两条线：一是 Nvidia 的合规危机已经从'芯片走私'升级成'内控失效 + 高管丑闻 + 国会听证'的组合拳，WSJ 报道它推迟季报，这是产业级信号；二是 Google 一天内把 Gemini agent 推向 Workspace 全球铺开、还发了 Gemini minis，Agent 从'工具'变成'同事'的路径清晰了。你的 content-curator 正好踩在第二条线上。_

---

## 🌟 今日精选

### 1. Nvidia 因内控存在重大缺陷推迟季报，走私案从合规问题升级为财务可信度问题

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _recsv-heredoc_

WSJ 报道 Nvidia 推迟发布季报，理由是内部控制存在 material weaknesses。这不是一次普通的财报延期——过去三周里，国会听证指控黄仁勋'刻意视而不见'、司法部起诉 Megaspeed 相关高管、台湾起诉书披露 64 台 B300 服务器经日本转运、公司首席律师在国会作证时与 CEO 说法矛盾。财务内控失守叠加出口管制失守，市场要重新定价的是'这家公司能不能管好自己'。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 推迟季报，官方理由是内部控制存在 material weaknesses | 内控缺陷的具体范围未披露，是否涉及收入确认或关联方交易尚不清楚 |
| 国会听证中议员用'willful blindness'形容黄仁勋对国家安全问题的态度 | 推迟季报会不会演变成重述（restatement），目前没有证据但市场会先按最坏情况定价 |
| 美国司法部对 Megaspeed 相关高管提起刑事诉讼，指控其协助将 Nvidia AI 芯片转运中国 | 走私链条中 Nvidia 总部是否'知情'仍是法律争议焦点，检方目前起诉的是中间商而非 Nvidia 本身 |
| 台湾起诉书披露 64 台 B300 服务器经日本中转，其中 56 台被截获、8 台流入中国 | 特朗普政府考虑对 Nvidia 持股的传闻若成真，会把公司治理问题变成政治问题 |
| Nvidia 首席律师 Tim Teter 在国会作证内容与黄仁勋此前公开说法相矛盾 | AI 资本开支叙事是否因此出现拐点，取决于下一份财报能否按时交出 |
| Reuters/Ipsos 12 月 9 日民调显示美国公众对黄仁勋的好感度下滑、对 AI 整体转向怀疑 |  |

**📖 主编点评**

这条不是让你去交易，而是让你理解一个结构性变化：AI 算力供应链的'合规溢价'正在变成真实成本。你在做 content-curator 这类 Agent 项目时，如果未来要接任何与算力/云资源相关的 MCP 或 API，供应商的合规状态会变成选型维度之一。另外，把这条当成'如何读财报新闻'的练习——内控缺陷（material weakness）和业绩不及预期是两种完全不同的坏消息，前者动摇的是信任基础。

📺 [打开原文](https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645)

---

## 📋 备选阅读

- [MiniMax 开源 MFlashKV，让 GPU 直接读写 NVMe SSD，成本降 176 倍](https://www.tomshardware.com/tech-industry/artificial-intelligence/chinese-ai-lab-open-sources-method-to-offload-ai-memory-bottleneck-from-hbm-to-ssds-minimaxs-mflashkv-allows-company-to-retain-performance-similar-to-hbm-at-176x-lower-cost) —— 把 KV cache 从 HBM 卸到 SSD 的开源方案，支持 Nvidia GPU 和华为 Ascend 950。工程细节值得看，但今天头条位让给了更宏观的 Nvidia 危机。
  _Shane Downing_
- [Nvidia 与 SpaceX 合作把数据中心送上太空](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) —— 听起来像科幻，但 Next Platform 的报道有具体架构讨论。和 Tesla-SpaceX 合并终止放在一起看更有意思。
  _jonbaer_
- [Nvdriver：干净室实现的开源 Rust Nvidia 内核驱动](https://github.com/QuixiAI/nvdriver) —— HN 956 分。对做推理部署的人有实际价值——开源驱动意味着更可控的 GPU 环境。电子信息背景的你会喜欢。
  _rreyes1979_
- [NAND 闪存现货价一周跌超 20%，SSD 降价可能要来了](https://www.tomshardware.com/pc-components/ssds/ssd-pricing-relief-could-be-coming-as-flash-pricing-plummets-more-than-20-percent-in-spot-market-as-demand-weakens-ddr5-memory-spot-prices-also-slip-by-just-over-4-percent) —— TrendForce 数据：512Gb TLC 晶圆一周跌超 20%。如果你在攒本地跑模型的机器，可以再等等。
  _Jake Roach_
- [EE Times：你的 AI 推理架构可能为错误的负载而建](https://www.eetimes.com/your-ai-inference-architecture-is-probably-built-for-the-wrong-workload/) —— 核心观点：买 GPU 前先审计延迟敏感型负载，内存布局比算力更决定成本。和 MFlashKV 那条互为印证。
  _Sree Ganesan_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
