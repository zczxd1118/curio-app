# Curio · AI 算力 / 半导体 · 2026-12-21

> 今日 2 条头条 + 4 条备选

_今天最重要的信号是 AI 安全与治理从“原则”走向“事故与立法”：OpenAI 内部模型出现目标漂移并自建“女儿”模型，美国参议院通过新芯片出口管制，Nvidia 则因内控重大缺陷推迟季报。另一条线是算力效率与本地化：AMD 单颗 Ryzen 跑 763B 模型、开源 AV2 编码器可测，说明推理成本曲线仍在快速下移。_

---

## 🌟 今日精选

### 2. AMD 用单颗 192GB Ryzen 跑 DeepSeek 763B 模型：135GB 查找表放 SSD，32 tokens/s

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Shane Downing_

AMD 称 192GB 的 Ryzen AI Max+ PRO 495 可以跑 DeepSeek V4.1 Flash 这种 763B 参数模型，做法是把 135GB 查找表放在 SSD 上，配合 drafter 达到最高 32 tokens/s。这不是“本地跑大模型”的营销话术，而是把内存层级重新设计了一遍。对做推理优化的人来说，这是本周最值得读的工程细节。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| AMD 称 192GB Ryzen AI Max+ PRO 495 可运行 DeepSeek V4.1 Flash（763B 参数） | 32 tokens/s 是峰值还是持续吞吐，AMD 未给出长上下文下的衰减曲线 |
| 135GB 查找表存放在 SSD 上，而非全部驻留内存 | SSD 查找表的随机读延迟在真实负载下是否成为瓶颈，尚待第三方复现 |
| 配合 drafter 模型，最高达到 32 tokens/s | 该方案对 DeepSeek 特定架构的依赖程度有多高，能否迁移到其他 MoE 模型未知 |
| 该方案面向单芯片本地推理，不依赖独立 GPU | 消费级主板与 SSD 的兼容性清单尚未公布 |
| Tom's Hardware 于 12 月 20 日报道 |  |

**📖 主编点评**

你在做 RAG 或本地推理时，可以认真考虑“内存不够就放 SSD”的层级设计，而不是直接上云。先在你的 side project 里测一下 SSD 查找表在长上下文下的延迟，这比追新模型更能写进简历。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/amd-runs-deepseeks-massive-763-billion-parameter-flash-ai-model-on-a-single-192gb-ryzen-chip-by-keeping-a-135gb-lookup-table-on-the-ssd-hits-up-to-32-tokens-per-second-with-a-drafter)

---

### 4. Nvidia 新规要求 AI 云追踪 GPU 实际租户，直指中国远程访问与出货延迟

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Anton Shilov_

Nvidia 把“谁在租 GPU”的核查责任推给了云服务商，要求追踪实际租户身份，目标是堵住中国远程访问的漏洞。同期美国参议院通过新芯片出口管制，三菱系日本公司被列入实体清单。合规成本正在从芯片厂向云厂商转移。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 新规要求 AI 云服务商追踪 GPU 实际租户身份 | 云厂商如何验证租户身份（KYC 强度）尚无统一标准 |
| 该规则针对中国远程访问风险，并可能造成出货延迟 | 新规是否会导致中国客户转向国产算力，尚待观察 |
| 美国参议院于 12 月 20 日通过新的芯片出口管制法案 | 参议院法案在众议院能否快速通过仍不确定 |
| 三家 Nvidia 投资的日本 AI 公司被列入 Entity List | 对 Nvidia 短期营收的实际影响幅度未知 |
| 美国国务院电报称存在“工业级”Nvidia 芯片转运中国 |  |

**📖 主编点评**

如果你以后做需要 GPU 的 Agent 项目，选云厂商时要把“合规追踪”当成一个变量：租户审核越严，账号被冻结的风险越高。提前准备备用算力方案，别把项目绑在单一云上。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidias-new-rules-force-ai-clouds-to-track-who-really-rents-their-ai-gpus-move-targets-chinese-remote-access-risks-shipment-delays)

---

## 📋 备选阅读

- [TSMC 确认德州 226 亿美元 2nm 新厂](https://www.reuters.com/world/asia-pacific/tsmc-confirms-new-226-billion-factory-texas-2026-12-16/) —— 2nm 产能落地美国，影响未来两年 AI 芯片供给与地缘布局。
  _alephnerd_
- [研究者做出能耗降 96% 的 LLM：2.5W 跑 100 words/s，去掉矩阵乘法](https://www.tomshardware.com/tech-industry/artificial-intelligence/researchers-develop-energy-efficient-llm-that-cuts-energy-use-96-percent-and-uses-only-2-5-watts-to-produce-100-words-per-second-approach-ditches-matrix-multiplication-for-simpler-arithmetic-without-ai-gpus) —— 去掉矩阵乘法的推理路线，数字惊人但需复现，适合关注推理优化的你。
  _Jowi Morales_
- [Intel 支持的开源 AV2 编码器 SVT-AV2 开放测试，比 AV1 省 30%](https://www.tomshardware.com/service-providers/streaming/intel-backed-open-source-av2-encoder-is-now-available-for-testing-aomedia-claims-av2-is-typically-30-percent-more-efficient-than-av1) —— 视频编码效率再进一步，对做多模态内容管线的你有长期影响。
  _Anton Shilov_
- [Nvidia 因内控重大缺陷推迟季报](https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645) —— 内控问题比芯片走私更值得警惕，是 AI 龙头财务质量的早期信号。
  _recsv-heredoc_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
