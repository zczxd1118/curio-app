# Curio · 大厂 AI 动态 · 2026-12-31

> 今日 1 条头条 + 5 条备选

_今天最值得盯的是两件事：Nvidia 从卖铲子转向亲自做前沿模型，以及 Gemini 4 代码被窃后 FBI 介入——AI 竞争正从算力与模型层蔓延到安全与法律层。同时，AI 对就业的冲击开始有硬数据（英国毕业生岗位近 80% 下滑），这不是远虑。_

---

## 🌟 今日精选

### 2. Gemini 4 代码被窃，FBI 介入调查：前沿模型的攻击面已经不只是权重

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _Jess Weatherbed_

Google 确认黑客通过一名员工凭证从测试环境窃取了 Gemini 4 Hydrogen 与 Carbon 两个模型的代码副本，FBI 已介入调查。Google 未说明模型权重是否泄露。这件事的意义在于：即使权重没丢，训练与推理代码本身就是高价值资产，前沿实验室的安全边界正在被重新定义。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Google 报告黑客从测试环境窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的代码副本 | 代码泄露对模型复现的实际帮助有多大，取决于代码与权重、数据的耦合程度，目前无法评估 |
| 攻击入口是一名员工的凭证，属于内部权限被滥用 | 是否会有更多前沿实验室披露类似事件，还是选择沉默，尚不明朗 |
| FBI 正在调查此次针对 Google 的网络攻击 | FBI 介入是否意味着 AI 模型资产被正式纳入关键基础设施保护范畴，仍属判断 |
| Google 未确认模型权重是否被窃，只承认代码副本泄露 | 对普通开发者的间接影响（如 API 风控收紧、合规审查加码）可能在未来数月显现，但尚无具体政策 |
| The Verge 将 2026 年称为“AI 安全灾难之年”，Hugging Face、OpenAI、Anthropic 均出现过安全事件 |  |

**📖 主编点评**

你在搜狗实习、也在做个人 Agent 项目，只要接第三方模型 API，就要意识到账号与凭证是攻击面。建议把 API key 放进环境变量或密钥管理，别硬编码进仓库；同时关注各家在安全事件后的风控策略变化，避免自己的项目被误伤。

📺 [打开原文](https://www.theverge.com/tech/1063534/google-gemini-hydrogen-carbon-ai-code-theft-fbi)

---

## 📋 备选阅读

- [Google 发布 Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) —— HN 1318 分，但发布已过三周，新鲜度不足，放备选。
  _ollin_
- [Google 称 Gemini 已回到前沿：Melvin Johnson 谈后训练 Q&A](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/) —— 后训练细节的一手 Q&A，工程密度高，适合周末深读。
  _xnx_
- [Meta AI 负责人 Alexandr Wang 私下称人类“愚蠢”，预测后 AI 社会人类不工作](https://www.theverge.com/ai-artificial-intelligence/1063402/meta-ai-alexandr-wang-recording) —— 录音曝光类新闻，信息量在“大厂 AI 负责人真实想法”，但偏八卦。
  _Richard Lawler_
- [Nvidia 资助的 neocloud 们可能在 2027 年失去支撑](https://www.theverge.com/ai-artificial-intelligence/1063028/nvidia-neocloud-coreweave-financing) —— CoreWeave 类公司的融资结构分析，与 Nvidia 转型模型公司互为镜像。
  _Elizabeth Lopatto_
- [2027 年 AI 会更便宜用、更贵建](https://techcrunch.com/2026/12/29/ai-will-get-cheaper-to-use-and-pricier-to-build-in-2027/) —— 投资人与创始人对 2027 的预测合集，观点密度一般，但方向值得参考。
  _Rebecca Bellan_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
