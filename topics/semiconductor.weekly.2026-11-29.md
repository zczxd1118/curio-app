# Curio · AI 算力 / 半导体 · 2026-11-29

> 今日 2 条头条 + 3 条备选

_今天最重要的信号有两个：一是 Nvidia 把黄仁勋请回 CEO 位子，同时 SEC 在查会计问题、国会和标普在质疑董事会，这家公司进入「治理风险 > 技术叙事」的阶段；二是 Anthropic IPO 定价 83 美元、估值 1.5 万亿，但上市后已跌破发行价，AI 资产的信用定价开始被市场重新审视。对你来说，今天值得读的不是教程，而是这两条产业级事实背后的机制。_

---

## 🌟 今日精选

### 1. Nvidia 董事会重新任命黄仁勋为 CEO，SEC 会计调查与国会质疑同时压顶

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _jaz_

11 月 23 日 Nvidia 董事会宣布恢复黄仁勋的总裁兼 CEO 与董事职务，结束了他短暂离任的窗口期。同一周内，SEC 对 Nvidia 潜在会计问题的调查被曝出，标普警告董事会可能已被削弱，国会则公开批评这次回归是「性格的失败」。这不是一次普通的人事回调，而是把公司治理问题摆到了台面上。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nvidia 官方新闻稿确认董事会重新任命黄仁勋为总裁、CEO 及董事 | 黄仁勋离任的真实原因至今没有官方完整说明，市场传闻与「国家安全」叙事混在一起 |
| CNBC 报道该消息于 2026-11-23 发布，HN 讨论 2864 分 | SEC 会计调查是否会升级为正式执法行动，目前无法判断 |
| 路透报道 SEC 调查正在审查 Nvidia 潜在会计问题 | 董事会独立性是否真的受损，还是只是政治压力下的表态，需要看后续独立董事变动 |
| 标普警告 Nvidia 董事会可能已被削弱 | 黄仁勋回归后能否稳住客户与供应链关系，尚无实证 |
| 国会多名议员公开批评这次回归，称其为「性格的失败」 | 1040 亿美元营收里有多少来自受出口管制影响的区域，披露口径已不透明 |
| Nvidia 已停止披露新加坡地区销售数据，同期营收达 1040 亿美元 |  |

**📖 主编点评**

你在做 content-curator 这类个人项目，短期不受影响；但如果你打算长期把 AI 工具链当职业方向，应该开始跟踪「算力供给的治理风险」这条线——它决定的不只是显卡价格，还有你未来依赖的模型 API 会不会因为合规问题突然限流。建议把 Nvidia 的 10-Q 和 SEC 调查进展加进你的信息源，而不是只看发布会。

📺 [打开原文](https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html)

---

### 4. 有人删掉 Linux，用 24KB 纯汇编 OS 跑 Qwen3，启动 74 毫秒、推理快 54%

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Mark Tyson_

一位开发者把 Linux 换成一个 24KB 的纯 x86-64 汇编裸机系统，专门用来跑 Qwen3。系统比模型本身小 28000 倍，启动只要 74 毫秒，LLM 推理速度提升最高 54%。这是极端的工程实验，但它把「推理栈开销」这件事量化了。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 开发者用纯 x86-64 汇编写了 24KB 的裸机 OS | 54% 的提升有多少来自去掉 OS、多少来自去掉 llama.cpp 的抽象层，没有拆分 |
| 系统启动时间 74 毫秒 | 这个方案只适合单模型固定部署，通用性极低 |
| 在 Qwen3 上推理速度提升最高 54% | 裸机方案缺少内存保护、驱动生态，生产环境基本不可用 |
| 系统体积比模型小约 28000 倍 | Qwen3 的具体量化版本和硬件配置未完整披露，复现门槛高 |
| 该实验被 Tom's Hardware 报道，HN 上另有「去掉 Linux 和 llama.cpp 后 token 生成快 54%」的讨论 | 这类实验对云端推理成本的实际影响，短期内接近于零 |

**📖 主编点评**

你不需要去写汇编，但应该记住这个数字：推理栈的抽象层可能吃掉一半性能。如果你以后做 RAG 或本地部署优化，先量一下你的 pipeline 里框架开销占多少，再决定要不要换推理后端——这比盲目换模型更能出活。

---

## 📋 备选阅读

- [TSMC 的 A14 1.4nm 级节点已准备好做芯片设计](https://www.tomshardware.com/tech-industry/semiconductors/tsmcs-a14-1-4nm-class-node-is-ready-for-chip-design-boost-cells-promise-14-percent-performance-uplift-or-23-percent-power-cut-over-n2p) —— A14 相比 N2P 提升 14% 性能或降 23% 功耗，是本周最硬的制程事实，但离你的日常较远。
  _gmays_
- [TrendForce：内存价格 2027 年企稳、2028 年回落，比原厂说法早数年](https://www.tomshardware.com/pc-components/dram/memory-shortage-could-ease-years-earlier-than-ram-makers-claim-trendforce-says-ram-pricing-will-stabilize-in-2027-and-drop-in-2028) —— 对装机党和本地跑模型的人是利好信号，但只是预测，没有厂商确认。
  _Jowi Morales_
- [被禁的 Nvidia Blackwell 机架出现在中国数据中心，牵出 1400 万美元贷款与间谍指控](https://www.tomshardware.com/tech-industry/artificial-intelligence/banned-nvidia-blackwell-ai-racks-surface-in-china-data-center-tied-to-usd14m-loan-and-alleged-spy-alice-huang) —— 出口管制的执行漏洞有了具体案例，和 Nvidia 治理风波是同一条线，但细节仍属指控阶段。
  _Oliver Haslam_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
