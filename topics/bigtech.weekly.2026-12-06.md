# Curio · 大厂 AI 动态 · 2026-12-06

> 今日 1 条头条 + 4 条备选

_今天最重的信号是 Nvidia 的治理危机：黄仁勋被董事会重新任命为 CEO 后，国会听证、SEC 文件承认内控存在 material weakness、季报延期、审计不再可靠，一连串事件把 AI 算力叙事从'需求有多猛'推到'这家公司还能不能信'。第二个信号是 OpenAI 与 Anthropic 罕见联合披露互联网密码学底层弱点，安全议题第一次由模型公司自己抬到台面。_

---

## 🌟 今日精选

### 2. OpenAI 与 Anthropic 联合披露互联网密码学弱点：模型公司第一次自己把安全问题抬上台面

**[大厂 AI 动态]** · ⭐⭐⭐⭐⭐ · _Anthony Ha_

两家互为竞争对手的实验室发布联合声明，称各自独立发现了支撑互联网安全的密码学数学基础中的弱点，并强调'不构成即时威胁'。The Verge 同日跟进，指出这些缺陷 baked into the mathematics。措辞克制，但两家同时发现、同时公开、同时安抚，本身就是新事实。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| OpenAI 与 Anthropic 发布联合声明，称分别独立识别出互联网密码学底层弱点 | 弱点具体位于哪一层（协议、实现还是数学假设）尚未公开细节 |
| 两家均表示这些弱点不构成即时威胁 | 是否与模型能力提升直接相关，两家未明确因果 |
| The Verge 与 TechCrunch 同日报道，称相关研究已引起联邦安全机构警觉 | 联邦机构是否已启动评估流程，无官方确认 |
| 声明由两家竞争公司共同署名，属罕见联合动作 | '不即时'的时间窗口有多长，没有给出量化 |

**📖 主编点评**

这条值得你完整读原文而不是二手摘要——它是'模型公司开始承担基础设施级安全责任'的第一个样本。如果你在做 Agent 项目，现在就该把密钥管理与传输层假设写进设计文档，别等官方补丁。

📺 [打开原文](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/)

---

## 📋 备选阅读

- [OpenAI 年化收入约 500 亿美元，但季度环比停滞](https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/) —— 500 亿是量级事实，'停滞'是更重要的信号，但来源为 reportedly，需等官方口径。
  _Julie Bort_
- [YouTube 把'完全 AI 生成'的音轨排除出订阅分成](https://techcrunch.com/2026/12/05/youtube-says-its-cutting-off-fully-ai-tracks-from-subscription-payouts/) —— 平台第一次用钱划 AI 内容边界，但'完全 AI'的判定标准没公开。
  _Anthony Ha_
- [Qwen3.8-Flash-Next 自己写出推理引擎，号称 2x llama.cpp](https://github.com/haschka/qe) —— 模型自写推理引擎是新颖度最高的一条，但 2x 数字缺第三方复现，先放备选。
  _haschka_
- [Gemini 4 Neon 登顶 Models Engineering Index](https://git-aarvin.github.io/mei/) —— 榜单本身权威性有限，但 Gemini 4 系列的密集发布节奏值得留意。
  _hn-aarvin_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
