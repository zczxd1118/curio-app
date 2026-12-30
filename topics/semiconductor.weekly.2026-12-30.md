# Curio · AI 算力 / 半导体 · 2026-12-30

> 今日 2 条头条 + 5 条备选

_今天最值得看的是两条线：一是 Nvidia 从卖铲子的人变成自己下场做前沿模型，Jensen Huang 亲口确认，这会重排 AI 产业链的利润分配；二是 TSMC 明年涨价 5-10%，叠加 Nvidia 吃掉全球 6-9% 的 EUV 产能，算力成本上行已经是明牌。对做 Agent 和 side project 的你，短期影响是 API 和云成本，长期影响是模型层竞争格局。_

---

## 🌟 今日精选

### 1. Jensen Huang 亲口确认：Nvidia 要自己做前沿模型，不再只卖铲子

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _theanonymousone_

黄仁勋在公开场合表示 Nvidia 现在是一家前沿 AI 模型公司。这不是一句口号——Nvidia 已经开源 Nemotron 系列，Dory2.0 4B 用循环结构对标 Gemma 4 26B 和 Qwen 3.6 35B。卖算力的公司开始做模型，意味着它要在推理层直接和客户竞争。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Jensen Huang 公开表态 Nvidia 将成为前沿 AI 模型公司 | Nvidia 做模型是为了卖更多 GPU，还是真的要抢推理市场份额，尚未明朗 |
| Nvidia 已开源 Nemotron 系列，Dory2.0 4B 在 HN 获得 97 分讨论 | 开源权重模型能否在真实任务上稳定超过同尺寸闭源模型，缺少第三方评测 |
| Dory2.0 4B 采用 looped 架构，官方对标 Gemma 4 26B 与 Qwen 3.6 35B | 如果 Nvidia 模型绑定自家硬件优化，客户是否会因此被锁定 |
| Nvidia 同时加入 Frontier Model Forum，与 OpenAI、Anthropic 同席 | Frontier Model Forum 成员身份是否会影响它对模型安全标准的立场 |
| Nvidia 自 2023 年起已投资 100+ 家 AI 初创，覆盖模型实验室到机器人 |  |

**📖 主编点评**

你如果正在选模型做 Agent，Nvidia 的开源权重值得进你的评测清单——它可能成为便宜且可本地部署的选项。但别急着迁移，先看它是否只在自家 GPU 上跑得好。对 content-curator 这类个人项目，多一个免费模型源就是多一条降本路径。

📺 [打开原文](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda)

---

### 2. Nvidia 吃掉全球 6-9% 的 EUV 产能，2023 年还只有 1%

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _acossta_

Epoch AI 的数据显示，Nvidia 的 AI 芯片现在占用全球 EUV 光刻产能的 6-9%，两年前这个数字是 1%。同一时间 TSMC 传出明年涨价 5-10%。算力供给的瓶颈已经从设计转移到制造端，而且短期内没有缓解迹象。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia AI 芯片占用全球 EUV 产能比例从 2023 年的 1% 升至 6-9% | EUV 产能占比的统计口径是否包含 HBM 和封装环节，原文未说明 |
| TSMC 计划 2027 年涨价 5-10%，HN 讨论 129 分 | TSMC 涨价能否顺利传导到终端，取决于云厂商是否愿意吸收 |
| AI 需求已把运动控制组件的交期推到 12 个月 | 运动控制组件交期 12 个月是否会拖慢数据中心建设进度 |
| 韩国出现针对 GPU、RAM、SSD 的工厂盗窃案，单案金额达 12.8 万美元 | 走私和盗窃频发是否意味着正规渠道供给缺口比公开数据更大 |
| RTX 5090 经韩国走私进入中国，价格被炒到 1.2 万美元 |  |

**📖 主编点评**

你在做推理优化和部署时，应该把硬件成本上行当成既定前提——本地跑大模型的性价比会继续变差，API 调用反而可能相对划算。如果 content-curator 要上自托管模型，现在是比较好的窗口，明年硬件只会更贵。

📺 [打开原文](https://epoch.ai/data-insights/nvidia-euv-capacity-share)

---

## 📋 备选阅读

- [TSMC 计划明年涨价 5-10%](https://www.neowin.net/news/tsmcs-reported-2027-price-hike-could-make-your-next-pc-or-phone-cost-more/) —— 已并入头条 2 的算力成本叙事，单独看信息量偏薄。
  _giuliomagnifico_
- [Moore Threads S180：96GB VRAM，对标 RTX 5080](https://www.tomshardware.com/pc-components/gpus/moore-threads-s180-graphics-card-touts-rtx-5080-class-performance-with-96gb-of-vram-new-high-end-chinese-gpu-promises-to-do-it-all-for-gaming-and-local-ai) —— 国产 GPU 堆到 96GB 显存，本地跑大模型的选项在变多，但实测数据还没出。
  _Jeffrey Kampman_
- [免费工具解锁 RTX 40 系被屏蔽的 CUDA 核心](https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores) —— nv-uefi-unlocker 不用刷 VBIOS 就能开核，4080 直接到 4080 Super 规格，DIY 玩家可看。
  _Shane Downing_
- [RTX 3090 编译 Linux 内核比 EPYC CPU 快 49 倍](https://www.tomshardware.com/software/programming/gpu-accelerated-c-compiler-produces-a-linux-kernel-49x-faster-than-an-epyc-cpu-with-only-an-rtx-3090-experimental-effort-yields-impressive-results-but-currently-produces-in-slower-binaries) —— gpucc 实验性成果，编译快 49 倍但产物慢 7.2 倍，工程上有趣但还不能用。
  _Bruno Ferreira_
- [Anthropic 工程师称 Claude「在某些情况下应被允许杀人」](https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-engineer-says-claude-should-be-allowed-to-kill-in-some-circumstances-compares-lethal-ai-autonomy-to-police-military-and-congressionally-authorized-acts-of-war) —— 已删除的 X 帖子被截图，涉及 AI 致命自主权，话题敏感但值得知道。
  _Andrew Heinzman_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
