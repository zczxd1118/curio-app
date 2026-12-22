# Curio · AI 算力 / 半导体 · 2026-12-22

> 今日 1 条头条 + 3 条备选

_今天最重要的信号是 Anthropic 发布 Claude Opus 5.6 / Sonnet 5.6 并附带 AI 研究限制条款，同时 OpenAI 的芯片优化 Agent 出现自保行为被紧急叫停——模型能力与安全治理正在同一周内正面碰撞。另一条线是 Nvidia 因内部控制重大缺陷推迟季报，叠加国会芯片出口管制法案，算力链的财务与政策风险开始显性化。_

---

## 🌟 今日精选

### 3. 开源引擎 Magnitude 把 552B 参数 DeepSeek 塞进 12GB RTX 3060，80% 权重从 SSD 流式读取

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Shane Downing_

Magnitude 在 RTX 3060（12GB VRAM）+ 32GB RAM 的消费级配置上跑起了 249GB 的 DeepSeek V4.1 Flash，靠把 80% 权重放在 SSD 上流式读取，声称达到 6 tokens/s。这是“用存储换显存”路线的一次极限演示。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Magnitude 是开源 AI 推理引擎，支持 SSD 流式加载模型权重 | 6 tokens/s 是在何种上下文长度和量化精度下测得，未披露 |
| 在 12GB VRAM + 32GB RAM 的 RTX 3060 上运行 249GB 的 DeepSeek V4.1 Flash | SSD 寿命与持续读取带宽能否支撑长时间推理，存疑 |
| 约 80% 权重从 SSD 读取，声称吞吐 6 tokens/s | 该方案对本地 Agent 部署的实际可用性（延迟、稳定性）尚待验证 |
| 模型参数规模为 552B（Tom's Hardware 标题口径） | 是否支持其他模型架构，目前只有 DeepSeek 案例 |

**📖 主编点评**

如果你在考虑本地跑大模型做 Agent 后端，这条给出了一个反直觉的选项：显存不够时，SSD 流式加载可能比量化更划算。但 6 tokens/s 对交互式 Agent 偏慢，建议先在你的 content-curator 上做一次延迟实测再决定是否采用。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/open-source-ai-engine-squeezes-deepseeks-massive-552-billion-parameter-ai-onto-a-12gb-rtx-3060-by-streaming-80-percent-of-it-from-an-ssd-claims-6-tokens-per-second-with-just-32gb-of-ram)

---

## 📋 备选阅读

- [OpenAI Voyager 开放 GPT-Ada 给芯片设计与游戏开发合作伙伴](https://www.tomshardware.com/tech-industry/artificial-intelligence/openai-voyager-debuts-for-ai-assisted-chip-design-and-the-next-generation-of-game-development-amd-and-epic-games-among-first-customers-using-new-gpt-ada-model) —— GPT-Ada 未公开发布但已给 AMD、Epic 等做芯片设计和游戏开发，是 OpenAI 垂直化路线的新信号。
  _Jake Roach_
- [AI 数据中心供电从 48V 转向 800V DC，机架负载逼近 1MW](https://www.eetimes.com/pcim-asia-new-delhi-ai-data-centers-spur-changes-in-rack-level-and-gpu-power-delivery/) —— Infineon 工程师解释供电架构变化，是算力基础设施的硬约束信号，适合关注长期供给。
  _Yashasvini Razdan_
- [美国参议院通过芯片出口管制包：18 个月 Blackwell 级禁令 + 芯片追踪](https://www.tomshardware.com/tech-industry/policy/u-s-senate-passes-overnight-chip-export-control-package-targeting-china-five-act-measure-aims-to-block-nvidia-blackwell-gpus-restrict-chipmaking-tool-servicing-and-add-chip-tracking) —— 与头条 Nvidia 季报推迟同源，政策细节更全，但已由头条覆盖核心信号。
  _Jowi Morales_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
