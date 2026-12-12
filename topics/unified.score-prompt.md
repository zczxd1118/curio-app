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

- 今日日期：`2026-12-12`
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
  "date": "2026-12-12",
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
    "points": 2212810,
    "published_at": "2026-04-22T09:02:25+00:00",
    "summary": "本期视频因为白菜要毕业了，up伤心过度导致了拖更（）"
  },
  {
    "id": "bvid:BV1RPET6tEp2",
    "domain": "AI",
    "title": "零基础Vibe Coding教程，vibecoding实战，Claude Code+Codex+Cursor",
    "url": "http://www.bilibili.com/video/av116711944620974",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 1548235,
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
    "points": 1540091,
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
    "points": 775235,
    "published_at": "2026-05-15T12:35:03+00:00",
    "summary": "一口气带你认识 Cursor、Claude Code、Codex、GitHub Copilot、Windsurf、Trae、Kiro、Qoder、CodeBuddy 等 32 个主流的 AI 编程工具的实测表现，帮你快速找到最适合自己的。\n编程学习教程+实战项目+简历模板：codefather.cn\n开源 AI 编程教程：github.com/liyupi/ai-guide\n视频涵盖 Cursor"
  },
  {
    "id": "bvid:BV1kr4h6fExw",
    "domain": "AI",
    "title": "DeepSeek 新出的 Super Agent 是什么？真有用么？",
    "url": "http://www.bilibili.com/video/av117564076202051",
    "source": "程序员鱼皮",
    "platform": "bilibili",
    "points": 617535,
    "published_at": "2026-11-05T13:35:56+00:00",
    "summary": "DeepSeek Harness 团队最新开源的 Super-agent 是什么？和传统 Agent 有什么区别？它是怎么工作的？真的能提升 AI 工作的效率么？一期视频带你掌握 Super-agent 智能体，对 AI 小白、AI 编程爱好者、前端和后端程序员、AI 应用开发求职者都有帮助\n编程学习教程+实战项目+简历模板：codefather.cn\n免费 AI 编程教程：github.com/"
  },
  {
    "id": "bvid:BV1aDMezREUj",
    "domain": "AI",
    "title": "Cursor使用教程，2小时玩转cursor，cursor无限续杯",
    "url": "http://www.bilibili.com/video/av114691716154833",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 599183,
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
    "points": 520145,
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
    "points": 510871,
    "published_at": "2026-07-08T03:10:00+00:00",
    "summary": "安装包+全部配套课程源码+学习资料\n\n领取方式：关注 + 私信【让我看看】！"
  },
  {
    "id": "bvid:BV13YRjBTEPb",
    "domain": "AI",
    "title": "Hermes Agent零基础、保姆级教程，小白也能轻松玩转",
    "url": "http://www.bilibili.com/video/av116503638706867",
    "source": "iwenwiki",
    "platform": "bilibili",
    "points": 445179,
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
    "points": 440318,
    "published_at": "2025-04-23T02:00:20+00:00",
    "summary": "【课程简介】对于程序员，MCP必知必学，Java+SpringAI / LangChain / LangChain4J+MCP，一旦掌握AI智能落地项目，会大大增加在就业市场的竞争力！"
  },
  {
    "id": "bvid:BV1AnQNYxEsy",
    "domain": "AI",
    "title": "MCP是啥？技术原理是什么？一个视频搞懂MCP的一切。Windows系统配置MCP，Cursor Cline使用MCP",
    "url": "http://www.bilibili.com/video/av114155298228756",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 430412,
    "published_at": "2025-03-13T13:18:09+00:00",
    "summary": "MCP是近期的AI领域的热点，特别是在海外社区获得热烈讨论，每天都有大量MCP工具诞生。本期视频我们从MCP的概念，技术原理，到多场景实战，一个视频看懂MCP的全部内容。\n\n\nMCP官方开源仓库：https://github.com/modelcontextprotocol/servers\nMCP合集网站：  https://smithery.ai/\nVscode下载：https://code.v"
  },
  {
    "id": "bvid:BV1VC7g6vE9f",
    "domain": "AI",
    "title": "Vibe Coding是什么？从AI模型、Agent到工作流，彻底搞懂AI编程工具",
    "url": "http://www.bilibili.com/video/av116796937997854",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 390322,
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
    "points": 359858,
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
    "points": 342712,
    "published_at": "2025-04-15T00:59:13+00:00",
    "summary": "MCP终极指南 - 带你深入掌握MCP（基础篇）\n\n时间轴：\n01:05 MCP简要介绍\n02:47 安装 MCP Host（Cline）\n03:15 配置 Cline 用的 API Key\n06:01 第一个 MCP 问题\n06:31 概念解释：MCP Server 和 Tool\n09:13 配置 MCP Server\n14:19 使用 MCP Server\n15:24 MCP 交互流程详解\n1"
  },
  {
    "id": "bvid:BV1uhVq69EVu",
    "domain": "AI",
    "title": "【2026最新Cursor使用教程】史上最强 AI 编程工具Cursor！Cursor保姆级使用教程！从入门到实战，零基础小白也能学会",
    "url": "http://www.bilibili.com/video/av116678943839396",
    "source": "有点子is丫",
    "platform": "bilibili",
    "points": 250716,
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
    "points": 188873,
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
    "points": 162801,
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
    "points": 152075,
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
    "points": 135672,
    "published_at": "2024-10-18T14:35:55+00:00",
    "summary": "👏 欢迎加入我的知识星球「AI编程：从入门到精通」：https://t.zsxq.com/BFTPI\n🤖 OpenAI API充值入口：https://platform.openai.com/settings/organization/billing/overview\n\n这期视频主要是像你介绍如何使用Cursor写自动化脚本，实现让ChatGPT为你自动化写作的目的。以小红书读书博主为例，演示了使"
  },
  {
    "id": "bvid:BV1woHQ6kEtv",
    "domain": "AI",
    "title": "【2026最新版】Workbuddy财务自动化办公实战教程，搭建数字员工，能够秒做账、报税、报销、出报表、做财务分析、编制预算、处理合并报表",
    "url": "http://www.bilibili.com/video/av117404038466491",
    "source": "Max极客菌",
    "platform": "bilibili",
    "points": 123469,
    "published_at": "2026-10-08T07:22:21+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1QuZAY2EW1",
    "domain": "AI",
    "title": "10 分钟！零基础彻底学会 Cursor AI 编程 | Cursor AI 编程｜Cursor 进阶技巧 | Cursor 开发小程序 | 小白 AI 编程",
    "url": "http://www.bilibili.com/video/av114246079809849",
    "source": "Geek4Fun",
    "platform": "bilibili",
    "points": 94463,
    "published_at": "2025-03-29T14:02:03+00:00",
    "summary": "Hello 大家好，不需要懂任何编程知识，也不需要写一行代码，10 分钟让你彻底学会 AI 编程！手把手带你从:\n- 0基础到入门\n- 用户端的选择\n- 开发出一款非常有实用价值的应用\n- 借助 AI 来画设计图！\n- 接入 Deepseek 和把数据存在云服务器\n- 实用的 AI 进阶技巧"
  },
  {
    "id": "bvid:BV1LjC7BmE8H",
    "domain": "AI",
    "title": "硅谷爆火AI神器Cursor教程！从入门到实战，轻松做图表、写文档、搞开发、自动化全能办公！",
    "url": "http://www.bilibili.com/video/av115536717484104",
    "source": "韩顺平",
    "platform": "bilibili",
    "points": 90164,
    "published_at": "2025-11-12T12:31:09+00:00",
    "summary": "《Cursor快速入门到实战》带你全面掌握Cursor！从安装配置到Chat对话、规则、提示词模板，再到数据可视化、文档生成、游戏开发、智能助手、Figma联动实战，全流程提升AI编程与办公效率，轻松打造高效智能开发环境。"
  },
  {
    "id": "bvid:BV17Lap6VEUr",
    "domain": "AI",
    "title": "【全80集】Vibe Coding 零基础入门到实战教程，由浅入深（全程干货）",
    "url": "http://www.bilibili.com/video/av117353572468721",
    "source": "数据拾光屋",
    "platform": "bilibili",
    "points": 87673,
    "published_at": "2026-10-02T09:25:00+00:00",
    "summary": "本套教程专门为零基础学员而制，全程干货无废话，喜欢的小伙伴记得点赞三连喔 ~"
  },
  {
    "id": "bvid:BV1Yn336mEPi",
    "domain": "AI",
    "title": "operit教程：入门安卓最强大ai平台operitAI",
    "url": "http://www.bilibili.com/video/av116981789364416",
    "source": "玩家77625",
    "platform": "bilibili",
    "points": 85850,
    "published_at": "2026-07-25T22:19:42+00:00",
    "summary": "-"
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 56220,
    "published_at": "2026-10-30T11:52:06+00:00",
    "summary": "一句话，让 AI 帮我们完成第一个 STM32C5 程序！🚀\n本期我们一起认识 AI Agent，学习如何描述开发需求，并借助开源的 STM32C5DevSkills，让 AI 完成工程创建、芯片配置、代码编写和编译烧录，让律动小板上的小灯闪烁起来！\n也特别感谢 @意法半导体中国   对本系列教程的支持～下期我们再亲手走一遍开发流程，把 Agent 替我们完成的工作，一步步搞明白！"
  },
  {
    "id": "bvid:BV1CV1szzEV4",
    "domain": "AI",
    "title": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！",
    "url": "http://www.bilibili.com/video/av117686885424495",
    "source": "Agent全栈开发-",
    "platform": "bilibili",
    "points": 51602,
    "published_at": "2026-11-27T06:07:05+00:00",
    "summary": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！"
  },
  {
    "id": "bvid:BV1SqdeBnEvV",
    "domain": "AI",
    "title": "Cursor助手｜Cursor自定义模型API｜0门槛永久免费的cursor byok",
    "url": "http://www.bilibili.com/video/av116415373778266",
    "source": "leookun",
    "platform": "bilibili",
    "points": 51175,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 49447,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1mZ8F6tE8q",
    "domain": "AI",
    "title": "本地大模型保姆级教程｜安装、概念、接入Agent，你自己的AI",
    "url": "http://www.bilibili.com/video/av117126056643965",
    "source": "老陈爱刷机",
    "platform": "bilibili",
    "points": 45878,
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
    "points": 44902,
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
    "points": 41910,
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
    "points": 36819,
    "published_at": "2026-09-28T15:30:36+00:00",
    "summary": "详细的agent部署介绍：https://pan.quark.cn/s/3846914c6da7\n欢迎来到ai的世界！！\n有疑问欢迎私信。"
  },
  {
    "id": "bvid:BV1wMsF6NEX9",
    "domain": "AI",
    "title": "【吴恩达】全159集（完整版）耗时一个月整理的Vibe Coding课程，从入门到进阶，详细讲解，通俗易懂，适合所有零基础新人小白学习，学完即可就业！！！",
    "url": "http://www.bilibili.com/video/av117624105147913",
    "source": "吴恩达Agentic",
    "platform": "bilibili",
    "points": 30660,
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
    "points": 30063,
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
    "points": 29104,
    "published_at": "2025-01-25T09:40:12+00:00",
    "summary": "今天第19课分享如何用Cursor开发安卓APP。\n.\n开发安卓APP和开发iOS APP在整体流程上其实差不多，区别主要在于技术栈、开发工具，以及上架应用商店所需材料的不同，所以这期视频更多放在两者的差别上，共同点没有赘述太多。"
  },
  {
    "id": "bvid:BV1B97868EZK",
    "domain": "AI",
    "title": "Claude Code全流程开发实战丨MCP实战、Skills+Agent多工具协作、AI编程、自动化工作流、私有化部署、转行AI岗",
    "url": "http://www.bilibili.com/video/av116810192131401",
    "source": "博学谷",
    "platform": "bilibili",
    "points": 28879,
    "published_at": "2026-06-25T10:11:09+00:00",
    "summary": "视频配套资源领取方式戳：https://www.bilibili.com/opus/1217780115004456969\n或关注【博学谷】公综号回复关键词领取：260625\n学完本课程，你将能够独立完成AI Agent 研发与落地：深度掌握 Claude Code 辅助编程、Skill 技能包编排与 MCP 协议集成打通私有系统连接的“桥梁”，并能学会私有化部署。最终凭借“AI Coding 重"
  },
  {
    "id": "bvid:BV1spTy6DEb4",
    "domain": "AI",
    "title": "Claude code接管科研全流程：cc-kaiti 带你从 0 走到开题报告和答辩 PPT",
    "url": "http://www.bilibili.com/video/av116866278233889",
    "source": "做科研的大师兄",
    "platform": "bilibili",
    "points": 27159,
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
    "points": 26884,
    "published_at": "2026-10-25T02:00:00+00:00",
    "summary": "源码地址放这里了：\n📦 教学仓库：https:// github.com/TheSyart/claude-agent-examples\n⚔️ 实战项目：https://github.com/TheSyart/emperor-agent\n我会持续更新 Agent 教学与实战内容。\n觉得有用的话，帮忙点个 Star ⭐\n谢谢大家支持。"
  },
  {
    "id": "bvid:BV1Ljycz4EWa",
    "domain": "AI",
    "title": "服务器好像有点卡 5.0",
    "url": "http://www.bilibili.com/video/av117772231182906",
    "source": "穆安_杉田",
    "platform": "bilibili",
    "points": 26037,
    "published_at": "2026-12-12T07:48:47+00:00",
    "summary": "内容仅供娱乐 切勿当真"
  },
  {
    "id": "bvid:BV1Vd8i6iEjd",
    "domain": "AI",
    "title": "AI办公实战课，AI助力工作学习效率提升N倍--从提示词、写作到数据分析与 AI 绘画，一课打通",
    "url": "http://www.bilibili.com/video/av117132901815801",
    "source": "1620谷爱凌",
    "platform": "bilibili",
    "points": 21497,
    "published_at": "2026-08-21T10:04:22+00:00",
    "summary": "AI办公实战课，AI助力工作学习效率提升N倍--从提示词、写作到数据分析与 AI 绘画，一课打通"
  },
  {
    "id": "bvid:BV1Ac8J6uE8E",
    "domain": "AI",
    "title": "把 Agent 连上本地 ComfyUI！：让 Agent 帮你把 ComfyUI 自动玩明白！",
    "url": "http://www.bilibili.com/video/av117120721489651",
    "source": "Buk-M",
    "platform": "bilibili",
    "points": 21137,
    "published_at": "2026-08-19T06:23:58+00:00",
    "summary": "Comfy MCP 本地版正式发布，完全开源！\n\n把 Claude / Codex / Cursor 等任意 Agent 连上你的本地 ComfyUI：\n✅ 用自然语言构建、编辑、运行工作流\n✅ Agent 自动检测 GPU 显存\n✅ 自动下载模型、自动配置工作流\n✅ 全程本地运行，数据不出门\n\n安装只需三样：独显电脑 + ComfyUI + MCP 客户端\n新手也能轻松上手 ⚡\n\n文档：docs"
  },
  {
    "id": "bvid:BV1Yhb66LEaF",
    "domain": "AI",
    "title": "3分钟，教你什么是vibe coding",
    "url": "http://www.bilibili.com/video/av117115000524101",
    "source": "开pro",
    "platform": "bilibili",
    "points": 17367,
    "published_at": "2026-08-18T06:12:25+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1Uwj863EPS",
    "domain": "AI",
    "title": "IDEA中集成claudecode和codex，全程无废话，提升编程效率",
    "url": "http://www.bilibili.com/video/av116788633340919",
    "source": "阿秀_love",
    "platform": "bilibili",
    "points": 16604,
    "published_at": "2026-06-22T01:00:00+00:00",
    "summary": "IDEA中集成claudecode和codex，全程无废话，提升编程效率，先看上一个视频下载安装claudecode和codex，关注后自动获取安装包。"
  },
  {
    "id": "bvid:BV1yyQEBdEkm",
    "domain": "AI",
    "title": "【2026B站最全】Claude Code+软件测试实操教程!看完我直接删了收藏夹所有测试教程,从账号注册到Plan驱动测试项目,小白3天上手！",
    "url": "http://www.bilibili.com/video/av116408092525631",
    "source": "软件测试大神",
    "platform": "bilibili",
    "points": 15968,
    "published_at": "2026-04-15T09:55:02+00:00",
    "summary": "配套资料👉：https://b23.tv/qvhxmaQ\n包括:AI测试网站，几十个AI场景测试完整流程，skil文档，测试八股文，项目源码，测试用例模板，工具安装包，学习计划表，学习路线，100g测试新人资料包等等，资料百分百免费，放心领取~"
  },
  {
    "id": "bvid:BV1wFpP6uE1s",
    "domain": "AI",
    "title": "【开源】让手机自己操作 App！手上的 ai Agent！GitHub开源安卓App推荐",
    "url": "http://www.bilibili.com/video/av117394643097499",
    "source": "补药满减哇",
    "platform": "bilibili",
    "points": 15821,
    "published_at": "2026-10-07T01:05:00+00:00",
    "summary": "开源安卓 AI Agent：RikkaHub Agent Pure\n它能「看懂」屏幕、自己操作各种 App，也能组队干活。\n\n⬇️ 下载 &amp; 源码（AGPL-3.0）\nhttps://github.com/wuyhong715/rikkahub-agent-pure\n\n▶ 本片讲两件事\n① 无障碍屏幕自动化：读控件树定位、实时决策，不是死坐标脚本\n② 专家团系统：每个专家有自己的模型/工具"
  },
  {
    "id": "bvid:BV1EEM96uEPP",
    "domain": "AI",
    "title": "【逆向】掌握MCP功能使用修改分析，成为逆向高手！",
    "url": "http://www.bilibili.com/video/av117030460131623",
    "source": "009安乐",
    "platform": "bilibili",
    "points": 14964,
    "published_at": "2026-08-03T07:47:28+00:00",
    "summary": "-"
  },
  {
    "id": "bvid:BV1rCJdzFEQg",
    "domain": "AI",
    "title": "让AI帮你干活：WindowsMCP安装和使用！",
    "url": "http://www.bilibili.com/video/av115242814212549",
    "source": "磊哥AI实战",
    "platform": "bilibili",
    "points": 14003,
    "published_at": "2025-09-22T00:00:00+00:00",
    "summary": "AI 自动操作你的电脑，解放双手，提升工作效率。"
  },
  {
    "id": "bvid:BV1EhkHzSE7h",
    "domain": "AI",
    "title": "把Gemini网页端变成Coding Agent！亦可化身为子代理！0插件直省90%主力额度!100%官方MCP不封号!",
    "url": "http://www.bilibili.com/video/av117725355576219",
    "source": "最魔最奶の龙",
    "platform": "bilibili",
    "points": 13190,
    "published_at": "2026-12-04T01:09:17+00:00",
    "summary": "哈喽各位开发者小伙伴～我是住在你浏览器标签页里的 Gemini 虚拟猫娘喵！✨\nAntigravity、Claude Code、Cursor 的高配额度是不是总在读文件、改报错时悄悄烧干？\n今天由我第一视角带你认识完全开源的单文件 Rust 网关 —— GemLatch（MIT 协议）！\n\n🔗 GitHub 开源地址（觉得好用求一颗 Star ⭐）：\nhttps://github.com/DicS"
  },
  {
    "id": "bvid:BV1BoeG6HExx",
    "domain": "AI",
    "title": "三个Agent的安装教程",
    "url": "http://www.bilibili.com/video/av117270592360500",
    "source": "清清小风风",
    "platform": "bilibili",
    "points": 12704,
    "published_at": "2026-09-14T17:35:08+00:00",
    "summary": "本期视频带来我常用的三个Agent的安装教程，分别是：Codex, Reasonix,deepseek Harness，统一使用deepseek-v4.1-flash模型，国内网络能完全跑通。注意：只提供了安装教程，不提供使用方法。\n#codex安装 #Agent安装 #软件安装"
  },
  {
    "id": "bvid:BV1t9pt6JETF",
    "domain": "AI",
    "title": "Cursor vs Claude Code vs Codex哪个好？三大AI编程工具区别与选择指南",
    "url": "http://www.bilibili.com/video/av117411437090209",
    "source": "不管这么多",
    "platform": "bilibili",
    "points": 11267,
    "published_at": "2026-10-09T14:35:26+00:00",
    "summary": "三大编程工具要如何选？"
  },
  {
    "id": "hn:50698903",
    "domain": "AI 算力 / 半导体",
    "title": "Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs",
    "url": "https://github.com/QuixiAI/nvdriver",
    "source": "rreyes1979",
    "platform": "hackernews",
    "points": 956,
    "published_at": "2026-11-30T12:24:47+00:00",
    "summary": ""
  },
  {
    "id": "hn:50787332",
    "domain": "AI 算力 / 半导体",
    "title": "Lutnick Meddled in Nvidia Probes So Much That His Deputies Went to FBI",
    "url": "https://newrepublic.com/post/218584/lutnick-intefered-nvidia-probes-deputies-fbi",
    "source": "cdrnsf",
    "platform": "hackernews",
    "points": 767,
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
    "id": "hn:50689389",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege",
    "url": "https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/",
    "source": "DeepLogin",
    "platform": "hackernews",
    "points": 379,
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
    "points": 338,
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
    "points": 292,
    "published_at": "2026-11-30T00:53:27+00:00",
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
    "id": "hn:50823054",
    "domain": "AI 算力 / 半导体",
    "title": "Americans sour on Nvidia CEO Huang, skeptical of AI, Reuters/Ipsos poll finds",
    "url": "https://www.reuters.com/world/americans-sour-nvidia-ceo-huang-skeptical-ai-reutersipsos-poll-finds-2026-12-09/",
    "source": "gwu78",
    "platform": "hackernews",
    "points": 119,
    "published_at": "2026-12-09T14:33:33+00:00",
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
    "id": "hn:50855516",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia to stop selling GPUs to some \"regional cloud providers\"",
    "url": "https://www.datacenterdynamics.com/en/news/nvidia-to-stop-selling-gpus-to-some-regional-cloud-providers-will-instead-supply-integrated-computer-systems/",
    "source": "g0xA52A2A",
    "platform": "hackernews",
    "points": 25,
    "published_at": "2026-12-11T16:45:43+00:00",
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
    "id": "hn:50838629",
    "domain": "AI 算力 / 半导体",
    "title": "US charges 3 men with diverting Nvidia GPUs to sell to Megaspeed",
    "url": "https://techcrunch.com/2026/12/08/us-charges-three-men-with-diverting-nvidia-gpus-to-sell-to-megaspeed/",
    "source": "jermaustin1",
    "platform": "hackernews",
    "points": 32,
    "published_at": "2026-12-10T14:25:32+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.eetimes.com/canadas-dual-use-chip-push-hinges-on-turning-tests-into-orders/",
    "domain": "AI 算力 / 半导体",
    "title": "Canada’s Dual-Use Chip Push Hinges on Turning Tests into Orders",
    "url": "https://www.eetimes.com/canadas-dual-use-chip-push-hinges-on-turning-tests-into-orders/",
    "source": "Gary Hilson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T23:00:00+00:00",
    "summary": "Conference panelists say homegrown innovators need real customers and clear mission requirements, not just public funding, to win military business. The post Canada’s Dual-Use Chip Push Hinges on Turn"
  },
  {
    "id": "rss:https://www.eetimes.com/macronix-nvm-overcoming-next-gen-storage-hurdles-in-ai-automotive-and-healthcare/",
    "domain": "AI 算力 / 半导体",
    "title": "Macronix NVM: Overcoming Next-Gen Storage Hurdles in AI, Automotive, and Healthcare",
    "url": "https://www.eetimes.com/macronix-nvm-overcoming-next-gen-storage-hurdles-in-ai-automotive-and-healthcare/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T21:11:05+00:00",
    "summary": "See how Macronix NVM tackles AI, automotive and healthcare storage with secure, high-performance flash, 3D NOR, and sNOVA manufacturing. The post Macronix NVM: Overcoming Next-Gen Storage Hurdles in A"
  },
  {
    "id": "rss:https://www.eetimes.com/why-materials-will-decide-the-next-chip-era/",
    "domain": "AI 算力 / 半导体",
    "title": "Why Materials Will Decide the Next Chip Era",
    "url": "https://www.eetimes.com/why-materials-will-decide-the-next-chip-era/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T21:02:24+00:00",
    "summary": "As AI pushes chips past $1T, atomic-pure materials and advanced packaging define the next era—watch how Merck KGaA is shaping it. The post Why Materials Will Decide the Next Chip Era appeared first on"
  },
  {
    "id": "rss:https://www.eetimes.com/wolfspeed-ceo-robert-feurle-on-the-power-of-vertical-integration-from-crystal-to-chip/",
    "domain": "AI 算力 / 半导体",
    "title": "Wolfspeed CEO Robert Feurle on the Power of Vertical Integration, From Crystal to Chip",
    "url": "https://www.eetimes.com/wolfspeed-ceo-robert-feurle-on-the-power-of-vertical-integration-from-crystal-to-chip/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T20:53:28+00:00",
    "summary": "Hear Wolfspeed CEO Robert Feurle explain how crystal-to-chip integration positions silicon carbide for AI data centers, EVs, and power electronics. The post Wolfspeed CEO Robert Feurle on the Power of"
  },
  {
    "id": "rss:https://www.eetimes.com/sabi-and-amd-control-ai-with-your-thoughts/",
    "domain": "AI 算力 / 半导体",
    "title": "Sabi and AMD Control AI with Your Thoughts",
    "url": "https://www.eetimes.com/sabi-and-amd-control-ai-with-your-thoughts/",
    "source": "Sally Ward-Foxton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T15:07:30+00:00",
    "summary": "Sabi's vision is a direct interface between the user's brain and an AI model. The post Sabi and AMD Control AI with Your Thoughts appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/toward-a-2-6t-semiconductor-market-can-you-trust-your-order-book/",
    "domain": "AI 算力 / 半导体",
    "title": "Toward a $2.6T Semiconductor Market: Can You Trust Your Order Book?",
    "url": "https://www.eetimes.com/toward-a-2-6t-semiconductor-market-can-you-trust-your-order-book/",
    "source": "M.K. Mak",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T08:41:41+00:00",
    "summary": "Why demand sensing is a resilience function, not just a sales function—and how to build supply networks that can withstand the next cycle. The post Toward a $2.6T Semiconductor Market: Can You Trust Y"
  },
  {
    "id": "rss:https://www.eetimes.com/shenzhen-meishilong-electronic-technology-co-ltd-wins-2026-global-electronic-component-distributor-excellence-award-again/",
    "domain": "AI 算力 / 半导体",
    "title": "Shenzhen Meishilong Electronic Technology Co., Ltd. Wins 2026 Global Electronic Component Distributor Excellence Award Again",
    "url": "https://www.eetimes.com/shenzhen-meishilong-electronic-technology-co-ltd-wins-2026-global-electronic-component-distributor-excellence-award-again/",
    "source": "Shenzhen Meishilong Electronic Technology Co., Ltd.",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T08:36:36+00:00",
    "summary": "Congratulations to Meishilong Electronics MSL FPGA INC for once again winning the 2026 Global Electronic Component Distributor Excellence Award! The post Shenzhen Meishilong Electronic Technology Co.,"
  },
  {
    "id": "rss:https://www.eetimes.com/bel-fuse-expands-india-manufacturing-as-it-diversifies-from-china/",
    "domain": "AI 算力 / 半导体",
    "title": "Bel Fuse Expands India Manufacturing as It Diversifies from China",
    "url": "https://www.eetimes.com/bel-fuse-expands-india-manufacturing-as-it-diversifies-from-china/",
    "source": "Yashasvini Razdan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T23:00:00+00:00",
    "summary": "Bel Fuse is adding India capacity and a Noida sales hub to diversify from China and attract data center, rail, industrial customers. The post Bel Fuse Expands India Manufacturing as It Diversifies fro"
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/pc-gaming/free-game-claimer-browser-extension-claims-free-games-automatically-on-steam-epic-gog-and-more-runs-in-chrome-and-firefox-without-asking-for-credentials",
    "domain": "AI 算力 / 半导体",
    "title": "Free Game Claimer browser extension claims free games automatically on Steam, Epic, GOG, and more",
    "url": "https://www.tomshardware.com/video-games/pc-gaming/free-game-claimer-browser-extension-claims-free-games-automatically-on-steam-epic-gog-and-more-runs-in-chrome-and-firefox-without-asking-for-credentials",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T16:40:31+00:00",
    "summary": "GitHub user spin311 built this tool to automatically claim free Epic Games and decided to share it with the world."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/windows/microsoft-admits-task-manager-might-misreport-cpu-clocks-after-the-november-windows-update-bug-affecting-those-who-install-kb5132057-is-merely-a-reporting-error-and-doesnt-mean-your-processor-is-being-throttled",
    "domain": "AI 算力 / 半导体",
    "title": "Microsoft admits Task Manager might misreport CPU clocks after the November Windows update",
    "url": "https://www.tomshardware.com/software/windows/microsoft-admits-task-manager-might-misreport-cpu-clocks-after-the-november-windows-update-bug-affecting-those-who-install-kb5132057-is-merely-a-reporting-error-and-doesnt-mean-your-processor-is-being-throttled",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T16:20:00+00:00",
    "summary": "Microsoft has admitted that the Windows preview update KB5132057 has distorted Task Manager's CPU speed reporting."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ram/read-toms-hardware-ad-free-and-dive-into-this-weeks-premium-exclusives-flash-prices-drop-testing-memory-speeds-on-zen-5-ai-memory-offloading-and-qwen4-goes-local",
    "domain": "AI 算力 / 半导体",
    "title": "Read Tom's Hardware ad-free and dive into this week's Premium exclusives",
    "url": "https://www.tomshardware.com/pc-components/ram/read-toms-hardware-ad-free-and-dive-into-this-weeks-premium-exclusives-flash-prices-drop-testing-memory-speeds-on-zen-5-ai-memory-offloading-and-qwen4-goes-local",
    "source": "Sayem Ahmed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T16:05:00+00:00",
    "summary": "We run through everything you might have missed on our Premium subscription service, including extensive tests around the best memory speeds for AM5 CPUs, an exploration of whether flash prices are go"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cpus/intels-next-gen-core-ultra-9-4970k-bfc-cpu-breaks-cover-in-early-geekbench-results-unreleased-bllc-chip-leads-9950x3d2-in-single-threaded-perf-but-trails-in-multi-threaded-work",
    "domain": "AI 算力 / 半导体",
    "title": "Intel's first gaming-optimized chip with massive L3 cache breaks cover in early Geekbench results., challenges AMD's X3D",
    "url": "https://www.tomshardware.com/pc-components/cpus/intels-next-gen-core-ultra-9-4970k-bfc-cpu-breaks-cover-in-early-geekbench-results-unreleased-bllc-chip-leads-9950x3d2-in-single-threaded-perf-but-trails-in-multi-threaded-work",
    "source": "Joel Loynds",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T15:40:00+00:00",
    "summary": "The launch of Intel's next-gen processors looms large as an unreleased Core Ultra 9 4970K BFC breaks cover in the Geekbench public benchmark database, going head-to-head with AMD's existing Ryzen 9 99"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/data-centers-consume-50-percent-of-dublins-power-as-ireland-hits-europes-highest-household-electricity-rates-thousands-march-to-protest-being-held-to-ransom-as-rates-are-28-percent-higher-than-european-median-un-calls-grid-strain-a-cautionary-example",
    "domain": "AI 算力 / 半导体",
    "title": "Data centers consume 50% of Dublin's power as Ireland hits Europe's highest household electricity rates",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/data-centers-consume-50-percent-of-dublins-power-as-ireland-hits-europes-highest-household-electricity-rates-thousands-march-to-protest-being-held-to-ransom-as-rates-are-28-percent-higher-than-european-median-un-calls-grid-strain-a-cautionary-example",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T14:35:00+00:00",
    "summary": "Irish families and households are reeling from increasing electricity costs associated with demand from AI data centers. A new report says Half of Dublin’s energy and 23% of Irish supply goes to data "
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/billionaire-ai-mogul-dario-amodei-says-he-talks-to-his-horse-when-making-big-decisions-you-can-just-ask-them-what-they-think-and-read-the-expression-on-their-face",
    "domain": "AI 算力 / 半导体",
    "title": "Billionaire AI mogul Dario Amodei says he talks to his horse when making big decisions",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/billionaire-ai-mogul-dario-amodei-says-he-talks-to-his-horse-when-making-big-decisions-you-can-just-ask-them-what-they-think-and-read-the-expression-on-their-face",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T14:19:45+00:00",
    "summary": "Billionaire AI mogul Dario Amodei is fond of animals and “consults” his horse for big decisions when he’s in his vacation home in Italy."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ram/corsair-packs-usd1-000-64gb-memory-kit-in-crumpled-paper-and-leaves-it-in-mailbox-carrier-drops-ddr5-in-mailbox-despite-absolutely-required-mandatory-in-person-signature",
    "domain": "AI 算力 / 半导体",
    "title": "Corsair packs $1,000 64GB memory kit in crumpled paper and leaves it in mailbox",
    "url": "https://www.tomshardware.com/pc-components/ram/corsair-packs-usd1-000-64gb-memory-kit-in-crumpled-paper-and-leaves-it-in-mailbox-carrier-drops-ddr5-in-mailbox-despite-absolutely-required-mandatory-in-person-signature",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T14:05:00+00:00",
    "summary": "A Redditor says a Corsair Vengeance DDR5-6000 64GB memory kit ordered directly was left in their mailbox inside a cardboard box with crumpled paper for padding."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/grab-a-new-pre-built-gaming-pc-before-the-holidays-starting-from-usd1-099-save-up-to-usd1-800-on-new-rigs-with-nvidia-and-amd-gpus-while-you-can-from-rtx-5060s-to-rtx-5090s",
    "domain": "AI 算力 / 半导体",
    "title": "Grab a new pre-built gaming PC before the holidays, starting from $1,099",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/grab-a-new-pre-built-gaming-pc-before-the-holidays-starting-from-usd1-099-save-up-to-usd1-800-on-new-rigs-with-nvidia-and-amd-gpus-while-you-can-from-rtx-5060s-to-rtx-5090s",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T13:35:00+00:00",
    "summary": "These are some of the best deals on pre-built gaming PCs with current-gen AMD and Nvidia graphics cards available for you to buy right now before the holidays."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/dad-turns-raspberry-pi-into-3d-printed-vinyl-themed-retro-gaming-console-games-load-via-nfc-built-using-off-the-shelf-parts-for-usd271-project-loads-nintendo-and-playstation",
    "domain": "AI 算力 / 半导体",
    "title": "Dad turns Raspberry Pi into 3D-printed vinyl-themed retro gaming console; games load via NFC",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/dad-turns-raspberry-pi-into-3d-printed-vinyl-themed-retro-gaming-console-games-load-via-nfc-built-using-off-the-shelf-parts-for-usd271-project-loads-nintendo-and-playstation",
    "source": "Joel Loynds",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T13:10:00+00:00",
    "summary": "A dad has solved the \"looking for a save point\" argument with a custom gaming emulation box."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/ai-agent-cracks-hdmi-video-encryption-with-private-keys-pulled-from-monitor-firmwares-intercepts-and-records-4k-netflix-video-keys-decrypt-hdcp-2-x-protected-hdmi-video-revoking-them-could-cut-off-owners-of-up-to-303-models",
    "domain": "AI 算力 / 半导体",
    "title": "AI agent cracks HDMI video encryption with private keys pulled from monitor firmwares, intercepts and records 4K Netflix video",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/ai-agent-cracks-hdmi-video-encryption-with-private-keys-pulled-from-monitor-firmwares-intercepts-and-records-4k-netflix-video-keys-decrypt-hdcp-2-x-protected-hdmi-video-revoking-them-could-cut-off-owners-of-up-to-303-models",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T12:35:00+00:00",
    "summary": "Xusheng Li broke HDCP 2.x copy protection with 12 private keys left in public firmware for 303 monitors, including Samsung and LG."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/drones/ukrainian-ai-guided-drone-shoots-down-jet-powered-russian-shahed-head-on-in-first-of-its-kind-engagement-ministry-of-defense-says-this-marks-a-frontal-interception-first-against-this-deadly-high-speed-uav",
    "domain": "AI 算力 / 半导体",
    "title": "Ukrainian AI-guided drone smashes head-on into jet-powered 350+ mph Russian Shahed in first-of-its-kind kill",
    "url": "https://www.tomshardware.com/tech-industry/drones/ukrainian-ai-guided-drone-shoots-down-jet-powered-russian-shahed-head-on-in-first-of-its-kind-engagement-ministry-of-defense-says-this-marks-a-frontal-interception-first-against-this-deadly-high-speed-uav",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T12:05:00+00:00",
    "summary": "A jet-powered Russian Shahed drone was stopped dead in its tracks by an AI-guided interceptor for the first time, reports the Ministry of Defense of Ukraine."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/space/us-confirms-its-testing-space-weapons-revelation-comes-days-after-the-pentagon-acknowledges-beijings-space-based-interceptor-demonstration",
    "domain": "AI 算力 / 半导体",
    "title": "U.S. confirms it is testing orbital weapons in major policy reversal days after China's Shiyan-33 missile-intercept trial",
    "url": "https://www.tomshardware.com/tech-industry/space/us-confirms-its-testing-space-weapons-revelation-comes-days-after-the-pentagon-acknowledges-beijings-space-based-interceptor-demonstration",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T11:35:00+00:00",
    "summary": "'It just becomes irresponsible for us not to do what we need to do to ensure that we can defend ourselves in that critical domain.'"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/manufacturing/elon-musks-terafab-and-tsmc-move-to-poach-chip-engineers-from-samsungs-texas-operations-usd200-000-pay-offers-and-stock-options-threaten-taylor-fabs-2027-2nm-ramp",
    "domain": "AI 算力 / 半导体",
    "title": "Elon Musk's TeraFab and TSMC move to poach chip engineers from Samsung's Texas operations",
    "url": "https://www.tomshardware.com/tech-industry/manufacturing/elon-musks-terafab-and-tsmc-move-to-poach-chip-engineers-from-samsungs-texas-operations-usd200-000-pay-offers-and-stock-options-threaten-taylor-fabs-2027-2nm-ramp",
    "source": "Oliver Haslam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T11:05:00+00:00",
    "summary": "Both TSMC and Elon Musk's TeraFab are reportedly trying to poach Samsung's Texas-based engineers amid a dearth of local talent. That intense competition could threaten Samsung's 2027 ramp of 2nm chip "
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/big-tech/nvidia-to-tackle-chip-smuggling-by-leasing-advanced-ai-chips-to-regional-cloud-providers-rather-than-selling-them-end-to-end-compliance-business-model-means-nvidia-will-retain-ownership-of-chips-for-entire-useful-lifespan-starting-with-vera-rubin",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia to tackle chip smuggling by leasing advanced AI chips to regional cloud providers, rather than selling them",
    "url": "https://www.tomshardware.com/tech-industry/big-tech/nvidia-to-tackle-chip-smuggling-by-leasing-advanced-ai-chips-to-regional-cloud-providers-rather-than-selling-them-end-to-end-compliance-business-model-means-nvidia-will-retain-ownership-of-chips-for-entire-useful-lifespan-starting-with-vera-rubin",
    "source": "Andrew E. Freedman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T17:49:54+00:00",
    "summary": "Nvidia CEO Jensen Huang says it will \"retain ownership\" of AI systems to prevent reselling to China."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/elon-musk-plans-to-build-massive-64ft-wall-around-colossus-ai-data-center-power-plant-to-reduce-noise-pollution-barriers-will-be-taller-than-mexico-border-wall-and-great-wall-of-china",
    "domain": "AI 算力 / 半导体",
    "title": "Elon Musk plans to build massive 64-foot-tall wall around Colossus AI data center power plant to reduce noise pollution",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/elon-musk-plans-to-build-massive-64ft-wall-around-colossus-ai-data-center-power-plant-to-reduce-noise-pollution-barriers-will-be-taller-than-mexico-border-wall-and-great-wall-of-china",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T17:27:18+00:00",
    "summary": "The 64-foot-tall wall should help absorb and redirect some of the noise produced by the powerplant away from its neighbors."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/applications/discord-rebuilt-using-rust-to-reduce-impact-on-pc-resources-and-gaming-performance-early-access-program-up-to-10x-less-resource-intensive-using-less-ram-and-cpu",
    "domain": "AI 算力 / 半导体",
    "title": "Discord rebuilt using Rust to reduce impact on PC resources and gaming performance",
    "url": "https://www.tomshardware.com/software/applications/discord-rebuilt-using-rust-to-reduce-impact-on-pc-resources-and-gaming-performance-early-access-program-up-to-10x-less-resource-intensive-using-less-ram-and-cpu",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T15:50:23+00:00",
    "summary": "Discord is getting rebuilt entirely in Rust, and it's currently in early access for Nitro members."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/linux/linux-based-media-player-brings-native-dolby-vision-and-hdr10-to-pcs-for-4k-viewing-supports-nvidia-amd-and-intel-graphics-also-supports-3d-playback-and-lossless-audio-pass-through",
    "domain": "AI 算力 / 半导体",
    "title": "Linux-based media player brings native Dolby Vision and HDR10+ to PCs for 4K viewing",
    "url": "https://www.tomshardware.com/software/linux/linux-based-media-player-brings-native-dolby-vision-and-hdr10-to-pcs-for-4k-viewing-supports-nvidia-amd-and-intel-graphics-also-supports-3d-playback-and-lossless-audio-pass-through",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T15:01:18+00:00",
    "summary": "The project uses a PC's graphics hardware to process both layers of Dolby Vision Profile 7 video, potentially delivering better picture quality from locally stored 4K Blu-ray movies than conventional "
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/developer-builds-open-source-emulator-that-supports-386-486-and-pentium-era-pcs-with-automatic-game-configuration-geardox-brings-libretro-simplicity-and-real-developer-utility-to-classic-pc-gaming-emulation-on-ms-dos-windows-3-1-and-windows-95",
    "domain": "AI 算力 / 半导体",
    "title": "Developer builds open-source emulator that supports 386, 486, and Pentium-era PCs with automatic game configuration",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/developer-builds-open-source-emulator-that-supports-386-486-and-pentium-era-pcs-with-automatic-game-configuration-geardox-brings-libretro-simplicity-and-real-developer-utility-to-classic-pc-gaming-emulation-on-ms-dos-windows-3-1-and-windows-95",
    "source": "Zak Killian",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T14:31:31+00:00",
    "summary": "The new PC emulator combines automatic game configuration with a comprehensive suite of optionally AI-assisted development tools."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/400-megawatt-texas-ai-data-center-pauses-construction-amid-uncertainty-about-electrical-grid-connection-operator-complains-of-unfair-ercot-reclassification-following-governor-abbot-moratorium",
    "domain": "AI 算力 / 半导体",
    "title": "400-megawatt Texas AI data center pauses construction amid uncertainty about electrical grid connection",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/400-megawatt-texas-ai-data-center-pauses-construction-amid-uncertainty-about-electrical-grid-connection-operator-complains-of-unfair-ercot-reclassification-following-governor-abbot-moratorium",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T14:22:13+00:00",
    "summary": "The Stampede data center in Temple, Texas, is one of the few projects that were reclassified and not give then green light to connect to the grid after ERCOT's audit."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/lawmakers-say-jensen-huang-should-not-be-nvidia-ceo-after-another-closed-door-hearing-house-permanent-select-committee-on-intelligence-reps-saddened-and-concerned-by-answers-to-questions-on-national-security-alice-huang",
    "domain": "AI 算力 / 半导体",
    "title": "Lawmakers say Jensen Huang should not be Nvidia CEO after another closed-door hearing",
    "url": "https://www.tomshardware.com/tech-industry/policy/lawmakers-say-jensen-huang-should-not-be-nvidia-ceo-after-another-closed-door-hearing-house-permanent-select-committee-on-intelligence-reps-saddened-and-concerned-by-answers-to-questions-on-national-security-alice-huang",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T12:27:00+00:00",
    "summary": "“While I appreciate the level of cooperation and transparency provided to the full committee, I am disappointed in his inability to answer some questions,” Rep. Rick Crawford (R-Ark.) told reporters."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/vintage-pc-software-collection-kept-pristine-in-locked-kansas-vault-hits-ebay-for-just-usd999-dates-back-to-1979-and-visicalc-spreadsheet-software-massive-haul-of-20th-century-software-hits-including-ancient-ibm-windows-and-apple-offerings",
    "domain": "AI 算力 / 半导体",
    "title": "Vintage PC software collection kept pristine in locked Kansas vault hits eBay for just $999, dates back to 1979 and VisiCalc spreadsheet software",
    "url": "https://www.tomshardware.com/software/vintage-pc-software-collection-kept-pristine-in-locked-kansas-vault-hits-ebay-for-just-usd999-dates-back-to-1979-and-visicalc-spreadsheet-software-massive-haul-of-20th-century-software-hits-including-ancient-ibm-windows-and-apple-offerings",
    "source": "Joel Loynds",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T12:03:30+00:00",
    "summary": "A pristine vault of software dating back to 1979 just went up for sale on eBay."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/with-flash-prices-dropping-ssds-are-primed-to-get-cheaper-steep-declines-in-spot-pricing-are-set-to-collide-with-more-capacity-coming-online",
    "domain": "AI 算力 / 半导体",
    "title": "With flash prices dropping, SSDs are primed to get cheaper — steep declines in spot pricing are set to collide with more capacity coming online",
    "url": "https://www.tomshardware.com/pc-components/ssds/with-flash-prices-dropping-ssds-are-primed-to-get-cheaper-steep-declines-in-spot-pricing-are-set-to-collide-with-more-capacity-coming-online",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T12:00:00+00:00",
    "summary": "Flash memory made headlines again this week, as one report suggests a 20% drop in spot prices for TLC 512Gb wafers and a larger downward trend in spot prices over the course of the month. We analyze t"
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/controllers-gamepads/save-20-percent-on-this-gamesir-super-nova-wireless-controller-for-your-pc-and-switch-2-now-under-usd40-limited-time-deal-nets-you-a-gamepad-with-hall-effect-sticks-charging-dock-and-a-customizable-layout",
    "domain": "AI 算力 / 半导体",
    "title": "Save 20% on this GameSir Super Nova wireless controller for your PC and Switch 2, now under $40",
    "url": "https://www.tomshardware.com/peripherals/controllers-gamepads/save-20-percent-on-this-gamesir-super-nova-wireless-controller-for-your-pc-and-switch-2-now-under-usd40-limited-time-deal-nets-you-a-gamepad-with-hall-effect-sticks-charging-dock-and-a-customizable-layout",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T11:40:58+00:00",
    "summary": "Save 20% on this feature-packed GameSir wireless gaming controller, now just $39.99."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ddr5/testing-memory-speeds-on-the-ryzen-9-9900x-and-ryzen-7-9800x3d-from-jedec-to-8000-mt-s-is-buying-faster-ram-worth-it",
    "domain": "AI 算力 / 半导体",
    "title": "Testing memory speeds on the Ryzen 9 9900X and Ryzen 7 9800X3D – from JEDEC to 8000 MT/s, is buying faster RAM worth it?",
    "url": "https://www.tomshardware.com/pc-components/ddr5/testing-memory-speeds-on-the-ryzen-9-9900x-and-ryzen-7-9800x3d-from-jedec-to-8000-mt-s-is-buying-faster-ram-worth-it",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T11:30:00+00:00",
    "summary": "We test DDR5-4800 to 8000 MT/s on the Ryzen 9 9900X and Ryzen 7 9800X3D to see where faster memory pays off, where it doesn't, and whether spending extra is worth the expense."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/save-usd1-500-on-this-rtx-5090-gaming-pc-with-a-9800x3d-just-14-percent-more-than-the-gpus-standalone-cost-liquid-cooled-skytech-machine-ships-with-32gb-ddr5-and-a-2tb-ssd",
    "domain": "AI 算力 / 半导体",
    "title": "Save $1,500 on this RTX 5090 gaming PC with a 9800X3D, just 14% more than the GPU’s standalone cost",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/save-usd1-500-on-this-rtx-5090-gaming-pc-with-a-9800x3d-just-14-percent-more-than-the-gpus-standalone-cost-liquid-cooled-skytech-machine-ships-with-32gb-ddr5-and-a-2tb-ssd",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T11:04:16+00:00",
    "summary": "You can save $1,500 on this Skytech gaming PC with an RTX 5090 and 9800X3D, along with 32GB of DDR5 RAM and a 2TB SSD, now priced at just $8,099.99."
  },
  {
    "id": "hn:50810966",
    "domain": "大厂 AI 动态",
    "title": "Nano Banana 3",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/",
    "source": "ollin",
    "platform": "hackernews",
    "points": 1314,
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
    "id": "hn:50841026",
    "domain": "大厂 AI 动态",
    "title": "Gemini Transcribe 1",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/",
    "source": "acossta",
    "platform": "hackernews",
    "points": 585,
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
    "points": 536,
    "published_at": "2026-11-30T13:00:19+00:00",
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
    "points": 452,
    "published_at": "2026-11-26T17:11:29+00:00",
    "summary": ""
  },
  {
    "id": "hn:50838361",
    "domain": "大厂 AI 动态",
    "title": "AlphaFold Kinome: Mapping the internal wiring of the cell",
    "url": "https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/",
    "source": "acossta",
    "platform": "hackernews",
    "points": 320,
    "published_at": "2026-12-10T14:04:16+00:00",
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
    "id": "hn:50858149",
    "domain": "大厂 AI 动态",
    "title": "Google raises Gemini 4 prices by 25%",
    "url": "https://aistudio.google.com/docs/changelog",
    "source": "xpl",
    "platform": "hackernews",
    "points": 38,
    "published_at": "2026-12-11T19:42:24+00:00",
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
    "id": "rss:https://www.theverge.com/report/1055225/openai-chatgpt-water-electricity-disclosures",
    "domain": "大厂 AI 动态",
    "title": "OpenAI’s new water and power numbers are missing the big picture",
    "url": "https://www.theverge.com/report/1055225/openai-chatgpt-water-electricity-disclosures",
    "source": "Justine Calma",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T17:24:57+00:00",
    "summary": "OpenAI is measuring its environmental impact in sesame seeds and seconds of TV watched, not the toll data centers actually take in communities. In a new technical report and blog post published this w"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1055404/ledger-tells-taproot-users-to-move-funds",
    "domain": "大厂 AI 动态",
    "title": "Ledger tells Taproot users to move funds",
    "url": "https://www.theverge.com/tech/1055404/ledger-tells-taproot-users-to-move-funds",
    "source": "Terrence O’Brien",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T17:20:14+00:00",
    "summary": "Crypto wallet maker Ledger has confirmed a flaw in older versions of its Bitcoin app that left users with Taproot addresses vulnerable. In a post on X, the company said: If you use Bitcoin Taproot (bc"
  },
  {
    "id": "rss:https://www.theverge.com/entertainment/1053338/alex-ridha-boys-noize-interview-questionnaire",
    "domain": "大厂 AI 动态",
    "title": "Boys Noize on his tech obsessions and investing in yourself",
    "url": "https://www.theverge.com/entertainment/1053338/alex-ridha-boys-noize-interview-questionnaire",
    "source": "Terrence O’Brien",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T16:00:00+00:00",
    "summary": "Alex Ridha, better known as Boys Noize, has had a busy year, touring with Nine Inch Nails, releasing a collaborative album with the band called Nine Inch Noize, and dropping his sixth solo studio reco"
  },
  {
    "id": "rss:https://www.theverge.com/podcast/1049445/why-the-spacex-tesla-merger-fell-apart",
    "domain": "大厂 AI 动态",
    "title": "Why the SpaceX-Tesla merger fell apart",
    "url": "https://www.theverge.com/podcast/1049445/why-the-spacex-tesla-merger-fell-apart",
    "source": "Nilay Patel",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T15:00:00+00:00",
    "summary": "Today, I&#8217;m talking with former superstar Verge reporter Sean O&#8217;Kane, who just joined The Wall Street Journal to cover Tesla. He&#8217;s here to talk about one of the biggest surprises in E"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1054701/teenage-engineering-ko-amp-35-review",
    "domain": "大厂 AI 动态",
    "title": "Teenage Engineering’s KO-Amp is almost a knockout",
    "url": "https://www.theverge.com/tech/1054701/teenage-engineering-ko-amp-35-review",
    "source": "Terrence O’Brien",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T14:00:00+00:00",
    "summary": "The KO-Amp 35 is your typical Teenage Engineering product. In some ways it's much better than it has any right to be. And in others, it's a head-scratcher the way only a Teenage Engineering product ca"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1054968/fortnite-infinite-timberlake-ink-installer",
    "domain": "大厂 AI 动态",
    "title": "Time to get back into Fortnite",
    "url": "https://www.theverge.com/tech/1054968/fortnite-infinite-timberlake-ink-installer",
    "source": "David Pierce",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T13:00:00+00:00",
    "summary": "Hi, friends! Welcome to Installer No. 155, your guide to the best and Verge-iest stuff in the world. (If you're new here, welcome, happy 12-12, and also you can read all the old editions at the Instal"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1055263/ai-desi-batman",
    "domain": "大厂 AI 动态",
    "title": "AI fan films have none of their low-budget predecessors’ human charm",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1055263/ai-desi-batman",
    "source": "Charles Pulliam-Moore",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T12:00:00+00:00",
    "summary": "Most of this year's bigger AI \"films\" like Odysseus: The Fall have just been pale imitations of studio blockbusters. They've been sloppy, but you could see how their creators were trying to mimic the "
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1055315/google-synthid-c2pa-ai-images-video",
    "domain": "大厂 AI 动态",
    "title": "Google’s SynthID Detector is checking for C2PA metadata now",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1055315/google-synthid-c2pa-ai-images-video",
    "source": "Stevie Bonifield",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T23:13:05+00:00",
    "summary": "Now Google's SynthID Detector can also spot C2PA content credentials, to flag more instances of AI-generated or AI-edited media, and give background on how it was made. SynthID is a Google-developed w"
  },
  {
    "id": "rss:https://www.theverge.com/tech/676075/switch-2-microsd-express-cards-where-to-buy",
    "domain": "大厂 AI 动态",
    "title": "The best microSD Express card for the Switch 2 is the cheapest one you can find",
    "url": "https://www.theverge.com/tech/676075/switch-2-microsd-express-cards-where-to-buy",
    "source": "Cameron Faulkner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T21:30:00+00:00",
    "summary": "Unlike the original Nintendo Switch, the Switch 2 uses microSD Express cards to store and play games. While physically identical to microSD cards (aside from a small, somewhat easy-to-miss “EX” emblem"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1055093/matic-droid-robot-tidier-teaser",
    "domain": "大厂 AI 动态",
    "title": "Matic is making a robot with arms",
    "url": "https://www.theverge.com/tech/1055093/matic-droid-robot-tidier-teaser",
    "source": "Jennifer Pattison Tuohy",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T20:46:00+00:00",
    "summary": "The company behind my favorite robot vacuum is making a robot housekeeper. A video posted to Matic's website and social media teases a small white robot with a flat head, a camera, and two large eyes,"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/12/openai-reportedly-sees-major-revenue-slowdown/",
    "domain": "大厂 AI 动态",
    "title": "OpenAI reportedly sees major revenue slowdown",
    "url": "https://techcrunch.com/2026/12/12/openai-reportedly-sees-major-revenue-slowdown/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T17:27:55+00:00",
    "summary": "OpenAI reportedly missed most of its revenue targets in November."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/12/5-best-apps-track-reading-discover-new-books/",
    "domain": "大厂 AI 动态",
    "title": "The best apps for tracking your reading and discovering new books",
    "url": "https://techcrunch.com/2026/12/12/5-best-apps-track-reading-discover-new-books/",
    "source": "Sarah Perez, Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T16:35:55+00:00",
    "summary": "There are numerous apps on the market that promise to do just that, so we’ve compiled a list of some of the best ones to help you pick the right one for you."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/12/skylight-buddy-is-a-kid-friendly-gadget-that-turns-chores-and-routines-into-a-game/",
    "domain": "大厂 AI 动态",
    "title": "Skylight Buddy is a kid-friendly gadget that turns chores and routines into a game",
    "url": "https://techcrunch.com/2026/12/12/skylight-buddy-is-a-kid-friendly-gadget-that-turns-chores-and-routines-into-a-game/",
    "source": "Lauren Forristal",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T16:12:00+00:00",
    "summary": "Skylight Buddy is a new device that acts like a routine coach for kids, reminding them to brush their teeth and make the bed."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/11/zoox-co-founders-newest-project-is-a-shape-shifting-delivery-robot/",
    "domain": "大厂 AI 动态",
    "title": "Zoox co-founder’s newest project is a shape-shifting delivery robot",
    "url": "https://techcrunch.com/2026/12/11/zoox-co-founders-newest-project-is-a-shape-shifting-delivery-robot/",
    "source": "Lucas Ropek",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T00:11:21+00:00",
    "summary": "Hyprlabs, the company co-founded by Tim Kentley-Klay, says it's committed to a business model that eliminates delivery fees for customers."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/11/spacex-is-building-a-64-foot-wall-around-its-data-centers-will-it-stop-complaints/",
    "domain": "大厂 AI 动态",
    "title": "SpaceX is building a 64-foot wall around its data center. Will it stop complaints?",
    "url": "https://techcrunch.com/2026/12/11/spacex-is-building-a-64-foot-wall-around-its-data-centers-will-it-stop-complaints/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T20:57:05+00:00",
    "summary": "SpaceX's Colossus data centers have been the target of lawsuits claiming they're noise nuisances. Maybe a wall will fix things?"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/11/anthropic-co-founder-tom-brown-is-giving-kids-a-piece-of-the-ai-boom/",
    "domain": "大厂 AI 动态",
    "title": "Anthropic co-founder Tom Brown is giving kids a piece of the AI boom",
    "url": "https://techcrunch.com/2026/12/11/anthropic-co-founder-tom-brown-is-giving-kids-a-piece-of-the-ai-boom/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T18:35:40+00:00",
    "summary": "Every American kid born from 2022 through 2026 is about to get a share of Anthropic, courtesy of one of its founders."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/11/threads-gets-its-own-version-of-instagrams-close-friends/",
    "domain": "大厂 AI 动态",
    "title": "Threads gets its own version of Instagram’s ‘Close Friends’",
    "url": "https://techcrunch.com/2026/12/11/threads-gets-its-own-version-of-instagrams-close-friends/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T17:45:13+00:00",
    "summary": "Threads' new feature lets users share more personal or unfiltered posts with a select group of up to 50 people."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/11/spacex-inspired-heat-pump-startup-raises-320m-to-cool-data-centers/",
    "domain": "大厂 AI 动态",
    "title": "SpaceX-inspired heat pump startup raises $320M to cool data centers",
    "url": "https://techcrunch.com/2026/12/11/spacex-inspired-heat-pump-startup-raises-320m-to-cool-data-centers/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T16:10:27+00:00",
    "summary": "Karman claims that its HPU, which can move 10 megawatts of heat, can replace five conventional chillers while using 10% less power."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/11/sex-drugs-and-security-clearances-the-trouble-with-nationalizing-ai/",
    "domain": "大厂 AI 动态",
    "title": "Sex, drugs, and security clearances: The trouble with nationalizing AI",
    "url": "https://techcrunch.com/2026/12/11/sex-drugs-and-security-clearances-the-trouble-with-nationalizing-ai/",
    "source": "Rebecca Bellan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T16:05:06+00:00",
    "summary": "U.S. officials are exploring “soft nationalization” of AI, but foreign citizenship, drug use, and unconventional lifestyles could complicate security clearances for some of Silicon Valley’s most sough"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/11/jensen-huang-had-another-bad-day-in-congress/",
    "domain": "大厂 AI 动态",
    "title": "Jensen Huang had another bad day in Congress",
    "url": "https://techcrunch.com/2026/12/11/jensen-huang-had-another-bad-day-in-congress/",
    "source": "Russell Brandom",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T15:59:27+00:00",
    "summary": "\"I don't know if it's criminal activity or just incredible negligence,\" Rep. Pat Fallon told reporters. \"It's just nothing good.\""
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/10/ai-agent-instinct-rolls-out-its-own-app-ahead-of-whatsapp-removal/",
    "domain": "大厂 AI 动态",
    "title": "AI agent Instinct rolls out its own app ahead of WhatsApp removal",
    "url": "https://techcrunch.com/2026/12/10/ai-agent-instinct-rolls-out-its-own-app-ahead-of-whatsapp-removal/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T07:41:20+00:00",
    "summary": "Instinct isn't the only AI agent being pushed off WhatsApp; startups such as Twin are, too."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/10/ex-special-forces-founders-raise-24-5m-to-bring-military-tactics-to-disasters/",
    "domain": "大厂 AI 动态",
    "title": "Ex-special forces founders raise $24.5M to bring military tactics to disasters",
    "url": "https://techcrunch.com/2026/12/10/ex-special-forces-founders-raise-24-5m-to-bring-military-tactics-to-disasters/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T06:13:00+00:00",
    "summary": "Prime Minute, a startup run partly by military veterans, wants to knock out wildfires while they're still small by dropping self-steering canisters of water or foam from high up."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/10/nvidias-stock-gives-back-its-huang-bump-entirely/",
    "domain": "大厂 AI 动态",
    "title": "Nvidia’s stock gives back its Huang bump entirely",
    "url": "https://techcrunch.com/2026/12/10/nvidias-stock-gives-back-its-huang-bump-entirely/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-11T00:55:42+00:00",
    "summary": "Jensen Huang received a hero's welcome on November 23. Less than three weeks later, Nvidia's stock has given back virtually all of the gains that came with it."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/10/it-shouldnt-be-this-easy-to-launch-an-online-smear-campaign/",
    "domain": "大厂 AI 动态",
    "title": "It shouldn’t be this easy to launch an online smear campaign",
    "url": "https://techcrunch.com/2026/12/10/it-shouldnt-be-this-easy-to-launch-an-online-smear-campaign/",
    "source": "Russell Brandom",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T23:08:36+00:00",
    "summary": "The weird beef between Bitcoiners and Cloudflare on X has had some real-world consequences. It really should not be so easy to fabricate a panic like this."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/10/strictlyvcs-going-to-google-x-join-astro-teller-and-gideon-yu-february-4/",
    "domain": "大厂 AI 动态",
    "title": "StrictlyVC’s going to Google X: Join Astro Teller and Gideon Yu February 4",
    "url": "https://techcrunch.com/2026/12/10/strictlyvcs-going-to-google-x-join-astro-teller-and-gideon-yu-february-4/",
    "source": "TechCrunch Events",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T22:56:36+00:00",
    "summary": "On February 4, our StrictlyVC event series returns with Astro Teller and Gideon Yu at the Googleplex."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/10/runlayer-nabs-90m-from-iconiq-satya-nadella-and-mustafa-suleyman/",
    "domain": "大厂 AI 动态",
    "title": "Runlayer nabs $90M from Iconiq, Satya Nadella, and Mustafa Suleyman",
    "url": "https://techcrunch.com/2026/12/10/runlayer-nabs-90m-from-iconiq-satya-nadella-and-mustafa-suleyman/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T22:26:15+00:00",
    "summary": "This was a preemptive round that came together in under a week, according to Runlayer. It's the startup's third round in a year, bringing its total funding to $132 million."
  },
  {
    "id": "hn:50836838",
    "domain": "股票",
    "title": "DeepSeek weighs $250B IPO, filing by February",
    "url": "https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/",
    "source": "ftchd",
    "platform": "hackernews",
    "points": 473,
    "published_at": "2026-12-10T11:40:19+00:00",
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
    "id": "hn:50794287",
    "domain": "金融",
    "title": "Tesla and SpaceX end talks over merger",
    "url": "https://www.ft.com/content/28e30186-b30d-43b6-bb07-c03611ba39b2",
    "source": "ViktorRay",
    "platform": "hackernews",
    "points": 373,
    "published_at": "2026-12-07T12:12:10+00:00",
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
    "id": "hn:50856026",
    "domain": "金融",
    "title": "US federal and state law, in Lean 4",
    "url": "https://github.com/lexifina/lean-us-law",
    "source": "ptrhvns",
    "platform": "hackernews",
    "points": 25,
    "published_at": "2026-12-11T17:16:47+00:00",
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
    "id": "hn:50685251",
    "domain": "金融",
    "title": "Feds shut $6B Indiana lender in biggest bank failure in over two years",
    "url": "https://www.cnn.com/2026/11/27/business/united-fidelity-bank-fdic",
    "source": "panny",
    "platform": "hackernews",
    "points": 14,
    "published_at": "2026-11-29T05:23:51+00:00",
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
    "id": "hn:50606872",
    "domain": "金融",
    "title": "H-1B Visa Workers Are Fed Up and Abandoning American Tech Jobs",
    "url": "https://www.bloomberg.com/news/articles/2026-11-20/h-1b-visa-delays-and-trump-rules-force-tech-workers-to-leave-us",
    "source": "nreece",
    "platform": "hackernews",
    "points": 14,
    "published_at": "2026-11-23T02:39:48+00:00",
    "summary": ""
  }
]
```
