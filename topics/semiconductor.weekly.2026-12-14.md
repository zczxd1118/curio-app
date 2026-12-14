# Curio · AI 算力 / 半导体 · 2026-12-14

> 今日 1 条头条 + 5 条备选

_今天最重要的信号是 Gemini 正式 Agent 化，以及 Nvidia 内控问题引发的连锁反应。前者意味着大厂 Agent 产品进入正面竞争，后者让 AI 算力叙事从「缺卡」转向「缺信任」。另外，TSMC 的 830 倍带宽路线图和 DeepSeek 2500 亿美元 IPO 传闻，分别代表硬件与资本两端的新变量。_

---

## 🌟 今日精选

### 2. TSMC 路线图：2029 年用 3D 堆叠 SRAM 把 AI 内存带宽提升 830 倍

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Anton Shilov_

TSMC 公布 CoWoS 路线图，计划到 2029 年通过 3D 堆叠 SRAM、24 层 HBM5E 和超过 12,000 mm² 的超大中介层，把 AI 加速器的内存带宽提升 830 倍。这是对「内存墙」最激进的一次公开回应。带宽而不是算力，正在成为下一代 AI 芯片的主战场。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| TSMC 目标 2029 年实现 830 倍 AI 内存带宽提升 | 830 倍是理论峰值还是可持续带宽，TSMC 未给出测试条件 |
| 方案包括 3D 堆叠 SRAM 和 24 层 HBM5E 堆叠 | 12,000 mm² 中介层的良率和成本能否量产，尚无数据 |
| CoWoS 中介层面积将超过 12,000 mm² | 2029 年时间点是否会被客户需求提前或推迟，不确定 |
| 采用先进 HBM base die 和垂直集成内存 | HBM5E 的供应是否跟得上，取决于 SK 海力士和三星的进度 |
| 路线图由 Tom's Hardware 在 12 月 14 日报道 |  |

**📖 主编点评**

你做推理优化时，内存带宽一直是比 FLOPs 更硬的约束。这条路线图说明未来三年「省带宽」的工程技巧（量化、KV cache 压缩、分层存储）仍然值钱。可以把它当作你写 RAG 或本地推理项目时的背景论据。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/tsmc-targets-830x-ai-memory-bandwidth-leap-by-2029-with-3d-stacked-sram-cowos-roadmap-scales-to-24-hbm5e-stacks-on-massive-interposers-over-12-000-mm2)

---

## 📋 备选阅读

- [Nvidia 因内控重大缺陷推迟季报](https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645) —— WSJ 报道 Nvidia 因内控重大缺陷推迟季报，这是比芯片出口管制更根本的信任问题，值得盯后续。
  _recsv-heredoc_
- [美国对背面供电 EDA 工具和制程配方实施全球出口管制](https://www.tomshardware.com/tech-industry/semiconductors/u-s-imposes-worldwide-export-curbs-on-backside-power-delivery-eda-tools-and-process-node-recipes-rules-hit-intels-overseas-fabs-and-tsmc-a16-customers) —— 管制范围从设备扩到 EDA 工具和制程配方，直接影响 Intel 海外厂和 TSMC A16 客户，是今天最硬的政策变化。
  _Anton Shilov_
- [开源项目 VRAMShare 让 Nvidia 和 AMD GPU 直接共享显存](https://www.tomshardware.com/pc-components/gpus/devs-open-source-program-lets-nvidia-and-amd-gpus-share-vram-directly-in-one-pc-rtx-3080-and-radeon-rx-6800-xt-train-an-ai-model-20-percent-faster-by-skipping-system-ram-using-vramshare) —— 跳过系统内存直接共享 VRAM，训练快 20%，对本地跑模型的玩家是实用工具。
  _Shane Downing_
- [百度被曝用 6,144 张禁售 Nvidia B300 训练模型](https://www.tomshardware.com/tech-industry/artificial-intelligence/deleted-github-bug-report-posts-suggest-baidu-trained-ai-models-on-6-144-banned-nvidia-b300-gpus-disguised-b30z-cluster-packs-3x-the-chips-deepseek-used-for-v3) —— 已删除的 GitHub bug 报告显示百度用伪装成 B30Z 的 B300 集群训练 ERNIE-5.5，芯片走私问题比想象的大。
  _Shane Downing_
- [德州三分之二规划中的数据中心还没有客户](https://www.tomshardware.com/tech-industry/data-centers/two-thirds-of-planned-texas-data-centers-dont-have-customers-yet-as-phantom-ai-projects-increase-power-requests-risk-driving-homeowners-utility-prices-much-higher) —— ERCOT 审计显示 429 个大型负载申请里只有 143 个有真实客户，AI 数据中心泡沫有了第一个硬数据。
  _Jowi Morales_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
