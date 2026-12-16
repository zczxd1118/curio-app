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

- 今日日期：`2026-12-16`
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
  "date": "2026-12-16",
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
    "id": "bvid:BV1rv7A6oEeP",
    "domain": "AI",
    "title": "2026版LangChain教程，langchain快速入门， Agent智能体rag项目实战",
    "url": "http://www.bilibili.com/video/av116792827579053",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 3094310,
    "published_at": "2026-06-23T02:00:00+00:00",
    "summary": "【课程简介】LangChain学习一套通，从入门到三大综合项目实战"
  },
  {
    "id": "bvid:BV1KjoxBoEQJ",
    "domain": "AI",
    "title": "8分钟搞定！Claude Code 保姆级安装+原理+真实用法（国内直连）",
    "url": "http://www.bilibili.com/video/av116447535765612",
    "source": "人工大黑",
    "platform": "bilibili",
    "points": 2223117,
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
    "points": 1749307,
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
    "points": 1555027,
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
    "points": 1549639,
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
    "points": 1354715,
    "published_at": "2026-01-25T08:55:20+00:00",
    "summary": "时间戳如下，方便大家跳转观看：\n \n第一部分：环境搭建与基础交互\n- 01:09 安装 Claude Code\n- 01:43 登录与授权\n- 02:55 第一个实战问题\n- 03:12 三种模式详解 (默认/自动/规划)\n \n第二部分：复杂任务处理与终端控制\n- 06:00 执行终端命令 (Bash)\n- 06:49 使用规划模式 (Plan Mode)\n- 11:06 跳过所有权限检测 (da"
  },
  {
    "id": "bvid:BV1cq5q6CEu3",
    "domain": "AI",
    "title": "从夯到拉，锐评 32 个 AI 编程工具！",
    "url": "http://www.bilibili.com/video/av116578532200786",
    "source": "程序员鱼皮",
    "platform": "bilibili",
    "points": 777126,
    "published_at": "2026-05-15T12:35:03+00:00",
    "summary": "一口气带你认识 Cursor、Claude Code、Codex、GitHub Copilot、Windsurf、Trae、Kiro、Qoder、CodeBuddy 等 32 个主流的 AI 编程工具的实测表现，帮你快速找到最适合自己的。\n编程学习教程+实战项目+简历模板：codefather.cn\n开源 AI 编程教程：github.com/liyupi/ai-guide\n视频涵盖 Cursor"
  },
  {
    "id": "bvid:BV1vF1Mz5EEz",
    "domain": "AI",
    "title": "vibe coding焚诀",
    "url": "http://www.bilibili.com/video/av117693243989737",
    "source": "程序员牛牛学长",
    "platform": "bilibili",
    "points": 680444,
    "published_at": "2026-12-02T10:55:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1aDMezREUj",
    "domain": "AI",
    "title": "Cursor使用教程，2小时玩转cursor，cursor无限续杯",
    "url": "http://www.bilibili.com/video/av114691716154833",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 599477,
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
    "points": 530613,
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
    "points": 514295,
    "published_at": "2026-07-08T03:10:00+00:00",
    "summary": "安装包+全部配套课程源码+学习资料\n\n领取方式：关注 + 私信【让我看看】！"
  },
  {
    "id": "bvid:BV1EzJf6JE9U",
    "domain": "AI",
    "title": "如何长期稳定使用Claude订阅，原理+实操教学",
    "url": "http://www.bilibili.com/video/av117471482740844",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 475889,
    "published_at": "2026-10-20T05:06:49+00:00",
    "summary": "完整版：https://youtu.be/8lNWd7PvvCU"
  },
  {
    "id": "bvid:BV1qJs16WEJj",
    "domain": "AI",
    "title": "今天体验的人生副本是:沉迷vibe coding走火入魔的AI嘉豪",
    "url": "http://www.bilibili.com/video/av117635899524333",
    "source": "vibe睦头人",
    "platform": "bilibili",
    "points": 465605,
    "published_at": "2026-11-18T06:01:48+00:00",
    "summary": "ai生成，仅供娱乐，如有雷同，纯属巧合（（"
  },
  {
    "id": "bvid:BV154426xEha",
    "domain": "AI",
    "title": "我的 AI 编程全流程：如何使用 AI 稳定交付一个高质量的产品",
    "url": "http://www.bilibili.com/video/av117178586240848",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 450935,
    "published_at": "2026-08-29T11:38:24+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV13YRjBTEPb",
    "domain": "AI",
    "title": "Hermes Agent零基础、保姆级教程，小白也能轻松玩转",
    "url": "http://www.bilibili.com/video/av116503638706867",
    "source": "iwenwiki",
    "platform": "bilibili",
    "points": 446377,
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
    "points": 441232,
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
    "points": 395742,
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
    "points": 373159,
    "published_at": "2026-11-11T08:49:26+00:00",
    "summary": "Model: Fable5.2 Medium Total use: 30M tokens"
  },
  {
    "id": "bvid:BV1vG8QzcE5X",
    "domain": "AI",
    "title": "Claude使用指南，claude code零基础教程，claude code安装配置到实战",
    "url": "http://www.bilibili.com/video/av114933744272468",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 359994,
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
    "points": 344650,
    "published_at": "2025-04-15T00:59:13+00:00",
    "summary": "MCP终极指南 - 带你深入掌握MCP（基础篇）\n\n时间轴：\n01:05 MCP简要介绍\n02:47 安装 MCP Host（Cline）\n03:15 配置 Cline 用的 API Key\n06:01 第一个 MCP 问题\n06:31 概念解释：MCP Server 和 Tool\n09:13 配置 MCP Server\n14:19 使用 MCP Server\n15:24 MCP 交互流程详解\n1"
  },
  {
    "id": "bvid:BV1RdLm6PEFF",
    "domain": "AI",
    "title": "ClaudeCode桌面版 = 中文汉化 + 免登录 + 接入DeekSeek + 安装自己的Skill",
    "url": "http://www.bilibili.com/video/av116606717919919",
    "source": "iwenwiki",
    "platform": "bilibili",
    "points": 300431,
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
    "points": 252495,
    "published_at": "2026-06-02T05:57:01+00:00",
    "summary": "【2026最新版】这绝对是B站讲的最好的Cursor全流程实战教程， 全程干货无废话，学完即就业！\n视频教程 附 所需源码 文档 软件"
  },
  {
    "id": "bvid:BV1KmkSzkEVQ",
    "domain": "AI",
    "title": "普通人做产品赚钱完整教程【置顶评论送token福利】",
    "url": "http://www.bilibili.com/video/av117743961507423",
    "source": "数字游牧人",
    "platform": "bilibili",
    "points": 229285,
    "published_at": "2026-12-07T09:00:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV15XDfBSE2t",
    "domain": "AI",
    "title": "ClaudeCode平替:OpenCode详细使用教程看这一个就够了（内含超详细安装文档+软件安装包）",
    "url": "http://www.bilibili.com/video/av116379604881806",
    "source": "鹏哥C语言",
    "platform": "bilibili",
    "points": 226474,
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
    "points": 189106,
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
    "points": 167474,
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
    "points": 162879,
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
    "points": 152095,
    "published_at": "2025-02-27T03:19:03+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1woHQ6kEtv",
    "domain": "AI",
    "title": "【2026最新版】Workbuddy财务自动化办公实战教程，搭建数字员工，能够秒做账、报税、报销、出报表、做财务分析、编制预算、处理合并报表",
    "url": "http://www.bilibili.com/video/av117404038466491",
    "source": "Max极客菌",
    "platform": "bilibili",
    "points": 129018,
    "published_at": "2026-10-08T07:22:21+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1dpdZYBE9q",
    "domain": "AI",
    "title": "零代码让AI秒接海量MCP工具！最适合小白的MCP集合平台",
    "url": "http://www.bilibili.com/video/av114340703243255",
    "source": "AI研究室-帆哥",
    "platform": "bilibili",
    "points": 103592,
    "published_at": "2025-04-15T11:00:00+00:00",
    "summary": "最近MCP太火了，阿里直接跟进把MCP整合到百炼平台里面了，做了一个MCP的“应用商店”。\n之前不管是在cursor还是Claude上还是需要配置一下MCP服务器，现在在百炼上就可以直接无脑添加MCP工具，非常方便。\n而且因为在平台上一体化，和大模型可以打包配置，让后端的运维部署变得更轻松。\n这个视频教你怎么用阿里云百炼的MCP工具创建一个agent应用。"
  },
  {
    "id": "bvid:BV1uEK96HEWQ",
    "domain": "AI",
    "title": "claude code最舒适的图形化软件？给你codex一般的体验感",
    "url": "http://www.bilibili.com/video/av116834065976655",
    "source": "树雨自莺莺",
    "platform": "bilibili",
    "points": 96673,
    "published_at": "2026-06-29T15:21:05+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1QuZAY2EW1",
    "domain": "AI",
    "title": "10 分钟！零基础彻底学会 Cursor AI 编程 | Cursor AI 编程｜Cursor 进阶技巧 | Cursor 开发小程序 | 小白 AI 编程",
    "url": "http://www.bilibili.com/video/av114246079809849",
    "source": "Geek4Fun",
    "platform": "bilibili",
    "points": 94506,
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
    "points": 90366,
    "published_at": "2026-10-02T09:25:00+00:00",
    "summary": "本套教程专门为零基础学员而制，全程干货无废话，喜欢的小伙伴记得点赞三连喔 ~"
  },
  {
    "id": "bvid:BV1LjC7BmE8H",
    "domain": "AI",
    "title": "硅谷爆火AI神器Cursor教程！从入门到实战，轻松做图表、写文档、搞开发、自动化全能办公！",
    "url": "http://www.bilibili.com/video/av115536717484104",
    "source": "韩顺平",
    "platform": "bilibili",
    "points": 90218,
    "published_at": "2025-11-12T12:31:09+00:00",
    "summary": "《Cursor快速入门到实战》带你全面掌握Cursor！从安装配置到Chat对话、规则、提示词模板，再到数据可视化、文档生成、游戏开发、智能助手、Figma联动实战，全流程提升AI编程与办公效率，轻松打造高效智能开发环境。"
  },
  {
    "id": "bvid:BV1XnuGzfEp7",
    "domain": "AI",
    "title": "让你手中的AI好用10倍！5个好玩实用的MCP推荐，让你不只会用AI搜索",
    "url": "http://www.bilibili.com/video/av114835262018810",
    "source": "田同学Tino",
    "platform": "bilibili",
    "points": 79320,
    "published_at": "2025-07-12T04:00:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1CV1szzEV4",
    "domain": "AI",
    "title": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！",
    "url": "http://www.bilibili.com/video/av117686885424495",
    "source": "Agent全栈开发-",
    "platform": "bilibili",
    "points": 63807,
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
    "points": 57579,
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
    "points": 56434,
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
    "points": 51258,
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
    "points": 49717,
    "published_at": "2026-08-15T16:01:38+00:00",
    "summary": "这期用同一个 DeepSeek Pro 0813 模型，分别在 Claude Code 和 DeepSeek Harness 里完成同样的任务，对比工具链对最终效果的影响。\n实测内容包括：\nFPS 游戏 Demo、灯塔预警沙盘、手枪组装动画、显示器组装动画，以及 DeepSeek Harness 的插件化源码流程。\n整体看下来，模型本身当然重要，但 Harness 在插件化、流程记录、缓存命中和任"
  },
  {
    "id": "bvid:BV1TsUgz2ER4",
    "domain": "AI",
    "title": "【合订本】xQc最癫狂的Vibe Coding名场面合集",
    "url": "http://www.bilibili.com/video/av117791994680699",
    "source": "沄昼",
    "platform": "bilibili",
    "points": 47921,
    "published_at": "2026-12-15T19:48:02+00:00",
    "summary": "原视频链接：https://youtu.be/cDvkGrQkSs4?si=tkUQ_cIREocatfAe\n个人渣翻，xqcL\n点点关注秋梨膏"
  },
  {
    "id": "bvid:BV1mZ8F6tE8q",
    "domain": "AI",
    "title": "本地大模型保姆级教程｜安装、概念、接入Agent，你自己的AI",
    "url": "http://www.bilibili.com/video/av117126056643965",
    "source": "老陈爱刷机",
    "platform": "bilibili",
    "points": 47466,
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
    "points": 44927,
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
    "points": 37233,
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
    "points": 32367,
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
    "points": 30075,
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
    "points": 29108,
    "published_at": "2025-01-25T09:40:12+00:00",
    "summary": "今天第19课分享如何用Cursor开发安卓APP。\n.\n开发安卓APP和开发iOS APP在整体流程上其实差不多，区别主要在于技术栈、开发工具，以及上架应用商店所需材料的不同，所以这期视频更多放在两者的差别上，共同点没有赘述太多。"
  },
  {
    "id": "bvid:BV1B97868EZK",
    "domain": "AI",
    "title": "Claude Code全流程开发实战丨MCP实战、Skills+Agent多工具协作、AI编程、自动化工作流、私有化部署、转行AI岗",
    "url": "http://www.bilibili.com/video/av116810192131401",
    "source": "博学谷",
    "platform": "bilibili",
    "points": 28957,
    "published_at": "2026-06-25T10:11:09+00:00",
    "summary": "视频配套资源领取方式戳：https://www.bilibili.com/opus/1217780115004456969\n或关注【博学谷】公综号回复关键词领取：260625\n学完本课程，你将能够独立完成AI Agent 研发与落地：深度掌握 Claude Code 辅助编程、Skill 技能包编排与 MCP 协议集成打通私有系统连接的“桥梁”，并能学会私有化部署。最终凭借“AI Coding 重"
  },
  {
    "id": "bvid:BV1VqHM6iEXn",
    "domain": "AI",
    "title": "从零实现自己的agent第十一期：多agent协作",
    "url": "http://www.bilibili.com/video/av117496514418485",
    "source": "小单说AI",
    "platform": "bilibili",
    "points": 27942,
    "published_at": "2026-10-25T02:00:00+00:00",
    "summary": "源码地址放这里了：\n📦 教学仓库：https:// github.com/TheSyart/claude-agent-examples\n⚔️ 实战项目：https://github.com/TheSyart/emperor-agent\n我会持续更新 Agent 教学与实战内容。\n觉得有用的话，帮忙点个 Star ⭐\n谢谢大家支持。"
  },
  {
    "id": "bvid:BV1LZkCzrEJ8",
    "domain": "AI",
    "title": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av117722285409308",
    "source": "AIAgent开发",
    "platform": "bilibili",
    "points": 27646,
    "published_at": "2026-12-03T12:08:33+00:00",
    "summary": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！！"
  },
  {
    "id": "hn:50787332",
    "domain": "AI 算力 / 半导体",
    "title": "Lutnick Meddled in Nvidia Probes So Much That His Deputies Went to FBI",
    "url": "https://newrepublic.com/post/218584/lutnick-intefered-nvidia-probes-deputies-fbi",
    "source": "cdrnsf",
    "platform": "hackernews",
    "points": 768,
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
    "id": "hn:50913795",
    "domain": "AI 算力 / 半导体",
    "title": "Governor Abbott Announces $22B TSMC Expansion in Texas",
    "url": "https://gov.texas.gov/news/post/governor-abbott-announces-tsmc-expansion-in-brazos-county",
    "source": "osnium123",
    "platform": "hackernews",
    "points": 13,
    "published_at": "2026-12-16T01:59:48+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.eetimes.com/sgs-wins-top-security-platform-award/",
    "domain": "AI 算力 / 半导体",
    "title": "SGS Wins Top Security Platform Award",
    "url": "https://www.eetimes.com/sgs-wins-top-security-platform-award/",
    "source": "EE Times Taiwan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T10:04:59+00:00",
    "summary": "SGS combines global cybersecurity resources with local testing expertise to help Taiwanese companies meet evolving international product security requirements. The post SGS Wins Top Security Platform "
  },
  {
    "id": "rss:https://www.eetimes.com/dutch-photonic-memory-startup-raises-pre-seed/",
    "domain": "AI 算力 / 半导体",
    "title": "Dutch Photonic Memory Startup Raises Pre-Seed",
    "url": "https://www.eetimes.com/dutch-photonic-memory-startup-raises-pre-seed/",
    "source": "Sally Ward-Foxton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T09:00:00+00:00",
    "summary": "The potential for a photonic memory is huge, especially when combined with photonic compute platforms for AI. The post Dutch Photonic Memory Startup Raises Pre-Seed appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/where-battery-free-edge-vision-works-and-where-the-physics-fails/",
    "domain": "AI 算力 / 半导体",
    "title": "Where Battery-Free Edge Vision Works and Where the Physics Fails",
    "url": "https://www.eetimes.com/where-battery-free-edge-vision-works-and-where-the-physics-fails/",
    "source": "Joshua Wright, Founder at jMachina and Technical Advisor to Yanhe Technology",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T06:40:19+00:00",
    "summary": "Autonomy Over Streaming: Battery Maintenance-Free Edge Vision On a lab bench, photovoltaic-powered edge vision looks viable. Modern battery-powered vision nodes pair a low-power wireless MCU with a hi"
  },
  {
    "id": "rss:https://www.eetimes.com/broadcom-bets-on-a-bigger-market-for-custom-ai-chips/",
    "domain": "AI 算力 / 半导体",
    "title": "Broadcom Bets on a Bigger Market for Custom AI Chips",
    "url": "https://www.eetimes.com/broadcom-bets-on-a-bigger-market-for-custom-ai-chips/",
    "source": "Pat Brans",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T23:00:00+00:00",
    "summary": "OpenAI’s Jalapeño shows why inference could drive growth in Broadcom’s custom accelerator business. The post Broadcom Bets on a Bigger Market for Custom AI Chips appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/power-integrations-launches-railway-grade-gate-driver-for-high-voltage-igbts/",
    "domain": "AI 算力 / 半导体",
    "title": "Power Integrations Launches Railway-Grade Gate Driver for High-Voltage IGBTs",
    "url": "https://www.eetimes.com/power-integrations-launches-railway-grade-gate-driver-for-high-voltage-igbts/",
    "source": "Yashasvini Razdan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T18:17:38+00:00",
    "summary": "Power Integrations’ railway-grade 1SP0330V2M1R gate driver targets 4.5/6.5-kV IGBTs with plug-and-play reliability. The post Power Integrations Launches Railway-Grade Gate Driver for High-Voltage IGBT"
  },
  {
    "id": "rss:https://www.eetimes.com/research-on-the-huaqiangbei-shanzhai-knockoff-mobile-phone/",
    "domain": "AI 算力 / 半导体",
    "title": "Research on the “Huaqiangbei Shanzhai (knockoff) Mobile Phone”",
    "url": "https://www.eetimes.com/research-on-the-huaqiangbei-shanzhai-knockoff-mobile-phone/",
    "source": "Smith Song",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T14:28:33+00:00",
    "summary": "A study of Huaqiangbei’s shanzhai mobile phone industry, tracing its origins, business ecosystem, global reach and impact on China’s electronics sector. The post Research on the &#8220;Huaqiangbei Sha"
  },
  {
    "id": "rss:https://www.eetimes.com/designing-whats-next-breaking-down-silos-for-the-future-of-3d-ic/",
    "domain": "AI 算力 / 半导体",
    "title": "Designing What’s Next: Breaking Down Silos for the Future of 3D IC",
    "url": "https://www.eetimes.com/designing-whats-next-breaking-down-silos-for-the-future-of-3d-ic/",
    "source": "Siemens",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T14:18:52+00:00",
    "summary": "Join this webinar as our expert explores how 3D IC design is evolving toward a more connected, system-level approach. The post Designing What’s Next: Breaking Down Silos for the Future of 3D IC appear"
  },
  {
    "id": "rss:https://www.eetimes.com/the-24-month-vehicle-rethinking-automotive-development/",
    "domain": "AI 算力 / 半导体",
    "title": "The 24-Month Vehicle: Rethinking Automotive Development",
    "url": "https://www.eetimes.com/the-24-month-vehicle-rethinking-automotive-development/",
    "source": "Hanno Wolff, Executive Director - Head of Business Development Automotive, Synopsys",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T14:00:00+00:00",
    "summary": "Discover why automakers are rethinking vehicle development and how virtual-first engineering can accelerate innovation, integration, and time to market. The post The 24-Month Vehicle: Rethinking Autom"
  },
  {
    "id": "rss:https://www.eetimes.com/eu-chips-act-2-0-targets-demand-and-supply-chain-gaps/",
    "domain": "AI 算力 / 半导体",
    "title": "EU Chips Act 2.0 Targets Demand and Supply Chain Gaps",
    "url": "https://www.eetimes.com/eu-chips-act-2-0-targets-demand-and-supply-chain-gaps/",
    "source": "Pablo Valerio",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T13:24:38+00:00",
    "summary": "As AI shakes up global chip demand, Brussels seeks to address six key industrial gaps while aligning new funding with the 2028 to 2034 EU budget. The post EU Chips Act 2.0 Targets Demand and Supply Ch"
  },
  {
    "id": "rss:https://www.eetimes.com/south-hollands-quantum-ambition-give-the-science-room-to-grow/",
    "domain": "AI 算力 / 半导体",
    "title": "South Holland’s Quantum Ambition: Give the Science Room to Grow",
    "url": "https://www.eetimes.com/south-hollands-quantum-ambition-give-the-science-room-to-grow/",
    "source": "Pat Brans",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T09:39:01+00:00",
    "summary": "Talent, capital, and shared infrastructure underpin a regional effort to turn quantum research into an industry that matters to the Netherlands and Europe. The post South Holland’s Quantum Ambition: G"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/sk-hynix-eyes-up-to-usd3-1-billion-for-its-first-japanese-chip-packaging-plant-and-r-and-d-hub-memory-giant-passed-on-a-full-wafer-fab-over-tech-transfer-concerns",
    "domain": "AI 算力 / 半导体",
    "title": "SK Hynix eyes up to $3.1 billion for its first Japanese chip packaging plant and R&D hub",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/sk-hynix-eyes-up-to-usd3-1-billion-for-its-first-japanese-chip-packaging-plant-and-r-and-d-hub-memory-giant-passed-on-a-full-wafer-fab-over-tech-transfer-concerns",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T13:10:00+00:00",
    "summary": "SK hynix reportedly intends to build a back-end plant in Japan, perhaps to develop next-generation advanced memory packaging technologies."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/stormcraft-pc-releases-its-latest-aether-range-of-gaming-pcs-with-a-floating-glass-panoramic-case-intel-and-amd-variants-available-with-nvidia-or-radeon-gpus",
    "domain": "AI 算力 / 半导体",
    "title": "Stormcraft PC releases its latest Aether range of gaming PCs with a floating glass panoramic case",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/stormcraft-pc-releases-its-latest-aether-range-of-gaming-pcs-with-a-floating-glass-panoramic-case-intel-and-amd-variants-available-with-nvidia-or-radeon-gpus",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T13:09:07+00:00",
    "summary": "Stormcraft PC's latest range of Aether PCs features a panoramic floating glass case."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/jensen-huang-admits-to-more-affairs-with-foreign-women-during-intelligence-committee-hearing-embattled-ceo-will-struggle-to-survive-as-nvidia-chief-in-the-long-run-us-ambassador-says",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang admits to more affairs with foreign during Intelligence Committee hearing",
    "url": "https://www.tomshardware.com/tech-industry/policy/jensen-huang-admits-to-more-affairs-with-foreign-women-during-intelligence-committee-hearing-embattled-ceo-will-struggle-to-survive-as-nvidia-chief-in-the-long-run-us-ambassador-says",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T12:47:35+00:00",
    "summary": "These relationships highlighted the risks that Jensen Huang put on his security clearances."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/nvidia-may-not-be-restarting-rtx-3070-ti-production-after-all-new-gpus-reportedly-use-2022-silicon-from-a-stalled-chip-order",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia may not be restarting RTX 3070 Ti production after all",
    "url": "https://www.tomshardware.com/pc-components/gpus/nvidia-may-not-be-restarting-rtx-3070-ti-production-after-all-new-gpus-reportedly-use-2022-silicon-from-a-stalled-chip-order",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T12:45:00+00:00",
    "summary": "RTX 3070 Ti factory restart rumors may be false: a reputable Chinese hardware modder says incoming GPUs use silicon from a stalled order."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/tech-engineer-used-an-ai-agent-to-complete-an-entire-associates-degree-without-learning-a-single-thing-riley-walz-even-used-ai-assistance-to-dodge-one-on-one-instructor-meetings-meant-to-combat-cheating",
    "domain": "AI 算力 / 半导体",
    "title": "Tech engineer used an AI agent to complete an entire associate's degree 'without learning a single thing'",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/tech-engineer-used-an-ai-agent-to-complete-an-entire-associates-degree-without-learning-a-single-thing-riley-walz-even-used-ai-assistance-to-dodge-one-on-one-instructor-meetings-meant-to-combat-cheating",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T12:20:00+00:00",
    "summary": "Tech provocateur Riley Walz set out to find out how little work he could actually do in the pursuit of an online associate's degree and discovered that an AI agent could do virtually all of his assign"
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/modder-gets-doom-running-on-a-2014-android-touchscreen-light-switch-surprisingly-fun-project-turns-discontinued-wink-relay-into-a-wall-mounted-retro-game-machine-for-classic-shooter",
    "domain": "AI 算力 / 半导体",
    "title": "Modder gets Doom running on a 2014 Android touchscreen light switch",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/modder-gets-doom-running-on-a-2014-android-touchscreen-light-switch-surprisingly-fun-project-turns-discontinued-wink-relay-into-a-wall-mounted-retro-game-machine-for-classic-shooter",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T12:05:48+00:00",
    "summary": "A developer has ported Doom to a 2014 Android-powered touchscreen light switch, sharing the process on Reddit."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/smartphone-makers-are-melting-used-ram-off-discarded-devices-to-build-over-50-million-new-phones-in-2027-reballed-memory-surges-150-percent-to-cover-4-9-percent-of-global-shipments",
    "domain": "AI 算力 / 半导体",
    "title": "Smartphone makers are melting used RAM off discarded devices to build over 50 million new phones in 2027",
    "url": "https://www.tomshardware.com/pc-components/dram/smartphone-makers-are-melting-used-ram-off-discarded-devices-to-build-over-50-million-new-phones-in-2027-reballed-memory-surges-150-percent-to-cover-4-9-percent-of-global-shipments",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T11:55:00+00:00",
    "summary": "Some OEM manufacturers are putting used memory chips on new phones to save on costs, with more considering engaging in the practice for the first time."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/unbelievable-asus-gaming-pc-deal-ships-9950x3d-with-64gb-of-ddr5-for-usd2-799-get-usd300-off-9070xt-rig-with-2tb-ssd",
    "domain": "AI 算力 / 半导体",
    "title": "Unbelievable Asus gaming PC deal ships 9950X3D with 64GB of DDR5 for $2,799",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/unbelievable-asus-gaming-pc-deal-ships-9950x3d-with-64gb-of-ddr5-for-usd2-799-get-usd300-off-9070xt-rig-with-2tb-ssd",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T11:30:16+00:00",
    "summary": "You can currently save $300 on this powerful AMD-based Asus Republic of Gamers desktop gaming PC at B&amp;H Photo. Packed inside are the 9950X3D and RX 9070 XT, alongside 64GB of DDR5 RAM."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/sunlight-based-method-extracts-up-to-95-percent-of-gold-and-precious-metals-from-e-waste-new-method-uses-gallium-water-and-sunlight-ditches-toxic-cyanide-and-high-heat-furnaces",
    "domain": "AI 算力 / 半导体",
    "title": "Sunlight-based method extracts up to 95% of gold and precious metals from e-waste",
    "url": "https://www.tomshardware.com/tech-industry/sunlight-based-method-extracts-up-to-95-percent-of-gold-and-precious-metals-from-e-waste-new-method-uses-gallium-water-and-sunlight-ditches-toxic-cyanide-and-high-heat-furnaces",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T11:30:00+00:00",
    "summary": "University of Sydney researches have demonstrated a new way to extract precious metals from e-waste using gallium, water, and sunlight, potentially minimizing environmental impacts compared to current"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/micron-5x00-ssds-throttle-to-1-mb-s-after-65-535-hours-due-to-a-16-bit-counter-bug-continuous-debug-logging-clogs-controller-resources",
    "domain": "AI 算力 / 半导体",
    "title": "Micron 5X00 SSDs throttle to 1 MB/s after 65,535 hours due to a 16-bit counter bug",
    "url": "https://www.tomshardware.com/pc-components/ssds/micron-5x00-ssds-throttle-to-1-mb-s-after-65-535-hours-due-to-a-16-bit-counter-bug-continuous-debug-logging-clogs-controller-resources",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T11:05:00+00:00",
    "summary": "Several Micron 5X00 family SSDs are heading towards serious performance degradation if users don't upgrade the firmware, says Dell."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/save-usd251-on-this-beginner-friendly-elegoo-resin-3d-printer-down-to-usd399-39-percent-discount-on-a-fast-printing-saturn-4-ultra-16k-machine-with-a-heated-vat-and-tilt-release-tech",
    "domain": "AI 算力 / 半导体",
    "title": "Save $251 on this beginner-friendly Elegoo resin 3D printer, down to $399",
    "url": "https://www.tomshardware.com/3d-printing/save-usd251-on-this-beginner-friendly-elegoo-resin-3d-printer-down-to-usd399-39-percent-discount-on-a-fast-printing-saturn-4-ultra-16k-machine-with-a-heated-vat-and-tilt-release-tech",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T10:54:28+00:00",
    "summary": "Pick up this Elegoo Saturn 4 Ultra, one of the best resin 3D printers on the market, for only $399 right now, saving you $250.99."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/storage/cloud-backup-firm-backblaze-forced-into-buying-hefty-20tb-hdds-by-ai-fuelled-hardware-shortages-96-percent-of-its-17-320-were-20tb-or-larger-in-q3",
    "domain": "AI 算力 / 半导体",
    "title": "Cloud backup firm Backblaze forced into buying hefty 20TB+ HDDs by AI-fuelled hardware shortages",
    "url": "https://www.tomshardware.com/pc-components/storage/cloud-backup-firm-backblaze-forced-into-buying-hefty-20tb-hdds-by-ai-fuelled-hardware-shortages-96-percent-of-its-17-320-were-20tb-or-larger-in-q3",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T10:46:37+00:00",
    "summary": "Hard drive shortage hits even large customers like Backblaze — firm says it was pushed to by 20+ TB models, though it was shifting to bigger drives anyway"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/the-cxl-state-of-play-in-2026-ddr4-returns-to-servers-no-certified-switches-yet-and-memory-pooling-limited-to-one-confirmed-deployment",
    "domain": "AI 算力 / 半导体",
    "title": "The state of CXL in 2026: What’s in production, and what isn’t",
    "url": "https://www.tomshardware.com/pc-components/dram/the-cxl-state-of-play-in-2026-ddr4-returns-to-servers-no-certified-switches-yet-and-memory-pooling-limited-to-one-confirmed-deployment",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T22:11:52+00:00",
    "summary": "CXL memory expansion is in production at Meta and in preview at Microsoft, while Alibaba Cloud’s pooled memory is in limited release."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/superheat-touts-prototype-ai-server-that-creates-home-hot-water-by-generating-inference-tokens-with-two-rtx-4090s-subscribers-pay-usd799-monthly-fee-offset-by-selling-tokens-through-companys-software-platform",
    "domain": "AI 算力 / 半导体",
    "title": "Superheat touts prototype AI server that creates home hot water by generating inference tokens with two RTX 4090s",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/superheat-touts-prototype-ai-server-that-creates-home-hot-water-by-generating-inference-tokens-with-two-rtx-4090s-subscribers-pay-usd799-monthly-fee-offset-by-selling-tokens-through-companys-software-platform",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T20:03:56+00:00",
    "summary": "Superheat's I2C appliance uses waste heat generated from AI inference on two RTX 4090s to help create hot water for your home."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-agents-at-anthropic-now-outnumber-employees-8-to-1-companys-43-000-agent-workforce-finishes-multi-year-projects-in-months-and-generates-99-percent-of-internal-messages",
    "domain": "AI 算力 / 半导体",
    "title": "AI agents at Anthropic now outnumber employees 8 to 1",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-agents-at-anthropic-now-outnumber-employees-8-to-1-companys-43-000-agent-workforce-finishes-multi-year-projects-in-months-and-generates-99-percent-of-internal-messages",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T17:05:00+00:00",
    "summary": "Improvements in AI performance and a new understanding of how AI agents work in groups have greatly improved the speed and accuracy of Anthropic's internal agent workforce, which now dominates the com"
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/docking-stations-hubs/baseus-spacemate-rd1-plus-14-port-usb-c-dock-review",
    "domain": "AI 算力 / 半导体",
    "title": "Baseus Spacemate RD1 Plus 14-port USB-C dock review: Sleek design with dual HDMI ports, GbE, and a 1.5-inch status screen",
    "url": "https://www.tomshardware.com/peripherals/docking-stations-hubs/baseus-spacemate-rd1-plus-14-port-usb-c-dock-review",
    "source": "Brandon Hill",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T16:00:00+00:00",
    "summary": "The Spacemate RD1 Plus impresses with a solid design and a wealth of ports, including two HDMI ports."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/us-nuclear-weapons-lab-is-using-china-made-bambu-lab-3d-printers-ahead-of-pentagon-ban-raises-questions-about-3d-printer-maker-bambu-lab-at-los-alamos-ahead-of-pentagon-ban-dod-also-sought-75-chinese-3d-printers-in-september",
    "domain": "AI 算力 / 半导体",
    "title": "US nuclear weapons lab is using China-made Bambu Lab 3D printers ahead of Pentagon ban",
    "url": "https://www.tomshardware.com/3d-printing/us-nuclear-weapons-lab-is-using-china-made-bambu-lab-3d-printers-ahead-of-pentagon-ban-raises-questions-about-3d-printer-maker-bambu-lab-at-los-alamos-ahead-of-pentagon-ban-dod-also-sought-75-chinese-3d-printers-in-september",
    "source": "Denise Bertacchi",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T15:35:00+00:00",
    "summary": "A report from Fox News has put a spotlight on the use of Bambu Lab 3D printers inside “important research institutions” as the deadline looms for a Pentagon ban on Chinese-made tech."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/hobbyist-cracks-predicting-russian-cold-war-era-doomsday-radio-using-ai-llms-absorbed-3-759-logged-messages-and-1986-soviet-manual-but-message-meanings-remain-obscured",
    "domain": "AI 算力 / 半导体",
    "title": "Hobbyist cracks predicting Russian Cold War-era Doomsday Radio using AI",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/hobbyist-cracks-predicting-russian-cold-war-era-doomsday-radio-using-ai-llms-absorbed-3-759-logged-messages-and-1986-soviet-manual-but-message-meanings-remain-obscured",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T15:03:14+00:00",
    "summary": "A defense tech expert used AI to predict messages broadcast by mysterious Russian radio station UVB-76, also sometimes called the 'Doomsday Radio.'"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/big-tech/nvidia-decides-that-now-is-a-good-time-to-teach-us-how-to-pronounce-its-name-then-doubles-down-with-something-even-worse",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia posts ‘en-VID-ee-uh’ pronunciation lesson after brutal grillings on Capitol Hill",
    "url": "https://www.tomshardware.com/tech-industry/big-tech/nvidia-decides-that-now-is-a-good-time-to-teach-us-how-to-pronounce-its-name-then-doubles-down-with-something-even-worse",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T14:11:16+00:00",
    "summary": "Nvidia decided to settle a debate about how to pronounce not just the company name, but also a controversial product name."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/epic-games-coo-blasted-after-claiming-ai-could-build-a-gta-vi-scale-game-in-a-few-months-says-he-plans-to-hone-the-fun-of-award-winning-game-using-ai-agents-and-hardware",
    "domain": "AI 算力 / 半导体",
    "title": "Epic Games COO blasted after claiming AI could build a GTA VI-scale game in ‘a few months’",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/epic-games-coo-blasted-after-claiming-ai-could-build-a-gta-vi-scale-game-in-a-few-months-says-he-plans-to-hone-the-fun-of-award-winning-game-using-ai-agents-and-hardware",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T13:54:37+00:00",
    "summary": "Daniel Vogel says that OpenAI's Astra 6.3 is powerful enough to outpace Rockstar and build a game at the scale of GTA VI in just a few months."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/googles-antigravity-ai-tool-patched-after-it-was-caught-writing-287gb-to-an-ssd-in-3-5-hours-ate-20-percent-of-a-drives-lifespan-excessive-writes-and-rewrites-attributed-to-background-task-tracking",
    "domain": "AI 算力 / 半导体",
    "title": "Google’s Antigravity AI tool patched after it was caught writing 287GB to an SSD in 3.5 hours, ate 20% of a drive's lifespan",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/googles-antigravity-ai-tool-patched-after-it-was-caught-writing-287gb-to-an-ssd-in-3-5-hours-ate-20-percent-of-a-drives-lifespan-excessive-writes-and-rewrites-attributed-to-background-task-tracking",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T13:26:52+00:00",
    "summary": "Developers found that Google Antigravity can place extreme wear on SSDs during long background tasks on Windows, Linux, and macOS. Google's latest updates to the Antigravity CLI and desktop app attemp"
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/this-retro-games-thea1200-ships-in-nostalgic-chassis-with-25-games-usd189-commodore-amiga-emulator-is-available-now",
    "domain": "AI 算力 / 半导体",
    "title": "This Retro Games TheA1200 ships in nostalgic chassis with 25 games",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/this-retro-games-thea1200-ships-in-nostalgic-chassis-with-25-games-usd189-commodore-amiga-emulator-is-available-now",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T13:15:41+00:00",
    "summary": "Relive the nostalgia of the Amiga with the A1200 from Retro Games Ltd. Available from today."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/rapidus-bets-on-nvidia-powered-digital-twins-to-accelerate-production-amid-2nm-production-delays-virtual-fab-simulations-compress-development-cycles-before-volume-production-begins",
    "domain": "AI 算力 / 半导体",
    "title": "Rapidus bets on Nvidia-powered digital twins to accelerate production amid 2nm production delays",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/rapidus-bets-on-nvidia-powered-digital-twins-to-accelerate-production-amid-2nm-production-delays-virtual-fab-simulations-compress-development-cycles-before-volume-production-begins",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T13:00:00+00:00",
    "summary": "Rapidus enlists Nvidia's Omniverse to accelerate chip production as its 2nm challenges reportedly call it to delay mass production of sophisticated processors."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/windows/microsoft-removes-1980s-era-legacy-bios-support-in-windows-11-27h2-moving-to-uefi-only-to-support-modern-boot-protections",
    "domain": "AI 算力 / 半导体",
    "title": "Microsoft removes 1980's-era legacy BIOS support in Windows 11 27H2",
    "url": "https://www.tomshardware.com/software/windows/microsoft-removes-1980s-era-legacy-bios-support-in-windows-11-27h2-moving-to-uefi-only-to-support-modern-boot-protections",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T12:47:38+00:00",
    "summary": "Microsoft has announced that it is removing legacy BIOS boot support from future versions of Windows."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/windows/microsoft-rewrites-xbox-pc-app-in-rust-cutting-start-up-time-to-1-7-seconds-and-ram-usage-by-up-to-70-percent-experimental-preview-build-now-live-for-xbox-insiders-to-begin-testing",
    "domain": "AI 算力 / 半导体",
    "title": "Microsoft rewrites Xbox PC app in Rust, cutting start-up time to 1.7 seconds and RAM usage by up to 70%",
    "url": "https://www.tomshardware.com/software/windows/microsoft-rewrites-xbox-pc-app-in-rust-cutting-start-up-time-to-1-7-seconds-and-ram-usage-by-up-to-70-percent-experimental-preview-build-now-live-for-xbox-insiders-to-begin-testing",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T12:14:42+00:00",
    "summary": "A new version of the Xbox app for PC, released to Xbox Insider testers, has been rewritten in Rust to reportedly improve memory usage by up to 70%."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/nvidia-suspends-china-shipments-of-ai-chips-permitted-under-us-export-rules-cancels-planned-rtx-pro-5500-servers-move-comes-amid-heightened-scrutiny-on-firms-china-business",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia suspends China shipments of AI chips permitted under US export rules, cancels planned RTX Pro 5500 servers",
    "url": "https://www.tomshardware.com/tech-industry/policy/nvidia-suspends-china-shipments-of-ai-chips-permitted-under-us-export-rules-cancels-planned-rtx-pro-5500-servers-move-comes-amid-heightened-scrutiny-on-firms-china-business",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T11:55:26+00:00",
    "summary": "Shipments of L20, RTX Pro 5000, and the RTX Pro 6000D to China were quietly halted with no announcement from the company, while it also told clients that it was canceling its planned RTX Pro 5500 serv"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/samsung-reportedly-fast-tracks-48gb-hbm4e-to-march-2027-second-straight-head-start-over-sk-hynix-despite-nvidias-reported-rubin-ultra-cuts",
    "domain": "AI 算力 / 半导体",
    "title": "Samsung reportedly fast-tracks 48GB HBM4E to March 2027",
    "url": "https://www.tomshardware.com/pc-components/dram/samsung-reportedly-fast-tracks-48gb-hbm4e-to-march-2027-second-straight-head-start-over-sk-hynix-despite-nvidias-reported-rubin-ultra-cuts",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T11:35:00+00:00",
    "summary": "Samsung has reportedly moved HBM4E mass production up to March 2027, about three months earlier than it planned."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/elgatos-stream-deck-xl-is-a-great-holiday-gift-with-usd50-off-this-32-key-lcd-macro-pad-is-now-only-usd199",
    "domain": "AI 算力 / 半导体",
    "title": "Elgato's Stream Deck XL is a great holiday gift with $50 off",
    "url": "https://www.tomshardware.com/peripherals/elgatos-stream-deck-xl-is-a-great-holiday-gift-with-usd50-off-this-32-key-lcd-macro-pad-is-now-only-usd199",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T11:19:00+00:00",
    "summary": "Elgato's Stream Deck is enjoying a $50 discount at B&amp;H Photo. Pick up the Stream Deck XL for the holidays for only $199."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/deepseek-trained-its-newest-v4-1-flash-on-huaweis-ascend-950dt-alongside-nvidia-gpus-in-its-own-tests-the-model-now-writes-ascend-kernels-that-run-about-3-57x-faster-than-its-predecessor",
    "domain": "AI 算力 / 半导体",
    "title": "China's DeepSeek trained its newest AI on Huawei’s Ascend 950DT alongside Nvidia GPUs",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/deepseek-trained-its-newest-v4-1-flash-on-huaweis-ascend-950dt-alongside-nvidia-gpus-in-its-own-tests-the-model-now-writes-ascend-kernels-that-run-about-3-57x-faster-than-its-predecessor",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T11:05:00+00:00",
    "summary": "DeepSeek says V4.1-Flash-1214 was jointly trained on Nvidia and Huawei Ascend 950DT GPUs and adds computer use at the same price."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/save-almost-usd400-on-this-1440p-gaming-pc-with-an-rtx-5060-ti-16gb-and-32gb-ddr5-liquid-cooled-abs-machine-ships-with-an-exclusive-intel-cpu-and-a-1tb-ssd-for-usd1-804",
    "domain": "AI 算力 / 半导体",
    "title": "Save almost $400 on this 1440p gaming PC with an RTX 5060 Ti 16GB and 32GB DDR5",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/save-almost-usd400-on-this-1440p-gaming-pc-with-an-rtx-5060-ti-16gb-and-32gb-ddr5-liquid-cooled-abs-machine-ships-with-an-exclusive-intel-cpu-and-a-1tb-ssd-for-usd1-804",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T10:53:03+00:00",
    "summary": "You can save $395 on this ABS gaming PC with a 20-core Intel CPU, an Nvidia GeForce RTX 5060 Ti 16GB, a 1TB SSD, and 32GB of DDR5 RAM, now only $1,804.99."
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
    "id": "hn:50893169",
    "domain": "大厂 AI 动态",
    "title": "Gemini Agent",
    "url": "https://gemini.google/overview/agent/",
    "source": "asdfologist",
    "platform": "hackernews",
    "points": 628,
    "published_at": "2026-12-14T17:12:31+00:00",
    "summary": ""
  },
  {
    "id": "hn:50841026",
    "domain": "大厂 AI 动态",
    "title": "Gemini Transcribe 1",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/",
    "source": "acossta",
    "platform": "hackernews",
    "points": 590,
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
    "id": "hn:50911482",
    "domain": "大厂 AI 动态",
    "title": "Gemini Decision 2",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/",
    "source": "ravenical",
    "platform": "hackernews",
    "points": 498,
    "published_at": "2026-12-15T22:07:20+00:00",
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
    "id": "hn:50908817",
    "domain": "大厂 AI 动态",
    "title": "Lyria 4: Evolving music generation into co-production",
    "url": "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/",
    "source": "aanet",
    "platform": "hackernews",
    "points": 122,
    "published_at": "2026-12-15T18:36:08+00:00",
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
    "id": "rss:https://www.theverge.com/report/1057043/meta-child-safety-settlement-time-limit-teens",
    "domain": "大厂 AI 动态",
    "title": "Meta will soon limit teens to two hours of scrolling a day and restrict use at night and during school",
    "url": "https://www.theverge.com/report/1057043/meta-child-safety-settlement-time-limit-teens",
    "source": "Mia Sato",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T13:30:00+00:00",
    "summary": "The first wave of changes is coming for teenagers on Instagram and Facebook following a settlement this summer between Meta and state attorneys general across the US, with much bigger changes happenin"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1057364/states-sue-ai-companies-over-ai-ultrahazardous-activity",
    "domain": "大厂 AI 动态",
    "title": "States sue AI giants to halt ‘ultrahazardous’ AI development",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1057364/states-sue-ai-companies-over-ai-ultrahazardous-activity",
    "source": "Robert Hart",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T13:13:06+00:00",
    "summary": "Four states are suing some of the world's biggest AI companies, including OpenAI, Anthropic, Google, Meta, and SpaceX, in an attempt to stop the development of increasingly powerful AI models that the"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1055833/homepod-mini-2-siri-ai-hands-on",
    "domain": "大厂 AI 动态",
    "title": "Siri AI makes the HomePod Mini 2 smarter but slower",
    "url": "https://www.theverge.com/tech/1055833/homepod-mini-2-siri-ai-hands-on",
    "source": "Jennifer Pattison Tuohy",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T13:00:00+00:00",
    "summary": "You know what I haven't heard Siri say in my home lately? \"I found some web results. I can show them if you ask again from your iPhone.\" With the launch of iOS 27.3 this week, Siri AI is finally on th"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1056919/chatgpt-skydive-voice-control-hands-on",
    "domain": "大厂 AI 动态",
    "title": "ChatGPT’s Skydive is a wild vision of the AI computer future",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1056919/chatgpt-skydive-voice-control-hands-on",
    "source": "Allison Johnson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T13:00:00+00:00",
    "summary": "I'm usually averse to talking to technology when a reasonable alternative exists. But having used ChatGPT's Skydive voice control mode for a bit, I'm completely rethinking that stance. It's quick and "
  },
  {
    "id": "rss:https://www.theverge.com/entertainment/1057352/avengers-doomsday-post-credits-scene-infinity-vision",
    "domain": "大厂 AI 动态",
    "title": "Avengers: Doomsday’s post-credits scene is exclusive to ‘Infinity Vision’",
    "url": "https://www.theverge.com/entertainment/1057352/avengers-doomsday-post-credits-scene-infinity-vision",
    "source": "Jess Weatherbed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T12:50:16+00:00",
    "summary": "Post-credits scenes and stingers are an integral part of the Marvel cinematic experience, but that's about to change with Avengers: Doomsday. Citing confirmation from a Disney representative, IGN repo"
  },
  {
    "id": "rss:https://www.theverge.com/report/1054844/agentic-shopping-bots-blockers-capitalism",
    "domain": "大厂 AI 动态",
    "title": "AI shopping is glitchy, messy, and maybe great for business",
    "url": "https://www.theverge.com/report/1054844/agentic-shopping-bots-blockers-capitalism",
    "source": "Mia Sato",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T12:00:00+00:00",
    "summary": "The spirit of enterprise was alive and well in September 1916 at a new grocery store in Memphis, Tennessee. There, at the opening of the first Piggly Wiggly, a novel way to shop was introduced: Custom"
  },
  {
    "id": "rss:https://www.theverge.com/transportation/1057014/congress-ban-chinese-cars-ev-protectionism-privacy",
    "domain": "大厂 AI 动态",
    "title": "Detroit can’t hide from Chinese cars forever",
    "url": "https://www.theverge.com/transportation/1057014/congress-ban-chinese-cars-ev-protectionism-privacy",
    "source": "Andrew J. Hawkins",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T12:00:00+00:00",
    "summary": "This month, the House of Representatives unanimously passed the Connected Vehicle Security Act of 2026, a bipartisan bill backed by General Motors, Ford, and Stellantis (Detroit's so-called \"Big Three"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1057184/lg-quad-color-announcement-ces-2027",
    "domain": "大厂 AI 动态",
    "title": "Sky blue is the future of LG’s RGB LED TVs",
    "url": "https://www.theverge.com/tech/1057184/lg-quad-color-announcement-ces-2027",
    "source": "John Higgins",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T01:00:00+00:00",
    "summary": "LG will show the next evolution of its RGB LED TVs at CES 2027, and it's sky blue. The 116-inch Quad Color Micro RGB AI MRGB99 TV (that's a mouthful) will include a cyan light source as part of its ba"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1057060/google-gemini-mac-computer-use-free",
    "domain": "大厂 AI 动态",
    "title": "Gemini’s computer use is now free on Mac",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1057060/google-gemini-mac-computer-use-free",
    "source": "Stevie Bonifield",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T21:45:14+00:00",
    "summary": "Google says you can have Gemini handle tedious or repetitive tasks on your desktop now that computer use is available for free in the macOS Gemini app. It works in a background window, with a live pre"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1056950/nyt-google-ai-licensing-deal",
    "domain": "大厂 AI 动态",
    "title": "The New York Times reaches AI licensing deal with Google",
    "url": "https://www.theverge.com/tech/1056950/nyt-google-ai-licensing-deal",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T21:09:49+00:00",
    "summary": "The New York Times has struck an AI content licensing deal with Google, the publisher announced on Tuesday. Under the multiyear agreement, Google can train its AI models on the NYT's articles, as well"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/16/adobe-will-let-photoshop-and-lightroom-users-turn-off-generative-ai/",
    "domain": "大厂 AI 动态",
    "title": "Adobe will let Photoshop and Lightroom users turn off generative AI",
    "url": "https://techcrunch.com/2026/12/16/adobe-will-let-photoshop-and-lightroom-users-turn-off-generative-ai/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T14:00:00+00:00",
    "summary": "Adobe's new setting will turn off features like Generative Fill. The move follows complaints from photographers over AI editing tools and concerns about the authenticity of their images."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/vanta-lays-off-%16-of-staff-ceo-says-company-got-more-sluggish-as-it-grew/",
    "domain": "大厂 AI 动态",
    "title": "Vanta lays off 16% of staff, CEO says company got more sluggish as it grew",
    "url": "https://techcrunch.com/2026/12/15/vanta-lays-off-%16-of-staff-ceo-says-company-got-more-sluggish-as-it-grew/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T06:45:18+00:00",
    "summary": "Vanta said that as the company doubled headcount, it didn't see the revenue growth it expected."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/meta-brings-muse-to-india-after-forcing-instinct-off-whatsapp/",
    "domain": "大厂 AI 动态",
    "title": "Meta brings Muse to India after forcing Instinct off WhatsApp",
    "url": "https://techcrunch.com/2026/12/15/meta-brings-muse-to-india-after-forcing-instinct-off-whatsapp/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T03:42:00+00:00",
    "summary": "Muse app will be available only on iOS in India at launch"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/three-former-sequoia-investors-raise-335m-to-make-20-bets-on-indian-founders/",
    "domain": "大厂 AI 动态",
    "title": "Three former Sequoia investors raise $335M to make 20 bets on Indian founders",
    "url": "https://techcrunch.com/2026/12/15/three-former-sequoia-investors-raise-335m-to-make-20-bets-on-indian-founders/",
    "source": "Jagmeet Singh",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T00:30:00+00:00",
    "summary": "The venture firm aims to back Indian founders with initial checks ranging from $5 million to $30 million."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/cash-cow-halters-smart-collars-now-have-it-valued-at-5-3b/",
    "domain": "大厂 AI 动态",
    "title": "Cash cow? Halter’s smart collars now have it valued at $5.3B",
    "url": "https://techcrunch.com/2026/12/15/cash-cow-halters-smart-collars-now-have-it-valued-at-5-3b/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-16T00:28:40+00:00",
    "summary": "Investors have fled agtech for years, but they're apparently still happy to bet on the cow."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/allstate-finally-admits-massive-tech-outage-was-caused-by-ai-driven-cyberattacks/",
    "domain": "大厂 AI 动态",
    "title": "Allstate finally admits massive tech outage was caused by AI-driven cyberattacks",
    "url": "https://techcrunch.com/2026/12/15/allstate-finally-admits-massive-tech-outage-was-caused-by-ai-driven-cyberattacks/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T23:48:41+00:00",
    "summary": "The insurance giant says it's still investigating the scope and impact of the incident but insists that it doesn't expect a material financial impact."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/goodfire-one-of-openais-safety-auditors-raises-200m-at-2-1b-valuation/",
    "domain": "大厂 AI 动态",
    "title": "Goodfire, one of OpenAI’s safety auditors, raises $200M at $2.1B valuation",
    "url": "https://techcrunch.com/2026/12/15/goodfire-one-of-openais-safety-auditors-raises-200m-at-2-1b-valuation/",
    "source": "Lucas Ropek",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T23:35:00+00:00",
    "summary": "Goodfire, launched in 2024, was one of a handful just hired by OpenAI to help it better understand (and control) the powerful models that it creates."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/nvidia-is-latest-to-challenge-jev-with-its-first-open-weight-decision-model/",
    "domain": "大厂 AI 动态",
    "title": "Nvidia is latest to challenge Jev with its first open weight decision model",
    "url": "https://techcrunch.com/2026/12/15/nvidia-is-latest-to-challenge-jev-with-its-first-open-weight-decision-model/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T21:34:10+00:00",
    "summary": "While much of the world is still pondering the Nvidia CEO's fall from grace, its employees remain working away, shipping products, including its first decision model."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/",
    "domain": "大厂 AI 动态",
    "title": "A new kind of cyberattack is targeting coding agents",
    "url": "https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/",
    "source": "Russell Brandom",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T20:49:47+00:00",
    "summary": "The virus works by altering a target's configuration files, which are read every time an AI agent begins a session."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/will-a-cuter-robot-get-physical-ai-into-homes-faster/",
    "domain": "大厂 AI 动态",
    "title": "Will a cuter robot get physical AI into homes faster?",
    "url": "https://techcrunch.com/2026/12/15/will-a-cuter-robot-get-physical-ai-into-homes-faster/",
    "source": "Tim Fernholz",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T20:28:45+00:00",
    "summary": "Tuesday Labs is betting that a cute and relatable robot will get into homes faster than something that looks like the Terminator."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/ai-agents-are-running-into-a-busywork-problem/",
    "domain": "大厂 AI 动态",
    "title": "AI agents are running into a busywork problem",
    "url": "https://techcrunch.com/2026/12/15/ai-agents-are-running-into-a-busywork-problem/",
    "source": "Russell Brandom",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T19:48:51+00:00",
    "summary": "AI agent swarms have accomplished incredible things, but it can be hard to tell how much they’re actually getting done."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/spotify-expands-audiobook-offerings-with-30-hour-add-on-and-unlimited-listening-catalog/",
    "domain": "大厂 AI 动态",
    "title": "Spotify expands audiobook offerings with 30-hour add-on and unlimited listening catalog",
    "url": "https://techcrunch.com/2026/12/15/spotify-expands-audiobook-offerings-with-30-hour-add-on-and-unlimited-listening-catalog/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T18:55:14+00:00",
    "summary": "The streaming service is also introducing new audiobook subscriptions for families and students as it ramps up its competition with Audible."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/as-stripe-shows-no-signs-of-an-ipo-sequoia-raises-massive-new-stripe-only-fund/",
    "domain": "大厂 AI 动态",
    "title": "As Stripe shows no signs of an IPO, Sequoia raises massive new Stripe-only fund",
    "url": "https://techcrunch.com/2026/12/15/as-stripe-shows-no-signs-of-an-ipo-sequoia-raises-massive-new-stripe-only-fund/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T18:44:04+00:00",
    "summary": "The fund will value Stripe at $159 billion."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/tesla-gets-green-light-to-sell-its-assisted-driving-software-across-the-eu/",
    "domain": "大厂 AI 动态",
    "title": "Tesla gets green light to sell its assisted-driving software across the EU",
    "url": "https://techcrunch.com/2026/12/15/tesla-gets-green-light-to-sell-its-assisted-driving-software-across-the-eu/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T17:25:56+00:00",
    "summary": "The 27-member European Union voted to approve Tesla's advanced driving system, helping Elon Musk possibly achieve one of the goals he needs for his $1 trillion pay package."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/gms-ceo-succession-plans-are-being-shaped-by-ai-autonomy-and-robotics/",
    "domain": "大厂 AI 动态",
    "title": "GM’s CEO succession plans are being shaped by AI, autonomy, and robotics",
    "url": "https://techcrunch.com/2026/12/15/gms-ceo-succession-plans-are-being-shaped-by-ai-autonomy-and-robotics/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T16:50:53+00:00",
    "summary": "Sterling Anderson, a pioneer of the autonomous vehicle industry, has been promoted to president and will report directly to chair and CEO Mary Barra."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/15/apple-expands-the-app-stores-business-model-by-letting-devs-offer-group-subscriptions/",
    "domain": "大厂 AI 动态",
    "title": "Apple expands the App Store’s business model by letting devs offer group subscriptions",
    "url": "https://techcrunch.com/2026/12/15/apple-expands-the-app-stores-business-model-by-letting-devs-offer-group-subscriptions/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-15T16:07:47+00:00",
    "summary": "Apple's new Group Purchases could help the company accelerate App Store revenue growth by expanding its reach beyond individual consumers."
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
    "id": "hn:50787125",
    "domain": "股票",
    "title": "Learnings from running an LLM honeypot network",
    "url": "https://vectoral.com/blog/llm-honeypot-network",
    "source": "konnora",
    "platform": "hackernews",
    "points": 120,
    "published_at": "2026-12-06T20:02:17+00:00",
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
    "id": "hn:50897197",
    "domain": "金融",
    "title": "Unauthorized access to the information system of France's Ministry of Finance",
    "url": "https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/",
    "source": "LelouBil",
    "platform": "hackernews",
    "points": 310,
    "published_at": "2026-12-14T21:12:33+00:00",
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
    "id": "hn:50913292",
    "domain": "金融",
    "title": "Can AI models think creatively? Scientists fed them fake universes to find out",
    "url": "https://www.simonsfoundation.org/news/can-ai-models-think-creatively-scientists-fed-them-fake-universes-to-find-out/",
    "source": "jonbaer",
    "platform": "hackernews",
    "points": 80,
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
    "id": "hn:50912915",
    "domain": "电子信息与芯片",
    "title": "Jensen Huang Admitted Sex With More Foreign Women, Prompting Concerns",
    "url": "https://www.nytimes.com/2026/12/15/us/politics/nvidia-chief-affairs-testimony.html",
    "source": "jbegley",
    "platform": "hackernews",
    "points": 110,
    "published_at": "2026-12-16T00:22:37+00:00",
    "summary": ""
  }
]
```
