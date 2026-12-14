# Curio · AI 算力 / 半导体 · 2026-12-14

> 今日 1 条头条 + 5 条备选

_今天最重要的信号是 AI 叙事从“模型能力”转向“系统与资本”：Google 把 Gemini 改造成 Agent 形态，Anthropic 的 IPO 后遗症与 Nvidia 的财务/监管麻烦同时发酵。对工程人来说，值得盯的是 agent 运行时与工具链的收敛，而不是又一轮模型跑分。_

---

## 🌟 今日精选

### 2. 美国把出口管制扩到背面供电 EDA 工具与制程配方，台积电 A16 客户被波及

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Anton Shilov_

美国今天把出口管制从设备延伸到 EDA 软件和制程配方，专门针对背面供电（backside power delivery）设计工具。规则同时覆盖 Intel 海外晶圆厂和台积电 A16 的客户。这是第一次把“设计工具链”本身当管制对象，影响面比单一设备禁令更宽。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 管制对象包括背面供电网络设计用 EDA 工具与制程 node recipes | 具体生效日期与过渡期未在报道中明确 |
| 规则为全球性（worldwide），不限于特定国家 | 对已签 A16 订单的客户是否有豁免通道尚不清楚 |
| Intel 海外 fab 与 TSMC A16 客户均在受影响范围内 | 中国 EDA 厂商能否借此窗口补位，目前只是推测 |
| Tom's Hardware 今日发布，作者 Anton Shilov | 是否延伸到其他先进封装技术（如 CoWoS）未知 |

**📖 主编点评**

你做的是软件侧，短期不受直接影响，但这条决定了未来 2-3 年先进制程的供给节奏。如果你在关注推理芯片成本曲线，应该把它记进“算力供给风险”清单——A16 延期会传导到 2028 年的推理单价。

📺 [打开原文](https://www.tomshardware.com/tech-industry/semiconductors/u-s-imposes-worldwide-export-curbs-on-backside-power-delivery-eda-tools-and-process-node-recipes-rules-hit-intels-overseas-fabs-and-tsmc-a16-customers)

---

## 📋 备选阅读

- [TSMC 目标 2029 年用 3D 堆叠 SRAM 实现 830 倍 AI 内存带宽提升](https://www.tomshardware.com/tech-industry/artificial-intelligence/tsmc-targets-830x-ai-memory-bandwidth-leap-by-2029-with-3d-stacked-sram-cowos-roadmap-scales-to-24-hbm5e-stacks-on-massive-interposers-over-12-000-mm2) —— CoWoS 扩到 24 层 HBM5e、interposer 超 12000mm²，是 2029 年推理成本曲线的关键变量，但时间太远。
  _Anton Shilov_
- [开源项目 VRAMShare：让 Nvidia 和 AMD GPU 在同一台 Linux 机器上直接共享显存](https://www.tomshardware.com/pc-components/gpus/devs-open-source-program-lets-nvidia-and-amd-gpus-share-vram-directly-in-one-pc-rtx-3080-and-radeon-rx-6800-xt-train-an-ai-model-20-percent-faster-by-skipping-system-ram-using-vramshare) —— RTX 3080 + RX 6800 XT 跳过系统内存直接共享 VRAM，训练快 20%，对本地跑模型的个人开发者有实操价值。
  _Shane Downing_
- [开源项目把一张 RTX 3090 拆给四台虚拟机，不需要 Nvidia vGPU 授权](https://www.tomshardware.com/pc-components/gpus/open-source-project-splits-one-geforce-rtx-3090-between-four-virtual-machines-without-nvidias-vgpu-license-developers-tests-show-near-passthrough-cuda-speed-but-a-third-less-opengl-performance) —— Open-IOV-RS 用原版驱动实现四 VM 共享 3090，CUDA 接近直通速度，OpenGL 掉三分之一，属于硬件折腾向。
  _Shane Downing_
- [百度被曝用 6144 张禁售 Nvidia B300（伪装为 B30Z）训练 ERNIE-5.5](https://www.tomshardware.com/tech-industry/artificial-intelligence/deleted-github-bug-report-posts-suggest-baidu-trained-ai-models-on-6-144-banned-nvidia-b300-gpus-disguised-b30z-cluster-packs-3x-the-chips-deepseek-used-for-v3) —— 证据来自被删除的 GitHub bug report，768 节点 B30Z 集群规模是 DeepSeek V3 的三倍，但证据链尚不完整。
  _Shane Downing_
- [SMIC 联合创始人：中国芯片制造已落后台积电五到六年](https://www.tomshardware.com/tech-industry/semiconductors/co-founder-of-chinas-leading-chipmaker-says-country-is-now-five-or-six-years-behind-tsmc-collapsing-from-one-year-at-its-best-smic-blames-us-restrictions-on-chipmaking-equipment) —— 谢志峰称差距从最好时的一年扩大到五六年，归因于设备限制，是少见的中国厂商高层直接表态。
  _Shane Downing_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
