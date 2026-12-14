# Curio · AI · 2026-12-14

> 今日 1 条头条 + 4 条备选

_今天最重要的信号是 AI 叙事从“模型能力”转向“系统与资本”：Google 把 Gemini 改造成 Agent 形态，Anthropic 的 IPO 后遗症与 Nvidia 的财务/监管麻烦同时发酵。对工程人来说，值得盯的是 agent 运行时与工具链的收敛，而不是又一轮模型跑分。_

---

## 🌟 今日精选

### 4. 多 Agent 到底怎么协作：主 Agent 把官方工具当 sub-agent 派活，附可下载 Skill 仓库

**[AI]** · ⭐⭐⭐⭐ · _卡普迪姆_

这条 12 月 5 日发布的视频讲的是多 Agent 协作的具体做法：一个主 Agent 把别家的官方工具当成 sub-agent 调用，用 /team 和 /setup-teams 两个 Skill 派活。作者把 Skill 放在 GitHub 仓库（nagi-studio/skills）可以直接下载改。这是本周候选池里少有的、带可运行代码的 Agent 工程内容。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 视频 2026-12-05 发布，讲多 Agent 协作的具体机制 | 视频中出现的部分平台是否可用未说明（作者标注了警告） |
| 使用 /team 与 /setup-teams 两个 Skill 实现派活 | 这套 Skill 在 Claude Code 之外的 harness 上是否通用未知 |
| Skill 仓库公开在 github.com/nagi-studio/skills，可直接下载修改 | 多 Agent 协作的成本与延迟开销未量化 |
| 核心思路是把第三方官方工具包装成 sub-agent | 是否适合个人项目规模，还是只适合团队场景，需要自己试 |

**📖 主编点评**

这条直接对口 content-curator：你的项目迟早要从单 Agent 拆成“采集/筛选/写作”几个角色。建议先 clone 那个 Skill 仓库，看它怎么定义 sub-agent 的输入输出契约，再决定要不要照搬。别只看视频，代码才是重点。

📺 [打开原文](http://www.bilibili.com/video/av117734264342040)

---

## 📋 备选阅读

- [Claude Code 从 0 到 1 全攻略：装环境、接 MCP、写 Skill、拆子智能体、配 Hooks](http://www.bilibili.com/video/av117642291582518) —— 11 月 19 日发布，把 Claude Code 的 MCP/Skill/Hooks/子智能体一次讲全，工程细节密度高，适合当参考手册而非头条。
  _大模型分享员_
- [认真用 Claude Code 的人，迟早会遇见 Everything Claude Code（116K star 配置项目）](http://www.bilibili.com/video/av116319122885806) —— 讲 GitHub 上 116K star 的 Claude Code 配置项目，从斜杠命令到 Hooks，属于“配置层”深度内容，但发布时间较早。
  _极客魔导师_
- [DeepSeek Harness 实测 vs Claude Code：同一模型下工具链差距有多大](http://www.bilibili.com/video/av117100337236191) —— 用同一个 DeepSeek Pro 0813 模型在两种 harness 里跑同样任务，对比插件化与缓存命中，是少见的“控制变量”评测。
  _程序员晓刘_
- [从 0 到 1 上手多 Agent 协作工具 Orca](http://www.bilibili.com/video/av117728140597336) —— 12 月 4 日发布的多 Agent 协作工具实操，与头条同主题但更偏工具介绍，信息密度略低。
  _oil欧呦_

---

## 💬 觉得 AI 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
