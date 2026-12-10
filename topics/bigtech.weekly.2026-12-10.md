# Curio · 大厂 AI 动态 · 2026-12-10

> 今日 1 条头条 + 4 条备选

_今天最重要的信号是 Nvidia 从「AI 叙事发动机」变成「合规与内控风险源」：10-Q 因内控重大缺陷延期、CEO 年薪砍到 1 美元、出口管制罚款预警、走私案连环起诉，同时 Nscale 为 Anthropic 建的数据中心停工。另一条是 Google 一天内连发 Nano Banana 3 与 Gemini Transcribe 1，模型迭代节奏仍在加速。你的判断应该是：算力侧的「钱与合规」正在重新定价，而工具侧的竞争窗口还在打开。_

---

## 🌟 今日精选

### 2. Google 发布 Nano Banana 3，同日再推 Gemini Transcribe 1，图像与转写两条产品线同时更新

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _ollin_

Nano Banana 3 在 HN 拿到 1300+ 点，是本周讨论度最高的模型发布；同一天 Google 还上线了 Gemini Transcribe 1，并在 Gemini API 中加入对话中途修改 system instruction 的能力。一天之内覆盖图像生成、语音转写、API 控制三个层面，说明 Google 在多模态产品化上仍在加速铺量。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Nano Banana 3 已在 Google 官方博客发布，HN 讨论点数 1306 | Nano Banana 3 相对上一代的具体能力提升幅度，官方博客未给出可横向对比的评测数字 |
| 同日发布 Gemini Transcribe 1，定位语音转写模型 | Transcribe 1 的延迟与多语种准确率尚无第三方基准 |
| Gemini API 支持对话中途更新 system instruction | 对话中途改 system instruction 对 Agent 稳定性的实际影响需要实测 |
| Gemini for Home 的记忆功能扩展到巴西、印度等更多国家 | 这些发布是否会挤压第三方图像/转写 API 的生存空间，取决于定价 |
| Google 更新购物协议，支持从 YouTube 广告直接下单 | Gemini 产品线命名（Neon/Hydrogen/Carbon）已相当密集，用户认知成本在上升 |

**📖 主编点评**

你做 Agent 项目时，Gemini API 的「对话中途改 system instruction」值得立刻试——它能让同一个会话里切换角色或约束，省掉重建上下文的开销。Nano Banana 3 则适合放进你的内容生产链路做配图，但先自己跑一组对比再决定是否替换现有方案。

📺 [打开原文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)

---

## 📋 备选阅读

- [The Verge 访谈：设计 Anthropic 奇特公司治理结构的人](https://www.theverge.com/podcast/1049441/anthropic-ai-structure-noah-feldman-corporate-governance-ipo-control-dario-amodei) —— 符合你「AI 名人访谈」偏好，讲 LTBT 如何约束 Dario，深度够。
  _Nilay Patel_
- [AlphaFold Kinome：绘制细胞内部信号接线图](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/) —— DeepMind 把 AlphaFold 推到激酶组层面，科学侧重要但离工程远。
  _acossta_
- [Palantir 系创业者做 AI 代码现代化，估值 1.35B 美元](https://techcrunch.com/2026/12/10/palantir-alums-hit-1-35b-valuation-betting-on-what-ai-coding-tools-miss/) —— 赌的是 AI 编程工具搞不定的遗留系统改造，方向值得记一笔。
  _Jagmeet Singh_
- [Instinct 把 AI Agent 接入 Google Messages，走 RCS 免装 App](https://techcrunch.com/2026/12/10/instinct-brings-its-ai-agent-to-google-messages-with-rcs-support/) —— Agent 分发渠道的新尝试，RCS 作为入口有产品启发。
  _Sarah Perez_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
