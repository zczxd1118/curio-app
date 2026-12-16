# Curio · 大厂 AI 动态 · 2026-12-16

> 今日 1 条头条 + 3 条备选

_今天最重要的信号是“AI 基础设施的财务与政治风险”同时升温：Nvidia 因内部控制缺陷推迟季报、对华出货暂停，TSMC 宣布 220 亿美元德州扩产；同时 Anthropic 内部 Agent 数量达到员工的 8 倍，AI Agent 从演示走向大规模生产。对做 Agent 项目的你，今天该看的是“Agent 工程化”和“算力供应链的裂缝”。_

---

## 🌟 今日精选

### 3. 新型网络攻击瞄准编码 Agent：通过篡改配置文件在每次会话启动时注入

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _Russell Brandom / TechCrunch_

一种新的攻击方式正在针对编码 Agent：恶意代码修改目标项目的配置文件，而 Agent 每次启动会话都会读取这些配置，从而在无感知的情况下执行攻击者指令。这标志着 Agent 安全从“模型越狱”转向“工作区投毒”，对任何用 Claude Code、Cursor 或自建 Agent 的开发者都是直接风险。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 攻击通过修改目标项目的配置文件实现 | 受影响的具体 Agent 产品与版本尚未完全披露 |
| 编码 Agent 每次启动会话都会读取这些配置文件 | 攻击是否已在实际项目中造成数据泄露，未知 |
| 该攻击模式由 TechCrunch 报道，针对编码 Agent 生态 | 配置文件签名或只读挂载能否完全防御，待验证 |
| 攻击不依赖模型漏洞，而是利用 Agent 的配置读取机制 | 该攻击是否与近期 AI 驱动的网络攻击潮有关，尚无定论 |

**📖 主编点评**

你应该立刻检查 content-curator 的 Agent 配置目录：把敏感配置设为只读、对配置文件做哈希校验、并在每次会话启动时打印配置摘要。Agent 的便利来自“自动读取配置”，风险也来自同一处。

📺 [打开原文](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/)

---

## 📋 备选阅读

- [Gemini 的 computer use 在 Mac 上免费开放](https://www.theverge.com/ai-artificial-intelligence/1057060/google-gemini-mac-computer-use-free) —— 桌面 Agent 的免费化信号，后台窗口运行并带实时预览。
  _Stevie Bonifield / The Verge_
- [四州起诉 OpenAI、Anthropic、Google、Meta 等，要求停止“超危险”AI 开发](https://www.theverge.com/ai-artificial-intelligence/1057364/states-sue-ai-companies-over-ai-ultrahazardous-activity) —— 用“超危险活动”侵权理论起诉 AI 公司，监管路径的新尝试。
  _Robert Hart / The Verge_
- [Adobe 允许 Photoshop / Lightroom 用户关闭生成式 AI](https://techcrunch.com/2026/12/16/adobe-will-let-photoshop-and-lightroom-users-turn-off-generative-ai/) —— 摄影师抗议后的产品让步，AI 功能“可关闭”可能成为默认要求。
  _Ivan Mehta / TechCrunch_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
