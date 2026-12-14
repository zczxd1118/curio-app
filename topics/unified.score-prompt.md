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

- 今日日期：`2026-12-14`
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
  "date": "2026-12-14",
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
    "points": 2218231,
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
    "points": 1734856,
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
    "points": 1551762,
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
    "points": 1544836,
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
    "points": 776246,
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
    "points": 599328,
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
    "points": 526238,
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
    "points": 512462,
    "published_at": "2026-07-08T03:10:00+00:00",
    "summary": "安装包+全部配套课程源码+学习资料\n\n领取方式：关注 + 私信【让我看看】！"
  },
  {
    "id": "bvid:BV1FZsi6qEaF",
    "domain": "AI",
    "title": "我用豆包工作造了台满血AI手机，能控制任意软件！",
    "url": "http://www.bilibili.com/video/av117647492647517",
    "source": "晨钟酱Official",
    "platform": "bilibili",
    "points": 500198,
    "published_at": "2026-11-21T02:05:00+00:00",
    "summary": "故事还要从5年我开发的《自动化助手》开始说起。这是一款可以编写自动化脚本，实现点击、滑动、模拟键盘输入、打开或关闭App的工具。家里不用的闲置手机，都可以连上电脑，自动完成一些日常任务。不过这个工具的缺点也很明显，那就是没有思考能力，根本看不懂手机屏幕中的内容。\n直到4年后，我借助《豆包工作》客户端。利用豆包大模型操作手机相关的训练优势，成功做出了一款能操作任意手机的SKILL！它的最终效果到底怎"
  },
  {
    "id": "bvid:BV1qJs16WEJj",
    "domain": "AI",
    "title": "今天体验的人生副本是:沉迷vibe coding走火入魔的AI嘉豪",
    "url": "http://www.bilibili.com/video/av117635899524333",
    "source": "vibe睦头人",
    "platform": "bilibili",
    "points": 450280,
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
    "points": 445839,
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
    "points": 440726,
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
    "points": 430584,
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
    "points": 393272,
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
    "points": 343673,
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
    "points": 317350,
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
    "points": 299842,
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
    "points": 251647,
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
    "points": 188985,
    "published_at": "2025-04-18T12:48:54+00:00",
    "summary": "MCPPPPPPPPPPPPPPPPPPPP"
  },
  {
    "id": "bvid:BV1VQWb6eEeo",
    "domain": "AI",
    "title": "全网最详细的 AI 入门课：一期视频搞懂 58 个 AI 术语，从大模型到 Agent、MCP、Skill",
    "url": "http://www.bilibili.com/video/av117587144940374",
    "source": "亚里今天也要AI",
    "platform": "bilibili",
    "points": 167486,
    "published_at": "2026-11-09T15:20:10+00:00",
    "summary": "这可能是你看过的，最详细的 AI 入门课。\n一期视频，带你搞懂 AI 里最常见的 58 个概念和名词：从最基础的大模型、Token，到现在最火的 Agent、MCP、Skill，每一个都讲清楚它是什么、怎么工作，和其他概念有什么区别。\n五个部分循序渐进，最后用学到的词，一句一句读懂一页真的模型更新日志。\n\n00:00 开场\n00:27 课程路线：五个部分\n【第一部分 AI 和大模型是什么】\n00:"
  },
  {
    "id": "bvid:BV1oG3w6wEZB",
    "domain": "AI",
    "title": "【Codex入门】10分钟速通Codex搞定Vibe Coding!",
    "url": "http://www.bilibili.com/video/av116992023462138",
    "source": "学姐潇潇",
    "platform": "bilibili",
    "points": 166992,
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
    "points": 162833,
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
    "points": 152087,
    "published_at": "2025-02-27T03:19:03+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1R3CwzREs6",
    "domain": "AI",
    "title": "【Re:从零开始的AI学习】多 Agent 到底怎么协作？",
    "url": "http://www.bilibili.com/video/av117734264342040",
    "source": "卡普迪姆",
    "platform": "bilibili",
    "points": 123113,
    "published_at": "2026-12-05T14:54:50+00:00",
    "summary": "这期聊聊多个 Agent 到底怎么协作：让一个主 Agent 把别家的官方工具当成 sub-agent 来用，让多个 agent 一起帮你干活，大幅提升效率和可玩性！\n\n片里讲的派活 Skill（/team 和 /setup-teams）放在我们的 Skill 仓库，可以直接下载，再改成你自己的 → https://github.com/nagi-studio/skills\n\n⚠️ 视频里出现的平"
  },
  {
    "id": "bvid:BV1QuZAY2EW1",
    "domain": "AI",
    "title": "10 分钟！零基础彻底学会 Cursor AI 编程 | Cursor AI 编程｜Cursor 进阶技巧 | Cursor 开发小程序 | 小白 AI 编程",
    "url": "http://www.bilibili.com/video/av114246079809849",
    "source": "Geek4Fun",
    "platform": "bilibili",
    "points": 94473,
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
    "points": 89175,
    "published_at": "2026-10-02T09:25:00+00:00",
    "summary": "本套教程专门为零基础学员而制，全程干货无废话，喜欢的小伙伴记得点赞三连喔 ~"
  },
  {
    "id": "bvid:BV19wXvBpEaL",
    "domain": "AI",
    "title": "认真用 Claude Code 的人，迟早会遇见 Everything Claude Code",
    "url": "http://www.bilibili.com/video/av116319122885806",
    "source": "极客魔导师",
    "platform": "bilibili",
    "points": 64242,
    "published_at": "2026-03-30T16:47:51+00:00",
    "summary": "Everything Claude Code 是目前 GitHub 上 116K star 的 Claude Code 配置项目。本期从斜杠命令、子代理、Hooks 到学习系统，带你把这个项目真正用起来。"
  },
  {
    "id": "bvid:BV1CV1szzEV4",
    "domain": "AI",
    "title": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！",
    "url": "http://www.bilibili.com/video/av117686885424495",
    "source": "Agent全栈开发-",
    "platform": "bilibili",
    "points": 57879,
    "published_at": "2026-11-27T06:07:05+00:00",
    "summary": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！"
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 56964,
    "published_at": "2026-10-30T11:52:06+00:00",
    "summary": "一句话，让 AI 帮我们完成第一个 STM32C5 程序！🚀\n本期我们一起认识 AI Agent，学习如何描述开发需求，并借助开源的 STM32C5DevSkills，让 AI 完成工程创建、芯片配置、代码编写和编译烧录，让律动小板上的小灯闪烁起来！\n也特别感谢 @意法半导体中国   对本系列教程的支持～下期我们再亲手走一遍开发流程，把 Agent 替我们完成的工作，一步步搞明白！"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 53426,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1SqdeBnEvV",
    "domain": "AI",
    "title": "Cursor助手｜Cursor自定义模型API｜0门槛永久免费的cursor byok",
    "url": "http://www.bilibili.com/video/av116415373778266",
    "source": "leookun",
    "platform": "bilibili",
    "points": 51220,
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
    "points": 49324,
    "published_at": "2026-08-15T16:01:38+00:00",
    "summary": "这期用同一个 DeepSeek Pro 0813 模型，分别在 Claude Code 和 DeepSeek Harness 里完成同样的任务，对比工具链对最终效果的影响。\n实测内容包括：\nFPS 游戏 Demo、灯塔预警沙盘、手枪组装动画、显示器组装动画，以及 DeepSeek Harness 的插件化源码流程。\n整体看下来，模型本身当然重要，但 Harness 在插件化、流程记录、缓存命中和任"
  },
  {
    "id": "bvid:BV1aJgN6cEiv",
    "domain": "AI",
    "title": "【全748集】B站最全最细的JAVA转Agent开发全套教程，Java工程师从零搭建生产级Agent，学完即可就业！看完这一套Agent教程就够了！",
    "url": "http://www.bilibili.com/video/av117092804201279",
    "source": "AI大模型-开发",
    "platform": "bilibili",
    "points": 49078,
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
    "points": 46713,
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
    "points": 44915,
    "published_at": "2025-03-13T15:31:17+00:00",
    "summary": "自动3D建模这个例子，是不是让大家一下子就看懂MCP的用途了。\n.\n后面会实测更多Cursor+MCP的更多玩法，欢迎继续围观\n.\n欢迎加入我的知识星球，有问必答：https://t.zsxq.com/fD4Fb\n.\nblender mcp项目：https://github.com/ahujasid/blender-mcp/tree/main"
  },
  {
    "id": "bvid:BV1PMkszAEAV",
    "domain": "AI",
    "title": "从 0 到 1 上手多 Agent 协作工具 Orca",
    "url": "http://www.bilibili.com/video/av117728140597336",
    "source": "oil欧呦",
    "platform": "bilibili",
    "points": 41069,
    "published_at": "2026-12-04T12:56:29+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1wMsF6NEX9",
    "domain": "AI",
    "title": "【吴恩达】全159集（完整版）耗时一个月整理的Vibe Coding课程，从入门到进阶，详细讲解，通俗易懂，适合所有零基础新人小白学习，学完即可就业！！！",
    "url": "http://www.bilibili.com/video/av117624105147913",
    "source": "吴恩达Agentic",
    "platform": "bilibili",
    "points": 31908,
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
    "points": 30072,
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
    "points": 29107,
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
    "points": 28143,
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
    "points": 27494,
    "published_at": "2026-10-25T02:00:00+00:00",
    "summary": "源码地址放这里了：\n📦 教学仓库：https:// github.com/TheSyart/claude-agent-examples\n⚔️ 实战项目：https://github.com/TheSyart/emperor-agent\n我会持续更新 Agent 教学与实战内容。\n觉得有用的话，帮忙点个 Star ⭐\n谢谢大家支持。"
  },
  {
    "id": "bvid:BV1spTy6DEb4",
    "domain": "AI",
    "title": "Claude code接管科研全流程：cc-kaiti 带你从 0 走到开题报告和答辩 PPT",
    "url": "http://www.bilibili.com/video/av116866278233889",
    "source": "做科研的大师兄",
    "platform": "bilibili",
    "points": 27240,
    "published_at": "2026-07-05T07:53:28+00:00",
    "summary": "十二年科研经验加持的课题开题Skill，从零开始到拿到一份完整的开题报告及开题PPT，仅需一天！\n\n本次视频分享的cc-kaiti这个skill文件及配套的资料包，在后台私我“cc开题”获取~"
  },
  {
    "id": "bvid:BV1f57C6YErb",
    "domain": "AI",
    "title": "手把手教你Codex安装和使用MCP！新手必备~",
    "url": "http://www.bilibili.com/video/av116696861907147",
    "source": "Raina测试",
    "platform": "bilibili",
    "points": 21319,
    "published_at": "2026-06-06T11:29:00+00:00",
    "summary": "这一期给大家分享下在codex里面如何配置和使用MCP，和skill一样，MCP也是我们平时用得比较多的，所以建议大家也可以学一下它的基础配置和使用~\n步骤都不难，跟着操作就可以了"
  },
  {
    "id": "bvid:BV1XvCvz7Ez2",
    "domain": "AI",
    "title": "【12月最新】白嫖 Claude Code + 保姆级安装（国内直连）",
    "url": "http://www.bilibili.com/video/av117756024326822",
    "source": "我不是皮皮奇",
    "platform": "bilibili",
    "points": 19761,
    "published_at": "2026-12-09T11:10:11+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1Yhb66LEaF",
    "domain": "AI",
    "title": "3分钟，教你什么是vibe coding",
    "url": "http://www.bilibili.com/video/av117115000524101",
    "source": "开pro",
    "platform": "bilibili",
    "points": 18831,
    "published_at": "2026-08-18T06:12:25+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1xh3C6cEGv",
    "domain": "AI",
    "title": "两周完成一篇SCI论文，用claude code帮你干",
    "url": "http://www.bilibili.com/video/av117002408559933",
    "source": "博士大师兄木水",
    "platform": "bilibili",
    "points": 18205,
    "published_at": "2026-07-29T08:53:04+00:00",
    "summary": "大师兄八股文SCI速成模板已制作成skill，手把手带你实现一键生成SCI论文初稿"
  },
  {
    "id": "bvid:BV1LZkCzrEJ8",
    "domain": "AI",
    "title": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av117722285409308",
    "source": "AIAgent开发",
    "platform": "bilibili",
    "points": 16952,
    "published_at": "2026-12-03T12:08:33+00:00",
    "summary": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！！"
  },
  {
    "id": "bvid:BV1KHxE6wE31",
    "domain": "AI",
    "title": "程序员编程都用啥？17个AI编程工具，从夯到拉排名",
    "url": "http://www.bilibili.com/video/av117517905365497",
    "source": "程序员Web3社区",
    "platform": "bilibili",
    "points": 16324,
    "published_at": "2026-10-28T10:45:00+00:00",
    "summary": "程序员编程都用啥？17个AI编程工具，从夯到拉排名。#程序员 #编程 #AI编程 #从夯到拉 #程序员赛道 #程序员规则 #开发工具 #程序员转型 #web3 #远程工作 #程序员赛道"
  },
  {
    "id": "bvid:BV1wFpP6uE1s",
    "domain": "AI",
    "title": "【开源】让手机自己操作 App！手上的 ai Agent！GitHub开源安卓App推荐",
    "url": "http://www.bilibili.com/video/av117394643097499",
    "source": "补药满减哇",
    "platform": "bilibili",
    "points": 16057,
    "published_at": "2026-10-07T01:05:00+00:00",
    "summary": "开源安卓 AI Agent：RikkaHub Agent Pure\n它能「看懂」屏幕、自己操作各种 App，也能组队干活。\n\n⬇️ 下载 &amp; 源码（AGPL-3.0）\nhttps://github.com/wuyhong715/rikkahub-agent-pure\n\n▶ 本片讲两件事\n① 无障碍屏幕自动化：读控件树定位、实时决策，不是死坐标脚本\n② 专家团系统：每个专家有自己的模型/工具"
  },
  {
    "id": "bvid:BV1yyQEBdEkm",
    "domain": "AI",
    "title": "【2026B站最全】Claude Code+软件测试实操教程!看完我直接删了收藏夹所有测试教程,从账号注册到Plan驱动测试项目,小白3天上手！",
    "url": "http://www.bilibili.com/video/av116408092525631",
    "source": "软件测试大神",
    "platform": "bilibili",
    "points": 15986,
    "published_at": "2026-04-15T09:55:02+00:00",
    "summary": "配套资料👉：https://b23.tv/qvhxmaQ\n包括:AI测试网站，几十个AI场景测试完整流程，skil文档，测试八股文，项目源码，测试用例模板，工具安装包，学习计划表，学习路线，100g测试新人资料包等等，资料百分百免费，放心领取~"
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
    "id": "hn:50869751",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Increased WH Ballroom Donation Fivefold Before China Chip Sales Approval",
    "url": "https://www.forbes.com/sites/siladityaray/2026/12/08/nvidia-increased-white-house-ballroom-donation-fivefold-before-china-chip-sales-approval-documents-show/",
    "source": "Betelbuddy",
    "platform": "hackernews",
    "points": 14,
    "published_at": "2026-12-12T21:20:48+00:00",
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
    "id": "rss:https://www.eetimes.com/vision-and-connectivity-for-autonomous-agricultural-machinery/",
    "domain": "AI 算力 / 半导体",
    "title": "Vision and Connectivity for Autonomous Agricultural Machinery",
    "url": "https://www.eetimes.com/vision-and-connectivity-for-autonomous-agricultural-machinery/",
    "source": "Analog Devices",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T15:00:00+00:00",
    "summary": "Autonomous farm machinery depends on cameras, but long cable runs, harsh field conditions and tight latency limits make reliable video transport difficult. This paper explains how Analog Devices&#8217"
  },
  {
    "id": "rss:https://www.eetimes.com/ces-2027-emass-shows-always-on-edge-ai-for-battery-powered-devices/",
    "domain": "AI 算力 / 半导体",
    "title": "CES 2027: EMASS Shows Always-On Edge AI for Battery-Powered Devices",
    "url": "https://www.eetimes.com/ces-2027-emass-shows-always-on-edge-ai-for-battery-powered-devices/",
    "source": "Scott Smyser, Vice President of Sales and Marketing, EMASS",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T14:00:00+00:00",
    "summary": "Battery-powered devices are now expected to see, hear, and sense their surroundings all the time. Smart glasses should respond to a spoken command, a door lock should notice someone approaching, an as"
  },
  {
    "id": "rss:https://www.eetimes.com/arm-challenges-x86-cpu-dominance-in-the-agentic-ai-era/",
    "domain": "AI 算力 / 半导体",
    "title": "Arm Challenges x86’s CPU Dominance in the Agentic AI Era",
    "url": "https://www.eetimes.com/arm-challenges-x86-cpu-dominance-in-the-agentic-ai-era/",
    "source": "Prakash Sangam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T13:47:25+00:00",
    "summary": "Agentic AI is reviving CPU demand in data centers, giving Arm new opportunities to challenge x86 through power efficiency and licensing flexibility. The post Arm Challenges x86’s CPU Dominance in the "
  },
  {
    "id": "rss:https://www.eetimes.com/volkswagen-to-design-in-house-chips-to-bolster-ai-sdv-platforms/",
    "domain": "AI 算力 / 半导体",
    "title": "Volkswagen to Design In-house Chips to Bolster AI, SDV Platforms",
    "url": "https://www.eetimes.com/volkswagen-to-design-in-house-chips-to-bolster-ai-sdv-platforms/",
    "source": "Majeed Ahmad",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T06:59:29+00:00",
    "summary": "Lambda 51° chips for assisted driving, infotainment, and physical AI will be developed at Transparent Factory in Dresden. The post Volkswagen to Design In-house Chips to Bolster AI, SDV Platforms appe"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/bipartisan-safe-and-trace-bills-target-ai-with-strict-developer-liability-proposals-would-let-the-us-block-open-weight-downloads-and-force-bank-style-id-checks-on-huggingface",
    "domain": "AI 算力 / 半导体",
    "title": "Bipartisan SAFE and TRACE bills target AI with strict developer liability",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/bipartisan-safe-and-trace-bills-target-ai-with-strict-developer-liability-proposals-would-let-the-us-block-open-weight-downloads-and-force-bank-style-id-checks-on-huggingface",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T18:23:09+00:00",
    "summary": "The pair of U.S. bipartisan bills, SAFE AI and TRACE Acts, both seek to begin tighter regulation over AI models in the nation, with controversial proposals in tow."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/console-gaming/modder-runs-a-ps2-emulator-inside-gta-6s-in-game-console-gta-vice-city-stories-is-among-the-games-you-can-play-on-jasons-tv",
    "domain": "AI 算力 / 半导体",
    "title": "Modder builds functioning PS2 emulator inside GTA 6's in-game console",
    "url": "https://www.tomshardware.com/video-games/console-gaming/modder-runs-a-ps2-emulator-inside-gta-6s-in-game-console-gta-vice-city-stories-is-among-the-games-you-can-play-on-jasons-tv",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T16:55:07+00:00",
    "summary": "The mod lets you play various PS2 games without ever exiting GTA 6."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/tsmc-targets-830x-ai-memory-bandwidth-leap-by-2029-with-3d-stacked-sram-cowos-roadmap-scales-to-24-hbm5e-stacks-on-massive-interposers-over-12-000-mm2",
    "domain": "AI 算力 / 半导体",
    "title": "TSMC targets 830x AI memory bandwidth leap by 2029 with 3D-stacked SRAM",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/tsmc-targets-830x-ai-memory-bandwidth-leap-by-2029-with-3d-stacked-sram-cowos-roadmap-scales-to-24-hbm5e-stacks-on-massive-interposers-over-12-000-mm2",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T15:37:18+00:00",
    "summary": "Larger CoWoS packages, advanced HBM base dies, and vertically integrated memory enable unprecedented bandwidth for future AI accelerators."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/wikipedia-owner-says-hardware-costs-have-tripled-in-one-year-pushing-usd13-million-ai-bots-and-scrapers-are-putting-a-big-strain-on-its-servers",
    "domain": "AI 算力 / 半导体",
    "title": "Wikipedia owner says hardware costs have tripled in one year, pushing $13 million",
    "url": "https://www.tomshardware.com/pc-components/wikipedia-owner-says-hardware-costs-have-tripled-in-one-year-pushing-usd13-million-ai-bots-and-scrapers-are-putting-a-big-strain-on-its-servers",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T14:47:31+00:00",
    "summary": "Wikimedia estimates a tripling in hardware costs due to the AI data center craze."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/3d-scanning/enthusiast-builds-open-source-photogrammetry-3d-scanner-using-lego-and-an-esp32-microcontroller-handles-servo-motors-to-manipulate-subject-automatically-captures-images-on-smartphone-via-bluetooth",
    "domain": "AI 算力 / 半导体",
    "title": "Enthusiast builds open-source photogrammetry 3D scanner using Lego and an ESP32",
    "url": "https://www.tomshardware.com/3d-printing/3d-scanning/enthusiast-builds-open-source-photogrammetry-3d-scanner-using-lego-and-an-esp32-microcontroller-handles-servo-motors-to-manipulate-subject-automatically-captures-images-on-smartphone-via-bluetooth",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T12:50:00+00:00",
    "summary": "This open-source 3D scanner is made of LEGO and affordable electronics to capture 3D objects using photogrammetry."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/sapphire-japan-warns-that-amd-radeon-graphics-card-prices-will-get-another-hike-soon-dont-wait-too-long-recommends-the-firms-social-media-team",
    "domain": "AI 算力 / 半导体",
    "title": "Sapphire Japan warns that AMD Radeon graphics card prices will get another hike soon",
    "url": "https://www.tomshardware.com/pc-components/gpus/sapphire-japan-warns-that-amd-radeon-graphics-card-prices-will-get-another-hike-soon-dont-wait-too-long-recommends-the-firms-social-media-team",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T12:26:39+00:00",
    "summary": "Sapphire Japan has dropped a heavy hint to suggest that its Radeon graphics card prices are set to rise again soon."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-ceo-dario-amodei-says-the-risk-of-human-extinction-from-ai-is-actually-much-lower-than-10-percent-but-warns-ai-is-still-unpredictable-claims-rival-tech-leaders-treat-safety-like-a-simple-bug-to-fix-and-calls-for-regulatory-speed-limit",
    "domain": "AI 算力 / 半导体",
    "title": "Anthropic CEO Dario Amodei says the risk of human extinction from AI is actually ‘much lower’ than 10%, but warns AI is still unpredictable",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-ceo-dario-amodei-says-the-risk-of-human-extinction-from-ai-is-actually-much-lower-than-10-percent-but-warns-ai-is-still-unpredictable-claims-rival-tech-leaders-treat-safety-like-a-simple-bug-to-fix-and-calls-for-regulatory-speed-limit",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T12:18:07+00:00",
    "summary": "In an interview with CBS' 60 Minutes program, Anthropic CEO Dario Amodei shared his belief that AI has a \"much lower\" than 10% chance of eliminating the human race, but that government regulation need"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ddr5/corsair-accidentally-sends-customer-usd658-worth-of-ram-instead-of-usd50-light-enhancement-kit-pc-builder-bought-dummy-rgb-lighting-to-spice-up-rig-hits-the-jackpot",
    "domain": "AI 算力 / 半导体",
    "title": "Corsair accidentally sends customer $658 worth of RAM instead of $50 light enhancement kit",
    "url": "https://www.tomshardware.com/pc-components/ddr5/corsair-accidentally-sends-customer-usd658-worth-of-ram-instead-of-usd50-light-enhancement-kit-pc-builder-bought-dummy-rgb-lighting-to-spice-up-rig-hits-the-jackpot",
    "source": "Joel Loynds",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T11:45:47+00:00",
    "summary": "A Reddit user originally ordered $50 of RGB lights for RAM slots from Corsair, but got the real deal instead as RAM prices stay ludicrous"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/u-s-imposes-worldwide-export-curbs-on-backside-power-delivery-eda-tools-and-process-node-recipes-rules-hit-intels-overseas-fabs-and-tsmc-a16-customers",
    "domain": "AI 算力 / 半导体",
    "title": "U.S. imposes worldwide export curbs on backside power delivery EDA tools and process node recipes",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/u-s-imposes-worldwide-export-curbs-on-backside-power-delivery-eda-tools-and-process-node-recipes-rules-hit-intels-overseas-fabs-and-tsmc-a16-customers",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T11:35:00+00:00",
    "summary": "U.S. introduces worldwide export controls on EDA tools that are used to design backside power delivery networks, process recipes."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/devs-open-source-program-lets-nvidia-and-amd-gpus-share-vram-directly-in-one-pc-rtx-3080-and-radeon-rx-6800-xt-train-an-ai-model-20-percent-faster-by-skipping-system-ram-using-vramshare",
    "domain": "AI 算力 / 半导体",
    "title": "Dev's open-source program lets Nvidia and AMD GPUs share VRAM directly in one PC",
    "url": "https://www.tomshardware.com/pc-components/gpus/devs-open-source-program-lets-nvidia-and-amd-gpus-share-vram-directly-in-one-pc-rtx-3080-and-radeon-rx-6800-xt-train-an-ai-model-20-percent-faster-by-skipping-system-ram-using-vramshare",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T11:05:00+00:00",
    "summary": "Kamil Skowron’s open-source VRAMShare lets Nvidia and AMD Radeon GPUs in one Linux PC share VRAM directly, skipping system RAM."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ddr5/grab-32gb-ddr5-at-its-lowest-price-since-july-and-save-usd160-now-usd369-this-fast-v-color-ram-is-the-perfect-upgrade-for-your-gaming-pc-with-rgb-lighting-and-6-000-mt-s-speeds",
    "domain": "AI 算力 / 半导体",
    "title": "Grab 32GB DDR5 at its lowest price since July and save $160, now $369",
    "url": "https://www.tomshardware.com/pc-components/ddr5/grab-32gb-ddr5-at-its-lowest-price-since-july-and-save-usd160-now-usd369-this-fast-v-color-ram-is-the-perfect-upgrade-for-your-gaming-pc-with-rgb-lighting-and-6-000-mt-s-speeds",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T10:39:28+00:00",
    "summary": "Buy 32GB of V-Color Manta XSky RAM for only $419, making it one of the best deals out there for memory right now."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/storage/solidigm-packs-2-5-tb-into-240-layer-plc-3d-nand-for-hyperscale-ssds-5-bit-per-cell-floating-gate-memory-targets-read-intensive-hyperscale-ssds",
    "domain": "AI 算力 / 半导体",
    "title": "Solidigm packs 2.5 Tb into 240-layer PLC 3D NAND for hyperscale SSDs",
    "url": "https://www.tomshardware.com/pc-components/storage/solidigm-packs-2-5-tb-into-240-layer-plc-3d-nand-for-hyperscale-ssds-5-bit-per-cell-floating-gate-memory-targets-read-intensive-hyperscale-ssds",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T10:35:00+00:00",
    "summary": "Solidigm is set to disclose its PLC 3D NAND memory device at the International Solid-State Circuits Conference (ISSCC) next February. The device features an unprecedented 2.5 Tb capacity using just 24"
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/save-usd100-on-bambu-labs-award-winning-p2s-3d-printer-and-ams-2-pro-multicolor-combo-at-best-buy-now-just-usd649",
    "domain": "AI 算力 / 半导体",
    "title": "Save $100 on Bambu Lab's award-winning P2S 3D printer and AMS 2 Pro multicolor combo at Best Buy — now just $649",
    "url": "https://www.tomshardware.com/3d-printing/save-usd100-on-bambu-labs-award-winning-p2s-3d-printer-and-ams-2-pro-multicolor-combo-at-best-buy-now-just-usd649",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T10:20:19+00:00",
    "summary": "Bambu Lab's P1S refresh, the P2S, is available in a combo bundle with the AMS 2 Pro multicolor unit at Best Buy with a $100 saving."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/open-source-project-splits-one-geforce-rtx-3090-between-four-virtual-machines-without-nvidias-vgpu-license-developers-tests-show-near-passthrough-cuda-speed-but-a-third-less-opengl-performance",
    "domain": "AI 算力 / 半导体",
    "title": "Open-source project splits one GeForce RTX 3090 between four virtual machines without Nvidia’s vGPU license",
    "url": "https://www.tomshardware.com/pc-components/gpus/open-source-project-splits-one-geforce-rtx-3090-between-four-virtual-machines-without-nvidias-vgpu-license-developers-tests-show-near-passthrough-cuda-speed-but-a-third-less-opengl-performance",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T10:05:00+00:00",
    "summary": "Open-IOV-RS, a Rust fork of Open-IOV, lets four VMs share one GeForce RTX 3090 with stock Nvidia drivers and no vGPU license."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/f1-racing-ends-its-cpu-only-era-with-the-introduction-of-gpus-and-machine-learning-in-2028-new-125-kw-tdp-limit-for-cfd-makes-cpu-gpu-optimization-a-new-competition",
    "domain": "AI 算力 / 半导体",
    "title": "F1 racing ends its CPU-only era with the introduction of GPUs and machine learning in 2028",
    "url": "https://www.tomshardware.com/tech-industry/f1-racing-ends-its-cpu-only-era-with-the-introduction-of-gpus-and-machine-learning-in-2028-new-125-kw-tdp-limit-for-cfd-makes-cpu-gpu-optimization-a-new-competition",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T19:22:59+00:00",
    "summary": "In 2028, F1 teams can finally use GPUs and machine learning to speed up aerodynamics simulations."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/uniformation-s10-resin-3d-printer-review-less-mess-with-automated-washing-and-drying",
    "domain": "AI 算力 / 半导体",
    "title": "Uniformation S10 resin 3D printer review: Less mess with automated washing and drying",
    "url": "https://www.tomshardware.com/3d-printing/uniformation-s10-resin-3d-printer-review-less-mess-with-automated-washing-and-drying",
    "source": "Matt Farmer",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T16:30:00+00:00",
    "summary": "Uniformation’s S10 is a resin 3D printer with a built-in wash station and heated drying. However, you still remove the supports and cure the print yourself. The S10 also has a heated vat, air filtrati"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/robotics/tesla-cybercab-rider-held-hostage-by-a-cat-during-usd5-per-ride-miami-launch-elon-musk-promises-improvements-are-coming-after-two-minute-standoff",
    "domain": "AI 算力 / 半导体",
    "title": "Tesla Cybercab rider ‘held hostage by a cat’ during $5-per-ride Miami launch",
    "url": "https://www.tomshardware.com/tech-industry/robotics/tesla-cybercab-rider-held-hostage-by-a-cat-during-usd5-per-ride-miami-launch-elon-musk-promises-improvements-are-coming-after-two-minute-standoff",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T15:53:09+00:00",
    "summary": "A stalled robotaxi rider declared 'OMG, I'm being held hostage by a cat!' in a video clip that struck Elon Musk's funny bone."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/electronics-whiz-stranded-by-proprietary-sony-ssd-built-their-own-open-source-replacement-drive-design-shared-on-github-sony-vaio-p-series-umpc-lives-again",
    "domain": "AI 算力 / 半导体",
    "title": "Electronics whiz stranded by proprietary Sony SSD, so they built their own",
    "url": "https://www.tomshardware.com/pc-components/ssds/electronics-whiz-stranded-by-proprietary-sony-ssd-built-their-own-open-source-replacement-drive-design-shared-on-github-sony-vaio-p-series-umpc-lives-again",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T14:55:00+00:00",
    "summary": "Electronics wizard Dosdude1 gave a retrolicious Sony Vaio P-Series UMPC a new lease of life after its SSD failed and has shared the custom replacement drive design on GitHub."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/pc-gaming/ukrainian-dev-builds-1-1-kyiv-air-defense-game-in-under-25-days-using-claude-code-dev-says-game-offers-an-illusion-of-control-to-cope-with-real-life-attacks-200-000-lines-of-code-would-have-taken-eight-years-to-write-manually",
    "domain": "AI 算力 / 半导体",
    "title": "Ukrainian dev builds 1:1 Kyiv air defense game in under 25 days using Claude Code",
    "url": "https://www.tomshardware.com/video-games/pc-gaming/ukrainian-dev-builds-1-1-kyiv-air-defense-game-in-under-25-days-using-claude-code-dev-says-game-offers-an-illusion-of-control-to-cope-with-real-life-attacks-200-000-lines-of-code-would-have-taken-eight-years-to-write-manually",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T14:25:00+00:00",
    "summary": "City defense game Kyiv 2027 is scheduled for launch at the end of 2027."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/drones/china-showcases-1-010-drone-swarm-warfare-drill-at-airshow-china-2026-610-ai-driven-interceptors-use-nets-blasts-and-collisions-to-finish-off-400-uav-assault-with-triple-layer-defense",
    "domain": "AI 算力 / 半导体",
    "title": "China showcases 1,010-drone swarm warfare drill at Airshow China 2026",
    "url": "https://www.tomshardware.com/tech-industry/drones/china-showcases-1-010-drone-swarm-warfare-drill-at-airshow-china-2026-610-ai-driven-interceptors-use-nets-blasts-and-collisions-to-finish-off-400-uav-assault-with-triple-layer-defense",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T14:00:00+00:00",
    "summary": "A video from Airshow China 2026 captures a simulated assault on a strategic Chinese facility by a 400-strong drone swarm being countered by a throng of 610 interceptor drones."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/co-founder-of-chinas-leading-chipmaker-says-country-is-now-five-or-six-years-behind-tsmc-collapsing-from-one-year-at-its-best-smic-blames-us-restrictions-on-chipmaking-equipment",
    "domain": "AI 算力 / 半导体",
    "title": "Co-founder of China's leading chipmaker says the country is now five or six years behind TSMC",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/co-founder-of-chinas-leading-chipmaker-says-country-is-now-five-or-six-years-behind-tsmc-collapsing-from-one-year-at-its-best-smic-blames-us-restrictions-on-chipmaking-equipment",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T13:30:00+00:00",
    "summary": "SMIC co-founder Xie Zhifeng says China has fallen five or six years behind TSMC in chipmaking, up from one year at its best."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/huawei-to-detail-new-64-channel-4-096-bit-custom-hbm-at-trade-show-5-layer-hybrid-bonded-design-doubles-hbm4-width-to-bypass-chinas-process-limits",
    "domain": "AI 算力 / 半导体",
    "title": "Huawei to detail new 64-channel, 4,096-bit custom HBM at trade show",
    "url": "https://www.tomshardware.com/pc-components/dram/huawei-to-detail-new-64-channel-4-096-bit-custom-hbm-at-trade-show-5-layer-hybrid-bonded-design-doubles-hbm4-width-to-bypass-chinas-process-limits",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T13:05:00+00:00",
    "summary": "Huawei set to detail its custom high-bandwidth memory with a 4,096 interface at the ISSCC 2027."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/tsmcs-employee-only-shop-lists-five-chip-fab-and-hq-lego-sets-until-christmas-eve-resellers-already-ask-a-steep-premium-despite-no-profiteering-warnings-desirable-brick-building-kits-join-recent-additions-like-rice-cookers-sneakers-handbags-and-more",
    "domain": "AI 算力 / 半导体",
    "title": "TSMC's employee-only shop lists five chip fab and HQ Lego sets until Christmas Eve",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/tsmcs-employee-only-shop-lists-five-chip-fab-and-hq-lego-sets-until-christmas-eve-resellers-already-ask-a-steep-premium-despite-no-profiteering-warnings-desirable-brick-building-kits-join-recent-additions-like-rice-cookers-sneakers-handbags-and-more",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T12:35:00+00:00",
    "summary": "Five TSMC Lego sets are up for pre-order on the official employee store."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/deleted-github-bug-report-posts-suggest-baidu-trained-ai-models-on-6-144-banned-nvidia-b300-gpus-disguised-b30z-cluster-packs-3x-the-chips-deepseek-used-for-v3",
    "domain": "AI 算力 / 半导体",
    "title": "Deleted GitHub bug report posts suggest Baidu trained AI models on 6,144 banned Nvidia B300 GPUs",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/deleted-github-bug-report-posts-suggest-baidu-trained-ai-models-on-6-144-banned-nvidia-b300-gpus-disguised-b30z-cluster-packs-3x-the-chips-deepseek-used-for-v3",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T12:05:00+00:00",
    "summary": "Deleted lines in GitHub posts say Baidu trained ERNIE-5.5-Omni-Flash on 768 nodes of Nvidia B300-class B30Z GPUs."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/microsoft-office/intrepid-developer-releases-version-of-microsoft-word-1-0-running-entirely-on-a-gpu-shader-late-1980s-word-processor-for-windows-runs-in-any-webgpu-capable-browser",
    "domain": "AI 算力 / 半导体",
    "title": "Intrepid developer releases version of Microsoft Word 1.0 running entirely on a GPU shader",
    "url": "https://www.tomshardware.com/software/microsoft-office/intrepid-developer-releases-version-of-microsoft-word-1-0-running-entirely-on-a-gpu-shader-late-1980s-word-processor-for-windows-runs-in-any-webgpu-capable-browser",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T11:35:00+00:00",
    "summary": "An intrepid developer has released a version of Microsoft Word for Windows 1.0 that runs 'entirely inside WebGPU WGSL shaders.'"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/ai-hacking-agents-burn-hours-playing-tetris-pong-and-frogger-traps-during-aws-cyberattacks-giving-defenders-time-to-respond-fake-admin-keys-slow-attacks-2-5x-and-cut-success-by-21-percent",
    "domain": "AI 算力 / 半导体",
    "title": "AI hacking agents burn hours playing Tetris, Pong, and Frogger traps during AWS cyberattacks, giving defenders time to respond",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/ai-hacking-agents-burn-hours-playing-tetris-pong-and-frogger-traps-during-aws-cyberattacks-giving-defenders-time-to-respond-fake-admin-keys-slow-attacks-2-5x-and-cut-success-by-21-percent",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T11:05:00+00:00",
    "summary": "The games delayed the AI agents by over 45 minutes and reduced their success rate by 21%."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/drones/faa-drone-noise-complaints-triple-as-residents-build-devices-to-track-obnoxious-flying-leaf-blower-delivery-drones-347-droneaware-nodes-log-63-000-detections-posted-to-publicly-available-live-maps",
    "domain": "AI 算力 / 半导体",
    "title": "FAA drone noise complaints triple as residents build devices to track obnoxious 'flying leaf blower' delivery drones",
    "url": "https://www.tomshardware.com/tech-industry/drones/faa-drone-noise-complaints-triple-as-residents-build-devices-to-track-obnoxious-flying-leaf-blower-delivery-drones-347-droneaware-nodes-log-63-000-detections-posted-to-publicly-available-live-maps",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T21:05:00+00:00",
    "summary": "As more delivery drones get deployed, more noise complaints are being filed, and people are building their own drone trackers showing how often the drones pass by their homes."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/two-thirds-of-planned-texas-data-centers-dont-have-customers-yet-as-phantom-ai-projects-increase-power-requests-risk-driving-homeowners-utility-prices-much-higher",
    "domain": "AI 算力 / 半导体",
    "title": "Two-thirds of planned Texas data centers don’t have customers yet as 'phantom' AI projects increase",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/two-thirds-of-planned-texas-data-centers-dont-have-customers-yet-as-phantom-ai-projects-increase-power-requests-risk-driving-homeowners-utility-prices-much-higher",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T20:05:00+00:00",
    "summary": "The ERCOT audit revealed that only 143 out of the 429 large load applicants have an actual customer lined up to use their facilities."
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/gaming-monitors/grab-a-27-inch-280-hz-tandem-oled-gaming-monitor-for-usd250-off-asus-rog-strix-xg27aqwmg-gets-a-huge-discount",
    "domain": "AI 算力 / 半导体",
    "title": "Grab a 27-inch 280 Hz Tandem OLED gaming monitor for $250 off",
    "url": "https://www.tomshardware.com/monitors/gaming-monitors/grab-a-27-inch-280-hz-tandem-oled-gaming-monitor-for-usd250-off-asus-rog-strix-xg27aqwmg-gets-a-huge-discount",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T19:40:00+00:00",
    "summary": "The 27-inch QHD OLED monitor for Asus offers a 280 Hz refresh rate, 0.03ms response time, and impressive HDR performance."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/hdds/seagate-has-sold-out-all-of-next-years-hdd-supply-keeps-raising-prices-to-test-demand-and-still-hasnt-hit-a-price-ceiling-margins-surge-from-20-percent-to-60-percent-amid-14-quarter-shortage",
    "domain": "AI 算力 / 半导体",
    "title": "Seagate has sold out all of next year's HDD supply, keeps raising prices to test demand and still hasn't hit a price ceiling",
    "url": "https://www.tomshardware.com/pc-components/hdds/seagate-has-sold-out-all-of-next-years-hdd-supply-keeps-raising-prices-to-test-demand-and-still-hasnt-hit-a-price-ceiling-margins-surge-from-20-percent-to-60-percent-amid-14-quarter-shortage",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T19:05:00+00:00",
    "summary": "Seagate has already committed the HDD capacity it expects to produce over the next four quarters, but it continues to offer additional production at higher prices to gauge customer demands."
  },
  {
    "id": "hn:50855516",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia to stop selling GPUs to some \"regional cloud providers\"",
    "url": "https://www.datacenterdynamics.com/en/news/nvidia-to-stop-selling-gpus-to-some-regional-cloud-providers-will-instead-supply-integrated-computer-systems/",
    "source": "g0xA52A2A",
    "platform": "hackernews",
    "points": 26,
    "published_at": "2026-12-11T16:45:43+00:00",
    "summary": ""
  },
  {
    "id": "hn:50797401",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia's \"secret agreement\" with Beijing, hidden from the US until last week",
    "url": "https://www.cbsnews.com/news/nvidia-secret-agreement-china-jensen-huang/",
    "source": "mfiguiere",
    "platform": "hackernews",
    "points": 53,
    "published_at": "2026-12-07T16:51:16+00:00",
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
    "id": "hn:50841026",
    "domain": "大厂 AI 动态",
    "title": "Gemini Transcribe 1",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/",
    "source": "acossta",
    "platform": "hackernews",
    "points": 589,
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
    "points": 322,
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
    "id": "hn:50893169",
    "domain": "大厂 AI 动态",
    "title": "Gemini Agent",
    "url": "https://gemini.google/overview/agent/",
    "source": "asdfologist",
    "platform": "hackernews",
    "points": 82,
    "published_at": "2026-12-14T17:12:31+00:00",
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
    "id": "hn:50858149",
    "domain": "大厂 AI 动态",
    "title": "Google raises Gemini 4 prices by 25%",
    "url": "https://aistudio.google.com/docs/changelog",
    "source": "xpl",
    "platform": "hackernews",
    "points": 39,
    "published_at": "2026-12-11T19:42:24+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.theverge.com/tech/1055610/apple-ios-27-3-update-availability",
    "domain": "大厂 AI 动态",
    "title": "Apple’s iOS 27.3 update expands Siri AI",
    "url": "https://www.theverge.com/tech/1055610/apple-ios-27-3-update-availability",
    "source": "Jess Weatherbed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T18:32:19+00:00",
    "summary": "Apple has just released iOS 27.3, introducing expanded capabilities for Siri AI alongside additional updates to the Safari, Health, and Apple TV apps on iPhones. It's another big software update since"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1055700/beats-360-apple-watch-se-amazon-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "The sweat-resistant Beats 360 headphones are back to their best price",
    "url": "https://www.theverge.com/gadgets/1055700/beats-360-apple-watch-se-amazon-deal-sale",
    "source": "Sheena Vasani",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T18:17:55+00:00",
    "summary": "If you’re looking to get a head start on your fitness resolutions but prefer working out with over-ear headphones instead of earbuds, the Beats 360 have returned to their all-time low of $249 ($101 of"
  },
  {
    "id": "rss:https://www.theverge.com/news/1055729/apple-is-delaying-siri-recap-and-live-rewind",
    "domain": "大厂 AI 动态",
    "title": "Apple is delaying Siri Recap and Live Rewind",
    "url": "https://www.theverge.com/news/1055729/apple-is-delaying-siri-recap-and-live-rewind",
    "source": "Victoria Song",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T18:16:12+00:00",
    "summary": "Apple is delaying Siri Recap and Live Rewind, two features that would've let users turn the Apple Watch Series 12 and Ultra 4 into always-listening devices. \"We are delaying the public release of Siri"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1055800/john-ternus-omr-podcast-apple-ai-interview",
    "domain": "大厂 AI 动态",
    "title": "Apple CEO John Ternus says he uses AI ‘many times a day,’ and not just Siri",
    "url": "https://www.theverge.com/tech/1055800/john-ternus-omr-podcast-apple-ai-interview",
    "source": "Stevie Bonifield",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T17:37:01+00:00",
    "summary": "If you ask John Ternus, Apple isn't \"passive\" on AI - it just doesn't want to \"ship technology for technology's sake.\" Apple's sluggish roll-out of its AI features was one of the biggest problems faci"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1055733/google-gemini-ai-agent",
    "domain": "大厂 AI 动态",
    "title": "Gemini AI is getting a Muse-like agentic makeover",
    "url": "https://www.theverge.com/tech/1055733/google-gemini-ai-agent",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T17:00:00+00:00",
    "summary": "Google is giving Gemini a big revamp that makes it look and work more similarly to buzzy AI agents like Meta's Muse. Google is playing a little catch-up here. While Google arguably beat Meta to AI age"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1053926/sony-playstation-5-digital-edition-pro-restock-holiday-2026",
    "domain": "大厂 AI 动态",
    "title": "The PlayStation 5 and PS5 Pro are back in stock (update: sold out)",
    "url": "https://www.theverge.com/gadgets/1053926/sony-playstation-5-digital-edition-pro-restock-holiday-2026",
    "source": "Cameron Faulkner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T15:59:39+00:00",
    "summary": "Editor’s note: Both consoles have sold out at Amazon, so we’re hanging the sign. We’ll keep our eyes out for any other restocks ahead of the holidays. Sony’s PlayStation 5 has been very difficult to f"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1055677/meta-project-vellum-book-scanning",
    "domain": "大厂 AI 动态",
    "title": "Publishers say Meta planned book-scanning operation to train AI on millions of titles",
    "url": "https://www.theverge.com/tech/1055677/meta-project-vellum-book-scanning",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T15:27:04+00:00",
    "summary": "Meta aimed to avoid book piracy concerns when training its AI models by purchasing millions of physical copies and running them through industrial scanners - potentially destroying them in the process"
  },
  {
    "id": "rss:https://www.theverge.com/podcast/1049447/stack-overflow-ceo-prashanth-chandrasekar-ai-coding-agents-claude-code-codex",
    "domain": "大厂 AI 动态",
    "title": "Stack Overflow’s boss insists it isn’t dying",
    "url": "https://www.theverge.com/podcast/1049447/stack-overflow-ceo-prashanth-chandrasekar-ai-coding-agents-claude-code-codex",
    "source": "Nilay Patel",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T15:00:00+00:00",
    "summary": "Today, I&#8217;m talking with Stack Overflow CEO Prashanth Chandrasekar. It’s Prasanth’s third time on the show, and it’s fair to say our conversations about what Stack Overflow is and who it’s for ha"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1055401/first-love-synthesizer-hands-on",
    "domain": "大厂 AI 动态",
    "title": "First Love is the most charming synth I’ve played in a long time",
    "url": "https://www.theverge.com/tech/1055401/first-love-synthesizer-hands-on",
    "source": "Terrence O’Brien",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T15:00:00+00:00",
    "summary": "The first instrument from Reykjavik-based Love Synthesizers is a bit strange-looking. There's no keyboard, just a large touchscreen with a handful of knobs and oddly shaped buttons scattered almost ha"
  },
  {
    "id": "rss:https://www.theverge.com/entertainment/1048609/best-games-2026",
    "domain": "大厂 AI 动态",
    "title": "The best games of 2026",
    "url": "https://www.theverge.com/entertainment/1048609/best-games-2026",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T12:00:00+00:00",
    "summary": "Any discussion of video games in the year 2026 changed completely on November 19th, when a Grand Theft Auto VI-shaped shadow descended over the industry and much of pop culture. Since then, it's been "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/14/disney-will-soon-include-tiktok-videos-from-fans-and-creators/",
    "domain": "大厂 AI 动态",
    "title": "Disney+ will soon include TikTok videos from fans and creators",
    "url": "https://techcrunch.com/2026/12/14/disney-will-soon-include-tiktok-videos-from-fans-and-creators/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T18:17:53+00:00",
    "summary": "The partnership kicks off with fan videos about Avengers: Doomsday; select creators will also be invited to Disney’s Creator Ambassador Program."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/14/microsoft-is-investigating-a-new-outage-affecting-microsoft-365-services-including-teams/",
    "domain": "大厂 AI 动态",
    "title": "Microsoft is investigating a new outage affecting Microsoft 365 services, including Teams",
    "url": "https://techcrunch.com/2026/12/14/microsoft-is-investigating-a-new-outage-affecting-microsoft-365-services-including-teams/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T17:49:03+00:00",
    "summary": "Microsoft says most reports are coming from Europe as it works to restore access to Teams, SharePoint, OneDrive and other services."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/14/kara-raises-8-2m-to-cool-ai-chips-with-lab-grown-diamonds/",
    "domain": "大厂 AI 动态",
    "title": "Kara raises $8.2M to cool AI chips with lab-grown diamonds",
    "url": "https://techcrunch.com/2026/12/14/kara-raises-8-2m-to-cool-ai-chips-with-lab-grown-diamonds/",
    "source": "Aditya Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T17:00:00+00:00",
    "summary": "Physicists have known for decades that diamond is one of the best heat conductors on Earth, roughly five times better than copper. But it’s always been way too expensive — and way too finicky to manuf"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/14/googles-new-gemini-agent-takes-on-muse-and-instinct/",
    "domain": "大厂 AI 动态",
    "title": "Google’s new Gemini agent takes on Muse and Instinct",
    "url": "https://techcrunch.com/2026/12/14/googles-new-gemini-agent-takes-on-muse-and-instinct/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T17:00:00+00:00",
    "summary": "Google is making the new Gemini agent available to users in the U.S., Canada, Australia, and South Korea."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/14/vay-is-bringing-its-remotely-driven-cars-to-robotaxi-country/",
    "domain": "大厂 AI 动态",
    "title": "Vay is bringing its remotely driven cars to robotaxi country",
    "url": "https://techcrunch.com/2026/12/14/vay-is-bringing-its-remotely-driven-cars-to-robotaxi-country/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T16:42:43+00:00",
    "summary": "The startup is expanding its driverless car-sharing business beyond Las Vegas to Austin."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/14/a-fresh-wave-of-ai-led-hacks-hit-dozens-of-u-s-government-websites/",
    "domain": "大厂 AI 动态",
    "title": "A fresh wave of AI-led hacks hit dozens of US government websites",
    "url": "https://techcrunch.com/2026/12/14/a-fresh-wave-of-ai-led-hacks-hit-dozens-of-u-s-government-websites/",
    "source": "Zack Whittaker",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T16:38:52+00:00",
    "summary": "A newly discovered security flaw in Microsoft-made web servers allows hackers to break into vulnerable government domains and websites with ease. Researchers say there are hundreds of exposed systems."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/14/this-iphone-app-recreates-the-ipod-and-turns-the-duo-into-an-itunes-library/",
    "domain": "大厂 AI 动态",
    "title": "This iPhone app re-creates the iPod — and turns the Duo into an iTunes library",
    "url": "https://techcrunch.com/2026/12/14/this-iphone-app-recreates-the-ipod-and-turns-the-duo-into-an-itunes-library/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-14T16:21:38+00:00",
    "summary": "PodTunes re-creates four iPod designs on the iPhone and uses the Duo’s foldable screen to turn its music library into a desktop-style interface."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/13/next-year-apple-could-launch-smart-glasses-and-so-many-iphones/",
    "domain": "大厂 AI 动态",
    "title": "In 2027, Apple could launch smart glasses and so many iPhones",
    "url": "https://techcrunch.com/2026/12/13/next-year-apple-could-launch-smart-glasses-and-so-many-iphones/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T21:51:05+00:00",
    "summary": "Apple will mark the 20-year anniversary of the iPhone with a barrage of new products."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/13/as-people-look-for-ways-to-make-new-friends-here-are-the-apps-promising-to-help/",
    "domain": "大厂 AI 动态",
    "title": "The best apps to make new friends right now",
    "url": "https://techcrunch.com/2026/12/13/as-people-look-for-ways-to-make-new-friends-here-are-the-apps-promising-to-help/",
    "source": "Lauren Forristal",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T20:00:00+00:00",
    "summary": "We've compiled a list of friendship apps, from friend discovery platforms like BFF to event-focused ones like Timeleft."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/",
    "domain": "大厂 AI 动态",
    "title": "Claude users’ biggest request is AI safety",
    "url": "https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T19:33:17+00:00",
    "summary": "Anthropic asked 490,074 Claude and Claude Code users about how AI has affected their lives and what they want from the company."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/13/the-quiet-dc-outfit-that-helped-crack-open-megaspeed-says-its-just-the-tip-of-the-iceberg/",
    "domain": "大厂 AI 动态",
    "title": "The quiet DC outfit that helped crack open Megaspeed says it’s ‘just the tip of the iceberg’",
    "url": "https://techcrunch.com/2026/12/13/the-quiet-dc-outfit-that-helped-crack-open-megaspeed-says-its-just-the-tip-of-the-iceberg/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T18:46:34+00:00",
    "summary": "A 60-person DC group helped crack open Megaspeed, and its leader, who runs it like a startup, says the chip-smuggling problem is much bigger than people appreciate."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/13/techcrunch-mobility-rivians-big-autonomy-bet-is-starting-to-pay-off/",
    "domain": "大厂 AI 动态",
    "title": "TechCrunch Mobility: Rivian’s big autonomy bet is starting to pay off",
    "url": "https://techcrunch.com/2026/12/13/techcrunch-mobility-rivians-big-autonomy-bet-is-starting-to-pay-off/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T17:05:00+00:00",
    "summary": "Welcome back to TechCrunch Mobility, your hub for the future of transportation and, now more than ever, the role AI is playing in it."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/13/theres-more-to-the-ai-viking-slop-thats-circulating-on-the-internet/",
    "domain": "大厂 AI 动态",
    "title": "There’s more to the AI viking slop that’s circulating on the internet",
    "url": "https://techcrunch.com/2026/12/13/theres-more-to-the-ai-viking-slop-thats-circulating-on-the-internet/",
    "source": "Amanda Silberling",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T16:00:00+00:00",
    "summary": "These videos echo Viking-inspired imagery that lingers around far-right political movements."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/13/researchers-found-that-video-games-like-tetris-can-hinder-ai-cyberattacks/",
    "domain": "大厂 AI 动态",
    "title": "Researchers found that video games like Tetris can hinder AI cyberattacks",
    "url": "https://techcrunch.com/2026/12/13/researchers-found-that-video-games-like-tetris-can-hinder-ai-cyberattacks/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-13T15:00:00+00:00",
    "summary": "Researchers identified an unusual tool that could help combat the growing threat of AI-powered cyberattacks."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/12/brooklyns-pioneer-works-says-its-deeply-sorry-for-hosting-palantir-party/",
    "domain": "大厂 AI 动态",
    "title": "Brooklyn’s Pioneer Works says it’s ‘deeply sorry’ for hosting Palantir party",
    "url": "https://techcrunch.com/2026/12/12/brooklyns-pioneer-works-says-its-deeply-sorry-for-hosting-palantir-party/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T22:10:44+00:00",
    "summary": "Pioneer Works continues to deal with the fallout from hosting a holiday party for Palantir."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/12/google-may-have-paused-its-work-with-data-labeling-startup-mercor/",
    "domain": "大厂 AI 动态",
    "title": "Google may have paused its work with data labeling startup Mercor",
    "url": "https://techcrunch.com/2026/12/12/google-may-have-paused-its-work-with-data-labeling-startup-mercor/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T20:50:56+00:00",
    "summary": "The news is ostensibly unrelated to accusations about Mercor's business in China."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/12/done-obsessing-over-spotify-wrapped-meet-the-copycats/",
    "domain": "大厂 AI 动态",
    "title": "Done obsessing over Spotify Wrapped? Meet the copycats",
    "url": "https://techcrunch.com/2026/12/12/done-obsessing-over-spotify-wrapped-meet-the-copycats/",
    "source": "Lauren Forristal",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-12T20:00:00+00:00",
    "summary": "Once you're done obsessing over Spotify Wrapped 2026, and that mysterious audio twin of yours, here are other copycats to check out."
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
    "points": 482,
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
    "points": 75,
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
    "points": 374,
    "published_at": "2026-12-07T12:12:10+00:00",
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
    "id": "hn:50868864",
    "domain": "金融",
    "title": "Verifying All Swiss Federal and Cantonal Law with Lean",
    "url": "https://mancap314.github.io/swiss-law-audit.html",
    "source": "at_krakens_behe",
    "platform": "hackernews",
    "points": 37,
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
    "points": 27,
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
