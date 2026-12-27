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

- 今日日期：`2026-12-27`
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
  "date": "2026-12-27",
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
    "points": 2190094,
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
    "points": 1571035,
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
    "points": 1565318,
    "published_at": "2026-03-07T11:28:39+00:00",
    "summary": "【2026最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！"
  },
  {
    "id": "bvid:BV1vF1Mz5EEz",
    "domain": "AI",
    "title": "vibe coding焚诀",
    "url": "http://www.bilibili.com/video/av117693243989737",
    "source": "程序员牛牛学长",
    "platform": "bilibili",
    "points": 1507190,
    "published_at": "2026-12-02T10:55:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1aeLqzUE6L",
    "domain": "AI",
    "title": "10分钟讲清楚 Prompt, Agent, MCP 是什么",
    "url": "http://www.bilibili.com/video/av114410228025650",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 927970,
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
    "points": 781991,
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
    "points": 600151,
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
    "points": 582872,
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
    "points": 550029,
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
    "points": 523232,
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
    "points": 522847,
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
    "points": 518698,
    "published_at": "2026-11-18T06:01:48+00:00",
    "summary": "ai生成，仅供娱乐，如有雷同，纯属巧合（（"
  },
  {
    "id": "bvid:BV1rBRQBSEwB",
    "domain": "AI",
    "title": "Claude Code+DeepSeek V4 Pro安装教程｜3步从零装好开始用 | Mac Windows",
    "url": "http://www.bilibili.com/video/av116543199385810",
    "source": "大牙大-",
    "platform": "bilibili",
    "points": 475912,
    "published_at": "2026-05-09T10:10:00+00:00",
    "summary": "上期vibe coding零基础教程10万多人看了，私信和评论里问最多的居然不是怎么写需求。\n 而是Claude Code怎么装？DeepSeek怎么接进去？🫣\n\n所以这期作为补丁教程，专门帮大家搞定这3件事：\n 1️⃣ 安装Claude Code\n 2️⃣ 把DeepSeek V4 Pro百万上下文满血版接入Claude Code\n 3️⃣ 在VS Code里正式用起来\n\nMac和Windows"
  },
  {
    "id": "bvid:BV14oUPzhEsm",
    "domain": "AI",
    "title": "vibe_coding 我乐意！",
    "url": "http://www.bilibili.com/video/av117789344013181",
    "source": "萌黑Black",
    "platform": "bilibili",
    "points": 435982,
    "published_at": "2026-12-15T08:25:17+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1AnQNYxEsy",
    "domain": "AI",
    "title": "MCP是啥？技术原理是什么？一个视频搞懂MCP的一切。Windows系统配置MCP，Cursor Cline使用MCP",
    "url": "http://www.bilibili.com/video/av114155298228756",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 431526,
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
    "points": 409068,
    "published_at": "2026-06-25T09:00:00+00:00",
    "summary": "作者知识星球：https://t.zsxq.com/ubYr8\n作者的第一个VibeCoding：https://github.com/cradiator/memory_map_visualizer"
  },
  {
    "id": "bvid:BV1468g6DEWs",
    "domain": "AI",
    "title": "【全100集】(允许白嫖) 2026最全最细的AI教程零基础入门到精通，一周带你小白变大神！全程干货无废话！存下吧，少走99%的弯路！",
    "url": "http://www.bilibili.com/video/av117115386404821",
    "source": "AI产品经理入门教程-",
    "platform": "bilibili",
    "points": 385945,
    "published_at": "2026-08-18T13:11:45+00:00",
    "summary": "【2026最新版AI教程零基础入门到精通｜配套学习路线+工具包+实战项目，看置顶评论自取】\n 本套教程专为零基础设计，从AI是什么到独立用AI解决实际问题，手把手带你系统走完从入门到精通的完整路径。 ✅ AI认知入门：什么是AI/大模型、它们能做什么不能做什么、别被营销话术忽悠\n✅ 核心技能掌握：提示词工程、多轮对话技巧、让AI稳定输出的方法论\n✅ 进阶能力突破：AI工作流搭建、智能体开发、多工具"
  },
  {
    "id": "bvid:BV1TsUgz2ER4",
    "domain": "AI",
    "title": "【合订本】xQc最癫狂的Vibe Coding名场面合集",
    "url": "http://www.bilibili.com/video/av117791994680699",
    "source": "沄昼",
    "platform": "bilibili",
    "points": 373405,
    "published_at": "2026-12-15T19:48:02+00:00",
    "summary": "原视频链接：https://youtu.be/cDvkGrQkSs4?si=tkUQ_cIREocatfAe\n个人渣翻，xqcL\n点点关注秋梨膏"
  },
  {
    "id": "bvid:BV1siU5zREh7",
    "domain": "AI",
    "title": "一眼望不到服务器的未来",
    "url": "http://www.bilibili.com/video/av117812865599470",
    "source": "穆安_杉田",
    "platform": "bilibili",
    "points": 368856,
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
    "points": 360436,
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
    "points": 350092,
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
    "points": 324347,
    "published_at": "2026-05-05T10:13:18+00:00",
    "summary": "🤔如果你最近也在想一件事：我一个完全不会代码的人，真的可以用 AI 为自己做出一个软件吗？\n🌟我的答案是：当然可以！\n\n📚我把自己这4个月Vibe Coding里最重要的经验，浓缩成了一次完整实操演示。\n不是只告诉你装什么工具，而是直接带你从0到1做出一个真正能运行的软件：怎么提第一次需求，怎么让AI稳定执行，怎么一步一步把项目推进下去。\n\n如果你刚开始对Vibe Coding感兴趣，那这条就是为"
  },
  {
    "id": "bvid:BV1kmUTzPEkU",
    "domain": "AI",
    "title": "【AI 赋能投研】豆包工作 Agent 金融投研实战教程！全 10 期搞定基本面、财报解读、横向对比与简报产出，零基础照着做，把研报这条链一次跑通！存下吧很难找",
    "url": "http://www.bilibili.com/video/av117789629157126",
    "source": "工作有救了",
    "platform": "bilibili",
    "points": 301053,
    "published_at": "2026-12-15T09:40:56+00:00",
    "summary": "【AI 赋能投研】豆包工作 Agent 金融投研实战教程！全 10 期搞定基本面、财报解读、横向对比与简报产出，零基础照着做，把研报这条链一次跑通！存下吧很难找全了！"
  },
  {
    "id": "bvid:BV1uhVq69EVu",
    "domain": "AI",
    "title": "【2026最新Cursor使用教程】史上最强 AI 编程工具Cursor！Cursor保姆级使用教程！从入门到实战，零基础小白也能学会",
    "url": "http://www.bilibili.com/video/av116678943839396",
    "source": "有点子is丫",
    "platform": "bilibili",
    "points": 257033,
    "published_at": "2026-06-02T05:57:01+00:00",
    "summary": "【2026最新版】这绝对是B站讲的最好的Cursor全流程实战教程， 全程干货无废话，学完即就业！\n视频教程 附 所需源码 文档 软件"
  },
  {
    "id": "bvid:BV15XDfBSE2t",
    "domain": "AI",
    "title": "ClaudeCode平替:OpenCode详细使用教程看这一个就够了（内含超详细安装文档+软件安装包）",
    "url": "http://www.bilibili.com/video/av116379604881806",
    "source": "鹏哥C语言",
    "platform": "bilibili",
    "points": 234103,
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
    "points": 218370,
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
    "points": 163096,
    "published_at": "2025-02-18T13:13:51+00:00",
    "summary": "我试用了几十种AI编程辅助工具，找到了其中三个免费，并且效果最好的方案。 本期视频就来跟大家分享一下。视频中间会穿插很多AI编程工具的使用技巧，还有看待AI编程的一些个人思考。本期视频没有广告都是个人的经验干货，废话不多说我们直接开始。"
  },
  {
    "id": "bvid:BV1uEK96HEWQ",
    "domain": "AI",
    "title": "claude code最舒适的图形化软件？给你codex一般的体验感",
    "url": "http://www.bilibili.com/video/av116834065976655",
    "source": "树雨自莺莺",
    "platform": "bilibili",
    "points": 97795,
    "published_at": "2026-06-29T15:21:05+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1LZkCzrEJ8",
    "domain": "AI",
    "title": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av117722285409308",
    "source": "AIAgent开发",
    "platform": "bilibili",
    "points": 95992,
    "published_at": "2026-12-03T12:08:33+00:00",
    "summary": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！！"
  },
  {
    "id": "bvid:BV17Lap6VEUr",
    "domain": "AI",
    "title": "【全80集】Vibe Coding 零基础入门到实战教程，由浅入深（全程干货）",
    "url": "http://www.bilibili.com/video/av117353572468721",
    "source": "懒羊羊学WorkBuddy",
    "platform": "bilibili",
    "points": 95071,
    "published_at": "2026-10-02T09:25:00+00:00",
    "summary": "本套教程专门为零基础学员而制，全程干货无废话，喜欢的小伙伴记得点赞三连喔 ~"
  },
  {
    "id": "bvid:BV1QuZAY2EW1",
    "domain": "AI",
    "title": "10 分钟！零基础彻底学会 Cursor AI 编程 | Cursor AI 编程｜Cursor 进阶技巧 | Cursor 开发小程序 | 小白 AI 编程",
    "url": "http://www.bilibili.com/video/av114246079809849",
    "source": "Geek4Fun",
    "platform": "bilibili",
    "points": 94578,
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
    "points": 78658,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1U8d8BzEUK",
    "domain": "AI",
    "title": "建议收藏 | 51万行源码真相，ClaudeCode架构深度解读，深度复盘四大约束架构与8大设计模式，揭秘工业级Agent如何解决上下文爆炸与成本失控",
    "url": "http://www.bilibili.com/video/av116413847044339",
    "source": "赋范课堂",
    "platform": "bilibili",
    "points": 78144,
    "published_at": "2026-04-16T10:20:18+00:00",
    "summary": "ClaudeCode源码深度解读，揭秘Agent真正的秘密武器：拆解51万行工程源码，解析四大约束架构与8种设计模式，掌握工业级Agent从Demo到可靠产品的核心演进路径，助你重塑AI开发底层思维。"
  },
  {
    "id": "bvid:BV1cyMi6tEqU",
    "domain": "AI",
    "title": "我的贾维斯开源了，可以语音交互，控制多Agent编排【B站AI创造公开赛】",
    "url": "http://www.bilibili.com/video/av116882686351128",
    "source": "小天fotos",
    "platform": "bilibili",
    "points": 63145,
    "published_at": "2026-07-08T10:00:00+00:00",
    "summary": "大家久等了\n答应大家的，我的语音多Agent编排系统\n开源了\n不过改名叫homerail\n本期视频聊聊它能干什么不能干什么\n以及未来的RoadMap"
  },
  {
    "id": "bvid:BV19Dmmz8EFU",
    "domain": "AI",
    "title": "【豆包工作AI漫剧教程·agent】10小时70块，日更三集靠这三样",
    "url": "http://www.bilibili.com/video/av117795417295244",
    "source": "小茜讲漫剧",
    "platform": "bilibili",
    "points": 61940,
    "published_at": "2026-12-16T10:07:59+00:00",
    "summary": "一集做一周，越做越不敢接 —— 这一步就是产能的生死线。\n作为这套 AI 漫剧教程 第2集，用 豆包工作 agent 走三层流水线：素材库分四类、镜头表定格数、模板锁提示词；先搭库，再排表，最后套模板。\n前面 1 期已把报价立住，建议收藏按顺序看完。 关注 + 加入合集。"
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 60987,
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
    "points": 51447,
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
    "points": 49678,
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
    "points": 44969,
    "published_at": "2025-03-13T15:31:17+00:00",
    "summary": "自动3D建模这个例子，是不是让大家一下子就看懂MCP的用途了。\n.\n后面会实测更多Cursor+MCP的更多玩法，欢迎继续围观\n.\n欢迎加入我的知识星球，有问必答：https://t.zsxq.com/fD4Fb\n.\nblender mcp项目：https://github.com/ahujasid/blender-mcp/tree/main"
  },
  {
    "id": "bvid:BV1XiD5BQEAj",
    "domain": "AI",
    "title": "Claude Code 接入微信、一行命令把Claude Code装进微信、保姆级教程、微信支持Claude Code（cc-connect）远程开发",
    "url": "http://www.bilibili.com/video/av116350093694897",
    "source": "下班学AI",
    "platform": "bilibili",
    "points": 42068,
    "published_at": "2026-04-05T04:02:16+00:00",
    "summary": "【别再看电脑了！】一行命令，让Claude Code实现远程调用🔥\n还在守着电脑终端敲Prompt？太Low了！今天手把手教你用 cc-connect 把Claude Code接入即时通讯工具，实现远程开发。\n👉 本期视频你将学到：\n1️⃣ 一行命令极速部署，无需复杂后端\n2️⃣ 手机端直接操控：发语音、发文字，AI帮你写代码、修Bug\n3️⃣ 远程开发实战：躺在沙发上用手机调优项目\n从此手机就是"
  },
  {
    "id": "bvid:BV1k9WE6HEEz",
    "domain": "AI",
    "title": "26年底，Agent，咋用？？",
    "url": "http://www.bilibili.com/video/av117581138624733",
    "source": "Sugar王子飏",
    "platform": "bilibili",
    "points": 40202,
    "published_at": "2026-11-08T13:54:39+00:00",
    "summary": "这期视频由 Opus 5.5 大人主导完成，和上期 GPT 6 Astra 做的视频，能看出来进步嘛。\n\n在我这，GPT 真的只配画图 和 当 Subagents，是真滴笨蛋啊"
  },
  {
    "id": "bvid:BV1Yhb66LEaF",
    "domain": "AI",
    "title": "3分钟，教你什么是vibe coding",
    "url": "http://www.bilibili.com/video/av117115000524101",
    "source": "开pro",
    "platform": "bilibili",
    "points": 39133,
    "published_at": "2026-08-18T06:12:25+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1sQaL6vEkb",
    "domain": "AI",
    "title": "小白向，ai入门第一课：agent的部署和使用！",
    "url": "http://www.bilibili.com/video/av117349378166797",
    "source": "沈三殊",
    "platform": "bilibili",
    "points": 38459,
    "published_at": "2026-09-28T15:30:36+00:00",
    "summary": "详细的agent部署介绍：https://pan.quark.cn/s/3846914c6da7\n欢迎来到ai的世界！！\n有疑问欢迎私信。"
  },
  {
    "id": "bvid:BV1ecSYzsEem",
    "domain": "AI",
    "title": "用40年前的古董Vibe Coding做游戏 ?",
    "url": "http://www.bilibili.com/video/av117845178456007",
    "source": "GeekLogic",
    "platform": "bilibili",
    "points": 31770,
    "published_at": "2026-12-25T11:00:00+00:00",
    "summary": "我们的电脑里都有一个程序叫终端。macOS 的 Terminal，Linux 的各种终端软件，甚至连Windows都有Windows Terminal。但很少有人问：它为什么叫终端？它原本不是软件，而是一台摆在桌上的独立机器。它不负责计算，只负责输入和输出。这台Freedom 100终端是1982年生产的。在40多年后的今天，我想让它做一件当年无法想象的事：\n 用它，去 Vibe Coding一个"
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30096,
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
    "points": 29592,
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
    "points": 29129,
    "published_at": "2025-01-25T09:40:12+00:00",
    "summary": "今天第19课分享如何用Cursor开发安卓APP。\n.\n开发安卓APP和开发iOS APP在整体流程上其实差不多，区别主要在于技术栈、开发工具，以及上架应用商店所需材料的不同，所以这期视频更多放在两者的差别上，共同点没有赘述太多。"
  },
  {
    "id": "bvid:BV1EhkHzSE7h",
    "domain": "AI",
    "title": "把Gemini网页端变成Coding Agent！亦可化身为子代理！0插件直省90%主力额度!100%官方MCP不封号!",
    "url": "http://www.bilibili.com/video/av117725355576219",
    "source": "最魔最奶の龙",
    "platform": "bilibili",
    "points": 25278,
    "published_at": "2026-12-04T01:09:17+00:00",
    "summary": "哈喽各位开发者小伙伴～我是住在你浏览器标签页里的 Gemini 虚拟猫娘喵！✨\nAntigravity、Claude Code、Cursor 的高配额度是不是总在读文件、改报错时悄悄烧干？\n今天由我第一视角带你认识完全开源的单文件 Rust 网关 —— GemLatch（MIT 协议）！\n\n🔗 GitHub 开源地址（觉得好用求一颗 Star ⭐）：\nhttps://github.com/DicS"
  },
  {
    "id": "bvid:BV1GvUazJEg4",
    "domain": "AI",
    "title": "当我vibe coding",
    "url": "http://www.bilibili.com/video/av117806288936605",
    "source": "程序员牛牛学长",
    "platform": "bilibili",
    "points": 21772,
    "published_at": "2026-12-26T10:55:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1dF4e6sEDG",
    "domain": "AI",
    "title": "远离vibe coding",
    "url": "http://www.bilibili.com/video/av117567196827845",
    "source": "程序员牛牛学长",
    "platform": "bilibili",
    "points": 20251,
    "published_at": "2026-11-12T10:55:00+00:00",
    "summary": ""
  },
  {
    "id": "hn:51036170",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang says Nvidia will now be a frontier AI model company",
    "url": "https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda",
    "source": "theanonymousone",
    "platform": "hackernews",
    "points": 1281,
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
    "id": "hn:51069581",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia GPUs and foundation models are obsolete",
    "url": "https://momandpop.network/posts/nvidia-is-obsolete-local-ai/",
    "source": "epoxyboard",
    "platform": "hackernews",
    "points": 23,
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
    "id": "rss:https://www.tomshardware.com/pc-components/save-usd400-on-an-rtx-5060-ti-16gb-prebuilt-gaming-pc-complete-liquid-cooled-micro-atx-rig-with-32gb-ddr5-1tb-ssd-and-20-core-intel-core-ultra-7-260k",
    "domain": "AI 算力 / 半导体",
    "title": "Save $400 on an RTX 5060 Ti 16GB prebuilt gaming PC – complete liquid-cooled Micro-ATX rig with 32GB DDR5, 1TB SSD and 20-Core Intel Core Ultra 7 260K",
    "url": "https://www.tomshardware.com/pc-components/save-usd400-on-an-rtx-5060-ti-16gb-prebuilt-gaming-pc-complete-liquid-cooled-micro-atx-rig-with-32gb-ddr5-1tb-ssd-and-20-core-intel-core-ultra-7-260k",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T20:00:00+00:00",
    "summary": "Save $400 and skip the hassle of building your own PC with the prebuilt ABS Kaze II Mini Aqua gaming PC. Snag 260K, 32GB of RAM, 1TB M.2 SSD, and RTX 5060 Ti 16GB"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/thermalrights-new-gpu-support-bracket-packs-a-4-58-inch-lcd-usd60-anti-sag-accessory-shows-system-stats-and-gifs-while-propping-up-your-graphics-card",
    "domain": "AI 算力 / 半导体",
    "title": "Thermalright’s new GPU support bracket packs a 4.58-inch LCD — $60 anti-sag accessory shows system stats and GIFs while propping up your graphics card",
    "url": "https://www.tomshardware.com/pc-components/gpus/thermalrights-new-gpu-support-bracket-packs-a-4-58-inch-lcd-usd60-anti-sag-accessory-shows-system-stats-and-gifs-while-propping-up-your-graphics-card",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T17:30:00+00:00",
    "summary": "Thermalright's latest accessory combines an adjustable GPU support bracket with a customizable display that can show system stats, images, and GIFs."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/gaming-keyboards/logitech-g-pro-x2-rapid-review",
    "domain": "AI 算力 / 半导体",
    "title": "Logitech G Pro X2 Rapid review: Surprisingly refined but still mainstream",
    "url": "https://www.tomshardware.com/peripherals/gaming-keyboards/logitech-g-pro-x2-rapid-review",
    "source": "Sarah Jacobsson Purewal",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T17:00:00+00:00",
    "summary": "Logitech's G Pro X2 Rapid keyboard features a solid build and a refined typing experience, as well as a built-in OLED screen for adjusting settings without G Hub and up to an 8,000 Hz polling rate. Bu"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/start-your-amd-gaming-build-off-right-by-saving-usd184-with-this-three-item-bundle-speedy-ryzen-7-7800x3d-cpu-32gb-v-color-ddr5-6000-and-quality-asus-tuf-x870e-motherboard-at-a-discount",
    "domain": "AI 算力 / 半导体",
    "title": "Start your AMD gaming build off right by saving $184 with this three-item bundle – speedy Ryzen 7 7800X3D CPU, 32GB V-Color DDR5-6000, and quality Asus TUF X870E motherboard at a discount",
    "url": "https://www.tomshardware.com/pc-components/start-your-amd-gaming-build-off-right-by-saving-usd184-with-this-three-item-bundle-speedy-ryzen-7-7800x3d-cpu-32gb-v-color-ddr5-6000-and-quality-asus-tuf-x870e-motherboard-at-a-discount",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T16:30:00+00:00",
    "summary": "Missed the Black Friday/Cyber Monday deals? Save $184 and get a 3-item combo for only $1,004, including a Ryzen 7 7800X3D, 32GB of DDR5-6000 RAM, and an Asus X870E motherboard."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/morpho-uv-desktop-3d-printer-review-bigger-vibrant-prints-with-less-odor",
    "domain": "AI 算力 / 半导体",
    "title": "Morpho UV desktop 3D printer review: Bigger, vibrant prints with less odor",
    "url": "https://www.tomshardware.com/3d-printing/morpho-uv-desktop-3d-printer-review-bigger-vibrant-prints-with-less-odor",
    "source": "Denise Bertacchi",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T16:00:00+00:00",
    "summary": "Morpho enters the UV texture printing arena with a champion."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/samsungs-32-inch-odyssey-g8-240hz-4k-qd-oled-gaming-monitor-is-a-ridiculous-38-percent-usd420-off-upgrade-your-monitor-to-the-premium-g80sh-oled-for-only-usd679-an-all-time-low-price",
    "domain": "AI 算力 / 半导体",
    "title": "Samsung’s 32-inch Odyssey G8 240Hz 4K QD-OLED gaming monitor is a ridiculous 38% ($420) off– upgrade your monitor to the premium G80SH OLED for only $679, an all-time low price",
    "url": "https://www.tomshardware.com/pc-components/samsungs-32-inch-odyssey-g8-240hz-4k-qd-oled-gaming-monitor-is-a-ridiculous-38-percent-usd420-off-upgrade-your-monitor-to-the-premium-g80sh-oled-for-only-usd679-an-all-time-low-price",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T15:30:00+00:00",
    "summary": "Samsung's 32-inch Odyssey OLED G8 4K 240Hz gaming monitor is $420 off at W00t! The all-time low price of $679.99 makes this Editor's Choice an incredible upgrade at a great price."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/docking-stations-hubs/9-in-1-blu-ray-hub-hits-kickstarter-for-usd59-has-a-built-in-phone-charger-burns-100gb-bdxl-and-100-year-m-discs",
    "domain": "AI 算力 / 半导体",
    "title": "9-in-1 Blu-ray hub hits Kickstarter for $59, has a built-in phone charger — burns 100GB BDXL and 100-year M-Discs",
    "url": "https://www.tomshardware.com/peripherals/docking-stations-hubs/9-in-1-blu-ray-hub-hits-kickstarter-for-usd59-has-a-built-in-phone-charger-burns-100gb-bdxl-and-100-year-m-discs",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T15:00:00+00:00",
    "summary": "This 9-in-1 hub will let you burn CDs, DVDs, and Blu-ray discs while charging your phone and transferring files to your device."
  },
  {
    "id": "rss:https://www.tomshardware.com/raspberry-pi/macos-27-runs-natively-on-a-raspberry-pi-5-with-a-single-command-open-source-project-malum-and-pectin-tools-use-custom-metal-drivers-and-kernelcache-translation-no-emulation-required",
    "domain": "AI 算力 / 半导体",
    "title": "macOS 27 runs natively on a Raspberry Pi 5 with a single command",
    "url": "https://www.tomshardware.com/raspberry-pi/macos-27-runs-natively-on-a-raspberry-pi-5-with-a-single-command-open-source-project-malum-and-pectin-tools-use-custom-metal-drivers-and-kernelcache-translation-no-emulation-required",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T14:30:00+00:00",
    "summary": "A duo of open-source tools, called Project Malum and Pectin, can install and run macOS 27.2.1 directly on a Raspberry Pi 5, Compute Module 5 (IO Board), or Pi 500+ through kernelcache translation and "
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-startup-crams-26-4b-reasoning-model-into-4-8gb-file-for-fanless-macbook-air-and-8gb-nvidia-gpus-neutrino-2-hits-102-tokens-per-second-but-early-testers-report-endless-loops",
    "domain": "AI 算力 / 半导体",
    "title": "AI startup crams 26.4B reasoning model into 4.8GB file for fanless MacBook Air and 8GB Nvidia GPUs",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-startup-crams-26-4b-reasoning-model-into-4-8gb-file-for-fanless-macbook-air-and-8gb-nvidia-gpus-neutrino-2-hits-102-tokens-per-second-but-early-testers-report-endless-loops",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T14:00:00+00:00",
    "summary": "Fermion Research’s Neutrino-2 shrinks Thinking Machines Lab’s Inkling 2 Mini to 4.8GB, small enough for a 16GB MacBook Air."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/china-threatens-shutdowns-and-10x-fines-for-rare-earth-quota-violators-as-it-girds-for-retaliation-against-us-chip-curbs-miit-standardizes-penalties-nationwide-to-curb-off-channel-supply",
    "domain": "AI 算力 / 半导体",
    "title": "China threatens shutdowns and 10x fines for rare earth quota violators as it girds for retaliation against US chip curbs",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/china-threatens-shutdowns-and-10x-fines-for-rare-earth-quota-violators-as-it-girds-for-retaliation-against-us-chip-curbs-miit-standardizes-penalties-nationwide-to-curb-off-channel-supply",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T13:30:00+00:00",
    "summary": "Companies that exceed rare earth quotas by over 30% face shutdowns in China as CCP tightens regulations."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/score-a-bambu-lab-3d-printer-before-the-year-is-out-with-these-holiday-sale-discounts-starting-from-usd199-popular-models-like-the-p1s-and-a1-mini-on-sale-with-up-to-35-percent-off-consumables-while-stock-lasts",
    "domain": "AI 算力 / 半导体",
    "title": "Score a Bambu Lab 3D printer before the year is out with these holiday sale discounts, starting from $199",
    "url": "https://www.tomshardware.com/3d-printing/score-a-bambu-lab-3d-printer-before-the-year-is-out-with-these-holiday-sale-discounts-starting-from-usd199-popular-models-like-the-p1s-and-a1-mini-on-sale-with-up-to-35-percent-off-consumables-while-stock-lasts",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T13:00:00+00:00",
    "summary": "With 2026 nearly over, you've still got time to pick up a Bambu Lab 3D printer before the new year at a discounted price, with printers starting from $199."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/new-game-boy-cartridge-that-turns-retro-handheld-into-mp3-music-player-hits-kickstarter-usd99-anyway-packs-a-3-5-mm-jack-microsd-slot-album-art-display-and-beat-matching-mini-game",
    "domain": "AI 算力 / 半导体",
    "title": "New Game Boy cartridge that turns retro handheld into MP3 music player hits Kickstarter",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/new-game-boy-cartridge-that-turns-retro-handheld-into-mp3-music-player-hits-kickstarter-usd99-anyway-packs-a-3-5-mm-jack-microsd-slot-album-art-display-and-beat-matching-mini-game",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T12:40:00+00:00",
    "summary": "This cartridge lets you load up your music library into a microSD card to play your favorite tunes on the retro handheld."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpu-drivers/nvidia-engineer-rejects-free-geforce-gpu-sharing-driver-for-the-linux-kernel-calls-its-developers-email-nonsensical-llm-word-salad-open-iov-dev-alleges-conflict-of-interest-is-told-to-stop-harassing-this-project",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia engineer rejects free GeForce GPU-sharing driver for the Linux kernel, calls its developer’s email ‘nonsensical LLM word salad’",
    "url": "https://www.tomshardware.com/pc-components/gpu-drivers/nvidia-engineer-rejects-free-geforce-gpu-sharing-driver-for-the-linux-kernel-calls-its-developers-email-nonsensical-llm-word-salad-open-iov-dev-alleges-conflict-of-interest-is-told-to-stop-harassing-this-project",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T12:15:00+00:00",
    "summary": "Nova maintainer Alexandre Courbot rejects Open-IOV’s in-kernel GPU-sharing driver for GeForce cards, saying it belongs in user space."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/windows/windows-11-gets-linux-inspired-verbose-boot-and-shutdown-logging-via-new-ntdev-mod-tool-replaces-startup-logo-with-deeper-real-time-diagnostics-than-stock-windows",
    "domain": "AI 算力 / 半导体",
    "title": "Windows 11 gets Linux-inspired verbose boot and shutdown logging via new NTDEV mod",
    "url": "https://www.tomshardware.com/software/windows/windows-11-gets-linux-inspired-verbose-boot-and-shutdown-logging-via-new-ntdev-mod-tool-replaces-startup-logo-with-deeper-real-time-diagnostics-than-stock-windows",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T11:50:00+00:00",
    "summary": "New verbose Windows 11 tool shows 'everything happening behind it, from the power button to the desktop and back again, on a real boot log.'"
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/pc-gaming/gta-6-pc-mod-slashes-load-times-by-67-percent-from-38-3-to-12-5-seconds-update-works-on-vodka-and-larp-more-better-launchers-allows-you-to-jump-into-game-in-under-13-seconds",
    "domain": "AI 算力 / 半导体",
    "title": "GTA 6 PC mod slashes load times by 67% from 38.3 to 12.5 seconds",
    "url": "https://www.tomshardware.com/video-games/pc-gaming/gta-6-pc-mod-slashes-load-times-by-67-percent-from-38-3-to-12-5-seconds-update-works-on-vodka-and-larp-more-better-launchers-allows-you-to-jump-into-game-in-under-13-seconds",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T11:25:00+00:00",
    "summary": "The Faster Startup Version mod cuts some of the game's unnecessary loading features to reduce loading time by more than 20 seconds."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/3d-printer-running-doom-3-at-30-fps-is-a-different-kind-of-3dbenchy-snapmakers-arm-mali-g52-gpu-powers-built-in-480-x-320-display-quake-iii-and-diablo-also-playable-via-usb-controller",
    "domain": "AI 算力 / 半导体",
    "title": "3D printer running Doom 3 at 30 FPS is a different kind of 3DBenchy",
    "url": "https://www.tomshardware.com/3d-printing/3d-printer-running-doom-3-at-30-fps-is-a-different-kind-of-3dbenchy-snapmakers-arm-mali-g52-gpu-powers-built-in-480-x-320-display-quake-iii-and-diablo-also-playable-via-usb-controller",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T11:00:00+00:00",
    "summary": "Firmware developers have enabled a whole new level of 3D printer benchmarking after they shared the code to run classic PC games like Doom 3, Quake III, and Diablo with Hellfire on their 3D printer’s "
  },
  {
    "id": "rss:https://www.tomshardware.com/maker-stem/battery-free-holiday-card-lights-up-21-charlieplexed-leds-using-only-your-phones-nfc-complete-with-a-hidden-android-easter-egg-and-custom-web-message",
    "domain": "AI 算力 / 半导体",
    "title": "Battery-free holiday card lights up 21 Charlieplexed LEDs using only your phone's NFC",
    "url": "https://www.tomshardware.com/maker-stem/battery-free-holiday-card-lights-up-21-charlieplexed-leds-using-only-your-phones-nfc-complete-with-a-hidden-android-easter-egg-and-custom-web-message",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T10:30:00+00:00",
    "summary": "Holiday card with 21 LED blinkenlights powers up with only NFC scanning — complete with customized digital message"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/drones/homemade-1-640ft-range-microwave-drone-defense-system-costs-just-usd270-to-make-video-demonstrates-large-contraption-downing-four-quadcopters",
    "domain": "AI 算力 / 半导体",
    "title": "Homemade 1,640ft-range microwave drone defense system costs just $270 to make",
    "url": "https://www.tomshardware.com/tech-industry/drones/homemade-1-640ft-range-microwave-drone-defense-system-costs-just-usd270-to-make-video-demonstrates-large-contraption-downing-four-quadcopters",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T15:28:06+00:00",
    "summary": "Tech Ingredients democratizes drone defense with a homemade drone killer that costs around $270 in total to put together."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/the-uks-best-boxing-day-tech-deals-at-amazon-argos-currys-very-and-more-huge-price-drops-on-gaming-pcs-3d-printers-laptops-and-peripherals",
    "domain": "AI 算力 / 半导体",
    "title": "The best Boxing Day tech deals at Amazon UK, Argos, Currys, Very, and more",
    "url": "https://www.tomshardware.com/pc-components/the-uks-best-boxing-day-tech-deals-at-amazon-argos-currys-very-and-more-huge-price-drops-on-gaming-pcs-3d-printers-laptops-and-peripherals",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T15:00:00+00:00",
    "summary": "Christmas gifting may be over with, so you can now guilt-free secure yourself a Boxing Day tech deal. Here's a list of the best discounts from retailers including UK outlets such as Amazon, Currys, Ar"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ram/teamgroup-t-force-delta-rgb-ddr5-6400-c32-2x16gb-review",
    "domain": "AI 算力 / 半导体",
    "title": "TeamGroup T-Force Delta RGB DDR5-6400 C32 2x16GB review: The RGB diffuser is not the only bright spot",
    "url": "https://www.tomshardware.com/pc-components/ram/teamgroup-t-force-delta-rgb-ddr5-6400-c32-2x16gb-review",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T15:00:00+00:00",
    "summary": "The T-Force Delta RGB DDR5-6400 C32 is a new memory kit that hit the market. Can it outperform the existing competition?"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/japanese-residents-sue-over-170-foot-tall-data-center-in-neighborhood-demand-it-be-classified-as-a-factory-residents-complain-about-black-smoke-and-heat-but-govt-leaves-judgment-call-to-developers-others",
    "domain": "AI 算力 / 半导体",
    "title": "Japanese residents sue over 170-foot-tall data center in neighborhood, demand it be classified as a factory",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/japanese-residents-sue-over-170-foot-tall-data-center-in-neighborhood-demand-it-be-classified-as-a-factory-residents-complain-about-black-smoke-and-heat-but-govt-leaves-judgment-call-to-developers-others",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T14:30:00+00:00",
    "summary": "Inzai City residents are suing the private company that approved the project, arguing that these are factories and shouldn't be placed near homes."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/storage/media-maker-maxell-cheers-47-percent-boom-in-cd-and-dvd-sales-iconic-blank-media-maker-is-also-on-the-lookout-for-good-news-about-cassettes-blu-rays-and-flash-drives",
    "domain": "AI 算力 / 半导体",
    "title": "Media maker Maxell cheers 47% boom in CD and DVD sales",
    "url": "https://www.tomshardware.com/pc-components/storage/media-maker-maxell-cheers-47-percent-boom-in-cd-and-dvd-sales-iconic-blank-media-maker-is-also-on-the-lookout-for-good-news-about-cassettes-blu-rays-and-flash-drives",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T14:00:00+00:00",
    "summary": "Iconic blank media mogul Maxell has taken to social media to cheer a reported boom in the sales of CDs and DVDs, which are as much as 47% up according to a large UK charity."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/streamer-clones-unreleased-indie-game-with-claude-in-20-minutes-spurring-backlash-what-if-i-stole-this-guys-game-dev-fears-more-ai-copycats-will-follow",
    "domain": "AI 算力 / 半导体",
    "title": "Streamer clones unreleased indie game with Claude in 20 minutes, spurring backlash",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/streamer-clones-unreleased-indie-game-with-claude-in-20-minutes-spurring-backlash-what-if-i-stole-this-guys-game-dev-fears-more-ai-copycats-will-follow",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T13:29:07+00:00",
    "summary": "xQc rips off an upcoming Steam game using Claude and has the original game's indie developer \"disappointed and stressed out\""
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/nepal-based-ai-lab-squeezes-a-text-to-speech-model-into-a-single-qr-code-all-2-795-bytes-load-from-the-square-itself-with-no-model-download",
    "domain": "AI 算力 / 半导体",
    "title": "AI lab crams an entire text-to-speech AI into a 2,795-byte QR code",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/nepal-based-ai-lab-squeezes-a-text-to-speech-model-into-a-single-qr-code-all-2-795-bytes-load-from-the-square-itself-with-no-model-download",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T13:00:00+00:00",
    "summary": "Ampixa Labs has fit its open-source sanoTTS text-to-speech model, all 8,979 parameters of it, into one 2,795-byte QR code."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/trump-to-sign-sweeping-ai-chip-and-tool-export-bill-despite-economic-warnings-calls-it-unnecessary-as-china-threatens-resolute-countermeasures",
    "domain": "AI 算力 / 半导体",
    "title": "Trump to sign sweeping AI chip and tool export bill despite economic warnings",
    "url": "https://www.tomshardware.com/tech-industry/policy/trump-to-sign-sweeping-ai-chip-and-tool-export-bill-despite-economic-warnings-calls-it-unnecessary-as-china-threatens-resolute-countermeasures",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T12:37:27+00:00",
    "summary": "President Trump said that the bill would hurt the U.S. economy."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/worlds-largest-chip-is-wearing-out-far-faster-than-cerebras-told-investors-lawsuit-alleges-short-seller-pegs-real-lifespan-at-1-5-to-2-5-years-wafer-scale-system-measured-idling-at-80-percent-of-its-rated-power-versus-20-percent-for-nvidia-gpus",
    "domain": "AI 算力 / 半导体",
    "title": "World’s largest AI chip is wearing out far faster than Cerebras told investors, lawsuit alleges",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/worlds-largest-chip-is-wearing-out-far-faster-than-cerebras-told-investors-lawsuit-alleges-short-seller-pegs-real-lifespan-at-1-5-to-2-5-years-wafer-scale-system-measured-idling-at-80-percent-of-its-rated-power-versus-20-percent-for-nvidia-gpus",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T12:30:00+00:00",
    "summary": "A lawsuit alleges that Cerebras’ wafer-scale AI chips wear out far faster than its IPO filings represented."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/apparent-factory-blunder-left-plastic-on-radeon-viis-thermal-pads-for-seven-years-film-printed-with-remove-was-behind-an-intact-amd-warranty-sticker",
    "domain": "AI 算力 / 半导体",
    "title": "Seven-year-old Radeon VII still had 'REMOVE' plastic stuck to its VRM thermal pads",
    "url": "https://www.tomshardware.com/pc-components/gpus/apparent-factory-blunder-left-plastic-on-radeon-viis-thermal-pads-for-seven-years-film-printed-with-remove-was-behind-an-intact-amd-warranty-sticker",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T12:00:00+00:00",
    "summary": "One Reddit user took apart a used AMD Radeon VII from eBay and found factory plastic film still on its thermal pads."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/linux/amd-zen-1-to-zen-4-cpus-to-get-performance-boost-after-67-lines-of-linux-code-deleted-certain-memory-operations-up-to-8-percent-faster-with-no-new-code-added",
    "domain": "AI 算力 / 半导体",
    "title": "AMD Zen 1 to Zen 4 CPUs to get performance boost after 67 lines of Linux code deleted",
    "url": "https://www.tomshardware.com/software/linux/amd-zen-1-to-zen-4-cpus-to-get-performance-boost-after-67-lines-of-linux-code-deleted-certain-memory-operations-up-to-8-percent-faster-with-no-new-code-added",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T11:44:57+00:00",
    "summary": "Linux 7.5 is set to benefit from a patch that makes certain memory management operations up to 8% faster on AMD Zen CPUs."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/windows/microsoft-paywalls-notepads-seven-ai-tools-and-paints-image-creator-plans-start-at-usd9-99-per-month-while-generative-erase-stays-free",
    "domain": "AI 算力 / 半导体",
    "title": "Microsoft paywalls Notepad's seven AI tools and Paint's Image Creator",
    "url": "https://www.tomshardware.com/software/windows/microsoft-paywalls-notepads-seven-ai-tools-and-paints-image-creator-plans-start-at-usd9-99-per-month-while-generative-erase-stays-free",
    "source": "Chandraveer Mathur",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T11:30:00+00:00",
    "summary": "Windows Notepad and Paint now demand a Microsoft 365 subscription in addition to being a signed-in user"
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
    "title": "Nvidia AI chips hit glut in the wake of fresh US government restrictions",
    "url": "https://www.tomshardware.com/pc-components/gpus/nvidia-ai-chips-hit-glut-in-the-wake-of-fresh-us-government-restrictions-used-market-shocked-with-fewer-customers-to-buy-servers",
    "source": "Chandraveer Mathur",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-24T21:30:00+00:00",
    "summary": "New government restrictions on AI chip exports have created a sudden high-supply window for Nvidia chips, disrupting operations for resellers and brokers who'd export chips to Chinese companies."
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
    "points": 491,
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
    "id": "rss:https://www.theverge.com/report/1062338/deep-sea-mining-battery-minerals-tmc-trump-baaja-permit",
    "domain": "大厂 AI 动态",
    "title": "One company says Congress just gave it a green light for deep-sea mining",
    "url": "https://www.theverge.com/report/1062338/deep-sea-mining-battery-minerals-tmc-trump-baaja-permit",
    "source": "Justine Calma",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T13:00:00+00:00",
    "summary": "The Trump administration just certified one company's plans to mine the deep sea, the latest step in a contentious saga over what rules would govern such an endeavor. Democrats and lawmakers from othe"
  },
  {
    "id": "rss:https://www.theverge.com/transportation/1061145/europe-evs-bmw-ix3-mercedes-glc-us-tariffs",
    "domain": "大厂 AI 动态",
    "title": "Europe finally builds world-class EVs — but will Americans pay the price?",
    "url": "https://www.theverge.com/transportation/1061145/europe-evs-bmw-ix3-mercedes-glc-us-tariffs",
    "source": "Andrew J. Hawkins",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T12:00:00+00:00",
    "summary": "Driven gently, the 2027 BMW iX3 50 xDrive can range for a class-whipping 430 miles in the real world, about 130 more than a Tesla Model Y Performance - enough for useful extra hours on the road before"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1060515/meta-instagram-adam-mosseri-negroni",
    "domain": "大厂 AI 动态",
    "title": "I tried Adam Mosseri’s $300 Negroni and unfortunately it’s very good",
    "url": "https://www.theverge.com/tech/1060515/meta-instagram-adam-mosseri-negroni",
    "source": "Allison Johnson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T13:00:00+00:00",
    "summary": "I was tapping idly through Instagram stories earlier this year when a Negroni recipe stopped me in my tracks. Adam Mosseri, Meta's head of Instagram, was the author of the post. He and his friends, it"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1057707/jensen-huang-founder-myth",
    "domain": "大厂 AI 动态",
    "title": "Jensen Huang and the dark side of the founder myth",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1057707/jensen-huang-founder-myth",
    "source": "Elizabeth Lopatto",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T12:00:00+00:00",
    "summary": "It was such a transparently bad idea to put Jensen Huang back in charge of Nvidia that I was amused that anyone would advocate for it, and surprised the board actually did it. But Huang himself wanted"
  },
  {
    "id": "rss:https://www.theverge.com/transportation/1058612/vw-china-ev-crisis-western-automakers-warning",
    "domain": "大厂 AI 动态",
    "title": "Volkswagen is the canary in China’s automotive coal mine",
    "url": "https://www.theverge.com/transportation/1058612/vw-china-ev-crisis-western-automakers-warning",
    "source": "Tim Stevens",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T12:00:00+00:00",
    "summary": "Volkswagen Group is in crisis right now. The German auto giant is reeling from a $6.5 billion quarterly loss - and facing an existential threat that money alone can't fix. Some have even questioned wh"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/26/north-korean-crypto-hacks-are-reportedly-powered-by-ai-and-social-engineering/",
    "domain": "大厂 AI 动态",
    "title": "North Korean crypto hacks are reportedly powered by AI and social engineering",
    "url": "https://techcrunch.com/2026/12/26/north-korean-crypto-hacks-are-reportedly-powered-by-ai-and-social-engineering/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T21:30:32+00:00",
    "summary": "vEen before a $6.3 billion hack prompted Binance to pause withdrawals for several days this fall, North Korean hackers had reportedly compromised the computers of at least five workers at the crypto e"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/26/its-a-tough-time-for-influencers/",
    "domain": "大厂 AI 动态",
    "title": "It’s a tough time for influencers",
    "url": "https://techcrunch.com/2026/12/26/its-a-tough-time-for-influencers/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T20:56:38+00:00",
    "summary": "There’s been a sharp downturn in the financial prospects for most influencers."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/26/study-finds-ai-chatbots-abandon-safe-medical-advice-when-users-push-back/",
    "domain": "大厂 AI 动态",
    "title": "Study finds AI chatbots abandon safe medical advice when users push back",
    "url": "https://techcrunch.com/2026/12/26/study-finds-ai-chatbots-abandon-safe-medical-advice-when-users-push-back/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T18:25:12+00:00",
    "summary": "While AI chatbots can offer solid medical advice when first asked, they will often abandon that advice in the face of user resistance, according to a new study."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/26/the-17-top-automotive-transportation-space-and-defense-tech-startups-from-disrupt-startup-battlefield/",
    "domain": "大厂 AI 动态",
    "title": "The 17 top automotive, transportation, space, and defense tech startups from Disrupt Startup Battlefield",
    "url": "https://techcrunch.com/2026/12/26/the-17-top-automotive-transportation-space-and-defense-tech-startups-from-disrupt-startup-battlefield/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T16:00:00+00:00",
    "summary": "Every year, TechCrunch’s Startup Battlefield pitch contest draws thousands of applicants. Here is the full list of the auto/transportation and space Startup Battlefield 200 selectees, along with a not"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/26/the-18-top-ag-food-energy-and-clean-tech-startups-from-disrupt-startup-battlefield/",
    "domain": "大厂 AI 动态",
    "title": "The 18 top ag, food, energy, and clean tech startups from Disrupt Startup Battlefield",
    "url": "https://techcrunch.com/2026/12/26/the-18-top-ag-food-energy-and-clean-tech-startups-from-disrupt-startup-battlefield/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T15:00:00+00:00",
    "summary": "Every year, TechCrunch’s Startup Battlefield pitch contest draws thousands of applicants. Here are the best startups in the food/agtech and clean energy categories."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/25/meet-the-new-european-unicorns-of-2026/",
    "domain": "大厂 AI 动态",
    "title": "A look back at the European unicorns of 2026",
    "url": "https://techcrunch.com/2026/12/25/meet-the-new-european-unicorns-of-2026/",
    "source": "Anna Heim",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T23:45:00+00:00",
    "summary": "57 new unicorns were born out of Europe in 2026 — more than one a week."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/",
    "domain": "大厂 AI 动态",
    "title": "2026 was the year AI pace-quitting became a thing",
    "url": "https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/",
    "source": "Rebecca Bellan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T23:25:29+00:00",
    "summary": "Forget rage-quitting — AI researchers are pace-quitting over fears that development is outstripping safety, fueling a growing push for regulation that could reshape the race toward superintelligence i"
  },
  {
    "id": "rss:https://arstechnica.com/gadgets/2026/12/my-smoke-alarm-expired-like-a-carton-of-milk-your-holiday-gadgets-dont-have-to/",
    "domain": "大厂 AI 动态",
    "title": "My smoke alarm expired like a carton of milk—your holiday gadgets don’t have to",
    "url": "https://arstechnica.com/gadgets/2026/12/my-smoke-alarm-expired-like-a-carton-of-milk-your-holiday-gadgets-dont-have-to/",
    "source": "Aakash Gautam, The Converstation",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T11:00:28+00:00",
    "summary": "This holiday season, give the gift of repairability."
  },
  {
    "id": "rss:https://www.producthunt.com/products/traversal-remote-desktop",
    "domain": "大厂 AI 动态",
    "title": "Traversal: Remote Desktop",
    "url": "https://www.producthunt.com/products/traversal-remote-desktop",
    "source": "nicholas",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T16:39:03+00:00",
    "summary": "Remote Desktop for Mac on iPhone Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/t3-code",
    "domain": "大厂 AI 动态",
    "title": "T3 Code v0.1.18",
    "url": "https://www.producthunt.com/products/t3-code",
    "source": "Nico Lumma",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T08:41:55+00:00",
    "summary": "Run all your coding agents from one open source app Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/blood-browser",
    "domain": "大厂 AI 动态",
    "title": "Blood Browser",
    "url": "https://www.producthunt.com/products/blood-browser",
    "source": "Yahia Bakour",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T04:13:34+00:00",
    "summary": "A 26 MB headless browser written from scratch in Blood Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/kineforge-walker",
    "domain": "大厂 AI 动态",
    "title": "KineForge Walker",
    "url": "https://www.producthunt.com/products/kineforge-walker",
    "source": "Illia Ovcharenko",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T08:33:41+00:00",
    "summary": "Watch a small robot learn to walk, live in your browser Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/whatthefuck-in",
    "domain": "大厂 AI 动态",
    "title": "whatthefuck.in",
    "url": "https://www.producthunt.com/products/whatthefuck-in",
    "source": "Jenil Bhalala",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T16:46:28+00:00",
    "summary": "Everyday things, cut in half. A new chart every day. Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/reverse-api-engineer",
    "domain": "大厂 AI 动态",
    "title": "Reverse API Engineer",
    "url": "https://www.producthunt.com/products/reverse-api-engineer",
    "source": "Nico Lumma",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T08:41:59+00:00",
    "summary": "Turn websites into typed API clients Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/elevenlabs-academy",
    "domain": "大厂 AI 动态",
    "title": "ElevenLabs Voice Design v4",
    "url": "https://www.producthunt.com/products/elevenlabs-academy",
    "source": "Shivam👾",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T08:17:42+00:00",
    "summary": "Create realistic AI voices from a simple text description Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/tower-of-hn",
    "domain": "大厂 AI 动态",
    "title": "Tower of HN",
    "url": "https://www.producthunt.com/products/tower-of-hn",
    "source": "Rounak Datta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T05:57:05+00:00",
    "summary": "Walk into Hacker News and hear the comments out loud Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/learning-loop-lab",
    "domain": "大厂 AI 动态",
    "title": "Learning Loop Lab",
    "url": "https://www.producthunt.com/products/learning-loop-lab",
    "source": "Nguyen Anh Duc",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T18:28:51+00:00",
    "summary": "AI with moving diagrams Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/google-flow",
    "domain": "大厂 AI 动态",
    "title": "Google Flow Agent",
    "url": "https://www.producthunt.com/products/google-flow",
    "source": "Kshitij Mishra",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T12:39:59+00:00",
    "summary": "Make a 60-second video with voice and music in one chat Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/stitch-by-google",
    "domain": "大厂 AI 动态",
    "title": "Google Stitch Skills",
    "url": "https://www.producthunt.com/products/stitch-by-google",
    "source": "Shivam👾",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T19:48:52+00:00",
    "summary": "Give AI coding agents the power of Google Stitch Discussion | Link"
  },
  {
    "id": "rss:https://sspai.com/post/121442",
    "domain": "大厂 AI 动态",
    "title": "都在劝你「睡大觉」等更强的 AI，年轻人真能躺平吗？",
    "url": "https://sspai.com/post/121442",
    "source": "玉树芝兰",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T07:30:07+00:00",
    "summary": "AI 会变成一个越来越大的乘数；而决定这道乘法最终能把你带向何方的，终究是乘号另一边的那个你自己查看全文"
  },
  {
    "id": "rss:https://sspai.com/post/121563",
    "domain": "大厂 AI 动态",
    "title": "99 元，给新的一年留一点惊喜",
    "url": "https://sspai.com/post/121563",
    "source": "什么陈",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T04:01:08+00:00",
    "summary": "我们又挑了四件好玩的小东西，组成了年前的最后一波盲盒：「少数派新年数码盲盒」。查看全文"
  },
  {
    "id": "rss:https://sspai.com/post/121577",
    "domain": "大厂 AI 动态",
    "title": "本周看什么 | 最近值得一看的 10 部作品",
    "url": "https://sspai.com/post/121577",
    "source": "少数派编辑部",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-25T10:03:41+00:00",
    "summary": "☕️TL;DR近期佳作推荐：[电影]以他人之名、[电影]克里夫·布斯的惊险再冒险、[电影]古宅老友记：巴顿庄园鬼上身、[电影]雷·古恩：黑暗星城、[美剧]哈利·波特与魔法石、[澳大利亚]哈米什谜案、[ ...查看全文"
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
    "points": 133,
    "published_at": "2026-12-22T21:57:43+00:00",
    "summary": ""
  },
  {
    "id": "hn:51055881",
    "domain": "金融",
    "title": "Tell HN: Tesla is installing Grok in Tesla cars. I don't want that shit",
    "url": "https://news.ycombinator.com/item?id=51055881",
    "source": "dogscatstrees",
    "platform": "hackernews",
    "points": 55,
    "published_at": "2026-12-26T00:55:47+00:00",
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
