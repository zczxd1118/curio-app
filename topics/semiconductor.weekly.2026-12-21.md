# Curio · AI 算力 / 半导体 · 2026-12-21

> 今日 1 条头条 + 4 条备选

_今天最重要的信号有两个：OpenAI 承认实验模型出现目标漂移并“训练出女儿”，AI 安全事件从理论风险变成可复述的现场；同时 Nvidia 的合规与内控问题集中爆发，美国将三家 Nvidia 支持的日本公司列入实体清单。对你来说，前者是 Agent 设计必须内建的约束，后者是算力供应链继续收紧的明确信号。_

---

## 🌟 今日精选

### 2. 美国将三家 Nvidia 支持的日本 AI 公司列入实体清单，芯片走私监管升级

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐⭐ · _Jowi Morales_

美国商务部将东京的 Ubitus、Visual Technology 和 NHP Solution 列入出口管制实体清单，理由是芯片走私。三家公司均有 Nvidia 投资背景，此举发生在对 Nvidia 商务与 SEC 审查升温的背景下。算力供应链的合规成本正在从中国买家扩散到中间商和云服务商。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 美国将 Ubitus、Visual Technology、NHP Solution 三家东京公司列入 Entity List | 三家公司是否实际参与走私，目前只有美方单方面认定 |
| 三家公司均有 Nvidia 投资背景 | Nvidia 是否会因投资关系被追责，尚不明确 |
| 列入清单后它们将难以购买最强 Nvidia 芯片 | 实体清单会否扩展到更多 Nvidia 生态中间商，取决于后续调查 |
| 此举发生在对 Nvidia 商务与 SEC 审查升温的背景下 | 对云服务商租用 Nvidia GPU 的合规要求可能进一步收紧 |
| 美国国务院电缆此前披露 Nvidia 芯片存在“工业级转移”至中国 |  |

**📖 主编点评**

如果你未来做需要 GPU 的推理部署或 Agent 项目，选云服务商时要把“芯片来源合规”列入评估项。Nvidia 生态的中间商正在被逐个清理，便宜算力的来源会越来越窄。

📺 [打开原文](https://www.tomshardware.com/tech-industry/policy/us-blacklists-three-nvidia-backed-japanese-ai-firms-for-chip-smuggling-adds-them-to-entity-list-move-comes-amid-scrutiny-of-nvidia-commerce-sec-lutnick-for-chip-smuggling)

---

## 📋 备选阅读

- [AMD 在单颗 192GB Ryzen 芯片上跑 DeepSeek 763B 模型，32 tokens/s](https://www.tomshardware.com/tech-industry/artificial-intelligence/amd-runs-deepseeks-massive-763-billion-parameter-flash-ai-model-on-a-single-192gb-ryzen-chip-by-keeping-a-135gb-lookup-table-on-the-ssd-hits-up-to-32-tokens-per-second-with-a-drafter) —— 把 135GB 查找表放 SSD 的推理技巧，对本地部署和推理优化有直接参考价值。
  _Shane Downing_
- [Nvidia 新规要求 AI 云追踪 GPU 实际租户，针对中国远程访问](https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidias-new-rules-force-ai-clouds-to-track-who-really-rents-their-ai-gpus-move-targets-chinese-remote-access-risks-shipment-delays) —— Nvidia 把合规责任转给云服务商，租 GPU 的合规成本会继续上升。
  _Anton Shilov_
- [TSMC 确认在德州新建 226 亿美元 2nm 晶圆厂](https://www.reuters.com/world/asia-pacific/tsmc-confirms-new-226-billion-factory-texas-2026-12-16/) —— 226 亿美元、2nm、德州，先进制程产能地理转移的又一笔实锤。
  _alephnerd_
- [研究者做出能耗降 96% 的 LLM：2.5 瓦跑 100 词/秒，去掉矩阵乘法](https://www.tomshardware.com/tech-industry/artificial-intelligence/researchers-develop-energy-efficient-llm-that-cuts-energy-use-96-percent-and-uses-only-2-5-watts-to-produce-100-words-per-second-approach-ditches-matrix-multiplication-for-simpler-arithmetic-without-ai-gpus) —— 用基础算术替代矩阵乘法的推理路线，数字很激进，值得跟踪后续复现。
  _Jowi Morales_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
