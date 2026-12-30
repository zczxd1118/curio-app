# Curio · AI 算力 / 半导体 · 2026-12-30

> 今日 2 条头条 + 6 条备选

_今天最值得盯的两条线：Nvidia 一边被传要自己做 frontier 模型、一边 EUV 产能占比从 1% 涨到 6–9%，算力链的定价权在往上游和模型层两头挤；另一头 Meta AI 负责人 Alexandr Wang 的私下录音被曝，把「AI 后人类不工作」的产业叙事撕开一个口子。工程侧，Claude Code 的 Skills/Subagent 生态仍在快速迭代，值得你花周末时间补课。_

---

## 🌟 今日精选

### 1. Jensen Huang 称 Nvidia 将转型为 frontier AI 模型公司，从卖铲子走向自己下场挖矿

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _theanonymousone_

黄仁勋在公开场合表示 Nvidia 现在要成为一家 frontier AI model company，而不再只是算力供应商。这条表态和同期 Nemotron 4 开源权重模型被报「击败 Claude Fable 5.2」、Dory2.0 4B 以 4B 参数对标 Gemma 4 26B 的消息叠在一起，说明 Nvidia 正在把模型层当作新的护城河。对做 Agent 和推理优化的人来说，这意味着未来可选的底座模型会多一个强玩家，但也会更绑定 CUDA 生态。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 黄仁勋公开表态 Nvidia 将成为 frontier AI model company，不再只定位为硬件供应商 | 「frontier model company」是战略宣示还是营销话术，要看 Nemotron 4 是否真能在第三方评测中稳定压过 Claude/Gemini 同级 |
| Nvidia 已开源 Nemotron 系列权重模型，Dory2.0 4B 在 HuggingFace 上以 4B 参数对标 26B/35B 级模型 | Nvidia 做模型是否会与自己的大客户（OpenAI、Anthropic、Google）形成直接竞争，尚无明确边界 |
| Nvidia 同期加入 Frontier Model Forum，与主流前沿实验室同台 | 开源权重策略能否持续，还是会在某个版本后转为闭源 API |
| Nvidia 自 2023 年起已投资 100+ 家 AI 初创，覆盖 AI 实验室到机器人 | 模型层收入能否在财报中被单独披露，目前没有口径 |
| Nvidia 的 AI 芯片已占全球 EUV 产能 6–9%，2023 年仅为 1% |  |

**📖 主编点评**

你如果还在选底座模型做 Agent，别只盯 OpenAI/Anthropic 两家——Nemotron 系列值得进你的评测清单，尤其是 4B 级小模型在本地部署和成本敏感场景。同时注意：Nvidia 下场做模型意味着 CUDA 生态的绑定会更深，做推理优化时要把「换卡成本」算进去。

📺 [打开原文](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda)

---

### 3. Nvidia AI 芯片已吃掉全球 6–9% 的 EUV 产能，2023 年还只有 1%

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _acossta_

Epoch AI 的数据显示，Nvidia 的 AI 芯片对全球 EUV 光刻产能的占用从 2023 年的 1% 涨到现在的 6–9%。同期 TSMC 传出明年要涨价 5–10%，两条消息合起来说明先进制程的产能正在被 AI 需求结构性挤占。对做推理部署的人来说，这不是抽象宏观——它意味着未来 12 个月 GPU 和 HBM 的供给会更紧。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Epoch AI 数据：Nvidia AI 芯片占全球 EUV 产能 6–9%，2023 年为 1% | 6–9% 的统计口径是否包含 HBM 与 CoWoS 封装，Epoch 未在摘要中说明 |
| TSMC 被报道计划 2027 年涨价 5–10% | TSMC 涨价能否顺利传导到终端，取决于 2027 年 AI 资本开支是否持续 |
| AI 需求已把运动控制元件的交期推到 12 个月 | EUV 产能挤占是否会反过来限制非 AI 芯片（手机、PC）的供给，尚无定论 |
| 韩国出现针对 GPU/RAM/SSD 的工厂盗窃案，SK Hynix 内存被窃价值约 12.8 万美元 | 涨价周期会持续几个季度，目前只有「明年」这一个时间锚 |

**📖 主编点评**

如果你在做推理优化或本地部署，现在就该把「硬件成本上行」写进你的方案假设里——别默认明年 GPU 会更便宜。做 side project 的话，优先考虑能跑在消费级卡或云上按需计费的架构，别把预算押在自购高端卡上。

📺 [打开原文](https://epoch.ai/data-insights/nvidia-euv-capacity-share)

---

## 📋 备选阅读

- [TSMC 计划明年涨价 5–10%](https://www.neowin.net/news/tsmcs-reported-2027-price-hike-could-make-your-next-pc-or-phone-cost-more/) —— 和 EUV 产能挤占是同一条线，单独放备选避免头条重复。
  _giuliomagnifico_
- [Moore Threads S180：96GB VRAM，号称 RTX 5080 级性能](https://www.tomshardware.com/pc-components/gpus/moore-threads-s180-graphics-card-touts-rtx-5080-class-performance-with-96gb-of-vram-new-high-end-chinese-gpu-promises-to-do-it-all-for-gaming-and-local-ai) —— 国产 GPU 冲高端，96GB 显存对本地跑大模型有吸引力，但「号称」二字要打折扣。
  _Jeffrey Kampman_
- [免费工具解锁 RTX 40 系被屏蔽的 CUDA 核心，无需刷 VBIOS](https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores) —— nv-uefi-unlocker 让 4080 跑到 4080 Super 的核心数，折腾党可看，稳定性未知。
  _Shane Downing_
- [RTX 3090 编译 Linux 内核比 AMD EPYC 快 49 倍](https://www.tomshardware.com/software/programming/gpu-accelerated-c-compiler-produces-a-linux-kernel-49x-faster-than-an-epyc-cpu-with-only-an-rtx-3090-experimental-effort-yields-impressive-results-but-currently-produces-in-slower-binaries) —— gpucc 实验性编译器，编译快 49 倍但产物慢 7.2 倍，属于「有意思但还不能用」。
  _Bruno Ferreira_
- [日本研究者把 48 层 DRAM 立起来，目标 336GB 显存直贴 GPU](https://www.tomshardware.com/pc-components/dram/researchers-stand-48-dram-dies-on-edge-aim-to-put-336gb-of-memory-directly-atop-a-gpu-rivals-hbm4e-without-tsvs-targets-84gb-and-3-1-tb-s-per-stack-at-less-than-half-the-energy) —— 无 TSV 的 HBM 替代方案，84GB/3.1TB/s，论文阶段但方向值得记。
  _Anton Shilov_
- [韩国成为 RTX 5090 走私中国的新通道，价格炒到 1.2 万美元](https://www.tomshardware.com/pc-components/gpus/south-korea-emerges-as-a-new-route-for-rtx-5090-smuggling-into-china-gpus-reportedly-surface-with-korean-market-warranty-stickers) —— 深圳出现带韩国保修贴的 5090，出口管制的灰色地带在扩大。
  _Kunal Khullar_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
