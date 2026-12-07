# Curio · AI 算力 / 半导体 · 2026-12-07

> 今日 2 条头条 + 5 条备选

_今天最重要的两个信号：一是 Nvidia 的治理危机已经从八卦升级为财务事件——季报延期、PwC 审计不再可信、内部控制被认定存在 material weakness，同时 Jensen Huang 在国会听证上 138 次「不记得」；二是 TSMC 的 C.C. Wei 当面把 ASML、Lam、Applied Materials 的 CEO 叫到台前，直说「没有多余晶圆」，算力短缺的根因被明确指认为设备产能。这两件事叠起来，意味着未来 6 个月 AI 产业的瓶颈不在模型、在供给与信任。_

---

## 🌟 今日精选

### 1. TSMC 的 C.C. Wei 当面点名 ASML、Lam、Applied Materials 三位 CEO：没有多余晶圆，根因是设备产能

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Anton Shilov / Tom's Hardware_

在一场满座客户的场合，台积电掌门人 C.C. Wei 把 ASML、Lam Research、Applied Materials 的 CEO 一起摆到台面上，说了句「好消息是你们都在，坏消息是我们没有多余晶圆」。这句话把 AI 算力短缺的责任链从「台积电产能不足」重新指向了上游设备交付。过去两年市场一直把瓶颈算在先进封装和 HBM 上，现在台积电自己给出了另一个答案。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| C.C. Wei 在客户与设备商同场的会议上公开表示台积电没有额外晶圆可供 | 设备商能否在 2027 年前把交付周期压回可接受区间，目前没有任何一方给出时间表 |
| 他明确把晶圆供给吃满的根因归为 fab 设备（光刻/沉积/刻蚀）短缺，而非单纯需求过热 | 这是否意味着台积电会推迟部分客户的产能分配，尚未有具体名单 |
| 被点名的三家为 ASML、Lam Research、Applied Materials，均为台积电关键设备供应商 | 市场是否会因此重估设备三巨头的议价能力，属于待观察 |
| 该表态发生在 2026 年 12 月初，属于最新一轮公开喊话 | 「没有多余晶圆」是谈判话术还是硬约束，需要看下季度法说会数字 |

**📖 主编点评**

你如果关注 AI 工程落地，这条比任何模型发布都更影响你未来一年的成本结构——推理算力价格大概率不会降。做 side project 时优先选能跑在消费级 GPU 或 API 按量计费的方案，别把架构押在「明年算力会便宜」上。

📺 [打开原文](https://www.tomshardware.com/tech-industry/semiconductors/remember-his-face-tsmc-leader-puts-ceos-of-asml-lam-research-and-applied-materials-on-the-spot-for-global-compute-shortage-points-out-that-fab-chipmaking-tool-shortages-are-root-cause-of-maxed-out-wafer-supply)

---

### 2. Nvidia 推迟季报，称内部控制存在 material weakness，PwC 审计「不再可靠」

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _WSJ / Hacker News_

Nvidia 把季报往后推，理由是财务报告内部控制存在重大缺陷，并进一步表示 PwC 此前的审计意见不再可信。这不是一次普通的会计调整——它同时牵动审计师关系、10-Q 披露和此前的国会听证风波。同一周内，Jensen Huang 在闭门听证里说了 138 次「我不记得」、122 次「我不知道」。治理问题已经从新闻版面进入财务版面。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 官方宣布推迟季度报告发布 | material weakness 具体涉及哪些科目（收入确认？关联方？）尚未公开 |
| 公司披露财务报告内部控制存在 material weakness | 是否会导致重述（restatement）目前没有官方说法 |
| 公司表示 PwC 的审计意见不再可靠（AFR 与 WSJ 均有报道） | PwC 是否会辞任或扩大审计范围，属于未定 |
| 同期 Huang 在国会闭门听证中大量使用「不记得/不知道」作答，TechCrunch 统计为 138 次与 122 次 | 对 GPU 供货与客户合约的实际影响，短期看不到但中期需警惕 |
| 国会两党均对其提出批评，SNL 也做了讽刺段子 |  |

**📖 主编点评**

如果你在做任何依赖 Nvidia 生态的技术选型或投资判断，把「治理风险」正式加进你的变量表。对个人项目而言，这提醒你：单一供应商依赖是真实风险，推理层留一个 AMD/自研芯片的备选路径不亏。

📺 [打开原文](https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645)

---

## 📋 备选阅读

- [Nvidia 与 SpaceX 合作，把数据中心送上太空](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) —— 568 点，方向够新但细节少，放备选观察其工程可行性。
  _The Next Platform / HN_
- [Nvdriver：面向 Nvidia GPU 的 clean-room 开源 Rust Linux 内核驱动](https://github.com/QuixiAI/nvdriver) —— 955 点，开源驱动是长期议题，但离你的日常工程还有距离。
  _GitHub / HN_
- [开源 Nvidia GPU 驱动将登陆 Windows，解锁 Linux 上的性能与锁定功能](https://www.tomshardware.com/pc-components/gpu-drivers/windows-is-getting-the-open-source-nvidia-gpu-driver-that-unlocks-huge-performance-gains-and-locked-features-in-linux-targets-desktop-and-gaming-use-while-unlocking-software-limitations) —— 对本地跑模型的玩家有意义，但还不是本周主线。
  _Tom's Hardware_
- [SK Hynix 放弃在纽约建 450 亿美元 NAND 工厂的计划](https://www.eetimes.com/why-sk-hynix-shelved-plan-to-build-nand-fab-in-new-york/) —— 存储供给的地缘变量，值得记一笔但今天不展开。
  _EE Times_
- [Intel 将 12/13/14 代 Core 的 Hyper-Threading bug 标为「No Fix」](https://www.tomshardware.com/pc-components/cpus/intel-lists-hyper-threading-bug-as-no-fix-for-12th-13th-and-14th-gen-core-cpus-an-abnormal-thread-delay-can-cause-unexpected-behavior-but-a-bios-update-may-mitigate-it) —— 硬件级 erratum，影响面广但和 AI 主线弱相关。
  _Tom's Hardware_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
