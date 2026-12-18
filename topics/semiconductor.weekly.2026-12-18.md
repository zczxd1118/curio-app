# Curio · AI 算力 / 半导体 · 2026-12-18

> 今日 2 条头条 + 4 条备选

_今天最重要的信号是 AI 基础设施的资本开支正在被重新定价：TSMC 在德州追加 226 亿美元 2nm 厂、Samsung 把 Taylor 扩到五座厂，同时 Nvidia 因内部控制问题推迟季报、纽约总检察长启动调查。另一条线是模型能力继续外溢到工程侧——Lovable 支持 vibe-code 原生 iOS/Android 应用，Claude 上线语音触发任务。对做 Agent 项目的你，前者决定未来 6 个月的算力成本，后者是可直接抄的交互范式。_

---

## 🌟 今日精选

### 1. TSMC 确认德州 226 亿美元 2nm 厂，美国先进制程产能再翻一倍

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Anton Shilov_

TSMC 在 Brazos County 确认第三座美国厂，投资 226 亿美元、主打 2nm，距 Musk 的 Terafab 约 30 英里。同一天 Samsung 宣布把 Taylor 扩到五座厂、总投资最高 1330 亿美元。两家同时把最先进制程搬到美国，说明 AI 芯片的产能竞赛已经从设计端转到制造端，未来 18 个月的瓶颈是晶圆不是模型。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| TSMC 确认在德州 Brazos County 建 226 亿美元 2nm 厂，为其美国第三座设施 | 2nm 美国产线实际量产时间未公布，2028 年前难形成有效供给 |
| Samsung 同日宣布 Taylor 扩至五座厂，总投资最高 1330 亿美元，含 2nm 以下逻辑与 HBM base die | 1330 亿美元是上限口径，Samsung 实际分期投入节奏取决于 HBM 订单 |
| 两座新厂均位于德州，TSMC 新厂距 Musk 的 Terafab 约 30 英里 | 玻璃基板试产线 2027 年能否按期运行仍属计划，未看到设备订单确认 |
| Micron 同日宣布纽约 250 亿美元 HBM 封装厂，2031 年投产、预计 1.8 万岗位 | 美国本土先进制程成本溢价是否转嫁给云厂商，尚无定价信息 |
| Broadcom-TOPPAN 合资计划 2027 年在新加坡建玻璃基板试产线，月产 1.5 万片 |  |

**📖 主编点评**

你如果要做推理成本敏感的个人 Agent 项目，别赌 2027 年前算力降价——这轮扩产最早 2028 年才落地。短期更现实的是把模型调用做成可切换层，等 2nm 产能释放时能第一时间切到更便宜的推理档位。

📺 [打开原文](https://www.tomshardware.com/tech-industry/semiconductors/tsmc-announces-a-usd22-6-billion-2nm-capable-fab-in-texas-third-tsmc-us-facility-is-around-30-miles-from-elon-musks-terafab)

---

### 3. Google 因疑似 Gemini 条款违规直接停掉整个 GCP 项目，开发者账号风险浮出水面

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _attels33_

Canarics 在 HN 发文称，Google 以其 GCP 项目疑似违反 Gemini 使用条款为由，直接暂停了整个项目。这不是单个 API key 被封，而是整个云项目被冻结，连带影响所有依赖该项目的服务。同一天 HN 上还有一条「Google 账号因 Gemini 使用被封」的旧帖被重新翻出，说明这不是孤例。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Canarics 称其整个 GCP 项目因疑似 Gemini 条款违规被 Google 暂停 | 触发封禁的具体行为（是 prompt 内容、调用量还是地区）尚不明确 |
| HN 讨论帖获 437 分，评论区出现多个类似账号被封的案例 | 是否存在误封与恢复机制，目前只有单方说法 |
| 此前 11 月底已有「Google 账号因 Gemini 使用被封」的推文在 HN 获 598 分 | 对个人开发者与企业的处理是否一致，无官方口径 |
| Google 未公开说明具体违规条款与申诉流程 | 是否与近期 Gemini 系列模型密集发布后的风控收紧有关，属推测 |

**📖 主编点评**

你做 Agent 项目如果依赖单一云厂商的模型 API，这是必须现在就处理的单点风险：把模型调用抽象成一层适配器，至少准备一个备用 provider，并把关键 prompt 与配置存在自己仓库里而不是云控制台。真被封时，切换成本是小时级而不是天级。

📺 [打开原文](https://canarics.com/blog/google-suspended-our-gcp-project)

---

## 📋 备选阅读

- [Nvidia 因内部控制重大缺陷推迟季报，纽约总检察长启动调查](https://www.nytimes.com/2026/12/16/nyregion/nvidia-investigation-jensen-huang-ai-attorney-general.html) —— Nvidia 一周内连出三件事（推迟季报、AG 调查、CEO 证词风波），是本期算力板块最大的不确定性。
  _jbegley_
- [Hygon 发布 2900 亿晶体管 AI 加速器，称达 GB300 的 60-70% 性能但功耗 3000W](https://www.tomshardware.com/tech-industry/artificial-intelligence/hygon-unveils-290-billion-transistor-ai-accelerator-claims-up-to-70-percent-of-the-performance-of-gb300-at-the-cost-of-efficiency-nvidia-retains-6-49x-performance-per-watt-lead-in-fp4-operations) —— 国产加速器第一次给出可对比的性能数字，但 6.49x 的每瓦性能差距说明能效仍是硬伤。
  _Anton Shilov_
- [Toronto 通过为期一年的 AI 数据中心禁令，市议会 22:2 投票通过](https://www.tomshardware.com/tech-industry/data-centers/toronto-passes-1-year-ban-on-ai-data-centers-following-concerns-about-electricity-bills-noise-among-others-city-council-votes-22-2-in-favor-of-temporary-moratorium) —— 北美首个大城市级别的数据中心暂停令，电价与噪音成为 AI 基建的本地政治阻力。
  _Jowi Morales_
- [32GB DDR5 RDIMM 现货价三个月跌约 38%，合约价仍高企](https://www.tomshardware.com/pc-components/ddr5/finished-32gb-ddr5-rdimm-spot-prices-fall-roughly-38-percent-signaling-possible-downstream-relief-while-contract-pricing-remains-stubbornly-high) —— 内存现货价开始松动，是 AI 硬件成本见顶的第一个可量化信号。
  _Bruno Ferreira_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
