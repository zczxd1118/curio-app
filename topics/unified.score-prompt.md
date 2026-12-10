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

- 今日日期：`2026-12-10`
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
  "date": "2026-12-10",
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
    "points": 2208559,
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
    "points": 1545239,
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
    "points": 1535829,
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
    "points": 1353418,
    "published_at": "2026-01-25T08:55:20+00:00",
    "summary": "时间戳如下，方便大家跳转观看：\n \n第一部分：环境搭建与基础交互\n- 01:09 安装 Claude Code\n- 01:43 登录与授权\n- 02:55 第一个实战问题\n- 03:12 三种模式详解 (默认/自动/规划)\n \n第二部分：复杂任务处理与终端控制\n- 06:00 执行终端命令 (Bash)\n- 06:49 使用规划模式 (Plan Mode)\n- 11:06 跳过所有权限检测 (da"
  },
  {
    "id": "bvid:BV1Vd15zcErL",
    "domain": "AI",
    "title": "【小白必看】一口气搞懂：AI到底怎么帮你做自媒体！",
    "url": "http://www.bilibili.com/video/av117697287298784",
    "source": "GenJi是真想教会你",
    "platform": "bilibili",
    "points": 881239,
    "published_at": "2026-11-29T03:00:00+00:00",
    "summary": "从发出第一条爆款视频开始，我就在琢磨两件事：自媒体真正的流量逻辑是什么？平台上，还有哪些值得做却没有人做好的内容？\n做自媒体的第七年，在一次次创作、复盘和总结中，也算积攒了一些自己的小心得。选题、写稿、数据复盘、接广报价…我把这些年的经验结合AI，重新梳理成了一套可以直接上手的工作流，借着这次课堂的机会，系统地分享给大家，祝你早日发出属于自己的第一个爆款！！"
  },
  {
    "id": "bvid:BV1cq5q6CEu3",
    "domain": "AI",
    "title": "从夯到拉，锐评 32 个 AI 编程工具！",
    "url": "http://www.bilibili.com/video/av116578532200786",
    "source": "程序员鱼皮",
    "platform": "bilibili",
    "points": 774243,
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
    "points": 614663,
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
    "points": 599020,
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
    "points": 515106,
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
    "points": 508959,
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
    "points": 444605,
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
    "points": 439963,
    "published_at": "2025-04-23T02:00:20+00:00",
    "summary": "【配套资料】关注公众号：尚硅谷教育，回复“大模型”免费获取\n【课程简介】对于程序员，MCP必知必学，Java+SpringAI / LangChain / LangChain4J+MCP，一旦掌握AI智能落地项目，会大大增加在就业市场的竞争力！"
  },
  {
    "id": "bvid:BV1AnQNYxEsy",
    "domain": "AI",
    "title": "MCP是啥？技术原理是什么？一个视频搞懂MCP的一切。Windows系统配置MCP，Cursor Cline使用MCP",
    "url": "http://www.bilibili.com/video/av114155298228756",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 430274,
    "published_at": "2025-03-13T13:18:09+00:00",
    "summary": "MCP是近期的AI领域的热点，特别是在海外社区获得热烈讨论，每天都有大量MCP工具诞生。本期视频我们从MCP的概念，技术原理，到多场景实战，一个视频看懂MCP的全部内容。\n\n\nMCP官方开源仓库：https://github.com/modelcontextprotocol/servers\nMCP合集网站：  https://smithery.ai/\nVscode下载：https://code.v"
  },
  {
    "id": "bvid:BV1qJs16WEJj",
    "domain": "AI",
    "title": "今天体验的人生副本是:沉迷vibe coding走火入魔的AI嘉豪",
    "url": "http://www.bilibili.com/video/av117635899524333",
    "source": "vibe睦头人",
    "platform": "bilibili",
    "points": 414449,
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
    "points": 388602,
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
    "points": 359742,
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
    "points": 341933,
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
    "points": 315212,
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
    "points": 249917,
    "published_at": "2026-06-02T05:57:01+00:00",
    "summary": "【2026最新版】这绝对是B站讲的最好的Cursor全流程实战教程， 全程干货无废话，学完即就业！\n视频教程 附 所需源码 文档 软件"
  },
  {
    "id": "bvid:BV1KJySBfEjW",
    "domain": "AI",
    "title": "我抛弃了 Cursor，用 Claude Code 写了 99% 的代码 （Claude Code 深度体验）",
    "url": "http://www.bilibili.com/video/av115456522388028",
    "source": "数字黑魔法",
    "platform": "bilibili",
    "points": 243610,
    "published_at": "2025-10-29T08:37:03+00:00",
    "summary": "本视频不构成任何投资建议。DYOR。"
  },
  {
    "id": "bvid:BV1TTR8BaEnL",
    "domain": "AI",
    "title": "Claude Code 零基础终极教程：安装、换模型、插件、Hooks、Skills、Subagents、实战项目一次讲透！",
    "url": "http://www.bilibili.com/video/av116529475622752",
    "source": "木子不写代码",
    "platform": "bilibili",
    "points": 222638,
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
    "points": 188783,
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
    "points": 165795,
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
    "points": 162751,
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
    "points": 158475,
    "published_at": "2026-01-11T08:58:44+00:00",
    "summary": "如何在vs code中使用AI进行开发，推荐了国产AI编程助手，包括安装扩展、注册登录、选择模型、生成代码和微调代码等步骤。同时，强调AI编程还有很多复杂方面，欢迎在评论区留言。"
  },
  {
    "id": "bvid:BV1VQWb6eEeo",
    "domain": "AI",
    "title": "全网最详细的 AI 入门课：一期视频搞懂 58 个 AI 术语，从大模型到 Agent、MCP、Skill",
    "url": "http://www.bilibili.com/video/av117587144940374",
    "source": "亚里今天也要AI",
    "platform": "bilibili",
    "points": 155304,
    "published_at": "2026-11-09T15:20:10+00:00",
    "summary": "这可能是你看过的，最详细的 AI 入门课。\n一期视频，带你搞懂 AI 里最常见的 58 个概念和名词：从最基础的大模型、Token，到现在最火的 Agent、MCP、Skill，每一个都讲清楚它是什么、怎么工作，和其他概念有什么区别。\n五个部分循序渐进，最后用学到的词，一句一句读懂一页真的模型更新日志。\n\n00:00 开场\n00:27 课程路线：五个部分\n【第一部分 AI 和大模型是什么】\n00:"
  },
  {
    "id": "bvid:BV1PgCmY9EKu",
    "domain": "AI",
    "title": "Cursor教程：实现自动化写文章，让AI 7*24小时为你打工｜ChatGPT｜AI进化论-花生",
    "url": "http://www.bilibili.com/video/av113328902905646",
    "source": "花叔v",
    "platform": "bilibili",
    "points": 135662,
    "published_at": "2024-10-18T14:35:55+00:00",
    "summary": "👏 欢迎加入我的知识星球「AI编程：从入门到精通」：https://t.zsxq.com/BFTPI\n🤖 OpenAI API充值入口：https://platform.openai.com/settings/organization/billing/overview\n\n这期视频主要是像你介绍如何使用Cursor写自动化脚本，实现让ChatGPT为你自动化写作的目的。以小红书读书博主为例，演示了使"
  },
  {
    "id": "bvid:BV1P3XTYPEJm",
    "domain": "AI",
    "title": "MCP是怎么对接大模型的？抓取AI提示词，拆解MCP的底层原理",
    "url": "http://www.bilibili.com/video/av114177964246439",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 103617,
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
    "points": 94455,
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
    "points": 85678,
    "published_at": "2026-10-02T09:25:00+00:00",
    "summary": "本套教程专门为零基础学员而制，全程干货无废话，喜欢的小伙伴记得点赞三连喔 ~"
  },
  {
    "id": "bvid:BV1BDPszFEau",
    "domain": "AI",
    "title": "Claude Code 官方最强插件 claude-plugins-official ，AI编程全流程覆盖",
    "url": "http://www.bilibili.com/video/av116181012906632",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 63910,
    "published_at": "2026-03-06T07:22:05+00:00",
    "summary": "本视频介绍了 claude 官方的最强插件claude-plugins-official的九个常用技能/命令/子代理，涵盖了技能创建，md 文档维护，代码简化，功能开发，git 提效：\n1、skill-creator\n2、claude-md-management\n3、code-simplifier\n4、feature-dev\n5、frontend-design\n6、hookify\n7、pr-rev"
  },
  {
    "id": "bvid:BV12NK1zMESx",
    "domain": "AI",
    "title": "如何用Cursor开发大项目，全流程讲解，干货十足",
    "url": "http://www.bilibili.com/video/av114758657246726",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 61536,
    "published_at": "2025-06-28T02:37:22+00:00",
    "summary": "视频主题&amp;项目背景\n主题： 分享个人如何使用cursor 从0到1开发一个比较大的项目，使用的技术栈是vue+小程序+java\n项目\n一个B2B的订货商城及供应链全流程管理，包含的端有：\n小程序商城端\n供应商端\n仓储物流端\n司机配送端\n销售端\n后台管理系统\n以上小程序端都是使用webview的方式\n核心功能：\n商城的基本功能: 正逆向订单、商品、购物车、优惠券、积分、钱包、充值、工单等\n供"
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 55649,
    "published_at": "2026-10-30T11:52:06+00:00",
    "summary": "一句话，让 AI 帮我们完成第一个 STM32C5 程序！🚀\n本期我们一起认识 AI Agent，学习如何描述开发需求，并借助开源的 STM32C5DevSkills，让 AI 完成工程创建、芯片配置、代码编写和编译烧录，让律动小板上的小灯闪烁起来！\n也特别感谢 @意法半导体中国   对本系列教程的支持～下期我们再亲手走一遍开发流程，把 Agent 替我们完成的工作，一步步搞明白！"
  },
  {
    "id": "bvid:BV1RrZHYqEvm",
    "domain": "AI",
    "title": "Cursor+Figma MCP，自动生成可编辑设计稿",
    "url": "http://www.bilibili.com/video/av114257538650701",
    "source": "Next蔡蔡",
    "platform": "bilibili",
    "points": 52872,
    "published_at": "2025-03-31T14:36:31+00:00",
    "summary": "分享了两种Figma MCP。一种是通过获取Figma API key来实现Cursor和Figma的连接，更侧重精准控制。\n.\n因为大多数 Figma 文件都会非常大，如果你想让Cursor精准链接到文件中的特定元素，一般选择这个MCP会更合适。\n.\n另一种则是通过Figma插件形式，通过channel实现与Cursor的连接，更侧重从0到1的设计元素生成，比较适合没有太多设计基础的用户。\n.\n"
  },
  {
    "id": "bvid:BV1bisw6XEUq",
    "domain": "AI",
    "title": "【全748集】目前B站最全最细的AI Agent零基础全套教程，2026最新版，包含所有干货！七天就能从小白到大神！少走99%的弯路！学完即就业，带你玩转AI！",
    "url": "http://www.bilibili.com/video/av117624625171065",
    "source": "Agent搭建",
    "platform": "bilibili",
    "points": 51330,
    "published_at": "2026-11-16T06:16:29+00:00",
    "summary": "【全748集】目前B站最全最细的AI Agent零基础全套教程，2026最新版，包含所有干货！七天就能从小白到大神！少走99%的弯路！学完即就业，带你玩转AI！"
  },
  {
    "id": "bvid:BV1SqdeBnEvV",
    "domain": "AI",
    "title": "Cursor助手｜Cursor自定义模型API｜0门槛永久免费的cursor byok",
    "url": "http://www.bilibili.com/video/av116415373778266",
    "source": "leookun",
    "platform": "bilibili",
    "points": 51133,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV1hmb26ZEws",
    "domain": "AI",
    "title": "DeepSeek Harness 实测  Claude Code 对比后，梁神我错了 差距比我想的大",
    "url": "http://www.bilibili.com/video/av117100337236191",
    "source": "程序员晓刘",
    "platform": "bilibili",
    "points": 48109,
    "published_at": "2026-08-15T16:01:38+00:00",
    "summary": "这期用同一个 DeepSeek Pro 0813 模型，分别在 Claude Code 和 DeepSeek Harness 里完成同样的任务，对比工具链对最终效果的影响。\n实测内容包括：\nFPS 游戏 Demo、灯塔预警沙盘、手枪组装动画、显示器组装动画，以及 DeepSeek Harness 的插件化源码流程。\n整体看下来，模型本身当然重要，但 Harness 在插件化、流程记录、缓存命中和任"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 46786,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1thQPYfEYC",
    "domain": "AI",
    "title": "全流程演示Cursor + Blender MCP实现自动3D建模",
    "url": "http://www.bilibili.com/video/av114155835103525",
    "source": "Next蔡蔡",
    "platform": "bilibili",
    "points": 44897,
    "published_at": "2025-03-13T15:31:17+00:00",
    "summary": "自动3D建模这个例子，是不是让大家一下子就看懂MCP的用途了。\n.\n后面会实测更多Cursor+MCP的更多玩法，欢迎继续围观\n.\n欢迎加入我的知识星球，有问必答：https://t.zsxq.com/fD4Fb\n.\nblender mcp项目：https://github.com/ahujasid/blender-mcp/tree/main"
  },
  {
    "id": "bvid:BV1T3jwzrEq2",
    "domain": "AI",
    "title": "用Cursor 1小时开发了个记账App，这是我踩过的所有坑",
    "url": "http://www.bilibili.com/video/av114407879218778",
    "source": "废才俱乐部Club",
    "platform": "bilibili",
    "points": 42452,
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
    "points": 41888,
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
    "points": 36632,
    "published_at": "2026-09-28T15:30:36+00:00",
    "summary": "详细的agent部署介绍：https://pan.quark.cn/s/3846914c6da7\n欢迎来到ai的世界！！\n有疑问欢迎私信。"
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30056,
    "published_at": "2025-07-16T13:10:54+00:00",
    "summary": "Cursor用不了？三款AI编程工具完美代替Cursor\naugmentCode\nTrae\nKiro"
  },
  {
    "id": "bvid:BV1nSWx6MEp5",
    "domain": "AI",
    "title": "这绝对是B站讲的最好的Agent Skills教程，从入门到项目实战彻底讲透，比付费效果强百倍，少走99%弯路！存下吧，很难找全！",
    "url": "http://www.bilibili.com/video/av117585181936417",
    "source": "Agent智能体教程-",
    "platform": "bilibili",
    "points": 29468,
    "published_at": "2026-11-09T07:03:11+00:00",
    "summary": "这绝对是B站讲的最好的Agent Skills教程，从入门到项目实战彻底讲透，比付费效果强百倍，少走99%弯路！存下吧，很难找全！！"
  },
  {
    "id": "bvid:BV1wMsF6NEX9",
    "domain": "AI",
    "title": "【吴恩达】全159集（完整版）耗时一个月整理的Vibe Coding课程，从入门到进阶，详细讲解，通俗易懂，适合所有零基础新人小白学习，学完即可就业！！！",
    "url": "http://www.bilibili.com/video/av117624105147913",
    "source": "吴恩达Agentic",
    "platform": "bilibili",
    "points": 29443,
    "published_at": "2026-11-16T03:57:37+00:00",
    "summary": "视频来源：DeepLearning.AI\n本课程我们将学习到：\n解决 AI 写代码无规范、项目混乱、新旧代码无法兼容、迭代失控等痛点，完整演示一套标准化 AI 软件开发流水线：从环境初始化、项目章程、功能规范编写，到 AI 自动编码、自动化校验、多轮需求迭代、MVP 交付，最后讲解遗留项目改造、自定义工作流、可替换编码 Agent 底层设计，全程带完整项目实操。"
  },
  {
    "id": "bvid:BV1spTy6DEb4",
    "domain": "AI",
    "title": "Claude code接管科研全流程：cc-kaiti 带你从 0 走到开题报告和答辩 PPT",
    "url": "http://www.bilibili.com/video/av116866278233889",
    "source": "做科研的大师兄",
    "platform": "bilibili",
    "points": 27093,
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
    "points": 26401,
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
    "points": 22893,
    "published_at": "2024-09-22T05:02:40+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1m7N1zKEU8",
    "domain": "AI",
    "title": "🚀Cursor+Serena最佳组合告别AI编程工具短板！支持Claude Code、windsurf、Cline！让AI编程不再是简单读取代码而是智能分析",
    "url": "http://www.bilibili.com/video/av114721764152608",
    "source": "AI超元域",
    "platform": "bilibili",
    "points": 20862,
    "published_at": "2025-06-21T14:18:09+00:00",
    "summary": "🚀Cursor+Serena最佳组合告别AI编程工具短板！支持Claude Code、windsurf、Cline！让AI编程不再是简单读取代码而是智能分析依赖关系，让复杂开源项目二次开发效率提升十倍\n\n🚀🚀🚀视频简介：\n✅震撼！这款完全开源免费的AI编程助手Serena，竟然能像资深开发者一样真正理解复杂项目代码结构，从需求分析到最终实现测试一站式搞定，颠覆传统AI编程工具！\n✅本期视频详细介绍"
  },
  {
    "id": "bvid:BV11aYs6PE2p",
    "domain": "AI",
    "title": "AI Agent接入Photoshop：MCP 实现自然语言修图",
    "url": "http://www.bilibili.com/video/av117239051323475",
    "source": "W不懂跨境",
    "platform": "bilibili",
    "points": 18566,
    "published_at": "2026-09-09T03:54:24+00:00",
    "summary": "本期教程介绍 Photoshop MCP 的安装与配置，并演示如何将 AI Agent 接入 Photoshop，通过 MCP 调用 Photoshop 工具，实现自然语言控制与自动修图。\n\n最大的特点，也是大家都关心的问题：\n1、整个过程不需要Adobe Developer 账号。\n2、不需要购买额外的 AI 服务。\n3、不要求 Photoshop 必须为正版\n4、支持所有的 Photoshop"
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
    "points": 764,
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
    "points": 153,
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
    "points": 117,
    "published_at": "2026-12-09T14:33:33+00:00",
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
    "id": "hn:50807583",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia legal chief distances himself from customer vetting over smuggling",
    "url": "https://www.ft.com/content/6be18d8a-aa05-40f9-9189-b0620d50e2af",
    "source": "gwu78",
    "platform": "hackernews",
    "points": 96,
    "published_at": "2026-12-08T12:56:20+00:00",
    "summary": ""
  },
  {
    "id": "hn:50833365",
    "domain": "AI 算力 / 半导体",
    "title": "I Love the Nvidia Scandal",
    "url": "https://karlbode.com/i-love-the-nvidia-scandal/",
    "source": "HotGarbage",
    "platform": "hackernews",
    "points": 27,
    "published_at": "2026-12-10T04:08:17+00:00",
    "summary": ""
  },
  {
    "id": "hn:50797401",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia's \"secret agreement\" with Beijing, hidden from the US until last week",
    "url": "https://www.cbsnews.com/news/nvidia-secret-agreement-china-jensen-huang/",
    "source": "mfiguiere",
    "platform": "hackernews",
    "points": 52,
    "published_at": "2026-12-07T16:51:16+00:00",
    "summary": ""
  },
  {
    "id": "hn:50838629",
    "domain": "AI 算力 / 半导体",
    "title": "US charges 3 men with diverting Nvidia GPUs to sell to Megaspeed",
    "url": "https://techcrunch.com/2026/12/08/us-charges-three-men-with-diverting-nvidia-gpus-to-sell-to-megaspeed/",
    "source": "jermaustin1",
    "platform": "hackernews",
    "points": 21,
    "published_at": "2026-12-10T14:25:32+00:00",
    "summary": ""
  },
  {
    "id": "hn:50834079",
    "domain": "AI 算力 / 半导体",
    "title": "Why Nvidia's Business Interests Align with Open-Source AI (Eric S. Raymond)",
    "url": "https://twitter.com/esrtweet/status/2130063069682290955",
    "source": "ryan_j_naughton",
    "platform": "hackernews",
    "points": 19,
    "published_at": "2026-12-10T05:53:06+00:00",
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
    "id": "hn:50835918",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia cuts Jensen Huang's salary to $1 as it acknowledges broader probes",
    "url": "https://www.nbcnews.com/business/corporations/nvidia-cuts-jensen-huangs-salary-1-acknowledges-probes-rcna613779",
    "source": "girish_r",
    "platform": "hackernews",
    "points": 15,
    "published_at": "2026-12-10T09:58:21+00:00",
    "summary": ""
  },
  {
    "id": "hn:50813738",
    "domain": "AI 算力 / 半导体",
    "title": "DOJ Charges Exec Tied to Megaspeed with Smuggling Nvidia Chips",
    "url": "https://www.pbs.org/newshour/nation/chinese-ceo-working-on-behalf-of-megaspeed-diverted-nvidia-ai-chips-to-china-u-s-indictment-alleges",
    "source": "buredoranna",
    "platform": "hackernews",
    "points": 13,
    "published_at": "2026-12-08T20:02:38+00:00",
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
    "id": "hn:50807710",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia lawyer contradicted Jensen Huang on Megaspeed sales",
    "url": "https://www.cnbc.com/2026/12/07/nvidia-tim-teter-congress-jensen-huang.html",
    "source": "Betelbuddy",
    "platform": "hackernews",
    "points": 31,
    "published_at": "2026-12-08T13:07:47+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.eetimes.com/3c-datalec-merger-drives-americas-expansion-from-canada/",
    "domain": "AI 算力 / 半导体",
    "title": "3C Datalec Merger Drives Americas Expansion from Canada",
    "url": "https://www.eetimes.com/3c-datalec-merger-drives-americas-expansion-from-canada/",
    "source": "Gary Hilson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T15:18:13+00:00",
    "summary": "3D Datalec sees skilled labor as the biggest constraint on data center growth, so it plans to train its own engineers in Calgary to serve international customers. The post 3C Datalec Merger Drives Ame"
  },
  {
    "id": "rss:https://www.eetimes.com/connector-selection-for-safety-and-security-systems/",
    "domain": "AI 算力 / 半导体",
    "title": "Connector Selection for Safety and Security Systems",
    "url": "https://www.eetimes.com/connector-selection-for-safety-and-security-systems/",
    "source": "Alan MJ Sundo",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T15:00:00+00:00",
    "summary": "Safety and security equipment depends on connections that maintain power, communications, and fault reporting despite moisture, vibration, temperature changes, and physical interference. Engineers mus"
  },
  {
    "id": "rss:https://www.eetimes.com/google-to-install-quantum-computer-at-mit-in-2028/",
    "domain": "AI 算力 / 半导体",
    "title": "Google to Install Quantum Computer at MIT in 2028",
    "url": "https://www.eetimes.com/google-to-install-quantum-computer-at-mit-in-2028/",
    "source": "Alan Patterson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T09:29:43+00:00",
    "summary": "Google will install its first university-based quantum computing system in MIT’s new Quantum Systems Laboratory by 2028. The post Google to Install Quantum Computer at MIT in 2028 appeared first on EE"
  },
  {
    "id": "rss:https://www.eetimes.com/tesla-spacex-it-made-almost-perfect-sense/",
    "domain": "AI 算力 / 半导体",
    "title": "Tesla & SpaceX: It Made (Almost) Perfect Sense",
    "url": "https://www.eetimes.com/tesla-spacex-it-made-almost-perfect-sense/",
    "source": "Moshe Zalcberg",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T22:00:00+00:00",
    "summary": "SpaceX and Tesla called off their merger over valuation. However, from a chip perspective, the case for combining them still holds, and it would not be the first time that industrial logic lost to oth"
  },
  {
    "id": "rss:https://www.eetimes.com/alpha-and-omega-semiconductors-silicon-carbide-sic-mosfets-and-gan-fets-for-ai-psu-applications/",
    "domain": "AI 算力 / 半导体",
    "title": "Alpha and Omega Semiconductor’s Silicon Carbide (SiC) MOSFETs and GaN FETs for AI PSU Applications",
    "url": "https://www.eetimes.com/alpha-and-omega-semiconductors-silicon-carbide-sic-mosfets-and-gan-fets-for-ai-psu-applications/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T14:59:26+00:00",
    "summary": "Discover AOS SiC MOSFETs and GaN FETs for efficient, high-density AI data center power systems—watch the overview. The post Alpha and Omega Semiconductor&#8217;s Silicon Carbide (SiC) MOSFETs and GaN "
  },
  {
    "id": "rss:https://www.eetimes.com/your-ai-inference-architecture-is-probably-built-for-the-wrong-workload/",
    "domain": "AI 算力 / 半导体",
    "title": "Your AI Inference Architecture Is Probably Built for the Wrong Workload",
    "url": "https://www.eetimes.com/your-ai-inference-architecture-is-probably-built-for-the-wrong-workload/",
    "source": "Sree Ganesan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T13:43:03+00:00",
    "summary": "Audit latency-sensitive AI workloads before buying GPUs; memory placement can drive faster, cheaper inference. The post Your AI Inference Architecture Is Probably Built for the Wrong Workload appeared"
  },
  {
    "id": "rss:https://www.eetimes.com/ambiqs-fumihide-esaka-building-edge-ai-around-energy-efficiency/",
    "domain": "AI 算力 / 半导体",
    "title": "Ambiq’s Fumihide Esaka: Building Edge AI Around Energy Efficiency",
    "url": "https://www.eetimes.com/ambiqs-fumihide-esaka-building-edge-ai-around-energy-efficiency/",
    "source": "Stephen Las Marias",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T08:55:56+00:00",
    "summary": "Fumihide Esaka’s career in the semiconductor industry has taken him through International Rectifier, Nihon Inter Electronics, Transphorm and Ambiq Micro. At Ambiq, where he serves as CEO, the business"
  },
  {
    "id": "rss:https://www.eetimes.com/bmo-demonstrates-quantum-utility-in-machine-learning-feature-selection/",
    "domain": "AI 算力 / 半导体",
    "title": "BMO Demonstrates Quantum Utility in Machine Learning Feature Selection",
    "url": "https://www.eetimes.com/bmo-demonstrates-quantum-utility-in-machine-learning-feature-selection/",
    "source": "Pablo Valerio",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T08:40:04+00:00",
    "summary": "BMO Financial Group reports quantum utility in machine learning, requiring up to 100× fewer samples than classical methods. The post BMO Demonstrates Quantum Utility in Machine Learning Feature Select"
  },
  {
    "id": "rss:https://www.eetimes.com/opticore-rebrands-as-ceres-raises-65m-for-photonic-compute-chips/",
    "domain": "AI 算力 / 半导体",
    "title": "OptiCore Rebrands as Ceres, Raises $65M for Photonic Compute Chips",
    "url": "https://www.eetimes.com/opticore-rebrands-as-ceres-raises-65m-for-photonic-compute-chips/",
    "source": "Sally Ward-Foxton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T19:00:00+00:00",
    "summary": "The photonic compute startup claims technical advantages over earlier approaches. The post OptiCore Rebrands as Ceres, Raises $65M for Photonic Compute Chips appeared first on EE Times."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/pc-cases/fractal-design-torrent-2-mid-tower-case-review",
    "domain": "AI 算力 / 半导体",
    "title": "Fractal Design Torrent 2 mid-tower case review: Larger fans, rear-connect support, and high airflow for air cooling",
    "url": "https://www.tomshardware.com/pc-components/pc-cases/fractal-design-torrent-2-mid-tower-case-review",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T16:30:13+00:00",
    "summary": "The Fractal Torrent 2 mid-tower builds on its air-cooling strengths, with larger pre-installed 200mm front fans and integrated airflow guides, making it an excellent option for air-cooled builds."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/nvidia-warns-it-may-face-export-control-fines-over-shipments-to-taiwan-customer-company-vows-to-self-report-any-violations-says-penalties-reasonably-possible-and-could-be-material",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia warns it may face export control fines over shipments to Taiwan customer",
    "url": "https://www.tomshardware.com/tech-industry/policy/nvidia-warns-it-may-face-export-control-fines-over-shipments-to-taiwan-customer-company-vows-to-self-report-any-violations-says-penalties-reasonably-possible-and-could-be-material",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T16:19:17+00:00",
    "summary": "While investigations about Nvidia’s role in AI chip diversion are still under underway, it seems that the company is preparing for every contingency."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/external-ssds/samsung-portable-ssd-p7-1tb-review",
    "domain": "AI 算力 / 半导体",
    "title": "Samsung Portable SSD P7 1TB review: A bursty, good first impression",
    "url": "https://www.tomshardware.com/pc-components/external-ssds/samsung-portable-ssd-p7-1tb-review",
    "source": "Matt Safford",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T16:00:00+00:00",
    "summary": "Samsung’s Portable SSD P7 impresses in bursty tests and tasks, with speeds near 4,000 MB/s and a lower price than its P9 sibling. But professional users or those who just want sustained speeds may wan"
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/gaming-monitors/asrock-adds-34-inch-400hz-dual-mode-and-two-27-inch-240hz-qhd-monitors-to-phantom-gaming-lineup-1440p-offerings-promise-esports-performance",
    "domain": "AI 算力 / 半导体",
    "title": "ASRock adds 34-inch 400Hz dual-mode and two 27-inch 240Hz QHD monitors to Phantom Gaming lineup",
    "url": "https://www.tomshardware.com/monitors/gaming-monitors/asrock-adds-34-inch-400hz-dual-mode-and-two-27-inch-240hz-qhd-monitors-to-phantom-gaming-lineup-1440p-offerings-promise-esports-performance",
    "source": "Brandon Hill",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T15:30:00+00:00",
    "summary": "ASRock’s headlining monitor is the 400Hz, dual-mode Phantom Gaming PG34QSR"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cpus/hp-confirms-next-gen-amd-zen-6-mobile-processors-will-arrive-by-summer-next-year-elitebook-x-g3-launches-with-amd-and-intel-nova-lake-in-2027",
    "domain": "AI 算力 / 半导体",
    "title": "HP confirms next-gen AMD Zen 6 mobile processors will arrive by summer next year",
    "url": "https://www.tomshardware.com/pc-components/cpus/hp-confirms-next-gen-amd-zen-6-mobile-processors-will-arrive-by-summer-next-year-elitebook-x-g3-launches-with-amd-and-intel-nova-lake-in-2027",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T15:02:43+00:00",
    "summary": "HP confirmed its EliteBook G3a will launch with a next-gen AMD CPU in the summer, finally putting a timeline for AMD's highly-anticipated Zen 6 rollout."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/lawsuit-claims-anthropic-ceo-dario-amodei-admitted-to-authorizing-torrented-music-for-use-training-ai-being-sued-for-usd107-million-over-700-works-identified-as-torrented-with-a-further-20-000-allegedly-illegally-used-for-ai-training",
    "domain": "AI 算力 / 半导体",
    "title": "$107 million lawsuit claims Anthropic CEO Dario Amodei admitted to authorizing torrented music for use training AI",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/lawsuit-claims-anthropic-ceo-dario-amodei-admitted-to-authorizing-torrented-music-for-use-training-ai-being-sued-for-usd107-million-over-700-works-identified-as-torrented-with-a-further-20-000-allegedly-illegally-used-for-ai-training",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T14:20:44+00:00",
    "summary": "Music publishers sued Anthropic after they discovered that their musical works were pirated among the millions of books Anthropic downloaded from LibGen and PiLiMi."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/japanese-rail-company-reveals-3d-printed-earthquake-resistant-railway-platform-modular-design-can-be-built-overnight-made-up-of-just-two-parts",
    "domain": "AI 算力 / 半导体",
    "title": "Japanese rail company reveals 3D-printed earthquake-resistant railway platform",
    "url": "https://www.tomshardware.com/3d-printing/japanese-rail-company-reveals-3d-printed-earthquake-resistant-railway-platform-modular-design-can-be-built-overnight-made-up-of-just-two-parts",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T13:53:31+00:00",
    "summary": "A group of Japanese companies have developed what they claim to be the world’s first 3D printed railway platform."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/nvidia-smuggling-whistleblower-claims-they-were-fired-by-supermicro-a-month-after-raising-export-control-concerns-former-sales-director-was-fired-because-of-subpar-performance-company-claims",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia smuggling whistleblower claims they were fired by Supermicro a month after raising export control concerns",
    "url": "https://www.tomshardware.com/tech-industry/policy/nvidia-smuggling-whistleblower-claims-they-were-fired-by-supermicro-a-month-after-raising-export-control-concerns-former-sales-director-was-fired-because-of-subpar-performance-company-claims",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T13:22:54+00:00",
    "summary": "Joshua Brown claims to have emailed company executives of potential export control violations after it celebrated a deal with the University of Science and Technology of China."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/spacex-wins-vote-for-controversial-usd50-billion-6-gigawatt-colossus-3-ai-data-center-in-arizona-despite-huge-public-opposition-residents-boo-approval-after-nearly-10-hour-hearing-which-saw-concerns-raised-over-water-power-and-wildlife",
    "domain": "AI 算力 / 半导体",
    "title": "SpaceX wins 7-2 zoning vote for $50 billion, 6-gigawatt Colossus 3 AI data center in Arizona despite huge public opposition",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/spacex-wins-vote-for-controversial-usd50-billion-6-gigawatt-colossus-3-ai-data-center-in-arizona-despite-huge-public-opposition-residents-boo-approval-after-nearly-10-hour-hearing-which-saw-concerns-raised-over-water-power-and-wildlife",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T12:35:47+00:00",
    "summary": "A zoning commission in Arizona has given SpaceX approval to use land to build a new six-gigawatt AI data center, despite huge public opposition to the move in a near-10 hour public meeting."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/pc-building/thrifty-homelabber-spends-just-usd385-on-a-massive-25tb-home-server-after-trawling-through-ebay-and-local-markets-for-two-years-system-offers-hybrid-storage-of-20tb-hdd-5tb-ssds-for-media-server-backups-and-games",
    "domain": "AI 算力 / 半导体",
    "title": "Homelabber sources dream 25TB home server for less than $385 by scouring eBay and local markets for two years",
    "url": "https://www.tomshardware.com/desktops/pc-building/thrifty-homelabber-spends-just-usd385-on-a-massive-25tb-home-server-after-trawling-through-ebay-and-local-markets-for-two-years-system-offers-hybrid-storage-of-20tb-hdd-5tb-ssds-for-media-server-backups-and-games",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T11:59:00+00:00",
    "summary": "A Redditor has shared their budget home server setup, which has brought online 25TB mixed SSD/HDD storage for under $385."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/score-a-usd396-discount-on-a-1440p-gaming-pc-with-rtx-5060-ti-16gb-and-32gb-ddr5-right-now-20-core-intel-cpu-and-a-1tb-ssd-round-off-powerful-abs-machine-now-usd1-804",
    "domain": "AI 算力 / 半导体",
    "title": "Score a $396 discount on a 1440p gaming PC with RTX 5060 Ti 16GB and 32GB DDR5 right now",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/score-a-usd396-discount-on-a-1440p-gaming-pc-with-rtx-5060-ti-16gb-and-32gb-ddr5-right-now-20-core-intel-cpu-and-a-1tb-ssd-round-off-powerful-abs-machine-now-usd1-804",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T11:07:56+00:00",
    "summary": "This ABS Flux II Aqua gaming PC deal unlocks 1440p and 4K gameplay for just $1,804.05. This pre-built comes with a 20-core Intel CPU, an Nvidia GeForce RTX 5060 Ti 16GB, a 1TB SSD, and 32GB of DDR5 RA"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/rapidus-teams-up-with-nvidia-to-challenge-tsmc-japan-backed-startup-to-focus-on-speed-instead-of-volume",
    "domain": "AI 算力 / 半导体",
    "title": "Rapidus teams up with Nvidia to challenge TSMC — Japan-backed startup to focus on speed instead of volume",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/rapidus-teams-up-with-nvidia-to-challenge-tsmc-japan-backed-startup-to-focus-on-speed-instead-of-volume",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T11:00:00+00:00",
    "summary": "The foundry wants to use a digital twin in an effort to cut the time needed to bring chips to market."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/buying-used-pc-hardware-can-save-you-money-amid-rising-prices-heres-how-to-avoid-costly-mistakes",
    "domain": "AI 算力 / 半导体",
    "title": "Buying used PC hardware can save you money amid rising prices — here's how to avoid costly mistakes",
    "url": "https://www.tomshardware.com/pc-components/buying-used-pc-hardware-can-save-you-money-amid-rising-prices-heres-how-to-avoid-costly-mistakes",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T11:00:00+00:00",
    "summary": "Buying parts for a PC, especially at the top end, is becoming prohibitively expensive. Navigating the second-hand market can deliver the performance you need for far less, as long as you know how to s"
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/pc-gaming/nvidias-reflex-2-with-frame-warp-latency-reduction-tech-finally-debuts-in-the-finals-reprojection-powered-technique-arrives-nearly-two-years-after-its-announcement",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia's Reflex 2 with Frame Warp latency-reduction tech finally debuts in The Finals",
    "url": "https://www.tomshardware.com/video-games/pc-gaming/nvidias-reflex-2-with-frame-warp-latency-reduction-tech-finally-debuts-in-the-finals-reprojection-powered-technique-arrives-nearly-two-years-after-its-announcement",
    "source": "Jeffrey Kampman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T10:41:38+00:00",
    "summary": "Nvidia's Reflex 2 with Frame Warp latency-reduction tech launches today in free-to-play shooter The Finals, almost two years after its announcement at CES 2025."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/big-tech/nvidia-creates-in-house-intelligence-team-to-try-to-beat-investigative-reporters-to-the-punch-general-counsel-tim-teter-hopes-gins-will-interdict-and-intercept-future-stories",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia creates in-house intelligence team to try to beat investigative reporters to the punch",
    "url": "https://www.tomshardware.com/tech-industry/big-tech/nvidia-creates-in-house-intelligence-team-to-try-to-beat-investigative-reporters-to-the-punch-general-counsel-tim-teter-hopes-gins-will-interdict-and-intercept-future-stories",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T10:00:00+00:00",
    "summary": "Testifying before Congress, Nvidia general counsel Tim Teter says its new GINS team will move faster than investigative reporters to \"hopefully interdict and intercept\" future stories."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/global-retail-ssd-shipments-fell-19-percent-in-2025-amid-sky-high-nand-prices-seven-of-the-top-10-brands-are-now-chinese-as-smaller-firms-get-pushed-out",
    "domain": "AI 算力 / 半导体",
    "title": "Global retail SSD shipments fell 19% in 2025 amid sky-high NAND prices",
    "url": "https://www.tomshardware.com/pc-components/ssds/global-retail-ssd-shipments-fell-19-percent-in-2025-amid-sky-high-nand-prices-seven-of-the-top-10-brands-are-now-chinese-as-smaller-firms-get-pushed-out",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T22:30:00+00:00",
    "summary": "Retail SSD shipments worldwide took a 19% year-on-year hit thanks to high chip prices, lower demand, and NAND factories' continued focus on the enterprise space"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/asml-warns-of-unintended-consequences-if-us-passes-tighter-export-controls-proposed-rules-threaten-16-percent-of-companys-revenue-from-china",
    "domain": "AI 算力 / 半导体",
    "title": "ASML warns of ‘unintended consequences’ if US passes tighter export controls",
    "url": "https://www.tomshardware.com/tech-industry/policy/asml-warns-of-unintended-consequences-if-us-passes-tighter-export-controls-proposed-rules-threaten-16-percent-of-companys-revenue-from-china",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T22:00:00+00:00",
    "summary": "The MATCH Act has ASML concerned that it will lose control of its equipment deployed in China."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/nvidia-admits-company-didnt-follow-policy-reporting-relationships-as-ajay-puri-marriage-to-supermicro-executive-scrutinized-company-has-delayed-its-quarterly-filing-over-material-weaknesses-in-its-internal-control-over-financial-reporting",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia admits company didn’t follow policy reporting relationships as Ajay Puri marriage to Supermicro executive scrutinized",
    "url": "https://www.tomshardware.com/tech-industry/policy/nvidia-admits-company-didnt-follow-policy-reporting-relationships-as-ajay-puri-marriage-to-supermicro-executive-scrutinized-company-has-delayed-its-quarterly-filing-over-material-weaknesses-in-its-internal-control-over-financial-reporting",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T21:30:00+00:00",
    "summary": "Nvidia also delayed the filing of its December quarterly financial report because of 'material weaknesses in its internal control over financial reporting.'"
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/lego-is-mass-producing-3d-printed-pieces-to-add-to-its-sets-next-offering-includes-nylon-3d-printed-functional-clock-piece-with-moving-hands",
    "domain": "AI 算力 / 半导体",
    "title": "Lego is mass-producing 3D-printed pieces to add to its sets",
    "url": "https://www.tomshardware.com/3d-printing/lego-is-mass-producing-3d-printed-pieces-to-add-to-its-sets-next-offering-includes-nylon-3d-printed-functional-clock-piece-with-moving-hands",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T21:00:00+00:00",
    "summary": "LEGO's upcoming Clock Tower set will be the third mass-produced set to have a 3D-printed piece, solidifying the manufacturing method as part of LEGO's repertoire."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/kodak-brings-back-100-year-old-microfilm-to-preserve-records-from-ai-cyberattacks-new-products-will-provide-centuries-of-record-keeping-for-government-agencies-universities-and-libraries",
    "domain": "AI 算力 / 半导体",
    "title": "Kodak bringing back 100-year-old microfilm to preserve records from AI cyberattacks",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/kodak-brings-back-100-year-old-microfilm-to-preserve-records-from-ai-cyberattacks-new-products-will-provide-centuries-of-record-keeping-for-government-agencies-universities-and-libraries",
    "source": "Stephen Warwick",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T17:41:23+00:00",
    "summary": "Kodak is bringing back microfilm for long-term records preservation in the face of AI cyberattacks."
  },
  {
    "id": "hn:50810966",
    "domain": "大厂 AI 动态",
    "title": "Nano Banana 3",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/",
    "source": "ollin",
    "platform": "hackernews",
    "points": 1306,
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
    "id": "hn:50838361",
    "domain": "大厂 AI 动态",
    "title": "AlphaFold Kinome: Mapping the internal wiring of the cell",
    "url": "https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/",
    "source": "acossta",
    "platform": "hackernews",
    "points": 168,
    "published_at": "2026-12-10T14:04:16+00:00",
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
    "id": "hn:50841026",
    "domain": "大厂 AI 动态",
    "title": "Gemini Transcribe 1",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/",
    "source": "acossta",
    "platform": "hackernews",
    "points": 76,
    "published_at": "2026-12-10T17:17:34+00:00",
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
    "id": "rss:https://www.theverge.com/gadgets/1053737/xbox-series-x-x25-25th-anniversary-translucent-console-invite-restock-availability",
    "domain": "大厂 AI 动态",
    "title": "Microsoft’s 25th anniversary Xbox Series X is available by invite again",
    "url": "https://www.theverge.com/gadgets/1053737/xbox-series-x-x25-25th-anniversary-translucent-console-invite-restock-availability",
    "source": "Brad Bourque",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T17:55:08+00:00",
    "summary": "Microsoft is celebrating 25 years of Xbox with translucent green gaming gear that harkens back to the original Xbox, but the most sought-after item is arguably the special edition Xbox Series X. Thank"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1053594/explainer-cryptography-terms-elliptic-curve-post-quantum-ai",
    "domain": "大厂 AI 动态",
    "title": "Cryptography for normies",
    "url": "https://www.theverge.com/tech/1053594/explainer-cryptography-terms-elliptic-curve-post-quantum-ai",
    "source": "Yael Grauer",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T17:37:01+00:00",
    "summary": "Last week, the federal government said that AI companies had found weaknesses in some of the cryptography that protects the internet. Details have been spotty. With a seemingly never-ending slew of go"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1053471/sony-wh-1000xm4c-noise-canceling-headphones-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "Sony’s XM4C headphones are cheaper now than they were on Black Friday",
    "url": "https://www.theverge.com/gadgets/1053471/sony-wh-1000xm4c-noise-canceling-headphones-deal-sale",
    "source": "Sheena Vasani",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T17:30:00+00:00",
    "summary": "If you missed out on Sony’s excellent headphone deals during Black Friday, you’re in luck. The recently released WH-1000XM4C are now available at Amazon in all three colors for an all-time low of $168"
  },
  {
    "id": "rss:https://www.theverge.com/policy/1053752/fcc-brendan-carr-china-bans",
    "domain": "大厂 AI 动态",
    "title": "FCC Chair Brendan Carr indicates more China tech bans are coming",
    "url": "https://www.theverge.com/policy/1053752/fcc-brendan-carr-china-bans",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T17:01:08+00:00",
    "summary": "Federal Communications Commission Chair Brendan Carr is planning to block the import of even more tech products from China and other countries \"into next year and next year,\" as reported earlier by Re"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1053739/apple-iphone-managed-financing-disable-apps",
    "domain": "大厂 AI 动态",
    "title": "Apple’s new ‘managed financing’ will disable iPhone apps if you don’t pay on time",
    "url": "https://www.theverge.com/tech/1053739/apple-iphone-managed-financing-disable-apps",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T16:50:15+00:00",
    "summary": "iPhones purchased through Apple's new \"Managed Financing\" program may flip to a Restricted Mode that disables apps if a customer misses a payment, according to a support document on its website. If Re"
  },
  {
    "id": "rss:https://www.theverge.com/streaming/1053585/youtube-books-section-launch",
    "domain": "大厂 AI 动态",
    "title": "YouTube’s new hub is all about books",
    "url": "https://www.theverge.com/streaming/1053585/youtube-books-section-launch",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T16:00:00+00:00",
    "summary": "YouTube is rolling out a new space dedicated to book-related videos and audiobooks. The new youtube.com/books section organizes audiobooks into genres and makes it easier to find creator-hosted book c"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1053642/logitech-superstrike-mouse-pebblebee-hoto-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "Logitech’s Pro X2 Superstrike is a great PC gaming gift that’s $50 off",
    "url": "https://www.theverge.com/gadgets/1053642/logitech-superstrike-mouse-pebblebee-hoto-deal-sale",
    "source": "Cameron Faulkner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T15:58:54+00:00",
    "summary": "The G Pro X2 Superstrike from Logitech is one of the coolest gaming mice around, though its understated design doesn’t really tease at what makes it special. Under its main mouse buttons are haptics a"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1021917/best-gifts-for-travelers-2026",
    "domain": "大厂 AI 动态",
    "title": "The Verge’s 2026 holiday gift guide for travelers",
    "url": "https://www.theverge.com/gadgets/1021917/best-gifts-for-travelers-2026",
    "source": "Ryan Waniata",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T15:00:00+00:00",
    "summary": "Everyone has that traveler in their life. That person who feels more at home on a 14-hour train ride than a quiet Sunday on the couch. They speak multiple languages, have a gut like a goat, and make f"
  },
  {
    "id": "rss:https://www.theverge.com/podcast/1049441/anthropic-ai-structure-noah-feldman-corporate-governance-ipo-control-dario-amodei",
    "domain": "大厂 AI 动态",
    "title": "Meet the man who designed Anthropic’s wild corporate structure",
    "url": "https://www.theverge.com/podcast/1049441/anthropic-ai-structure-noah-feldman-corporate-governance-ipo-control-dario-amodei",
    "source": "Nilay Patel",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T15:00:00+00:00",
    "summary": "Today, I&#8217;m talking with Noah Feldman, the Harvard Law professor who helped design Anthropic&#8217;s extremely unusual corporate structure, which features a Long-Term Benefit Trust (LTBT) that ca"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1053563/google-gemini-for-home-assistant-remember-saved-info",
    "domain": "大厂 AI 动态",
    "title": "You can now ask Gemini for Home to remember things you might forget",
    "url": "https://www.theverge.com/tech/1053563/google-gemini-for-home-assistant-remember-saved-info",
    "source": "Andrew Liszewski",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T14:33:51+00:00",
    "summary": "The next bi-weekly update for Google Home and Gemini for Home was announced yesterday. In addition to Google expanding early access for Gemini for Home to more countries including Brazil, India, and S"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/10/google-updates-its-shopping-protocol-to-let-users-buy-directly-from-youtube-ads/",
    "domain": "大厂 AI 动态",
    "title": "Google updates its shopping protocol to let users buy directly from YouTube ads",
    "url": "https://techcrunch.com/2026/12/10/google-updates-its-shopping-protocol-to-let-users-buy-directly-from-youtube-ads/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T17:00:00+00:00",
    "summary": "Users will be able to check out from YouTube mobile and TV in the U.S. in a few steps."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/10/instinct-brings-its-ai-agent-to-google-messages-with-rcs-support/",
    "domain": "大厂 AI 动态",
    "title": "Instinct brings its AI agent to Google Messages with RCS support",
    "url": "https://techcrunch.com/2026/12/10/instinct-brings-its-ai-agent-to-google-messages-with-rcs-support/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T16:39:55+00:00",
    "summary": "The AI assistant is expanding its reach through a Google partnership that lets users interact with it via RCS, with no new app to download."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/10/meta-adds-paid-plan-to-edits-with-more-storage-and-higher-ai-limits/",
    "domain": "大厂 AI 动态",
    "title": "Meta adds paid plan to Edits with more storage and higher AI limits",
    "url": "https://techcrunch.com/2026/12/10/meta-adds-paid-plan-to-edits-with-more-storage-and-higher-ai-limits/",
    "source": "Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T16:00:00+00:00",
    "summary": "Meta video editing app will also offer a free tier called Edits Cloud, which includes 10GB of storage."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/10/muse-now-integrates-with-adobe-hubspot-and-more-business-platforms/",
    "domain": "大厂 AI 动态",
    "title": "Muse now integrates with Adobe, HubSpot, and more business platforms",
    "url": "https://techcrunch.com/2026/12/10/muse-now-integrates-with-adobe-hubspot-and-more-business-platforms/",
    "source": "Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T16:00:00+00:00",
    "summary": "Muse already works with dozens of other popular business apps like Shopify and Slack, and will now also connect to Adobe, Airtable, Gusto, Hootsuite, HubSpot, Xero, and Zendesk."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/10/sunflowers-ai-email-app-is-designed-to-make-your-inbox-a-calmer-place/",
    "domain": "大厂 AI 动态",
    "title": "Sunflower’s AI email app is designed to make your inbox a calmer place",
    "url": "https://techcrunch.com/2026/12/10/sunflowers-ai-email-app-is-designed-to-make-your-inbox-a-calmer-place/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T15:20:13+00:00",
    "summary": "With $4.2 million in seed funding, Sunflower uses AI to personalize your inbox, reduce clutter, and help you respond to emails in your own voice."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/10/nscales-anthropic-data-center-on-hold-as-nvidias-austerity-bites/",
    "domain": "大厂 AI 动态",
    "title": "Nscale’s Anthropic data center on hold as Nvidia’s austerity bites",
    "url": "https://techcrunch.com/2026/12/10/nscales-anthropic-data-center-on-hold-as-nvidias-austerity-bites/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T14:58:02+00:00",
    "summary": "Nvidia's austerity era appears to be hitting Nscale, which says its halting construction at a data center being built for Anthropic."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/10/tesla-supercharging-veterans-raise-20m-to-power-evs-robotaxis-and-ai/",
    "domain": "大厂 AI 动态",
    "title": "Tesla Supercharging veterans raise $20M to power EVs, robotaxis and AI data centers",
    "url": "https://techcrunch.com/2026/12/10/tesla-supercharging-veterans-raise-20m-to-power-evs-robotaxis-and-ai/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T14:00:00+00:00",
    "summary": "Hubber, a London-based startup, is building out members-only sites called PowerHubs, which are equipped with ultra-rapid charging bays that can deliver up to 600 kilowatts of power."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/10/government-immigration-systems-around-the-world-exposed-millions-of-peoples-passports-and-travel-data/",
    "domain": "大厂 AI 动态",
    "title": "Government immigration systems around the world exposed millions of people’s passports and travel data",
    "url": "https://techcrunch.com/2026/12/10/government-immigration-systems-around-the-world-exposed-millions-of-peoples-passports-and-travel-data/",
    "source": "Zack Whittaker",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T13:00:08+00:00",
    "summary": "A security researcher found several countries' immigration systems exposed to the web. The bugs, now fixed, spilled millions of people's records online."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/10/palantir-alums-hit-1-35b-valuation-betting-on-what-ai-coding-tools-miss/",
    "domain": "大厂 AI 动态",
    "title": "Palantir alums hit $1.35B valuation betting on what AI coding tools miss",
    "url": "https://techcrunch.com/2026/12/10/palantir-alums-hit-1-35b-valuation-betting-on-what-ai-coding-tools-miss/",
    "source": "Jagmeet Singh",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T13:00:00+00:00",
    "summary": "Conduct's valuation has jumped 4.5-fold in less than six months as investors double down on AI-driven software modernization for enterprises."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/10/uber-launches-ev-charging-feature-to-get-more-drivers-to-go-electric/",
    "domain": "大厂 AI 动态",
    "title": "Uber launches EV charging features to get more drivers to go electric",
    "url": "https://techcrunch.com/2026/12/10/uber-launches-ev-charging-feature-to-get-more-drivers-to-go-electric/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T13:00:00+00:00",
    "summary": "The Charge with Uber feature lets drivers find available chargers, compare prices, initiate charging sessions, and pay for them, all within the Uber Driver app."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/09/nothing-plans-to-be-more-than-a-challenger-in-ai-wearables-says-carl-pei/",
    "domain": "大厂 AI 动态",
    "title": "Nothing plans to be more than a challenger in AI wearables, says Carl Pei",
    "url": "https://techcrunch.com/2026/12/09/nothing-plans-to-be-more-than-a-challenger-in-ai-wearables-says-carl-pei/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-10T02:00:00+00:00",
    "summary": "Pei said that Nothing is not an AI-native company yet in its processes and he wants it to move faster."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/09/former-product-chief-at-x-launches-trust-infrastructure-startup-called-foil/",
    "domain": "大厂 AI 动态",
    "title": "Former product chief at X launches trust infrastructure startup called Foil",
    "url": "https://techcrunch.com/2026/12/09/former-product-chief-at-x-launches-trust-infrastructure-startup-called-foil/",
    "source": "Lucas Ropek",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T22:26:39+00:00",
    "summary": "A new startup seeks to help companies tell the difference between good bots and bad bots, as agents increasingly become integrated into the flow of digital life."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/09/ai-drug-discovery-startup-valkai-hits-1-5b-valuation-after-checks-from-sequoia-index-a16z/",
    "domain": "大厂 AI 动态",
    "title": "AI drug discovery startup Valkai hits $1.5B valuation after checks from Sequoia, Index, a16z",
    "url": "https://techcrunch.com/2026/12/09/ai-drug-discovery-startup-valkai-hits-1-5b-valuation-after-checks-from-sequoia-index-a16z/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T22:19:32+00:00",
    "summary": "Valkai, a startup run by 29-year-old Vignesh Rajendran, announced a Series B round of funding on Wednesday that values the nearly two-year-old company at $1.5 billion."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/09/nvidia-has-reduced-jensen-huangs-salary-to-1/",
    "domain": "大厂 AI 动态",
    "title": "Nvidia has reduced CEO Jensen Huang’s salary to $1",
    "url": "https://techcrunch.com/2026/12/09/nvidia-has-reduced-jensen-huangs-salary-to-1/",
    "source": "Russell Brandom",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T21:48:56+00:00",
    "summary": "In an 8-K notice filed after the closing bell on Wednesday, the company announced that CEO Jensen Huang's salary would be reduced to $1 through the end of the fiscal year."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/09/oura-faces-u-s-patent-setback-in-smart-ring-battle-with-ultrahuman/",
    "domain": "大厂 AI 动态",
    "title": "Oura faces U.S. patent setback in smart ring battle with Ultrahuman",
    "url": "https://techcrunch.com/2026/12/09/oura-faces-u-s-patent-setback-in-smart-ring-battle-with-ultrahuman/",
    "source": "Jagmeet Singh",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T21:43:58+00:00",
    "summary": "A foundational U.S. patent office decision has gone against Oura, but it doesn't automatically cancel the U.S. import ban on Ultrahuman's Ring Air. Oura says it will appeal if necessary."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/09/world-mechanics-launches-with-30-million-to-peer-inside-the-ai-that-powers-robots/",
    "domain": "大厂 AI 动态",
    "title": "World Mechanics launches with $30 million to peer inside the AI that powers robots",
    "url": "https://techcrunch.com/2026/12/09/world-mechanics-launches-with-30-million-to-peer-inside-the-ai-that-powers-robots/",
    "source": "Tim Fernholz",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T21:17:22+00:00",
    "summary": "A neolab says it will go deep inside neural networks to understand how generative AI understands the physical world."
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
    "points": 26,
    "published_at": "2026-12-10T13:50:06+00:00",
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
    "id": "hn:50833479",
    "domain": "金融",
    "title": "A bill to provide for federal oversight of frontier AI [pdf]",
    "url": "https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf",
    "source": "freakynit",
    "platform": "hackernews",
    "points": 401,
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
    "points": 372,
    "published_at": "2026-12-07T12:12:10+00:00",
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
    "id": "hn:50823465",
    "domain": "金融",
    "title": "Tesla is losing its Fremont racism trial, and damages are uncapped",
    "url": "https://electrek.co/2026/12/03/tesla-fremont-racism-trial-tentative-ruling-standard-operating-procedure/",
    "source": "ohjeez",
    "platform": "hackernews",
    "points": 52,
    "published_at": "2026-12-09T15:06:36+00:00",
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
