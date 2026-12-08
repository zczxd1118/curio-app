# Curio · 大厂 AI 动态 · 2026-12-08

> 今日 1 条头条 + 4 条备选

_今天最重要的信号是 Nvidia 的治理危机从合规问题升级为财务问题：季度财报因内控重大缺陷延期，同时国会、FBI、投资者诉讼、出口走私四条线同时压过来。另一条是 Anthropic IPO 后跌破发行价、纳指回吐全年涨幅，AI 泡沫叙事第一次有了可量化的价格。工程侧值得看的是 Qwen4 把 20B 参数卸载到 SSD/RAM，本地跑大模型的门槛又被拉低一档。_

---

## 🌟 今日精选

### 2. Qwen4-35B-A3B 把 20B 参数卸载到 SSD/RAM，57B 模型能塞进普通硬件

**[大厂 AI 动态]** · ⭐⭐⭐⭐⭐ · _Shane Downing_

阿里 Qwen4-35B-A3B 用一张 200 亿参数的 n-gram 查找表，把原本必须驻留显存的部分搬到系统内存甚至 SSD 上，使得 57B 规模的模型能在消费级硬件上跑起来。这不是又一个跑分新闻，而是把"本地能跑多大的模型"这条线整体下移了一档。对做 Agent 的人来说，本地推理的成本结构变了：显存不再是唯一瓶颈，磁盘 IO 和内存带宽成了新的调优点。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Qwen4-35B-A3B 采用 MoE 结构，激活参数约 3B | 实际 tokens/s 和首 token 延迟在 SSD 卸载路径下未给出完整基准 |
| 模型内置 200 亿参数的 n-gram 查找表，可从系统 RAM 或 SSD 加载而非显存 | n-gram 表对生成质量的折损程度，需要独立评测验证 |
| 该设计使 57B 参数规模的模型可在"modest hardware"上运行 | "modest hardware"的具体配置门槛未明确，可能仍需要 32GB 以上内存 |
| 来源为 Tom's Hardware 对阿里 Qwen4 系列的报道 | 对 Agent 长上下文场景的实际收益，取决于 KV cache 与查找表的内存竞争情况 |
| 同期 HN 上有 Qwen3.8-Flash-Next 自行编写推理引擎、号称 2x llama.cpp 的项目 | 是否会被 llama.cpp / Ollama 等主流推理栈快速支持，尚不确定 |

**📖 主编点评**

这条直接关系到你的 content-curator 和后续 side project：如果本地能稳定跑 30B 级别的模型，很多原本必须调 API 的环节（摘要、分类、embedding 前的粗筛）可以下放到本地，成本和隐私都更好。建议这周找一台 32GB 内存的机器实测一次，重点看 SSD 卸载路径下的首 token 延迟——这决定了它能不能进你的交互式工作流。

---

## 📋 备选阅读

- [Gemini 4 Neon 发布，登上 Models Engineering Index 第一](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) —— HN 1072 分，但发布已三周，你大概率已经知道；没进头条是因为缺少可验证的工程细节。
  _yigitdemirag_
- [纽约时报起诉 SpaceX，指控 Grok 侵犯版权](https://www.theverge.com/ai-artificial-intelligence/1051811/nyt-sues-elon-musks-spacex-grok-copyright) —— 训练数据版权的又一起诉讼，这次被告是 SpaceX 而非 xAI，法律主体选择本身值得注意。
  _Robert Hart_
- [Inco AI 用 AI Agent 加速 AI 推理，成立六个月融资 4500 万美元](https://techcrunch.com/2026/12/08/inco-ai-wants-to-speed-up-ai-inference-using-you-guessed-it-ai-agents/) —— 用 Agent 优化推理本身是个有趣的递归命题，但研究免费开源意味着商业化路径存疑。
  _Ram Iyer_
- [Apple 可能为 AI Agent 建一个 App Store](https://www.theverge.com/ai-artificial-intelligence/1051081/apple-ai-agent-app-store) —— 如果成真，Agent 的分发和抽成规则会重塑整个生态，目前仍是传闻阶段。
  _01-_-_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
