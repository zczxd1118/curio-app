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

- 今日日期：`2026-12-05`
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
  "date": "2026-12-05",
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
    "points": 2328197,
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
    "points": 2193670,
    "published_at": "2026-04-22T09:02:25+00:00",
    "summary": "本期视频因为白菜要毕业了，up伤心过度导致了拖更（）"
  },
  {
    "id": "bvid:BV1zBnh6gEkT",
    "domain": "AI",
    "title": "【豆包工作实战】全网都在找的豆包工作ai agent教程来了！从基础操作到高效办公，手把手拆解完整流程，小白也能快速掌握！",
    "url": "http://www.bilibili.com/video/av117490071968274",
    "source": "豆包工作教学课程",
    "platform": "bilibili",
    "points": 1768491,
    "published_at": "2026-10-23T11:55:19+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1xwVr6FEh4",
    "domain": "AI",
    "title": "【全748集】目前B站最全最细的AI Agent开发零基础教程，2026最新版，包含所有干货！七天就能从小白到大神！少走99%的弯路！学完即就业，带你玩转AI！",
    "url": "http://www.bilibili.com/video/av116680671890321",
    "source": "AI大模型码农",
    "platform": "bilibili",
    "points": 1669150,
    "published_at": "2026-06-02T14:20:53+00:00",
    "summary": "视频配套仔料+大模型入门到进阶全套仔料\n已经整理打包好\n如果视频对你有用的话请一键三连【长按点赞】支持一下up哦"
  },
  {
    "id": "bvid:BV1RPET6tEp2",
    "domain": "AI",
    "title": "零基础Vibe Coding教程，vibecoding实战，Claude Code+Codex+Cursor",
    "url": "http://www.bilibili.com/video/av116711944620974",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 1535978,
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
    "points": 1521746,
    "published_at": "2026-03-07T11:28:39+00:00",
    "summary": "【2026最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！"
  },
  {
    "id": "bvid:BV1VZWc6dECG",
    "domain": "AI",
    "title": "【Re:从零开始的AI学习】第一季总集篇｜从入门到用好 AI",
    "url": "http://www.bilibili.com/video/av117430848391663",
    "source": "卡普迪姆",
    "platform": "bilibili",
    "points": 1400023,
    "published_at": "2026-10-13T00:57:21+00:00",
    "summary": "这次，我把【Re：从零开始的 AI 学习】第一季全 13 期完整连在一起啦！\n新来的朋友或者想要查漏补缺的伙伴，现在可以一口气通关！从 AI 入门与提示词技巧，到 Agent 玩法、主流模型对比与使用成本……跟着走一遍就能彻底搞懂。\n希望这个系列能给你带来哪怕一点点启发，欢迎点赞、投币、收藏一键三连支持！也超级欢迎转发安利给身边的朋友～\n\n【目录】\n00:00 导语\n00:32 AI 这三年发生了"
  },
  {
    "id": "bvid:BV14rzQB9EJj",
    "domain": "AI",
    "title": "Claude Code 从 0 到 1 全攻略：MCP / SubAgent / Agent Skill / Hook / 图片 / 上下文处理/ 后台任务",
    "url": "http://www.bilibili.com/video/av115954889596221",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 1351984,
    "published_at": "2026-01-25T08:55:20+00:00",
    "summary": "时间戳如下，方便大家跳转观看：\n \n第一部分：环境搭建与基础交互\n- 01:09 安装 Claude Code\n- 01:43 登录与授权\n- 02:55 第一个实战问题\n- 03:12 三种模式详解 (默认/自动/规划)\n \n第二部分：复杂任务处理与终端控制\n- 06:00 执行终端命令 (Bash)\n- 06:49 使用规划模式 (Plan Mode)\n- 11:06 跳过所有权限检测 (da"
  },
  {
    "id": "bvid:BV1yorUYWEGD",
    "domain": "AI",
    "title": "普通人也可以看的 AI 编程指南 | Cursor 教程｜Cursor 使用技巧和思路｜如何免费使用 Cursor｜AI 编程",
    "url": "http://www.bilibili.com/video/av113786467981446",
    "source": "不正经的前端啊",
    "platform": "bilibili",
    "points": 948768,
    "published_at": "2025-01-07T10:01:48+00:00",
    "summary": "普通人也可以看的 AI 编程指南\n全网最详细的 Cursor 教程\nCursor 核心功能、使用技巧和思路\n如何免费白嫖 Cursor"
  },
  {
    "id": "bvid:BV1cq5q6CEu3",
    "domain": "AI",
    "title": "从夯到拉，锐评 32 个 AI 编程工具！",
    "url": "http://www.bilibili.com/video/av116578532200786",
    "source": "程序员鱼皮",
    "platform": "bilibili",
    "points": 771259,
    "published_at": "2026-05-15T12:35:03+00:00",
    "summary": "一口气带你认识 Cursor、Claude Code、Codex、GitHub Copilot、Windsurf、Trae、Kiro、Qoder、CodeBuddy 等 32 个主流的 AI 编程工具的实测表现，帮你快速找到最适合自己的。\n编程学习教程+实战项目+简历模板：codefather.cn\n开源 AI 编程教程：github.com/liyupi/ai-guide\n视频涵盖 Cursor"
  },
  {
    "id": "bvid:BV1WBG9zgECp",
    "domain": "AI",
    "title": "史上最强 AI 编程工具免费啦！Cursor 保姆级使用教程！新手友好！看到就是赚到！｜ 集成 MCP ！",
    "url": "http://www.bilibili.com/video/av114426116120045",
    "source": "AfterShip",
    "platform": "bilibili",
    "points": 676053,
    "published_at": "2025-05-01T04:00:00+00:00",
    "summary": "相信你已经在网上刷到过不少的 AI 工具，但如果你让我推荐最值得我们每个人学习的一款 AI 工具，那绝对就是史上最强的 AI 编程工具 —— Cursor。为此，我们录制了一个保姆级的 Cursor 新手教程，在这里免费分享给大家。即使你是一个对 AI 完全 0 基础的新手小白，看完这个视频后，你也可以彻底了解 Cursor 这个软件，并知道如何从 0 到 1 用 Cursor 做出入门级的 AI"
  },
  {
    "id": "bvid:BV1WWYE6LEzx",
    "domain": "AI",
    "title": "黑马程序员2026全网最夯VibeCoding零基础入门到实战项目开发全套视频教程，AI辅助编程从入门到实战，涵盖Claude Code、DeepSeek等内容",
    "url": "http://www.bilibili.com/video/av117251667724450",
    "source": "黑马程序员",
    "platform": "bilibili",
    "points": 654529,
    "published_at": "2026-09-14T01:00:00+00:00",
    "summary": "本套视频教程所有配套资料领取方式如下：\n2026黑马程序员AI智能应用开发学习路线图\nhttps://www.bilibili.com/opus/1156896913511940102\n\n【AI智能应用开发学习路线图】（依次向下顺序学习即可）\nJava+AI：BV1TJxCzSEEZ\nPython+AI：BV1sHU9BmEne\nJavaweb+AI：BV1yGydYEE3H\n苍穹外卖：BV1TP"
  },
  {
    "id": "bvid:BV1mzFVzPEB6",
    "domain": "AI",
    "title": "（比刷剧爽！）2026公认最好的《Claude Code》教程，附课件代码—Claude Code探索-测试-重构-调试代码库",
    "url": "http://www.bilibili.com/video/av116005959505146",
    "source": "吴恩达Agentic",
    "platform": "bilibili",
    "points": 557283,
    "published_at": "2026-02-03T09:29:30+00:00",
    "summary": "视频来源：DeepLearning.AI\n课件代码：评论区自取\n本课程我们将学习到：\n1.使用 Claude 代码来探索、开发、测试、重构和调试代码库。\n2.使用 MCP 服务器（例如 Playwright 和 Figma MCP 服务器）扩展 Claude Code 的功能。\n3.将 Claude Code 最佳实践应用于三个项目：探索和开发 RAG 聊天机器人的代码库，重构电子商务数据的 Ju"
  },
  {
    "id": "bvid:BV1SRM86xEPE",
    "domain": "AI",
    "title": "一口气学会 Vibe Coding AI 编程！从开荒到做出第一个项目【附完整文档】【Cursor】【0基础教学】",
    "url": "http://www.bilibili.com/video/av116879800665673",
    "source": "Git源宝",
    "platform": "bilibili",
    "points": 502355,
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
    "points": 498012,
    "published_at": "2026-11-08T09:14:07+00:00",
    "summary": "最近Claude桌面端（Claude Desktop） 有了一大波功能更新。随着一步步的迭代，它已经把 Claude Code 的编程、Claude Design 的设计，以及 Claude Cowork 的办公等核心能力，全部收入了同一个桌面客户端，特别是Claude Code已经从原本黑乎乎的命令行工具，进化成了桌面客户端的完全体形态。再搭配上超强的Opus5.5 模型，已经能称得上是地表顶级"
  },
  {
    "id": "bvid:BV1oPFDzQEG7",
    "domain": "AI",
    "title": "手把手教你在国内使用Claude Code！小白一听就懂！",
    "url": "http://www.bilibili.com/video/av116044647630574",
    "source": "我是阿众",
    "platform": "bilibili",
    "points": 496990,
    "published_at": "2026-02-10T05:24:58+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV154426xEha",
    "domain": "AI",
    "title": "我的 AI 编程全流程：如何使用 AI 稳定交付一个高质量的产品",
    "url": "http://www.bilibili.com/video/av117178586240848",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 429458,
    "published_at": "2026-08-29T11:38:24+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1VC7g6vE9f",
    "domain": "AI",
    "title": "Vibe Coding是什么？从AI模型、Agent到工作流，彻底搞懂AI编程工具",
    "url": "http://www.bilibili.com/video/av116796937997854",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 381989,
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
    "points": 359546,
    "published_at": "2025-07-30T02:00:00+00:00",
    "summary": "【配套资料】关注公众号：尚硅谷教育，回复“大模型”免费获取\n【课程简介】从概念到安装，再到Claude Code的具体使用，开发效率原地起飞！"
  },
  {
    "id": "bvid:BV1qJs16WEJj",
    "domain": "AI",
    "title": "今天体验的人生副本是:沉迷vibe coding走火入魔的AI嘉豪",
    "url": "http://www.bilibili.com/video/av117635899524333",
    "source": "vibe睦头人",
    "platform": "bilibili",
    "points": 357632,
    "published_at": "2026-11-18T06:01:48+00:00",
    "summary": "ai生成，仅供娱乐，如有雷同，纯属巧合（（"
  },
  {
    "id": "bvid:BV1uronYREWR",
    "domain": "AI",
    "title": "MCP终极指南 - 从原理到实战，带你深入掌握MCP（基础篇）",
    "url": "http://www.bilibili.com/video/av114339210073708",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 339045,
    "published_at": "2025-04-15T00:59:13+00:00",
    "summary": "MCP终极指南 - 带你深入掌握MCP（基础篇）\n\n时间轴：\n01:05 MCP简要介绍\n02:47 安装 MCP Host（Cline）\n03:15 配置 Cline 用的 API Key\n06:01 第一个 MCP 问题\n06:31 概念解释：MCP Server 和 Tool\n09:13 配置 MCP Server\n14:19 使用 MCP Server\n15:24 MCP 交互流程详解\n1"
  },
  {
    "id": "bvid:BV15Vhy6cEhd",
    "domain": "AI",
    "title": "通俗易懂地讲解什么是Agent？",
    "url": "http://www.bilibili.com/video/av117330906449673",
    "source": "洪涛同学LovTech",
    "platform": "bilibili",
    "points": 313256,
    "published_at": "2026-09-25T09:12:59+00:00",
    "summary": "从0到1搭建一个简易Agent，从小白的角度出发解释Agent是如何运行的？"
  },
  {
    "id": "bvid:BV1BvR1BtEFD",
    "domain": "AI",
    "title": "Vibe Coding纯小白教程：对AI说话就做出软件。手把手带你做出1个软件！",
    "url": "http://www.bilibili.com/video/av116521405780262",
    "source": "大牙大-",
    "platform": "bilibili",
    "points": 312174,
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
    "points": 247202,
    "published_at": "2026-06-02T05:57:01+00:00",
    "summary": "【2026最新版】这绝对是B站讲的最好的Cursor全流程实战教程， 全程干货无废话，学完即就业！\n视频教程 附 所需源码 文档 软件"
  },
  {
    "id": "bvid:BV1nsuu6nEpt",
    "domain": "AI",
    "title": "【AI教程】B站最全最细的提示词工程零基础全套教程，一个小时快速入门提示词工程，学完即可就业！看完这一套提示词教程就够了！",
    "url": "http://www.bilibili.com/video/av117059132463676",
    "source": "大模型基础",
    "platform": "bilibili",
    "points": 217746,
    "published_at": "2026-08-08T12:04:00+00:00",
    "summary": "【AI教程】B站最全最细的提示词工程零基础全套教程，一个小时快速入门提示词工程，学完即可就业！看完这一套提示词教程就够了！"
  },
  {
    "id": "bvid:BV1sZMq6qEko",
    "domain": "AI",
    "title": "从0做出你的第一个App ｜ 零基础AI编程保姆教程",
    "url": "http://www.bilibili.com/video/av117038647352026",
    "source": "木子不写代码",
    "platform": "bilibili",
    "points": 212150,
    "published_at": "2026-08-07T12:15:00+00:00",
    "summary": "这期视频，我会手把手带你，用 AI 做出你的第一个 App。\n全程假设你没有任何编程和AI的基础，\n我们从如何写需求提示词开始，\n到确定页面结构和设计，\n产品需求文档，\n开发计划，\n第一版APP验收，\ngit代码存档，\n二次开发，\n界面美化，\n做好的APP也会开源给到大家，\n我也会演示如何获取这个项目源代码并且用AI继续定制开发，\n视频到最后，\n你会收获一个为自己的工作和生活定制的专属APP！\n和"
  },
  {
    "id": "bvid:BV13R5EzbE6E",
    "domain": "AI",
    "title": "火遍全网的MCP是什么？怎么用？如何自己开发一个MCP服务？一个视频带你入门！",
    "url": "http://www.bilibili.com/video/av114358956854079",
    "source": "玄离199",
    "platform": "bilibili",
    "points": 188502,
    "published_at": "2025-04-18T12:48:54+00:00",
    "summary": "MCPPPPPPPPPPPPPPPPPPPP"
  },
  {
    "id": "bvid:BV1jGtEzNEAv",
    "domain": "AI",
    "title": "免费Claude Code，免费模型有满血版几成功力？ Claude Code高热度AI编程工具",
    "url": "http://www.bilibili.com/video/av114975116889411",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 182917,
    "published_at": "2025-08-05T08:05:56+00:00",
    "summary": "Claude Code虽好，价格受不了。本期介绍几种免费方案。 Claude Code 是近期热度最高的AI编程工具。Pro用户每5小时只能用10-40条，如果想用的爽起码得开一个Max计划。\n\n本期视频我们介绍几种免费（低成本）用Claude Code的方法，分别是魔搭社区的Qwen3 Coder，Gemini 的免费 API，还有最新国产模型 GLM4.5。 我们来对比下这些平替方案能达到满血"
  },
  {
    "id": "bvid:BV1oG3w6wEZB",
    "domain": "AI",
    "title": "【Codex入门】10分钟速通Codex搞定Vibe Coding!",
    "url": "http://www.bilibili.com/video/av116992023462138",
    "source": "学姐潇潇",
    "platform": "bilibili",
    "points": 163842,
    "published_at": "2026-07-27T12:55:18+00:00",
    "summary": "因为我在刚开始的阶段，碰到了很多并不是零基础的教程，所以有了这期视频~"
  },
  {
    "id": "bvid:BV1VQWb6eEeo",
    "domain": "AI",
    "title": "全网最详细的 AI 入门课：一期视频搞懂 58 个 AI 术语，从大模型到 Agent、MCP、Skill",
    "url": "http://www.bilibili.com/video/av117587144940374",
    "source": "亚里今天也要AI",
    "platform": "bilibili",
    "points": 136238,
    "published_at": "2026-11-09T15:20:10+00:00",
    "summary": "这可能是你看过的，最详细的 AI 入门课。\n一期视频，带你搞懂 AI 里最常见的 58 个概念和名词：从最基础的大模型、Token，到现在最火的 Agent、MCP、Skill，每一个都讲清楚它是什么、怎么工作，和其他概念有什么区别。\n五个部分循序渐进，最后用学到的词，一句一句读懂一页真的模型更新日志。\n\n00:00 开场\n00:27 课程路线：五个部分\n【第一部分 AI 和大模型是什么】\n00:"
  },
  {
    "id": "bvid:BV1Qcg6zgEhU",
    "domain": "AI",
    "title": "【AI Agent实战】从零开始教你搭建Agent智能体，小白也能学会的保姆级教程！让你少走99%弯路！",
    "url": "http://www.bilibili.com/video/av114771105945944",
    "source": "讲AI的小坛",
    "platform": "bilibili",
    "points": 131408,
    "published_at": "2025-06-30T07:26:07+00:00",
    "summary": "【AI Agent实战】从零开始的智能体搭建，小白也能学会的保姆级教程！让你少走99%弯路，最简单易懂的大模型教程"
  },
  {
    "id": "bvid:BV15hNq6LE6V",
    "domain": "AI",
    "title": "10月最新Claude防封号最安全的！注册+订阅充值教程！A畜看到直接腿软，大喊完蛋了，随后呜呼",
    "url": "http://www.bilibili.com/video/av116923035617928",
    "source": "帅气逼人的B友",
    "platform": "bilibili",
    "points": 94966,
    "published_at": "2026-07-15T09:16:34+00:00",
    "summary": "已经改了"
  },
  {
    "id": "bvid:BV1TuQmBVEdB",
    "domain": "AI",
    "title": "15 条高频实用的 Claude Code 技巧，助你快速掌握 Claude Code",
    "url": "http://www.bilibili.com/video/av116289175555950",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 84216,
    "published_at": "2026-03-25T09:49:21+00:00",
    "summary": "本视频详细介绍了十五个 claudecode 常用技巧，分别如下：\n1、设置 cc 别名\n2、用 /init命令重构/初始化CLAUDE.md 文档\n3、不喜欢终端但又想使用Claude Code,使用其他 UI\n4、按 Esc 键是停止。按 Esc+Esc 可以直接进入/rewind 模式进行回滚。\n5、在跟 Claude 对话时，提供详细的反馈链路\n6、安装一个针对你语言的代码智能插件（LSP"
  },
  {
    "id": "bvid:BV17Lap6VEUr",
    "domain": "AI",
    "title": "【全80集】Vibe Coding 零基础入门到实战教程，由浅入深（全程干货）",
    "url": "http://www.bilibili.com/video/av117353572468721",
    "source": "数据拾光屋",
    "platform": "bilibili",
    "points": 79981,
    "published_at": "2026-10-02T09:25:00+00:00",
    "summary": "本套教程专门为零基础学员而制，全程干货无废话，喜欢的小伙伴记得点赞三连喔 ~"
  },
  {
    "id": "bvid:BV1ZdcQzfEWz",
    "domain": "AI",
    "title": "claude code是什么？",
    "url": "http://www.bilibili.com/video/av116205406918367",
    "source": "计算机大白呀",
    "platform": "bilibili",
    "points": 64880,
    "published_at": "2026-03-13T09:45:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1BDPszFEau",
    "domain": "AI",
    "title": "Claude Code 官方最强插件 claude-plugins-official ，AI编程全流程覆盖",
    "url": "http://www.bilibili.com/video/av116181012906632",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 63817,
    "published_at": "2026-03-06T07:22:05+00:00",
    "summary": "本视频介绍了 claude 官方的最强插件claude-plugins-official的九个常用技能/命令/子代理，涵盖了技能创建，md 文档维护，代码简化，功能开发，git 提效：\n1、skill-creator\n2、claude-md-management\n3、code-simplifier\n4、feature-dev\n5、frontend-design\n6、hookify\n7、pr-rev"
  },
  {
    "id": "bvid:BV1A1FVzFExr",
    "domain": "AI",
    "title": "OpenCode &amp; OpenWork 快速上手教程，让AI Agent接管你所有工作。",
    "url": "http://www.bilibili.com/video/av116005892262597",
    "source": "杰森的效率工坊",
    "platform": "bilibili",
    "points": 57427,
    "published_at": "2026-02-03T09:08:38+00:00",
    "summary": "OpenCode 和 OpenWork，可能是 2026 年个人用户最划算的 AI 智能体方案。\nClaude Code 虽然好用但太贵且封闭限制还多。 如果你在找 Claude Code 的开源替代方案，或者想用 AI Agent 自动干活，本期视频可以直接照着做。"
  },
  {
    "id": "bvid:BV1oLGcz5EEb",
    "domain": "AI",
    "title": "详解8款AI编程工具：哪款更适合你？",
    "url": "http://www.bilibili.com/video/av114822561662583",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 51008,
    "published_at": "2025-07-09T09:35:12+00:00",
    "summary": "详解8款AI编程工具：哪款更适合你？\n如何选择\n从需求层面\n1）如果是小项目，小脚本，练手，选择顺序如下\ntrae&gt;windsurf&gt;trae国内版&gt;灵码&gt;codebuddy\n2）如果是中大型项目，且你没有编程基础，那么选择放弃\n如果是中大型项目，且你有编程基础，预算一般，则选择如下优先级\n cursor&gt;augment-code&gt;trae\n预算充足，则选择如下"
  },
  {
    "id": "bvid:BV1NddKBvEsY",
    "domain": "AI",
    "title": "claude code 桌面端安装并且配置第三方api使用教程，想体验的尽早吧，因为这公司可能不知道哪天抽风就会禁用了！#claude #ai #人工智能",
    "url": "http://www.bilibili.com/video/av116535968466799",
    "source": "菜鸡的老黎",
    "platform": "bilibili",
    "points": 43880,
    "published_at": "2026-05-07T23:56:28+00:00",
    "summary": "claude code 桌面端安装并且配置第三方api使用教程，想体验的尽早吧，因为这公司可能不知道哪天抽风就会禁用了！#claude #ai #人工智能 #agent"
  },
  {
    "id": "bvid:BV1mZ8F6tE8q",
    "domain": "AI",
    "title": "本地大模型保姆级教程｜安装、概念、接入Agent，你自己的AI",
    "url": "http://www.bilibili.com/video/av117126056643965",
    "source": "老陈爱刷机",
    "platform": "bilibili",
    "points": 43271,
    "published_at": "2026-08-20T04:58:51+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 38441,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1bisw6XEUq",
    "domain": "AI",
    "title": "【全748集】目前B站最全最细的AI Agent零基础全套教程，2026最新版，包含所有干货！七天就能从小白到大神！少走99%的弯路！学完即就业，带你玩转AI！",
    "url": "http://www.bilibili.com/video/av117624625171065",
    "source": "Agent搭建",
    "platform": "bilibili",
    "points": 38101,
    "published_at": "2026-11-16T06:16:29+00:00",
    "summary": "【全748集】目前B站最全最细的AI Agent零基础全套教程，2026最新版，包含所有干货！七天就能从小白到大神！少走99%的弯路！学完即就业，带你玩转AI！"
  },
  {
    "id": "bvid:BV1XeHK6fEta",
    "domain": "AI",
    "title": "最新版Claude Code安装教程 | 接入DeepSeek（附最新安装操作文档+Windows/Mac指令）",
    "url": "http://www.bilibili.com/video/av117495709047354",
    "source": "佬刘AI",
    "platform": "bilibili",
    "points": 37888,
    "published_at": "2026-10-24T11:48:21+00:00",
    "summary": "最新版Claude Code安装教程 | 接入DeepSeek（附最新安装操作文档+Windows/Mac指令）\n\n所有均已改正，视频均为展示用途，无任何引导性质。"
  },
  {
    "id": "bvid:BV1GrxW6XEGD",
    "domain": "AI",
    "title": "免费云服务器白嫖教程，免实名，可持续免费续费，免绑手机号，带静态IP，注册就送，可用于学习Linux或运行轻量项目",
    "url": "http://www.bilibili.com/video/av117540168668906",
    "source": "MatcheFilm",
    "platform": "bilibili",
    "points": 27968,
    "published_at": "2026-11-01T08:16:21+00:00",
    "summary": "群号：566750062\n\n会员活动注册渠道：https://www.xiaotucloud.top/vip\n免费云服务器申请通道：https://vps.xiaotucloud.top\n\nEch0轻量博客一键部署脚本：wget https://raw.githubusercontent.com/XiaoTuCloud/vps_shell/refs/heads/main/ech0/ech0.sh "
  },
  {
    "id": "bvid:BV1i4GNzWEHP",
    "domain": "AI",
    "title": "【Cursor安装】目前最好用的AI编程软件Cursor安装教程+如何汉化",
    "url": "http://www.bilibili.com/video/av114824105302737",
    "source": "兔子喵爱编程",
    "platform": "bilibili",
    "points": 26049,
    "published_at": "2025-07-09T16:05:07+00:00",
    "summary": "有无编程基础都可以尝试一下AI编程，编程真的很简单也很有趣！！\n后面会出详细的cursor使用教程，大家可以持续追更一下"
  },
  {
    "id": "bvid:BV1zjd3BiEzo",
    "domain": "AI",
    "title": "别再二选一：Claude Code + Codex 联用才是最强姿势",
    "url": "http://www.bilibili.com/video/av116537746791000",
    "source": "星小脉",
    "platform": "bilibili",
    "points": 24961,
    "published_at": "2026-05-08T07:34:23+00:00",
    "summary": "Codex 已悄然追上 Claude Code，GPT 5.5 比肩 Opus 4.7、OpenAI Pro 额度更大方。但作者 Chase 想说：别再纠结谁更好，最佳姿势是把两者一起用——Codex 桌面应用直接跑 Claude Code 终端，让两个模型互查方案、互查代码（一次实测 Claude Code 帮 Codex 抓出 20 个 bug）。背后更重要的思路是 tool agnostic"
  },
  {
    "id": "bvid:BV1E8Tk6MEkw",
    "domain": "AI",
    "title": "AI Agent教程全集丨从入门到进阶丨适合99%小白入行的Agent教程！360°讲解大模型合集（比例RAG +langchain+Agent)全程干货无废话",
    "url": "http://www.bilibili.com/video/av116848259498783",
    "source": "Agent教程",
    "platform": "bilibili",
    "points": 23168,
    "published_at": "2026-07-02T03:38:47+00:00",
    "summary": "陆陆续续也整理了不少资源，希望能帮大家少走一些弯路！无论是学业还是事业，都希望你顺顺利利  看在UP这么努力的份上，求个三连+关注嘛\n\n1️⃣ 大模型入门学习路线图（附学习资源）\n2️⃣ 大模型方向必读书籍PDF版\n3️⃣ 大模型面试题库\n4️⃣ 大模型项目源码\n5️⃣ 超详细海量大模型LLM实战项目\n6️⃣ Langchain/RAG/Agent学习资源\n7️⃣ LLM大模型系统0到1入门学习教"
  },
  {
    "id": "bvid:BV1njtUeeE56",
    "domain": "AI",
    "title": "Unity + Cursor AI编程，让AI帮你写代码",
    "url": "http://www.bilibili.com/video/av113179434683184",
    "source": "Cool灬浩",
    "platform": "bilibili",
    "points": 22888,
    "published_at": "2024-09-22T05:02:40+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1wMsF6NEX9",
    "domain": "AI",
    "title": "【吴恩达】全159集（完整版）耗时一个月整理的Vibe Coding课程，从入门到进阶，详细讲解，通俗易懂，适合所有零基础新人小白学习，学完即可就业！！！",
    "url": "http://www.bilibili.com/video/av117624105147913",
    "source": "吴恩达Agentic",
    "platform": "bilibili",
    "points": 22377,
    "published_at": "2026-11-16T03:57:37+00:00",
    "summary": "视频来源：DeepLearning.AI\n本课程我们将学习到：\n解决 AI 写代码无规范、项目混乱、新旧代码无法兼容、迭代失控等痛点，完整演示一套标准化 AI 软件开发流水线：从环境初始化、项目章程、功能规范编写，到 AI 自动编码、自动化校验、多轮需求迭代、MVP 交付，最后讲解遗留项目改造、自定义工作流、可替换编码 Agent 底层设计，全程带完整项目实操。"
  },
  {
    "id": "bvid:BV1b55d63EJw",
    "domain": "AI",
    "title": "Claude code居然这么好看？Ghostty配置指南",
    "url": "http://www.bilibili.com/video/av116573348041027",
    "source": "珍妮丁丁AI说",
    "platform": "bilibili",
    "points": 20089,
    "published_at": "2026-05-14T14:17:06+00:00",
    "summary": "Claude Code 看起来很硬核，\n但终端界面其实可以配得很好看。\nMac 用户的 Ghostty 配置指南送上！"
  },
  {
    "id": "hn:50611576",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Reinstates Jensen Huang as CEO",
    "url": "https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html",
    "source": "jaz",
    "platform": "hackernews",
    "points": 2871,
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
    "points": 951,
    "published_at": "2026-11-30T12:24:47+00:00",
    "summary": ""
  },
  {
    "id": "hn:50730556",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia partners with SpaceX to launch datacenters into space",
    "url": "https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880",
    "source": "jonbaer",
    "platform": "hackernews",
    "points": 566,
    "published_at": "2026-12-02T15:41:51+00:00",
    "summary": ""
  },
  {
    "id": "hn:50689389",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege",
    "url": "https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/",
    "source": "DeepLogin",
    "platform": "hackernews",
    "points": 378,
    "published_at": "2026-11-29T16:24:27+00:00",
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
    "id": "hn:50690625",
    "domain": "AI 算力 / 半导体",
    "title": "Four federal cases trace $974M in Nvidia chips and servers to China",
    "url": "https://ailately.com/articles/chip-smuggling-route-to-china",
    "source": "ryanedennis",
    "platform": "hackernews",
    "points": 337,
    "published_at": "2026-11-29T18:28:11+00:00",
    "summary": ""
  },
  {
    "id": "hn:50694304",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia reportedly cuts gaming GPU supply by another 20-30% for Q4",
    "url": "https://videocardz.com/newz/nvidia-reportedly-cuts-gaming-gpu-supply-by-another-20-30-for-q4",
    "source": "extasetoi12",
    "platform": "hackernews",
    "points": 290,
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
    "id": "hn:50767641",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Delays Quarterly Report Due to Material Weaknesses in Internal Controls",
    "url": "https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645",
    "source": "recsv-heredoc",
    "platform": "hackernews",
    "points": 195,
    "published_at": "2026-12-04T22:12:40+00:00",
    "summary": ""
  },
  {
    "id": "hn:50731700",
    "domain": "AI 算力 / 半导体",
    "title": "Lawmakers describe 'willful blindness' by Nvidia's Huang about national security",
    "url": "https://www.npr.org/2026/12/01/nx-s1-6059384/congress-nvidia-jensen-huang-hearings",
    "source": "blinding-streak",
    "platform": "hackernews",
    "points": 156,
    "published_at": "2026-12-02T16:47:26+00:00",
    "summary": ""
  },
  {
    "id": "hn:50754174",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia CEO faces ridicule and rebuke from both parties over affair scandal",
    "url": "https://www.reuters.com/world/china/us-senators-grill-nvidia-ceo-jensen-huang-over-china-first-public-hearing-2026-12-03/",
    "source": "JumpCrisscross",
    "platform": "hackernews",
    "points": 59,
    "published_at": "2026-12-03T23:44:49+00:00",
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
    "id": "hn:50768492",
    "domain": "AI 算力 / 半导体",
    "title": "Odds that Jensen Huang departs Nvidia again rise after congressional testimony",
    "url": "https://www.cnbc.com/2026/12/04/odds-jensen-huang-departs-nvidia-again-rise-after-testimony.html",
    "source": "MilnerRoute",
    "platform": "hackernews",
    "points": 19,
    "published_at": "2026-12-04T23:48:09+00:00",
    "summary": ""
  },
  {
    "id": "hn:50768190",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia NT-10Q",
    "url": "https://www.sec.gov/Archives/edgar/data/1045810/000104581026000095/q3fy27nt10-q.htm",
    "source": "petethomas",
    "platform": "hackernews",
    "points": 19,
    "published_at": "2026-12-04T23:12:54+00:00",
    "summary": ""
  },
  {
    "id": "hn:50767861",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia finds 'material weakness' in controls over financial reporting",
    "url": "https://www.ft.com/content/5b6c122b-1b13-4d06-8f4e-b43705b68803",
    "source": "JumpCrisscross",
    "platform": "hackernews",
    "points": 19,
    "published_at": "2026-12-04T22:35:46+00:00",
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
    "id": "rss:https://www.eetimes.com/teaching-robots-to-read-the-room/",
    "domain": "AI 算力 / 半导体",
    "title": "Teaching Robots to Read the Room",
    "url": "https://www.eetimes.com/teaching-robots-to-read-the-room/",
    "source": "Rebecca Pool",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T23:00:00+00:00",
    "summary": "From recognizing gestures to mastering conversation, researchers are giving robots the social intelligence they need to become welcome company, rather than tolerated tools. The post Teaching Robots to"
  },
  {
    "id": "rss:https://www.eetimes.com/building-smarter-more-efficient-amrs-with-integrated-ai-compute-and-software/",
    "domain": "AI 算力 / 半导体",
    "title": "Building Smarter, More Efficient AMRs with Integrated AI Compute and Software",
    "url": "https://www.eetimes.com/building-smarter-more-efficient-amrs-with-integrated-ai-compute-and-software/",
    "source": "David Olsen, Senior Manager, Product Marketing, SiMa.ai",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T15:00:00+00:00",
    "summary": "As autonomous mobile robots (AMRs) move into increasingly dynamic and unstructured environments, traditional navigation systems face growing challenges in interpreting their surroundings and respondin"
  },
  {
    "id": "rss:https://www.eetimes.com/u-s-manufacturing-activity-sustains-expansion-in-november/",
    "domain": "AI 算力 / 半导体",
    "title": "U.S. Manufacturing Activity Sustains Expansion in November",
    "url": "https://www.eetimes.com/u-s-manufacturing-activity-sustains-expansion-in-november/",
    "source": "News Desk",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T14:26:55+00:00",
    "summary": "Manufacturing hiring and new orders accelerate in November, keeping industrial growth steady. The post U.S. Manufacturing Activity Sustains Expansion in November appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/advanced-packaging-and-ai-chips-drive-materials-innovation/",
    "domain": "AI 算力 / 半导体",
    "title": "Advanced Packaging and AI Chips Drive Materials Innovation",
    "url": "https://www.eetimes.com/advanced-packaging-and-ai-chips-drive-materials-innovation/",
    "source": "Merck KGaA, Darmstadt, Germany",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T08:52:11+00:00",
    "summary": "AI chip demand, advanced packaging and faster materials development are reshaping Merck KGaA, Darmstadt, Germany's semiconductor technology strategy. The post Advanced Packaging and AI Chips Drive Mat"
  },
  {
    "id": "rss:https://www.eetimes.com/clouds-over-quantum-security-the-dutch-bid-to-make-satellite-qkd-useful/",
    "domain": "AI 算力 / 半导体",
    "title": "Clouds Over Quantum Security: The Dutch Bid to Make Satellite QKD Useful",
    "url": "https://www.eetimes.com/clouds-over-quantum-security-the-dutch-bid-to-make-satellite-qkd-useful/",
    "source": "Pat Brans",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T08:39:28+00:00",
    "summary": "Experts from TNO and SES offer perspectives on satellite quantum key distribution. Security, cost, and customer demand remain open questions. The post Clouds Over Quantum Security: The Dutch Bid to Ma"
  },
  {
    "id": "rss:https://www.eetimes.com/lets-get-physical-ai-with-humanoid-robotics/",
    "domain": "AI 算力 / 半导体",
    "title": "Let’s Get Physical (AI) with Humanoid Robotics",
    "url": "https://www.eetimes.com/lets-get-physical-ai-with-humanoid-robotics/",
    "source": "Nitin Dahad",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-03T21:16:52+00:00",
    "summary": "Physical AI is moving from factory automation to autonomous robots as edge AI, sensors, and automotive tech converge. The post Let’s Get Physical (AI) with Humanoid Robotics appeared first on EE Times"
  },
  {
    "id": "rss:https://www.eetimes.com/hands-free-car-access-with-24-ghz-radar/",
    "domain": "AI 算力 / 半导体",
    "title": "Hands-free Car Access with 24 GHz Radar",
    "url": "https://www.eetimes.com/hands-free-car-access-with-24-ghz-radar/",
    "source": "Daniel Englisch and Dr. Thomas Wirschem, Radar Product Group, Infineon Technologies AG, Joseph Esmieu and Hervé Richard, Vehicle Access Sensors Product Group, Schaeffler AG",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-03T14:00:00+00:00",
    "summary": "Explore how Schaeffler and Infineon make hands-free vehicle access work in everyday conditions using reliable, low-power 24 GHz radar technology. The post Hands-free Car Access with 24 GHz Radar appea"
  },
  {
    "id": "rss:https://www.eetimes.com/jingbei-tongyu-integrated-supply-chain-for-the-global-electronics-industry/",
    "domain": "AI 算力 / 半导体",
    "title": "Jingbei Tongyu: Integrated Supply Chain for the Global Electronics Industry",
    "url": "https://www.eetimes.com/jingbei-tongyu-integrated-supply-chain-for-the-global-electronics-industry/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-03T13:51:37+00:00",
    "summary": "Explore how Jingbei Tongyu’s distribution and manufacturing model tackles electronics supply risks with stock, sourcing, and custom connectors. The post Jingbei Tongyu: Integrated Supply Chain for the"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/micron-exits-mobile-nand-after-dropping-its-crucial-retail-business-ceo-shifts-3d-nand-output-to-high-margin-data-center-ssds-keeps-lpddr5x-and-lpddr6",
    "domain": "AI 算力 / 半导体",
    "title": "Micron exits mobile NAND after dropping its Crucial retail business",
    "url": "https://www.tomshardware.com/pc-components/ssds/micron-exits-mobile-nand-after-dropping-its-crucial-retail-business-ceo-shifts-3d-nand-output-to-high-margin-data-center-ssds-keeps-lpddr5x-and-lpddr6",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T11:30:00+00:00",
    "summary": "Micron CEO admits that the company has largely exited mobile 3D NAND market and is now focused entirely on data center SSDs."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/overclocking/russian-overclocker-pushes-ryzen-5-5600-to-5-4-ghz-on-a-pc-inside-an-inflatable-kiddie-pool-on-a-balcony-in-8-5c-weather-chip-reaches-number-four-slot-on-cinebench-r23-leaderboard-in-its-class",
    "domain": "AI 算力 / 半导体",
    "title": "Russian overclocker pushes Ryzen 5 5600 to 5.4 GHz on a PC inside an inflatable kiddie pool on a balcony in -8.5C weather",
    "url": "https://www.tomshardware.com/pc-components/overclocking/russian-overclocker-pushes-ryzen-5-5600-to-5-4-ghz-on-a-pc-inside-an-inflatable-kiddie-pool-on-a-balcony-in-8-5c-weather-chip-reaches-number-four-slot-on-cinebench-r23-leaderboard-in-its-class",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T11:00:00+00:00",
    "summary": "Russian overclocker ilyakuz33 pushed their Ryzen 5 5600 to 5.3 GHz by setting the machine inside a kiddie pool sitting on a balcony in -8.5C weather."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cooling/intels-nova-lake-processors-will-not-require-new-cpu-cooler-chips-require-new-motherboard-but-existing-lga-1851-hardware-gets-compatibility-support",
    "domain": "AI 算力 / 半导体",
    "title": "Intel’s Nova Lake processors will not require new CPU cooler",
    "url": "https://www.tomshardware.com/pc-components/cooling/intels-nova-lake-processors-will-not-require-new-cpu-cooler-chips-require-new-motherboard-but-existing-lga-1851-hardware-gets-compatibility-support",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T21:30:00+00:00",
    "summary": "Intel's next-generation chips will require a new motherboard, but manufacturers are confirming that existing LGA 1851-compatible coolers will support Nova Lake."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/japanese-artist-creates-600-million-fake-records-with-ai-to-poison-the-well-of-stolen-data-sold-online-spoof-database-hosted-on-deliberately-flimsy-website-envision-every-country-having-fictional-information-in-the-future",
    "domain": "AI 算力 / 半导体",
    "title": "Japanese artist creates 600 million fake records with AI to poison the well of stolen data sold online",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/japanese-artist-creates-600-million-fake-records-with-ai-to-poison-the-well-of-stolen-data-sold-online-spoof-database-hosted-on-deliberately-flimsy-website-envision-every-country-having-fictional-information-in-the-future",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T21:00:00+00:00",
    "summary": "Sogen Handa said that they built the website as a form of social activism."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/kioxia-cd9p-r-7-68tb-ssd-review",
    "domain": "AI 算力 / 半导体",
    "title": "Kioxia CD9P-R 7.68TB SSD Review: Rock-steady Gen 5 performance for read-heavy servers",
    "url": "https://www.tomshardware.com/pc-components/ssds/kioxia-cd9p-r-7-68tb-ssd-review",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T20:44:46+00:00",
    "summary": "The Kioxia CD9P-R 7.68TB E3.S data center SSD beats its rated speeds and holds a steady write rate, though sequential writes cap near 7.2 GB/s."
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/gaming-monitors/gigabyte-mo32u24-32-inch-4k-oled-gaming-monitor-review",
    "domain": "AI 算力 / 半导体",
    "title": "Gigabyte MO32U24 4K OLED gaming monitor review: Impressive color, brightness, speed, and value",
    "url": "https://www.tomshardware.com/monitors/gaming-monitors/gigabyte-mo32u24-32-inch-4k-oled-gaming-monitor-review",
    "source": "Christian Eberle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T18:10:42+00:00",
    "summary": "The Gigabyte MO32U24 delivers speed, color, brightness and value in equal measure. It’s a 32-inch QD-OLED with 4K resolution, 240 Hz, Adaptive-Sync, HDR10, DisplayHDR 500 and wide gamut color."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/rockstar-submits-gta-6-and-previously-unseen-archive-of-games-creation-to-national-library-of-france-on-a-hard-drive-unprecedented-donation-sees-game-sketches-transcripts-internal-documents-immortalized-alongside-mozart-victor-hugo",
    "domain": "AI 算力 / 半导体",
    "title": "Rockstar submits GTA 6 and previously unseen archive of game’s creation to National Library of France on a hard drive",
    "url": "https://www.tomshardware.com/video-games/rockstar-submits-gta-6-and-previously-unseen-archive-of-games-creation-to-national-library-of-france-on-a-hard-drive-unprecedented-donation-sees-game-sketches-transcripts-internal-documents-immortalized-alongside-mozart-victor-hugo",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T17:15:00+00:00",
    "summary": "Rockstar donated a hard drive containing the documentation of how it built GTA VI over eight years, including design files and unreleased working versions of the game."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/lego-is-finally-selling-the-smart-brick-alone-for-usd30-including-an-all-in-one-activator-81-piece-set-with-a-smart-brick-and-charger-for-usd40",
    "domain": "AI 算力 / 半导体",
    "title": "Lego is finally selling the SMART Brick alone for $30",
    "url": "https://www.tomshardware.com/tech-industry/lego-is-finally-selling-the-smart-brick-alone-for-usd30-including-an-all-in-one-activator-81-piece-set-with-a-smart-brick-and-charger-for-usd40",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T15:45:00+00:00",
    "summary": "The LEGO SMART Brick you previously only get through dedicated sets is available as a standalone product next year."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/intel-foundry-customers-mulling-equity-investments-cfo-reveals-we-do-not-need-to-raise-money-company-says-prepayments-also-being-considered",
    "domain": "AI 算力 / 半导体",
    "title": "Intel Foundry customers mulling equity investments, CFO reveals",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/intel-foundry-customers-mulling-equity-investments-cfo-reveals-we-do-not-need-to-raise-money-company-says-prepayments-also-being-considered",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T15:30:00+00:00",
    "summary": "Intel is set to tangibly increase CapEx spending on new production capacity as some customers are mulling to make equity investments in the company to secure production capacity in the future."
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/amds-rebadged-steam-deck-chip-begins-to-appear-in-budget-chinese-laptops-processor-resurfaces-as-ryzen-5-7525u-cpu-for-the-budget-market",
    "domain": "AI 算力 / 半导体",
    "title": "AMD’s rebadged Steam Deck chip begins to appear in budget Chinese laptops",
    "url": "https://www.tomshardware.com/laptops/amds-rebadged-steam-deck-chip-begins-to-appear-in-budget-chinese-laptops-processor-resurfaces-as-ryzen-5-7525u-cpu-for-the-budget-market",
    "source": "Joel Loynds",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T14:45:00+00:00",
    "summary": "As Valve struggles to stock its Steam Deck due to ongoing supply chain problems, AMD has rereleased its APU as the Ryzen 5 7525U for budget laptops."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/big-tech/us-senators-grill-jensen-huang-on-chip-smuggling-during-brutal-hearing-your-only-priority-is-nvidias-profits-and-u-s-national-security-be-damned",
    "domain": "AI 算力 / 半导体",
    "title": "US senators grill Jensen Huang on chip smuggling during brutal hearing",
    "url": "https://www.tomshardware.com/tech-industry/big-tech/us-senators-grill-jensen-huang-on-chip-smuggling-during-brutal-hearing-your-only-priority-is-nvidias-profits-and-u-s-national-security-be-damned",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T14:16:19+00:00",
    "summary": "Jensen Huang stood in front of the U.S. Senate Banking committee as they investigated the allegations of chip smuggling into China."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/enterprise-ssd-roadmaps-examined-245tb-drives-shipping-now-512tb-dated-for-2027-and-the-race-to-100-million-iops-rests-on-pcie-7-0",
    "domain": "AI 算力 / 半导体",
    "title": "Enterprise SSD roadmaps examined: who has dated 512TB drives and 100 million IOPS",
    "url": "https://www.tomshardware.com/pc-components/ssds/enterprise-ssd-roadmaps-examined-245tb-drives-shipping-now-512tb-dated-for-2027-and-the-race-to-100-million-iops-rests-on-pcie-7-0",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T13:00:00+00:00",
    "summary": "Where large enterprise SSD roadmaps stand on capacity and speed, from the NAND makers to DapuStor, Phison and FADU, date by date."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/1994-jeep-cherokee-hacked-with-claude-now-has-ai-controlled-electronics-chatgpt-or-any-ai-can-be-used-to-operate-wipers-and-lights-monitor-fuel-and-more",
    "domain": "AI 算力 / 半导体",
    "title": "32-year-old 1994 Jeep Cherokee transformed into an AI-controlled car with Claude-designed central computer",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/1994-jeep-cherokee-hacked-with-claude-now-has-ai-controlled-electronics-chatgpt-or-any-ai-can-be-used-to-operate-wipers-and-lights-monitor-fuel-and-more",
    "source": "Joel Loynds",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T12:10:12+00:00",
    "summary": "A YouTuber has added AI agents to his 1994 Jeep Cherokee, originally using it to pass an emissions test; it now can control the entire vehicle."
  },
  {
    "id": "rss:https://www.tomshardware.com/networking/ualink-adopters-drop-the-technology-as-marvell-cancels-native-ualink-switches-as-they-say-in-the-networking-business-ethernet-always-wins-says-ceo-during-earnings-call",
    "domain": "AI 算力 / 半导体",
    "title": "UALink adopters drop the technology as Marvell cancels native UALink switches — ‘as they say in the networking business, Ethernet always wins’ says CEO during earnings call",
    "url": "https://www.tomshardware.com/networking/ualink-adopters-drop-the-technology-as-marvell-cancels-native-ualink-switches-as-they-say-in-the-networking-business-ethernet-always-wins-says-ceo-during-earnings-call",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T12:00:00+00:00",
    "summary": "Marvell abandons development of native UALink switches, set to focus on UALink-over-Ethernet, Ethernet for scale-up Networking, other Ethernet-based solutions for scale-up connectivity."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/gamestops-usd100-million-game-informer-vault-auction-hits-a-wall-as-ebay-reportedly-halts-bidding-relaunched-magazine-steps-in-with-offer-to-turn-35-year-archive-into-a-museum-following-controversial-sale-attempt",
    "domain": "AI 算力 / 半导体",
    "title": "GameStop’s $100 million Game Informer Vault auction hits a wall as eBay reportedly halts bidding",
    "url": "https://www.tomshardware.com/video-games/gamestops-usd100-million-game-informer-vault-auction-hits-a-wall-as-ebay-reportedly-halts-bidding-relaunched-magazine-steps-in-with-offer-to-turn-35-year-archive-into-a-museum-following-controversial-sale-attempt",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T11:41:55+00:00",
    "summary": "GameStop's controversial sale of over 14,000 pieces of memorabilia, built up over 30 years by Game Informer magazine staff, has reportedly been halted by eBay at the $100 million mark."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/score-a-huge-usd660-discount-on-this-1440p-gaming-pc-with-an-rtx-5060-ti-16gb-now-usd1-639-liquid-cooled-skytech-rig-features-an-eight-core-amd-cpu-16gb-ddr-and-a-1tb-ssd",
    "domain": "AI 算力 / 半导体",
    "title": "Score a huge $660 discount on this 1440p gaming PC with an RTX 5060 Ti 16GB, now $1,639",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/score-a-huge-usd660-discount-on-this-1440p-gaming-pc-with-an-rtx-5060-ti-16gb-now-usd1-639-liquid-cooled-skytech-rig-features-an-eight-core-amd-cpu-16gb-ddr-and-a-1tb-ssd",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T10:31:16+00:00",
    "summary": "You can pick up this Skytech gaming PC from Neweg with an RTX 5060 Ti 16GB, AMD Ryzen 7 9700X, 16GB DDR5, and a 1TB SS with a $660 discount, now $1,639.99."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/chinese-satellite-firm-used-16-nvidia-a800-gpus-to-train-military-spotting-ai-before-selling-a-satellite-to-iran-tehran-used-it-to-target-u-s-bases-in-saudi-arabia-and-jordan",
    "domain": "AI 算力 / 半导体",
    "title": "Chinese satellite firm used 16 Nvidia A800 GPUs to train military-spotting AI before selling a satellite to Iran",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/chinese-satellite-firm-used-16-nvidia-a800-gpus-to-train-military-spotting-ai-before-selling-a-satellite-to-iran-tehran-used-it-to-target-u-s-bases-in-saudi-arabia-and-jordan",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T10:30:00+00:00",
    "summary": "Chinese satellite company trains AI on Nvidia GPUs, then sells satellite images to Iran's Revolutionary Guard."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/overclocker-uses-claude-to-crack-a-three-year-old-rtx-3050-bottleneck-ai-built-cuda-tools-expose-a-hidden-37-5-w-vbios-power-limit",
    "domain": "AI 算力 / 半导体",
    "title": "Overclocker uses Claude to crack a three-year-old RTX 3050 bottleneck",
    "url": "https://www.tomshardware.com/pc-components/gpus/overclocker-uses-claude-to-crack-a-three-year-old-rtx-3050-bottleneck-ai-built-cuda-tools-expose-a-hidden-37-5-w-vbios-power-limit",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T10:00:00+00:00",
    "summary": "Modder finally overclock his RTX 3050 after three years with Claude's help — automating testing and data collection proved invaluable in locating hidden power limit"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/congressman-accuses-nvidia-trump-of-violating-constitutional-restrictions-on-gpu-export-fees-to-china-they-were-trying-to-do-something-illegal-says-gregory-meeks",
    "domain": "AI 算力 / 半导体",
    "title": "Congressman accuses Nvidia, Trump of violating constitutional restrictions on GPU export fees to China — ‘They were trying to do something illegal,’ says Gregory Meeks",
    "url": "https://www.tomshardware.com/pc-components/gpus/congressman-accuses-nvidia-trump-of-violating-constitutional-restrictions-on-gpu-export-fees-to-china-they-were-trying-to-do-something-illegal-says-gregory-meeks",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-03T21:00:00+00:00",
    "summary": "Democrat Gregory Meeks questions how the U.S. government circumvented the law to get fees from AI accelerators sold to China as Nvidia donated $25 billion to Trump's White House ballroom project, part"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/cloudflare-accelerates-full-shift-to-post-quantum-encryption-amid-ai-driven-cracking-fears-tls-certificates-to-be-replaced-with-quantum-safe-merkle-tree-certificates-in-2027",
    "domain": "AI 算力 / 半导体",
    "title": "Cloudflare accelerates full shift to post-quantum encryption amid AI-driven cracking fears — TLS certificates to be replaced with quantum-safe Merkle Tree Certificates in 2027",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/cloudflare-accelerates-full-shift-to-post-quantum-encryption-amid-ai-driven-cracking-fears-tls-certificates-to-be-replaced-with-quantum-safe-merkle-tree-certificates-in-2027",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-03T19:19:11+00:00",
    "summary": "Cloudflare moves up second half of shift to post-quantum encryption — TLS certificates to be replaced with quantum-safe Merkle Tree Certificates in 2027"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/save-usd90-on-this-3-item-gaming-combo-with-ryzen-7-5800x3d-32gb-ram-and-asus-tuf-gaming-motherboard-from-newegg-only-usd578-buys-your-way-into-a-capable-am4-based-rig",
    "domain": "AI 算力 / 半导体",
    "title": "Save $90 on this 3-item gaming combo with Ryzen 7 5800X3D, 32GB RAM, and Asus TUF Gaming motherboard from Newegg",
    "url": "https://www.tomshardware.com/pc-components/save-usd90-on-this-3-item-gaming-combo-with-ryzen-7-5800x3d-32gb-ram-and-asus-tuf-gaming-motherboard-from-newegg-only-usd578-buys-your-way-into-a-capable-am4-based-rig",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-03T15:16:15+00:00",
    "summary": "This AM4-based combo is still plenty potent and a lot easier on the wallet. Save $90 on this potent AM4-based combo with a Ryzen 7 5800X3D, 32GB of Geil RAM, and an Asus motherboard for only $578."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/gamestops-14-000-item-ebay-auction-of-gaming-memorabilia-reaches-usd100-million-game-informer-vault-collection-built-over-three-decades-by-former-magazine-staff-sparking-anger-from-ex-editors-who-wanted-it-donated-instead",
    "domain": "AI 算力 / 半导体",
    "title": "GameStop’s 14,000-item eBay auction of gaming memorabilia reaches $100 million",
    "url": "https://www.tomshardware.com/video-games/gamestops-14-000-item-ebay-auction-of-gaming-memorabilia-reaches-usd100-million-game-informer-vault-collection-built-over-three-decades-by-former-magazine-staff-sparking-anger-from-ex-editors-who-wanted-it-donated-instead",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-03T15:06:57+00:00",
    "summary": "GameStop is auctioning off the Game Informer Vault, an archive of 14,000 items from video gaming history and culture built by previous staff from the magazine it used to own."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/windows/windows-11-lockouts-being-caused-by-legacy-optical-disc-driver-says-microsoft-recent-updates-clash-with-a-driver-used-by-old-adobe-roxio-corel-and-sonic-software",
    "domain": "AI 算力 / 半导体",
    "title": "Windows 11 lockouts being caused by legacy optical disc driver, says Microsoft",
    "url": "https://www.tomshardware.com/software/windows/windows-11-lockouts-being-caused-by-legacy-optical-disc-driver-says-microsoft-recent-updates-clash-with-a-driver-used-by-old-adobe-roxio-corel-and-sonic-software",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-03T15:00:25+00:00",
    "summary": "Microsoft has updated its Release Health pages to inform users that updates delivered to Windows 11 since October can clash with older software that uses a CD/DVD burning driver from Sonic Solutions."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/nvidia-made-a-secret-agreement-with-the-chinese-communist-party-house-select-claims-jensen-huang-showed-alarming-lack-of-knowledge-regarding-ccp-espionage-in-taiwan-more",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia made a secret agreement with the Chinese Communist Party, House Select claims",
    "url": "https://www.tomshardware.com/tech-industry/policy/nvidia-made-a-secret-agreement-with-the-chinese-communist-party-house-select-claims-jensen-huang-showed-alarming-lack-of-knowledge-regarding-ccp-espionage-in-taiwan-more",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-03T14:30:00+00:00",
    "summary": "The House Select Committee on China accuses Nvidia of systematic negligence of U.S. national security concerns."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/canadian-mounties-raid-home-of-unwitting-occupant-hosting-north-korean-laptop-farm-perp-was-recruited-via-fiverr-in-exchange-for-a-20-percent-cut-of-workers-income",
    "domain": "AI 算力 / 半导体",
    "title": "Canadian Mounties raid home of unwitting occupant hosting North Korean laptop farm",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/canadian-mounties-raid-home-of-unwitting-occupant-hosting-north-korean-laptop-farm-perp-was-recruited-via-fiverr-in-exchange-for-a-20-percent-cut-of-workers-income",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-03T13:52:34+00:00",
    "summary": "A British Columbia homeowner was thrown in jail for a day as a dozen Canadian Mounties uncovered a North Korean laptop farm at their property."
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
    "id": "hn:50726701",
    "domain": "大厂 AI 动态",
    "title": "CellGemma – Model built to help accelerate discovery of new cancer therapies",
    "url": "https://deepmind.google/models/gemma/cellgemma/",
    "source": "estebandalelr",
    "platform": "hackernews",
    "points": 581,
    "published_at": "2026-12-02T08:41:23+00:00",
    "summary": ""
  },
  {
    "id": "hn:50687973",
    "domain": "大厂 AI 动态",
    "title": "Google account banned due to Gemini usage?",
    "url": "https://twitter.com/complex_maths/status/2126864616538165581",
    "source": "tarr11",
    "platform": "hackernews",
    "points": 597,
    "published_at": "2026-11-29T14:01:07+00:00",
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
    "id": "hn:50699217",
    "domain": "大厂 AI 动态",
    "title": "I built an LLM where Gemini 4 wrote the initial weights as code",
    "url": "https://weights-as-code.pages.dev/",
    "source": "umjunsik132",
    "platform": "hackernews",
    "points": 534,
    "published_at": "2026-11-30T13:00:19+00:00",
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
    "id": "hn:50717614",
    "domain": "大厂 AI 动态",
    "title": "CellGemma: Predicting cell responses to help accelerate cancer research",
    "url": "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/",
    "source": "carlesonielfa",
    "platform": "hackernews",
    "points": 304,
    "published_at": "2026-12-01T17:06:27+00:00",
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
    "id": "hn:50707490",
    "domain": "大厂 AI 动态",
    "title": "Homomorphic encrypted Llama 3.1 8B at 1.7 tokens per second",
    "url": "https://bel.belfortlabs.com/",
    "source": "solyin",
    "platform": "hackernews",
    "points": 264,
    "published_at": "2026-11-30T22:27:19+00:00",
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
    "id": "hn:50731215",
    "domain": "大厂 AI 动态",
    "title": "Finding faster quantum algorithms with agents and formal verification",
    "url": "https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/",
    "source": "rbanffy",
    "platform": "hackernews",
    "points": 140,
    "published_at": "2026-12-02T16:20:23+00:00",
    "summary": ""
  },
  {
    "id": "hn:50732125",
    "domain": "大厂 AI 动态",
    "title": "Gemini 4 Live and Gemini 4 Live Translate",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/",
    "source": "meetpateltech",
    "platform": "hackernews",
    "points": 132,
    "published_at": "2026-12-02T17:13:01+00:00",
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
    "id": "hn:50712458",
    "domain": "大厂 AI 动态",
    "title": "It seems a Gemini ban might not be limited to just Gemini",
    "url": "https://flaviocopes.com/google-ai-account-bans/",
    "source": "nvmdbljstm",
    "platform": "hackernews",
    "points": 75,
    "published_at": "2026-12-01T08:57:09+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.theverge.com/tech/1050757/chamberlain-garage-door-smart-home-camera-tos-terms-service-train-ai-license",
    "domain": "大厂 AI 动态",
    "title": "Chamberlain is giving itself a permanent license to your data and may use it to train AI",
    "url": "https://www.theverge.com/tech/1050757/chamberlain-garage-door-smart-home-camera-tos-terms-service-train-ai-license",
    "source": "Sean Hollister",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T23:32:35+00:00",
    "summary": "Chamberlain Group, the company behind the vast majority of garage door openers in the United States through its LiftMaster, MyQ, and Chamberlain brands, seems to be giving itself the right to reach in"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1050784/tsmc-us-chipmaking-groundbreaking-3nm",
    "domain": "大厂 AI 动态",
    "title": "TSMC breaks ground on fifth Arizona chipmaking plant",
    "url": "https://www.theverge.com/gadgets/1050784/tsmc-us-chipmaking-groundbreaking-3nm",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T22:57:28+00:00",
    "summary": "Taiwan Semiconductor Manufacturing Company (TSMC) broke ground on its fifth chipmaking facility in Arizona on Friday, CNBC and the Associated Press report. President Donald Trump joined major tech lea"
  },
  {
    "id": "rss:https://www.theverge.com/tldr/1050779/dare-for-adults",
    "domain": "大厂 AI 动态",
    "title": "Drugs aren’t good for everyone",
    "url": "https://www.theverge.com/tldr/1050779/dare-for-adults",
    "source": "Elizabeth Lopatto",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T22:57:14+00:00",
    "summary": "You know, I had been hoping that someone else would write this, but it's been long enough and the field of journalism has contracted enough that it has occurred to me that I may be one of the few fuck"
  },
  {
    "id": "rss:https://www.theverge.com/science/1050754/nasa-viper-moon-rover-stolen-wheel-facebook",
    "domain": "大厂 AI 动态",
    "title": "Ex-NASA contractor admits he tried to sell a stolen rover wheel on Facebook",
    "url": "https://www.theverge.com/science/1050754/nasa-viper-moon-rover-stolen-wheel-facebook",
    "source": "Stevie Bonifield",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T21:42:36+00:00",
    "summary": "Former NASA contractor Christopher Garcia pleaded guilty to theft of government property on Wednesday after stealing a rover wheel worth over $40,000, according to the US Attorney's Office for the Sou"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1026041/holiday-gift-guide-2026",
    "domain": "大厂 AI 动态",
    "title": "The Verge’s 2026 holiday gift guide",
    "url": "https://www.theverge.com/gadgets/1026041/holiday-gift-guide-2026",
    "source": "Ryan Waniata",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T19:27:07+00:00",
    "summary": "Gift-giving isn't just about grabbing something solid under a determined spending limit. It's an expression of love, a way to show someone how well you really know them. That doesn't mean you have to "
  },
  {
    "id": "rss:https://www.theverge.com/policy/1050553/trump-jensen-huang-testimony-babe-ruth",
    "domain": "大厂 AI 动态",
    "title": "Trump is flip-flopping on Jensen Huang — or is he?",
    "url": "https://www.theverge.com/policy/1050553/trump-jensen-huang-testimony-babe-ruth",
    "source": "Gaby Del Valle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T18:45:03+00:00",
    "summary": "President Donald Trump is sticking by embattled Nvidia CEO Jensen Huang - for now. Friday morning, after Huang's two-day grilling before the Senate Banking Committee, Trump told reporters that he came"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1050460/apple-airpods-5-earbuds-cyber-week-2026-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "Apple’s latest entry-level AirPods are on sale for just $99 today",
    "url": "https://www.theverge.com/gadgets/1050460/apple-airpods-5-earbuds-cyber-week-2026-deal-sale",
    "source": "Brandon Widder",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T17:53:03+00:00",
    "summary": "Black Friday has come and gone, and with it, the excellent deal we saw on the AirPods Pro 3. However, if you missed your chance to pick up a set of wireless earbuds during the lengthy shopping holiday"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1050352/sonos-ios-mobile-app-iphone-home-screen-widgets",
    "domain": "大厂 AI 动态",
    "title": "Sonos adds iPhone home screen widgets to its iOS app",
    "url": "https://www.theverge.com/tech/1050352/sonos-ios-mobile-app-iphone-home-screen-widgets",
    "source": "Andrew Liszewski",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T16:00:12+00:00",
    "summary": "After adding support for iOS' Live Activities in August, an update to the Sonos iPhone app earlier this week introduced three home screen widgets providing quick access to playback controls and favori"
  },
  {
    "id": "rss:https://www.theverge.com/entertainment/1050313/ray-gunn-review-netflix",
    "domain": "大厂 AI 动态",
    "title": "The director of The Incredibles made a slick sci-fi caper for Netflix",
    "url": "https://www.theverge.com/entertainment/1050313/ray-gunn-review-netflix",
    "source": "Andrew Webster",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T16:00:00+00:00",
    "summary": "Few directors have had the impact on animation that Brad Bird has. His first three projects as director were The Iron Giant, The Incredibles, and Ratatouille, all of which left a lasting mark on the f"
  },
  {
    "id": "rss:https://www.theverge.com/podcast/1050329/jensen-huangs-testimony-does-not-compute",
    "domain": "大厂 AI 动态",
    "title": "Jensen Huang’s testimony does not compute",
    "url": "https://www.theverge.com/podcast/1050329/jensen-huangs-testimony-does-not-compute",
    "source": "David Pierce",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T15:03:43+00:00",
    "summary": "Nvidia CEO Jensen Huang spent most of this week in Washington, DC, answering questions from members of Congress. Much of it was in a marathon private session that did not seem to appease lawmakers; th"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/04/in-new-sec-filing-nvidia-faults-its-own-bosses-as-huang-probe-continues/",
    "domain": "大厂 AI 动态",
    "title": "In new SEC filing, Nvidia faults its own bosses as Huang probe continues",
    "url": "https://techcrunch.com/2026/12/04/in-new-sec-filing-nvidia-faults-its-own-bosses-as-huang-probe-continues/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T01:29:08+00:00",
    "summary": "Explaining why its quarterly report is late, the company pointed to a problem with the \"tone at the top.\""
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/",
    "domain": "大厂 AI 动态",
    "title": "OpenAI’s annualized revenue reportedly hovers at $50B",
    "url": "https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T00:14:47+00:00",
    "summary": "Revenue was reportedly stagnant for the quarter, but the company also had a billing issue with its two new frontier models, it said, and ad revenue may be improving."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/04/yo-is-back-to-remind-us-of-a-time-when-the-internet-was-fun/",
    "domain": "大厂 AI 动态",
    "title": "Yo is back to remind us of a time when the internet was fun",
    "url": "https://techcrunch.com/2026/12/04/yo-is-back-to-remind-us-of-a-time-when-the-internet-was-fun/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T22:22:13+00:00",
    "summary": "Yo, the once-viral one-word messenger from 2014 gets a modern reboot with end-to-end encryption, widgets, and more."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/04/tsmc-adds-100b-to-arizona-factory-because-everyone-is-thirsty-for-chips/",
    "domain": "大厂 AI 动态",
    "title": "TSMC adds $100B to Arizona factory because everyone is thirsty for chips",
    "url": "https://techcrunch.com/2026/12/04/tsmc-adds-100b-to-arizona-factory-because-everyone-is-thirsty-for-chips/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T22:07:35+00:00",
    "summary": "You want chips? TSMC is going to pour another $100 billion into its new Arizona chip factory."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/04/openai-is-restricting-its-independent-evaluators-apollo-research-exec-says/",
    "domain": "大厂 AI 动态",
    "title": "OpenAI is restricting its independent evaluators, Apollo Research exec says",
    "url": "https://techcrunch.com/2026/12/04/openai-is-restricting-its-independent-evaluators-apollo-research-exec-says/",
    "source": "Tim Fernholz",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T21:02:42+00:00",
    "summary": "OpenAI's pilot for hosting independent evaluators in its lab is already running into complaints."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/04/india-gives-global-startup-investors-a-clearer-tax-playbook-after-tiger-global-setback/",
    "domain": "大厂 AI 动态",
    "title": "India gives global startup investors a clearer tax playbook after Tiger Global setback",
    "url": "https://techcrunch.com/2026/12/04/india-gives-global-startup-investors-a-clearer-tax-playbook-after-tiger-global-setback/",
    "source": "Jagmeet Singh",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T20:51:06+00:00",
    "summary": "Months of industry lobbying have led to clarity on how overseas investors claim tax treaty benefits in India."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/04/jensen-huangs-testimony-has-made-nvidias-mess-a-lot-bigger/",
    "domain": "大厂 AI 动态",
    "title": "Jensen Huang’s testimony has made Nvidia’s mess a lot bigger",
    "url": "https://techcrunch.com/2026/12/04/jensen-huangs-testimony-has-made-nvidias-mess-a-lot-bigger/",
    "source": "Russell Brandom",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T18:52:15+00:00",
    "summary": "Jensen Huang went to Capitol Hill to shut down a chip-smuggling story and it had the opposite effect."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/04/no-amazon-didnt-lay-off-goodreads-entire-engineering-team-just-some-of-them/",
    "domain": "大厂 AI 动态",
    "title": "No, Amazon didn’t lay off Goodreads’ entire engineering team (just some of them)",
    "url": "https://techcrunch.com/2026/12/04/no-amazon-didnt-lay-off-goodreads-entire-engineering-team-just-some-of-them/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T14:29:53+00:00",
    "summary": "The layoffs at the popular book-tracking app have reignited longtime fears that Amazon will eventually abandon Goodreads."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/04/data-centers-and-startups-face-big-changes-with-new-permitting-bill/",
    "domain": "大厂 AI 动态",
    "title": "Data centers and startups face big changes with new permitting bill",
    "url": "https://techcrunch.com/2026/12/04/data-centers-and-startups-face-big-changes-with-new-permitting-bill/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T14:14:01+00:00",
    "summary": "The newly enacted Bipartisan American Affordability and Jobs Act (BAAJA) promises to dramatically change the permitting landscape for data centers and startups alike."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/04/the-biggest-obstacle-to-runaway-ai-is-paying-for-compute/",
    "domain": "大厂 AI 动态",
    "title": "The biggest obstacle to runaway AI is paying for compute",
    "url": "https://techcrunch.com/2026/12/04/the-biggest-obstacle-to-runaway-ai-is-paying-for-compute/",
    "source": "Aditya Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T13:00:00+00:00",
    "summary": "A surprisingly mundane obstacle may be keeping AI agents from spreading unchecked: finding and paying for the computing power they need to survive."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/04/a-former-textile-factory-in-lithuania-aims-to-become-europes-largest-tech-campus/",
    "domain": "大厂 AI 动态",
    "title": "A former textile factory in Lithuania aims to become Europe’s largest tech campus",
    "url": "https://techcrunch.com/2026/12/04/a-former-textile-factory-in-lithuania-aims-to-become-europes-largest-tech-campus/",
    "source": "Anna Heim",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T08:50:43+00:00",
    "summary": "Tech Zity Vilnius has officially opened its first two buildings in a former textile factory, as Lithuania's startup scene produces bigger companies in need of room to grow."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/03/t-rowe-price-raises-880m-for-late-stage-startups/",
    "domain": "大厂 AI 动态",
    "title": "T. Rowe Price raises $880M for late-stage startups",
    "url": "https://techcrunch.com/2026/12/03/t-rowe-price-raises-880m-for-late-stage-startups/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T00:38:56+00:00",
    "summary": "T. Rowe Price, the 89-year-old firm best known for mutual funds, just raised about $880 million to buy into big startups like Anthropic and Databricks before they go public."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/03/nvidia-ceo-jensen-huangs-credibility-takes-a-beating-in-the-senate/",
    "domain": "大厂 AI 动态",
    "title": "Nvidia CEO Jensen Huang’s credibility takes a beating in the Senate",
    "url": "https://techcrunch.com/2026/12/03/nvidia-ceo-jensen-huangs-credibility-takes-a-beating-in-the-senate/",
    "source": "Rebecca Bellan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T00:35:52+00:00",
    "summary": "Senators from both parties challenged Nvidia CEO Jensen Huang’s credibility, pressing him on chip smuggling to China, his relationship with Trump, and his affair with a former Megaspeed executive."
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
    "id": "hn:50574383",
    "domain": "股票",
    "title": "Nasdaq erases all 2026 gains as AI sell-off dampens Anthropic’s second day",
    "url": "https://www.theguardian.com/business/2026/nov/20/global-stock-markets-slump-anthropic-ipo-ai-sell-off",
    "source": "cdrnsf",
    "platform": "hackernews",
    "points": 534,
    "published_at": "2026-11-20T13:29:59+00:00",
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
    "points": 218,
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
    "id": "hn:50548485",
    "domain": "股票",
    "title": "\"Anthropic Is Not a Safe AI Company\" – Coalition Challenges Anthropic Safety",
    "url": "https://www.businesswire.com/news/home/20261118974464/en/Anthropic-is-Not-a-Safe-AI-Company---Broad-Coalition-of-Scientists-Legal-Scholars-and-Tech-Leaders-Challenge-Anthropics-Safety-Branding-Ahead-of-IPO",
    "source": "sshah03",
    "platform": "hackernews",
    "points": 149,
    "published_at": "2026-11-18T16:41:22+00:00",
    "summary": ""
  },
  {
    "id": "hn:50733554",
    "domain": "股票",
    "title": "US emergency oil stockpile plunges to lows not seen since 1982",
    "url": "https://www.cnn.com/2026/12/02/economy/oil-reserves-trump-iran-war",
    "source": "everybodyknows",
    "platform": "hackernews",
    "points": 64,
    "published_at": "2026-12-02T18:38:42+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.netinterest.co/p/zero-balance",
    "domain": "股票",
    "title": "Zero Balance",
    "url": "https://www.netinterest.co/p/zero-balance",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T17:30:14+00:00",
    "summary": "What Happens When a Bank Loses its Ledger"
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
    "id": "hn:50582280",
    "domain": "股票",
    "title": "Anthropic's IPO Bust Deepens $4T AI Wipeout on Wall Street",
    "url": "https://www.wsj.com/finance/stocks/anthropics-ipo-bust-punctuates-4-trillion-ai-wipeout-on-wall-street-f1f1ec90",
    "source": "qlte",
    "platform": "hackernews",
    "points": 67,
    "published_at": "2026-11-20T21:18:46+00:00",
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
    "id": "rss:https://www.netinterest.co/p/bye-bye-buffett",
    "domain": "股票",
    "title": "Bye Bye Buffett",
    "url": "https://www.netinterest.co/p/bye-bye-buffett",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T11:34:54+00:00",
    "summary": "A Recap of Some of My Best Buffett Bits"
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
    "id": "hn:50547901",
    "domain": "股票",
    "title": "Amazon and Google will together own nearly 30% of Anthropic after its IPO",
    "url": "https://techcrunch.com/2026/11/17/amazon-and-google-will-together-own-nearly-30-of-anthropic-after-its-ipo/",
    "source": "sshah03",
    "platform": "hackernews",
    "points": 53,
    "published_at": "2026-11-18T15:59:04+00:00",
    "summary": ""
  },
  {
    "id": "hn:50564282",
    "domain": "股票",
    "title": "No Bailout for the AI Bubble, Anthropic IPO Protesters Say",
    "url": "https://www.techpolicy.press/no-bailout-for-the-ai-bubble-anthropic-ipo-protesters-say/",
    "source": "cdrnsf",
    "platform": "hackernews",
    "points": 51,
    "published_at": "2026-11-19T18:42:13+00:00",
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
    "id": "hn:50529644",
    "domain": "股票",
    "title": "Who Is Anthropic Kidding?",
    "url": "https://www.theatlantic.com/economy/2026/11/anthropic-ipo-ai-safety/689440/",
    "source": "nothrowaways",
    "platform": "hackernews",
    "points": 20,
    "published_at": "2026-11-17T10:25:11+00:00",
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
    "id": "hn:50385642",
    "domain": "股票",
    "title": "Michael Burry says Anthropic is 'betting its existence' on optimism",
    "url": "https://www.businessinsider.com/michael-burry-anthropic-ipo-outlook-ant-big-short-2026-11",
    "source": "mgh2",
    "platform": "hackernews",
    "points": 18,
    "published_at": "2026-11-05T22:49:47+00:00",
    "summary": ""
  },
  {
    "id": "hn:50553581",
    "domain": "股票",
    "title": "Anthropic reportedly prices its IPO at $83 per share, valuing at $1.5T",
    "url": "https://apnews.com/article/anthropic-ipo-pricing-70b660ddf900d90bbf484ecdf1fb441c",
    "source": "6thbit",
    "platform": "hackernews",
    "points": 17,
    "published_at": "2026-11-18T23:00:26+00:00",
    "summary": ""
  },
  {
    "id": "hn:50445463",
    "domain": "股票",
    "title": "Anthropic Targets $1.4T Valuation in IPO",
    "url": "https://www.bloomberg.com/news/videos/2026-11-10/anthropic-targets-1-4-trillion-valuation-in-ipo-video",
    "source": "rndsignals",
    "platform": "hackernews",
    "points": 16,
    "published_at": "2026-11-10T19:56:11+00:00",
    "summary": ""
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
    "id": "hn:50562754",
    "domain": "金融",
    "title": "Anthropic’s Nasdaq debut",
    "url": "https://www.reuters.com/business/finance/anthropics-historic-debut-put-ais-promise-peril-wall-st-test-2026-11-19/",
    "source": "wslh",
    "platform": "hackernews",
    "points": 1148,
    "published_at": "2026-11-19T17:02:40+00:00",
    "summary": ""
  },
  {
    "id": "hn:50532613",
    "domain": "金融",
    "title": "Brazil's tax authority open-sources its tax calculator on GitHub under MIT",
    "url": "https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2026/novembro/receita-federal-publica-primeiro-codigo-fonte-aberto-no-github-e-amplia-transparencia-da-reforma-tributaria",
    "source": "dvaplima",
    "platform": "hackernews",
    "points": 791,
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
    "id": "hn:50754549",
    "domain": "金融",
    "title": "Personal Finance in Claude",
    "url": "https://claude.com/resources/articles/introducing-personal-finance-in-claude",
    "source": "alwillis",
    "platform": "hackernews",
    "points": 212,
    "published_at": "2026-12-04T00:23:05+00:00",
    "summary": ""
  },
  {
    "id": "hn:50746592",
    "domain": "金融",
    "title": "1 in 3 Americans skip medical care in recent months due to cost, per Gallup poll",
    "url": "https://apnews.com/article/healthcare-access-costs-inflation-insurance-f81241a9fa36bfc0710d5c97c1c9908a",
    "source": "randycupertino",
    "platform": "hackernews",
    "points": 139,
    "published_at": "2026-12-03T14:52:13+00:00",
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
    "id": "hn:50749819",
    "domain": "金融",
    "title": "Goldman Sachs is seeing the first signs of AI taking American jobs",
    "url": "https://finance.yahoo.com/markets/article/goldman-sachs-is-seeing-the-first-signs-of-ai-taking-american-jobs-191438734.html",
    "source": "cybermango",
    "platform": "hackernews",
    "points": 116,
    "published_at": "2026-12-03T17:59:50+00:00",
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
    "id": "hn:50766296",
    "domain": "金融",
    "title": "AI may not be a bubble. But the way we're financing it might be",
    "url": "https://finance.yahoo.com/technology/ai/articles/ai-may-not-bubble-way-052200550.html",
    "source": "cybermango",
    "platform": "hackernews",
    "points": 28,
    "published_at": "2026-12-04T20:23:20+00:00",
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
    "id": "hn:50618834",
    "domain": "电子信息与芯片",
    "title": "Jensen Huang's Apology May Be the Only Correct Use of AI",
    "url": "https://www.theatlantic.com/newsletters/2026/11/jensen-huang-ai-apology-nvidia/689366/",
    "source": "Bluestein",
    "platform": "hackernews",
    "points": 30,
    "published_at": "2026-11-23T20:33:07+00:00",
    "summary": ""
  }
]
```
