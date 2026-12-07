# Curio · AI 算力 / 半导体 · 2026-12-07

> 今日 2 条头条 + 6 条备选

_今天最重要的信号有两个：一是 Nvidia 的治理危机从"人事八卦"升级成财务问题——延迟季报、称 PwC 审计不再可靠、披露内控重大缺陷，这比黄仁勋复任本身严重得多；二是 TSMC 的 C.C. Wei 当面把全球算力短缺的锅甩给 ASML、Lam、AMAT 的设备供给，说明瓶颈已从晶圆需求转到设备产能。AI 应用侧则是另一条线：vibe coding 创业公司 Anything 在估值 1 亿美元一年后关停产品，泡沫开始出清。_

---

## 🌟 今日精选

### 1. Nvidia 延迟季报并称 PwC 审计"不再可靠"，披露内控重大缺陷——比黄仁勋复任严重得多

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _recsv-heredoc_

Nvidia 推迟发布季报，理由是财务报告内部控制存在"重大缺陷"（material weakness），同时表示 PwC 此前的审计意见已不可依赖。这条与 11 月底以来的黄仁勋复任、国会听证、出口走私案串在一起，性质从治理争议变成了财务可信度问题。一家市值级别如此的公司主动说审计不可靠，是极少见的动作。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 推迟发布季度报告，官方理由是内部控制存在 material weakness | 内控缺陷的具体范围尚未披露，可能涉及收入确认或关联方交易 |
| 公司称 PwC 此前出具的审计意见"不再可靠"，需重新评估 | 是否触发 SEC 正式调查、是否导致财报重述，目前无公开信息 |
| 同期已向 SEC 提交 NT 10-Q（延迟申报通知） | 黄仁勋复任与内控问题之间是否存在因果关系，尚无证据 |
| 此前国会听证中黄仁勋对 138 个问题答"不记得"、122 个答"不知道" | 对 AI 算力供应链的短期交付影响不明，客户订单是否受扰动待观察 |
| 11 月 23 日董事会宣布复任黄仁勋为 CEO，引发两党批评 |  |

**📖 主编点评**

如果你在做任何与算力成本相关的项目规划，别把"Nvidia 供货稳定"当默认前提。更实际的动作是：把推理成本预算按 20-30% 上浮做压力测试，同时认真评估国产卡和 AMD 路线的迁移成本——这类事件一旦演变成财报重述，采购节奏会被打乱。

📺 [打开原文](https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645)

---

### 2. TSMC 的 C.C. Wei 当面点名 ASML、Lam、AMAT：全球算力短缺的根因是设备供给，不是晶圆需求

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Anton Shilov_

在一场客户与设备商 CEO 同席的场合，台积电掌门人 C.C. Wei 直接说"好消息是你们都在这里，坏消息是我们没有多余的晶圆"，并把矛头指向 ASML、Lam Research、Applied Materials 的芯片制造设备短缺。这是把 AI 算力瓶颈的归因从"需求太旺"改写为"上游设备产能不足"，等于公开给三家设备商施压。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| C.C. Wei 在客户与设备商 CEO 同场的会议上公开表示台积电没有多余晶圆产能 | 设备交期具体拉长到多少个月，未公开量化 |
| 明确把根因指向 fab 设备短缺，点名 ASML、Lam Research、Applied Materials | 三家设备商是否会因此加速扩产或调整分配优先级，尚无表态 |
| 会议现场同时有台积电客户与设备商 CEO 出席，属公开施压 | 短缺持续时间不明，可能贯穿 2027 全年 |
| 此前 SK Hynix 已取消纽约 450 亿美元 NAND 厂计划，存储扩产同步受阻 | 对消费级 GPU 与游戏卡的挤出效应有多大，待观察（Nvidia 已传 Q4 游戏 GPU 供应再砍 20-30%） |

**📖 主编点评**

这条对你最直接的含义是：未来一年内，任何依赖 GPU 的个人项目（本地推理、微调、跑大模型）成本都不会降。与其等降价，不如现在就把工作流设计成"小模型 + 云端按需"的混合形态，把本地卡留给开发和调试，别指望靠一张消费卡扛生产负载。

---

## 📋 备选阅读

- [Nvidia 与 SpaceX 合作，把数据中心送上太空](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) —— 轨道数据中心从概念进入合作落地，散热和供电逻辑完全不同于地面机房，值得知道但离你太远。
  _jonbaer_
- [nvdriver：面向 Nvidia GPU 的 clean-room 开源 Rust Linux 内核驱动](https://github.com/QuixiAI/nvdriver) —— 955 分，clean-room 实现意味着不碰 Nvidia 专有代码，对想理解 GPU 驱动栈的人是少见的可读样本。
  _rreyes1979_
- [开源 Nvidia GPU 驱动将移植到 Windows，目标桌面与游戏场景](https://www.tomshardware.com/pc-components/gpu-drivers/windows-is-getting-the-open-source-nvidia-gpu-driver-that-unlocks-huge-performance-gains-and-locked-features-in-linux-targets-desktop-and-gaming-use-while-unlocking-software-limitations) —— Linux 侧开源驱动的 Windows 分支，若能解锁被锁功能，对本地推理玩家是实质利好。
  _Jhet Borja_
- [Intel 把 12/13/14 代 Core 的超线程 bug 标为"No Fix"](https://www.tomshardware.com/pc-components/cpus/intel-lists-hyper-threading-bug-as-no-fix-for-12th-13th-and-14th-gen-core-cpus-an-abnormal-thread-delay-can-cause-unexpected-behavior-but-a-bios-update-may-mitigate-it) —— 线程延迟异常被官方放弃修复，只留 BIOS 缓解——如果你用这几代 U 跑长任务，值得查一下自己的型号。
  _Shane Downing_
- [开发者让 Claude 操控 100 美元无传感器无人机，无平面图找隐藏图像](https://www.tomshardware.com/tech-industry/artificial-intelligence/dev-let-claude-fly-a-usd100-sensorless-drone-with-no-floor-plan-to-find-a-hidden-picture-5-6-second-ai-thinking-time-slows-each-step-to-9-seconds) —— 把 LLM 思考延迟（5-6 秒拉到 9 秒）当控制回路瓶颈来测，是少见的"Agent 进物理世界"工程记录。
  _Shane Downing_
- [日本研究者用 AI 在 14 次实验内筛出 60TB+ 硬盘的新材料](https://www.tomshardware.com/pc-components/hdds/japanese-researchers-use-ai-to-discover-new-materials-for-60tb-hard-drives-in-just-14-experiments-machine-learning-sifts-480-combinations-for-over-3-tbit-in2-magnetic-media) —— 从 480 种组合里 14 次实验收敛，是 AI for Science 里"省实验次数"这条最实的价值证明。
  _Anton Shilov_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
