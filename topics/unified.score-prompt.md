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

- 今日日期：`2026-12-06`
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
  "date": "2026-12-06",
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
    "points": 2196497,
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
    "points": 1537524,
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
    "points": 1523859,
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
    "points": 920799,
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
    "points": 771760,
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
    "points": 606911,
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
    "points": 598674,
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
    "points": 503366,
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
    "points": 501707,
    "published_at": "2026-11-08T09:14:07+00:00",
    "summary": "最近Claude桌面端（Claude Desktop） 有了一大波功能更新。随着一步步的迭代，它已经把 Claude Code 的编程、Claude Design 的设计，以及 Claude Cowork 的办公等核心能力，全部收入了同一个桌面客户端，特别是Claude Code已经从原本黑乎乎的命令行工具，进化成了桌面客户端的完全体形态。再搭配上超强的Opus5.5 模型，已经能称得上是地表顶级"
  },
  {
    "id": "bvid:BV1vF1Mz5EEz",
    "domain": "AI",
    "title": "vibe coding焚诀",
    "url": "http://www.bilibili.com/video/av117693243989737",
    "source": "程序员牛牛学长",
    "platform": "bilibili",
    "points": 450019,
    "published_at": "2026-12-02T10:55:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV13YRjBTEPb",
    "domain": "AI",
    "title": "Hermes Agent零基础、保姆级教程，小白也能轻松玩转",
    "url": "http://www.bilibili.com/video/av116503638706867",
    "source": "iwenwiki",
    "platform": "bilibili",
    "points": 442661,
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
    "points": 438557,
    "published_at": "2025-04-23T02:00:20+00:00",
    "summary": "【配套资料】关注公众号：尚硅谷教育，回复“大模型”免费获取\n【课程简介】对于程序员，MCP必知必学，Java+SpringAI / LangChain / LangChain4J+MCP，一旦掌握AI智能落地项目，会大大增加在就业市场的竞争力！"
  },
  {
    "id": "bvid:BV1VC7g6vE9f",
    "domain": "AI",
    "title": "Vibe Coding是什么？从AI模型、Agent到工作流，彻底搞懂AI编程工具",
    "url": "http://www.bilibili.com/video/av116796937997854",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 383220,
    "published_at": "2026-06-25T09:00:00+00:00",
    "summary": "作者知识星球：https://t.zsxq.com/ubYr8\n作者的第一个VibeCoding：https://github.com/cradiator/memory_map_visualizer"
  },
  {
    "id": "bvid:BV1qJs16WEJj",
    "domain": "AI",
    "title": "今天体验的人生副本是:沉迷vibe coding走火入魔的AI嘉豪",
    "url": "http://www.bilibili.com/video/av117635899524333",
    "source": "vibe睦头人",
    "platform": "bilibili",
    "points": 370572,
    "published_at": "2026-11-18T06:01:48+00:00",
    "summary": "ai生成，仅供娱乐，如有雷同，纯属巧合（（"
  },
  {
    "id": "bvid:BV1vG8QzcE5X",
    "domain": "AI",
    "title": "Claude使用指南，claude code零基础教程，claude code安装配置到实战",
    "url": "http://www.bilibili.com/video/av114933744272468",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 359594,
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
    "points": 339481,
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
    "points": 312761,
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
    "points": 247614,
    "published_at": "2026-06-02T05:57:01+00:00",
    "summary": "【2026最新版】这绝对是B站讲的最好的Cursor全流程实战教程， 全程干货无废话，学完即就业！\n视频教程 附 所需源码 文档 软件"
  },
  {
    "id": "bvid:BV1TTR8BaEnL",
    "domain": "AI",
    "title": "Claude Code 零基础终极教程：安装、换模型、插件、Hooks、Skills、Subagents、实战项目一次讲透！",
    "url": "http://www.bilibili.com/video/av116529475622752",
    "source": "木子不写代码",
    "platform": "bilibili",
    "points": 221455,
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
    "points": 188547,
    "published_at": "2025-04-18T12:48:54+00:00",
    "summary": "MCPPPPPPPPPPPPPPPPPPPP"
  },
  {
    "id": "bvid:BV16zPuzHE9n",
    "domain": "AI",
    "title": "Vibe Coding快速入门-喂饭级实操课（9节完）",
    "url": "http://www.bilibili.com/video/av116154538398331",
    "source": "桥哥聊AI",
    "platform": "bilibili",
    "points": 167106,
    "published_at": "2026-03-01T15:14:36+00:00",
    "summary": "1、认识Vibe Coding\n2、入门指南（零基础能学吗？学完后能做什么？）\n3、工具与实践（推荐工具&amp;动手写一个移动端网站）\n4、实操微调（修改页面中图片和文字，有点进阶）\n5、部署云端，让别人看到你的作品"
  },
  {
    "id": "bvid:BV1oG3w6wEZB",
    "domain": "AI",
    "title": "【Codex入门】10分钟速通Codex搞定Vibe Coding!",
    "url": "http://www.bilibili.com/video/av116992023462138",
    "source": "学姐潇潇",
    "platform": "bilibili",
    "points": 164255,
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
    "points": 162638,
    "published_at": "2025-02-18T13:13:51+00:00",
    "summary": "我试用了几十种AI编程辅助工具，找到了其中三个免费，并且效果最好的方案。 本期视频就来跟大家分享一下。视频中间会穿插很多AI编程工具的使用技巧，还有看待AI编程的一些个人思考。本期视频没有广告都是个人的经验干货，废话不多说我们直接开始。"
  },
  {
    "id": "bvid:BV1VL3F6pE9K",
    "domain": "AI",
    "title": "0基础入门智能体agent测试：AI测试基础+AI智能体(Agent)测试从零入门全攻略，2026最新版！",
    "url": "http://www.bilibili.com/video/av116991151113881",
    "source": "黑马测试",
    "platform": "bilibili",
    "points": 131075,
    "published_at": "2026-07-27T09:19:37+00:00",
    "summary": "还在卷传统软件测试？2026年必学的AI智能体(Agent)测试来了！本期视频专为0基础小白打造，从软件测试基础讲起...若要本视频配套资源笔记可加up主企微（请看置顶留言最后一句话）。"
  },
  {
    "id": "bvid:BV1woHQ6kEtv",
    "domain": "AI",
    "title": "【2026最新版】Workbuddy财务自动化办公实战教程，搭建数字员工，能够秒做账、报税、报销、出报表、做财务分析、编制预算、处理合并报表",
    "url": "http://www.bilibili.com/video/av117404038466491",
    "source": "Max极客菌",
    "platform": "bilibili",
    "points": 113561,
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
    "points": 94434,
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
    "points": 80980,
    "published_at": "2026-10-02T09:25:00+00:00",
    "summary": "本套教程专门为零基础学员而制，全程干货无废话，喜欢的小伙伴记得点赞三连喔 ~"
  },
  {
    "id": "bvid:BV1c8NFzhEMi",
    "domain": "AI",
    "title": "一个CLI干掉所有MCP工具，省99%的token mcp2cli",
    "url": "http://www.bilibili.com/video/av116204349953548",
    "source": "探索未至之境",
    "platform": "bilibili",
    "points": 64654,
    "published_at": "2026-03-10T10:18:17+00:00",
    "summary": "深度解析GitHub热门项目mcp2cli——一个能把任何MCP服务器或OpenAPI规范变成命令行工具的Python项目。它用&quot;懒发现&quot;机制，把MCP协议的token浪费从数十万降到几千，节省高达99%。整个核心实现只有一个Python文件，却支持三种接入模式、OAuth认证和智能缓存。发布仅一天就获得372颗星，但社区也有激烈争议：CLI真的能取代MCP吗？准确率会不会受影"
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 53979,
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
    "points": 51021,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV1BygA6KEAi",
    "domain": "AI",
    "title": "DeepSeek Harness + ComfyUI：Agent开始自己跑AI工作流了！",
    "url": "http://www.bilibili.com/video/av117093508910174",
    "source": "啦啦啦的小黄瓜",
    "platform": "bilibili",
    "points": 42800,
    "published_at": "2026-08-14T11:01:16+00:00",
    "summary": "小助理联系方式：zhuli240614\nComfyUI节点详解网址：uinodes.com，网站使用教程：\n[ComfyUI]全网最详细节点测试以及参数详解，近千节点持续更新，纯干货教程总结梳理。\n\nMiniMax Music3模型以及工作流：https://pan.quark.cn/s/f19f1109a481\n所有模型以及工作流分享：https://pan.quark.cn/s/ef8c640"
  },
  {
    "id": "bvid:BV1XiD5BQEAj",
    "domain": "AI",
    "title": "Claude Code 接入微信、一行命令把Claude Code装进微信、保姆级教程、微信支持Claude Code（cc-connect）远程开发",
    "url": "http://www.bilibili.com/video/av116350093694897",
    "source": "下班学AI",
    "platform": "bilibili",
    "points": 41810,
    "published_at": "2026-04-05T04:02:16+00:00",
    "summary": "【别再看电脑了！】一行命令，让Claude Code实现远程调用🔥\n还在守着电脑终端敲Prompt？太Low了！今天手把手教你用 cc-connect 把Claude Code接入即时通讯工具，实现远程开发。\n👉 本期视频你将学到：\n1️⃣ 一行命令极速部署，无需复杂后端\n2️⃣ 手机端直接操控：发语音、发文字，AI帮你写代码、修Bug\n3️⃣ 远程开发实战：躺在沙发上用手机调优项目\n从此手机就是"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 39625,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30039,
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
    "id": "bvid:BV1wmkCzEE4F",
    "domain": "AI",
    "title": "劝退！！普通人千万别碰WorkBuddy，骂醒一个是一个！！！（AI设计/开发/办公）",
    "url": "http://www.bilibili.com/video/av117722134352263",
    "source": "哔哩AI资源库",
    "platform": "bilibili",
    "points": 27754,
    "published_at": "2026-12-03T11:34:04+00:00",
    "summary": "从安装到实战，每一步都带实操。你不需要任何基础，跟着点就行。\n如果视频对你有用的话请 一键三连【长按点赞】支持一下UP哦，拜托(^人^)这对我真的很重要！"
  },
  {
    "id": "bvid:BV1VqHM6iEXn",
    "domain": "AI",
    "title": "从零实现自己的agent第十一期：多agent协作",
    "url": "http://www.bilibili.com/video/av117496514418485",
    "source": "小单说AI",
    "platform": "bilibili",
    "points": 24546,
    "published_at": "2026-10-25T02:00:00+00:00",
    "summary": "源码地址放这里了：\n📦 教学仓库：https:// github.com/TheSyart/claude-agent-examples\n⚔️ 实战项目：https://github.com/TheSyart/emperor-agent\n我会持续更新 Agent 教学与实战内容。\n觉得有用的话，帮忙点个 Star ⭐\n谢谢大家支持。"
  },
  {
    "id": "bvid:BV1wMsF6NEX9",
    "domain": "AI",
    "title": "【吴恩达】全159集（完整版）耗时一个月整理的Vibe Coding课程，从入门到进阶，详细讲解，通俗易懂，适合所有零基础新人小白学习，学完即可就业！！！",
    "url": "http://www.bilibili.com/video/av117624105147913",
    "source": "吴恩达Agentic",
    "platform": "bilibili",
    "points": 23410,
    "published_at": "2026-11-16T03:57:37+00:00",
    "summary": "视频来源：DeepLearning.AI\n本课程我们将学习到：\n解决 AI 写代码无规范、项目混乱、新旧代码无法兼容、迭代失控等痛点，完整演示一套标准化 AI 软件开发流水线：从环境初始化、项目章程、功能规范编写，到 AI 自动编码、自动化校验、多轮需求迭代、MVP 交付，最后讲解遗留项目改造、自定义工作流、可替换编码 Agent 底层设计，全程带完整项目实操。"
  },
  {
    "id": "bvid:BV1njtUeeE56",
    "domain": "AI",
    "title": "Unity + Cursor AI编程，让AI帮你写代码",
    "url": "http://www.bilibili.com/video/av113179434683184",
    "source": "Cool灬浩",
    "platform": "bilibili",
    "points": 22888,
    "published_at": "2024-09-22T05:02:40+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1CV1szzEV4",
    "domain": "AI",
    "title": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！",
    "url": "http://www.bilibili.com/video/av117686885424495",
    "source": "Agent全栈开发-",
    "platform": "bilibili",
    "points": 19028,
    "published_at": "2026-11-27T06:07:05+00:00",
    "summary": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！"
  },
  {
    "id": "bvid:BV1B4sL6TEFZ",
    "domain": "AI",
    "title": "MCP + GG修改器：让 AI 帮我实现游戏穿墙！",
    "url": "http://www.bilibili.com/video/av117615867534303",
    "source": "安卓破解君",
    "platform": "bilibili",
    "points": 18386,
    "published_at": "2026-11-14T17:05:49+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV11aYs6PE2p",
    "domain": "AI",
    "title": "AI Agent接入Photoshop：MCP 实现自然语言修图",
    "url": "http://www.bilibili.com/video/av117239051323475",
    "source": "W不懂跨境",
    "platform": "bilibili",
    "points": 17685,
    "published_at": "2026-09-09T03:54:24+00:00",
    "summary": "本期教程介绍 Photoshop MCP 的安装与配置，并演示如何将 AI Agent 接入 Photoshop，通过 MCP 调用 Photoshop 工具，实现自然语言控制与自动修图。\n\n最大的特点，也是大家都关心的问题：\n1、整个过程不需要Adobe Developer 账号。\n2、不需要购买额外的 AI 服务。\n3、不要求 Photoshop 必须为正版\n4、支持所有的 Photoshop"
  },
  {
    "id": "bvid:BV1Cnbv62EQB",
    "domain": "AI",
    "title": "如何搭建自己的AI投研系统？从0到1，一步不漏，投资股票必学！",
    "url": "http://www.bilibili.com/video/av117110000846770",
    "source": "HOLDLE-大苏",
    "platform": "bilibili",
    "points": 16200,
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
    "points": 15790,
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
    "points": 15246,
    "published_at": "2026-10-07T01:05:00+00:00",
    "summary": "开源安卓 AI Agent：RikkaHub Agent Pure\n它能「看懂」屏幕、自己操作各种 App，也能组队干活。\n\n⬇️ 下载 &amp; 源码（AGPL-3.0）\nhttps://github.com/wuyhong715/rikkahub-agent-pure\n\n▶ 本片讲两件事\n① 无障碍屏幕自动化：读控件树定位、实时决策，不是死坐标脚本\n② 专家团系统：每个专家有自己的模型/工具"
  },
  {
    "id": "bvid:BV1KHxE6wE31",
    "domain": "AI",
    "title": "程序员编程都用啥？17个AI编程工具，从夯到拉排名",
    "url": "http://www.bilibili.com/video/av117517905365497",
    "source": "程序员Web3社区",
    "platform": "bilibili",
    "points": 14964,
    "published_at": "2026-10-28T10:45:00+00:00",
    "summary": "程序员编程都用啥？17个AI编程工具，从夯到拉排名。#程序员 #编程 #AI编程 #从夯到拉 #程序员赛道 #程序员规则 #开发工具 #程序员转型 #web3 #远程工作 #程序员赛道"
  },
  {
    "id": "bvid:BV1Zk7Z66EVn",
    "domain": "AI",
    "title": "MT管理器 APK MCP  详细使用教程",
    "url": "http://www.bilibili.com/video/av116689177938837",
    "source": "梦然Zz",
    "platform": "bilibili",
    "points": 14892,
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
    "points": 13939,
    "published_at": "2025-09-22T00:00:00+00:00",
    "summary": "AI 自动操作你的电脑，解放双手，提升工作效率。"
  },
  {
    "id": "bvid:BV1Gonv6CE5u",
    "domain": "AI",
    "title": "Codex做亚马逊运营｜AI自动化从安装到MCP接入·实操合集（持续更新）",
    "url": "http://www.bilibili.com/video/av117476432022910",
    "source": "知易聊亚马逊",
    "platform": "bilibili",
    "points": 12414,
    "published_at": "2026-10-21T02:10:20+00:00",
    "summary": "亚马逊运营AI提效｜Codex教程合集（安装配置+MCP接入全流程）"
  },
  {
    "id": "bvid:BV1ff1ezfE6B",
    "domain": "AI",
    "title": "Cursor正式退出历史舞台 被马斯克改名Grok Build 600亿收购后彻底翻篇",
    "url": "http://www.bilibili.com/video/av117710339965900",
    "source": "量子位Daily",
    "platform": "bilibili",
    "points": 10919,
    "published_at": "2026-12-01T09:32:48+00:00",
    "summary": "北京时间 12 月 1 日凌晨，SpaceXSI 宣布 Cursor 桌面端正式更名为 Grok Build：脱离 VS Code 底层重写 Agents Window，终端版接入 Cursor 智能体框架，并内置命令支持一键导入 Claude Code 配置和续跑历史会话。从当年 OpenAI 领投种子轮，到如今 600 亿美元并入 SpaceX 版图，独立生长四年的 Cursor 正式翻篇。"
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
    "points": 952,
    "published_at": "2026-11-30T12:24:47+00:00",
    "summary": ""
  },
  {
    "id": "hn:50730556",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia partners with SpaceX to launch datacenters into space",
    "url": "https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880",
    "source": "jonbaer",
    "platform": "hackernews",
    "points": 568,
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
    "points": 378,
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
    "points": 337,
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
    "points": 290,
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
    "points": 214,
    "published_at": "2026-12-04T22:12:40+00:00",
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
    "id": "hn:50754174",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia CEO faces ridicule and rebuke from both parties over affair scandal",
    "url": "https://www.reuters.com/world/china/us-senators-grill-nvidia-ceo-jensen-huang-over-china-first-public-hearing-2026-12-03/",
    "source": "JumpCrisscross",
    "platform": "hackernews",
    "points": 59,
    "published_at": "2026-12-03T23:44:49+00:00",
    "summary": ""
  },
  {
    "id": "hn:50768190",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia NT-10Q",
    "url": "https://www.sec.gov/Archives/edgar/data/1045810/000104581026000095/q3fy27nt10-q.htm",
    "source": "petethomas",
    "platform": "hackernews",
    "points": 20,
    "published_at": "2026-12-04T23:12:54+00:00",
    "summary": ""
  },
  {
    "id": "hn:50768492",
    "domain": "AI 算力 / 半导体",
    "title": "Odds that Jensen Huang departs Nvidia again rise after congressional testimony",
    "url": "https://www.cnbc.com/2026/12/04/odds-jensen-huang-departs-nvidia-again-rise-after-testimony.html",
    "source": "MilnerRoute",
    "platform": "hackernews",
    "points": 19,
    "published_at": "2026-12-04T23:48:09+00:00",
    "summary": ""
  },
  {
    "id": "hn:50767861",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia finds 'material weakness' in controls over financial reporting",
    "url": "https://www.ft.com/content/5b6c122b-1b13-4d06-8f4e-b43705b68803",
    "source": "JumpCrisscross",
    "platform": "hackernews",
    "points": 19,
    "published_at": "2026-12-04T22:35:46+00:00",
    "summary": ""
  },
  {
    "id": "hn:50776695",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia delays quarterly report, says PwC audit no longer reliable",
    "url": "https://www.afr.com/world/north-america/nvidia-delays-quarterly-report-says-pwc-audit-no-longer-reliable-20261205-p61k21",
    "source": "onemoresoop",
    "platform": "hackernews",
    "points": 17,
    "published_at": "2026-12-05T19:04:37+00:00",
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
    "id": "rss:https://www.eetimes.com/teaching-robots-to-read-the-room/",
    "domain": "AI 算力 / 半导体",
    "title": "Teaching Robots to Read the Room",
    "url": "https://www.eetimes.com/teaching-robots-to-read-the-room/",
    "source": "Rebecca Pool",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T23:00:00+00:00",
    "summary": "From recognizing gestures to mastering conversation, researchers are giving robots the social intelligence they need to become welcome company, rather than tolerated tools. The post Teaching Robots to"
  },
  {
    "id": "rss:https://www.eetimes.com/building-smarter-more-efficient-amrs-with-integrated-ai-compute-and-software/",
    "domain": "AI 算力 / 半导体",
    "title": "Building Smarter, More Efficient AMRs with Integrated AI Compute and Software",
    "url": "https://www.eetimes.com/building-smarter-more-efficient-amrs-with-integrated-ai-compute-and-software/",
    "source": "David Olsen, Senior Manager, Product Marketing, SiMa.ai",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T15:00:00+00:00",
    "summary": "As autonomous mobile robots (AMRs) move into increasingly dynamic and unstructured environments, traditional navigation systems face growing challenges in interpreting their surroundings and respondin"
  },
  {
    "id": "rss:https://www.eetimes.com/u-s-manufacturing-activity-sustains-expansion-in-november/",
    "domain": "AI 算力 / 半导体",
    "title": "U.S. Manufacturing Activity Sustains Expansion in November",
    "url": "https://www.eetimes.com/u-s-manufacturing-activity-sustains-expansion-in-november/",
    "source": "News Desk",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T14:26:55+00:00",
    "summary": "Manufacturing hiring and new orders accelerate in November, keeping industrial growth steady. The post U.S. Manufacturing Activity Sustains Expansion in November appeared first on EE Times."
  },
  {
    "id": "rss:https://www.tomshardware.com/service-providers/tv-providers/researcher-exposes-how-hisense-smart-tvs-fingerprint-what-you-watch-every-2-7-seconds-from-ps5-games-to-google-tv-even-with-personalized-ads-disabled-units-send-72-bit-audio-codes-and-permanent-device-ids-to-nexxen",
    "domain": "AI 算力 / 半导体",
    "title": "Researcher exposes how Hisense smart TVs fingerprint what you watch every 2.7 seconds, from PS5 games to Google TV",
    "url": "https://www.tomshardware.com/service-providers/tv-providers/researcher-exposes-how-hisense-smart-tvs-fingerprint-what-you-watch-every-2-7-seconds-from-ps5-games-to-google-tv-even-with-personalized-ads-disabled-units-send-72-bit-audio-codes-and-permanent-device-ids-to-nexxen",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T11:30:00+00:00",
    "summary": "It only needs a few seconds of audio to figure out what's on your screen."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/console-gaming/taiwan-flag-in-a-gta-6-auto-shop-angers-chinese-gamers-state-media-outlet-global-times-criticizes-a-game-thats-illegal-to-purchase-or-play-in-china",
    "domain": "AI 算力 / 半导体",
    "title": "Taiwan flag in a GTA 6 auto shop angers Chinese gamers",
    "url": "https://www.tomshardware.com/video-games/console-gaming/taiwan-flag-in-a-gta-6-auto-shop-angers-chinese-gamers-state-media-outlet-global-times-criticizes-a-game-thats-illegal-to-purchase-or-play-in-china",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T11:00:00+00:00",
    "summary": "Chinese gamers, who officially do not have access to the GTA franchise because it's not licensed in China, are complaining about the presence of a Taiwanese flag in a minor auto shop in Vice City."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/best-buy-accused-of-taking-4tb-samsung-ssd-during-laptop-warranty-repair-customer-files-police-report-over-missing-hardware",
    "domain": "AI 算力 / 半导体",
    "title": "Best Buy accused of taking 4TB Samsung SSD during laptop warranty repair",
    "url": "https://www.tomshardware.com/pc-components/ssds/best-buy-accused-of-taking-4tb-samsung-ssd-during-laptop-warranty-repair-customer-files-police-report-over-missing-hardware",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T21:00:00+00:00",
    "summary": "The laptop owner claims the Best Buy repair center replaced their 4TB Samsung SSD with an OEM 1TB drive, when it was submitted for repairs."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/gaming-chairs/corsair-tc80-gaming-chair-review",
    "domain": "AI 算力 / 半导体",
    "title": "Corsair TC80 Gaming Chair Review: A balance of affordability and comfort",
    "url": "https://www.tomshardware.com/peripherals/gaming-chairs/corsair-tc80-gaming-chair-review",
    "source": "Matt Keith",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T16:13:39+00:00",
    "summary": "The Corsair TC80 Gaming Chair is a budget-friendly option that prioritizes comfort over features."
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/gaming-laptops/best-buy-slashes-usd890-off-the-rtx-5070-powered-hp-hyperx-omen-15-gaming-laptop-16-core-ryzen-9-8940hx-180-hz-2-5k-display-and-upgradeable-memory",
    "domain": "AI 算力 / 半导体",
    "title": "Best Buy slashes $890 off the RTX 5070-powered HP HyperX Omen 15 gaming laptop — 16-core Ryzen 9 8940HX, 180 Hz 2.5K display, and upgradeable memory",
    "url": "https://www.tomshardware.com/laptops/gaming-laptops/best-buy-slashes-usd890-off-the-rtx-5070-powered-hp-hyperx-omen-15-gaming-laptop-16-core-ryzen-9-8940hx-180-hz-2-5k-display-and-upgradeable-memory",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T15:11:20+00:00",
    "summary": "The HP HyperX Omen 15 combines a 16-core Ryzen 9 processor, RTX 5070 graphics, and an 180 Hz 2.5K display to deliver a compelling gaming experience."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/dev-revamps-45-year-old-dos-and-windows-3-1-with-drivers-that-support-modern-audio-disks-and-usb-on-new-systems-adds-nvme-usb4-thunderbolt-intel-hd-audio-and-blu-ray-udf-support",
    "domain": "AI 算力 / 半导体",
    "title": "Dev revamps 45-year-old DOS and Windows 3.1 with drivers that support modern audio, disks, and USB",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/dev-revamps-45-year-old-dos-and-windows-3-1-with-drivers-that-support-modern-audio-disks-and-usb-on-new-systems-adds-nvme-usb4-thunderbolt-intel-hd-audio-and-blu-ray-udf-support",
    "source": "Zak Killian",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T14:47:15+00:00",
    "summary": "Developer ages2001's WINDRV makes running old Windows on new hardware a much less painful proposition, adding support for modern storage, audio, and input devices to the old OSes."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/space/chinas-scientific-satellite-reportedly-tried-to-shoot-down-a-ground-launched-missile-with-a-projectile-shot-from-space-attempted-a-bullet-hitting-a-bullet-missile-intercept-from-orbit-u-s-officials-call-it-a-system-of-many-targets",
    "domain": "AI 算力 / 半导体",
    "title": "China’s ‘scientific’ satellite reportedly tried to shoot down a ground-launched missile with a projectile shot from space",
    "url": "https://www.tomshardware.com/tech-industry/space/chinas-scientific-satellite-reportedly-tried-to-shoot-down-a-ground-launched-missile-with-a-projectile-shot-from-space-attempted-a-bullet-hitting-a-bullet-missile-intercept-from-orbit-u-s-officials-call-it-a-system-of-many-targets",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T14:06:03+00:00",
    "summary": "Beijing claims that the Shiyan-33 is for \"scientific experiments related to space environment exploration.\""
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/score-a-3d-printer-for-as-low-as-usd199-before-the-holidays-thanks-to-these-huge-winter-sale-discounts-bargain-deals-on-bambu-lab-elegoo-and-creality-printers-with-filament-and-resin-models-and-consumables-on-sale",
    "domain": "AI 算力 / 半导体",
    "title": "Score a 3D printer for as low as $199 before the holidays, thanks to these huge winter sale discounts",
    "url": "https://www.tomshardware.com/3d-printing/score-a-3d-printer-for-as-low-as-usd199-before-the-holidays-thanks-to-these-huge-winter-sale-discounts-bargain-deals-on-bambu-lab-elegoo-and-creality-printers-with-filament-and-resin-models-and-consumables-on-sale",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T13:00:00+00:00",
    "summary": "Pick up a bargain 3D printer, thanks to these big discounts on resin and filament 3DP models from big names like Creality, Elegoo, Prusa and more."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/car-owner-uses-claude-to-diagnose-car-problem-from-2-minute-audio-recording-ai-identifies-odd-throbbing-sound-qualified-mechanic-confirms-claudes-spectrogram-analysis-diagnosis",
    "domain": "AI 算力 / 半导体",
    "title": "Car owner uses Claude AI to correctly diagnose car problem from 2-minute audio recording",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/car-owner-uses-claude-to-diagnose-car-problem-from-2-minute-audio-recording-ai-identifies-odd-throbbing-sound-qualified-mechanic-confirms-claudes-spectrogram-analysis-diagnosis",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T12:42:33+00:00",
    "summary": "The AI tool used audio spectrography and NVH analysis to determine what's wrong with the car."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/go-ad-free-with-toms-hardware-premium-and-unlock-this-weeks-bonus-stories-nvidias-next-steps-in-the-ai-race-ualink-under-threat-enterprise-ssd-roadmaps-and-the-global-cybersecurity-panic",
    "domain": "AI 算力 / 半导体",
    "title": "Go ad-free with Tom's Hardware Premium and unlock this week's bonus stories",
    "url": "https://www.tomshardware.com/tech-industry/policy/go-ad-free-with-toms-hardware-premium-and-unlock-this-weeks-bonus-stories-nvidias-next-steps-in-the-ai-race-ualink-under-threat-enterprise-ssd-roadmaps-and-the-global-cybersecurity-panic",
    "source": "Sayem Ahmed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T12:30:00+00:00",
    "summary": "With Tom's Hardware Premium, we don't simply offer ad-free reading across the entire website, but you can also feast upon our wealth of bonus stories ranging from exclusive local AI benchmarking and f"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/pipeline-feeding-xais-colossus-2-data-center-vents-219-tons-of-natural-gas-to-the-atmosphere-loss-of-air-pressure-in-safety-systems-triggered-emergency-discharge",
    "domain": "AI 算力 / 半导体",
    "title": "Pipeline feeding xAI’s Colossus 2 data center vents 219 tonnes of natural gas to the atmosphere in 20 minutes",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/pipeline-feeding-xais-colossus-2-data-center-vents-219-tons-of-natural-gas-to-the-atmosphere-loss-of-air-pressure-in-safety-systems-triggered-emergency-discharge",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T12:00:00+00:00",
    "summary": "The pipeline feeding xAI's Colossus 2 data center vented 219 tonnes of natural gas to the atmosphere, as loss of air pressure in safety systems triggered emergency discharge"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/micron-exits-mobile-nand-after-dropping-its-crucial-retail-business-ceo-shifts-3d-nand-output-to-high-margin-data-center-ssds-keeps-lpddr5x-and-lpddr6",
    "domain": "AI 算力 / 半导体",
    "title": "Micron exits mobile NAND storage business for smartphones after dropping its Crucial retail sales",
    "url": "https://www.tomshardware.com/pc-components/ssds/micron-exits-mobile-nand-after-dropping-its-crucial-retail-business-ceo-shifts-3d-nand-output-to-high-margin-data-center-ssds-keeps-lpddr5x-and-lpddr6",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T11:30:00+00:00",
    "summary": "Micron CEO admits that the company has largely exited mobile 3D NAND market and is now focused entirely on data center SSDs."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/overclocking/russian-overclocker-pushes-ryzen-5-5600-to-5-4-ghz-on-a-pc-inside-an-inflatable-kiddie-pool-on-a-balcony-in-8-5c-weather-chip-reaches-number-four-slot-on-cinebench-r23-leaderboard-in-its-class",
    "domain": "AI 算力 / 半导体",
    "title": "Russian overclocker pushes Ryzen CPU to 5.4 GHz on a PC inside an inflatable kiddie pool on a balcony in -8.5C weather",
    "url": "https://www.tomshardware.com/pc-components/overclocking/russian-overclocker-pushes-ryzen-5-5600-to-5-4-ghz-on-a-pc-inside-an-inflatable-kiddie-pool-on-a-balcony-in-8-5c-weather-chip-reaches-number-four-slot-on-cinebench-r23-leaderboard-in-its-class",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T11:00:00+00:00",
    "summary": "Russian overclocker ilyakuz33 pushed their Ryzen 5 5600 to 5.3 GHz by setting the machine inside a kiddie pool sitting on a balcony in -8.5C weather."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cooling/intels-nova-lake-processors-will-not-require-new-cpu-cooler-chips-require-new-motherboard-but-existing-lga-1851-hardware-gets-compatibility-support",
    "domain": "AI 算力 / 半导体",
    "title": "Intel’s Nova Lake processors will not require new CPU cooler",
    "url": "https://www.tomshardware.com/pc-components/cooling/intels-nova-lake-processors-will-not-require-new-cpu-cooler-chips-require-new-motherboard-but-existing-lga-1851-hardware-gets-compatibility-support",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T21:30:00+00:00",
    "summary": "Intel's next-generation chips will require a new motherboard, but manufacturers are confirming that existing LGA 1851-compatible coolers will support Nova Lake."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/japanese-artist-creates-600-million-fake-records-with-ai-to-poison-the-well-of-stolen-data-sold-online-spoof-database-hosted-on-deliberately-flimsy-website-envision-every-country-having-fictional-information-in-the-future",
    "domain": "AI 算力 / 半导体",
    "title": "Japanese artist creates 600 million fake records with AI to poison the well of stolen data sold online",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/japanese-artist-creates-600-million-fake-records-with-ai-to-poison-the-well-of-stolen-data-sold-online-spoof-database-hosted-on-deliberately-flimsy-website-envision-every-country-having-fictional-information-in-the-future",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T21:00:00+00:00",
    "summary": "Sogen Handa said that they built the website as a form of social activism."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/kioxia-cd9p-r-7-68tb-ssd-review",
    "domain": "AI 算力 / 半导体",
    "title": "Kioxia CD9P-R 7.68TB SSD Review: Rock-steady Gen 5 performance for read-heavy servers",
    "url": "https://www.tomshardware.com/pc-components/ssds/kioxia-cd9p-r-7-68tb-ssd-review",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T20:44:46+00:00",
    "summary": "The Kioxia CD9P-R 7.68TB E3.S data center SSD beats its rated speeds and holds a steady write rate, though sequential writes cap near 7.2 GB/s."
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/gaming-monitors/gigabyte-mo32u24-32-inch-4k-oled-gaming-monitor-review",
    "domain": "AI 算力 / 半导体",
    "title": "Gigabyte MO32U24 4K OLED gaming monitor review: Impressive color, brightness, speed, and value",
    "url": "https://www.tomshardware.com/monitors/gaming-monitors/gigabyte-mo32u24-32-inch-4k-oled-gaming-monitor-review",
    "source": "Christian Eberle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T18:10:42+00:00",
    "summary": "The Gigabyte MO32U24 delivers speed, color, brightness and value in equal measure. It’s a 32-inch QD-OLED with 4K resolution, 240 Hz, Adaptive-Sync, HDR10, DisplayHDR 500 and wide gamut color."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/rockstar-submits-gta-6-and-previously-unseen-archive-of-games-creation-to-national-library-of-france-on-a-hard-drive-unprecedented-donation-sees-game-sketches-transcripts-internal-documents-immortalized-alongside-mozart-victor-hugo",
    "domain": "AI 算力 / 半导体",
    "title": "Rockstar submits GTA 6 and previously unseen archive of game’s creation to National Library of France on a hard drive",
    "url": "https://www.tomshardware.com/video-games/rockstar-submits-gta-6-and-previously-unseen-archive-of-games-creation-to-national-library-of-france-on-a-hard-drive-unprecedented-donation-sees-game-sketches-transcripts-internal-documents-immortalized-alongside-mozart-victor-hugo",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T17:15:00+00:00",
    "summary": "Rockstar donated a hard drive containing the documentation of how it built GTA VI over eight years, including design files and unreleased working versions of the game."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/lego-is-finally-selling-the-smart-brick-alone-for-usd30-including-an-all-in-one-activator-81-piece-set-with-a-smart-brick-and-charger-for-usd40",
    "domain": "AI 算力 / 半导体",
    "title": "Lego is finally selling the SMART Brick alone for $30",
    "url": "https://www.tomshardware.com/tech-industry/lego-is-finally-selling-the-smart-brick-alone-for-usd30-including-an-all-in-one-activator-81-piece-set-with-a-smart-brick-and-charger-for-usd40",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T15:45:00+00:00",
    "summary": "The LEGO SMART Brick you previously only get through dedicated sets is available as a standalone product next year."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/intel-foundry-customers-mulling-equity-investments-cfo-reveals-we-do-not-need-to-raise-money-company-says-prepayments-also-being-considered",
    "domain": "AI 算力 / 半导体",
    "title": "Intel Foundry customers mulling equity investments, CFO reveals",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/intel-foundry-customers-mulling-equity-investments-cfo-reveals-we-do-not-need-to-raise-money-company-says-prepayments-also-being-considered",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T15:30:00+00:00",
    "summary": "Intel is set to tangibly increase CapEx spending on new production capacity as some customers are mulling to make equity investments in the company to secure production capacity in the future."
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/amds-rebadged-steam-deck-chip-begins-to-appear-in-budget-chinese-laptops-processor-resurfaces-as-ryzen-5-7525u-cpu-for-the-budget-market",
    "domain": "AI 算力 / 半导体",
    "title": "AMD’s rebadged Steam Deck chip begins to appear in budget Chinese laptops",
    "url": "https://www.tomshardware.com/laptops/amds-rebadged-steam-deck-chip-begins-to-appear-in-budget-chinese-laptops-processor-resurfaces-as-ryzen-5-7525u-cpu-for-the-budget-market",
    "source": "Joel Loynds",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T14:45:00+00:00",
    "summary": "As Valve struggles to stock its Steam Deck due to ongoing supply chain problems, AMD has rereleased its APU as the Ryzen 5 7525U for budget laptops."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/big-tech/us-senators-grill-jensen-huang-on-chip-smuggling-during-brutal-hearing-your-only-priority-is-nvidias-profits-and-u-s-national-security-be-damned",
    "domain": "AI 算力 / 半导体",
    "title": "US senators grill Jensen Huang on chip smuggling during brutal hearing",
    "url": "https://www.tomshardware.com/tech-industry/big-tech/us-senators-grill-jensen-huang-on-chip-smuggling-during-brutal-hearing-your-only-priority-is-nvidias-profits-and-u-s-national-security-be-damned",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T14:16:19+00:00",
    "summary": "Jensen Huang stood in front of the U.S. Senate Banking committee as they investigated the allegations of chip smuggling into China."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/enterprise-ssd-roadmaps-examined-245tb-drives-shipping-now-512tb-dated-for-2027-and-the-race-to-100-million-iops-rests-on-pcie-7-0",
    "domain": "AI 算力 / 半导体",
    "title": "Enterprise SSD roadmaps examined: who has dated 512TB drives and 100 million IOPS",
    "url": "https://www.tomshardware.com/pc-components/ssds/enterprise-ssd-roadmaps-examined-245tb-drives-shipping-now-512tb-dated-for-2027-and-the-race-to-100-million-iops-rests-on-pcie-7-0",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T13:00:00+00:00",
    "summary": "Where large enterprise SSD roadmaps stand on capacity and speed, from the NAND makers to DapuStor, Phison and FADU, date by date."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/1994-jeep-cherokee-hacked-with-claude-now-has-ai-controlled-electronics-chatgpt-or-any-ai-can-be-used-to-operate-wipers-and-lights-monitor-fuel-and-more",
    "domain": "AI 算力 / 半导体",
    "title": "32-year-old 1994 Jeep Cherokee transformed into an AI-controlled car with Claude-designed central computer",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/1994-jeep-cherokee-hacked-with-claude-now-has-ai-controlled-electronics-chatgpt-or-any-ai-can-be-used-to-operate-wipers-and-lights-monitor-fuel-and-more",
    "source": "Joel Loynds",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T12:10:12+00:00",
    "summary": "A YouTuber has added AI agents to his 1994 Jeep Cherokee, originally using it to pass an emissions test; it now can control the entire vehicle."
  },
  {
    "id": "rss:https://www.tomshardware.com/networking/ualink-adopters-drop-the-technology-as-marvell-cancels-native-ualink-switches-as-they-say-in-the-networking-business-ethernet-always-wins-says-ceo-during-earnings-call",
    "domain": "AI 算力 / 半导体",
    "title": "UALink adopters drop the technology as Marvell cancels native UALink switches — ‘as they say in the networking business, Ethernet always wins’ says CEO during earnings call",
    "url": "https://www.tomshardware.com/networking/ualink-adopters-drop-the-technology-as-marvell-cancels-native-ualink-switches-as-they-say-in-the-networking-business-ethernet-always-wins-says-ceo-during-earnings-call",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T12:00:00+00:00",
    "summary": "Marvell abandons development of native UALink switches, set to focus on UALink-over-Ethernet, Ethernet for scale-up Networking, other Ethernet-based solutions for scale-up connectivity."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/gamestops-usd100-million-game-informer-vault-auction-hits-a-wall-as-ebay-reportedly-halts-bidding-relaunched-magazine-steps-in-with-offer-to-turn-35-year-archive-into-a-museum-following-controversial-sale-attempt",
    "domain": "AI 算力 / 半导体",
    "title": "GameStop’s $100 million Game Informer Vault auction hits a wall as eBay reportedly halts bidding",
    "url": "https://www.tomshardware.com/video-games/gamestops-usd100-million-game-informer-vault-auction-hits-a-wall-as-ebay-reportedly-halts-bidding-relaunched-magazine-steps-in-with-offer-to-turn-35-year-archive-into-a-museum-following-controversial-sale-attempt",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T11:41:55+00:00",
    "summary": "GameStop's controversial sale of over 14,000 pieces of memorabilia, built up over 30 years by Game Informer magazine staff, has reportedly been halted by eBay at the $100 million mark."
  },
  {
    "id": "hn:50734049",
    "domain": "AI 算力 / 半导体",
    "title": "Tencent, Alibaba, ByteDance shift Nvidia budget to domestic chips after US curbs",
    "url": "https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/",
    "source": "yogthos",
    "platform": "hackernews",
    "points": 22,
    "published_at": "2026-12-02T19:02:59+00:00",
    "summary": ""
  },
  {
    "id": "hn:50618490",
    "domain": "AI 算力 / 半导体",
    "title": "Congress shreds Nvidia's 'outrageous' return of Huang: 'Failure of character'",
    "url": "https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-congress-trump.html",
    "source": "MilnerRoute",
    "platform": "hackernews",
    "points": 69,
    "published_at": "2026-11-23T20:13:18+00:00",
    "summary": ""
  },
  {
    "id": "hn:50732201",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia CEO Jensen Huang Drops Bombshell About His Ballroom Donation",
    "url": "https://newrepublic.com/post/218508/nvidia-ceo-jensen-huang-ballroom-donation-timing-trump",
    "source": "m348e912",
    "platform": "hackernews",
    "points": 16,
    "published_at": "2026-12-02T17:17:44+00:00",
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
    "points": 581,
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
    "points": 535,
    "published_at": "2026-11-30T13:00:19+00:00",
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
    "id": "hn:50731215",
    "domain": "大厂 AI 动态",
    "title": "Finding faster quantum algorithms with agents and formal verification",
    "url": "https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/",
    "source": "rbanffy",
    "platform": "hackernews",
    "points": 140,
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
    "id": "hn:50774037",
    "domain": "大厂 AI 动态",
    "title": "Qe – Qwen3.8-Flash-Next wrote its own inference engine, 2x llama.cpp",
    "url": "https://github.com/haschka/qe",
    "source": "haschka",
    "platform": "hackernews",
    "points": 34,
    "published_at": "2026-12-05T14:41:55+00:00",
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
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1050956/brooklyn-art-space-faces-backlash-after-hosting-palantir-holiday-party",
    "domain": "大厂 AI 动态",
    "title": "Brooklyn art space faces backlash after hosting Palantir holiday party",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1050956/brooklyn-art-space-faces-backlash-after-hosting-palantir-holiday-party",
    "source": "Terrence O’Brien",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T22:46:47+00:00",
    "summary": "Pioneer Works, a non-profit arts venue in Red Hook, Brooklyn, is facing intense backlash and has been forced to apologize after hosting Palantir's holiday party. Dozens of artists, including residents"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1050940/yo-social-app-back",
    "domain": "大厂 AI 动态",
    "title": "Yo, one of the most pointless apps ever, is back",
    "url": "https://www.theverge.com/tech/1050940/yo-social-app-back",
    "source": "Terrence O’Brien",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T20:55:57+00:00",
    "summary": "A decade after it originally shut down, Yo is back. In 2014, one of the silliest apps ever created, Yo, debuted. It allowed you to send a \"yo\" to a friend - literally just the word \"yo\" - and then the"
  },
  {
    "id": "rss:https://www.theverge.com/games/1050746/fortnite-infinite-battle-royale-first-person",
    "domain": "大厂 AI 动态",
    "title": "Fortnite launches its ‘next era’ with a new way to play",
    "url": "https://www.theverge.com/games/1050746/fortnite-infinite-battle-royale-first-person",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T20:33:04+00:00",
    "summary": "Epic Games is rebooting Fortnite once again, and the game's \"next era,\" called Fortnite Infinite, comes with a major change. If you win a battle royale match, you can appear in another live match with"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1050928/openai-anthropic-weaknesses-internet-cryptography",
    "domain": "大厂 AI 动态",
    "title": "OpenAI and Anthropic found ‘weaknesses’ in internet cryptography",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1050928/openai-anthropic-weaknesses-internet-cryptography",
    "source": "Terrence O’Brien",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T19:49:32+00:00",
    "summary": "OpenAI and Anthropic released a joint statement saying they had separately identified weaknesses in the cryptography that underlies internet security. These flaws are baked into the mathematics of our"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1050315/telepathic-instruments-charl-laubscher-interview",
    "domain": "大厂 AI 动态",
    "title": "Telepathic Instruments co-founder Charl Laubscher feels ‘gross’ about how much he relies on Google",
    "url": "https://www.theverge.com/tech/1050315/telepathic-instruments-charl-laubscher-interview",
    "source": "Terrence O’Brien",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T16:00:00+00:00",
    "summary": "Charl Laubscher doesn't have the name recognition of Tame Impala's Kevin Parker. But without him, the viral sensation that is the Orchid synth would not exist. Fourteen years ago, Laubscher founded th"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1050844/hallmark-keepsake-sony-playstation-console-ornament-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "Hallmark’s PlayStation ornament is a great console replica for just $20",
    "url": "https://www.theverge.com/gadgets/1050844/hallmark-keepsake-sony-playstation-console-ornament-deal-sale",
    "source": "Brandon Widder",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T15:58:00+00:00",
    "summary": "As a child of the ’90s, I admittedly have a soft spot for Sony’s original PlayStation console, which hit store shelves in the halcyon days of &#8217;95. That’s probably why Hallmark’s new-ish Keepsake"
  },
  {
    "id": "rss:https://www.theverge.com/podcast/1049436/odyssey-ceo-oliver-cameron-ai-world-models-robotics-self-driving-cars-automation",
    "domain": "大厂 AI 动态",
    "title": "How to train your robot, with Odyssey CEO Oliver Cameron",
    "url": "https://www.theverge.com/podcast/1049436/odyssey-ceo-oliver-cameron-ai-world-models-robotics-self-driving-cars-automation",
    "source": "Nilay Patel",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T15:00:00+00:00",
    "summary": "We have a fun episode of Decoder today — a live taping we did at the AWS re:Invent conference with Oliver Cameron. He’s the CEO of Odyssey, an AI company building what are known as world models that c"
  },
  {
    "id": "rss:https://www.theverge.com/entertainment/1050453/solitaire-games-2026",
    "domain": "大厂 AI 动态",
    "title": "Solitaire is having a moment",
    "url": "https://www.theverge.com/entertainment/1050453/solitaire-games-2026",
    "source": "Andrew Webster",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T13:00:00+00:00",
    "summary": "At the same time that I've been immersed in the most realistic virtual world ever created, I've also been spending a lot of time with a much simpler game: humble old solitaire. The card game is ubiqui"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1050578/basicclips-bookmarking-ray-gunn-installer",
    "domain": "大厂 AI 动态",
    "title": "A great new app for saving almost anything",
    "url": "https://www.theverge.com/tech/1050578/basicclips-bookmarking-ray-gunn-installer",
    "source": "David Pierce",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T13:00:00+00:00",
    "summary": "Hi, friends! Welcome to Installer No. 154, your guide to the best and Verge-iest stuff in the world. (If you're new here, welcome, happy Wrapped Week, and also you can read all the old editions at the"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1050757/chamberlain-garage-door-smart-home-camera-tos-terms-service-train-ai-license",
    "domain": "大厂 AI 动态",
    "title": "Chamberlain is giving itself a permanent license to your data and may use it to train AI",
    "url": "https://www.theverge.com/tech/1050757/chamberlain-garage-door-smart-home-camera-tos-terms-service-train-ai-license",
    "source": "Sean Hollister",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T23:32:35+00:00",
    "summary": "Chamberlain Group, the company behind the vast majority of garage door openers in the United States through its LiftMaster, MyQ, and Chamberlain brands, seems to be giving itself the right to reach in"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/",
    "domain": "大厂 AI 动态",
    "title": "OpenAI and Anthropic say newfound cryptography vulnerabilities ‘aren’t an immediate threat’",
    "url": "https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T20:22:40+00:00",
    "summary": "OpenAI and Anthropic released a joint statement discussing recent research that apparently set off alarms at federal security agencies."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/05/youtube-says-its-cutting-off-fully-ai-tracks-from-subscription-payouts/",
    "domain": "大厂 AI 动态",
    "title": "YouTube says it’s cutting off ‘fully AI’ tracks from subscription payouts",
    "url": "https://techcrunch.com/2026/12/05/youtube-says-its-cutting-off-fully-ai-tracks-from-subscription-payouts/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T18:51:03+00:00",
    "summary": "YouTube stopped short of removing or fully demonetizing AI-generated music."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/05/xgimi-elfin-flip-4k-projector-review-impressive-picture-quality-in-a-compact-package/",
    "domain": "大厂 AI 动态",
    "title": "XGIMI Elfin Flip 4K projector review: Impressive picture quality in a compact package",
    "url": "https://techcrunch.com/2026/12/05/xgimi-elfin-flip-4k-projector-review-impressive-picture-quality-in-a-compact-package/",
    "source": "Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T17:00:00+00:00",
    "summary": "The Elfin Flip 4K is cheaper than most 4K triple-laser projectors, which I think makes it a great option for those just getting started with laser projectors."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/05/jensen-huang-does-not-recall/",
    "domain": "大厂 AI 动态",
    "title": "Jensen Huang does not recall",
    "url": "https://techcrunch.com/2026/12/05/jensen-huang-does-not-recall/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T16:45:11+00:00",
    "summary": "Nvidia CEO Jensen Huang said, “I do not recall” 138 times and “I don’t know” 122 times during his closed door congressional testimony."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/05/pebbles-75-ring-puts-ai-agents-at-your-fingertips/",
    "domain": "大厂 AI 动态",
    "title": "Pebble’s $75 ring puts AI agents at your fingertips",
    "url": "https://techcrunch.com/2026/12/05/pebbles-75-ring-puts-ai-agents-at-your-fingertips/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T16:15:00+00:00",
    "summary": "Pebble's Index 01 can take good notes and reminders, even if you don't use AI."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/05/8-more-iphone-duo-apps-that-put-its-foldable-screen-to-good-use/",
    "domain": "大厂 AI 动态",
    "title": "8 more iPhone Duo apps that put its foldable screen to good use",
    "url": "https://techcrunch.com/2026/12/05/8-more-iphone-duo-apps-that-put-its-foldable-screen-to-good-use/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T15:18:36+00:00",
    "summary": "With 400,000 apps now optimized for the iPhone Duo, indie developers continue to surprise us with creative uses for Apple's foldable."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/04/in-new-sec-filing-nvidia-faults-its-own-bosses-as-huang-probe-continues/",
    "domain": "大厂 AI 动态",
    "title": "In new SEC filing, Nvidia faults its own bosses as Huang probe continues",
    "url": "https://techcrunch.com/2026/12/04/in-new-sec-filing-nvidia-faults-its-own-bosses-as-huang-probe-continues/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T01:29:08+00:00",
    "summary": "Explaining why its quarterly report is late, the company pointed to a problem with the \"tone at the top.\""
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/",
    "domain": "大厂 AI 动态",
    "title": "OpenAI’s annualized revenue reportedly hovers at $50B",
    "url": "https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T00:14:47+00:00",
    "summary": "Revenue was reportedly stagnant for the quarter, but the company also had a billing issue with its two new frontier models, it said, and ad revenue may be improving."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/04/yo-is-back-to-remind-us-of-a-time-when-the-internet-was-fun/",
    "domain": "大厂 AI 动态",
    "title": "Yo is back to remind us of a time when the internet was fun",
    "url": "https://techcrunch.com/2026/12/04/yo-is-back-to-remind-us-of-a-time-when-the-internet-was-fun/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T22:22:13+00:00",
    "summary": "Yo, the once-viral one-word messenger from 2014 gets a modern reboot with end-to-end encryption, widgets, and more."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/04/tsmc-adds-100b-to-arizona-factory-because-everyone-is-thirsty-for-chips/",
    "domain": "大厂 AI 动态",
    "title": "TSMC adds $100B to Arizona factory because everyone is thirsty for chips",
    "url": "https://techcrunch.com/2026/12/04/tsmc-adds-100b-to-arizona-factory-because-everyone-is-thirsty-for-chips/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T22:07:35+00:00",
    "summary": "You want chips? TSMC is going to pour another $100 billion into its new Arizona chip factory."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/04/openai-is-restricting-its-independent-evaluators-apollo-research-exec-says/",
    "domain": "大厂 AI 动态",
    "title": "OpenAI is restricting its independent evaluators, Apollo Research exec says",
    "url": "https://techcrunch.com/2026/12/04/openai-is-restricting-its-independent-evaluators-apollo-research-exec-says/",
    "source": "Tim Fernholz",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T21:02:42+00:00",
    "summary": "OpenAI's pilot for hosting independent evaluators in its lab is already running into complaints."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/04/india-gives-global-startup-investors-a-clearer-tax-playbook-after-tiger-global-setback/",
    "domain": "大厂 AI 动态",
    "title": "India gives global startup investors a clearer tax playbook after Tiger Global setback",
    "url": "https://techcrunch.com/2026/12/04/india-gives-global-startup-investors-a-clearer-tax-playbook-after-tiger-global-setback/",
    "source": "Jagmeet Singh",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T20:51:06+00:00",
    "summary": "Months of industry lobbying have led to clarity on how overseas investors claim tax treaty benefits in India."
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
    "points": 140,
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
    "id": "hn:50777949",
    "domain": "金融",
    "title": "Brazil Sends Google the Bill for YouTube's Fake AI Doctors",
    "url": "https://latinamericanpost.com/business-and-finance/brazil-sends-google-the-bill-for-youtubes-fake-ai-doctors/",
    "source": "gnabgib",
    "platform": "hackernews",
    "points": 188,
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
    "points": 214,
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
    "id": "hn:50618834",
    "domain": "电子信息与芯片",
    "title": "Jensen Huang's Apology May Be the Only Correct Use of AI",
    "url": "https://www.theatlantic.com/newsletters/2026/11/jensen-huang-ai-apology-nvidia/689366/",
    "source": "Bluestein",
    "platform": "hackernews",
    "points": 30,
    "published_at": "2026-11-23T20:33:07+00:00",
    "summary": ""
  }
]
```
