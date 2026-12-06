# Curio · AI 算力 / 半导体 · 2026-12-06

> 今日 2 条头条 + 5 条备选

_今天最重要的信号有两个：一是 Nvidia 的治理危机已经从八卦升级成财务事件——延迟季报、承认内控存在 material weakness、PwC 审计不再可靠，Jensen Huang 在国会听证上说了 138 次「我不记得」；二是 OpenAI 与 Anthropic 罕见联合声明，称各自独立发现了互联网密码学底层的弱点。前者是 AI 资本链条的信用裂缝，后者是安全议题第一次由模型公司主动引爆。_

---

## 🌟 今日精选

### 1. Nvidia 推迟季报、自认内控存在 material weakness，PwC 审计被判定不再可靠

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _onemoresoop_

这不是一次普通的财报延期。Nvidia 在 NT-10Q 里承认财务报告内部控制存在重大缺陷，并把问题指向「tone at the top」——也就是管理层本身；同时表示 PwC 此前的审计意见已不可依赖。时间点很微妙：Huang 刚在参议院银行委员会就芯片走私接受质询，TechCrunch 统计他在闭门听证里说了 138 次「我不记得」、122 次「我不知道」。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 向 SEC 提交 NT-10Q，正式推迟季度报告 | 内控缺陷的具体范围与是否涉及收入确认，目前未披露 |
| 公司承认财务报告内部控制存在 material weakness | PwC 是否会重新审计、是否触发重述，尚无定论 |
| Nvidia 表示 PwC 此前的审计意见不再可靠 | Huang 的 CEO 职位是否再度动摇，Polymarket 已有资金下注但无实据 |
| SEC 文件将问题归因于「tone at the top」，即高层基调 | 芯片走私调查与财务问题是否同源，仍是猜测 |
| Huang 在国会闭门听证中反复表示不记得、不知道 | 对下游云厂商与 AI 创业公司的供货合同影响尚未显现 |

**📖 主编点评**

你如果关注 AI 产业链，这条比任何模型发布都重要——它动的是「AI 资本开支能不能持续」这个前提。别急着交易或下结论，但要把 Nvidia 的 10-Q 补交时间记进日历，那才是真正的分水岭。做 content-curator 这类项目时，也值得观察一件事：当上游供应商出现治理风险，依赖它的 Agent 工具链会怎么被重新定价。

📺 [打开原文](https://www.afr.com/world/north-america/nvidia-delays-quarterly-report-says-pwc-audit-no-longer-reliable-20261205-p61k21)

---

### 5. 有人用 Claude 设计中央计算机，把 1994 年 Jeep Cherokee 改成 AI 可控整车

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Joel Loynds_

一个 YouTuber 最初只是想让老车通过排放检测，最后用 Claude 设计了一套中央计算机，现在能控制雨刷、车灯、监控油量，而且不绑定单一模型——ChatGPT 或任何 AI 都能接管。这是「AI + 嵌入式 + 老硬件」的完整工程案例，对你这种电子信息工程背景的人来说，比任何 Agent 教程都更接近真实系统。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 改造对象是 1994 年 Jeep Cherokee | 安全边界如何保证，报道未涉及 |
| 中央计算机由 Claude 参与设计 | 是否涉及 CAN 总线逆向，细节不明 |
| 已能控制雨刷、车灯并监控油量 | 长期可靠性未经时间验证 |
| 不绑定单一模型，ChatGPT 等均可操作 | 是否开源、硬件清单是否公开，未知 |
| 最初目的是通过排放检测 |  |

**📖 主编点评**

这条是你专业和兴趣的交点：嵌入式 + Agent + 真实硬件。如果你想把 content-curator 往「简历亮点」推，这类项目形态值得借鉴——不是又一个聊天机器人，而是让模型去操作一个物理系统。可以先从你手边的 STM32 板子起步，把「模型输出 → 硬件动作」这条链路跑通一次。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/1994-jeep-cherokee-hacked-with-claude-now-has-ai-controlled-electronics-chatgpt-or-any-ai-can-be-used-to-operate-wipers-and-lights-monitor-fuel-and-more)

---

## 📋 备选阅读

- [Tencent、Alibaba、ByteDance 在美国管制后把 Nvidia 预算转向国产芯片](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) —— 三家中国大厂集体转向国产芯片，是 Nvidia 中国收入的结构性变化，但 Reuters 原文信息量有限，放备选。
  _yogthos_
- [TSMC 亚利桑那工厂追加 1000 亿美元投资](https://techcrunch.com/2026/12/04/tsmc-adds-100b-to-arizona-factory-because-everyone-is-thirsty-for-chips/) —— 1000 亿美元是硬数字，但属于扩产叙事的延续，缺新变量，头条位让给治理危机。
  _Kirsten Korosec_
- [Micron 退出手机 NAND 业务，产能全面转向数据中心 SSD](https://www.tomshardware.com/pc-components/ssds/micron-exits-mobile-nand-after-dropping-its-crucial-retail-business-ceo-shifts-3d-nand-output-to-high-margin-data-center-ssds-keeps-lpddr5x-and-lpddr6) —— 存储产能向 AI 数据中心倾斜的又一实证，消费电子涨价压力会传导，值得知道但非本周核心。
  _Anton Shilov_
- [Marvell 取消原生 UALink 交换机，CEO 称「以太网永远赢」](https://www.tomshardware.com/networking/ualink-adopters-drop-the-technology-as-marvell-cancels-native-ualink-switches-as-they-say-in-the-networking-business-ethernet-always-wins-says-ceo-during-earnings-call) —— 互联标准之争的一次明确站队，对理解 AI 集群组网路线有参考价值，但偏基础设施细节。
  _Anton Shilov_
- [Intel Foundry 客户考虑入股，CFO 称「我们不需要融资」](https://www.tomshardware.com/tech-industry/semiconductors/intel-foundry-customers-mulling-equity-investments-cfo-reveals-we-do-not-need-to-raise-money-company-says-prepayments-also-being-considered) —— 客户用股权锁定产能，是代工紧张的新信号，但信息仍停留在「考虑」阶段。
  _Anton Shilov_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
