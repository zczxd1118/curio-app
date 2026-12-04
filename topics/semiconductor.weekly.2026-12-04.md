# Curio · AI 算力 / 半导体 · 2026-12-04

> 今日 1 条头条 + 5 条备选

_今天最重的信号只有一个：Jensen Huang 在参议院银行委员会被两党轮番质询，Warren 直接说他在国会作伪证、应被移交司法部，Trump 却公开支持国会调查——Nvidia 的政治护城河第一次出现裂缝。第二个信号是资本端仍在加速：Baseten 半年内估值翻倍到 300 亿美元，Cognition 三个月从 480 亿冲到 780 亿，Anthropic IPO 已跌破 83 美元发行价。产业基本面和政治风险正在分叉。_

---

## 🌟 今日精选

### 3. Rust 写的开源 Nvidia Linux 驱动 nvdriver：V100 显存带宽提升 26%，解锁 SR-IOV 与 P2P

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Tom's Hardware_

一个 clean-room 实现的开源 Nvidia Linux 内核驱动 nvdriver 出现在 GitHub，用 Rust 写成。实测在 Tesla V100 上带来 26% 的显存带宽提升，并解锁了官方驱动长期不开放给消费级/旧卡的 SR-IOV vGPU 和 PCIe peer-to-peer。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| nvdriver 为 clean-room 开源实现，代码托管在 github.com/QuixiAI/nvdriver | 26% 带宽提升的具体测试条件（负载类型、驱动版本对比）尚未公开，可能不适用于所有工作负载 |
| 驱动使用 Rust 编写，面向 Linux 内核 | clean-room 实现的法律风险未明，Nvidia 官方态度未知 |
| Tesla V100 上实测显存带宽提升 26% | 对 H100/B200 等新卡的支持程度未披露，目前证据集中在 V100 |
| 解锁 SR-IOV vGPU 支持与 PCIe peer-to-peer 通信 | 生产环境稳定性未经大规模验证，不建议直接上生产 |
| 提供完整遥测能力 |  |

**📖 主编点评**

这条对你是硬件+软件交叉的甜点区：电子信息背景 + AI 工程实践。V100 是二手市场最便宜的 32GB 显存卡，26% 带宽提升意味着本地跑 7B-13B 模型的性价比又上一档。周末可以拿一台带 V100 的机器试装，重点验证两件事：SR-IOV 能不能真的切出多个 vGPU 给不同容器，以及 P2P 对多卡张量并行的实际收益。这类一手实测写出来就是简历素材。

📺 [打开原文](https://www.tomshardware.com/pc-components/gpus/new-open-source-linux-nvidia-gpu-driver-unlocks-hidden-performance-and-features-26-percent-vram-bandwidth-boost-on-tesla-v100-cards-unlocks-sr-iov-vgpu-and-peer-to-peer-pcie-driver-written-in-rust)

---

## 📋 备选阅读

- [Nvidia 与 SpaceX 合作，把数据中心送上太空](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) —— 556 分，但细节太少、时间表不明，更像 PR 而非可评估的工程计划，放备选观察后续。
  _The Next Platform_
- [腾讯、阿里、字节在美管制后把 Nvidia 预算转向国产芯片](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) —— 中国三家最大买家的采购转向是结构性信号，但 HN 只有 22 分、原文细节有限，值得知道不必深读。
  _Reuters_
- [四起联邦案件追出 9.74 亿美元 Nvidia 芯片与服务器流向中国](https://ailately.com/articles/chip-smuggling-route-to-china) —— 给今天听证会提供事实底座的具体数字，但单一来源、未经交叉验证，等主流媒体跟进再升级。
  _Hacker News_
- [Nvidia 据报 Q4 游戏 GPU 供应再砍 20-30%](https://videocardz.com/newz/nvidia-reportedly-cuts-gaming-gpu-supply-by-another-20-30-for-q4) —— 对想攒机器跑本地模型的人是实际影响，但属传闻级别，且与 AI 主线关系较弱。
  _VideoCardz_
- [AMD CTO：内存涨价会让更多内存流向服务器，客户端收入将下滑](https://www.tomshardware.com/pc-components/cpus/amd-cto-says-high-ram-prices-will-free-up-for-memory-for-servers-as-desktop-pc-market-declines-warns-of-decline-across-its-entire-set-of-skus-due-to-memory-shortage) —— 内存短缺正在重塑 PC 与服务器的资源分配，对自建推理机器的人是成本预警。
  _Tom's Hardware_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
