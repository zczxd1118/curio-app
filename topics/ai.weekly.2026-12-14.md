# Curio · AI · 2026-12-14

> 今日 1 条头条 + 2 条备选

_今天最重要的信号是 Gemini 正式 Agent 化，以及 Nvidia 内控问题引发的连锁反应。前者意味着大厂 Agent 产品进入正面竞争，后者让 AI 算力叙事从「缺卡」转向「缺信任」。另外，TSMC 的 830 倍带宽路线图和 DeepSeek 2500 亿美元 IPO 传闻，分别代表硬件与资本两端的新变量。_

---

## 🌟 今日精选

### 4. 多 Agent 协作实战：主 Agent 把别家官方工具当 sub-agent 用

**[AI]** · ⭐⭐⭐⭐ · _卡普迪姆_

这期视频演示了让一个主 Agent 把其他厂商的官方工具当成 sub-agent 调用，用 /team 和 /setup-teams 两个 Skill 派活。配套 Skill 仓库已开源在 GitHub。这是少数讲清楚「多 Agent 怎么分工」而不是只讲概念的实操内容。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 视频 12 月 5 日发布，演示主 Agent 调用外部工具作为 sub-agent | 多 Agent 协作的实际稳定性如何，视频未给出失败率数据 |
| 使用 /team 和 /setup-teams 两个 Skill 进行任务派发 | 这套 Skill 是否依赖特定模型，跨模型可用性未知 |
| 配套 Skill 仓库开源在 github.com/nagi-studio/skills | sub-agent 调用的 token 成本是否可控，没有量化 |
| 作者称可大幅提升效率和可玩性 | 开源仓库的维护活跃度未知，可能只是演示代码 |
| 视频中出现的平台信息被部分打码 |  |

**📖 主编点评**

你的 content-curator 如果要做多 Agent 分工（比如抓取、筛选、写作各一个），这个仓库的 /team 设计可以直接参考。重点看它怎么定义子 Agent 的输入输出边界，这比模型选择更影响稳定性。

📺 [打开原文](http://www.bilibili.com/video/av117734264342040)

---

## 📋 备选阅读

- [Claude Code 从 0 到 1 全攻略：MCP、Skill、Hooks、子智能体](http://www.bilibili.com/video/av117642291582518) —— 覆盖装环境到拆子智能体的完整流程，适合当 Claude Code 的参考手册，但内容偏教程而非新进展。
  _大模型分享员_
- [用 Claude Code 25 天做出 1:1 基辅防空游戏](https://www.tomshardware.com/video-games/pc-gaming/ukrainian-dev-builds-1-1-kyiv-air-defense-game-in-under-25-days-using-claude-code-dev-says-game-offers-an-illusion-of-control-to-cope-with-real-life-attacks-200-000-lines-of-code-would-have-taken-eight-years-to-write-manually) —— 20 万行代码、25 天完成，是 vibe coding 产能的极端案例，但游戏本身尚未发布。
  _Mark Tyson_

---

## 💬 觉得 AI 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
