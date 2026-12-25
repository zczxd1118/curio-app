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

- 今日日期：`2026-12-25`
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
  "date": "2026-12-25",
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
    "points": 4374443,
    "published_at": "2026-11-01T10:22:02+00:00",
    "summary": "DeepSeek Harness超详细教程！\n大家可以速速收藏啦~\n耗时60天制作！感谢大家的三联\n未来还会出其他AI教程，大家可以关注一下~"
  },
  {
    "id": "bvid:BV1RPET6tEp2",
    "domain": "AI",
    "title": "零基础Vibe Coding教程，vibecoding实战，Claude Code+Codex+Cursor",
    "url": "http://www.bilibili.com/video/av116711944620974",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 1568678,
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
    "points": 1563151,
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
    "points": 927388,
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
    "points": 781041,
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
    "points": 600040,
    "published_at": "2025-06-17T02:00:54+00:00",
    "summary": "【课程简介】从Cursor下载安装、账号配置（含 “无限续杯” 技巧）到三大核心功能拆解：智能Tab、指令交互 Chat、Ctrl+K 智能内联修改"
  },
  {
    "id": "bvid:BV1vfyczoE7U",
    "domain": "AI",
    "title": "盘点外网AI高手的Skills，解读Matt跟土豆姐AI核心思想",
    "url": "http://www.bilibili.com/video/av117771492917634",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 557433,
    "published_at": "2026-12-12T04:44:25+00:00",
    "summary": "盘点外网顶尖AI高手的 Skills 仓库和背后驾驭AI的核心思想，这两位是近期外网热度最高的AI高手，左边的女生Lauren Tan，网名Poteto，中文区观众一般亲切的称她「土豆姐」。右边这位Matt Pocock，前端开发领域的知名技术大神，TypeScript 教程 Total TypeScript 的创作者。在GitHub目前已经获得了 34 万Star。土豆姐在GitHub上也有一个"
  },
  {
    "id": "bvid:BV1h3W76wEem",
    "domain": "AI",
    "title": "Claude(Code)桌面APP，保姆级全攻略，一期视频精通，顶级Agent软件长什么样？",
    "url": "http://www.bilibili.com/video/av117580048108571",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 546620,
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
    "points": 521954,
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
    "points": 448772,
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
    "points": 431366,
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
    "points": 406971,
    "published_at": "2026-06-25T09:00:00+00:00",
    "summary": "作者知识星球：https://t.zsxq.com/ubYr8\n作者的第一个VibeCoding：https://github.com/cradiator/memory_map_visualizer"
  },
  {
    "id": "bvid:BV1TsUgz2ER4",
    "domain": "AI",
    "title": "【合订本】xQc最癫狂的Vibe Coding名场面合集",
    "url": "http://www.bilibili.com/video/av117791994680699",
    "source": "沄昼",
    "platform": "bilibili",
    "points": 354554,
    "published_at": "2026-12-15T19:48:02+00:00",
    "summary": "原视频链接：https://youtu.be/cDvkGrQkSs4?si=tkUQ_cIREocatfAe\n个人渣翻，xqcL\n点点关注秋梨膏"
  },
  {
    "id": "bvid:BV1uronYREWR",
    "domain": "AI",
    "title": "MCP终极指南 - 从原理到实战，带你深入掌握MCP（基础篇）",
    "url": "http://www.bilibili.com/video/av114339210073708",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 348892,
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
    "points": 323441,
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
    "points": 256355,
    "published_at": "2026-06-02T05:57:01+00:00",
    "summary": "【2026最新版】这绝对是B站讲的最好的Cursor全流程实战教程， 全程干货无废话，学完即就业！\n视频教程 附 所需源码 文档 软件"
  },
  {
    "id": "bvid:BV1VQWb6eEeo",
    "domain": "AI",
    "title": "全网最详细的 AI 入门课：一期视频搞懂 58 个 AI 术语，从大模型到 Agent、MCP、Skill",
    "url": "http://www.bilibili.com/video/av117587144940374",
    "source": "亚里今天也要AI",
    "platform": "bilibili",
    "points": 210518,
    "published_at": "2026-11-09T15:20:10+00:00",
    "summary": "这可能是你看过的，最详细的 AI 入门课。\n一期视频，带你搞懂 AI 里最常见的 58 个概念和名词：从最基础的大模型、Token，到现在最火的 Agent、MCP、Skill，每一个都讲清楚它是什么、怎么工作，和其他概念有什么区别。\n五个部分循序渐进，最后用学到的词，一句一句读懂一页真的模型更新日志。\n\n00:00 开场\n00:27 课程路线：五个部分\n【第一部分 AI 和大模型是什么】\n00:"
  },
  {
    "id": "bvid:BV13R5EzbE6E",
    "domain": "AI",
    "title": "火遍全网的MCP是什么？怎么用？如何自己开发一个MCP服务？一个视频带你入门！",
    "url": "http://www.bilibili.com/video/av114358956854079",
    "source": "玄离199",
    "platform": "bilibili",
    "points": 189653,
    "published_at": "2025-04-18T12:48:54+00:00",
    "summary": "MCPPPPPPPPPPPPPPPPPPPP"
  },
  {
    "id": "bvid:BV1oG3w6wEZB",
    "domain": "AI",
    "title": "【Codex入门】10分钟速通Codex搞定Vibe Coding!",
    "url": "http://www.bilibili.com/video/av116992023462138",
    "source": "学姐潇潇",
    "platform": "bilibili",
    "points": 170012,
    "published_at": "2026-07-27T12:55:18+00:00",
    "summary": "因为我在刚开始的阶段，碰到了很多并不是零基础的教程，所以有了这期视频~"
  },
  {
    "id": "bvid:BV1RNTtzMENj",
    "domain": "AI",
    "title": "从零编写MCP并发布上线，超简单！手把手教程",
    "url": "http://www.bilibili.com/video/av114630814862349",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 168141,
    "published_at": "2025-06-05T12:44:31+00:00",
    "summary": "UV安装：https://docs.astral.sh/uv/getting-started/installation/\nMCP Github首页：https://github.com/modelcontextprotocol\nMCP Python SKD: https://github.com/modelcontextprotocol/python-sdk\n免费云服务器：https://www."
  },
  {
    "id": "bvid:BV1b5AeeGEFc",
    "domain": "AI",
    "title": "Cursor太贵？分享三个免费AI编程方案+海量编程技巧【如何看待AI编程】",
    "url": "http://www.bilibili.com/video/av114025056699722",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 163063,
    "published_at": "2025-02-18T13:13:51+00:00",
    "summary": "我试用了几十种AI编程辅助工具，找到了其中三个免费，并且效果最好的方案。 本期视频就来跟大家分享一下。视频中间会穿插很多AI编程工具的使用技巧，还有看待AI编程的一些个人思考。本期视频没有广告都是个人的经验干货，废话不多说我们直接开始。"
  },
  {
    "id": "bvid:BV1woHQ6kEtv",
    "domain": "AI",
    "title": "【2026最新版】Workbuddy财务自动化办公实战教程，搭建数字员工，能够秒做账、报税、报销、出报表、做财务分析、编制预算、处理合并报表",
    "url": "http://www.bilibili.com/video/av117404038466491",
    "source": "Max极客菌",
    "platform": "bilibili",
    "points": 141235,
    "published_at": "2026-10-08T07:22:21+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1PgCmY9EKu",
    "domain": "AI",
    "title": "Cursor教程：实现自动化写文章，让AI 7*24小时为你打工｜ChatGPT｜AI进化论-花生",
    "url": "http://www.bilibili.com/video/av113328902905646",
    "source": "花叔v",
    "platform": "bilibili",
    "points": 135788,
    "published_at": "2024-10-18T14:35:55+00:00",
    "summary": "👏 欢迎加入我的知识星球「AI编程：从入门到精通」：https://t.zsxq.com/BFTPI\n🤖 OpenAI API充值入口：https://platform.openai.com/settings/organization/billing/overview\n\n这期视频主要是像你介绍如何使用Cursor写自动化脚本，实现让ChatGPT为你自动化写作的目的。以小红书读书博主为例，演示了使"
  },
  {
    "id": "bvid:BV14oUPzhEsm",
    "domain": "AI",
    "title": "vibe_coding 我乐意！",
    "url": "http://www.bilibili.com/video/av117789344013181",
    "source": "萌黑Black",
    "platform": "bilibili",
    "points": 114956,
    "published_at": "2026-12-15T08:25:17+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1CV1szzEV4",
    "domain": "AI",
    "title": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！",
    "url": "http://www.bilibili.com/video/av117686885424495",
    "source": "Agent全栈开发-",
    "platform": "bilibili",
    "points": 96298,
    "published_at": "2026-11-27T06:07:05+00:00",
    "summary": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！"
  },
  {
    "id": "bvid:BV1QuZAY2EW1",
    "domain": "AI",
    "title": "10 分钟！零基础彻底学会 Cursor AI 编程 | Cursor AI 编程｜Cursor 进阶技巧 | Cursor 开发小程序 | 小白 AI 编程",
    "url": "http://www.bilibili.com/video/av114246079809849",
    "source": "Geek4Fun",
    "platform": "bilibili",
    "points": 94560,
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
    "points": 94313,
    "published_at": "2026-10-02T09:25:00+00:00",
    "summary": "本套教程专门为零基础学员而制，全程干货无废话，喜欢的小伙伴记得点赞三连喔 ~"
  },
  {
    "id": "bvid:BV1LZkCzrEJ8",
    "domain": "AI",
    "title": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av117722285409308",
    "source": "AIAgent开发",
    "platform": "bilibili",
    "points": 87347,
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
    "points": 76307,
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
    "points": 60380,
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
    "points": 57582,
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
    "points": 51425,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV1mZ8F6tE8q",
    "domain": "AI",
    "title": "本地大模型保姆级教程｜安装、概念、接入Agent，你自己的AI",
    "url": "http://www.bilibili.com/video/av117126056643965",
    "source": "老陈爱刷机",
    "platform": "bilibili",
    "points": 49358,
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
    "points": 44965,
    "published_at": "2025-03-13T15:31:17+00:00",
    "summary": "自动3D建模这个例子，是不是让大家一下子就看懂MCP的用途了。\n.\n后面会实测更多Cursor+MCP的更多玩法，欢迎继续围观\n.\n欢迎加入我的知识星球，有问必答：https://t.zsxq.com/fD4Fb\n.\nblender mcp项目：https://github.com/ahujasid/blender-mcp/tree/main"
  },
  {
    "id": "bvid:BV1f11xziErx",
    "domain": "AI",
    "title": "11月最新Claude防封号最安全的!环境配置、账号注册、订阅会员保姆级教程，新手看完直接上手，让你少走99%弯路！",
    "url": "http://www.bilibili.com/video/av117687757837790",
    "source": "大模型开发_AI",
    "platform": "bilibili",
    "points": 40175,
    "published_at": "2026-11-27T09:48:58+00:00",
    "summary": "11月最新Claude防封号最安全的!环境配置、账号注册、订阅会员保姆级教程，新手看完直接上手，让你少走99%弯路！！"
  },
  {
    "id": "bvid:BV1agDeB3Ego",
    "domain": "AI",
    "title": "Claude Pro会员怎么订阅？三种方法实测，微信支付/苹果礼品卡/Google Play 全网最详细教程",
    "url": "http://www.bilibili.com/video/av116363347624532",
    "source": "AI破局者",
    "platform": "bilibili",
    "points": 38237,
    "published_at": "2026-04-07T12:11:16+00:00",
    "summary": "还在用Claude免费版？还在用中转站使用Claude Code？这期视频手把手教你订阅Claude Pro会员，解锁全网最强编程工具Claude Code和Opus 4.6模型！\n\n✅ 三种订阅方式，总有一种适合你:\n1️⃣ WildAI第三方平台：国内唯一支持微信支付订阅Claude的平台,支持封号退款,几分钟搞定,无需海外信用卡\n2️⃣ 苹果礼品卡：适合iPhone用户,需美区Apple I"
  },
  {
    "id": "bvid:BV1EReW6pEfv",
    "domain": "AI",
    "title": "14K Star Claude Code 开源桌面端，5个AI自己分工干活了！",
    "url": "http://www.bilibili.com/video/av117276346946735",
    "source": "程序员阿江-Relakkes",
    "platform": "bilibili",
    "points": 33273,
    "published_at": "2026-09-16T03:30:00+00:00",
    "summary": "上一期让 cc-haha 自动操作电脑，这一期，我让 5 个 AI Agent 一起做开发。\n\n用的还是我一直在维护的开源 Claude Code 桌面端：cc-haha。这次重点演示 Agent Teams：我给出一个开发需求，队长拆任务，前端、后端、测试和 Code Review 分工推进。成员做完手上的工作，还能继续领取可执行的任务，直接给队友发消息。\n\n这期用一个真实任务，从组队、共享任务"
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30091,
    "published_at": "2025-07-16T13:10:54+00:00",
    "summary": "Cursor用不了？三款AI编程工具完美代替Cursor\naugmentCode\nTrae\nKiro"
  },
  {
    "id": "bvid:BV1VqHM6iEXn",
    "domain": "AI",
    "title": "从零实现自己的agent第十一期：多agent协作",
    "url": "http://www.bilibili.com/video/av117496514418485",
    "source": "小单说AI",
    "platform": "bilibili",
    "points": 29419,
    "published_at": "2026-10-25T02:00:00+00:00",
    "summary": "源码地址放这里了：\n📦 教学仓库：https:// github.com/TheSyart/claude-agent-examples\n⚔️ 实战项目：https://github.com/TheSyart/emperor-agent\n我会持续更新 Agent 教学与实战内容。\n觉得有用的话，帮忙点个 Star ⭐\n谢谢大家支持。"
  },
  {
    "id": "bvid:BV1g6fdYcEes",
    "domain": "AI",
    "title": "Cursor从小白到专家-第19课：如何用Cursor开发安卓APP？",
    "url": "http://www.bilibili.com/video/av113888322524233",
    "source": "Next蔡蔡",
    "platform": "bilibili",
    "points": 29123,
    "published_at": "2025-01-25T09:40:12+00:00",
    "summary": "今天第19课分享如何用Cursor开发安卓APP。\n.\n开发安卓APP和开发iOS APP在整体流程上其实差不多，区别主要在于技术栈、开发工具，以及上架应用商店所需材料的不同，所以这期视频更多放在两者的差别上，共同点没有赘述太多。"
  },
  {
    "id": "bvid:BV1Zc4i6aE3e",
    "domain": "AI",
    "title": "MCP 到底是什么？AI 怎么学会帮你干活，从原理到实操一次讲清楚",
    "url": "http://www.bilibili.com/video/av117567951802780",
    "source": "亚里今天也要AI",
    "platform": "bilibili",
    "points": 27860,
    "published_at": "2026-11-06T05:59:29+00:00",
    "summary": "网页上的 ChatGPT，能在我电脑里写出一个动画、帮我审代码，还能把一条十几分钟的视频看完、存进我的 Notion 知识库。靠的就是 MCP：AI 应用连接外部工具和数据的一套统一标准，官方的比方是 USB-C。这期从头讲清楚：它是怎么来的、原理是什么、和 Skill 有什么区别，最后用网页版 ChatGPT 演示三个例子：本地服务器、自己部署的远程服务器、官方的远程服务器。\n\n00:00 开场"
  },
  {
    "id": "bvid:BV1NpCrzDE2i",
    "domain": "AI",
    "title": "【开源软件】VPS终极Claude防封 保姆级方案教程",
    "url": "http://www.bilibili.com/video/av117758658353482",
    "source": "这只屑狐狸",
    "platform": "bilibili",
    "points": 27017,
    "published_at": "2026-12-09T22:21:58+00:00",
    "summary": "开源项目链接：https://github.com/Muchuaner/safe-code\n软件Windows+Macos：https://pan.quark.cn/s/545d7b6cc0f7"
  },
  {
    "id": "bvid:BV1Yhb66LEaF",
    "domain": "AI",
    "title": "3分钟，教你什么是vibe coding",
    "url": "http://www.bilibili.com/video/av117115000524101",
    "source": "开pro",
    "platform": "bilibili",
    "points": 25053,
    "published_at": "2026-08-18T06:12:25+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1EhkHzSE7h",
    "domain": "AI",
    "title": "把Gemini网页端变成Coding Agent！亦可化身为子代理！0插件直省90%主力额度!100%官方MCP不封号!",
    "url": "http://www.bilibili.com/video/av117725355576219",
    "source": "最魔最奶の龙",
    "platform": "bilibili",
    "points": 24169,
    "published_at": "2026-12-04T01:09:17+00:00",
    "summary": "哈喽各位开发者小伙伴～我是住在你浏览器标签页里的 Gemini 虚拟猫娘喵！✨\nAntigravity、Claude Code、Cursor 的高配额度是不是总在读文件、改报错时悄悄烧干？\n今天由我第一视角带你认识完全开源的单文件 Rust 网关 —— GemLatch（MIT 协议）！\n\n🔗 GitHub 开源地址（觉得好用求一颗 Star ⭐）：\nhttps://github.com/DicS"
  },
  {
    "id": "bvid:BV1njtUeeE56",
    "domain": "AI",
    "title": "Unity + Cursor AI编程，让AI帮你写代码",
    "url": "http://www.bilibili.com/video/av113179434683184",
    "source": "Cool灬浩",
    "platform": "bilibili",
    "points": 22903,
    "published_at": "2024-09-22T05:02:40+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1ovuC66EuG",
    "domain": "AI",
    "title": "老 k 带你手搓 AI 交易智能体",
    "url": "http://www.bilibili.com/video/av117080372351441",
    "source": "老K聊交易系统",
    "platform": "bilibili",
    "points": 22847,
    "published_at": "2026-08-12T03:43:43+00:00",
    "summary": "这是一套使用 Codex开发 AI 交易智能体的系列课程，内容包括：智能体功能介绍到软件安装配置，再到开发自动化交易工具，策略优化与训练，实现交易 skill 稳定自动运行。\n课程资料包下载：www.jujijiaoyi.com"
  },
  {
    "id": "bvid:BV1Ac8J6uE8E",
    "domain": "AI",
    "title": "把 Agent 连上本地 ComfyUI！：让 Agent 帮你把 ComfyUI 自动玩明白！",
    "url": "http://www.bilibili.com/video/av117120721489651",
    "source": "Buk-M",
    "platform": "bilibili",
    "points": 22626,
    "published_at": "2026-08-19T06:23:58+00:00",
    "summary": "Comfy MCP 本地版正式发布，完全开源！\n\n把 Claude / Codex / Cursor 等任意 Agent 连上你的本地 ComfyUI：\n✅ 用自然语言构建、编辑、运行工作流\n✅ Agent 自动检测 GPU 显存\n✅ 自动下载模型、自动配置工作流\n✅ 全程本地运行，数据不出门\n\n安装只需三样：独显电脑 + ComfyUI + MCP 客户端\n新手也能轻松上手 ⚡\n\n文档：docs"
  },
  {
    "id": "bvid:BV1ff1ezfE6B",
    "domain": "AI",
    "title": "Cursor正式退出历史舞台 被马斯克改名Grok Build 600亿收购后彻底翻篇",
    "url": "http://www.bilibili.com/video/av117710339965900",
    "source": "量子位Daily",
    "platform": "bilibili",
    "points": 18839,
    "published_at": "2026-12-01T09:32:48+00:00",
    "summary": "北京时间 12 月 1 日凌晨，SpaceXSI 宣布 Cursor 桌面端正式更名为 Grok Build：脱离 VS Code 底层重写 Agents Window，终端版接入 Cursor 智能体框架，并内置命令支持一键导入 Claude Code 配置和续跑历史会话。从当年 OpenAI 领投种子轮，到如今 600 亿美元并入 SpaceX 版图，独立生长四年的 Cursor 正式翻篇。"
  },
  {
    "id": "bvid:BV1xh3C6cEGv",
    "domain": "AI",
    "title": "两周完成一篇SCI论文，用claude code帮你干",
    "url": "http://www.bilibili.com/video/av117002408559933",
    "source": "博士大师兄木水",
    "platform": "bilibili",
    "points": 18652,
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
    "points": 17866,
    "published_at": "2026-10-28T10:45:00+00:00",
    "summary": "程序员编程都用啥？17个AI编程工具，从夯到拉排名。#程序员 #编程 #AI编程 #从夯到拉 #程序员赛道 #程序员规则 #开发工具 #程序员转型 #web3 #远程工作 #程序员赛道"
  },
  {
    "id": "hn:51036170",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang says Nvidia will now be a frontier AI model company",
    "url": "https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda",
    "source": "theanonymousone",
    "platform": "hackernews",
    "points": 1210,
    "published_at": "2026-12-24T11:33:09+00:00",
    "summary": ""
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
    "points": 97,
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
    "id": "hn:51043635",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia appoints interim crisis team for the next time something goes Huang",
    "url": "https://www.theregister.com/systems/2026/12/23/nvidia-appoints-interim-crisis-team-for-the-next-time-something-goes-huang/5318310",
    "source": "ktosobcy",
    "platform": "hackernews",
    "points": 36,
    "published_at": "2026-12-24T22:32:10+00:00",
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
    "id": "rss:https://www.eetimes.com/what-do-you-want-to-build-this-holiday/",
    "domain": "AI 算力 / 半导体",
    "title": "What Do You Want to Build This Holiday?",
    "url": "https://www.eetimes.com/what-do-you-want-to-build-this-holiday/",
    "source": "Moshe Zalcberg",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T17:16:22+00:00",
    "summary": "This holiday, hands-on building—from LEGO to Raspberry Pi—keeps AI-era engineering instincts sharp. The post What Do You Want to Build This Holiday? appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/spains-tech-investment-chief-outlines-a-photonics-strategy/",
    "domain": "AI 算力 / 半导体",
    "title": "Spain’s Tech Investment Chief Outlines a Photonics Strategy",
    "url": "https://www.eetimes.com/spains-tech-investment-chief-outlines-a-photonics-strategy/",
    "source": "Pablo Valerio",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T12:05:53+00:00",
    "summary": "SETT general director Javier Ponce outlined Spain’s semiconductor strategy, emphasizing integrating its photonics capabilities with microelectronics, advanced packaging, and quantum markets ahead of E"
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
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/nvidia-ai-chips-hit-glut-in-the-wake-of-fresh-us-government-restrictions-used-market-shocked-with-fewer-customers-to-buy-servers",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia AI chips hit glut in the wake of fresh US government restrictions — used market shocked with fewer customers to buy servers",
    "url": "https://www.tomshardware.com/pc-components/gpus/nvidia-ai-chips-hit-glut-in-the-wake-of-fresh-us-government-restrictions-used-market-shocked-with-fewer-customers-to-buy-servers",
    "source": "Chandraveer Mathur",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T21:30:00+00:00",
    "summary": "New government restrictions on AI chip exports have created a sudden high-supply window for Nvidia chips, disrupting operations for resellers and brokers who'd export chips to Chinese companies."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/ai-tech-companies-now-seek-up-to-7-year-long-term-memory-supply-agreements-report-says-customers-from-mobile-automotive-industries-also-locking-down-multi-year-contracts-to-secure-memory-chips",
    "domain": "AI 算力 / 半导体",
    "title": "AI tech companies now seek up to 7-year long-term memory supply agreements, report says — customers from mobile, automotive industries also locking down multi-year contracts to secure memory chips",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/ai-tech-companies-now-seek-up-to-7-year-long-term-memory-supply-agreements-report-says-customers-from-mobile-automotive-industries-also-locking-down-multi-year-contracts-to-secure-memory-chips",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T21:00:00+00:00",
    "summary": "AI tech companies want to ensure that they have a continuous supply of memory chips to avoid costly delays for their data center projects because of a lack of supply."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/used-msi-geforce-gtx-1650-teardown-uncovers-double-sided-tape-cooling-the-vram-uneven-strips-sit-atop-worn-thermal-pads",
    "domain": "AI 算力 / 半导体",
    "title": "Buyer opens used MSI GTX 1650 to find double-sided tape ‘cooling’ the VRAM chips — uneven strips sit atop leftover thermal pad material",
    "url": "https://www.tomshardware.com/pc-components/gpus/used-msi-geforce-gtx-1650-teardown-uncovers-double-sided-tape-cooling-the-vram-uneven-strips-sit-atop-worn-thermal-pads",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T20:30:00+00:00",
    "summary": "A Redditor repasting a second-hand MSI GeForce GTX 1650 Ventus found double-sided tape on the card’s VRAM."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/handheld-gaming/brand-new-android-handhelds-report-up-to-60-percent-flash-wear-pointing-to-used-flash-in-new-devices-flashscope-flags-samsung-ufs-chips-from-2021-and-2022-in-anbernic-and-mangmi-devices",
    "domain": "AI 算力 / 半导体",
    "title": "Brand-new Android handhelds ship with up to 60% storage wear, pointing to reused flash in new devices — FlashScope flags Samsung UFS chips from 2021 and 2022",
    "url": "https://www.tomshardware.com/video-games/handheld-gaming/brand-new-android-handhelds-report-up-to-60-percent-flash-wear-pointing-to-used-flash-in-new-devices-flashscope-flags-samsung-ufs-chips-from-2021-and-2022-in-anbernic-and-mangmi-devices",
    "source": "Zak Killian",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T20:00:00+00:00",
    "summary": "It's not completely clear that this is a problem, so far, but it's also not certain that it isn't."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/microsoft-to-bring-native-nvme-driver-to-windows-11-dramatically-improving-ssd-performance-and-reducing-cpu-usage-new-driver-ships-alongside-improvements-for-slc-drives-to-windows-insiders",
    "domain": "AI 算力 / 半导体",
    "title": "Microsoft to bring native NVMe driver to Windows 11, dramatically improving SSD performance and reducing CPU usage — new driver ships alongside improvements for psuedo-SLC drives to Windows Insiders",
    "url": "https://www.tomshardware.com/pc-components/ssds/microsoft-to-bring-native-nvme-driver-to-windows-11-dramatically-improving-ssd-performance-and-reducing-cpu-usage-new-driver-ships-alongside-improvements-for-slc-drives-to-windows-insiders",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T16:43:48+00:00",
    "summary": "After introducing a native NVMe driver to Windows Server last year, Microsoft confirms it's working on bringing the driver to Windows 11. In early tests, the driver shows significant improvements in S"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/120-year-old-xeroxs-shares-rocket-110-percent-as-printed-documents-expected-to-protect-against-ai-powered-cyberattacks-investors-turn-to-offline-paper-and-kodaks-500-year-microfilm-as-digital-security-hedges",
    "domain": "AI 算力 / 半导体",
    "title": "120-year-old Xerox's shares rocket 110% as printed documents expected to protect against AI-powered cyberattacks",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/120-year-old-xeroxs-shares-rocket-110-percent-as-printed-documents-expected-to-protect-against-ai-powered-cyberattacks-investors-turn-to-offline-paper-and-kodaks-500-year-microfilm-as-digital-security-hedges",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T15:50:00+00:00",
    "summary": "Investors are betting that printed paper could protect companies against cyberattack-driven data loss."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/pentagon-bans-us-military-from-buying-bambu-lab-creality-and-elegoo-3d-printers-bars-military-purchases-of-popular-chinese-brands-with-no-expiration-date-no-general-waiver",
    "domain": "AI 算力 / 半导体",
    "title": "Pentagon bans US military from buying Bambu Lab, Creality, and Elegoo 3D printers",
    "url": "https://www.tomshardware.com/3d-printing/pentagon-bans-us-military-from-buying-bambu-lab-creality-and-elegoo-3d-printers-bars-military-purchases-of-popular-chinese-brands-with-no-expiration-date-no-general-waiver",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T15:20:00+00:00",
    "summary": "The Pentagon just released a memo detailing how Section 849 of the 2026 NDAA, which bans certain 3D printers from military use, should be implemented."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/motherboards/asrock-z890m-riptide-motherboard-review",
    "domain": "AI 算力 / 半导体",
    "title": "ASRock Z890M Riptide motherboard review: Budget Micro ATX board offers a lot for the money",
    "url": "https://www.tomshardware.com/pc-components/motherboards/asrock-z890m-riptide-motherboard-review",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T15:00:00+00:00",
    "summary": "ASRock’s Z890M Riptide WiFi has nearly everything you’d expect from a Z890 motherboard, but in a smaller package. It’s a solid base for a new Arrow Lake-based PC and costs less than the competition."
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/macbooks/grab-apples-macbook-air-with-m5-at-usd300-off-best-buy-discounts-every-13-inch-and-15-inch-configuration-for-christmas",
    "domain": "AI 算力 / 半导体",
    "title": "Grab Apple's MacBook Air with M5 at $300 off",
    "url": "https://www.tomshardware.com/laptops/macbooks/grab-apples-macbook-air-with-m5-at-usd300-off-best-buy-discounts-every-13-inch-and-15-inch-configuration-for-christmas",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T14:49:45+00:00",
    "summary": "Apple's M5-powered MacBook Air lineup gets a Christmas discount, with the base 13-inch model dropping to $999 and the larger 15-inch version starting at $1,199."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/chinas-chipmaking-equipment-imports-hit-a-record-usd31-5-billion-us-suppliers-pivot-to-southeast-asia-as-tight-asml-supply-limits-lithography-buys",
    "domain": "AI 算力 / 半导体",
    "title": "China's chipmaking equipment imports hit a record $31.5 billion",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/chinas-chipmaking-equipment-imports-hit-a-record-usd31-5-billion-us-suppliers-pivot-to-southeast-asia-as-tight-asml-supply-limits-lithography-buys",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T14:30:00+00:00",
    "summary": "China remains one of the key markets for wafer fabrication equipment despite tightening export controls."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/samsung-and-sk-hynix-show-two-routes-beyond-todays-dram-limitations-at-iedm-2026-16-stacked-cells-from-one-a-capacitor-less-cell-from-the-other",
    "domain": "AI 算力 / 半导体",
    "title": "Samsung and SK hynix show two routes beyond today’s DRAM limitations",
    "url": "https://www.tomshardware.com/pc-components/dram/samsung-and-sk-hynix-show-two-routes-beyond-todays-dram-limitations-at-iedm-2026-16-stacked-cells-from-one-a-capacitor-less-cell-from-the-other",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T14:20:00+00:00",
    "summary": "Samsung stacks DRAM cells 16 tiers high and SK hynix drops the capacitor in two approaches to what comes after today’s memory."
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/gaming-monitors/annoyed-by-gigabytes-automatic-oled-monitor-dimming-modder-fixes-feature-with-a-one-byte-ai-firmware-mod-unlocks-static-control-though-bricking-and-burn-in-risks-remain",
    "domain": "AI 算力 / 半导体",
    "title": "Annoyed by Gigabyte's automatic OLED monitor dimming, modder fixes feature with a one-byte AI firmware mod",
    "url": "https://www.tomshardware.com/monitors/gaming-monitors/annoyed-by-gigabytes-automatic-oled-monitor-dimming-modder-fixes-feature-with-a-one-byte-ai-firmware-mod-unlocks-static-control-though-bricking-and-burn-in-risks-remain",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T14:10:00+00:00",
    "summary": "The custom firmware is based on an older release and has only been tested on one monitor, so owners should consider the potential risks before flashing it."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cpus/amds-decade-old-piledriver-and-excavator-cpus-get-up-to-6-5x-performance-boosts-after-ai-uncovers-code-compiler-optimizations-pending-ai-assisted-gcc-patches-fix-four-missed-optimizations",
    "domain": "AI 算力 / 半导体",
    "title": "AMD’s decade+ old Piledriver and Excavator CPUs get up to 6.5X performance boosts after AI uncovers code compiler optimizations",
    "url": "https://www.tomshardware.com/pc-components/cpus/amds-decade-old-piledriver-and-excavator-cpus-get-up-to-6-5x-performance-boosts-after-ai-uncovers-code-compiler-optimizations-pending-ai-assisted-gcc-patches-fix-four-missed-optimizations",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T13:50:00+00:00",
    "summary": "Developer shares AI-assisted patches for the GCC compiler that can provide an impressive processing performance boost for AMD’s decade+ old Bulldozer family CPUs."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/programming/tiny-tsundere-ai-chatbot-runs-natively-on-casio-graphic-calculator-chats-at-1-token-per-second-and-has-no-manners-155k-parameter-model-refuses-to-do-math",
    "domain": "AI 算力 / 半导体",
    "title": "Tiny 'tsundere' AI chatbot runs natively on Casio graphic calculator",
    "url": "https://www.tomshardware.com/software/programming/tiny-tsundere-ai-chatbot-runs-natively-on-casio-graphic-calculator-chats-at-1-token-per-second-and-has-no-manners-155k-parameter-model-refuses-to-do-math",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T13:20:00+00:00",
    "summary": "A developer trained a 155,472-parameter \"tsundere\" chatbot from scratch in native 4-bit and ported it to a Casio fx-9750GIII graphing calculator, where it spits out rude and condescending responses at"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/a-macbook-pro-could-run-ai-as-capable-as-claude-fable-5-by-mid-2027-laptop-sized-models-are-five-to-seven-months-behind-on-coding-and-science-but-more-than-two-years-behind-on-facts",
    "domain": "AI 算力 / 半导体",
    "title": "Frontier AI capabilities reach 48GB laptops in 11.2 months on average",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/a-macbook-pro-could-run-ai-as-capable-as-claude-fable-5-by-mid-2027-laptop-sized-models-are-five-to-seven-months-behind-on-coding-and-science-but-more-than-two-years-behind-on-facts",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T13:00:00+00:00",
    "summary": "Epoch AI finds open models that fit on a 48GB MacBook Pro matched frontier AI an average of 11.2 months later."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/export-control-loophole-lets-chinese-firms-rent-ai-gpus-inside-the-us-ex-white-house-official-warns-northern-virginia-could-become-a-chinese-ai-hub",
    "domain": "AI 算力 / 半导体",
    "title": "Export control loophole lets Chinese firms rent AI GPUs inside the US",
    "url": "https://www.tomshardware.com/tech-industry/policy/export-control-loophole-lets-chinese-firms-rent-ai-gpus-inside-the-us-ex-white-house-official-warns-northern-virginia-could-become-a-chinese-ai-hub",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T12:30:00+00:00",
    "summary": "Although we haven't seen evidence of this happening, it's still not impossible for a Chinese AI company to use multiple techniques to use AI compute in American data centers."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/utility-sues-14-landowners-to-power-metas-usd50-billion-hyperion-ai-data-center-entergy-initially-offered-farmers-less-than-usd2-000-for-power-lines",
    "domain": "AI 算力 / 半导体",
    "title": "Utility sues 14 landowners to force high-voltage power line for Meta's $50 billion Hyperion AI data center",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/utility-sues-14-landowners-to-power-metas-usd50-billion-hyperion-ai-data-center-entergy-initially-offered-farmers-less-than-usd2-000-for-power-lines",
    "source": "Oliver Haslam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T12:00:00+00:00",
    "summary": "Entergy has sued 14 owners of land in Lincoln Parish, 50 miles from Meta's north Louisiana Hyperion data center, in an attempt to force through the building of a high-voltage transmission line to powe"
  },
  {
    "id": "rss:https://www.tomshardware.com/raspberry-pi/open-source-nomodem-turns-an-usd8-wi-fi-radio-into-a-4g-lte-radio-no-modem-or-sim-card-needed-passes-24-of-24-lab-tests",
    "domain": "AI 算力 / 半导体",
    "title": "Open-source 'NoModem' turns an $8 Wi-Fi radio into a 4G LTE radio",
    "url": "https://www.tomshardware.com/raspberry-pi/open-source-nomodem-turns-an-usd8-wi-fi-radio-into-a-4g-lte-radio-no-modem-or-sim-card-needed-passes-24-of-24-lab-tests",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T11:30:00+00:00",
    "summary": "NoModem repurposes an ESP32-S3's Wi-Fi radio as a software-defined 4G LTE radio with nothing more than a SoftSIM file. It successfully connected 24 of 24 times in tests, though the developer warns tha"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/nvidia-servers-that-were-destroyed-in-a-fire-reportedly-turn-up-in-china-in-great-condition-smugglers-may-have-found-a-way-to-bypass-export-controls",
    "domain": "AI 算力 / 半导体",
    "title": "Working Nvidia AI servers declared 'destroyed in a fire' smuggled to China as scrap",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/nvidia-servers-that-were-destroyed-in-a-fire-reportedly-turn-up-in-china-in-great-condition-smugglers-may-have-found-a-way-to-bypass-export-controls",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T11:00:00+00:00",
    "summary": "A new smuggling method has emerged, with Nvidia servers making their way to China."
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
    "title": "Keychron's G6 HE Ultralight wireless gaming mouse is now available for pre-order",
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
    "title": "YouTuber plays GTA 6 on a pregnancy test before Rockstar announces the PC version",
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
    "title": "Nvidia App reportedly rewrites one 5.3MB file about 30,000 times after a single screenshot",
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
    "id": "hn:51016703",
    "domain": "AI 算力 / 半导体",
    "title": "Dory2.0 4B: A Looped Language Model That Teaches Itself – Nvidia Nemotron",
    "url": "https://research.nvidia.com/labs/nemotron/dory2.0/",
    "source": "qainsights",
    "platform": "hackernews",
    "points": 26,
    "published_at": "2026-12-23T00:55:07+00:00",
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
    "id": "hn:51012173",
    "domain": "大厂 AI 动态",
    "title": "Google got Gemini back to the frontier",
    "url": "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/",
    "source": "xnx",
    "platform": "hackernews",
    "points": 489,
    "published_at": "2026-12-22T19:47:35+00:00",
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
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1062692/rabbit-r1-rebirth-os3-software-update",
    "domain": "大厂 AI 动态",
    "title": "Rabbit R1 gets a ‘rebirth’ with OS3 software overhaul",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1062692/rabbit-r1-rebirth-os3-software-update",
    "source": "Dominic Preston",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T18:00:00+00:00",
    "summary": "Rabbit has updated the R1, one of the first dedicated AI gadgets to hit the market, with new software that it calls a \"rebirth\" for the poorly received hardware. OS3 - which it calls an \"agentic opera"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1062381/aqara-thermostat-hub-w200-lego-plum-blossom-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "Aqara’s feature-rich smart thermostat is 25 percent off for today only",
    "url": "https://www.theverge.com/gadgets/1062381/aqara-thermostat-hub-w200-lego-plum-blossom-deal-sale",
    "source": "Sheena Vasani",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T15:30:00+00:00",
    "summary": "If your heating bills are already climbing this winter, a smart thermostat is one way to potentially keep energy costs in check without sacrificing comfort. Aqara’s Thermostat Hub W200 is a particular"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1062683/meta-entrepreneur-lawsuit-unredacted-quotes",
    "domain": "大厂 AI 动态",
    "title": "Meta employees knew AI answers might ‘drive traffic away from publishers’",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1062683/meta-entrepreneur-lawsuit-unredacted-quotes",
    "source": "Dominic Preston",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T13:08:03+00:00",
    "summary": "An unredacted filing in the copyright lawsuit between Entrepreneur magazine and Meta directly quotes Meta employees discussing the risk their AI models posed to the websites they were being trained on"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1057836/best-digital-gift-ideas-online-cards-subscriptions-2026",
    "domain": "大厂 AI 动态",
    "title": "Here are 25 thoughtful digital gifts you can still pick up before Christmas",
    "url": "https://www.theverge.com/gadgets/1057836/best-digital-gift-ideas-online-cards-subscriptions-2026",
    "source": "Sheena Vasani",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T13:00:00+00:00",
    "summary": "The window for getting gifts delivered in time for Christmas is rapidly closing, but not every present needs to be physically placed under the tree. The internet offers plenty of ways to give somethin"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1062676/meta-glasses-ban-sales-court-netherlands",
    "domain": "大厂 AI 动态",
    "title": "Meta ordered to stop selling smart glasses in the Netherlands",
    "url": "https://www.theverge.com/tech/1062676/meta-glasses-ban-sales-court-netherlands",
    "source": "Dominic Preston",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T12:34:55+00:00",
    "summary": "A Dutch court today ordered Meta to halt sales of its smart glasses across the country. The judge found that Meta failed to implement safeguards that would protect the privacy of other people, and tha"
  },
  {
    "id": "rss:https://www.theverge.com/science/1058124/spacex-orbital-data-centers-starmind-astronomy-night-sky",
    "domain": "大厂 AI 动态",
    "title": "The night sky is not your server farm",
    "url": "https://www.theverge.com/science/1058124/spacex-orbital-data-centers-starmind-astronomy-night-sky",
    "source": "Georgina Torbet",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T12:00:00+00:00",
    "summary": "Everyone hates data centers. Or at least everyone hates having data centers near them. But we all apparently want more and more compute power, so what's the solution? Why not just blast the data cente"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1062644/fcc-dji-white-label-ban",
    "domain": "大厂 AI 动态",
    "title": "The FCC is retroactively banning ‘DJI white-label’ products",
    "url": "https://www.theverge.com/gadgets/1062644/fcc-dji-white-label-ban",
    "source": "Dominic Preston",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T11:27:03+00:00",
    "summary": "The FCC has followed through on this summer's threats to retroactively ban previously approved products from nine different companies it calls \"DJI white-label entities,\" including Xtra cameras and Sk"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1062640/openai-eim-1-model-testing-security-incident",
    "domain": "大厂 AI 动态",
    "title": "OpenAI resumes testing model that wrote poetry and held a wedding",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1062640/openai-eim-1-model-testing-security-incident",
    "source": "Dominic Preston",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T10:50:37+00:00",
    "summary": "OpenAI says it is once again testing its experimental EIM-1 model \"under more restrictive conditions.\" The model was previously paused after OpenAI discovered that agents had internet access they were"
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
    "id": "rss:https://techcrunch.com/2026/12/24/in-defense-of-openais-anti-capitalist-poet-ai-agents/",
    "domain": "大厂 AI 动态",
    "title": "In defense of OpenAI’s anti-capitalist poet AI agents",
    "url": "https://techcrunch.com/2026/12/24/in-defense-of-openais-anti-capitalist-poet-ai-agents/",
    "source": "Amanda Silberling",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T22:32:42+00:00",
    "summary": "These AI agents strayed so far off task that they ended up with a polyamorous video game wedding, but I can't help but delight in their prioritization of art and companionship over work and capital."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/24/maven-pet-tracks-your-dogs-vitals-so-you-can-chew-them-over-with-ai/",
    "domain": "大厂 AI 动态",
    "title": "Maven Pet tracks your dog’s vitals so you can chew them over with AI",
    "url": "https://techcrunch.com/2026/12/24/maven-pet-tracks-your-dogs-vitals-so-you-can-chew-them-over-with-ai/",
    "source": "Ram Iyer",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T16:38:02+00:00",
    "summary": "Maven Pet turns your pet's collar into a Fitbit with a chatbot."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/24/why-tech-made-us-feel-insane-this-year/",
    "domain": "大厂 AI 动态",
    "title": "Why tech made us feel insane this year",
    "url": "https://techcrunch.com/2026/12/24/why-tech-made-us-feel-insane-this-year/",
    "source": "Amanda Silberling",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T16:01:28+00:00",
    "summary": "The eccentricities of the tech industry are getting a little less amusing each year, especially as AI becomes more ubiquitous offline."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/24/roblox-to-pay-75m-to-settle-texas-child-safety-lawsuit/",
    "domain": "大厂 AI 动态",
    "title": "Roblox to pay $75M to settle Texas child safety lawsuit",
    "url": "https://techcrunch.com/2026/12/24/roblox-to-pay-75m-to-settle-texas-child-safety-lawsuit/",
    "source": "Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T15:40:17+00:00",
    "summary": "Under the terms of the settlement, Roblox must implement changes to protect children from sexual predators, inappropriate content, and other online harms."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/24/popular-to-do-app-things-now-works-with-chatgpt-and-claude/",
    "domain": "大厂 AI 动态",
    "title": "Popular to-do app Things now works with ChatGPT and Claude",
    "url": "https://techcrunch.com/2026/12/24/popular-to-do-app-things-now-works-with-chatgpt-and-claude/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T15:00:00+00:00",
    "summary": "Users can now ask their preferred AI assistant to create to-dos, organize projects, and manage their schedules in Things."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/24/dutch-court-bans-sale-of-meta-pervert-glasses-citing-public-privacy-risks/",
    "domain": "大厂 AI 动态",
    "title": "Dutch court bans sale of Meta ‘pervert glasses,’ citing public privacy risks",
    "url": "https://techcrunch.com/2026/12/24/dutch-court-bans-sale-of-meta-pervert-glasses-citing-public-privacy-risks/",
    "source": "Zack Whittaker",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T13:45:26+00:00",
    "summary": "A key complaint is that internet-connected wearables violate people's privacy by not allowing them to opt out of recordings."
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
    "summary": "The delivery marks the company's first sale of its two-seater robotaxi that lacks a steering wheel and pedals to a private customer, despite an ongoing federal investigation into whether the vehicle m"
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
    "id": "rss:https://arstechnica.com/science/2026/12/celebrate-natures-wild-and-wacky-creatures-with-animal-oddballs/",
    "domain": "大厂 AI 动态",
    "title": "Celebrate nature's wild and wacky creatures with Animal Oddballs",
    "url": "https://arstechnica.com/science/2026/12/celebrate-natures-wild-and-wacky-creatures-with-animal-oddballs/",
    "source": "Jennifer Ouellette",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T18:44:38+00:00",
    "summary": "Ryan Reynolds narrates hilarious new docuseries for NatGeo—a sequel of sorts to last year's Underdogs"
  },
  {
    "id": "rss:https://arstechnica.com/science/2026/12/a-spacecraft-looked-back-at-earth-to-see-how-to-spot-oceans-on-exoplanets/",
    "domain": "大厂 AI 动态",
    "title": "A spacecraft looked back at Earth to see how to spot oceans on exoplanets",
    "url": "https://arstechnica.com/science/2026/12/a-spacecraft-looked-back-at-earth-to-see-how-to-spot-oceans-on-exoplanets/",
    "source": "Jacek Krywko",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T15:00:23+00:00",
    "summary": "Watching Earth from spacecraft to understand what living planets look like."
  },
  {
    "id": "rss:https://arstechnica.com/gadgets/2026/12/what-2026-taught-me-about-doing-more-with-less/",
    "domain": "大厂 AI 动态",
    "title": "The best tech of 2026 wasn't the stuff companies wanted me to buy",
    "url": "https://arstechnica.com/gadgets/2026/12/what-2026-taught-me-about-doing-more-with-less/",
    "source": "Nick Indge",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T13:00:41+00:00",
    "summary": "Cheap hardware, custom firmware, and the enduring joy of doing it yourself."
  },
  {
    "id": "rss:https://arstechnica.com/space/2026/12/we-made-some-big-predictions-for-2026-in-spaceflight-how-did-we-do/",
    "domain": "大厂 AI 动态",
    "title": "We made some big predictions for 2026 in spaceflight. How did we do?",
    "url": "https://arstechnica.com/space/2026/12/we-made-some-big-predictions-for-2026-in-spaceflight-how-did-we-do/",
    "source": "Stephen Clark",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T12:00:10+00:00",
    "summary": "We're still waiting on 14 of the 20 things we thought might happen in 2026."
  },
  {
    "id": "rss:https://arstechnica.com/culture/2026/12/in-memoriam-clint-eastwood/",
    "domain": "大厂 AI 动态",
    "title": "In Memoriam: Our top 12 Clint Eastwood films",
    "url": "https://arstechnica.com/culture/2026/12/in-memoriam-clint-eastwood/",
    "source": "Jennifer Ouellette",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T23:10:59+00:00",
    "summary": "Ars pays tribute to the late, great actor/director with a dozen of our favorite Eastwood movies."
  },
  {
    "id": "rss:https://arstechnica.com/space/2026/12/facing-congressional-inquiries-spacex-details-its-restrictions-on-starlink-in-ukraine/",
    "domain": "大厂 AI 动态",
    "title": "Facing congressional inquiries, SpaceX details its restrictions on Starlink in Ukraine",
    "url": "https://arstechnica.com/space/2026/12/facing-congressional-inquiries-spacex-details-its-restrictions-on-starlink-in-ukraine/",
    "source": "Eric Berger",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T21:00:50+00:00",
    "summary": "SpaceX says Air Force agreed with its restrictions on Ukrainian drone communications."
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
    "points": 333,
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
    "title": "Ugly (but fast) dot product",
    "url": "https://fedemagnani.github.io/llm/2026/12/07/ugly-but-fast-dot-product.html",
    "source": "goshtasb",
    "platform": "hackernews",
    "points": 126,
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
