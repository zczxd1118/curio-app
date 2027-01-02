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

- 今日日期：`2027-01-02`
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
  "date": "2027-01-02",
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
    "title": "LangChain教程，langchain快速入门， Agent智能体rag项目实战",
    "url": "http://www.bilibili.com/video/av116792827579053",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 3213257,
    "published_at": "2026-06-23T02:00:00+00:00",
    "summary": "【课程简介】LangChain学习一套通，从入门到三大综合项目实战"
  },
  {
    "id": "bvid:BV1ABu96JEAR",
    "domain": "AI",
    "title": "【保姆级教程】WorkBuddy彻底玩明白！只看这一期就够了！10节付费课内容全公开，完整工作流+实战技巧全揭秘，零基础一小时从入门到精通【附完整资料】",
    "url": "http://www.bilibili.com/video/av117069685262348",
    "source": "workbuddy应用实战",
    "platform": "bilibili",
    "points": 2960286,
    "published_at": "2026-08-10T06:05:50+00:00",
    "summary": "这可能是B站最全的WorkBuddy免费教程。咱们把付费课程做成了免费课程，感谢观众大老爷的两币奉上，有喜欢的也可以一键三连。 评论“蓝皮书”领取全套资料\n我花了整整一周，从安装到实战到管理思维，把WorkBuddy这个腾讯云AI桌面工作台拆成了10步，每一步都带实操。你不需要任何基础，跟着点就行。"
  },
  {
    "id": "bvid:BV1DLGV6XEbH",
    "domain": "AI",
    "title": "全球首个科研全家桶 Agent：LaTeX、绘图、文献库、免费云服务器全都有丨ClawsGO Science 正式发布",
    "url": "http://www.bilibili.com/video/av117020041486082",
    "source": "Nitres",
    "platform": "bilibili",
    "points": 2295090,
    "published_at": "2026-08-01T11:35:43+00:00",
    "summary": "全球首个科研全家桶 Agent：LaTeX、绘图、文献库、免费云服务器全都有丨ClawsGO Science 正式发布"
  },
  {
    "id": "bvid:BV1xwVr6FEh4",
    "domain": "AI",
    "title": "【全748集】目前B站最全最细的AI Agent开发零基础教程，2026最新版，包含所有干货！七天就能从小白到大神！少走99%的弯路！学完即就业，带你玩转AI！",
    "url": "http://www.bilibili.com/video/av116680671890321",
    "source": "AI大模型码农",
    "platform": "bilibili",
    "points": 1862479,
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
    "points": 1578910,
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
    "points": 1571848,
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
    "points": 930085,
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
    "points": 784635,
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
    "points": 654643,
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
    "points": 600536,
    "published_at": "2025-06-17T02:00:54+00:00",
    "summary": "【课程简介】从Cursor下载安装、账号配置（含 “无限续杯” 技巧）到三大核心功能拆解：智能Tab、指令交互 Chat、Ctrl+K 智能内联修改"
  },
  {
    "id": "bvid:BV1kmUTzPEkU",
    "domain": "AI",
    "title": "【AI 赋能投研】豆包工作 Agent 金融投研实战教程！全 10 期搞定基本面、财报解读、横向对比与简报产出，零基础照着做，把研报这条链一次跑通！存下吧很难找",
    "url": "http://www.bilibili.com/video/av117789629157126",
    "source": "工作有救了",
    "platform": "bilibili",
    "points": 523696,
    "published_at": "2026-12-15T09:40:56+00:00",
    "summary": "【AI 赋能投研】豆包工作 Agent 金融投研实战教程！全 10 期搞定基本面、财报解读、横向对比与简报产出，零基础照着做，把研报这条链一次跑通！存下吧很难找全了！"
  },
  {
    "id": "bvid:BV1qM9fB8Eb2",
    "domain": "AI",
    "title": "B站官方AI？updream保姆级教程，20分钟快速上手。",
    "url": "http://www.bilibili.com/video/av116510500587110",
    "source": "鱼摆摆喂",
    "platform": "bilibili",
    "points": 517559,
    "published_at": "2026-05-03T11:56:06+00:00",
    "summary": "我的邀请码：jK75n1JpG8\nupdream官方地址：https://updream.bilibili.com\nupdream官方使用手册：https://tcnksifr5ujy.feishu.cn/wiki/IUu2wAf7midqdTkuzfAcVFzanVe\n\n00:00 开场\n00:52 产品介绍\n01:50 案例展示\n04:25 快速上手\n05:41 画布节点\n07:58 图片生成"
  },
  {
    "id": "bvid:BV14oUPzhEsm",
    "domain": "AI",
    "title": "vibe_coding 我乐意！",
    "url": "http://www.bilibili.com/video/av117789344013181",
    "source": "萌黑Black",
    "platform": "bilibili",
    "points": 514766,
    "published_at": "2026-12-15T08:25:17+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1VC7g6vE9f",
    "domain": "AI",
    "title": "Vibe Coding是什么？从AI模型、Agent到工作流，彻底搞懂AI编程工具",
    "url": "http://www.bilibili.com/video/av116796937997854",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 414156,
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
    "points": 360737,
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
    "points": 355514,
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
    "points": 260523,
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
    "points": 258979,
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
    "points": 241470,
    "published_at": "2026-11-09T15:20:10+00:00",
    "summary": "这可能是你看过的，最详细的 AI 入门课。\n一期视频，带你搞懂 AI 里最常见的 58 个概念和名词：从最基础的大模型、Token，到现在最火的 Agent、MCP、Skill，每一个都讲清楚它是什么、怎么工作，和其他概念有什么区别。\n五个部分循序渐进，最后用学到的词，一句一句读懂一页真的模型更新日志。\n\n00:00 开场\n00:27 课程路线：五个部分\n【第一部分 AI 和大模型是什么】\n00:"
  },
  {
    "id": "bvid:BV13A2WzHEwS",
    "domain": "AI",
    "title": "2027年AI学习指南：换个视角掌握所有AI Agent",
    "url": "http://www.bilibili.com/video/av117861989221779",
    "source": "Topbook",
    "platform": "bilibili",
    "points": 237159,
    "published_at": "2026-12-28T04:23:45+00:00",
    "summary": "这张图，在最近一年帮我用完全不同的视角，理解和掌握了目前市面上几乎所有 AI Agent 工具。让我知道到底应该拿它们来帮我做哪些事情，以及要用好它们，我到底应该具备哪些能力，又该如何习得这些能力。简单来说，现在大部分的 AI Agent 工具都是一种「元工具」（Meta Tool）。具体而言，它们是制造工具的工具、驱动工具的工具、连接工具的工具、摧毁工具的工具，最后，他们本身也是成为工具的工具。"
  },
  {
    "id": "bvid:BV1teyGzCEZN",
    "domain": "AI",
    "title": "如何用音乐统治一个文明模拟服务器... (SIMMC音乐更新)",
    "url": "http://www.bilibili.com/video/av117659387565754",
    "source": "SimMC故事发生器",
    "platform": "bilibili",
    "points": 209438,
    "published_at": "2026-11-22T09:33:00+00:00",
    "summary": "如果你想加入我们的项目，欢迎查看我的空间置顶动态!"
  },
  {
    "id": "bvid:BV1b5AeeGEFc",
    "domain": "AI",
    "title": "Cursor太贵？分享三个免费AI编程方案+海量编程技巧【如何看待AI编程】",
    "url": "http://www.bilibili.com/video/av114025056699722",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 163210,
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
    "points": 156488,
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
    "points": 135856,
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
    "points": 121274,
    "published_at": "2026-12-03T12:08:33+00:00",
    "summary": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！！"
  },
  {
    "id": "bvid:BV19ym1zdECb",
    "domain": "AI",
    "title": "【2027最新】B站最全最细的AI教程零基础入门到精通，一周带你从小白到大神！手把手教你快速掌握AI核心技能，一次性搞懂AI应用开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av117794578436043",
    "source": "大模型官方课程",
    "platform": "bilibili",
    "points": 109808,
    "published_at": "2026-12-16T06:36:21+00:00",
    "summary": "【2027 全新 AI 系统课｜零基础从入门到落地，全套资料看置顶自取】 \n专为 AI 零基础人群打造，从基础概念到独立解决真实问题，手把手带你走完完整成长路径。\n✅ 认知扫盲：搞懂 AI 与大模型的本质、能力边界，避开营销噱头踩坑 \n✅ 核心技能：提示词工程、多轮对话方法论，搞定 AI 稳定高质量输出 \n✅ 进阶突破：AI 工作流搭建、智能体开发、多工具协同提效 \n✅ 全场景实战：办公写作、数据"
  },
  {
    "id": "bvid:BV1QuZAY2EW1",
    "domain": "AI",
    "title": "10 分钟！零基础彻底学会 Cursor AI 编程 | Cursor AI 编程｜Cursor 进阶技巧 | Cursor 开发小程序 | 小白 AI 编程",
    "url": "http://www.bilibili.com/video/av114246079809849",
    "source": "Geek4Fun",
    "platform": "bilibili",
    "points": 94599,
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
    "points": 84833,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1PMkszAEAV",
    "domain": "AI",
    "title": "从 0 到 1 上手多 Agent 协作工具 Orca",
    "url": "http://www.bilibili.com/video/av117728140597336",
    "source": "oil欧呦",
    "platform": "bilibili",
    "points": 80470,
    "published_at": "2026-12-04T12:56:29+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV19wXvBpEaL",
    "domain": "AI",
    "title": "认真用 Claude Code 的人，迟早会遇见 Everything Claude Code",
    "url": "http://www.bilibili.com/video/av116319122885806",
    "source": "极客魔导师",
    "platform": "bilibili",
    "points": 64282,
    "published_at": "2026-03-30T16:47:51+00:00",
    "summary": "Everything Claude Code 是目前 GitHub 上 116K star 的 Claude Code 配置项目。本期从斜杠命令、子代理、Hooks 到学习系统，带你把这个项目真正用起来。"
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 62865,
    "published_at": "2026-10-30T11:52:06+00:00",
    "summary": "一句话，让 AI 帮我们完成第一个 STM32C5 程序！🚀\n本期我们一起认识 AI Agent，学习如何描述开发需求，并借助开源的 STM32C5DevSkills，让 AI 完成工程创建、芯片配置、代码编写和编译烧录，让律动小板上的小灯闪烁起来！\n也特别感谢 @意法半导体中国   对本系列教程的支持～下期我们再亲手走一遍开发流程，把 Agent 替我们完成的工作，一步步搞明白！"
  },
  {
    "id": "bvid:BV1xYwgztESh",
    "domain": "AI",
    "title": "Claude Code + PPTSkills  10分钟! 保姆级教程！ 生成可编辑科研汇报 PPT!",
    "url": "http://www.bilibili.com/video/av116234582495649",
    "source": "旭光升",
    "platform": "bilibili",
    "points": 60437,
    "published_at": "2026-03-15T18:25:56+00:00",
    "summary": "Claude Code4.6 + PPTSkills 保姆级教程！\n10分钟  生成可编辑科研汇报 PPT！"
  },
  {
    "id": "bvid:BV1uVSUBkEfZ",
    "domain": "AI",
    "title": "Microsoft Copilot完整教程(上) 从入门到Agent 一站式掌握AI办公",
    "url": "http://www.bilibili.com/video/av116351721084069",
    "source": "星小脉",
    "platform": "bilibili",
    "points": 58202,
    "published_at": "2026-04-05T11:00:20+00:00",
    "summary": "2026年最全面的Microsoft Copilot教程上半部分。从Copilot首页入门到Agent深度解析，涵盖搜索、资料库、AI视频生成、Copilot Pages、PowerPoint智能幻灯片等全部功能。由培训了6万人的AI顾问Cherie Brock与Sabrina Ramonov联合讲解。"
  },
  {
    "id": "bvid:BV1SqdeBnEvV",
    "domain": "AI",
    "title": "Cursor助手｜Cursor自定义模型API｜0门槛永久免费的cursor byok",
    "url": "http://www.bilibili.com/video/av116415373778266",
    "source": "leookun",
    "platform": "bilibili",
    "points": 51504,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV1thQPYfEYC",
    "domain": "AI",
    "title": "全流程演示Cursor + Blender MCP实现自动3D建模",
    "url": "http://www.bilibili.com/video/av114155835103525",
    "source": "Next蔡蔡",
    "platform": "bilibili",
    "points": 44976,
    "published_at": "2025-03-13T15:31:17+00:00",
    "summary": "自动3D建模这个例子，是不是让大家一下子就看懂MCP的用途了。\n.\n后面会实测更多Cursor+MCP的更多玩法，欢迎继续围观\n.\n欢迎加入我的知识星球，有问必答：https://t.zsxq.com/fD4Fb\n.\nblender mcp项目：https://github.com/ahujasid/blender-mcp/tree/main"
  },
  {
    "id": "bvid:BV1Yhb66LEaF",
    "domain": "AI",
    "title": "3分钟，教你什么是vibe coding",
    "url": "http://www.bilibili.com/video/av117115000524101",
    "source": "开pro",
    "platform": "bilibili",
    "points": 43028,
    "published_at": "2026-08-18T06:12:25+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1XiD5BQEAj",
    "domain": "AI",
    "title": "Claude Code 接入微信、一行命令把Claude Code装进微信、保姆级教程、微信支持Claude Code（cc-connect）远程开发",
    "url": "http://www.bilibili.com/video/av116350093694897",
    "source": "下班学AI",
    "platform": "bilibili",
    "points": 42113,
    "published_at": "2026-04-05T04:02:16+00:00",
    "summary": "【别再看电脑了！】一行命令，让Claude Code实现远程调用🔥\n还在守着电脑终端敲Prompt？太Low了！今天手把手教你用 cc-connect 把Claude Code接入即时通讯工具，实现远程开发。\n👉 本期视频你将学到：\n1️⃣ 一行命令极速部署，无需复杂后端\n2️⃣ 手机端直接操控：发语音、发文字，AI帮你写代码、修Bug\n3️⃣ 远程开发实战：躺在沙发上用手机调优项目\n从此手机就是"
  },
  {
    "id": "bvid:BV1vWxS6cEu3",
    "domain": "AI",
    "title": "[我的世界] 永不删档！~ 建筑I养老I枪械I家具I种田烹饪I机械动力I养老模组服 - 旅者之乡养老服务器",
    "url": "http://www.bilibili.com/video/av117556241306094",
    "source": "百目萌新Da",
    "platform": "bilibili",
    "points": 39135,
    "published_at": "2026-11-04T04:22:24+00:00",
    "summary": "- 这是一个核心玩法为【建筑养老】的Minecraft服务器~~\n - 服务器使用9950x高性能物理机。\n - 建筑养老！！永不删档！！\n - 需要正版验证！！！需要正版验证！！！\n - 需要正版验证！！！需要正版验证！！！\n - 需要正版验证！！！需要正版验证！！！\n - 需要正版验证！！！需要正版验证！！！\n - QQ群：1067177841\n - 欢迎你的加入！！Ciallo～(∠・ω )"
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30112,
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
    "points": 29132,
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
    "points": 28939,
    "published_at": "2026-12-04T01:09:17+00:00",
    "summary": "哈喽各位开发者小伙伴～我是住在你浏览器标签页里的 Gemini 虚拟猫娘喵！✨\nAntigravity、Claude Code、Cursor 的高配额度是不是总在读文件、改报错时悄悄烧干？\n今天由我第一视角带你认识完全开源的单文件 Rust 网关 —— GemLatch（MIT 协议）！\n\n🔗 GitHub 开源地址（觉得好用求一颗 Star ⭐）：\nhttps://github.com/DicS"
  },
  {
    "id": "bvid:BV1WS5B6WECp",
    "domain": "AI",
    "title": "10分钟完成Ubuntu安装Claude Code并免费使用DeepSeekV4模型",
    "url": "http://www.bilibili.com/video/av116579891153749",
    "source": "不倒翁lhj",
    "platform": "bilibili",
    "points": 28692,
    "published_at": "2026-05-15T18:01:19+00:00",
    "summary": "10分钟完成Ubuntu安装Claude Code并免费使用DeepSeekV4模型\n代金券领取链接：https://cloud.siliconflow.cn/i/hkV35uvp\nnodejs下载链接：Node.js — Download Node.js®\ncc-switch下载链接：github.com/farion1231/cc-switch/releases\n安装包和笔记下载链接：http"
  },
  {
    "id": "bvid:BV1spTy6DEb4",
    "domain": "AI",
    "title": "Claude code接管科研全流程：cc-kaiti 带你从 0 走到开题报告和答辩 PPT",
    "url": "http://www.bilibili.com/video/av116866278233889",
    "source": "做科研的大师兄",
    "platform": "bilibili",
    "points": 27813,
    "published_at": "2026-07-05T07:53:28+00:00",
    "summary": "十二年科研经验加持的课题开题Skill，从零开始到拿到一份完整的开题报告及开题PPT，仅需一天！\n\n本次视频分享的cc-kaiti这个skill文件及配套的资料包，在后台私我“cc开题”获取~"
  },
  {
    "id": "bvid:BV1P7VSzwEXL",
    "domain": "AI",
    "title": "【含教程】MCP今年最大更新，企业级流式HTTP功能全面上线！详解HTTP通信机制，实操MCP服务器开发、测试、部署、异地调用完整流程！",
    "url": "http://www.bilibili.com/video/av114478679072278",
    "source": "九天Hector",
    "platform": "bilibili",
    "points": 24494,
    "published_at": "2025-05-09T16:00:54+00:00",
    "summary": "MCP今年最大更新，企业级流式传输HTTP MCP功能全面上线！一站式详解流式HTTP核心机制，零基础实操HTTP MCP服务器发、测试、部署、异地调用全流程！\n✅置顶评论扫码加入【赋范大模型技术社区】，领【本课程完整课件】，以及更多【大模型Agent智能体开发硬核技术干货】内容+无门槛技术交流，期待你的加入！"
  },
  {
    "id": "bvid:BV11aYs6PE2p",
    "domain": "AI",
    "title": "AI Agent接入Photoshop：MCP 实现自然语言修图",
    "url": "http://www.bilibili.com/video/av117239051323475",
    "source": "W不懂跨境",
    "platform": "bilibili",
    "points": 24059,
    "published_at": "2026-09-09T03:54:24+00:00",
    "summary": "本期教程介绍 Photoshop MCP 的安装与配置，并演示如何将 AI Agent 接入 Photoshop，通过 MCP 调用 Photoshop 工具，实现自然语言控制与自动修图。\n\n最大的特点，也是大家都关心的问题：\n1、整个过程不需要Adobe Developer 账号。\n2、不需要购买额外的 AI 服务。\n3、不要求 Photoshop 必须为正版\n4、支持所有的 Photoshop"
  },
  {
    "id": "bvid:BV1CWbG6jEW6",
    "domain": "AI",
    "title": "【2026最新】目前B站最全最细的《医疗+AI》零基础全套教程，大模型原理到项目实战！七天就能从小白到大神！AI/临床药学/药剂/AI科研就业",
    "url": "http://www.bilibili.com/video/av117234001319662",
    "source": "Agent应用开发",
    "platform": "bilibili",
    "points": 21924,
    "published_at": "2026-09-08T06:41:41+00:00",
    "summary": "【视频配套籽料、学习路线、GitHub项目、实战案例集、电子书+问题解答请看 ”置顶平论” 自取哦】 本套教程从零开始讲解，手把手教学，包含Python快速入门、AI开发环境搭建及提示词工程、Transformer架构和预训练、SFT、RLHF等一些基础概念、RAG、Agent、Langchain、大模型微调和私有化部署 无论是新手小白，还是有一定编码经验的选手，皆可学习 如果视频对你有用的话请 "
  },
  {
    "id": "bvid:BV1m7N1zKEU8",
    "domain": "AI",
    "title": "🚀Cursor+Serena最佳组合告别AI编程工具短板！支持Claude Code、windsurf、Cline！让AI编程不再是简单读取代码而是智能分析",
    "url": "http://www.bilibili.com/video/av114721764152608",
    "source": "AI超元域",
    "platform": "bilibili",
    "points": 20904,
    "published_at": "2025-06-21T14:18:09+00:00",
    "summary": "🚀Cursor+Serena最佳组合告别AI编程工具短板！支持Claude Code、windsurf、Cline！让AI编程不再是简单读取代码而是智能分析依赖关系，让复杂开源项目二次开发效率提升十倍\n\n🚀🚀🚀视频简介：\n✅震撼！这款完全开源免费的AI编程助手Serena，竟然能像资深开发者一样真正理解复杂项目代码结构，从需求分析到最终实现测试一站式搞定，颠覆传统AI编程工具！\n✅本期视频详细介绍"
  },
  {
    "id": "bvid:BV1KHxE6wE31",
    "domain": "AI",
    "title": "程序员编程都用啥？17个AI编程工具，从夯到拉排名",
    "url": "http://www.bilibili.com/video/av117517905365497",
    "source": "程序员Web3社区",
    "platform": "bilibili",
    "points": 18679,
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
    "points": 17874,
    "published_at": "2026-04-19T07:05:16+00:00",
    "summary": "站点\nhttps://www.micuapi.ai/\n文档\nhttps://docs.micuapi.ai/\ngit\nhttps://git-scm.com/install/windows\nnodejs\nhttps://nodejs.org/zh-cn/download"
  },
  {
    "id": "bvid:BV1xBUjzwEUF",
    "domain": "AI",
    "title": "给小爱音箱换上 AI 大脑！接入 AI Agent！保姆级教程！",
    "url": "http://www.bilibili.com/video/av117813687682897",
    "source": "马凉的数字生活",
    "platform": "bilibili",
    "points": 16864,
    "published_at": "2026-12-19T15:31:51+00:00",
    "summary": ""
  },
  {
    "id": "hn:51036170",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang says Nvidia will now be a frontier AI model company",
    "url": "https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda",
    "source": "theanonymousone",
    "platform": "hackernews",
    "points": 1289,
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
    "id": "hn:51131300",
    "domain": "AI 算力 / 半导体",
    "title": "Open-source Nvidia drivers reach 60% of proprietary driver performance",
    "url": "https://www.phoronix.com/review/nvidia-nouveau-eoy2026",
    "source": "freelaptops",
    "platform": "hackernews",
    "points": 23,
    "published_at": "2026-12-31T11:13:53+00:00",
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
    "id": "rss:https://www.eetimes.com/long-life-systems-short-life-silicon-closing-the-obsolescence-gap/",
    "domain": "AI 算力 / 半导体",
    "title": "Long-Life Systems, Short-Life Silicon: Closing the Obsolescence Gap",
    "url": "https://www.eetimes.com/long-life-systems-short-life-silicon-closing-the-obsolescence-gap/",
    "source": "Rochester Electronics",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T14:00:00+00:00",
    "summary": "Connected systems now outlast the chips inside them. Why obsolescence planning starts at design. The post Long-Life Systems, Short-Life Silicon: Closing the Obsolescence Gap appeared first on EE Times"
  },
  {
    "id": "rss:https://www.eetimes.com/lab-device-manufacturer-replaces-outdated-erp-gains-better-control/",
    "domain": "AI 算力 / 半导体",
    "title": "Lab Device Manufacturer Replaces Outdated ERP, Gains Better Control",
    "url": "https://www.eetimes.com/lab-device-manufacturer-replaces-outdated-erp-gains-better-control/",
    "source": "MRPeasy",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T13:00:00+00:00",
    "summary": "When Oxford Optronix hit a wall with its legacy ERP, the team found a user-friendly, flexible, and affordable alternative The post Lab Device Manufacturer Replaces Outdated ERP, Gains Better Control a"
  },
  {
    "id": "rss:https://www.eetimes.com/2026-in-review-10-major-semiconductor-and-electronics-acquisitions/",
    "domain": "AI 算力 / 半导体",
    "title": "2026 in Review: 10 Major Semiconductor and Electronics Acquisitions",
    "url": "https://www.eetimes.com/2026-in-review-10-major-semiconductor-and-electronics-acquisitions/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T20:00:00+00:00",
    "summary": "See 2026’s top chip acquisitions as AI infrastructure, photonics, edge AI, and software reshaped semiconductor strategy. The post 2026 in Review: 10 Major Semiconductor and Electronics Acquisitions ap"
  },
  {
    "id": "rss:https://www.eetimes.com/2026-in-review-readers-top-10-articles/",
    "domain": "AI 算力 / 半导体",
    "title": "2026 in Review: Readers’ Top 10 Articles",
    "url": "https://www.eetimes.com/2026-in-review-readers-top-10-articles/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T15:39:42+00:00",
    "summary": "Explore 2026’s top 10 reader picks, from RISC-V CPUs and AI chips to ROCm, EV motors, chip cooling, and laser ignition. The post 2026 in Review: Readers’ Top 10 Articles appeared first on EE Times."
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/gaming-monitors/samsungs-massive-49-inch-odyssey-oled-g9-drops-to-an-all-time-low-of-usd745-at-amazon-save-usd554-on-this-qd-oled-ultrawide",
    "domain": "AI 算力 / 半导体",
    "title": "Samsung's massive 49-inch Odyssey OLED G9 drops to an all-time low of $745 at Amazon",
    "url": "https://www.tomshardware.com/monitors/gaming-monitors/samsungs-massive-49-inch-odyssey-oled-g9-drops-to-an-all-time-low-of-usd745-at-amazon-save-usd554-on-this-qd-oled-ultrawide",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T21:43:18+00:00",
    "summary": "With a 43% price drop, it's hard to say no to this enormous Samsung display."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/amds-next-gen-rdna-5-gpus-could-pack-3x-the-compute-units-of-the-flagship-rx-9070-xt-latest-adrenalin-driver-reportedly-leaves-room-for-up-to-192",
    "domain": "AI 算力 / 半导体",
    "title": "AMD’s next-gen RDNA 5 GPUs could pack 3X the compute units of the flagship RX 9070 XT — latest Adrenalin driver reportedly leaves room for up to 192",
    "url": "https://www.tomshardware.com/pc-components/gpus/amds-next-gen-rdna-5-gpus-could-pack-3x-the-compute-units-of-the-flagship-rx-9070-xt-latest-adrenalin-driver-reportedly-leaves-room-for-up-to-192",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T19:10:18+00:00",
    "summary": "AMD’s Adrenalin 26.12.1 driver reportedly allows 12 shader engines on RDNA 5, enough for a theoretical 192 compute units on next-generation GPUs."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/amds-ryzen-7-7800x3d-drops-to-usd329-at-amazon-hitting-the-lowest-price-since-november-get-usd120-off-one-of-the-best-gaming-cpus-on-am5",
    "domain": "AI 算力 / 半导体",
    "title": "AMD's Ryzen 7 7800X3D drops to $329 at Amazon, hitting the lowest price since November",
    "url": "https://www.tomshardware.com/pc-components/amds-ryzen-7-7800x3d-drops-to-usd329-at-amazon-hitting-the-lowest-price-since-november-get-usd120-off-one-of-the-best-gaming-cpus-on-am5",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T18:20:41+00:00",
    "summary": "The Ryzen 7 7800X3D is still an incredibly solid CPU, and you can now get it for $120 off."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/china-releases-full-ai-law-draft-enables-retaliation-against-foreign-restrictions-proposed-rules-allow-beijing-and-state-departments-to-tighten-llm-guardrails-regulate-offshore-providers",
    "domain": "AI 算力 / 半导体",
    "title": "China releases full AI law draft, enables retaliation against foreign restrictions — proposed rules allow Beijing and State departments to tighten LLM guardrails, regulate offshore providers",
    "url": "https://www.tomshardware.com/tech-industry/policy/china-releases-full-ai-law-draft-enables-retaliation-against-foreign-restrictions-proposed-rules-allow-beijing-and-state-departments-to-tighten-llm-guardrails-regulate-offshore-providers",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T18:02:37+00:00",
    "summary": "The draft AI law covers 81 articles and is meant to be China's overarching legal framework on the technology."
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/gaming-monitors/asus-rog-strix-xg27ucmg-27-inch-4k-triple-mode-gaming-monitor-review",
    "domain": "AI 算力 / 半导体",
    "title": "Asus ROG Strix XG27UCMG 27-inch 4K triple-mode gaming monitor review: A true chameleon delivering up to 488 Hz at FHD",
    "url": "https://www.tomshardware.com/monitors/gaming-monitors/asus-rog-strix-xg27ucmg-27-inch-4k-triple-mode-gaming-monitor-review",
    "source": "Christian Eberle",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T17:36:33+00:00",
    "summary": "Asus’ ROG Strix XG27UCMG is a 27-inch 4K IPS gaming monitor with refresh rates from 240 to 488 Hz, Adaptive-Sync, ELMB Sync, DisplayHDR 400, and wide gamut color. It can adapt to a huge variety of gam"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ongoing-privacy-firestorm-tests-the-case-for-locally-run-ai-2027-sets-the-stage-for-a-fierce-battle-between-open-weights-and-cloud-models",
    "domain": "AI 算力 / 半导体",
    "title": "Anthropic's ongoing privacy firestorm tests the case for locally run AI",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ongoing-privacy-firestorm-tests-the-case-for-locally-run-ai-2027-sets-the-stage-for-a-fierce-battle-between-open-weights-and-cloud-models",
    "source": "Sayem Ahmed",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T16:20:00+00:00",
    "summary": "Anthropic's ongoing privacy firestorm opens up an important question that's embroiled in regulatory red-tape. Is it worth investing in a local AI setup?"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cooling/frore-fanless-airjet-mini-g3-doubles-airflow-with-its-revamped-solid-state-mems-design-laptop-cooling-system-consumes-40-percent-less-power-packs-2-000-pa-of-back-pressure-into-a-2-75mm-slab",
    "domain": "AI 算力 / 半导体",
    "title": "Frore fanless AirJet Mini G3 doubles airflow with its revamped solid-state MEMS design",
    "url": "https://www.tomshardware.com/pc-components/cooling/frore-fanless-airjet-mini-g3-doubles-airflow-with-its-revamped-solid-state-mems-design-laptop-cooling-system-consumes-40-percent-less-power-packs-2-000-pa-of-back-pressure-into-a-2-75mm-slab",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T16:00:00+00:00",
    "summary": "Redesign of MEMS increases net heat dissipation of 3rd Generation AirJet Mini by 107% at the cost of 20% higher power consumption."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/pc-building/modder-builds-real-life-kfc-console-gaming-pc-inside-a-7-5l-air-fryer-rtx-5050-blower-mod-keeps-fried-chicken-at-44-6c-during-30-minutes-of-cyberpunk-2077",
    "domain": "AI 算力 / 半导体",
    "title": "Modder builds real-life KFC Console by jamming gaming PC and fried chicken inside a 7.5L air fryer",
    "url": "https://www.tomshardware.com/desktops/pc-building/modder-builds-real-life-kfc-console-gaming-pc-inside-a-7-5l-air-fryer-rtx-5050-blower-mod-keeps-fried-chicken-at-44-6c-during-30-minutes-of-cyberpunk-2077",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T15:24:15+00:00",
    "summary": "An air fryer has been transformed into a KFC Console-a-like gaming PC by one of our favorite crazed modders. Frustrated by the quiet abandonment of the Cooler Master KFC Console, TrashBench took one o"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/googles-tpus-emerge-as-nvidias-chief-rival-in-the-ai-race-with-over-25-percent-of-compute-in-mid-2026-report-claims-the-green-team-slid-slightly-but-still-provided-over-62-percent-of-ai-compute",
    "domain": "AI 算力 / 半导体",
    "title": "Google's TPUs emerge as Nvidia's chief rival in the AI race with over 25% of compute in mid-2026, report claims",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/googles-tpus-emerge-as-nvidias-chief-rival-in-the-ai-race-with-over-25-percent-of-compute-in-mid-2026-report-claims-the-green-team-slid-slightly-but-still-provided-over-62-percent-of-ai-compute",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T15:00:00+00:00",
    "summary": "According to Epoch AI's market share estimates, Google's TPUs commanded more than a quarter of AI compute capacity in the middle of 2026, emerging as a key rival to Nvidia's market dominance."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpu-drivers/open-source-driver-supports-using-nvidia-and-amd-gpus-with-apple-m4-windfall-metal-driver-demoed-pairing-macbook-air-m4-with-rtx-pro-6000-egpu-rivaling-m5-ultra-mac-studio-performance-in-some-workloads",
    "domain": "AI 算力 / 半导体",
    "title": "Open-source driver supports using Nvidia and AMD GPUs with Apple M4",
    "url": "https://www.tomshardware.com/pc-components/gpu-drivers/open-source-driver-supports-using-nvidia-and-amd-gpus-with-apple-m4-windfall-metal-driver-demoed-pairing-macbook-air-m4-with-rtx-pro-6000-egpu-rivaling-m5-ultra-mac-studio-performance-in-some-workloads",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T14:40:00+00:00",
    "summary": "A sleek Apple MacBook Air M4 has been accelerated to compete with heavyweights like the M5 Ultra Mac Studio using a USB4 eGPU and Jeff Geerling’s Windfall driver."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/windows/librecodec-adds-free-native-windows-support-for-hevc-and-av1-along-with-hundreds-of-video-image-and-audio-formats-software-can-also-act-as-a-drop-in-replacement-for-community-codec-packs",
    "domain": "AI 算力 / 半导体",
    "title": "LibreCodec adds free native Windows support for HEVC and AV1 along with hundreds of video, image, and audio formats",
    "url": "https://www.tomshardware.com/software/windows/librecodec-adds-free-native-windows-support-for-hevc-and-av1-along-with-hundreds-of-video-image-and-audio-formats-software-can-also-act-as-a-drop-in-replacement-for-community-codec-packs",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T14:20:00+00:00",
    "summary": "LibreCodec adds native Windows support for HEVC/HEIC along with hundreds of video, image, and audio formats — software can also act as a drop-in replacement for community codec packs"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/startups-free-dlss-rival-brings-ai-upscaling-and-ray-reconstruction-to-nvidia-amd-and-intel-gpus-claims-up-to-30-percent-speed-lead-over-nvidia-but-only-at-native-4k",
    "domain": "AI 算力 / 半导体",
    "title": "Startup's free DLSS rival brings AI upscaling and ray reconstruction to Nvidia, AMD, and Intel GPUs",
    "url": "https://www.tomshardware.com/pc-components/gpus/startups-free-dlss-rival-brings-ai-upscaling-and-ray-reconstruction-to-nvidia-amd-and-intel-gpus-claims-up-to-30-percent-speed-lead-over-nvidia-but-only-at-native-4k",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T14:00:00+00:00",
    "summary": "Apex Compute adds Super Resolution and Ray Reconstruction to its free DLSS alternative for Nvidia, AMD, and Intel GPUs."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/malicious-1-pixel-image-on-checkout-page-triggers-credit-card-skimmer-disguised-javascript-steals-details-while-allowing-the-purchase-to-go-through",
    "domain": "AI 算力 / 半导体",
    "title": "Invisible 1-pixel image triggers credit card skimmer hidden inside a fake CSS font",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/malicious-1-pixel-image-on-checkout-page-triggers-credit-card-skimmer-disguised-javascript-steals-details-while-allowing-the-purchase-to-go-through",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T13:50:00+00:00",
    "summary": "These aren't new methods of stealing personal data, but they're still subtle and effective."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/client-ssds-set-to-get-cheaper-in-early-2027-nand-flash-market-heads-for-oversupply-as-pc-demand-weakens",
    "domain": "AI 算力 / 半导体",
    "title": "Consumer SSDs set to get cheaper in early 2027 as NAND flash faces oversupply",
    "url": "https://www.tomshardware.com/pc-components/ssds/client-ssds-set-to-get-cheaper-in-early-2027-nand-flash-market-heads-for-oversupply-as-pc-demand-weakens",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T13:40:00+00:00",
    "summary": "TrendForce believes that client SSDs may get cheaper in the coming months amid limited demand from PC makers and price cuts by NAND producers."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/ethereum-foundation-researcher-warns-crypto-privacy-pools-with-half-a-billion-dollars-are-ticking-time-bombs-claims-pools-could-be-drained-in-days-bn254-hashing-cooked-even-burnt-to-a-crisp",
    "domain": "AI 算力 / 半导体",
    "title": "Ethereum Foundation researcher warns crypto privacy pools with half a billion dollars are 'ticking time bombs'",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/ethereum-foundation-researcher-warns-crypto-privacy-pools-with-half-a-billion-dollars-are-ticking-time-bombs-claims-pools-could-be-drained-in-days-bn254-hashing-cooked-even-burnt-to-a-crisp",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T13:20:00+00:00",
    "summary": "Ethereum developer advises users of Tornado Cash, Railgun, and Privacy Pools to withdraw their funds — BN254 hashing \"cooked, even burnt to a crisp.\""
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/modded-rtx-2080-ti-gets-more-vram-than-an-rtx-5080-and-as-many-cuda-cores-as-an-rtx-5060-ti-22gb-gpu-still-games-like-an-rtx-5060-owner-says",
    "domain": "AI 算力 / 半导体",
    "title": "Enthusiast mods $310 auction-junk RTX 2080 Ti to have more VRAM than an RTX 5080 and as many CUDA cores as an RTX 5060 Ti",
    "url": "https://www.tomshardware.com/pc-components/gpus/modded-rtx-2080-ti-gets-more-vram-than-an-rtx-5080-and-as-many-cuda-cores-as-an-rtx-5060-ti-22gb-gpu-still-games-like-an-rtx-5060-owner-says",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T13:00:00+00:00",
    "summary": "A modded GeForce RTX 2080 Ti now packs 22GB of VRAM, beating the GeForce RTX 5080, and matches the GeForce RTX 5060 Ti's 4,608 CUDA cores."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/user-details-conning-ai-spambots-out-of-about-usd960-in-crypto-after-posing-as-their-admin-bot-said-no-three-times-before-leaking-its-login-key-and-later-thanked-the-thief",
    "domain": "AI 算力 / 半导体",
    "title": "User details conning AI spambots out of about $960 in crypto after posing as their admin",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/user-details-conning-ai-spambots-out-of-about-usd960-in-crypto-after-posing-as-their-admin-bot-said-no-three-times-before-leaking-its-login-key-and-later-thanked-the-thief",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T12:40:00+00:00",
    "summary": "Fedia user QuantumEraser says they posed as an admin, then took about $960 in TRON from a spam network’s AI agents."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/auto-dealers-face-relentless-ai-negotiators-cutting-potential-upsells-and-revenue-would-be-customers-use-ai-agents-to-get-the-best-out-the-door-price",
    "domain": "AI 算力 / 半导体",
    "title": "Car buyers deploy AI agents to out-negotiate car dealerships, cutting potential upsells and revenue",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/auto-dealers-face-relentless-ai-negotiators-cutting-potential-upsells-and-revenue-would-be-customers-use-ai-agents-to-get-the-best-out-the-door-price",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T12:20:00+00:00",
    "summary": "AI agents can withstand the tedious negotiation process of finding and buying a car."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/pc-cases/usd2-100-copper-pc-case-weighs-52-pounds-cools-an-rtx-5060-and-core-ultra-7-265k-without-fans-usd420-aluminum-version-is-superior-once-a-fan-is-added",
    "domain": "AI 算力 / 半导体",
    "title": "$2,100 copper PC case weighs 52 pounds, cools an RTX 5060 and Core Ultra 7 265K without fans",
    "url": "https://www.tomshardware.com/pc-components/pc-cases/usd2-100-copper-pc-case-weighs-52-pounds-cools-an-rtx-5060-and-core-ultra-7-265k-without-fans-usd420-aluminum-version-is-superior-once-a-fan-is-added",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T12:00:00+00:00",
    "summary": "The copper VC2300 DT-S PC case cools an Intel Core Ultra 7 265K CPU and Nvidia GeForce RTX 5060 GPU without fans for about $2,100."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/developer-jams-a-sub-1mb-ai-model-onto-a-ti-84-calculator-that-writes-its-own-programs-offline-48-mhz-cpu-150kb-ram-and-3-74-million-weights-packed-under-1mb",
    "domain": "AI 算力 / 半导体",
    "title": "Developer jams a sub-1MB AI model onto a TI-84 calculator that writes its own programs offline",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/developer-jams-a-sub-1mb-ai-model-onto-a-ti-84-calculator-that-writes-its-own-programs-offline-48-mhz-cpu-150kb-ram-and-3-74-million-weights-packed-under-1mb",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T11:40:00+00:00",
    "summary": "CalcLM, a language model under 1MB, runs on a TI-84 Plus CE calculator and writes TI-BASIC programs without a computer or internet."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/nsa-cisa-and-nist-confirm-ai-discovered-weaknesses-in-public-key-cryptography-us-government-urges-immediate-mitigation-as-chrome-and-firefox-prepare-to-drop-p-256-certificates-by-march-2027",
    "domain": "AI 算力 / 半导体",
    "title": "NSA, CISA, and NIST confirm AI discovered weaknesses in public-key cryptography",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/nsa-cisa-and-nist-confirm-ai-discovered-weaknesses-in-public-key-cryptography-us-government-urges-immediate-mitigation-as-chrome-and-firefox-prepare-to-drop-p-256-certificates-by-march-2027",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T19:52:04+00:00",
    "summary": "In a follow-up to its December 2 joint statement, five U.S. federal agencies confirmed that discoveries by frontier AI labs put DSA, deprecated Diffie-Hellman groups, pairing-based cryptography, and p"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/metas-ai-chief-called-humans-so-stupid-and-said-ai-giants-will-hollow-out-the-economy-he-now-apologizes-after-backlash-from-leaked-audio",
    "domain": "AI 算力 / 半导体",
    "title": "Meta’s AI chief apologizes for calling humans ‘so stupid’ and saying AI giants will hollow out the economy",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/metas-ai-chief-called-humans-so-stupid-and-said-ai-giants-will-hollow-out-the-economy-he-now-apologizes-after-backlash-from-leaked-audio",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T19:07:12+00:00",
    "summary": "Alexandr Wang's controversial takes appeared in a leaked recording from an event held in the summer."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/oracles-usd43-billion-michigan-data-center-has-12-year-tax-break-halted-judge-orders-freeze-just-two-days-before-it-would-have-taken-effect",
    "domain": "AI 算力 / 半导体",
    "title": "Oracle’s $43 billion Michigan data center has 12-year tax break halted",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/oracles-usd43-billion-michigan-data-center-has-12-year-tax-break-halted-judge-orders-freeze-just-two-days-before-it-would-have-taken-effect",
    "source": "Oliver Haslam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T18:10:58+00:00",
    "summary": "Oracle's $43 billion Saline Township data center has seen its 12-year tax-exempt status challenged, with a local property owner prompting a judge to pause the plan pending a new court review."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-users-sue-anthropic-over-hidden-umber-finch-scanning-software-that-functioned-as-spyware-proposed-classes-cover-free-pro-max-and-ultra-accounts-checked-between-december-15-and-27",
    "domain": "AI 算力 / 半导体",
    "title": "Claude users sue Anthropic over hidden ‘Umber Finch’ scanning software that functioned as spyware",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-users-sue-anthropic-over-hidden-umber-finch-scanning-software-that-functioned-as-spyware-proposed-classes-cover-free-pro-max-and-ultra-accounts-checked-between-december-15-and-27",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T17:32:23+00:00",
    "summary": "Two Claude subscribers filed a proposed class action against Anthropic on December 30 in the Northern District of California, alleging that the company used Claude Desktop updates to secretly install "
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/high-na-euv-unlocks-curved-chip-interconnects-that-improve-chip-frequencies-early-imec-design-study-demonstrates-2-5-percent-frequency-gain-on-1nm-class-process",
    "domain": "AI 算力 / 半导体",
    "title": "High-NA EUV unlocks curved chip interconnects that improve chip frequencies",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/high-na-euv-unlocks-curved-chip-interconnects-that-improve-chip-frequencies-early-imec-design-study-demonstrates-2-5-percent-frequency-gain-on-1nm-class-process",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T17:00:00+00:00",
    "summary": "Samsung, imec, and ASML demonstrate curvilinear interconnects at 18 nm metal pitch with High-NA EUV, with less restrictive design rules that could raise clock speeds of an A10 logic block by 2.5% and "
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/windows-nt-4-0-runs-natively-on-playstation-2-with-open-source-ps2nt-firmware-shareware-titles-like-doom-work-after-rebuilding-their-source-code-for-mips-emotionengine-cpu",
    "domain": "AI 算力 / 半导体",
    "title": "Windows NT 4.0 runs natively on PlayStation 2 with open-source ps2nt firmware",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/windows-nt-4-0-runs-natively-on-playstation-2-with-open-source-ps2nt-firmware-shareware-titles-like-doom-work-after-rebuilding-their-source-code-for-mips-emotionengine-cpu",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T16:47:27+00:00",
    "summary": "A developer released open-source firmware that boots stock Windows NT 4.0 Workstation on a PlayStation 2, emulating the instructions the console's MIPS R5900 CPU lacks and faking the R4000 hardware NT"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/whistleblower-claims-supermicro-ceo-knew-about-bribes-in-ai-gpu-smuggling-scheme-nvidia-inspector-allegedly-paid-off-while-middlemen-offered-colleagues-up-to-usd100-000-to-look-the-other-way-as-illicit-sales-continued-for-years",
    "domain": "AI 算力 / 半导体",
    "title": "Whistleblower claims Supermicro CEO knew about bribes in AI GPU smuggling scheme",
    "url": "https://www.tomshardware.com/tech-industry/policy/whistleblower-claims-supermicro-ceo-knew-about-bribes-in-ai-gpu-smuggling-scheme-nvidia-inspector-allegedly-paid-off-while-middlemen-offered-colleagues-up-to-usd100-000-to-look-the-other-way-as-illicit-sales-continued-for-years",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T16:12:36+00:00",
    "summary": "These accusations put Supermicro and its CEO in the midst of the AI chip smuggling scandal."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/lexar-nq780-2tb-ssd-review",
    "domain": "AI 算力 / 半导体",
    "title": "Lexar NQ780 2TB SSD review: Fast enough, but steep pricing",
    "url": "https://www.tomshardware.com/pc-components/ssds/lexar-nq780-2tb-ssd-review",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T16:00:00+00:00",
    "summary": "The Lexar NQ780 pairs a DRAM-less InnoGrit IG5236 with older Intel 144-layer QLC for merely passable performance."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/get-44-percent-off-an-anycubic-kobra-4-3d-printer-with-a-four-color-filament-unit-now-usd279-snap-up-this-entry-level-printer-deal-in-a-limited-time-new-year-sale",
    "domain": "AI 算力 / 半导体",
    "title": "Get 44% off an Anycubic Kobra 4 3D printer with a four-color filament unit, now $279",
    "url": "https://www.tomshardware.com/3d-printing/get-44-percent-off-an-anycubic-kobra-4-3d-printer-with-a-four-color-filament-unit-now-usd279-snap-up-this-entry-level-printer-deal-in-a-limited-time-new-year-sale",
    "source": "Sayem Ahmed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T14:43:40+00:00",
    "summary": "Get yourself a 44% saving on an entry-level Anycubic Kobra 4 Combo, making it a fantastic entry-level 3D printer offer to turn all of those PLA dreams into reality."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers",
    "domain": "AI 算力 / 半导体",
    "title": "Claude Desktop sent plaintext chat titles to third-party tracker Sift through a cloaked subdomain",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T13:57:20+00:00",
    "summary": "A researcher found that Claude Desktop shared chat titles, account IDs, and device fingerprints with third-party fraud-prevention firm Sift through a cloaked anthropic.com subdomain. Anthropic's front"
  },
  {
    "id": "hn:51110632",
    "domain": "AI 算力 / 半导体",
    "title": "NVIDIA open weight model Nemotron 4 reported to beat Claude Fable 5.2",
    "url": "https://twitter.com/QadmiriOmar/status/2137953039151755546",
    "source": "bigwheels",
    "platform": "hackernews",
    "points": 28,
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
    "id": "hn:51155017",
    "domain": "大厂 AI 动态",
    "title": "Gemini 4 Neon is in a sustained nerf",
    "url": "https://www.nerfcheck.com",
    "source": "ksec",
    "platform": "hackernews",
    "points": 47,
    "published_at": "2027-01-02T01:39:18+00:00",
    "summary": ""
  },
  {
    "id": "hn:51130664",
    "domain": "大厂 AI 动态",
    "title": "2027 inflation comes early: Gemini Flash API prices double Jan 1",
    "url": "https://news.ycombinator.com/item?id=51130664",
    "source": "jansan",
    "platform": "hackernews",
    "points": 70,
    "published_at": "2026-12-31T09:58:59+00:00",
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
    "id": "rss:https://www.theverge.com/tech/1064085/plaud-data-breach-december-2026-ai-recorder",
    "domain": "大厂 AI 动态",
    "title": "Plaud says a hacker may have accessed your private recordings and conversations",
    "url": "https://www.theverge.com/tech/1064085/plaud-data-breach-december-2026-ai-recorder",
    "source": "Sean Hollister",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T21:08:31+00:00",
    "summary": "Has someone ever recorded you with a Plaud AI voice recorder? It's possible that a hacker now has a complete recording, transcription, and / or AI summary of things you said. Plaud just announced a da"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1063999/google-pixel-11-price-hike",
    "domain": "大厂 AI 动态",
    "title": "Google raises Pixel 11 prices by up to $350",
    "url": "https://www.theverge.com/tech/1063999/google-pixel-11-price-hike",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T18:03:32+00:00",
    "summary": "Google has raised prices across its Pixel 11 lineup, with the 512GB model going from $1,019 to $1,099, as spotted earlier by Tom's Guide and Droid Life. The price increases impact the Pixel 11 Pro mod"
  },
  {
    "id": "rss:https://www.theverge.com/policy/1063572/public-domain-2027-dracula-frankenstein",
    "domain": "大厂 AI 动态",
    "title": "Bela Lugosi’s Dracula and Boris Karloff’s Frankenstein are now in the public domain",
    "url": "https://www.theverge.com/policy/1063572/public-domain-2027-dracula-frankenstein",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T14:00:00+00:00",
    "summary": "The new year marks a new beginning - not only for you and me, but also for the trove of copyrighted works entering the public domain. This year, several notable films, books, songs, and artworks from "
  },
  {
    "id": "rss:https://www.theverge.com/policy/1062472/state-tech-ai-laws-2027",
    "domain": "大厂 AI 动态",
    "title": "Meet the new tech laws of 2027",
    "url": "https://www.theverge.com/policy/1062472/state-tech-ai-laws-2027",
    "source": "Hayden Field",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T13:00:00+00:00",
    "summary": "As of today, AI and social media users in many states are living under new rules meant to limit online mental health hazards, rising energy costs, undisclosed AI deepfakes, and more. The laws include "
  },
  {
    "id": "rss:https://www.theverge.com/tech/1063871/ces-2027-what-to-expect",
    "domain": "大厂 AI 动态",
    "title": "What to expect at CES 2027",
    "url": "https://www.theverge.com/tech/1063871/ces-2027-what-to-expect",
    "source": "Dominic Preston",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T13:00:00+00:00",
    "summary": "The biggest tech show of the year gets rolling next week, bringing the main players in the industry to Las Vegas. We'll be on-site to catch the best product demos, the most unique new gadgets, and the"
  },
  {
    "id": "rss:https://www.theverge.com/news/1063877/california-storms-el-nino-rose-parade-new-year",
    "domain": "大厂 AI 动态",
    "title": "What made California storms bad enough to postpone the Rose Parade",
    "url": "https://www.theverge.com/news/1063877/california-storms-el-nino-rose-parade-new-year",
    "source": "Justine Calma",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T19:24:54+00:00",
    "summary": "California is reeling from unrelenting rain with a series of storms battering the state through New Years' Day. With the National Weather Service (NWS) forecasting \"extreme rainfall amounts potentiall"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1063368/art-2026-best",
    "domain": "大厂 AI 动态",
    "title": "2026: a year in art on The Verge",
    "url": "https://www.theverge.com/tech/1063368/art-2026-best",
    "source": "Verge Staff",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T13:00:00+00:00",
    "summary": "2026 has been the year of the great data center backlash, the 50th anniversary of Apple, pervert glasses, Mayor Mamdani, and seemingly new AI shake-ups and nonsense every day. We collaborated across T"
  },
  {
    "id": "rss:https://www.theverge.com/report/1057753/ai-tech-data-center-influence-energy-electricity-grids",
    "domain": "大厂 AI 动态",
    "title": "2026’s biggest power play",
    "url": "https://www.theverge.com/report/1057753/ai-tech-data-center-influence-energy-electricity-grids",
    "source": "Justine Calma",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T12:00:00+00:00",
    "summary": "At the start of the year, Meta's new AI data center in rural Louisiana was expected to consume triple the amount of electricity annually that the City of New Orleans uses. Local utility Entergy intend"
  },
  {
    "id": "rss:https://www.theverge.com/transportation/1062000/mercedes-amg-gt-55-sounds-like-a-v8-shifts-like-a-supercar-and-burns-zero-gas",
    "domain": "大厂 AI 动态",
    "title": "Mercedes-AMG GT 55 sounds like a V8, shifts like a supercar, and burns zero gas",
    "url": "https://www.theverge.com/transportation/1062000/mercedes-amg-gt-55-sounds-like-a-v8-shifts-like-a-supercar-and-burns-zero-gas",
    "source": "Lawrence Ulrich",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T12:00:00+00:00",
    "summary": "At Formula 1's Circuit of the Americas track in Austin, Texas, the 2027 Mercedes-AMG GT 55 4-Door Coupe throbs with the unmistakable menace of AMG's famous 4.0-liter V8. Dialed into its rear-wheel-dri"
  },
  {
    "id": "rss:https://techcrunch.com/2027/01/01/social-medias-next-evolution-user-controlled-algorithms/",
    "domain": "大厂 AI 动态",
    "title": "How to regain control of your feed if you’re sticking with social media",
    "url": "https://techcrunch.com/2027/01/01/social-medias-next-evolution-user-controlled-algorithms/",
    "source": "Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T18:00:00+00:00",
    "summary": "Quitting social media is easier said than done. But, if you're tired of your feeds and aren't ready to give up social media altogether, you can take steps to reclaim your feed and make it work for you"
  },
  {
    "id": "rss:https://techcrunch.com/2027/01/01/spacs-are-back-and-robot-makers-are-lining-up-to-use-them/",
    "domain": "大厂 AI 动态",
    "title": "SPACs are back, and robot makers are lining up to use them",
    "url": "https://techcrunch.com/2027/01/01/spacs-are-back-and-robot-makers-are-lining-up-to-use-them/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T17:00:00+00:00",
    "summary": "Mergers with special purpose acquisition companies were a favored route to the public markets in 2026."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/31/the-government-squeezes-in-one-more-startup-stake-before-2027/",
    "domain": "大厂 AI 动态",
    "title": "The government squeezes in one more startup stake before 2027",
    "url": "https://techcrunch.com/2026/12/31/the-government-squeezes-in-one-more-startup-stake-before-2027/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T00:27:13+00:00",
    "summary": "The FAA is already paying this AI startup to help untangle air traffic, and now it has a shot at owning up to 10% of it, too."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/",
    "domain": "大厂 AI 动态",
    "title": "AI is coming up with math that even experts find strange",
    "url": "https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T19:27:58+00:00",
    "summary": "AI may be coming up with ideas of its own now, including a strange new kind of math."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/31/the-ai-graveyard-a-running-list-of-projects-and-startups-that-didnt-make-it/",
    "domain": "大厂 AI 动态",
    "title": "The AI graveyard: a running list of projects and startups that didn’t make it",
    "url": "https://techcrunch.com/2026/12/31/the-ai-graveyard-a-running-list-of-projects-and-startups-that-didnt-make-it/",
    "source": "TechCrunch Staff",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T18:30:00+00:00",
    "summary": "From Apple's repeatedly delayed Siri AI to OpenAI's messy \"super app\" launch, here's a look at the AI projects that shut down or missed expectations."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/31/elizabeth-holmes-heads-into-2027-still-fighting-her-conviction/",
    "domain": "大厂 AI 动态",
    "title": "Elizabeth Holmes heads into 2027 still fighting her conviction",
    "url": "https://techcrunch.com/2026/12/31/elizabeth-holmes-heads-into-2027-still-fighting-her-conviction/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T18:13:23+00:00",
    "summary": "Elizabeth Holmes wants a do-over, but she'll have to wait until the new year to find out if she gets one."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/31/the-next-wave-of-fusion-power-startups-promise-to-do-it-cheaper-and-faster/",
    "domain": "大厂 AI 动态",
    "title": "The next wave of fusion power startups promises to do it cheaper and faster",
    "url": "https://techcrunch.com/2026/12/31/the-next-wave-of-fusion-power-startups-promise-to-do-it-cheaper-and-faster/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T16:10:00+00:00",
    "summary": "AI promises to enable a new wave of fusion startups to make rapid progress on their plans to make commercial power plants."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/31/nearly-190-new-unicorns-were-minted-in-2026-here-they-are/",
    "domain": "大厂 AI 动态",
    "title": "Nearly 190 new unicorns were minted in 2026 — here they are",
    "url": "https://techcrunch.com/2026/12/31/nearly-190-new-unicorns-were-minted-in-2026-here-they-are/",
    "source": "Jagmeet Singh",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T16:00:00+00:00",
    "summary": "In 2026, AI ignited an investor frenzy, with more startups achieving unicorn status every month. Here's the full list of startups that were minted as unicorns this year."
  },
  {
    "id": "rss:https://arstechnica.com/science/2027/01/exotic-quantum-vortexes-can-be-modeled-with-soap-bubbles/",
    "domain": "大厂 AI 动态",
    "title": "Exotic quantum vortexes can be modeled with soap bubbles",
    "url": "https://arstechnica.com/science/2027/01/exotic-quantum-vortexes-can-be-modeled-with-soap-bubbles/",
    "source": "Jacek Krywko",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T19:01:50+00:00",
    "summary": "Math describing a soap solution flowing past an obstacle matches quantum behavior."
  },
  {
    "id": "rss:https://arstechnica.com/science/2027/01/bacterial-debris-can-reset-cells-internal-clocks/",
    "domain": "大厂 AI 动态",
    "title": "Bacterial debris can reset cells' internal clocks",
    "url": "https://arstechnica.com/science/2027/01/bacterial-debris-can-reset-cells-internal-clocks/",
    "source": "Jacek Krywko",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T17:01:02+00:00",
    "summary": "Different cells respond differently, and we don't know what mediates the effect."
  },
  {
    "id": "rss:https://arstechnica.com/science/2027/01/meet-the-nsas-top-secret-hidden-figures-the-queens-of-code/",
    "domain": "大厂 AI 动态",
    "title": "Meet the NSA's top secret hidden figures: the Queens of Code",
    "url": "https://arstechnica.com/science/2027/01/meet-the-nsas-top-secret-hidden-figures-the-queens-of-code/",
    "source": "Jennifer Ouellette",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T16:21:15+00:00",
    "summary": "Eileen Buckholtz's new book tells the stories of NSA's computing women from the '60s, '70s, and '80s"
  },
  {
    "id": "rss:https://arstechnica.com/culture/2027/01/disney-rings-in-the-new-year-with-full-trailer-for-ahsoka-s2/",
    "domain": "大厂 AI 动态",
    "title": "Disney rings in the new year with full trailer for Ahsoka S2",
    "url": "https://arstechnica.com/culture/2027/01/disney-rings-in-the-new-year-with-full-trailer-for-ahsoka-s2/",
    "source": "Jennifer Ouellette",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T14:11:07+00:00",
    "summary": "\"I had a vision. I saw gods, wars, and the dark side.\""
  },
  {
    "id": "rss:https://arstechnica.com/science/2027/01/strange-prehistoric-squid-was-the-chonkiest-of-its-kind/",
    "domain": "大厂 AI 动态",
    "title": "Strange prehistoric squid was the chunkiest of its kind",
    "url": "https://arstechnica.com/science/2027/01/strange-prehistoric-squid-was-the-chonkiest-of-its-kind/",
    "source": "Elizabeth Rayne",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T13:00:00+00:00",
    "summary": "A \"relict branch\" of the squid family tree bulked up in a new environment."
  },
  {
    "id": "rss:https://arstechnica.com/ai/2027/01/physical-ais-big-year-came-with-flashing-warning-signs-for-robotmaxxing/",
    "domain": "大厂 AI 动态",
    "title": "Physical AI’s big year came with warning signs of a possible slowdown",
    "url": "https://arstechnica.com/ai/2027/01/physical-ais-big-year-came-with-flashing-warning-signs-for-robotmaxxing/",
    "source": "Jeremy Hsu",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T12:00:59+00:00",
    "summary": "Physical AI trends to watch are remaking work, war, and robotics supply chains."
  },
  {
    "id": "rss:https://arstechnica.com/science/2026/12/amazons-indigenous-breads-thought-to-be-a-fungus-were-actually-bread/",
    "domain": "大厂 AI 动态",
    "title": "Amazon's “indigenous breads,” thought to be a fungus, were actually bread",
    "url": "https://arstechnica.com/science/2026/12/amazons-indigenous-breads-thought-to-be-a-fungus-were-actually-bread/",
    "source": "Jacek Krywko",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T13:00:55+00:00",
    "summary": "Misidentified as fungus, humans apparently prepared them and stored them in the soil."
  },
  {
    "id": "rss:https://arstechnica.com/cars/2026/12/the-best-cars-ars-technica-drove-in-2026/",
    "domain": "大厂 AI 动态",
    "title": "The best cars Ars Technica drove in 2026",
    "url": "https://arstechnica.com/cars/2026/12/the-best-cars-ars-technica-drove-in-2026/",
    "source": "Jonathan M. Gitlin",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T12:00:03+00:00",
    "summary": "Here are the vehicles that pushed our buttons this year—in a good way."
  },
  {
    "id": "rss:https://www.producthunt.com/products/fluid-8",
    "domain": "大厂 AI 动态",
    "title": "Fluid",
    "url": "https://www.producthunt.com/products/fluid-8",
    "source": "Nico Lumma",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T22:31:46+00:00",
    "summary": "GPU machines for AI agents that you can pause and fork Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/lusor",
    "domain": "大厂 AI 动态",
    "title": "Lusor",
    "url": "https://www.producthunt.com/products/lusor",
    "source": "Nico Lumma",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T22:18:37+00:00",
    "summary": "Let your AI agent use real apps on iPhone and Android Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/iclare-mail",
    "domain": "大厂 AI 动态",
    "title": "iClare Mail",
    "url": "https://www.producthunt.com/products/iclare-mail",
    "source": "David Munoz",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-02T03:11:47+00:00",
    "summary": "Open-source email client with an AI agent you control Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/timbrel",
    "domain": "大厂 AI 动态",
    "title": "Timbrel",
    "url": "https://www.producthunt.com/products/timbrel",
    "source": "Sammit Badodekar",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T16:11:46+00:00",
    "summary": "Split any song into stems and play your part Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/typekite",
    "domain": "大厂 AI 动态",
    "title": "TypeKite",
    "url": "https://www.producthunt.com/products/typekite",
    "source": "Berkay Sargın",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T16:04:45+00:00",
    "summary": "The AI keyboard that asks before it changes your text Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/spotter-7",
    "domain": "大厂 AI 动态",
    "title": "Spotter",
    "url": "https://www.producthunt.com/products/spotter-7",
    "source": "Alex Gap",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T18:42:32+00:00",
    "summary": "See every window on your Mac, and where it is Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/memo-20",
    "domain": "大厂 AI 动态",
    "title": "Memo",
    "url": "https://www.producthunt.com/products/memo-20",
    "source": "Albert G.",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T23:13:07+00:00",
    "summary": "One memory for every agent you use Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/starvessel",
    "domain": "大厂 AI 动态",
    "title": "StarVessel",
    "url": "https://www.producthunt.com/products/starvessel",
    "source": "Shin",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T14:08:46+00:00",
    "summary": "A coding agent that shows what went into each model request Discussion | Link"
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
    "id": "rss:https://www.netinterest.co/p/net-interest-survey",
    "domain": "股票",
    "title": "Net Interest Survey",
    "url": "https://www.netinterest.co/p/net-interest-survey",
    "source": "Marc Rubinstein",
    "platform": "rss",
    "points": null,
    "published_at": "2027-01-01T14:57:59+00:00",
    "summary": "Happy New Year, readers."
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
    "id": "hn:51133483",
    "domain": "金融",
    "title": "US enacts first law banning prediction market contracts tied to war, terrorism",
    "url": "https://finance.yahoo.com/markets/article/us-enacts-first-law-regulating-prediction-market-bets-banning-contracts-tied-to-war-terrorism-203922227.html",
    "source": "cainxinth",
    "platform": "hackernews",
    "points": 443,
    "published_at": "2026-12-31T14:48:13+00:00",
    "summary": ""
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
    "id": "hn:51131263",
    "domain": "金融",
    "title": "I just stole $960 from the lemmy.1095.me spambots",
    "url": "https://fedia.io/m/fediverse@lemmy.world/t/4716636",
    "source": "jeena",
    "platform": "hackernews",
    "points": 214,
    "published_at": "2026-12-31T11:11:00+00:00",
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
    "id": "hn:51094527",
    "domain": "金融",
    "title": "Federal law enforcement is trying to unmask anonymous online critics of ICE",
    "url": "https://www.cnn.com/2026/12/28/politics/federal-law-enforcement-tries-to-unmask-ice-critics-social-media",
    "source": "1659447091",
    "platform": "hackernews",
    "points": 70,
    "published_at": "2026-12-28T21:22:32+00:00",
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
    "id": "hn:50952722",
    "domain": "金融",
    "title": "Nvidia's Smooth Profit Margins Deserve More Scrutiny",
    "url": "https://www.wsj.com/finance/investing/nvidias-smooth-profit-margins-deserve-more-scrutiny-3e3d8138",
    "source": "JumpCrisscross",
    "platform": "hackernews",
    "points": 57,
    "published_at": "2026-12-18T15:26:17+00:00",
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
    "id": "hn:51018962",
    "domain": "金融",
    "title": "Meta's Secretive Expansion into Alberta Deserves a Federal Investigation",
    "url": "https://thewalrus.ca/meta-alberta-data-centre/",
    "source": "emptybits",
    "platform": "hackernews",
    "points": 13,
    "published_at": "2026-12-23T05:57:52+00:00",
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
