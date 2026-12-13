# Curio · AI 算力 / 半导体 · 2026-12-13

> 今日 1 条头条 + 4 条备选

_今天最值得盯的两条线：一是 Nvidia 从卖芯片转向「只租不卖」以堵走私，商业模式被合规倒逼重构；二是 DeepSeek 传 2500 亿美元估值、2 月前递表 IPO，中国大模型第一次要接受公开市场定价。另外 Claude Code 的实战产出开始出现可量化的极端案例（25 天写完 20 万行代码的游戏），值得你当作 side project 的参照系。_

---

## 🌟 今日精选

### 1. Nvidia 改卖为租：先进 AI 芯片只租给区域云厂商，从 Vera Rubin 起保留全生命周期所有权

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Tom's Hardware_

黄仁勋给出的理由很直接——芯片一旦卖出去就可能被转手到中国，那就干脆不卖。新模式是 Nvidia 保留芯片所有权、租给区域云服务商，把合规做成产品的一部分。这不只是反走私手段，而是把 GPU 从一次性硬件生意改造成带持续收入的资产运营，毛利结构和资产负债表都会跟着变。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 将对区域云厂商采用租赁而非销售模式，首批覆盖 Vera Rubin 世代 | 租赁模式能否真正堵住走私，取决于区域云厂商的转租与算力二次分销是否可审计 |
| Nvidia 在芯片整个有效寿命内保留所有权，以阻止转售至中国 | 对 Nvidia 收入确认节奏的影响尚不明朗——租赁收入摊销会拉长回款周期 |
| 该模式被官方定位为「端到端合规」的商业模式，而非单纯法律应对 | 是否会被 AMD、华为等竞争者拿来打「客户失去资产所有权」的价格战 |
| 背景是四起联邦案件已追踪到约 9.74 亿美元 Nvidia 芯片与服务器流向中国 | 中小云厂商的融资能力能否支撑租赁押金，可能反而加速算力向头部集中 |

**📖 主编点评**

你如果关注 AI 基础设施的成本结构，这条是本周最该读的：算力正在从「买卡」变成「租算力+租合规」。做 Agent 产品时把推理成本按「可迁移的云租赁价」建模，比按自购 GPU 摊销更贴近明年的真实账单。

📺 [打开原文](https://www.tomshardware.com/tech-industry/big-tech/nvidia-to-tackle-chip-smuggling-by-leasing-advanced-ai-chips-to-regional-cloud-providers-rather-than-selling-them-end-to-end-compliance-business-model-means-nvidia-will-retain-ownership-of-chips-for-entire-useful-lifespan-starting-with-vera-rubin)

---

## 📋 备选阅读

- [SMIC 联合创始人：中国芯片制造已落后 TSMC 五到六年](https://www.tomshardware.com/tech-industry/semiconductors/co-founder-of-chinas-leading-chipmaker-says-country-is-now-five-or-six-years-behind-tsmc-collapsing-from-one-year-at-its-best-smic-blames-us-restrictions-on-chipmaking-equipment) —— 谢志峰承认差距从最好时的 1 年拉大到 5-6 年，归因设备限制。是理解国产替代真实进度的硬数据点，但属行业共识范畴，未上头条。
  _Tom's Hardware_
- [华为将在 ISSCC 2027 详解 64 通道 4096-bit 定制 HBM](https://www.tomshardware.com/pc-components/dram/huawei-to-detail-new-64-channel-4-096-bit-custom-hbm-at-trade-show-5-layer-hybrid-bonded-design-doubles-hbm4-width-to-bypass-chinas-process-limits) —— 5 层混合键合、把 HBM4 位宽翻倍来绕过制程限制。技术路线有意思，但细节要等 ISSCC 论文，现在只有预告。
  _Tom's Hardware_
- [百度被指用 6144 张禁售 Nvidia B300 训练模型，伪装成 B30Z 集群](https://www.tomshardware.com/tech-industry/artificial-intelligence/deleted-github-bug-report-posts-suggest-baidu-trained-ai-models-on-6-144-banned-nvidia-b300-gpus-disguised-b30z-cluster-packs-3x-the-chips-deepseek-used-for-v3) —— 依据是已删除的 GitHub issue，证据链偏弱，但 6144 张卡是 DeepSeek V3 用量的 3 倍这个数字值得记。
  _Tom's Hardware_
- [德州三分之二规划中的数据中心尚无客户，「幽灵 AI 项目」推高电价](https://www.tomshardware.com/tech-industry/data-centers/two-thirds-of-planned-texas-data-centers-dont-have-customers-yet-as-phantom-ai-projects-increase) —— ERCOT 审计：429 个大负荷申请里只有 143 个有真实客户。是 AI 基建泡沫最硬的一个反证数字。
  _Tom's Hardware_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
