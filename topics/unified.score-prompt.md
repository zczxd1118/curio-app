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

- 今日日期：`2026-12-29`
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
  "date": "2026-12-29",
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
    "points": 2406696,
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
    "points": 1574233,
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
    "points": 1568228,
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
    "points": 1357602,
    "published_at": "2026-01-25T08:55:20+00:00",
    "summary": "时间戳如下，方便大家跳转观看：\n \n第一部分：环境搭建与基础交互\n- 01:09 安装 Claude Code\n- 01:43 登录与授权\n- 02:55 第一个实战问题\n- 03:12 三种模式详解 (默认/自动/规划)\n \n第二部分：复杂任务处理与终端控制\n- 06:00 执行终端命令 (Bash)\n- 06:49 使用规划模式 (Plan Mode)\n- 11:06 跳过所有权限检测 (da"
  },
  {
    "id": "bvid:BV1PwBuBtEZo",
    "domain": "AI",
    "title": "Trae 保姆级教程｜AI 编程工具完整入门，实战项目手把手教学",
    "url": "http://www.bilibili.com/video/av115768712893172",
    "source": "韩顺平",
    "platform": "bilibili",
    "points": 1115565,
    "published_at": "2025-12-23T11:55:45+00:00",
    "summary": "如果这个视频对你有帮助，记得【一键三连】，支持一下老韩\n【视频配套工具包+学习资料，”评论区置顶” 免费领取】"
  },
  {
    "id": "bvid:BV1cq5q6CEu3",
    "domain": "AI",
    "title": "从夯到拉，锐评 32 个 AI 编程工具！",
    "url": "http://www.bilibili.com/video/av116578532200786",
    "source": "程序员鱼皮",
    "platform": "bilibili",
    "points": 782914,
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
    "points": 607930,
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
    "points": 600347,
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
    "points": 524923,
    "published_at": "2026-07-08T03:10:00+00:00",
    "summary": "安装包+全部配套课程源码+学习资料\n\n领取方式：关注 + 私信【让我看看】！"
  },
  {
    "id": "bvid:BV1vRWy62EGD",
    "domain": "AI",
    "title": "当你用Claude Fable5.2降维打击数学新一卷",
    "url": "http://www.bilibili.com/video/av117596925985010",
    "source": "HiPowerEnder",
    "platform": "bilibili",
    "points": 395733,
    "published_at": "2026-11-11T08:49:26+00:00",
    "summary": "Model: Fable5.2 Medium Total use: 30M tokens"
  },
  {
    "id": "bvid:BV1468g6DEWs",
    "domain": "AI",
    "title": "【全100集】(允许白嫖) 2026最全最细的AI教程零基础入门到精通，一周带你小白变大神！全程干货无废话！存下吧，少走99%的弯路！",
    "url": "http://www.bilibili.com/video/av117115386404821",
    "source": "AI产品经理入门教程-",
    "platform": "bilibili",
    "points": 392869,
    "published_at": "2026-08-18T13:11:45+00:00",
    "summary": "【2026最新版AI教程零基础入门到精通｜配套学习路线+工具包+实战项目，看置顶评论自取】\n 本套教程专为零基础设计，从AI是什么到独立用AI解决实际问题，手把手带你系统走完从入门到精通的完整路径。 ✅ AI认知入门：什么是AI/大模型、它们能做什么不能做什么、别被营销话术忽悠\n✅ 核心技能掌握：提示词工程、多轮对话技巧、让AI稳定输出的方法论\n✅ 进阶能力突破：AI工作流搭建、智能体开发、多工具"
  },
  {
    "id": "bvid:BV1vG8QzcE5X",
    "domain": "AI",
    "title": "Claude使用指南，claude code零基础教程，claude code安装配置到实战",
    "url": "http://www.bilibili.com/video/av114933744272468",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 360560,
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
    "points": 352870,
    "published_at": "2025-04-15T00:59:13+00:00",
    "summary": "MCP终极指南 - 带你深入掌握MCP（基础篇）\n\n时间轴：\n01:05 MCP简要介绍\n02:47 安装 MCP Host（Cline）\n03:15 配置 Cline 用的 API Key\n06:01 第一个 MCP 问题\n06:31 概念解释：MCP Server 和 Tool\n09:13 配置 MCP Server\n14:19 使用 MCP Server\n15:24 MCP 交互流程详解\n1"
  },
  {
    "id": "bvid:BV1nnS7z4ENM",
    "domain": "AI",
    "title": "【小白必备】0人工自动开网店？一期教程带你吃透电商Agent工作流！",
    "url": "http://www.bilibili.com/video/av117852728335665",
    "source": "GenJi是真想教会你",
    "platform": "bilibili",
    "points": 315447,
    "published_at": "2026-12-27T10:00:00+00:00",
    "summary": "一个人+一台电脑+一个AI，真能撑起一家网店吗？这期视频我用千问办公，模拟经营了一家服装店，从跨平台选品、电商图到对账复盘，甚至连半夜回客户消息都全搞定了。\n相信看完整期教程，你也能零经验搭建一套自己的电商Agent工作流，记得三连支持一波！"
  },
  {
    "id": "bvid:BV1Cx6oBAETu",
    "domain": "AI",
    "title": "AI 编程工具巅峰对决",
    "url": "http://www.bilibili.com/video/av115876875469556",
    "source": "数字游牧人",
    "platform": "bilibili",
    "points": 260504,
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
    "points": 257861,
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
    "points": 227224,
    "published_at": "2026-11-09T15:20:10+00:00",
    "summary": "这可能是你看过的，最详细的 AI 入门课。\n一期视频，带你搞懂 AI 里最常见的 58 个概念和名词：从最基础的大模型、Token，到现在最火的 Agent、MCP、Skill，每一个都讲清楚它是什么、怎么工作，和其他概念有什么区别。\n五个部分循序渐进，最后用学到的词，一句一句读懂一页真的模型更新日志。\n\n00:00 开场\n00:27 课程路线：五个部分\n【第一部分 AI 和大模型是什么】\n00:"
  },
  {
    "id": "bvid:BV1b5AeeGEFc",
    "domain": "AI",
    "title": "Cursor太贵？分享三个免费AI编程方案+海量编程技巧【如何看待AI编程】",
    "url": "http://www.bilibili.com/video/av114025056699722",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 163143,
    "published_at": "2025-02-18T13:13:51+00:00",
    "summary": "我试用了几十种AI编程辅助工具，找到了其中三个免费，并且效果最好的方案。 本期视频就来跟大家分享一下。视频中间会穿插很多AI编程工具的使用技巧，还有看待AI编程的一些个人思考。本期视频没有广告都是个人的经验干货，废话不多说我们直接开始。"
  },
  {
    "id": "bvid:BV1Y854zmEg9",
    "domain": "AI",
    "title": "MCP终极指南 - 带你深入掌握MCP（进阶篇）",
    "url": "http://www.bilibili.com/video/av114364979876707",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 155961,
    "published_at": "2025-04-19T14:16:51+00:00",
    "summary": "MCP终极指南   带你深入掌握MCP（进阶篇） #mcp #llm #ai #编程 #代码 #教程 #deepseek #cline #vscode \n\n时间轴：\n00:00 视频内容介绍\n01:12 自己动手写一个 MCP Server\n11:00 MCP 底层协议分析的原理与方法\n12:48 实战解析：MCP 底层协议的完整剖析过程\n20:54 使用 MCP 底层协议直接与 MCP Serv"
  },
  {
    "id": "bvid:BV1PgCmY9EKu",
    "domain": "AI",
    "title": "Cursor教程：实现自动化写文章，让AI 7*24小时为你打工｜ChatGPT｜AI进化论-花生",
    "url": "http://www.bilibili.com/video/av113328902905646",
    "source": "花叔v",
    "platform": "bilibili",
    "points": 135830,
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
    "points": 106313,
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
    "points": 94584,
    "published_at": "2025-03-29T14:02:03+00:00",
    "summary": "Hello 大家好，不需要懂任何编程知识，也不需要写一行代码，10 分钟让你彻底学会 AI 编程！手把手带你从:\n- 0基础到入门\n- 用户端的选择\n- 开发出一款非常有实用价值的应用\n- 借助 AI 来画设计图！\n- 接入 Deepseek 和把数据存在云服务器\n- 实用的 AI 进阶技巧"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 81149,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV13A2WzHEwS",
    "domain": "AI",
    "title": "2027年AI学习指南：换个视角掌握所有AI Agent",
    "url": "http://www.bilibili.com/video/av117861989221779",
    "source": "Topbook",
    "platform": "bilibili",
    "points": 79119,
    "published_at": "2026-12-28T04:23:45+00:00",
    "summary": "这张图，在最近一年帮我用完全不同的视角，理解和掌握了目前市面上几乎所有 AI Agent 工具。让我知道到底应该拿它们来帮我做哪些事情，以及要用好它们，我到底应该具备哪些能力，又该如何习得这些能力。简单来说，现在大部分的 AI Agent 工具都是一种「元工具」（Meta Tool）。具体而言，它们是制造工具的工具、驱动工具的工具、连接工具的工具、摧毁工具的工具，最后，他们本身也是成为工具的工具。"
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 61630,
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
    "points": 51463,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV1oLGcz5EEb",
    "domain": "AI",
    "title": "详解8款AI编程工具：哪款更适合你？",
    "url": "http://www.bilibili.com/video/av114822561662583",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 51182,
    "published_at": "2025-07-09T09:35:12+00:00",
    "summary": "详解8款AI编程工具：哪款更适合你？\n如何选择\n从需求层面\n1）如果是小项目，小脚本，练手，选择顺序如下\ntrae&gt;windsurf&gt;trae国内版&gt;灵码&gt;codebuddy\n2）如果是中大型项目，且你没有编程基础，那么选择放弃\n如果是中大型项目，且你有编程基础，预算一般，则选择如下优先级\n cursor&gt;augment-code&gt;trae\n预算充足，则选择如下"
  },
  {
    "id": "bvid:BV1Yhb66LEaF",
    "domain": "AI",
    "title": "3分钟，教你什么是vibe coding",
    "url": "http://www.bilibili.com/video/av117115000524101",
    "source": "开pro",
    "platform": "bilibili",
    "points": 42459,
    "published_at": "2026-08-18T06:12:25+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1ecSYzsEem",
    "domain": "AI",
    "title": "用40年前的古董Vibe Coding做游戏 ?",
    "url": "http://www.bilibili.com/video/av117845178456007",
    "source": "GeekLogic",
    "platform": "bilibili",
    "points": 39201,
    "published_at": "2026-12-25T11:00:00+00:00",
    "summary": "我们的电脑里都有一个程序叫终端。macOS 的 Terminal，Linux 的各种终端软件，甚至连Windows都有Windows Terminal。但很少有人问：它为什么叫终端？它原本不是软件，而是一台摆在桌上的独立机器。它不负责计算，只负责输入和输出。这台Freedom 100终端是1982年生产的。在40多年后的今天，我想让它做一件当年无法想象的事：\n 用它，去 Vibe Coding一个"
  },
  {
    "id": "bvid:BV1GvUazJEg4",
    "domain": "AI",
    "title": "当我vibe coding",
    "url": "http://www.bilibili.com/video/av117806288936605",
    "source": "程序员牛牛学长",
    "platform": "bilibili",
    "points": 36985,
    "published_at": "2026-12-26T10:55:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30101,
    "published_at": "2025-07-16T13:10:54+00:00",
    "summary": "Cursor用不了？三款AI编程工具完美代替Cursor\naugmentCode\nTrae\nKiro"
  },
  {
    "id": "bvid:BV1LtmUzNEoL",
    "domain": "AI",
    "title": "【豆包工作agent进阶指南】AI核心玩法大拆解，学完效率直接翻倍！（第六集）",
    "url": "http://www.bilibili.com/video/av117795283009826",
    "source": "豆包工作避雷指南",
    "platform": "bilibili",
    "points": 18391,
    "published_at": "2026-12-21T03:00:00+00:00",
    "summary": "简历不会写、小程序不会做、海报还要找人帮忙？《豆包工作agent实战教程》用AI出简历、做点餐小程序、串镜头成片、拆漫剧分镜，连PPT和海报也一并做出，零基础也能掌握。"
  },
  {
    "id": "bvid:BV1KHxE6wE31",
    "domain": "AI",
    "title": "程序员编程都用啥？17个AI编程工具，从夯到拉排名",
    "url": "http://www.bilibili.com/video/av117517905365497",
    "source": "程序员Web3社区",
    "platform": "bilibili",
    "points": 18322,
    "published_at": "2026-10-28T10:45:00+00:00",
    "summary": "程序员编程都用啥？17个AI编程工具，从夯到拉排名。#程序员 #编程 #AI编程 #从夯到拉 #程序员赛道 #程序员规则 #开发工具 #程序员转型 #web3 #远程工作 #程序员赛道"
  },
  {
    "id": "bvid:BV1BoeG6HExx",
    "domain": "AI",
    "title": "三个Agent的安装教程",
    "url": "http://www.bilibili.com/video/av117270592360500",
    "source": "清清小风风",
    "platform": "bilibili",
    "points": 13656,
    "published_at": "2026-09-14T17:35:08+00:00",
    "summary": "本期视频带来我常用的三个Agent的安装教程，分别是：Codex, Reasonix,deepseek Harness，统一使用deepseek-v4.1-flash模型，国内网络能完全跑通。注意：只提供了安装教程，不提供使用方法。\n#codex安装 #Agent安装 #软件安装"
  },
  {
    "id": "bvid:BV1xBUjzwEUF",
    "domain": "AI",
    "title": "给小爱音箱换上 AI 大脑！接入 AI Agent！保姆级教程！",
    "url": "http://www.bilibili.com/video/av117813687682897",
    "source": "马凉的数字生活",
    "platform": "bilibili",
    "points": 11831,
    "published_at": "2026-12-19T15:31:51+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1zbduYgEBH",
    "domain": "AI",
    "title": "Cursor新手教程⑤：Cursor降智真相+解决办法",
    "url": "http://www.bilibili.com/video/av114311359891940",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 11021,
    "published_at": "2025-04-10T02:53:27+00:00",
    "summary": "你是不是经常碰到这种情况：\n你试图修复一个小错误\n人工智能给出一个看似合理的更改建议\n这个修复导致其他地方出错\n你要求人工智能修复新出现的问题\n这又产生了另外两个问题\n如此反复\n本视频带你拆解Cursor降智的真相以及解决办法"
  },
  {
    "id": "bvid:BV1VcULzBEqz",
    "domain": "AI",
    "title": "【从0到1学Vibe Coding ①】AI Agent怎么用才高效？26分钟讲透核心高频操作",
    "url": "http://www.bilibili.com/video/av117812597170113",
    "source": "oil欧呦",
    "platform": "bilibili",
    "points": 5769,
    "published_at": "2026-12-19T11:01:30+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1QTywzHEXp",
    "domain": "AI",
    "title": "【吊打付费】绝对是B站讲的最细的Claude Code保姆级教程，从安装配置到企业级实战全流程，2027最新版，包含所有干货！七天就能从小白到大神！",
    "url": "http://www.bilibili.com/video/av117771744647871",
    "source": "Agent-智能体开发",
    "platform": "bilibili",
    "points": 5054,
    "published_at": "2026-12-12T05:47:15+00:00",
    "summary": "【吊打付费】绝对是B站讲的最细的Claude Code保姆级教程，从安装配置到企业级实战全流程，2027最新版，包含所有干货！七天就能从小白到大神！"
  },
  {
    "id": "bvid:BV16cC1zHE9o",
    "domain": "AI",
    "title": "Claude新版暴增49项检测：三端差异",
    "url": "http://www.bilibili.com/video/av117777683779848",
    "source": "LinXunFeng",
    "platform": "bilibili",
    "points": 4522,
    "published_at": "2026-12-13T06:54:40+00:00",
    "summary": "12 月 12 日，Anthropic 推送 Android 端 Claude v1.261210.19（versionCode: 26121019）。Google Play 日志只写着常规修复，但对比三天前的 v1.261207.19，客户端检测信号从 149 项涨到 198 项，单版本暴增 49 项（48 个系统接口 + 1 项新权限）。\n\n这次更新的全部动作及三端差异：\n\n1️⃣ 网络与代理"
  },
  {
    "id": "bvid:BV1HMpM6JEFu",
    "domain": "AI",
    "title": "Cursor深度解析：资深工程师如何用Cursor实现10倍效率",
    "url": "http://www.bilibili.com/video/av117398569026478",
    "source": "莉雅水嘟嘟",
    "platform": "bilibili",
    "points": 4273,
    "published_at": "2026-10-07T08:09:27+00:00",
    "summary": "https://www.youtube.com/watch?v=CZUtIIK4fdw\n本期深度解析 Cursor：把 Cursor 里的 AI 想象成刚加入团队的天才工程师——它懂各种语言和框架，但不了解你的代码库、约定和目录结构。关键在于快速给它补齐上下文。\n\n视频将讲解 Cursor 的心智模型、Tab / Command K / Chat 三层 AI 参与方式，以及资深工程师如何借此大幅提"
  },
  {
    "id": "bvid:BV1YCCjzFE81",
    "domain": "AI",
    "title": "Cursor正式改名Grok Build，IDE时代结束。",
    "url": "http://www.bilibili.com/video/av117761510481285",
    "source": "王二讲Agent",
    "platform": "bilibili",
    "points": 3862,
    "published_at": "2026-12-10T10:23:21+00:00",
    "summary": "桌面端现在叫 Grok Build Desktop，终端版叫 Grok Build TUI。我只能说，AI 时代，一切都来得快，去得也快。"
  },
  {
    "id": "hn:51080837",
    "domain": "AI",
    "title": "Anthropic engineer confirms putting a trojan in Claude Desktop",
    "url": "https://twitter.com/addyosmani/status/2137276318526148657",
    "source": "stefan_",
    "platform": "hackernews",
    "points": 3012,
    "published_at": "2026-12-28T02:32:15+00:00",
    "summary": ""
  },
  {
    "id": "hn:50965083",
    "domain": "AI",
    "title": "Anthropic is becoming one of the greatest threats to scientific freedom",
    "url": "https://twitter.com/mark_k/status/2134189805395120497",
    "source": "fauigerzigerk",
    "platform": "hackernews",
    "points": 2951,
    "published_at": "2026-12-19T14:06:24+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1Q4kazAE8i",
    "domain": "AI",
    "title": "【cursor】2026年最新版免费永久使用cursor使用教程，程序员编程必备，史上最强AI编程工具(附安装包)",
    "url": "http://www.bilibili.com/video/av117731999421870",
    "source": "一月还会远吗",
    "platform": "bilibili",
    "points": 2857,
    "published_at": "2026-12-05T05:20:05+00:00",
    "summary": ""
  },
  {
    "id": "hn:51086611",
    "domain": "AI",
    "title": "Anthropic is stealing researchers' work and banning their accounts?",
    "url": "https://twitter.com/centendwiz/status/2137249654743941211",
    "source": "helsinkiandrew",
    "platform": "hackernews",
    "points": 1987,
    "published_at": "2026-12-28T12:36:17+00:00",
    "summary": ""
  },
  {
    "id": "hn:50968353",
    "domain": "AI",
    "title": "Tell HN: Opus 5.5 refuses to work on any “biology-adjacent” code",
    "url": "https://news.ycombinator.com/item?id=50968353",
    "source": "f6v",
    "platform": "hackernews",
    "points": 1894,
    "published_at": "2026-12-19T18:29:30+00:00",
    "summary": ""
  },
  {
    "id": "hn:51002442",
    "domain": "AI",
    "title": "Claude won't finish an XSS audit on my own website without “Defense Access”",
    "url": "https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27",
    "source": "hoodied",
    "platform": "hackernews",
    "points": 1777,
    "published_at": "2026-12-22T06:05:14+00:00",
    "summary": ""
  },
  {
    "id": "hn:50983207",
    "domain": "AI",
    "title": "Goodbye, Anthropic",
    "url": "https://verne.sh/goodbye-anthropic/",
    "source": "v_e_r_n_e",
    "platform": "hackernews",
    "points": 1797,
    "published_at": "2026-12-20T23:50:36+00:00",
    "summary": ""
  },
  {
    "id": "hn:51019938",
    "domain": "AI",
    "title": "Tell HN: Claude is stopping my everything",
    "url": "https://news.ycombinator.com/item?id=51019938",
    "source": "cik",
    "platform": "hackernews",
    "points": 1651,
    "published_at": "2026-12-23T08:07:08+00:00",
    "summary": ""
  },
  {
    "id": "hn:50976255",
    "domain": "AI",
    "title": "Block Anthropic traffic from your websites",
    "url": "https://github.com/LEXUGE/robotic",
    "source": "ashbreaker",
    "platform": "hackernews",
    "points": 1663,
    "published_at": "2026-12-20T12:37:23+00:00",
    "summary": ""
  },
  {
    "id": "hn:51036170",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang says Nvidia will now be a frontier AI model company",
    "url": "https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda",
    "source": "theanonymousone",
    "platform": "hackernews",
    "points": 1287,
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
    "points": 435,
    "published_at": "2026-12-27T13:29:24+00:00",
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
    "id": "rss:https://www.tomshardware.com/3d-printing/us-navy-highlights-benefits-of-shipboard-3d-printing-for-mission-readiness-onboard-workshops-can-make-critical-parts-in-hours-avoiding-weeks-long-waits-for-traditional-logistics-supply-chains",
    "domain": "AI 算力 / 半导体",
    "title": "US Navy highlights benefits of shipboard 3D printing for mission readiness — onboard workshops can make critical parts in hours, avoiding weeks-long waits for traditional logistics supply chains",
    "url": "https://www.tomshardware.com/3d-printing/us-navy-highlights-benefits-of-shipboard-3d-printing-for-mission-readiness-onboard-workshops-can-make-critical-parts-in-hours-avoiding-weeks-long-waits-for-traditional-logistics-supply-chains",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T20:30:49+00:00",
    "summary": "The high seas aren't the first place you might expect to find a 3D printer, but the US Navy is highlighting how it's deploying the technology to cut down wait times for key parts from weeks to hours."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-powered-traffic-lights-cause-gridlock-in-montreal-suburb-during-holiday-shopping-rush-city-officials-claim-traffic-volume-overwhelmed-system-undergoing-pilot-program",
    "domain": "AI 算力 / 半导体",
    "title": "AI-powered traffic lights cause gridlock in Montréal suburb during holiday shopping rush — city officials claim traffic volume overwhelmed system undergoing pilot program",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-powered-traffic-lights-cause-gridlock-in-montreal-suburb-during-holiday-shopping-rush-city-officials-claim-traffic-volume-overwhelmed-system-undergoing-pilot-program",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T20:00:00+00:00",
    "summary": "An AI-powered traffic light control system caused a traffic jam at a busy intersection in a Montréal suburb during the holiday rush. Saint-Jérôme city officials attribute the failure to unexpected tra"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/donald-trump-says-he-wont-sign-or-veto-new-ai-chip-restrictions-on-china-but-its-set-to-become-law-anyway-bundled-ai-legislation-will-pass-in-2027-with-veto-proof-majority",
    "domain": "AI 算力 / 半导体",
    "title": "Donald Trump says he won’t sign or veto new AI chip restrictions on China, but it’s set to become law anyway",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/donald-trump-says-he-wont-sign-or-veto-new-ai-chip-restrictions-on-china-but-its-set-to-become-law-anyway-bundled-ai-legislation-will-pass-in-2027-with-veto-proof-majority",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T18:38:36+00:00",
    "summary": "AI Overwatch Act, the Chip Security Act, and the MATCH Act set to become laws even without Trump's approval."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/china-calls-for-international-cooperation-in-new-all-encompassing-ai-bill-draft-guardrails-have-been-in-development-since-2017",
    "domain": "AI 算力 / 半导体",
    "title": "China calls for ‘international cooperation’ in new all-encompassing 81-article law",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/china-calls-for-international-cooperation-in-new-all-encompassing-ai-bill-draft-guardrails-have-been-in-development-since-2017",
    "source": "Chandraveer Mathur",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T18:00:00+00:00",
    "summary": "China's top legislators set to review a sweeping AI law draft that hopes to unify existing rules, create an oversight body, and set tiered safety standards for domestic and foreign AI. The law is expe"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/big-tech/u-s-sanctioned-irish-kinahan-cartel-allegedly-bribed-senior-nvidia-employee-for-ai-chips-for-middle-eastern-supply-chain-report-cites-usd100-000-cash-payment-perks-and-fixer-photo",
    "domain": "AI 算力 / 半导体",
    "title": "U.S.-sanctioned Irish Kinahan cartel allegedly bribed senior Nvidia employee for AI chips for Middle Eastern supply chain",
    "url": "https://www.tomshardware.com/tech-industry/big-tech/u-s-sanctioned-irish-kinahan-cartel-allegedly-bribed-senior-nvidia-employee-for-ai-chips-for-middle-eastern-supply-chain-report-cites-usd100-000-cash-payment-perks-and-fixer-photo",
    "source": "Oliver Haslam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T17:35:00+00:00",
    "summary": "Nvidia's Middle Eastern supply chain may have been infiltrated by the Kinahan cartel amid claims that a senior employee has been bribed in exchange for the company's AI chips."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/us-removes-ban-from-chinas-premiere-memory-chip-maker-to-allow-more-dram-to-flow-to-federal-contractors-cxmt-removed-from-list-of-barred-chinese-military-companies",
    "domain": "AI 算力 / 半导体",
    "title": "US removes ban from China’s premiere memory chip maker to allow more DRAM to flow to federal contractors",
    "url": "https://www.tomshardware.com/pc-components/dram/us-removes-ban-from-chinas-premiere-memory-chip-maker-to-allow-more-dram-to-flow-to-federal-contractors-cxmt-removed-from-list-of-barred-chinese-military-companies",
    "source": "Sayem Ahmed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T17:15:00+00:00",
    "summary": "The U.S. Department of Defense issued a notice removing Chinese memory maker ChangXin Memory Technologies, or CXMT, from a list of Chinese military companies."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/motherboards/asrock-shows-off-new-intel-z990-motherboards-other-pc-components-ahead-of-ces-2027-next-gen-boards-520hz-triple-mode-gaming-monitor-3-000w-supply-and-more-teased-before-the-show-opens",
    "domain": "AI 算力 / 半导体",
    "title": "ASRock shows off new Intel Z990 motherboards, other PC components ahead of CES 2027",
    "url": "https://www.tomshardware.com/pc-components/motherboards/asrock-shows-off-new-intel-z990-motherboards-other-pc-components-ahead-of-ces-2027-next-gen-boards-520hz-triple-mode-gaming-monitor-3-000w-supply-and-more-teased-before-the-show-opens",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T16:50:00+00:00",
    "summary": "ASRock's sneak peek gives us a lot to look forward to at CES 2027. From new Z990 boards with M.2 sockets above the PCIe slot to massive 3,000W power supplies, new monitors, and AIOs, we'll be busy at "
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-engineer-says-claude-should-be-allowed-to-kill-in-some-circumstances-compares-lethal-ai-autonomy-to-police-military-and-congressionally-authorized-acts-of-war",
    "domain": "AI 算力 / 半导体",
    "title": "Anthropic engineer says Claude 'should be allowed to kill in some circumstances'",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-engineer-says-claude-should-be-allowed-to-kill-in-some-circumstances-compares-lethal-ai-autonomy-to-police-military-and-congressionally-authorized-acts-of-war",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T16:27:53+00:00",
    "summary": "In a now-deleted X post, Anthropic engineer Michael Graczyk said that Claude \"should be allowed to kill in some circumstances,\" with guardrails similar to those employed for police, the military, or g"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/power-supplies/cooler-master-mwe-gold-1000-v4-power-supply-review",
    "domain": "AI 算力 / 半导体",
    "title": "Cooler Master MWE Gold 1000 V4 power supply review: Platinum certified, accurately priced",
    "url": "https://www.tomshardware.com/pc-components/power-supplies/cooler-master-mwe-gold-1000-v4-power-supply-review",
    "source": "E. Fylladitakis",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T16:00:00+00:00",
    "summary": "Cooler Master scales its fourth-generation MWE Gold up to 1000W, keeping GPU Shield and the compact 140 mm chassis while adding Cybenetics Platinum certification at a sensible price."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/nintendo/unreleased-nintendo-switch-2-homebrew-said-to-put-pc-games-on-the-console-ounce86-runs-linux-with-windows-and-x86-translation-layers-to-play-various-3d-titles-smoothly",
    "domain": "AI 算力 / 半导体",
    "title": "Unreleased Nintendo Switch 2 homebrew said to put PC games on the console",
    "url": "https://www.tomshardware.com/video-games/nintendo/unreleased-nintendo-switch-2-homebrew-said-to-put-pc-games-on-the-console-ounce86-runs-linux-with-windows-and-x86-translation-layers-to-play-various-3d-titles-smoothly",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T15:35:12+00:00",
    "summary": "Ounce86 is an upcoming homebrew for the Switch 2, making PC games playable using Linux and Windows compatibility layers."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/seagate-replaces-customers-limited-edition-cyberpunk-2077-ssd-after-online-backlash-but-the-original-usd1-000-drive-was-destroyed-along-with-all-data",
    "domain": "AI 算力 / 半导体",
    "title": "Seagate replaces rare $1,000 Cyberpunk 2077 SSD after YouTube backlash",
    "url": "https://www.tomshardware.com/pc-components/ssds/seagate-replaces-customers-limited-edition-cyberpunk-2077-ssd-after-online-backlash-but-the-original-usd1-000-drive-was-destroyed-along-with-all-data",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T15:29:41+00:00",
    "summary": "YouTuber details a difficult warranty process that turned around when the case blew up online."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse",
    "domain": "AI 算力 / 半导体",
    "title": "Anthropic disables hidden Claude Desktop device-inspection test following 'spyware' accusations",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T15:05:00+00:00",
    "summary": "Anthropic has disabled Umber Finch, a hidden telemetry component bundled in Claude Desktop that could generate a 136-field report covering hardware identifiers, TPM and Secure Boot status, proxy and p"
  },
  {
    "id": "rss:https://www.tomshardware.com/software/linux/early-linux-7-5-benchmarks-deliver-up-to-35-percent-gains-on-amd-strix-halo-synthetic-system-workloads-lead-while-lighter-games-see-a-3-percent-bump",
    "domain": "AI 算力 / 半导体",
    "title": "Early Linux 7.5 benchmarks deliver up to 35% gains on AMD Strix Halo",
    "url": "https://www.tomshardware.com/software/linux/early-linux-7-5-benchmarks-deliver-up-to-35-percent-gains-on-amd-strix-halo-synthetic-system-workloads-lead-while-lighter-games-see-a-3-percent-bump",
    "source": "Zak Killian",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T14:50:00+00:00",
    "summary": "Real application gains will be smaller, but performance boosts from software upgrades are always welcome, no matter what."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/huaweis-patent-suggests-a-sanctions-swerving-path-to-1-4nm-class-chip-interconnects-without-euv-even-dry-duv-scanners-could-theoretically-do-the-job-though-overlay-limits-and-yields-loom-large",
    "domain": "AI 算力 / 半导体",
    "title": "Huawei's patent suggests a sanctions-swerving path to 1.4nm-class chip interconnects without EUV",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/huaweis-patent-suggests-a-sanctions-swerving-path-to-1-4nm-class-chip-interconnects-without-euv-even-dry-duv-scanners-could-theoretically-do-the-job-though-overlay-limits-and-yields-loom-large",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T14:30:00+00:00",
    "summary": "Huawei could use 6X multipatterning and immersion DUV scanners to develop 1.4nm-class-like nodes without EUV lithography. Could do the same with dry ArF scanners, says analyst."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cpus/early-uk-listings-peg-intels-144mb-cache-nova-lake-bfc-cpus-at-usd500-to-usd713-core-ultra-9-4970k-and-core-ultra-7-4870k-hint-at-higher-prices",
    "domain": "AI 算力 / 半导体",
    "title": "Early UK listings peg Intel's 144MB cache Nova Lake BFC CPUs at $500 to $713",
    "url": "https://www.tomshardware.com/pc-components/cpus/early-uk-listings-peg-intels-144mb-cache-nova-lake-bfc-cpus-at-usd500-to-usd713-core-ultra-9-4970k-and-core-ultra-7-4870k-hint-at-higher-prices",
    "source": "Oliver Haslam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T14:10:00+00:00",
    "summary": "A British retailer has shared pricing for the new Intel Nova Lake BFC chips, but there are still question marks over accuracy and availability."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ryzen-7-5800x3d-budget-gaming-combo-shaves-usd65-off-with-32gb-ram-asus-tuf-gaming-motherboard-from-newegg-just-usd643-buys-your-way-into-a-solid-foundation-for-an-am4-pc",
    "domain": "AI 算力 / 半导体",
    "title": "Ryzen 7 5800X3D budget gaming combo shaves $65 off, with 32GB RAM, Asus TUF Gaming motherboard from Newegg — just $643 buys your way into a solid foundation for an AM4 PC",
    "url": "https://www.tomshardware.com/pc-components/ryzen-7-5800x3d-budget-gaming-combo-shaves-usd65-off-with-32gb-ram-asus-tuf-gaming-motherboard-from-newegg-just-usd643-buys-your-way-into-a-solid-foundation-for-an-am4-pc",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T13:56:16+00:00",
    "summary": "Looking to build on the AM4 platform? This $643 Ryzen 7 5800X3D, DDR4 RAM and Asus motherboard combo is on discount and a great way to get started without emptying your wallet."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/nvidia-ai-chips-set-to-account-for-up-to-9-percent-of-all-total-euv-capacity-by-q2-2027-with-more-than-half-dedicated-to-memory-production-report-claims-hbm-production-comes-into-focus-as-ai-demand-continues-to-swell",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia’s AI chips now use more EUV capacity for memory than for GPU dies, by one estimate",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/nvidia-ai-chips-set-to-account-for-up-to-9-percent-of-all-total-euv-capacity-by-q2-2027-with-more-than-half-dedicated-to-memory-production-report-claims-hbm-production-comes-into-focus-as-ai-demand-continues-to-swell",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T13:50:00+00:00",
    "summary": "Epoch AI estimates that HBM accounts for about 58% of the EUV exposures behind Nvidia’s 2026 AI chips."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/big-tech/singapore-charges-former-nvidia-customer-megaspeed-over-usd162-million-ai-server-smuggling-conspiracy-embattled-firm-faces-fines-up-to-twice-the-alleged-fraud-proceeds",
    "domain": "AI 算力 / 半导体",
    "title": "Megaspeed, the embattled former Nvidia customer, charged by Singapore over claimed $162 million in AI server movements",
    "url": "https://www.tomshardware.com/tech-industry/big-tech/singapore-charges-former-nvidia-customer-megaspeed-over-usd162-million-ai-server-smuggling-conspiracy-embattled-firm-faces-fines-up-to-twice-the-alleged-fraud-proceeds",
    "source": "Oliver Haslam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T13:28:14+00:00",
    "summary": "Megaspeed, a former Nvidia customer, faced charges in Singapore over an alleged conspiracy to transfer 576 AI servers worth $161.84 million."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/sk-hynix-starts-hbm4e-mass-production-months-ahead-of-samsungs-reported-march-target-32gb-stacks-use-eight-dram-dies-instead-of-12-as-ai-chipmakers-chase-supply",
    "domain": "AI 算力 / 半导体",
    "title": "SK hynix starts HBM4E mass production months ahead of Samsung’s reported March target",
    "url": "https://www.tomshardware.com/pc-components/dram/sk-hynix-starts-hbm4e-mass-production-months-ahead-of-samsungs-reported-march-target-32gb-stacks-use-eight-dram-dies-instead-of-12-as-ai-chipmakers-chase-supply",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T13:10:00+00:00",
    "summary": "SK hynix has started mass production of its 8-high 32GB HBM4E memory for AI chips, ahead of Samsung’s reported March target."
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/samsung-preps-first-1-100-hz-qd-oled-panel-for-ces-2027-new-lineup-also-includes-5k-and-ultrawide-displays",
    "domain": "AI 算力 / 半导体",
    "title": "Samsung preps first 1,100 Hz QD-OLED panel for CES 2027",
    "url": "https://www.tomshardware.com/monitors/samsung-preps-first-1-100-hz-qd-oled-panel-for-ces-2027-new-lineup-also-includes-5k-and-ultrawide-displays",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T12:50:00+00:00",
    "summary": "The upcoming QD-OLED panel supports both 600Hz and 1,100Hz modes, while Samsung's expanded lineup also includes a 5K display and new anti-reflection technology for office monitors."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/taiwan-pulls-47-rooftop-satellite-antennas-over-china-missile-fears-stations-were-within-20-kilometers-of-about-70-military-bases",
    "domain": "AI 算力 / 半导体",
    "title": "Taiwan pulls 47 rooftop satellite antennas over China missile fears",
    "url": "https://www.tomshardware.com/tech-industry/taiwan-pulls-47-rooftop-satellite-antennas-over-china-missile-fears-stations-were-within-20-kilometers-of-about-70-military-bases",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T12:32:42+00:00",
    "summary": "Taiwan has removed all 47 GEODNET rooftop antennas over fears they could support China’s BeiDou satellite navigation system."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/manufacturing/mexicos-ai-server-exports-surpass-vehicles-for-the-first-time-as-us-shipments-surge-over-30-percent-exports-to-us-hit-record-highs-as-mexico-doubles-down-on-server-assembly",
    "domain": "AI 算力 / 半导体",
    "title": "Mexico's AI server exports surpass vehicles for the first time as US shipments surge over 30%",
    "url": "https://www.tomshardware.com/tech-industry/manufacturing/mexicos-ai-server-exports-surpass-vehicles-for-the-first-time-as-us-shipments-surge-over-30-percent-exports-to-us-hit-record-highs-as-mexico-doubles-down-on-server-assembly",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T12:30:00+00:00",
    "summary": "The capital city of Guadalajara in western Mexico is becoming a hot bed of foreign investment to build design and validation plants for companies like Intel, Micron, and more."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/us-data-center-permits-jumped-83-percent-to-2-080-in-2026-tracker-says-nearly-half-were-in-virginia-where-the-busiest-county-has-paused-votes-on-new-projects",
    "domain": "AI 算力 / 半导体",
    "title": "US data center permits jumped 83% to 2,080 in 2026, tracker says",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/us-data-center-permits-jumped-83-percent-to-2-080-in-2026-tracker-says-nearly-half-were-in-virginia-where-the-busiest-county-has-paused-votes-on-new-projects",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T12:24:33+00:00",
    "summary": "MLQ.ai counts 2,080 US data center permits in 2026, up 83% from 2025, with AWS leading named operators and Virginia leading states."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/windows/microsoft-says-no-ai-went-into-its-lifeless-windows-xp-bliss-homage-if-its-not-your-thing-thats-perfectly-fine-says-vp-of-design-of-recreated-bliss-wallpaper",
    "domain": "AI 算力 / 半导体",
    "title": "Microsoft says 'no AI' went into its 'lifeless' Windows XP Bliss homage",
    "url": "https://www.tomshardware.com/software/windows/microsoft-says-no-ai-went-into-its-lifeless-windows-xp-bliss-homage-if-its-not-your-thing-thats-perfectly-fine-says-vp-of-design-of-recreated-bliss-wallpaper",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T12:10:00+00:00",
    "summary": "Windows 11's recent homage to the iconic XP-era Bliss wallpaper wasn't generated with AI. Instead, it was created by a small, passionate team, says Microsoft's VP of Windows design."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/chinese-gpu-maker-moore-threads-teases-lushan-card-with-15x-gaming-gains-50x-more-ray-tracing-brings-up-to-64-gb-of-memory-multi-frame-generation-and-directx-12-ultimate",
    "domain": "AI 算力 / 半导体",
    "title": "Chinese GPU maker Moore Threads teases Lushan card with 15X gaming gains, 50X more ray tracing",
    "url": "https://www.tomshardware.com/pc-components/gpus/chinese-gpu-maker-moore-threads-teases-lushan-card-with-15x-gaming-gains-50x-more-ray-tracing-brings-up-to-64-gb-of-memory-multi-frame-generation-and-directx-12-ultimate",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T11:50:00+00:00",
    "summary": "Moore Threads is gearing up to introduce its Lushan graphics card based on the Huagang architecture."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/asus-quietly-scrubs-next-generation-graphics-cards-from-ces-2027-tease-january-5-rog-event-now-promises-innovative-gpu-and-power-solutions",
    "domain": "AI 算力 / 半导体",
    "title": "Asus quietly scrubs 'next-generation graphics cards' from CES 2027 tease",
    "url": "https://www.tomshardware.com/pc-components/gpus/asus-quietly-scrubs-next-generation-graphics-cards-from-ces-2027-tease-january-5-rog-event-now-promises-innovative-gpu-and-power-solutions",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T11:30:00+00:00",
    "summary": "Asus removes mention of 'next-generation graphics cards' from CES 2027 press release, suggesting that there will be nothing truly new at the trade show when it comes to graphics cards."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/portable-commodore-64-laptop-returns-with-genuine-40-year-old-hardware-new-portable-64-video-series-shows-the-process-of-gutting-and-modifying-c64-around-a-usb-power-bank",
    "domain": "AI 算力 / 半导体",
    "title": "Portable Commodore 64 \"laptop\" returns with genuine 40-year-old hardware",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/portable-commodore-64-laptop-returns-with-genuine-40-year-old-hardware-new-portable-64-video-series-shows-the-process-of-gutting-and-modifying-c64-around-a-usb-power-bank",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T11:00:00+00:00",
    "summary": "Industrial designer Kevin Noki is rebuilding his custom Portable 64 laptop around original Commodore 64 hardware instead of Raspberry Pi emulation. A new video series outlines the process, including m"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/trump-warns-new-chip-export-restrictions-could-spur-china-to-invade-taiwan-trigger-world-war-iii-says-taiwan-is-china-demands-emergency-meeting-with-congress",
    "domain": "AI 算力 / 半导体",
    "title": "Trump warns new chip export bands could spur China to invade Taiwan, trigger World War III",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/trump-warns-new-chip-export-restrictions-could-spur-china-to-invade-taiwan-trigger-world-war-iii-says-taiwan-is-china-demands-emergency-meeting-with-congress",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T23:20:28+00:00",
    "summary": "Trump believes that export restrictions on advanced processors not only stimulates China to gain semiconductor independence, but could spark World War III."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/msis-rtx-5070-gaming-laptop-gets-massive-usd900-price-cut-at-best-buy-grab-the-thin-and-light-cyborg-a15-ai-for-just-usd1-199",
    "domain": "AI 算力 / 半导体",
    "title": "MSI's RTX 5070 gaming laptop gets massive $900 price cut at Best Buy",
    "url": "https://www.tomshardware.com/pc-components/msis-rtx-5070-gaming-laptop-gets-massive-usd900-price-cut-at-best-buy-grab-the-thin-and-light-cyborg-a15-ai-for-just-usd1-199",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T18:25:00+00:00",
    "summary": "MSI's budget-friendly gaming laptop combines a 144 Hz Full HD display, Ryzen 7 processor, and Nvidia RTX 5070 graphics."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/applications/open-source-web-app-turns-pdfs-and-epubs-into-3d-books-you-can-leaf-through-in-a-browser-bookworm-supports-annotations-bookmarks-and-encrypted-multi-device-sync",
    "domain": "AI 算力 / 半导体",
    "title": "Open-source web app turns PDFs and EPUBs into 3D books you can leaf through in a browser",
    "url": "https://www.tomshardware.com/software/applications/open-source-web-app-turns-pdfs-and-epubs-into-3d-books-you-can-leaf-through-in-a-browser-bookworm-supports-annotations-bookmarks-and-encrypted-multi-device-sync",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T17:58:07+00:00",
    "summary": "Bookworm, an open-source browser-based app, turns PDFs, EPUBs, and more into 3D books with rich lighting and animations. It supports annotations, multi-device syncing, and works offline without an acc"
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
    "id": "hn:50517803",
    "domain": "AI 算力 / 半导体",
    "title": "Show HN: Coral – Open-source gateway where agents write their own tools",
    "url": "https://github.com/withcoral/coral",
    "source": "jcs",
    "platform": "hackernews",
    "points": 52,
    "published_at": "2026-11-16T14:14:51+00:00",
    "summary": ""
  },
  {
    "id": "hn:50986171",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Open Computer Agent (NOCA)",
    "url": "https://github.com/NVIDIA/NOCA",
    "source": "diginova",
    "platform": "hackernews",
    "points": 29,
    "published_at": "2026-12-21T05:32:57+00:00",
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
    "id": "hn:51012173",
    "domain": "大厂 AI 动态",
    "title": "Google got Gemini back to the frontier",
    "url": "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/",
    "source": "xnx",
    "platform": "hackernews",
    "points": 492,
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
    "points": 133,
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
    "id": "rss:https://www.theverge.com/gadgets/1062901/apple-watch-series-12-crunchyroll-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "The Apple Watch Series 12 is back to its best price ahead of the new year",
    "url": "https://www.theverge.com/gadgets/1062901/apple-watch-series-12-crunchyroll-deal-sale",
    "source": "Sheena Vasani",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T17:16:06+00:00",
    "summary": "If you didn’t get the Apple Watch you were hoping for this Christmas, you can still treat yourself to one for considerably less ahead of the new year. Right now, Amazon, Best Buy, and Target are once "
  },
  {
    "id": "rss:https://www.theverge.com/tech/1062898/springer-nature-outage-cyberattack",
    "domain": "大厂 AI 动态",
    "title": "Springer Nature’s websites have been offline for days after a cyberattack",
    "url": "https://www.theverge.com/tech/1062898/springer-nature-outage-cyberattack",
    "source": "Stevie Bonifield",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T15:46:39+00:00",
    "summary": "Nature, BioMed Central, and other websites from Springer Nature have been unavailable for three days after the publisher detected a cyberattack on December 24th, Bleeping Computer reports. Springer Na"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act",
    "domain": "大厂 AI 动态",
    "title": "Trump refuses to sign tougher AI export control bill — but will let it become law",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T15:13:10+00:00",
    "summary": "President Donald Trump says he won't sign an export control bill limiting China's access to advanced AI chips, but will allow it to become law, as reported earlier by CNBC. In a Truth Social post on S"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1062769/echo-show-16-review-amazon-alexa-plus-smart-display",
    "domain": "大厂 AI 动态",
    "title": "With the Echo Show 16, Amazon finally put a computer in my kitchen",
    "url": "https://www.theverge.com/tech/1062769/echo-show-16-review-amazon-alexa-plus-smart-display",
    "source": "Jennifer Pattison Tuohy",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T14:00:00+00:00",
    "summary": "Amazon's new Echo Show 16 shows just what you can do with a family computer in your kitchen. The newest smart display is better at helping keep my family organized, serving as a smart home control pan"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1062169/gmail-ai-inbox-meta-muse-chatgpt-dots-agents",
    "domain": "大厂 AI 动态",
    "title": "I’m ready to hand my inbox over to AI",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1062169/gmail-ai-inbox-meta-muse-chatgpt-dots-agents",
    "source": "Allison Johnson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T13:00:00+00:00",
    "summary": "I never want to look directly into my email inbox ever again. I delete the emails, then they come right back the next day. I unsubscribe from a list, and then somehow I'm signed right back up. Managin"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1062023/pangram-ai-writing-2026",
    "domain": "大厂 AI 动态",
    "title": "The year AI broke our faith in the written world",
    "url": "https://www.theverge.com/tech/1062023/pangram-ai-writing-2026",
    "source": "Gaby Del Valle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T12:30:00+00:00",
    "summary": "AI writing is everywhere: on fanfiction websites and the opinion pages of major newspapers, in small literary journals you've never heard of, and magazines you have. Publishers are pulling books whose"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1059189/google-pixel-tag-review",
    "domain": "大厂 AI 动态",
    "title": "The Pixel Tag is almost the best Android tracker around",
    "url": "https://www.theverge.com/tech/1059189/google-pixel-tag-review",
    "source": "Dominic Preston",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T12:00:00+00:00",
    "summary": "Google has always been late to smart trackers. It didn't launch its tracking network, now called Find Hub, until April 2024 - three years after Apple released the AirTag, and over a decade after the f"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1061012/ai-race-rush-openai-anthropic-win",
    "domain": "大厂 AI 动态",
    "title": "The AI race to where?",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1061012/ai-race-rush-openai-anthropic-win",
    "source": "Robert Hart",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T12:00:00+00:00",
    "summary": "Whatever it is we're trying to achieve with AI, it feels like we're not doing it fast enough. We hear so much about the great AI race - the wonderfully versatile excuse for everything from spending ex"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1059074/yoto-mini-4th-gen-kids-music-player-hands-on",
    "domain": "大厂 AI 动态",
    "title": "The latest Yoto Mini is my kid’s favorite (and only) gadget",
    "url": "https://www.theverge.com/tech/1059074/yoto-mini-4th-gen-kids-music-player-hands-on",
    "source": "Cameron Faulkner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T14:00:00+00:00",
    "summary": "The Yoto Mini is one of those devices I wanted to have an excuse to try before I had a kid. I mean, just look at it. Well, I now have an almost-three-year-old who loves music. My son has been spending"
  },
  {
    "id": "rss:https://www.theverge.com/policy/1060125/michael-dunne-car-wars-china-ev-tsunami-detroit",
    "domain": "大厂 AI 动态",
    "title": "How China’s EVs became an existential threat to the US",
    "url": "https://www.theverge.com/policy/1060125/michael-dunne-car-wars-china-ev-tsunami-detroit",
    "source": "Andrew J. Hawkins",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T12:00:00+00:00",
    "summary": "Few people have watched the global auto industry transform from as close range as Michael Dunne. The son of legendary Popular Mechanics car spy Jim Dunne, Michael grew up in Detroit driving his father"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/ais-gift-to-workers-in-2027-could-be-more-security-holes-to-patch/",
    "domain": "大厂 AI 动态",
    "title": "AI’s gift to workers in 2027 could be more security holes to patch",
    "url": "https://techcrunch.com/2026/12/28/ais-gift-to-workers-in-2027-could-be-more-security-holes-to-patch/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T22:30:28+00:00",
    "summary": "AI hasn't brought a job apocalypse yet, but it's squeezing junior programmers while creating construction work and, potentially, more demand for people to defend against cyber threats."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/openai-thinks-perplexity-could-help-put-a-speed-limit-on-ai-researchers-see-some-blind-spots/",
    "domain": "大厂 AI 动态",
    "title": "Can a word-guessing game keep AI under control?",
    "url": "https://techcrunch.com/2026/12/28/openai-thinks-perplexity-could-help-put-a-speed-limit-on-ai-researchers-see-some-blind-spots/",
    "source": "Aditya Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T21:27:00+00:00",
    "summary": "Perplexity offers a way to accurately measure the capabilities of frontier AI models — but it's not as simple as it sounds."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/megaspeed-now-faces-criminal-charges-in-singapore/",
    "domain": "大厂 AI 动态",
    "title": "Megaspeed now faces criminal charges in Singapore",
    "url": "https://techcrunch.com/2026/12/28/megaspeed-now-faces-criminal-charges-in-singapore/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T21:24:37+00:00",
    "summary": "Singapore has charged Megaspeed, the company tied to the Nvidia scandal, over the alleged illegal transfer of about $162 million in servers containing Nvidia chips. The case is separate from the U.S. "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/when-openai-ships-your-roadmap-5-lessons-for-ai-founders-in-2027/",
    "domain": "大厂 AI 动态",
    "title": "When OpenAI ships your roadmap: 5 lessons for AI founders in 2027",
    "url": "https://techcrunch.com/2026/12/28/when-openai-ships-your-roadmap-5-lessons-for-ai-founders-in-2027/",
    "source": "Rebecca Bellan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T20:33:01+00:00",
    "summary": "As OpenAI and Anthropic expand into new markets, a venture capitalist and two tech executives share five lessons for AI startup founders looking to stay competitive and succeed in 2027."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/talk-softly-and-carry-a-smart-ring-six-dictation-gadgets-for-the-new-year/",
    "domain": "大厂 AI 动态",
    "title": "Talk softly and carry a smart ring? Six dictation gadgets for the new year",
    "url": "https://techcrunch.com/2026/12/28/talk-softly-and-carry-a-smart-ring-six-dictation-gadgets-for-the-new-year/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T19:41:10+00:00",
    "summary": "Dictation gadgets are coming in different form factors, like rings, keypads, and earbuds."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/how-hinge-is-courting-an-ai-wary-gen-z/",
    "domain": "大厂 AI 动态",
    "title": "How Hinge is courting an AI-wary Gen Z",
    "url": "https://techcrunch.com/2026/12/28/how-hinge-is-courting-an-ai-wary-gen-z/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T19:08:14+00:00",
    "summary": "Hinge is still growing while the dating app business struggles, and CEO Jackie Jantos says that comes from focusing on what users want, which includes going easy on AI for a wary Gen Z, beefing up saf"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/the-16-top-e-commerce-retail-marketing-advertising-entertainment-and-media-startups-from-disrupt-startup-battlefield/",
    "domain": "大厂 AI 动态",
    "title": "The 16 top e-commerce, retail, marketing, advertising, entertainment, and media startups from Disrupt Startup Battlefield",
    "url": "https://techcrunch.com/2026/12/28/the-16-top-e-commerce-retail-marketing-advertising-entertainment-and-media-startups-from-disrupt-startup-battlefield/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T16:00:00+00:00",
    "summary": "Every year, TechCrunch’s Startup Battlefield pitch contest draws thousands of applicants. Here is the full list of the e-commerce, retail, ad, and entertainment Startup Battlefield 200 selectees, alon"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/the-20-top-cybersecurity-government-legal-and-regulatory-startups-from-disrupt-startup-battlefield/",
    "domain": "大厂 AI 动态",
    "title": "The 20 top cybersecurity, government, legal, and regulatory startups from Disrupt Startup Battlefield",
    "url": "https://techcrunch.com/2026/12/28/the-20-top-cybersecurity-government-legal-and-regulatory-startups-from-disrupt-startup-battlefield/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T15:00:00+00:00",
    "summary": "Every year, TechCrunch’s Startup Battlefield pitch contest draws thousands of applicants. Here is the full list of the cybersecurity, legal, and regulatory Startup Battlefield 200 selectees, along wit"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/energy-storage-had-a-big-2026-its-future-looks-even-brighter/",
    "domain": "大厂 AI 动态",
    "title": "Energy storage had a big 2026. Its future looks even brighter.",
    "url": "https://techcrunch.com/2026/12/28/energy-storage-had-a-big-2026-its-future-looks-even-brighter/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T14:04:00+00:00",
    "summary": "Lithium-ion batteries have rewritten the rules of the grid, but a fresh crop of energy-storage technologies could take the changes even further."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/27/trump-warns-republicans-that-chip-export-bill-would-make-attack-on-taiwan-inevitable/",
    "domain": "大厂 AI 动态",
    "title": "Trump warns Republicans that chip export bill would make attack on Taiwan ‘inevitable’",
    "url": "https://techcrunch.com/2026/12/27/trump-warns-republicans-that-chip-export-bill-would-make-attack-on-taiwan-inevitable/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T22:15:00+00:00",
    "summary": "A message sent on behalf of President Donald Trump reportedly warned congressional Republicans that new chip export controls “could end up, literally, in World War III.\""
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/27/apps-to-distract-you-from-the-endless-cycle-of-doomscrolling/",
    "domain": "大厂 AI 动态",
    "title": "Tired of doomscrolling? Try these apps instead",
    "url": "https://techcrunch.com/2026/12/27/apps-to-distract-you-from-the-endless-cycle-of-doomscrolling/",
    "source": "Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T22:00:00+00:00",
    "summary": "It's hard to break the cycle of doomscrolling, but there are plenty of apps that can help you spend more time on content that’s engaging and productive."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/27/elizabeth-holmes-has-a-new-legal-team/",
    "domain": "大厂 AI 动态",
    "title": "Elizabeth Holmes has a new legal team",
    "url": "https://techcrunch.com/2026/12/27/elizabeth-holmes-has-a-new-legal-team/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T20:46:37+00:00",
    "summary": "Elizabeth Holmes’ longtime law firm says it's withdrawing as the Theranos founder’s legal counsel."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/",
    "domain": "大厂 AI 动态",
    "title": "Google says it’s adding guardrails to prevent Gemini from weakening cryptography",
    "url": "https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T19:32:22+00:00",
    "summary": "It can be a fraught decision for tech companies to restrict AI model capabilities in the name of safety."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/27/vodafone-says-cyberattack-affected-limited-information-about-some-customers/",
    "domain": "大厂 AI 动态",
    "title": "Vodafone says cyberattack affected ‘limited information about some customers’",
    "url": "https://techcrunch.com/2026/12/27/vodafone-says-cyberattack-affected-limited-information-about-some-customers/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T17:18:49+00:00",
    "summary": "Fewer than 25,000 customers were affected, said Vodafone, which operates the largest mobile phone network in the United Kingdom."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/27/asia-pacific-ends-2026-on-high-cyber-alert/",
    "domain": "大厂 AI 动态",
    "title": "Asia-Pacific ends 2026 on high cyber alert",
    "url": "https://techcrunch.com/2026/12/27/asia-pacific-ends-2026-on-high-cyber-alert/",
    "source": "Kate Park",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T17:00:00+00:00",
    "summary": "Asia ends 2026 on high cyber alert as a suspected AI-assisted attack hits China’s payment sector and a string of data breaches puts millions of people’s personal information at risk across the region."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/27/the-21-top-consumer-edtech-and-social-impact-startups-from-disrupt-startup-battlefield/",
    "domain": "大厂 AI 动态",
    "title": "The 21 top consumer, edtech, and social impact startups from Disrupt Startup Battlefield",
    "url": "https://techcrunch.com/2026/12/27/the-21-top-consumer-edtech-and-social-impact-startups-from-disrupt-startup-battlefield/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T16:00:00+00:00",
    "summary": "Every year, TechCrunch’s Startup Battlefield pitch contest draws thousands of applicants. Here is the full list of the consumer, edtech, and social impact Startup Battlefield 200 selectees, along with"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/27/the-38-top-biotech-pharma-health-and-wellness-startups-from-disrupt-startup-battlefield/",
    "domain": "大厂 AI 动态",
    "title": "The 38 top biotech, pharma, health, and wellness startups from Disrupt Startup Battlefield",
    "url": "https://techcrunch.com/2026/12/27/the-38-top-biotech-pharma-health-and-wellness-startups-from-disrupt-startup-battlefield/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T15:00:00+00:00",
    "summary": "Every year, TechCrunch’s Startup Battlefield pitch contest draws thousands of applicants. Here is the full list of the biotech and wellness Startup Battlefield 200 selectees, along with a note on what"
  },
  {
    "id": "rss:https://arstechnica.com/science/2026/12/trumps-attempts-to-prop-up-coal-arent-working/",
    "domain": "大厂 AI 动态",
    "title": "Trump's attempts to prop up coal aren't working",
    "url": "https://arstechnica.com/science/2026/12/trumps-attempts-to-prop-up-coal-arent-working/",
    "source": "John Timmer",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T21:06:04+00:00",
    "summary": "Coal is down over 6% from a year ago, with wind and solar still expanding."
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
    "points": 135,
    "published_at": "2026-12-22T21:57:43+00:00",
    "summary": ""
  },
  {
    "id": "hn:51094527",
    "domain": "金融",
    "title": "Federal law enforcement is trying to unmask anonymous online critics of ICE",
    "url": "https://www.cnn.com/2026/12/28/politics/federal-law-enforcement-tries-to-unmask-ice-critics-social-media",
    "source": "1659447091",
    "platform": "hackernews",
    "points": 65,
    "published_at": "2026-12-28T21:22:32+00:00",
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
  }
]
```
