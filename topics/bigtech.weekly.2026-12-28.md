# Curio · 大厂 AI 动态 · 2026-12-28

> 今日 1 条头条 + 5 条备选

_今天最重要的信号是 Nvidia 从卖芯片转向做前沿模型公司，同时 DeepSeek 传出 2500 亿美元 IPO 估值——算力与模型层的边界正在重画。另一条线是 Google 给 Gemini 加密码学护栏，说明大厂开始把安全约束写进模型发布流程。_

---

## 🌟 今日精选

### 3. Google 给 Gemini 加密码学护栏：防止模型削弱加密实现

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _rbinv_

DeepMind 12 月 27 日发布博客，为 Gemini 增加专门的密码分析安全护栏，防止模型在代码生成中削弱加密实现。TechCrunch 同日报道称这是 Google 在安全与能力之间做的显式取舍。对写代码的 Agent 来说，这是第一次有厂商把“密码学正确性”写进模型约束。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| DeepMind 发布 Dedicated Cryptanalysis Safeguards for Gemini 博客 | 护栏的具体实现方式（训练层还是推理层过滤）未公开 |
| 护栏目标是防止 Gemini 削弱密码学实现 | 是否会影响正常密码学代码生成效率，尚无基准数据 |
| TechCrunch 12 月 27 日报道 Google 正在加 guardrails | 其他厂商是否会跟进类似约束，目前没有信号 |
| 该动作发生在 Gemini 系列密集发布之后（Helium、Titanium、Agent 等） | 护栏能否覆盖 Agent 自动写代码的场景，尚属未知 |

**📖 主编点评**

你做 content-curator 这类 Agent 项目时，如果涉及任何密钥、签名或加密逻辑，应该把 Gemini 的这条护栏当成一个信号：模型厂商开始对“代码正确性”做领域级约束。你可以借鉴这个思路，在自己的 Agent 里给敏感操作加显式检查，而不是只靠 prompt。

📺 [打开原文](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)

---

## 📋 备选阅读

- [Google 称 Gemini 聊天标题被实时泄露，作者写出完整 writeup](https://paul.koeck.dev/writeups/gemini-chat-titles) —— 855 分的 HN 热帖，安全漏洞 writeup，细节足但属于单点事件。
  _sdko_
- [Google 因疑似 Gemini 条款违规暂停整个 GCP 项目](https://canarics.com/blog/google-suspended-our-gcp-project) —— 与 Gemini 护栏同属“平台治理收紧”信号，但案例单一，放备选。
  _attels33_
- [GitHub Copilot Fusion：以三分之一成本进入编码 Agent 竞争](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) —— 编码 Agent 价格战的新变量，但发布已过三周，新颖度不足。
  _gmays_
- [Claude Saved Logins：让 Claude 登录网站并持续替你干活](https://www.producthunt.com/products/claude) —— Product Hunt 新品，Agent 自动登录能力，与你的 Agent 项目相关但信息量少。
  _Kate Ramakaieva_
- [visiongrep：为 AI Agent 做的图像 grep](https://www.producthunt.com/products/visiongrep) —— Agent 工具链的小工具，概念新但只有 Product Hunt 一句话描述。
  _Uday_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
