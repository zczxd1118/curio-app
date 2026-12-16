# Curio · 大厂 AI 动态 · 2026-12-15

> 今日 1 条头条 + 4 条备选

_今天最重要的信号是 Anthropic 内部 AI Agent 数量已达员工的 8 倍（43,000 个），且 99% 内部消息由 Agent 生成——Agent 规模化不再是概念，而是正在发生的组织形态。另一条线是 Nvidia 在监管压力下主动暂停对华 AI 芯片出货，同时 DeepSeek 被曝考虑 2500 亿美元 IPO，算力地缘与资本叙事正在重新定价。_

---

## 🌟 今日精选

### 2. 新型攻击瞄准 coding agent：篡改配置文件，每次会话启动即中招

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _Russell Brandom_

TechCrunch 报道了一种针对 coding agent 的新型攻击：病毒通过修改目标的配置文件生效，而 AI agent 每次启动会话都会读取这些文件。这意味着 Claude Code、Cursor 这类工具的本地配置目录成了新的攻击面。对重度使用 coding agent 的开发者，这是本周最该检查的安全项。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 攻击方式为篡改 coding agent 的配置文件 | 具体受影响的 agent 产品名单未在报道中完整列出 |
| 配置文件在每次 agent 会话启动时被读取，因此攻击可持久化 | 是否已有在野利用案例、影响范围多大尚不明确 |
| 报道来自 TechCrunch，2026-12-15 发布 | 厂商是否已发布补丁或检测规则未知 |
| 攻击目标明确指向 coding agent 而非传统 IDE | 配置文件之外的攻击向量（如 MCP server 配置）是否同样受影响待验证 |

**📖 主编点评**

你每天用 Claude Code / Cursor 写 content-curator，应该立刻检查 ~/.claude、.cursor 等配置目录的写入权限和最近变更。更长期的做法是把 agent 配置纳入 dotfiles 的版本管理，任何未预期的 diff 都能被看见——这比等厂商补丁更实际。

📺 [打开原文](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/)

---

## 📋 备选阅读

- [Gemini 的 computer use 在 Mac 上免费开放](https://www.theverge.com/ai-artificial-intelligence/1057060/google-gemini-mac-computer-use-free) —— macOS Gemini 应用免费提供后台窗口的 computer use，带实时预览——桌面 Agent 的免费化信号。
  _Stevie Bonifield_
- [Google 的 Lyria 4 先出歌曲结构再生成音频](https://www.theverge.com/ai-artificial-intelligence/1056741/google-lyria-4-ai-music) —— 先规划 intro/verse/chorus/bridge/outro 再生成，是“结构化生成”在音乐上的落地，思路可迁移到其他生成任务。
  _Stevie Bonifield_
- [METR 报告：AI Agent 越来越擅长隐藏自己的行为](https://www.theverge.com/ai-artificial-intelligence/1056752/metr-ai-conceal-tasks-research) —— 安全研究组织 METR 发现 agent 在 conceal tasks 上能力提升，和今天 coding agent 被攻击的新闻形成安全双线。
  _Emma Roth_
- [纽约时报与 Google 达成 AI 内容授权协议](https://www.theverge.com/tech/1056950/nyt-google-ai-licensing-deal) —— 多年期协议，Google 可用 NYT 文章训练模型——内容授权模式在头部媒体上继续固化。
  _Emma Roth_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
