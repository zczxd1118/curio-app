# Curio · 大厂 AI 动态 · 2026-12-08

> 今日 1 条头条 + 4 条备选

_今天最值得盯的两条主线：一是 Nvidia 的治理与合规危机全面发酵——财报延期、董事提前套现近 10 亿美元、国会指控黄仁勋『故意视而不见』、对华秘密协议曝光，这已经不是单点负面而是系统性风险；二是 Anthropic IPO 破发后 AI 泡沫叙事持续扩散，纳斯达克年内涨幅被抹平。对做 AI 产品的人来说，模型侧反而有实料：Qwen4 把 20B 参数卸载到 SSD、华为 Ascend 950DT 在 MiniMax M4 上追平 GB300，本地跑大模型的成本门槛正在被重新定义。_

---

## 🌟 今日精选

### 3. 成立 6 个月的 Inco AI 融资 4500 万美元，用 AI Agent 去优化 AI 推理，研究全部开源

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _Ram Iyer_

Inco AI 成立仅六个月，拿到 4500 万美元融资，做的事是用 AI Agent 来加速其他 AI 的推理——让 Agent 去搜索更优的推理配置、算子组合和调度策略。有意思的是它的研究对所有人免费开放，但依赖的芯片很贵。这是一个『用 Agent 做系统优化』的具体案例，比抽象地谈 Agent 有用得多。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Inco AI 成立六个月，完成 4500 万美元融资 | 『Agent 优化推理』的实际加速比未公开，可能只在特定模型/硬件组合上有效 |
| 核心方法是用 AI Agent 优化 AI 推理性能与成本 | 研究开源但芯片昂贵，意味着壁垒在算力而非算法，商业模式能否成立存疑 |
| 公司表示研究成果对任何人免费开放 | 六个月融 4500 万在当下 AI 泡沫叙事里属于逆势，投资逻辑可能是团队而非产品 |
| 由 TechCrunch 报道，融资额与成立时间明确 | 是否会被 vLLM/SGLang 这类开源推理栈吸收，决定它的长期价值 |

**📖 主编点评**

这条值得你读全文而不是只看标题：它示范了『Agent 作为优化器』这个范式，跟你做 content-curator 的子 Agent 设计是同一类思路——把 Agent 当成能搜索解空间的执行器，而不是聊天框。你可以借鉴它的评测方法，给自己的选稿 Agent 做一轮『用 Agent 调 Agent 参数』的实验。

---

## 📋 备选阅读

- [纽约时报起诉 SpaceX，指控 Grok 用其文章训练模型](https://www.theverge.com/ai-artificial-intelligence/1051811/nyt-sues-elon-musks-spacex-grok-copyright) —— 版权诉讼又添一例，但被告是 SpaceX 而非 xAI，法律主体错位本身就有新闻点。
  _Robert Hart_
- [Roblox 的 AI 游戏生成工具在美国上线，9 岁以上验证用户可用](https://www.theverge.com/games/1051753/roblox-build-ai-game-making-tool-us) —— 面向未成年人的 AI 创作工具落地，是观察『AI 产品如何做年龄分级』的样本。
  _Jay Peters_
- [Google Antigravity 周活达 500 万，重置 Gemini 配额](https://koody.co.uk/us-markets/google-antigravity-gemini-quota-reset) —— 500 万周活是 Agent IDE 赛道少见的规模数字，但来源是小站，数据待官方确认。
  _Bitvexel_
- [Qwen3.8-Flash-Next 自己写了一个推理引擎，速度是 llama.cpp 的 2 倍](https://github.com/haschka/qe) —— 『模型写推理引擎』的 Show HN 项目，代码可查，适合你周末 clone 下来读。
  _haschka_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
