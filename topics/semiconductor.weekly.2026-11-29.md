# Curio · AI 算力 / 半导体 · 2026-11-29

> 今日 2 条头条 + 5 条备选

_今天最重要的信号有两个：一是 Nvidia 把 Jensen Huang 请回 CEO 位子，同时 SEC 在查会计问题、国会和 S&P 都在质疑董事会，这家公司正处在「治理风险」而非「技术风险」的窗口期；二是 Anthropic IPO 定价 83 美元、估值 1.5T，但上市后已跌破发行价，AI 资本叙事第一次被公开市场用脚投票。对做 Agent 的你来说，工具链层面的真进展（Claude 桌面端整合、24KB 汇编 OS 跑 LLM）比估值故事更值得花时间。_

---

## 🌟 今日精选

### 1. Nvidia 董事会请回 Jensen Huang 任 CEO，但 SEC 会计调查、国会质疑与 S&P 警告同时压顶

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _jaz_

11 月 23 日 Nvidia 宣布重新任命 Jensen Huang 为总裁、CEO 兼董事。这不是一次平稳回归：此前他离任引发大量猜测，回归当天国会就有人公开批评「品格失败」，S&P 警告董事会可能已被削弱，SEC 对潜在会计问题的调查仍在进行。市场把这条当成治理事件而非产品事件来定价。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 官方新闻稿确认 Huang 回归总裁、CEO、董事三重身份 | Huang 回归究竟是稳定军心还是掩盖治理裂痕，目前无法判断 |
| CNBC 报道该决定在 11 月 23 日盘前公布，HN 单帖 2864 分 | SEC 调查是否会升级为正式指控，尚无时间表 |
| 路透报道 SEC 调查正在审查潜在会计问题 | 董事会独立性受损后，未来重大资本决策（如对 AI 初创的担保）的可信度存疑 |
| S&P 公开警告 Nvidia 董事会可能已被「compromised」 | Polymarket 上出现两个「可疑账户」靠回归事件获利 34 万美元，内幕交易疑云未解 |
| 国会两党均有人公开批评此次回归，措辞为「failure of character」 |  |

**📖 主编点评**

如果你在跟踪 AI 算力供应链，别只看 GPU 出货数字——Nvidia 现在的风险敞口在治理层。对你做 content-curator 这类项目没有直接影响，但值得记住：一家公司的高管叙事可以在两周内从「教父」翻成「丑闻」，任何依赖单一供应商的技术选型都要留退路。

📺 [打开原文](https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html)

---

### 4. 有人删掉 Linux，用 24KB 纯汇编 OS 跑 Qwen3，启动 74 毫秒、推理快 54%

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Mark Tyson_

一位开发者把 Linux 整个删掉，手写了一个 24KB 的 x86-64 纯汇编裸机 OS，专门用来跑 Qwen3。系统比模型本身小 28000 倍，启动只要 74 毫秒，LLM 推理速度提升最高 54%。这不是玩具——它证明了推理栈里 OS 层的开销被长期低估。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Tom's Hardware 报道该系统为 24KB 纯 x86-64 汇编 | 54% 的提升在多大程度上可迁移到生产环境，未知 |
| 启动时间 74 毫秒，比模型小 28000 倍 | 裸机方案牺牲了驱动、网络、多任务，只适合单机推理 |
| 跑 Qwen3 时推理速度提升最高 54% | 是否开源、代码质量如何，报道未说明 |
| HN 上另一帖（54% faster token generation by removing Linux and llama.cpp）交叉印证 | 对 GPU 推理是否有同等收益，目前只有 CPU/内存路径的数据 |

**📖 主编点评**

这条对你的价值在「为什么」：它解释了推理延迟里有一大块来自你不曾注意的抽象层。你不必真去写汇编，但可以在自己的部署里做对照实验——比如用 llama.cpp 的 bare-metal 模式、关掉不必要的系统服务，量一下 token/s 差多少。这种「拆一层看一层」的工程直觉，正是简历上比「会用工具」更值钱的东西。

---

## 📋 备选阅读

- [TSMC 的 A14 1.4nm 节点已就绪，可开始芯片设计](https://www.tomshardware.com/tech-industry/semiconductors/tsmcs-a14-1-4nm-class-node-is-ready-for-chip-design-boost-cells-promise-14-percent-performance-uplift-or-23-percent-power-cut-over-n2p) —— A14 相比 N2P 提升 14% 性能或降 23% 功耗，是制程路线图的硬事实，但离产品落地还有两年，放备选。
  _gmays_
- [TrendForce：内存短缺 2027 年企稳、2028 年降价，比原厂说法早数年](https://www.tomshardware.com/pc-components/dram/memory-shortage-could-ease-years-earlier-than-ram-makers-claim-trendforce-says-ram-pricing-will-stabilize-in-2027-and-drop-in-2028) —— 和原厂「短缺持续到 2030」的叙事直接冲突，是判断硬件成本拐点的关键第三方数据。
  _Jowi Morales_
- [被禁的 Nvidia Blackwell 机架出现在中国数据中心，牵出 1400 万美元贷款与间谍指控](https://www.tomshardware.com/tech-industry/artificial-intelligence/banned-nvidia-blackwell-ai-racks-surface-in-china-data-center-tied-to-usd14m-loan-and-alleged-spy-alice-huang) —— 出口管制的执行漏洞有了具体案例，但细节多为指控，适合跟踪不适合当结论。
  _Oliver Haslam_
- [FCC 批准 Musk 的百万卫星「Starmind」轨道数据中心计划](https://www.tomshardware.com/tech-industry/space/fcc-approves-elon-musks-1-million-satellite-starmind-orbital-data-center-plan-first-747-sized-compute-unit-due-by-2033-despite-kessler-syndrome-fears) —— 2033 年首台 747 大小算力单元，时间尺度太远，但「算力上天」的监管口子开了值得记一笔。
  _Jowi Morales_
- [老矿机改造成本地 AI 集群：72GB 显存跑 120B 模型，PCIe x1 只占 10% 负载](https://www.tomshardware.com/tech-industry/artificial-intelligence/caveman-repurposes-old-mining-rig-for-local-ai-pools-72gb-vram-across-mismatched-gpus-pcie-x1-slot-hits-just-10-percent-load-while-running-a-120b-model) —— 对想本地跑大模型的你有直接参考价值：PCIe 带宽不是瓶颈，显存容量才是。
  _Bruno Ferreira_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
