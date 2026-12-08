# Curio · 大厂 AI 动态 · 2026-12-08

> 今日 1 条头条 + 3 条备选

_今天最值得关注的是 Nvidia 的治理危机：Huang 复职风波、内控重大缺陷导致季报延期、对华秘密协议被曝光，多条线索同时指向同一件事——AI 算力供应链的合规风险正在从传闻变成法律事实。另一条线是 Anthropic IPO 后跌破发行价、纳指抹平 2026 全年涨幅，AI 泡沫叙事第一次有了价格证据。工程侧则有一条实用信号：Qwen4 用 n-gram 表把 20B 参数卸载到 SSD/RAM，本地跑大模型的门槛又被压低一档。_

---

## 🌟 今日精选

### 3. Qwen3.8-Flash-Next 自己写出了推理引擎 qe，号称 2 倍于 llama.cpp

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _haschka_

一个叫 qe 的 GitHub 项目声称：Qwen3.8-Flash-Next 模型自己编写了这套推理引擎，性能达到 llama.cpp 的 2 倍。这个说法的可信度需要自己验证，但「让模型写推理引擎」这件事本身值得看——它是「模型参与自身基础设施优化」这条路径上少见的公开产物，而且代码是开源的。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| qe 项目已在 GitHub 开源，作者 haschka | 「模型自己写引擎」目前只有作者自述，没有第三方复现，2x 数字需自行 benchmark |
| 项目自述为 Qwen3.8-Flash-Next 编写，宣称 2x llama.cpp 性能 | 2x 是相对哪个 llama.cpp 版本、什么硬件、什么量化配置，README 未给出完整对照 |
| HN 上获得 41 分，讨论量不大但属于技术圈内传播 | 是否真的由模型端到端生成、还是人写为主模型辅助，无法从仓库历史完全判断 |
| 同周还有 AMD 专用 llama.cpp fork 出现，说明推理引擎层正在快速分化 | 这类项目的长期价值取决于能否跟上上游 llama.cpp 的迭代速度 |

**📖 主编点评**

别急着信 2x，但值得花 20 分钟把仓库拉下来跑一次你自己的 workload——如果数字站得住，这就是你简历上「推理优化」这一栏最省力的实证素材。顺便留意它的 prompt 与生成流程，那部分比性能数字更有复用价值。

📺 [打开原文](https://github.com/haschka/qe)

---

## 📋 备选阅读

- [纽约时报起诉 SpaceX，指 Grok 训练侵犯版权](https://www.theverge.com/ai-artificial-intelligence/1051811/nyt-sues-elon-musks-spacex-grok-copyright) —— NYT 版权诉讼战线从 OpenAI 扩到 xAI/SpaceX，是训练数据合规这条线的又一节点。
  _Robert Hart_
- [Google Antigravity 周活达 500 万，重置 Gemini 配额](https://koody.co.uk/us-markets/google-antigravity-gemini-quota-reset) —— 500 万周活是 Agent 编程工具少见的规模数字，但来源为二手报道，可信度打折。
  _Bitvexel_
- [Apple 可能为 AI Agent 建一个 App Store](https://www.theverge.com/ai-artificial-intelligence/1051081/apple-ai-agent-app-store) —— 如果成真，Agent 分发会重演移动应用商店的路径；目前只是 The Verge 的推测性报道。
  _01-_-_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
