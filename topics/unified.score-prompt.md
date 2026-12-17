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

- 今日日期：`2026-12-17`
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
  "date": "2026-12-17",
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
    "id": "bvid:BV1KjoxBoEQJ",
    "domain": "AI",
    "title": "8分钟搞定！Claude Code 保姆级安装+原理+真实用法（国内直连）",
    "url": "http://www.bilibili.com/video/av116447535765612",
    "source": "人工大黑",
    "platform": "bilibili",
    "points": 2224915,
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
    "points": 1754877,
    "published_at": "2026-06-02T14:20:53+00:00",
    "summary": "视频配套仔料+大模型入门到进阶全套仔料\n已经整理打包好\n如果视频对你有用的话请一键三连【长按点赞】支持一下up哦"
  },
  {
    "id": "bvid:BV1NvRyBzEhq",
    "domain": "AI",
    "title": "全网最全！60分钟全面掌握Claude Code～【附完整文档】",
    "url": "http://www.bilibili.com/video/av116522328524431",
    "source": "秋芝2046",
    "platform": "bilibili",
    "points": 1670667,
    "published_at": "2026-05-05T14:08:25+00:00",
    "summary": "Claude Code保姆级教学【收藏起来不会错！】\n从上手安装，到高级用法，这期一次讲全～\n花了三周做教程，希望能帮到你嘻嘻，感谢朋友们的三连+关注啦～"
  },
  {
    "id": "bvid:BV1RPET6tEp2",
    "domain": "AI",
    "title": "零基础Vibe Coding教程，vibecoding实战，Claude Code+Codex+Cursor",
    "url": "http://www.bilibili.com/video/av116711944620974",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 1556133,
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
    "points": 1551220,
    "published_at": "2026-03-07T11:28:39+00:00",
    "summary": "【2026最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！"
  },
  {
    "id": "bvid:BV1aeLqzUE6L",
    "domain": "AI",
    "title": "10分钟讲清楚 Prompt, Agent, MCP 是什么",
    "url": "http://www.bilibili.com/video/av114410228025650",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 924482,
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
    "points": 777509,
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
    "points": 599537,
    "published_at": "2025-06-17T02:00:54+00:00",
    "summary": "【课程简介】从Cursor下载安装、账号配置（含 “无限续杯” 技巧）到三大核心功能拆解：智能Tab、指令交互 Chat、Ctrl+K 智能内联修改"
  },
  {
    "id": "bvid:BV1h3W76wEem",
    "domain": "AI",
    "title": "Claude(Code)桌面APP，保姆级全攻略，一期视频精通，顶级Agent软件长什么样？",
    "url": "http://www.bilibili.com/video/av117580048108571",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 532309,
    "published_at": "2026-11-08T09:14:07+00:00",
    "summary": "最近Claude桌面端（Claude Desktop） 有了一大波功能更新。随着一步步的迭代，它已经把 Claude Code 的编程、Claude Design 的设计，以及 Claude Cowork 的办公等核心能力，全部收入了同一个桌面客户端，特别是Claude Code已经从原本黑乎乎的命令行工具，进化成了桌面客户端的完全体形态。再搭配上超强的Opus5.5 模型，已经能称得上是地表顶级"
  },
  {
    "id": "bvid:BV1SRM86xEPE",
    "domain": "AI",
    "title": "一口气学会 Vibe Coding AI 编程！从开荒到做出第一个项目【附完整文档】【Cursor】【0基础教学】",
    "url": "http://www.bilibili.com/video/av116879800665673",
    "source": "Git源宝",
    "platform": "bilibili",
    "points": 515172,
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
    "points": 468819,
    "published_at": "2026-11-18T06:01:48+00:00",
    "summary": "ai生成，仅供娱乐，如有雷同，纯属巧合（（"
  },
  {
    "id": "bvid:BV154426xEha",
    "domain": "AI",
    "title": "我的 AI 编程全流程：如何使用 AI 稳定交付一个高质量的产品",
    "url": "http://www.bilibili.com/video/av117178586240848",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 452218,
    "published_at": "2026-08-29T11:38:24+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV13YRjBTEPb",
    "domain": "AI",
    "title": "Hermes Agent零基础、保姆级教程，小白也能轻松玩转",
    "url": "http://www.bilibili.com/video/av116503638706867",
    "source": "iwenwiki",
    "platform": "bilibili",
    "points": 446633,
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
    "points": 441447,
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
    "points": 396660,
    "published_at": "2026-06-25T09:00:00+00:00",
    "summary": "作者知识星球：https://t.zsxq.com/ubYr8\n作者的第一个VibeCoding：https://github.com/cradiator/memory_map_visualizer"
  },
  {
    "id": "bvid:BV1ia9UBPESQ",
    "domain": "AI",
    "title": "在VScode中配置Claude Code并接入DeepSeek V4 Pro【oo唠嗑教程】",
    "url": "http://www.bilibili.com/video/av116487012549813",
    "source": "沉默的羔丸ovo",
    "platform": "bilibili",
    "points": 379374,
    "published_at": "2026-04-29T08:23:29+00:00",
    "summary": "配置方法如下：\n(想用真心换取你的关注...蟹蟹泥...)\nsetting.json添加：\n{ &quot;name&quot;: &quot;ANTHROPIC_BASE_URL&quot;, &quot;value&quot;: &quot;https://xxxx&quot; }, \n{ &quot;name&quot;: &quot;ANTHROPIC_AUTH_TOKEN&quot;, "
  },
  {
    "id": "bvid:BV1uronYREWR",
    "domain": "AI",
    "title": "MCP终极指南 - 从原理到实战，带你深入掌握MCP（基础篇）",
    "url": "http://www.bilibili.com/video/av114339210073708",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 345047,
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
    "points": 318852,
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
    "points": 300646,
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
    "points": 252790,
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
    "points": 189150,
    "published_at": "2025-04-18T12:48:54+00:00",
    "summary": "MCPPPPPPPPPPPPPPPPPPPP"
  },
  {
    "id": "bvid:BV1b5AeeGEFc",
    "domain": "AI",
    "title": "Cursor太贵？分享三个免费AI编程方案+海量编程技巧【如何看待AI编程】",
    "url": "http://www.bilibili.com/video/av114025056699722",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 162891,
    "published_at": "2025-02-18T13:13:51+00:00",
    "summary": "我试用了几十种AI编程辅助工具，找到了其中三个免费，并且效果最好的方案。 本期视频就来跟大家分享一下。视频中间会穿插很多AI编程工具的使用技巧，还有看待AI编程的一些个人思考。本期视频没有广告都是个人的经验干货，废话不多说我们直接开始。"
  },
  {
    "id": "bvid:BV1eYPpeWEnT",
    "domain": "AI",
    "title": "Cursor + MCP = 王炸！彻底颠覆我的Cursor工作流，效率直接起飞",
    "url": "http://www.bilibili.com/video/av114073660301264",
    "source": "御风大世界",
    "platform": "bilibili",
    "points": 152103,
    "published_at": "2025-02-27T03:19:03+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1QuZAY2EW1",
    "domain": "AI",
    "title": "10 分钟！零基础彻底学会 Cursor AI 编程 | Cursor AI 编程｜Cursor 进阶技巧 | Cursor 开发小程序 | 小白 AI 编程",
    "url": "http://www.bilibili.com/video/av114246079809849",
    "source": "Geek4Fun",
    "platform": "bilibili",
    "points": 94522,
    "published_at": "2025-03-29T14:02:03+00:00",
    "summary": "Hello 大家好，不需要懂任何编程知识，也不需要写一行代码，10 分钟让你彻底学会 AI 编程！手把手带你从:\n- 0基础到入门\n- 用户端的选择\n- 开发出一款非常有实用价值的应用\n- 借助 AI 来画设计图！\n- 接入 Deepseek 和把数据存在云服务器\n- 实用的 AI 进阶技巧"
  },
  {
    "id": "bvid:BV1TsUgz2ER4",
    "domain": "AI",
    "title": "【合订本】xQc最癫狂的Vibe Coding名场面合集",
    "url": "http://www.bilibili.com/video/av117791994680699",
    "source": "沄昼",
    "platform": "bilibili",
    "points": 92737,
    "published_at": "2026-12-15T19:48:02+00:00",
    "summary": "原视频链接：https://youtu.be/cDvkGrQkSs4?si=tkUQ_cIREocatfAe\n个人渣翻，xqcL\n点点关注秋梨膏"
  },
  {
    "id": "bvid:BV17Lap6VEUr",
    "domain": "AI",
    "title": "【全80集】Vibe Coding 零基础入门到实战教程，由浅入深（全程干货）",
    "url": "http://www.bilibili.com/video/av117353572468721",
    "source": "数据拾光屋",
    "platform": "bilibili",
    "points": 90829,
    "published_at": "2026-10-02T09:25:00+00:00",
    "summary": "本套教程专门为零基础学员而制，全程干货无废话，喜欢的小伙伴记得点赞三连喔 ~"
  },
  {
    "id": "bvid:BV1U8d8BzEUK",
    "domain": "AI",
    "title": "建议收藏 | 51万行源码真相，ClaudeCode架构深度解读，深度复盘四大约束架构与8大设计模式，揭秘工业级Agent如何解决上下文爆炸与成本失控",
    "url": "http://www.bilibili.com/video/av116413847044339",
    "source": "赋范课堂",
    "platform": "bilibili",
    "points": 77803,
    "published_at": "2026-04-16T10:20:18+00:00",
    "summary": "ClaudeCode源码深度解读，揭秘Agent真正的秘密武器：拆解51万行工程源码，解析四大约束架构与8种设计模式，掌握工业级Agent从Demo到可靠产品的核心演进路径，助你重塑AI开发底层思维。"
  },
  {
    "id": "bvid:BV1CV1szzEV4",
    "domain": "AI",
    "title": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！",
    "url": "http://www.bilibili.com/video/av117686885424495",
    "source": "Agent全栈开发-",
    "platform": "bilibili",
    "points": 66089,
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
    "points": 58305,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 57841,
    "published_at": "2026-10-30T11:52:06+00:00",
    "summary": "一句话，让 AI 帮我们完成第一个 STM32C5 程序！🚀\n本期我们一起认识 AI Agent，学习如何描述开发需求，并借助开源的 STM32C5DevSkills，让 AI 完成工程创建、芯片配置、代码编写和编译烧录，让律动小板上的小灯闪烁起来！\n也特别感谢 @意法半导体中国   对本系列教程的支持～下期我们再亲手走一遍开发流程，把 Agent 替我们完成的工作，一步步搞明白！"
  },
  {
    "id": "bvid:BV1BnVpz5EBD",
    "domain": "AI",
    "title": "全网爆火的MCP到底是什么？如何使用MCP？【小白入门教程】",
    "url": "http://www.bilibili.com/video/av114461616643308",
    "source": "直男山禾",
    "platform": "bilibili",
    "points": 57459,
    "published_at": "2025-05-06T15:38:52+00:00",
    "summary": "今天聊聊MCP"
  },
  {
    "id": "bvid:BV1SqdeBnEvV",
    "domain": "AI",
    "title": "Cursor助手｜Cursor自定义模型API｜0门槛永久免费的cursor byok",
    "url": "http://www.bilibili.com/video/av116415373778266",
    "source": "leookun",
    "platform": "bilibili",
    "points": 51271,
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
    "points": 50452,
    "published_at": "2026-08-14T13:30:28+00:00",
    "summary": "陆陆续续整理了超多压箱底的大模型学习资源，希望能帮大家少走弯路！ 不管是AI赋能还是职业转型，都祝各位顺顺利利，一路升级✨\n看在 UP 爆肝整理的份上，求求一键三连 + 关注呀🙏\n1🗺️ 大模型入门学习路线图（附全套学习资源）\n2 📚 大模型方向必读书籍 PDF 版\n3📝 大模型面试真题合集\n4💻 大模型优质项目源码\n5🎯 超详细海量 LLM 实战项目\n6🔧 Langchain / RAG / A"
  },
  {
    "id": "bvid:BV1mZ8F6tE8q",
    "domain": "AI",
    "title": "本地大模型保姆级教程｜安装、概念、接入Agent，你自己的AI",
    "url": "http://www.bilibili.com/video/av117126056643965",
    "source": "老陈爱刷机",
    "platform": "bilibili",
    "points": 47652,
    "published_at": "2026-08-20T04:58:51+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1thQPYfEYC",
    "domain": "AI",
    "title": "全流程演示Cursor + Blender MCP实现自动3D建模",
    "url": "http://www.bilibili.com/video/av114155835103525",
    "source": "Next蔡蔡",
    "platform": "bilibili",
    "points": 44930,
    "published_at": "2025-03-13T15:31:17+00:00",
    "summary": "自动3D建模这个例子，是不是让大家一下子就看懂MCP的用途了。\n.\n后面会实测更多Cursor+MCP的更多玩法，欢迎继续围观\n.\n欢迎加入我的知识星球，有问必答：https://t.zsxq.com/fD4Fb\n.\nblender mcp项目：https://github.com/ahujasid/blender-mcp/tree/main"
  },
  {
    "id": "bvid:BV1C81cz6Ed9",
    "domain": "AI",
    "title": "🚀T3 Code完整使用教程！比Orca更好用的开源AI IDE？手机下发任务！1条指令拉起多个AI线程并行改代码！统一调度Claude Code、Codex",
    "url": "http://www.bilibili.com/video/av117671802705979",
    "source": "AI超元域",
    "platform": "bilibili",
    "points": 41249,
    "published_at": "2026-11-24T14:09:25+00:00",
    "summary": "视频简介：\nT3 Code完整使用教程！比Orca更好用的开源AI IDE？手机下发任务！1条指令拉起多个AI线程并行改代码！统一调度Claude Code、Codex、Pi、Antigravity等，效率倍增\n\n从安装配置到多 Agent 工作流实战：T3 Code 完整教程，把现有 AI 编程订阅全部装进一个工作台，多模型同时处理同一项目，代码改动到底如何隔离？\n\n还在多个 AI 编程工具之间"
  },
  {
    "id": "bvid:BV1k6krzVEJU",
    "domain": "AI",
    "title": "【B站强推】最全Claude防封号指南！2026最新，环境配置、账号注册、订阅会员保姆级教程，全程讲透从装到用的整套流程，建议收藏慢慢看！让你少走99%弯路！",
    "url": "http://www.bilibili.com/video/av117721312534050",
    "source": "程序员阿粟",
    "platform": "bilibili",
    "points": 36494,
    "published_at": "2026-12-03T08:00:16+00:00",
    "summary": "【B站强推】最全Claude防封号指南！2026最新，环境配置、账号注册、订阅会员保姆级教程，全程讲透从装到用的整套流程，建议收藏慢慢看！让你少走99%弯路！！"
  },
  {
    "id": "bvid:BV1LZkCzrEJ8",
    "domain": "AI",
    "title": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av117722285409308",
    "source": "AIAgent开发",
    "platform": "bilibili",
    "points": 32962,
    "published_at": "2026-12-03T12:08:33+00:00",
    "summary": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！！"
  },
  {
    "id": "bvid:BV1wMsF6NEX9",
    "domain": "AI",
    "title": "【吴恩达】全159集（完整版）耗时一个月整理的Vibe Coding课程，从入门到进阶，详细讲解，通俗易懂，适合所有零基础新人小白学习，学完即可就业！！！",
    "url": "http://www.bilibili.com/video/av117624105147913",
    "source": "吴恩达Agentic",
    "platform": "bilibili",
    "points": 32567,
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
    "points": 30077,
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
    "points": 29109,
    "published_at": "2025-01-25T09:40:12+00:00",
    "summary": "今天第19课分享如何用Cursor开发安卓APP。\n.\n开发安卓APP和开发iOS APP在整体流程上其实差不多，区别主要在于技术栈、开发工具，以及上架应用商店所需材料的不同，所以这期视频更多放在两者的差别上，共同点没有赘述太多。"
  },
  {
    "id": "bvid:BV1WS5B6WECp",
    "domain": "AI",
    "title": "10分钟完成Ubuntu安装Claude Code并免费使用DeepSeekV4模型",
    "url": "http://www.bilibili.com/video/av116579891153749",
    "source": "不倒翁lhj",
    "platform": "bilibili",
    "points": 28225,
    "published_at": "2026-05-15T18:01:19+00:00",
    "summary": "10分钟完成Ubuntu安装Claude Code并免费使用DeepSeekV4模型\n代金券领取链接：https://cloud.siliconflow.cn/i/hkV35uvp\nnodejs下载链接：Node.js — Download Node.js®\ncc-switch下载链接：github.com/farion1231/cc-switch/releases\n安装包和笔记下载链接：http"
  },
  {
    "id": "bvid:BV1VqHM6iEXn",
    "domain": "AI",
    "title": "从零实现自己的agent第十一期：多agent协作",
    "url": "http://www.bilibili.com/video/av117496514418485",
    "source": "小单说AI",
    "platform": "bilibili",
    "points": 28117,
    "published_at": "2026-10-25T02:00:00+00:00",
    "summary": "源码地址放这里了：\n📦 教学仓库：https:// github.com/TheSyart/claude-agent-examples\n⚔️ 实战项目：https://github.com/TheSyart/emperor-agent\n我会持续更新 Agent 教学与实战内容。\n觉得有用的话，帮忙点个 Star ⭐\n谢谢大家支持。"
  },
  {
    "id": "bvid:BV1MvyWzkEVf",
    "domain": "AI",
    "title": "【2027版】这绝对是B站唯一将MCP入门+实战讲明白的教程，手把手带你从入门到代码实战开发，存下吧，比啃书好太多了！拿走不谢，允许白嫖！AI大模型/Agent",
    "url": "http://www.bilibili.com/video/av117647861619496",
    "source": "AI大模型老张",
    "platform": "bilibili",
    "points": 25951,
    "published_at": "2026-11-20T08:44:55+00:00",
    "summary": "【2027版】这绝对是B站把MCP讲透彻的教程！从基础入门到完整代码实战开发，一步步拆解MCP协议原理、服务搭建、工具接入与Agent联动开发。全程实操演示，避开晦涩理论，把开发里常见坑点一一讲清，零基础也能跟着上手。相比啃枯燥文档书本效率高很多，配套资料免费开放，允许白嫖。适合想要学习前沿智能体工具集成、做AI应用开发的同学，干货拉满，建议收藏反复学习！"
  },
  {
    "id": "bvid:BV1ovuC66EuG",
    "domain": "AI",
    "title": "老 k 带你手搓 AI 交易智能体",
    "url": "http://www.bilibili.com/video/av117080372351441",
    "source": "老K聊交易系统",
    "platform": "bilibili",
    "points": 21691,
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
    "points": 20130,
    "published_at": "2026-09-09T03:54:24+00:00",
    "summary": "本期教程介绍 Photoshop MCP 的安装与配置，并演示如何将 AI Agent 接入 Photoshop，通过 MCP 调用 Photoshop 工具，实现自然语言控制与自动修图。\n\n最大的特点，也是大家都关心的问题：\n1、整个过程不需要Adobe Developer 账号。\n2、不需要购买额外的 AI 服务。\n3、不要求 Photoshop 必须为正版\n4、支持所有的 Photoshop"
  },
  {
    "id": "bvid:BV1xh3C6cEGv",
    "domain": "AI",
    "title": "两周完成一篇SCI论文，用claude code帮你干",
    "url": "http://www.bilibili.com/video/av117002408559933",
    "source": "博士大师兄木水",
    "platform": "bilibili",
    "points": 18347,
    "published_at": "2026-07-29T08:53:04+00:00",
    "summary": "大师兄八股文SCI速成模板已制作成skill，手把手带你实现一键生成SCI论文初稿"
  },
  {
    "id": "bvid:BV1KHxE6wE31",
    "domain": "AI",
    "title": "程序员编程都用啥？17个AI编程工具，从夯到拉排名",
    "url": "http://www.bilibili.com/video/av117517905365497",
    "source": "程序员Web3社区",
    "platform": "bilibili",
    "points": 16736,
    "published_at": "2026-10-28T10:45:00+00:00",
    "summary": "程序员编程都用啥？17个AI编程工具，从夯到拉排名。#程序员 #编程 #AI编程 #从夯到拉 #程序员赛道 #程序员规则 #开发工具 #程序员转型 #web3 #远程工作 #程序员赛道"
  },
  {
    "id": "bvid:BV1ff1ezfE6B",
    "domain": "AI",
    "title": "Cursor正式退出历史舞台 被马斯克改名Grok Build 600亿收购后彻底翻篇",
    "url": "http://www.bilibili.com/video/av117710339965900",
    "source": "量子位Daily",
    "platform": "bilibili",
    "points": 16727,
    "published_at": "2026-12-01T09:32:48+00:00",
    "summary": "北京时间 12 月 1 日凌晨，SpaceXSI 宣布 Cursor 桌面端正式更名为 Grok Build：脱离 VS Code 底层重写 Agents Window，终端版接入 Cursor 智能体框架，并内置命令支持一键导入 Claude Code 配置和续跑历史会话。从当年 OpenAI 领投种子轮，到如今 600 亿美元并入 SpaceX 版图，独立生长四年的 Cursor 正式翻篇。"
  },
  {
    "id": "bvid:BV1wFpP6uE1s",
    "domain": "AI",
    "title": "【开源】让手机自己操作 App！手上的 ai Agent！GitHub开源安卓App推荐",
    "url": "http://www.bilibili.com/video/av117394643097499",
    "source": "补药满减哇",
    "platform": "bilibili",
    "points": 16458,
    "published_at": "2026-10-07T01:05:00+00:00",
    "summary": "开源安卓 AI Agent：RikkaHub Agent Pure\n它能「看懂」屏幕、自己操作各种 App，也能组队干活。\n\n⬇️ 下载 &amp; 源码（AGPL-3.0）\nhttps://github.com/wuyhong715/rikkahub-agent-pure\n\n▶ 本片讲两件事\n① 无障碍屏幕自动化：读控件树定位、实时决策，不是死坐标脚本\n② 专家团系统：每个专家有自己的模型/工具"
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
    "id": "hn:50912915",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang Admitted Sex With More Foreign Women, Prompting Concerns",
    "url": "https://www.nytimes.com/2026/12/15/us/politics/nvidia-chief-affairs-testimony.html",
    "source": "jbegley",
    "platform": "hackernews",
    "points": 125,
    "published_at": "2026-12-16T00:22:37+00:00",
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
    "id": "hn:50927091",
    "domain": "AI 算力 / 半导体",
    "title": "California police chase uncovers more than $200M worth of stolen Nvidia chips",
    "url": "https://apnews.com/article/nvidia-chips-stolen-025341a3f23c2fabbbe411d2d311cc8b",
    "source": "armcat",
    "platform": "hackernews",
    "points": 38,
    "published_at": "2026-12-16T22:16:33+00:00",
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
    "id": "hn:50921772",
    "domain": "AI 算力 / 半导体",
    "title": "New York’s Attorney General Opens Investigation Into Nvidia",
    "url": "https://www.nytimes.com/2026/12/16/nyregion/nvidia-investigation-jensen-huang-ai-attorney-general.html",
    "source": "jbegley",
    "platform": "hackernews",
    "points": 18,
    "published_at": "2026-12-16T16:21:05+00:00",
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
    "id": "hn:50918874",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia's Huang admitted to affairs with more foreign nationals, sources say",
    "url": "https://www.cnbc.com/2026/12/15/nvidia-jensen-huang-affairs-foreign-nationals-congress.html",
    "source": "1vuio0pswjnm7",
    "platform": "hackernews",
    "points": 14,
    "published_at": "2026-12-16T12:52:12+00:00",
    "summary": ""
  },
  {
    "id": "hn:50913795",
    "domain": "AI 算力 / 半导体",
    "title": "Governor Abbott Announces $22B TSMC Expansion in Texas",
    "url": "https://gov.texas.gov/news/post/governor-abbott-announces-tsmc-expansion-in-brazos-county",
    "source": "osnium123",
    "platform": "hackernews",
    "points": 13,
    "published_at": "2026-12-16T01:59:48+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.eetimes.com/ibm-explains-how-quantum-will-make-billions-by-2030/",
    "domain": "AI 算力 / 半导体",
    "title": "IBM Explains How Quantum Will Make Billions by 2030",
    "url": "https://www.eetimes.com/ibm-explains-how-quantum-will-make-billions-by-2030/",
    "source": "Alan Patterson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T23:00:00+00:00",
    "summary": "IBM targets $5B in quantum business by 2030, citing quantum advantage, fault tolerance, and client demand. The post IBM Explains How Quantum Will Make Billions by 2030 appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/tsmc-to-build-22-6b-fab-in-texas/",
    "domain": "AI 算力 / 半导体",
    "title": "TSMC to Build $22.6B Fab in Texas",
    "url": "https://www.eetimes.com/tsmc-to-build-22-6b-fab-in-texas/",
    "source": "Alan Patterson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T18:37:46+00:00",
    "summary": "TSMC’s $22.6B Texas fab is pushing U.S. chipmaking deeper into AI-driven expansion alongside Samsung and SpaceX. The post TSMC to Build $22.6B Fab in Texas appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/differential-pair-routing-for-signal-integrity-and-emi-a-practical-field-guide-for-high-speed-pcb-layout/",
    "domain": "AI 算力 / 半导体",
    "title": "Differential Pair Routing for Signal Integrity and EMI: A Practical Field Guide for High-Speed PCB Layout",
    "url": "https://www.eetimes.com/differential-pair-routing-for-signal-integrity-and-emi-a-practical-field-guide-for-high-speed-pcb-layout/",
    "source": "Cadence Design Systems, Inc",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T15:00:00+00:00",
    "summary": "When a differential pair loses its balance, the symptoms show up late and expensively: closed eyes, failed EMC scans, and a board respin. This practical field guide gives high-speed PCB designers a cl"
  },
  {
    "id": "rss:https://www.eetimes.com/from-phase-noise-to-jitter-choosing-a-clock-source-for-high-speed-data-converters/",
    "domain": "AI 算力 / 半导体",
    "title": "From Phase Noise to Jitter: Choosing a Clock Source for High-Speed Data Converters",
    "url": "https://www.eetimes.com/from-phase-noise-to-jitter-choosing-a-clock-source-for-high-speed-data-converters/",
    "source": "David Brown, President, Berkeley Nucleonics Corp.",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T15:00:00+00:00",
    "summary": "The clock that drives a high-speed data converter can set its performance limit, ahead of the converter itself. Timing error at the sampling instant becomes voltage error, and the effect grows with in"
  },
  {
    "id": "rss:https://www.eetimes.com/sgs-wins-top-security-platform-award/",
    "domain": "AI 算力 / 半导体",
    "title": "SGS Wins Top Security Platform Award",
    "url": "https://www.eetimes.com/sgs-wins-top-security-platform-award/",
    "source": "EE Times Taiwan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T10:04:59+00:00",
    "summary": "SGS combines global cybersecurity resources with local testing expertise to help Taiwanese companies meet evolving international product security requirements. The post SGS Wins Top Security Platform "
  },
  {
    "id": "rss:https://www.eetimes.com/dutch-photonic-memory-startup-raises-pre-seed/",
    "domain": "AI 算力 / 半导体",
    "title": "Dutch Photonic Memory Startup Raises Pre-Seed",
    "url": "https://www.eetimes.com/dutch-photonic-memory-startup-raises-pre-seed/",
    "source": "Sally Ward-Foxton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T09:00:00+00:00",
    "summary": "The potential for a photonic memory is huge, especially when combined with photonic compute platforms for AI. The post Dutch Photonic Memory Startup Raises Pre-Seed appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/where-battery-free-edge-vision-works-and-where-the-physics-fails/",
    "domain": "AI 算力 / 半导体",
    "title": "Where Battery-Free Edge Vision Works and Where the Physics Fails",
    "url": "https://www.eetimes.com/where-battery-free-edge-vision-works-and-where-the-physics-fails/",
    "source": "Joshua Wright, Founder at jMachina and Technical Advisor to Yanhe Technology",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T06:40:19+00:00",
    "summary": "Autonomy Over Streaming: Battery Maintenance-Free Edge Vision On a lab bench, photovoltaic-powered edge vision looks viable. Modern battery-powered vision nodes pair a low-power wireless MCU with a hi"
  },
  {
    "id": "rss:https://www.eetimes.com/broadcom-bets-on-a-bigger-market-for-custom-ai-chips/",
    "domain": "AI 算力 / 半导体",
    "title": "Broadcom Bets on a Bigger Market for Custom AI Chips",
    "url": "https://www.eetimes.com/broadcom-bets-on-a-bigger-market-for-custom-ai-chips/",
    "source": "Pat Brans",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T23:00:00+00:00",
    "summary": "OpenAI’s Jalapeño shows why inference could drive growth in Broadcom’s custom accelerator business. The post Broadcom Bets on a Bigger Market for Custom AI Chips appeared first on EE Times."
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
    "id": "rss:https://www.tomshardware.com/pc-components/cpus/core-ultra-7-4850k-tops-270k-plus-by-10-percent-in-leaked-multi-core-test-yet-core-ultra-5-4650kf-sample-stumbles",
    "domain": "AI 算力 / 半导体",
    "title": "Intel's upcoming Nova Lake Core Ultra 7 4850K beats last-gen flagship 270K Plus by 10% in leaked multi-core test",
    "url": "https://www.tomshardware.com/pc-components/cpus/core-ultra-7-4850k-tops-270k-plus-by-10-percent-in-leaked-multi-core-test-yet-core-ultra-5-4650kf-sample-stumbles",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T20:30:00+00:00",
    "summary": "Leaked multi-core benchmarks show Intel’s Core Ultra 7 4850K beating the Core Ultra 7 270K Plus by 10%, while an early Core Ultra 5 4650KF sample lags behind."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/toronto-passes-1-year-ban-on-ai-data-centers-following-concerns-about-electricity-bills-noise-among-others-city-council-votes-22-2-in-favor-of-temporary-moratorium",
    "domain": "AI 算力 / 半导体",
    "title": "Toronto passes 1-year ban on AI data centers following concerns about electricity bills, noise, among others",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/toronto-passes-1-year-ban-on-ai-data-centers-following-concerns-about-electricity-bills-noise-among-others-city-council-votes-22-2-in-favor-of-temporary-moratorium",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T20:00:00+00:00",
    "summary": "Canada's largest city passed a one-year moratorium on data centers larger than 54,000 square feet."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/hygon-unveils-290-billion-transistor-ai-accelerator-claims-up-to-70-percent-of-the-performance-of-gb300-at-the-cost-of-efficiency-nvidia-retains-6-49x-performance-per-watt-lead-in-fp4-operations",
    "domain": "AI 算力 / 半导体",
    "title": "Hygon unveils 290-billion-transistor AI accelerator, claims up to 70% of the performance of GB300 at the cost of efficiency",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/hygon-unveils-290-billion-transistor-ai-accelerator-claims-up-to-70-percent-of-the-performance-of-gb300-at-the-cost-of-efficiency-nvidia-retains-6-49x-performance-per-watt-lead-in-fp4-operations",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T17:37:42+00:00",
    "summary": "Hygon claims its latest DCU-4G AI accelerators achieve 60% - 70% of Nvidia GB300 performance, but at 3,000W."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/start-an-am5-rig-with-32gb-of-ddr5-for-usd205-less-with-this-premium-gaming-combo-from-newegg-3-item-combo-includes-the-venerable-9800x3d-32gb-teamgroup-ddr5-6400-ram-and-a-solid-asus-tuf-gaming-x870e-plus-wi-fi-7-motherboard-for-only-usd1-078",
    "domain": "AI 算力 / 半导体",
    "title": "Start an AM5 rig with 32GB of DDR5 for $205 less with this premium gaming combo from Newegg",
    "url": "https://www.tomshardware.com/pc-components/start-an-am5-rig-with-32gb-of-ddr5-for-usd205-less-with-this-premium-gaming-combo-from-newegg-3-item-combo-includes-the-venerable-9800x3d-32gb-teamgroup-ddr5-6400-ram-and-a-solid-asus-tuf-gaming-x870e-plus-wi-fi-7-motherboard-for-only-usd1-078",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T17:22:02+00:00",
    "summary": "Newegg's latest bundle deal eases the financial pain of building a PC, this 3-item combo with 9800X3D, 32GB of fast DDR5-6400 RAM, and Asus X870E motherboard for only $1078 is arguably one of the best"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/two-stolen-trailers-containing-usd200-million-in-nvidia-chips-recovered-in-california-police-say-investigation-is-ongoing-two-arrested-after-tractor-trailer-reported-on-freeway-pulled-over",
    "domain": "AI 算力 / 半导体",
    "title": "Two stolen trailers containing $200 million in Nvidia chips recovered in California; police say investigation is ongoing",
    "url": "https://www.tomshardware.com/pc-components/gpus/two-stolen-trailers-containing-usd200-million-in-nvidia-chips-recovered-in-california-police-say-investigation-is-ongoing-two-arrested-after-tractor-trailer-reported-on-freeway-pulled-over",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T16:03:03+00:00",
    "summary": "Police managed to catch the first Nvidia-filled trailer after tracking its run from Ontario. The second trailer, also full of Nvidia hardware, was uncovered later. Two men have been arrested as part o"
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/gaming-monitors/viewsonic-vx2726-27-inch-240-hz-gaming-monitor-review",
    "domain": "AI 算力 / 半导体",
    "title": "ViewSonic VX2726 27-inch 240 Hz gaming monitor review: Tremendous bang for your buck",
    "url": "https://www.tomshardware.com/monitors/gaming-monitors/viewsonic-vx2726-27-inch-240-hz-gaming-monitor-review",
    "source": "Christian Eberle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T16:00:00+00:00",
    "summary": "ViewSonic delivers impressive performance for the price of a gaming mouse with its VX2726. It’s a 27-inch IPS panel with FHD resolution, 240 Hz, Adaptive-Sync and HDR10."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/apple-to-procure-american-made-memory-from-micron-starting-in-2028-and-beyond-2030-companies-announce-usd8-5-billion-deal",
    "domain": "AI 算力 / 半导体",
    "title": "Apple to procure American-made memory from Micron starting in 2028 and beyond 2030",
    "url": "https://www.tomshardware.com/pc-components/dram/apple-to-procure-american-made-memory-from-micron-starting-in-2028-and-beyond-2030-companies-announce-usd8-5-billion-deal",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T15:50:06+00:00",
    "summary": "Micron sells billions worth of LPDDR5X memory made on outdated process technology for Apple's modems, other devices."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/manufacturing/mexico-exports-feed-us-ai-data-center-boom-27-percent-of-the-companys-exports-are-now-electronics-including-servers-country-just-behind-taiwan-for-us-server-exports",
    "domain": "AI 算力 / 半导体",
    "title": "Mexico exports feed US AI data center boom",
    "url": "https://www.tomshardware.com/tech-industry/manufacturing/mexico-exports-feed-us-ai-data-center-boom-27-percent-of-the-companys-exports-are-now-electronics-including-servers-country-just-behind-taiwan-for-us-server-exports",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T15:38:57+00:00",
    "summary": "27.5% of Mexican exports to the U.S. are now made up 'automatic data processing machines' — essentially servers and other electronics that could be used in AI data centers."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/nvidia-shield-2-running-android-16-with-4gb-of-ram-leaked-in-open-source-youtube-code-github-commit-suggests-developers-are-already-testing-the-product",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Shield 2 running Android 16 with 4GB of RAM leaked in open-source YouTube code",
    "url": "https://www.tomshardware.com/tech-industry/nvidia-shield-2-running-android-16-with-4gb-of-ram-leaked-in-open-source-youtube-code-github-commit-suggests-developers-are-already-testing-the-product",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T15:26:57+00:00",
    "summary": "A GitHub pull request in the official YouTube Cobalt project mentions an Nvidia Shield 2 explicitly, including a new darcy_nova codename."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu",
    "domain": "AI 算力 / 半导体",
    "title": "Developers build an open-source OS that runs AI agents inside an Nvidia GPU",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T15:00:00+00:00",
    "summary": "Generated Computers’ open-source GCPU runs AI agents, their tools, and their files inside an Nvidia GPU instead of on the CPU."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/openais-gpt-6-3-astra-model-can-guess-a-smartphone-password-by-watching-secret-video-input-successful-guess-achieved-in-four-out-of-five-tests-filmed-from-a-macbook-webcam",
    "domain": "AI 算力 / 半导体",
    "title": "OpenAI’s GPT-6.3 Astra model can guess a smartphone password by watching secret video input",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/openais-gpt-6-3-astra-model-can-guess-a-smartphone-password-by-watching-secret-video-input-successful-guess-achieved-in-four-out-of-five-tests-filmed-from-a-macbook-webcam",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T14:15:56+00:00",
    "summary": "The GPT-6.3 Astra model is guessing passwords and reassembling sensitive shredded documents just one week after its launch. Viral videos from researchers and hobbyists have raised concerns about 6.3 A"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/sk-hynix-eyes-up-to-usd3-1-billion-for-its-first-japanese-chip-packaging-plant-and-r-and-d-hub-memory-giant-passed-on-a-full-wafer-fab-over-tech-transfer-concerns",
    "domain": "AI 算力 / 半导体",
    "title": "SK Hynix eyes up to $3.1 billion for its first Japanese chip packaging plant and R&D hub",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/sk-hynix-eyes-up-to-usd3-1-billion-for-its-first-japanese-chip-packaging-plant-and-r-and-d-hub-memory-giant-passed-on-a-full-wafer-fab-over-tech-transfer-concerns",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T13:10:00+00:00",
    "summary": "SK hynix reportedly intends to build a back-end plant in Japan, perhaps to develop next-generation advanced memory packaging technologies."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/stormcraft-pc-releases-its-latest-aether-range-of-gaming-pcs-with-a-floating-glass-panoramic-case-intel-and-amd-variants-available-with-nvidia-or-radeon-gpus",
    "domain": "AI 算力 / 半导体",
    "title": "Stormcraft PC releases its latest Aether range of gaming PCs with a floating glass panoramic case",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/stormcraft-pc-releases-its-latest-aether-range-of-gaming-pcs-with-a-floating-glass-panoramic-case-intel-and-amd-variants-available-with-nvidia-or-radeon-gpus",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T13:09:07+00:00",
    "summary": "Stormcraft PC's latest range of Aether PCs features a panoramic floating glass case."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/jensen-huang-admits-to-more-affairs-with-foreign-women-during-intelligence-committee-hearing-embattled-ceo-will-struggle-to-survive-as-nvidia-chief-in-the-long-run-us-ambassador-says",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang admits to more affairs with foreign during Intelligence Committee hearing",
    "url": "https://www.tomshardware.com/tech-industry/policy/jensen-huang-admits-to-more-affairs-with-foreign-women-during-intelligence-committee-hearing-embattled-ceo-will-struggle-to-survive-as-nvidia-chief-in-the-long-run-us-ambassador-says",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T12:47:35+00:00",
    "summary": "These relationships highlighted the risks that Jensen Huang put on his security clearances."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/nvidia-may-not-be-restarting-rtx-3070-ti-production-after-all-new-gpus-reportedly-use-2022-silicon-from-a-stalled-chip-order",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia may not be restarting RTX 3070 Ti production after all",
    "url": "https://www.tomshardware.com/pc-components/gpus/nvidia-may-not-be-restarting-rtx-3070-ti-production-after-all-new-gpus-reportedly-use-2022-silicon-from-a-stalled-chip-order",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T12:45:00+00:00",
    "summary": "RTX 3070 Ti factory restart rumors may be false: a reputable Chinese hardware modder says incoming GPUs use silicon from a stalled order."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/tech-engineer-used-an-ai-agent-to-complete-an-entire-associates-degree-without-learning-a-single-thing-riley-walz-even-used-ai-assistance-to-dodge-one-on-one-instructor-meetings-meant-to-combat-cheating",
    "domain": "AI 算力 / 半导体",
    "title": "Tech engineer used an AI agent to complete an entire associate's degree 'without learning a single thing'",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/tech-engineer-used-an-ai-agent-to-complete-an-entire-associates-degree-without-learning-a-single-thing-riley-walz-even-used-ai-assistance-to-dodge-one-on-one-instructor-meetings-meant-to-combat-cheating",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T12:20:00+00:00",
    "summary": "Tech provocateur Riley Walz set out to find out how little work he could actually do in the pursuit of an online associate's degree and discovered that an AI agent could do virtually all of his assign"
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/modder-gets-doom-running-on-a-2014-android-touchscreen-light-switch-surprisingly-fun-project-turns-discontinued-wink-relay-into-a-wall-mounted-retro-game-machine-for-classic-shooter",
    "domain": "AI 算力 / 半导体",
    "title": "Modder gets Doom running on a 2014 Android touchscreen light switch",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/modder-gets-doom-running-on-a-2014-android-touchscreen-light-switch-surprisingly-fun-project-turns-discontinued-wink-relay-into-a-wall-mounted-retro-game-machine-for-classic-shooter",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T12:05:48+00:00",
    "summary": "A developer has ported Doom to a 2014 Android-powered touchscreen light switch, sharing the process on Reddit."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/smartphone-makers-are-melting-used-ram-off-discarded-devices-to-build-over-50-million-new-phones-in-2027-reballed-memory-surges-150-percent-to-cover-4-9-percent-of-global-shipments",
    "domain": "AI 算力 / 半导体",
    "title": "Smartphone makers are melting used RAM off discarded devices to build over 50 million new phones in 2027",
    "url": "https://www.tomshardware.com/pc-components/dram/smartphone-makers-are-melting-used-ram-off-discarded-devices-to-build-over-50-million-new-phones-in-2027-reballed-memory-surges-150-percent-to-cover-4-9-percent-of-global-shipments",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T11:55:00+00:00",
    "summary": "Some OEM manufacturers are putting used memory chips on new phones to save on costs, with more considering engaging in the practice for the first time."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/unbelievable-asus-gaming-pc-deal-ships-9950x3d-with-64gb-of-ddr5-for-usd2-799-get-usd300-off-9070xt-rig-with-2tb-ssd",
    "domain": "AI 算力 / 半导体",
    "title": "Unbelievable Asus gaming PC deal ships 9950X3D with 64GB of DDR5 for $2,799",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/unbelievable-asus-gaming-pc-deal-ships-9950x3d-with-64gb-of-ddr5-for-usd2-799-get-usd300-off-9070xt-rig-with-2tb-ssd",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T11:30:16+00:00",
    "summary": "You can currently save $300 on this powerful AMD-based Asus Republic of Gamers desktop gaming PC at B&amp;H Photo. Packed inside are the 9950X3D and RX 9070 XT, alongside 64GB of DDR5 RAM."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/sunlight-based-method-extracts-up-to-95-percent-of-gold-and-precious-metals-from-e-waste-new-method-uses-gallium-water-and-sunlight-ditches-toxic-cyanide-and-high-heat-furnaces",
    "domain": "AI 算力 / 半导体",
    "title": "Sunlight-based method extracts up to 95% of gold and precious metals from e-waste",
    "url": "https://www.tomshardware.com/tech-industry/sunlight-based-method-extracts-up-to-95-percent-of-gold-and-precious-metals-from-e-waste-new-method-uses-gallium-water-and-sunlight-ditches-toxic-cyanide-and-high-heat-furnaces",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T11:30:00+00:00",
    "summary": "University of Sydney researches have demonstrated a new way to extract precious metals from e-waste using gallium, water, and sunlight, potentially minimizing environmental impacts compared to current"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/micron-5x00-ssds-throttle-to-1-mb-s-after-65-535-hours-due-to-a-16-bit-counter-bug-continuous-debug-logging-clogs-controller-resources",
    "domain": "AI 算力 / 半导体",
    "title": "Micron 5X00 SSDs throttle to 1 MB/s after 65,535 hours due to a 16-bit counter bug",
    "url": "https://www.tomshardware.com/pc-components/ssds/micron-5x00-ssds-throttle-to-1-mb-s-after-65-535-hours-due-to-a-16-bit-counter-bug-continuous-debug-logging-clogs-controller-resources",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T11:05:00+00:00",
    "summary": "Several Micron 5X00 family SSDs are heading towards serious performance degradation if users don't upgrade the firmware, says Dell."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/save-usd251-on-this-beginner-friendly-elegoo-resin-3d-printer-down-to-usd399-39-percent-discount-on-a-fast-printing-saturn-4-ultra-16k-machine-with-a-heated-vat-and-tilt-release-tech",
    "domain": "AI 算力 / 半导体",
    "title": "Save $251 on this beginner-friendly Elegoo resin 3D printer, down to $399",
    "url": "https://www.tomshardware.com/3d-printing/save-usd251-on-this-beginner-friendly-elegoo-resin-3d-printer-down-to-usd399-39-percent-discount-on-a-fast-printing-saturn-4-ultra-16k-machine-with-a-heated-vat-and-tilt-release-tech",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T10:54:28+00:00",
    "summary": "Pick up this Elegoo Saturn 4 Ultra, one of the best resin 3D printers on the market, for only $399 right now, saving you $250.99."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/storage/cloud-backup-firm-backblaze-forced-into-buying-hefty-20tb-hdds-by-ai-fuelled-hardware-shortages-96-percent-of-its-17-320-were-20tb-or-larger-in-q3",
    "domain": "AI 算力 / 半导体",
    "title": "Cloud backup firm Backblaze forced into buying hefty 20TB+ HDDs by AI-fuelled hardware shortages",
    "url": "https://www.tomshardware.com/pc-components/storage/cloud-backup-firm-backblaze-forced-into-buying-hefty-20tb-hdds-by-ai-fuelled-hardware-shortages-96-percent-of-its-17-320-were-20tb-or-larger-in-q3",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T10:46:37+00:00",
    "summary": "Hard drive shortage hits even large customers like Backblaze — firm says it was pushed to by 20+ TB models, though it was shifting to bigger drives anyway"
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
    "id": "hn:50921547",
    "domain": "大厂 AI 动态",
    "title": "Gemini Titanium",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/",
    "source": "acossta",
    "platform": "hackernews",
    "points": 704,
    "published_at": "2026-12-16T16:03:28+00:00",
    "summary": ""
  },
  {
    "id": "hn:50911482",
    "domain": "大厂 AI 动态",
    "title": "Gemini Decision 2",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/",
    "source": "ravenical",
    "platform": "hackernews",
    "points": 608,
    "published_at": "2026-12-15T22:07:20+00:00",
    "summary": ""
  },
  {
    "id": "hn:50893169",
    "domain": "大厂 AI 动态",
    "title": "Gemini Agent",
    "url": "https://gemini.google/overview/agent/",
    "source": "asdfologist",
    "platform": "hackernews",
    "points": 634,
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
    "points": 591,
    "published_at": "2026-12-10T17:17:34+00:00",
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
    "id": "hn:50925298",
    "domain": "大厂 AI 动态",
    "title": "Gemini Live 1 and Gemini Live Duplex 1",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/",
    "source": "acossta",
    "platform": "hackernews",
    "points": 309,
    "published_at": "2026-12-16T20:07:25+00:00",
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
    "points": 323,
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
    "id": "hn:50908817",
    "domain": "大厂 AI 动态",
    "title": "Lyria 4: Evolving music generation into co-production",
    "url": "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/",
    "source": "aanet",
    "platform": "hackernews",
    "points": 128,
    "published_at": "2026-12-15T18:36:08+00:00",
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
    "id": "rss:https://www.theverge.com/gadgets/1057643/baseus-picogo-ar11-power-bank-two-usb-c-cablesdeal-sale",
    "domain": "大厂 AI 动态",
    "title": "This compact 45W power bank with two built-in cables is down to $30",
    "url": "https://www.theverge.com/gadgets/1057643/baseus-picogo-ar11-power-bank-two-usb-c-cablesdeal-sale",
    "source": "Sheena Vasani",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T20:30:00+00:00",
    "summary": "Whether you’re looking to travel light over the holidays or just slim down your everyday carry, a portable charger with built-in cables is a very useful accessory to have. Now through December 31st, t"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1057759/apple-vision-pro-low-supply",
    "domain": "大厂 AI 动态",
    "title": "Apple Vision Pro availability has reportedly dried up at most of Apple’s stores",
    "url": "https://www.theverge.com/tech/1057759/apple-vision-pro-low-supply",
    "source": "Stevie Bonifield",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T20:21:56+00:00",
    "summary": "The Vision Pro is no longer available for pickup at nearly all of Apple's US stores, Bloomberg reports, signaling Apple may be \"scaling back\" and turning its attention to smart glasses instead. Apple "
  },
  {
    "id": "rss:https://www.theverge.com/tech/1057600/amazon-alexa-smart-assistant-photos-mobile-app-search",
    "domain": "大厂 AI 动态",
    "title": "Alexa is coming to the Amazon Photos app",
    "url": "https://www.theverge.com/tech/1057600/amazon-alexa-smart-assistant-photos-mobile-app-search",
    "source": "Andrew Liszewski",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T20:06:29+00:00",
    "summary": "One of the most useful features of Amazon's recently-launched Alexa Photo Frame is coming to the Amazon Photos mobile app. Alexa is being added to the app so instead of having to manually hunt and sor"
  },
  {
    "id": "rss:https://www.theverge.com/entertainment/1057402/avengers-doomsday-review",
    "domain": "大厂 AI 动态",
    "title": "Avengers: Doomsday is the quintessential Marvel disappointment",
    "url": "https://www.theverge.com/entertainment/1057402/avengers-doomsday-review",
    "source": "Charles Pulliam-Moore",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T19:45:40+00:00",
    "summary": "One of the more frustrating things about modern superhero comics is the way they can get stuck in repetitive patterns. Characters seldom change in ways that really matter, and they usually wind up fig"
  },
  {
    "id": "rss:https://www.theverge.com/reviews/691319/best-switch-2-cases",
    "domain": "大厂 AI 动态",
    "title": "I tested several cases for the Switch 2 and these are the best",
    "url": "https://www.theverge.com/reviews/691319/best-switch-2-cases",
    "source": "Cameron Faulkner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T18:31:40+00:00",
    "summary": "You might find it kind of sad to put your hard-earned Switch 2 into a protective case. To me, it’s freeing. Sure, it can take away from the slick design. But using a case relieves me of worrying that "
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1057612/meta-ray-ban-ai-glasses-muse",
    "domain": "大厂 AI 动态",
    "title": "You can talk to Muse on Meta’s AI smart glasses now",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1057612/meta-ray-ban-ai-glasses-muse",
    "source": "Stevie Bonifield",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T18:30:00+00:00",
    "summary": "Meta is starting to roll out Muse on its AI smart glasses in the US as a beta feature that lets users wake up their glasses with their Muse's name. Meta says you can use it on compatible glasses for t"
  },
  {
    "id": "rss:https://www.theverge.com/policy/1057620/google-search-ai-schools-ftc",
    "domain": "大厂 AI 动态",
    "title": "Google scraps plan to force schools to allow AI summaries to use search",
    "url": "https://www.theverge.com/policy/1057620/google-search-ai-schools-ftc",
    "source": "Lauren Feiner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T18:20:59+00:00",
    "summary": "Google has reversed its policy requiring AI overviews and other features in school-focused products in a settlement with the Federal Trade Commission (FTC). On Wednesday, Google VP and General Manager"
  },
  {
    "id": "rss:https://www.theverge.com/column/1057587/optimizer-meta-apple-health-app",
    "domain": "大厂 AI 动态",
    "title": "Even Apple can’t make ‘health age’ a good idea",
    "url": "https://www.theverge.com/column/1057587/optimizer-meta-apple-health-app",
    "source": "Victoria Song",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T18:00:00+00:00",
    "summary": "This is Optimizer, a weekly newsletter sent from Verge senior reviewer Victoria Song that dissects and discusses the latest gizmos and potions that swear they're going to change your life. This is the"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1056581/best-christmas-gifts-on-sale-last-minute-holiday-deals-2026",
    "domain": "大厂 AI 动态",
    "title": "Here are our favorite on-sale gifts that will arrive in time for Christmas",
    "url": "https://www.theverge.com/gadgets/1056581/best-christmas-gifts-on-sale-last-minute-holiday-deals-2026",
    "source": "Verge Staff",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T17:26:06+00:00",
    "summary": "With Christmas around the corner and Black Friday behind us, you might think you’ve missed your chance to snag a deal on a would-be holiday gift. Fortunately, that’s not the case. Many of our favorite"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1057321/openai-ai-agents-chatgpt-thibault-sottiaux-interview",
    "domain": "大厂 AI 动态",
    "title": "OpenAI thinks AI agents need to get simpler",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1057321/openai-ai-agents-chatgpt-thibault-sottiaux-interview",
    "source": "Hayden Field",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T16:33:19+00:00",
    "summary": "Since the hype around AI agents picked up speed, the industry has declared a loose annual theme for the tech's development: There was the year of ideation, the year of experimentation, the year of dep"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/16/how-higgsfield-built-a-fast-growing-business-around-ai-video/",
    "domain": "大厂 AI 动态",
    "title": "How Higgsfield built a fast-growing business around AI video",
    "url": "https://techcrunch.com/2026/12/16/how-higgsfield-built-a-fast-growing-business-around-ai-video/",
    "source": "Kate Park",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T04:53:24+00:00",
    "summary": "Higgsfield’s co-founder explains what’s fueling the AI video startup’s rapid growth and how it aims to stay ahead of competitors."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/16/apples-vision-pro-feels-like-a-dead-product-to-its-own-retail-staff/",
    "domain": "大厂 AI 动态",
    "title": "Apple’s Vision Pro “feels like a dead product” to its own retail staff",
    "url": "https://techcrunch.com/2026/12/16/apples-vision-pro-feels-like-a-dead-product-to-its-own-retail-staff/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T01:25:21+00:00",
    "summary": "Only 3 of Apple's 269 stores still bother stocking the Vision Pro."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/16/metas-muse-can-now-make-images-and-videos-so-brace-for-holiday-ai-slop/",
    "domain": "大厂 AI 动态",
    "title": "Meta’s Muse can now make images and videos, so brace for holiday AI slop",
    "url": "https://techcrunch.com/2026/12/16/metas-muse-can-now-make-images-and-videos-so-brace-for-holiday-ai-slop/",
    "source": "Lucas Ropek",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T01:09:22+00:00",
    "summary": "Users of Meta's Muse agent can now generate images and video and share them across the social media's giants various apps."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-competitive/",
    "domain": "大厂 AI 动态",
    "title": "Former AI researchers allege OpenAI and Anthropic bent safety standards to stay competitive",
    "url": "https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-competitive/",
    "source": "Rebecca Bellan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T00:21:58+00:00",
    "summary": "Sworn statements from former OpenAI and Anthropic researchers raise questions about whether commercial pressures, employee financial incentives, and fierce competition undermine the companies’ ability"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/16/fintech-vc-ribbit-capital-eyes-1-5b-across-three-new-funds/",
    "domain": "大厂 AI 动态",
    "title": "Fintech VC Ribbit Capital eyes $1.5B across 3 new funds",
    "url": "https://techcrunch.com/2026/12/16/fintech-vc-ribbit-capital-eyes-1-5b-across-three-new-funds/",
    "source": "Jagmeet Singh",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T22:40:04+00:00",
    "summary": "Ribbit Capital has three new investment vehicles, each with a $500 million fundraising target."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/16/tesla-kicks-off-regulatory-push-to-bring-robotaxi-service-to-california/",
    "domain": "大厂 AI 动态",
    "title": "Tesla kicks off regulatory push to bring robotaxi service to California",
    "url": "https://techcrunch.com/2026/12/16/tesla-kicks-off-regulatory-push-to-bring-robotaxi-service-to-california/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T22:30:49+00:00",
    "summary": "Tesla has applied for a driverless testing permit, the second step in a lengthy regulatory process to launch a commercial robotaxi service in the state."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/",
    "domain": "大厂 AI 动态",
    "title": "Google launches Titanium, its first dedicated frontier cyber model",
    "url": "https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/",
    "source": "Lucas Ropek",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T22:01:11+00:00",
    "summary": "Google's first dedicated frontier cyber model boasts significant powers and was used to help researchers uncover zero-day vulnerabilities in critical systems, the company says."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/16/moonshots-money-and-the-minds-behind-silicon-valleys-biggest-bets-strictlyvc-at-google-x/",
    "domain": "大厂 AI 动态",
    "title": "Moonshots, money, and the minds behind Silicon Valley’s biggest bets: StrictlyVC at Google X",
    "url": "https://techcrunch.com/2026/12/16/moonshots-money-and-the-minds-behind-silicon-valleys-biggest-bets-strictlyvc-at-google-x/",
    "source": "TechCrunch Events",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T21:51:20+00:00",
    "summary": "Find out which two Silicon Valley stars will be headlining our StrictlyVC event in Mountain View on February 4, 2027."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/16/state-ags-say-they-dont-need-new-laws-to-rein-in-frontier-ai/",
    "domain": "大厂 AI 动态",
    "title": "State AGs say they don’t need new laws to rein in frontier AI",
    "url": "https://techcrunch.com/2026/12/16/state-ags-say-they-dont-need-new-laws-to-rein-in-frontier-ai/",
    "source": "Rebecca Bellan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T20:48:54+00:00",
    "summary": "Four state attorneys general are invoking long-standing negligence, public nuisance, and other laws to halt potentially dangerous frontier AI development, rather than waiting for lawmakers to pass new"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/16/uc-berkeley-professor-launches-platform-to-help-academics-protect-and-publish-their-work-in-the-ai-age/",
    "domain": "大厂 AI 动态",
    "title": "UC Berkeley professor launches platform to help academics protect and publish their work in the AI age",
    "url": "https://techcrunch.com/2026/12/16/uc-berkeley-professor-launches-platform-to-help-academics-protect-and-publish-their-work-in-the-ai-age/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T20:40:08+00:00",
    "summary": "Astronomy professor Josh Bloom has built an AI-friendly platform that allows academics to publish more papers faster -- without worrying that AI labs will snoop on their work."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/16/nvidia-ceo-jensen-huangs-affair-with-alleged-chinese-spy-a-timeline/",
    "domain": "大厂 AI 动态",
    "title": "The unfolding Jensen Huang scandal: a timeline",
    "url": "https://techcrunch.com/2026/12/16/nvidia-ceo-jensen-huangs-affair-with-alleged-chinese-spy-a-timeline/",
    "source": "Amanda Silberling",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T20:40:00+00:00",
    "summary": "Our updated timeline of what's occurred since Nvidia co-founder and CEO Jensen Huang's resignation and reinstatement."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/16/muse-arrives-on-meta-ai-glasses-in-the-us/",
    "domain": "大厂 AI 动态",
    "title": "Muse arrives on Meta AI glasses in the US",
    "url": "https://techcrunch.com/2026/12/16/muse-arrives-on-meta-ai-glasses-in-the-us/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T20:38:07+00:00",
    "summary": "The upgrade will let wearers access Muse's connected apps and services, continue conversations across devices, and use a custom wake word."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/16/making-embarrassing-home-videos-is-fun-again-thanks-to-this-mini-camcorder/",
    "domain": "大厂 AI 动态",
    "title": "Making embarrassing home videos is fun again, thanks to this mini camcorder",
    "url": "https://techcrunch.com/2026/12/16/making-embarrassing-home-videos-is-fun-again-thanks-to-this-mini-camcorder/",
    "source": "Lauren Forristal",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T20:22:00+00:00",
    "summary": "The CS-8 Mini, Camp Snap’s latest camcorder, makes retro home videos feel cool again."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/16/cyera-a-cybersecurity-startup-focused-on-agent-safety-raises-1b/",
    "domain": "大厂 AI 动态",
    "title": "Cyera, a cybersecurity startup focused on agent safety, raises $1B",
    "url": "https://techcrunch.com/2026/12/16/cyera-a-cybersecurity-startup-focused-on-agent-safety-raises-1b/",
    "source": "Lucas Ropek",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T19:13:34+00:00",
    "summary": "Cyera, which sells a software platform designed to help companies monitor and approve agent behavior, is now valued at $20 billion."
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
    "points": 76,
    "published_at": "2026-12-10T13:50:06+00:00",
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
    "points": 450,
    "published_at": "2026-12-10T04:24:35+00:00",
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
    "id": "hn:50897197",
    "domain": "金融",
    "title": "Unauthorized access to the information system of France's Ministry of Finance",
    "url": "https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/",
    "source": "LelouBil",
    "platform": "hackernews",
    "points": 310,
    "published_at": "2026-12-14T21:12:33+00:00",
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
    "points": 218,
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
    "id": "hn:50913292",
    "domain": "金融",
    "title": "Can AI models think creatively? Scientists fed them fake universes to find out",
    "url": "https://www.simonsfoundation.org/news/can-ai-models-think-creatively-scientists-fed-them-fake-universes-to-find-out/",
    "source": "jonbaer",
    "platform": "hackernews",
    "points": 97,
    "published_at": "2026-12-16T01:02:34+00:00",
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
    "id": "hn:50867840",
    "domain": "金融",
    "title": "An offline computer fed through a webcam data diode",
    "url": "https://dataswamp.org/~solene/2026-12-09-offline-computer-data-diode.html",
    "source": "dverlaeckt80",
    "platform": "hackernews",
    "points": 63,
    "published_at": "2026-12-12T18:08:10+00:00",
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
  },
  {
    "id": "hn:50917537",
    "domain": "电子信息与芯片",
    "title": "Jensen Huang 'admits to more affairs with foreign nationals'",
    "url": "https://www.theguardian.com/technology/2026/dec/16/nvidia-jensen-huang-admits-more-affairs-foreign-nationals-reports",
    "source": "Betelbuddy",
    "platform": "hackernews",
    "points": 22,
    "published_at": "2026-12-16T10:33:57+00:00",
    "summary": ""
  }
]
```
