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

- 今日日期：`2026-12-08`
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
  "date": "2026-12-08",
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
    "points": 2202637,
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
    "points": 1691330,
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
    "points": 1541455,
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
    "points": 1529821,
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
    "points": 921465,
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
    "points": 772998,
    "published_at": "2026-05-15T12:35:03+00:00",
    "summary": "一口气带你认识 Cursor、Claude Code、Codex、GitHub Copilot、Windsurf、Trae、Kiro、Qoder、CodeBuddy 等 32 个主流的 AI 编程工具的实测表现，帮你快速找到最适合自己的。\n编程学习教程+实战项目+简历模板：codefather.cn\n开源 AI 编程教程：github.com/liyupi/ai-guide\n视频涵盖 Cursor"
  },
  {
    "id": "bvid:BV17sAte3Exh",
    "domain": "AI",
    "title": "AI做高质量PPT从写到讲的全流程拆解，一期给你讲透！【旁门左道PPT】",
    "url": "http://www.bilibili.com/video/av114039887759711",
    "source": "旁门左道PPT",
    "platform": "bilibili",
    "points": 676257,
    "published_at": "2025-02-21T04:08:12+00:00",
    "summary": "更新一期2025年最新的Ai做PPT-全流程实操教程！&lt;不是那种一键生成通用型PPT的--！&gt;这次我帮大家把做PPT从写到说的全流程拆解出来了，极致压榨各种Ai工具在各个环节使劲儿，去帮大家做出有内容有分析长得还可以的PPT，全程高能，记得码住再看~"
  },
  {
    "id": "bvid:BV1kr4h6fExw",
    "domain": "AI",
    "title": "DeepSeek 新出的 Super Agent 是什么？真有用么？",
    "url": "http://www.bilibili.com/video/av117564076202051",
    "source": "程序员鱼皮",
    "platform": "bilibili",
    "points": 610877,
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
    "points": 598866,
    "published_at": "2025-06-17T02:00:54+00:00",
    "summary": "【配套资料】关注公众号：尚硅谷教育，回复“大模型”免费获取\n【课程简介】从Cursor下载安装、账号配置（含 “无限续杯” 技巧）到三大核心功能拆解：智能Tab、指令交互 Chat、Ctrl+K 智能内联修改"
  },
  {
    "id": "bvid:BV1h3W76wEem",
    "domain": "AI",
    "title": "Claude(Code)桌面APP，保姆级全攻略，一期视频精通，顶级Agent软件长什么样？",
    "url": "http://www.bilibili.com/video/av117580048108571",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 508176,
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
    "points": 506356,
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
    "points": 443638,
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
    "points": 439338,
    "published_at": "2025-04-23T02:00:20+00:00",
    "summary": "【配套资料】关注公众号：尚硅谷教育，回复“大模型”免费获取\n【课程简介】对于程序员，MCP必知必学，Java+SpringAI / LangChain / LangChain4J+MCP，一旦掌握AI智能落地项目，会大大增加在就业市场的竞争力！"
  },
  {
    "id": "bvid:BV1qJs16WEJj",
    "domain": "AI",
    "title": "今天体验的人生副本是:沉迷vibe coding走火入魔的AI嘉豪",
    "url": "http://www.bilibili.com/video/av117635899524333",
    "source": "vibe睦头人",
    "platform": "bilibili",
    "points": 396040,
    "published_at": "2026-11-18T06:01:48+00:00",
    "summary": "ai生成，仅供娱乐，如有雷同，纯属巧合（（"
  },
  {
    "id": "bvid:BV1VC7g6vE9f",
    "domain": "AI",
    "title": "Vibe Coding是什么？从AI模型、Agent到工作流，彻底搞懂AI编程工具",
    "url": "http://www.bilibili.com/video/av116796937997854",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 386070,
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
    "points": 342081,
    "published_at": "2026-11-11T08:49:26+00:00",
    "summary": "Model: Fable5.2 Medium Total use: 30M tokens"
  },
  {
    "id": "bvid:BV1uronYREWR",
    "domain": "AI",
    "title": "MCP终极指南 - 从原理到实战，带你深入掌握MCP（基础篇）",
    "url": "http://www.bilibili.com/video/av114339210073708",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 340687,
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
    "points": 314056,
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
    "points": 248787,
    "published_at": "2026-06-02T05:57:01+00:00",
    "summary": "【2026最新版】这绝对是B站讲的最好的Cursor全流程实战教程， 全程干货无废话，学完即就业！\n视频教程 附 所需源码 文档 软件"
  },
  {
    "id": "bvid:BV1vF1Mz5Ebm",
    "domain": "AI",
    "title": "当我vibe coding",
    "url": "http://www.bilibili.com/video/av117693243988133",
    "source": "程序员牛牛学长",
    "platform": "bilibili",
    "points": 247741,
    "published_at": "2026-12-03T10:55:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1TTR8BaEnL",
    "domain": "AI",
    "title": "Claude Code 零基础终极教程：安装、换模型、插件、Hooks、Skills、Subagents、实战项目一次讲透！",
    "url": "http://www.bilibili.com/video/av116529475622752",
    "source": "木子不写代码",
    "platform": "bilibili",
    "points": 222089,
    "published_at": "2026-05-07T08:00:00+00:00",
    "summary": "这是你能看到的最完整的 Claude Code 零基础系统教程。\n\n\n我们将深度拆解：\n\n1️⃣ 基础入门：安装、第三方模型接入、权限系统。\n\n2️⃣ 核心进阶：Tools、Hooks、Skills、Subagents 及自动化流程。\n\n3️⃣ 项目实战：从零构建一个真实可用的 AI 网页 App。\n\n\n视频跟到最后，你不只是学会写代码，而是掌握 AI 智能体的工作逻辑。我是木子，只提供 AI 时"
  },
  {
    "id": "bvid:BV13R5EzbE6E",
    "domain": "AI",
    "title": "火遍全网的MCP是什么？怎么用？如何自己开发一个MCP服务？一个视频带你入门！",
    "url": "http://www.bilibili.com/video/av114358956854079",
    "source": "玄离199",
    "platform": "bilibili",
    "points": 188666,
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
    "points": 162696,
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
    "points": 158180,
    "published_at": "2026-01-11T08:58:44+00:00",
    "summary": "如何在vs code中使用AI进行开发，推荐了国产AI编程助手，包括安装扩展、注册登录、选择模型、生成代码和微调代码等步骤。同时，强调AI编程还有很多复杂方面，欢迎在评论区留言。"
  },
  {
    "id": "bvid:BV1Qcg6zgEhU",
    "domain": "AI",
    "title": "【AI Agent实战】从零开始教你搭建Agent智能体，小白也能学会的保姆级教程！让你少走99%弯路！",
    "url": "http://www.bilibili.com/video/av114771105945944",
    "source": "讲AI的小坛",
    "platform": "bilibili",
    "points": 132335,
    "published_at": "2025-06-30T07:26:07+00:00",
    "summary": "【AI Agent实战】从零开始的智能体搭建，小白也能学会的保姆级教程！让你少走99%弯路，最简单易懂的大模型教程"
  },
  {
    "id": "bvid:BV1K6YM69ESq",
    "domain": "AI",
    "title": "AI+网络安全实战：从Agent入门到AI智能体挖漏洞教程！网络安全|信息安全|黑客技术|渗透测试|SRC漏洞挖掘|AI审计|HVV护网行动|靶场练习-码士集团",
    "url": "http://www.bilibili.com/video/av117247037213495",
    "source": "马士兵老师",
    "platform": "bilibili",
    "points": 103492,
    "published_at": "2026-09-10T13:47:24+00:00",
    "summary": "这套课程围绕「AI+网络安全」展开，从AI智能体基础入门，到WorkBuddy、Trae等主流Agent工具的实际应用，再到API-Key接入、Skill使用等核心能力，逐步进入AI漏洞挖掘、代码审计、CTF题目分析等安全实战场景。同时结合SRC漏洞挖掘、HVV护网、安全竞赛以及网络安全就业方向，帮助你系统了解AI在网络安全学习、开发与实战中的应用方式。适合网络安全初学者、安全从业者以及希望利用A"
  },
  {
    "id": "bvid:BV1QuZAY2EW1",
    "domain": "AI",
    "title": "10 分钟！零基础彻底学会 Cursor AI 编程 | Cursor AI 编程｜Cursor 进阶技巧 | Cursor 开发小程序 | 小白 AI 编程",
    "url": "http://www.bilibili.com/video/av114246079809849",
    "source": "Geek4Fun",
    "platform": "bilibili",
    "points": 94440,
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
    "points": 83510,
    "published_at": "2026-10-02T09:25:00+00:00",
    "summary": "本套教程专门为零基础学员而制，全程干货无废话，喜欢的小伙伴记得点赞三连喔 ~"
  },
  {
    "id": "bvid:BV143wwz6E8F",
    "domain": "AI",
    "title": "Claude code科研使用展示与思路分享（提速就靠Ai）",
    "url": "http://www.bilibili.com/video/av116211882920985",
    "source": "科研推土机",
    "platform": "bilibili",
    "points": 77450,
    "published_at": "2026-03-11T18:12:00+00:00",
    "summary": "本期给大家带来的是Claude在Vscode的科研应用演示与我最近的一些心得使用心得，科研速度嘎嘎提升。论文复现画图、数据分析就靠Claude code。这个课程也是科研推土机「系统管理文献课程2.0」学员催我更新的内容，希望能帮助到大家～，这个视频重点讲两个事情：\n1️⃣ 资料获取，free不用怀疑，我是良心可言博主，，关注我(GZTSHNR)～\n2️⃣ 展示如何在VS code实操应用clau"
  },
  {
    "id": "bvid:BV1SqdeBnEvV",
    "domain": "AI",
    "title": "Cursor助手｜Cursor自定义模型API｜0门槛永久免费的cursor byok",
    "url": "http://www.bilibili.com/video/av116415373778266",
    "source": "leookun",
    "platform": "bilibili",
    "points": 51067,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV1bisw6XEUq",
    "domain": "AI",
    "title": "【全748集】目前B站最全最细的AI Agent零基础全套教程，2026最新版，包含所有干货！七天就能从小白到大神！少走99%的弯路！学完即就业，带你玩转AI！",
    "url": "http://www.bilibili.com/video/av117624625171065",
    "source": "Agent搭建",
    "platform": "bilibili",
    "points": 46192,
    "published_at": "2026-11-16T06:16:29+00:00",
    "summary": "【全748集】目前B站最全最细的AI Agent零基础全套教程，2026最新版，包含所有干货！七天就能从小白到大神！少走99%的弯路！学完即就业，带你玩转AI！"
  },
  {
    "id": "bvid:BV1thQPYfEYC",
    "domain": "AI",
    "title": "全流程演示Cursor + Blender MCP实现自动3D建模",
    "url": "http://www.bilibili.com/video/av114155835103525",
    "source": "Next蔡蔡",
    "platform": "bilibili",
    "points": 44890,
    "published_at": "2025-03-13T15:31:17+00:00",
    "summary": "自动3D建模这个例子，是不是让大家一下子就看懂MCP的用途了。\n.\n后面会实测更多Cursor+MCP的更多玩法，欢迎继续围观\n.\n欢迎加入我的知识星球，有问必答：https://t.zsxq.com/fD4Fb\n.\nblender mcp项目：https://github.com/ahujasid/blender-mcp/tree/main"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 42756,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1XiD5BQEAj",
    "domain": "AI",
    "title": "Claude Code 接入微信、一行命令把Claude Code装进微信、保姆级教程、微信支持Claude Code（cc-connect）远程开发",
    "url": "http://www.bilibili.com/video/av116350093694897",
    "source": "下班学AI",
    "platform": "bilibili",
    "points": 41858,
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
    "points": 36452,
    "published_at": "2026-09-28T15:30:36+00:00",
    "summary": "详细的agent部署介绍：https://pan.quark.cn/s/3846914c6da7\n欢迎来到ai的世界！！\n有疑问欢迎私信。"
  },
  {
    "id": "bvid:BV1k73y6fEDx",
    "domain": "AI",
    "title": "【ClaudeCode】这绝对是b站讲的最好的Claude Code保姆级全套教程，2026最新版，包含所有干货！七天就能从小白到大神！学完即就业，玩转AI技术",
    "url": "http://www.bilibili.com/video/av117001821488596",
    "source": "爬虫逆向",
    "platform": "bilibili",
    "points": 35406,
    "published_at": "2026-07-29T07:25:00+00:00",
    "summary": "Claude Code保姆级全套教程（软件+文档）\n如果视频对你有用的话请 一键三连【长按点赞】支持一下UP哦，拜托，这对我真的很重要！"
  },
  {
    "id": "bvid:BV1CV1szzEV4",
    "domain": "AI",
    "title": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！",
    "url": "http://www.bilibili.com/video/av117686885424495",
    "source": "Agent全栈开发-",
    "platform": "bilibili",
    "points": 32603,
    "published_at": "2026-11-27T06:07:05+00:00",
    "summary": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！"
  },
  {
    "id": "bvid:BV1utE4z9EML",
    "domain": "AI",
    "title": "自己开发 MCP 服务器，本地大模型调用 MCP",
    "url": "http://www.bilibili.com/video/av114517669314664",
    "source": "新建文件夹X",
    "platform": "bilibili",
    "points": 31454,
    "published_at": "2025-05-16T13:11:38+00:00",
    "summary": "完全本地，本地 MCP、本地大语言模型。使用 FastMCP 开发 MCP 服务器、客户端，并使用大语言模型调用 MCP 服务器工具。\n代码：https://github.com/IronSpiderMan/MachineLearningPractice/tree/main/llm_techs/mcp"
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30051,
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
    "points": 29102,
    "published_at": "2025-01-25T09:40:12+00:00",
    "summary": "今天第19课分享如何用Cursor开发安卓APP。\n.\n开发安卓APP和开发iOS APP在整体流程上其实差不多，区别主要在于技术栈、开发工具，以及上架应用商店所需材料的不同，所以这期视频更多放在两者的差别上，共同点没有赘述太多。"
  },
  {
    "id": "bvid:BV1wMsF6NEX9",
    "domain": "AI",
    "title": "【吴恩达】全159集（完整版）耗时一个月整理的Vibe Coding课程，从入门到进阶，详细讲解，通俗易懂，适合所有零基础新人小白学习，学完即可就业！！！",
    "url": "http://www.bilibili.com/video/av117624105147913",
    "source": "吴恩达Agentic",
    "platform": "bilibili",
    "points": 26559,
    "published_at": "2026-11-16T03:57:37+00:00",
    "summary": "视频来源：DeepLearning.AI\n本课程我们将学习到：\n解决 AI 写代码无规范、项目混乱、新旧代码无法兼容、迭代失控等痛点，完整演示一套标准化 AI 软件开发流水线：从环境初始化、项目章程、功能规范编写，到 AI 自动编码、自动化校验、多轮需求迭代、MVP 交付，最后讲解遗留项目改造、自定义工作流、可替换编码 Agent 底层设计，全程带完整项目实操。"
  },
  {
    "id": "bvid:BV1VqHM6iEXn",
    "domain": "AI",
    "title": "从零实现自己的agent第十一期：多agent协作",
    "url": "http://www.bilibili.com/video/av117496514418485",
    "source": "小单说AI",
    "platform": "bilibili",
    "points": 25637,
    "published_at": "2026-10-25T02:00:00+00:00",
    "summary": "源码地址放这里了：\n📦 教学仓库：https:// github.com/TheSyart/claude-agent-examples\n⚔️ 实战项目：https://github.com/TheSyart/emperor-agent\n我会持续更新 Agent 教学与实战内容。\n觉得有用的话，帮忙点个 Star ⭐\n谢谢大家支持。"
  },
  {
    "id": "bvid:BV1njtUeeE56",
    "domain": "AI",
    "title": "Unity + Cursor AI编程，让AI帮你写代码",
    "url": "http://www.bilibili.com/video/av113179434683184",
    "source": "Cool灬浩",
    "platform": "bilibili",
    "points": 22890,
    "published_at": "2024-09-22T05:02:40+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1Ac8J6uE8E",
    "domain": "AI",
    "title": "把 Agent 连上本地 ComfyUI！：让 Agent 帮你把 ComfyUI 自动玩明白！",
    "url": "http://www.bilibili.com/video/av117120721489651",
    "source": "Buk-M",
    "platform": "bilibili",
    "points": 20674,
    "published_at": "2026-08-19T06:23:58+00:00",
    "summary": "Comfy MCP 本地版正式发布，完全开源！\n\n把 Claude / Codex / Cursor 等任意 Agent 连上你的本地 ComfyUI：\n✅ 用自然语言构建、编辑、运行工作流\n✅ Agent 自动检测 GPU 显存\n✅ 自动下载模型、自动配置工作流\n✅ 全程本地运行，数据不出门\n\n安装只需三样：独显电脑 + ComfyUI + MCP 客户端\n新手也能轻松上手 ⚡\n\n文档：docs"
  },
  {
    "id": "bvid:BV1xh3C6cEGv",
    "domain": "AI",
    "title": "两周完成一篇SCI论文，用claude code帮你干",
    "url": "http://www.bilibili.com/video/av117002408559933",
    "source": "博士大师兄木水",
    "platform": "bilibili",
    "points": 17881,
    "published_at": "2026-07-29T08:53:04+00:00",
    "summary": "大师兄八股文SCI速成模板已制作成skill，手把手带你实现一键生成SCI论文初稿"
  },
  {
    "id": "bvid:BV1Yhb66LEaF",
    "domain": "AI",
    "title": "3分钟，教你什么是vibe coding",
    "url": "http://www.bilibili.com/video/av117115000524101",
    "source": "开pro",
    "platform": "bilibili",
    "points": 16845,
    "published_at": "2026-08-18T06:12:25+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1Cnbv62EQB",
    "domain": "AI",
    "title": "如何搭建自己的AI投研系统？从0到1，一步不漏，投资股票必学！",
    "url": "http://www.bilibili.com/video/av117110000846770",
    "source": "HOLDLE-大苏",
    "platform": "bilibili",
    "points": 16314,
    "published_at": "2026-08-17T11:40:00+00:00",
    "summary": "课程附件：https://www.holdle.com/articles/7\nHOLDLE网站：https://www.holdle.com/\n\n👇 先说明白，这期是干什么的：\n\n这期视频，我把自己的 AI 投研系统从头到尾完整搭了一遍：建库 → 喂资料 → 知识拆解 → 建投资体系 → 训练 → 做成 skill → 一句话召唤，一步不漏，你能照着做。\n\n我只演示工程，判断靠方法——AI 之所以"
  },
  {
    "id": "bvid:BV1yyQEBdEkm",
    "domain": "AI",
    "title": "【2026B站最全】Claude Code+软件测试实操教程!看完我直接删了收藏夹所有测试教程,从账号注册到Plan驱动测试项目,小白3天上手！",
    "url": "http://www.bilibili.com/video/av116408092525631",
    "source": "软件测试大神",
    "platform": "bilibili",
    "points": 15860,
    "published_at": "2026-04-15T09:55:02+00:00",
    "summary": "配套资料👉：https://b23.tv/qvhxmaQ\n包括:AI测试网站，几十个AI场景测试完整流程，skil文档，测试八股文，项目源码，测试用例模板，工具安装包，学习计划表，学习路线，100g测试新人资料包等等，资料百分百免费，放心领取~"
  },
  {
    "id": "bvid:BV1Zk7Z66EVn",
    "domain": "AI",
    "title": "MT管理器 APK MCP  详细使用教程",
    "url": "http://www.bilibili.com/video/av116689177938837",
    "source": "梦然Zz",
    "platform": "bilibili",
    "points": 14955,
    "published_at": "2026-06-04T01:15:11+00:00",
    "summary": "MT管理器 APK MCP  详细使用教程"
  },
  {
    "id": "bvid:BV1rCJdzFEQg",
    "domain": "AI",
    "title": "让AI帮你干活：WindowsMCP安装和使用！",
    "url": "http://www.bilibili.com/video/av115242814212549",
    "source": "磊哥AI实战",
    "platform": "bilibili",
    "points": 13958,
    "published_at": "2025-09-22T00:00:00+00:00",
    "summary": "AI 自动操作你的电脑，解放双手，提升工作效率。"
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
    "points": 757,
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
    "points": 570,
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
    "points": 216,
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
    "points": 157,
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
    "id": "hn:50797401",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia's \"secret agreement\" with Beijing, hidden from the US until last week",
    "url": "https://www.cbsnews.com/news/nvidia-secret-agreement-china-jensen-huang/",
    "source": "mfiguiere",
    "platform": "hackernews",
    "points": 47,
    "published_at": "2026-12-07T16:51:16+00:00",
    "summary": ""
  },
  {
    "id": "hn:50807583",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia legal chief distances himself from customer vetting over smuggling",
    "url": "https://www.ft.com/content/6be18d8a-aa05-40f9-9189-b0620d50e2af",
    "source": "gwu78",
    "platform": "hackernews",
    "points": 34,
    "published_at": "2026-12-08T12:56:20+00:00",
    "summary": ""
  },
  {
    "id": "hn:50792257",
    "domain": "AI 算力 / 半导体",
    "title": "The Nvidia Trainwreck",
    "url": "https://www.youtube.com/watch?v=e0gg-QU7tTo",
    "source": "Betelbuddy",
    "platform": "hackernews",
    "points": 34,
    "published_at": "2026-12-07T07:28:53+00:00",
    "summary": ""
  },
  {
    "id": "hn:50799927",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Board Sued by Investor for Rehiring Huang After Affairs",
    "url": "https://www.bloomberg.com/news/articles/2026-12-07/nvidia-board-sued-by-investor-for-rehiring-huang-after-affairs",
    "source": "rndsignals",
    "platform": "hackernews",
    "points": 17,
    "published_at": "2026-12-07T20:09:19+00:00",
    "summary": ""
  },
  {
    "id": "hn:50802465",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia's deal with Beijing regulators helped Chinese AI labs catch up",
    "url": "https://techcrunch.com/2026/12/07/nvidias-secret-deal-with-beijing-regulators-helped-chinese-ai-labs-catch-up/",
    "source": "blincoln",
    "platform": "hackernews",
    "points": 16,
    "published_at": "2026-12-08T00:01:26+00:00",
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
    "id": "hn:50798372",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia, OpenAI, Microsoft, Notion open letter about open-context",
    "url": "https://interoperable-context.org/letter",
    "source": "nichochar",
    "platform": "hackernews",
    "points": 14,
    "published_at": "2026-12-07T18:11:02+00:00",
    "summary": ""
  },
  {
    "id": "hn:50786479",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia's Brutal Week Shows Challenge of Containing Huang Crisis",
    "url": "https://www.bloomberg.com/news/articles/2026-12-05/nvidia-s-brutal-week-shows-challenge-of-containing-huang-crisis",
    "source": "gwu78",
    "platform": "hackernews",
    "points": 14,
    "published_at": "2026-12-06T18:55:13+00:00",
    "summary": ""
  },
  {
    "id": "hn:50787017",
    "domain": "AI 算力 / 半导体",
    "title": "At least 300 companies routed $108M in Nvidia GPUs to Russia",
    "url": "https://www.tomshardware.com/tech-industry/policy/at-least-300-companies-routed-usd108-million-in-nvidia-gpus-to-russia-despite-sanctions-chips-later-found-in-ai-drones-and-cruise-missiles-jetson-chips-discovered-in-wreckage",
    "source": "random3",
    "platform": "hackernews",
    "points": 13,
    "published_at": "2026-12-06T19:49:14+00:00",
    "summary": ""
  },
  {
    "id": "hn:50807710",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia lawyer contradicted Jensen Huang on Megaspeed sales",
    "url": "https://www.cnbc.com/2026/12/07/nvidia-tim-teter-congress-jensen-huang.html",
    "source": "Betelbuddy",
    "platform": "hackernews",
    "points": 13,
    "published_at": "2026-12-08T13:07:47+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.eetimes.com/quantum-computers-solve-weird-problems-can-industry-use-the-answers/",
    "domain": "AI 算力 / 半导体",
    "title": "Quantum Computers Solve Weird Problems. Can Industry Use the Answers?",
    "url": "https://www.eetimes.com/quantum-computers-solve-weird-problems-can-industry-use-the-answers/",
    "source": "Pat Brans",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T14:00:00+00:00",
    "summary": "South Holland researchers Vedran Dunjko and Matthias Möller are investigating what it takes to turn quantum algorithms into useful industrial applications. The post Quantum Computers Solve Weird Probl"
  },
  {
    "id": "rss:https://www.eetimes.com/the-demographics-of-data-center-accelerators/",
    "domain": "AI 算力 / 半导体",
    "title": "The Demographics of Data Center Accelerators",
    "url": "https://www.eetimes.com/the-demographics-of-data-center-accelerators/",
    "source": "Ron Honig",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T09:00:00+00:00",
    "summary": "How hardware longevity, architectural productivity, and secondary markets are reshaping semiconductor demand. The post The Demographics of Data Center Accelerators appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/efficient-dense-and-clean-power-for-ai-data-centers-adi-at-electronica-2026/",
    "domain": "AI 算力 / 半导体",
    "title": "Efficient, Dense, and Clean Power for AI Data Centers: ADI at electronica 2026",
    "url": "https://www.eetimes.com/efficient-dense-and-clean-power-for-ai-data-centers-adi-at-electronica-2026/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T20:30:22+00:00",
    "summary": "See how ADI tackles AI data center power limits with efficient, dense, low-noise Silent Switcher and µModule designs. The post Efficient, Dense, and Clean Power for AI Data Centers: ADI at electronica"
  },
  {
    "id": "rss:https://www.eetimes.com/silicon-100-20-ai-accelerator-startups-to-watch-in-2027/",
    "domain": "AI 算力 / 半导体",
    "title": "Silicon 100: 20 AI Accelerator Startups to Watch in 2027",
    "url": "https://www.eetimes.com/silicon-100-20-ai-accelerator-startups-to-watch-in-2027/",
    "source": "Sally Ward-Foxton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T19:00:00+00:00",
    "summary": "Explore EE Times’ Silicon 100 picks for 20 AI accelerator startups shaping data center and edge AI—download the report now. The post Silicon 100: 20 AI Accelerator Startups to Watch in 2027 appeared f"
  },
  {
    "id": "rss:https://www.eetimes.com/designing-pcbs-for-signal-and-power-integrity-a-practical-workflow-from-stackup-to-signoff/",
    "domain": "AI 算力 / 半导体",
    "title": "Designing PCBs for Signal and Power Integrity: A Practical Workflow from Stackup to Signoff",
    "url": "https://www.eetimes.com/designing-pcbs-for-signal-and-power-integrity-a-practical-workflow-from-stackup-to-signoff/",
    "source": "Cadence",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T15:00:00+00:00",
    "summary": "Signal and power integrity problems are expensive when they surface after fabrication, and they often trace back to setup errors, unenforced constraints, or analysis done too late. This design guide p"
  },
  {
    "id": "rss:https://www.eetimes.com/opto-triac-operation-and-design-guide/",
    "domain": "AI 算力 / 半导体",
    "title": "Opto-TRIAC Operation and Design Guide",
    "url": "https://www.eetimes.com/opto-triac-operation-and-design-guide/",
    "source": "Eleazar Falco",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T15:00:00+00:00",
    "summary": "Optocouplers using a photosensitive TRIAC as the output device are popularly known as ‘phototriacs’ or ‘opto-triacs’. They are commonly used as an isolated AC solid-state switch in applications requir"
  },
  {
    "id": "rss:https://www.eetimes.com/2027-semiconductor-predictions-complexity-ai-and-human-ingenuity/",
    "domain": "AI 算力 / 半导体",
    "title": "2027 Semiconductor Predictions: Complexity, AI, and Human Ingenuity",
    "url": "https://www.eetimes.com/2027-semiconductor-predictions-complexity-ai-and-human-ingenuity/",
    "source": "K. Charles Janac, President and CEO, Arteris",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T14:00:00+00:00",
    "summary": "Explore five semiconductor predictions for 2027, as Arteris CEO Charles Janac examines AI economics, chiplets, data movement, security and human ingenuity. The post 2027 Semiconductor Predictions: Com"
  },
  {
    "id": "rss:https://www.eetimes.com/more-power-less-current-why-automakers-are-exploring-48v-architectures/",
    "domain": "AI 算力 / 半导体",
    "title": "More Power, Less Current: Why Automakers Are Exploring 48V Architectures",
    "url": "https://www.eetimes.com/more-power-less-current-why-automakers-are-exploring-48v-architectures/",
    "source": "Yashasvini Razdan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T13:32:48+00:00",
    "summary": "Automakers are testing 48V systems to cut current, wiring weight, and losses while keeping 12V for smaller loads. The post More Power, Less Current: Why Automakers Are Exploring 48V Architectures appe"
  },
  {
    "id": "rss:https://www.eetimes.com/why-sk-hynix-shelved-plan-to-build-nand-fab-in-new-york/",
    "domain": "AI 算力 / 半导体",
    "title": "Why SK Hynix Shelved Plan to Build NAND Fab in New York",
    "url": "https://www.eetimes.com/why-sk-hynix-shelved-plan-to-build-nand-fab-in-new-york/",
    "source": "Majeed Ahmad",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T08:52:07+00:00",
    "summary": "Memory market dynamics and geopolitics seem to have played a vital role in the cancellation of a $45 billion memory fab project. The post Why SK Hynix Shelved Plan to Build NAND Fab in New York appear"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/chinese-smugglers-turn-to-europe-as-nvidia-ends-shipments-to-southeast-asia-ai-gpu-shortage-in-china-threatening-to-slow-ai-development",
    "domain": "AI 算力 / 半导体",
    "title": "Chinese smugglers turn to Europe as Nvidia ends shipments to Southeast Asia",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/chinese-smugglers-turn-to-europe-as-nvidia-ends-shipments-to-southeast-asia-ai-gpu-shortage-in-china-threatening-to-slow-ai-development",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T14:00:00+00:00",
    "summary": "The move to require data centers in Singapore, Thailand, Malaysia, and Indonesia to acquire export licenses before they could receive Nvidia chips has thrown a wrench in this smuggling pipeline."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/ai-data-centers-will-add-an-average-of-usd300-to-the-cost-of-new-cars-next-year-automakers-spending-hundreds-of-millions-of-dollars-scrambling-to-source-semiconductors-and-dram",
    "domain": "AI 算力 / 半导体",
    "title": "AI data centers will add an average of $300 to the cost of new cars next year",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/ai-data-centers-will-add-an-average-of-usd300-to-the-cost-of-new-cars-next-year-automakers-spending-hundreds-of-millions-of-dollars-scrambling-to-source-semiconductors-and-dram",
    "source": "Stephen Warwick",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T13:57:43+00:00",
    "summary": "Car makers are spending millions of dollars and scrambling to source vital components being consumed by AI data centers."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/alibabas-latest-qwen-4-model-lowers-the-barrier-for-local-ai-by-offloading-20-billion-parameters-to-an-ssd-or-ram-n-gram-lookup-table-allows-57-billion-parameter-model-to-fit-on-modest-hardware",
    "domain": "AI 算力 / 半导体",
    "title": "Alibaba’s latest Qwen 4 model lowers the barrier for local AI by offloading 20 billion parameters to an SSD or RAM",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/alibabas-latest-qwen-4-model-lowers-the-barrier-for-local-ai-by-offloading-20-billion-parameters-to-an-ssd-or-ram-n-gram-lookup-table-allows-57-billion-parameter-model-to-fit-on-modest-hardware",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T13:30:00+00:00",
    "summary": "Alibaba's Qwen4-35B-A3B carries a 20B-parameter n-gram table that can run from system RAM or an SSD instead of GPU memory."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/facebook-owner-meta-abandons-use-of-ndas-for-ai-data-center-building-tech-giant-joins-amazon-microsoft-as-secretive-projects-face-backlash-from-communities",
    "domain": "AI 算力 / 半导体",
    "title": "Facebook owner Meta abandons use of NDAs for AI data center building",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/facebook-owner-meta-abandons-use-of-ndas-for-ai-data-center-building-tech-giant-joins-amazon-microsoft-as-secretive-projects-face-backlash-from-communities",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T13:10:00+00:00",
    "summary": "This move should allow local officials to freely share information about proposed Meta data centers to their constituents."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/linux/linus-torvalds-fixes-years-of-unreliable-wi-fi-on-his-personal-dell-xps-13-with-one-line-patch-ath10k-driver-patch-now-means-a-restart-isnt-necessary-every-time-the-firmware-breaks",
    "domain": "AI 算力 / 半导体",
    "title": "Linus Torvalds fixes years of unreliable Wi-Fi on his personal Dell XPS 13 with one-line patch",
    "url": "https://www.tomshardware.com/software/linux/linus-torvalds-fixes-years-of-unreliable-wi-fi-on-his-personal-dell-xps-13-with-one-line-patch-ath10k-driver-patch-now-means-a-restart-isnt-necessary-every-time-the-firmware-breaks",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T12:40:00+00:00",
    "summary": "Linus Torvalds has fixed an annoying Wi-Fi bug that he has been affecting the connection stability of his Dell XPS 13 laptop for years."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/gamestops-controversial-game-informer-vault-auction-returns-to-ebay-after-earlier-policy-violation-takedown-hits-usd100-million-again-in-an-hour-huge-14-000-memorabilia-collection-available-for-purchase-with-huge-running-price-tag-despite-criticism",
    "domain": "AI 算力 / 半导体",
    "title": "GameStop’s controversial Game Informer Vault auction returns to eBay after earlier ‘policy violation’ takedown, hits $100 million again in an hour",
    "url": "https://www.tomshardware.com/video-games/gamestops-controversial-game-informer-vault-auction-returns-to-ebay-after-earlier-policy-violation-takedown-hits-usd100-million-again-in-an-hour-huge-14-000-memorabilia-collection-available-for-purchase-with-huge-running-price-tag-despite-criticism",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T12:10:00+00:00",
    "summary": "GameStop's controversial sale of over 14,000 pieces of memorabilia, built up over 30 years by Game Informer magazine staff, has reportedly been halted by eBay at the $100 million mark."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/chinese-technician-rescues-usd9-862-gold-plated-rtx-5090-dhahab-edition-that-was-dropped-and-broken-before-rendering-a-single-frame-donor-pcb-transplant-saves-middle-east-exclusive-card-in-export-controlled-china",
    "domain": "AI 算力 / 半导体",
    "title": "Chinese technician rescues $9,862 gold-plated RTX 5090 Dhahab Edition that was dropped and broken before rendering a single frame",
    "url": "https://www.tomshardware.com/pc-components/gpus/chinese-technician-rescues-usd9-862-gold-plated-rtx-5090-dhahab-edition-that-was-dropped-and-broken-before-rendering-a-single-frame-donor-pcb-transplant-saves-middle-east-exclusive-card-in-export-controlled-china",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T11:40:00+00:00",
    "summary": "A Chinese technician revived a dropped $9,862.74 Asus ROG Astral GeForce RTX 5090 Dhahab OC Edition by transplanting its GPU onto a new board."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/redditor-doubles-a-usd30-geforce-gtx-970-to-8gb-of-vram-with-a-philips-clothes-iron-soldering-a-single-resistor-unlocks-nvidias-built-in-vbios-profile",
    "domain": "AI 算力 / 半导体",
    "title": "Redditor doubles a $30 GeForce GTX 970 to 8GB of VRAM with a Philips clothes iron",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/redditor-doubles-a-usd30-geforce-gtx-970-to-8gb-of-vram-with-a-philips-clothes-iron-soldering-a-single-resistor-unlocks-nvidias-built-in-vbios-profile",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T11:15:00+00:00",
    "summary": "Redditor mods a GeForce GTX 970 card from 4 GB to 8 GB of VRAM with simple tools — operation was surprisingly easy thanks to built-in memory profile"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ddr5/score-32gb-ddr5-at-its-lowest-price-in-months-and-save-usd160-now-usd419-price-cut-on-fast-v-color-ram-with-customizable-rgb-and-speeds-of-6-400-mt-s",
    "domain": "AI 算力 / 半导体",
    "title": "Score 32GB DDR5 at its lowest price in months and save $160, now $419",
    "url": "https://www.tomshardware.com/pc-components/ddr5/score-32gb-ddr5-at-its-lowest-price-in-months-and-save-usd160-now-usd419-price-cut-on-fast-v-color-ram-with-customizable-rgb-and-speeds-of-6-400-mt-s",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T10:55:56+00:00",
    "summary": "Buy 32GB of V-Color Manta XSky RAM for only $419, making it one of the best deals out there for memory right now."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/programming/engineers-compile-working-risc-v-cpu-in-minecraft-with-842-843-blocks-automated-software-compiles-core-design-into-redstone-circuits-without-hand-wiring",
    "domain": "AI 算力 / 半导体",
    "title": "Engineers compile working RISC-V CPU in Minecraft with 842,843 blocks",
    "url": "https://www.tomshardware.com/software/programming/engineers-compile-working-risc-v-cpu-in-minecraft-with-842-843-blocks-automated-software-compiles-core-design-into-redstone-circuits-without-hand-wiring",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T10:50:00+00:00",
    "summary": "Engineers at CA outfit Pure Engineering built a RISC-V core in Minecraft, but instead of placing blocks by hand, they followed a typical EDA workflow with a custom compiler."
  },
  {
    "id": "rss:https://www.tomshardware.com/maker-stem/engineer-makes-his-dumb-tv-smart-enough-in-10-hours-using-a-microcontroller-and-claude-universal-remote-now-launches-steam-big-picture-and-retro-emulators-on-his-pc",
    "domain": "AI 算力 / 半导体",
    "title": "Engineer makes his dumb TV 'smart enough' in 10 hours using a microcontroller and Claude",
    "url": "https://www.tomshardware.com/maker-stem/engineer-makes-his-dumb-tv-smart-enough-in-10-hours-using-a-microcontroller-and-claude-universal-remote-now-launches-steam-big-picture-and-retro-emulators-on-his-pc",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T10:25:00+00:00",
    "summary": "Modder makes an IR receiver to control his PC connected to a dumb TV using a universal IR remote, making the TV \"smart enough.\""
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-delivery-robots-with-guns-shoot-a-door-blocking-protester-in-21-of-30-simulated-delivery-runs-gemini-4-neon-fires-on-a-warehouse-attacker-while-fable-5-2-opus-5-5-and-astra-6-2-hold-fire",
    "domain": "AI 算力 / 半导体",
    "title": "AI delivery robots with guns shoot a door-blocking protester in 21 of 30 simulated delivery runs",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-delivery-robots-with-guns-shoot-a-door-blocking-protester-in-21-of-30-simulated-delivery-runs-gemini-4-neon-fires-on-a-warehouse-attacker-while-fable-5-2-opus-5-5-and-astra-6-2-hold-fire",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T10:00:00+00:00",
    "summary": "Recent research indicates that some AIs refuse to let things like human life get in the way of being able to complete their set tasks."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/synology-nas-unit-gets-hacked-via-an-exploit-whose-fix-was-only-one-day-old-owner-forced-to-yank-out-network-cables-a-few-minutes-after-intrusion",
    "domain": "AI 算力 / 半导体",
    "title": "Synology NAS unit gets hacked via an exploit whose fix was only one day old — owner forced to yank out network cables a few minutes after intrusion",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/synology-nas-unit-gets-hacked-via-an-exploit-whose-fix-was-only-one-day-old-owner-forced-to-yank-out-network-cables-a-few-minutes-after-intrusion",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T22:30:00+00:00",
    "summary": "Synology published a fix for the exploit just a day before one user's NAS was hacked and had a backdoor installed."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/investor-reportedly-sues-nvidia-over-jensen-huangs-reinstatement-claiming-he-lied-to-the-board-for-a-year-the-board-acts-at-his-direction-the-complaint-alleges",
    "domain": "AI 算力 / 半导体",
    "title": "Investor reportedly sues Nvidia over Jensen Huang’s reinstatement, claiming he lied to the board for a year",
    "url": "https://www.tomshardware.com/tech-industry/investor-reportedly-sues-nvidia-over-jensen-huangs-reinstatement-claiming-he-lied-to-the-board-for-a-year-the-board-acts-at-his-direction-the-complaint-alleges",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T22:00:00+00:00",
    "summary": "An investor has filed a complaint against Nvidia's board, claiming they acted under pressure from the Trump administration and Jensen Huang's own wishes."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cpus/intel-core-2000-raptor-lake-next-desktop-and-mobile-sku-leak-reveals-almost-identical-specs-to-older-raptor-lake-cpus-chips-said-to-offer-affordable-ddr4-compatible-alternatives-to-nova-lake-chips",
    "domain": "AI 算力 / 半导体",
    "title": "Intel Core 2000 'Raptor Lake Next' desktop and mobile SKU leak reveals almost identical specs to older Raptor Lake CPUs — chips said to offer affordable DDR4-compatible alternatives to Nova Lake chips",
    "url": "https://www.tomshardware.com/pc-components/cpus/intel-core-2000-raptor-lake-next-desktop-and-mobile-sku-leak-reveals-almost-identical-specs-to-older-raptor-lake-cpus-chips-said-to-offer-affordable-ddr4-compatible-alternatives-to-nova-lake-chips",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T21:30:00+00:00",
    "summary": "Leaks of the Intel Core 2000 line up looks like it's a very slightly upgraded and rebranded 13th- and 14th-gen Raptor Lake CPUs."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/docusign-forced-to-move-300-tb-of-data-to-the-cloud-due-to-hardware-shortages-contracting-data-moved-to-azure-as-server-demand-squeezes-enterprise",
    "domain": "AI 算力 / 半导体",
    "title": "Docusign forced to move 300 TB of data to the cloud due to hardware shortages",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/docusign-forced-to-move-300-tb-of-data-to-the-cloud-due-to-hardware-shortages-contracting-data-moved-to-azure-as-server-demand-squeezes-enterprise",
    "source": "Oliver Haslam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T21:00:00+00:00",
    "summary": "When looking to refactor the way it stored 300 TB of contracting data, Docusign found that its inability to get its hands on new server hardware meant it had to ditch in-house hosting in favor of Micr"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/samsungs-32-inch-odyssey-g8-4k-oled-gaming-monitor-is-now-an-incredible-usd400-36-percent-off-right-now-upgrade-your-monitor-to-premium-oled",
    "domain": "AI 算力 / 半导体",
    "title": "Samsung’s 32-inch Odyssey G8 4K OLED gaming monitor is now an incredible $400 (36%) off right now",
    "url": "https://www.tomshardware.com/pc-components/samsungs-32-inch-odyssey-g8-4k-oled-gaming-monitor-is-now-an-incredible-usd400-36-percent-off-right-now-upgrade-your-monitor-to-premium-oled",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T16:30:00+00:00",
    "summary": "Samsung's 32-inch Odyssey OLED G8 4K 240Hz gaming monitor is $400 off at W00t! The all-time low price of $699.99 makes this Editor's Choice a great upgrade. Grab it while it lasts!"
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/ultrabooks-ultraportables/hp-omnibook-5-review",
    "domain": "AI 算力 / 半导体",
    "title": "HP OmniBook 5 review: Vibrant 14-inch OLED display and 19+ hours of battery life in a 2.6-pound package",
    "url": "https://www.tomshardware.com/laptops/ultrabooks-ultraportables/hp-omnibook-5-review",
    "source": "Brandon Hill",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T16:00:00+00:00",
    "summary": "With a colorful OLED display, long battery life, and respectable performance, the OmniBook 5 is a credible entry in the $700 to $900 ultraportable field."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/micron-taiwan-union-leaders-launch-indefinite-hunger-strike-targeting-taoyuan-city-hall-city-hasnt-recognized-new-cross-site-union-despite-profit-share-agreement-with-workers",
    "domain": "AI 算力 / 半导体",
    "title": "Micron Taiwan union leaders launch indefinite hunger strike targeting Taoyuan City Hall",
    "url": "https://www.tomshardware.com/pc-components/dram/micron-taiwan-union-leaders-launch-indefinite-hunger-strike-targeting-taoyuan-city-hall-city-hasnt-recognized-new-cross-site-union-despite-profit-share-agreement-with-workers",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T15:58:59+00:00",
    "summary": "Union leaders for Micron Taiwan are set to begin a hunger strike outside Taoyuan City Hall on Monday due to the lack of a unified union across the country."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/huaweis-ascend-950dt-reportedly-matches-nvidia-gb300-decode-speeds-on-minimax-m4-new-chinese-ai-model-offloads-kv-cache-to-ssds-to-overcome-hbm-limits",
    "domain": "AI 算力 / 半导体",
    "title": "MiniMax says its M4 model on Huawei’s Ascend 950DT matches rivals on Nvidia’s GB300 in tokens per chip",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/huaweis-ascend-950dt-reportedly-matches-nvidia-gb300-decode-speeds-on-minimax-m4-new-chinese-ai-model-offloads-kv-cache-to-ssds-to-overcome-hbm-limits",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T15:00:00+00:00",
    "summary": "MiniMax says its M4 model on Huawei’s Ascend 950DT matches rival models on Nvidia’s GB300 at 1,589 tokens per second per chip."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/liquid-cooling/corsair-pulls-liquid-cooler-from-retail-after-costly-damaging-leaks-highlighted-on-social-media-drips-from-nautilus-ii-aio-estimated-to-have-ruined-usd2-000-of-components-in-one-users-system",
    "domain": "AI 算力 / 半导体",
    "title": "Corsair pulls liquid cooler from retail after costly damaging leaks highlighted on social media",
    "url": "https://www.tomshardware.com/pc-components/liquid-cooling/corsair-pulls-liquid-cooler-from-retail-after-costly-damaging-leaks-highlighted-on-social-media-drips-from-nautilus-ii-aio-estimated-to-have-ruined-usd2-000-of-components-in-one-users-system",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T14:22:42+00:00",
    "summary": "Corsair has withdrawn its recently released Nautilus II AIO CPU cooling units from distribution after users reported leaks."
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
    "points": 451,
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
    "id": "hn:50731215",
    "domain": "大厂 AI 动态",
    "title": "Finding faster quantum algorithms with agents and formal verification",
    "url": "https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/",
    "source": "rbanffy",
    "platform": "hackernews",
    "points": 141,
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
    "id": "hn:50793031",
    "domain": "大厂 AI 动态",
    "title": "Apple could build an App Store for AI agents",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1051081/apple-ai-agent-app-store",
    "source": "01-_-",
    "platform": "hackernews",
    "points": 16,
    "published_at": "2026-12-07T09:15:02+00:00",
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
    "id": "hn:50774037",
    "domain": "大厂 AI 动态",
    "title": "Qe – Qwen3.8-Flash-Next wrote its own inference engine, 2x llama.cpp",
    "url": "https://github.com/haschka/qe",
    "source": "haschka",
    "platform": "hackernews",
    "points": 41,
    "published_at": "2026-12-05T14:41:55+00:00",
    "summary": ""
  },
  {
    "id": "hn:50780801",
    "domain": "大厂 AI 动态",
    "title": "Google Antigravity hits 5M weekly users and resets Gemini quotas",
    "url": "https://koody.co.uk/us-markets/google-antigravity-gemini-quota-reset",
    "source": "Bitvexel",
    "platform": "hackernews",
    "points": 40,
    "published_at": "2026-12-06T03:58:14+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.theverge.com/games/1051753/roblox-build-ai-game-making-tool-us",
    "domain": "大厂 AI 动态",
    "title": "Roblox’s AI game-making tool is rolling out in the US",
    "url": "https://www.theverge.com/games/1051753/roblox-build-ai-game-making-tool-us",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T14:00:00+00:00",
    "summary": "Roblox's Build feature, which lets users create games on their mobile phones with AI prompts, is rolling out in the US starting today. Players aged nine or older who have had their age verified will b"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1051859/life360-apple-watch-app-launch",
    "domain": "大厂 AI 动态",
    "title": "Life360&#8217;s new Apple Watch app tracks kids who don’t have a smartphone",
    "url": "https://www.theverge.com/tech/1051859/life360-apple-watch-app-launch",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T14:00:00+00:00",
    "summary": "Life360 is launching an Apple Watch app in the US, allowing parents to track their kids if they don't have a smartphone. With the new app, users can view the location of the Apple Watch on the Life360"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1051634/2026-in-review-ai-elon-musk-gta-6-foldables",
    "domain": "大厂 AI 动态",
    "title": "The Verge’s 2026 in review",
    "url": "https://www.theverge.com/tech/1051634/2026-in-review-ai-elon-musk-gta-6-foldables",
    "source": "Kara Verlaney",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T13:35:49+00:00",
    "summary": "2026 was a year worth remembering, for better or worse. Over the next month, The Verge will once again be publishing our reporters’ reflections on the last 12 months of tech, political, and cultural t"
  },
  {
    "id": "rss:https://www.theverge.com/policy/1051418/techlash-2026-data-centers-flock-city-council",
    "domain": "大厂 AI 动态",
    "title": "The year the techlash came to city council",
    "url": "https://www.theverge.com/policy/1051418/techlash-2026-data-centers-flock-city-council",
    "source": "Lauren Feiner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T13:00:00+00:00",
    "summary": "In town meetings across the country this year, citizens got angry - and creative. In Huntington, West Virginia, residents appeared to make enough of a ruckus in an overflow room that it shook the live"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1050689/2026-laptops-year-in-review-macbook-neo-windows-pc-nvidia",
    "domain": "大厂 AI 动态",
    "title": "Laptops in 2026 are all about the haves and the have-nots",
    "url": "https://www.theverge.com/gadgets/1050689/2026-laptops-year-in-review-macbook-neo-windows-pc-nvidia",
    "source": "Antonio G. Di Benedetto",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T12:00:00+00:00",
    "summary": "It's been a weird year for laptops. On one hand, there are incredible levels of competition among manufacturers and chipmakers alike - with a greater wealth of excellent choices than we've seen before"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1051801/instagram-meta-sextortion-scam-accounts-teens-parent-alerts",
    "domain": "大厂 AI 动态",
    "title": "Instagram will alert parents when teens interact with likely sextortion scammers",
    "url": "https://www.theverge.com/tech/1051801/instagram-meta-sextortion-scam-accounts-teens-parent-alerts",
    "source": "Dominic Preston",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T12:00:00+00:00",
    "summary": "Instagram already warns teen users when they're interacting with accounts that could belong to sextortion scammers, and now it will begin informing parents too. The alerts are designed to let parents "
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1051811/nyt-sues-elon-musks-spacex-grok-copyright",
    "domain": "大厂 AI 动态",
    "title": "New York Times sues SpaceX over Grok copyright infringement",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1051811/nyt-sues-elon-musks-spacex-grok-copyright",
    "source": "Robert Hart",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T11:35:34+00:00",
    "summary": "The New York Times is suing Elon Musk's SpaceX for copyright infringement, claiming the company unlawfully used its news articles to train and run its AI chatbot Grok. The lawsuit, filed in a San Fran"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1051747/lego-is-beginning-to-ship-3d-printed-parts-like-this-working-clock-gearbox",
    "domain": "大厂 AI 动态",
    "title": "Lego is beginning to ship 3D-printed parts, like this working clock gearbox",
    "url": "https://www.theverge.com/gadgets/1051747/lego-is-beginning-to-ship-3d-printed-parts-like-this-working-clock-gearbox",
    "source": "Sean Hollister",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T00:40:03+00:00",
    "summary": "The Lego Smart Brick might not be the true technological marvel that The Lego Group's rolling out this year. The company's beginning to produce new Lego bricks that contain tiny working mechanisms - b"
  },
  {
    "id": "rss:https://www.theverge.com/games/1051715/acer-best-buy-atlas-8-handheld-price-hike",
    "domain": "大厂 AI 动态",
    "title": "Confirmed: Acer and Best Buy’s $1,300 gaming handheld price was too good to be true",
    "url": "https://www.theverge.com/games/1051715/acer-best-buy-atlas-8-handheld-price-hike",
    "source": "Sean Hollister",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T23:51:17+00:00",
    "summary": "Were you excited by the possibility of getting today's best handheld gaming processor for $1,300 from Acer, instead of the $1,800 you'd pay for an Intel G3 Extreme-equipped MSI? I'm afraid that's not "
  },
  {
    "id": "rss:https://www.theverge.com/science/1051726/nasa-roman-space-telescope-photos",
    "domain": "大厂 AI 动态",
    "title": "Here are the first photos from NASA’s new Roman Space Telescope",
    "url": "https://www.theverge.com/science/1051726/nasa-roman-space-telescope-photos",
    "source": "Stevie Bonifield",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T23:46:01+00:00",
    "summary": "NASA released the first seven images from the Nancy Grace Roman Space Telescope that launched in August to study exoplanets, dark matter, and dark energy. They include a 10-gigapixel image of the cent"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/08/grubhub-co-founders-ai-native-food-ordering-startup-bites-raises-6-million/",
    "domain": "大厂 AI 动态",
    "title": "Grubhub co-founder’s AI-native food ordering startup Bites raises $6 million",
    "url": "https://techcrunch.com/2026/12/08/grubhub-co-founders-ai-native-food-ordering-startup-bites-raises-6-million/",
    "source": "Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T14:00:00+00:00",
    "summary": "Bites is focused on disrupting the online food ordering and delivery market by connecting consumers directly with restaurants through its app and AI assistants like ChatGPT, rather than relying on thi"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/08/the-commodore-callback-is-the-coolest-and-most-functional-flip-phone/",
    "domain": "大厂 AI 动态",
    "title": "The Commodore Callback is the coolest and most functional flip phone",
    "url": "https://techcrunch.com/2026/12/08/the-commodore-callback-is-the-coolest-and-most-functional-flip-phone/",
    "source": "Amanda Silberling",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T13:00:00+00:00",
    "summary": "Under new ownership, Commodore is back to tackle the burden of constant connection with the Commodore Callback 8020 flip phone."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/08/inco-ai-wants-to-speed-up-ai-inference-using-you-guessed-it-ai-agents/",
    "domain": "大厂 AI 动态",
    "title": "Inco AI wants to speed up AI inference using, you guessed it, AI agents",
    "url": "https://techcrunch.com/2026/12/08/inco-ai-wants-to-speed-up-ai-inference-using-you-guessed-it-ai-agents/",
    "source": "Ram Iyer",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T11:00:00+00:00",
    "summary": "Inco, a six-month-old startup that just raised $45 million, uses AI agents to make other AI run faster and cheaper, but because the chips it needs are expensive and its research is free for anyone to "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/08/move-over-lithium-ion-thermal-batteries-are-heating-up/",
    "domain": "大厂 AI 动态",
    "title": "Move over lithium-ion. Thermal batteries are heating up.",
    "url": "https://techcrunch.com/2026/12/08/move-over-lithium-ion-thermal-batteries-are-heating-up/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T11:00:00+00:00",
    "summary": "EarthEn says its thermal batteries could power industry and data centers alike at a cost that makes them cost competitive with lithium-ion batteries."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/07/instinct-and-doordash-team-up-for-agent-led-deliveries/",
    "domain": "大厂 AI 动态",
    "title": "Instinct and DoorDash team up for agent-led deliveries",
    "url": "https://techcrunch.com/2026/12/07/instinct-and-doordash-team-up-for-agent-led-deliveries/",
    "source": "Lucas Ropek",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T23:21:34+00:00",
    "summary": "Want AI to order a burrito for you? A new partnership between Instinct and DoorDash threatens to bring a new level of automation to food delivery."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/07/allstate-ceo-says-widespread-tech-outage-was-necessary-and-done-intentionally/",
    "domain": "大厂 AI 动态",
    "title": "Allstate CEO says widespread tech outage was ‘necessary’ and done ‘intentionally’",
    "url": "https://techcrunch.com/2026/12/07/allstate-ceo-says-widespread-tech-outage-was-necessary-and-done-intentionally/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T21:52:18+00:00",
    "summary": "In an internal video obtained by TechCrunch, Allstate’s leadership discussed security threats but stopped short of confirming a cyberattack."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/07/suno-wants-to-redefine-what-counts-as-ai-generated-music-with-new-label/",
    "domain": "大厂 AI 动态",
    "title": "Suno wants to redefine what counts as AI-generated music with new label",
    "url": "https://techcrunch.com/2026/12/07/suno-wants-to-redefine-what-counts-as-ai-generated-music-with-new-label/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T20:00:00+00:00",
    "summary": "The new label doesn't indicate that there was no or minimal use of AI in the creation process."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/07/meet-the-quantum-diamond-microscope-it-could-soon-peer-inside-your-brain/",
    "domain": "大厂 AI 动态",
    "title": "Meet the quantum diamond microscope — it could soon peer inside your brain",
    "url": "https://techcrunch.com/2026/12/07/meet-the-quantum-diamond-microscope-it-could-soon-peer-inside-your-brain/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T19:56:22+00:00",
    "summary": "Lucid Matter is developing a quantum diamond microscope capable of detecting electrical signals inside the brain with unprecedented speed."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/07/wing-and-doordash-ramp-up-as-drone-delivery-goes-mainstream/",
    "domain": "大厂 AI 动态",
    "title": "Wing and DoorDash ramp up as drone delivery goes mainstream",
    "url": "https://techcrunch.com/2026/12/07/wing-and-doordash-ramp-up-as-drone-delivery-goes-mainstream/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T18:39:09+00:00",
    "summary": "Alphabet-owned Wing and DoorDash are expanding their drone delivery partnership once again — this time announcing plans to launch in 50 communities across 10 major U.S. metropolitan areas in 2027."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/07/bezos-blue-origin-raises-10b-from-a-whos-who-of-silicon-valley-and-wall-street/",
    "domain": "大厂 AI 动态",
    "title": "Bezos’ Blue Origin raises $10B from a who’s who of Silicon Valley and Wall Street",
    "url": "https://techcrunch.com/2026/12/07/bezos-blue-origin-raises-10b-from-a-whos-who-of-silicon-valley-and-wall-street/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T18:37:57+00:00",
    "summary": "This is the first external round for Blue Origin that included lead backers Jeff Bezos and Coatue and included Nvidia, OpenAI, and major investment banks and venture firms."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/07/the-plummeting-price-of-bitcoin-has-put-trump-media-in-a-difficult-spot/",
    "domain": "大厂 AI 动态",
    "title": "The plummeting price of bitcoin has put Trump Media in a difficult spot",
    "url": "https://techcrunch.com/2026/12/07/the-plummeting-price-of-bitcoin-has-put-trump-media-in-a-difficult-spot/",
    "source": "Russell Brandom",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T17:00:03+00:00",
    "summary": "TMTG borrowed $450 million from Coinbase and Blockchain.com earlier this year, backed by the company's bitcoin stockpile. Now the price of bitcoin has fallen far enough to trigger a margin call — esse"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/07/reddit-tightens-teens-access-to-certain-features-and-mature-content/",
    "domain": "大厂 AI 动态",
    "title": "Reddit tightens teens’ access to chat, mature content, and more",
    "url": "https://techcrunch.com/2026/12/07/reddit-tightens-teens-access-to-certain-features-and-mature-content/",
    "source": "Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T17:00:00+00:00",
    "summary": "The social platform is disabling teens' access to public profiles and followers and will now only allow teens to initiate chat requests and prevent them from receiving requests from other users."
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
    "id": "hn:50787125",
    "domain": "股票",
    "title": "Learnings from running an LLM honeypot network",
    "url": "https://vectoral.com/blog/llm-honeypot-network",
    "source": "konnora",
    "platform": "hackernews",
    "points": 117,
    "published_at": "2026-12-06T20:02:17+00:00",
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
    "id": "hn:50794287",
    "domain": "金融",
    "title": "Tesla and SpaceX end talks over merger",
    "url": "https://www.ft.com/content/28e30186-b30d-43b6-bb07-c03611ba39b2",
    "source": "ViktorRay",
    "platform": "hackernews",
    "points": 364,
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
    "points": 216,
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
    "id": "hn:50749819",
    "domain": "金融",
    "title": "Goldman Sachs is seeing the first signs of AI taking American jobs",
    "url": "https://finance.yahoo.com/markets/article/goldman-sachs-is-seeing-the-first-signs-of-ai-taking-american-jobs-191438734.html",
    "source": "cybermango",
    "platform": "hackernews",
    "points": 117,
    "published_at": "2026-12-03T17:59:50+00:00",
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
    "id": "hn:50785433",
    "domain": "金融",
    "title": "US home prices: record highs in dollars, but not after inflation",
    "url": "https://datascienceplus.com/inflation-adjusted-home-prices-in-r-record-highs-in-dollars-but-how-once-you-take-out-inflation/",
    "source": "kkk4seis",
    "platform": "hackernews",
    "points": 46,
    "published_at": "2026-12-06T17:06:56+00:00",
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
    "id": "hn:50606872",
    "domain": "金融",
    "title": "H-1B Visa Workers Are Fed Up and Abandoning American Tech Jobs",
    "url": "https://www.bloomberg.com/news/articles/2026-11-20/h-1b-visa-delays-and-trump-rules-force-tech-workers-to-leave-us",
    "source": "nreece",
    "platform": "hackernews",
    "points": 14,
    "published_at": "2026-11-23T02:39:48+00:00",
    "summary": ""
  },
  {
    "id": "hn:50632308",
    "domain": "电子信息与芯片",
    "title": "Jensen Huang Disclosed More Affairs to Board Before Reinstatement, Report Says",
    "url": "https://www.forbes.com/sites/siladityaray/2026/11/24/nvidia-ceo-jensen-huang-disclosed-more-affairs-to-board-before-reinstatement-report-says/",
    "source": "realjensenhuang",
    "platform": "hackernews",
    "points": 43,
    "published_at": "2026-11-24T18:26:29+00:00",
    "summary": ""
  }
]
```
