# Curio · AI 算力 / 半导体 · 2026-12-29

> 今日 1 条头条 + 4 条备选

_今天最重要的信号是 Anthropic 的信任危机：Claude Desktop 被曝内置隐藏遥测组件 Umber Finch，工程师公开讨论 Claude 的致命自主权，加上 HN 上连续多日的高热讨论，说明“安全护栏”正在从技术问题变成产品与品牌问题。另一条线是 AI 算力对供应链的挤压：Nvidia 芯片已占全球 EUV 产能 6-9%，HBM 占其 EUV 曝光 58%，SK hynix 提前量产 HBM4E，运动控制元件交期拉到 12 个月——算力扩张正在向上游传导。_

---

## 🌟 今日精选

### 2. Nvidia AI 芯片已占全球 EUV 产能 6-9%，其中 58% 的 EUV 曝光用于 HBM 内存而非 GPU 裸片

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Shane Downing / Tom's Hardware_

Epoch AI 的估算显示，Nvidia AI 芯片对全球 EUV 光刻产能的占用从 2023 年的 1% 升至 2026 年的 6-9%，并可能在 2027 年 Q2 前达到 9%。更反直觉的是，HBM 内存生产占了 Nvidia 2026 年 AI 芯片 EUV 曝光的约 58%——内存而不是 GPU 裸片，才是 EUV 产能的最大消耗方。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia AI 芯片占全球 EUV 产能比例从 2023 年 1% 升至 2026 年 6-9% | EUV 产能占用是否会成为 AI 芯片扩产的真实瓶颈，取决于 ASML 的产能扩张节奏 |
| Epoch AI 估算 HBM 占 Nvidia 2026 年 AI 芯片 EUV 曝光的约 58% | HBM 占 EUV 曝光 58% 这一比例是否会在 HBM4E 世代继续上升，尚无公开数据 |
| Tom's Hardware 于 12 月 28 日报道该估算 | SK hynix 提前量产 HBM4E 是否会改变 Samsung 与 Micron 的份额格局，需要看 2027 年 Q1 的客户认证 |
| SK hynix 已于 12 月 28 日启动 8-high 32GB HBM4E 量产，早于 Samsung 传闻的 3 月目标 | 运动控制元件 12 个月交期是否会在 2027 年缓解，取决于上游扩产决策 |
| AI 需求已导致运动控制元件（编码器、轴承）交期拉长至 12 个月 |  |

**📖 主编点评**

你在做 AI 产品时，模型推理成本的下行曲线可能被内存供应拖慢。如果 content-curator 未来要跑本地推理或批量评测，应该把 HBM 供应周期纳入部署规划，而不是假设 GPU 算力会一直便宜下去。

📺 [打开原文](https://www.tomshardware.com/tech-industry/semiconductors/nvidia-ai-chips-set-to-account-for-up-to-9-percent-of-all-total-euv-capacity-by-q2-2027-with-more-than-half-dedicated-to-memory-production-report-claims-hbm-production-comes-into-focus-as-ai-demand-continues-to-swell)

---

## 📋 备选阅读

- [SK hynix 提前启动 HBM4E 量产，早于 Samsung 传闻的 3 月目标](https://www.tomshardware.com/pc-components/dram/sk-hynix-starts-hbm4e-mass-production-months-ahead-of-samsungs-reported-march-target-32gb-stacks-use-eight-dram-dies-instead-of-12-as-ai-chipmakers-chase-supply) —— 8-high 32GB HBM4E 提前量产，是 AI 内存供应竞赛的关键节点，但单条信息量不足以撑起头条。
  _Shane Downing / Tom's Hardware_
- [AI 需求把运动控制元件交期拉到 12 个月](https://www.eetimes.com/ai-demand-pushes-lead-times-for-motion-control-components-to-12-months/) —— 芯片设备商在等编码器和轴承，说明 AI 扩张的瓶颈已经传导到最上游的机械部件。
  _Yashasvini Razdan / EE Times_
- [美国数据中心许可 2026 年增长 83% 至 2080 个，近半在弗吉尼亚](https://www.tomshardware.com/tech-industry/data-centers/us-data-center-permits-jumped-83-percent-to-2-080-in-2026-tracker-says-nearly-half-were-in-virginia-where-the-busiest-county-has-paused-votes-on-new-projects) —— MLQ.ai 统计的 2080 个许可与弗吉尼亚暂停投票，是 AI 基建扩张与地方阻力碰撞的量化证据。
  _Shane Downing / Tom's Hardware_
- [华为专利：不用 EUV 的 1.4nm 级芯片互连路径](https://www.tomshardware.com/tech-industry/semiconductors/huaweis-patent-suggests-a-sanctions-swerving-path-to-1-4nm-class-chip-interconnects-without-euv-even-dry-duv-scanners-could-theoretically-do-the-job-though-overlay-limits-and-yields-loom-large) —— 6X 多重曝光 + 浸没式 DUV 的理论路径，制裁规避意味明显，但良率与套刻精度仍是硬伤。
  _Anton Shilov / Tom's Hardware_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
