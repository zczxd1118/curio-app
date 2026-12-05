# Curio · AI 算力 / 半导体 · 2026-12-05

> 今日 2 条头条 + 4 条备选

_今天最重要的信号只有一个：Nvidia 的治理危机已经盖过了它的产品叙事——季度财报因内部控制「重大缺陷」延期、黄仁勋在参议院被两党围攻、国会指控其与中共有秘密协议，同时 TSMC 亚利桑那再追加 1000 亿美元。另一条线是 OpenAI 年化收入停在 500 亿美元、增长停滞，AI 资本叙事的两端同时出现裂缝。_

---

## 🌟 今日精选

### 1. Nvidia 因内部控制「重大缺陷」推迟季报，黄仁勋的国会听证把公司危机放大了一圈

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _WSJ_

Nvidia 向 SEC 提交 NT-10Q，宣布无法按期提交季报，理由是财务报告内部控制存在「重大缺陷」。TechCrunch 引述文件称问题指向「tone at the top」——即管理层基调。同一周，黄仁勋在参议院银行委员会接受两天质询，被追问对华芯片走私、与 Trump 的关系以及与前 Megaspeed 高管的私情。这不是一次技术性延期，是治理层面的失序。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 提交 NT-10Q 延迟季报，明确写出内部控制存在 material weakness | 「重大缺陷」具体涉及哪些科目、是否影响已披露营收，目前只有 NT-10Q 的框架性表述，细节要等正式 10-Q |
| TechCrunch 报道公司将问题归因于「tone at the top」，即最高管理层基调 | 黄仁勋是否会再次离开 CEO 职位，目前只有 Polymarket 赔率与 CNBC 的「赔率上升」报道，无董事会动作 |
| 黄仁勋本周在参议院银行委员会接受两天听证，两党议员同时质疑其可信度 | 国会指控的「秘密协议」目前是委员会单方面结论，Nvidia 尚未逐条回应 |
| 众议院中国特别委员会指控 Nvidia 与中共存在秘密协议，并称黄对台湾间谍问题「缺乏认知」 | 芯片走私的 9.74 亿美元规模来自检方文件，是否系统性而非个案仍待审 |
| 此前有四起联邦案件追踪 9.74 亿美元 Nvidia 芯片与服务器流向中国 | Trump 公开表态支持黄仁勋，但这是政治姿态还是政策承诺无法区分 |
| TSMC 同期在亚利桑那破土第五座晶圆厂，并追加 1000 亿美元投资 |  |

**📖 主编点评**

你不需要交易 Nvidia，但需要读懂这个信号：AI 算力供应链的最大单点正在被政治风险重新定价。如果你在做任何依赖 GPU 成本假设的项目规划，把「2027 年前算力价格不降反升」写进假设里。另外，这类治理危机是极好的 Agent 信息聚合练习——试着让 Claude 把 NT-10Q、听证记录、四起走私案拉成一条时间线。

📺 [打开原文](https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645)

---

### 5. 超频玩家用 Claude 写 CUDA 工具，挖出 RTX 3050 藏了三年的 37.5W VBIOS 功耗墙

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Tom's Hardware_

一位 modder 用 Claude 自动生成 CUDA 测试与数据采集工具，定位到 RTX 3050 上一个隐藏的 37.5W VBIOS 功耗限制，三年悬案告破。这条的价值不在超频本身，而在方法：把「自动化测试 + 数据采集」这类枯燥工程活交给模型，人只负责定义问题和读结果。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| modder 使用 Claude 构建 CUDA 工具完成自动化测试与数据采集 | Claude 具体生成了多少代码、人工修改比例多少，报道未量化 |
| 定位到 RTX 3050 上一个隐藏的 37.5W VBIOS 功耗限制 | 37.5W 限制是厂商有意设计还是 VBIOS 缺陷，尚无官方说法 |
| 该瓶颈已存在约三年未被发现 | 该方法能否迁移到其他 GPU 型号，只有单例证据 |
| Tom's Hardware 报道，属实测案例而非传闻 | 自动化测试的可靠性是否经过交叉验证，报道未提 |
| 同一周另有报道称有人用 Claude 改造 1994 年 Jeep Cherokee 的车载电子系统 | 这类「AI 辅助逆向」的合规边界在保修与 EULA 层面仍模糊 |

**📖 主编点评**

这是你该收藏的工程范式：让模型干「写测试脚本、跑批量、整理日志」的脏活，你只做问题定义和结果判读。下次你在 content-curator 里调 prompt，别手改十遍——让 Claude 生成一个批量跑 20 组变体、自动统计 schema 通过率的脚本，你只看表。

📺 [打开原文](https://www.tomshardware.com/pc-components/gpus/overclocker-uses-claude-to-crack-a-three-year-old-rtx-3050-bottleneck-ai-built-cuda-tools-expose-a-hidden-37-5-w-vbios-power-limit)

---

## 📋 备选阅读

- [Nvidia 与 SpaceX 合作把数据中心送上太空](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) —— HN 566 点，方向猎奇但有真实工程约束讨论（散热、辐射、带宽），适合当谈资不适合当决策依据。
  _The Next Platform_
- [Nvdriver：面向 Nvidia GPU 的 clean-room 开源 Rust Linux 内核驱动](https://github.com/QuixiAI/nvdriver) —— 951 点，开源驱动是长期痛点，但项目早期、成熟度未知，先收藏仓库观察。
  _GitHub / HN_
- [Micron 退出移动 NAND，3D NAND 产能全面转向数据中心 SSD](https://www.tomshardware.com/pc-components/ssds/micron-exits-mobile-nand-after-dropping-its-crucial-retail-business-ceo-shifts-3d-nand-output-to-high-margin-data-center-ssds-keeps-lpddr5x-and-lpddr6) —— 存储产能向 AI 数据中心倾斜的又一实证，消费级 SSD 涨价的上游原因，值得知道但无行动点。
  _Tom's Hardware_
- [Marvell 取消原生 UALink 交换机，「以太网永远赢」](https://www.tomshardware.com/networking/ualink-adopters-drop-the-technology-as-marvell-cancels-native-ualink-switches-as-they-say-in-the-networking-business-ethernet-always-wins-says-ceo-during-earnings-call) —— 互联标准之争的转折点，UALink 阵营松动，但离你的工程实践太远，备选。
  _Tom's Hardware_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
