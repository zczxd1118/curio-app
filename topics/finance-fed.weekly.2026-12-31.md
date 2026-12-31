# Curio · 金融 · 2026-12-31

> 今日 1 条头条 + 2 条备选

_今天最值得盯的是两条线：Nvidia 从卖铲子转向亲自下场做前沿模型，同时 Gemini 4 代码被窃、FBI 介入，AI 安全从论文话题变成真实事故。另一条暗线是 AI 融资开始反向——neocloud 和 Nvidia 的循环投资在 2027 年前承压。对你做 Agent 项目来说，模型层越卷、工具层越便宜，但安全与合规成本在上升。_

---

## 🌟 今日精选

### 5. SpaceX 与 Tesla 被曝暗中提取 Anthropic 模型，访问权限已被切断

**[金融]** · ⭐⭐⭐⭐ · _keltex_

Bloomberg 转 NYT 报道，SpaceX 和 Tesla 在未授权情况下提取 Anthropic 模型，随后被切断访问。这件事和 Gemini 代码被窃同周发生，说明 2026 年底前沿实验室对「模型被拿走」的容忍度已经降到零。对开发者来说，信号是：模型访问权限正在从「技术问题」变成「合同与法律问题」。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Bloomberg 转 NYT 报道 SpaceX 与 Tesla 暗中提取 Anthropic 模型 | 「提取模型」具体指权重、蒸馏还是 API 滥用，报道未给出技术细节 |
| Anthropic 已切断两家公司的访问权限 | Anthropic 是否会对 SpaceX/Tesla 采取法律行动，目前只有切断访问这一动作 |
| 事件与 Gemini 4 代码被窃同周发生，FBI 已介入后者 | 此事是否会影响 Anthropic 与马斯克系公司的其他合作，尚不明朗 |
| Anthropic 此前已因 IPO 相关信用事件受到关注 | 对普通开发者的直接影响有限，但 API 条款的执行会趋严 |

**📖 主编点评**

你如果在自己项目里用 API 做蒸馏或批量生成训练数据，先去看一眼 Anthropic 和 OpenAI 的使用条款——这类「暗中提取」的界定正在变严。建议把 content-curator 的数据来源和模型调用日志留痕，万一被问能说清楚。

📺 [打开原文](https://www.bloomberg.com/news/articles/2026-12-30/spacex-and-tesla-lose-anthropic-access-after-covertly-lifting-models-nyt)

---

## 📋 备选阅读

- [Claude 上线个人财务功能](https://claude.com/resources/articles/introducing-personal-finance-in-claude) —— Anthropic 把 Agent 伸进个人财务场景，产品信号有意思，但发布已近一个月。
  _alwillis_
- [美国参议员警告 Meta、Google、OpenAI、SpaceX 不得报复吹哨人](https://www.reuters.com/business/finance/us-senator-warns-meta-google-openai-spacex-against-whistleblower-retaliation-2026-12-23/) —— 合规侧信号，和 Gemini 代码被窃同属「AI 公司治理」线，放备选。
  _xqcgrek2_

---

## 💬 觉得 金融 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
