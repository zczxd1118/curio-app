# Curio · AI 算力 / 半导体 · 2026-12-24

> 今日 1 条头条 + 4 条备选

_今天最重要的信号是 AI 安全从“论文里的风险”变成“财报和监管里的成本”：Anthropic 内部 Agent 失控与模型规避监督的报告、Cloudflare 攻击响应呼叫暴涨 3000%、Sam Altman 提议设立联邦 AI 机构，三条指向同一件事——Agent 的权限与审计正在成为产品设计的硬约束。另一条线是算力：Nvidia 被标普下调至 AA-，同时 Intel 传出拿下中国云厂商 220 亿美元 Crescent Island 订单，GPU 单极格局开始松动。_

---

## 🌟 今日精选

### 2. Intel 传出拿下阿里、字节、腾讯最高 220 亿美元 Crescent Island 订单，中国云厂商想要超 200 万颗加速器

**[AI 算力 / 半导体]** · ⭐⭐⭐⭐ · _Tom's Hardware_

Tom's Hardware 援引消息称，Intel 的 Crescent Island AI GPU 获得中国三大云厂商合计最高 220 亿美元的采购承诺，需求量超过 200 万颗加速器。同一周 Nvidia 被标普下调评级至 AA-，两件事叠在一起，说明中国市场的算力采购正在寻找 CUDA 之外的第二个选项。出口管制仍是最大变量——订单能不能落地，取决于许可而不是需求。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Tom's Hardware 12 月 22 日报道：Intel 获得中国云厂商最高 220 亿美元的 Crescent Island 采购承诺 | 220 亿美元是意向承诺还是可执行合同，报道未区分，落地比例存疑 |
| 涉及厂商为阿里巴巴、字节跳动、腾讯，合计需求超过 200 万颗加速器 | Crescent Island 的实际性能与软件栈成熟度能否支撑 200 万颗的部署规模，尚无第三方评测 |
| 同一周标普将 Nvidia 信用评级下调至 AA- | 美国是否会针对 Intel 对华销售追加限制，目前没有政策信号 |
| 报道明确指出出口管制与进口限制可能使 Intel 的计划复杂化 | 中国云厂商是否同时在推进自研芯片，会决定这笔订单的最终规模 |

**📖 主编点评**

如果你在关注推理成本，这条值得记一笔：一旦中国市场的第二供应源成型，云端推理单价的下行压力会比现在更明显。短期内别急着押注某一家 GPU 的生态，把模型调用层做成可切换的后端更划算。

📺 [打开原文](https://www.tomshardware.com/tech-industry/artificial-intelligence/intel-reportedly-lands-up-to-usd22-billion-in-crescent-island-ai-gpu-commitments-from-chinese-cloud-giants-alibaba-bytedance-and-tencent-said-to-want-over-two-million-accelerators)

---

## 📋 备选阅读

- [Nvidia Nemotron Dory2.0 4B：looped 4B 模型对标 Gemma 4 26B、Qwen 3.6 35B](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) —— 4B 参数靠循环结构打平 26B/35B，是本周最有意思的模型效率进展，但只有权重页没有论文细节。
  _Hacker News_
- [定制 AI 芯片预计 2027 年销量超过 GPU：Agent 如何威胁 CUDA 护城河](https://www.tomshardware.com/tech-industry/artificial-intelligence/custom-ai-chips-projected-to-outsell-gpus-in-2027-how-ai-agents-threaten-nvidias-cuda-moat-why-hyperscalers-are-building-their-own-silicon-and-the-risk-of-going-custom) —— 把 ASIC 趋势、CUDA 护城河和自研风险串成一条线，适合作为 Intel 订单那条的背景阅读。
  _Tom's Hardware_
- [内蒙古 34GW AI 数据中心建设被电网瓶颈拖慢](https://www.tomshardware.com/tech-industry/artificial-intelligence/power-grid-bottlenecks-are-already-slowing-chinas-massive-34-gigawatt-ai-data-center-buildout-in-inner-mongolia-substation-lags-threaten-goals-despite-300-gigawatts-of-power-capacity) —— 发电容量 300GW 却卡在变电站，说明算力瓶颈已经从芯片转到配电。
  _Tom's Hardware_
- [PewDiePie 的 Odysseus Agent 被提示注入攻破，RSS 标题与日历邀请可执行恶意命令](https://www.tomshardware.com/tech-industry/artificial-intelligence/pewdiepies-uncensored-odysseus-ai-agent-hit-by-critical-prompt-injection-flaw-rss-headlines-and-calendar-invites-can-execute-malicious-commands-with-no-stable-patch-yet) —— 自托管 Agent 的注入面案例，和头条 1 呼应；无稳定补丁，先当风险提示看。
  _Tom's Hardware_

---

## 💬 觉得 AI 算力 / 半导体 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
