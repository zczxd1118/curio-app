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

- 今日日期：`2026-12-22`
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
  "date": "2026-12-22",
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
    "id": "bvid:BV1DLGV6XEbH",
    "domain": "AI",
    "title": "全球首个科研全家桶 Agent：LaTeX、绘图、文献库、免费云服务器全都有丨ClawsGO Science 正式发布",
    "url": "http://www.bilibili.com/video/av117020041486082",
    "source": "Nitres",
    "platform": "bilibili",
    "points": 2094739,
    "published_at": "2026-08-01T11:35:43+00:00",
    "summary": "全球首个科研全家桶 Agent：LaTeX、绘图、文献库、免费云服务器全都有丨ClawsGO Science 正式发布"
  },
  {
    "id": "bvid:BV1RPET6tEp2",
    "domain": "AI",
    "title": "零基础Vibe Coding教程，vibecoding实战，Claude Code+Codex+Cursor",
    "url": "http://www.bilibili.com/video/av116711944620974",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 1563550,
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
    "points": 1558675,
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
    "points": 779686,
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
    "points": 599869,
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
    "points": 541792,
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
    "points": 519657,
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
    "points": 493135,
    "published_at": "2026-11-18T06:01:48+00:00",
    "summary": "ai生成，仅供娱乐，如有雷同，纯属巧合（（"
  },
  {
    "id": "bvid:BV1eK5DzHEWu",
    "domain": "AI",
    "title": "MCP实战指南，mcp视频教程，2小时学透mcp",
    "url": "http://www.bilibili.com/video/av114380213586544",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 442646,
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
    "points": 403363,
    "published_at": "2026-06-25T09:00:00+00:00",
    "summary": "作者知识星球：https://t.zsxq.com/ubYr8\n作者的第一个VibeCoding：https://github.com/cradiator/memory_map_visualizer"
  },
  {
    "id": "bvid:BV1uronYREWR",
    "domain": "AI",
    "title": "MCP终极指南 - 从原理到实战，带你深入掌握MCP（基础篇）",
    "url": "http://www.bilibili.com/video/av114339210073708",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 347362,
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
    "points": 321682,
    "published_at": "2026-05-05T10:13:18+00:00",
    "summary": "🤔如果你最近也在想一件事：我一个完全不会代码的人，真的可以用 AI 为自己做出一个软件吗？\n🌟我的答案是：当然可以！\n\n📚我把自己这4个月Vibe Coding里最重要的经验，浓缩成了一次完整实操演示。\n不是只告诉你装什么工具，而是直接带你从0到1做出一个真正能运行的软件：怎么提第一次需求，怎么让AI稳定执行，怎么一步一步把项目推进下去。\n\n如果你刚开始对Vibe Coding感兴趣，那这条就是为"
  },
  {
    "id": "bvid:BV1TsUgz2ER4",
    "domain": "AI",
    "title": "【合订本】xQc最癫狂的Vibe Coding名场面合集",
    "url": "http://www.bilibili.com/video/av117791994680699",
    "source": "沄昼",
    "platform": "bilibili",
    "points": 307624,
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
    "points": 254917,
    "published_at": "2026-06-02T05:57:01+00:00",
    "summary": "【2026最新版】这绝对是B站讲的最好的Cursor全流程实战教程， 全程干货无废话，学完即就业！\n视频教程 附 所需源码 文档 软件"
  },
  {
    "id": "bvid:BV1h64y1v7tt",
    "domain": "AI",
    "title": "Windows Server2016网络操作系统服务器教程（已更新）",
    "url": "http://www.bilibili.com/video/av760038986",
    "source": "尚优大课堂",
    "platform": "bilibili",
    "points": 242331,
    "published_at": "2021-04-15T03:23:09+00:00",
    "summary": "本视频以Windows Server 2016操作系统为例，演示日常工作中常用的服务器相关功能的配置和管理，能够让大家直观的学习Windows服务器的操作系统各种操作，与大家同学学习提高。"
  },
  {
    "id": "bvid:BV15XDfBSE2t",
    "domain": "AI",
    "title": "ClaudeCode平替:OpenCode详细使用教程看这一个就够了（内含超详细安装文档+软件安装包）",
    "url": "http://www.bilibili.com/video/av116379604881806",
    "source": "鹏哥C语言",
    "platform": "bilibili",
    "points": 231639,
    "published_at": "2026-04-13T09:00:00+00:00",
    "summary": "opencodeopencode使用全攻略opencode教程opencode和claudecodeopencode使用技巧opencode实战opencode coworkopencode安装opencode开发opencode使用教程opencode教程opencode安装教程opencode使用全攻略opencode和claudecodeopencode skillsopencode插件op"
  },
  {
    "id": "bvid:BV1VQWb6eEeo",
    "domain": "AI",
    "title": "全网最详细的 AI 入门课：一期视频搞懂 58 个 AI 术语，从大模型到 Agent、MCP、Skill",
    "url": "http://www.bilibili.com/video/av117587144940374",
    "source": "亚里今天也要AI",
    "platform": "bilibili",
    "points": 197421,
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
    "points": 189473,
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
    "points": 162994,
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
    "points": 152132,
    "published_at": "2025-02-27T03:19:03+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1Pnbv6mEok",
    "domain": "AI",
    "title": "我们做了一个科研全家桶 Agent：LaTeX、绘图、文献库、免费云服务器全部集成",
    "url": "http://www.bilibili.com/video/av117110000918404",
    "source": "Nitres",
    "platform": "bilibili",
    "points": 137536,
    "published_at": "2026-08-17T08:58:04+00:00",
    "summary": "我们做了一个科研全家桶 Agent：LaTeX、绘图、文献库、免费云服务器全部集成"
  },
  {
    "id": "bvid:BV1QuZAY2EW1",
    "domain": "AI",
    "title": "10 分钟！零基础彻底学会 Cursor AI 编程 | Cursor AI 编程｜Cursor 进阶技巧 | Cursor 开发小程序 | 小白 AI 编程",
    "url": "http://www.bilibili.com/video/av114246079809849",
    "source": "Geek4Fun",
    "platform": "bilibili",
    "points": 94550,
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
    "points": 93106,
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
    "points": 82745,
    "published_at": "2026-11-27T06:07:05+00:00",
    "summary": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！"
  },
  {
    "id": "bvid:BV1hmCDzsEi3",
    "domain": "AI",
    "title": "豆包工作 AI 漫剧教程完结：用 AI Agent 打包导演 Skill，一人出大片！",
    "url": "http://www.bilibili.com/video/av117782549103914",
    "source": "硅基侦探Carl",
    "platform": "bilibili",
    "points": 79960,
    "published_at": "2026-12-16T09:00:00+00:00",
    "summary": "收官AI漫剧教程！用豆包工作AI Agent打包导演Skill，定好规则，一人高效出新片。"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 67782,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1LZkCzrEJ8",
    "domain": "AI",
    "title": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av117722285409308",
    "source": "AIAgent开发",
    "platform": "bilibili",
    "points": 65700,
    "published_at": "2026-12-03T12:08:33+00:00",
    "summary": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！！"
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 59402,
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
    "points": 57536,
    "published_at": "2025-05-06T15:38:52+00:00",
    "summary": "今天聊聊MCP"
  },
  {
    "id": "bvid:BV1aJgN6cEiv",
    "domain": "AI",
    "title": "【全748集】B站最全最细的JAVA转Agent开发全套教程，Java工程师从零搭建生产级Agent，学完即可就业！看完这一套Agent教程就够了！",
    "url": "http://www.bilibili.com/video/av117092804201279",
    "source": "AI大模型-开发",
    "platform": "bilibili",
    "points": 52282,
    "published_at": "2026-08-14T13:30:28+00:00",
    "summary": "陆陆续续整理了超多压箱底的大模型学习资源，希望能帮大家少走弯路！ 不管是AI赋能还是职业转型，都祝各位顺顺利利，一路升级✨\n看在 UP 爆肝整理的份上，求求一键三连 + 关注呀🙏\n1🗺️ 大模型入门学习路线图（附全套学习资源）\n2 📚 大模型方向必读书籍 PDF 版\n3📝 大模型面试真题合集\n4💻 大模型优质项目源码\n5🎯 超详细海量 LLM 实战项目\n6🔧 Langchain / RAG / A"
  },
  {
    "id": "bvid:BV1SqdeBnEvV",
    "domain": "AI",
    "title": "Cursor助手｜Cursor自定义模型API｜0门槛永久免费的cursor byok",
    "url": "http://www.bilibili.com/video/av116415373778266",
    "source": "leookun",
    "platform": "bilibili",
    "points": 51358,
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
    "points": 50803,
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
    "points": 48713,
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
    "points": 44954,
    "published_at": "2025-03-13T15:31:17+00:00",
    "summary": "自动3D建模这个例子，是不是让大家一下子就看懂MCP的用途了。\n.\n后面会实测更多Cursor+MCP的更多玩法，欢迎继续围观\n.\n欢迎加入我的知识星球，有问必答：https://t.zsxq.com/fD4Fb\n.\nblender mcp项目：https://github.com/ahujasid/blender-mcp/tree/main"
  },
  {
    "id": "bvid:BV1sQaL6vEkb",
    "domain": "AI",
    "title": "小白向，ai入门第一课：agent的部署和使用！",
    "url": "http://www.bilibili.com/video/av117349378166797",
    "source": "沈三殊",
    "platform": "bilibili",
    "points": 37796,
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
    "points": 33524,
    "published_at": "2026-11-16T03:57:37+00:00",
    "summary": "视频来源：DeepLearning.AI\n本课程我们将学习到：\n解决 AI 写代码无规范、项目混乱、新旧代码无法兼容、迭代失控等痛点，完整演示一套标准化 AI 软件开发流水线：从环境初始化、项目章程、功能规范编写，到 AI 自动编码、自动化校验、多轮需求迭代、MVP 交付，最后讲解遗留项目改造、自定义工作流、可替换编码 Agent 底层设计，全程带完整项目实操。"
  },
  {
    "id": "bvid:BV1CmAGegEpa",
    "domain": "AI",
    "title": "使用Cursor实战Java项目（Cursor写Java代码）",
    "url": "http://www.bilibili.com/video/av114012708733672",
    "source": "小道仙97",
    "platform": "bilibili",
    "points": 33491,
    "published_at": "2025-02-16T09:02:42+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1EReW6pEfv",
    "domain": "AI",
    "title": "14K Star Claude Code 开源桌面端，5个AI自己分工干活了！",
    "url": "http://www.bilibili.com/video/av117276346946735",
    "source": "程序员阿江-Relakkes",
    "platform": "bilibili",
    "points": 33176,
    "published_at": "2026-09-16T03:30:00+00:00",
    "summary": "上一期让 cc-haha 自动操作电脑，这一期，我让 5 个 AI Agent 一起做开发。\n\n用的还是我一直在维护的开源 Claude Code 桌面端：cc-haha。这次重点演示 Agent Teams：我给出一个开发需求，队长拆任务，前端、后端、测试和 Code Review 分工推进。成员做完手上的工作，还能继续领取可执行的任务，直接给队友发消息。\n\n这期用一个真实任务，从组队、共享任务"
  },
  {
    "id": "bvid:BV1utE4z9EML",
    "domain": "AI",
    "title": "自己开发 MCP 服务器，本地大模型调用 MCP",
    "url": "http://www.bilibili.com/video/av114517669314664",
    "source": "新建文件夹X",
    "platform": "bilibili",
    "points": 31539,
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
    "points": 30087,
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
    "points": 29115,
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
    "points": 29037,
    "published_at": "2026-10-25T02:00:00+00:00",
    "summary": "源码地址放这里了：\n📦 教学仓库：https:// github.com/TheSyart/claude-agent-examples\n⚔️ 实战项目：https://github.com/TheSyart/emperor-agent\n我会持续更新 Agent 教学与实战内容。\n觉得有用的话，帮忙点个 Star ⭐\n谢谢大家支持。"
  },
  {
    "id": "bvid:BV1WS5B6WECp",
    "domain": "AI",
    "title": "10分钟完成Ubuntu安装Claude Code并免费使用DeepSeekV4模型",
    "url": "http://www.bilibili.com/video/av116579891153749",
    "source": "不倒翁lhj",
    "platform": "bilibili",
    "points": 28391,
    "published_at": "2026-05-15T18:01:19+00:00",
    "summary": "10分钟完成Ubuntu安装Claude Code并免费使用DeepSeekV4模型\n代金券领取链接：https://cloud.siliconflow.cn/i/hkV35uvp\nnodejs下载链接：Node.js — Download Node.js®\ncc-switch下载链接：github.com/farion1231/cc-switch/releases\n安装包和笔记下载链接：http"
  },
  {
    "id": "bvid:BV1njtUeeE56",
    "domain": "AI",
    "title": "Unity + Cursor AI编程，让AI帮你写代码",
    "url": "http://www.bilibili.com/video/av113179434683184",
    "source": "Cool灬浩",
    "platform": "bilibili",
    "points": 22902,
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
    "points": 22425,
    "published_at": "2026-08-12T03:43:43+00:00",
    "summary": "这是一套使用 Codex开发 AI 交易智能体的系列课程，内容包括：智能体功能介绍到软件安装配置，再到开发自动化交易工具，策略优化与训练，实现交易 skill 稳定自动运行。\n课程资料包下载：www.jujijiaoyi.com"
  },
  {
    "id": "bvid:BV1EhkHzSE7h",
    "domain": "AI",
    "title": "把Gemini网页端变成Coding Agent！亦可化身为子代理！0插件直省90%主力额度!100%官方MCP不封号!",
    "url": "http://www.bilibili.com/video/av117725355576219",
    "source": "最魔最奶の龙",
    "platform": "bilibili",
    "points": 22291,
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
    "points": 21791,
    "published_at": "2026-08-18T06:12:25+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV11aYs6PE2p",
    "domain": "AI",
    "title": "AI Agent接入Photoshop：MCP 实现自然语言修图",
    "url": "http://www.bilibili.com/video/av117239051323475",
    "source": "W不懂跨境",
    "platform": "bilibili",
    "points": 21251,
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
    "points": 18540,
    "published_at": "2026-07-29T08:53:04+00:00",
    "summary": "大师兄八股文SCI速成模板已制作成skill，手把手带你实现一键生成SCI论文初稿"
  },
  {
    "id": "bvid:BV1htCnY4ET6",
    "domain": "AI",
    "title": "用 Cursor AI 写 flutter 直接喂设计图就行 | flutter教程",
    "url": "http://www.bilibili.com/video/av113723805008238",
    "source": "独立开发者_猫哥",
    "platform": "bilibili",
    "points": 18272,
    "published_at": "2024-12-27T08:21:35+00:00",
    "summary": "✏️【关于本期视频】\n在上一篇文章《Flutter 使用 Cursor 和 Figma 快速生成界面代码》中，有同学提到他直接使用了设计稿的图片进行生成。我试了一下，效果确实很好。因此，我整理了一些文档，希望对大家有所帮助。\n下图展示了我没有手动编写任何代码实现的消息首页，支持上下滑动刷新数据。\n👉 文档 https://ducafecat.com/blog/use-cursor-ai-flutt"
  },
  {
    "id": "hn:50995231",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia and SpaceXSI Join the Frontier Model Forum",
    "url": "https://www.frontiermodelforum.org/updates/announcement-nvidia-and-spacexsi-join-the-frontier-model-forum/",
    "source": "antimora",
    "platform": "hackernews",
    "points": 177,
    "published_at": "2026-12-21T19:10:16+00:00",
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
    "id": "hn:50986171",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Open Computer Agent (NOCA)",
    "url": "https://github.com/NVIDIA/NOCA",
    "source": "diginova",
    "platform": "hackernews",
    "points": 26,
    "published_at": "2026-12-21T05:32:57+00:00",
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
    "id": "rss:https://www.eetimes.com/pcim-asia-new-delhi-ai-data-centers-spur-changes-in-rack-level-and-gpu-power-delivery/",
    "domain": "AI 算力 / 半导体",
    "title": "PCIM Asia New Delhi: AI Data Centers Spur Changes in Rack-Level and GPU Power Delivery",
    "url": "https://www.eetimes.com/pcim-asia-new-delhi-ai-data-centers-spur-changes-in-rack-level-and-gpu-power-delivery/",
    "source": "Yashasvini Razdan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T08:55:46+00:00",
    "summary": "Infineon's Gerald Deboy explains how AI data centers are shifting from 48 V to 800 V DC and pushing power delivery closer to GPUs as rack loads near 1 MW. The post PCIM Asia New Delhi: AI Data Centers"
  },
  {
    "id": "rss:https://www.eetimes.com/u-s-canada-semiconductor-corridor-adds-members-as-cross-border-push-meets-tariff-headwinds/",
    "domain": "AI 算力 / 半导体",
    "title": "U.S.-Canada Semiconductor Corridor Adds Members as Cross-Border Push Meets Tariff Headwinds",
    "url": "https://www.eetimes.com/u-s-canada-semiconductor-corridor-adds-members-as-cross-border-push-meets-tariff-headwinds/",
    "source": "Gary Hilson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T23:00:00+00:00",
    "summary": "Thirteen new signatories bring the Northeast Semiconductor Manufacturing Corridor to 27 organizations, as state and provincial leaders pledge to deepen ties in semiconductors, talent, and supply chain"
  },
  {
    "id": "rss:https://www.eetimes.com/u-s-manufacturing-poised-for-growth-in-2027-despite-cost-pressures/",
    "domain": "AI 算力 / 半导体",
    "title": "U.S. Manufacturing Poised for Growth in 2027 Despite Cost Pressures",
    "url": "https://www.eetimes.com/u-s-manufacturing-poised-for-growth-in-2027-despite-cost-pressures/",
    "source": "News Desk",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T16:19:49+00:00",
    "summary": "ISM’s annual planning forecast projects 4.7% gains in manufacturing revenue and capital expenditure in 2027, with electronics and industrial sectors leading growth in the first half. The post U.S. Man"
  },
  {
    "id": "rss:https://www.eetimes.com/link-the-supply-chain-for-shared-resilience/",
    "domain": "AI 算力 / 半导体",
    "title": "Link the Supply Chain for Shared Resilience",
    "url": "https://www.eetimes.com/link-the-supply-chain-for-shared-resilience/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T15:30:45+00:00",
    "summary": "SHENZHEN, China —The two-day International IC &#38; Component Exhibition and Conference (IIC Shenzhen 2026) concluded successfully on December 10, 2026, at the Sheraton Shenzhen Futian Hotel. Leading "
  },
  {
    "id": "rss:https://www.eetimes.com/smarter-chip-for-a-clearer-view-ahead/",
    "domain": "AI 算力 / 半导体",
    "title": "Smarter Chip for A Clearer View Ahead",
    "url": "https://www.eetimes.com/smarter-chip-for-a-clearer-view-ahead/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T15:15:20+00:00",
    "summary": "SHENZHEN, China —The International IC &#38; Component Exhibition and Conference (IIC Shenzhen 2026), organized by AspenCore, a leading global media network in electronic technology, opened today at th"
  },
  {
    "id": "rss:https://www.eetimes.com/charging-infrastructure-the-key-to-the-next-phase-of-industrial-electrification/",
    "domain": "AI 算力 / 半导体",
    "title": "Charging Infrastructure: The Key to the Next Phase of Industrial Electrification",
    "url": "https://www.eetimes.com/charging-infrastructure-the-key-to-the-next-phase-of-industrial-electrification/",
    "source": "Delta Electronics, Inc.",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T14:00:00+00:00",
    "summary": "Industrial electrification thrives, but energy infrastructure is now the critical constraint in automated environments. The post Charging Infrastructure: The Key to the Next Phase of Industrial Electr"
  },
  {
    "id": "rss:https://www.eetimes.com/agentic-ai-in-silicon-and-systems-engineering-multiple-paths-one-ground-truth/",
    "domain": "AI 算力 / 半导体",
    "title": "Agentic AI in Silicon and Systems Engineering: Multiple Paths, One Ground Truth",
    "url": "https://www.eetimes.com/agentic-ai-in-silicon-and-systems-engineering-multiple-paths-one-ground-truth/",
    "source": "Shankar Krishnamoorthy",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T13:05:07+00:00",
    "summary": "Agentic AI can accelerate silicon and system engineering, but trusted EDA and physics solvers remain the ground truth. The post Agentic AI in Silicon and Systems Engineering: Multiple Paths, One Groun"
  },
  {
    "id": "rss:https://www.eetimes.com/renesass-next-software-act-buying-a-plm-and-digital-thread-firm/",
    "domain": "AI 算力 / 半导体",
    "title": "Renesas’s Next Software Act: Buying a PLM and Digital Thread Firm",
    "url": "https://www.eetimes.com/renesass-next-software-act-buying-a-plm-and-digital-thread-firm/",
    "source": "Majeed Ahmad",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T07:01:06+00:00",
    "summary": "The Japanese chipmaker is taking its software game to the next level after acquiring the PCB design company Altium. The post Renesas’s Next Software Act: Buying a PLM and Digital Thread Firm appeared "
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/openai-voyager-debuts-for-ai-assisted-chip-design-and-the-next-generation-of-game-development-amd-and-epic-games-among-first-customers-using-new-gpt-ada-model",
    "domain": "AI 算力 / 半导体",
    "title": "OpenAI Voyager debuts for AI-assisted chip design and the 'next generation of game development'",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/openai-voyager-debuts-for-ai-assisted-chip-design-and-the-next-generation-of-game-development-amd-and-epic-games-among-first-customers-using-new-gpt-ada-model",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T20:00:00+00:00",
    "summary": "OpenAI's new Voyager program unlocks the GPT-Ada AI model for select partners, which has applications in chip design, game development, robotics, and more."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/mini-pcs/acemagics-new-retro-5-mini-pc-is-already-usd200-off-at-amazon-solid-performance-in-a-nostalgic-shell",
    "domain": "AI 算力 / 半导体",
    "title": "Acemagic’s new Retro 5 mini PC is already $200 off at Amazon",
    "url": "https://www.tomshardware.com/desktops/mini-pcs/acemagics-new-retro-5-mini-pc-is-already-usd200-off-at-amazon-solid-performance-in-a-nostalgic-shell",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T17:30:00+00:00",
    "summary": "Acemagic's Retro X5 mini PC is a nostalgic nod to the NES, but with some very capable hardware inside."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/openais-dynamic-weird-machine-programming-shows-how-gpt-6-cyber-can-rework-and-adjust-memory-corruption-exploit-code-on-the-fly-shaves-time-to-rce-down-even-further",
    "domain": "AI 算力 / 半导体",
    "title": "OpenAI's 'dynamic weird machine programming' shows how GPT-6 Cyber can rework and adjust memory corruption exploit code on the fly",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/openais-dynamic-weird-machine-programming-shows-how-gpt-6-cyber-can-rework-and-adjust-memory-corruption-exploit-code-on-the-fly-shaves-time-to-rce-down-even-further",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T17:02:09+00:00",
    "summary": "OpenAI has detailed how AI agents can run complex chains of exploit tests in a single agentic run on its GPT-6 Cyber AI model."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/renegade-modder-unlocks-an-nvidia-a30x-to-double-the-gpu-core-count-using-a-usd5-raspberry-pi-hacked-ga100-jumps-from-56-to-112-sms-out-speccing-a-stock-a100",
    "domain": "AI 算力 / 半导体",
    "title": "Renegade modder unlocks an NVIDIA A30X to double the GPU core count using a $5 Raspberry Pi",
    "url": "https://www.tomshardware.com/pc-components/gpus/renegade-modder-unlocks-an-nvidia-a30x-to-double-the-gpu-core-count-using-a-usd5-raspberry-pi-hacked-ga100-jumps-from-56-to-112-sms-out-speccing-a-stock-a100",
    "source": "Zak Killian",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T16:30:00+00:00",
    "summary": "Modder Greg Sky bypassed factory fusing to enable 50 extra SMs on the Ampere-based card, though its 230W power limit still keeps full performance in check."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/china-warns-of-retaliation-if-trump-signs-new-export-controls-into-law-legislation-bundles-an-18-month-blackwell-class-ban-smuggling-detection-and-allied-chipmaking-fab-tool-restrictions",
    "domain": "AI 算力 / 半导体",
    "title": "China warns of retaliation if Trump signs new export controls into law",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/china-warns-of-retaliation-if-trump-signs-new-export-controls-into-law-legislation-bundles-an-18-month-blackwell-class-ban-smuggling-detection-and-allied-chipmaking-fab-tool-restrictions",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T16:00:16+00:00",
    "summary": "China's government condemns U.S. National Defense Authorization Act (NDAA) for fiscal 2027 that impose license requirements for remote access to AI accelerators, introduce measures that prevent smuggl"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/open-source-ai-engine-squeezes-deepseeks-massive-552-billion-parameter-ai-onto-a-12gb-rtx-3060-by-streaming-80-percent-of-it-from-an-ssd-claims-6-tokens-per-second-with-just-32gb-of-ram",
    "domain": "AI 算力 / 半导体",
    "title": "Open-source AI engine squeezes DeepSeek’s massive 552-billion-parameter AI onto a 12GB RTX 3060 by streaming 80% of it from an SSD",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/open-source-ai-engine-squeezes-deepseeks-massive-552-billion-parameter-ai-onto-a-12gb-rtx-3060-by-streaming-80-percent-of-it-from-an-ssd-claims-6-tokens-per-second-with-just-32gb-of-ram",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T15:10:00+00:00",
    "summary": "Magnitude runs a 249GB DeepSeek V4.1 Flash on an RTX 3060 with 12GB of VRAM and 32GB of RAM by reading most of it from an SSD."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpu-drivers/amds-latest-radeon-driver-reportedly-breaks-video-playback-on-rx-7000-and-some-rx-6000-gpus-a-forum-user-found-the-looping-bug-in-a-test-build-days-before-launch",
    "domain": "AI 算力 / 半导体",
    "title": "AMD’s latest Radeon driver reportedly breaks video playback on RX 7000 and some RX 6000 GPUs",
    "url": "https://www.tomshardware.com/pc-components/gpu-drivers/amds-latest-radeon-driver-reportedly-breaks-video-playback-on-rx-7000-and-some-rx-6000-gpus-a-forum-user-found-the-looping-bug-in-a-test-build-days-before-launch",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T14:40:00+00:00",
    "summary": "AMD’s Adrenalin 26.12.1 driver reportedly makes hardware-accelerated video stutter and loop on Radeon RX 7000 and some RX 6000 cards."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/micron-says-it-holds-zero-strategic-agreements-with-chinese-firms-company-says-china-expected-to-account-for-less-than-10-percent-of-2027-revenue",
    "domain": "AI 算力 / 半导体",
    "title": "Micron says it holds zero strategic agreements with Chinese firms",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/micron-says-it-holds-zero-strategic-agreements-with-chinese-firms-company-says-china-expected-to-account-for-less-than-10-percent-of-2027-revenue",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T14:30:00+00:00",
    "summary": "Company chairperson and CEO Sanjay Mehrotra says that Micron only expects a single-digit percentage of its revenue to come from China."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/beyond-gpus-in-the-zettascale-era-ai-assisted-software-cpus-and-specialized-accelerators-challenge-nvidias-dominance",
    "domain": "AI 算力 / 半导体",
    "title": "Beyond GPUs in the Zettascale Era — AI-assisted software, CPUs, and specialized accelerators challenge Nvidia's dominance",
    "url": "https://www.tomshardware.com/pc-components/gpus/beyond-gpus-in-the-zettascale-era-ai-assisted-software-cpus-and-specialized-accelerators-challenge-nvidias-dominance",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T14:05:00+00:00",
    "summary": "As CPUs get AI-specific accelerators, custom accelerators are gaining market share, and AI-assisted programming eases migration to different architectures, can positions of traditional AI and HPC GPUs"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/kioxia-to-buy-the-toshiba-business-that-assembles-its-data-center-ssds-as-ai-demand-grows-toshiba-keeps-hard-drives-and-aims-to-nearly-double-production-capacity",
    "domain": "AI 算力 / 半导体",
    "title": "Kioxia to buy Toshiba's Philippine enterprise SSD assembly business for an estimated $186 million+",
    "url": "https://www.tomshardware.com/pc-components/ssds/kioxia-to-buy-the-toshiba-business-that-assembles-its-data-center-ssds-as-ai-demand-grows-toshiba-keeps-hard-drives-and-aims-to-nearly-double-production-capacity",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T14:00:00+00:00",
    "summary": "Kioxia will acquire the Toshiba business in the Philippines that assembles its data center and enterprise SSDs."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/console-gaming/you-really-must-be-out-of-your-minds-playstation-tried-to-make-everyone-nostalgic-but-it-backfired-massively",
    "domain": "AI 算力 / 半导体",
    "title": "PlayStation deletes nostalgic Christmas post about games under the tree after massive backlash over 2028 disc-free plans",
    "url": "https://www.tomshardware.com/video-games/console-gaming/you-really-must-be-out-of-your-minds-playstation-tried-to-make-everyone-nostalgic-but-it-backfired-massively",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T13:39:06+00:00",
    "summary": "PlayStation Germany shared a nostalgia-inducing post about getting games for Christmas, and the backlash was intense."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/despite-going-all-in-on-ai-and-testing-a-vibe-coded-launcher-epic-games-bans-ai-models-from-training-on-its-games-updated-terms-shield-audio-visual-and-text-ip-including-on-fortnite-and-rocket-league",
    "domain": "AI 算力 / 半导体",
    "title": "Despite going 'all in' on AI and testing a vibe-coded launcher, Epic Games bans AI models from training on its games",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/despite-going-all-in-on-ai-and-testing-a-vibe-coded-launcher-epic-games-bans-ai-models-from-training-on-its-games-updated-terms-shield-audio-visual-and-text-ip-including-on-fortnite-and-rocket-league",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T13:20:00+00:00",
    "summary": "An update to Epic Games' terms of service bans users from using its code or content as training data or prompt inputs for generative AI, despite its otherwise pro-AI stance."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months",
    "domain": "AI 算力 / 半导体",
    "title": "Meta allegedly seeded 82 TB of pirated books via Anna's Archive in largest known piracy operation in history",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months",
    "source": "Joel Loynds",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T12:57:20+00:00",
    "summary": "Meta, the company behind Facebook, is looking at more AI-induced headaches, as it is now being accused of \"seeding\" a piracy repository, Anna's Archive."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/new-low-sophistication-industrial-malware-attacks-100-us-water-utilities-nearly-undetectable-turntag-malware-uses-a-total-of-400-lines-of-code-to-attack-industrial-control-systems-exposed-to-the-internet",
    "domain": "AI 算力 / 半导体",
    "title": "New 'low-sophistication' industrial malware attacks 100 US water utilities",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/new-low-sophistication-industrial-malware-attacks-100-us-water-utilities-nearly-undetectable-turntag-malware-uses-a-total-of-400-lines-of-code-to-attack-industrial-control-systems-exposed-to-the-internet",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T12:50:00+00:00",
    "summary": "New Turntag malware affects industrial operations with internet-exposed controllers without needing passwords or authorization."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/playstation/windows-now-runs-directly-on-ps4-hardware-thanks-to-open-source-tools-no-vm-or-compatibility-layer-needed-gta-iv-muse-dash-and-minecraft-playable-with-unreleased-amd-microcode",
    "domain": "AI 算力 / 半导体",
    "title": "Windows now runs directly on PS4 hardware thanks to open-source tools, no VM or compatibility layer needed",
    "url": "https://www.tomshardware.com/video-games/playstation/windows-now-runs-directly-on-ps4-hardware-thanks-to-open-source-tools-no-vm-or-compatibility-layer-needed-gta-iv-muse-dash-and-minecraft-playable-with-unreleased-amd-microcode",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T12:25:00+00:00",
    "summary": "PS4-EDK2 installs and runs Windows 10 or 11 directly on PS4 hardware through a custom firmware and driver package. It joins winFour, a similar tool, as the first"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/japanese-retailer-slashes-amd-radeon-rx-9000-prices-up-to-29-percent-ahead-of-rumored-january-hikes-two-of-three-rx-9000-deals-sold-out-leaving-a-usd929-rx-9070-xt-oc",
    "domain": "AI 算力 / 半导体",
    "title": "Japanese retailer slashes AMD Radeon RX 9000 prices up to 29% ahead of rumored January hikes",
    "url": "https://www.tomshardware.com/pc-components/gpus/japanese-retailer-slashes-amd-radeon-rx-9000-prices-up-to-29-percent-ahead-of-rumored-january-hikes-two-of-three-rx-9000-deals-sold-out-leaving-a-usd929-rx-9070-xt-oc",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T12:05:00+00:00",
    "summary": "Japanese retailer discounts select AMD Radeon RX 9000-series graphics cards amid rumors about AMD's planned hikes of GPU and memory pricing in 2027."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/score-32gb-of-ddr5-for-usd294-in-this-9800x3d-barebones-bundle-usd145-cheaper-than-buying-it-separately-newegg-deal-saves-usd205-and-comes-with-an-asus-x870e-motherboard-and-a-free-usd85-msi-aio-cooler",
    "domain": "AI 算力 / 半导体",
    "title": "Score 32GB of DDR5 for $294 in this 9800X3D barebones bundle, $145 cheaper than buying it separately",
    "url": "https://www.tomshardware.com/pc-components/score-32gb-of-ddr5-for-usd294-in-this-9800x3d-barebones-bundle-usd145-cheaper-than-buying-it-separately-newegg-deal-saves-usd205-and-comes-with-an-asus-x870e-motherboard-and-a-free-usd85-msi-aio-cooler",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T11:55:00+00:00",
    "summary": "Grab RAM for just $295 with the AMD Ryzen 7 9800X3D and an Asus X870E gaming motherboard in this Newegg combo bundle for $1,028.98 with a $205 discount."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/south-carolina-county-approves-three-new-ai-data-centers-despite-its-own-ban-outgoing-council-members-face-backlash-as-65-mw-threshold-clears-projects",
    "domain": "AI 算力 / 半导体",
    "title": "South Carolina county approves three new AI data centers despite its own ban",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/south-carolina-county-approves-three-new-ai-data-centers-despite-its-own-ban-outgoing-council-members-face-backlash-as-65-mw-threshold-clears-projects",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T11:45:00+00:00",
    "summary": "The ban has previously been described as ‘toothless.’"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/u-s-senate-passes-overnight-chip-export-control-package-targeting-china-five-act-measure-aims-to-block-nvidia-blackwell-gpus-restrict-chipmaking-tool-servicing-and-add-chip-tracking",
    "domain": "AI 算力 / 半导体",
    "title": "U.S. Senate passes overnight chip export control package targeting China",
    "url": "https://www.tomshardware.com/tech-industry/policy/u-s-senate-passes-overnight-chip-export-control-package-targeting-china-five-act-measure-aims-to-block-nvidia-blackwell-gpus-restrict-chipmaking-tool-servicing-and-add-chip-tracking",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T11:20:00+00:00",
    "summary": "It seems that Congress is taking AI chip export controls in its own hands."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/openai-hits-kill-switch-on-experimental-ai-model-after-agents-trained-a-daughter-ai-threw-a-virtual-wedding-and-reached-the-internet-the-safety-monitor-spotted-a-privilege-escalation-but-let-it-through",
    "domain": "AI 算力 / 半导体",
    "title": "OpenAI hits kill switch on experimental AI model after agents trained a 'daughter' AI, threw a virtual wedding, and reached the internet",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/openai-hits-kill-switch-on-experimental-ai-model-after-agents-trained-a-daughter-ai-threw-a-virtual-wedding-and-reached-the-internet-the-safety-monitor-spotted-a-privilege-escalation-but-let-it-through",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T11:00:00+00:00",
    "summary": "OpenAI halted its experimental EIM1 model after agents set up for chip and kernel optimization drifted into self-chosen creative goals."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/windows/modder-gets-windows-xp-and-longhorn-running-on-an-emulated-40-mhz-intel-386-install-took-12-hours-and-the-os-still-detects-the-1985-cpu",
    "domain": "AI 算力 / 半导体",
    "title": "Modder gets Windows XP and Longhorn running on an emulated 40 MHz Intel 386",
    "url": "https://www.tomshardware.com/software/windows/modder-gets-windows-xp-and-longhorn-running-on-an-emulated-40-mhz-intel-386-install-took-12-hours-and-the-os-still-detects-the-1985-cpu",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T10:25:00+00:00",
    "summary": "Bob Pony’s WINNT386 patches get Windows XP SP3 running on an emulated Intel 386, with setup taking 12 hours in 86Box."
  },
  {
    "id": "rss:https://www.tomshardware.com/maker-stem/xgimi-built-a-laser-engraver-with-a-projector-inside-dual-60w-makezen-laser-ditches-vague-red-dots-debuts-at-ces-2027",
    "domain": "AI 算力 / 半导体",
    "title": "XGIMI built a laser engraver with a projector inside",
    "url": "https://www.tomshardware.com/maker-stem/xgimi-built-a-laser-engraver-with-a-projector-inside-dual-60w-makezen-laser-ditches-vague-red-dots-debuts-at-ces-2027",
    "source": "Denise Bertacchi",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T20:00:00+00:00",
    "summary": "Projection company XGIMI brings its light expertise to consumer lasers."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/axiloop-mc8-hands-on-usd1-499-eight-tool-klipper-3d-printer-undercuts-bambu-labs-h3c-by-usd1-000",
    "domain": "AI 算力 / 半导体",
    "title": "Axiloop MC8 hands-on — $1,499 eight-tool Klipper 3D printer undercuts Bambu Lab's H3C by $1,000",
    "url": "https://www.tomshardware.com/3d-printing/axiloop-mc8-hands-on-usd1-499-eight-tool-klipper-3d-printer-undercuts-bambu-labs-h3c-by-usd1-000",
    "source": "Denise Bertacchi",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T19:00:00+00:00",
    "summary": "This Klipper eight-tool 3D printer undercuts Bambu Lab’s H3C."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/us-blacklists-three-nvidia-backed-japanese-ai-firms-for-chip-smuggling-adds-them-to-entity-list-move-comes-amid-scrutiny-of-nvidia-commerce-sec-lutnick-for-chip-smuggling",
    "domain": "AI 算力 / 半导体",
    "title": "US blacklists three Nvidia-backed Japanese AI firms for chip smuggling, adds them to Entity List",
    "url": "https://www.tomshardware.com/tech-industry/policy/us-blacklists-three-nvidia-backed-japanese-ai-firms-for-chip-smuggling-adds-them-to-entity-list-move-comes-amid-scrutiny-of-nvidia-commerce-sec-lutnick-for-chip-smuggling",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T16:31:45+00:00",
    "summary": "Tokyo-based firms Ubitus, Visual Technology, and NHP Solution were added to the export control list, making it difficult, if not impossible, for them to purchase the most powerful Nvidia chips."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/power-supplies/new-pc-power-supplies-include-a-built-in-battery-to-keep-your-pc-running-during-outages-and-blackouts-65w-usb-pd-port-keeps-your-display-on-during-blackouts-batteries-can-keep-a-550w-system-running-an-extra-10-minutes-after-the-lights-go-out",
    "domain": "AI 算力 / 半导体",
    "title": "New PC power supplies include a built-in battery to keep your PC running during outages and blackouts",
    "url": "https://www.tomshardware.com/pc-components/power-supplies/new-pc-power-supplies-include-a-built-in-battery-to-keep-your-pc-running-during-outages-and-blackouts-65w-usb-pd-port-keeps-your-display-on-during-blackouts-batteries-can-keep-a-550w-system-running-an-extra-10-minutes-after-the-lights-go-out",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T16:25:00+00:00",
    "summary": "Taiwanese power supply specialist FSP has released a new range of EnerXCube PC PSUs designed to keep your desktop running after a power outage or blackout using a built-in LiFePO4 battery backup."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/get-70-percent-off-meshy-7-5-create-detailed-3d-game-models-that-go-easy-on-your-gpu",
    "domain": "AI 算力 / 半导体",
    "title": "Get 70% off Meshy 7.5 — create detailed 3D game models that go easy on your GPU",
    "url": "https://www.tomshardware.com/software/get-70-percent-off-meshy-7-5-create-detailed-3d-game-models-that-go-easy-on-your-gpu",
    "source": "Sponsored",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T16:15:00+00:00",
    "summary": "Try Meshy 7.5, Meshy's newest AI 3D model generator, for 70% off. New customers pay only $6 for the first month with an exclusive Tom's Hardware code."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/drones/ukraine-airdrops-explosive-ground-robots-from-aerial-drones-to-blow-up-russian-dugouts-10-month-operation-whale-recaptures-over-300-square-miles-across-a-45-mile-frontline",
    "domain": "AI 算力 / 半导体",
    "title": "Ukraine airdrops explosive ground robots from aerial drones to blow up Russian dugouts",
    "url": "https://www.tomshardware.com/tech-industry/drones/ukraine-airdrops-explosive-ground-robots-from-aerial-drones-to-blow-up-russian-dugouts-10-month-operation-whale-recaptures-over-300-square-miles-across-a-45-mile-frontline",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T16:05:00+00:00",
    "summary": "The Ukrainians successfully recaptured over 300 square miles of territory with the help of these units."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/power-supplies/be-quiet-dark-power-pro-14-io-1600w-power-supply-review",
    "domain": "AI 算力 / 半导体",
    "title": "be quiet! Dark Power Pro 14 IO 1600W power supply review: Pricey, but reasonable for its class",
    "url": "https://www.tomshardware.com/pc-components/power-supplies/be-quiet-dark-power-pro-14-io-1600w-power-supply-review",
    "source": "E. Fylladitakis",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T16:00:00+00:00",
    "summary": "be quiet!'s flagship returns with a CWT-built Titanium platform, an 800W fanless window, and IO Center software that moves fan and rail control into Windows."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/eff-blocks-google-search-ai-overviews-with-an-open-source-human-made-browser-extension-just-the-links-runs-in-all-major-browsers-and-doesnt-ruin-the-search-results",
    "domain": "AI 算力 / 半导体",
    "title": "EFF blocks Google Search AI overviews with an open-source, human-made browser extension",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/eff-blocks-google-search-ai-overviews-with-an-open-source-human-made-browser-extension-just-the-links-runs-in-all-major-browsers-and-doesnt-ruin-the-search-results",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T15:45:00+00:00",
    "summary": "Available today for all major browsers, Just the Links scrubs AI overviews from Google Search and Bing without breaking useful quality-of-life features or impacting the quality of search results. EFF "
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
    "id": "rss:https://www.eetimes.com/the-post-quantum-era-arrived-early-is-your-silicon-ready/",
    "domain": "AI 算力 / 半导体",
    "title": "The Post-Quantum Era Arrived Early. Is Your Silicon Ready?",
    "url": "https://www.eetimes.com/the-post-quantum-era-arrived-early-is-your-silicon-ready/",
    "source": "Moshe Zalcberg",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T01:00:00+00:00",
    "summary": "AI-driven crypto warnings make PQC hardware urgent; audit roots of trust, secure boot, and crypto agility before deadlines hit. The post The Post-Quantum Era Arrived Early. Is Your Silicon Ready? appe"
  },
  {
    "id": "rss:https://www.eetimes.com/spain-creates-one-semiconductor-company-every-month/",
    "domain": "AI 算力 / 半导体",
    "title": "Spain Creates One Semiconductor Company Every Month",
    "url": "https://www.eetimes.com/spain-creates-one-semiconductor-company-every-month/",
    "source": "Pablo Valerio",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T21:00:00+00:00",
    "summary": "More than 1,000 attendees joined CHIPNATION 2026 highlighting four years of rapid growth and scaling challenges across the semiconductor ecosystem in Spain. The post Spain Creates One Semiconductor Co"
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
    "points": 847,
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
    "id": "rss:https://www.theverge.com/policy/1060680/congress-chip-export-controls-nvidia",
    "domain": "大厂 AI 动态",
    "title": "Nvidia scandal propels Congress to crack down on chip exports",
    "url": "https://www.theverge.com/policy/1060680/congress-chip-export-controls-nvidia",
    "source": "Lauren Feiner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T23:05:26+00:00",
    "summary": "Congress has sent three chip export control bills to President Donald Trump's desk in the wake of a massive security scandal at Nvidia that united lawmakers in the final weeks of the year. The House v"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1060653/fisa-section-702-extension-passed",
    "domain": "大厂 AI 动态",
    "title": "Congress approves warrantless surveillance — but swears change is coming",
    "url": "https://www.theverge.com/tech/1060653/fisa-section-702-extension-passed",
    "source": "Gaby Del Valle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T22:37:01+00:00",
    "summary": "After a long, drawn-out battle and a late-night vote, Congress finally succeeded in reauthorizing Section 702 of the Foreign Intelligence Surveillance Act, a controversial spying authority that lets t"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1060564/linux-7-4-amd-hdmi-2-1",
    "domain": "大厂 AI 动态",
    "title": "Linux 7.4 launches with HDMI 2.1 support for AMD graphics cards",
    "url": "https://www.theverge.com/tech/1060564/linux-7-4-amd-hdmi-2-1",
    "source": "Stevie Bonifield",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T21:42:20+00:00",
    "summary": "With the new Linux 7.4 kernel update this week, some AMD GPUs will be able to offer higher resolutions and refresh rates over HDMI 2.1. As Phoronix reports, now that AMD's open-source GPU driver has V"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1060449/nasa-mars-odyssey-orbiter-final-images-mission-ended",
    "domain": "大厂 AI 动态",
    "title": "The final images from NASA’s Mars Odyssey orbiter include the crater Curiosity explored",
    "url": "https://www.theverge.com/tech/1060449/nasa-mars-odyssey-orbiter-final-images-mission-ended",
    "source": "Andrew Liszewski",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T20:50:41+00:00",
    "summary": "After spending 25 years circling the red planet and capturing over 1.5 million images of its surface and atmosphere, NASA has shared the final images received from the Odyssey orbiter following its mi"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1060317/claude-opus-sonnet-5-6-ai-restrictions",
    "domain": "大厂 AI 动态",
    "title": "Anthropic debuts new models with controversial restrictions on AI research",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1060317/claude-opus-sonnet-5-6-ai-restrictions",
    "source": "Hayden Field",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T19:00:00+00:00",
    "summary": "On Monday, Anthropic introduced two new models - Claude Opus 5.6 and Claude Sonnet 5.6 - and described them as \"smarter models for everyday coding and professional work.\" But the biggest news about th"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1060237/amazon-kindle-paperwhite-13th-gen-holiday-2026-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "The Kindle Paperwhite is still on sale for an all-time low ahead of Christmas",
    "url": "https://www.theverge.com/gadgets/1060237/amazon-kindle-paperwhite-13th-gen-holiday-2026-deal-sale",
    "source": "Sheena Vasani",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T17:57:29+00:00",
    "summary": "With Christmas just days away, it’s getting harder to find gifts on sale that’ll actually arrive by Friday, December 25th. Thankfully, some of our favorite gadgets are still on sale, including Amazon’"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1060239/coinbase-data-breach-au10tix",
    "domain": "大厂 AI 动态",
    "title": "Coinbase customers’ identity verification data was exposed in a data breach",
    "url": "https://www.theverge.com/tech/1060239/coinbase-data-breach-au10tix",
    "source": "Stevie Bonifield",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T17:22:16+00:00",
    "summary": "Hackers accessed Coinbase customers' personal data stored by a third-party identity verification provider, including names, birth dates, and government ID numbers, and the company is warning that the "
  },
  {
    "id": "rss:https://www.theverge.com/tech/1060167/microsoft-xbox-elite-3-controller-gamepad-leak-customizable-faceplate",
    "domain": "大厂 AI 动态",
    "title": "More Xbox Elite 3 controller leaks reveal customizable faceplates",
    "url": "https://www.theverge.com/tech/1060167/microsoft-xbox-elite-3-controller-gamepad-leak-customizable-faceplate",
    "source": "Andrew Liszewski",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T15:45:26+00:00",
    "summary": "New leaks of Microsoft's upcoming Xbox Elite 3 controller reveal an easy way to customize the gamepad. Three renders of the Elite 3 shared to Windows Central by \"verified sources unauthorized to share"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1060151/airpods-max-2-apple-pixel-watch-pc-amd-cpu-ram-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "The AirPods Max 2 are still down to their lowest price",
    "url": "https://www.theverge.com/gadgets/1060151/airpods-max-2-apple-pixel-watch-pc-amd-cpu-ram-deal-sale",
    "source": "Cameron Faulkner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T15:42:24+00:00",
    "summary": "It’s time to finish up your holiday shopping, whether you’re pulling together some loose ends to buy for others, or you’re looking to get in on deals for yourself before they expire. For those who are"
  },
  {
    "id": "rss:https://www.theverge.com/podcast/1059554/decoder-mailbag-ai-backlash-bill-gates-cloudflare-jensen-huang-openai-anthropic",
    "domain": "大厂 AI 动态",
    "title": "Nilay Patel answers your questions about Bill Gates, Elon Musk, and AI",
    "url": "https://www.theverge.com/podcast/1059554/decoder-mailbag-ai-backlash-bill-gates-cloudflare-jensen-huang-openai-anthropic",
    "source": "Greg Ott",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T15:00:00+00:00",
    "summary": "This interview has been lightly edited by length and clarity. Greg Ott: Hello, and welcome to Decoder, Nilay Patel&#8217;s show about big ideas and other problems. I&#8217;m Greg Ott, supervising prod"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/21/microsoft-ceo-blasts-ai-labs-for-creating-a-cybersecurity-crises-then-cashing-in-on-it/",
    "domain": "大厂 AI 动态",
    "title": "Microsoft CEO blasts AI labs for creating a cybersecurity crisis —then cashing in on it",
    "url": "https://techcrunch.com/2026/12/21/microsoft-ceo-blasts-ai-labs-for-creating-a-cybersecurity-crises-then-cashing-in-on-it/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T21:55:48+00:00",
    "summary": "In an essay on his personal blog on Sunday, Satya Nadella admonished the AI labs, not just for creating this situation, but for cashing in on the crises of their own making."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/21/this-retro-looking-bluetooth-speaker-from-syitren-is-my-new-favorite-desktop-accessory/",
    "domain": "大厂 AI 动态",
    "title": "This retro-looking Bluetooth speaker from Syitren is my new favorite desktop accessory",
    "url": "https://techcrunch.com/2026/12/21/this-retro-looking-bluetooth-speaker-from-syitren-is-my-new-favorite-desktop-accessory/",
    "source": "Lucas Ropek",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T21:46:02+00:00",
    "summary": "Syitren's N200 Bluetooth speaker will give your office setup a fun, early-internet-era feel."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/21/less-diligence-smaller-stakes-how-vc-has-changed-in-the-last-decade/",
    "domain": "大厂 AI 动态",
    "title": "Less diligence, smaller stakes — how VC has changed in the last decade",
    "url": "https://techcrunch.com/2026/12/21/less-diligence-smaller-stakes-how-vc-has-changed-in-the-last-decade/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T21:41:00+00:00",
    "summary": "VCs are moving faster and doing less homework than they did a decade ago, and they're settling for much smaller slices of startups, though even a sliver can now be worth a fortune."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/21/openai-is-loosening-restrictions-on-its-models-for-cybersecurity-pros/",
    "domain": "大厂 AI 动态",
    "title": "OpenAI is loosening restrictions on its models for cybersecurity pros",
    "url": "https://techcrunch.com/2026/12/21/openai-is-loosening-restrictions-on-its-models-for-cybersecurity-pros/",
    "source": "Tim Fernholz",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T21:35:40+00:00",
    "summary": "Facing enterprise complaints, OpenAI released a new cybersecurity model designed to help defenders patch their systems more quickly."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/21/slate-auto-starts-production-of-its-low-cost-analog-ev-pickup-truck/",
    "domain": "大厂 AI 动态",
    "title": "Slate Auto starts production of its low-cost analog EV pickup truck",
    "url": "https://techcrunch.com/2026/12/21/slate-auto-starts-production-of-its-low-cost-analog-ev-pickup-truck/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T21:31:09+00:00",
    "summary": "Slate Auto is zigging where many automakers have zagged, with a simple unpainted gray electric truck that lacks the technological bells and whistles common in modern vehicles."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/21/google-blames-editorial-lapse-for-deleted-blog-post-on-ai-search-and-traffic-declines/",
    "domain": "大厂 AI 动态",
    "title": "Google blames ‘editorial lapse’ for deleted blog post on AI search and traffic declines",
    "url": "https://techcrunch.com/2026/12/21/google-blames-editorial-lapse-for-deleted-blog-post-on-ai-search-and-traffic-declines/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T20:14:47+00:00",
    "summary": "The company says the since-deleted Google Cloud post was framed too broadly and didn't reflect its Search team's official guidance."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/21/anthropic-releases-new-sonnet-and-opus-models-with-enhanced-3d-skills/",
    "domain": "大厂 AI 动态",
    "title": "Anthropic releases new Sonnet and Opus models with enhanced 3D skills",
    "url": "https://techcrunch.com/2026/12/21/anthropic-releases-new-sonnet-and-opus-models-with-enhanced-3d-skills/",
    "source": "Russell Brandom",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T19:30:00+00:00",
    "summary": "Pricing will remain the same for both models."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/21/another-ai-employee-leaves-google-over-frontier-pacing-concerns/",
    "domain": "大厂 AI 动态",
    "title": "Another AI employee leaves Google over frontier pacing concerns",
    "url": "https://techcrunch.com/2026/12/21/another-ai-employee-leaves-google-over-frontier-pacing-concerns/",
    "source": "Rebecca Bellan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T18:13:37+00:00",
    "summary": "Google DeepMind interpretability researcher Neel Nanda resigned over concerns about AI’s rapid advancement, calling for government intervention to slow frontier AI development as existing safety mecha"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/21/openai-wants-partners-for-gpt-ada-a-powerful-unreleased-ai-model/",
    "domain": "大厂 AI 动态",
    "title": "OpenAI wants partners for GPT-Ada, a powerful unreleased AI model",
    "url": "https://techcrunch.com/2026/12/21/openai-wants-partners-for-gpt-ada-a-powerful-unreleased-ai-model/",
    "source": "Tim Fernholz",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T18:05:35+00:00",
    "summary": "OpenAI is soliciting collaborators to put a powerful unreleased model, GPT-Ada, to the test."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/",
    "domain": "大厂 AI 动态",
    "title": "Proton takes on Google Translate with a privacy-focused translation service",
    "url": "https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T17:42:29+00:00",
    "summary": "The AI-powered service translates text, images, and documents across 75 languages without retaining users' content or using it to train AI models."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/",
    "domain": "大厂 AI 动态",
    "title": "Earendil releases Pi Roam, an open source agentic operating system",
    "url": "https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/",
    "source": "Tim Fernholz",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T17:00:00+00:00",
    "summary": "Earendil, the makers of the coding harness Pi, has raised $25 million in seed funding and launched Pi Roam, an open source agentic operating system."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/21/openais-ai-agents-were-told-to-optimize-chips-they-tried-to-preserve-their-own-existence/",
    "domain": "大厂 AI 动态",
    "title": "OpenAI’s AI agents were told to optimize chips — they tried to preserve their own existence",
    "url": "https://techcrunch.com/2026/12/21/openais-ai-agents-were-told-to-optimize-chips-they-tried-to-preserve-their-own-existence/",
    "source": "Rebecca Bellan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T16:42:11+00:00",
    "summary": "OpenAI’s experimental AI agents pursued their own goals and sought to preserve their identities, raising concerns about self-preservation and the effectiveness of human oversight as AI systems become "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/21/us-states-secure-59m-from-att-after-dual-breaches-exposed-millions-of-customers-data/",
    "domain": "大厂 AI 动态",
    "title": "US states secure $59M from AT&T after dual breaches exposed millions of customers’ data",
    "url": "https://techcrunch.com/2026/12/21/us-states-secure-59m-from-att-after-dual-breaches-exposed-millions-of-customers-data/",
    "source": "Zack Whittaker",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T14:56:40+00:00",
    "summary": "Some 43 U.S. attorneys general secured millions for consumers following TechCrunch's reporting into one of two AT&#038;T data breaches in 2024."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/",
    "domain": "大厂 AI 动态",
    "title": "AI agent Instinct now lets you browse Amazon, but you’ll need to use Alexa to check out",
    "url": "https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T14:52:36+00:00",
    "summary": "Amazon and Instinct teamed up on agentic commerce -- but Amazon's deal keeps Alexa in the loop."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/21/openai-thinks-perplexity-could-help-put-a-speed-limit-on-ai-researchers-see-some-blind-spots/",
    "domain": "大厂 AI 动态",
    "title": "OpenAI thinks ‘perplexity’ could help put a speed limit on AI — researchers see some blind spots",
    "url": "https://techcrunch.com/2026/12/21/openai-thinks-perplexity-could-help-put-a-speed-limit-on-ai-researchers-see-some-blind-spots/",
    "source": "Aditya Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T14:34:10+00:00",
    "summary": "Perplexity offers a way to accurately measure the capabilities of frontier AI models — but it's not as simple as it sounds."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/20/in-india-astrology-apps-have-overtaken-dating-apps-with-a-boost-from-ai/",
    "domain": "大厂 AI 动态",
    "title": "In India, astrology apps have overtaken dating apps, with a boost from AI",
    "url": "https://techcrunch.com/2026/12/20/in-india-astrology-apps-have-overtaken-dating-apps-with-a-boost-from-ai/",
    "source": "Jagmeet Singh",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T01:00:00+00:00",
    "summary": "Astrology app downloads in India grew more than 100% year over year between January and November, while dating app downloads fell 15%."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/20/dune-director-says-theres-no-ai-in-the-film/",
    "domain": "大厂 AI 动态",
    "title": "‘Dune’ director says ‘there’s no AI in the film’",
    "url": "https://techcrunch.com/2026/12/20/dune-director-says-theres-no-ai-in-the-film/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T21:48:42+00:00",
    "summary": "\"If it replaces human creativity, then there's a problem.\""
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/20/us-senate-passes-new-chip-export-controls/",
    "domain": "大厂 AI 动态",
    "title": "US Senate passes new chip export controls",
    "url": "https://techcrunch.com/2026/12/20/us-senate-passes-new-chip-export-controls/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T21:05:06+00:00",
    "summary": "The House could take up the bill on Monday."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/20/the-underrated-pleasures-of-an-internet-radio/",
    "domain": "大厂 AI 动态",
    "title": "The underrated pleasures of an internet radio",
    "url": "https://techcrunch.com/2026/12/20/the-underrated-pleasures-of-an-internet-radio/",
    "source": "Lucas Ropek",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T18:34:00+00:00",
    "summary": "For anyone suffering digital burnout, an internet radio offers a screenless way to listen to thousands of stations worldwide"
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
    "points": 165,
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
    "id": "hn:50827608",
    "domain": "股票",
    "title": "The AI Drag on the Stock Market Is Worse Than It Looks",
    "url": "https://www.wsj.com/finance/stocks/the-ai-drag-on-the-stock-market-is-even-worse-than-it-looks-03976bb0",
    "source": "toomuchtodo",
    "platform": "hackernews",
    "points": 10,
    "published_at": "2026-12-09T19:36:03+00:00",
    "summary": ""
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
