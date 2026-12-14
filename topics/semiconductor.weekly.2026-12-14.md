# Curio · AI 算力 / 半导体 · 2026-12-14

> 今日 1 条头条 + 5 条备选

_今天最重要的信号有两个：一是 Google 把 Gemini 升级成 Agent 形态，直接对标 Meta Muse 和 Instinct，大厂 Agent 入口战正式开打；二是 Nvidia 内控爆雷、TSMC 抛出 830 倍带宽路线图，算力供应链的叙事从「缺卡」转向「缺可信度」。对你来说，Agent 产品形态和算力成本这两条线，接下来半年会反复出现。_

---

## 🌟 今日精选

### 2. TSMC 路线图：2029 年用 3D 堆叠 SRAM 把 AI 内存带宽拉高 830 倍

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Anton Shilov_

TSMC 在最新 CoWoS 路线图中给出一个激进数字：到 2029 年，通过 3D 堆叠 SRAM、24 层 HBM5E 堆叠和超过 12,000 mm² 的超大 interposer，把 AI 加速器的内存带宽提升 830 倍。这不是单点工艺升级，而是把封装当成新的性能杠杆。对做推理优化的人来说，内存墙的解法正在从算法侧转移到封装侧。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| TSMC 路线图目标为 2029 年实现 830 倍 AI 内存带宽提升 | 830 倍是相对哪个基线计算，官方未在报道中明确 |
| 技术路径包括 3D 堆叠 SRAM 与 24 层 HBM5E 堆叠 | 2029 年时间点是否会被良率与成本拖后，尚无第三方验证 |
| interposer 面积将扩大到 12,000 mm² 以上 | 超大 interposer 的散热与翘曲问题如何解决未披露 |
| CoWoS 封装继续作为核心平台演进 | 该路线图对消费级 GPU 的影响可能要到 2030 年后才显现 |

**📖 主编点评**

你做推理优化时，内存带宽一直是瓶颈。这条路线图说明未来两年内 HBM 仍是硬约束，短期优化重点应放在 KV cache 压缩和批处理调度上，而不是等硬件救场。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/tsmc-targets-830x-ai-memory-bandwidth-leap-by-2029-with-3d-stacked-sram-cowos-roadmap-scales-to-24-hbm5e-stacks-on-massive-interposers-over-12-000-mm2)

---

## 📋 备选阅读

- [Nvidia 因内控重大缺陷推迟季报](https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645) —— WSJ 报道 Nvidia 因内控重大缺陷推迟季报，是本周算力叙事里最硬的负面信号，但属于财务合规问题，与你的工程实践距离较远。
  _recsv-heredoc_
- [美国对背面供电 EDA 工具与工艺配方实施全球出口管制](https://www.tomshardware.com/tech-industry/semiconductors/u-s-imposes-worldwide-export-curbs-on-backside-power-delivery-eda-tools-and-process-node-recipes-rules-hit-intels-overseas-fabs-and-tsmc-a16-customers) —— 管制范围扩到 EDA 工具和工艺配方，影响 Intel 海外厂与 TSMC A16 客户，产业影响大但短期不改变你的工作。
  _Anton Shilov_
- [开源项目 VRAMShare：让 Nvidia 和 AMD GPU 在同一台 Linux 机器上直接共享显存](https://www.tomshardware.com/pc-components/gpus/devs-open-source-program-lets-nvidia-and-amd-gpus-share-vram-directly-in-one-pc-rtx-3080-and-radeon-rx-6800-xt-train-an-ai-model-20-percent-faster-by-skipping-system-ram-using-vramshare) —— 跳过系统内存直接共享显存，实测训练快 20%，对本地跑模型的玩家有实用价值，但需要 Linux 环境。
  _Shane Downing_
- [开源项目把一张 RTX 3090 拆给四台虚拟机，不需要 Nvidia vGPU 授权](https://www.tomshardware.com/pc-components/gpus/open-source-project-splits-one-geforce-rtx-3090-between-four-virtual-machines-without-nvidias-vgpu-license-developers-tests-show-near-passthrough-cuda-speed-but-a-third-less-opengl-performance) —— Open-IOV-RS 用 Rust 重写，四台 VM 共享一张 3090，CUDA 接近直通速度，适合自建小集群的人。
  _Shane Downing_
- [Anthropic CEO Dario Amodei：AI 灭绝人类风险「远低于」10%，但 AI 仍不可预测](https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-ceo-dario-amodei-says-the-risk-of-human-extinction-from-ai-is-actually-much-lower-than-10-percent-but-warns-ai-is-still-unpredictable-claims-rival-tech-leaders-treat-safety-like-a-simple-bug-to-fix-and-calls-for-regulatory-speed-limit) —— 60 Minutes 访谈，Dario 把灭绝风险从 10% 下调，同时批评同行把安全当 bug 修，属于你偏好的名人访谈类。
  _Ben Stockton_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
