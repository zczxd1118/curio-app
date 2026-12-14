# Curio · AI · 2026-12-14

> 今日 1 条头条 + 3 条备选

_今天最重要的信号有两个：一是 Google 把 Gemini 升级成 Agent 形态，直接对标 Meta Muse 和 Instinct，大厂 Agent 入口战正式开打；二是 Nvidia 内控爆雷、TSMC 抛出 830 倍带宽路线图，算力供应链的叙事从「缺卡」转向「缺可信度」。对你来说，Agent 产品形态和算力成本这两条线，接下来半年会反复出现。_

---

## 🌟 今日精选

### 3. 多 Agent 协作实战：把别家官方工具当 sub-agent 派活，附可下载 Skill 仓库

**[AI]** · ⭐⭐⭐⭐ · _卡普迪姆_

这条 12 月 5 日发布的视频讲了一个具体做法：让主 Agent 把其他厂商的官方工具当成 sub-agent 调用，用 /team 和 /setup-teams 两个 Skill 做任务分派。作者把 Skill 放在 GitHub 仓库 nagi-studio/skills，可直接下载改写。相比泛泛而谈「多 Agent 协作」，这条给了可复现的配置路径。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| 视频演示主 Agent 调用外部官方工具作为 sub-agent 的协作模式 | 跨厂商工具作为 sub-agent 的稳定性未做长期验证 |
| 提供 /team 与 /setup-teams 两个 Skill，源码在 github.com/nagi-studio/skills | Skill 仓库的维护活跃度与 issue 响应情况未知 |
| 发布时间为 2026-12-05，属于近期内容 | 这种派活模式在 token 成本上是否划算，视频未给数据 |
| 作者明确提示视频中出现的平台需自行替换 | 是否兼容 Claude Code 之外的 harness 未说明 |

**📖 主编点评**

你的 content-curator 如果要做多 Agent 编排，这个仓库值得先 clone 下来读一遍 /team 的实现。重点看它怎么定义子任务边界和回传格式——这是多 Agent 最容易翻车的地方。

📺 [打开原文](http://www.bilibili.com/video/av117734264342040)

---

## 📋 备选阅读

- [Claude Code 从 0 到 1 全攻略：装环境、接 MCP、写 Skill、拆子智能体、配 Hooks](http://www.bilibili.com/video/av117642291582518) —— 11 月 19 日发布，把 Claude Code 全链路讲了一遍，适合当配置手册查，但信息密度不如直接读官方文档。
  _大模型分享员_
- [认真用 Claude Code 的人，迟早会遇见 Everything Claude Code](http://www.bilibili.com/video/av116319122885806) —— 讲 GitHub 上 116K star 的 Claude Code 配置项目，斜杠命令到 Hooks 都覆盖，但发布已 8 个月，部分内容可能过时。
  _极客魔导师_
- [从 0 到 1 上手多 Agent 协作工具 Orca](http://www.bilibili.com/video/av117728140597336) —— 12 月 4 日的新工具上手，Orca 知名度还低，先放备选观察，等社区反馈再决定是否深读。
  _oil欧呦_

---

## 💬 觉得 AI 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
