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

- 今日日期：`2026-12-03`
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
  "date": "2026-12-03",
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
    "points": 2319521,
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
    "points": 2186244,
    "published_at": "2026-04-22T09:02:25+00:00",
    "summary": "本期视频因为白菜要毕业了，up伤心过度导致了拖更（）"
  },
  {
    "id": "bvid:BV1xwVr6FEh4",
    "domain": "AI",
    "title": "【全748集】目前B站最全最细的AI Agent开发零基础教程，2026最新版，包含所有干货！七天就能从小白到大神！少走99%的弯路！学完即就业，带你玩转AI！",
    "url": "http://www.bilibili.com/video/av116680671890321",
    "source": "AI大模型码农",
    "platform": "bilibili",
    "points": 1652635,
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
    "points": 1531699,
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
    "points": 1515310,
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
    "points": 1351315,
    "published_at": "2026-01-25T08:55:20+00:00",
    "summary": "时间戳如下，方便大家跳转观看：\n \n第一部分：环境搭建与基础交互\n- 01:09 安装 Claude Code\n- 01:43 登录与授权\n- 02:55 第一个实战问题\n- 03:12 三种模式详解 (默认/自动/规划)\n \n第二部分：复杂任务处理与终端控制\n- 06:00 执行终端命令 (Bash)\n- 06:49 使用规划模式 (Plan Mode)\n- 11:06 跳过所有权限检测 (da"
  },
  {
    "id": "bvid:BV1aeLqzUE6L",
    "domain": "AI",
    "title": "10分钟讲清楚 Prompt, Agent, MCP 是什么",
    "url": "http://www.bilibili.com/video/av114410228025650",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 919787,
    "published_at": "2025-05-01T09:00:00+00:00",
    "summary": "up的科学星球：https://t.zsxq.com/ubYr8"
  },
  {
    "id": "bvid:BV1cq5q6CEu3",
    "domain": "AI",
    "title": "从夯到拉，锐评 32 个 AI 编程工具！",
    "url": "http://www.bilibili.com/video/av116578532200786",
    "source": "程序员鱼皮",
    "platform": "bilibili",
    "points": 769684,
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
    "points": 676005,
    "published_at": "2025-05-01T04:00:00+00:00",
    "summary": "相信你已经在网上刷到过不少的 AI 工具，但如果你让我推荐最值得我们每个人学习的一款 AI 工具，那绝对就是史上最强的 AI 编程工具 —— Cursor。为此，我们录制了一个保姆级的 Cursor 新手教程，在这里免费分享给大家。即使你是一个对 AI 完全 0 基础的新手小白，看完这个视频后，你也可以彻底了解 Cursor 这个软件，并知道如何从 0 到 1 用 Cursor 做出入门级的 AI"
  },
  {
    "id": "bvid:BV1aDMezREUj",
    "domain": "AI",
    "title": "Cursor使用教程，2小时玩转cursor，cursor无限续杯",
    "url": "http://www.bilibili.com/video/av114691716154833",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 598463,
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
    "points": 499350,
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
    "points": 488514,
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
    "points": 441371,
    "published_at": "2026-05-02T06:51:59+00:00",
    "summary": "全B站最详细的Hermes Agent教程，从部署到玩转！零基础，小白也能轻松玩转Hermes Agent，真正的AI助手，恐怖如斯！"
  },
  {
    "id": "bvid:BV1AnQNYxEsy",
    "domain": "AI",
    "title": "MCP是啥？技术原理是什么？一个视频搞懂MCP的一切。Windows系统配置MCP，Cursor Cline使用MCP",
    "url": "http://www.bilibili.com/video/av114155298228756",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 429724,
    "published_at": "2025-03-13T13:18:09+00:00",
    "summary": "MCP是近期的AI领域的热点，特别是在海外社区获得热烈讨论，每天都有大量MCP工具诞生。本期视频我们从MCP的概念，技术原理，到多场景实战，一个视频看懂MCP的全部内容。\n\n\nMCP官方开源仓库：https://github.com/modelcontextprotocol/servers\nMCP合集网站：  https://smithery.ai/\nVscode下载：https://code.v"
  },
  {
    "id": "bvid:BV1wCeY6QE2Z",
    "domain": "AI",
    "title": "我们做了一个星布谷地星球建造规划工具！【Vibe Coding】",
    "url": "http://www.bilibili.com/video/av117300892016185",
    "source": "鱼松吃点吗",
    "platform": "bilibili",
    "points": 381424,
    "published_at": "2026-09-20T02:01:03+00:00",
    "summary": "欢迎使用谷地工坊规划你的小星球~ 网站为petitmaker.com.cn\n特别鸣谢@SayonaraMJN  对本视频片头动画的技术协力！\n谷地工坊官方企鹅频道：pd76247629 欢迎加入交流星球设计、反馈网站BUG、许愿网站新功能~"
  },
  {
    "id": "bvid:BV1VC7g6vE9f",
    "domain": "AI",
    "title": "Vibe Coding是什么？从AI模型、Agent到工作流，彻底搞懂AI编程工具",
    "url": "http://www.bilibili.com/video/av116796937997854",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 378687,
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
    "points": 359406,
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
    "points": 337759,
    "published_at": "2025-04-15T00:59:13+00:00",
    "summary": "MCP终极指南 - 带你深入掌握MCP（基础篇）\n\n时间轴：\n01:05 MCP简要介绍\n02:47 安装 MCP Host（Cline）\n03:15 配置 Cline 用的 API Key\n06:01 第一个 MCP 问题\n06:31 概念解释：MCP Server 和 Tool\n09:13 配置 MCP Server\n14:19 使用 MCP Server\n15:24 MCP 交互流程详解\n1"
  },
  {
    "id": "bvid:BV1qJs16WEJj",
    "domain": "AI",
    "title": "今天体验的人生副本是:沉迷vibe coding走火入魔的AI嘉豪",
    "url": "http://www.bilibili.com/video/av117635899524333",
    "source": "vibe睦头人",
    "platform": "bilibili",
    "points": 331694,
    "published_at": "2026-11-18T06:01:48+00:00",
    "summary": "ai生成，仅供娱乐，如有雷同，纯属巧合（（"
  },
  {
    "id": "bvid:BV1BvR1BtEFD",
    "domain": "AI",
    "title": "Vibe Coding纯小白教程：对AI说话就做出软件。手把手带你做出1个软件！",
    "url": "http://www.bilibili.com/video/av116521405780262",
    "source": "大牙大-",
    "platform": "bilibili",
    "points": 310547,
    "published_at": "2026-05-05T10:13:18+00:00",
    "summary": "🤔如果你最近也在想一件事：我一个完全不会代码的人，真的可以用 AI 为自己做出一个软件吗？\n🌟我的答案是：当然可以！\n\n📚我把自己这4个月Vibe Coding里最重要的经验，浓缩成了一次完整实操演示。\n不是只告诉你装什么工具，而是直接带你从0到1做出一个真正能运行的软件：怎么提第一次需求，怎么让AI稳定执行，怎么一步一步把项目推进下去。\n\n如果你刚开始对Vibe Coding感兴趣，那这条就是为"
  },
  {
    "id": "bvid:BV1AHDuBoE2S",
    "domain": "AI",
    "title": "锐评vibe coding工具“从夯到拉”",
    "url": "http://www.bilibili.com/video/av116347090502349",
    "source": "布鲁歇一歇",
    "platform": "bilibili",
    "points": 271258,
    "published_at": "2026-04-04T15:19:25+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1uhVq69EVu",
    "domain": "AI",
    "title": "【2026最新Cursor使用教程】史上最强 AI 编程工具Cursor！Cursor保姆级使用教程！从入门到实战，零基础小白也能学会",
    "url": "http://www.bilibili.com/video/av116678943839396",
    "source": "有点子is丫",
    "platform": "bilibili",
    "points": 245784,
    "published_at": "2026-06-02T05:57:01+00:00",
    "summary": "【2026最新版】这绝对是B站讲的最好的Cursor全流程实战教程， 全程干货无废话，学完即就业！\n视频教程 附 所需源码 文档 软件"
  },
  {
    "id": "bvid:BV1jGtEzNEAv",
    "domain": "AI",
    "title": "免费Claude Code，免费模型有满血版几成功力？ Claude Code高热度AI编程工具",
    "url": "http://www.bilibili.com/video/av114975116889411",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 182859,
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
    "points": 162955,
    "published_at": "2026-07-27T12:55:18+00:00",
    "summary": "因为我在刚开始的阶段，碰到了很多并不是零基础的教程，所以有了这期视频~"
  },
  {
    "id": "bvid:BV1b5AeeGEFc",
    "domain": "AI",
    "title": "Cursor太贵？分享三个免费AI编程方案+海量编程技巧【如何看待AI编程】",
    "url": "http://www.bilibili.com/video/av114025056699722",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 162543,
    "published_at": "2025-02-18T13:13:51+00:00",
    "summary": "我试用了几十种AI编程辅助工具，找到了其中三个免费，并且效果最好的方案。 本期视频就来跟大家分享一下。视频中间会穿插很多AI编程工具的使用技巧，还有看待AI编程的一些个人思考。本期视频没有广告都是个人的经验干货，废话不多说我们直接开始。"
  },
  {
    "id": "bvid:BV1Qcg6zgEhU",
    "domain": "AI",
    "title": "【AI Agent实战】从零开始教你搭建Agent智能体，小白也能学会的保姆级教程！让你少走99%弯路！",
    "url": "http://www.bilibili.com/video/av114771105945944",
    "source": "讲AI的小坛",
    "platform": "bilibili",
    "points": 130736,
    "published_at": "2025-06-30T07:26:07+00:00",
    "summary": "【AI Agent实战】从零开始的智能体搭建，小白也能学会的保姆级教程！让你少走99%弯路，最简单易懂的大模型教程"
  },
  {
    "id": "bvid:BV1VL3F6pE9K",
    "domain": "AI",
    "title": "0基础入门智能体agent测试：AI测试基础+AI智能体(Agent)测试从零入门全攻略，2026最新版！",
    "url": "http://www.bilibili.com/video/av116991151113881",
    "source": "黑马测试",
    "platform": "bilibili",
    "points": 128525,
    "published_at": "2026-07-27T09:19:37+00:00",
    "summary": "还在卷传统软件测试？2026年必学的AI智能体(Agent)测试来了！本期视频专为0基础小白打造，从软件测试基础讲起...若要本视频配套资源笔记可加up主企微（请看置顶留言最后一句话）。"
  },
  {
    "id": "bvid:BV1VQWb6eEeo",
    "domain": "AI",
    "title": "全网最详细的 AI 入门课：一期视频搞懂 58 个 AI 术语，从大模型到 Agent、MCP、Skill",
    "url": "http://www.bilibili.com/video/av117587144940374",
    "source": "亚里今天也要AI",
    "platform": "bilibili",
    "points": 127842,
    "published_at": "2026-11-09T15:20:10+00:00",
    "summary": "这可能是你看过的，最详细的 AI 入门课。\n一期视频，带你搞懂 AI 里最常见的 58 个概念和名词：从最基础的大模型、Token，到现在最火的 Agent、MCP、Skill，每一个都讲清楚它是什么、怎么工作，和其他概念有什么区别。\n五个部分循序渐进，最后用学到的词，一句一句读懂一页真的模型更新日志。\n\n00:00 开场\n00:27 课程路线：五个部分\n【第一部分 AI 和大模型是什么】\n00:"
  },
  {
    "id": "bvid:BV1677s6UErR",
    "domain": "AI",
    "title": "分享一下我对于 Codex 和 Claude 的一些看法",
    "url": "http://www.bilibili.com/video/av116822120602930",
    "source": "oil欧呦",
    "platform": "bilibili",
    "points": 109385,
    "published_at": "2026-06-27T12:42:40+00:00",
    "summary": "深度用过 Codex 和 Claude 之后，分享我对桌面端产品设计、模型体验和日常工作流的真实感受。"
  },
  {
    "id": "bvid:BV1woHQ6kEtv",
    "domain": "AI",
    "title": "【2026最新版】Workbuddy财务自动化办公实战教程，搭建数字员工，能够秒做账、报税、报销、出报表、做财务分析、编制预算、处理合并报表",
    "url": "http://www.bilibili.com/video/av117404038466491",
    "source": "Max极客菌",
    "platform": "bilibili",
    "points": 108719,
    "published_at": "2026-10-08T07:22:21+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1kGo6BdEsT",
    "domain": "AI",
    "title": "如何用Claude Skill 做高质量 PPT（附完整教程）",
    "url": "http://www.bilibili.com/video/av116474832361424",
    "source": "阿西_出海",
    "platform": "bilibili",
    "points": 105508,
    "published_at": "2026-04-27T04:45:20+00:00",
    "summary": "很多人问我上期爆了的那条视频里，那个 PPT 是怎么做的。\n其实我是用 Anthropic 最近出的 Claude Design 做的，这个功能一发出来就在全网传疯了，一条推文就冲上了 6000 多万曝光。\n本期视频我会带你手把手从 0 到 1 把这个Skill 装好，然后一起跑一个成品效果出来。"
  },
  {
    "id": "bvid:BV1P3XTYPEJm",
    "domain": "AI",
    "title": "MCP是怎么对接大模型的？抓取AI提示词，拆解MCP的底层原理",
    "url": "http://www.bilibili.com/video/av114177964246439",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 103483,
    "published_at": "2025-03-17T13:21:11+00:00",
    "summary": "MCP 简单来说是AI大模型的标准化工具箱。 可大模型是怎么知道工具箱里面有哪些工具，使用什么样的参数格式进行调用呢？ MCP与Function Call的关系是什么？ 是不是只有支持Function Call的模型才能使用MCP？ 在上期视频里，爬爬虾介绍了MCP的概念与基础使用，本期视频我们从大模型与提示词的角度再次探讨下MCP协议的底层原理。这次我使用Cloudflare AI Gatewa"
  },
  {
    "id": "bvid:BV1QuZAY2EW1",
    "domain": "AI",
    "title": "10 分钟！零基础彻底学会 Cursor AI 编程 | Cursor AI 编程｜Cursor 进阶技巧 | Cursor 开发小程序 | 小白 AI 编程",
    "url": "http://www.bilibili.com/video/av114246079809849",
    "source": "Geek4Fun",
    "platform": "bilibili",
    "points": 94414,
    "published_at": "2025-03-29T14:02:03+00:00",
    "summary": "Hello 大家好，不需要懂任何编程知识，也不需要写一行代码，10 分钟让你彻底学会 AI 编程！手把手带你从:\n- 0基础到入门\n- 用户端的选择\n- 开发出一款非常有实用价值的应用\n- 借助 AI 来画设计图！\n- 接入 Deepseek 和把数据存在云服务器\n- 实用的 AI 进阶技巧"
  },
  {
    "id": "bvid:BV19k1QzeEJ9",
    "domain": "AI",
    "title": "最新 AI 应用开发学习路线一条龙，10 分钟速通！",
    "url": "http://www.bilibili.com/video/av117703595532049",
    "source": "程序员鱼皮",
    "platform": "bilibili",
    "points": 82797,
    "published_at": "2026-11-30T04:54:03+00:00",
    "summary": "保姆级 AI 大模型应用开发学习路线，从零基础到拿 Offer 一条龙分享。适合想要自学编程、前端/后端/测试程序员、软件开发和计算机专业的朋友自学或转行，建议收藏。\n编程学习教程+实战项目+简历模板：codefather.cn\n免费 AI 编程教程：github.com/liyupi/ai-guide\n记得三连支持、关注鱼皮，让更多朋友学到知识哦~"
  },
  {
    "id": "bvid:BV1U8d8BzEUK",
    "domain": "AI",
    "title": "建议收藏 | 51万行源码真相，ClaudeCode架构深度解读，深度复盘四大约束架构与8大设计模式，揭秘工业级Agent如何解决上下文爆炸与成本失控",
    "url": "http://www.bilibili.com/video/av116413847044339",
    "source": "赋范课堂",
    "platform": "bilibili",
    "points": 77161,
    "published_at": "2026-04-16T10:20:18+00:00",
    "summary": "ClaudeCode源码深度解读，揭秘Agent真正的秘密武器：拆解51万行工程源码，解析四大约束架构与8种设计模式，掌握工业级Agent从Demo到可靠产品的核心演进路径，助你重塑AI开发底层思维。"
  },
  {
    "id": "bvid:BV17Lap6VEUr",
    "domain": "AI",
    "title": "【全80集】Vibe Coding 零基础入门到实战教程，由浅入深（全程干货）",
    "url": "http://www.bilibili.com/video/av117353572468721",
    "source": "数据拾光屋",
    "platform": "bilibili",
    "points": 77035,
    "published_at": "2026-10-02T09:25:00+00:00",
    "summary": "本套教程专门为零基础学员而制，全程干货无废话，喜欢的小伙伴记得点赞三连喔 ~"
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 52519,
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
    "points": 50973,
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
    "points": 50515,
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
    "points": 44866,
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
    "points": 43651,
    "published_at": "2026-05-07T23:56:28+00:00",
    "summary": "claude code 桌面端安装并且配置第三方api使用教程，想体验的尽早吧，因为这公司可能不知道哪天抽风就会禁用了！#claude #ai #人工智能 #agent"
  },
  {
    "id": "bvid:BV1vF1Mz5EEz",
    "domain": "AI",
    "title": "vibe coding焚诀",
    "url": "http://www.bilibili.com/video/av117693243989737",
    "source": "程序员牛牛学长",
    "platform": "bilibili",
    "points": 42449,
    "published_at": "2026-12-02T10:55:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1T3jwzrEq2",
    "domain": "AI",
    "title": "用Cursor 1小时开发了个记账App，这是我踩过的所有坑",
    "url": "http://www.bilibili.com/video/av114407879218778",
    "source": "废才俱乐部Club",
    "platform": "bilibili",
    "points": 42439,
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
    "points": 41746,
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
    "points": 35864,
    "published_at": "2026-09-28T15:30:36+00:00",
    "summary": "详细的agent部署介绍：https://pan.quark.cn/s/3846914c6da7\n欢迎来到ai的世界！！\n有疑问欢迎私信。"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 34378,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1qbWR6LEUm",
    "domain": "AI",
    "title": "【中配】我们只有一条规则……绝不重启这台服务器 - BugX",
    "url": "http://www.bilibili.com/video/av117603200795527",
    "source": "AI译片君",
    "platform": "bilibili",
    "points": 32964,
    "published_at": "2026-11-12T11:26:42+00:00",
    "summary": "原视频：We Had One Rule...NEVER Restart This Server\n原作者：BugX\n发布日期：2026-11-08\n视频链接：https://www.youtube.com/watch?v=qsSSpg0KGsg\n\n一个神秘服务器Legacy01，无档案记录，却默默运行了2561天。员工间流传一条铁律：绝对不能重启。新员工接手清理旧设施，查不到任何用途文档，资深工程师"
  },
  {
    "id": "bvid:BV1TZEx6NEY5",
    "domain": "AI",
    "title": "（补档）只是小南梁在vibe coding",
    "url": "http://www.bilibili.com/video/av116708136261353",
    "source": "Zirielle",
    "platform": "bilibili",
    "points": 32713,
    "published_at": "2026-06-07T09:41:01+00:00",
    "summary": "仅为日常记录，无任何不良暗示，请勿过度解读"
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30031,
    "published_at": "2025-07-16T13:10:54+00:00",
    "summary": "Cursor用不了？三款AI编程工具完美代替Cursor\naugmentCode\nTrae\nKiro"
  },
  {
    "id": "bvid:BV11K9gBqEnW",
    "domain": "AI",
    "title": "【杀戮尖塔2】AI MOD 配置教程第一期来辣！手把手教你怎么改提示词！以及如何设计自己的爬塔玩法",
    "url": "http://www.bilibili.com/video/av116341654755924",
    "source": "分歧点WhatIf",
    "platform": "bilibili",
    "points": 29386,
    "published_at": "2026-04-03T16:14:43+00:00",
    "summary": "每个参数都是干什么的，如何修改提示词的教程。\n不知道这是什么？请看合集内的视频~\n我做了一个 AI 的杀戮尖塔2MOD！\n可以和怪物对话，策反怪物，带着怪物爬塔（重写了几乎每一个怪物在友方时候的行为），还能给怪物打防御，带个沙虫全吃了！\n可以和上古之民对话，聊嗨了会给你 1～2 个额外赐福，还能帮你指示为未来\n可以让偷窃草蜢偷队友的 key 卡，想无限？偷了！\n可以和商人讨价还价，甚至白嫖\n多人的"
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
    "points": 945,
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
    "points": 376,
    "published_at": "2026-11-29T16:24:27+00:00",
    "summary": ""
  },
  {
    "id": "hn:50730556",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia partners with SpaceX to launch datacenters into space",
    "url": "https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880",
    "source": "jonbaer",
    "platform": "hackernews",
    "points": 313,
    "published_at": "2026-12-02T15:41:51+00:00",
    "summary": ""
  },
  {
    "id": "hn:50690625",
    "domain": "AI 算力 / 半导体",
    "title": "Four federal cases trace $974M in Nvidia chips and servers to China",
    "url": "https://ailately.com/articles/chip-smuggling-route-to-china",
    "source": "ryanedennis",
    "platform": "hackernews",
    "points": 336,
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
    "points": 290,
    "published_at": "2026-11-30T00:53:27+00:00",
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
    "id": "hn:50731700",
    "domain": "AI 算力 / 半导体",
    "title": "Lawmakers describe 'willful blindness' by Nvidia's Huang about national security",
    "url": "https://www.npr.org/2026/12/01/nx-s1-6059384/congress-nvidia-jensen-huang-hearings",
    "source": "blinding-streak",
    "platform": "hackernews",
    "points": 136,
    "published_at": "2026-12-02T16:47:26+00:00",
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
    "id": "hn:50734049",
    "domain": "AI 算力 / 半导体",
    "title": "Tencent, Alibaba, ByteDance shift Nvidia budget to domestic chips after US curbs",
    "url": "https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/",
    "source": "yogthos",
    "platform": "hackernews",
    "points": 21,
    "published_at": "2026-12-02T19:02:59+00:00",
    "summary": ""
  },
  {
    "id": "hn:50716693",
    "domain": "AI 算力 / 半导体",
    "title": "Read Nvidia CEO Jensen Huang Opening Statement",
    "url": "https://thehill.com/homenews/house/6250733-nvidia-ceo-jensen-huang-opening-statement-read-here/",
    "source": "xnx",
    "platform": "hackernews",
    "points": 18,
    "published_at": "2026-12-01T16:05:36+00:00",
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
    "id": "hn:50706892",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia says more than 200k GPUs to be deployed at AI sites in Israel by 2030",
    "url": "https://www.reuters.com/world/middle-east/nvidia-says-more-than-200000-gpus-be-deployed-ai-sites-israel-by-2030-2026-11-30/",
    "source": "tartoran",
    "platform": "hackernews",
    "points": 35,
    "published_at": "2026-11-30T21:43:30+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.eetimes.com/unikey-electronics-simplifying-online-electronic-component-purchasing/",
    "domain": "AI 算力 / 半导体",
    "title": "Unikey Electronics: Simplifying Online Electronic Component Purchasing",
    "url": "https://www.eetimes.com/unikey-electronics-simplifying-online-electronic-component-purchasing/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T21:10:51+00:00",
    "summary": "Explore how Unikey streamlines component buying with BOM tools, API ordering, technical alternatives, EDA links, and AI agents. The post Unikey Electronics: Simplifying Online Electronic Component Pur"
  },
  {
    "id": "rss:https://www.eetimes.com/southchip-at-electronica-munich-automotive-cockpit-adas-powertrain-solutions/",
    "domain": "AI 算力 / 半导体",
    "title": "Southchip at Electronica Munich: Automotive Cockpit, ADAS & Powertrain Solutions",
    "url": "https://www.eetimes.com/southchip-at-electronica-munich-automotive-cockpit-adas-powertrain-solutions/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T20:58:04+00:00",
    "summary": "Explore Southchip’s electronica 2026 automotive chips for cockpits, ADAS, and powertrains, from 240W USB to ASIL D PMICs and eFuses. The post Southchip at Electronica Munich: Automotive Cockpit, ADAS "
  },
  {
    "id": "rss:https://www.eetimes.com/how-flytronics-is-expanding-sourcing-options-for-electronics-manufacturers/",
    "domain": "AI 算力 / 半导体",
    "title": "How Flytronics Is Expanding Sourcing Options for Electronics Manufacturers",
    "url": "https://www.eetimes.com/how-flytronics-is-expanding-sourcing-options-for-electronics-manufacturers/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T20:46:00+00:00",
    "summary": "See how Flytronics blends local teams, authorized lines, and digital sourcing to help electronics makers ease shortages and cost pressure. The post How Flytronics Is Expanding Sourcing Options for Ele"
  },
  {
    "id": "rss:https://www.eetimes.com/beyond-distribution-explore-smart-core-clouds-booth-highlights-at-electronica-2026-munich/",
    "domain": "AI 算力 / 半导体",
    "title": "Beyond Distribution: Explore Smart-core Cloud’s Booth Highlights at electronica 2026, Munich",
    "url": "https://www.eetimes.com/beyond-distribution-explore-smart-core-clouds-booth-highlights-at-electronica-2026-munich/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T20:31:36+00:00",
    "summary": "Explore Smart-core Cloud at electronica 2026: 300+ authorized brands, labs, global sourcing, vision PCBA, and low-light imaging. The post Beyond Distribution: Explore Smart-core Cloud’s Booth Highligh"
  },
  {
    "id": "rss:https://www.eetimes.com/the-secret-sauce-why-amazon-is-paying-7-5b-for-decart/",
    "domain": "AI 算力 / 半导体",
    "title": "The Secret Sauce: Why Amazon Is Paying $7.5B for Decart",
    "url": "https://www.eetimes.com/the-secret-sauce-why-amazon-is-paying-7-5b-for-decart/",
    "source": "Moshe Zalcberg",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T19:31:29+00:00",
    "summary": "Amazon's $7.5 billion acquisition of Decart underscores the growing importance of software optimization as it prepares to sell Trainium chips beyond AWS. The post The Secret Sauce: Why Amazon Is Payin"
  },
  {
    "id": "rss:https://www.eetimes.com/analog-ic-company-sg-micro-global-strategy-innovation-and-the-road-ahead/",
    "domain": "AI 算力 / 半导体",
    "title": "Analog IC Company SG Micro: Global Strategy, Innovation, and the Road Ahead",
    "url": "https://www.eetimes.com/analog-ic-company-sg-micro-global-strategy-innovation-and-the-road-ahead/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T16:35:17+00:00",
    "summary": "SG Micro outlines its Europe push, BMS AFE tech, acquisitions, and 2026 growth bets in AI, data centers, and robotics. The post Analog IC Company SG Micro: Global Strategy, Innovation, and the Road Ah"
  },
  {
    "id": "rss:https://www.eetimes.com/how-nordic-semiconductor-is-building-the-complete-wireless-iot-solution/",
    "domain": "AI 算力 / 半导体",
    "title": "How Nordic Semiconductor is Building the Complete Wireless IoT Solution",
    "url": "https://www.eetimes.com/how-nordic-semiconductor-is-building-the-complete-wireless-iot-solution/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T14:53:12+00:00",
    "summary": "Explore how Nordic combines silicon, software, cloud, security and edge AI into a chip-to-cloud wireless IoT platform. The post How Nordic Semiconductor is Building the Complete Wireless IoT Solution "
  },
  {
    "id": "rss:https://www.eetimes.com/biwin-enterprise-ssds-ai-performance-capacity-density-and-data-center-resilience/",
    "domain": "AI 算力 / 半导体",
    "title": "BIWIN Enterprise SSDs: AI Performance, Capacity Density, and Data Center Resilience",
    "url": "https://www.eetimes.com/biwin-enterprise-ssds-ai-performance-capacity-density-and-data-center-resilience/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T14:19:20+00:00",
    "summary": "Explore BIWIN’s enterprise SSD lineup for AI throughput, dense capacity, OCP management, and resilient data-center storage. Watch the interview. The post BIWIN Enterprise SSDs: AI Performance, Capacit"
  },
  {
    "id": "rss:https://www.eetimes.com/can-ai-master-the-art-of-analog-design/",
    "domain": "AI 算力 / 半导体",
    "title": "Can AI Master the Art of Analog Design?",
    "url": "https://www.eetimes.com/can-ai-master-the-art-of-analog-design/",
    "source": "Kexun Zhang, Head of Research, ChipAgents",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T14:00:00+00:00",
    "summary": "Discover how physics-aware AI models accelerate analog circuit design, automate simulation and verification, and help engineers achieve faster design closure. The post Can AI Master the Art of Analog "
  },
  {
    "id": "rss:https://www.eetimes.com/how-adi-technology-powers-dexterous-manipulation-in-humanoid-robots/",
    "domain": "AI 算力 / 半导体",
    "title": "How ADI Technology Powers Dexterous Manipulation in Humanoid Robots",
    "url": "https://www.eetimes.com/how-adi-technology-powers-dexterous-manipulation-in-humanoid-robots/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T13:56:36+00:00",
    "summary": "See how ADI sensing, motor control, and edge intelligence enable humanoid robot hands to grasp and manipulate objects with precision. The post How ADI Technology Powers Dexterous Manipulation in Human"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/highpoint-rocket-7602l-gen5-ssd-aic-review",
    "domain": "AI 算力 / 半导体",
    "title": "HighPoint Rocket 7602L Review: Motherboard speed for two Gen5 SSDs, plus bootable RAID",
    "url": "https://www.tomshardware.com/pc-components/ssds/highpoint-rocket-7602l-gen5-ssd-aic-review",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T22:27:51+00:00",
    "summary": "HighPoint’s Rocket 7602L carries two Gen5 M.2 NVMe SSDs with bootable RAID, active cooling, and USB-C monitoring for $299."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cpus/leaked-amd-zen-6-olympic-ridge-overclocking-features-reveal-per-chiplet-control-and-individual-core-clock-floors-potentially-significant-features-for-stability-and-higher-overclocking-limits",
    "domain": "AI 算力 / 半导体",
    "title": "Leaked AMD Zen 6 'Olympic Ridge' overclocking features reveal per-chiplet control and individual core clock floors — potentially significant features for stability and higher overclocking limits",
    "url": "https://www.tomshardware.com/pc-components/cpus/leaked-amd-zen-6-olympic-ridge-overclocking-features-reveal-per-chiplet-control-and-individual-core-clock-floors-potentially-significant-features-for-stability-and-higher-overclocking-limits",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T21:30:00+00:00",
    "summary": "A developer has uncovered various new overclocking features for AMD's upcoming Zen 6 desktop CPUs, including per-chiplet control."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cpus/amd-cto-says-high-ram-prices-will-free-up-for-memory-for-servers-as-desktop-pc-market-declines-warns-of-decline-across-its-entire-set-of-skus-due-to-memory-shortage",
    "domain": "AI 算力 / 半导体",
    "title": "AMD CTO says high RAM prices ‘will free up more memory for servers’ as desktop PC market declines",
    "url": "https://www.tomshardware.com/pc-components/cpus/amd-cto-says-high-ram-prices-will-free-up-for-memory-for-servers-as-desktop-pc-market-declines-warns-of-decline-across-its-entire-set-of-skus-due-to-memory-shortage",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T21:00:00+00:00",
    "summary": "AMD's CTO Mark Papermaster says AMD's client revenue will decline over the next year, but, optimistically, that frees up more RAM for servers."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/iran-threatens-to-attack-ai-data-centers-disgruntled-us-residents-send-addresses-to-facilities-to-target-users-pitch-sites-in-texas-arizona-ohio-and-louisiana",
    "domain": "AI 算力 / 半导体",
    "title": "Iran threatens to attack AI data centers; disgruntled US residents send addresses of facilities to target",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/iran-threatens-to-attack-ai-data-centers-disgruntled-us-residents-send-addresses-to-facilities-to-target-users-pitch-sites-in-texas-arizona-ohio-and-louisiana",
    "source": "Stephen Warwick",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T17:38:11+00:00",
    "summary": "Iran's security chief has warned that the nation will strike AI data centers if the war with the US resumes. Some residents are keen to take him up on his offer."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/nvidia-vp-who-had-affair-with-jensen-huang-on-leave-report-claims-kimberly-powell-not-seen-since-revelation-of-relationship-with-ceo",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia VP who had affair with Jensen Huang on leave, report claims",
    "url": "https://www.tomshardware.com/tech-industry/nvidia-vp-who-had-affair-with-jensen-huang-on-leave-report-claims-kimberly-powell-not-seen-since-revelation-of-relationship-with-ceo",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T16:30:00+00:00",
    "summary": "It remains unclear if Ms. Powell is still connected with the company"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/case-fans/vibe-coded-ai-project-brings-native-corsair-icue-link-rgb-support-to-fan-control-no-background-apps-required-unifies-corsair-cooling-and-rgb-management",
    "domain": "AI 算力 / 半导体",
    "title": "Vibe-coded AI project brings native Corsair iCUE Link RGB support to Fan Control",
    "url": "https://www.tomshardware.com/pc-components/case-fans/vibe-coded-ai-project-brings-native-corsair-icue-link-rgb-support-to-fan-control-no-background-apps-required-unifies-corsair-cooling-and-rgb-management",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T14:43:46+00:00",
    "summary": "The project involved extensive hardware analysis, AI-assisted coding, and repeated testing to bring Corsair's cooling and RGB controls under one roof without compromising fan and pump functionality"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/jensen-huang-accused-of-willful-blindness-over-testimony-given-in-committee-hearings-admitted-chips-were-diverted-to-china-lawmakers-complain-nvidia-ceo-couldnt-recall-key-details-about-megaspeed-affair-with-alice-huang",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang accused of ‘willful blindness’ over testimony given in committee hearings, admitted chips were diverted to China",
    "url": "https://www.tomshardware.com/tech-industry/policy/jensen-huang-accused-of-willful-blindness-over-testimony-given-in-committee-hearings-admitted-chips-were-diverted-to-china-lawmakers-complain-nvidia-ceo-couldnt-recall-key-details-about-megaspeed-affair-with-alice-huang",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T12:53:04+00:00",
    "summary": "The Nvidia CEO finally admitted to having some knowledge of chip diversion but still denied knowing about a lot of things regarding his trillion-dollar company."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/jensen-huangs-five-page-statement-sheds-light-on-nvidias-next-steps-in-the-ai-race-securing-a-future-for-open-weight-ai-and-keeping-cuda-relevant",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang’s five-page statement sheds light on Nvidia’s next steps in the AI race",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/jensen-huangs-five-page-statement-sheds-light-on-nvidias-next-steps-in-the-ai-race-securing-a-future-for-open-weight-ai-and-keeping-cuda-relevant",
    "source": "Sayem Ahmed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T11:30:00+00:00",
    "summary": "Today, Jensen Huang appeared before the White House select committee to discuss the ongoing saga regarding alleged chip smuggling, the Alice Huang affair. Huang said in a lengthy five-page statement t"
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/controllers-gamepads/gift-razers-wolverine-v3-pro-wireless-controller-for-less-than-half-price-woots-unbelievable-usd87-deal-strikes-56-percent-off-msrp",
    "domain": "AI 算力 / 半导体",
    "title": "Gift Razer's Wolverine V3 Pro wireless controller for less than half price",
    "url": "https://www.tomshardware.com/peripherals/controllers-gamepads/gift-razers-wolverine-v3-pro-wireless-controller-for-less-than-half-price-woots-unbelievable-usd87-deal-strikes-56-percent-off-msrp",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T11:20:13+00:00",
    "summary": "Pick up Razer's Wolverine V3 Pro wireless hall-effect controller for just $87 at Woot"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/georgia-city-manager-had-chatgpt-write-a-data-center-ordinance-the-council-later-rescinded-reword-this-without-sound-ing-like-we-broke-the-law-manager-reportedly-prompted-after-skipping-public-hearing",
    "domain": "AI 算力 / 半导体",
    "title": "Georgia city manager used ChatGPT to draft a data center ordinance with a zoning district the city reportedly doesn't have",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/georgia-city-manager-had-chatgpt-write-a-data-center-ordinance-the-council-later-rescinded-reword-this-without-sound-ing-like-we-broke-the-law-manager-reportedly-prompted-after-skipping-public-hearing",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T11:00:00+00:00",
    "summary": "Kingsland, Georgia, city manager Lee Spell used ChatGPT to write ordinances, including a data center law the council later rescinded."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/printers/qr-code-stickers-on-some-xerox-uk-printers-reroute-to-adult-website-firm-allegedly-let-domain-registry-expire-new-owner-buys-url-to-siphon-to-nsfw-site",
    "domain": "AI 算力 / 半导体",
    "title": "QR code stickers on some Xerox UK printers reroute to adult website",
    "url": "https://www.tomshardware.com/peripherals/printers/qr-code-stickers-on-some-xerox-uk-printers-reroute-to-adult-website-firm-allegedly-let-domain-registry-expire-new-owner-buys-url-to-siphon-to-nsfw-site",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T10:30:00+00:00",
    "summary": "An anonymous owner bought a domain previously owned by a Xerox entity and turned it into an adult website."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/pc-gaming/developer-recreates-counter-strike-1-6-in-autocad-24mb-plug-in-lets-gamers-enjoy-dust-2-in-its-full-vector-glory",
    "domain": "AI 算力 / 半导体",
    "title": "Play Counter-Strike 1.6 inside AutoCAD with a 24MB plug-in",
    "url": "https://www.tomshardware.com/video-games/pc-gaming/developer-recreates-counter-strike-1-6-in-autocad-24mb-plug-in-lets-gamers-enjoy-dust-2-in-its-full-vector-glory",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T10:00:00+00:00",
    "summary": "This AutoCAD plug-in loads the Counter-Strike 1.6 Dust 2 map and lets you play against bots directly on the engineering and design app."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/motherboards/msi-teases-new-z990-motherboard-ahead-of-intel-nova-lake-cpu-reveal-confirming-lga-1954-branding-motherboard-showcases-2l-ilm-double-cpu-retention-arm-design",
    "domain": "AI 算力 / 半导体",
    "title": "MSI teases new Z990 motherboard ahead of Intel Nova Lake CPU reveal, confirming LGA 1954 branding",
    "url": "https://www.tomshardware.com/pc-components/motherboards/msi-teases-new-z990-motherboard-ahead-of-intel-nova-lake-cpu-reveal-confirming-lga-1954-branding-motherboard-showcases-2l-ilm-double-cpu-retention-arm-design",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T21:30:00+00:00",
    "summary": "MSI teased its MAG Z990 TOMAHAWK WIFI7, with a bonus teaser within the video of a TOMAHAWK TI in white."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cpus/amd-launches-new-ryzen-8000-apus-for-the-am5-socket-ryzen-7-8695g-includes-eight-zen-4-cores-radeon-780m-igpu-and-npu",
    "domain": "AI 算力 / 半导体",
    "title": "AMD launches new Ryzen 8000 APUs for the AM5 socket",
    "url": "https://www.tomshardware.com/pc-components/cpus/amd-launches-new-ryzen-8000-apus-for-the-am5-socket-ryzen-7-8695g-includes-eight-zen-4-cores-radeon-780m-igpu-and-npu",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-01T21:00:00+00:00",
    "summary": "AMD is expanding its Ryzen 8000 lineup with several new APU models that add an NPU to socketed, desktop processors."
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
    "points": 597,
    "published_at": "2026-11-29T14:01:07+00:00",
    "summary": ""
  },
  {
    "id": "hn:50726701",
    "domain": "大厂 AI 动态",
    "title": "CellGemma – Model built to help accelerate discovery of new cancer therapies",
    "url": "https://deepmind.google/models/gemma/cellgemma/",
    "source": "estebandalelr",
    "platform": "hackernews",
    "points": 565,
    "published_at": "2026-12-02T08:41:23+00:00",
    "summary": ""
  },
  {
    "id": "hn:50699217",
    "domain": "大厂 AI 动态",
    "title": "I built an LLM where Gemini 4 wrote the initial weights as code",
    "url": "https://weights-as-code.pages.dev/",
    "source": "umjunsik132",
    "platform": "hackernews",
    "points": 533,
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
    "id": "hn:50717614",
    "domain": "大厂 AI 动态",
    "title": "CellGemma: Predicting cell responses to help accelerate cancer research",
    "url": "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/",
    "source": "carlesonielfa",
    "platform": "hackernews",
    "points": 303,
    "published_at": "2026-12-01T17:06:27+00:00",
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
    "points": 261,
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
    "id": "hn:50732125",
    "domain": "大厂 AI 动态",
    "title": "Gemini 4 Live and Gemini 4 Live Translate",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/",
    "source": "meetpateltech",
    "platform": "hackernews",
    "points": 123,
    "published_at": "2026-12-02T17:13:01+00:00",
    "summary": ""
  },
  {
    "id": "hn:50731215",
    "domain": "大厂 AI 动态",
    "title": "Finding faster quantum algorithms with agents and formal verification",
    "url": "https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/",
    "source": "rbanffy",
    "platform": "hackernews",
    "points": 103,
    "published_at": "2026-12-02T16:20:23+00:00",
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
    "points": 75,
    "published_at": "2026-12-01T08:57:09+00:00",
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
    "id": "hn:50718441",
    "domain": "大厂 AI 动态",
    "title": "Amazon Ergo open weight foundation model is now available on Amazon Bedrock",
    "url": "https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/",
    "source": "moyer",
    "platform": "hackernews",
    "points": 26,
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
    "id": "rss:https://www.theverge.com/games/1049178/gamestop-game-informer-vault-auction",
    "domain": "大厂 AI 动态",
    "title": "GameStop is auctioning off the ‘Game Informer Vault’",
    "url": "https://www.theverge.com/games/1049178/gamestop-game-informer-vault-auction",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T23:27:44+00:00",
    "summary": "GameStop, which shut down Game Informer in 2024 (though the magazine has since returned under new ownership), announced today that it's auctioning off the \"Game Informer Vault,\" a collection that the "
  },
  {
    "id": "rss:https://www.theverge.com/tech/1049165/iphone-duo-hinge-issues-repairs",
    "domain": "大厂 AI 动态",
    "title": "The iPhone Duo might have more hinge issues",
    "url": "https://www.theverge.com/tech/1049165/iphone-duo-hinge-issues-repairs",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T23:04:30+00:00",
    "summary": "Some early iPhone Duo buyers reported cracks to the inner screen that was seemingly due to a hinge problem, with Apple acknowledging an \"issue\" impacting the inner display and recommending that affect"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1049126/google-meet-capturing-badge-call-recorded-transcribed",
    "domain": "大厂 AI 动态",
    "title": "Google Meet&#8217;s new &#8216;Capturing&#8217; badge shows a call is being recorded",
    "url": "https://www.theverge.com/tech/1049126/google-meet-capturing-badge-call-recorded-transcribed",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T22:02:39+00:00",
    "summary": "Google is adding a big new \"Capturing\" badge to Meet calls to indicate when features like recording or transcription are in use. As detailed in a blog post: To make it clearer when a meeting is being "
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1048894/cricut-joy-2-bundle-cyber-monday-2026-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "Cricut’s Joy 2 is $60 off and comes with enough supplies for 150 projects",
    "url": "https://www.theverge.com/gadgets/1048894/cricut-joy-2-bundle-cyber-monday-2026-deal-sale",
    "source": "Sheena Vasani",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T21:00:00+00:00",
    "summary": "Some of the most thoughtful holiday gifts are the ones that let you make stuff yourself. The Cricut Joy 2 is a small cutting machine that makes it easy to create personalized tote bags, stickers, wate"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1048977/google-gemini-4-live-launch",
    "domain": "大厂 AI 动态",
    "title": "Google says its new Gemini 4 voice model is faster — and can speak before you do",
    "url": "https://www.theverge.com/tech/1048977/google-gemini-4-live-launch",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T19:01:43+00:00",
    "summary": "Google is launching Gemini 4 Live, the latest version of its voice AI model that the company says can respond three times faster than the previous generation. As part of this update, Google is rolling"
  },
  {
    "id": "rss:https://www.theverge.com/games/1048934/xbox-achievement-stacking-playtest-review",
    "domain": "大厂 AI 动态",
    "title": "Xbox is cracking down on achievement stacking",
    "url": "https://www.theverge.com/games/1048934/xbox-achievement-stacking-playtest-review",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T19:00:00+00:00",
    "summary": "Xbox is announcing several changes today that are largely geared toward developers, with one update intended to tamp down on giving players a way to get duplicate achievements from different versions "
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1048776/bose-soundlink-max-lego-fortnite-battle-bus-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "This big and bold Bose Bluetooth speaker is $120 off right now",
    "url": "https://www.theverge.com/gadgets/1048776/bose-soundlink-max-lego-fortnite-battle-bus-deal-sale",
    "source": "Brad Bourque",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T18:52:33+00:00",
    "summary": "The impressive and waterproof Bose SoundLink Max Bluetooth speaker is on sale for $279 at various retailers, including Amazon, Best Buy, and directly from Bose. That’s over $100 cheaper than the retai"
  },
  {
    "id": "rss:https://www.theverge.com/policy/1048879/jensen-huang-tim-teter-nvidia-congress",
    "domain": "大厂 AI 动态",
    "title": "Jensen Huang&#8217;s 11-hour crash course on how to lose friends and alienate Congress",
    "url": "https://www.theverge.com/policy/1048879/jensen-huang-tim-teter-nvidia-congress",
    "source": "Lauren Feiner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T18:23:07+00:00",
    "summary": "Jensen Huang has previously managed to dazzle a once-skeptical Donald Trump, based on the president's own telling. But 11 hours in a room on Capitol Hill produced unsatisfying results for four of his "
  },
  {
    "id": "rss:https://www.theverge.com/column/1048823/optimizer-gray-market-peptide-data-gap",
    "domain": "大厂 AI 动态",
    "title": "Want to do your own peptide research? There’s a data problem",
    "url": "https://www.theverge.com/column/1048823/optimizer-gray-market-peptide-data-gap",
    "source": "Victoria Song",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T18:00:00+00:00",
    "summary": "This is Optimizer, a weekly newsletter sent from Verge senior reviewer Victoria Song that dissects and discusses the latest gizmos and potions that swear they're going to change your life. Opt in for "
  },
  {
    "id": "rss:https://www.theverge.com/tech/1048855/twitch-ceo-dan-clancy-stepping-down",
    "domain": "大厂 AI 动态",
    "title": "Twitch’s CEO is stepping down",
    "url": "https://www.theverge.com/tech/1048855/twitch-ceo-dan-clancy-stepping-down",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T17:47:21+00:00",
    "summary": "Twitch CEO Dan Clancy is stepping down after four years in the role, he announced today in a blog post. The post doesn't name a successor, but Clancy says he'll remain CEO until a new one takes over a"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/02/ai-legal-startup-manifest-buys-a-boutique-law-firm-launching-what-could-be-a-bigger-roll-up-trend/",
    "domain": "大厂 AI 动态",
    "title": "AI legal startup Manifest buys a boutique law firm, launching what could be a bigger roll-up trend",
    "url": "https://techcrunch.com/2026/12/02/ai-legal-startup-manifest-buys-a-boutique-law-firm-launching-what-could-be-a-bigger-roll-up-trend/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-03T01:44:59+00:00",
    "summary": "AI has swooped into the legal industry in a major way. And now AI law firm Manifest, which raised a Series A in April, has bought a 14-year-old, established New York law firm."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/02/apples-rocky-iphone-duo-rollout-continues-with-screen-shortage-at-retail-stores/",
    "domain": "大厂 AI 动态",
    "title": "Apple’s rocky iPhone Duo rollout continues with screen shortage at retail stores",
    "url": "https://techcrunch.com/2026/12/02/apples-rocky-iphone-duo-rollout-continues-with-screen-shortage-at-retail-stores/",
    "source": "Lucas Ropek",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T22:44:41+00:00",
    "summary": "The iPhone Duo's launch hasn't always been smooth, and a reported shortage of replacement parts for phones with cracked screens is the latest hiccup. Still, the Duo is a huge seller, and continues to "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed/",
    "domain": "大厂 AI 动态",
    "title": "Jeff Dean’s new startup Discovery Loop raises whopping $1.2B seed",
    "url": "https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T21:42:03+00:00",
    "summary": "The famed founder didn't divulge details on the products Discover Loop hopes to sell, but did say the team built all of its own infrastructure from scratch using agents."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/02/waymo-is-opening-its-robotaxi-services-to-teens-in-six-more-cities/",
    "domain": "大厂 AI 动态",
    "title": "Waymo is opening its robotaxi services to teens in 6 more cities",
    "url": "https://techcrunch.com/2026/12/02/waymo-is-opening-its-robotaxi-services-to-teens-in-six-more-cities/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T21:41:32+00:00",
    "summary": "Teens can now hail Waymo robotaxis in eight cities total."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/02/someone-made-a-website-to-help-you-find-your-spotify-wrapped-audio-twin/",
    "domain": "大厂 AI 动态",
    "title": "Someone made a website to help you find your Spotify Wrapped Audio Twin",
    "url": "https://techcrunch.com/2026/12/02/someone-made-a-website-to-help-you-find-your-spotify-wrapped-audio-twin/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T20:53:33+00:00",
    "summary": "Thousands of Spotify listeners are already using an unofficial matchmaking tool to track down their musical soulmates."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/02/bernie-sanders-declares-ai-a-national-emergency-and-calls-upon-congress-to-prevent-a-catastrophe-for-humanity/",
    "domain": "大厂 AI 动态",
    "title": "Bernie Sanders declares AI a ‘national emergency’ and calls upon Congress to ‘prevent a catastrophe for humanity’",
    "url": "https://techcrunch.com/2026/12/02/bernie-sanders-declares-ai-a-national-emergency-and-calls-upon-congress-to-prevent-a-catastrophe-for-humanity/",
    "source": "Amanda Silberling",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-02T20:46:53+00:00",
    "summary": "The senator's warning comes at a time when AI is front of mind on Capitol Hill as Nvidia CEO Jensen Huang testifies before various legislators."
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
    "points": 410,
    "published_at": "2026-11-19T05:09:11+00:00",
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
    "points": 213,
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
    "id": "hn:50733554",
    "domain": "股票",
    "title": "US emergency oil stockpile plunges to lows not seen since 1982",
    "url": "https://www.cnn.com/2026/12/02/economy/oil-reserves-trump-iran-war",
    "source": "everybodyknows",
    "platform": "hackernews",
    "points": 52,
    "published_at": "2026-12-02T18:38:42+00:00",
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
    "id": "hn:50722408",
    "domain": "金融",
    "title": "Warren Buffett, the 'Oracle of Omaha,' Dies at 96",
    "url": "https://www.wsj.com/finance/investing/warren-buffett-the-oracle-of-omaha-dies-at-96-16de725d",
    "source": "dcgudeman",
    "platform": "hackernews",
    "points": 21,
    "published_at": "2026-12-01T23:12:56+00:00",
    "summary": ""
  },
  {
    "id": "hn:50715370",
    "domain": "金融",
    "title": "AI is now the biggest threat to global finance",
    "url": "https://www.ft.com/content/2775844a-b8ee-408f-86a4-48e642521202",
    "source": "samizdis",
    "platform": "hackernews",
    "points": 15,
    "published_at": "2026-12-01T14:21:36+00:00",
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
    "id": "hn:50641373",
    "domain": "金融",
    "title": "Wall Street Expects Anthropic's Committed $900B Debt to Be Junk",
    "url": "https://www.wsj.com/finance/investing/anthropic-committed-to-spend-900-billion-wall-street-expects-its-debt-to-be-junk-5514d55d",
    "source": "mgh2",
    "platform": "hackernews",
    "points": 20,
    "published_at": "2026-11-25T12:08:31+00:00",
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
    "id": "hn:50632962",
    "domain": "金融",
    "title": "CEO Colette Kress was left in the dark about Jensen Huang's return",
    "url": "https://finance.yahoo.com/markets/stocks/article/nvidias-longtime-cfo-and-now-former-interim-ceo-colette-kress-was-left-in-the-dark-about-jensen-huangs-return-report-144057460.html",
    "source": "Betelbuddy",
    "platform": "hackernews",
    "points": 17,
    "published_at": "2026-11-24T19:09:20+00:00",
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
    "id": "hn:50456668",
    "domain": "金融",
    "title": "Anthropic says a key AI safety alarm has been triggered, days before its IPO",
    "url": "https://finance.yahoo.com/markets/article/anthropic-says-a-key-ai-safety-alarm-has-been-triggered-days-before-its-ipo-171519615.html",
    "source": "healsdata",
    "platform": "hackernews",
    "points": 15,
    "published_at": "2026-11-11T18:23:31+00:00",
    "summary": ""
  },
  {
    "id": "hn:50386483",
    "domain": "金融",
    "title": "Major Investors Are Skeptical Anthropic IPO Can Achieve $1.5T Valuation",
    "url": "https://www.wsj.com/finance/major-investors-are-skeptical-anthropic-ipo-can-achieve-1-5-trillion-valuation-ca965d8b",
    "source": "sandinmyjoints",
    "platform": "hackernews",
    "points": 14,
    "published_at": "2026-11-06T00:17:47+00:00",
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
