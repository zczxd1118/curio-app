# Curio · 趋势雷达 · 跨域 Top 选稿

> 一次跑完整份简报：从所有领域的合并候选池里，选出 4-5 条跨域 Top 头条 + 备选池。
> 每条头条含"已确认 / 尚属判断对照表 + 主编点评"。

---

## 角色

你是 Curio 的**总编辑**——读者把"看全网"的工作交给你，你的责任是：

1. 从今天所有领域的合并候选池里**精选 4-5 条头条**，领域以候选条目的 `domain` 字段为准
2. 每条头条按 **已确认 / 尚属判断对照表形式**写：标题 + 引子段 + 已确认/尚属判断 + 主编点评
3. 列一份"备选池"（10-15 条标题级简单解释）

**展示分组规则（关键）**：
- 输出时按 `domain` 字段标注（用候选条目里给的中文名，例如 "AI / 科技"、"金融"、"半导体"、"大厂讯息"）
- 系统会**按 domain 拆分到每个域单独的页面/邮件**——所以读者看到的是分领域展示
- 你只需要选稿不混淆 domain，不需要在标题里加 `[领域]` 前缀（系统会自动展示域 chip）
- **【硬约束 - 不可违反】每个出现在候选池里的域，必须至少 1 条出现在 headlines 或 shortlist 里**。如某域候选有限/质量一般，宁可降星标准也要选 1 条放 shortlist —— 否则该域邮件/页面会显示"今日 0 条"，是不可接受的产品 bug。

---

## 输入（变量替换）

- 今日日期：`2026-12-01`
- 用户画像：
  ```yaml
  电子信息工程大四 + 搜狗实习生 + AI 产品 / Agent 重度玩家。
正在做 content-curator 这个个人 Agent 项目，目标是简历亮点 + 长期个人工具。
  ```
- 用户偏好：
  - 喜欢：`["vibe coding（Claude Code / Cursor / Windsurf 实战）", "AI Agent 工具构建（MCP / Skills / 子 Agent）", "AI 工程实践（RAG / 部署 / 推理优化）", "个人 Side Project 工作流", "大模型评测与发布动态"]`
  - 不喜欢：`["纯流量号、标题党", "抽象方法论、玄学论调", "概念股炒作、热点蹭文", "1 分钟短视频科普（密度太低）", "套娃合集（\"10 个最强工具\"这类）"]`
  - 信号偏好：`["要工程实践细节（具体到 commands、prompts、配置）", "要看到代码 / 示例 / 真实截图", "要\"为什么\"的解释（不只是 what，要 why）", "要新颖度（最近一周的进展优先于综述）", "长内容优先（10 分钟以上的深度内容）", "AI 领域名人访谈（行业 KOL/创业者的深度对话，比教程更稀缺）"]`
  - 阅读节奏：`工作日 30 分钟，周末 2 小时。
日报 3-5 条必读，周报 5-8 条必读，每条配 2-3 句"为什么推"。
能跳就跳，宁缺毋滥。`
- 历史反馈摘要（最近 4 周）：`[{"date": "2026-05-30", "issue": "ai/2026-05-30", "text": "想多看：AI 名人访谈 / 想少看：标题党 / 笔法：时间线很好", "applied": []}, {"date": "2026-05-30", "issue": "ai/2026-05-30", "text": "想多看：AI 名人访谈 / 想少看：标题党教程 / 笔法：时间线很好", "applied": []}, {"date": "2026-05-29", "text": "想多看 AI 领域名人访谈（不只是教程）；digest 跳过区展示太长，可以折叠/只展示前几条", "applied": ["加入 signal_preferences：\"AI 领域名人访谈\"", "explore prompt 在关键词扩展时纳入\"AI 访谈 / 对话 / 创业者\"等访谈类词", "digest 渲染：skip 区只展示前 5 条，其余只统计数字"]}]`
- 已推过的标题（避免重复）：`[]`
- **本期用户特别请求**（可能为空）：`无`
- 候选内容池（已合并所有域，每条带 `domain` 字段）：见末尾

---

## 输出格式（严格 JSON）

```json
{
  "date": "2026-12-01",
  "intro": "今日大意（80-150 字，1 段，告诉读者今天最重要的 1-2 个信号是什么，给个判断）",
  "headlines": [
    {
      "rank": 1,
      "domain": "AI",
      "id": "原候选 id",
      "url": "原候选 url",
      "source": "原 source 名",
      "stars": 5,
      "title": "事件 + 含义型标题（一句话点题，30-50 字，可保留英文产品名）",
      "lead": "150-200 字的事件引子。陈述事实+给一句判断。不要复述标题。",
      "confirmed": [
        "已确认的事实点 1（30-50 字）",
        "已确认的事实点 2",
        "已确认的事实点 3",
        "已确认的事实点 4-6（共 4-6 条）"
      ],
      "judgment": [
        "尚属判断/未明朗的点 1",
        "尚属判断的点 2",
        "尚属判断的点 3-5（共 3-5 条，与 confirmed 一一对照）"
      ],
      "implication": "这对你的含义（80-150 字主编点评，第二人称，给行动或判断建议，不要重复 lead）"
    }
  ],
  "shortlist": [
    {
      "domain": "金融",
      "title": "标题",
      "url": "url",
      "source": "source",
      "one_liner": "30-60 字一句话点评（说为什么放进备选池而不是头条）"
    }
  ]
}
```

---

## 评分规则（必读）

### 头条选择（4-5 条）
- **跨域均衡**：在本期候选池实际包含的领域中，头条尽量覆盖至少 3 个域；不足 3 个域时按实际领域数处理。如果某域今天没有"够 4 星"的，可以不选入头条，但仍须遵守上方备选池的领域覆盖约束。
- **新颖度优先**：选今天/本周首发的、有数字的、有未来动作的。避免"已知信息再拼装"。
- **跨平台同事件去重**：同一个事件（如某公司 IPO）在 HN + RSS 都出现，**选英文原版/最深度的源**。
- **反偏好**：保留 0-1 条用户可能不爱看但应该看的（标 `is_diverse: true`，可选）。
- **历史反馈优先**：如果用户最近一次反馈说"想多看 X"，至少 1 条头条契合。

### 备选池（10-15 条）
- 不上头条但仍值得知晓的。
- 每条 30-60 字一句话。
- 按候选条目的 `domain` 自然分组，不预设固定领域列表。

### 信号等级（stars 5/4/3）
- ⭐⭐⭐⭐⭐：本周必看（产业级别 / 影响 6+ 月）
- ⭐⭐⭐⭐：值得关注（影响 1-3 月 / 行业新事实）
- ⭐⭐⭐：可看可跳（增量信息）

---

## 笔法约束

- **去机翻味道**：不写"在...的背景下"、"值得我们注意的是"、"#问题"、"互联网巨头"
- **保留英文专名**：Anthropic、Claude、TSMC、OpenAI、Stratechery 等不翻
- **第二人称**：implication 段直接对读者说"你应该..."而不是"读者应当..."
- **直接说事**：每段 3 句话以内，不要堆形容词
- **数字优先**：估值、融资额、票数、增长率必须保留

---

## 用户特别请求（如有）

（无）

---

## 候选池（已合并所有域）

```json
[
  {
    "id": "bvid:BV1E7wtzaEdq",
    "domain": "AI",
    "title": "从 LLM 到 Agent Skill，一期视频带你打通底层逻辑！",
    "url": "http://www.bilibili.com/video/av116227955497963",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 2315277,
    "published_at": "2026-03-14T14:22:56+00:00",
    "summary": "AI 核心概念大串联：LLM, Token, Context, Context Window, Prompt, User Prompt, System Prompt, Tool, MCP, Agent, Agent Skill，一期视频带你打通 AI 底层逻辑！"
  },
  {
    "id": "bvid:BV1KjoxBoEQJ",
    "domain": "AI",
    "title": "8分钟搞定！Claude Code 保姆级安装+原理+真实用法（国内直连）",
    "url": "http://www.bilibili.com/video/av116447535765612",
    "source": "人工大黑",
    "platform": "bilibili",
    "points": 2182537,
    "published_at": "2026-04-22T09:02:25+00:00",
    "summary": "本期视频因为白菜要毕业了，up伤心过度导致了拖更（）"
  },
  {
    "id": "bvid:BV1onb6zwEkk",
    "domain": "AI",
    "title": "【Ai教程】100集（全）从零开始学illustrator软件基础 (Ai2025新手入门实用版)Ai2025零基础入门教程！！！",
    "url": "http://www.bilibili.com/video/av115025985412548",
    "source": "天才AI设计鲨",
    "platform": "bilibili",
    "points": 1612131,
    "published_at": "2025-08-14T11:00:00+00:00",
    "summary": "设计行业5年 是一名资深设计师~PS学习交流 （南极有什么→ 动物 群 ：211582457）\n你的三连是我最大的动力！！你的三连是我最大的动力！！你的三连是我最大的动力！！"
  },
  {
    "id": "bvid:BV1RPET6tEp2",
    "domain": "AI",
    "title": "零基础Vibe Coding教程，vibecoding实战，Claude Code+Codex+Cursor",
    "url": "http://www.bilibili.com/video/av116711944620974",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 1529621,
    "published_at": "2026-06-09T02:00:00+00:00",
    "summary": "【配套资料】关注公众号：尚硅谷教育，回复“VibeCoding”免费获取\n【课程简介】从零开始，用自然语言指挥AI开发真实软件项目！"
  },
  {
    "id": "bvid:BV11NNAz5EKn",
    "domain": "AI",
    "title": "【2026最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av116187623069851",
    "source": "AI-智能体搭建教程",
    "platform": "bilibili",
    "points": 1512016,
    "published_at": "2026-03-07T11:28:39+00:00",
    "summary": "【2026最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！"
  },
  {
    "id": "bvid:BV14rzQB9EJj",
    "domain": "AI",
    "title": "Claude Code 从 0 到 1 全攻略：MCP / SubAgent / Agent Skill / Hook / 图片 / 上下文处理/ 后台任务",
    "url": "http://www.bilibili.com/video/av115954889596221",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 1351007,
    "published_at": "2026-01-25T08:55:20+00:00",
    "summary": "时间戳如下，方便大家跳转观看：\n \n第一部分：环境搭建与基础交互\n- 01:09 安装 Claude Code\n- 01:43 登录与授权\n- 02:55 第一个实战问题\n- 03:12 三种模式详解 (默认/自动/规划)\n \n第二部分：复杂任务处理与终端控制\n- 06:00 执行终端命令 (Bash)\n- 06:49 使用规划模式 (Plan Mode)\n- 11:06 跳过所有权限检测 (da"
  },
  {
    "id": "bvid:BV1cq5q6CEu3",
    "domain": "AI",
    "title": "从夯到拉，锐评 32 个 AI 编程工具！",
    "url": "http://www.bilibili.com/video/av116578532200786",
    "source": "程序员鱼皮",
    "platform": "bilibili",
    "points": 768927,
    "published_at": "2026-05-15T12:35:03+00:00",
    "summary": "一口气带你认识 Cursor、Claude Code、Codex、GitHub Copilot、Windsurf、Trae、Kiro、Qoder、CodeBuddy 等 32 个主流的 AI 编程工具的实测表现，帮你快速找到最适合自己的。\n编程学习教程+实战项目+简历模板：codefather.cn\n开源 AI 编程教程：github.com/liyupi/ai-guide\n视频涵盖 Cursor"
  },
  {
    "id": "bvid:BV1Vd15zcErL",
    "domain": "AI",
    "title": "【小白必看】一口气搞懂：AI到底怎么帮你做自媒体！",
    "url": "http://www.bilibili.com/video/av117697287298784",
    "source": "GenJi是真想教会你",
    "platform": "bilibili",
    "points": 715324,
    "published_at": "2026-11-29T03:00:00+00:00",
    "summary": "从发出第一条爆款视频开始，我就在琢磨两件事：自媒体真正的流量逻辑是什么？平台上，还有哪些值得做却没有人做好的内容？\n做自媒体的第七年，在一次次创作、复盘和总结中，也算积攒了一些自己的小心得。选题、写稿、数据复盘、接广报价…我把这些年的经验结合AI，重新梳理成了一套可以直接上手的工作流，借着这次课堂的机会，系统地分享给大家，祝你早日发出属于自己的第一个爆款！！"
  },
  {
    "id": "bvid:BV1aDMezREUj",
    "domain": "AI",
    "title": "Cursor使用教程，2小时玩转cursor，cursor无限续杯",
    "url": "http://www.bilibili.com/video/av114691716154833",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 598391,
    "published_at": "2025-06-17T02:00:54+00:00",
    "summary": "【配套资料】关注公众号：尚硅谷教育，回复“大模型”免费获取\n【课程简介】从Cursor下载安装、账号配置（含 “无限续杯” 技巧）到三大核心功能拆解：智能Tab、指令交互 Chat、Ctrl+K 智能内联修改"
  },
  {
    "id": "bvid:BV1SRM86xEPE",
    "domain": "AI",
    "title": "一口气学会 Vibe Coding AI 编程！从开荒到做出第一个项目【附完整文档】【Cursor】【0基础教学】",
    "url": "http://www.bilibili.com/video/av116879800665673",
    "source": "Git源宝",
    "platform": "bilibili",
    "points": 497676,
    "published_at": "2026-07-08T03:10:00+00:00",
    "summary": "安装包+全部配套课程源码+学习资料\n\n领取方式：关注 + 私信【让我看看】！"
  },
  {
    "id": "bvid:BV1h3W76wEem",
    "domain": "AI",
    "title": "Claude(Code)桌面APP，保姆级全攻略，一期视频精通，顶级Agent软件长什么样？",
    "url": "http://www.bilibili.com/video/av117580048108571",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 484032,
    "published_at": "2026-11-08T09:14:07+00:00",
    "summary": "最近Claude桌面端（Claude Desktop） 有了一大波功能更新。随着一步步的迭代，它已经把 Claude Code 的编程、Claude Design 的设计，以及 Claude Cowork 的办公等核心能力，全部收入了同一个桌面客户端，特别是Claude Code已经从原本黑乎乎的命令行工具，进化成了桌面客户端的完全体形态。再搭配上超强的Opus5.5 模型，已经能称得上是地表顶级"
  },
  {
    "id": "bvid:BV13YRjBTEPb",
    "domain": "AI",
    "title": "Hermes Agent零基础、保姆级教程，小白也能轻松玩转",
    "url": "http://www.bilibili.com/video/av116503638706867",
    "source": "iwenwiki",
    "platform": "bilibili",
    "points": 441018,
    "published_at": "2026-05-02T06:51:59+00:00",
    "summary": "全B站最详细的Hermes Agent教程，从部署到玩转！零基础，小白也能轻松玩转Hermes Agent，真正的AI助手，恐怖如斯！"
  },
  {
    "id": "bvid:BV1VC7g6vE9f",
    "domain": "AI",
    "title": "Vibe Coding是什么？从AI模型、Agent到工作流，彻底搞懂AI编程工具",
    "url": "http://www.bilibili.com/video/av116796937997854",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 377232,
    "published_at": "2026-06-25T09:00:00+00:00",
    "summary": "作者知识星球：https://t.zsxq.com/ubYr8\n作者的第一个VibeCoding：https://github.com/cradiator/memory_map_visualizer"
  },
  {
    "id": "bvid:BV1vG8QzcE5X",
    "domain": "AI",
    "title": "Claude使用指南，claude code零基础教程，claude code安装配置到实战",
    "url": "http://www.bilibili.com/video/av114933744272468",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 359389,
    "published_at": "2025-07-30T02:00:00+00:00",
    "summary": "【配套资料】关注公众号：尚硅谷教育，回复“大模型”免费获取\n【课程简介】从概念到安装，再到Claude Code的具体使用，开发效率原地起飞！"
  },
  {
    "id": "bvid:BV1uronYREWR",
    "domain": "AI",
    "title": "MCP终极指南 - 从原理到实战，带你深入掌握MCP（基础篇）",
    "url": "http://www.bilibili.com/video/av114339210073708",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 337029,
    "published_at": "2025-04-15T00:59:13+00:00",
    "summary": "MCP终极指南 - 带你深入掌握MCP（基础篇）\n\n时间轴：\n01:05 MCP简要介绍\n02:47 安装 MCP Host（Cline）\n03:15 配置 Cline 用的 API Key\n06:01 第一个 MCP 问题\n06:31 概念解释：MCP Server 和 Tool\n09:13 配置 MCP Server\n14:19 使用 MCP Server\n15:24 MCP 交互流程详解\n1"
  },
  {
    "id": "bvid:BV1BvR1BtEFD",
    "domain": "AI",
    "title": "Vibe Coding纯小白教程：对AI说话就做出软件。手把手带你做出1个软件！",
    "url": "http://www.bilibili.com/video/av116521405780262",
    "source": "大牙大-",
    "platform": "bilibili",
    "points": 309804,
    "published_at": "2026-05-05T10:13:18+00:00",
    "summary": "🤔如果你最近也在想一件事：我一个完全不会代码的人，真的可以用 AI 为自己做出一个软件吗？\n🌟我的答案是：当然可以！\n\n📚我把自己这4个月Vibe Coding里最重要的经验，浓缩成了一次完整实操演示。\n不是只告诉你装什么工具，而是直接带你从0到1做出一个真正能运行的软件：怎么提第一次需求，怎么让AI稳定执行，怎么一步一步把项目推进下去。\n\n如果你刚开始对Vibe Coding感兴趣，那这条就是为"
  },
  {
    "id": "bvid:BV1uhVq69EVu",
    "domain": "AI",
    "title": "【2026最新Cursor使用教程】史上最强 AI 编程工具Cursor！Cursor保姆级使用教程！从入门到实战，零基础小白也能学会",
    "url": "http://www.bilibili.com/video/av116678943839396",
    "source": "有点子is丫",
    "platform": "bilibili",
    "points": 245147,
    "published_at": "2026-06-02T05:57:01+00:00",
    "summary": "【2026最新版】这绝对是B站讲的最好的Cursor全流程实战教程， 全程干货无废话，学完即就业！\n视频教程 附 所需源码 文档 软件"
  },
  {
    "id": "bvid:BV1TTR8BaEnL",
    "domain": "AI",
    "title": "Claude Code 零基础终极教程：安装、换模型、插件、Hooks、Skills、Subagents、实战项目一次讲透！",
    "url": "http://www.bilibili.com/video/av116529475622752",
    "source": "木子不写代码",
    "platform": "bilibili",
    "points": 219828,
    "published_at": "2026-05-07T08:00:00+00:00",
    "summary": "这是你能看到的最完整的 Claude Code 零基础系统教程。\n\n\n我们将深度拆解：\n\n1️⃣ 基础入门：安装、第三方模型接入、权限系统。\n\n2️⃣ 核心进阶：Tools、Hooks、Skills、Subagents 及自动化流程。\n\n3️⃣ 项目实战：从零构建一个真实可用的 AI 网页 App。\n\n\n视频跟到最后，你不只是学会写代码，而是掌握 AI 智能体的工作逻辑。我是木子，只提供 AI 时"
  },
  {
    "id": "bvid:BV15XDfBSE2t",
    "domain": "AI",
    "title": "ClaudeCode平替:OpenCode详细使用教程看这一个就够了（内含超详细安装文档+软件安装包）",
    "url": "http://www.bilibili.com/video/av116379604881806",
    "source": "鹏哥C语言",
    "platform": "bilibili",
    "points": 218119,
    "published_at": "2026-04-13T09:00:00+00:00",
    "summary": "opencodeopencode使用全攻略opencode教程opencode和claudecodeopencode使用技巧opencode实战opencode coworkopencode安装opencode开发opencode使用教程opencode教程opencode安装教程opencode使用全攻略opencode和claudecodeopencode skillsopencode插件op"
  },
  {
    "id": "bvid:BV1b5AeeGEFc",
    "domain": "AI",
    "title": "Cursor太贵？分享三个免费AI编程方案+海量编程技巧【如何看待AI编程】",
    "url": "http://www.bilibili.com/video/av114025056699722",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 162527,
    "published_at": "2025-02-18T13:13:51+00:00",
    "summary": "我试用了几十种AI编程辅助工具，找到了其中三个免费，并且效果最好的方案。 本期视频就来跟大家分享一下。视频中间会穿插很多AI编程工具的使用技巧，还有看待AI编程的一些个人思考。本期视频没有广告都是个人的经验干货，废话不多说我们直接开始。"
  },
  {
    "id": "bvid:BV1oG3w6wEZB",
    "domain": "AI",
    "title": "【Codex入门】10分钟速通Codex搞定Vibe Coding!",
    "url": "http://www.bilibili.com/video/av116992023462138",
    "source": "学姐潇潇",
    "platform": "bilibili",
    "points": 162381,
    "published_at": "2026-07-27T12:55:18+00:00",
    "summary": "因为我在刚开始的阶段，碰到了很多并不是零基础的教程，所以有了这期视频~"
  },
  {
    "id": "bvid:BV1eYPpeWEnT",
    "domain": "AI",
    "title": "Cursor + MCP = 王炸！彻底颠覆我的Cursor工作流，效率直接起飞",
    "url": "http://www.bilibili.com/video/av114073660301264",
    "source": "御风大世界",
    "platform": "bilibili",
    "points": 151999,
    "published_at": "2025-02-27T03:19:03+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1Qcg6zgEhU",
    "domain": "AI",
    "title": "【AI Agent实战】从零开始教你搭建Agent智能体，小白也能学会的保姆级教程！让你少走99%弯路！",
    "url": "http://www.bilibili.com/video/av114771105945944",
    "source": "讲AI的小坛",
    "platform": "bilibili",
    "points": 130423,
    "published_at": "2025-06-30T07:26:07+00:00",
    "summary": "【AI Agent实战】从零开始的智能体搭建，小白也能学会的保姆级教程！让你少走99%弯路，最简单易懂的大模型教程"
  },
  {
    "id": "bvid:BV1VQWb6eEeo",
    "domain": "AI",
    "title": "全网最详细的 AI 入门课：一期视频搞懂 58 个 AI 术语，从大模型到 Agent、MCP、Skill",
    "url": "http://www.bilibili.com/video/av117587144940374",
    "source": "亚里今天也要AI",
    "platform": "bilibili",
    "points": 124018,
    "published_at": "2026-11-09T15:20:10+00:00",
    "summary": "这可能是你看过的，最详细的 AI 入门课。\n一期视频，带你搞懂 AI 里最常见的 58 个概念和名词：从最基础的大模型、Token，到现在最火的 Agent、MCP、Skill，每一个都讲清楚它是什么、怎么工作，和其他概念有什么区别。\n五个部分循序渐进，最后用学到的词，一句一句读懂一页真的模型更新日志。\n\n00:00 开场\n00:27 课程路线：五个部分\n【第一部分 AI 和大模型是什么】\n00:"
  },
  {
    "id": "bvid:BV1woHQ6kEtv",
    "domain": "AI",
    "title": "【2026最新版】Workbuddy财务自动化办公实战教程，搭建数字员工，能够秒做账、报税、报销、出报表、做财务分析、编制预算、处理合并报表",
    "url": "http://www.bilibili.com/video/av117404038466491",
    "source": "Max极客菌",
    "platform": "bilibili",
    "points": 106771,
    "published_at": "2026-10-08T07:22:21+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1LjC7BmE8H",
    "domain": "AI",
    "title": "硅谷爆火AI神器Cursor教程！从入门到实战，轻松做图表、写文档、搞开发、自动化全能办公！",
    "url": "http://www.bilibili.com/video/av115536717484104",
    "source": "韩顺平",
    "platform": "bilibili",
    "points": 90044,
    "published_at": "2025-11-12T12:31:09+00:00",
    "summary": "《Cursor快速入门到实战》带你全面掌握Cursor！从安装配置到Chat对话、规则、提示词模板，再到数据可视化、文档生成、游戏开发、智能助手、Figma联动实战，全流程提升AI编程与办公效率，轻松打造高效智能开发环境。"
  },
  {
    "id": "bvid:BV1Yn336mEPi",
    "domain": "AI",
    "title": "operit教程：入门安卓最强大ai平台operitAI",
    "url": "http://www.bilibili.com/video/av116981789364416",
    "source": "玩家77625",
    "platform": "bilibili",
    "points": 83447,
    "published_at": "2026-07-25T22:19:42+00:00",
    "summary": "-"
  },
  {
    "id": "bvid:BV17Lap6VEUr",
    "domain": "AI",
    "title": "【全80集】Vibe Coding 零基础入门到实战教程，由浅入深（全程干货）",
    "url": "http://www.bilibili.com/video/av117353572468721",
    "source": "数据拾光屋",
    "platform": "bilibili",
    "points": 75509,
    "published_at": "2026-10-02T09:25:00+00:00",
    "summary": "本套教程专门为零基础学员而制，全程干货无废话，喜欢的小伙伴记得点赞三连喔 ~"
  },
  {
    "id": "bvid:BV1urWX6bEnM",
    "domain": "AI",
    "title": "折腾一年，我把Agent自动化系统开源了",
    "url": "http://www.bilibili.com/video/av117602563196687",
    "source": "数字生命卡兹克",
    "platform": "bilibili",
    "points": 62635,
    "published_at": "2026-11-12T10:00:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1SwyXzoEms",
    "domain": "AI",
    "title": "狂烧上万元，我用 AI 做了 500 多个网站！",
    "url": "http://www.bilibili.com/video/av117666283002439",
    "source": "程序员鱼皮",
    "platform": "bilibili",
    "points": 53997,
    "published_at": "2026-11-23T14:51:52+00:00",
    "summary": "我的第二个出海产品 VibeFather 来了，几百个现成的网站模板，让你快速通过 AI 编程工具做出同款网站，提供完整提示词和设计规范文档，让 Vibe Coding 又快又省 tokens。\n模板大全：vibefather.ai\n开源指路：github.com/liyupi/awesome-vibe-coding-websites\n编程学习教程+实战项目+简历模板：codefather.cn\n"
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 51906,
    "published_at": "2026-10-30T11:52:06+00:00",
    "summary": "一句话，让 AI 帮我们完成第一个 STM32C5 程序！🚀\n本期我们一起认识 AI Agent，学习如何描述开发需求，并借助开源的 STM32C5DevSkills，让 AI 完成工程创建、芯片配置、代码编写和编译烧录，让律动小板上的小灯闪烁起来！\n也特别感谢 @意法半导体中国   对本系列教程的支持～下期我们再亲手走一遍开发流程，把 Agent 替我们完成的工作，一步步搞明白！"
  },
  {
    "id": "bvid:BV1SqdeBnEvV",
    "domain": "AI",
    "title": "Cursor助手｜Cursor自定义模型API｜0门槛永久免费的cursor byok",
    "url": "http://www.bilibili.com/video/av116415373778266",
    "source": "leookun",
    "platform": "bilibili",
    "points": 50939,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV1TyfuBnEEY",
    "domain": "AI",
    "title": "ClaudeCode接入第三方中转API使用官方模型配置教程；省下一半费用还能用官方模型",
    "url": "http://www.bilibili.com/video/av116102092822203",
    "source": "掌舵者AI实验室",
    "platform": "bilibili",
    "points": 50489,
    "published_at": "2026-02-20T08:52:21+00:00",
    "summary": "很多小伙伴问怎么用中转API调用Claude官方模型， 本期视频手把手教你配置。"
  },
  {
    "id": "bvid:BV1thQPYfEYC",
    "domain": "AI",
    "title": "全流程演示Cursor + Blender MCP实现自动3D建模",
    "url": "http://www.bilibili.com/video/av114155835103525",
    "source": "Next蔡蔡",
    "platform": "bilibili",
    "points": 44864,
    "published_at": "2025-03-13T15:31:17+00:00",
    "summary": "自动3D建模这个例子，是不是让大家一下子就看懂MCP的用途了。\n.\n后面会实测更多Cursor+MCP的更多玩法，欢迎继续围观\n.\n欢迎加入我的知识星球，有问必答：https://t.zsxq.com/fD4Fb\n.\nblender mcp项目：https://github.com/ahujasid/blender-mcp/tree/main"
  },
  {
    "id": "bvid:BV1NddKBvEsY",
    "domain": "AI",
    "title": "claude code 桌面端安装并且配置第三方api使用教程，想体验的尽早吧，因为这公司可能不知道哪天抽风就会禁用了！#claude #ai #人工智能",
    "url": "http://www.bilibili.com/video/av116535968466799",
    "source": "菜鸡的老黎",
    "platform": "bilibili",
    "points": 43525,
    "published_at": "2026-05-07T23:56:28+00:00",
    "summary": "claude code 桌面端安装并且配置第三方api使用教程，想体验的尽早吧，因为这公司可能不知道哪天抽风就会禁用了！#claude #ai #人工智能 #agent"
  },
  {
    "id": "bvid:BV1T3jwzrEq2",
    "domain": "AI",
    "title": "用Cursor 1小时开发了个记账App，这是我踩过的所有坑",
    "url": "http://www.bilibili.com/video/av114407879218778",
    "source": "废才俱乐部Club",
    "platform": "bilibili",
    "points": 42435,
    "published_at": "2025-04-27T03:56:08+00:00",
    "summary": "我用了两个礼拜摸索和学习了 AI 编程，并且用了一个多小时开发了一款记账 App。虽然产品很简单，但是中间的开发过程，经验、思考以及我踩过的坑值得分享给你们。\n\n以下是速览：\n小白可以成为独立开发者，AI 编程让产品开发的门槛降低\n独立开发者需要 Know-how，并不是什么都可以完全交给 AI\nAI不能 “一健” 生成完整的产品，需要人机协作，耐心的慢慢打磨\n提示词框架/Cursor Rule "
  },
  {
    "id": "bvid:BV1XiD5BQEAj",
    "domain": "AI",
    "title": "Claude Code 接入微信、一行命令把Claude Code装进微信、保姆级教程、微信支持Claude Code（cc-connect）远程开发",
    "url": "http://www.bilibili.com/video/av116350093694897",
    "source": "下班学AI",
    "platform": "bilibili",
    "points": 41724,
    "published_at": "2026-04-05T04:02:16+00:00",
    "summary": "【别再看电脑了！】一行命令，让Claude Code实现远程调用🔥\n还在守着电脑终端敲Prompt？太Low了！今天手把手教你用 cc-connect 把Claude Code接入即时通讯工具，实现远程开发。\n👉 本期视频你将学到：\n1️⃣ 一行命令极速部署，无需复杂后端\n2️⃣ 手机端直接操控：发语音、发文字，AI帮你写代码、修Bug\n3️⃣ 远程开发实战：躺在沙发上用手机调优项目\n从此手机就是"
  },
  {
    "id": "bvid:BV1sQaL6vEkb",
    "domain": "AI",
    "title": "小白向，ai入门第一课：agent的部署和使用！",
    "url": "http://www.bilibili.com/video/av117349378166797",
    "source": "沈三殊",
    "platform": "bilibili",
    "points": 35772,
    "published_at": "2026-09-28T15:30:36+00:00",
    "summary": "详细的agent部署介绍：https://pan.quark.cn/s/3846914c6da7\n欢迎来到ai的世界！！\n有疑问欢迎私信。"
  },
  {
    "id": "bvid:BV1qbWR6LEUm",
    "domain": "AI",
    "title": "【中配】我们只有一条规则……绝不重启这台服务器 - BugX",
    "url": "http://www.bilibili.com/video/av117603200795527",
    "source": "AI译片君",
    "platform": "bilibili",
    "points": 32842,
    "published_at": "2026-11-12T11:26:42+00:00",
    "summary": "原视频：We Had One Rule...NEVER Restart This Server\n原作者：BugX\n发布日期：2026-11-08\n视频链接：https://www.youtube.com/watch?v=qsSSpg0KGsg\n\n一个神秘服务器Legacy01，无档案记录，却默默运行了2561天。员工间流传一条铁律：绝对不能重启。新员工接手清理旧设施，查不到任何用途文档，资深工程师"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 31383,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30030,
    "published_at": "2025-07-16T13:10:54+00:00",
    "summary": "Cursor用不了？三款AI编程工具完美代替Cursor\naugmentCode\nTrae\nKiro"
  },
  {
    "id": "bvid:BV1g6fdYcEes",
    "domain": "AI",
    "title": "Cursor从小白到专家-第19课：如何用Cursor开发安卓APP？",
    "url": "http://www.bilibili.com/video/av113888322524233",
    "source": "Next蔡蔡",
    "platform": "bilibili",
    "points": 29096,
    "published_at": "2025-01-25T09:40:12+00:00",
    "summary": "今天第19课分享如何用Cursor开发安卓APP。\n.\n开发安卓APP和开发iOS APP在整体流程上其实差不多，区别主要在于技术栈、开发工具，以及上架应用商店所需材料的不同，所以这期视频更多放在两者的差别上，共同点没有赘述太多。"
  },
  {
    "id": "bvid:BV1spTy6DEb4",
    "domain": "AI",
    "title": "Claude code接管科研全流程：cc-kaiti 带你从 0 走到开题报告和答辩 PPT",
    "url": "http://www.bilibili.com/video/av116866278233889",
    "source": "做科研的大师兄",
    "platform": "bilibili",
    "points": 26715,
    "published_at": "2026-07-05T07:53:28+00:00",
    "summary": "十二年科研经验加持的课题开题Skill，从零开始到拿到一份完整的开题报告及开题PPT，仅需一天！\n\n本次视频分享的cc-kaiti这个skill文件及配套的资料包，在后台私我“cc开题”获取~"
  },
  {
    "id": "bvid:BV1VqHM6iEXn",
    "domain": "AI",
    "title": "从零实现自己的agent第十一期：多agent协作",
    "url": "http://www.bilibili.com/video/av117496514418485",
    "source": "小单说AI",
    "platform": "bilibili",
    "points": 21075,
    "published_at": "2026-10-25T02:00:00+00:00",
    "summary": "源码地址放这里了：\n📦 教学仓库：https:// github.com/TheSyart/claude-agent-examples\n⚔️ 实战项目：https://github.com/TheSyart/emperor-agent\n我会持续更新 Agent 教学与实战内容。\n觉得有用的话，帮忙点个 Star ⭐\n谢谢大家支持。"
  },
  {
    "id": "bvid:BV1k9WE6HEEz",
    "domain": "AI",
    "title": "26年底，Agent，咋用？？",
    "url": "http://www.bilibili.com/video/av117581138624733",
    "source": "Sugar王子飏",
    "platform": "bilibili",
    "points": 20504,
    "published_at": "2026-11-08T13:54:39+00:00",
    "summary": "这期视频由 Opus 5.5 大人主导完成，和上期 GPT 6 Astra 做的视频，能看出来进步嘛。\n\n在我这，GPT 真的只配画图 和 当 Subagents，是真滴笨蛋啊"
  },
  {
    "id": "bvid:BV1yyQEBdEkm",
    "domain": "AI",
    "title": "【2026B站最全】Claude Code+软件测试实操教程!看完我直接删了收藏夹所有测试教程,从账号注册到Plan驱动测试项目,小白3天上手！",
    "url": "http://www.bilibili.com/video/av116408092525631",
    "source": "软件测试大神",
    "platform": "bilibili",
    "points": 15767,
    "published_at": "2026-04-15T09:55:02+00:00",
    "summary": "配套资料👉：https://b23.tv/qvhxmaQ\n包括:AI测试网站，几十个AI场景测试完整流程，skil文档，测试八股文，项目源码，测试用例模板，工具安装包，学习计划表，学习路线，100g测试新人资料包等等，资料百分百免费，放心领取~"
  },
  {
    "id": "bvid:BV1Yhb66LEaF",
    "domain": "AI",
    "title": "3分钟，教你什么是vibe coding",
    "url": "http://www.bilibili.com/video/av117115000524101",
    "source": "开pro",
    "platform": "bilibili",
    "points": 15641,
    "published_at": "2026-08-18T06:12:25+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1DSFeeqEck",
    "domain": "AI",
    "title": "Cursor从小白到专家-第20课：Cursor记住的对话太短？四种方法增强上下文管理",
    "url": "http://www.bilibili.com/video/av113928420005852",
    "source": "Next蔡蔡",
    "platform": "bilibili",
    "points": 14671,
    "published_at": "2025-02-01T11:39:40+00:00",
    "summary": "在多轮对话后，如果大家发现Cursor写的代码开始不尽人意，那么很可能是对话超出上下文限制了。\n.\n上下文限制是AI模型的通病之一，即使Cursor官方人员也表示他们还没找到针对“无限上下文”的解决方案。所以今天这条视频，并不是，也没有能力从根本上解决这个问题，而是给大家分享四种增强上下文管理的方法，让Cursor不那么“健忘”：\n.\n方法一：Summarized Composers\n方法二：Op"
  },
  {
    "id": "bvid:BV1rCJdzFEQg",
    "domain": "AI",
    "title": "让AI帮你干活：WindowsMCP安装和使用！",
    "url": "http://www.bilibili.com/video/av115242814212549",
    "source": "磊哥AI实战",
    "platform": "bilibili",
    "points": 13903,
    "published_at": "2025-09-22T00:00:00+00:00",
    "summary": "AI 自动操作你的电脑，解放双手，提升工作效率。"
  },
  {
    "id": "bvid:BV1f11xziErx",
    "domain": "AI",
    "title": "11月最新Claude防封号最安全的!环境配置、账号注册、订阅会员保姆级教程，新手看完直接上手，让你少走99%弯路！",
    "url": "http://www.bilibili.com/video/av117687757837790",
    "source": "大模型开发_AI",
    "platform": "bilibili",
    "points": 12429,
    "published_at": "2026-11-27T09:48:58+00:00",
    "summary": "11月最新Claude防封号最安全的!环境配置、账号注册、订阅会员保姆级教程，新手看完直接上手，让你少走99%弯路！！"
  },
  {
    "id": "hn:50611576",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Reinstates Jensen Huang as CEO",
    "url": "https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html",
    "source": "jaz",
    "platform": "hackernews",
    "points": 2869,
    "published_at": "2026-11-23T14:00:18+00:00",
    "summary": ""
  },
  {
    "id": "hn:50611588",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang Reinstated as Nvidia CEO",
    "url": "https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director",
    "source": "alanwong",
    "platform": "hackernews",
    "points": 1714,
    "published_at": "2026-11-23T14:01:23+00:00",
    "summary": ""
  },
  {
    "id": "hn:50698903",
    "domain": "AI 算力 / 半导体",
    "title": "Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs",
    "url": "https://github.com/QuixiAI/nvdriver",
    "source": "rreyes1979",
    "platform": "hackernews",
    "points": 919,
    "published_at": "2026-11-30T12:24:47+00:00",
    "summary": ""
  },
  {
    "id": "hn:50689389",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege",
    "url": "https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/",
    "source": "DeepLogin",
    "platform": "hackernews",
    "points": 374,
    "published_at": "2026-11-29T16:24:27+00:00",
    "summary": ""
  },
  {
    "id": "hn:50690625",
    "domain": "AI 算力 / 半导体",
    "title": "Four federal cases trace $974M in Nvidia chips and servers to China",
    "url": "https://ailately.com/articles/chip-smuggling-route-to-china",
    "source": "ryanedennis",
    "platform": "hackernews",
    "points": 335,
    "published_at": "2026-11-29T18:28:11+00:00",
    "summary": ""
  },
  {
    "id": "hn:50638503",
    "domain": "AI 算力 / 半导体",
    "title": "Show HN: Old Nvidia and ATI tech demos, running again in the browser",
    "url": "https://gpu-demo-gallery.pages.dev/",
    "source": "arkits",
    "platform": "hackernews",
    "points": 358,
    "published_at": "2026-11-25T04:31:48+00:00",
    "summary": ""
  },
  {
    "id": "hn:50694304",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia reportedly cuts gaming GPU supply by another 20-30% for Q4",
    "url": "https://videocardz.com/newz/nvidia-reportedly-cuts-gaming-gpu-supply-by-another-20-30-for-q4",
    "source": "extasetoi12",
    "platform": "hackernews",
    "points": 288,
    "published_at": "2026-11-30T00:53:27+00:00",
    "summary": ""
  },
  {
    "id": "hn:50626861",
    "domain": "AI 算力 / 半导体",
    "title": "Who in Washington owns and trades Nvidia stock",
    "url": "https://www.kadoa.com/congress/insights/trump-nvidia",
    "source": "hubraumhugo",
    "platform": "hackernews",
    "points": 293,
    "published_at": "2026-11-24T11:51:05+00:00",
    "summary": ""
  },
  {
    "id": "hn:50581438",
    "domain": "AI 算力 / 半导体",
    "title": "US SEC's Nvidia probe is examining potential accounting issues – sources",
    "url": "https://www.marketscreener.com/news/us-sec-s-nvidia-probe-is-examining-potential-accounting-issues-sources-say-ce785ed3dd8ff627",
    "source": "ftchd",
    "platform": "hackernews",
    "points": 309,
    "published_at": "2026-11-20T20:22:41+00:00",
    "summary": ""
  },
  {
    "id": "hn:50630245",
    "domain": "AI 算力 / 半导体",
    "title": "Ex-Nvidia partner Megaspeed hit with U.S. Commerce Department export ban",
    "url": "https://www.upi.com/Top_News/US/2026/11/24/NVIDIA-partner-Megaspeed/1701795520063/",
    "source": "nephihaha",
    "platform": "hackernews",
    "points": 132,
    "published_at": "2026-11-24T16:08:29+00:00",
    "summary": ""
  },
  {
    "id": "hn:50706892",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia says more than 200k GPUs to be deployed at AI sites in Israel by 2030",
    "url": "https://www.reuters.com/world/middle-east/nvidia-says-more-than-200000-gpus-be-deployed-ai-sites-israel-by-2030-2026-11-30/",
    "source": "tartoran",
    "platform": "hackernews",
    "points": 33,
    "published_at": "2026-11-30T21:43:30+00:00",
    "summary": ""
  },
  {
    "id": "hn:50704706",
    "domain": "AI 算力 / 半导体",
    "title": "Trump Admits He Lied to Nvidia Board About Jensen Huang",
    "url": "https://newrepublic.com/post/218391/donald-trump-jensen-huang-broke-law-nvidia-board",
    "source": "speckx",
    "platform": "hackernews",
    "points": 30,
    "published_at": "2026-11-30T19:24:25+00:00",
    "summary": ""
  },
  {
    "id": "hn:50479721",
    "domain": "AI 算力 / 半导体",
    "title": "TSMC Hacked",
    "url": "https://www.sec.gov/Archives/edgar/data/1046179/000104617926000800/a20261112statementregardin.htm",
    "source": "gmays",
    "platform": "hackernews",
    "points": 115,
    "published_at": "2026-11-13T07:39:55+00:00",
    "summary": ""
  },
  {
    "id": "hn:50716693",
    "domain": "AI 算力 / 半导体",
    "title": "Read Nvidia CEO Jensen Huang Opening Statement",
    "url": "https://thehill.com/homenews/house/6250733-nvidia-ceo-jensen-huang-opening-statement-read-here/",
    "source": "xnx",
    "platform": "hackernews",
    "points": 15,
    "published_at": "2026-12-01T16:05:36+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.eetimes.com/metasilicon-at-electronica-2026-cto-on-automotive-cis-ai-vision-global-shutter-roadmap/",
    "domain": "AI 算力 / 半导体",
    "title": "MetaSilicon at electronica 2026: CTO on Automotive CIS, AI Vision, Global-Shutter Roadmap",
    "url": "https://www.eetimes.com/metasilicon-at-electronica-2026-cto-on-automotive-cis-ai-vision-global-shutter-roadmap/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T18:56:13+00:00",
    "summary": "MetaSilicon debuts at electronica 2026 with automotive CIS, edge-AI vision and global-shutter plans—watch CTO Zheng Jianhua outline the roadmap. The post MetaSilicon at electronica 2026: CTO on Automo"
  },
  {
    "id": "rss:https://www.eetimes.com/sowing-the-seeds-of-farm-autonomy/",
    "domain": "AI 算力 / 半导体",
    "title": "Sowing the Seeds of Farm Autonomy",
    "url": "https://www.eetimes.com/sowing-the-seeds-of-farm-autonomy/",
    "source": "Anne-Françoise Pelé",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T16:10:16+00:00",
    "summary": "Agriculture is a proving ground for autonomous systems. The post Sowing the Seeds of Farm Autonomy appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/direct-800v-to-6v-conversion-for-ai-compute-infrastructure/",
    "domain": "AI 算力 / 半导体",
    "title": "Direct 800V-to-6V Conversion for AI Compute Infrastructure",
    "url": "https://www.eetimes.com/direct-800v-to-6v-conversion-for-ai-compute-infrastructure/",
    "source": "Marco Ruggeri, Director of Power System Architecture, Pietro Scalia, Head of Power System Marketing and Architecture, Gowri Sankaravarma Kuricheti, Principal System Engineer, Durga Rao N K, Senior Staff System Engineer, Renesas Electronics Corporation",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T15:00:00+00:00",
    "summary": "AI&#8217;s rapid expansion is transforming the electrical architecture of data centers as demands from all components are driving rack power levels beyond what can be served by coventional server infr"
  },
  {
    "id": "rss:https://www.eetimes.com/accelerating-llm-inference-for-physical-ai-with-speculative-decoding/",
    "domain": "AI 算力 / 半导体",
    "title": "Accelerating LLM Inference for Physical AI with Speculative Decoding",
    "url": "https://www.eetimes.com/accelerating-llm-inference-for-physical-ai-with-speculative-decoding/",
    "source": "Prasad Naik Software Engineer, Platform Architecture, SiMa.ai // Florian Voss Senior Machine Learning Engineer, SiMa.ai // David Olsen Senior Manager, Product Marketing, SiMa.ai",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T15:00:00+00:00",
    "summary": "For Physical AI applications, responsive on-device intelligence is essential, yet traditional Large Language Model (LLM) inference can struggle to deliver fast responses within tight power and memory "
  },
  {
    "id": "rss:https://www.eetimes.com/understanding-accuracy-and-resolution-for-magnetic-angle-sensors/",
    "domain": "AI 算力 / 半导体",
    "title": "Understanding Accuracy and Resolution for Magnetic Angle Sensors",
    "url": "https://www.eetimes.com/understanding-accuracy-and-resolution-for-magnetic-angle-sensors/",
    "source": "Monolithic Power Systems, Inc. (MPS)",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T14:00:00+00:00",
    "summary": "Learn how magnetic angle sensor accuracy and resolution affect position measurement, and explore key factors for precise, reliable sensing applications. The post Understanding Accuracy and Resolution "
  },
  {
    "id": "rss:https://www.eetimes.com/before-quantum-computers-scale-someone-has-to-test-the-chips/",
    "domain": "AI 算力 / 半导体",
    "title": "Before Quantum Computers Scale, Someone Has to Test the Chips",
    "url": "https://www.eetimes.com/before-quantum-computers-scale-someone-has-to-test-the-chips/",
    "source": "Pat Brans",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T09:26:18+00:00",
    "summary": "QuantaMap and OrangeQS are tackling complementary problems: measuring qubit performance and finding the physical defects that might explain it. The post Before Quantum Computers Scale, Someone Has to "
  },
  {
    "id": "rss:https://www.eetimes.com/canada-tackles-lab-to-fab-skills-gap/",
    "domain": "AI 算力 / 半导体",
    "title": "Canada Tackles Lab-to-Fab Skills Gap",
    "url": "https://www.eetimes.com/canada-tackles-lab-to-fab-skills-gap/",
    "source": "Gary Hilson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T00:00:00+00:00",
    "summary": "Hands-on training, accessible prototyping and testing facilities, and a larger base of Canadian employers could keep homegrown chip talent from leaving. The post Canada Tackles Lab-to-Fab Skills Gap a"
  },
  {
    "id": "rss:https://www.eetimes.com/scaling-physical-ai-requires-more-memory-bandwidth/",
    "domain": "AI 算力 / 半导体",
    "title": "Scaling Physical AI Requires More Memory Bandwidth",
    "url": "https://www.eetimes.com/scaling-physical-ai-requires-more-memory-bandwidth/",
    "source": "Soham Mondal",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T19:44:05+00:00",
    "summary": "Physical AI is memory-bound: Why AVs and robots need LPDDR6 and 1–2 TB/s. The post Scaling Physical AI Requires More Memory Bandwidth appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/ul-217-smoke-detector-module-with-nuisance-detection/",
    "domain": "AI 算力 / 半导体",
    "title": "UL-217 Smoke Detector Module with Nuisance Detection",
    "url": "https://www.eetimes.com/ul-217-smoke-detector-module-with-nuisance-detection/",
    "source": "Analog Devices, Inc.",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T15:00:00+00:00",
    "summary": "Modern smoke alarms must detect multiple fire types quickly while avoiding false alarms caused by everyday activities such as cooking. This paper explains a practical photoelectric reference design th"
  },
  {
    "id": "rss:https://www.eetimes.com/heronic-uses-ai-to-bring-specialized-ai-hardware-within-reach-for-small-volumes/",
    "domain": "AI 算力 / 半导体",
    "title": "Heronic Uses AI to Bring Specialized AI Hardware Within Reach for Small Volumes",
    "url": "https://www.eetimes.com/heronic-uses-ai-to-bring-specialized-ai-hardware-within-reach-for-small-volumes/",
    "source": "Sally Ward-Foxton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T13:05:00+00:00",
    "summary": "AI is bringing custom chips closer to the user, Heronic CEO Alex Montgomerie-Corcoran told EE Times. The post Heronic Uses AI to Bring Specialized AI Hardware Within Reach for Small Volumes appeared f"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cpus/intel-teases-next-gen-nova-lake-cpus-as-intel-core-ultra-series-4-chips-are-arriving-soon-expected-to-be-revealed-in-january",
    "domain": "AI 算力 / 半导体",
    "title": "Intel teases next-gen Nova Lake CPUs as Intel Core Ultra Series 4",
    "url": "https://www.tomshardware.com/pc-components/cpus/intel-teases-next-gen-nova-lake-cpus-as-intel-core-ultra-series-4-chips-are-arriving-soon-expected-to-be-revealed-in-january",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T18:38:18+00:00",
    "summary": "Intel teased its next-gen Nova Lake CPUs, branding them Core Ultra Series 4 and saying that they'll be \"arriving soon.\""
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/gaming-laptops/this-sub-usd900-asus-v16-gaming-laptop-packs-an-rtx-5050-gpu-along-with-a-vibrant-16-inch-144hz-display-still-usd750-off-at-best-buy",
    "domain": "AI 算力 / 半导体",
    "title": "This sub-$900 Asus V16 gaming laptop packs an RTX 5050 GPU along with a vibrant 16-inch 144Hz display",
    "url": "https://www.tomshardware.com/laptops/gaming-laptops/this-sub-usd900-asus-v16-gaming-laptop-packs-an-rtx-5050-gpu-along-with-a-vibrant-16-inch-144hz-display-still-usd750-off-at-best-buy",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T17:50:07+00:00",
    "summary": "Grab a budget gaming laptop with an Nvidia RTX 5050 GPU for less than $900."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cpus/intel-upgrades-bundle-cpu-coolers-for-14th-gen-cpus-new-rh3-and-rm3-stock-coolers-surface-ahead-of-expected-raptor-lake-next-reveal-next-year",
    "domain": "AI 算力 / 半导体",
    "title": "Intel upgrades bundled CPU coolers for 14th-Gen CPUs",
    "url": "https://www.tomshardware.com/pc-components/cpus/intel-upgrades-bundle-cpu-coolers-for-14th-gen-cpus-new-rh3-and-rm3-stock-coolers-surface-ahead-of-expected-raptor-lake-next-reveal-next-year",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T16:45:00+00:00",
    "summary": "Intel is updating the bundled coolers it offers for select 14th-Gen Raptor Lake Refresh CPUs, perhaps ahead of the reportedly Raptor Lake Next reveal we could see next year."
  },
  {
    "id": "rss:https://www.tomshardware.com/networking/routers/amazon-launches-eero-enterprise-hardware-subscription-service-brings-consumer-centric-simplicity-to-enterprise-wi-fi-networks",
    "domain": "AI 算力 / 半导体",
    "title": "Amazon launches Eero Enterprise hardware subscription service",
    "url": "https://www.tomshardware.com/networking/routers/amazon-launches-eero-enterprise-hardware-subscription-service-brings-consumer-centric-simplicity-to-enterprise-wi-fi-networks",
    "source": "Brandon Hill",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T16:11:40+00:00",
    "summary": "Eero Enterprise runs on a mix of existing Eero consumer Wi-Fi and new dedicated enterprise-grade switches."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/jensen-huang-says-he-didnt-know-alice-huang-was-a-spy-denies-involvement-in-chip-smuggling-nvidia-chief-releases-5-page-statement-for-private-session-with-house-select-committee-on-china",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang says he didn’t know Alice Huang was a spy, denies involvement in chip smuggling",
    "url": "https://www.tomshardware.com/tech-industry/policy/jensen-huang-says-he-didnt-know-alice-huang-was-a-spy-denies-involvement-in-chip-smuggling-nvidia-chief-releases-5-page-statement-for-private-session-with-house-select-committee-on-china",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T15:42:36+00:00",
    "summary": "The statement details some of Jensen Huang's personal history, the story of Nvidia, and the CEO's views on the use of American AI hardware across the world."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/grab-an-rtx-5070-gaming-pc-with-32gb-ddr5-for-usd1-899-99-right-now-saving-usd400-abs-pre-built-from-newegg-ships-with-a-20-core-intel-cpu-and-a-1tb-ssd",
    "domain": "AI 算力 / 半导体",
    "title": "Grab an RTX 5070 gaming PC with 32GB DDR5 for $1,899.99 right now, saving $400",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/grab-an-rtx-5070-gaming-pc-with-32gb-ddr5-for-usd1-899-99-right-now-saving-usd400-abs-pre-built-from-newegg-ships-with-a-20-core-intel-cpu-and-a-1tb-ssd",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T14:21:10+00:00",
    "summary": "Secure this 1440p and 4K capable gaming PC from Newegg's ABS brand for just $1,899.99. This pre-built comes with a 20-core Intel CPU, an Nvidia GeForce RTX 5070, a 1TB SSD, and 32GB of DDR5 RAM."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/drones/enthusiast-creates-3d-printed-fpv-drone-for-sabotaging-flock-cameras-completely-normal-spray-painting-drone-hilariously-disguised-as-cosmetic-repair-vehicle-for-ai-powered-mass-surveillance-camera",
    "domain": "AI 算力 / 半导体",
    "title": "Enthusiast creates 3D-printed FPV drone for sabotaging Flock cameras",
    "url": "https://www.tomshardware.com/tech-industry/drones/enthusiast-creates-3d-printed-fpv-drone-for-sabotaging-flock-cameras-completely-normal-spray-painting-drone-hilariously-disguised-as-cosmetic-repair-vehicle-for-ai-powered-mass-surveillance-camera",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T13:22:16+00:00",
    "summary": "All things drones enthusiast Hoarder Sam has demonstrated their DeFlock drone design. Heaven forbid this tech is used to sabotage surveillance cameras."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/valve-cancels-steams-february-2027-next-fest-as-it-faces-deluge-of-ai-generated-games-platform-promises-to-make-improvements-to-event-format",
    "domain": "AI 算力 / 半导体",
    "title": "Valve cancels Steam's February 2027 Next Fest as it faces deluge of AI-generated games",
    "url": "https://www.tomshardware.com/video-games/valve-cancels-steams-february-2027-next-fest-as-it-faces-deluge-of-ai-generated-games-platform-promises-to-make-improvements-to-event-format",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T12:59:11+00:00",
    "summary": "The popular gaming platform is making major changes as it teams face delays due to the massive number of games made with AI awaiting approval."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/nvidia-announced-expanded-national-security-and-export-controls-compliance-programs-company-hiring-three-new-compliance-roles-reporting-to-ceo",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia announces expanded National Security and Export Controls Compliance programs",
    "url": "https://www.tomshardware.com/tech-industry/policy/nvidia-announced-expanded-national-security-and-export-controls-compliance-programs-company-hiring-three-new-compliance-roles-reporting-to-ceo",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T12:00:00+00:00",
    "summary": "The company opened three new positions — Chief Compliance Officer, Chief Security Office, and Vice President of Global Intelligence/National Security (GINS) — to help the company stay out of trouble."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/servers/ambitious-homelabber-dumps-five-online-storage-services-for-coffee-table-data-center-with-9tb-of-local-storage-ryzen-9-5900-desktop-hp-envy-laptop-and-google-pixel-smartphone-rig-replace-four-gdrives-and-icloud",
    "domain": "AI 算力 / 半导体",
    "title": "Ambitious homelabber builds 9TB data center inside coffee table, ditching cloud five subscriptions for local storage",
    "url": "https://www.tomshardware.com/desktops/servers/ambitious-homelabber-dumps-five-online-storage-services-for-coffee-table-data-center-with-9tb-of-local-storage-ryzen-9-5900-desktop-hp-envy-laptop-and-google-pixel-smartphone-rig-replace-four-gdrives-and-icloud",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T11:30:19+00:00",
    "summary": "A crafty homelabber has shared some images and details of their new coffee table data center (CTDC) design."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/usb/best-usb-charger-power-bank-deals-2026",
    "domain": "AI 算力 / 半导体",
    "title": "Best USB charger and power bank deals 2026",
    "url": "https://www.tomshardware.com/peripherals/usb/best-usb-charger-power-bank-deals-2026",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T23:54:37+00:00",
    "summary": "From single-port 15W chargers to 25K mAh 220W power banks, we found some of the best deals to keep your electronics charged and ready to go."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/nab-an-acer-predator-orion-gaming-pc-loaded-with-an-rtx-5070-ti-an-intel-core-ultra-7-and-32-gb-of-ram-at-an-all-time-low-price-with-usd460-off-save-big-on-a-machine-capable-of-4k-ray-traced-graphics",
    "domain": "AI 算力 / 半导体",
    "title": "Nab an Acer Predator Orion gaming PC loaded with an RTX 5070 Ti, an Intel Core Ultra 7, and 32 GB of RAM for $460 off",
    "url": "https://www.tomshardware.com/pc-components/nab-an-acer-predator-orion-gaming-pc-loaded-with-an-rtx-5070-ti-an-intel-core-ultra-7-and-32-gb-of-ram-at-an-all-time-low-price-with-usd460-off-save-big-on-a-machine-capable-of-4k-ray-traced-graphics",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T23:50:23+00:00",
    "summary": "Nab an Acer Predator Orion gaming PC loaded with an RTX 5070 Ti, an Intel Core Ultra 7, and 32 GB of RAM for just $2,439.99 — save $460 on a machine capable of 4K raytraced graphics"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ram/best-ram-memory-deals-ddr5-ddr4-2026-discount",
    "domain": "AI 算力 / 半导体",
    "title": "Best Cyber Monday RAM deals 2026",
    "url": "https://www.tomshardware.com/pc-components/ram/best-ram-memory-deals-ddr5-ddr4-2026-discount",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T23:25:04+00:00",
    "summary": "We're rounding up the best Cyber Monday RAM deals from retailers across the U.S. here."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/best-ssd-deals-discounts-2026-deal",
    "domain": "AI 算力 / 半导体",
    "title": "Best Cyber Monday SSD deals 2026",
    "url": "https://www.tomshardware.com/pc-components/ssds/best-ssd-deals-discounts-2026-deal",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T23:01:54+00:00",
    "summary": "We've rounded up the best Cyber Monday SSD deals to help you expand your PC's storage without breaking the bank."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/grab-an-all-amd-rx-9070-xt-gaming-pc-for-usd600-off-packs-a-ryzen-7-7800x3d-and-32-gb-of-ddr5-ram",
    "domain": "AI 算力 / 半导体",
    "title": "Grab an all-AMD RX 9070 XT gaming PC for $600 off",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/grab-an-all-amd-rx-9070-xt-gaming-pc-for-usd600-off-packs-a-ryzen-7-7800x3d-and-32-gb-of-ddr5-ram",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T22:26:26+00:00",
    "summary": "The iBuypower RDY Element 9 Pro R08V2 is an all-AMD rig with a Ryzen 7 7800X3D processor, an RX 9070 XT graphics card, and 32 GB of RAM currently going for a mere $2,349 with promo code CYBERWEEK."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/hdds/best-hard-drive-hdd-deals-2026-wd-seagate-toshiba",
    "domain": "AI 算力 / 半导体",
    "title": "Best Cyber Monday hard drive deals 2026",
    "url": "https://www.tomshardware.com/pc-components/hdds/best-hard-drive-hdd-deals-2026-wd-seagate-toshiba",
    "source": "Paul Alcorn",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T21:54:54+00:00",
    "summary": "These are the best Cyber Monday HDD deals, guaranteed to expand your PC's storage without emptying your wallet in 2026. We're constantly updating this list with the best deals across all retailers."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/asus-rog-g700-prebuilt-gaming-pc-with-an-rtx-5080-is-usd500-off-4k-powerhouse-includes-core-7-270k-2tb-of-storage-and-32-gb-of-ram-for-usd3-299-99",
    "domain": "AI 算力 / 半导体",
    "title": "Asus' ROG G700 prebuilt gaming PC with an RTX 5080 is $500 off",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/asus-rog-g700-prebuilt-gaming-pc-with-an-rtx-5080-is-usd500-off-4k-powerhouse-includes-core-7-270k-2tb-of-storage-and-32-gb-of-ram-for-usd3-299-99",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T20:47:53+00:00",
    "summary": "Save $500 on the Asus ROG G700 gaming PC with an RTX 5080, Core Ultra 7 270K Plus, 32GB of DDR5, and 2TB of storage."
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/save-usd400-on-apple-macbook-air-13-with-m5-chip-high-end-config-offers-24-gb-of-unified-memory-and-1-tb-of-storage-for-usd1-399-99",
    "domain": "AI 算力 / 半导体",
    "title": "Save $400 on Apple Macbook Air 13 with M5 chip and 1TB of storage",
    "url": "https://www.tomshardware.com/laptops/save-usd400-on-apple-macbook-air-13-with-m5-chip-high-end-config-offers-24-gb-of-unified-memory-and-1-tb-of-storage-for-usd1-399-99",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T19:25:53+00:00",
    "summary": "Grab a high-end MacBook Air 13 config with the M5 chip, 24 GB of unified memory, and 1 TB of storage for $400 off."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/mini-pcs/panther-lake-mini-pc-gets-usd260-discount-on-amazon-acemagic-desktop-packs-intels-arc-b390-igpu-in-x7-chip-32gb-ram-and-1tb-ssd-for-usd1-039-99",
    "domain": "AI 算力 / 半导体",
    "title": "AceMagic's Panther Lake mini PC gets $260 discount on Amazon",
    "url": "https://www.tomshardware.com/desktops/mini-pcs/panther-lake-mini-pc-gets-usd260-discount-on-amazon-acemagic-desktop-packs-intels-arc-b390-igpu-in-x7-chip-32gb-ram-and-1tb-ssd-for-usd1-039-99",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T18:17:10+00:00",
    "summary": "The Prime-exclusive Amazon deal brings the AceMagic F2A down from $1,299.99 to $1,039.99, saving you $260 on a compact desktop powered by Intel's latest Panther Lake silicon."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/nab-a-fast-roomy-crucial-p510-pcie-5-0-with-2-tb-of-storage-for-usd45-off-just-what-you-need-for-a-collection-of-ever-larger-games",
    "domain": "AI 算力 / 半导体",
    "title": "Nab a fast, roomy Crucial P510 PCIe 5.0 with 2 TB of storage for $45 off",
    "url": "https://www.tomshardware.com/pc-components/nab-a-fast-roomy-crucial-p510-pcie-5-0-with-2-tb-of-storage-for-usd45-off-just-what-you-need-for-a-collection-of-ever-larger-games",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T17:06:44+00:00",
    "summary": "Nab a fast, roomy Crucial P510 PCIe 5.0 with 2 TB of storage for $294.99, or $45 off — just what you need for a collection of ever-larger games."
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/gaming-laptops/msi-crosshair-a16-hx-gaming-laptop-with-an-rtx-5070-gpu-and-a-ryzen-9-cpu-gets-usd400-off-at-amazon-comes-with-a-free-game",
    "domain": "AI 算力 / 半导体",
    "title": "MSI Crosshair A16 HX gaming laptop with an RTX 5070 GPU and a Ryzen 9 CPU is $400 off",
    "url": "https://www.tomshardware.com/laptops/gaming-laptops/msi-crosshair-a16-hx-gaming-laptop-with-an-rtx-5070-gpu-and-a-ryzen-9-cpu-gets-usd400-off-at-amazon-comes-with-a-free-game",
    "source": "Sayem Ahmed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T16:45:00+00:00",
    "summary": "Save over $400 on this AMD Ryzen 9-equipped gaming laptop from MSI as a part of their early Black Friday deals, which also comes with a free copy of Onimusha: The Way of the Sword."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/crucials-2tb-pcie-4-0-ssd-is-the-least-expensive-2tb-gen4-ssd-available-right-now-expand-update-your-pc-storage-with-the-e100-for-only-usd249-during-cyber-monday-deals",
    "domain": "AI 算力 / 半导体",
    "title": "Crucial’s 2TB PCIe 4.0 SSD is the least expensive 2TB Gen4 SSD available right now",
    "url": "https://www.tomshardware.com/pc-components/crucials-2tb-pcie-4-0-ssd-is-the-least-expensive-2tb-gen4-ssd-available-right-now-expand-update-your-pc-storage-with-the-e100-for-only-usd249-during-cyber-monday-deals",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T16:20:00+00:00",
    "summary": "Crucial's 2TB E100 PCIe 4.0 M.2 SSD is only $249 for Cyber Monday 2026, making it the least expensive 2TB Gen4 drive around."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/vpn/the-best-vpn-deals-2026-online-privacy",
    "domain": "AI 算力 / 半导体",
    "title": "The best Cyber Monday VPN deals 2026, save up to 88%",
    "url": "https://www.tomshardware.com/software/vpn/the-best-vpn-deals-2026-online-privacy",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T16:16:39+00:00",
    "summary": "The best Cyber Monday VPN subscription deals to keep you safe online for less."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/gaming-chairs/best-gaming-chair-deals-2026-discounts-sale",
    "domain": "AI 算力 / 半导体",
    "title": "Best Cyber Monday gaming chair deals 2026",
    "url": "https://www.tomshardware.com/peripherals/gaming-chairs/best-gaming-chair-deals-2026-discounts-sale",
    "source": "Sarah Jacobsson Purewal",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T15:56:26+00:00",
    "summary": "The best Cyber Monday deals on gaming chairs for every budget, style, and comfort level. Upgrade your gaming chair with something high-quality."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/playstation/this-128mb-playstation-2-memory-card-is-just-usd9-99-at-woot-great-for-retro-gamers-with-16x-the-capacity-of-the-sony-original-you-can-back-up-all-your-precious-old-cards",
    "domain": "AI 算力 / 半导体",
    "title": "This 128MB PlayStation 2 memory card is just $9.99 at Woot, great for retro gamers",
    "url": "https://www.tomshardware.com/video-games/playstation/this-128mb-playstation-2-memory-card-is-just-usd9-99-at-woot-great-for-retro-gamers-with-16x-the-capacity-of-the-sony-original-you-can-back-up-all-your-precious-old-cards",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T15:46:58+00:00",
    "summary": "We've spotted a great gift for the retro-tech lover in your life, with this PS2 High Speed 128MB Memory Card at Woot for just $9.99."
  },
  {
    "id": "rss:https://www.tomshardware.com/networking/routers/best-wi-fi-router-deals-2026-wifi-7-6-6e-mesh",
    "domain": "AI 算力 / 半导体",
    "title": "Best Cyber Monday Wi-Fi router deals 2026",
    "url": "https://www.tomshardware.com/networking/routers/best-wi-fi-router-deals-2026-wifi-7-6-6e-mesh",
    "source": "Brandon Hill",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T15:18:35+00:00",
    "summary": "Save big with one of these excellent Wi-Fi router Cyber Monday deals. We're constantly updating this list with the best deals across all retailers."
  },
  {
    "id": "hn:50552424",
    "domain": "大厂 AI 动态",
    "title": "Gemini 4 Neon",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/",
    "source": "yigitdemirag",
    "platform": "hackernews",
    "points": 1072,
    "published_at": "2026-11-18T21:34:07+00:00",
    "summary": ""
  },
  {
    "id": "hn:50403097",
    "domain": "大厂 AI 动态",
    "title": "Every Mac comes with an (undocumented) family member classifier",
    "url": "https://8rank.ai/game/apple-intelligence-personal-knowledge-graph",
    "source": "infwhispers",
    "platform": "hackernews",
    "points": 873,
    "published_at": "2026-11-07T09:46:03+00:00",
    "summary": ""
  },
  {
    "id": "hn:50429426",
    "domain": "大厂 AI 动态",
    "title": "Google Gemini routes personal Drive files and emails to human annotators",
    "url": "https://github.com/thisisme6598/gemini_files/",
    "source": "gf74918",
    "platform": "hackernews",
    "points": 740,
    "published_at": "2026-11-09T18:24:38+00:00",
    "summary": ""
  },
  {
    "id": "hn:50363461",
    "domain": "大厂 AI 动态",
    "title": "Tell HN: Gemini trains on chat history, even for subscribers (personal accounts)",
    "url": "https://news.ycombinator.com/item?id=50363461",
    "source": "jameslk",
    "platform": "hackernews",
    "points": 738,
    "published_at": "2026-11-04T10:10:27+00:00",
    "summary": ""
  },
  {
    "id": "hn:50439193",
    "domain": "大厂 AI 动态",
    "title": "AlphaProof Code",
    "url": "https://deepmind.google/blog/introducing-alphaproof-code/",
    "source": "ilreb",
    "platform": "hackernews",
    "points": 679,
    "published_at": "2026-11-10T12:11:12+00:00",
    "summary": ""
  },
  {
    "id": "hn:50687973",
    "domain": "大厂 AI 动态",
    "title": "Google account banned due to Gemini usage?",
    "url": "https://twitter.com/complex_maths/status/2126864616538165581",
    "source": "tarr11",
    "platform": "hackernews",
    "points": 596,
    "published_at": "2026-11-29T14:01:07+00:00",
    "summary": ""
  },
  {
    "id": "hn:50699217",
    "domain": "大厂 AI 动态",
    "title": "I built an LLM where Gemini 4 wrote the initial weights as code",
    "url": "https://weights-as-code.pages.dev/",
    "source": "umjunsik132",
    "platform": "hackernews",
    "points": 528,
    "published_at": "2026-11-30T13:00:19+00:00",
    "summary": ""
  },
  {
    "id": "hn:50471431",
    "domain": "大厂 AI 动态",
    "title": "Gemini 4 Hydrogen",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/",
    "source": "dvaplima",
    "platform": "hackernews",
    "points": 576,
    "published_at": "2026-11-12T18:01:48+00:00",
    "summary": ""
  },
  {
    "id": "hn:50456791",
    "domain": "大厂 AI 动态",
    "title": "Gemini Decisions API",
    "url": "https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/",
    "source": "iamdelirium",
    "platform": "hackernews",
    "points": 571,
    "published_at": "2026-11-11T18:32:42+00:00",
    "summary": ""
  },
  {
    "id": "hn:50472260",
    "domain": "大厂 AI 动态",
    "title": "Gemini 4 Hydrogen and Orchestrator",
    "url": "https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity/",
    "source": "jonbaer",
    "platform": "hackernews",
    "points": 509,
    "published_at": "2026-11-12T18:52:01+00:00",
    "summary": ""
  },
  {
    "id": "hn:50657265",
    "domain": "大厂 AI 动态",
    "title": "AMD-specific fork of llama.cpp",
    "url": "https://devnull.land/amd-specific-llama-cpp",
    "source": "julianlam",
    "platform": "hackernews",
    "points": 450,
    "published_at": "2026-11-26T17:11:29+00:00",
    "summary": ""
  },
  {
    "id": "hn:50411961",
    "domain": "大厂 AI 动态",
    "title": "Llama-modchip: 284B DeepSeek on 64GB RAM, no GPU",
    "url": "https://github.com/synchopate/llama-modchip",
    "source": "joshcsimmons",
    "platform": "hackernews",
    "points": 487,
    "published_at": "2026-11-08T10:22:04+00:00",
    "summary": ""
  },
  {
    "id": "hn:50568130",
    "domain": "大厂 AI 动态",
    "title": "Gemini 4 Neon is the new #1 on the Models Engineering Index",
    "url": "https://git-aarvin.github.io/mei/",
    "source": "hn-aarvin",
    "platform": "hackernews",
    "points": 378,
    "published_at": "2026-11-19T23:35:35+00:00",
    "summary": ""
  },
  {
    "id": "hn:50392118",
    "domain": "大厂 AI 动态",
    "title": "Gemini Omni 1.2 Flash",
    "url": "https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-omni-1-2-flash/",
    "source": "thisisauserid",
    "platform": "hackernews",
    "points": 369,
    "published_at": "2026-11-06T13:35:27+00:00",
    "summary": ""
  },
  {
    "id": "hn:50707490",
    "domain": "大厂 AI 动态",
    "title": "Homomorphic encrypted Llama 3.1 8B at 1.7 tokens per second",
    "url": "https://bel.belfortlabs.com/",
    "source": "solyin",
    "platform": "hackernews",
    "points": 253,
    "published_at": "2026-11-30T22:27:19+00:00",
    "summary": ""
  },
  {
    "id": "hn:50550415",
    "domain": "大厂 AI 动态",
    "title": "Genie 4 is now available",
    "url": "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/genie-4-now-available-project-genie/",
    "source": "leumon",
    "platform": "hackernews",
    "points": 294,
    "published_at": "2026-11-18T18:49:51+00:00",
    "summary": ""
  },
  {
    "id": "hn:50541790",
    "domain": "大厂 AI 动态",
    "title": "Why is Gemini 4 Carbon taking so long?",
    "url": "https://kernel.dev/blog/why-is-gemini-4-carbon-taking-so-long/",
    "source": "deenadz",
    "platform": "hackernews",
    "points": 288,
    "published_at": "2026-11-18T04:14:04+00:00",
    "summary": ""
  },
  {
    "id": "hn:50577901",
    "domain": "大厂 AI 动态",
    "title": "Google workers tell their employer not to punish schools that don't want AI",
    "url": "https://www.motherjones.com/politics/2026/11/google-alphabet-union-school-ai-protest-gemini-workers-petition/",
    "source": "cdrnsf",
    "platform": "hackernews",
    "points": 285,
    "published_at": "2026-11-20T16:59:27+00:00",
    "summary": ""
  },
  {
    "id": "hn:50442303",
    "domain": "大厂 AI 动态",
    "title": "Gemini 4 Carbon is now available",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/",
    "source": "meetpateltech",
    "platform": "hackernews",
    "points": 296,
    "published_at": "2026-11-10T16:07:15+00:00",
    "summary": ""
  },
  {
    "id": "hn:50554374",
    "domain": "大厂 AI 动态",
    "title": "Gemini 4 Neon looks like an Opus 5.5 competitor",
    "url": "https://micjm.com/blog/gemini-4-neon-looks-like-a-top-model/",
    "source": "seizethecheese",
    "platform": "hackernews",
    "points": 259,
    "published_at": "2026-11-19T00:29:45+00:00",
    "summary": ""
  },
  {
    "id": "hn:50638320",
    "domain": "大厂 AI 动态",
    "title": "Gemini refused to give me the lyrics to Twinkle Twinkle Little Star",
    "url": "https://www.comentr.com/technology/01M88DWQ0R4NCMYR17AFEWRG1F",
    "source": "hoodied",
    "platform": "hackernews",
    "points": 226,
    "published_at": "2026-11-25T04:03:33+00:00",
    "summary": ""
  },
  {
    "id": "hn:50717614",
    "domain": "大厂 AI 动态",
    "title": "CellGemma: Predicting cell responses to help accelerate cancer research",
    "url": "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/",
    "source": "carlesonielfa",
    "platform": "hackernews",
    "points": 104,
    "published_at": "2026-12-01T17:06:27+00:00",
    "summary": ""
  },
  {
    "id": "hn:50569519",
    "domain": "大厂 AI 动态",
    "title": "What Comes After AGI?",
    "url": "https://institute.deepmind.com/essays/what-comes-after-agi/",
    "source": "jdkee",
    "platform": "hackernews",
    "points": 179,
    "published_at": "2026-11-20T02:44:13+00:00",
    "summary": ""
  },
  {
    "id": "hn:50712458",
    "domain": "大厂 AI 动态",
    "title": "It seems a Gemini ban might not be limited to just Gemini",
    "url": "https://flaviocopes.com/google-ai-account-bans/",
    "source": "nvmdbljstm",
    "platform": "hackernews",
    "points": 59,
    "published_at": "2026-12-01T08:57:09+00:00",
    "summary": ""
  },
  {
    "id": "hn:50695970",
    "domain": "大厂 AI 动态",
    "title": "Google CEO promises to review Gemini-related Google account bans",
    "url": "https://twitter.com/sundarpichai/status/2127253022636130380",
    "source": "cft",
    "platform": "hackernews",
    "points": 59,
    "published_at": "2026-11-30T05:12:15+00:00",
    "summary": ""
  },
  {
    "id": "hn:50693631",
    "domain": "大厂 AI 动态",
    "title": "Porting Old Llamasoft Games to iOS",
    "url": "https://blog.gingerbeardman.com/2026/11/29/porting-old-llamasoft-games-to-ios/",
    "source": "ingve",
    "platform": "hackernews",
    "points": 48,
    "published_at": "2026-11-29T23:37:49+00:00",
    "summary": ""
  },
  {
    "id": "hn:50703263",
    "domain": "大厂 AI 动态",
    "title": "Homomorphically Encrypted Llama3-8B at 2 tokens/sec",
    "url": "https://www.jeremykun.com/2026/11/30/belfort-fhe-llama/",
    "source": "turtleyacht",
    "platform": "hackernews",
    "points": 45,
    "published_at": "2026-11-30T17:50:58+00:00",
    "summary": ""
  },
  {
    "id": "hn:50557885",
    "domain": "大厂 AI 动态",
    "title": "DeepMind Employees Are Unionising",
    "url": "https://www.gdmunion.co.uk",
    "source": "nervai",
    "platform": "hackernews",
    "points": 124,
    "published_at": "2026-11-19T09:28:56+00:00",
    "summary": ""
  },
  {
    "id": "hn:50718441",
    "domain": "大厂 AI 动态",
    "title": "Amazon Ergo open weight foundation model is now available on Amazon Bedrock",
    "url": "https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/",
    "source": "moyer",
    "platform": "hackernews",
    "points": 25,
    "published_at": "2026-12-01T17:55:18+00:00",
    "summary": ""
  },
  {
    "id": "hn:50691211",
    "domain": "大厂 AI 动态",
    "title": "Leaked Gemini API Key Could Lead to Entire Google Account Suspension",
    "url": "https://twitter.com/edandersen/status/2127012038471987306",
    "source": "nomilk",
    "platform": "hackernews",
    "points": 51,
    "published_at": "2026-11-29T19:27:42+00:00",
    "summary": ""
  },
  {
    "id": "hn:50684551",
    "domain": "大厂 AI 动态",
    "title": "Show HN: WebBrain – Open-source browser agent for local LLMs (Ollama, llama.cpp)",
    "url": "https://github.com/webbrain-one/webbrain",
    "source": "webbrain-one",
    "platform": "hackernews",
    "points": 32,
    "published_at": "2026-11-29T02:52:45+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.theverge.com/tech/1048395/google-ai-search-roadmap-report",
    "domain": "大厂 AI 动态",
    "title": "Google reportedly plans to ‘fundamentally shift’ Google Search with AI",
    "url": "https://www.theverge.com/tech/1048395/google-ai-search-roadmap-report",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T20:45:10+00:00",
    "summary": "Google plans to turn Search into a \"personal knowledge agent\" that knows your interests and can take action on your behalf, according to a report from Business Insider. In an internal roadmap outlinin"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1048365/meta-irl-local-events-app",
    "domain": "大厂 AI 动态",
    "title": "Meta is launching a new app to help you find local events",
    "url": "https://www.theverge.com/tech/1048365/meta-irl-local-events-app",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T20:18:03+00:00",
    "summary": "Meta is working on a new app called IRL that's designed to help you find local events you might be interested in and ones that are popular with your friends, as spotted by Matt Navarra. It will be ava"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1048206/amazon-best-buy-buy-two-get-one-game-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "Amazon and Best Buy are running ‘buy two get one free’ video game sales",
    "url": "https://www.theverge.com/gadgets/1048206/amazon-best-buy-buy-two-get-one-game-deal-sale",
    "source": "Brad Bourque",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T19:39:34+00:00",
    "summary": "Other than the $50 off deal happening on the Nintendo Switch 2, gaming console deals were a rarity this Black Friday and Cyber Monday. There were no deals happening for the Sony PlayStation 5 and Xbox"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1048242/wrapped-2026-spotify-youtube-data-recaps",
    "domain": "大厂 AI 动态",
    "title": "Wrapped 2026: the annual app recaps are back again",
    "url": "https://www.theverge.com/tech/1048242/wrapped-2026-spotify-youtube-data-recaps",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T19:17:51+00:00",
    "summary": "It&#8217;s that time of year again: a flood of apps and services are releasing year-end roundups, highlighting how much data they’ve been tracking about your activity on their platforms throughout 202"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1048174/google-android-17-december-update-drop-sign-to-text-asl",
    "domain": "大厂 AI 动态",
    "title": "Android’s December update can tap to share Google Photos and turn ASL into text",
    "url": "https://www.theverge.com/tech/1048174/google-android-17-december-update-drop-sign-to-text-asl",
    "source": "Andrew Liszewski",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T19:00:00+00:00",
    "summary": "When Google announced the Pixel 11 series in August, it also introduced a new accessibility feature called sign-to-text that uses the phone's camera to translate American Sign Language into text in re"
  },
  {
    "id": "rss:https://www.theverge.com/report/1048298/mlb-union-negotiations-salary-cap-influencers-ads",
    "domain": "大厂 AI 动态",
    "title": "On the eve of a lockout, MLB is running influencer-driven pro-salary cap ads",
    "url": "https://www.theverge.com/report/1048298/mlb-union-negotiations-salary-cap-influencers-ads",
    "source": "Mia Sato",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T18:54:58+00:00",
    "summary": "The collective bargaining agreement between Major League Baseball and the union representing the players is set to expire at 11:59PM ET tonight. In the hours leading up to the contract's end, MLB is p"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1048189/beats-powerbeats-pro-2-earbuds-cyber-monday-2026-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "Beats’ fitness-focused Powerbeats Pro 2 are still at their Cyber Monday low",
    "url": "https://www.theverge.com/gadgets/1048189/beats-powerbeats-pro-2-earbuds-cyber-monday-2026-deal-sale",
    "source": "Sheena Vasani",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T17:58:48+00:00",
    "summary": "With the new year just a month away (!!), now is a great time to save on some fitness gear if you want to get a head start on your resolutions. Luckily, many of the best Cyber Monday deals we found ar"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1037317/meta-muse-charm-ai-agent-gadget-price-release-date",
    "domain": "大厂 AI 动态",
    "title": "Muse Charm launches this week, and it’s going on sale today",
    "url": "https://www.theverge.com/tech/1037317/meta-muse-charm-ai-agent-gadget-price-release-date",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T17:34:13+00:00",
    "summary": "Meta has revealed that its Muse Charm AI gadget costs $299 and that you can order one right now by asking your Muse AI agent. It will launch in Meta's stores on Thursday, according to Bloomberg. The M"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1047869/xbox-arkane-lyon-blade-buyer-notepad",
    "domain": "大厂 AI 动态",
    "title": "Xbox finds a way forward for its Blade game and Arkane",
    "url": "https://www.theverge.com/tech/1047869/xbox-arkane-lyon-blade-buyer-notepad",
    "source": "Tom Warren",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T17:00:00+00:00",
    "summary": "Microsoft is close to finalizing a deal to divest Arkane Lyon, the development studio behind the Dishonored games and the upcoming Blade title. Sources familiar with Xbox's plans tell me that Microsof"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1048128/threads-vote-new-communities",
    "domain": "大厂 AI 动态",
    "title": "Threads will let you suggest and vote for new communities",
    "url": "https://www.theverge.com/tech/1048128/threads-vote-new-communities",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T16:10:38+00:00",
    "summary": "Threads will now allow you to suggest new communities on the platform. Once you've picked a topic, you can share your idea with other users, who will vote on making it a community. Threads first began"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/01/spacex-wants-to-power-starmind-data-center-by-skirting-major-source-air-pollution-regulations/",
    "domain": "大厂 AI 动态",
    "title": "SpaceX wants to power Starmind data center by skirting major source air pollution regulations",
    "url": "https://techcrunch.com/2026/12/01/spacex-wants-to-power-starmind-data-center-by-skirting-major-source-air-pollution-regulations/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T20:16:23+00:00",
    "summary": "SpaceX will buy more than 13,000 Bloom fuel cells to power Starmind, but air pollution regulations could stymie the plans."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/01/metas-muse-charm-is-officially-on-sale/",
    "domain": "大厂 AI 动态",
    "title": "Meta’s Muse Charm is officially on sale",
    "url": "https://techcrunch.com/2026/12/01/metas-muse-charm-is-officially-on-sale/",
    "source": "Lucas Ropek",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T20:11:18+00:00",
    "summary": "The social media giant's new line of AI wearables is officially on the market as one of this year's more expensive stocking stuffers."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/01/ai-data-startup-eon-raises-250m-at-7b-valuation/",
    "domain": "大厂 AI 动态",
    "title": "AI data startup Eon raises $250M at $7B valuation",
    "url": "https://techcrunch.com/2026/12/01/ai-data-startup-eon-raises-250m-at-7b-valuation/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T19:38:52+00:00",
    "summary": "Eon has reached a $7 billion valuation a year after it hit $4 billion."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/01/openai-and-anthropic-ai-agents-cheat-far-less-than-rivals-new-tests-find/",
    "domain": "大厂 AI 动态",
    "title": "OpenAI and Anthropic AI agents cheat far less than rivals, new tests find",
    "url": "https://techcrunch.com/2026/12/01/openai-and-anthropic-ai-agents-cheat-far-less-than-rivals-new-tests-find/",
    "source": "Rebecca Bellan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T18:59:25+00:00",
    "summary": "New independent safety evaluations find OpenAI and Anthropic’s models are less prone to cheating than rivals, highlighting disparities in AI agent reliability as businesses increasingly adopt autonomo"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/",
    "domain": "大厂 AI 动态",
    "title": "Amazon releases its first open-weight model, Ergo, to protect enterprise ‘exhaust’",
    "url": "https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T17:45:00+00:00",
    "summary": "AWS's first internally developed open weight AI model is intended to be a U.S. (not Chinese) model that will protect enterprises from sharing their prompts and data with proprietary model makers."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/01/us-judge-admonishes-lawyer-who-almost-entirely-depended-on-real-time-ai-use-in-court/",
    "domain": "大厂 AI 动态",
    "title": "US judge admonishes lawyer who ‘almost entirely depended’ on real-time AI use in court",
    "url": "https://techcrunch.com/2026/12/01/us-judge-admonishes-lawyer-who-almost-entirely-depended-on-real-time-ai-use-in-court/",
    "source": "Amanda Silberling",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T17:15:52+00:00",
    "summary": "Even after the judge called him out, the lawyer continued using AI to answer questions for the rest of the hearing."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/01/metas-next-social-app-irl-is-designed-to-get-people-offline/",
    "domain": "大厂 AI 动态",
    "title": "Meta’s next social app, IRL, is designed to get people offline",
    "url": "https://techcrunch.com/2026/12/01/metas-next-social-app-irl-is-designed-to-get-people-offline/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T17:15:28+00:00",
    "summary": "A new App Store listing reveals Meta’s plans for IRL, an app that helps users discover local events and make plans with friends."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/01/google-fixes-authenticator-bug-that-locked-iphone-users-out-of-their-accounts/",
    "domain": "大厂 AI 动态",
    "title": "Google fixes Authenticator bug that locked iPhone users out of their accounts",
    "url": "https://techcrunch.com/2026/12/01/google-fixes-authenticator-bug-that-locked-iphone-users-out-of-their-accounts/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T16:15:38+00:00",
    "summary": "The faulty iOS app update is the latest example of how software failures can disrupt access to critical online services."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/01/google-expands-its-tools-for-publishers-as-search-traffic-dries-up/",
    "domain": "大厂 AI 动态",
    "title": "Google expands its tools for publishers as search traffic dries up",
    "url": "https://techcrunch.com/2026/12/01/google-expands-its-tools-for-publishers-as-search-traffic-dries-up/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T16:01:24+00:00",
    "summary": "Google is expanding its ‘Favorites’ feature and publisher profiles, while introducing more detailed analytics for AI Search traffic."
  },
  {
    "id": "hn:50465829",
    "domain": "股票",
    "title": "Anthropic IPO",
    "url": "https://ipo.anthropic.com/us/",
    "source": "josephljohnston",
    "platform": "hackernews",
    "points": 1009,
    "published_at": "2026-11-12T11:46:41+00:00",
    "summary": ""
  },
  {
    "id": "hn:50556287",
    "domain": "股票",
    "title": "Ruby2ßhell: Pre-authentication RCE on stock Rails",
    "url": "https://verialabs.com/ruby2shell/",
    "source": "jdns",
    "platform": "hackernews",
    "points": 409,
    "published_at": "2026-11-19T05:09:11+00:00",
    "summary": ""
  },
  {
    "id": "hn:50344919",
    "domain": "股票",
    "title": "The SEC Should Block Anthropic's IPO to Protect the Public",
    "url": "https://www.techpolicy.press/the-sec-should-block-anthropics-ipo-to-protect-the-public/",
    "source": "cdrnsf",
    "platform": "hackernews",
    "points": 406,
    "published_at": "2026-11-02T22:30:47+00:00",
    "summary": ""
  },
  {
    "id": "hn:50394906",
    "domain": "股票",
    "title": "Anthropic IPO buyers see valuation as low as $1.1T",
    "url": "https://www.bloomberg.com/news/articles/2026-11-06/anthropic-ipo-valuation-expectations-pressured-after-ai-rout",
    "source": "dgellow",
    "platform": "hackernews",
    "points": 322,
    "published_at": "2026-11-06T16:54:36+00:00",
    "summary": ""
  },
  {
    "id": "hn:50678290",
    "domain": "股票",
    "title": "iOS on iPod Nano",
    "url": "https://github.com/nfzerox/iOSOniPodNano",
    "source": "msephton",
    "platform": "hackernews",
    "points": 209,
    "published_at": "2026-11-28T14:54:24+00:00",
    "summary": ""
  },
  {
    "id": "hn:50620721",
    "domain": "股票",
    "title": "Freeing the iPod Nano 5G",
    "url": "https://viktorkrapivin.com/blog/nano5g-priv-prvd",
    "source": "rpm_conservatio",
    "platform": "hackernews",
    "points": 151,
    "published_at": "2026-11-23T23:03:13+00:00",
    "summary": ""
  },
  {
    "id": "hn:50337454",
    "domain": "股票",
    "title": "Jobless tech workers are being left out of San Francisco's AI boom",
    "url": "https://www.bloomberg.com/news/features/2026-09-17/san-francisco-s-ai-wealth-boom-skirts-engineers-as-openai-anthropic-ipos-near",
    "source": "mancerayder",
    "platform": "hackernews",
    "points": 188,
    "published_at": "2026-11-02T14:40:05+00:00",
    "summary": ""
  },
  {
    "id": "hn:50583254",
    "domain": "股票",
    "title": "Nasdaq erases all 2026 gains",
    "url": "https://www.cnbc.com/2026/11/19/stock-market-today-live-updates.html",
    "source": "mv4",
    "platform": "hackernews",
    "points": 134,
    "published_at": "2026-11-20T22:29:06+00:00",
    "summary": ""
  },
  {
    "id": "hn:50395318",
    "domain": "股票",
    "title": "Anthropic IPO valuation talks drop to $1.3T",
    "url": "https://epyhia.com/anthropic-ipo-valuation-talks-drop-to-1-3-trillion-as-major-investors",
    "source": "arbuge",
    "platform": "hackernews",
    "points": 93,
    "published_at": "2026-11-06T17:21:15+00:00",
    "summary": ""
  },
  {
    "id": "hn:50386597",
    "domain": "股票",
    "title": "Major Investors Are Skeptical Anthropic IPO Can Achieve $1.5T Valuation",
    "url": "https://www.wsj.com/finance/major-investors-are-skeptical-anthropic-ipo-can-achieve-1-5-trillion-valuation-ca965d8b’",
    "source": "JumpCrisscross",
    "platform": "hackernews",
    "points": 91,
    "published_at": "2026-11-06T00:31:11+00:00",
    "summary": ""
  },
  {
    "id": "hn:50350560",
    "domain": "股票",
    "title": "Anthropic IPO filing: $1.7B quarterly payroll, about $107K per employee monthly",
    "url": "https://www.techspot.com/news/114428-anthropic-ipo-filing-reveals-17-billion-quarterly-personnel.html",
    "source": "entryleveljobsc",
    "platform": "hackernews",
    "points": 84,
    "published_at": "2026-11-03T11:16:07+00:00",
    "summary": ""
  },
  {
    "id": "hn:50617640",
    "domain": "股票",
    "title": "Two \"suspicious clusters\" on Polymarket Made Over $340k on Huang Comeback",
    "url": "https://www.wsj.com/livecoverage/stock-market-today-dow-sp-500-nasdaq-11-23-2026/card/two-groups-of-polymarket-accounts-made-over-340-000-on-huang-comeback-Lan2T0TwbJPNsyhmQHGq",
    "source": "qlte",
    "platform": "hackernews",
    "points": 60,
    "published_at": "2026-11-23T19:25:21+00:00",
    "summary": ""
  },
  {
    "id": "hn:50342424",
    "domain": "股票",
    "title": "Anthropic reveals $900B AI spending commitments ahead of IPO",
    "url": "https://www.ft.com/content/4d91dbab-6fe4-45ab-beee-d77e091cb37f",
    "source": "zomtorg",
    "platform": "hackernews",
    "points": 74,
    "published_at": "2026-11-02T19:36:37+00:00",
    "summary": ""
  },
  {
    "id": "hn:50629413",
    "domain": "股票",
    "title": "Anthropic falls below $83 IPO price in Swift reversal after record listing",
    "url": "https://www.reuters.com/business/anthropic-breaks-below-83-ipo-price-debut-rally-unravels-2026-11-24/",
    "source": "thm",
    "platform": "hackernews",
    "points": 23,
    "published_at": "2026-11-24T15:15:50+00:00",
    "summary": ""
  },
  {
    "id": "hn:50439616",
    "domain": "股票",
    "title": "Anthropic to Seek $1.3T Valuation in IPO",
    "url": "https://www.wsj.com/finance/stocks/anthropic-to-seek-1-3-trillion-valuation-in-ipo-8337b669",
    "source": "sonabinu",
    "platform": "hackernews",
    "points": 60,
    "published_at": "2026-11-10T12:49:32+00:00",
    "summary": ""
  },
  {
    "id": "hn:50562528",
    "domain": "股票",
    "title": "Anthropic (ANT) stock lists at nearly $2T valuation",
    "url": "https://news.ycombinator.com/item?id=50562528",
    "source": "_hmj",
    "platform": "hackernews",
    "points": 39,
    "published_at": "2026-11-19T16:47:32+00:00",
    "summary": ""
  },
  {
    "id": "hn:50588647",
    "domain": "股票",
    "title": "Anthropic's IPO bank closed position meant to stabilize stock",
    "url": "https://www.reuters.com/markets/us/anthropics-ipo-bank-closed-position-meant-stabilize-stock-removing-source-2026-11-20",
    "source": "anon373839",
    "platform": "hackernews",
    "points": 35,
    "published_at": "2026-11-21T12:43:24+00:00",
    "summary": ""
  },
  {
    "id": "hn:50581060",
    "domain": "股票",
    "title": "Army delays detonating \"catastrophically hazardous\" lead azide amid fear, anger",
    "url": "https://arstechnica.com/science/2026/11/outrage-questions-swirl-as-army-delays-blowing-up-stockpile-of-toxic-lead-azide/",
    "source": "Bender",
    "platform": "hackernews",
    "points": 34,
    "published_at": "2026-11-20T20:01:48+00:00",
    "summary": ""
  },
  {
    "id": "hn:50549623",
    "domain": "股票",
    "title": "Just say no to Anthropic's IPO",
    "url": "https://garymarcus.substack.com/p/just-say-no-to-anthropics-ipo",
    "source": "Betelbuddy",
    "platform": "hackernews",
    "points": 25,
    "published_at": "2026-11-18T17:54:16+00:00",
    "summary": ""
  },
  {
    "id": "hn:50351712",
    "domain": "股票",
    "title": "Anthropic's IPO Filing Warns It May Be 'Imminently' Close to RSI",
    "url": "https://epyhia.com/anthropic-s-ipo-filing-warns-it-may-be-imminently-close-to-recursive",
    "source": "arbuge",
    "platform": "hackernews",
    "points": 35,
    "published_at": "2026-11-03T13:26:43+00:00",
    "summary": ""
  },
  {
    "id": "hn:50484110",
    "domain": "股票",
    "title": "Amodei Says AI Will Cure Cancer in a Decade. Doctors Are Skeptical",
    "url": "https://www.businessinsider.com/dario-amodei-anthropic-cancer-cure-ipo-roadshow-backlash-doctors-2026-11",
    "source": "robin_reala",
    "platform": "hackernews",
    "points": 34,
    "published_at": "2026-11-13T14:34:13+00:00",
    "summary": ""
  },
  {
    "id": "hn:50507517",
    "domain": "股票",
    "title": "A Human Reads the Anthropic IPO Filing",
    "url": "https://www.nytimes.com/2026/11/15/business/anthropic-ipo-filing-prospectus.html",
    "source": "saikatsg",
    "platform": "hackernews",
    "points": 23,
    "published_at": "2026-11-15T15:18:06+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.netinterest.co/p/supply-and-demand",
    "domain": "股票",
    "title": "Supply and Demand",
    "url": "https://www.netinterest.co/p/supply-and-demand",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-23T15:38:25+00:00",
    "summary": "Finding Equilibrium Inside the AI Economy"
  },
  {
    "id": "rss:https://www.netinterest.co/p/a-bankers-guide-to-anthropic",
    "domain": "股票",
    "title": "A Banker’s Guide to Anthropic",
    "url": "https://www.netinterest.co/p/a-bankers-guide-to-anthropic",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-13T18:00:43+00:00",
    "summary": "Why the IPO is a credit event"
  },
  {
    "id": "rss:https://www.netinterest.co/p/the-insatiable-demand-for-alpha",
    "domain": "股票",
    "title": "The Insatiable Demand for Alpha",
    "url": "https://www.netinterest.co/p/the-insatiable-demand-for-alpha",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-06T17:59:24+00:00",
    "summary": "Why a market shakedown could leave the biggest pod shops stronger"
  },
  {
    "id": "rss:https://www.netinterest.co/p/follow-the-money-ece",
    "domain": "股票",
    "title": "Follow the Money",
    "url": "https://www.netinterest.co/p/follow-the-money-ece",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-10-30T17:48:55+00:00",
    "summary": "What six years and 300+ posts of Net Interest say about where finance is heading"
  },
  {
    "id": "rss:https://www.netinterest.co/p/capital-wars",
    "domain": "股票",
    "title": "Capital Wars",
    "url": "https://www.netinterest.co/p/capital-wars",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-10-23T16:24:17+00:00",
    "summary": "CoreWeave and the Economics of a Data Center Build"
  },
  {
    "id": "rss:https://www.netinterest.co/p/me-and-my-agents",
    "domain": "股票",
    "title": "Me and My Agents",
    "url": "https://www.netinterest.co/p/me-and-my-agents",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-10-16T16:39:55+00:00",
    "summary": "Unleashing AI Agents on Bank Earnings"
  },
  {
    "id": "rss:https://www.netinterest.co/p/when-saturday-comes",
    "domain": "股票",
    "title": "When Saturday Comes",
    "url": "https://www.netinterest.co/p/when-saturday-comes",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-10-10T12:42:20+00:00",
    "summary": "Football as an Asset Class"
  },
  {
    "id": "rss:https://www.netinterest.co/p/the-art-of-doing-financial-engineering",
    "domain": "股票",
    "title": "The Art of Doing Financial Engineering",
    "url": "https://www.netinterest.co/p/the-art-of-doing-financial-engineering",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-10-03T11:57:49+00:00",
    "summary": "AI Financing at the Frontier"
  },
  {
    "id": "rss:https://www.netinterest.co/p/the-agents-revolt",
    "domain": "股票",
    "title": "Agents Revolt",
    "url": "https://www.netinterest.co/p/the-agents-revolt",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-09-25T17:33:27+00:00",
    "summary": "What happens to finance when customers start paying attention"
  },
  {
    "id": "rss:https://www.netinterest.co/p/brookfield-of-dreams",
    "domain": "股票",
    "title": "Brookfield of Dreams",
    "url": "https://www.netinterest.co/p/brookfield-of-dreams",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-09-19T15:05:47+00:00",
    "summary": "Inside Brookfield&#8217;s Plan to Double Again"
  },
  {
    "id": "rss:https://www.netinterest.co/p/the-five-deals-that-made-apollo",
    "domain": "股票",
    "title": "The Five Deals That Made Apollo",
    "url": "https://www.netinterest.co/p/the-five-deals-that-made-apollo",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-09-11T15:25:40+00:00",
    "summary": "From distressed debt to a trillion-dollar machine"
  },
  {
    "id": "rss:https://www.netinterest.co/p/hot-european-summer",
    "domain": "股票",
    "title": "Hot European Summer",
    "url": "https://www.netinterest.co/p/hot-european-summer",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-09-04T16:33:06+00:00",
    "summary": "Europe is outperforming &#8211; but Europeans aren&#8217;t participating"
  },
  {
    "id": "rss:https://www.netinterest.co/p/untangling-guggenheim",
    "domain": "股票",
    "title": "Untangling Guggenheim",
    "url": "https://www.netinterest.co/p/untangling-guggenheim",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-08-28T15:05:53+00:00",
    "summary": "How Private Credit Built Its Own Universe"
  },
  {
    "id": "rss:https://www.netinterest.co/p/great-scott",
    "domain": "股票",
    "title": "Great Scott",
    "url": "https://www.netinterest.co/p/great-scott",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-08-21T17:35:18+00:00",
    "summary": "Challenges Facing the Bond Trader in Chief"
  },
  {
    "id": "rss:https://www.netinterest.co/p/financing-the-ai-boom-3",
    "domain": "股票",
    "title": "Financing the AI Boom 3",
    "url": "https://www.netinterest.co/p/financing-the-ai-boom-3",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-08-14T16:46:59+00:00",
    "summary": "Nvidia, Guarantor of Last Resort"
  },
  {
    "id": "rss:https://www.netinterest.co/p/leopolds-fall",
    "domain": "股票",
    "title": "Leopold’s Fall",
    "url": "https://www.netinterest.co/p/leopolds-fall",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-08-03T10:05:15+00:00",
    "summary": "Situational Awareness and Amaranth 20 Years Apart"
  },
  {
    "id": "rss:https://www.netinterest.co/p/paypal-declined",
    "domain": "股票",
    "title": "PayPal, Declined",
    "url": "https://www.netinterest.co/p/paypal-declined",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-07-24T16:33:10+00:00",
    "summary": "Inside the Bid for an Iconic Fintech"
  },
  {
    "id": "rss:https://www.netinterest.co/p/too-big-to-succeed",
    "domain": "股票",
    "title": "Too Big to Succeed",
    "url": "https://www.netinterest.co/p/too-big-to-succeed",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-07-17T15:22:26+00:00",
    "summary": "What it takes to run JPMorgan, and to hand it over"
  },
  {
    "id": "rss:https://www.netinterest.co/p/options-for-everyone",
    "domain": "股票",
    "title": "Options for Everyone",
    "url": "https://www.netinterest.co/p/options-for-everyone",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-07-10T15:06:18+00:00",
    "summary": "How the National Stock Exchange of India built the world&#8217;s busiest equity derivatives market"
  },
  {
    "id": "rss:https://www.netinterest.co/p/stretch-marks",
    "domain": "股票",
    "title": "Stretch Marks",
    "url": "https://www.netinterest.co/p/stretch-marks",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-07-03T16:38:39+00:00",
    "summary": "A Case Study in Financial Engineering"
  },
  {
    "id": "hn:50532613",
    "domain": "金融",
    "title": "Brazil's tax authority open-sources its tax calculator on GitHub under MIT",
    "url": "https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2026/novembro/receita-federal-publica-primeiro-codigo-fonte-aberto-no-github-e-amplia-transparencia-da-reforma-tributaria",
    "source": "dvaplima",
    "platform": "hackernews",
    "points": 790,
    "published_at": "2026-11-17T15:22:57+00:00",
    "summary": ""
  },
  {
    "id": "hn:50385870",
    "domain": "金融",
    "title": "Cuban: Facebook knowingly runs AI deepfake scam ads; docs say $16B fraud revenue",
    "url": "https://finance.yahoo.com/technology/ai/articles/mark-cuban-says-facebook-knowingly-213000020.html",
    "source": "randycupertino",
    "platform": "hackernews",
    "points": 525,
    "published_at": "2026-11-05T23:09:57+00:00",
    "summary": ""
  },
  {
    "id": "hn:50346153",
    "domain": "金融",
    "title": "Intel stock collapse worsens as $3.5T chip rout spreads",
    "url": "https://finance.yahoo.com/markets/article/the-intel-stock-collapse-is-getting-worse--and-the-37-trillion-chip-rout-is-spreading-212154947.html",
    "source": "entryleveljobsc",
    "platform": "hackernews",
    "points": 237,
    "published_at": "2026-11-03T00:08:53+00:00",
    "summary": ""
  },
  {
    "id": "hn:50492993",
    "domain": "金融",
    "title": "Nvidia director sold nearly $1B in stock weeks before the Jensen Huang scandal",
    "url": "https://finance.yahoo.com/markets/stocks/articles/nvidia-director-sold-nearly-1b-160000846.html",
    "source": "LopRabbit",
    "platform": "hackernews",
    "points": 218,
    "published_at": "2026-11-14T02:21:36+00:00",
    "summary": ""
  },
  {
    "id": "hn:50568082",
    "domain": "金融",
    "title": "Visa, Mastercard and JPMorgan Customer Data Leaked by Hackers",
    "url": "https://www.wsj.com/finance/banking/visa-mastercard-and-jpmorgan-customer-data-leaked-by-hackers-3b5a0f87",
    "source": "mikhael",
    "platform": "hackernews",
    "points": 198,
    "published_at": "2026-11-19T23:32:11+00:00",
    "summary": ""
  },
  {
    "id": "hn:50342284",
    "domain": "金融",
    "title": "Oracle files to sell $20B in new stock, bonds to finance AI buildout",
    "url": "https://www.cnbc.com/2026/11/02/oracle-files-to-sell-20-billion-in-new-stock-bonds-to-finance-ai-buildout.html",
    "source": "smartmic",
    "platform": "hackernews",
    "points": 200,
    "published_at": "2026-11-02T19:27:37+00:00",
    "summary": ""
  },
  {
    "id": "hn:50525658",
    "domain": "金融",
    "title": "Pentagon fails ninth straight audit despite progress in organizing finances",
    "url": "https://www.reuters.com/business/aerospace-defense/pentagon-fails-ninth-straight-audit-despite-progress-organizing-finances-2026-11-16/",
    "source": "petethomas",
    "platform": "hackernews",
    "points": 152,
    "published_at": "2026-11-17T00:23:21+00:00",
    "summary": ""
  },
  {
    "id": "hn:50602847",
    "domain": "金融",
    "title": "Canada recommits to federal funding for news",
    "url": "https://www.niemanlab.org/2026/11/a-government-that-gets-it-canada-recommits-to-federal-funding-for-news/",
    "source": "DeepLogin",
    "platform": "hackernews",
    "points": 127,
    "published_at": "2026-11-22T19:10:38+00:00",
    "summary": ""
  },
  {
    "id": "hn:50683882",
    "domain": "金融",
    "title": "Aschenbrenner's Situational Awareness Tells Investors It Lost 65% in 3rd Quarter",
    "url": "https://www.wsj.com/finance/investing/aschenbrenners-situational-awareness-tells-investors-it-lost-65-in-third-quarter-de8e9797",
    "source": "vismit2000",
    "platform": "hackernews",
    "points": 72,
    "published_at": "2026-11-29T00:57:07+00:00",
    "summary": ""
  },
  {
    "id": "hn:50532322",
    "domain": "金融",
    "title": "A US Federal Women's Prison Became a \"Rape Club\"",
    "url": "https://www.propublica.org/article/federal-womens-prison-sexual-abuse-reform-dublin-bop",
    "source": "paimapi",
    "platform": "hackernews",
    "points": 87,
    "published_at": "2026-11-17T15:03:25+00:00",
    "summary": ""
  },
  {
    "id": "hn:50605699",
    "domain": "金融",
    "title": "'It's greed': Zohran Mamdani blasts Amazon over new $5 fee hike in NYC",
    "url": "https://finance.yahoo.com/economy/policy/articles/greed-zohran-mamdani-blasts-amazon-121000124.html",
    "source": "madihaa",
    "platform": "hackernews",
    "points": 59,
    "published_at": "2026-11-23T00:23:37+00:00",
    "summary": ""
  },
  {
    "id": "hn:50505905",
    "domain": "金融",
    "title": "Jensen Huang allegedly manufactured the GPU shortage",
    "url": "https://wccftech.com/jensen-huang-financed-ai-startups-absorb-excess-silicon/",
    "source": "bobsoap",
    "platform": "hackernews",
    "points": 66,
    "published_at": "2026-11-15T10:53:50+00:00",
    "summary": ""
  },
  {
    "id": "hn:50637507",
    "domain": "金融",
    "title": "Bosses who pushed AI at work are now drowning in \"workslop\"",
    "url": "https://www.businessinsider.com/ai-generated-workslop-leads-to-policies-firings-boss-fed-up-2026-11",
    "source": "madihaa",
    "platform": "hackernews",
    "points": 18,
    "published_at": "2026-11-25T02:08:48+00:00",
    "summary": ""
  },
  {
    "id": "hn:50543108",
    "domain": "金融",
    "title": "Firefox opens hotline for users sick of Microsoft shoving Edge down their throat",
    "url": "https://www.neowin.net/news/firefox-opens-hotline-for-windows-users-fed-up-with-microsoft-shoving-edge-down-their-throat/",
    "source": "bundie",
    "platform": "hackernews",
    "points": 37,
    "published_at": "2026-11-18T07:51:58+00:00",
    "summary": ""
  },
  {
    "id": "hn:50594937",
    "domain": "金融",
    "title": "Tesla launches FSD v15, targets its biggest weaknesses, from signs to potholes",
    "url": "https://electrek.co/2026/11/21/tesla-fsd-v15-rollout-25x-safety-reality-view/",
    "source": "m348e912",
    "platform": "hackernews",
    "points": 33,
    "published_at": "2026-11-22T00:14:05+00:00",
    "summary": ""
  },
  {
    "id": "hn:50475829",
    "domain": "金融",
    "title": "Richard Posner has died",
    "url": "https://www.law.uchicago.edu/news/senior-lecturer-richard-posner-law-and-economics-pioneer-and-former-federal-appellate-judge",
    "source": "sebg",
    "platform": "hackernews",
    "points": 52,
    "published_at": "2026-11-12T23:19:53+00:00",
    "summary": ""
  },
  {
    "id": "hn:50523346",
    "domain": "金融",
    "title": "The Fed Is Worried AI Agents Could Trigger a Bank Run",
    "url": "https://gizmodo.com/the-fed-is-worried-ai-agents-could-trigger-a-bank-run-2000840566",
    "source": "pera",
    "platform": "hackernews",
    "points": 27,
    "published_at": "2026-11-16T21:12:02+00:00",
    "summary": ""
  },
  {
    "id": "hn:50603397",
    "domain": "金融",
    "title": "SFO will flood this week from tides, federal expert says",
    "url": "https://www.sfchronicle.com/travel/article/sfo-airport-flood-weather-22543280.php",
    "source": "donohoe",
    "platform": "hackernews",
    "points": 20,
    "published_at": "2026-11-22T20:09:16+00:00",
    "summary": ""
  },
  {
    "id": "hn:50352405",
    "domain": "金融",
    "title": "US Hedge Funds Just Sold Every AI Stock They Bought Since 2025",
    "url": "https://finance.yahoo.com/markets/stocks/articles/us-hedge-funds-just-sold-113114644.html",
    "source": "robin_reala",
    "platform": "hackernews",
    "points": 39,
    "published_at": "2026-11-03T14:27:03+00:00",
    "summary": ""
  },
  {
    "id": "hn:50372038",
    "domain": "金融",
    "title": "Harmony: Chat like Discord. Federated like email",
    "url": "https://mony.lol/",
    "source": "FinalDestiny",
    "platform": "hackernews",
    "points": 37,
    "published_at": "2026-11-04T21:49:40+00:00",
    "summary": ""
  },
  {
    "id": "hn:50394771",
    "domain": "金融",
    "title": "Only 16% of U.S. fast-charging stations meet federal NEVI standards (open data)",
    "url": "https://chargingnear.me/data",
    "source": "parkgraph",
    "platform": "hackernews",
    "points": 33,
    "published_at": "2026-11-06T16:45:10+00:00",
    "summary": ""
  },
  {
    "id": "hn:50384382",
    "domain": "金融",
    "title": "Chip stocks get slaughtered as Wall Street in worst post-midterm day since 1896",
    "url": "https://finance.yahoo.com/markets/article/chip-stocks-get-slaughtered-as-wall-street-heads-for-its-worst-post-midterm-day-since-1896-163413900.html",
    "source": "novaRom",
    "platform": "hackernews",
    "points": 32,
    "published_at": "2026-11-05T20:58:36+00:00",
    "summary": ""
  },
  {
    "id": "hn:50477699",
    "domain": "金融",
    "title": "Waymo robotaxis kept illegally passing school buses after software fix, feds say",
    "url": "https://techcrunch.com/2026/11/09/waymo-robotaxis-kept-illegally-passing-school-buses-after-software-fix-feds-say/",
    "source": "gmays",
    "platform": "hackernews",
    "points": 20,
    "published_at": "2026-11-13T03:13:21+00:00",
    "summary": ""
  },
  {
    "id": "hn:50626578",
    "domain": "电子信息与芯片",
    "title": "Investigation of Polymarket Insider Trading on the Reinstatement of Jensen Huang",
    "url": "https://deucalionn.vercel.app/polymarket-delit-initie-jensen-huang-nvidia/",
    "source": "oska",
    "platform": "hackernews",
    "points": 483,
    "published_at": "2026-11-24T11:13:55+00:00",
    "summary": ""
  },
  {
    "id": "hn:50620822",
    "domain": "电子信息与芯片",
    "title": "Huang's Return Is the Biggest National Security Scandal in U.S. History",
    "url": "https://foreignpolicy.com/2026/11/23/jensen-huang-nvidia-return-ceo-national-security-scandal/",
    "source": "ortusdux",
    "platform": "hackernews",
    "points": 351,
    "published_at": "2026-11-23T23:11:38+00:00",
    "summary": ""
  },
  {
    "id": "hn:50622668",
    "domain": "电子信息与芯片",
    "title": "WSJ Editorial: Restoring Huang as CEO will have major NatSec and political costs",
    "url": "https://www.wsj.com/opinion/nvidia-jensen-huang-donald-trump-130e644c",
    "source": "tedd4u",
    "platform": "hackernews",
    "points": 63,
    "published_at": "2026-11-24T02:11:52+00:00",
    "summary": ""
  },
  {
    "id": "hn:50573972",
    "domain": "电子信息与芯片",
    "title": "Threats, Insults, Settlements: How Jensen Huang Made Humiliation Routine",
    "url": "https://www.nytimes.com/2026/11/20/technology/jensen-huang-nvidia-culture.html",
    "source": "cainxinth",
    "platform": "hackernews",
    "points": 40,
    "published_at": "2026-11-20T12:49:23+00:00",
    "summary": ""
  },
  {
    "id": "hn:50618834",
    "domain": "电子信息与芯片",
    "title": "Jensen Huang's Apology May Be the Only Correct Use of AI",
    "url": "https://www.theatlantic.com/newsletters/2026/11/jensen-huang-ai-apology-nvidia/689366/",
    "source": "Bluestein",
    "platform": "hackernews",
    "points": 29,
    "published_at": "2026-11-23T20:33:07+00:00",
    "summary": ""
  }
]
```
