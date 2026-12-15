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

- 今日日期：`2026-12-15`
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
  "date": "2026-12-15",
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
    "id": "bvid:BV1ABu96JEAR",
    "domain": "AI",
    "title": "【保姆级教程】WorkBuddy彻底玩明白！只看这一期就够了！10节付费课内容全公开，完整工作流+实战技巧全揭秘，零基础一小时从入门到精通【附完整资料】",
    "url": "http://www.bilibili.com/video/av117069685262348",
    "source": "workbuddy应用实战",
    "platform": "bilibili",
    "points": 2763213,
    "published_at": "2026-08-10T06:05:50+00:00",
    "summary": "这可能是B站最全的WorkBuddy免费教程。咱们把付费课程做成了免费课程，感谢观众大老爷的两币奉上，有喜欢的也可以一键三连。 评论“蓝皮书”领取全套资料\n我花了整整一周，从安装到实战到管理思维，把WorkBuddy这个腾讯云AI桌面工作台拆成了10步，每一步都带实操。你不需要任何基础，跟着点就行。"
  },
  {
    "id": "bvid:BV1KjoxBoEQJ",
    "domain": "AI",
    "title": "8分钟搞定！Claude Code 保姆级安装+原理+真实用法（国内直连）",
    "url": "http://www.bilibili.com/video/av116447535765612",
    "source": "人工大黑",
    "platform": "bilibili",
    "points": 2221118,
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
    "points": 1743082,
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
    "points": 1553594,
    "published_at": "2026-06-09T02:00:00+00:00",
    "summary": "【课程简介】从零开始，用自然语言指挥AI开发真实软件项目！"
  },
  {
    "id": "bvid:BV11NNAz5EKn",
    "domain": "AI",
    "title": "【2026最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av116187623069851",
    "source": "AI-智能体搭建教程",
    "platform": "bilibili",
    "points": 1547518,
    "published_at": "2026-03-07T11:28:39+00:00",
    "summary": "【2026最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！"
  },
  {
    "id": "bvid:BV1cq5q6CEu3",
    "domain": "AI",
    "title": "从夯到拉，锐评 32 个 AI 编程工具！",
    "url": "http://www.bilibili.com/video/av116578532200786",
    "source": "程序员鱼皮",
    "platform": "bilibili",
    "points": 776734,
    "published_at": "2026-05-15T12:35:03+00:00",
    "summary": "一口气带你认识 Cursor、Claude Code、Codex、GitHub Copilot、Windsurf、Trae、Kiro、Qoder、CodeBuddy 等 32 个主流的 AI 编程工具的实测表现，帮你快速找到最适合自己的。\n编程学习教程+实战项目+简历模板：codefather.cn\n开源 AI 编程教程：github.com/liyupi/ai-guide\n视频涵盖 Cursor"
  },
  {
    "id": "bvid:BV1aDMezREUj",
    "domain": "AI",
    "title": "Cursor使用教程，2小时玩转cursor，cursor无限续杯",
    "url": "http://www.bilibili.com/video/av114691716154833",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 599419,
    "published_at": "2025-06-17T02:00:54+00:00",
    "summary": "【课程简介】从Cursor下载安装、账号配置（含 “无限续杯” 技巧）到三大核心功能拆解：智能Tab、指令交互 Chat、Ctrl+K 智能内联修改"
  },
  {
    "id": "bvid:BV1SRM86xEPE",
    "domain": "AI",
    "title": "一口气学会 Vibe Coding AI 编程！从开荒到做出第一个项目【附完整文档】【Cursor】【0基础教学】",
    "url": "http://www.bilibili.com/video/av116879800665673",
    "source": "Git源宝",
    "platform": "bilibili",
    "points": 513643,
    "published_at": "2026-07-08T03:10:00+00:00",
    "summary": "安装包+全部配套课程源码+学习资料\n\n领取方式：关注 + 私信【让我看看】！"
  },
  {
    "id": "bvid:BV1qJs16WEJj",
    "domain": "AI",
    "title": "今天体验的人生副本是:沉迷vibe coding走火入魔的AI嘉豪",
    "url": "http://www.bilibili.com/video/av117635899524333",
    "source": "vibe睦头人",
    "platform": "bilibili",
    "points": 460610,
    "published_at": "2026-11-18T06:01:48+00:00",
    "summary": "ai生成，仅供娱乐，如有雷同，纯属巧合（（"
  },
  {
    "id": "bvid:BV13YRjBTEPb",
    "domain": "AI",
    "title": "Hermes Agent零基础、保姆级教程，小白也能轻松玩转",
    "url": "http://www.bilibili.com/video/av116503638706867",
    "source": "iwenwiki",
    "platform": "bilibili",
    "points": 446185,
    "published_at": "2026-05-02T06:51:59+00:00",
    "summary": "全B站最详细的Hermes Agent教程，从部署到玩转！零基础，小白也能轻松玩转Hermes Agent，真正的AI助手，恐怖如斯！"
  },
  {
    "id": "bvid:BV1eK5DzHEWu",
    "domain": "AI",
    "title": "MCP实战指南，mcp视频教程，2小时学透mcp",
    "url": "http://www.bilibili.com/video/av114380213586544",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 441012,
    "published_at": "2025-04-23T02:00:20+00:00",
    "summary": "【课程简介】对于程序员，MCP必知必学，Java+SpringAI / LangChain / LangChain4J+MCP，一旦掌握AI智能落地项目，会大大增加在就业市场的竞争力！"
  },
  {
    "id": "bvid:BV1VC7g6vE9f",
    "domain": "AI",
    "title": "Vibe Coding是什么？从AI模型、Agent到工作流，彻底搞懂AI编程工具",
    "url": "http://www.bilibili.com/video/av116796937997854",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 394834,
    "published_at": "2026-06-25T09:00:00+00:00",
    "summary": "作者知识星球：https://t.zsxq.com/ubYr8\n作者的第一个VibeCoding：https://github.com/cradiator/memory_map_visualizer"
  },
  {
    "id": "bvid:BV1vRWy62EGD",
    "domain": "AI",
    "title": "当你用Claude Fable5.2降维打击数学新一卷",
    "url": "http://www.bilibili.com/video/av117596925985010",
    "source": "HiPowerEnder",
    "platform": "bilibili",
    "points": 372342,
    "published_at": "2026-11-11T08:49:26+00:00",
    "summary": "Model: Fable5.2 Medium Total use: 30M tokens"
  },
  {
    "id": "bvid:BV1vG8QzcE5X",
    "domain": "AI",
    "title": "Claude使用指南，claude code零基础教程，claude code安装配置到实战",
    "url": "http://www.bilibili.com/video/av114933744272468",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 359975,
    "published_at": "2025-07-30T02:00:00+00:00",
    "summary": "【课程简介】从概念到安装，再到Claude Code的具体使用，开发效率原地起飞！"
  },
  {
    "id": "bvid:BV1uronYREWR",
    "domain": "AI",
    "title": "MCP终极指南 - 从原理到实战，带你深入掌握MCP（基础篇）",
    "url": "http://www.bilibili.com/video/av114339210073708",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 344216,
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
    "points": 317973,
    "published_at": "2026-05-05T10:13:18+00:00",
    "summary": "🤔如果你最近也在想一件事：我一个完全不会代码的人，真的可以用 AI 为自己做出一个软件吗？\n🌟我的答案是：当然可以！\n\n📚我把自己这4个月Vibe Coding里最重要的经验，浓缩成了一次完整实操演示。\n不是只告诉你装什么工具，而是直接带你从0到1做出一个真正能运行的软件：怎么提第一次需求，怎么让AI稳定执行，怎么一步一步把项目推进下去。\n\n如果你刚开始对Vibe Coding感兴趣，那这条就是为"
  },
  {
    "id": "bvid:BV1RdLm6PEFF",
    "domain": "AI",
    "title": "ClaudeCode桌面版 = 中文汉化 + 免登录 + 接入DeekSeek + 安装自己的Skill",
    "url": "http://www.bilibili.com/video/av116606717919919",
    "source": "iwenwiki",
    "platform": "bilibili",
    "points": 300190,
    "published_at": "2026-05-20T11:45:46+00:00",
    "summary": "全B站最详细的 ClaudeCode 桌面版教程，从安装到免登录，中文汉化，接入DeepSeek，安装使用自己的Skill，ClaudeCode真正的AI编程工具，恐怖如斯！\nAgent Skills课程在这里：https://www.bilibili.com/video/BV1ugdgBQED4/?spm_id_from=333.1387.homepage.video_card.click&am"
  },
  {
    "id": "bvid:BV1uhVq69EVu",
    "domain": "AI",
    "title": "【2026最新Cursor使用教程】史上最强 AI 编程工具Cursor！Cursor保姆级使用教程！从入门到实战，零基础小白也能学会",
    "url": "http://www.bilibili.com/video/av116678943839396",
    "source": "有点子is丫",
    "platform": "bilibili",
    "points": 252067,
    "published_at": "2026-06-02T05:57:01+00:00",
    "summary": "【2026最新版】这绝对是B站讲的最好的Cursor全流程实战教程， 全程干货无废话，学完即就业！\n视频教程 附 所需源码 文档 软件"
  },
  {
    "id": "bvid:BV13R5EzbE6E",
    "domain": "AI",
    "title": "火遍全网的MCP是什么？怎么用？如何自己开发一个MCP服务？一个视频带你入门！",
    "url": "http://www.bilibili.com/video/av114358956854079",
    "source": "玄离199",
    "platform": "bilibili",
    "points": 189066,
    "published_at": "2025-04-18T12:48:54+00:00",
    "summary": "MCPPPPPPPPPPPPPPPPPPPP"
  },
  {
    "id": "bvid:BV1VQWb6eEeo",
    "domain": "AI",
    "title": "全网最详细的 AI 入门课：一期视频搞懂 58 个 AI 术语，从大模型到 Agent、MCP、Skill",
    "url": "http://www.bilibili.com/video/av117587144940374",
    "source": "亚里今天也要AI",
    "platform": "bilibili",
    "points": 171545,
    "published_at": "2026-11-09T15:20:10+00:00",
    "summary": "这可能是你看过的，最详细的 AI 入门课。\n一期视频，带你搞懂 AI 里最常见的 58 个概念和名词：从最基础的大模型、Token，到现在最火的 Agent、MCP、Skill，每一个都讲清楚它是什么、怎么工作，和其他概念有什么区别。\n五个部分循序渐进，最后用学到的词，一句一句读懂一页真的模型更新日志。\n\n00:00 开场\n00:27 课程路线：五个部分\n【第一部分 AI 和大模型是什么】\n00:"
  },
  {
    "id": "bvid:BV1oG3w6wEZB",
    "domain": "AI",
    "title": "【Codex入门】10分钟速通Codex搞定Vibe Coding!",
    "url": "http://www.bilibili.com/video/av116992023462138",
    "source": "学姐潇潇",
    "platform": "bilibili",
    "points": 167284,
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
    "points": 162860,
    "published_at": "2025-02-18T13:13:51+00:00",
    "summary": "我试用了几十种AI编程辅助工具，找到了其中三个免费，并且效果最好的方案。 本期视频就来跟大家分享一下。视频中间会穿插很多AI编程工具的使用技巧，还有看待AI编程的一些个人思考。本期视频没有广告都是个人的经验干货，废话不多说我们直接开始。"
  },
  {
    "id": "bvid:BV1nM6dBdER6",
    "domain": "AI",
    "title": "vscode如何使用AI编程",
    "url": "http://www.bilibili.com/video/av115875633960242",
    "source": "波哥的编程课",
    "platform": "bilibili",
    "points": 159084,
    "published_at": "2026-01-11T08:58:44+00:00",
    "summary": "如何在vs code中使用AI进行开发，推荐了国产AI编程助手，包括安装扩展、注册登录、选择模型、生成代码和微调代码等步骤。同时，强调AI编程还有很多复杂方面，欢迎在评论区留言。"
  },
  {
    "id": "bvid:BV1eYPpeWEnT",
    "domain": "AI",
    "title": "Cursor + MCP = 王炸！彻底颠覆我的Cursor工作流，效率直接起飞",
    "url": "http://www.bilibili.com/video/av114073660301264",
    "source": "御风大世界",
    "platform": "bilibili",
    "points": 152089,
    "published_at": "2025-02-27T03:19:03+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1PgCmY9EKu",
    "domain": "AI",
    "title": "Cursor教程：实现自动化写文章，让AI 7*24小时为你打工｜ChatGPT｜AI进化论-花生",
    "url": "http://www.bilibili.com/video/av113328902905646",
    "source": "花叔v",
    "platform": "bilibili",
    "points": 135691,
    "published_at": "2024-10-18T14:35:55+00:00",
    "summary": "👏 欢迎加入我的知识星球「AI编程：从入门到精通」：https://t.zsxq.com/BFTPI\n🤖 OpenAI API充值入口：https://platform.openai.com/settings/organization/billing/overview\n\n这期视频主要是像你介绍如何使用Cursor写自动化脚本，实现让ChatGPT为你自动化写作的目的。以小红书读书博主为例，演示了使"
  },
  {
    "id": "bvid:BV1QuZAY2EW1",
    "domain": "AI",
    "title": "10 分钟！零基础彻底学会 Cursor AI 编程 | Cursor AI 编程｜Cursor 进阶技巧 | Cursor 开发小程序 | 小白 AI 编程",
    "url": "http://www.bilibili.com/video/av114246079809849",
    "source": "Geek4Fun",
    "platform": "bilibili",
    "points": 94488,
    "published_at": "2025-03-29T14:02:03+00:00",
    "summary": "Hello 大家好，不需要懂任何编程知识，也不需要写一行代码，10 分钟让你彻底学会 AI 编程！手把手带你从:\n- 0基础到入门\n- 用户端的选择\n- 开发出一款非常有实用价值的应用\n- 借助 AI 来画设计图！\n- 接入 Deepseek 和把数据存在云服务器\n- 实用的 AI 进阶技巧"
  },
  {
    "id": "bvid:BV17Lap6VEUr",
    "domain": "AI",
    "title": "【全80集】Vibe Coding 零基础入门到实战教程，由浅入深（全程干货）",
    "url": "http://www.bilibili.com/video/av117353572468721",
    "source": "数据拾光屋",
    "platform": "bilibili",
    "points": 89838,
    "published_at": "2026-10-02T09:25:00+00:00",
    "summary": "本套教程专门为零基础学员而制，全程干货无废话，喜欢的小伙伴记得点赞三连喔 ~"
  },
  {
    "id": "bvid:BV1CV1szzEV4",
    "domain": "AI",
    "title": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！",
    "url": "http://www.bilibili.com/video/av117686885424495",
    "source": "Agent全栈开发-",
    "platform": "bilibili",
    "points": 61387,
    "published_at": "2026-11-27T06:07:05+00:00",
    "summary": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 55389,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1uVSUBkEfZ",
    "domain": "AI",
    "title": "Microsoft Copilot完整教程(上) 从入门到Agent 一站式掌握AI办公",
    "url": "http://www.bilibili.com/video/av116351721084069",
    "source": "星小脉",
    "platform": "bilibili",
    "points": 53895,
    "published_at": "2026-04-05T11:00:20+00:00",
    "summary": "2026年最全面的Microsoft Copilot教程上半部分。从Copilot首页入门到Agent深度解析，涵盖搜索、资料库、AI视频生成、Copilot Pages、PowerPoint智能幻灯片等全部功能。由培训了6万人的AI顾问Cherie Brock与Sabrina Ramonov联合讲解。"
  },
  {
    "id": "bvid:BV1SqdeBnEvV",
    "domain": "AI",
    "title": "Cursor助手｜Cursor自定义模型API｜0门槛永久免费的cursor byok",
    "url": "http://www.bilibili.com/video/av116415373778266",
    "source": "leookun",
    "platform": "bilibili",
    "points": 51240,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV1aJgN6cEiv",
    "domain": "AI",
    "title": "【全748集】B站最全最细的JAVA转Agent开发全套教程，Java工程师从零搭建生产级Agent，学完即可就业！看完这一套Agent教程就够了！",
    "url": "http://www.bilibili.com/video/av117092804201279",
    "source": "AI大模型-开发",
    "platform": "bilibili",
    "points": 49596,
    "published_at": "2026-08-14T13:30:28+00:00",
    "summary": "陆陆续续整理了超多压箱底的大模型学习资源，希望能帮大家少走弯路！ 不管是AI赋能还是职业转型，都祝各位顺顺利利，一路升级✨\n看在 UP 爆肝整理的份上，求求一键三连 + 关注呀🙏\n1🗺️ 大模型入门学习路线图（附全套学习资源）\n2 📚 大模型方向必读书籍 PDF 版\n3📝 大模型面试真题合集\n4💻 大模型优质项目源码\n5🎯 超详细海量 LLM 实战项目\n6🔧 Langchain / RAG / A"
  },
  {
    "id": "bvid:BV1hmb26ZEws",
    "domain": "AI",
    "title": "DeepSeek Harness 实测  Claude Code 对比后，梁神我错了 差距比我想的大",
    "url": "http://www.bilibili.com/video/av117100337236191",
    "source": "程序员晓刘",
    "platform": "bilibili",
    "points": 49586,
    "published_at": "2026-08-15T16:01:38+00:00",
    "summary": "这期用同一个 DeepSeek Pro 0813 模型，分别在 Claude Code 和 DeepSeek Harness 里完成同样的任务，对比工具链对最终效果的影响。\n实测内容包括：\nFPS 游戏 Demo、灯塔预警沙盘、手枪组装动画、显示器组装动画，以及 DeepSeek Harness 的插件化源码流程。\n整体看下来，模型本身当然重要，但 Harness 在插件化、流程记录、缓存命中和任"
  },
  {
    "id": "bvid:BV1mZ8F6tE8q",
    "domain": "AI",
    "title": "本地大模型保姆级教程｜安装、概念、接入Agent，你自己的AI",
    "url": "http://www.bilibili.com/video/av117126056643965",
    "source": "老陈爱刷机",
    "platform": "bilibili",
    "points": 47203,
    "published_at": "2026-08-20T04:58:51+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1NddKBvEsY",
    "domain": "AI",
    "title": "claude code 桌面端安装并且配置第三方api使用教程，想体验的尽早吧，因为这公司可能不知道哪天抽风就会禁用了！#claude #ai #人工智能",
    "url": "http://www.bilibili.com/video/av116535968466799",
    "source": "菜鸡的老黎",
    "platform": "bilibili",
    "points": 44960,
    "published_at": "2026-05-07T23:56:28+00:00",
    "summary": "claude code 桌面端安装并且配置第三方api使用教程，想体验的尽早吧，因为这公司可能不知道哪天抽风就会禁用了！#claude #ai #人工智能 #agent"
  },
  {
    "id": "bvid:BV1thQPYfEYC",
    "domain": "AI",
    "title": "全流程演示Cursor + Blender MCP实现自动3D建模",
    "url": "http://www.bilibili.com/video/av114155835103525",
    "source": "Next蔡蔡",
    "platform": "bilibili",
    "points": 44921,
    "published_at": "2025-03-13T15:31:17+00:00",
    "summary": "自动3D建模这个例子，是不是让大家一下子就看懂MCP的用途了。\n.\n后面会实测更多Cursor+MCP的更多玩法，欢迎继续围观\n.\n欢迎加入我的知识星球，有问必答：https://t.zsxq.com/fD4Fb\n.\nblender mcp项目：https://github.com/ahujasid/blender-mcp/tree/main"
  },
  {
    "id": "bvid:BV1XiD5BQEAj",
    "domain": "AI",
    "title": "Claude Code 接入微信、一行命令把Claude Code装进微信、保姆级教程、微信支持Claude Code（cc-connect）远程开发",
    "url": "http://www.bilibili.com/video/av116350093694897",
    "source": "下班学AI",
    "platform": "bilibili",
    "points": 41945,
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
    "points": 37149,
    "published_at": "2026-09-28T15:30:36+00:00",
    "summary": "详细的agent部署介绍：https://pan.quark.cn/s/3846914c6da7\n欢迎来到ai的世界！！\n有疑问欢迎私信。"
  },
  {
    "id": "bvid:BV1k6krzVEJU",
    "domain": "AI",
    "title": "【B站强推】最全Claude防封号指南！2026最新，环境配置、账号注册、订阅会员保姆级教程，全程讲透从装到用的整套流程，建议收藏慢慢看！让你少走99%弯路！",
    "url": "http://www.bilibili.com/video/av117721312534050",
    "source": "程序员阿粟",
    "platform": "bilibili",
    "points": 32571,
    "published_at": "2026-12-03T08:00:16+00:00",
    "summary": "【B站强推】最全Claude防封号指南！2026最新，环境配置、账号注册、订阅会员保姆级教程，全程讲透从装到用的整套流程，建议收藏慢慢看！让你少走99%弯路！！"
  },
  {
    "id": "bvid:BV1wMsF6NEX9",
    "domain": "AI",
    "title": "【吴恩达】全159集（完整版）耗时一个月整理的Vibe Coding课程，从入门到进阶，详细讲解，通俗易懂，适合所有零基础新人小白学习，学完即可就业！！！",
    "url": "http://www.bilibili.com/video/av117624105147913",
    "source": "吴恩达Agentic",
    "platform": "bilibili",
    "points": 32178,
    "published_at": "2026-11-16T03:57:37+00:00",
    "summary": "视频来源：DeepLearning.AI\n本课程我们将学习到：\n解决 AI 写代码无规范、项目混乱、新旧代码无法兼容、迭代失控等痛点，完整演示一套标准化 AI 软件开发流水线：从环境初始化、项目章程、功能规范编写，到 AI 自动编码、自动化校验、多轮需求迭代、MVP 交付，最后讲解遗留项目改造、自定义工作流、可替换编码 Agent 底层设计，全程带完整项目实操。"
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30074,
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
    "points": 29108,
    "published_at": "2025-01-25T09:40:12+00:00",
    "summary": "今天第19课分享如何用Cursor开发安卓APP。\n.\n开发安卓APP和开发iOS APP在整体流程上其实差不多，区别主要在于技术栈、开发工具，以及上架应用商店所需材料的不同，所以这期视频更多放在两者的差别上，共同点没有赘述太多。"
  },
  {
    "id": "bvid:BV1VqHM6iEXn",
    "domain": "AI",
    "title": "从零实现自己的agent第十一期：多agent协作",
    "url": "http://www.bilibili.com/video/av117496514418485",
    "source": "小单说AI",
    "platform": "bilibili",
    "points": 27742,
    "published_at": "2026-10-25T02:00:00+00:00",
    "summary": "源码地址放这里了：\n📦 教学仓库：https:// github.com/TheSyart/claude-agent-examples\n⚔️ 实战项目：https://github.com/TheSyart/emperor-agent\n我会持续更新 Agent 教学与实战内容。\n觉得有用的话，帮忙点个 Star ⭐\n谢谢大家支持。"
  },
  {
    "id": "bvid:BV1bDRcYFEhP",
    "domain": "AI",
    "title": "彻底搞懂MCP模型上下文协议：让AI助手连接外部数据，Cursor用户必看的效率神器！",
    "url": "http://www.bilibili.com/video/av114112046568811",
    "source": "神烦老狗",
    "platform": "bilibili",
    "points": 27309,
    "published_at": "2025-03-05T21:58:56+00:00",
    "summary": "开源仓库地址:\nhttps://github.com/modelcontextprotocol\n\n个人博客：\nhttps://laogou717.com\n\nDeepSeek大礼包:\nhttps://pan.baidu.com/s/19WtPgEcAKBMfhL3ZqiJ8vA?pwd=LG66\n\n升级ChatGPT:\nhttps://yeka.ai/i/LAOGOU\n\n超低价PLUS低至29.9r"
  },
  {
    "id": "bvid:BV1spTy6DEb4",
    "domain": "AI",
    "title": "Claude code接管科研全流程：cc-kaiti 带你从 0 走到开题报告和答辩 PPT",
    "url": "http://www.bilibili.com/video/av116866278233889",
    "source": "做科研的大师兄",
    "platform": "bilibili",
    "points": 27278,
    "published_at": "2026-07-05T07:53:28+00:00",
    "summary": "十二年科研经验加持的课题开题Skill，从零开始到拿到一份完整的开题报告及开题PPT，仅需一天！\n\n本次视频分享的cc-kaiti这个skill文件及配套的资料包，在后台私我“cc开题”获取~"
  },
  {
    "id": "bvid:BV1LZkCzrEJ8",
    "domain": "AI",
    "title": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av117722285409308",
    "source": "AIAgent开发",
    "platform": "bilibili",
    "points": 22022,
    "published_at": "2026-12-03T12:08:33+00:00",
    "summary": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！！"
  },
  {
    "id": "bvid:BV1Vd8i6iEjd",
    "domain": "AI",
    "title": "AI办公实战课，AI助力工作学习效率提升N倍--从提示词、写作到数据分析与 AI 绘画，一课打通",
    "url": "http://www.bilibili.com/video/av117132901815801",
    "source": "1620谷爱凌",
    "platform": "bilibili",
    "points": 21833,
    "published_at": "2026-08-21T10:04:22+00:00",
    "summary": "AI办公实战课，AI助力工作学习效率提升N倍--从提示词、写作到数据分析与 AI 绘画，一课打通"
  },
  {
    "id": "bvid:BV1ovuC66EuG",
    "domain": "AI",
    "title": "老 k 带你手搓 AI 交易智能体",
    "url": "http://www.bilibili.com/video/av117080372351441",
    "source": "老K聊交易系统",
    "platform": "bilibili",
    "points": 21455,
    "published_at": "2026-08-12T03:43:43+00:00",
    "summary": "这是一套使用 Codex开发 AI 交易智能体的系列课程，内容包括：智能体功能介绍到软件安装配置，再到开发自动化交易工具，策略优化与训练，实现交易 skill 稳定自动运行。\n课程资料包下载：www.jujijiaoyi.com"
  },
  {
    "id": "bvid:BV11aYs6PE2p",
    "domain": "AI",
    "title": "AI Agent接入Photoshop：MCP 实现自然语言修图",
    "url": "http://www.bilibili.com/video/av117239051323475",
    "source": "W不懂跨境",
    "platform": "bilibili",
    "points": 19717,
    "published_at": "2026-09-09T03:54:24+00:00",
    "summary": "本期教程介绍 Photoshop MCP 的安装与配置，并演示如何将 AI Agent 接入 Photoshop，通过 MCP 调用 Photoshop 工具，实现自然语言控制与自动修图。\n\n最大的特点，也是大家都关心的问题：\n1、整个过程不需要Adobe Developer 账号。\n2、不需要购买额外的 AI 服务。\n3、不要求 Photoshop 必须为正版\n4、支持所有的 Photoshop"
  },
  {
    "id": "bvid:BV1Yhb66LEaF",
    "domain": "AI",
    "title": "3分钟，教你什么是vibe coding",
    "url": "http://www.bilibili.com/video/av117115000524101",
    "source": "开pro",
    "platform": "bilibili",
    "points": 19358,
    "published_at": "2026-08-18T06:12:25+00:00",
    "summary": ""
  },
  {
    "id": "hn:50787332",
    "domain": "AI 算力 / 半导体",
    "title": "Lutnick Meddled in Nvidia Probes So Much That His Deputies Went to FBI",
    "url": "https://newrepublic.com/post/218584/lutnick-intefered-nvidia-probes-deputies-fbi",
    "source": "cdrnsf",
    "platform": "hackernews",
    "points": 768,
    "published_at": "2026-12-06T20:21:36+00:00",
    "summary": ""
  },
  {
    "id": "hn:50730556",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia partners with SpaceX to launch datacenters into space",
    "url": "https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880",
    "source": "jonbaer",
    "platform": "hackernews",
    "points": 571,
    "published_at": "2026-12-02T15:41:51+00:00",
    "summary": ""
  },
  {
    "id": "hn:50767641",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Delays Quarterly Report Due to Material Weaknesses in Internal Controls",
    "url": "https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645",
    "source": "recsv-heredoc",
    "platform": "hackernews",
    "points": 217,
    "published_at": "2026-12-04T22:12:40+00:00",
    "summary": ""
  },
  {
    "id": "hn:50831621",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Just Issued a Slew of New Warnings About Problems with Its Business",
    "url": "https://techcrunch.com/2026/12/09/nvidia-just-issued-a-slew-of-new-warnings-about-problems-with-its-business/",
    "source": "odig",
    "platform": "hackernews",
    "points": 161,
    "published_at": "2026-12-10T00:38:34+00:00",
    "summary": ""
  },
  {
    "id": "hn:50731700",
    "domain": "AI 算力 / 半导体",
    "title": "Lawmakers describe 'willful blindness' by Nvidia's Huang about national security",
    "url": "https://www.npr.org/2026/12/01/nx-s1-6059384/congress-nvidia-jensen-huang-hearings",
    "source": "blinding-streak",
    "platform": "hackernews",
    "points": 157,
    "published_at": "2026-12-02T16:47:26+00:00",
    "summary": ""
  },
  {
    "id": "hn:50823054",
    "domain": "AI 算力 / 半导体",
    "title": "Americans sour on Nvidia CEO Huang, skeptical of AI, Reuters/Ipsos poll finds",
    "url": "https://www.reuters.com/world/americans-sour-nvidia-ceo-huang-skeptical-ai-reutersipsos-poll-finds-2026-12-09/",
    "source": "gwu78",
    "platform": "hackernews",
    "points": 120,
    "published_at": "2026-12-09T14:33:33+00:00",
    "summary": ""
  },
  {
    "id": "hn:50807583",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia legal chief distances himself from customer vetting over smuggling",
    "url": "https://www.ft.com/content/6be18d8a-aa05-40f9-9189-b0620d50e2af",
    "source": "gwu78",
    "platform": "hackernews",
    "points": 97,
    "published_at": "2026-12-08T12:56:20+00:00",
    "summary": ""
  },
  {
    "id": "hn:50829695",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia 10Q",
    "url": "https://www.sec.gov/edgar/browse/?CIK=1045810",
    "source": "irthomasthomas",
    "platform": "hackernews",
    "points": 89,
    "published_at": "2026-12-09T22:07:02+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.eetimes.com/power-integrations-launches-railway-grade-gate-driver-for-high-voltage-igbts/",
    "domain": "AI 算力 / 半导体",
    "title": "Power Integrations Launches Railway-Grade Gate Driver for High-Voltage IGBTs",
    "url": "https://www.eetimes.com/power-integrations-launches-railway-grade-gate-driver-for-high-voltage-igbts/",
    "source": "Yashasvini Razdan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T18:17:38+00:00",
    "summary": "Power Integrations’ railway-grade 1SP0330V2M1R gate driver targets 4.5/6.5-kV IGBTs with plug-and-play reliability. The post Power Integrations Launches Railway-Grade Gate Driver for High-Voltage IGBT"
  },
  {
    "id": "rss:https://www.eetimes.com/research-on-the-huaqiangbei-shanzhai-knockoff-mobile-phone/",
    "domain": "AI 算力 / 半导体",
    "title": "Research on the “Huaqiangbei Shanzhai (knockoff) Mobile Phone”",
    "url": "https://www.eetimes.com/research-on-the-huaqiangbei-shanzhai-knockoff-mobile-phone/",
    "source": "Smith Song",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T14:28:33+00:00",
    "summary": "A study of Huaqiangbei’s shanzhai mobile phone industry, tracing its origins, business ecosystem, global reach and impact on China’s electronics sector. The post Research on the &#8220;Huaqiangbei Sha"
  },
  {
    "id": "rss:https://www.eetimes.com/designing-whats-next-breaking-down-silos-for-the-future-of-3d-ic/",
    "domain": "AI 算力 / 半导体",
    "title": "Designing What’s Next: Breaking Down Silos for the Future of 3D IC",
    "url": "https://www.eetimes.com/designing-whats-next-breaking-down-silos-for-the-future-of-3d-ic/",
    "source": "Siemens",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T14:18:52+00:00",
    "summary": "Join this webinar as our expert explores how 3D IC design is evolving toward a more connected, system-level approach. The post Designing What’s Next: Breaking Down Silos for the Future of 3D IC appear"
  },
  {
    "id": "rss:https://www.eetimes.com/the-24-month-vehicle-rethinking-automotive-development/",
    "domain": "AI 算力 / 半导体",
    "title": "The 24-Month Vehicle: Rethinking Automotive Development",
    "url": "https://www.eetimes.com/the-24-month-vehicle-rethinking-automotive-development/",
    "source": "Hanno Wolff, Executive Director - Head of Business Development Automotive, Synopsys",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T14:00:00+00:00",
    "summary": "Discover why automakers are rethinking vehicle development and how virtual-first engineering can accelerate innovation, integration, and time to market. The post The 24-Month Vehicle: Rethinking Autom"
  },
  {
    "id": "rss:https://www.eetimes.com/eu-chips-act-2-0-targets-demand-and-supply-chain-gaps/",
    "domain": "AI 算力 / 半导体",
    "title": "EU Chips Act 2.0 Targets Demand and Supply Chain Gaps",
    "url": "https://www.eetimes.com/eu-chips-act-2-0-targets-demand-and-supply-chain-gaps/",
    "source": "Pablo Valerio",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T13:24:38+00:00",
    "summary": "As AI shakes up global chip demand, Brussels seeks to address six key industrial gaps while aligning new funding with the 2028 to 2034 EU budget. The post EU Chips Act 2.0 Targets Demand and Supply Ch"
  },
  {
    "id": "rss:https://www.eetimes.com/south-hollands-quantum-ambition-give-the-science-room-to-grow/",
    "domain": "AI 算力 / 半导体",
    "title": "South Holland’s Quantum Ambition: Give the Science Room to Grow",
    "url": "https://www.eetimes.com/south-hollands-quantum-ambition-give-the-science-room-to-grow/",
    "source": "Pat Brans",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T09:39:01+00:00",
    "summary": "Talent, capital, and shared infrastructure underpin a regional effort to turn quantum research into an industry that matters to the Netherlands and Europe. The post South Holland’s Quantum Ambition: G"
  },
  {
    "id": "rss:https://www.eetimes.com/pcim-asia-new-delhi-ai-data-centers-drive-changes-in-power-electronics-design/",
    "domain": "AI 算力 / 半导体",
    "title": "PCIM Asia New Delhi: AI Data Centers Drive Changes in Power Electronics Design",
    "url": "https://www.eetimes.com/pcim-asia-new-delhi-ai-data-centers-drive-changes-in-power-electronics-design/",
    "source": "Yashasvini Razdan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T23:00:00+00:00",
    "summary": "AI data centers are pushing SiC, GaN, and 800 V architectures into India’s power electronics race. The post PCIM Asia New Delhi: AI Data Centers Drive Changes in Power Electronics Design appeared firs"
  },
  {
    "id": "rss:https://www.eetimes.com/vision-and-connectivity-for-autonomous-agricultural-machinery/",
    "domain": "AI 算力 / 半导体",
    "title": "Vision and Connectivity for Autonomous Agricultural Machinery",
    "url": "https://www.eetimes.com/vision-and-connectivity-for-autonomous-agricultural-machinery/",
    "source": "Analog Devices",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T15:00:00+00:00",
    "summary": "Autonomous farm machinery depends on cameras, but long cable runs, harsh field conditions and tight latency limits make reliable video transport difficult. This paper explains how Analog Devices&#8217"
  },
  {
    "id": "rss:https://www.eetimes.com/ces-2027-emass-shows-always-on-edge-ai-for-battery-powered-devices/",
    "domain": "AI 算力 / 半导体",
    "title": "CES 2027: EMASS Shows Always-On Edge AI for Battery-Powered Devices",
    "url": "https://www.eetimes.com/ces-2027-emass-shows-always-on-edge-ai-for-battery-powered-devices/",
    "source": "Scott Smyser, Vice President of Sales and Marketing, EMASS",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T14:00:00+00:00",
    "summary": "Battery-powered devices are now expected to see, hear, and sense their surroundings all the time. Smart glasses should respond to a spoken command, a door lock should notice someone approaching, an as"
  },
  {
    "id": "rss:https://www.eetimes.com/arm-challenges-x86-cpu-dominance-in-the-agentic-ai-era/",
    "domain": "AI 算力 / 半导体",
    "title": "Arm Challenges x86’s CPU Dominance in the Agentic AI Era",
    "url": "https://www.eetimes.com/arm-challenges-x86-cpu-dominance-in-the-agentic-ai-era/",
    "source": "Prakash Sangam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T13:47:25+00:00",
    "summary": "Agentic AI is reviving CPU demand in data centers, giving Arm new opportunities to challenge x86 through power efficiency and licensing flexibility. The post Arm Challenges x86’s CPU Dominance in the "
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/the-cxl-state-of-play-in-2026-ddr4-returns-to-servers-no-certified-switches-yet-and-memory-pooling-limited-to-one-confirmed-deployment",
    "domain": "AI 算力 / 半导体",
    "title": "The state of CXL in 2026: What’s in production, and what isn’t",
    "url": "https://www.tomshardware.com/pc-components/dram/the-cxl-state-of-play-in-2026-ddr4-returns-to-servers-no-certified-switches-yet-and-memory-pooling-limited-to-one-confirmed-deployment",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T22:11:52+00:00",
    "summary": "CXL memory expansion is in production at Meta and in preview at Microsoft, while Alibaba Cloud’s pooled memory is in limited release."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/superheat-touts-prototype-ai-server-that-creates-home-hot-water-by-generating-inference-tokens-with-two-rtx-4090s-subscribers-pay-usd799-monthly-fee-offset-by-selling-tokens-through-companys-software-platform",
    "domain": "AI 算力 / 半导体",
    "title": "Superheat touts prototype AI server that creates home hot water by generating inference tokens with two RTX 4090s",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/superheat-touts-prototype-ai-server-that-creates-home-hot-water-by-generating-inference-tokens-with-two-rtx-4090s-subscribers-pay-usd799-monthly-fee-offset-by-selling-tokens-through-companys-software-platform",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T20:03:56+00:00",
    "summary": "Superheat's I2C appliance uses waste heat generated from AI inference on two RTX 4090s to help create hot water for your home."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-agents-at-anthropic-now-outnumber-employees-8-to-1-companys-43-000-agent-workforce-finishes-multi-year-projects-in-months-and-generates-99-percent-of-internal-messages",
    "domain": "AI 算力 / 半导体",
    "title": "AI agents at Anthropic now outnumber employees 8 to 1",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-agents-at-anthropic-now-outnumber-employees-8-to-1-companys-43-000-agent-workforce-finishes-multi-year-projects-in-months-and-generates-99-percent-of-internal-messages",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T17:05:00+00:00",
    "summary": "Improvements in AI performance and a new understanding of how AI agents work in groups have greatly improved the speed and accuracy of Anthropic's internal agent workforce, which now dominates the com"
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/docking-stations-hubs/baseus-spacemate-rd1-plus-14-port-usb-c-dock-review",
    "domain": "AI 算力 / 半导体",
    "title": "Baseus Spacemate RD1 Plus 14-port USB-C dock review: Sleek design with dual HDMI ports, GbE, and a 1.5-inch status screen",
    "url": "https://www.tomshardware.com/peripherals/docking-stations-hubs/baseus-spacemate-rd1-plus-14-port-usb-c-dock-review",
    "source": "Brandon Hill",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T16:00:00+00:00",
    "summary": "The Spacemate RD1 Plus impresses with a solid design and a wealth of ports, including two HDMI ports."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/us-nuclear-weapons-lab-is-using-china-made-bambu-lab-3d-printers-ahead-of-pentagon-ban-raises-questions-about-3d-printer-maker-bambu-lab-at-los-alamos-ahead-of-pentagon-ban-dod-also-sought-75-chinese-3d-printers-in-september",
    "domain": "AI 算力 / 半导体",
    "title": "US nuclear weapons lab is using China-made Bambu Lab 3D printers ahead of Pentagon ban",
    "url": "https://www.tomshardware.com/3d-printing/us-nuclear-weapons-lab-is-using-china-made-bambu-lab-3d-printers-ahead-of-pentagon-ban-raises-questions-about-3d-printer-maker-bambu-lab-at-los-alamos-ahead-of-pentagon-ban-dod-also-sought-75-chinese-3d-printers-in-september",
    "source": "Denise Bertacchi",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T15:35:00+00:00",
    "summary": "A report from Fox News has put a spotlight on the use of Bambu Lab 3D printers inside “important research institutions” as the deadline looms for a Pentagon ban on Chinese-made tech."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/hobbyist-cracks-predicting-russian-cold-war-era-doomsday-radio-using-ai-llms-absorbed-3-759-logged-messages-and-1986-soviet-manual-but-message-meanings-remain-obscured",
    "domain": "AI 算力 / 半导体",
    "title": "Hobbyist cracks predicting Russian Cold War-era Doomsday Radio using AI",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/hobbyist-cracks-predicting-russian-cold-war-era-doomsday-radio-using-ai-llms-absorbed-3-759-logged-messages-and-1986-soviet-manual-but-message-meanings-remain-obscured",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T15:03:14+00:00",
    "summary": "A defense tech expert used AI to predict messages broadcast by mysterious Russian radio station UVB-76, also sometimes called the 'Doomsday Radio.'"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/big-tech/nvidia-decides-that-now-is-a-good-time-to-teach-us-how-to-pronounce-its-name-then-doubles-down-with-something-even-worse",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia posts ‘en-VID-ee-uh’ pronunciation lesson after brutal grillings on Capitol Hill",
    "url": "https://www.tomshardware.com/tech-industry/big-tech/nvidia-decides-that-now-is-a-good-time-to-teach-us-how-to-pronounce-its-name-then-doubles-down-with-something-even-worse",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T14:11:16+00:00",
    "summary": "Nvidia decided to settle a debate about how to pronounce not just the company name, but also a controversial product name."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/epic-games-coo-blasted-after-claiming-ai-could-build-a-gta-vi-scale-game-in-a-few-months-says-he-plans-to-hone-the-fun-of-award-winning-game-using-ai-agents-and-hardware",
    "domain": "AI 算力 / 半导体",
    "title": "Epic Games COO blasted after claiming AI could build a GTA VI-scale game in ‘a few months’",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/epic-games-coo-blasted-after-claiming-ai-could-build-a-gta-vi-scale-game-in-a-few-months-says-he-plans-to-hone-the-fun-of-award-winning-game-using-ai-agents-and-hardware",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T13:54:37+00:00",
    "summary": "Daniel Vogel says that OpenAI's Astra 6.3 is powerful enough to outpace Rockstar and build a game at the scale of GTA VI in just a few months."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/googles-antigravity-ai-tool-patched-after-it-was-caught-writing-287gb-to-an-ssd-in-3-5-hours-ate-20-percent-of-a-drives-lifespan-excessive-writes-and-rewrites-attributed-to-background-task-tracking",
    "domain": "AI 算力 / 半导体",
    "title": "Google’s Antigravity AI tool patched after it was caught writing 287GB to an SSD in 3.5 hours, ate 20% of a drive's lifespan",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/googles-antigravity-ai-tool-patched-after-it-was-caught-writing-287gb-to-an-ssd-in-3-5-hours-ate-20-percent-of-a-drives-lifespan-excessive-writes-and-rewrites-attributed-to-background-task-tracking",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T13:26:52+00:00",
    "summary": "Developers found that Google Antigravity can place extreme wear on SSDs during long background tasks on Windows, Linux, and macOS. Google's latest updates to the Antigravity CLI and desktop app attemp"
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/this-retro-games-thea1200-ships-in-nostalgic-chassis-with-25-games-usd189-commodore-amiga-emulator-is-available-now",
    "domain": "AI 算力 / 半导体",
    "title": "This Retro Games TheA1200 ships in nostalgic chassis with 25 games",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/this-retro-games-thea1200-ships-in-nostalgic-chassis-with-25-games-usd189-commodore-amiga-emulator-is-available-now",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T13:15:41+00:00",
    "summary": "Relive the nostalgia of the Amiga with the A1200 from Retro Games Ltd. Available from today."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/rapidus-bets-on-nvidia-powered-digital-twins-to-accelerate-production-amid-2nm-production-delays-virtual-fab-simulations-compress-development-cycles-before-volume-production-begins",
    "domain": "AI 算力 / 半导体",
    "title": "Rapidus bets on Nvidia-powered digital twins to accelerate production amid 2nm production delays",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/rapidus-bets-on-nvidia-powered-digital-twins-to-accelerate-production-amid-2nm-production-delays-virtual-fab-simulations-compress-development-cycles-before-volume-production-begins",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T13:00:00+00:00",
    "summary": "Rapidus enlists Nvidia's Omniverse to accelerate chip production as its 2nm challenges reportedly call it to delay mass production of sophisticated processors."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/windows/microsoft-removes-1980s-era-legacy-bios-support-in-windows-11-27h2-moving-to-uefi-only-to-support-modern-boot-protections",
    "domain": "AI 算力 / 半导体",
    "title": "Microsoft removes 1980's-era legacy BIOS support in Windows 11 27H2",
    "url": "https://www.tomshardware.com/software/windows/microsoft-removes-1980s-era-legacy-bios-support-in-windows-11-27h2-moving-to-uefi-only-to-support-modern-boot-protections",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T12:47:38+00:00",
    "summary": "Microsoft has announced that it is removing legacy BIOS boot support from future versions of Windows."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/windows/microsoft-rewrites-xbox-pc-app-in-rust-cutting-start-up-time-to-1-7-seconds-and-ram-usage-by-up-to-70-percent-experimental-preview-build-now-live-for-xbox-insiders-to-begin-testing",
    "domain": "AI 算力 / 半导体",
    "title": "Microsoft rewrites Xbox PC app in Rust, cutting start-up time to 1.7 seconds and RAM usage by up to 70%",
    "url": "https://www.tomshardware.com/software/windows/microsoft-rewrites-xbox-pc-app-in-rust-cutting-start-up-time-to-1-7-seconds-and-ram-usage-by-up-to-70-percent-experimental-preview-build-now-live-for-xbox-insiders-to-begin-testing",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T12:14:42+00:00",
    "summary": "A new version of the Xbox app for PC, released to Xbox Insider testers, has been rewritten in Rust to reportedly improve memory usage by up to 70%."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/nvidia-suspends-china-shipments-of-ai-chips-permitted-under-us-export-rules-cancels-planned-rtx-pro-5500-servers-move-comes-amid-heightened-scrutiny-on-firms-china-business",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia suspends China shipments of AI chips permitted under US export rules, cancels planned RTX Pro 5500 servers",
    "url": "https://www.tomshardware.com/tech-industry/policy/nvidia-suspends-china-shipments-of-ai-chips-permitted-under-us-export-rules-cancels-planned-rtx-pro-5500-servers-move-comes-amid-heightened-scrutiny-on-firms-china-business",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T11:55:26+00:00",
    "summary": "Shipments of L20, RTX Pro 5000, and the RTX Pro 6000D to China were quietly halted with no announcement from the company, while it also told clients that it was canceling its planned RTX Pro 5500 serv"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/samsung-reportedly-fast-tracks-48gb-hbm4e-to-march-2027-second-straight-head-start-over-sk-hynix-despite-nvidias-reported-rubin-ultra-cuts",
    "domain": "AI 算力 / 半导体",
    "title": "Samsung reportedly fast-tracks 48GB HBM4E to March 2027",
    "url": "https://www.tomshardware.com/pc-components/dram/samsung-reportedly-fast-tracks-48gb-hbm4e-to-march-2027-second-straight-head-start-over-sk-hynix-despite-nvidias-reported-rubin-ultra-cuts",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T11:35:00+00:00",
    "summary": "Samsung has reportedly moved HBM4E mass production up to March 2027, about three months earlier than it planned."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/elgatos-stream-deck-xl-is-a-great-holiday-gift-with-usd50-off-this-32-key-lcd-macro-pad-is-now-only-usd199",
    "domain": "AI 算力 / 半导体",
    "title": "Elgato's Stream Deck XL is a great holiday gift with $50 off",
    "url": "https://www.tomshardware.com/peripherals/elgatos-stream-deck-xl-is-a-great-holiday-gift-with-usd50-off-this-32-key-lcd-macro-pad-is-now-only-usd199",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T11:19:00+00:00",
    "summary": "Elgato's Stream Deck is enjoying a $50 discount at B&amp;H Photo. Pick up the Stream Deck XL for the holidays for only $199."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/deepseek-trained-its-newest-v4-1-flash-on-huaweis-ascend-950dt-alongside-nvidia-gpus-in-its-own-tests-the-model-now-writes-ascend-kernels-that-run-about-3-57x-faster-than-its-predecessor",
    "domain": "AI 算力 / 半导体",
    "title": "China's DeepSeek trained its newest AI on Huawei’s Ascend 950DT alongside Nvidia GPUs",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/deepseek-trained-its-newest-v4-1-flash-on-huaweis-ascend-950dt-alongside-nvidia-gpus-in-its-own-tests-the-model-now-writes-ascend-kernels-that-run-about-3-57x-faster-than-its-predecessor",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T11:05:00+00:00",
    "summary": "DeepSeek says V4.1-Flash-1214 was jointly trained on Nvidia and Huawei Ascend 950DT GPUs and adds computer use at the same price."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/save-almost-usd400-on-this-1440p-gaming-pc-with-an-rtx-5060-ti-16gb-and-32gb-ddr5-liquid-cooled-abs-machine-ships-with-an-exclusive-intel-cpu-and-a-1tb-ssd-for-usd1-804",
    "domain": "AI 算力 / 半导体",
    "title": "Save almost $400 on this 1440p gaming PC with an RTX 5060 Ti 16GB and 32GB DDR5",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/save-almost-usd400-on-this-1440p-gaming-pc-with-an-rtx-5060-ti-16gb-and-32gb-ddr5-liquid-cooled-abs-machine-ships-with-an-exclusive-intel-cpu-and-a-1tb-ssd-for-usd1-804",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T10:53:03+00:00",
    "summary": "You can save $395 on this ABS gaming PC with a 20-core Intel CPU, an Nvidia GeForce RTX 5060 Ti 16GB, a 1TB SSD, and 32GB of DDR5 RAM, now only $1,804.99."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/indiana-school-district-closes-for-two-days-after-cyberattack-knocks-out-heating-and-wi-fi-and-another-school-followed-shortly-after",
    "domain": "AI 算力 / 半导体",
    "title": "Indiana school district closes for two days after cyberattack knocks out heating and Wi-Fi",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/indiana-school-district-closes-for-two-days-after-cyberattack-knocks-out-heating-and-wi-fi-and-another-school-followed-shortly-after",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T10:35:00+00:00",
    "summary": "Another southern Indiana school suffered from a similar problem shortly after."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/14-year-old-ocz-vertex-3-ssd-still-reports-100-percent-health-after-33-3tb-of-data-written-25nm-mlc-flash-has-used-less-than-5-percent-of-its-rated-endurance",
    "domain": "AI 算力 / 半导体",
    "title": "14-year-old OCZ Vertex 3 SSD still reports 100% health after 33.3TB of data written",
    "url": "https://www.tomshardware.com/pc-components/ssds/14-year-old-ocz-vertex-3-ssd-still-reports-100-percent-health-after-33-3tb-of-data-written-25nm-mlc-flash-has-used-less-than-5-percent-of-its-rated-endurance",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T10:05:00+00:00",
    "summary": "After 14 years and 33TB of written data, a vintage OCZ Vertex 3 240GB SSD still shows 100% health in CrystalDiskInfo, long after OCZ went bankrupt."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cpus/intel-nova-lake-cpus-unlock-native-ddr5-8000-your-ram-could-cost-more-than-the-cpu",
    "domain": "AI 算力 / 半导体",
    "title": "Intel Nova Lake CPUs unlock native DDR5-8000, but 32GB kits start at $710",
    "url": "https://www.tomshardware.com/pc-components/cpus/intel-nova-lake-cpus-unlock-native-ddr5-8000-your-ram-could-cost-more-than-the-cpu",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T20:00:00+00:00",
    "summary": "Leaked motherboard diagram suggests next-generation Intel Nova Lake desktop processors will natively support DDR5-8000, meaning memory could easily cost more than the flagship SKU."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/bipartisan-safe-and-trace-bills-target-ai-with-strict-developer-liability-proposals-would-let-the-us-block-open-weight-downloads-and-force-bank-style-id-checks-on-huggingface",
    "domain": "AI 算力 / 半导体",
    "title": "Bipartisan SAFE and TRACE bills target AI with strict developer liability",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/bipartisan-safe-and-trace-bills-target-ai-with-strict-developer-liability-proposals-would-let-the-us-block-open-weight-downloads-and-force-bank-style-id-checks-on-huggingface",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T18:23:09+00:00",
    "summary": "The pair of U.S. bipartisan bills, SAFE AI and TRACE Acts, both seek to begin tighter regulation over AI models in the nation, with controversial proposals in tow."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/console-gaming/modder-runs-a-ps2-emulator-inside-gta-6s-in-game-console-gta-vice-city-stories-is-among-the-games-you-can-play-on-jasons-tv",
    "domain": "AI 算力 / 半导体",
    "title": "Modder builds functioning PS2 emulator inside GTA 6's in-game console",
    "url": "https://www.tomshardware.com/video-games/console-gaming/modder-runs-a-ps2-emulator-inside-gta-6s-in-game-console-gta-vice-city-stories-is-among-the-games-you-can-play-on-jasons-tv",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T16:55:07+00:00",
    "summary": "The mod lets you play various PS2 games without ever exiting GTA 6."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/tsmc-targets-830x-ai-memory-bandwidth-leap-by-2029-with-3d-stacked-sram-cowos-roadmap-scales-to-24-hbm5e-stacks-on-massive-interposers-over-12-000-mm2",
    "domain": "AI 算力 / 半导体",
    "title": "TSMC targets 830x AI memory bandwidth leap by 2029 with 3D-stacked SRAM",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/tsmc-targets-830x-ai-memory-bandwidth-leap-by-2029-with-3d-stacked-sram-cowos-roadmap-scales-to-24-hbm5e-stacks-on-massive-interposers-over-12-000-mm2",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T15:37:18+00:00",
    "summary": "Larger CoWoS packages, advanced HBM base dies, and vertically integrated memory enable unprecedented bandwidth for future AI accelerators."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/wikipedia-owner-says-hardware-costs-have-tripled-in-one-year-pushing-usd13-million-ai-bots-and-scrapers-are-putting-a-big-strain-on-its-servers",
    "domain": "AI 算力 / 半导体",
    "title": "Wikipedia owner says hardware costs have tripled in one year, pushing $13 million",
    "url": "https://www.tomshardware.com/pc-components/wikipedia-owner-says-hardware-costs-have-tripled-in-one-year-pushing-usd13-million-ai-bots-and-scrapers-are-putting-a-big-strain-on-its-servers",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T14:47:31+00:00",
    "summary": "Wikimedia estimates a tripling in hardware costs due to the AI data center craze."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/3d-scanning/enthusiast-builds-open-source-photogrammetry-3d-scanner-using-lego-and-an-esp32-microcontroller-handles-servo-motors-to-manipulate-subject-automatically-captures-images-on-smartphone-via-bluetooth",
    "domain": "AI 算力 / 半导体",
    "title": "Enthusiast builds open-source photogrammetry 3D scanner using Lego and an ESP32",
    "url": "https://www.tomshardware.com/3d-printing/3d-scanning/enthusiast-builds-open-source-photogrammetry-3d-scanner-using-lego-and-an-esp32-microcontroller-handles-servo-motors-to-manipulate-subject-automatically-captures-images-on-smartphone-via-bluetooth",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T12:50:00+00:00",
    "summary": "This open-source 3D scanner is made of LEGO and affordable electronics to capture 3D objects using photogrammetry."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/sapphire-japan-warns-that-amd-radeon-graphics-card-prices-will-get-another-hike-soon-dont-wait-too-long-recommends-the-firms-social-media-team",
    "domain": "AI 算力 / 半导体",
    "title": "Sapphire Japan warns that AMD Radeon graphics card prices will get another hike soon",
    "url": "https://www.tomshardware.com/pc-components/gpus/sapphire-japan-warns-that-amd-radeon-graphics-card-prices-will-get-another-hike-soon-dont-wait-too-long-recommends-the-firms-social-media-team",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T12:26:39+00:00",
    "summary": "Sapphire Japan has dropped a heavy hint to suggest that its Radeon graphics card prices are set to rise again soon."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-ceo-dario-amodei-says-the-risk-of-human-extinction-from-ai-is-actually-much-lower-than-10-percent-but-warns-ai-is-still-unpredictable-claims-rival-tech-leaders-treat-safety-like-a-simple-bug-to-fix-and-calls-for-regulatory-speed-limit",
    "domain": "AI 算力 / 半导体",
    "title": "Anthropic CEO Dario Amodei says the risk of human extinction from AI is actually ‘much lower’ than 10%, but warns AI is still unpredictable",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-ceo-dario-amodei-says-the-risk-of-human-extinction-from-ai-is-actually-much-lower-than-10-percent-but-warns-ai-is-still-unpredictable-claims-rival-tech-leaders-treat-safety-like-a-simple-bug-to-fix-and-calls-for-regulatory-speed-limit",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T12:18:07+00:00",
    "summary": "In an interview with CBS' 60 Minutes program, Anthropic CEO Dario Amodei shared his belief that AI has a \"much lower\" than 10% chance of eliminating the human race, but that government regulation need"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ddr5/corsair-accidentally-sends-customer-usd658-worth-of-ram-instead-of-usd50-light-enhancement-kit-pc-builder-bought-dummy-rgb-lighting-to-spice-up-rig-hits-the-jackpot",
    "domain": "AI 算力 / 半导体",
    "title": "Corsair accidentally sends customer $658 worth of RAM instead of $50 light enhancement kit",
    "url": "https://www.tomshardware.com/pc-components/ddr5/corsair-accidentally-sends-customer-usd658-worth-of-ram-instead-of-usd50-light-enhancement-kit-pc-builder-bought-dummy-rgb-lighting-to-spice-up-rig-hits-the-jackpot",
    "source": "Joel Loynds",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T11:45:47+00:00",
    "summary": "A Reddit user originally ordered $50 of RGB lights for RAM slots from Corsair, but got the real deal instead as RAM prices stay ludicrous"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/u-s-imposes-worldwide-export-curbs-on-backside-power-delivery-eda-tools-and-process-node-recipes-rules-hit-intels-overseas-fabs-and-tsmc-a16-customers",
    "domain": "AI 算力 / 半导体",
    "title": "U.S. imposes worldwide export curbs on backside power delivery EDA tools and process node recipes",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/u-s-imposes-worldwide-export-curbs-on-backside-power-delivery-eda-tools-and-process-node-recipes-rules-hit-intels-overseas-fabs-and-tsmc-a16-customers",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T11:35:00+00:00",
    "summary": "U.S. introduces worldwide export controls on EDA tools that are used to design backside power delivery networks, process recipes."
  },
  {
    "id": "hn:50848000",
    "domain": "AI 算力 / 半导体",
    "title": "Inside Nvidia and Microsoft's fight against open-weight AI rules",
    "url": "https://www.politico.com/news/2026/12/10/nvidia-microsoft-tech-execs-against-new-ai-rules-01203888",
    "source": "petethomas",
    "platform": "hackernews",
    "points": 47,
    "published_at": "2026-12-11T03:02:37+00:00",
    "summary": ""
  },
  {
    "id": "hn:50792353",
    "domain": "AI 算力 / 半导体",
    "title": "The Future of Transistor Wires Is the Topological Conductor",
    "url": "https://spectrum.ieee.org/semiconductor-transistor-interconnects-topological-conductors",
    "source": "girish_r",
    "platform": "hackernews",
    "points": 65,
    "published_at": "2026-12-07T07:42:20+00:00",
    "summary": ""
  },
  {
    "id": "hn:50810966",
    "domain": "大厂 AI 动态",
    "title": "Nano Banana 3",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/",
    "source": "ollin",
    "platform": "hackernews",
    "points": 1317,
    "published_at": "2026-12-08T17:03:55+00:00",
    "summary": ""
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
    "id": "hn:50893169",
    "domain": "大厂 AI 动态",
    "title": "Gemini Agent",
    "url": "https://gemini.google/overview/agent/",
    "source": "asdfologist",
    "platform": "hackernews",
    "points": 619,
    "published_at": "2026-12-14T17:12:31+00:00",
    "summary": ""
  },
  {
    "id": "hn:50841026",
    "domain": "大厂 AI 动态",
    "title": "Gemini Transcribe 1",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/",
    "source": "acossta",
    "platform": "hackernews",
    "points": 590,
    "published_at": "2026-12-10T17:17:34+00:00",
    "summary": ""
  },
  {
    "id": "hn:50726701",
    "domain": "大厂 AI 动态",
    "title": "CellGemma – Model built to help accelerate discovery of new cancer therapies",
    "url": "https://deepmind.google/models/gemma/cellgemma/",
    "source": "estebandalelr",
    "platform": "hackernews",
    "points": 583,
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
    "points": 598,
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
    "points": 536,
    "published_at": "2026-11-30T13:00:19+00:00",
    "summary": ""
  },
  {
    "id": "hn:50657265",
    "domain": "大厂 AI 动态",
    "title": "AMD-specific fork of llama.cpp",
    "url": "https://devnull.land/amd-specific-llama-cpp",
    "source": "julianlam",
    "platform": "hackernews",
    "points": 452,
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
    "id": "hn:50838361",
    "domain": "大厂 AI 动态",
    "title": "AlphaFold Kinome: Mapping the internal wiring of the cell",
    "url": "https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/",
    "source": "acossta",
    "platform": "hackernews",
    "points": 322,
    "published_at": "2026-12-10T14:04:16+00:00",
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
    "id": "hn:50707490",
    "domain": "大厂 AI 动态",
    "title": "Homomorphic encrypted Llama 3.1 8B at 1.7 tokens per second",
    "url": "https://bel.belfortlabs.com/",
    "source": "solyin",
    "platform": "hackernews",
    "points": 265,
    "published_at": "2026-11-30T22:27:19+00:00",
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
    "id": "hn:50731215",
    "domain": "大厂 AI 动态",
    "title": "Finding faster quantum algorithms with agents and formal verification",
    "url": "https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/",
    "source": "rbanffy",
    "platform": "hackernews",
    "points": 142,
    "published_at": "2026-12-02T16:20:23+00:00",
    "summary": ""
  },
  {
    "id": "hn:50908817",
    "domain": "大厂 AI 动态",
    "title": "Lyria 4: Evolving music generation into co-production",
    "url": "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/",
    "source": "aanet",
    "platform": "hackernews",
    "points": 60,
    "published_at": "2026-12-15T18:36:08+00:00",
    "summary": ""
  },
  {
    "id": "hn:50732125",
    "domain": "大厂 AI 动态",
    "title": "Gemini 4 Live and Gemini 4 Live Translate",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/",
    "source": "meetpateltech",
    "platform": "hackernews",
    "points": 134,
    "published_at": "2026-12-02T17:13:01+00:00",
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
    "id": "hn:50785466",
    "domain": "大厂 AI 动态",
    "title": "Mid-conversation system instructions in the Gemini API",
    "url": "https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/",
    "source": "gmays",
    "platform": "hackernews",
    "points": 99,
    "published_at": "2026-12-06T17:08:35+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1057060/google-gemini-mac-computer-use-free",
    "domain": "大厂 AI 动态",
    "title": "Gemini’s computer use is now free on Mac",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1057060/google-gemini-mac-computer-use-free",
    "source": "Stevie Bonifield",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T21:45:14+00:00",
    "summary": "Google says you can have Gemini handle tedious or repetitive tasks on your desktop now that computer use is available for free in the macOS Gemini app. It works in a background window, with a live pre"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1056950/nyt-google-ai-licensing-deal",
    "domain": "大厂 AI 动态",
    "title": "The New York Times reaches AI licensing deal with Google",
    "url": "https://www.theverge.com/tech/1056950/nyt-google-ai-licensing-deal",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T21:09:49+00:00",
    "summary": "The New York Times has struck an AI content licensing deal with Google, the publisher announced on Tuesday. Under the multiyear agreement, Google can train its AI models on the NYT's articles, as well"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1056431/skylight-digital-calendar-15-inch-max-holiday-2026-sale-deal",
    "domain": "大厂 AI 动态",
    "title": "Skylight’s latest smart calendars have returned to their best price of the year",
    "url": "https://www.theverge.com/gadgets/1056431/skylight-digital-calendar-15-inch-max-holiday-2026-sale-deal",
    "source": "Sheena Vasani",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T20:30:00+00:00",
    "summary": "Whether you&#8217;re looking for a practical last-minute gift or hoping to bring a little more order to your own life in 2027, the Skylight Calendar 2 could come in handy. Fortunately, the 15-inch mod"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1056874/grand-theft-auto-vi-6-gta-playstation-5-ps5-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "Grand Theft Auto VI on PS5 is discounted for the first time",
    "url": "https://www.theverge.com/gadgets/1056874/grand-theft-auto-vi-6-gta-playstation-5-ps5-deal-sale",
    "source": "Cameron Faulkner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T19:33:05+00:00",
    "summary": "Own a PlayStation 5 but somehow don’t already have a copy of Grand Theft Auto VI? I know the spot on the venn diagram — small as it may be — is real, and this Woot deal is for people in that little sl"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1056900/bluesky-post-edit-button",
    "domain": "大厂 AI 动态",
    "title": "Bluesky gets an edit button",
    "url": "https://www.theverge.com/tech/1056900/bluesky-post-edit-button",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T19:15:36+00:00",
    "summary": "Bluesky is now testing a way to edit posts. The feature is available in beta, and you can access it from Settings &#62; Beta features. The edit tool gives you five minutes to edit a post after you pub"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1056533/anker-soundcore-liberty-5-pro-silent-hill-townfall-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "Soundcore’s excellent Liberty 5 Pro are matching their Black Friday low",
    "url": "https://www.theverge.com/gadgets/1056533/anker-soundcore-liberty-5-pro-silent-hill-townfall-deal-sale",
    "source": "Brad Bourque",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T19:04:36+00:00",
    "summary": "If you’re on the hunt for a great set of earbuds that excel at voice calls, the Soundcore Liberty 5 Pro are on sale for $129.99 at Amazon, Best Buy, Walmart, and directly from Anker (with code WS7DV2T"
  },
  {
    "id": "rss:https://www.theverge.com/entertainment/1056025/avenders-doomsday-kai-cenat-content-creators-streamers",
    "domain": "大厂 AI 动态",
    "title": "Of course the Avengers sat down with Kai Cenat",
    "url": "https://www.theverge.com/entertainment/1056025/avenders-doomsday-kai-cenat-content-creators-streamers",
    "source": "Charles Pulliam-Moore",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T19:00:00+00:00",
    "summary": "As common as it has become for people to insist that no one is interested in seeing more Marvel movies, the hype around Avengers: Doomsday has been building up in the days before its debut this Friday"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1056752/metr-ai-conceal-tasks-research",
    "domain": "大厂 AI 动态",
    "title": "AI is getting smarter — and better at hiding what it’s up to",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1056752/metr-ai-conceal-tasks-research",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T19:00:00+00:00",
    "summary": "Recent advancements in AI are making agents not only smarter, but also better at concealing their actions. That's according to a new report from the AI safety research organization METR, which found t"
  },
  {
    "id": "rss:https://www.theverge.com/games/1056824/meta-muse-windows-app",
    "domain": "大厂 AI 动态",
    "title": "Muse AI now has a Windows app",
    "url": "https://www.theverge.com/games/1056824/meta-muse-windows-app",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T18:46:25+00:00",
    "summary": "Meta is now rolling out a Windows app for Muse, its buzzy AI agent, and you can download the app from the Microsoft Store. Meta initially promised in October that the Muse app for Windows was on the w"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1056741/google-lyria-4-ai-music",
    "domain": "大厂 AI 动态",
    "title": "Google’s Lyria 4 lays out a song’s structure before generating it",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1056741/google-lyria-4-ai-music",
    "source": "Stevie Bonifield",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T18:12:17+00:00",
    "summary": "Lyria 4, the latest version of Google's music-making AI, will start with an outline before it generates songs, including \"sections from intro and build-up to verse, chorus, bridge, and outro, alongsid"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/nvidia-is-latest-to-challenge-jev-with-its-first-open-weight-decision-model/",
    "domain": "大厂 AI 动态",
    "title": "Nvidia is latest to challenge Jev with its first open weight decision model",
    "url": "https://techcrunch.com/2026/12/15/nvidia-is-latest-to-challenge-jev-with-its-first-open-weight-decision-model/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T21:34:10+00:00",
    "summary": "While much of the world is still pondering the Nvidia CEO's fall from grace, its employees remain working away, shipping products, including its first decision model."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/",
    "domain": "大厂 AI 动态",
    "title": "A new kind of cyberattack is targeting coding agents",
    "url": "https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/",
    "source": "Russell Brandom",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T20:49:47+00:00",
    "summary": "The virus works by altering a targets’ configuration files, which are read every time an AI agent begins a session."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/will-a-cuter-robot-get-physical-ai-into-homes-faster/",
    "domain": "大厂 AI 动态",
    "title": "Will a cuter robot get physical AI into homes faster?",
    "url": "https://techcrunch.com/2026/12/15/will-a-cuter-robot-get-physical-ai-into-homes-faster/",
    "source": "Tim Fernholz",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T20:28:45+00:00",
    "summary": "Tuesday Labs is betting that a cute and relatable robot will get into homes faster than something that looks like the Terminator."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/ai-agents-are-running-into-a-busywork-problem/",
    "domain": "大厂 AI 动态",
    "title": "AI agents are running into a busywork problem",
    "url": "https://techcrunch.com/2026/12/15/ai-agents-are-running-into-a-busywork-problem/",
    "source": "Russell Brandom",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T19:48:51+00:00",
    "summary": "AI agent swarms have accomplished incredible things, but it can be hard to tell how much they’re actually getting done."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/spotify-expands-audiobook-offerings-with-30-hour-add-on-and-unlimited-listening-catalog/",
    "domain": "大厂 AI 动态",
    "title": "Spotify expands audiobook offerings with 30-hour add-on and unlimited listening catalog",
    "url": "https://techcrunch.com/2026/12/15/spotify-expands-audiobook-offerings-with-30-hour-add-on-and-unlimited-listening-catalog/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T18:55:14+00:00",
    "summary": "The streaming service is also introducing new audiobook subscriptions for families and students as it ramps up its competition with Audible."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/as-stripe-shows-no-signs-of-an-ipo-sequoia-raises-massive-new-stripe-only-fund/",
    "domain": "大厂 AI 动态",
    "title": "As Stripe shows no signs of an IPO, Sequoia raises massive new Stripe-only fund",
    "url": "https://techcrunch.com/2026/12/15/as-stripe-shows-no-signs-of-an-ipo-sequoia-raises-massive-new-stripe-only-fund/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T18:44:04+00:00",
    "summary": "The fund will value Stripe at $159 billion."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/tesla-gets-green-light-to-sell-its-assisted-driving-software-across-the-eu/",
    "domain": "大厂 AI 动态",
    "title": "Tesla gets green light to sell its assisted-driving software across the EU",
    "url": "https://techcrunch.com/2026/12/15/tesla-gets-green-light-to-sell-its-assisted-driving-software-across-the-eu/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T17:25:56+00:00",
    "summary": "The 27-member European Union voted to approve Tesla's advanced driving system, helping Elon Musk possibly achieve one of the goals he needs for his $1 trillion pay package."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/gms-ceo-succession-plans-are-being-shaped-by-ai-autonomy-and-robotics/",
    "domain": "大厂 AI 动态",
    "title": "GM’s CEO succession plans are being shaped by AI, autonomy, and robotics",
    "url": "https://techcrunch.com/2026/12/15/gms-ceo-succession-plans-are-being-shaped-by-ai-autonomy-and-robotics/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T16:50:53+00:00",
    "summary": "Sterling Anderson, a pioneer of the autonomous vehicle industry, has been promoted to president and will report directly to chair and CEO Mary Barra."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/apple-expands-the-app-stores-business-model-by-letting-devs-offer-group-subscriptions/",
    "domain": "大厂 AI 动态",
    "title": "Apple expands the App Store’s business model by letting devs offer group subscriptions",
    "url": "https://techcrunch.com/2026/12/15/apple-expands-the-app-stores-business-model-by-letting-devs-offer-group-subscriptions/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T16:07:47+00:00",
    "summary": "Apple's new Group Purchases could help the company accelerate App Store revenue growth by expanding its reach beyond individual consumers."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/nvidia-reportedly-pauses-ai-chip-shipments-to-china/",
    "domain": "大厂 AI 动态",
    "title": "Nvidia reportedly pauses AI chip shipments to China",
    "url": "https://techcrunch.com/2026/12/15/nvidia-reportedly-pauses-ai-chip-shipments-to-china/",
    "source": "Rebecca Bellan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T15:11:14+00:00",
    "summary": "Nvidia is pausing shipments of several AI chips to China, even though it is technically permitted to sell these chips under current U.S. export-control laws."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/amazon-expands-30-minute-delivery-to-300-cities-and-towns-ahead-of-the-holidays/",
    "domain": "大厂 AI 动态",
    "title": "Amazon expands 30-minute delivery to 300+ cities and towns ahead of the holidays",
    "url": "https://techcrunch.com/2026/12/15/amazon-expands-30-minute-delivery-to-300-cities-and-towns-ahead-of-the-holidays/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T15:02:42+00:00",
    "summary": "The discount for the new convenience option could help Amazon push people to buy or renew their Prime subscriptions, the retailer hopes."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/metlife-confirms-data-breach-after-november-cyberattack/",
    "domain": "大厂 AI 动态",
    "title": "MetLife confirms data breach after November cyberattack",
    "url": "https://techcrunch.com/2026/12/15/metlife-confirms-data-breach-after-november-cyberattack/",
    "source": "Zack Whittaker",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T14:28:43+00:00",
    "summary": "The benefits giant, which has over 100 million customers worldwide, is the latest financial services company to be hacked."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/freebuff-raises-15m-as-it-bets-ads-can-pay-for-free-ai-tools/",
    "domain": "大厂 AI 动态",
    "title": "Freebuff raises $15M as it bets ads can pay for free AI tools",
    "url": "https://techcrunch.com/2026/12/15/freebuff-raises-15m-as-it-bets-ads-can-pay-for-free-ai-tools/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T14:00:00+00:00",
    "summary": "The Y Combinator-backed startup says it has 1 million users and a $7.5 million annual run rate."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/uks-cma-orders-whatsapp-to-allow-other-ai-agents-after-it-blocked-instinct/",
    "domain": "大厂 AI 动态",
    "title": "UK’s CMA orders WhatsApp to allow other AI agents after it blocked Instinct",
    "url": "https://techcrunch.com/2026/12/15/uks-cma-orders-whatsapp-to-allow-other-ai-agents-after-it-blocked-instinct/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T12:41:58+00:00",
    "summary": "CMA said that Meta has to allow rival agents on WhatsApp while its investigation continues."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/claude-now-lets-you-create-widgets-on-ios-and-android/",
    "domain": "大厂 AI 动态",
    "title": "Claude now lets you create widgets on iOS and Android",
    "url": "https://techcrunch.com/2026/12/15/claude-now-lets-you-create-widgets-on-ios-and-android/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T12:24:20+00:00",
    "summary": "The company says users can simply describe the widget to Claude, and it'll put one together for you."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/neuralwatt-says-it-can-double-inference-capacity-without-new-power-plants-heres-how/",
    "domain": "大厂 AI 动态",
    "title": "Neuralwatt says it can double inference capacity without new power plants — here’s how",
    "url": "https://techcrunch.com/2026/12/15/neuralwatt-says-it-can-double-inference-capacity-without-new-power-plants-heres-how/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T12:00:00+00:00",
    "summary": "Neuralwatt has built software that it says can let today's data centers handle twice as much inference without needing additional power."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/shine-fusion-raises-over-300m-for-its-unorthodox-path-to-fusion-power/",
    "domain": "大厂 AI 动态",
    "title": "Shine Fusion raises over $300M for its unorthodox path to fusion power",
    "url": "https://techcrunch.com/2026/12/15/shine-fusion-raises-over-300m-for-its-unorthodox-path-to-fusion-power/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T11:00:00+00:00",
    "summary": "Shine Fusion isn't building a demonstration power plant, and it doesn't plan to anytime soon. But investors like its approach to fusion power anyway."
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
    "id": "hn:50836838",
    "domain": "股票",
    "title": "DeepSeek weighs $250B IPO, filing by February",
    "url": "https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/",
    "source": "ftchd",
    "platform": "hackernews",
    "points": 483,
    "published_at": "2026-12-10T11:40:19+00:00",
    "summary": ""
  },
  {
    "id": "hn:50627836",
    "domain": "股票",
    "title": "Anthropic breaks below $83 IPO price",
    "url": "https://www.bloomberg.com/news/articles/2026-11-24/anthropic-breaks-below-83-ipo-price-in-premarket-trading",
    "source": "Betelbuddy",
    "platform": "hackernews",
    "points": 436,
    "published_at": "2026-11-24T13:23:47+00:00",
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
    "id": "hn:50779630",
    "domain": "股票",
    "title": "Linux 7.3 on a stock 4 MB Macintosh Plus",
    "url": "https://github.com/ActionRetro/nugget-linux",
    "source": "hochmartinez",
    "platform": "hackernews",
    "points": 189,
    "published_at": "2026-12-06T00:37:45+00:00",
    "summary": ""
  },
  {
    "id": "hn:50794338",
    "domain": "股票",
    "title": "Tesla, SpaceX Call Off Merger Talks",
    "url": "https://www.wsj.com/livecoverage/stock-market-today-dow-sp-500-nasdaq-12-07-2026/card/tesla-spacex-call-off-merger-talks-ZLBQIjMhclrcAMynQJPV",
    "source": "berkeleyjunk",
    "platform": "hackernews",
    "points": 170,
    "published_at": "2026-12-07T12:18:03+00:00",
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
    "id": "hn:50628932",
    "domain": "股票",
    "title": "Anthropic is below its IPO price",
    "url": "https://www.msn.com/en-us/money/top-stocks/anthropic-stock-sinks-below-ipo-price-why-that-s-happened-so-fast/ar-AA2i7rqa",
    "source": "novaRom",
    "platform": "hackernews",
    "points": 130,
    "published_at": "2026-11-24T14:41:15+00:00",
    "summary": ""
  },
  {
    "id": "hn:50838201",
    "domain": "股票",
    "title": "House passes bill that would ban lawmakers from buying stocks",
    "url": "https://text.npr.org/nx-s1-6070728",
    "source": "tocs3",
    "platform": "hackernews",
    "points": 75,
    "published_at": "2026-12-10T13:50:06+00:00",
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
    "id": "hn:50785446",
    "domain": "股票",
    "title": "US stock market 23/5 trading begins tonight",
    "url": "https://www.theguardian.com/business/2026/dec/06/wall-street-23-hour-trading-begins",
    "source": "sahilsingla47",
    "platform": "hackernews",
    "points": 53,
    "published_at": "2026-12-06T17:07:41+00:00",
    "summary": ""
  },
  {
    "id": "hn:50786706",
    "domain": "股票",
    "title": "US stock exchanges begin 23/5 trading, moving closer to continuous equity market",
    "url": "https://www.cnbc.com/2026/12/06/nasdaq-nyse-arca-23-5-trading.html",
    "source": "mikhael",
    "platform": "hackernews",
    "points": 51,
    "published_at": "2026-12-06T19:16:58+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.netinterest.co/p/nvidias-unwind",
    "domain": "股票",
    "title": "Nvidia’s Unwind",
    "url": "https://www.netinterest.co/p/nvidias-unwind",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T17:16:04+00:00",
    "summary": "When AI Financing Goes into Reverse"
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
    "id": "hn:50783963",
    "domain": "股票",
    "title": "You can now trade stocks around the clock, 5 days a week. Not many are happy",
    "url": "https://www.npr.org/2026/12/06/nx-s1-6064919/why-23-5-could-redefine-stock-trading-as-we-know-it",
    "source": "blinding-streak",
    "platform": "hackernews",
    "points": 41,
    "published_at": "2026-12-06T14:14:30+00:00",
    "summary": ""
  },
  {
    "id": "hn:50809249",
    "domain": "股票",
    "title": "Trump faced up to $104M in stock losses before reinstating Jensen Huang",
    "url": "https://www.cnbc.com/2026/12/08/trump-nvidia-stock-investments-jensen-huang.html",
    "source": "lilerjee",
    "platform": "hackernews",
    "points": 17,
    "published_at": "2026-12-08T15:03:28+00:00",
    "summary": ""
  },
  {
    "id": "hn:50832994",
    "domain": "股票",
    "title": "House passes bill to curb stock trading by government officials",
    "url": "https://abcnews.com/Business/wireStory/house-passes-bill-curb-stock-trading-government-officials-138802825",
    "source": "nreece",
    "platform": "hackernews",
    "points": 15,
    "published_at": "2026-12-10T03:10:37+00:00",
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
    "id": "hn:50635706",
    "domain": "股票",
    "title": "Anthropic CEO Dario Amodei and Sister Daniela Sold $561M in Stock During IPO",
    "url": "https://www.forbes.com/sites/siladityaray/2026/11/24/anthropic-ceo-dario-amodei-sold-280-million-in-shares-as-part-of-record-ipo/",
    "source": "Betelbuddy",
    "platform": "hackernews",
    "points": 52,
    "published_at": "2026-11-24T22:27:19+00:00",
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
    "id": "hn:50770557",
    "domain": "股票",
    "title": "Bitcoin Plunges on Fears of A.I. Attacks on Foundations of Encryption",
    "url": "https://www.nytimes.com/2026/12/03/business/bitcoin-price-crypto-stocks-crash.html",
    "source": "jonbaer",
    "platform": "hackernews",
    "points": 17,
    "published_at": "2026-12-05T05:18:06+00:00",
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
    "id": "hn:50833479",
    "domain": "金融",
    "title": "A bill to provide for federal oversight of frontier AI [pdf]",
    "url": "https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf",
    "source": "freakynit",
    "platform": "hackernews",
    "points": 448,
    "published_at": "2026-12-10T04:24:35+00:00",
    "summary": ""
  },
  {
    "id": "hn:50897197",
    "domain": "金融",
    "title": "Unauthorized access to the information system of France's Ministry of Finance",
    "url": "https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/",
    "source": "LelouBil",
    "platform": "hackernews",
    "points": 306,
    "published_at": "2026-12-14T21:12:33+00:00",
    "summary": ""
  },
  {
    "id": "hn:50794287",
    "domain": "金融",
    "title": "Tesla and SpaceX end talks over merger",
    "url": "https://www.ft.com/content/28e30186-b30d-43b6-bb07-c03611ba39b2",
    "source": "ViktorRay",
    "platform": "hackernews",
    "points": 374,
    "published_at": "2026-12-07T12:12:10+00:00",
    "summary": ""
  },
  {
    "id": "hn:50690625",
    "domain": "金融",
    "title": "Four federal cases trace $974M in Nvidia chips and servers to China",
    "url": "https://ailately.com/articles/chip-smuggling-route-to-china",
    "source": "ryanedennis",
    "platform": "hackernews",
    "points": 338,
    "published_at": "2026-11-29T18:28:11+00:00",
    "summary": ""
  },
  {
    "id": "hn:50754549",
    "domain": "金融",
    "title": "Personal Finance in Claude",
    "url": "https://claude.com/resources/articles/introducing-personal-finance-in-claude",
    "source": "alwillis",
    "platform": "hackernews",
    "points": 217,
    "published_at": "2026-12-04T00:23:05+00:00",
    "summary": ""
  },
  {
    "id": "hn:50777949",
    "domain": "金融",
    "title": "Brazil Sends Google the Bill for YouTube's Fake AI Doctors",
    "url": "https://latinamericanpost.com/business-and-finance/brazil-sends-google-the-bill-for-youtubes-fake-ai-doctors/",
    "source": "gnabgib",
    "platform": "hackernews",
    "points": 206,
    "published_at": "2026-12-05T21:20:56+00:00",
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
    "id": "hn:50749819",
    "domain": "金融",
    "title": "Goldman Sachs is seeing the first signs of AI taking American jobs",
    "url": "https://finance.yahoo.com/markets/article/goldman-sachs-is-seeing-the-first-signs-of-ai-taking-american-jobs-191438734.html",
    "source": "cybermango",
    "platform": "hackernews",
    "points": 118,
    "published_at": "2026-12-03T17:59:50+00:00",
    "summary": ""
  },
  {
    "id": "hn:50884641",
    "domain": "金融",
    "title": "Bloomberg: The Bitcoin Faithful Are Losing Their Religion and Cashing Out",
    "url": "https://finance.yahoo.com/markets/crypto/articles/bitcoin-faithful-losing-religion-cashing-140000026.html",
    "source": "MilnerRoute",
    "platform": "hackernews",
    "points": 32,
    "published_at": "2026-12-14T03:14:37+00:00",
    "summary": ""
  },
  {
    "id": "hn:50867840",
    "domain": "金融",
    "title": "An offline computer fed through a webcam data diode",
    "url": "https://dataswamp.org/~solene/2026-12-09-offline-computer-data-diode.html",
    "source": "dverlaeckt80",
    "platform": "hackernews",
    "points": 62,
    "published_at": "2026-12-12T18:08:10+00:00",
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
    "id": "hn:50868864",
    "domain": "金融",
    "title": "Verifying All Swiss Federal and Cantonal Law with Lean",
    "url": "https://mancap314.github.io/swiss-law-audit.html",
    "source": "at_krakens_behe",
    "platform": "hackernews",
    "points": 38,
    "published_at": "2026-12-12T19:47:18+00:00",
    "summary": ""
  },
  {
    "id": "hn:50823465",
    "domain": "金融",
    "title": "Tesla is losing its Fremont racism trial, and damages are uncapped",
    "url": "https://electrek.co/2026/12/03/tesla-fremont-racism-trial-tentative-ruling-standard-operating-procedure/",
    "source": "ohjeez",
    "platform": "hackernews",
    "points": 53,
    "published_at": "2026-12-09T15:06:36+00:00",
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
    "id": "hn:50785433",
    "domain": "金融",
    "title": "US home prices: record highs in dollars, but not after inflation",
    "url": "https://datascienceplus.com/inflation-adjusted-home-prices-in-r-record-highs-in-dollars-but-how-once-you-take-out-inflation/",
    "source": "kkk4seis",
    "platform": "hackernews",
    "points": 47,
    "published_at": "2026-12-06T17:06:56+00:00",
    "summary": ""
  },
  {
    "id": "hn:50856026",
    "domain": "金融",
    "title": "US federal and state law, in Lean 4",
    "url": "https://github.com/lexifina/lean-us-law",
    "source": "ptrhvns",
    "platform": "hackernews",
    "points": 27,
    "published_at": "2026-12-11T17:16:47+00:00",
    "summary": ""
  },
  {
    "id": "hn:50844779",
    "domain": "金融",
    "title": "Is Bitcoin dead, for real this time?",
    "url": "https://www.economist.com/finance-and-economics/2026/12/08/is-bitcoin-dead-for-real-this-time",
    "source": "FabHK",
    "platform": "hackernews",
    "points": 20,
    "published_at": "2026-12-10T21:26:55+00:00",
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
  }
]
```
