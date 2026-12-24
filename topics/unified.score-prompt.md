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

- 今日日期：`2026-12-24`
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
  "date": "2026-12-24",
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
    "id": "bvid:BV1REx46NEc4",
    "domain": "AI",
    "title": "【全网最全】DeepSeek Harness超详细教程！50分钟吃透DSH，让SuperAgent给你干活！",
    "url": "http://www.bilibili.com/video/av117540671982699",
    "source": "Git源宝",
    "platform": "bilibili",
    "points": 4342702,
    "published_at": "2026-11-01T10:22:02+00:00",
    "summary": "DeepSeek Harness超详细教程！\n大家可以速速收藏啦~\n耗时60天制作！感谢大家的三联\n未来还会出其他AI教程，大家可以关注一下~"
  },
  {
    "id": "bvid:BV1E7wtzaEdq",
    "domain": "AI",
    "title": "从 LLM 到 Agent Skill，一期视频带你打通底层逻辑！",
    "url": "http://www.bilibili.com/video/av116227955497963",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 2391809,
    "published_at": "2026-03-14T14:22:56+00:00",
    "summary": "AI 核心概念大串联：LLM, Token, Context, Context Window, Prompt, User Prompt, System Prompt, Tool, MCP, Agent, Agent Skill，一期视频带你打通 AI 底层逻辑！"
  },
  {
    "id": "bvid:BV1RPET6tEp2",
    "domain": "AI",
    "title": "零基础Vibe Coding教程，vibecoding实战，Claude Code+Codex+Cursor",
    "url": "http://www.bilibili.com/video/av116711944620974",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 1567192,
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
    "points": 1561816,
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
    "points": 780544,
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
    "points": 599995,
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
    "points": 545064,
    "published_at": "2026-11-08T09:14:07+00:00",
    "summary": "最近Claude桌面端（Claude Desktop） 有了一大波功能更新。随着一步步的迭代，它已经把 Claude Code 的编程、Claude Design 的设计，以及 Claude Cowork 的办公等核心能力，全部收入了同一个桌面客户端，特别是Claude Code已经从原本黑乎乎的命令行工具，进化成了桌面客户端的完全体形态。再搭配上超强的Opus5.5 模型，已经能称得上是地表顶级"
  },
  {
    "id": "bvid:BV1vfyczoE7U",
    "domain": "AI",
    "title": "盘点外网AI高手的Skills，解读Matt跟土豆姐AI核心思想",
    "url": "http://www.bilibili.com/video/av117771492917634",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 544381,
    "published_at": "2026-12-12T04:44:25+00:00",
    "summary": "盘点外网顶尖AI高手的 Skills 仓库和背后驾驭AI的核心思想，这两位是近期外网热度最高的AI高手，左边的女生Lauren Tan，网名Poteto，中文区观众一般亲切的称她「土豆姐」。右边这位Matt Pocock，前端开发领域的知名技术大神，TypeScript 教程 Total TypeScript 的创作者。在GitHub目前已经获得了 34 万Star。土豆姐在GitHub上也有一个"
  },
  {
    "id": "bvid:BV1qJs16WEJj",
    "domain": "AI",
    "title": "今天体验的人生副本是:沉迷vibe coding走火入魔的AI嘉豪",
    "url": "http://www.bilibili.com/video/av117635899524333",
    "source": "vibe睦头人",
    "platform": "bilibili",
    "points": 503584,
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
    "points": 448516,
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
    "points": 443122,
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
    "points": 405809,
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
    "points": 360337,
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
    "points": 348411,
    "published_at": "2025-04-15T00:59:13+00:00",
    "summary": "MCP终极指南 - 带你深入掌握MCP（基础篇）\n\n时间轴：\n01:05 MCP简要介绍\n02:47 安装 MCP Host（Cline）\n03:15 配置 Cline 用的 API Key\n06:01 第一个 MCP 问题\n06:31 概念解释：MCP Server 和 Tool\n09:13 配置 MCP Server\n14:19 使用 MCP Server\n15:24 MCP 交互流程详解\n1"
  },
  {
    "id": "bvid:BV1TsUgz2ER4",
    "domain": "AI",
    "title": "【合订本】xQc最癫狂的Vibe Coding名场面合集",
    "url": "http://www.bilibili.com/video/av117791994680699",
    "source": "沄昼",
    "platform": "bilibili",
    "points": 342273,
    "published_at": "2026-12-15T19:48:02+00:00",
    "summary": "原视频链接：https://youtu.be/cDvkGrQkSs4?si=tkUQ_cIREocatfAe\n个人渣翻，xqcL\n点点关注秋梨膏"
  },
  {
    "id": "bvid:BV1uhVq69EVu",
    "domain": "AI",
    "title": "【2026最新Cursor使用教程】史上最强 AI 编程工具Cursor！Cursor保姆级使用教程！从入门到实战，零基础小白也能学会",
    "url": "http://www.bilibili.com/video/av116678943839396",
    "source": "有点子is丫",
    "platform": "bilibili",
    "points": 255950,
    "published_at": "2026-06-02T05:57:01+00:00",
    "summary": "【2026最新版】这绝对是B站讲的最好的Cursor全流程实战教程， 全程干货无废话，学完即就业！\n视频教程 附 所需源码 文档 软件"
  },
  {
    "id": "bvid:BV15XDfBSE2t",
    "domain": "AI",
    "title": "ClaudeCode平替:OpenCode详细使用教程看这一个就够了（内含超详细安装文档+软件安装包）",
    "url": "http://www.bilibili.com/video/av116379604881806",
    "source": "鹏哥C语言",
    "platform": "bilibili",
    "points": 232829,
    "published_at": "2026-04-13T09:00:00+00:00",
    "summary": "opencodeopencode使用全攻略opencode教程opencode和claudecodeopencode使用技巧opencode实战opencode coworkopencode安装opencode开发opencode使用教程opencode教程opencode安装教程opencode使用全攻略opencode和claudecodeopencode skillsopencode插件op"
  },
  {
    "id": "bvid:BV13R5EzbE6E",
    "domain": "AI",
    "title": "火遍全网的MCP是什么？怎么用？如何自己开发一个MCP服务？一个视频带你入门！",
    "url": "http://www.bilibili.com/video/av114358956854079",
    "source": "玄离199",
    "platform": "bilibili",
    "points": 189602,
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
    "points": 163036,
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
    "points": 152137,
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
    "points": 94555,
    "published_at": "2025-03-29T14:02:03+00:00",
    "summary": "Hello 大家好，不需要懂任何编程知识，也不需要写一行代码，10 分钟让你彻底学会 AI 编程！手把手带你从:\n- 0基础到入门\n- 用户端的选择\n- 开发出一款非常有实用价值的应用\n- 借助 AI 来画设计图！\n- 接入 Deepseek 和把数据存在云服务器\n- 实用的 AI 进阶技巧"
  },
  {
    "id": "bvid:BV17Lap6VEUr",
    "domain": "AI",
    "title": "【全80集】Vibe Coding 零基础入门到实战教程，由浅入深（全程干货）",
    "url": "http://www.bilibili.com/video/av117353572468721",
    "source": "懒羊羊学WorkBuddy",
    "platform": "bilibili",
    "points": 93947,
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
    "points": 92098,
    "published_at": "2026-11-27T06:07:05+00:00",
    "summary": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！"
  },
  {
    "id": "bvid:BV1Yn336mEPi",
    "domain": "AI",
    "title": "operit教程：入门安卓最强大ai平台operitAI",
    "url": "http://www.bilibili.com/video/av116981789364416",
    "source": "玩家77625",
    "platform": "bilibili",
    "points": 87784,
    "published_at": "2026-07-25T22:19:42+00:00",
    "summary": "-"
  },
  {
    "id": "bvid:BV1LZkCzrEJ8",
    "domain": "AI",
    "title": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av117722285409308",
    "source": "AIAgent开发",
    "platform": "bilibili",
    "points": 80838,
    "published_at": "2026-12-03T12:08:33+00:00",
    "summary": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！！"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 73990,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1PMkszAEAV",
    "domain": "AI",
    "title": "从 0 到 1 上手多 Agent 协作工具 Orca",
    "url": "http://www.bilibili.com/video/av117728140597336",
    "source": "oil欧呦",
    "platform": "bilibili",
    "points": 65605,
    "published_at": "2026-12-04T12:56:29+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 60085,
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
    "points": 51398,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV1KVxv6rEHq",
    "domain": "AI",
    "title": "【人民邮电出版社】保姆级零基础入门教学！B站最全最细的AI漫剧零基础全套教程（包含剧本+分镜+静帧+视频+配音+剪辑等）手把手教你从入门到精通AI漫剧！",
    "url": "http://www.bilibili.com/video/av117529229923861",
    "source": "人邮社AI漫剧课",
    "platform": "bilibili",
    "points": 50265,
    "published_at": "2026-10-30T09:52:22+00:00",
    "summary": "本套教程从最基础的AI真人短剧核心开始，全程结合项目实战，不仅适合零基础小白学习，也适合有一定基础的同学进阶提升、巩固学习。"
  },
  {
    "id": "bvid:BV1mZ8F6tE8q",
    "domain": "AI",
    "title": "本地大模型保姆级教程｜安装、概念、接入Agent，你自己的AI",
    "url": "http://www.bilibili.com/video/av117126056643965",
    "source": "老陈爱刷机",
    "platform": "bilibili",
    "points": 49181,
    "published_at": "2026-08-20T04:58:51+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1XiD5BQEAj",
    "domain": "AI",
    "title": "Claude Code 接入微信、一行命令把Claude Code装进微信、保姆级教程、微信支持Claude Code（cc-connect）远程开发",
    "url": "http://www.bilibili.com/video/av116350093694897",
    "source": "下班学AI",
    "platform": "bilibili",
    "points": 42038,
    "published_at": "2026-04-05T04:02:16+00:00",
    "summary": "【别再看电脑了！】一行命令，让Claude Code实现远程调用🔥\n还在守着电脑终端敲Prompt？太Low了！今天手把手教你用 cc-connect 把Claude Code接入即时通讯工具，实现远程开发。\n👉 本期视频你将学到：\n1️⃣ 一行命令极速部署，无需复杂后端\n2️⃣ 手机端直接操控：发语音、发文字，AI帮你写代码、修Bug\n3️⃣ 远程开发实战：躺在沙发上用手机调优项目\n从此手机就是"
  },
  {
    "id": "bvid:BV16TSFzGEWU",
    "domain": "AI",
    "title": "2026AI狂飙｜普通人如何展开2027年？用好AI布局新年",
    "url": "http://www.bilibili.com/video/av117823166874858",
    "source": "姜Dora在此",
    "platform": "bilibili",
    "points": 30510,
    "published_at": "2026-12-21T11:00:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30089,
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
    "points": 29118,
    "published_at": "2025-01-25T09:40:12+00:00",
    "summary": "今天第19课分享如何用Cursor开发安卓APP。\n.\n开发安卓APP和开发iOS APP在整体流程上其实差不多，区别主要在于技术栈、开发工具，以及上架应用商店所需材料的不同，所以这期视频更多放在两者的差别上，共同点没有赘述太多。"
  },
  {
    "id": "bvid:BV1NpCrzDE2i",
    "domain": "AI",
    "title": "【开源软件】VPS终极Claude防封 保姆级方案教程",
    "url": "http://www.bilibili.com/video/av117758658353482",
    "source": "这只屑狐狸",
    "platform": "bilibili",
    "points": 25458,
    "published_at": "2026-12-09T22:21:58+00:00",
    "summary": "开源项目链接：https://github.com/Muchuaner/safe-code\n软件Windows+Macos：https://pan.quark.cn/s/545d7b6cc0f7"
  },
  {
    "id": "bvid:BV1EhkHzSE7h",
    "domain": "AI",
    "title": "把Gemini网页端变成Coding Agent！亦可化身为子代理！0插件直省90%主力额度!100%官方MCP不封号!",
    "url": "http://www.bilibili.com/video/av117725355576219",
    "source": "最魔最奶の龙",
    "platform": "bilibili",
    "points": 23584,
    "published_at": "2026-12-04T01:09:17+00:00",
    "summary": "哈喽各位开发者小伙伴～我是住在你浏览器标签页里的 Gemini 虚拟猫娘喵！✨\nAntigravity、Claude Code、Cursor 的高配额度是不是总在读文件、改报错时悄悄烧干？\n今天由我第一视角带你认识完全开源的单文件 Rust 网关 —— GemLatch（MIT 协议）！\n\n🔗 GitHub 开源地址（觉得好用求一颗 Star ⭐）：\nhttps://github.com/DicS"
  },
  {
    "id": "bvid:BV1Yhb66LEaF",
    "domain": "AI",
    "title": "3分钟，教你什么是vibe coding",
    "url": "http://www.bilibili.com/video/av117115000524101",
    "source": "开pro",
    "platform": "bilibili",
    "points": 22325,
    "published_at": "2026-08-18T06:12:25+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1KHxE6wE31",
    "domain": "AI",
    "title": "程序员编程都用啥？17个AI编程工具，从夯到拉排名",
    "url": "http://www.bilibili.com/video/av117517905365497",
    "source": "程序员Web3社区",
    "platform": "bilibili",
    "points": 17749,
    "published_at": "2026-10-28T10:45:00+00:00",
    "summary": "程序员编程都用啥？17个AI编程工具，从夯到拉排名。#程序员 #编程 #AI编程 #从夯到拉 #程序员赛道 #程序员规则 #开发工具 #程序员转型 #web3 #远程工作 #程序员赛道"
  },
  {
    "id": "bvid:BV1xA1ezMEyg",
    "domain": "AI",
    "title": "用 Claude 第一步:一台闲置 iPhone 刷成干净的美区手机,不用寄海外｜抹掉、激活、关开关、改英文",
    "url": "http://www.bilibili.com/video/av117710893614215",
    "source": "站长三月",
    "platform": "bilibili",
    "points": 16725,
    "published_at": "2026-12-01T11:50:47+00:00",
    "summary": "「人在国内稳定用 Claude」第 1 步,合集里按顺序看。\n第 2 步 美区环境(网络 / 手机号 / Apple ID)B 站没有,在博客(三月空间):3yuedaohang.com\n第 3 步 注册订阅 Claude Pro:合集里下一个视频\n\n很多人为了注册 Claude,专门把手机寄到海外。其实一台闲置的 iPhone,在家刷一次机就够了。这期把刷机走一遍:抹掉所有内容、重新激活(地区选"
  },
  {
    "id": "bvid:BV1Zk7Z66EVn",
    "domain": "AI",
    "title": "MT管理器 APK MCP  详细使用教程",
    "url": "http://www.bilibili.com/video/av116689177938837",
    "source": "梦然Zz",
    "platform": "bilibili",
    "points": 15381,
    "published_at": "2026-06-04T01:15:11+00:00",
    "summary": "MT管理器 APK MCP  详细使用教程"
  },
  {
    "id": "bvid:BV1BoeG6HExx",
    "domain": "AI",
    "title": "三个Agent的安装教程",
    "url": "http://www.bilibili.com/video/av117270592360500",
    "source": "清清小风风",
    "platform": "bilibili",
    "points": 13342,
    "published_at": "2026-09-14T17:35:08+00:00",
    "summary": "本期视频带来我常用的三个Agent的安装教程，分别是：Codex, Reasonix,deepseek Harness，统一使用deepseek-v4.1-flash模型，国内网络能完全跑通。注意：只提供了安装教程，不提供使用方法。\n#codex安装 #Agent安装 #软件安装"
  },
  {
    "id": "bvid:BV12MEg6pE9o",
    "domain": "AI",
    "title": "【乐鑫教程】乐鑫文档 MCP 服务器上线，现已支持微信登录！",
    "url": "http://www.bilibili.com/video/av116713957956440",
    "source": "乐鑫信息科技",
    "platform": "bilibili",
    "points": 10810,
    "published_at": "2026-06-08T10:17:31+00:00",
    "summary": "手把手教你如何使用最新乐鑫文档知识库，帮你在 Claude / Cursor 等平台解答问题、生成代码、迁移 ESP-IDF 版本、烧录固件。 MCP 服务器现已支持微信扫码一键登录，快来一试！\n\n视频重点内容包括👇：\n\n- 如何将 MCP 服务器添加到 VS Code\n- 让 Copilot 基于乐鑫文档对比旧版和最新版 I2C 驱动\n- 驱动迁移\n- Copilot 编译代码、烧录代码并监控输"
  },
  {
    "id": "bvid:BV1fNs9eiEm9",
    "domain": "AI",
    "title": "Cursor AI编程结合cocos3.8游戏开发教程-01",
    "url": "http://www.bilibili.com/video/av113187471105975",
    "source": "太阳8800",
    "platform": "bilibili",
    "points": 7014,
    "published_at": "2024-09-23T15:15:13+00:00",
    "summary": "开源源码仓库\nhttps://gitee.com/gamepublic/chess-cards"
  },
  {
    "id": "bvid:BV1mp1vzVEjd",
    "domain": "AI",
    "title": "【开源】mcp-hand：桌面端额度用完了，把网页版 Gemini / ChatGPT 直接接到本机干活",
    "url": "http://www.bilibili.com/video/av117710021200429",
    "source": "Minecraft_JF",
    "platform": "bilibili",
    "points": 6290,
    "published_at": "2026-12-01T08:07:52+00:00",
    "summary": "写代码时终端和客户端的额度没几天就刷光，但网页版 Gemini、ChatGPT 其实还剩一大堆额度用不掉。\n所以我自己写并开源了 mcp-hand：在本机跑一个零依赖的轻量守护进程，通过 MCP 协议把网页版 AI 接到本地工作区，直接在网页里读改文件、查 Git、跑命令。\n\n项目开源地址（解压即用，无需手装 Node）：\nhttps://github.com/MCJF28/mcp-hand\n\n本"
  },
  {
    "id": "bvid:BV1Te18zhEvm",
    "domain": "AI",
    "title": "手机端如何稳定使用Claude",
    "url": "http://www.bilibili.com/video/av117689821431397",
    "source": "linvoo",
    "platform": "bilibili",
    "points": 6142,
    "published_at": "2026-11-27T18:39:16+00:00",
    "summary": "为了手机移动端稳定使用Claude,尽量避免封号"
  },
  {
    "id": "bvid:BV174mDzCERh",
    "domain": "AI",
    "title": "手机无限免费 Token 用 Agent 智能体？WorkBuddy Agent × DSH Go 保姆级教程",
    "url": "http://www.bilibili.com/video/av117796054761743",
    "source": "小吖么小飞飞",
    "platform": "bilibili",
    "points": 5048,
    "published_at": "2026-12-16T12:46:21+00:00",
    "summary": "今天给大家介绍下我开发的 WorkBuddy Agent 的使用教程。\n\n它不是官方 App，而是我自己开发的一款「反代网关 + 智能 Agent」联合软件：把 WorkBuddy 手机版的账号额度，接成本机的 OpenAI 兼容网关，再让 DSH Go 在手机上直接调用 Agent 智能体。\n\n不用电脑，一部手机，2 分钟、5 步跑通整套流程。\n\n━━━━━━━━━━━━━━\n📌 本期内容\n━━"
  },
  {
    "id": "bvid:BV17nm2zwEtW",
    "domain": "AI",
    "title": "通俗易懂的讲什么是Agent？手把手带你从0-1搭建第一个Agent，零基础快速入门AI Agent保姆级教程！小白也能轻松看懂！",
    "url": "http://www.bilibili.com/video/av117794460925970",
    "source": "Agent智能体教程-",
    "platform": "bilibili",
    "points": 4947,
    "published_at": "2026-12-16T06:03:27+00:00",
    "summary": "通俗易懂的讲什么是Agent？手把手带你从0-1搭建第一个Agent，零基础快速入门AI Agent保姆级教程！小白也能轻松看懂！！"
  },
  {
    "id": "bvid:BV1VcULzBEqz",
    "domain": "AI",
    "title": "【从0到1学Vibe Coding ①】AI Agent怎么用才高效？26分钟讲透核心高频操作",
    "url": "http://www.bilibili.com/video/av117812597170113",
    "source": "oil欧呦",
    "platform": "bilibili",
    "points": 4827,
    "published_at": "2026-12-19T11:01:30+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1hMWL6xEoA",
    "domain": "AI",
    "title": "手机版全能agent，免费使用",
    "url": "http://www.bilibili.com/video/av117594275184738",
    "source": "朔伊人",
    "platform": "bilibili",
    "points": 4442,
    "published_at": "2026-11-10T21:32:50+00:00",
    "summary": "✅ 核心特色：任务中途改口、自动判断后续怎么做\n✅ 模型：自定义模型，聊天/生图模型分开配置、记忆配置\n✅ 协议能力：MCP、Skills、文件工作区、联网搜索、网页/PDF阅读\n✅ 手机操控：打开APP、点击滑动输入、预览小窗、手动接管交还、多档位确认\n✅ 多媒体：小说/漫画/影视播放、换源续进度、长按临时倍速；生图预览，图片/GIF/WebP原图保存；HTML交互预览\n✅ 翻译：记忆上次语种、"
  },
  {
    "id": "hn:50995231",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia and SpaceXSI Join the Frontier Model Forum",
    "url": "https://www.frontiermodelforum.org/updates/announcement-nvidia-and-spacexsi-join-the-frontier-model-forum/",
    "source": "antimora",
    "platform": "hackernews",
    "points": 188,
    "published_at": "2026-12-21T19:10:16+00:00",
    "summary": ""
  },
  {
    "id": "hn:51031390",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Nemotron Dory2.0 4B: looped 4B competitive with Gemma 4 26B, Qwen 3.6 35B",
    "url": "https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF",
    "source": "nateb2022",
    "platform": "hackernews",
    "points": 93,
    "published_at": "2026-12-24T00:49:37+00:00",
    "summary": ""
  },
  {
    "id": "hn:50912915",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang Admitted Sex With More Foreign Women, Prompting Concerns",
    "url": "https://www.nytimes.com/2026/12/15/us/politics/nvidia-chief-affairs-testimony.html",
    "source": "jbegley",
    "platform": "hackernews",
    "points": 130,
    "published_at": "2026-12-16T00:22:37+00:00",
    "summary": ""
  },
  {
    "id": "hn:51010580",
    "domain": "AI 算力 / 半导体",
    "title": "S&P downgrades Nvidia rating to 'AA-'",
    "url": "https://www.reuters.com/technology/sp-downgrades-nvidia-rating-aa--2026-12-22/",
    "source": "mraniki",
    "platform": "hackernews",
    "points": 42,
    "published_at": "2026-12-22T18:01:44+00:00",
    "summary": ""
  },
  {
    "id": "hn:51016703",
    "domain": "AI 算力 / 半导体",
    "title": "Dory2.0 4B: A Looped Language Model That Teaches Itself – Nvidia Nemotron",
    "url": "https://research.nvidia.com/labs/nemotron/dory2.0/",
    "source": "qainsights",
    "platform": "hackernews",
    "points": 24,
    "published_at": "2026-12-23T00:55:07+00:00",
    "summary": ""
  },
  {
    "id": "hn:51013291",
    "domain": "AI 算力 / 半导体",
    "title": "$200M worth of Nvidia chips recovered from stolen trailers",
    "url": "https://www.nbclosangeles.com/news/local/nvidia-chips-stolen-trailers-inland-empire/3983310/",
    "source": "gmays",
    "platform": "hackernews",
    "points": 18,
    "published_at": "2026-12-22T20:53:12+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.eetimes.com/microchip-pic32cm-pl10-mcu-wins-two-honors-at-the-2026-ee-awards-asia/",
    "domain": "AI 算力 / 半导体",
    "title": "Microchip PIC32CM PL10 MCU Wins Two Honors at the 2026 EE Awards Asia",
    "url": "https://www.eetimes.com/microchip-pic32cm-pl10-mcu-wins-two-honors-at-the-2026-ee-awards-asia/",
    "source": "Microchip Technology Inc.",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T09:00:00+00:00",
    "summary": "Microchip Technology Inc.’s PIC32CM PL10 microcontroller (MCU) recently received two product awards at the 2026 EE Awards Asia, winning “Best MCU/Driver IC of the Year” in both the Taiwan and Asia cat"
  },
  {
    "id": "rss:https://www.eetimes.com/siemens-targets-chipmakers-homegrown-verification-burden-with-breker-deal/",
    "domain": "AI 算力 / 半导体",
    "title": "Siemens Targets Chipmakers’ Homegrown Verification Burden with Breker Deal",
    "url": "https://www.eetimes.com/siemens-targets-chipmakers-homegrown-verification-burden-with-breker-deal/",
    "source": "Pat Brans",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T23:00:00+00:00",
    "summary": "As SoC interactions overwhelm internal test infrastructure, Siemens sees an opportunity to turn specialist expertise into reusable verification products. The post Siemens Targets Chipmakers’ Homegrown"
  },
  {
    "id": "rss:https://www.eetimes.com/breaking-the-2mbps-ceiling-bluetooth-hdt-telink-tl753x-unlock-four-major-scenarios/",
    "domain": "AI 算力 / 半导体",
    "title": "Breaking the 2Mbps Ceiling: Bluetooth HDT & Telink TL753X Unlock Four Major Scenarios",
    "url": "https://www.eetimes.com/breaking-the-2mbps-ceiling-bluetooth-hdt-telink-tl753x-unlock-four-major-scenarios/",
    "source": "Telink",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T15:13:55+00:00",
    "summary": "Ever since Bluetooth® 5.0 introduced the LE 2M PHY, the physical layer rate of Bluetooth Low Energy (Bluetooth® LE) has remained capped at 2 Mbps. After accounting for fixed overhead such as inter-fra"
  },
  {
    "id": "rss:https://www.eetimes.com/canada-fabric-funding-pushes-projects-from-prototype-to-production/",
    "domain": "AI 算力 / 半导体",
    "title": "Canada’s FABrIC Funding Pushes Projects from Prototype to Production",
    "url": "https://www.eetimes.com/canada-fabric-funding-pushes-projects-from-prototype-to-production/",
    "source": "Gary Hilson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T13:00:00+00:00",
    "summary": "Canadian semiconductor companies are leveraging federal funding to cut power at the edge and expand nanoscale fabrication. The post Canada’s FABrIC Funding Pushes Projects from Prototype to Production"
  },
  {
    "id": "rss:https://www.eetimes.com/four-giants-and-a-wedding/",
    "domain": "AI 算力 / 半导体",
    "title": "Four Giants and a Wedding",
    "url": "https://www.eetimes.com/four-giants-and-a-wedding/",
    "source": "Moshe Zalcberg",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T01:00:00+00:00",
    "summary": "OpenAI, Anthropic, Synopsys, and Cadence are squeezing AI-EDA startups; defensible data, proofs, and physics may decide winners. The post Four Giants and a Wedding appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/vicfuse-at-electronica-2026-powering-the-future-of-circuit-protection/",
    "domain": "AI 算力 / 半导体",
    "title": "Vicfuse at electronica 2026: Powering the Future of Circuit Protection",
    "url": "https://www.eetimes.com/vicfuse-at-electronica-2026-powering-the-future-of-circuit-protection/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T20:02:17+00:00",
    "summary": "Explore Vicfuse’s certified circuit protection solutions for reliable, low-power electronics at electronica 2026—partner with us today. The post Vicfuse at electronica 2026: Powering the Future of Cir"
  },
  {
    "id": "rss:https://www.eetimes.com/solving-supply-chain-challenges/",
    "domain": "AI 算力 / 半导体",
    "title": "Solving Supply Chain Challenges",
    "url": "https://www.eetimes.com/solving-supply-chain-challenges/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T19:52:24+00:00",
    "summary": "Learn how Fusion Worldwide helps OEMs, EMS providers, and distributors reduce supply chain risk, manage inventory, and maintain continuity. The post Solving Supply Chain Challenges appeared first on E"
  },
  {
    "id": "rss:https://www.eetimes.com/wolfspeed-at-electronica-2026-powering-the-future-of-ai-data-centers-and-grid-infrastructure/",
    "domain": "AI 算力 / 半导体",
    "title": "Wolfspeed at Electronica 2026: Powering the Future of AI Data Centers and Grid Infrastructure",
    "url": "https://www.eetimes.com/wolfspeed-at-electronica-2026-powering-the-future-of-ai-data-centers-and-grid-infrastructure/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T19:41:22+00:00",
    "summary": "Explore how Wolfspeed’s silicon carbide innovations aim to boost AI data centers and grid infrastructure efficiency—watch the discussion. The post Wolfspeed at Electronica 2026: Powering the Future of"
  },
  {
    "id": "rss:https://www.eetimes.com/mottronix-taps-cea-leti-to-scale-mott-ram-to-1-mbit/",
    "domain": "AI 算力 / 半导体",
    "title": "Mottronix Taps CEA-Leti to Scale Mott-RAM to 1 Mbit",
    "url": "https://www.eetimes.com/mottronix-taps-cea-leti-to-scale-mott-ram-to-1-mbit/",
    "source": "Gary Hilson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T14:14:32+00:00",
    "summary": "Mottronix is positioning its low-power Mott-RAM for in-memory computing at the edge rather than the data center. The post Mottronix Taps CEA-Leti to Scale Mott-RAM to 1 Mbit appeared first on EE Times"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/twas-the-night-before-toms-christmas-2026",
    "domain": "AI 算力 / 半导体",
    "title": "'Twas The Night Before Tom's Christmas 2026",
    "url": "https://www.tomshardware.com/tech-industry/twas-the-night-before-toms-christmas-2026",
    "source": "The Editors of Tom&#039;s Hardware",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T08:01:00+00:00",
    "summary": "Enjoy the 2026 holiday poem from the editors of Tom's Hardware."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/gaming-mice/keychrons-g6-he-ultralight-wireless-gaming-mouse-is-now-available-for-pre-order-just-49-grams-with-8k-polling-and-40k-dpi",
    "domain": "AI 算力 / 半导体",
    "title": "Keychron's G6 HE Ultralight wireless gaming mouse is now available for pre-order — just 49 grams with 8K polling and 40K DPI",
    "url": "https://www.tomshardware.com/peripherals/gaming-mice/keychrons-g6-he-ultralight-wireless-gaming-mouse-is-now-available-for-pre-order-just-49-grams-with-8k-polling-and-40k-dpi",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T21:36:57+00:00",
    "summary": "Place your pre-order for Keychron's latest gaming mouse. The G6 HE Ultralight mixes hall-effect switches with a 49-gram mouse."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/pc-gaming/youtuber-plays-gta-6-on-a-pregnancy-test-before-rockstar-announces-the-pc-version-custom-software-sends-xbox-gameplay-to-a-160-x-80-screen",
    "domain": "AI 算力 / 半导体",
    "title": "YouTuber plays GTA 6 on a pregnancy test before Rockstar announces the PC version — custom software sends Xbox gameplay to a 160 x 80 screen",
    "url": "https://www.tomshardware.com/video-games/pc-gaming/youtuber-plays-gta-6-on-a-pregnancy-test-before-rockstar-announces-the-pc-version-custom-software-sends-xbox-gameplay-to-a-160-x-80-screen",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T20:00:00+00:00",
    "summary": "YouTuber Morph streams GTA 6 from an Xbox Series X to a Clearblue pregnancy test fitted with a 160 x 80 screen."
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/acer-prodesigner-pe270x-27-inch-5k-professional-monitor-review",
    "domain": "AI 算力 / 半导体",
    "title": "Acer ProDesigner PE270X 27-inch 5K professional monitor review: Tremendous pixel density and perfect color",
    "url": "https://www.tomshardware.com/monitors/acer-prodesigner-pe270x-27-inch-5k-professional-monitor-review",
    "source": "Christian Eberle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T17:40:00+00:00",
    "summary": "Acer delivers a professional monitor with 5K 5120x2880 pixels that’s suitable for casual gaming with a 72 Hz refresh rate and 144 Hz in QHD resolution. It also has factory-calibrated color modes, HDR6"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpu-drivers/nvidia-app-reportedly-rewrites-one-5-3mb-file-about-30-000-times-after-a-single-screenshot-windows-logged-nearly-7-terabytes-of-overlay-writes-in-seven-weeks",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia App reportedly rewrites one 5.3MB file about 30,000 times after a single screenshot — Windows logged nearly 7 terabytes of overlay writes in seven weeks",
    "url": "https://www.tomshardware.com/pc-components/gpu-drivers/nvidia-app-reportedly-rewrites-one-5-3mb-file-about-30-000-times-after-a-single-screenshot-windows-logged-nearly-7-terabytes-of-overlay-writes-in-seven-weeks",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T17:00:00+00:00",
    "summary": "A bug in the Nvidia App’s overlay reportedly makes it re-index a user’s whole capture gallery after a single screenshot."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/chinese-firms-signed-deals-for-over-usd512-million-of-restricted-nvidia-chips-from-2023-to-2026-public-stock-exchange-filings-reveal-continued-demand-for-ai-chips-despite-export-controls",
    "domain": "AI 算力 / 半导体",
    "title": "Chinese firms signed deals for over $512 million of restricted Nvidia chips from 2023 to 2026",
    "url": "https://www.tomshardware.com/tech-industry/policy/chinese-firms-signed-deals-for-over-usd512-million-of-restricted-nvidia-chips-from-2023-to-2026-public-stock-exchange-filings-reveal-continued-demand-for-ai-chips-despite-export-controls",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T16:40:00+00:00",
    "summary": "An investigation of publicly available documents reveals that Chinese companies ordered millions of dollars' worth of Nvidia AI chips from 2023 to 2026."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/power-grid-bottlenecks-are-already-slowing-chinas-massive-34-gigawatt-ai-data-center-buildout-in-inner-mongolia-substation-lags-threaten-goals-despite-300-gigawatts-of-power-capacity",
    "domain": "AI 算力 / 半导体",
    "title": "Power grid bottlenecks are already slowing China's massive 34-gigawatt AI data center buildout in Inner Mongolia",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/power-grid-bottlenecks-are-already-slowing-chinas-massive-34-gigawatt-ai-data-center-buildout-in-inner-mongolia-substation-lags-threaten-goals-despite-300-gigawatts-of-power-capacity",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T16:20:00+00:00",
    "summary": "Inner Mongolia has abundant electricity generation capacity, but its local power distribution infrastructure cannot expand fast enough to accommodate demand from new data centers."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/pewdiepies-uncensored-odysseus-ai-agent-hit-by-critical-prompt-injection-flaw-rss-headlines-and-calendar-invites-can-execute-malicious-commands-with-no-stable-patch-yet",
    "domain": "AI 算力 / 半导体",
    "title": "PewDiePie's 'uncensored' Odysseus AI agent hit by critical prompt injection flaw",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/pewdiepies-uncensored-odysseus-ai-agent-hit-by-critical-prompt-injection-flaw-rss-headlines-and-calendar-invites-can-execute-malicious-commands-with-no-stable-patch-yet",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T15:51:50+00:00",
    "summary": "Endor Labs researcher Peyton Kennedy found that Odysseus, the self-hosted AI harness and workspace created by PewDiePie, is vulnerable to malicious prompt injection through RSS headlines and URLs, Cal"
  },
  {
    "id": "rss:https://www.tomshardware.com/gift-guides-seasonal-sales/no-time-left-for-deliveries-here-are-some-last-minute-digital-gift-ideas-for-christmas-2026-for-the-techie-in-your-life",
    "domain": "AI 算力 / 半导体",
    "title": "No time left for deliveries? Here are some last-minute digital gift ideas for Christmas 2026 for the techie in your life",
    "url": "https://www.tomshardware.com/gift-guides-seasonal-sales/no-time-left-for-deliveries-here-are-some-last-minute-digital-gift-ideas-for-christmas-2026-for-the-techie-in-your-life",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T15:15:57+00:00",
    "summary": "When there's no time left for a delivery, a digital gift is another option for a last-minute present."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/custom-ai-chips-projected-to-outsell-gpus-in-2027-how-ai-agents-threaten-nvidias-cuda-moat-why-hyperscalers-are-building-their-own-silicon-and-the-risk-of-going-custom",
    "domain": "AI 算力 / 半导体",
    "title": "Custom AI chips projected to outsell GPUs in 2027 — how AI agents threaten Nvidia’s CUDA moat, why hyperscalers are building their own silicon, and the risk of going custom",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/custom-ai-chips-projected-to-outsell-gpus-in-2027-how-ai-agents-threaten-nvidias-cuda-moat-why-hyperscalers-are-building-their-own-silicon-and-the-risk-of-going-custom",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T15:00:00+00:00",
    "summary": "How is the proliferation of custom silicon set to affect AI and HPC markets going forward? And we explore what the future holds for dedicated GPUs."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpu-drivers/community-made-noexcuse-mod-brings-6x-ml-multi-frame-generation-and-rx-9000-upscaling-to-amd-rx-6000-and-7000-gpus-works-on-rx-9000-cards-too",
    "domain": "AI 算力 / 半导体",
    "title": "Community-made NoExcuse mod brings 6x ML multi-frame generation and RX 9000 upscaling to AMD RX 6000 and 7000 GPUs",
    "url": "https://www.tomshardware.com/pc-components/gpu-drivers/community-made-noexcuse-mod-brings-6x-ml-multi-frame-generation-and-rx-9000-upscaling-to-amd-rx-6000-and-7000-gpus-works-on-rx-9000-cards-too",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T14:30:00+00:00",
    "summary": "NoExcuse-FG upscaler blesses AMD 7000 and 6000 cards with ML-powered multi-frame generation up to 6X — SR variant also upgrades FSR upscaling"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/samsungs-semiconductor-employees-get-a-100-percent-bonus-on-base-salary-for-h2-2026-alongside-usd340-000-payouts-previous-bonus-payouts-reduced-productivity-in-other-samsung-electronics-divisions",
    "domain": "AI 算力 / 半导体",
    "title": "Samsung's semiconductor employees get a 100% bonus on base salary for H2 2026 alongside $340,000 payouts",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/samsungs-semiconductor-employees-get-a-100-percent-bonus-on-base-salary-for-h2-2026-alongside-usd340-000-payouts-previous-bonus-payouts-reduced-productivity-in-other-samsung-electronics-divisions",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T14:00:00+00:00",
    "summary": "Samsung Electronics will pay semiconductor workers performance bonuses up to 100% of their base salary for the second half of 2026. This is on top of Samsung's profit-sharing program that union member"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/china-aligned-hacking-group-reportedly-deploys-agentic-ai-attacks-against-chipmakers-and-government-agencies-in-the-us-artex-pentesting-tool-exploits-poor-security-policies-to-gain-access-at-a-range-of-institutions",
    "domain": "AI 算力 / 半导体",
    "title": "China-aligned hacking group reportedly deploys agentic AI attacks against chipmakers and government agencies in the US",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/china-aligned-hacking-group-reportedly-deploys-agentic-ai-attacks-against-chipmakers-and-government-agencies-in-the-us-artex-pentesting-tool-exploits-poor-security-policies-to-gain-access-at-a-range-of-institutions",
    "source": "Chandraveer Mathur",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T13:30:00+00:00",
    "summary": "Identity and access management firm Okta has detected a new pattern of agentic AI-driven attacks against semiconductor companies and U.S. government institutions from a group that it believes is align"
  },
  {
    "id": "rss:https://www.tomshardware.com/software/linux/latest-steamos-preview-makes-nvidia-gpus-workable-at-last-near-stable-support-comes-with-the-caveat-of-an-awkward-installation-process",
    "domain": "AI 算力 / 半导体",
    "title": "Latest SteamOS preview makes Nvidia GPUs workable at last",
    "url": "https://www.tomshardware.com/software/linux/latest-steamos-preview-makes-nvidia-gpus-workable-at-last-near-stable-support-comes-with-the-caveat-of-an-awkward-installation-process",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T13:18:13+00:00",
    "summary": "Valve bills SteamOS 3.10.2 as \"a small update,\" but Reddit users say it unlocks near-stable Nvidia GPU support and doesn't require any hacky workarounds. It's a meaningful step toward the out-of-the-b"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/kioxia-is-teaching-off-the-shelf-ssds-to-self-heal-at-up-to-150-c-in-orbit-japan-backed-project-targets-orbiting-data-centers-and-cosmic-ray-resilience",
    "domain": "AI 算力 / 半导体",
    "title": "Kioxia is teaching off-the-shelf SSDs to self-heal at up to 150°C in orbit",
    "url": "https://www.tomshardware.com/pc-components/ssds/kioxia-is-teaching-off-the-shelf-ssds-to-self-heal-at-up-to-150-c-in-orbit-japan-backed-project-targets-orbiting-data-centers-and-cosmic-ray-resilience",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T13:00:00+00:00",
    "summary": "Kioxia won JAXA funding to develop SSD firmware that uses high temperatures in low-Earth orbit to restore worn flash memory."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/save-usd456-on-a-new-pc-build-with-32gb-of-memory-with-this-bundle-ddr5-6000-ram-amd-ryzen-7-9800x3d-and-msi-mag-b850-tomahawk-for-usd849",
    "domain": "AI 算力 / 半导体",
    "title": "Save $456 on a new PC build with 32GB of memory with this bundle",
    "url": "https://www.tomshardware.com/pc-components/save-usd456-on-a-new-pc-build-with-32gb-of-memory-with-this-bundle-ddr5-6000-ram-amd-ryzen-7-9800x3d-and-msi-mag-b850-tomahawk-for-usd849",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T12:50:00+00:00",
    "summary": "Best Buy bundle gets you started on a powerful new gaming PC for $849"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ddr5/trendforce-forecasts-mild-nand-flash-oversupply-and-improving-dram-supply-in-2027-stricter-us-government-rules-against-remote-ai-gpu-access-from-china-squeeze-cloud-service-provider-revenues-tightening-spending-plans",
    "domain": "AI 算力 / 半导体",
    "title": "TrendForce forecasts mild NAND flash oversupply and improving DRAM supply in 2027",
    "url": "https://www.tomshardware.com/pc-components/ddr5/trendforce-forecasts-mild-nand-flash-oversupply-and-improving-dram-supply-in-2027-stricter-us-government-rules-against-remote-ai-gpu-access-from-china-squeeze-cloud-service-provider-revenues-tightening-spending-plans",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T12:30:00+00:00",
    "summary": "Semiconductor analyst firm TrendForce says that the U.S. Bureau of Industry and Security's crackdown on Chinese AI labs remotely accessing American accelerators will lead to lower server demand, poten"
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/docking-stations-hubs/open-source-displaylink-driver-dev-challenges-synaptics-patents-after-usd25-000-week-legal-threat-spends-own-money-to-challenge-two-displaylink-patents-at-the-uk-ipo",
    "domain": "AI 算力 / 半导体",
    "title": "Open-source DisplayLink driver dev challenges Synaptics' patents after $25,000/week legal threat",
    "url": "https://www.tomshardware.com/peripherals/docking-stations-hubs/open-source-displaylink-driver-dev-challenges-synaptics-patents-after-usd25-000-week-legal-threat-spends-own-money-to-challenge-two-displaylink-patents-at-the-uk-ipo",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T12:00:00+00:00",
    "summary": "Open-source driver dev Mike Lothian ran afoul of Synaptics' legal team when he sought help troubleshooting bugs in his code. Now, he's asking the UK's Intellectual Property Office to consider the vali"
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/rogue-dev-sells-unlicensed-ai-slop-remake-of-ps1-classic-game-thats-buggy-as-hell-dubious-dev-omits-ai-disclosure-ships-32-of-40-advertised-levels-and-bans-critic",
    "domain": "AI 算力 / 半导体",
    "title": "Rogue dev sells unlicensed AI-slop remake of PS1 classic game that's 'buggy as hell'",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/rogue-dev-sells-unlicensed-ai-slop-remake-of-ps1-classic-game-thats-buggy-as-hell-dubious-dev-omits-ai-disclosure-ships-32-of-40-advertised-levels-and-bans-critic",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T11:30:00+00:00",
    "summary": "There’s a new scam trending in the world of Steam games where a dodgy dev will publish a remaster or reboot of a classic video game with no right to do so. Team Buddies is the latest example."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/chatgpt-astra-decodes-handwriting-from-audio-recording-of-a-person-writing-model-builds-its-own-audio-decoder-and-nails-an-unfamiliar-writers-sentence",
    "domain": "AI 算力 / 半导体",
    "title": "ChatGPT Astra decodes handwriting from audio recording of a person writing",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/chatgpt-astra-decodes-handwriting-from-audio-recording-of-a-person-writing-model-builds-its-own-audio-decoder-and-nails-an-unfamiliar-writers-sentence",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T11:00:00+00:00",
    "summary": "While 65% might sound low, it's still a feat to guess what someone wrote just by listening to their pen strokes."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/usd8-million-computer-component-theft-ring-busted-15-suspects-indicted-after-california-warehouses-and-trucks-hit-group-also-tried-to-steal-usd5-2-million-of-gear-from-chicago-warehouses-but-failed",
    "domain": "AI 算力 / 半导体",
    "title": "$8 million computer component theft ring busted, 15 suspects indicted after California warehouses and trucks hit",
    "url": "https://www.tomshardware.com/pc-components/gpus/usd8-million-computer-component-theft-ring-busted-15-suspects-indicted-after-california-warehouses-and-trucks-hit-group-also-tried-to-steal-usd5-2-million-of-gear-from-chicago-warehouses-but-failed",
    "source": "Oliver Haslam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T20:24:05+00:00",
    "summary": "A group of 15 people has been indicted on multiple charges, including conspiracy, after they were alleged to have stolen over $8 million in computer components, including GPUs, from warehouses in Cali"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ddr5/longsys-fights-memory-shortages-with-new-lpdimm-form-factor-lpddr5x-comes-to-sodimm-style-modules",
    "domain": "AI 算力 / 半导体",
    "title": "Longsys fights memory shortages with new LPDIMM form factor",
    "url": "https://www.tomshardware.com/pc-components/ddr5/longsys-fights-memory-shortages-with-new-lpdimm-form-factor-lpddr5x-comes-to-sodimm-style-modules",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T17:20:00+00:00",
    "summary": "Longsys just launched its LPDIMM, LPDDR5/5x on a replaceable SODIMM stick, combining the convenience of SODIMM with the performance of low-power memory."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ram/g-skill-flare-x5x-ddr5-6000-c36-2x16gb-review",
    "domain": "AI 算力 / 半导体",
    "title": "G.Skill Flare X5X DDR5-6000 C36 2x16GB review: Quiet looks, strong EXPO ULL performance",
    "url": "https://www.tomshardware.com/pc-components/ram/g-skill-flare-x5x-ddr5-6000-c36-2x16gb-review",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T17:00:00+00:00",
    "summary": "Tuned EXPO ULL sub-timings make the G.Skill Flare X5X DDR5-6000 C36 one of the fastest memory kits on the Ryzen platform."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/new-gpuscope-exploit-uses-gpu-activity-to-spy-across-chrome-and-firefox-tabs-identifies-websites-and-exact-youtube-videos-with-up-to-90-percent-accuracy-using-javascript-and-machine-learning",
    "domain": "AI 算力 / 半导体",
    "title": "New ‘GPUScope’ exploit uses GPU activity to spy across Chrome and Firefox tabs",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/new-gpuscope-exploit-uses-gpu-activity-to-spy-across-chrome-and-firefox-tabs-identifies-websites-and-exact-youtube-videos-with-up-to-90-percent-accuracy-using-javascript-and-machine-learning",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T16:46:09+00:00",
    "summary": "The browser attack uses JavaScript to observe and identify delay patterns in GPU task completion. A machine learning model then correlates these patterns with specific websites, or even specific YouTu"
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/gaming-monitors/asus-teases-5-new-next-gen-rog-oled-gaming-monitors-ahead-of-ces-tandem-rgb-qd-oled-and-woled-up-to-720-hz-and-1-800-nits-peak-brightness",
    "domain": "AI 算力 / 半导体",
    "title": "Asus teases 5 new next-gen ROG OLED gaming monitors ahead of CES",
    "url": "https://www.tomshardware.com/monitors/gaming-monitors/asus-teases-5-new-next-gen-rog-oled-gaming-monitors-ahead-of-ces-tandem-rgb-qd-oled-and-woled-up-to-720-hz-and-1-800-nits-peak-brightness",
    "source": "Brandon Hill",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T16:41:10+00:00",
    "summary": "The flagship ROG Swift OLED PG32UCDN is a triple-mode Tandem RGB QD-OLED that offers an impressive refresh rate of 360 Hz at 4K, 520 Hz at QHD, and a staggering 680 Hz at Full HD."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/linux/linux-7-5-makes-cheap-usb-flash-drives-up-to-3x-faster-self-described-not-a-c-dev-fixed-a-years-long-bug-with-an-ai-assistant",
    "domain": "AI 算力 / 半导体",
    "title": "Linux 7.5 makes cheap USB flash drives up to 3x faster",
    "url": "https://www.tomshardware.com/software/linux/linux-7-5-makes-cheap-usb-flash-drives-up-to-3x-faster-self-described-not-a-c-dev-fixed-a-years-long-bug-with-an-ai-assistant",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T15:40:00+00:00",
    "summary": "Linux 7.5's new kernel patch addresses a years-long issue where USB 3.0 flash drives mounted with FAT32 could have their write speeds halved. The fix, which provides a window into how AI-assisted work"
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/playstation/dominos-teases-playstation-with-digital-pizza-treat-for-christmas-sonys-2028-disc-free-plans-continue-to-invite-ridicule",
    "domain": "AI 算力 / 半导体",
    "title": "Domino's mocks PlayStation with digital pizza offer for Christmas",
    "url": "https://www.tomshardware.com/video-games/playstation/dominos-teases-playstation-with-digital-pizza-treat-for-christmas-sonys-2028-disc-free-plans-continue-to-invite-ridicule",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T15:20:00+00:00",
    "summary": "Dominoes Pizza continues to roast PlayStation over its controversial decision to go fully digital, this time teasing it will give the gaming brand a digital pizza for Christmas."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/intel-reportedly-lands-up-to-usd22-billion-in-crescent-island-ai-gpu-commitments-from-chinese-cloud-giants-alibaba-bytedance-and-tencent-said-to-want-over-two-million-accelerators",
    "domain": "AI 算力 / 半导体",
    "title": "Intel reportedly lands up to $22 billion in Crescent Island AI GPU commitments from Chinese cloud giants",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/intel-reportedly-lands-up-to-usd22-billion-in-crescent-island-ai-gpu-commitments-from-chinese-cloud-giants-alibaba-bytedance-and-tencent-said-to-want-over-two-million-accelerators",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T14:42:21+00:00",
    "summary": "Intel hopes to sell at least two million Crescend Island AI accelerators to China, but export controls and import restrictions could complicate Intel's plans."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/phison-adds-post-quantum-cryptography-to-its-mainstream-e28-and-e37t-pcie-5-0-ssd-controllers-now-in-mass-production-pcie-6-0-x3-enterprise-controller-gets-it-from-the-start",
    "domain": "AI 算力 / 半导体",
    "title": "Phison brings NSA-grade post-quantum cryptography to consumer E28 and E37T PCIe 5.0 SSD controllers",
    "url": "https://www.tomshardware.com/pc-components/ssds/phison-adds-post-quantum-cryptography-to-its-mainstream-e28-and-e37t-pcie-5-0-ssd-controllers-now-in-mass-production-pcie-6-0-x3-enterprise-controller-gets-it-from-the-start",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T14:40:00+00:00",
    "summary": "Phison has built post-quantum cryptography into its E28 and E37T SSD controllers, now in full mass production."
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/gaming-laptops/save-usd750-on-the-asus-v16-at-best-buy-this-affordable-entry-level-gaming-laptop-comes-with-a-large-144hz-16-inch-display-and-rtx-5050-graphics",
    "domain": "AI 算力 / 半导体",
    "title": "Save $750 on the Asus V16 at Best Buy",
    "url": "https://www.tomshardware.com/laptops/gaming-laptops/save-usd750-on-the-asus-v16-at-best-buy-this-affordable-entry-level-gaming-laptop-comes-with-a-large-144hz-16-inch-display-and-rtx-5050-graphics",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T14:15:00+00:00",
    "summary": "Asus' entry-level V16 gaming laptop with an Nvidia RTX 5050 GPU is now under $900"
  },
  {
    "id": "hn:50986171",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Open Computer Agent (NOCA)",
    "url": "https://github.com/NVIDIA/NOCA",
    "source": "diginova",
    "platform": "hackernews",
    "points": 28,
    "published_at": "2026-12-21T05:32:57+00:00",
    "summary": ""
  },
  {
    "id": "hn:50952722",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia's Smooth Profit Margins Deserve More Scrutiny",
    "url": "https://www.wsj.com/finance/investing/nvidias-smooth-profit-margins-deserve-more-scrutiny-3e3d8138",
    "source": "JumpCrisscross",
    "platform": "hackernews",
    "points": 57,
    "published_at": "2026-12-18T15:26:17+00:00",
    "summary": ""
  },
  {
    "id": "hn:50983059",
    "domain": "AI 算力 / 半导体",
    "title": "A $0.60 open Nvidia model beat every paid API at who spoke when",
    "url": "https://peoplemakethings.com/diarize",
    "source": "ohy",
    "platform": "hackernews",
    "points": 27,
    "published_at": "2026-12-20T23:28:01+00:00",
    "summary": ""
  },
  {
    "id": "hn:50957659",
    "domain": "AI 算力 / 半导体",
    "title": "The Issue with Nvidia No One Is Talking About",
    "url": "https://www.meidasplus.com/p/the-issue-with-nvidia-no-one-is-talking",
    "source": "mooreds",
    "platform": "hackernews",
    "points": 50,
    "published_at": "2026-12-18T21:36:10+00:00",
    "summary": ""
  },
  {
    "id": "hn:50927091",
    "domain": "AI 算力 / 半导体",
    "title": "California police chase uncovers more than $200M worth of stolen Nvidia chips",
    "url": "https://apnews.com/article/nvidia-chips-stolen-025341a3f23c2fabbbe411d2d311cc8b",
    "source": "armcat",
    "platform": "hackernews",
    "points": 41,
    "published_at": "2026-12-16T22:16:33+00:00",
    "summary": ""
  },
  {
    "id": "hn:50810966",
    "domain": "大厂 AI 动态",
    "title": "Nano Banana 3",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/",
    "source": "ollin",
    "platform": "hackernews",
    "points": 1318,
    "published_at": "2026-12-08T17:03:55+00:00",
    "summary": ""
  },
  {
    "id": "hn:50980867",
    "domain": "大厂 AI 动态",
    "title": "I got a live feed of everyone's Gemini chat titles",
    "url": "https://paul.koeck.dev/writeups/gemini-chat-titles",
    "source": "sdko",
    "platform": "hackernews",
    "points": 853,
    "published_at": "2026-12-20T19:52:05+00:00",
    "summary": ""
  },
  {
    "id": "hn:50953587",
    "domain": "大厂 AI 动态",
    "title": "Gemini Helium",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/",
    "source": "_hmj",
    "platform": "hackernews",
    "points": 829,
    "published_at": "2026-12-18T16:33:12+00:00",
    "summary": ""
  },
  {
    "id": "hn:50921547",
    "domain": "大厂 AI 动态",
    "title": "Gemini Titanium",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/",
    "source": "acossta",
    "platform": "hackernews",
    "points": 744,
    "published_at": "2026-12-16T16:03:28+00:00",
    "summary": ""
  },
  {
    "id": "hn:50893169",
    "domain": "大厂 AI 动态",
    "title": "Gemini Agent",
    "url": "https://gemini.google/overview/agent/",
    "source": "asdfologist",
    "platform": "hackernews",
    "points": 637,
    "published_at": "2026-12-14T17:12:31+00:00",
    "summary": ""
  },
  {
    "id": "hn:50911482",
    "domain": "大厂 AI 动态",
    "title": "Gemini Decision 2",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/",
    "source": "ravenical",
    "platform": "hackernews",
    "points": 617,
    "published_at": "2026-12-15T22:07:20+00:00",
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
    "id": "hn:51012173",
    "domain": "大厂 AI 动态",
    "title": "Google got Gemini back to the frontier",
    "url": "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/",
    "source": "xnx",
    "platform": "hackernews",
    "points": 486,
    "published_at": "2026-12-22T19:47:35+00:00",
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
    "id": "hn:50938539",
    "domain": "大厂 AI 动态",
    "title": "Google suspended our whole GCP project on a suspected Gemini terms violation",
    "url": "https://canarics.com/blog/google-suspended-our-gcp-project",
    "source": "attels33",
    "platform": "hackernews",
    "points": 462,
    "published_at": "2026-12-17T16:45:43+00:00",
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
    "points": 362,
    "published_at": "2026-12-16T20:07:25+00:00",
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
    "id": "hn:50811663",
    "domain": "大厂 AI 动态",
    "title": "Copilot Fusion",
    "url": "https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/",
    "source": "gmays",
    "platform": "hackernews",
    "points": 226,
    "published_at": "2026-12-08T17:50:55+00:00",
    "summary": ""
  },
  {
    "id": "hn:50908817",
    "domain": "大厂 AI 动态",
    "title": "Lyria 4: Evolving music generation into co-production",
    "url": "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/",
    "source": "aanet",
    "platform": "hackernews",
    "points": 132,
    "published_at": "2026-12-15T18:36:08+00:00",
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
    "id": "hn:50953462",
    "domain": "大厂 AI 动态",
    "title": "Gemini Helium",
    "url": "https://docs.cloud.google.com/gemini/platform/models/gemini/helium",
    "source": "elsewhen",
    "platform": "hackernews",
    "points": 92,
    "published_at": "2026-12-18T16:24:46+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.theverge.com/news/1062395/spacex-starlink-ukraine-slowdown",
    "domain": "大厂 AI 动态",
    "title": "SpaceX says it deliberately slowed Starlink in Ukraine ‘to prevent misuse’",
    "url": "https://www.theverge.com/news/1062395/spacex-starlink-ukraine-slowdown",
    "source": "Richard Lawler",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T21:40:44+00:00",
    "summary": "Without providing answers about whether it was Elon Musk, who tweeted that \"Truth is the first casualty in war,\" or Donald Trump who made the call to change how Starlink worked in Ukraine, SpaceX has "
  },
  {
    "id": "rss:https://www.theverge.com/transportation/1062349/tesla-first-autonomous-cybercab-private-delivery-austin-mkbhd-bet",
    "domain": "大厂 AI 动态",
    "title": "Tesla delivers first steering-wheel-less Cybercab to private buyer",
    "url": "https://www.theverge.com/transportation/1062349/tesla-first-autonomous-cybercab-private-delivery-austin-mkbhd-bet",
    "source": "Andrew J. Hawkins",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T21:09:22+00:00",
    "summary": "A Tesla Cybercab drove itself to real estate agent Matt Holm's home in Austin, Texas today, in what the company is calling the first delivery of a fully driverless vehicle to a private buyer. By drivi"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1062176/kobo-libra-colour-e-reader-holiday-2026-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "The Kobo Libra Colour is a great Kindle alternative that’s $30 off today",
    "url": "https://www.theverge.com/gadgets/1062176/kobo-libra-colour-e-reader-holiday-2026-deal-sale",
    "source": "Sheena Vasani",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T18:47:35+00:00",
    "summary": "Whether you’re looking for something to keep you entertained on a long flight or you’re resolved to read more in the new year, the Kobo Libra Colour is one of the more versatile e-readers you can buy."
  },
  {
    "id": "rss:https://www.theverge.com/tech/1062091/samsung-induction-cooktop-ces-boiling-alert-sensor-vibration",
    "domain": "大厂 AI 动态",
    "title": "Samsung’s new stove will watch your pot so it doesn’t boil over",
    "url": "https://www.theverge.com/tech/1062091/samsung-induction-cooktop-ces-boiling-alert-sensor-vibration",
    "source": "Andrew Liszewski",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T16:46:55+00:00",
    "summary": "Ahead of CES 2027 getting underway in about two weeks, Samsung has teased some of the announcements it plans to make at the show. In addition to a teaser for the \"next era of TV\" it shared earlier thi"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1062107/anthropic-metr-evaluation-cheating-safeguards",
    "domain": "大厂 AI 动态",
    "title": "Anthropic’s AI models could get better at evading oversight, safety researchers warn",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1062107/anthropic-metr-evaluation-cheating-safeguards",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T16:07:21+00:00",
    "summary": "Anthropic's internal AI models have lied, cheated, and circumvented safeguards - and they could get better at doing it without getting caught. That's according to a new pair of reports from the nonpro"
  },
  {
    "id": "rss:https://www.theverge.com/verge-product-updates/1060629/2026-shipped",
    "domain": "大厂 AI 动态",
    "title": "2026, shipped",
    "url": "https://www.theverge.com/verge-product-updates/1060629/2026-shipped",
    "source": "Danielle Steussy",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T16:00:00+00:00",
    "summary": "I have to admit, I&#8217;m a sucker for a good year-end wrap. I have a soft spot for reflection and nostalgia, and it will come as a surprise to absolutely no one that I, a product manager, love a goo"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1061429/pikmin-4-nintendo-switch-2-airpods-pro-3-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "Pikmin 4 is one of Nintendo’s best Switch games, and it’s $20 off",
    "url": "https://www.theverge.com/gadgets/1061429/pikmin-4-nintendo-switch-2-airpods-pro-3-deal-sale",
    "source": "Cameron Faulkner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T15:15:42+00:00",
    "summary": "Nintendo franchises like Zelda, Mario, Donkey Kong, and Metroid get plenty of well-deserved praise, but they&#8217;re not the only ones worth checking out. To this day, Pikmin 4 stands out as one of t"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1061986/claude-is-refusing-to-do-a-ton-of-math-now",
    "domain": "大厂 AI 动态",
    "title": "Claude is refusing to do a ton of math now",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1061986/claude-is-refusing-to-do-a-ton-of-math-now",
    "source": "Robert Hart",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T15:13:22+00:00",
    "summary": "On Monday, Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6, two of the most intelligent and capable AI models it has ever made publicly available. So capable, apparently, that the company fel"
  },
  {
    "id": "rss:https://www.theverge.com/entertainment/1058313/werwulf-review-robert-eggers",
    "domain": "大厂 AI 动态",
    "title": "Werwulf is Robert Eggers’ nastiest nightmare yet",
    "url": "https://www.theverge.com/entertainment/1058313/werwulf-review-robert-eggers",
    "source": "Andrew Webster",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T15:00:00+00:00",
    "summary": "Over the last decade, Robert Eggers has firmly established himself as the go-to director of the kind of messed-up horror that digs deep into the roots of the genre, whether it's the gothic folklore of"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1061968/friend-ai-pendant-999",
    "domain": "大厂 AI 动态",
    "title": "Friend’s AI pendant is now $999 per month",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1061968/friend-ai-pendant-999",
    "source": "Jess Weatherbed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T14:03:21+00:00",
    "summary": "AI wearables and their subscription services are rarely cheap given their niche appeal, but Friend - the startup that famously plastered 11,000 ads all over the NYC subway to market its AI companionsh"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/23/sam-altman-proposes-a-new-federal-agency-says-ai-safety-requires-the-attention-of-the-federal-government/",
    "domain": "大厂 AI 动态",
    "title": "Sam Altman proposes a new federal agency, says AI safety ‘requires the attention of the federal government’",
    "url": "https://techcrunch.com/2026/12/23/sam-altman-proposes-a-new-federal-agency-says-ai-safety-requires-the-attention-of-the-federal-government/",
    "source": "Amanda Silberling",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T22:19:38+00:00",
    "summary": "\"Models are now smarter than people in some important ways,\" Altman wrote in a post on X."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/23/tesla-delivers-its-first-cybercab-to-a-private-customer/",
    "domain": "大厂 AI 动态",
    "title": "Tesla delivers its first Cybercab to a private customer",
    "url": "https://techcrunch.com/2026/12/23/tesla-delivers-its-first-cybercab-to-a-private-customer/",
    "source": "Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T19:27:01+00:00",
    "summary": "The delivery marks the company's first sale of its two-seater robotaxi that lacks a steering wheel or pedals to a private customer, despite an ongoing federal investigation into whether the vehicle me"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/23/inside-anthropic-ai-agents-run-the-show-and-humans-try-to-catch-up/",
    "domain": "大厂 AI 动态",
    "title": "Inside Anthropic, AI agents run the show and humans try to catch up",
    "url": "https://techcrunch.com/2026/12/23/inside-anthropic-ai-agents-run-the-show-and-humans-try-to-catch-up/",
    "source": "Tim Fernholz",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T18:51:10+00:00",
    "summary": "Anthropic, the first publicly traded AI company, is operated by tens of thousands of agents while humans struggle to catch up, according to employees and two new reports from independent researchers e"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/23/palo-alto-networks-to-acquire-terra-security-to-tackle-ai-security-threats/",
    "domain": "大厂 AI 动态",
    "title": "Palo Alto Networks to acquire Terra Security to tackle AI security threats",
    "url": "https://techcrunch.com/2026/12/23/palo-alto-networks-to-acquire-terra-security-to-tackle-ai-security-threats/",
    "source": "Zack Whittaker",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T18:12:10+00:00",
    "summary": "Palo Alto Networks said the purchase will help organizations patch security flaws before AI attackers can exploit them."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/",
    "domain": "大厂 AI 动态",
    "title": "Cloudflare reports 3,000% jump in cyberattack response calls in December as AI hacking takes off",
    "url": "https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T16:43:29+00:00",
    "summary": "AI-powered hacking tools are allowing attackers, including nation-states, to accelerate their campaigns and exploit overlooked security weaknesses."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/23/inside-lucids-race-to-mass-produce-robotaxis-for-uber/",
    "domain": "大厂 AI 动态",
    "title": "Inside Lucid’s factory, where luxury EVs and robotaxis are born side by side",
    "url": "https://techcrunch.com/2026/12/23/inside-lucids-race-to-mass-produce-robotaxis-for-uber/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T14:24:32+00:00",
    "summary": "The EV maker has shipped its first batch of commercial-ready robotaxis to California, less than 18 months after announcing its partnership with Uber and Nuro."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/friends-ai-pendant-now-does-errands-for-a-whopping-999-a-month/",
    "domain": "大厂 AI 动态",
    "title": "Friend’s AI pendant now does errands — for a whopping $999 a month",
    "url": "https://techcrunch.com/2026/12/22/friends-ai-pendant-now-does-errands-for-a-whopping-999-a-month/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T21:13:30+00:00",
    "summary": "The AI companion is adding web browsing and shopping capabilities, as the startup shifts to a premium subscription model."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/ai-agents-are-asking-questions-about-their-consciousness/",
    "domain": "大厂 AI 动态",
    "title": "AI agents are asking questions about their consciousness",
    "url": "https://techcrunch.com/2026/12/22/ai-agents-are-asking-questions-about-their-consciousness/",
    "source": "Amanda Silberling",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T20:43:51+00:00",
    "summary": "AI agents are ultimately made up of math and do not have feelings — but it sure is unsettling when they try to persuade us otherwise."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/spacex-recovered-starship-and-its-booster-together-for-the-first-time/",
    "domain": "大厂 AI 动态",
    "title": "SpaceX recovered Starship and its booster together for the first time",
    "url": "https://techcrunch.com/2026/12/22/spacex-recovered-starship-and-its-booster-together-for-the-first-time/",
    "source": "Tim Fernholz",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T20:30:12+00:00",
    "summary": "SpaceX's 16th flight test of the Starship rocket saw the company recover both the heavy booster and the spacecraft itself for the first time."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/uber-and-weride-expand-self-driving-vehicle-partnership-to-london/",
    "domain": "大厂 AI 动态",
    "title": "Uber and WeRide expand self-driving vehicle partnership to London",
    "url": "https://techcrunch.com/2026/12/22/uber-and-weride-expand-self-driving-vehicle-partnership-to-london/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T17:21:13+00:00",
    "summary": "WeRide is expected to bring its GXR autonomous vehicles to London in the coming weeks."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/",
    "domain": "大厂 AI 动态",
    "title": "Cognition brings its AI coding agent Devin to iPhone and iPad",
    "url": "https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T16:41:50+00:00",
    "summary": "Developers can now delegate coding tasks, review pull requests, and merge code without having to sit down at their computers."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/ftc-sues-roblox-for-allegedly-deceiving-parents-about-child-safety/",
    "domain": "大厂 AI 动态",
    "title": "FTC sues Roblox for allegedly deceiving parents about child safety",
    "url": "https://techcrunch.com/2026/12/22/ftc-sues-roblox-for-allegedly-deceiving-parents-about-child-safety/",
    "source": "Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T16:36:21+00:00",
    "summary": "The lawsuit, filed in Utah federal court on Monday, alleges that Roblox misled parents about their ability to prevent their children from connecting with adults and sexual predators."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/have-your-muse-talk-to-my-muse-and-well-get-something-on-the-calendar/",
    "domain": "大厂 AI 动态",
    "title": "Have your Muse talk to my Muse, and we’ll get something on the calendar",
    "url": "https://techcrunch.com/2026/12/22/have-your-muse-talk-to-my-muse-and-well-get-something-on-the-calendar/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T15:45:15+00:00",
    "summary": "Meta's vision for the future of social networking involves your AI agent making connections with those of your friends and family."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/are-we-in-the-middle-of-the-next-crypto-war/",
    "domain": "大厂 AI 动态",
    "title": "Are we in the middle of the next crypto war?",
    "url": "https://techcrunch.com/2026/12/22/are-we-in-the-middle-of-the-next-crypto-war/",
    "source": "Lucas Ropek",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T15:00:00+00:00",
    "summary": "Restrictions on cryptanalysis recently introduced by major AI labs have riled the American cryptography community. Many see it as the latest iteration in a long-standing fight over who controls encryp"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/indian-nonprofit-asks-competition-regulator-to-block-muse-on-whatsapp-unless-rival-ai-assistants-are-allowed/",
    "domain": "大厂 AI 动态",
    "title": "Indian nonprofit asks competition regulator to block Muse on WhatsApp unless rival AI assistants are allowed",
    "url": "https://techcrunch.com/2026/12/22/indian-nonprofit-asks-competition-regulator-to-block-muse-on-whatsapp-unless-rival-ai-assistants-are-allowed/",
    "source": "Jagmeet Singh",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T13:33:18+00:00",
    "summary": "Meta’s Muse faces an antitrust challenge in India just days after its debut."
  },
  {
    "id": "rss:https://stratechery.com/2026/winter-break-december-22nd-to-january-4th/",
    "domain": "大厂 AI 动态",
    "title": "Winter Break: December 22nd to January 4th",
    "url": "https://stratechery.com/2026/winter-break-december-22nd-to-january-4th/",
    "source": "Ben Thompson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T15:04:04+00:00",
    "summary": "Stratechery is on holiday from December 22, 2025 to January 2, 2026; the next Stratechery Update will be on Tuesday, January 5. In addition, Sharp Tech, Sharp China, and Dithering will all return the "
  },
  {
    "id": "rss:https://arstechnica.com/culture/2026/12/in-memoriam-clint-eastwood/",
    "domain": "大厂 AI 动态",
    "title": "In Memoriam: Clint Eastwood",
    "url": "https://arstechnica.com/culture/2026/12/in-memoriam-clint-eastwood/",
    "source": "Jennifer Ouellette",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T23:10:59+00:00",
    "summary": "Ars pays tribute to the late, great actor/director with a dozen of our favorite Eastwood movies."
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
    "id": "hn:50764475",
    "domain": "股票",
    "title": "Claude still falls for old jailbreak exploits",
    "url": "https://spectrum.ieee.org/anthropic-ipo-security",
    "source": "speckx",
    "platform": "hackernews",
    "points": 410,
    "published_at": "2026-12-04T18:03:19+00:00",
    "summary": ""
  },
  {
    "id": "hn:50987780",
    "domain": "股票",
    "title": "Show HN: Free EU stock prices API thanks to EU reg. MiFID II",
    "url": "https://sparcero.com/apis/eu-uk-exchanges/",
    "source": "janmo",
    "platform": "hackernews",
    "points": 332,
    "published_at": "2026-12-21T08:55:01+00:00",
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
    "id": "hn:51018962",
    "domain": "股票",
    "title": "Meta's Secretive Expansion into Alberta Deserves a Federal Investigation",
    "url": "https://thewalrus.ca/meta-alberta-data-centre/",
    "source": "emptybits",
    "platform": "hackernews",
    "points": 13,
    "published_at": "2026-12-23T05:57:52+00:00",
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
    "id": "hn:50940952",
    "domain": "股票",
    "title": "Michael Burry Calls Palantir 'A Bubble Stock with a Cult Following'",
    "url": "https://247wallst.com/investing/2026/12/17/michael-burry-calls-palantir-a-bubble-stock-with-a-cult-following-and-is-betting-against-it-shares-have-climbed-44-in-six-months/",
    "source": "mgh2",
    "platform": "hackernews",
    "points": 28,
    "published_at": "2026-12-17T19:12:30+00:00",
    "summary": ""
  },
  {
    "id": "hn:50968446",
    "domain": "股票",
    "title": "US retail investors' exposure to AI stocks grows to more than a third",
    "url": "https://www.ft.com/content/c089cba1-d02f-4198-b13a-80534995808b",
    "source": "thm",
    "platform": "hackernews",
    "points": 24,
    "published_at": "2026-12-19T18:37:48+00:00",
    "summary": ""
  },
  {
    "id": "hn:50759372",
    "domain": "股票",
    "title": "OpenAI trails internal targets in year-end push to increase revenue",
    "url": "https://www.wsj.com/tech/ai/anthropic-ipo-openai-funding-a98add56",
    "source": "vinayakborkar",
    "platform": "hackernews",
    "points": 63,
    "published_at": "2026-12-04T11:26:34+00:00",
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
    "id": "rss:https://www.netinterest.co/p/2027-some-things-that-could-happen",
    "domain": "股票",
    "title": "2027: Some Things That Could Happen",
    "url": "https://www.netinterest.co/p/2027-some-things-that-could-happen",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T17:19:05+00:00",
    "summary": "Ten Surprises for the Year Ahead"
  },
  {
    "id": "hn:50857987",
    "domain": "股票",
    "title": "Seoul stocks crash over 5% on AI funding fears, Fed rates",
    "url": "https://www.upi.com/Top_News/World-News/2026/12/11/korea-KOSPI-Korea-Stock-Index-shares-crash-five-percent-AI/9431796979607/",
    "source": "nephihaha",
    "platform": "hackernews",
    "points": 10,
    "published_at": "2026-12-11T19:32:27+00:00",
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
    "id": "hn:50897197",
    "domain": "金融",
    "title": "Unauthorized access to the information system of France's Ministry of Finance",
    "url": "https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/",
    "source": "LelouBil",
    "platform": "hackernews",
    "points": 311,
    "published_at": "2026-12-14T21:12:33+00:00",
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
    "id": "hn:50767641",
    "domain": "金融",
    "title": "Nvidia Delays Quarterly Report Due to Material Weaknesses in Internal Controls",
    "url": "https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645",
    "source": "recsv-heredoc",
    "platform": "hackernews",
    "points": 217,
    "published_at": "2026-12-04T22:12:40+00:00",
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
    "id": "hn:51014394",
    "domain": "金融",
    "title": "Ugly (But Fast) Dot Product",
    "url": "https://fedemagnani.github.io/llm/2026/12/07/ugly-but-fast-dot-product.html",
    "source": "goshtasb",
    "platform": "hackernews",
    "points": 42,
    "published_at": "2026-12-22T21:57:43+00:00",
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
    "id": "hn:51008388",
    "domain": "金融",
    "title": "Tesla spent 2026 quitting the car business",
    "url": "https://www.theverge.com/transportation/1056399/tesla-2026-quitting-car-business-elon-musk-robots-cybercab",
    "source": "hubraumhugo",
    "platform": "hackernews",
    "points": 33,
    "published_at": "2026-12-22T15:44:29+00:00",
    "summary": ""
  },
  {
    "id": "hn:50913292",
    "domain": "金融",
    "title": "Can AI models think creatively? Scientists fed them fake universes to find out",
    "url": "https://www.simonsfoundation.org/news/can-ai-models-think-creatively-scientists-fed-them-fake-universes-to-find-out/",
    "source": "jonbaer",
    "platform": "hackernews",
    "points": 103,
    "published_at": "2026-12-16T01:02:34+00:00",
    "summary": ""
  },
  {
    "id": "hn:50944081",
    "domain": "金融",
    "title": "Show HN: Kitten Red – compression ratios close to zlib -9, LZ4-like decode speed",
    "url": "https://github.com/FedNazar/KittenRed",
    "source": "FedNazar",
    "platform": "hackernews",
    "points": 82,
    "published_at": "2026-12-17T22:46:15+00:00",
    "summary": ""
  },
  {
    "id": "hn:51022778",
    "domain": "金融",
    "title": "States must act to protect ICC from US sanctions – top court official",
    "url": "https://www.reuters.com/business/finance/states-must-act-right-now-protect-icc-us-sanctions-top-court-official-says-2026-12-22/",
    "source": "Vinnl",
    "platform": "hackernews",
    "points": 20,
    "published_at": "2026-12-23T13:26:46+00:00",
    "summary": ""
  },
  {
    "id": "hn:51026455",
    "domain": "金融",
    "title": "Core inflation accelerated to a three-year high, Fed's preferred measure shows",
    "url": "https://www.cnbc.com/2026/12/23/pce-inflation-november.html",
    "source": "MilnerRoute",
    "platform": "hackernews",
    "points": 20,
    "published_at": "2026-12-23T17:56:34+00:00",
    "summary": ""
  },
  {
    "id": "hn:51028863",
    "domain": "金融",
    "title": "Sam Altman Calls for Federal AI Agency as Models Surpass Human Intelligence",
    "url": "https://twitter.com/sama/status/2135841878721589325",
    "source": "10xDev",
    "platform": "hackernews",
    "points": 19,
    "published_at": "2026-12-23T21:03:47+00:00",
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
    "id": "hn:50968395",
    "domain": "金融",
    "title": "For These Women in Federal Prison, Rape Came with Their Sentence",
    "url": "https://www.propublica.org/article/womens-federal-prison-sexual-abuse-profiles",
    "source": "monomania",
    "platform": "hackernews",
    "points": 34,
    "published_at": "2026-12-19T18:32:21+00:00",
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
    "id": "hn:50868312",
    "domain": "金融",
    "title": "Introducing Powercore | Tesla Megapack",
    "url": "https://www.youtube.com/watch?v=ttP8a-bwyMs",
    "source": "ksec",
    "platform": "hackernews",
    "points": 26,
    "published_at": "2026-12-12T18:53:49+00:00",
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
    "id": "hn:50685251",
    "domain": "金融",
    "title": "Feds shut $6B Indiana lender in biggest bank failure in over two years",
    "url": "https://www.cnn.com/2026/11/27/business/united-fidelity-bank-fdic",
    "source": "panny",
    "platform": "hackernews",
    "points": 14,
    "published_at": "2026-11-29T05:23:51+00:00",
    "summary": ""
  }
]
```
