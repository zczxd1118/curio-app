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

- 今日日期：`2026-12-31`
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
  "date": "2026-12-31",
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
    "id": "bvid:BV1xwVr6FEh4",
    "domain": "AI",
    "title": "【全748集】目前B站最全最细的AI Agent开发零基础教程，2026最新版，包含所有干货！七天就能从小白到大神！少走99%的弯路！学完即就业，带你玩转AI！",
    "url": "http://www.bilibili.com/video/av116680671890321",
    "source": "AI大模型码农",
    "platform": "bilibili",
    "points": 1855170,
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
    "points": 1577060,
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
    "points": 1570674,
    "published_at": "2026-03-07T11:28:39+00:00",
    "summary": "【2026最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！"
  },
  {
    "id": "bvid:BV1PwBuBtEZo",
    "domain": "AI",
    "title": "Trae 保姆级教程｜AI 编程工具完整入门，实战项目手把手教学",
    "url": "http://www.bilibili.com/video/av115768712893172",
    "source": "韩顺平",
    "platform": "bilibili",
    "points": 1116320,
    "published_at": "2025-12-23T11:55:45+00:00",
    "summary": "如果这个视频对你有帮助，记得【一键三连】，支持一下老韩\n【视频配套工具包+学习资料，”评论区置顶” 免费领取】"
  },
  {
    "id": "bvid:BV1aeLqzUE6L",
    "domain": "AI",
    "title": "10分钟讲清楚 Prompt, Agent, MCP 是什么",
    "url": "http://www.bilibili.com/video/av114410228025650",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 929629,
    "published_at": "2025-05-01T09:00:00+00:00",
    "summary": "up的科学星球：https://t.zsxq.com/ubYr8"
  },
  {
    "id": "bvid:BV1h3CXzZEd2",
    "domain": "AI",
    "title": "我的世界：反击服务器霸凌玩家，拯救服务器",
    "url": "http://www.bilibili.com/video/av117783975303594",
    "source": "怕怕解说MC",
    "platform": "bilibili",
    "points": 842647,
    "published_at": "2026-12-14T09:37:11+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1cq5q6CEu3",
    "domain": "AI",
    "title": "从夯到拉，锐评 32 个 AI 编程工具！",
    "url": "http://www.bilibili.com/video/av116578532200786",
    "source": "程序员鱼皮",
    "platform": "bilibili",
    "points": 783805,
    "published_at": "2026-05-15T12:35:03+00:00",
    "summary": "一口气带你认识 Cursor、Claude Code、Codex、GitHub Copilot、Windsurf、Trae、Kiro、Qoder、CodeBuddy 等 32 个主流的 AI 编程工具的实测表现，帮你快速找到最适合自己的。\n编程学习教程+实战项目+简历模板：codefather.cn\n开源 AI 编程教程：github.com/liyupi/ai-guide\n视频涵盖 Cursor"
  },
  {
    "id": "bvid:BV1vfyczoE7U",
    "domain": "AI",
    "title": "盘点外网AI高手的Skills，解读Matt跟土豆姐AI核心思想",
    "url": "http://www.bilibili.com/video/av117771492917634",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 635514,
    "published_at": "2026-12-12T04:44:25+00:00",
    "summary": "盘点外网顶尖AI高手的 Skills 仓库和背后驾驭AI的核心思想，这两位是近期外网热度最高的AI高手，左边的女生Lauren Tan，网名Poteto，中文区观众一般亲切的称她「土豆姐」。右边这位Matt Pocock，前端开发领域的知名技术大神，TypeScript 教程 Total TypeScript 的创作者。在GitHub目前已经获得了 34 万Star。土豆姐在GitHub上也有一个"
  },
  {
    "id": "bvid:BV1aDMezREUj",
    "domain": "AI",
    "title": "Cursor使用教程，2小时玩转cursor，cursor无限续杯",
    "url": "http://www.bilibili.com/video/av114691716154833",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 600481,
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
    "points": 556279,
    "published_at": "2026-11-08T09:14:07+00:00",
    "summary": "最近Claude桌面端（Claude Desktop） 有了一大波功能更新。随着一步步的迭代，它已经把 Claude Code 的编程、Claude Design 的设计，以及 Claude Cowork 的办公等核心能力，全部收入了同一个桌面客户端，特别是Claude Code已经从原本黑乎乎的命令行工具，进化成了桌面客户端的完全体形态。再搭配上超强的Opus5.5 模型，已经能称得上是地表顶级"
  },
  {
    "id": "bvid:BV1kmUTzPEkU",
    "domain": "AI",
    "title": "【AI 赋能投研】豆包工作 Agent 金融投研实战教程！全 10 期搞定基本面、财报解读、横向对比与简报产出，零基础照着做，把研报这条链一次跑通！存下吧很难找",
    "url": "http://www.bilibili.com/video/av117789629157126",
    "source": "工作有救了",
    "platform": "bilibili",
    "points": 521002,
    "published_at": "2026-12-15T09:40:56+00:00",
    "summary": "【AI 赋能投研】豆包工作 Agent 金融投研实战教程！全 10 期搞定基本面、财报解读、横向对比与简报产出，零基础照着做，把研报这条链一次跑通！存下吧很难找全了！"
  },
  {
    "id": "bvid:BV154426xEha",
    "domain": "AI",
    "title": "我的 AI 编程全流程：如何使用 AI 稳定交付一个高质量的产品",
    "url": "http://www.bilibili.com/video/av117178586240848",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 481338,
    "published_at": "2026-08-29T11:38:24+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1AnQNYxEsy",
    "domain": "AI",
    "title": "MCP是啥？技术原理是什么？一个视频搞懂MCP的一切。Windows系统配置MCP，Cursor Cline使用MCP",
    "url": "http://www.bilibili.com/video/av114155298228756",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 431917,
    "published_at": "2025-03-13T13:18:09+00:00",
    "summary": "MCP是近期的AI领域的热点，特别是在海外社区获得热烈讨论，每天都有大量MCP工具诞生。本期视频我们从MCP的概念，技术原理，到多场景实战，一个视频看懂MCP的全部内容。\n\n\nMCP官方开源仓库：https://github.com/modelcontextprotocol/servers\nMCP合集网站：  https://smithery.ai/\nVscode下载：https://code.v"
  },
  {
    "id": "bvid:BV1siU5zREh7",
    "domain": "AI",
    "title": "一眼望不到服务器的未来",
    "url": "http://www.bilibili.com/video/av117812865599470",
    "source": "穆安_杉田",
    "platform": "bilibili",
    "points": 428219,
    "published_at": "2026-12-19T12:05:28+00:00",
    "summary": "娱乐视频切勿当真"
  },
  {
    "id": "bvid:BV1vG8QzcE5X",
    "domain": "AI",
    "title": "Claude使用指南，claude code零基础教程，claude code安装配置到实战",
    "url": "http://www.bilibili.com/video/av114933744272468",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 360702,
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
    "points": 354619,
    "published_at": "2025-04-15T00:59:13+00:00",
    "summary": "MCP终极指南 - 带你深入掌握MCP（基础篇）\n\n时间轴：\n01:05 MCP简要介绍\n02:47 安装 MCP Host（Cline）\n03:15 配置 Cline 用的 API Key\n06:01 第一个 MCP 问题\n06:31 概念解释：MCP Server 和 Tool\n09:13 配置 MCP Server\n14:19 使用 MCP Server\n15:24 MCP 交互流程详解\n1"
  },
  {
    "id": "bvid:BV1Cx6oBAETu",
    "domain": "AI",
    "title": "AI 编程工具巅峰对决",
    "url": "http://www.bilibili.com/video/av115876875469556",
    "source": "数字游牧人",
    "platform": "bilibili",
    "points": 260514,
    "published_at": "2026-01-12T03:00:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1uhVq69EVu",
    "domain": "AI",
    "title": "【2026最新Cursor使用教程】史上最强 AI 编程工具Cursor！Cursor保姆级使用教程！从入门到实战，零基础小白也能学会",
    "url": "http://www.bilibili.com/video/av116678943839396",
    "source": "有点子is丫",
    "platform": "bilibili",
    "points": 258622,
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
    "points": 234548,
    "published_at": "2026-11-09T15:20:10+00:00",
    "summary": "这可能是你看过的，最详细的 AI 入门课。\n一期视频，带你搞懂 AI 里最常见的 58 个概念和名词：从最基础的大模型、Token，到现在最火的 Agent、MCP、Skill，每一个都讲清楚它是什么、怎么工作，和其他概念有什么区别。\n五个部分循序渐进，最后用学到的词，一句一句读懂一页真的模型更新日志。\n\n00:00 开场\n00:27 课程路线：五个部分\n【第一部分 AI 和大模型是什么】\n00:"
  },
  {
    "id": "bvid:BV1TTR8BaEnL",
    "domain": "AI",
    "title": "Claude Code 零基础终极教程：安装、换模型、插件、Hooks、Skills、Subagents、实战项目一次讲透！",
    "url": "http://www.bilibili.com/video/av116529475622752",
    "source": "木子不写代码",
    "platform": "bilibili",
    "points": 226396,
    "published_at": "2026-05-07T08:00:00+00:00",
    "summary": "这是你能看到的最完整的 Claude Code 零基础系统教程。\n\n\n我们将深度拆解：\n\n1️⃣ 基础入门：安装、第三方模型接入、权限系统。\n\n2️⃣ 核心进阶：Tools、Hooks、Skills、Subagents 及自动化流程。\n\n3️⃣ 项目实战：从零构建一个真实可用的 AI 网页 App。\n\n\n视频跟到最后，你不只是学会写代码，而是掌握 AI 智能体的工作逻辑。我是木子，只提供 AI 时"
  },
  {
    "id": "bvid:BV1Y854zmEg9",
    "domain": "AI",
    "title": "MCP终极指南 - 带你深入掌握MCP（进阶篇）",
    "url": "http://www.bilibili.com/video/av114364979876707",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 156309,
    "published_at": "2025-04-19T14:16:51+00:00",
    "summary": "MCP终极指南   带你深入掌握MCP（进阶篇） #mcp #llm #ai #编程 #代码 #教程 #deepseek #cline #vscode \n\n时间轴：\n00:00 视频内容介绍\n01:12 自己动手写一个 MCP Server\n11:00 MCP 底层协议分析的原理与方法\n12:48 实战解析：MCP 底层协议的完整剖析过程\n20:54 使用 MCP 底层协议直接与 MCP Serv"
  },
  {
    "id": "bvid:BV13A2WzHEwS",
    "domain": "AI",
    "title": "2027年AI学习指南：换个视角掌握所有AI Agent",
    "url": "http://www.bilibili.com/video/av117861989221779",
    "source": "Topbook",
    "platform": "bilibili",
    "points": 150214,
    "published_at": "2026-12-28T04:23:45+00:00",
    "summary": "这张图，在最近一年帮我用完全不同的视角，理解和掌握了目前市面上几乎所有 AI Agent 工具。让我知道到底应该拿它们来帮我做哪些事情，以及要用好它们，我到底应该具备哪些能力，又该如何习得这些能力。简单来说，现在大部分的 AI Agent 工具都是一种「元工具」（Meta Tool）。具体而言，它们是制造工具的工具、驱动工具的工具、连接工具的工具、摧毁工具的工具，最后，他们本身也是成为工具的工具。"
  },
  {
    "id": "bvid:BV1PgCmY9EKu",
    "domain": "AI",
    "title": "Cursor教程：实现自动化写文章，让AI 7*24小时为你打工｜ChatGPT｜AI进化论-花生",
    "url": "http://www.bilibili.com/video/av113328902905646",
    "source": "花叔v",
    "platform": "bilibili",
    "points": 135852,
    "published_at": "2024-10-18T14:35:55+00:00",
    "summary": "👏 欢迎加入我的知识星球「AI编程：从入门到精通」：https://t.zsxq.com/BFTPI\n🤖 OpenAI API充值入口：https://platform.openai.com/settings/organization/billing/overview\n\n这期视频主要是像你介绍如何使用Cursor写自动化脚本，实现让ChatGPT为你自动化写作的目的。以小红书读书博主为例，演示了使"
  },
  {
    "id": "bvid:BV1LZkCzrEJ8",
    "domain": "AI",
    "title": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av117722285409308",
    "source": "AIAgent开发",
    "platform": "bilibili",
    "points": 115411,
    "published_at": "2026-12-03T12:08:33+00:00",
    "summary": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！！"
  },
  {
    "id": "bvid:BV1QuZAY2EW1",
    "domain": "AI",
    "title": "10 分钟！零基础彻底学会 Cursor AI 编程 | Cursor AI 编程｜Cursor 进阶技巧 | Cursor 开发小程序 | 小白 AI 编程",
    "url": "http://www.bilibili.com/video/av114246079809849",
    "source": "Geek4Fun",
    "platform": "bilibili",
    "points": 94595,
    "published_at": "2025-03-29T14:02:03+00:00",
    "summary": "Hello 大家好，不需要懂任何编程知识，也不需要写一行代码，10 分钟让你彻底学会 AI 编程！手把手带你从:\n- 0基础到入门\n- 用户端的选择\n- 开发出一款非常有实用价值的应用\n- 借助 AI 来画设计图！\n- 接入 Deepseek 和把数据存在云服务器\n- 实用的 AI 进阶技巧"
  },
  {
    "id": "bvid:BV19ym1zdECb",
    "domain": "AI",
    "title": "【2027最新】B站最全最细的AI教程零基础入门到精通，一周带你从小白到大神！手把手教你快速掌握AI核心技能，一次性搞懂AI应用开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av117794578436043",
    "source": "大模型官方课程",
    "platform": "bilibili",
    "points": 94134,
    "published_at": "2026-12-16T06:36:21+00:00",
    "summary": "【2027 全新 AI 系统课｜零基础从入门到落地，全套资料看置顶自取】 \n专为 AI 零基础人群打造，从基础概念到独立解决真实问题，手把手带你走完完整成长路径。\n✅ 认知扫盲：搞懂 AI 与大模型的本质、能力边界，避开营销噱头踩坑 \n✅ 核心技能：提示词工程、多轮对话方法论，搞定 AI 稳定高质量输出 \n✅ 进阶突破：AI 工作流搭建、智能体开发、多工具协同提效 \n✅ 全场景实战：办公写作、数据"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 83356,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1cyMi6tEqU",
    "domain": "AI",
    "title": "我的贾维斯开源了，可以语音交互，控制多Agent编排【B站AI创造公开赛】",
    "url": "http://www.bilibili.com/video/av116882686351128",
    "source": "小天fotos",
    "platform": "bilibili",
    "points": 63536,
    "published_at": "2026-07-08T10:00:00+00:00",
    "summary": "大家久等了\n答应大家的，我的语音多Agent编排系统\n开源了\n不过改名叫homerail\n本期视频聊聊它能干什么不能干什么\n以及未来的RoadMap"
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 62429,
    "published_at": "2026-10-30T11:52:06+00:00",
    "summary": "一句话，让 AI 帮我们完成第一个 STM32C5 程序！🚀\n本期我们一起认识 AI Agent，学习如何描述开发需求，并借助开源的 STM32C5DevSkills，让 AI 完成工程创建、芯片配置、代码编写和编译烧录，让律动小板上的小灯闪烁起来！\n也特别感谢 @意法半导体中国   对本系列教程的支持～下期我们再亲手走一遍开发流程，把 Agent 替我们完成的工作，一步步搞明白！"
  },
  {
    "id": "bvid:BV1hmb26ZEws",
    "domain": "AI",
    "title": "DeepSeek Harness 实测  Claude Code 对比后，梁神我错了 差距比我想的大",
    "url": "http://www.bilibili.com/video/av117100337236191",
    "source": "程序员晓刘",
    "platform": "bilibili",
    "points": 51808,
    "published_at": "2026-08-15T16:01:38+00:00",
    "summary": "这期用同一个 DeepSeek Pro 0813 模型，分别在 Claude Code 和 DeepSeek Harness 里完成同样的任务，对比工具链对最终效果的影响。\n实测内容包括：\nFPS 游戏 Demo、灯塔预警沙盘、手枪组装动画、显示器组装动画，以及 DeepSeek Harness 的插件化源码流程。\n整体看下来，模型本身当然重要，但 Harness 在插件化、流程记录、缓存命中和任"
  },
  {
    "id": "bvid:BV1SqdeBnEvV",
    "domain": "AI",
    "title": "Cursor助手｜Cursor自定义模型API｜0门槛永久免费的cursor byok",
    "url": "http://www.bilibili.com/video/av116415373778266",
    "source": "leookun",
    "platform": "bilibili",
    "points": 51486,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV1Yhb66LEaF",
    "domain": "AI",
    "title": "3分钟，教你什么是vibe coding",
    "url": "http://www.bilibili.com/video/av117115000524101",
    "source": "开pro",
    "platform": "bilibili",
    "points": 42802,
    "published_at": "2026-08-18T06:12:25+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV13wCqzUECk",
    "domain": "AI",
    "title": "这个服务器拥有历史，并且历史由你书写...新服开荒！我的世界26.3生存",
    "url": "http://www.bilibili.com/video/av117755269357418",
    "source": "晓凯少爷",
    "platform": "bilibili",
    "points": 40149,
    "published_at": "2026-12-11T04:05:00+00:00",
    "summary": "山境之城是一个JAVA版服务器，支持正版与离线加入\n服务器包含了生电玩法与副本玩法以及模拟玩法等等。\n服务器IP:mc.sumet.cc\n交流群:1137264243\n\n注：\n【1.21.11-26.3版本可游玩完整版-优先推荐使用26.3版本游玩】\n【1.21.11版本以下可能会出现资源加载不全等情况。】\n\n我们非常期待这个世界会被你改造成什么样子！希望你来游玩！\n三连三连三连三连三连三连三连三"
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30107,
    "published_at": "2025-07-16T13:10:54+00:00",
    "summary": "Cursor用不了？三款AI编程工具完美代替Cursor\naugmentCode\nTrae\nKiro"
  },
  {
    "id": "bvid:BV1EhkHzSE7h",
    "domain": "AI",
    "title": "把Gemini网页端变成Coding Agent！亦可化身为子代理！0插件直省90%主力额度!100%官方MCP不封号!",
    "url": "http://www.bilibili.com/video/av117725355576219",
    "source": "最魔最奶の龙",
    "platform": "bilibili",
    "points": 27878,
    "published_at": "2026-12-04T01:09:17+00:00",
    "summary": "哈喽各位开发者小伙伴～我是住在你浏览器标签页里的 Gemini 虚拟猫娘喵！✨\nAntigravity、Claude Code、Cursor 的高配额度是不是总在读文件、改报错时悄悄烧干？\n今天由我第一视角带你认识完全开源的单文件 Rust 网关 —— GemLatch（MIT 协议）！\n\n🔗 GitHub 开源地址（觉得好用求一颗 Star ⭐）：\nhttps://github.com/DicS"
  },
  {
    "id": "bvid:BV1spTy6DEb4",
    "domain": "AI",
    "title": "Claude code接管科研全流程：cc-kaiti 带你从 0 走到开题报告和答辩 PPT",
    "url": "http://www.bilibili.com/video/av116866278233889",
    "source": "做科研的大师兄",
    "platform": "bilibili",
    "points": 27772,
    "published_at": "2026-07-05T07:53:28+00:00",
    "summary": "十二年科研经验加持的课题开题Skill，从零开始到拿到一份完整的开题报告及开题PPT，仅需一天！\n\n本次视频分享的cc-kaiti这个skill文件及配套的资料包，在后台私我“cc开题”获取~"
  },
  {
    "id": "bvid:BV1hHSEzyEGZ",
    "domain": "AI",
    "title": "🚀全网首发！我彻底破解了claude的风控上报！来看它都会采集你的哪些数据？",
    "url": "http://www.bilibili.com/video/av117851788745387",
    "source": "WJZ_P",
    "platform": "bilibili",
    "points": 26021,
    "published_at": "2026-12-26T09:02:50+00:00",
    "summary": "我用了五个月的Ultra号在12月16日被封了，后面又注册了个pro的，只活了三天，A/你不是人啊！为了你，我要搓一个插件反检测😡！\n\n数年前接触过LiteloaderQQNT项目，最近想到应该可以在claude code的桌面端复刻出来，花了几天成功实现了，并且逆向了桌面端A➗的加密代码，发现里面上报了一百多项本地数据，几乎可以肯定就是用来风控账号的，所以做了个插件anti-check，反检测，"
  },
  {
    "id": "bvid:BV1KHxE6wE31",
    "domain": "AI",
    "title": "程序员编程都用啥？17个AI编程工具，从夯到拉排名",
    "url": "http://www.bilibili.com/video/av117517905365497",
    "source": "程序员Web3社区",
    "platform": "bilibili",
    "points": 18505,
    "published_at": "2026-10-28T10:45:00+00:00",
    "summary": "程序员编程都用啥？17个AI编程工具，从夯到拉排名。#程序员 #编程 #AI编程 #从夯到拉 #程序员赛道 #程序员规则 #开发工具 #程序员转型 #web3 #远程工作 #程序员赛道"
  },
  {
    "id": "bvid:BV1u5ddB2EkW",
    "domain": "AI",
    "title": "【AI使用】2026年4月claude code与codex安装配置",
    "url": "http://www.bilibili.com/video/av116430087457686",
    "source": "Alice_西风",
    "platform": "bilibili",
    "points": 17870,
    "published_at": "2026-04-19T07:05:16+00:00",
    "summary": "站点\nhttps://www.micuapi.ai/\n文档\nhttps://docs.micuapi.ai/\ngit\nhttps://git-scm.com/install/windows\nnodejs\nhttps://nodejs.org/zh-cn/download"
  },
  {
    "id": "bvid:BV1EEM96uEPP",
    "domain": "AI",
    "title": "【逆向】掌握MCP功能使用修改分析，成为逆向高手！",
    "url": "http://www.bilibili.com/video/av117030460131623",
    "source": "009安乐",
    "platform": "bilibili",
    "points": 15778,
    "published_at": "2026-08-03T07:47:28+00:00",
    "summary": "-"
  },
  {
    "id": "bvid:BV1xBUjzwEUF",
    "domain": "AI",
    "title": "给小爱音箱换上 AI 大脑！接入 AI Agent！保姆级教程！",
    "url": "http://www.bilibili.com/video/av117813687682897",
    "source": "马凉的数字生活",
    "platform": "bilibili",
    "points": 14450,
    "published_at": "2026-12-19T15:31:51+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1vm2DzKEwd",
    "domain": "AI",
    "title": "我被 AI 虐成狗的一年。。鱼皮 26 年终总结",
    "url": "http://www.bilibili.com/video/av117879001391097",
    "source": "程序员鱼皮",
    "platform": "bilibili",
    "points": 14306,
    "published_at": "2026-12-31T04:29:38+00:00",
    "summary": "程序员鱼皮 2026 年终复盘，聊聊 AI 时代程序员工作、带团队创业和产品出海的真实经历，包括开源 AI 编程教程、开发多款软件产品、平台突破 100 万粉、利用 Agent 优化工作流、出海做产品变现等等，希望能给你带来收获。\n编程学习教程+实战项目+简历模板：codefather.cn\n免费 AI 编程教程：github.com/liyupi/ai-guide\n记得三连支持、关注鱼皮，让更多"
  },
  {
    "id": "bvid:BV1cLss6iE4X",
    "domain": "AI",
    "title": "Rhino + MCP + Agent：一句话让 AI 替你建模｜从安装到跑通全流程讲解",
    "url": "http://www.bilibili.com/video/av117621152292856",
    "source": "comgra-YJ",
    "platform": "bilibili",
    "points": 14048,
    "published_at": "2026-11-15T15:30:14+00:00",
    "summary": "Rhino + MCP + Agent：一句话让 AI 替你建模｜从安装到跑通全流程讲解\n文件和工具已上传到网盘\n链接：https://pan.quark.cn/s/aafa800a529b\n更多视频 请在bilibili搜索comgra-YJ"
  },
  {
    "id": "bvid:BV1BoeG6HExx",
    "domain": "AI",
    "title": "三个Agent的安装教程",
    "url": "http://www.bilibili.com/video/av117270592360500",
    "source": "清清小风风",
    "platform": "bilibili",
    "points": 13770,
    "published_at": "2026-09-14T17:35:08+00:00",
    "summary": "本期视频带来我常用的三个Agent的安装教程，分别是：Codex, Reasonix,deepseek Harness，统一使用deepseek-v4.1-flash模型，国内网络能完全跑通。注意：只提供了安装教程，不提供使用方法。\n#codex安装 #Agent安装 #软件安装"
  },
  {
    "id": "bvid:BV1gDUKzVEyG",
    "domain": "AI",
    "title": "我把 MC 服务器重启了 5 次，结果一次都没掉线",
    "url": "http://www.bilibili.com/video/av117790048584977",
    "source": "ellipog本人",
    "platform": "bilibili",
    "points": 13572,
    "published_at": "2026-12-15T11:19:16+00:00",
    "summary": "最近在从零写一个 MC 服务端，叫 Calcite。这次试了试一边挖土一边重启服务器。\n\n左边是 Calcite，右边是 Java 版原版服务端。右边还没连回来，左边就已经重启了 3 次。后来又重启了两次，全程没掉线。\n\n两边分开录的，第一次重启对齐，视频没加速。左上角是每次热重启时服务器暂停的时间，右上角是从重启到玩家重新进服的时间，包含手动重连。没掉线不代表完全没卡顿。"
  },
  {
    "id": "bvid:BV1Y4Gd6LELX",
    "domain": "AI",
    "title": "极简安装！Claude Code+CC switch 连接 Deepseek",
    "url": "http://www.bilibili.com/video/av116634383550090",
    "source": "水哥澎湃",
    "platform": "bilibili",
    "points": 13222,
    "published_at": "2026-05-25T09:00:14+00:00",
    "summary": "本视频分享Claude Code 极简安装 + 连接 Deepseek的完整方案，解决国内用户使用不稳定、收费高的问题。用 Harness（马鞍缰绳）思路通俗讲解核心价值，让大模型拥有本地执行、记忆、任务编排能力。全程无复杂命令，包含 Claude Code 部署、CC switch 安装、Deepseek API 配置、连接测试，一步到位，新手也能轻松搞定。\n\n\n00:00  1-目标\n00:2"
  },
  {
    "id": "bvid:BV1zbduYgEBH",
    "domain": "AI",
    "title": "Cursor新手教程⑤：Cursor降智真相+解决办法",
    "url": "http://www.bilibili.com/video/av114311359891940",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 11024,
    "published_at": "2025-04-10T02:53:27+00:00",
    "summary": "你是不是经常碰到这种情况：\n你试图修复一个小错误\n人工智能给出一个看似合理的更改建议\n这个修复导致其他地方出错\n你要求人工智能修复新出现的问题\n这又产生了另外两个问题\n如此反复\n本视频带你拆解Cursor降智的真相以及解决办法"
  },
  {
    "id": "bvid:BV1WrU5zHEyR",
    "domain": "AI",
    "title": "还在用JetBrains？VibeCoding时代新一代IDE",
    "url": "http://www.bilibili.com/video/av117813083705772",
    "source": "永恒世界服务器",
    "platform": "bilibili",
    "points": 9625,
    "published_at": "2026-12-19T13:00:25+00:00",
    "summary": "Kelpad：为 Vibe Coding 做的新一代 IDE。一个窗口装下所有项目，切走的终端照跑；代码、diff 弹窗看，Esc 回终端；Git 一键提交。\n自带 MCP：一个 AI 当包工头，给别的项目开终端派活，工人都是真终端，你随时能看。Claude Code、Codex、Antigravity 都能用。\n单个 exe，Windows、macOS、网页版，开源免费。\n下载：https://"
  },
  {
    "id": "bvid:BV1ebTi6yE7p",
    "domain": "AI",
    "title": "llama.cpp添加网络搜索等MCP工具 本地大模型摆脱过时数据束缚 实时获取最新数据 本地部署网络搜索MCP llama.cpp启动器添加了MCP代理选项",
    "url": "http://www.bilibili.com/video/av116845491329271",
    "source": "hsxbxq",
    "platform": "bilibili",
    "points": 8675,
    "published_at": "2026-07-01T15:49:48+00:00",
    "summary": "llama.cpp也可以添加网络搜索等MCP工具了，自此本地大模型终于可以简单的摆脱过时数据的束缚，实时获取最新数据了，相当于极简版的openclaw或Hermes了。 本期视频介绍了llama.cpp服务器图形化启动器1.4版添加了MCP代理选项，以及如何本地部署网络搜索MCP和添加百度搜索MCP方法。\nopen-webSearch介绍：https://github.com/Aas-ee/ope"
  },
  {
    "id": "bvid:BV17QSuzAECn",
    "domain": "AI",
    "title": "Alma这个 AI Agent 工作台太强了！一键组建 Agent 军团，远程管理电脑、手机操控 AI，Claude Code、Codex 全部接入！",
    "url": "http://www.bilibili.com/video/av117846906509551",
    "source": "鲲鹏Talk",
    "platform": "bilibili",
    "points": 8562,
    "published_at": "2026-12-25T12:22:53+00:00",
    "summary": "今天分享一个让我非常惊喜的 AI Agent 工具——Alma（https://alma.now/），也是 MagicPi 团队推出的新产品。它不只是一个 AI 聊天客户端，而是一个集多模型接入、Agent 管理、远程开发和自动化工作流于一体的 AI 工作台。本期视频带大家实测 Alma 的核心功能：从手机远程控制 Mac、跨机器管理服务器，到组建 Agent 军团，体验接力、环形协作、竞速和审核"
  },
  {
    "id": "hn:51036170",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang says Nvidia will now be a frontier AI model company",
    "url": "https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda",
    "source": "theanonymousone",
    "platform": "hackernews",
    "points": 1288,
    "published_at": "2026-12-24T11:33:09+00:00",
    "summary": ""
  },
  {
    "id": "hn:51073598",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia's AI chips use 6–9% of world EUV capacity, up from 1% in 2023",
    "url": "https://epoch.ai/data-insights/nvidia-euv-capacity-share",
    "source": "acossta",
    "platform": "hackernews",
    "points": 438,
    "published_at": "2026-12-27T13:29:24+00:00",
    "summary": ""
  },
  {
    "id": "hn:51106320",
    "domain": "AI 算力 / 半导体",
    "title": "TSMC is looking to raise prices by 5% to 10% next year",
    "url": "https://www.neowin.net/news/tsmcs-reported-2027-price-hike-could-make-your-next-pc-or-phone-cost-more/",
    "source": "giuliomagnifico",
    "platform": "hackernews",
    "points": 130,
    "published_at": "2026-12-29T16:49:53+00:00",
    "summary": ""
  },
  {
    "id": "hn:50995231",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia and SpaceXSI Join the Frontier Model Forum",
    "url": "https://www.frontiermodelforum.org/updates/announcement-nvidia-and-spacexsi-join-the-frontier-model-forum/",
    "source": "antimora",
    "platform": "hackernews",
    "points": 190,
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
    "points": 98,
    "published_at": "2026-12-24T00:49:37+00:00",
    "summary": ""
  },
  {
    "id": "hn:51110632",
    "domain": "AI 算力 / 半导体",
    "title": "NVIDIA open weight model Nemotron 4 reported to beat Claude Fable 5.2",
    "url": "https://twitter.com/QadmiriOmar/status/2137953039151755546",
    "source": "bigwheels",
    "platform": "hackernews",
    "points": 27,
    "published_at": "2026-12-29T21:48:17+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.eetimes.com/teradyne-expands-in-bengaluru-targets-india-chip-testing-and-robotics-growth/",
    "domain": "AI 算力 / 半导体",
    "title": "Teradyne Expands in Bengaluru, Targets India’s Chip Testing and Robotics Growth",
    "url": "https://www.eetimes.com/teradyne-expands-in-bengaluru-targets-india-chip-testing-and-robotics-growth/",
    "source": "Yashasvini Razdan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T09:30:00+00:00",
    "summary": "Teradyne expands Bengaluru test and robotics hubs to tap India’s OSAT, power chip, and advanced packaging growth. The post Teradyne Expands in Bengaluru, Targets India’s Chip Testing and Robotics Grow"
  },
  {
    "id": "rss:https://www.eetimes.com/can-globalfoundries-take-european-developed-fdx-to-north-america/",
    "domain": "AI 算力 / 半导体",
    "title": "Can GlobalFoundries Take European-Developed FDX to North America?",
    "url": "https://www.eetimes.com/can-globalfoundries-take-european-developed-fdx-to-north-america/",
    "source": "Pat Brans",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T18:00:00+00:00",
    "summary": "FDX Fusion could find its first North American markets outside physical AI, while raising new questions about European value capture. The post Can GlobalFoundries Take European-Developed FDX to North "
  },
  {
    "id": "rss:https://www.eetimes.com/barcelona-researchers-press-for-sovereign-risc-v-supercomputers/",
    "domain": "AI 算力 / 半导体",
    "title": "Barcelona Researchers Press for Sovereign RISC-V Supercomputers",
    "url": "https://www.eetimes.com/barcelona-researchers-press-for-sovereign-risc-v-supercomputers/",
    "source": "Pablo Valerio",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T11:03:30+00:00",
    "summary": "BSC researchers push for sovereign European RISC-V supercomputers, unveiling the Sargantana 4.0 processor and a silicon development pipeline. The post Barcelona Researchers Press for Sovereign RISC-V "
  },
  {
    "id": "rss:https://www.eetimes.com/taming-the-transients-how-to-protect-high-power-usb-c-designs-from-esd-and-surge-damagee/",
    "domain": "AI 算力 / 半导体",
    "title": "Taming the Transients: How to Protect High-Power USB-C Designs from ESD and Surge Damagee",
    "url": "https://www.eetimes.com/taming-the-transients-how-to-protect-high-power-usb-c-designs-from-esd-and-surge-damagee/",
    "source": "Semtech",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T20:37:53+00:00",
    "summary": "Available Now On Demand This on-demand webinar discusses how designs must contend with real-world transient conditions, not just ideal lab conditions. Environmental factors, system layout, speed of sw"
  },
  {
    "id": "rss:https://www.eetimes.com/enabling-next-generation-industrial-robotics/",
    "domain": "AI 算力 / 半导体",
    "title": "Enabling Next-Generation Industrial Robotics",
    "url": "https://www.eetimes.com/enabling-next-generation-industrial-robotics/",
    "source": "Allegro",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T20:15:18+00:00",
    "summary": "This webinar delves into system-level design strategies for modern industrial robotics, emphasizing sensing, motion control, and power management. Participants will gain insights into how advanced cur"
  },
  {
    "id": "rss:https://www.eetimes.com/post-quantum-deadlines-are-moving-up-how-fast-can-systems-migrate/",
    "domain": "AI 算力 / 半导体",
    "title": "Post-Quantum Deadlines Are Moving Up. How Fast Can Systems Migrate?",
    "url": "https://www.eetimes.com/post-quantum-deadlines-are-moving-up-how-fast-can-systems-migrate/",
    "source": "Pat Brans",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T16:00:00+00:00",
    "summary": "A Wells Fargo test showed how a certificate change can expose dependencies engineers hadn’t counted on. The post Post-Quantum Deadlines Are Moving Up. How Fast Can Systems Migrate? appeared first on E"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-is-destroying-the-job-market-in-the-uk-a-recruitment-firm-reports-a-near-80-drop-in-jobs-for-graduates-and-programming-roles-are-among-the-most-impacted",
    "domain": "AI 算力 / 半导体",
    "title": "AI is destroying the UK job market — recruitment firm reports a near 80% drop in jobs for graduates, and programming roles are among the most impacted",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-is-destroying-the-job-market-in-the-uk-a-recruitment-firm-reports-a-near-80-drop-in-jobs-for-graduates-and-programming-roles-are-among-the-most-impacted",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T18:59:33+00:00",
    "summary": "UK's biggest recruitment firm Reed says that the number of graduate jobs advertised on its website dropped drastically."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/early-moore-threads-s180-rt-performance-falls-short-of-its-paper-potential-new-chinese-flagship-card-trades-blows-with-the-rtx-5060-in-ray-traced-3dmark-speed-way-test",
    "domain": "AI 算力 / 半导体",
    "title": "Early Moore Threads S180 RT performance falls short of its paper potential — new Chinese flagship card trades blows with the RTX 5060 in ray-traced 3DMark Speed Way test",
    "url": "https://www.tomshardware.com/pc-components/gpus/early-moore-threads-s180-rt-performance-falls-short-of-its-paper-potential-new-chinese-flagship-card-trades-blows-with-the-rtx-5060-in-ray-traced-3dmark-speed-way-test",
    "source": "Jeffrey Kampman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T18:15:00+00:00",
    "summary": "Moore Threads' brand-new S180 GPU trades blows with the RTX 5080 on paper, but an early performance result from the ray-traced 3DMark Speed Way benchmark puts its RT performance closer to that of the "
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/chinese-chip-smuggler-builds-legitimate-data-center-business-while-selling-usd400-million-worth-of-banned-b200-chips-increasingly-common-scheme-gives-front-companies-financing-and-political-backing-to-buy-substantial-quantity-of-ai-chips",
    "domain": "AI 算力 / 半导体",
    "title": "Chinese chip smuggler builds legitimate data center business while selling $400 million worth of banned Nvidia chips",
    "url": "https://www.tomshardware.com/tech-industry/policy/chinese-chip-smuggler-builds-legitimate-data-center-business-while-selling-usd400-million-worth-of-banned-b200-chips-increasingly-common-scheme-gives-front-companies-financing-and-political-backing-to-buy-substantial-quantity-of-ai-chips",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T17:45:00+00:00",
    "summary": "The intersection of chip smuggling and legitimate businesses highlight the complexity that U.S. export controls face."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/drones/australian-engineer-takes-451-mph-drone-speed-world-record-with-3d-printed-bullet-shaped-quadcopter-acclaimed-drone-pilot-teamed-up-with-bambu-lab-to-secure-the-printers-and-funding-needed-to-realize-his-winning-design",
    "domain": "AI 算力 / 半导体",
    "title": "Australian engineer takes 451 MPH drone speed world record with 3D-printed, bullet-shaped quadcopter — acclaimed drone pilot teamed up with Bambu Lab to secure the printers and funding needed to reali",
    "url": "https://www.tomshardware.com/tech-industry/drones/australian-engineer-takes-451-mph-drone-speed-world-record-with-3d-printed-bullet-shaped-quadcopter-acclaimed-drone-pilot-teamed-up-with-bambu-lab-to-secure-the-printers-and-funding-needed-to-realize-his-winning-design",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T17:09:48+00:00",
    "summary": "3D printer maker Bambu Lab is crowing about its successful Let’s Make It Fund drone race. Aerospace engineer Ben Biggs won the event with his Blackbird drone achieving a top speed of 727.4 km/h (451 m"
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/gaming-monitors/get-usd220-off-this-32-inch-samsung-4-5-star-4k-qd-oled-gaming-monitor-240-hz-odyssey-oled-g8-g80sh-drops-to-usd679-at-woot",
    "domain": "AI 算力 / 半导体",
    "title": "Get $220 off this 32-inch Samsung 4.5-star 4K QD-OLED gaming monitor — 240 Hz Odyssey OLED G8 G80SH drops to $679 at Woot",
    "url": "https://www.tomshardware.com/monitors/gaming-monitors/get-usd220-off-this-32-inch-samsung-4-5-star-4k-qd-oled-gaming-monitor-240-hz-odyssey-oled-g8-g80sh-drops-to-usd679-at-woot",
    "source": "Matt Safford",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T16:39:16+00:00",
    "summary": "Our monitor expert called this \"one of the best HDR OLEDs I’ve reviewed\" and a \"good value\" just last month when it was $900."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/docking-stations-hubs/wavlink-wl-utd62m-15-port-thunderbolt-5-dock-review",
    "domain": "AI 算力 / 半导体",
    "title": "Wavlink WL-UTD62M 15-port Thunderbolt 5 dock review: Delivering an internal M.2 SSD slot and support for up to four 4K monitors",
    "url": "https://www.tomshardware.com/peripherals/docking-stations-hubs/wavlink-wl-utd62m-15-port-thunderbolt-5-dock-review",
    "source": "Brandon Hill",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T16:00:00+00:00",
    "summary": "The WL-UTD62M is a solid Thunderbolt 5 dock from Wavlink, offering port variety and consistent performance."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/handheld-gaming/handheld-enthusiast-taps-the-npu-for-frame-generation-on-the-rog-xbox-ally-x-ally-framegen-reduces-fps-losses-and-input-lag-compared-to-gpu-based-frame-generation-on-ryzen-ai-z2-extreme",
    "domain": "AI 算力 / 半导体",
    "title": "Handheld enthusiast taps the NPU for frame generation on the ROG Xbox Ally X — Ally FrameGen reduces FPS losses and input lag compared to GPU-based frame generation on Ryzen AI Z2 Extreme",
    "url": "https://www.tomshardware.com/video-games/handheld-gaming/handheld-enthusiast-taps-the-npu-for-frame-generation-on-the-rog-xbox-ally-x-ally-framegen-reduces-fps-losses-and-input-lag-compared-to-gpu-based-frame-generation-on-ryzen-ai-z2-extreme",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T15:45:11+00:00",
    "summary": "An enthusiast wanted more FPS without cranking up the power on their ROG Xbox Ally X, so they let the underutilized NPU handle frame generation."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype",
    "domain": "AI 算力 / 半导体",
    "title": "AI researcher claims to have ‘completely solved’ the KV cache problem with 10x savings",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T15:08:53+00:00",
    "summary": "LastKV cuts a test model’s KV cache from 36 GiB to 3.75 GiB at 128K tokens by having its layers share one copy."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/chinas-innosilicon-demos-shipping-dram-on-logic-chip-with-32-tb-s-of-bandwidth-matches-16-stacks-of-hbm4-mystery-client-and-application-kept-under-wraps",
    "domain": "AI 算力 / 半导体",
    "title": "China's Innosilicon demos shipping DRAM-on-Logic chip with 32 TB/s of bandwidth, matches 16 stacks of HBM4 — mystery client and application kept under wraps",
    "url": "https://www.tomshardware.com/pc-components/dram/chinas-innosilicon-demos-shipping-dram-on-logic-chip-with-32-tb-s-of-bandwidth-matches-16-stacks-of-hbm4-mystery-client-and-application-kept-under-wraps",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T13:20:00+00:00",
    "summary": "Innosilicon put DRAM on top of a logic processor, claims 32 TB/s of memory bandwidth, but does not disclose client or application."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/free-tool-gives-nvidia-rtx-20-series-and-16-series-cards-the-resizable-bar-support-nvidia-never-did-rtx-2070-owner-reports-17-percent-higher-fps-in-dead-space-remake-after-driver-tweaks",
    "domain": "AI 算力 / 半导体",
    "title": "Free tool gives Nvidia RTX 20-series and 16-series cards the Resizable BAR support Nvidia never did — RTX 2070 owner reports 17% higher FPS in Dead Space remake after driver tweaks",
    "url": "https://www.tomshardware.com/pc-components/gpus/free-tool-gives-nvidia-rtx-20-series-and-16-series-cards-the-resizable-bar-support-nvidia-never-did-rtx-2070-owner-reports-17-percent-higher-fps-in-dead-space-remake-after-driver-tweaks",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T13:00:00+00:00",
    "summary": "Scorpion’s Rebar enables Resizable BAR on Nvidia GeForce RTX 20- and GTX 16-series graphics cards from a USB stick, with no BIOS flash required."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/liquid-cooling/broadcoms-upcoming-ai-chip-packages-to-consume-3-000w-ai-xpus-pack-6-000-mm2-of-stacked-silicon-and-12-hbm-stacks-frores-multistage-liquidjet-coldplates-step-in-to-cool-extreme-hotspots",
    "domain": "AI 算力 / 半导体",
    "title": "Broadcom's upcoming AI chip packages to consume 3,000W",
    "url": "https://www.tomshardware.com/pc-components/liquid-cooling/broadcoms-upcoming-ai-chip-packages-to-consume-3-000w-ai-xpus-pack-6-000-mm2-of-stacked-silicon-and-12-hbm-stacks-frores-multistage-liquidjet-coldplates-step-in-to-cool-extreme-hotspots",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T12:40:00+00:00",
    "summary": "Frore Systems develops custom LiquidJet coldplate for Broadcom's upcoming 3,000W XPU."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/motherboards/developer-brings-legacy-bios-back-to-uefi-only-pcs-with-open-source-tool-rebios-lets-modern-machines-boot-windows-98-xp-and-other-legacy-operating-systems",
    "domain": "AI 算力 / 半导体",
    "title": "Developer brings legacy BIOS back to UEFI-only PCs with open-source tool",
    "url": "https://www.tomshardware.com/pc-components/motherboards/developer-brings-legacy-bios-back-to-uefi-only-pcs-with-open-source-tool-rebios-lets-modern-machines-boot-windows-98-xp-and-other-legacy-operating-systems",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T12:20:00+00:00",
    "summary": "ReBIOS is a free, open-source tool that allows legacy BIOS booting back from UEFI-only PCs by running SeaBIOS under a minimal hypervisor."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/modder-uses-two-rtx-5090-cards-in-sli-to-nearly-top-the-3dmark-fire-strike-extreme-leaderboards-modded-setup-leverages-a-pair-of-gpus-for-a-world-first",
    "domain": "AI 算力 / 半导体",
    "title": "Modder uses two RTX 5090 cards in 'SLI' to nearly top the 3DMark Fire Strike Extreme leaderboards",
    "url": "https://www.tomshardware.com/pc-components/gpus/modder-uses-two-rtx-5090-cards-in-sli-to-nearly-top-the-3dmark-fire-strike-extreme-leaderboards-modded-setup-leverages-a-pair-of-gpus-for-a-world-first",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T12:00:00+00:00",
    "summary": "Modder uses two RTX 5090 cards in \"SLI\" to nearly top the 3D Mark Fire Strike Extreme leaderboards — modded setup leverages a pair of GPUs for a world first"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/residents-of-virginia-suburb-sue-vantage-data-centers-for-noisy-gas-turbines-plaintiffs-invoke-federal-rico-laws-claim-pattern-of-deception",
    "domain": "AI 算力 / 半导体",
    "title": "Residents sue Vantage Data Centers under federal racketeering laws over noisy onsite gas turbines",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/residents-of-virginia-suburb-sue-vantage-data-centers-for-noisy-gas-turbines-plaintiffs-invoke-federal-rico-laws-claim-pattern-of-deception",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T11:30:00+00:00",
    "summary": "A Vantage executive allegedly told Loudoun County’s board that the site was getting grid power but later asked the state for permission to run eight gas turbines, telling them of the plan after the bo"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/google-reports-that-hackers-got-their-hands-on-copies-of-code-related-to-its-latest-gemini-4-models-company-stops-short-of-saying-that-crucial-model-weights-were-stolen",
    "domain": "AI 算力 / 半导体",
    "title": "Hackers steal 'copies of code' for Google's Gemini 4 Hydrogen and Carbon models",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/google-reports-that-hackers-got-their-hands-on-copies-of-code-related-to-its-latest-gemini-4-models-company-stops-short-of-saying-that-crucial-model-weights-were-stolen",
    "source": "Chandraveer Mathur",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T11:00:00+00:00",
    "summary": "Google says that hackers have stolen \"copies of code\" related to its Gemini 4 Hydrogen and Gemini 4 Carbon AI models from a test environment using an employee credential, but it stopped short of sayin"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/elon-musk-denies-that-spacexsi-gets-discounts-from-nvidia-on-ai-hardware-were-paying-the-same-price-as-everyone-else-says-ceo-but-doesnt-address-other-possible-perks",
    "domain": "AI 算力 / 半导体",
    "title": "Elon Musk denies that SpaceXSI gets discounts from Nvidia on AI hardware",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/elon-musk-denies-that-spacexsi-gets-discounts-from-nvidia-on-ai-hardware-were-paying-the-same-price-as-everyone-else-says-ceo-but-doesnt-address-other-possible-perks",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T20:49:42+00:00",
    "summary": "SpaceXSI CEO Elon Musk has denied that his company receives discounts from Nvidia on the company's AI GPUs, although he didn't address whether the company is getting other forms of preferential treatm"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/moore-threads-s180-graphics-card-touts-rtx-5080-class-performance-with-96gb-of-vram-new-high-end-chinese-gpu-promises-to-do-it-all-for-gaming-and-local-ai",
    "domain": "AI 算力 / 半导体",
    "title": "Moore Threads S180 graphics card touts RTX 5080-class performance with 96GB of VRAM",
    "url": "https://www.tomshardware.com/pc-components/gpus/moore-threads-s180-graphics-card-touts-rtx-5080-class-performance-with-96gb-of-vram-new-high-end-chinese-gpu-promises-to-do-it-all-for-gaming-and-local-ai",
    "source": "Jeffrey Kampman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T19:59:46+00:00",
    "summary": "Chinese GPU and AI accelerator company Moore Threads has unveiled its S180 GPU, a new high-end graphics card that promises RTX 5080-class gaming and compute performance alongside a large 96GB memory p"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/samsungs-speedy-32-inch-odyssey-g7-gaming-monitor-is-an-incredible-usd400-off-an-all-time-low-upgrade-to-a-dual-mode-165-330hz-oled-display-only-usd599",
    "domain": "AI 算力 / 半导体",
    "title": "Samsung’s speedy 32-inch Odyssey G7 gaming monitor is an incredible $400 off, an all-time low",
    "url": "https://www.tomshardware.com/pc-components/samsungs-speedy-32-inch-odyssey-g7-gaming-monitor-is-an-incredible-usd400-off-an-all-time-low-upgrade-to-a-dual-mode-165-330hz-oled-display-only-usd599",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T17:00:00+00:00",
    "summary": "Upgrade your display with Samsung’s 32-inch Odyssey OLED G7 that's over $400 (45%) off. Snag a dual-mode 4K gaming monitor with a fast 165Hz refresh rate and speedy 330Hz at FHD for only $599 at Samsu"
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/mysterious-ps3-disc-error-prevents-pre-2010-games-from-running-on-original-consoles-collectors-blame-a-latent-flaw-in-black-label-pressings-that-damages-discs-encryption-keys",
    "domain": "AI 算力 / 半导体",
    "title": "Mysterious PS3 disc error prevents pre-2010 games from running on original consoles",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/mysterious-ps3-disc-error-prevents-pre-2010-games-from-running-on-original-consoles-collectors-blame-a-latent-flaw-in-black-label-pressings-that-damages-discs-encryption-keys",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T16:45:00+00:00",
    "summary": "Widespread reports of PS3 error 80010514 may be related to a latent manufacturing flaw in early game pressings. Some games released before 2010 fail to run even when in seemingly perfect condition. Af"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ram/soaring-pc-hardware-prices-fuel-workplace-gpu-ram-and-ssd-hardware-theft-in-south-korea-usd128-000-sk-hynix-ram-heist-stolen-battery-plant-ssds-and-warehouse-gpu-theft-detailed",
    "domain": "AI 算力 / 半导体",
    "title": "Soaring PC hardware prices fuel workplace GPU, RAM, and SSD hardware theft in South Korea",
    "url": "https://www.tomshardware.com/pc-components/ram/soaring-pc-hardware-prices-fuel-workplace-gpu-ram-and-ssd-hardware-theft-in-south-korea-usd128-000-sk-hynix-ram-heist-stolen-battery-plant-ssds-and-warehouse-gpu-theft-detailed",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T16:06:35+00:00",
    "summary": "Thieves in South Korea are increasingly targeting used PC components, and even stealing SSDs, GPUs, and memory from machines on the factory floor."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/gaming-headsets/razer-barracuda-v2-pro-review",
    "domain": "AI 算力 / 半导体",
    "title": "Razer Barracuda V2 Pro review: Even more portable",
    "url": "https://www.tomshardware.com/peripherals/gaming-headsets/razer-barracuda-v2-pro-review",
    "source": "Sarah Jacobsson Purewal",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T16:00:00+00:00",
    "summary": "Razer's Barracuda V2 Pro is a wireless headset with simultaneous audio, built-in and detachable mics, ANC, 70 hours of battery life, and a foldable design."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/pc-building/premium-build-atlas-eyrie-building-a-boutique-home-server-with-consumer-components",
    "domain": "AI 算力 / 半导体",
    "title": "Premium Build: Atlas’ Eyrie – building a boutique home server with consumer components",
    "url": "https://www.tomshardware.com/desktops/pc-building/premium-build-atlas-eyrie-building-a-boutique-home-server-with-consumer-components",
    "source": "Niels Broekhuijsen",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T15:30:19+00:00",
    "summary": "Somebody once gave me free will, and it was universally agreed that this was a bad idea."
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/gaming-laptops/lg-teases-the-worlds-lightest-3-46-pound-17-inch-rtx-5060-laptop-it-weighs-less-than-a-14-inch-razer-blade",
    "domain": "AI 算力 / 半导体",
    "title": "LG teases 3.46-pound, 17-inch RTX 5060 laptop — ‘world’s lightest 17-inch Aerominum laptop with GeForce RTX 5060 graphics’ weighs less than the 14-inch Razer Blade",
    "url": "https://www.tomshardware.com/laptops/gaming-laptops/lg-teases-the-worlds-lightest-3-46-pound-17-inch-rtx-5060-laptop-it-weighs-less-than-a-14-inch-razer-blade",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T15:25:41+00:00",
    "summary": "The LG gram Pro 17-inch is light for a laptop with discrete graphics, but a few details remain unknown."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/kioxia-exceria-g3-4tb-ssd-review",
    "domain": "AI 算力 / 半导体",
    "title": "Kioxia Exceria G3 4TB SSD review: PCIe 5.0 Speed, QLC Limits",
    "url": "https://www.tomshardware.com/pc-components/ssds/kioxia-exceria-g3-4tb-ssd-review",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T15:03:14+00:00",
    "summary": "Kioxia’s Exceria G3 brings PCIe 5.0 speeds to the value end of the market and our ample 4TB sample proved capable in bursty, everyday use, but the drive has the usual QLC caveats and lackluster perfor"
  },
  {
    "id": "rss:https://www.tomshardware.com/software/programming/hobbyists-run-neural-networks-and-doom-inside-1985s-super-mario-bros-game-controller-only-memory-exploit-injects-code-right-into-nes-ram",
    "domain": "AI 算力 / 半导体",
    "title": "Hobbyists run neural networks and DOOM inside 1985's Super Mario Bros. game",
    "url": "https://www.tomshardware.com/software/programming/hobbyists-run-neural-networks-and-doom-inside-1985s-super-mario-bros-game-controller-only-memory-exploit-injects-code-right-into-nes-ram",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T14:46:22+00:00",
    "summary": "A tool-assisted speedrun uncovered a new arbitrary code execution method in 'Super Mario Bros.,' letting players inject 6502 instructions with controller inputs alone. Hobbyists are now using the expl"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/silicon-powers-4tb-pcie-4-0-ssd-is-now-less-than-usd0-12-cents-per-gb-at-almost-usd100-off-its-one-of-the-best-deals-available-for-a-4tb-pcie-4-0-m-2-ssd",
    "domain": "AI 算力 / 半导体",
    "title": "Silicon Power’s 4TB PCIe 4.0 SSD is now less than $0.12 cents per GB – at almost $100 off, it’s one of the best deals available for a 4TB PCIe 4.0 M.2 SSD",
    "url": "https://www.tomshardware.com/pc-components/silicon-powers-4tb-pcie-4-0-ssd-is-now-less-than-usd0-12-cents-per-gb-at-almost-usd100-off-its-one-of-the-best-deals-available-for-a-4tb-pcie-4-0-m-2-ssd",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T14:45:46+00:00",
    "summary": "The Silicon Power 4TB UD90 PCIe 4.0 SSD is only 11.5 cents per GB at Newegg. It's a great option for anyone who doesn't need the fastest (or most expensive) drive."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/big-tech-offers-up-to-usd295-000-a-year-salaries-for-community-managers-to-win-over-residents-near-data-centers-anthropic-openai-and-meta-ramp-up-local-outreach-amid-over-500-bans-and-moratoriums",
    "domain": "AI 算力 / 半导体",
    "title": "Big Tech offers up to $295,000 a year salaries for community managers to win over residents near data centers",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/big-tech-offers-up-to-usd295-000-a-year-salaries-for-community-managers-to-win-over-residents-near-data-centers-anthropic-openai-and-meta-ramp-up-local-outreach-amid-over-500-bans-and-moratoriums",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T14:15:49+00:00",
    "summary": "Anthropic, OpenAI, and other tech companies are spending hundreds of thousands of dollars on people who will help make their data centers more acceptable to surrounding communities."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cryptomining/china-plans-to-ban-bitcoin-mining-hardware-production-sales-and-storage-worlds-three-largest-bitcoin-miner-suppliers-may-have-to-shift-more-output-overseas",
    "domain": "AI 算力 / 半导体",
    "title": "China plans to ban Bitcoin mining hardware production, sales, and storage",
    "url": "https://www.tomshardware.com/tech-industry/cryptomining/china-plans-to-ban-bitcoin-mining-hardware-production-sales-and-storage-worlds-three-largest-bitcoin-miner-suppliers-may-have-to-shift-more-output-overseas",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T13:21:23+00:00",
    "summary": "Proposed restrictions in China could force world's largest suppliers to move manufacturing of Bitcoin miners overseas."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores",
    "domain": "AI 算力 / 半导体",
    "title": "Free tool unlocks disabled CUDA cores on RTX 40-series GPUs without a VBIOS flash",
    "url": "https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T13:00:00+00:00",
    "summary": "Modders are enabling disabled CUDA cores on Nvidia GeForce RTX 40-series GPUs with the free nv-uefi-unlocker tool."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/asus-acer-and-msi-inventories-rocket-as-they-seek-to-protect-themselves-from-price-rises-but-consumers-are-losing-interest-in-their-pricey-pcs",
    "domain": "AI 算力 / 半导体",
    "title": "Asus, Acer, and MSI inventories rocket as they seek to protect themselves from price rises",
    "url": "https://www.tomshardware.com/pc-components/asus-acer-and-msi-inventories-rocket-as-they-seek-to-protect-themselves-from-price-rises-but-consumers-are-losing-interest-in-their-pricey-pcs",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T12:42:51+00:00",
    "summary": "Taiwan’s biggest PC brands have been stockpiling components to ensure they have enough parts to assemble laptops and desktops for the markets they serve. At the same time, the PCs they market are beco"
  },
  {
    "id": "hn:51043635",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia appoints interim crisis team for the next time something goes Huang",
    "url": "https://www.theregister.com/systems/2026/12/23/nvidia-appoints-interim-crisis-team-for-the-next-time-something-goes-huang/5318310",
    "source": "ktosobcy",
    "platform": "hackernews",
    "points": 42,
    "published_at": "2026-12-24T22:32:10+00:00",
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
    "id": "rss:https://www.eetimes.com/ai-demand-pushes-lead-times-for-motion-control-components-to-12-months/",
    "domain": "AI 算力 / 半导体",
    "title": "AI Demand Pushes Lead Times for Motion Control Components to 12 Months",
    "url": "https://www.eetimes.com/ai-demand-pushes-lead-times-for-motion-control-components-to-12-months/",
    "source": "Yashasvini Razdan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T09:00:00+00:00",
    "summary": "Chip tool makers wait on encoders and bearings as AI demand outpaces suppliers. The post AI Demand Pushes Lead Times for Motion Control Components to 12 Months appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/macdermid-alpha-brings-sic-gan-packaging-materials-to-india/",
    "domain": "AI 算力 / 半导体",
    "title": "MacDermid Alpha Brings SiC, GaN Packaging Materials to India",
    "url": "https://www.eetimes.com/macdermid-alpha-brings-sic-gan-packaging-materials-to-india/",
    "source": "Yashasvini Razdan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T16:00:00+00:00",
    "summary": "MacDermid Alpha’s Bengaluru applications lab and localization plans aim to serve demand from EVs, data centers, and renewable energy. The post MacDermid Alpha Brings SiC, GaN Packaging Materials to In"
  },
  {
    "id": "rss:https://www.eetimes.com/from-silicon-fabs-to-ai-factories-moores-law-and-the-economics-of-capital-replacement/",
    "domain": "AI 算力 / 半导体",
    "title": "From Silicon Fabs to AI Factories: Moore’s Law and the Economics of Capital Replacement",
    "url": "https://www.eetimes.com/from-silicon-fabs-to-ai-factories-moores-law-and-the-economics-of-capital-replacement/",
    "source": "Ron Honig",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T09:15:42+00:00",
    "summary": "Semiconductor manufacturing history offers a framework for understanding hardware replacement cycles, economic depreciation, and capital productivity in AI infrastructure. The post From Silicon Fabs t"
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
    "id": "hn:51069581",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia GPUs and foundation models are obsolete",
    "url": "https://momandpop.network/posts/nvidia-is-obsolete-local-ai/",
    "source": "epoxyboard",
    "platform": "hackernews",
    "points": 24,
    "published_at": "2026-12-27T02:36:47+00:00",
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
    "points": 855,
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
    "points": 830,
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
    "points": 618,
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
    "points": 493,
    "published_at": "2026-12-22T19:47:35+00:00",
    "summary": ""
  },
  {
    "id": "hn:50938539",
    "domain": "大厂 AI 动态",
    "title": "Google suspended our whole GCP project on a suspected Gemini terms violation",
    "url": "https://canarics.com/blog/google-suspended-our-gcp-project",
    "source": "attels33",
    "platform": "hackernews",
    "points": 463,
    "published_at": "2026-12-17T16:45:43+00:00",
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
    "id": "hn:51074534",
    "domain": "大厂 AI 动态",
    "title": "Dedicated Cryptanalysis Safeguards for Gemini",
    "url": "https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/",
    "source": "rbinv",
    "platform": "hackernews",
    "points": 183,
    "published_at": "2026-12-27T15:01:07+00:00",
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
    "id": "hn:50908817",
    "domain": "大厂 AI 动态",
    "title": "Lyria 4: Evolving music generation into co-production",
    "url": "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/",
    "source": "aanet",
    "platform": "hackernews",
    "points": 133,
    "published_at": "2026-12-15T18:36:08+00:00",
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
    "id": "rss:https://www.theverge.com/policy/1063798/epa-web-archive-delay",
    "domain": "大厂 AI 动态",
    "title": "The EPA won’t pull the plug on its online archive just yet",
    "url": "https://www.theverge.com/policy/1063798/epa-web-archive-delay",
    "source": "Justine Calma",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T22:59:07+00:00",
    "summary": "After initially setting a December 31st deadline to shutter its searchable web archive , the Environmental Protection Agency (EPA) now says it's going to keep the repository of tens of thousands of hi"
  },
  {
    "id": "rss:https://www.theverge.com/news/1063637/death-bets-prediction-market-law",
    "domain": "大厂 AI 动态",
    "title": "Trump signs ban on prediction market gambling involving war and death",
    "url": "https://www.theverge.com/news/1063637/death-bets-prediction-market-law",
    "source": "Richard Lawler",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T18:25:25+00:00",
    "summary": "On Tuesday night, the White House announced that the president has signed new legislation widening the bans on what contracts Commodity Futures Trading Commission (CFTC)-registered prediction markets "
  },
  {
    "id": "rss:https://www.theverge.com/tech/1063552/snapchat-child-safety-lawsuit-settlement",
    "domain": "大厂 AI 动态",
    "title": "Snapchat will add a 90-minute time limit for teens as part of child safety settlement",
    "url": "https://www.theverge.com/tech/1063552/snapchat-child-safety-lawsuit-settlement",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T15:23:46+00:00",
    "summary": "Snapchat has agreed to implement a 90-minute daily time limit for teens, nighttime restrictions, and new controls over its algorithmic feed as part of the child safety settlement it reached with state"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1063534/google-gemini-hydrogen-carbon-ai-code-theft-fbi",
    "domain": "大厂 AI 动态",
    "title": "Google’s Gemini AI code breach is being investigated by the FBI",
    "url": "https://www.theverge.com/tech/1063534/google-gemini-hydrogen-carbon-ai-code-theft-fbi",
    "source": "Jess Weatherbed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T14:28:47+00:00",
    "summary": "The FBI is reportedly investigating the cyberattack against Google that enabled hackers to steal code from two recently released Gemini AI models. Citing \"a person familiar with the matter,\" the Finan"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1056125/switchbot-e-ink-ai-art-frame-2-hands-on",
    "domain": "大厂 AI 动态",
    "title": "SwitchBot’s new AI Art Frame made me rethink color E Ink",
    "url": "https://www.theverge.com/tech/1056125/switchbot-e-ink-ai-art-frame-2-hands-on",
    "source": "Sheena Vasani",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T14:00:00+00:00",
    "summary": "Ihave never been a big fan of color E Ink displays. I love artwork and photographs with rich, vibrant colors, and E Ink's muted palette has never appealed to me. But after spending some time with Swit"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1063028/nvidia-neocloud-coreweave-financing",
    "domain": "大厂 AI 动态",
    "title": "Nvidia funded an explosion of AI companies — now it might leave them hanging",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1063028/nvidia-neocloud-coreweave-financing",
    "source": "Elizabeth Lopatto",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T13:00:00+00:00",
    "summary": "Neoclouds, the companies that buy Nvidia chips and rent the compute to companies developing and running AI models, are poised for a tumultuous 2027. The industry was built with a great deal of support"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1061417/ai-security-hugging-face-openai-anthropic",
    "domain": "大厂 AI 动态",
    "title": "The year AI hacked it all",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1061417/ai-security-hugging-face-openai-anthropic",
    "source": "Hayden Field",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T12:00:00+00:00",
    "summary": "2026 was the year of fibermaxxing, Robert Pattinson's omnipresence, and the Knicks' historic championship run. It was also, undoubtedly, the year of AI security disasters - and the people trying to st"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1063485/google-pixel-ai-removes-camera-coach-feature",
    "domain": "大厂 AI 动态",
    "title": "Google pulls yet another Pixel AI feature that it hyped at launch",
    "url": "https://www.theverge.com/tech/1063485/google-pixel-ai-removes-camera-coach-feature",
    "source": "Jess Weatherbed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T11:00:48+00:00",
    "summary": "After making its debut on the Pixel 10 last year, Google is now scrapping the Camera Coach feature that's designed to help you take better photos. In an email sent to Pixel users, Google says Camera C"
  },
  {
    "id": "rss:https://www.theverge.com/news/1063453/cuba-us-strikes-energy-gas-shipping-costs",
    "domain": "大厂 AI 动态",
    "title": "Trump’s strikes on Cuba put key energy shipping routes at risk",
    "url": "https://www.theverge.com/news/1063453/cuba-us-strikes-energy-gas-shipping-costs",
    "source": "Justine Calma",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T23:24:45+00:00",
    "summary": "The Trump administration's attacks on Cuban military facilities this week suddenly thrust the security of major oil and gas shipping lanes into question. The US is the world's biggest exporter of liqu"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1063402/meta-ai-alexandr-wang-recording",
    "domain": "大厂 AI 动态",
    "title": "Meta’s AI chief called humans ‘stupid’ and predicted a post-AI society where humans don’t work",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1063402/meta-ai-alexandr-wang-recording",
    "source": "Richard Lawler",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T22:44:41+00:00",
    "summary": "Alexandr Wang, Meta's 29-year-old AI chief, told a room of startup founders at a private event this year that the AI his company and others are developing would \"obviously\" outrun their capabilities a"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/30/is-kalshi-stacked-against-the-little-guy/",
    "domain": "大厂 AI 动态",
    "title": "Is Kalshi stacked against the little guy?",
    "url": "https://techcrunch.com/2026/12/30/is-kalshi-stacked-against-the-little-guy/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T18:49:46+00:00",
    "summary": "Kalshi says everyone gets a fair shake, but a Wall Street Journal investigation suggests some players have a big edge."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/30/the-worst-hacks-breaches-and-cyberattacks-of-2026/",
    "domain": "大厂 AI 动态",
    "title": "The worst hacks, breaches, and cyberattacks of 2026",
    "url": "https://techcrunch.com/2026/12/30/the-worst-hacks-breaches-and-cyberattacks-of-2026/",
    "source": "Zack Whittaker",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T17:05:00+00:00",
    "summary": "From the massive DOGE data breach and the compromise of critical infrastructure to the hack of federal agencies, here are the most damaging security incidents and data breaches of 2026."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/30/geothermal-promises-to-start-reshaping-the-grid-in-2027/",
    "domain": "大厂 AI 动态",
    "title": "Geothermal promises to start reshaping the grid in 2027",
    "url": "https://techcrunch.com/2026/12/30/geothermal-promises-to-start-reshaping-the-grid-in-2027/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T16:45:00+00:00",
    "summary": "Geothermal power made big strides in the past year, setting it up for a big 2027."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/30/treating-yourself-after-the-holidays-how-oura-ring-5-and-ringconn-gen-3-compare/",
    "domain": "大厂 AI 动态",
    "title": "Treating yourself after the holidays? How Oura Ring 5 and RingConn Gen 3 compare",
    "url": "https://techcrunch.com/2026/12/30/treating-yourself-after-the-holidays-how-oura-ring-5-and-ringconn-gen-3-compare/",
    "source": "Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T15:43:18+00:00",
    "summary": "While both have plenty to offer, there are differences that could make one a better fit than the other for you."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/30/how-to-turn-off-ai-in-your-google-docs/",
    "domain": "大厂 AI 动态",
    "title": "How to get the AI pop-ups in your Google Docs to go away",
    "url": "https://techcrunch.com/2026/12/30/how-to-turn-off-ai-in-your-google-docs/",
    "source": "Amanda Silberling",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T15:27:00+00:00",
    "summary": "Here's what you need to do to get those pesky \"write with Gemini\" pop-ups to go away."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/30/the-21-top-fintech-proptech-smart-cities-startups-from-disrupt-startup-battlefield/",
    "domain": "大厂 AI 动态",
    "title": "The 21 top fintech, proptech, smart cities startups from Disrupt Startup Battlefield",
    "url": "https://techcrunch.com/2026/12/30/the-21-top-fintech-proptech-smart-cities-startups-from-disrupt-startup-battlefield/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T15:00:00+00:00",
    "summary": "Every year, TechCrunch’s Startup Battlefield pitch contest draws thousands of applicants. Here is the full list of the 21 fintech, proptech, smart cities Startup Battlefield 200 selectees, along with "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/meta-has-been-selling-a-sunny-story-about-ai-but-in-private-its-chief-ai-officer-painted-a-different-picture/",
    "domain": "大厂 AI 动态",
    "title": "Meta has been selling a sunny story about AI, but in private, its chief AI officer painted a different picture",
    "url": "https://techcrunch.com/2026/12/29/meta-has-been-selling-a-sunny-story-about-ai-but-in-private-its-chief-ai-officer-painted-a-different-picture/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T00:02:26+00:00",
    "summary": "If you think anything is private anymore, ask Alexandr Wang how his day is going."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/we-dug-we-pestered-we-published-our-favorite-scoops-of-2026/",
    "domain": "大厂 AI 动态",
    "title": "We dug, we pestered, we published: our favorite scoops of 2026",
    "url": "https://techcrunch.com/2026/12/29/we-dug-we-pestered-we-published-our-favorite-scoops-of-2026/",
    "source": "Zack Whittaker",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T23:23:56+00:00",
    "summary": "Below is a list of some of our favorites that covered cybersecurity and defense, AI, EVs and autonomous vehicles, venture capital, and climate tech."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/xpeng-ceo-says-humanoid-robots-could-become-more-profitable-than-its-cars/",
    "domain": "大厂 AI 动态",
    "title": "XPeng CEO says humanoid robots could become more profitable than its cars",
    "url": "https://techcrunch.com/2026/12/29/xpeng-ceo-says-humanoid-robots-could-become-more-profitable-than-its-cars/",
    "source": "Kate Park",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T20:15:00+00:00",
    "summary": "XPeng founder and CEO He Xiaopeng told TechCrunch that he expects the company’s humanoid robotics business to generate more profit than its automotive business within three to four years."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/spacex-made-future-ventures-investors-a-lot-of-money-now-they-want-more/",
    "domain": "大厂 AI 动态",
    "title": "SpaceX made Future Ventures’ investors a lot of money. Now they want more.",
    "url": "https://techcrunch.com/2026/12/29/spacex-made-future-ventures-investors-a-lot-of-money-now-they-want-more/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T19:44:30+00:00",
    "summary": "Steve Jurvetson and Maryanna Saenko have made their Future Ventures investors a lot of money, largely thanks to SpaceX. And although plenty more people now want in, the two are keeping their new fund "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/why-nuclear-startups-are-supersizing-their-small-modular-reactors/",
    "domain": "大厂 AI 动态",
    "title": "Why nuclear startups are supersizing their small modular reactors",
    "url": "https://techcrunch.com/2026/12/29/why-nuclear-startups-are-supersizing-their-small-modular-reactors/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T16:17:00+00:00",
    "summary": "Nuclear startups are hoping that small modular reactors will bring costs down, but it is still unclear whether the approach will offer a significant cost advantage over conventional nuclear power plan"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/nvidias-ai-empire-a-look-at-its-top-startup-investments/",
    "domain": "大厂 AI 动态",
    "title": "Nvidia’s biggest startup bets since 2023, from AI labs to robots",
    "url": "https://techcrunch.com/2026/12/29/nvidias-ai-empire-a-look-at-its-top-startup-investments/",
    "source": "Marina Temkin",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T16:05:00+00:00",
    "summary": "Over the last few years, Nvidia has used its ballooning fortunes to invest in more than 100 AI startups. Here are the semiconductor giant's largest investments."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/the-18-top-logistics-and-industrial-startups-from-disrupt-startup-battlefield/",
    "domain": "大厂 AI 动态",
    "title": "The 18 top logistics and industrial startups from Disrupt Startup Battlefield",
    "url": "https://techcrunch.com/2026/12/29/the-18-top-logistics-and-industrial-startups-from-disrupt-startup-battlefield/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T16:00:00+00:00",
    "summary": "Every year, TechCrunch’s Startup Battlefield pitch contest draws thousands of applicants. Here is the full list of the 18 logistics and industrial Startup Battlefield 200 selectees, along with a note "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/ai-will-get-cheaper-to-use-and-pricier-to-build-in-2027/",
    "domain": "大厂 AI 动态",
    "title": "AI will get cheaper to use, and pricier to build, in 2027",
    "url": "https://techcrunch.com/2026/12/29/ai-will-get-cheaper-to-use-and-pricier-to-build-in-2027/",
    "source": "Rebecca Bellan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T15:45:00+00:00",
    "summary": "AI investors and founders predict cheaper intelligence, infrastructure consolidation, and pressure on frontier labs’ pricing power in 2027, reshaping how AI companies compete and where investors place"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/the-31-top-enterprise-human-resources-and-recruiting-startups-from-disrupt-startup-battlefield/",
    "domain": "大厂 AI 动态",
    "title": "The 31 top enterprise, human resources, and recruiting startups from Disrupt Startup Battlefield",
    "url": "https://techcrunch.com/2026/12/29/the-31-top-enterprise-human-resources-and-recruiting-startups-from-disrupt-startup-battlefield/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T15:00:00+00:00",
    "summary": "While only one startup is crowned the winner of TechCrunch's annual pitch contest, the rest of the Startup Battlefield 200 contenders are notable too. Here are the 31 top enterprise and HR selectees, "
  },
  {
    "id": "rss:https://arstechnica.com/science/2026/12/do-drummers-face-higher-death-risk-an-analysis-of-the-spinal-tap-curse/",
    "domain": "大厂 AI 动态",
    "title": "Do drummers face higher death risk? An analysis of the Spinal Tap curse",
    "url": "https://arstechnica.com/science/2026/12/do-drummers-face-higher-death-risk-an-analysis-of-the-spinal-tap-curse/",
    "source": "Jennifer Ouellette",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T21:07:58+00:00",
    "summary": "\"Dozens of people spontaneously combust each year; it's just not widely reported.\""
  },
  {
    "id": "rss:https://arstechnica.com/science/2026/12/the-trump-administration-doesnt-have-a-science-policy-it-has-four/",
    "domain": "大厂 AI 动态",
    "title": "The Trump Administration doesn't have a science policy; it has four",
    "url": "https://arstechnica.com/science/2026/12/the-trump-administration-doesnt-have-a-science-policy-it-has-four/",
    "source": "John Timmer",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T20:12:33+00:00",
    "summary": "The administration's approach to science is even more confused than it needs to be."
  },
  {
    "id": "rss:https://arstechnica.com/gadgets/2026/12/smart-gadget-vendors-made-dumb-devices-feel-smart-in-2026/",
    "domain": "大厂 AI 动态",
    "title": "Customers paid the price for smart gadget companies’ growing pains in 2026",
    "url": "https://arstechnica.com/gadgets/2026/12/smart-gadget-vendors-made-dumb-devices-feel-smart-in-2026/",
    "source": "Scharon Harding",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T13:00:27+00:00",
    "summary": "Op-ed: A fridge should keep food cold, even without the latest software."
  },
  {
    "id": "rss:https://arstechnica.com/tech-policy/2026/12/prediction-markets-in-2026-we-dont-offer-gambling-judges-yes-you-do/",
    "domain": "大厂 AI 动态",
    "title": "Prediction markets in 2026: We don't offer gambling. Judges: Yes you do.",
    "url": "https://arstechnica.com/tech-policy/2026/12/prediction-markets-in-2026-we-dont-offer-gambling-judges-yes-you-do/",
    "source": "Jon Brodkin",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T12:00:04+00:00",
    "summary": "One court after another rejects claim that sports event contracts aren't gambling."
  },
  {
    "id": "rss:https://arstechnica.com/science/2026/12/rfk-jr-may-have-exacerbated-partisan-polarization-on-antidepressants/",
    "domain": "大厂 AI 动态",
    "title": "Politics overrules personal experience: partisanship and antidepressants",
    "url": "https://arstechnica.com/science/2026/12/rfk-jr-may-have-exacerbated-partisan-polarization-on-antidepressants/",
    "source": "John Timmer",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T20:41:40+00:00",
    "summary": "Reading people info on RFK Jr.'s statements makes an existing polarization worse."
  },
  {
    "id": "rss:https://arstechnica.com/science/2026/12/eggs-survive-13-meter-drop-thanks-to-sponge-soaked-in-hydrogel/",
    "domain": "大厂 AI 动态",
    "title": "Eggs survive 13-meter drop thanks to sponge soaked in hydrogel",
    "url": "https://arstechnica.com/science/2026/12/eggs-survive-13-meter-drop-thanks-to-sponge-soaked-in-hydrogel/",
    "source": "Jennifer Ouellette",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T18:10:01+00:00",
    "summary": "Five out of six times, the egg (including the yolk) was still intact after impact."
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
    "points": 334,
    "published_at": "2026-12-21T08:55:01+00:00",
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
    "id": "rss:https://www.netinterest.co/p/net-interest-2026-year-in-review",
    "domain": "股票",
    "title": "Net Interest 2026 Year in Review",
    "url": "https://www.netinterest.co/p/net-interest-2026-year-in-review",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T15:57:58+00:00",
    "summary": "Happy Christmas to All My Readers"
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
    "points": 135,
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
    "id": "hn:51094527",
    "domain": "金融",
    "title": "Federal law enforcement is trying to unmask anonymous online critics of ICE",
    "url": "https://www.cnn.com/2026/12/28/politics/federal-law-enforcement-tries-to-unmask-ice-critics-social-media",
    "source": "1659447091",
    "platform": "hackernews",
    "points": 69,
    "published_at": "2026-12-28T21:22:32+00:00",
    "summary": ""
  },
  {
    "id": "hn:51125579",
    "domain": "金融",
    "title": "After weeks of speculation, NSA identifies vulnerable cryptographic algorithms",
    "url": "https://www.reuters.com/business/finance/after-weeks-speculation-nsa-identifies-vulnerable-cryptographic-algorithms-2026-12-30/",
    "source": "goodcanadian",
    "platform": "hackernews",
    "points": 29,
    "published_at": "2026-12-30T22:35:23+00:00",
    "summary": ""
  },
  {
    "id": "hn:51120816",
    "domain": "金融",
    "title": "SpaceX and Tesla Lose Anthropic Access After Covertly Lifting Models: NYT",
    "url": "https://www.bloomberg.com/news/articles/2026-12-30/spacex-and-tesla-lose-anthropic-access-after-covertly-lifting-models-nyt",
    "source": "keltex",
    "platform": "hackernews",
    "points": 19,
    "published_at": "2026-12-30T16:32:34+00:00",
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
    "id": "hn:51055881",
    "domain": "金融",
    "title": "Tell HN: Tesla is installing Grok in Tesla cars. I don't want that shit",
    "url": "https://news.ycombinator.com/item?id=51055881",
    "source": "dogscatstrees",
    "platform": "hackernews",
    "points": 56,
    "published_at": "2026-12-26T00:55:47+00:00",
    "summary": ""
  },
  {
    "id": "hn:51097277",
    "domain": "金融",
    "title": "The Accidental Fedora Packager: How One SSH Agent Turned into Twenty Packages",
    "url": "https://hofstede.it/the-accidental-fedora-packager-how-one-ssh-agent-turned-into-twenty-packages/",
    "source": "zdw",
    "platform": "hackernews",
    "points": 24,
    "published_at": "2026-12-29T00:58:12+00:00",
    "summary": ""
  },
  {
    "id": "hn:51049824",
    "domain": "金融",
    "title": "US senator warns Meta, Google, OpenAI, SpaceX against whistleblower retaliation",
    "url": "https://www.reuters.com/business/finance/us-senator-warns-meta-google-openai-spacex-against-whistleblower-retaliation-2026-12-23/",
    "source": "xqcgrek2",
    "platform": "hackernews",
    "points": 35,
    "published_at": "2026-12-25T14:17:42+00:00",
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
    "id": "hn:51002157",
    "domain": "金融",
    "title": "Tesla suspends Robotaxi in Round Rock, TX after crash, just 2 weeks into service",
    "url": "https://electrek.co/2026/12/16/tesla-suspends-robotaxi-in-round-rock-tx-after-crash-just-2-weeks-into-service/",
    "source": "gmays",
    "platform": "hackernews",
    "points": 16,
    "published_at": "2026-12-22T05:24:05+00:00",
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
    "id": "hn:50844779",
    "domain": "金融",
    "title": "Is Bitcoin dead, for real this time?",
    "url": "https://www.economist.com/finance-and-economics/2026/12/08/is-bitcoin-dead-for-real-this-time",
    "source": "FabHK",
    "platform": "hackernews",
    "points": 20,
    "published_at": "2026-12-10T21:26:55+00:00",
    "summary": ""
  }
]
```
