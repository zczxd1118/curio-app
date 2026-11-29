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

- 今日日期：`2026-11-29`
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
  "date": "2026-11-29",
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
    "id": "bvid:BV1BVEs6LENZ",
    "domain": "AI",
    "title": "【2026最新Codex】Codex保姆级完整教程-Codex新手保姆级教程-最强AI助手！从入门到进阶，22分钟速通Codex！【附教程文档安装包】",
    "url": "http://www.bilibili.com/video/av116707129561197",
    "source": "编程大佬陈悠秀",
    "platform": "bilibili",
    "points": 3706181,
    "published_at": "2026-06-07T05:32:32+00:00",
    "summary": "最近Codex的能力越来越全面，变成了Codex四大形态里最强一个。 Codex APP 比起 Claude Code，额度更高，功能更全，免费账户也能用。而且不会出现限速、封号、降智等问题，用过的小伙伴直呼真香。本期视频带来一个Codex APP的完整教程"
  },
  {
    "id": "bvid:BV1ABu96JEAR",
    "domain": "AI",
    "title": "【保姆级教程】WorkBuddy彻底玩明白！只看这一期就够了！10节付费课内容全公开，完整工作流+实战技巧全揭秘，零基础一小时从入门到精通【附完整资料】",
    "url": "http://www.bilibili.com/video/av117069685262348",
    "source": "workbuddy应用实战",
    "platform": "bilibili",
    "points": 2473759,
    "published_at": "2026-08-10T06:05:50+00:00",
    "summary": "这可能是B站最全的WorkBuddy免费教程。咱们把付费课程做成了免费课程，感谢观众大老爷的两币奉上，有喜欢的也可以一键三连。 评论“蓝皮书”领取全套资料\n我花了整整一周，从安装到实战到管理思维，把WorkBuddy这个腾讯云AI桌面工作台拆成了10步，每一步都带实操。你不需要任何基础，跟着点就行。"
  },
  {
    "id": "bvid:BV1E7wtzaEdq",
    "domain": "AI",
    "title": "从 LLM 到 Agent Skill，一期视频带你打通底层逻辑！",
    "url": "http://www.bilibili.com/video/av116227955497963",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 2305716,
    "published_at": "2026-03-14T14:22:56+00:00",
    "summary": "AI 核心概念大串联：LLM, Token, Context, Context Window, Prompt, User Prompt, System Prompt, Tool, MCP, Agent, Agent Skill，一期视频带你打通 AI 底层逻辑！"
  },
  {
    "id": "bvid:BV1KjoxBoEQJ",
    "domain": "AI",
    "title": "8分钟搞定！Claude Code 保姆级安装+原理+真实用法（国内直连）",
    "url": "http://www.bilibili.com/video/av116447535765612",
    "source": "人工大黑",
    "platform": "bilibili",
    "points": 2173675,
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
    "points": 1624871,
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
    "points": 1525003,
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
    "points": 1505178,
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
    "points": 918609,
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
    "points": 767115,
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
    "points": 598123,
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
    "points": 495115,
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
    "points": 474341,
    "published_at": "2026-11-08T09:14:07+00:00",
    "summary": "最近Claude桌面端（Claude Desktop） 有了一大波功能更新。随着一步步的迭代，它已经把 Claude Code 的编程、Claude Design 的设计，以及 Claude Cowork 的办公等核心能力，全部收入了同一个桌面客户端，特别是Claude Code已经从原本黑乎乎的命令行工具，进化成了桌面客户端的完全体形态。再搭配上超强的Opus5.5 模型，已经能称得上是地表顶级"
  },
  {
    "id": "bvid:BV1rBRQBSEwB",
    "domain": "AI",
    "title": "Claude Code+DeepSeek V4 Pro安装教程｜3步从零装好开始用 | Mac Windows",
    "url": "http://www.bilibili.com/video/av116543199385810",
    "source": "大牙大-",
    "platform": "bilibili",
    "points": 461126,
    "published_at": "2026-05-09T10:10:00+00:00",
    "summary": "上期vibe coding零基础教程10万多人看了，私信和评论里问最多的居然不是怎么写需求。\n 而是Claude Code怎么装？DeepSeek怎么接进去？🫣\n\n所以这期作为补丁教程，专门帮大家搞定这3件事：\n 1️⃣ 安装Claude Code\n 2️⃣ 把DeepSeek V4 Pro百万上下文满血版接入Claude Code\n 3️⃣ 在VS Code里正式用起来\n\nMac和Windows"
  },
  {
    "id": "bvid:BV13YRjBTEPb",
    "domain": "AI",
    "title": "Hermes Agent零基础、保姆级教程，小白也能轻松玩转",
    "url": "http://www.bilibili.com/video/av116503638706867",
    "source": "iwenwiki",
    "platform": "bilibili",
    "points": 440004,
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
    "points": 429419,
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
    "points": 374254,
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
    "points": 359303,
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
    "points": 335762,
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
    "points": 308171,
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
    "points": 294651,
    "published_at": "2026-05-20T11:45:46+00:00",
    "summary": "全B站最详细的 ClaudeCode 桌面版教程，从安装到免登录，中文汉化，接入DeepSeek，安装使用自己的Skill，ClaudeCode真正的AI编程工具，恐怖如斯！\nAgent Skills课程在这里：https://www.bilibili.com/video/BV1ugdgBQED4/?spm_id_from=333.1387.homepage.video_card.click&am"
  },
  {
    "id": "bvid:BV1Vd15zcErL",
    "domain": "AI",
    "title": "【小白必看】一口气搞懂：AI到底怎么帮你做自媒体！",
    "url": "http://www.bilibili.com/video/av117697287298784",
    "source": "GenJi是真想教会你",
    "platform": "bilibili",
    "points": 269135,
    "published_at": "2026-11-29T03:00:00+00:00",
    "summary": "从发出第一条爆款视频开始，我就在琢磨两件事：自媒体真正的流量逻辑是什么？平台上，还有哪些值得做却没有人做好的内容？\n做自媒体的第七年，在一次次创作、复盘和总结中，也算积攒了一些自己的小心得。选题、写稿、数据复盘、接广报价…我把这些年的经验结合AI，重新梳理成了一套可以直接上手的工作流，借着这次课堂的机会，系统地分享给大家，祝你早日发出属于自己的第一个爆款！！"
  },
  {
    "id": "bvid:BV1468g6DEWs",
    "domain": "AI",
    "title": "【全100集】(允许白嫖) 2026最全最细的AI教程零基础入门到精通，一周带你小白变大神！全程干货无废话！存下吧，少走99%的弯路！",
    "url": "http://www.bilibili.com/video/av117115386404821",
    "source": "AI产品经理入门教程-",
    "platform": "bilibili",
    "points": 260317,
    "published_at": "2026-08-18T13:11:45+00:00",
    "summary": "【2026最新版AI教程零基础入门到精通｜配套学习路线+工具包+实战项目，看置顶评论自取】\n 本套教程专为零基础设计，从AI是什么到独立用AI解决实际问题，手把手带你系统走完从入门到精通的完整路径。 ✅ AI认知入门：什么是AI/大模型、它们能做什么不能做什么、别被营销话术忽悠\n✅ 核心技能掌握：提示词工程、多轮对话技巧、让AI稳定输出的方法论\n✅ 进阶能力突破：AI工作流搭建、智能体开发、多工具"
  },
  {
    "id": "bvid:BV1uhVq69EVu",
    "domain": "AI",
    "title": "【2026最新Cursor使用教程】史上最强 AI 编程工具Cursor！Cursor保姆级使用教程！从入门到实战，零基础小白也能学会",
    "url": "http://www.bilibili.com/video/av116678943839396",
    "source": "有点子is丫",
    "platform": "bilibili",
    "points": 243485,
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
    "points": 219057,
    "published_at": "2026-05-07T08:00:00+00:00",
    "summary": "这是你能看到的最完整的 Claude Code 零基础系统教程。\n\n\n我们将深度拆解：\n\n1️⃣ 基础入门：安装、第三方模型接入、权限系统。\n\n2️⃣ 核心进阶：Tools、Hooks、Skills、Subagents 及自动化流程。\n\n3️⃣ 项目实战：从零构建一个真实可用的 AI 网页 App。\n\n\n视频跟到最后，你不只是学会写代码，而是掌握 AI 智能体的工作逻辑。我是木子，只提供 AI 时"
  },
  {
    "id": "bvid:BV15XDfBSE2t",
    "domain": "AI",
    "title": "ClaudeCode平替:OpenCode详细使用教程看这一个就够了（内含超详细安装文档+软件安装包）",
    "url": "http://www.bilibili.com/video/av116379604881806",
    "source": "鹏哥C语言",
    "platform": "bilibili",
    "points": 216810,
    "published_at": "2026-04-13T09:00:00+00:00",
    "summary": "opencodeopencode使用全攻略opencode教程opencode和claudecodeopencode使用技巧opencode实战opencode coworkopencode安装opencode开发opencode使用教程opencode教程opencode安装教程opencode使用全攻略opencode和claudecodeopencode skillsopencode插件op"
  },
  {
    "id": "bvid:BV16zPuzHE9n",
    "domain": "AI",
    "title": "Vibe Coding快速入门-喂饭级实操课（9节完）",
    "url": "http://www.bilibili.com/video/av116154538398331",
    "source": "桥哥聊AI",
    "platform": "bilibili",
    "points": 166919,
    "published_at": "2026-03-01T15:14:36+00:00",
    "summary": "1、认识Vibe Coding\n2、入门指南（零基础能学吗？学完后能做什么？）\n3、工具与实践（推荐工具&amp;动手写一个移动端网站）\n4、实操微调（修改页面中图片和文字，有点进阶）\n5、部署云端，让别人看到你的作品"
  },
  {
    "id": "bvid:BV1b5AeeGEFc",
    "domain": "AI",
    "title": "Cursor太贵？分享三个免费AI编程方案+海量编程技巧【如何看待AI编程】",
    "url": "http://www.bilibili.com/video/av114025056699722",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 162453,
    "published_at": "2025-02-18T13:13:51+00:00",
    "summary": "我试用了几十种AI编程辅助工具，找到了其中三个免费，并且效果最好的方案。 本期视频就来跟大家分享一下。视频中间会穿插很多AI编程工具的使用技巧，还有看待AI编程的一些个人思考。本期视频没有广告都是个人的经验干货，废话不多说我们直接开始。"
  },
  {
    "id": "bvid:BV1oG3w6wEZB",
    "domain": "AI",
    "title": "【Codex入门】10分钟速通Codex搞定Vibe Coding!",
    "url": "http://www.bilibili.com/video/av116992023462138",
    "source": "学姐潇潇",
    "platform": "bilibili",
    "points": 161308,
    "published_at": "2026-07-27T12:55:18+00:00",
    "summary": "因为我在刚开始的阶段，碰到了很多并不是零基础的教程，所以有了这期视频~"
  },
  {
    "id": "bvid:BV1Y854zmEg9",
    "domain": "AI",
    "title": "MCP终极指南 - 带你深入掌握MCP（进阶篇）",
    "url": "http://www.bilibili.com/video/av114364979876707",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 151252,
    "published_at": "2025-04-19T14:16:51+00:00",
    "summary": "MCP终极指南   带你深入掌握MCP（进阶篇） #mcp #llm #ai #编程 #代码 #教程 #deepseek #cline #vscode \n\n时间轴：\n00:00 视频内容介绍\n01:12 自己动手写一个 MCP Server\n11:00 MCP 底层协议分析的原理与方法\n12:48 实战解析：MCP 底层协议的完整剖析过程\n20:54 使用 MCP 底层协议直接与 MCP Serv"
  },
  {
    "id": "bvid:BV1Qcg6zgEhU",
    "domain": "AI",
    "title": "【AI Agent实战】从零开始教你搭建Agent智能体，小白也能学会的保姆级教程！让你少走99%弯路！",
    "url": "http://www.bilibili.com/video/av114771105945944",
    "source": "讲AI的小坛",
    "platform": "bilibili",
    "points": 129817,
    "published_at": "2025-06-30T07:26:07+00:00",
    "summary": "【AI Agent实战】从零开始的智能体搭建，小白也能学会的保姆级教程！让你少走99%弯路，最简单易懂的大模型教程"
  },
  {
    "id": "bvid:BV1VQWb6eEeo",
    "domain": "AI",
    "title": "全网最详细的 AI 入门课：一期视频搞懂 58 个 AI 术语，从大模型到 Agent、MCP、Skill",
    "url": "http://www.bilibili.com/video/av117587144940374",
    "source": "亚里今天也要AI",
    "platform": "bilibili",
    "points": 114863,
    "published_at": "2026-11-09T15:20:10+00:00",
    "summary": "这可能是你看过的，最详细的 AI 入门课。\n一期视频，带你搞懂 AI 里最常见的 58 个概念和名词：从最基础的大模型、Token，到现在最火的 Agent、MCP、Skill，每一个都讲清楚它是什么、怎么工作，和其他概念有什么区别。\n五个部分循序渐进，最后用学到的词，一句一句读懂一页真的模型更新日志。\n\n00:00 开场\n00:27 课程路线：五个部分\n【第一部分 AI 和大模型是什么】\n00:"
  },
  {
    "id": "bvid:BV1eK1GzdECi",
    "domain": "AI",
    "title": "Vibe coding 动物瞄准锁定中的数学",
    "url": "http://www.bilibili.com/video/av117697052412224",
    "source": "金牛掰掰的多维宇宙",
    "platform": "bilibili",
    "points": 101603,
    "published_at": "2026-11-29T01:09:59+00:00",
    "summary": "-"
  },
  {
    "id": "bvid:BV1QuZAY2EW1",
    "domain": "AI",
    "title": "10 分钟！零基础彻底学会 Cursor AI 编程 | Cursor AI 编程｜Cursor 进阶技巧 | Cursor 开发小程序 | 小白 AI 编程",
    "url": "http://www.bilibili.com/video/av114246079809849",
    "source": "Geek4Fun",
    "platform": "bilibili",
    "points": 94396,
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
    "points": 72477,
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
    "points": 64193,
    "published_at": "2026-03-30T16:47:51+00:00",
    "summary": "Everything Claude Code 是目前 GitHub 上 116K star 的 Claude Code 配置项目。本期从斜杠命令、子代理、Hooks 到学习系统，带你把这个项目真正用起来。"
  },
  {
    "id": "bvid:BV1yNyUzuEym",
    "domain": "AI",
    "title": "DeepSeek Harness 小白上手教程！！！村里姑姑也能学会用AI智能体",
    "url": "http://www.bilibili.com/video/av117682036808971",
    "source": "喵喵折-好物清单",
    "platform": "bilibili",
    "points": 55885,
    "published_at": "2026-11-26T09:36:58+00:00",
    "summary": "喵喵折\nDeepseekHarness超详细小白教程！\n没有技术术语\n不需要很强的电脑\n不需要会英语\n不需要程序员基础\n村里姑姑都能学会"
  },
  {
    "id": "bvid:BV1SqdeBnEvV",
    "domain": "AI",
    "title": "Cursor助手｜Cursor自定义模型API｜0门槛永久免费的cursor byok",
    "url": "http://www.bilibili.com/video/av116415373778266",
    "source": "leookun",
    "platform": "bilibili",
    "points": 50882,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 50613,
    "published_at": "2026-10-30T11:52:06+00:00",
    "summary": "一句话，让 AI 帮我们完成第一个 STM32C5 程序！🚀\n本期我们一起认识 AI Agent，学习如何描述开发需求，并借助开源的 STM32C5DevSkills，让 AI 完成工程创建、芯片配置、代码编写和编译烧录，让律动小板上的小灯闪烁起来！\n也特别感谢 @意法半导体中国   对本系列教程的支持～下期我们再亲手走一遍开发流程，把 Agent 替我们完成的工作，一步步搞明白！"
  },
  {
    "id": "bvid:BV1TyfuBnEEY",
    "domain": "AI",
    "title": "ClaudeCode接入第三方中转API使用官方模型配置教程；省下一半费用还能用官方模型",
    "url": "http://www.bilibili.com/video/av116102092822203",
    "source": "掌舵者AI实验室",
    "platform": "bilibili",
    "points": 50418,
    "published_at": "2026-02-20T08:52:21+00:00",
    "summary": "很多小伙伴问怎么用中转API调用Claude官方模型， 本期视频手把手教你配置。"
  },
  {
    "id": "bvid:BV1uVSUBkEfZ",
    "domain": "AI",
    "title": "Microsoft Copilot完整教程(上) 从入门到Agent 一站式掌握AI办公",
    "url": "http://www.bilibili.com/video/av116351721084069",
    "source": "星小脉",
    "platform": "bilibili",
    "points": 49549,
    "published_at": "2026-04-05T11:00:20+00:00",
    "summary": "2026年最全面的Microsoft Copilot教程上半部分。从Copilot首页入门到Agent深度解析，涵盖搜索、资料库、AI视频生成、Copilot Pages、PowerPoint智能幻灯片等全部功能。由培训了6万人的AI顾问Cherie Brock与Sabrina Ramonov联合讲解。"
  },
  {
    "id": "bvid:BV1thQPYfEYC",
    "domain": "AI",
    "title": "全流程演示Cursor + Blender MCP实现自动3D建模",
    "url": "http://www.bilibili.com/video/av114155835103525",
    "source": "Next蔡蔡",
    "platform": "bilibili",
    "points": 44849,
    "published_at": "2025-03-13T15:31:17+00:00",
    "summary": "自动3D建模这个例子，是不是让大家一下子就看懂MCP的用途了。\n.\n后面会实测更多Cursor+MCP的更多玩法，欢迎继续围观\n.\n欢迎加入我的知识星球，有问必答：https://t.zsxq.com/fD4Fb\n.\nblender mcp项目：https://github.com/ahujasid/blender-mcp/tree/main"
  },
  {
    "id": "bvid:BV1hmb26ZEws",
    "domain": "AI",
    "title": "DeepSeek Harness 实测  Claude Code 对比后，梁神我错了 差距比我想的大",
    "url": "http://www.bilibili.com/video/av117100337236191",
    "source": "程序员晓刘",
    "platform": "bilibili",
    "points": 44636,
    "published_at": "2026-08-15T16:01:38+00:00",
    "summary": "这期用同一个 DeepSeek Pro 0813 模型，分别在 Claude Code 和 DeepSeek Harness 里完成同样的任务，对比工具链对最终效果的影响。\n实测内容包括：\nFPS 游戏 Demo、灯塔预警沙盘、手枪组装动画、显示器组装动画，以及 DeepSeek Harness 的插件化源码流程。\n整体看下来，模型本身当然重要，但 Harness 在插件化、流程记录、缓存命中和任"
  },
  {
    "id": "bvid:BV1NddKBvEsY",
    "domain": "AI",
    "title": "claude code 桌面端安装并且配置第三方api使用教程，想体验的尽早吧，因为这公司可能不知道哪天抽风就会禁用了！#claude #ai #人工智能",
    "url": "http://www.bilibili.com/video/av116535968466799",
    "source": "菜鸡的老黎",
    "platform": "bilibili",
    "points": 43262,
    "published_at": "2026-05-07T23:56:28+00:00",
    "summary": "claude code 桌面端安装并且配置第三方api使用教程，想体验的尽早吧，因为这公司可能不知道哪天抽风就会禁用了！#claude #ai #人工智能 #agent"
  },
  {
    "id": "bvid:BV1XiD5BQEAj",
    "domain": "AI",
    "title": "Claude Code 接入微信、一行命令把Claude Code装进微信、保姆级教程、微信支持Claude Code（cc-connect）远程开发",
    "url": "http://www.bilibili.com/video/av116350093694897",
    "source": "下班学AI",
    "platform": "bilibili",
    "points": 41680,
    "published_at": "2026-04-05T04:02:16+00:00",
    "summary": "【别再看电脑了！】一行命令，让Claude Code实现远程调用🔥\n还在守着电脑终端敲Prompt？太Low了！今天手把手教你用 cc-connect 把Claude Code接入即时通讯工具，实现远程开发。\n👉 本期视频你将学到：\n1️⃣ 一行命令极速部署，无需复杂后端\n2️⃣ 手机端直接操控：发语音、发文字，AI帮你写代码、修Bug\n3️⃣ 远程开发实战：躺在沙发上用手机调优项目\n从此手机就是"
  },
  {
    "id": "bvid:BV1TZEx6NEY5",
    "domain": "AI",
    "title": "（补档）只是小南梁在vibe coding",
    "url": "http://www.bilibili.com/video/av116708136261353",
    "source": "Zirielle",
    "platform": "bilibili",
    "points": 32459,
    "published_at": "2026-06-07T09:41:01+00:00",
    "summary": "仅为日常记录，无任何不良暗示，请勿过度解读"
  },
  {
    "id": "bvid:BV12M14zDE63",
    "domain": "AI",
    "title": "vibe coding 动物瞳孔的经典样式有哪些？",
    "url": "http://www.bilibili.com/video/av117687573283910",
    "source": "金牛掰掰的多维宇宙",
    "platform": "bilibili",
    "points": 31852,
    "published_at": "2026-11-27T09:03:09+00:00",
    "summary": "-"
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30023,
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
    "points": 29083,
    "published_at": "2025-01-25T09:40:12+00:00",
    "summary": "今天第19课分享如何用Cursor开发安卓APP。\n.\n开发安卓APP和开发iOS APP在整体流程上其实差不多，区别主要在于技术栈、开发工具，以及上架应用商店所需材料的不同，所以这期视频更多放在两者的差别上，共同点没有赘述太多。"
  },
  {
    "id": "bvid:BV1D2L8z4EV9",
    "domain": "AI",
    "title": "五款实用MCP推荐",
    "url": "http://www.bilibili.com/video/av114386840584209",
    "source": "黄益贺",
    "platform": "bilibili",
    "points": 28596,
    "published_at": "2025-04-24T12:00:00+00:00",
    "summary": "分享五款我平时都在用的MCP，它们能显著提升模型获取信息、处理信息的能力。这些MCP没啥节目效果，但就是好用。"
  },
  {
    "id": "bvid:BV1spTy6DEb4",
    "domain": "AI",
    "title": "Claude code接管科研全流程：cc-kaiti 带你从 0 走到开题报告和答辩 PPT",
    "url": "http://www.bilibili.com/video/av116866278233889",
    "source": "做科研的大师兄",
    "platform": "bilibili",
    "points": 26578,
    "published_at": "2026-07-05T07:53:28+00:00",
    "summary": "十二年科研经验加持的课题开题Skill，从零开始到拿到一份完整的开题报告及开题PPT，仅需一天！\n\n本次视频分享的cc-kaiti这个skill文件及配套的资料包，在后台私我“cc开题”获取~"
  },
  {
    "id": "hn:50611576",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Reinstates Jensen Huang as CEO",
    "url": "https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html",
    "source": "jaz",
    "platform": "hackernews",
    "points": 2864,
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
    "id": "hn:50534631",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia stopped disclosing Singapore sales as revenues hit $104B",
    "url": "https://www.ft.com/content/dbde7a30-548c-4f9d-a4be-7898a0c24dcf",
    "source": "louiereederson",
    "platform": "hackernews",
    "points": 671,
    "published_at": "2026-11-17T17:12:06+00:00",
    "summary": ""
  },
  {
    "id": "hn:50512235",
    "domain": "AI 算力 / 半导体",
    "title": "What's Next for Nvidia?",
    "url": "https://steveblank.com/2026/11/15/whats-next-for-nvidia/",
    "source": "zdw",
    "platform": "hackernews",
    "points": 486,
    "published_at": "2026-11-15T23:55:55+00:00",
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
    "id": "hn:50626861",
    "domain": "AI 算力 / 半导体",
    "title": "Who in Washington owns and trades Nvidia stock",
    "url": "https://www.kadoa.com/congress/insights/trump-nvidia",
    "source": "hubraumhugo",
    "platform": "hackernews",
    "points": 292,
    "published_at": "2026-11-24T11:51:05+00:00",
    "summary": ""
  },
  {
    "id": "hn:50581438",
    "domain": "AI 算力 / 半导体",
    "title": "US SEC's Nvidia probe is examining potential accounting issues – sources",
    "url": "https://www.marketscreener.com/news/us-sec-s-nvidia-probe-is-examining-potential-accounting-issues-sources-say-ce785ed3dd8ff627",
    "source": "ftchd",
    "platform": "hackernews",
    "points": 309,
    "published_at": "2026-11-20T20:22:41+00:00",
    "summary": ""
  },
  {
    "id": "hn:50518567",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia was in trouble before the Jensen Huang mess",
    "url": "https://www.wired.com/story/nvidia-was-already-in-trouble-before-the-jensen-huang-mess/",
    "source": "Brajeshwar",
    "platform": "hackernews",
    "points": 291,
    "published_at": "2026-11-16T15:24:09+00:00",
    "summary": ""
  },
  {
    "id": "hn:50511982",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang might return to Nvidia as CEO",
    "url": "https://www.reuters.com/world/china/jensen-huang-discusses-comeback-nvidia-ceo-with-allies-ft-reports-2026-11-15/",
    "source": "YakubYilmaz",
    "platform": "hackernews",
    "points": 178,
    "published_at": "2026-11-15T23:24:53+00:00",
    "summary": ""
  },
  {
    "id": "hn:50327058",
    "domain": "AI 算力 / 半导体",
    "title": "Seoul Viosys begins production of rare-earth-free white light emitter",
    "url": "https://www.semiconductor-today.com/news_items/2026/oct/seoul-291026.shtml",
    "source": "gmays",
    "platform": "hackernews",
    "points": 195,
    "published_at": "2026-11-01T16:23:26+00:00",
    "summary": ""
  },
  {
    "id": "hn:50630245",
    "domain": "AI 算力 / 半导体",
    "title": "Ex-Nvidia partner Megaspeed hit with U.S. Commerce Department export ban",
    "url": "https://www.upi.com/Top_News/US/2026/11/24/NVIDIA-partner-Megaspeed/1701795520063/",
    "source": "nephihaha",
    "platform": "hackernews",
    "points": 131,
    "published_at": "2026-11-24T16:08:29+00:00",
    "summary": ""
  },
  {
    "id": "hn:50509883",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang discusses comeback as Nvidia CEO with allies",
    "url": "https://www.ft.com/content/45383d86-33c4-4d99-86e5-5e058d3567c1",
    "source": "eyalitki",
    "platform": "hackernews",
    "points": 136,
    "published_at": "2026-11-15T19:31:11+00:00",
    "summary": ""
  },
  {
    "id": "hn:50668828",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia CEO's comeback fuels debate on misogyny or impunity for rich and powerful",
    "url": "https://www.pbs.org/newshour/nation/nvidia-ceos-comeback-fuels-debate-over-misogyny-and-impunity-for-the-rich-and-powerful",
    "source": "Betelbuddy",
    "platform": "hackernews",
    "points": 20,
    "published_at": "2026-11-27T16:43:06+00:00",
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
    "id": "hn:50659532",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia was right to bring back Jensen Huang, writes Sarah Guo",
    "url": "https://www.economist.com/by-invitation/2026/11/25/nvidia-was-right-to-bring-back-jensen-huang-writes-sarah-guo",
    "source": "andsoitis",
    "platform": "hackernews",
    "points": 43,
    "published_at": "2026-11-26T20:39:05+00:00",
    "summary": ""
  },
  {
    "id": "hn:50683380",
    "domain": "AI 算力 / 半导体",
    "title": "TSMC's A14 1.4nm-class node is ready for chip design",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/tsmcs-a14-1-4nm-class-node-is-ready-for-chip-design-boost-cells-promise-14-percent-performance-uplift-or-23-percent-power-cut-over-n2p",
    "source": "gmays",
    "platform": "hackernews",
    "points": 11,
    "published_at": "2026-11-28T23:42:21+00:00",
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
    "id": "hn:50648903",
    "domain": "AI 算力 / 半导体",
    "title": "S&P warns Nvidia's board may be compromised",
    "url": "https://www.reuters.com/technology/us-finds-no-evidence-china-directed-executive-spy-nvidia-ceo-wsj-reports-2026-11-25/",
    "source": "narmiouh",
    "platform": "hackernews",
    "points": 32,
    "published_at": "2026-11-25T23:03:16+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.eetimes.com/gta-grand-three-assumptions/",
    "domain": "AI 算力 / 半导体",
    "title": "GTA: Grand Three Assumptions",
    "url": "https://www.eetimes.com/gta-grand-three-assumptions/",
    "source": "Moshe Zalcberg",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T02:00:00+00:00",
    "summary": "GTA 6 broke sales records, but consoles running it rest on assumptions that failed: cheaper hardware, commodity memory, frozen platforms. The post GTA: Grand Three Assumptions appeared first on EE Tim"
  },
  {
    "id": "rss:https://www.eetimes.com/penguin-revives-retired-ddr4-for-ai-servers/",
    "domain": "AI 算力 / 半导体",
    "title": "Penguin Revives Retired DDR4 for AI Servers",
    "url": "https://www.eetimes.com/penguin-revives-retired-ddr4-for-ai-servers/",
    "source": "Gary Hilson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-27T19:17:00+00:00",
    "summary": "Hyperscalers are already reclaiming older DRAM, but enterprises have been slower to reuse DDR4 to meet their memory expansion demands. The post Penguin Revives Retired DDR4 for AI Servers appeared fir"
  },
  {
    "id": "rss:https://www.eetimes.com/beyond-lithography-the-battle-for-semiconductor-manufacturing-yield/",
    "domain": "AI 算力 / 半导体",
    "title": "Beyond Lithography: The Battle for Semiconductor Manufacturing Yield",
    "url": "https://www.eetimes.com/beyond-lithography-the-battle-for-semiconductor-manufacturing-yield/",
    "source": "Ron Honig",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-27T14:22:45+00:00",
    "summary": "The proposed MATCH Act exposes a strategic vulnerability extending beyond ASML to the technologies that determine manufacturing productivity and yield. The post Beyond Lithography: The Battle for Semi"
  },
  {
    "id": "rss:https://www.eetimes.com/nuvolta-technical-sharing-pcb-grounding-design-and-return-path/",
    "domain": "AI 算力 / 半导体",
    "title": "NuVolta Technical Sharing: PCB Grounding Design and Return Path",
    "url": "https://www.eetimes.com/nuvolta-technical-sharing-pcb-grounding-design-and-return-path/",
    "source": "Luke, Engineer, NuVolta Technologies",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-27T14:00:00+00:00",
    "summary": "Many PCB design guidelines reduce grounding to a few rules: These rules are not wrong, but they are incomplete. They do not answer a fundamental question: where does the current return? If a ground pl"
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/bitluni-builds-a-20-cent-usb-gpu-from-a-single-microcontroller-uses-pwm-tricks-and-sram-caching-for-a-24x-speed-boost-outputs-rick-astley-animations-to-a-crt-tv",
    "domain": "AI 算力 / 半导体",
    "title": "Bitluni builds a 20-cent USB GPU from a single microcontroller",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/bitluni-builds-a-20-cent-usb-gpu-from-a-single-microcontroller-uses-pwm-tricks-and-sram-caching-for-a-24x-speed-boost-outputs-rick-astley-animations-to-a-crt-tv",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T11:30:00+00:00",
    "summary": "Low-level hardware enthusiast creates the tiniest USB GPU with 20 cents of components — \"high-res\" text and low-rest graphics with little more than a microcontroller"
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/wearable-tech/this-tooth-mounted-device-recognizes-silent-speech-and-could-be-a-discreet-way-to-use-voice-commands-or-talk-to-ai-early-invisispeech-tests-finds-the-device-correctly-recognizes-speech-over-90-percent-of-the-time",
    "domain": "AI 算力 / 半导体",
    "title": "3D-printed molar clip turns silent mouth movements into AI prompts",
    "url": "https://www.tomshardware.com/peripherals/wearable-tech/this-tooth-mounted-device-recognizes-silent-speech-and-could-be-a-discreet-way-to-use-voice-commands-or-talk-to-ai-early-invisispeech-tests-finds-the-device-correctly-recognizes-speech-over-90-percent-of-the-time",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T11:00:00+00:00",
    "summary": "The InvisiSpeech is a silent speech recognition device that allows you to execute voice commands without anyone hearing them."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/grab-this-rtx-5070-for-just-usd799-msi-ventus-2x-oc-card-hits-the-lowest-price-weve-seen-all-week",
    "domain": "AI 算力 / 半导体",
    "title": "Grab this RTX 5070 for just $799",
    "url": "https://www.tomshardware.com/pc-components/gpus/grab-this-rtx-5070-for-just-usd799-msi-ventus-2x-oc-card-hits-the-lowest-price-weve-seen-all-week",
    "source": "Jeffrey Kampman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T10:18:32+00:00",
    "summary": "MSI's Ventus 2X RTX 5070 is just $799 at Best Buy right now, making it the cheapest such card we've seen this week."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/this-usd1799-msi-rtx-5080-is-the-cheapest-weve-seen-all-week-get-epic-4k-gaming-performance-for-the-lowest-price-around",
    "domain": "AI 算力 / 半导体",
    "title": "This $1799 MSI RTX 5080 is the cheapest we've seen all week [Updated]",
    "url": "https://www.tomshardware.com/pc-components/this-usd1799-msi-rtx-5080-is-the-cheapest-weve-seen-all-week-get-epic-4k-gaming-performance-for-the-lowest-price-around",
    "source": "Jeffrey Kampman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T09:37:29+00:00",
    "summary": "MSI's Gaming Trio RTX 5080 is just $1799 at Best Buy as we roll into Cyber Monday, making it the cheapest such card we've seen all week."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/lexars-fast-4tb-gen-5-ssd-is-now-35-percent-off-this-cyber-monday-usd350-discount-makes-this-high-performance-drive-just-16-cents-per-gb",
    "domain": "AI 算力 / 半导体",
    "title": "Lexar's fast 4TB Gen 5 SSD is $350 off this Cyber Monday",
    "url": "https://www.tomshardware.com/pc-components/ssds/lexars-fast-4tb-gen-5-ssd-is-now-35-percent-off-this-cyber-monday-usd350-discount-makes-this-high-performance-drive-just-16-cents-per-gb",
    "source": "Stephen Warwick",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T09:14:57+00:00",
    "summary": "Get a $350 discount on this Lexar 4TB NM1090 Pro SSD in the Cyber Monday stretch, taking its price per gigabyte to just 16¢."
  },
  {
    "id": "rss:https://www.tomshardware.com/live/news/cyber-monday-gaming-pc-deals-2026",
    "domain": "AI 算力 / 半导体",
    "title": "Best Cyber Monday Gaming PC Deals live — the best RTX 5090, 5070, and 5060 gaming PCs, and more",
    "url": "https://www.tomshardware.com/live/news/cyber-monday-gaming-pc-deals-2026",
    "source": "The Editors of Tom&#039;s Hardware",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T08:03:19+00:00",
    "summary": "The best Cyber Monday gaming PC deals already available."
  },
  {
    "id": "rss:https://www.tomshardware.com/live/news/best-cyber-monday-3d-printer-deals",
    "domain": "AI 算力 / 半导体",
    "title": "Best Cyber Monday 2026 3D Printer deals live",
    "url": "https://www.tomshardware.com/live/news/best-cyber-monday-3d-printer-deals",
    "source": "The Editors of Tom&#039;s Hardware",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T07:40:40+00:00",
    "summary": "The best Cyber Monday 3D printer deals you can already buy."
  },
  {
    "id": "rss:https://www.tomshardware.com/live/news/best-cyber-monday-gaming-laptop-deals",
    "domain": "AI 算力 / 半导体",
    "title": "Best Cyber Monday Gaming laptop deals live",
    "url": "https://www.tomshardware.com/live/news/best-cyber-monday-gaming-laptop-deals",
    "source": "The Editors of Tom&#039;s Hardware",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T07:28:52+00:00",
    "summary": "The best Cyber Monday gaming laptops you can already buy ahead of Monday's sales."
  },
  {
    "id": "rss:https://www.tomshardware.com/live/news/cyber-monday-deals-2026",
    "domain": "AI 算力 / 半导体",
    "title": "Best Cyber Monday 2026 tech and PC hardware deals live",
    "url": "https://www.tomshardware.com/live/news/cyber-monday-deals-2026",
    "source": "The Editors of Tom&#039;s Hardware",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T07:18:03+00:00",
    "summary": "The best Cyber Monday deals available on tech and PC gaming hardware."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/this-usd419-99-acer-swift-air-14-undercuts-the-usd700-macbook-neo-for-40-percent-off-you-get-a-120-hz-ips-display-aluminum-shell-and-21-hour-battery",
    "domain": "AI 算力 / 半导体",
    "title": "This $419.99 Acer Swift Air 14 undercuts the $700 MacBook Neo",
    "url": "https://www.tomshardware.com/pc-components/this-usd419-99-acer-swift-air-14-undercuts-the-usd700-macbook-neo-for-40-percent-off-you-get-a-120-hz-ips-display-aluminum-shell-and-21-hour-battery",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T21:18:30+00:00",
    "summary": "Get 40% off a thin-and-light Acer Swift Air 14 with a 2K display and aluminum shell at $419.99"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/this-2tb-msi-spatium-m560-is-only-7-cents-per-gb-in-cyber-monday-deal-the-budget-friendly-pcie-5-0-nvme-ssd-deal-youve-been-waiting-for",
    "domain": "AI 算力 / 半导体",
    "title": "This 2TB MSI Spatium SSD is only 7 cents per GB in terrific Cyber Monday deal",
    "url": "https://www.tomshardware.com/pc-components/this-2tb-msi-spatium-m560-is-only-7-cents-per-gb-in-cyber-monday-deal-the-budget-friendly-pcie-5-0-nvme-ssd-deal-youve-been-waiting-for",
    "source": "Oliver Haslam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T19:03:35+00:00",
    "summary": "The 2TB MSI Spatium M560 NVMe SSD at $279.99 might just be the best value in PCIe 5.0 storage right now, and at $160 off, it's a deal that's unlikely to stick around for long."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/memory-shortage-could-ease-years-earlier-than-ram-makers-claim-trendforce-says-ram-pricing-will-stabilize-in-2027-and-drop-in-2028",
    "domain": "AI 算力 / 半导体",
    "title": "Memory shortage could ease years earlier than RAM makers claim — TrendForce says RAM pricing will stabilize in 2027 and drop in 2028",
    "url": "https://www.tomshardware.com/pc-components/dram/memory-shortage-could-ease-years-earlier-than-ram-makers-claim-trendforce-says-ram-pricing-will-stabilize-in-2027-and-drop-in-2028",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T17:20:55+00:00",
    "summary": "The Taiwan-based market research firm is bringing good news for gamers, enthusiasts, and PC builders, but it might take just a bit longer before we can feel relief."
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/gaming-monitors/get-a-34-inch-180hz-samsung-ultrawide-gaming-monitor-at-an-all-time-low-usd179-for-cyber-monday-odyssey-g5-hits-a-historic-low",
    "domain": "AI 算力 / 半导体",
    "title": "Get a 34-inch 180Hz Samsung ultrawide gaming monitor at an all-time low $179 for Cyber Monday — Odyssey G5 hits a historic low",
    "url": "https://www.tomshardware.com/monitors/gaming-monitors/get-a-34-inch-180hz-samsung-ultrawide-gaming-monitor-at-an-all-time-low-usd179-for-cyber-monday-odyssey-g5-hits-a-historic-low",
    "source": "Oliver Haslam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T17:02:14+00:00",
    "summary": "Ditch that old, boring monitor for a big-screen experience and add Samsung's Odyssey G55H to your setup at 36% off. Jason and Lucia will thank you."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/banned-nvidia-blackwell-ai-racks-surface-in-china-data-center-tied-to-usd14m-loan-and-alleged-spy-alice-huang",
    "domain": "AI 算力 / 半导体",
    "title": "Banned Nvidia Blackwell AI racks surface in China — data center tied to $14M loan and alleged spy Alice Huang",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/banned-nvidia-blackwell-ai-racks-surface-in-china-data-center-tied-to-usd14m-loan-and-alleged-spy-alice-huang",
    "source": "Oliver Haslam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T15:22:32+00:00",
    "summary": "Nvidia's Blackwell AI chips were installed in a Chinese data center linked to Alice Huang, a suspected spy. This is despite the high-performance AI server chips being under export controls."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/wearable-tech/usd120-wearable-led-pin-acts-as-a-watermark-for-humans-to-fight-deepfakes-esp32-s3-powered-protector-flashes-secret-time-synced-light-codes-every-second",
    "domain": "AI 算力 / 半导体",
    "title": "$120 wearable LED pin acts as a 'watermark for humans' to fight deepfakes",
    "url": "https://www.tomshardware.com/peripherals/wearable-tech/usd120-wearable-led-pin-acts-as-a-watermark-for-humans-to-fight-deepfakes-esp32-s3-powered-protector-flashes-secret-time-synced-light-codes-every-second",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T14:30:00+00:00",
    "summary": "The Protector, a wearable ESP32-S3-powered pin packed with an LED matrix, is designed to be a 'watermark for humans' who regularly appear in video recordings."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/we-built-the-best-all-around-diy-pc-we-could-from-cyber-monday-deals-and-its-pretty-sweet-get-core-ultra-7-270k-plus-cpu-power-and-rx-9070-xt-gaming-prowess-for-less-than-usd2500-this-black-friday-weekend",
    "domain": "AI 算力 / 半导体",
    "title": "We built the best all-around DIY PC we could from Cyber Monday deals, and it's pretty sweet",
    "url": "https://www.tomshardware.com/pc-components/we-built-the-best-all-around-diy-pc-we-could-from-cyber-monday-deals-and-its-pretty-sweet-get-core-ultra-7-270k-plus-cpu-power-and-rx-9070-xt-gaming-prowess-for-less-than-usd2500-this-black-friday-weekend",
    "source": "Jeffrey Kampman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T14:09:23+00:00",
    "summary": "PC parts are more expensive than ever, but we dug through the best Cyber Monday deals around to build the best bang-for-the-buck PC we could in 2026 — and it's pretty sweet."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/caveman-repurposes-old-mining-rig-for-local-ai-pools-72gb-vram-across-mismatched-gpus-pcie-x1-slot-hits-just-10-percent-load-while-running-a-120b-model",
    "domain": "AI 算力 / 半导体",
    "title": "Caveman repurposes old mining rig for local AI, pools 72GB VRAM across mismatched GPUs",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/caveman-repurposes-old-mining-rig-for-local-ai-pools-72gb-vram-across-mismatched-gpus-pcie-x1-slot-hits-just-10-percent-load-while-running-a-120b-model",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T14:00:00+00:00",
    "summary": "Caveman employs mining rig for local AI, finds a PCIe x1 slot is more than enough — link only 10% busy even when using multiple cards"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/save-usd400-on-this-rtx-5070-ti-gaming-laptop-msi-vector-16-hx-ai-with-intel-core-ultra-7-and-16gb-ddr5-ram-drops-to-usd1-599",
    "domain": "AI 算力 / 半导体",
    "title": "Save $400 on this RTX 5070 Ti gaming laptop",
    "url": "https://www.tomshardware.com/pc-components/save-usd400-on-this-rtx-5070-ti-gaming-laptop-msi-vector-16-hx-ai-with-intel-core-ultra-7-and-16gb-ddr5-ram-drops-to-usd1-599",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T13:39:27+00:00",
    "summary": "You'll get 20% off on this RTX 5070 Ti gaming laptop from Newegg if you act quickly."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/space/fcc-approves-elon-musks-1-million-satellite-starmind-orbital-data-center-plan-first-747-sized-compute-unit-due-by-2033-despite-kessler-syndrome-fears",
    "domain": "AI 算力 / 半导体",
    "title": "FCC approves Elon Musk’s 1-million-satellite 'Starmind' orbital data center plan",
    "url": "https://www.tomshardware.com/tech-industry/space/fcc-approves-elon-musks-1-million-satellite-starmind-orbital-data-center-plan-first-747-sized-compute-unit-due-by-2033-despite-kessler-syndrome-fears",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T13:00:00+00:00",
    "summary": "The approval requires SpaceX to launch its first satellite by 2033 and complete the constellation by 2040, even as the company targets an initial launch date of 2027."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/samsungs-speedy-9100-pro-gen-5-2tb-ssd-is-half-price-get-super-fast-ssd-storage-back-to-lowest-price-this-year",
    "domain": "AI 算力 / 半导体",
    "title": "Score a huge 49% saving on a 2TB Samsung 9100 Pro SSD while you can",
    "url": "https://www.tomshardware.com/pc-components/ssds/samsungs-speedy-9100-pro-gen-5-2tb-ssd-is-half-price-get-super-fast-ssd-storage-back-to-lowest-price-this-year",
    "source": "Stephen Warwick",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T12:59:37+00:00",
    "summary": "The Samsung 9100 Pro 2TB SSD is half price this Black Friday weekend."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/pc-gaming/this-itch-io-game-has-you-stealing-ram-as-ram-altman-dodge-cars-outrun-unionized-gnomes-and-sneak-ram-grabs-into-a-terms-of-service-agreement",
    "domain": "AI 算力 / 半导体",
    "title": "This itch.io game has you stealing RAM as RAM Altman",
    "url": "https://www.tomshardware.com/video-games/pc-gaming/this-itch-io-game-has-you-stealing-ram-as-ram-altman-dodge-cars-outrun-unionized-gnomes-and-sneak-ram-grabs-into-a-terms-of-service-agreement",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T12:30:00+00:00",
    "summary": "The RAM Altman meme has been turned into a game where you can steal RAM from households to \"increase quarterly numbers.\""
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/boost-your-storage-while-this-6tb-wd-my-passport-external-hard-drive-is-usd90-off-just-4-cents-per-gb-2-25-inch-drive-now-usd239",
    "domain": "AI 算力 / 半导体",
    "title": "Boost your storage while this 6TB WD My Passport external hard drive is $90 off and its lowest price in months",
    "url": "https://www.tomshardware.com/pc-components/boost-your-storage-while-this-6tb-wd-my-passport-external-hard-drive-is-usd90-off-just-4-cents-per-gb-2-25-inch-drive-now-usd239",
    "source": "Oliver Haslam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T12:15:55+00:00",
    "summary": "This is a great chance to pick up a 6TB WD My Passport external drive for just $239.99 and add tons of fast, portable storage to your computer for years to come."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-enthusiast-deletes-linux-to-run-qwen3-on-a-24kb-pure-x86-64-assembly-os-28-000-times-smaller-than-model-system-boots-in-74-milliseconds-runs-llms-up-to-54-percent-faster",
    "domain": "AI 算力 / 半导体",
    "title": "AI enthusiast deletes Linux for a 24KB pure assembly OS that boots in 74 milliseconds",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-enthusiast-deletes-linux-to-run-qwen3-on-a-24kb-pure-x86-64-assembly-os-28-000-times-smaller-than-model-system-boots-in-74-milliseconds-runs-llms-up-to-54-percent-faster",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T12:00:00+00:00",
    "summary": "An intrepid developer has deleted their Linux OS and coded a tiny assembly-language bare-metal bootable alternative to run LLMs. As well as drastically cutting resource use, it seems to work far faste"
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/usb/makita-power-tool-battery-pack-adapter-tested-as-portable-laptop-power-solution-usd44-adp15-charges-a-thinkpad-at-60w-and-iphone-17-pro-max-at-37w",
    "domain": "AI 算力 / 半导体",
    "title": "Makita power tool battery pack adapter tested as portable laptop power solution",
    "url": "https://www.tomshardware.com/peripherals/usb/makita-power-tool-battery-pack-adapter-tested-as-portable-laptop-power-solution-usd44-adp15-charges-a-thinkpad-at-60w-and-iphone-17-pro-max-at-37w",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T11:30:00+00:00",
    "summary": "Leading power tool firm Makita has released an adapter for its battery packs, allowing them to be used for charging phones, tablets, and even laptops. A Japanese PC magazine has tested its laptop comp"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/this-nifty-usd35-dual-hard-drive-dock-can-support-up-to-64tb-of-storage-for-your-pc-clone-duplicate-and-connect-2-5-inch-and-3-5-inch-ssds-and-hdds-with-ease",
    "domain": "AI 算力 / 半导体",
    "title": "This nifty $35 dual hard drive dock can support up to 64TB of storage for your PC",
    "url": "https://www.tomshardware.com/pc-components/this-nifty-usd35-dual-hard-drive-dock-can-support-up-to-64tb-of-storage-for-your-pc-clone-duplicate-and-connect-2-5-inch-and-3-5-inch-ssds-and-hdds-with-ease",
    "source": "Oliver Haslam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T11:16:34+00:00",
    "summary": "Pick up this dual-bay docking station and hook up two 3.5-inch or 2.5-inch drives simultaneously. It even has a built-in offline duplicator and cloning function."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/wearable-tech/hair-dye-that-turns-your-head-into-a-brain-computer-interface-ehair-coats-strands-in-conductive-polymers-to-amplify-eeg-signals-without-surgery",
    "domain": "AI 算力 / 半导体",
    "title": "Hair dye that turns your head into a brain-computer interface",
    "url": "https://www.tomshardware.com/peripherals/wearable-tech/hair-dye-that-turns-your-head-into-a-brain-computer-interface-ehair-coats-strands-in-conductive-polymers-to-amplify-eeg-signals-without-surgery",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T11:00:00+00:00",
    "summary": "eHAIR is claimed to transform hair 'from a barrier into a functional bioelectronic interface.'"
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/thermaltakes-budget-rtx-5060-ti-gaming-desktops-are-as-little-as-usd1-299-choose-between-ddr4-and-ddr5-configurations-with-up-to-usd100-off",
    "domain": "AI 算力 / 半导体",
    "title": "Thermaltake’s budget RTX 5060 Ti gaming desktops are as little as $1,299",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/thermaltakes-budget-rtx-5060-ti-gaming-desktops-are-as-little-as-usd1-299-choose-between-ddr4-and-ddr5-configurations-with-up-to-usd100-off",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T10:45:00+00:00",
    "summary": "Both prebuilt gaming PCs come with Nvidia's RTX 5060 Ti 8GB graphics, 1TB of storage, RGB cooling, and an Intel AI software bundle, while also including a holiday bundle with two PC games."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/corsairs-xeneon-edge-pc-touchscreen-is-usd50-off-in-all-colors-tiny-14-5-inch-under-monitor-display-is-just-usd200",
    "domain": "AI 算力 / 半导体",
    "title": "Corsair's Xeneon Edge PC touchscreen is $50 off in all colors",
    "url": "https://www.tomshardware.com/pc-components/corsairs-xeneon-edge-pc-touchscreen-is-usd50-off-in-all-colors-tiny-14-5-inch-under-monitor-display-is-just-usd200",
    "source": "Sarah Jacobsson Purewal",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T10:30:00+00:00",
    "summary": "Corsair's 14.5-inch touchscreen is $50 off in all five colors for Black Friday."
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
    "id": "hn:50363461",
    "domain": "大厂 AI 动态",
    "title": "Tell HN: Gemini trains on chat history, even for subscribers (personal accounts)",
    "url": "https://news.ycombinator.com/item?id=50363461",
    "source": "jameslk",
    "platform": "hackernews",
    "points": 738,
    "published_at": "2026-11-04T10:10:27+00:00",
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
    "id": "hn:50657265",
    "domain": "大厂 AI 动态",
    "title": "AMD-specific fork of llama.cpp",
    "url": "https://devnull.land/amd-specific-llama-cpp",
    "source": "julianlam",
    "platform": "hackernews",
    "points": 446,
    "published_at": "2026-11-26T17:11:29+00:00",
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
    "id": "hn:50568130",
    "domain": "大厂 AI 动态",
    "title": "Gemini 4 Neon is the new #1 on the Models Engineering Index",
    "url": "https://git-aarvin.github.io/mei/",
    "source": "hn-aarvin",
    "platform": "hackernews",
    "points": 377,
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
    "points": 178,
    "published_at": "2026-11-20T02:44:13+00:00",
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
    "id": "hn:50684551",
    "domain": "大厂 AI 动态",
    "title": "Show HN: WebBrain – Open-source browser agent for local LLMs (Ollama, llama.cpp)",
    "url": "https://github.com/webbrain-one/webbrain",
    "source": "webbrain-one",
    "platform": "hackernews",
    "points": 24,
    "published_at": "2026-11-29T02:52:45+00:00",
    "summary": ""
  },
  {
    "id": "hn:50675022",
    "domain": "大厂 AI 动态",
    "title": "54% faster LLM token generation by removing the Linux OS and llama.cpp",
    "url": "https://twitter.com/superalesha/status/2125682626056839259",
    "source": "ivewonyoung",
    "platform": "hackernews",
    "points": 16,
    "published_at": "2026-11-28T05:30:51+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1045110/best-black-friday-still-happening-2026-deals-tech-gadgets-gift-ideas",
    "domain": "大厂 AI 动态",
    "title": "Almost every great Black Friday deal is still available",
    "url": "https://www.theverge.com/gadgets/1045110/best-black-friday-still-happening-2026-deals-tech-gadgets-gift-ideas",
    "source": "Cameron Faulkner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T00:29:18+00:00",
    "summary": "Black Friday has passed, but that doesn’t mean you missed out. Far from it. Almost all of the same deals from yesterday are still available, but some retailers plan to end theirs once the clock turns "
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1044073/govee-permanent-outdoor-lights-2-black-friday-2026-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "Govee’s smart outdoor lights are 30 percent off just in time for the holidays",
    "url": "https://www.theverge.com/gadgets/1044073/govee-permanent-outdoor-lights-2-black-friday-2026-deal-sale",
    "source": "Sheena Vasani",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T21:15:00+00:00",
    "summary": "If you’re starting to decorate for the holidays, Govee’s 50-foot Permanent Outdoor Lights 2 are currently on sale at Amazon and Govee for $125.99 ($54 off) for Black Friday, matching their lowest pric"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1045324/tech-girlies-press-on-nail-sets-accessories-black-friday",
    "domain": "大厂 AI 动态",
    "title": "A tech girlie’s Black Friday guide to fabulous nails",
    "url": "https://www.theverge.com/gadgets/1045324/tech-girlies-press-on-nail-sets-accessories-black-friday",
    "source": "Victoria Song",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T20:15:00+00:00",
    "summary": "You may have noticed some chic press-on nails in The Verge’s product photography over the last few years. I say this because some of you have commented on posts asking where I get these nails. The ans"
  },
  {
    "id": "rss:https://www.theverge.com/entertainment/1045450/people-are-pissed-about-shrek-5s-new-look",
    "domain": "大厂 AI 动态",
    "title": "People are pissed about Shrek 5’s new look",
    "url": "https://www.theverge.com/entertainment/1045450/people-are-pissed-about-shrek-5s-new-look",
    "source": "Terrence O’Brien",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T20:04:57+00:00",
    "summary": "A new Shrek 5 teaser was posted to X this morning, and many fans are not thrilled with the tweaks to the characters' classic looks. People had already been grumbling about the more modern animation st"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1042303/birdbuddy-nook-home-smart-bird-feeders-black-friday-2026-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "Birdbuddy’s latest smart feeders are still at their low Black Friday prices",
    "url": "https://www.theverge.com/gadgets/1042303/birdbuddy-nook-home-smart-bird-feeders-black-friday-2026-deal-sale",
    "source": "Brad Bourque",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T19:15:00+00:00",
    "summary": "If you’ve been wondering which winged visitors have been frequenting your backyard, wonder no more as Birdbuddy’s entire lineup of smart feeders is discounted for Black Friday — including the recently"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1045337/samsung-recompose-ai-camera",
    "domain": "大厂 AI 动态",
    "title": "Samsung is testing a feature that changes the angle of photos you’ve already taken",
    "url": "https://www.theverge.com/tech/1045337/samsung-recompose-ai-camera",
    "source": "Terrence O’Brien",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T18:54:58+00:00",
    "summary": "Android Authority found code in the beta for One UI 9.5 referring to a feature called Recompose that might let you change the angle of a photo after you've taken it. The code is part of Samsung's Phot"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1044906/nimble-sharepower-portable-charger-black-friday-2026-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "You can save $20 on Nimble’s splittable 10,000mAh power bank right now",
    "url": "https://www.theverge.com/gadgets/1044906/nimble-sharepower-portable-charger-black-friday-2026-deal-sale",
    "source": "Brad Bourque",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T18:15:00+00:00",
    "summary": "Thanks to a lingering Black Friday promo, Nimble’s 10,000mAh SharePower portable charger is available from Nimble and Amazon (for Prime members) for $59.96 ($20 off), which is the lowest price we’ve s"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1042667/google-pixel-11-pro-xl-10a-black-friday-2026-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "You can get a Pixel 11 Pro for what flagship phones used to cost",
    "url": "https://www.theverge.com/gadgets/1042667/google-pixel-11-pro-xl-10a-black-friday-2026-deal-sale",
    "source": "Allison Johnson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T17:15:00+00:00",
    "summary": "Before the RAM crisis, you could get a new, high-end phone for well under $1,000. Those days are gone, and flagship phones now start at a grand or more. Not to mention that you can easily spend double"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1045251/what-verge-readers-bought-black-friday",
    "domain": "大厂 AI 动态",
    "title": "Here’s what other Verge readers bought during Black Friday",
    "url": "https://www.theverge.com/gadgets/1045251/what-verge-readers-bought-black-friday",
    "source": "Cameron Faulkner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T16:17:05+00:00",
    "summary": "We’ve covered a lot of deals so far that we think are fantastic during Black Friday, but readers gravitated to some more than others. Price is a major factor, unsurprisingly, but for the holidays, som"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1045256/indian-police-reportedly-turn-water-cannons-on-protesters-outside-meta-offices",
    "domain": "大厂 AI 动态",
    "title": "Police reportedly turn water cannons on protesters outside Meta offices in India",
    "url": "https://www.theverge.com/tech/1045256/indian-police-reportedly-turn-water-cannons-on-protesters-outside-meta-offices",
    "source": "Terrence O’Brien",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T16:04:47+00:00",
    "summary": "Police in the Indian state of Haryana turned water cannons on protesters from the opposition Congress party outside Meta's offices, according to Reuters. The protests are just the latest from the part"
  },
  {
    "id": "rss:https://techcrunch.com/2026/11/28/iran-reportedly-used-starlink-in-military-operations-against-u-s/",
    "domain": "大厂 AI 动态",
    "title": "Iran reportedly used Starlink in military operations against U.S.",
    "url": "https://techcrunch.com/2026/11/28/iran-reportedly-used-starlink-in-military-operations-against-u-s/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T22:28:01+00:00",
    "summary": "Sounds like SpaceX CEO Elon Musk was not happy when he found out."
  },
  {
    "id": "rss:https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/",
    "domain": "大厂 AI 动态",
    "title": "Anthropic denies that Claude is ‘trained to sabotage work’",
    "url": "https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T20:45:00+00:00",
    "summary": "Anthropic has been trying to address accusations that the company’s chatbot Claude is sabotaging certain types of work."
  },
  {
    "id": "rss:https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/",
    "domain": "大厂 AI 动态",
    "title": "OpenAI’s new countersuit accuses Apple of ‘unlawfully pressuring vendors’",
    "url": "https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T17:46:47+00:00",
    "summary": "After Apple sued OpenAI this summer, OpenAI has fired back with a countersuit of its own."
  },
  {
    "id": "rss:https://techcrunch.com/2026/11/28/this-new-sports-app-is-designed-specifically-for-womens-sports/",
    "domain": "大厂 AI 动态",
    "title": "This new sports app is designed specifically for women’s sports",
    "url": "https://techcrunch.com/2026/11/28/this-new-sports-app-is-designed-specifically-for-womens-sports/",
    "source": "Lauren Forristal",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T16:43:39+00:00",
    "summary": "A new sports app is looking to change the way fans engage with women’s sports — without real-money gambling."
  },
  {
    "id": "rss:https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/",
    "domain": "大厂 AI 动态",
    "title": "Sakana AI’s CEO says its homegrown models are about more than Japan’s national security",
    "url": "https://techcrunch.com/2026/11/28/sakana-ais-ceo-says-its-homegrown-models-are-about-more-than-japans-national-security/",
    "source": "Kate Park",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T14:00:00+00:00",
    "summary": "Sakana AI aims to strengthen Japan’s industrial competitiveness with homegrown AI models."
  },
  {
    "id": "rss:https://arstechnica.com/gadgets/2026/11/2026-kindle-paperwhite-review-page-turn-buttons-are-back-for-a-price/",
    "domain": "大厂 AI 动态",
    "title": "2026 Kindle Paperwhite review: Page-turn buttons are back, for a price",
    "url": "https://arstechnica.com/gadgets/2026/11/2026-kindle-paperwhite-review-page-turn-buttons-are-back-for-a-price/",
    "source": "Andrew Cunningham",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T12:00:20+00:00",
    "summary": "Kindles are getting costlier faster than they're getting better."
  },
  {
    "id": "rss:https://arstechnica.com/shopping/2026/11/the-best-black-friday-deals-ars-could-find/",
    "domain": "大厂 AI 动态",
    "title": "The best Black Friday deals Ars could find",
    "url": "https://arstechnica.com/shopping/2026/11/the-best-black-friday-deals-ars-could-find/",
    "source": "Lee Hutchinson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-27T17:05:37+00:00",
    "summary": "Perhaps some commerce, to help all the Turkey Day leftovers go down easier?"
  },
  {
    "id": "rss:https://arstechnica.com/tech-policy/2026/11/intel-faced-a-choice-give-trump-10-or-face-the-consequences/",
    "domain": "大厂 AI 动态",
    "title": "Intel faced a choice: Give Trump 10% or face the consequences",
    "url": "https://arstechnica.com/tech-policy/2026/11/intel-faced-a-choice-give-trump-10-or-face-the-consequences/",
    "source": "Noah Shachtman, wired.com",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-27T12:05:01+00:00",
    "summary": "Intel faced pressure to surrender a 10% stake to unlock billions in promised grants."
  },
  {
    "id": "rss:https://www.producthunt.com/products/yalqen-browser",
    "domain": "大厂 AI 动态",
    "title": "Yalqen Browser",
    "url": "https://www.producthunt.com/products/yalqen-browser",
    "source": "Yaşar Samed Erol",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T19:46:05+00:00",
    "summary": "An open-source Arc alternative built for developers Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/pulldog",
    "domain": "大厂 AI 动态",
    "title": "Pulldog",
    "url": "https://www.producthunt.com/products/pulldog",
    "source": "Paul Bancarel",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T11:14:43+00:00",
    "summary": "All your PRs. In your pocket. Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/context-dev",
    "domain": "大厂 AI 动态",
    "title": "Scholar Search by Context.dev",
    "url": "https://www.producthunt.com/products/context-dev",
    "source": "Ely",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T03:57:43+00:00",
    "summary": "Find research papers from what you half remember Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/skillland",
    "domain": "大厂 AI 动态",
    "title": "Skillland",
    "url": "https://www.producthunt.com/products/skillland",
    "source": "Evgeniy",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T19:43:36+00:00",
    "summary": "Agent skills, scored before you install them Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/munito-ai",
    "domain": "大厂 AI 动态",
    "title": "Munito AI",
    "url": "https://www.producthunt.com/products/munito-ai",
    "source": "Nico Lumma",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-27T22:38:15+00:00",
    "summary": "EU inference API for open models, private by default Discussion | Link"
  },
  {
    "id": "rss:https://sspai.com/post/119133",
    "domain": "大厂 AI 动态",
    "title": "ArcZip：更关心「下一步」的解压工具",
    "url": "https://sspai.com/post/119133",
    "source": "Mac张",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T07:54:33+00:00",
    "summary": "Matrix首页推荐Matrix是少数派的写作社区，我们主张分享真实的产品体验，有实用价值的经验与思考。我们会不定期挑选Matrix最优质的文章，展示来自用户的最真实的体验和观点。文章代表作者个人观点 ...查看全文"
  },
  {
    "id": "rss:https://sspai.com/post/119651",
    "domain": "大厂 AI 动态",
    "title": "「黑五」值得买：不容错过的数码硬件优惠",
    "url": "https://sspai.com/post/119651",
    "source": "化学心情下2",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T03:30:00+00:00",
    "summary": "除了软件服务，这个黑五还有这些硬件值得一看。查看全文"
  },
  {
    "id": "rss:https://sspai.com/post/119686",
    "domain": "大厂 AI 动态",
    "title": "本月玩什么｜GTA VI、塞尔达传说 时之笛、魔兽世界：无限",
    "url": "https://sspai.com/post/119686",
    "source": "板斧",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-28T00:47:47+00:00",
    "summary": "以上便是部分近期值得探讨的新游信息汇总，个人角度仅供参考。本期不设特定有奖互动话题，欢迎你在评论区分享11月新作游玩体验，可以是本文出现的，也可以是本文未提及、但你特别想推荐给派友的。我们下期再见！> ...查看全文"
  },
  {
    "id": "hn:50355504",
    "domain": "大厂 AI 动态",
    "title": "Google researchers demand freedom to tell the world what they know about AI",
    "url": "https://www.washingtonpost.com/technology/2026/11/03/google-deepmind-staff-protest-lifetime-ban-criticizing-company/",
    "source": "nsagent",
    "platform": "hackernews",
    "points": 92,
    "published_at": "2026-11-03T17:55:26+00:00",
    "summary": ""
  },
  {
    "id": "hn:50551601",
    "domain": "大厂 AI 动态",
    "title": "Google Gemini's \"Tasks\" Personal Assistant Is Now Free",
    "url": "https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/",
    "source": "hackeratrandom",
    "platform": "hackernews",
    "points": 57,
    "published_at": "2026-11-18T20:20:17+00:00",
    "summary": ""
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
    "id": "hn:50556287",
    "domain": "股票",
    "title": "Ruby2ßhell: Pre-authentication RCE on stock Rails",
    "url": "https://verialabs.com/ruby2shell/",
    "source": "jdns",
    "platform": "hackernews",
    "points": 409,
    "published_at": "2026-11-19T05:09:11+00:00",
    "summary": ""
  },
  {
    "id": "hn:50344919",
    "domain": "股票",
    "title": "The SEC Should Block Anthropic's IPO to Protect the Public",
    "url": "https://www.techpolicy.press/the-sec-should-block-anthropics-ipo-to-protect-the-public/",
    "source": "cdrnsf",
    "platform": "hackernews",
    "points": 406,
    "published_at": "2026-11-02T22:30:47+00:00",
    "summary": ""
  },
  {
    "id": "hn:50307219",
    "domain": "股票",
    "title": "Anthropic may not secure investment-grade rating after IPO, Blackstone says",
    "url": "https://www.ft.com/content/59383c7f-8d82-493f-bf01-d2e862a1018f",
    "source": "petethomas",
    "platform": "hackernews",
    "points": 327,
    "published_at": "2026-10-30T17:27:25+00:00",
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
    "id": "hn:50337454",
    "domain": "股票",
    "title": "Jobless tech workers are being left out of San Francisco's AI boom",
    "url": "https://www.bloomberg.com/news/features/2026-09-17/san-francisco-s-ai-wealth-boom-skirts-engineers-as-openai-anthropic-ipos-near",
    "source": "mancerayder",
    "platform": "hackernews",
    "points": 188,
    "published_at": "2026-11-02T14:40:05+00:00",
    "summary": ""
  },
  {
    "id": "hn:50583254",
    "domain": "股票",
    "title": "Nasdaq erases all 2026 gains",
    "url": "https://www.cnbc.com/2026/11/19/stock-market-today-live-updates.html",
    "source": "mv4",
    "platform": "hackernews",
    "points": 134,
    "published_at": "2026-11-20T22:29:06+00:00",
    "summary": ""
  },
  {
    "id": "hn:50510005",
    "domain": "股票",
    "title": "Do House members' stock trades beat the market? A test of 8,900 trades",
    "url": "https://arkanumdata.com/research/house-trades",
    "source": "Bluestein",
    "platform": "hackernews",
    "points": 129,
    "published_at": "2026-11-15T19:46:02+00:00",
    "summary": ""
  },
  {
    "id": "hn:50311311",
    "domain": "股票",
    "title": "Anthropic to receive high 'junk' rating from credit agencies following IPO",
    "url": "https://techcrunch.com/2026/10/30/anthropic-expected-to-receive-high-junk-rating-from-credit-agencies-following-ipo-report-says/",
    "source": "jnord",
    "platform": "hackernews",
    "points": 104,
    "published_at": "2026-10-30T23:08:12+00:00",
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
    "id": "hn:50386597",
    "domain": "股票",
    "title": "Major Investors Are Skeptical Anthropic IPO Can Achieve $1.5T Valuation",
    "url": "https://www.wsj.com/finance/major-investors-are-skeptical-anthropic-ipo-can-achieve-1-5-trillion-valuation-ca965d8b’",
    "source": "JumpCrisscross",
    "platform": "hackernews",
    "points": 91,
    "published_at": "2026-11-06T00:31:11+00:00",
    "summary": ""
  },
  {
    "id": "hn:50350560",
    "domain": "股票",
    "title": "Anthropic IPO filing: $1.7B quarterly payroll, about $107K per employee monthly",
    "url": "https://www.techspot.com/news/114428-anthropic-ipo-filing-reveals-17-billion-quarterly-personnel.html",
    "source": "entryleveljobsc",
    "platform": "hackernews",
    "points": 84,
    "published_at": "2026-11-03T11:16:07+00:00",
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
    "id": "hn:50342424",
    "domain": "股票",
    "title": "Anthropic reveals $900B AI spending commitments ahead of IPO",
    "url": "https://www.ft.com/content/4d91dbab-6fe4-45ab-beee-d77e091cb37f",
    "source": "zomtorg",
    "platform": "hackernews",
    "points": 74,
    "published_at": "2026-11-02T19:36:37+00:00",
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
    "id": "hn:50581060",
    "domain": "股票",
    "title": "Army delays detonating \"catastrophically hazardous\" lead azide amid fear, anger",
    "url": "https://arstechnica.com/science/2026/11/outrage-questions-swirl-as-army-delays-blowing-up-stockpile-of-toxic-lead-azide/",
    "source": "Bender",
    "platform": "hackernews",
    "points": 34,
    "published_at": "2026-11-20T20:01:48+00:00",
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
    "id": "hn:50351712",
    "domain": "股票",
    "title": "Anthropic's IPO Filing Warns It May Be 'Imminently' Close to RSI",
    "url": "https://epyhia.com/anthropic-s-ipo-filing-warns-it-may-be-imminently-close-to-recursive",
    "source": "arbuge",
    "platform": "hackernews",
    "points": 35,
    "published_at": "2026-11-03T13:26:43+00:00",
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
    "id": "hn:50385642",
    "domain": "股票",
    "title": "Michael Burry says Anthropic is 'betting its existence' on optimism",
    "url": "https://www.businessinsider.com/michael-burry-anthropic-ipo-outlook-ant-big-short-2026-11",
    "source": "mgh2",
    "platform": "hackernews",
    "points": 18,
    "published_at": "2026-11-05T22:49:47+00:00",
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
    "id": "rss:https://www.netinterest.co/p/options-for-everyone",
    "domain": "股票",
    "title": "Options for Everyone",
    "url": "https://www.netinterest.co/p/options-for-everyone",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-07-10T15:06:18+00:00",
    "summary": "How the National Stock Exchange of India built the world&#8217;s busiest equity derivatives market"
  },
  {
    "id": "rss:https://www.netinterest.co/p/stretch-marks",
    "domain": "股票",
    "title": "Stretch Marks",
    "url": "https://www.netinterest.co/p/stretch-marks",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2026-07-03T16:38:39+00:00",
    "summary": "A Case Study in Financial Engineering"
  },
  {
    "id": "hn:50532613",
    "domain": "金融",
    "title": "Brazil's tax authority open-sources its tax calculator on GitHub under MIT",
    "url": "https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2026/novembro/receita-federal-publica-primeiro-codigo-fonte-aberto-no-github-e-amplia-transparencia-da-reforma-tributaria",
    "source": "dvaplima",
    "platform": "hackernews",
    "points": 790,
    "published_at": "2026-11-17T15:22:57+00:00",
    "summary": ""
  },
  {
    "id": "hn:50385870",
    "domain": "金融",
    "title": "Cuban: Facebook knowingly runs AI deepfake scam ads; docs say $16B fraud revenue",
    "url": "https://finance.yahoo.com/technology/ai/articles/mark-cuban-says-facebook-knowingly-213000020.html",
    "source": "randycupertino",
    "platform": "hackernews",
    "points": 525,
    "published_at": "2026-11-05T23:09:57+00:00",
    "summary": ""
  },
  {
    "id": "hn:50305573",
    "domain": "金融",
    "title": "The federated code forge",
    "url": "https://tangled.org/blog/forge/",
    "source": "zlliang",
    "platform": "hackernews",
    "points": 333,
    "published_at": "2026-10-30T15:44:29+00:00",
    "summary": ""
  },
  {
    "id": "hn:50346153",
    "domain": "金融",
    "title": "Intel stock collapse worsens as $3.5T chip rout spreads",
    "url": "https://finance.yahoo.com/markets/article/the-intel-stock-collapse-is-getting-worse--and-the-37-trillion-chip-rout-is-spreading-212154947.html",
    "source": "entryleveljobsc",
    "platform": "hackernews",
    "points": 237,
    "published_at": "2026-11-03T00:08:53+00:00",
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
    "id": "hn:50342284",
    "domain": "金融",
    "title": "Oracle files to sell $20B in new stock, bonds to finance AI buildout",
    "url": "https://www.cnbc.com/2026/11/02/oracle-files-to-sell-20-billion-in-new-stock-bonds-to-finance-ai-buildout.html",
    "source": "smartmic",
    "platform": "hackernews",
    "points": 200,
    "published_at": "2026-11-02T19:27:37+00:00",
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
    "id": "hn:50683882",
    "domain": "金融",
    "title": "Aschenbrenner's Situational Awareness Tells Investors It Lost 65% in 3rd Quarter",
    "url": "https://www.wsj.com/finance/investing/aschenbrenners-situational-awareness-tells-investors-it-lost-65-in-third-quarter-de8e9797",
    "source": "vismit2000",
    "platform": "hackernews",
    "points": 67,
    "published_at": "2026-11-29T00:57:07+00:00",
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
    "id": "hn:50594937",
    "domain": "金融",
    "title": "Tesla launches FSD v15, targets its biggest weaknesses, from signs to potholes",
    "url": "https://electrek.co/2026/11/21/tesla-fsd-v15-rollout-25x-safety-reality-view/",
    "source": "m348e912",
    "platform": "hackernews",
    "points": 33,
    "published_at": "2026-11-22T00:14:05+00:00",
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
    "id": "hn:50352405",
    "domain": "金融",
    "title": "US Hedge Funds Just Sold Every AI Stock They Bought Since 2025",
    "url": "https://finance.yahoo.com/markets/stocks/articles/us-hedge-funds-just-sold-113114644.html",
    "source": "robin_reala",
    "platform": "hackernews",
    "points": 39,
    "published_at": "2026-11-03T14:27:03+00:00",
    "summary": ""
  },
  {
    "id": "hn:50528073",
    "domain": "金融",
    "title": "Elderly people are buying Teslas for the 'full self-driving.' This is a problem",
    "url": "https://www.fastcompany.com/91641371/elderly-people-are-buying-tesla-for-full-self-driving-this-is-a-problem",
    "source": "watermelon0",
    "platform": "hackernews",
    "points": 18,
    "published_at": "2026-11-17T06:20:11+00:00",
    "summary": ""
  },
  {
    "id": "hn:50372038",
    "domain": "金融",
    "title": "Harmony: Chat like Discord. Federated like email",
    "url": "https://mony.lol/",
    "source": "FinalDestiny",
    "platform": "hackernews",
    "points": 37,
    "published_at": "2026-11-04T21:49:40+00:00",
    "summary": ""
  },
  {
    "id": "hn:50328462",
    "domain": "金融",
    "title": "US Jobs Pickup May Keep Fed on Track to Hike Rates Again",
    "url": "https://www.bloomberg.com/news/articles/2026-10-31/us-jobs-pickup-may-keep-fed-on-track-to-hike-rates-again",
    "source": "frank_clover",
    "platform": "hackernews",
    "points": 36,
    "published_at": "2026-11-01T18:51:29+00:00",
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
    "id": "hn:50384382",
    "domain": "金融",
    "title": "Chip stocks get slaughtered as Wall Street in worst post-midterm day since 1896",
    "url": "https://finance.yahoo.com/markets/article/chip-stocks-get-slaughtered-as-wall-street-heads-for-its-worst-post-midterm-day-since-1896-163413900.html",
    "source": "novaRom",
    "platform": "hackernews",
    "points": 32,
    "published_at": "2026-11-05T20:58:36+00:00",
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
    "points": 481,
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
    "id": "hn:50534044",
    "domain": "电子信息与芯片",
    "title": "Jensen Huang says he’s open to returning in first statement since resignation",
    "url": "https://www.cnbc.com/2026/11/17/nvidia-jensen-huang-statement.html",
    "source": "theanonymousone",
    "platform": "hackernews",
    "points": 100,
    "published_at": "2026-11-17T16:40:38+00:00",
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
    "points": 29,
    "published_at": "2026-11-23T20:33:07+00:00",
    "summary": ""
  },
  {
    "id": "hn:50527905",
    "domain": "电子信息与芯片",
    "title": "Tech leaders are convinced that Jensen Huang's exit was a plot against him",
    "url": "https://www.theverge.com/tech/1035027/tech-leaders-nvidia-jensen-huang-theories",
    "source": "madihaa",
    "platform": "hackernews",
    "points": 47,
    "published_at": "2026-11-17T05:50:41+00:00",
    "summary": ""
  },
  {
    "id": "hn:50573972",
    "domain": "电子信息与芯片",
    "title": "Threats, Insults, Settlements: How Jensen Huang Made Humiliation Routine",
    "url": "https://www.nytimes.com/2026/11/20/technology/jensen-huang-nvidia-culture.html",
    "source": "cainxinth",
    "platform": "hackernews",
    "points": 40,
    "published_at": "2026-11-20T12:49:23+00:00",
    "summary": ""
  }
]
```
