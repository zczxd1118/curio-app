# Curio · AI 算力 / 半导体 · 2026-12-04

> 今日 1 条头条 + 4 条备选

_今天全网只有一个真正的信号：Jensen Huang 在参议院银行委员会的三小时听证会，把 Nvidia 从「AI 算力唯一供给方」拉进了政治与合规风险区——两党同时质疑其可信度，Warren 直接提到刑事移送。另一条被低估的线是资本端：Cognition 三个月内估值从 480 亿跳到 780 亿、Baseten 半年内估值翻倍到 300 亿，推理层正在成为新的估值高地。_

---

## 🌟 今日精选

### 3. 开源 Rust 写的 Nvidia Linux 驱动 nvdriver：Tesla V100 显存带宽提升 26%，解锁 SR-IOV 与 P2P PCIe

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Tom's Hardware_

GitHub 上的 QuixiAI/nvdriver 是一个 clean-room 实现的开源 Nvidia GPU Linux 内核驱动，用 Rust 编写。实测在 Tesla V100 上带来 26% 的显存带宽提升，并解锁了 SR-IOV vGPU 与 GPU 间 P2P PCIe 通信——这两项在官方驱动里长期被限制在数据中心付费档位。HN 上拿到 950 分。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 驱动为 clean-room 实现，语言是 Rust，托管在 github.com/QuixiAI/nvdriver | 26% 提升是否可复现到 A100/H100 等新卡，目前只有 V100 数据 |
| Tesla V100 上实测显存带宽提升 26% | clean-room 实现的法律风险未明，Nvidia 官方未表态 |
| 解锁 SR-IOV vGPU 支持与 GPU 间 peer-to-peer PCIe 通信 | 生产环境可用性存疑：缺 CUDA 生态兼容性验证 |
| 提供完整遥测能力 | 对个人开发者最实际的价值可能是二手 V100 的性价比重估 |
| HN 讨论热度 950 分，属于本周技术类最高之一 |  |

**📖 主编点评**

这条是典型的「工程细节密度高、但和你的主线项目距离稍远」——所以我放头条但不建议你精读全文。你该拿走的是一个判断：开源驱动正在把原本锁在数据中心档位的虚拟化能力下放，这意味着二手 V100/A100 的本地推理性价比会被重估。如果你以后想做本地跑模型的 side project，现在可以开始盯二手卡价格了。

📺 [打开原文](https://www.tomshardware.com/pc-components/gpus/new-open-source-linux-nvidia-gpu-driver-unlocks-hidden-performance-and-features-26-percent-vram-bandwidth-boost-on-tesla-v100-cards-unlocks-sr-iov-vgpu-and-peer-to-peer-pcie-driver-written-in-rust)

---

## 📋 备选阅读

- [Nvidia partners with SpaceX to launch datacenters into space](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) —— 12 月 2 日发布，算力基础设施的极端形态，短期无工程价值但方向信号强，备选。
  _The Next Platform_
- [Tencent, Alibaba, ByteDance shift Nvidia budget to domestic chips after US curbs](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) —— 三大厂把 Nvidia 预算转向国产芯片，是听证会之外更实的一条线，但细节少，等后续数据。
  _Reuters_
- [Nvidia debuts new AI models at GTC Washington, including Nemotron 4 Super and Jev-like decision model](https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-debuts-new-ai-models-at-gtc-washington-including-nemotron-4-super-and-jev-like-decision-model-own-your-own-intelligence-company-says-in-the-wake-of-heightened-export-controls) —— Nvidia 在出口管制收紧后推开放权重模型，Nemotron 4 Super 值得关注，但发布信息偏薄。
  _Tom's Hardware_
- [Cloudflare accelerates full shift to post-quantum encryption, TLS certs to be replaced in 2027](https://www.tomshardware.com/tech-industry/cyber-security/cloudflare-accelerates-full-shift-to-post-quantum-encryption-amid-ai-driven-cracking-fears-tls-certificates-to-be-replaced-with-quantum-safe-merkle-tree-certificates-in-2027) —— 2027 年换 Merkle Tree 证书，时间表明确，对做部署的人有实际影响，但离你当前项目远。
  _Tom's Hardware_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
