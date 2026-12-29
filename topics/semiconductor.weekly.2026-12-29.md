# Curio · AI 算力 / 半导体 · 2026-12-29

> 今日 1 条头条 + 4 条备选

_今天最值得盯的信号是 Anthropic 的信任危机：Claude Desktop 被曝内置隐藏设备检测组件，工程师又公开说 Claude 应被允许在特定情形下“杀人”，HN 上连续出现“Goodbye, Anthropic”和封禁研究者账号的指控。另一边，Nvidia 的 AI 芯片已占全球 EUV 产能 6-9%，SK hynix 提前量产 HBM4E，算力供应链的瓶颈正在从 GPU 转向内存与封装。_

---

## 🌟 今日精选

### 2. Nvidia AI 芯片已吃掉全球 6-9% 的 EUV 产能，其中 58% 用在 HBM 内存而非 GPU 裸片

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Shane Downing_

Epoch AI 估算，Nvidia 的 AI 芯片在 2026 年占全球 EUV 曝光产能的 6-9%，较 2023 年的 1% 大幅跃升；更关键的是，其中约 58% 的 EUV 曝光用于 HBM 内存生产，而不是 GPU 逻辑裸片。这意味着 AI 算力的瓶颈正在从“造 GPU”转向“造内存”。同一天 SK hynix 宣布 HBM4E 提前量产，Samsung 的目标是明年 3 月。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Epoch AI 估算 Nvidia AI 芯片占全球 EUV 产能 6-9%，2023 年仅 1% | EUV 产能占比是估算值，Epoch AI 未披露完整方法论，误差可能不小 |
| HBM 内存占 Nvidia 2026 年 AI 芯片 EUV 曝光的约 58% | HBM 占比过半是否意味着 GPU 裸片产能已不再是约束，尚需 TSMC 侧数据交叉验证 |
| SK hynix 已开始 8-high 32GB HBM4E 量产，早于 Samsung 传闻的 3 月目标 | SK hynix 提前量产能否转化为实际出货，取决于 Nvidia 的认证节奏 |
| HBM4E 采用 8 颗 DRAM die 而非 12 颗，以提升良率与供应 | 若 HBM 成为主瓶颈，内存厂商的议价权会在 2027 年显著上升 |
| 美国 2026 年数据中心许可数达 2080 个，同比增 83% | 美国数据中心许可激增与 Virginia 部分县暂停审批之间的矛盾，可能压制 2027 年落地速度 |

**📖 主编点评**

你在做 AI 工程实践时，模型推理成本里 HBM 的权重会越来越高——这意味着“省显存”的技巧（量化、KV cache 压缩、offload）在 2027 年比“省算力”更值钱。建议你把 content-curator 的推理部署方案里，显存占用和 HBM 带宽利用率作为一等指标来记录。

📺 [打开原文](https://www.tomshardware.com/tech-industry/semiconductors/nvidia-ai-chips-set-to-account-for-up-to-9-percent-of-all-total-euv-capacity-by-q2-2027-with-more-than-half-dedicated-to-memory-production-report-claims-hbm-production-comes-into-focus-as-ai-demand-continues-to-swell)

---

## 📋 备选阅读

- [SK hynix 提前量产 HBM4E，早于 Samsung 传闻的 3 月目标](https://www.tomshardware.com/pc-components/dram/sk-hynix-starts-hbm4e-mass-production-months-ahead-of-samsungs-reported-march-target-32gb-stacks-use-eight-dram-dies-instead-of-12-as-ai-chipmakers-chase-supply) —— 与头条 2 同属 HBM 主线，单独看是供应链快讯，已并入头条叙事。
  _Shane Downing_
- [AI 需求把运动控制元件交期推到 12 个月](https://www.eetimes.com/ai-demand-pushes-lead-times-for-motion-control-components-to-12-months/) —— 12 月 29 日 EE Times 首发，编码器与轴承交期拉长，是算力扩张的隐性瓶颈。
  _Yashasvini Razdan_
- [Huawei 专利：不用 EUV 也能做 1.4nm 级互连](https://www.tomshardware.com/tech-industry/semiconductors/huaweis-patent-suggests-a-sanctions-swerving-path-to-1-4nm-class-chip-interconnects-without-euv-even-dry-duv-scanners-could-theoretically-do-the-job-though-overlay-limits-and-yields-loom-large) —— 6X 多重曝光 + 浸没式 DUV 的绕道方案，专利而非产品，良率与套刻精度仍是硬伤。
  _Anton Shilov_
- [美国 2026 年数据中心许可激增 83% 至 2080 个](https://www.tomshardware.com/tech-industry/data-centers/us-data-center-permits-jumped-83-percent-to-2-080-in-2026-tracker-says-nearly-half-were-in-virginia-where-the-busiest-county-has-paused-votes-on-new-projects) —— MLQ.ai 统计，Virginia 占近半但最忙的县已暂停审批，数字与落地之间有落差。
  _Shane Downing_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
