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

- 今日日期：`2026-12-28`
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
  "date": "2026-12-28",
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
    "points": 2210834,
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
    "points": 1572728,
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
    "points": 1566759,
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
    "points": 1508119,
    "published_at": "2026-12-02T10:55:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV14rzQB9EJj",
    "domain": "AI",
    "title": "Claude Code 从 0 到 1 全攻略：MCP / SubAgent / Agent Skill / Hook / 图片 / 上下文处理/ 后台任务",
    "url": "http://www.bilibili.com/video/av115954889596221",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 1357351,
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
    "points": 1115162,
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
    "points": 782451,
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
    "points": 600253,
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
    "points": 594964,
    "published_at": "2026-12-12T04:44:25+00:00",
    "summary": "盘点外网顶尖AI高手的 Skills 仓库和背后驾驭AI的核心思想，这两位是近期外网热度最高的AI高手，左边的女生Lauren Tan，网名Poteto，中文区观众一般亲切的称她「土豆姐」。右边这位Matt Pocock，前端开发领域的知名技术大神，TypeScript 教程 Total TypeScript 的创作者。在GitHub目前已经获得了 34 万Star。土豆姐在GitHub上也有一个"
  },
  {
    "id": "bvid:BV14oUPzhEsm",
    "domain": "AI",
    "title": "vibe_coding 我乐意！",
    "url": "http://www.bilibili.com/video/av117789344013181",
    "source": "萌黑Black",
    "platform": "bilibili",
    "points": 504479,
    "published_at": "2026-12-15T08:25:17+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1EzJf6JE9U",
    "domain": "AI",
    "title": "如何长期稳定使用Claude订阅，原理+实操教学",
    "url": "http://www.bilibili.com/video/av117471482740844",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 481799,
    "published_at": "2026-10-20T05:06:49+00:00",
    "summary": "完整版：https://youtu.be/8lNWd7PvvCU"
  },
  {
    "id": "bvid:BV1rBRQBSEwB",
    "domain": "AI",
    "title": "Claude Code+DeepSeek V4 Pro安装教程｜3步从零装好开始用 | Mac Windows",
    "url": "http://www.bilibili.com/video/av116543199385810",
    "source": "大牙大-",
    "platform": "bilibili",
    "points": 476941,
    "published_at": "2026-05-09T10:10:00+00:00",
    "summary": "上期vibe coding零基础教程10万多人看了，私信和评论里问最多的居然不是怎么写需求。\n 而是Claude Code怎么装？DeepSeek怎么接进去？🫣\n\n所以这期作为补丁教程，专门帮大家搞定这3件事：\n 1️⃣ 安装Claude Code\n 2️⃣ 把DeepSeek V4 Pro百万上下文满血版接入Claude Code\n 3️⃣ 在VS Code里正式用起来\n\nMac和Windows"
  },
  {
    "id": "bvid:BV1vF1Mz5Ebm",
    "domain": "AI",
    "title": "当我vibe coding",
    "url": "http://www.bilibili.com/video/av117693243988133",
    "source": "程序员牛牛学长",
    "platform": "bilibili",
    "points": 427986,
    "published_at": "2026-12-03T10:55:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1kmUTzPEkU",
    "domain": "AI",
    "title": "【AI 赋能投研】豆包工作 Agent 金融投研实战教程！全 10 期搞定基本面、财报解读、横向对比与简报产出，零基础照着做，把研报这条链一次跑通！存下吧很难找",
    "url": "http://www.bilibili.com/video/av117789629157126",
    "source": "工作有救了",
    "platform": "bilibili",
    "points": 393749,
    "published_at": "2026-12-15T09:40:56+00:00",
    "summary": "【AI 赋能投研】豆包工作 Agent 金融投研实战教程！全 10 期搞定基本面、财报解读、横向对比与简报产出，零基础照着做，把研报这条链一次跑通！存下吧很难找全了！"
  },
  {
    "id": "bvid:BV1468g6DEWs",
    "domain": "AI",
    "title": "【全100集】(允许白嫖) 2026最全最细的AI教程零基础入门到精通，一周带你小白变大神！全程干货无废话！存下吧，少走99%的弯路！",
    "url": "http://www.bilibili.com/video/av117115386404821",
    "source": "AI产品经理入门教程-",
    "platform": "bilibili",
    "points": 389633,
    "published_at": "2026-08-18T13:11:45+00:00",
    "summary": "【2026最新版AI教程零基础入门到精通｜配套学习路线+工具包+实战项目，看置顶评论自取】\n 本套教程专为零基础设计，从AI是什么到独立用AI解决实际问题，手把手带你系统走完从入门到精通的完整路径。 ✅ AI认知入门：什么是AI/大模型、它们能做什么不能做什么、别被营销话术忽悠\n✅ 核心技能掌握：提示词工程、多轮对话技巧、让AI稳定输出的方法论\n✅ 进阶能力突破：AI工作流搭建、智能体开发、多工具"
  },
  {
    "id": "bvid:BV1nkXkYfEfF",
    "domain": "AI",
    "title": "零基础也能用AI编程!豆包电脑版让你3分钟做出实用工具",
    "url": "http://www.bilibili.com/video/av114200730933577",
    "source": "花叔v",
    "platform": "bilibili",
    "points": 388541,
    "published_at": "2025-03-22T04:02:08+00:00",
    "summary": "很多人都想学编程,但被高门槛劝退。本期给大家介绍一款零门槛的AI编程工具-豆包电脑版。通过3个实战案例,带你体验如何用AI轻松实现编程。\n\n豆包电脑版特点:\n- 中文界面,所见即所得\n- 支持html代码预览\n- 支持Python运行\n- 可生成完整项目代码\n- 历史版本管理\n- 代码一键导出\n\n时间戳\n00:00 为什么要学AI编程\n03:19 案例1:图片压缩网站实战\n04:15 案例2:数据"
  },
  {
    "id": "bvid:BV1siU5zREh7",
    "domain": "AI",
    "title": "一眼望不到服务器的未来",
    "url": "http://www.bilibili.com/video/av117812865599470",
    "source": "穆安_杉田",
    "platform": "bilibili",
    "points": 386600,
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
    "points": 360491,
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
    "points": 351552,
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
    "points": 324869,
    "published_at": "2026-05-05T10:13:18+00:00",
    "summary": "🤔如果你最近也在想一件事：我一个完全不会代码的人，真的可以用 AI 为自己做出一个软件吗？\n🌟我的答案是：当然可以！\n\n📚我把自己这4个月Vibe Coding里最重要的经验，浓缩成了一次完整实操演示。\n不是只告诉你装什么工具，而是直接带你从0到1做出一个真正能运行的软件：怎么提第一次需求，怎么让AI稳定执行，怎么一步一步把项目推进下去。\n\n如果你刚开始对Vibe Coding感兴趣，那这条就是为"
  },
  {
    "id": "bvid:BV1AHDuBoE2S",
    "domain": "AI",
    "title": "锐评vibe coding工具“从夯到拉”",
    "url": "http://www.bilibili.com/video/av116347090502349",
    "source": "布鲁歇一歇",
    "platform": "bilibili",
    "points": 271943,
    "published_at": "2026-04-04T15:19:25+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1uhVq69EVu",
    "domain": "AI",
    "title": "【2026最新Cursor使用教程】史上最强 AI 编程工具Cursor！Cursor保姆级使用教程！从入门到实战，零基础小白也能学会",
    "url": "http://www.bilibili.com/video/av116678943839396",
    "source": "有点子is丫",
    "platform": "bilibili",
    "points": 257459,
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
    "points": 234519,
    "published_at": "2026-04-13T09:00:00+00:00",
    "summary": "opencodeopencode使用全攻略opencode教程opencode和claudecodeopencode使用技巧opencode实战opencode coworkopencode安装opencode开发opencode使用教程opencode教程opencode安装教程opencode使用全攻略opencode和claudecodeopencode skillsopencode插件op"
  },
  {
    "id": "bvid:BV1jx5kziEqz",
    "domain": "AI",
    "title": "【小白教程】手把手教你用Cursor+微信云开发做个小程序 |  小白 AI 编程 | 零基础",
    "url": "http://www.bilibili.com/video/av114357061029741",
    "source": "熠辉IndieDev",
    "platform": "bilibili",
    "points": 188242,
    "published_at": "2025-04-18T04:29:28+00:00",
    "summary": "全程不需要懂任何编程知识，不用购买服务器和域名，不需要写一行代码，用Cursor+微信云开发完成一个小程序应用，你能够掌握开发微信小程序大部分的技术点，零基础的朋友也能操作！\n\n提示词 +源码  + flowus更多项目：https://flowus.cn/yihui/share/824842ae-76da-4af0-988a-700baa336865"
  },
  {
    "id": "bvid:BV1b5AeeGEFc",
    "domain": "AI",
    "title": "Cursor太贵？分享三个免费AI编程方案+海量编程技巧【如何看待AI编程】",
    "url": "http://www.bilibili.com/video/av114025056699722",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 163121,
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
    "points": 155719,
    "published_at": "2025-04-19T14:16:51+00:00",
    "summary": "MCP终极指南   带你深入掌握MCP（进阶篇） #mcp #llm #ai #编程 #代码 #教程 #deepseek #cline #vscode \n\n时间轴：\n00:00 视频内容介绍\n01:12 自己动手写一个 MCP Server\n11:00 MCP 底层协议分析的原理与方法\n12:48 实战解析：MCP 底层协议的完整剖析过程\n20:54 使用 MCP 底层协议直接与 MCP Serv"
  },
  {
    "id": "bvid:BV1gVCuzqEJi",
    "domain": "AI",
    "title": "服务器好像有点卡 2.0",
    "url": "http://www.bilibili.com/video/av117738307585458",
    "source": "穆安_杉田",
    "platform": "bilibili",
    "points": 152627,
    "published_at": "2026-12-06T08:03:52+00:00",
    "summary": "娱乐视频切勿当真"
  },
  {
    "id": "bvid:BV1PgCmY9EKu",
    "domain": "AI",
    "title": "Cursor教程：实现自动化写文章，让AI 7*24小时为你打工｜ChatGPT｜AI进化论-花生",
    "url": "http://www.bilibili.com/video/av113328902905646",
    "source": "花叔v",
    "platform": "bilibili",
    "points": 135817,
    "published_at": "2024-10-18T14:35:55+00:00",
    "summary": "👏 欢迎加入我的知识星球「AI编程：从入门到精通」：https://t.zsxq.com/BFTPI\n🤖 OpenAI API充值入口：https://platform.openai.com/settings/organization/billing/overview\n\n这期视频主要是像你介绍如何使用Cursor写自动化脚本，实现让ChatGPT为你自动化写作的目的。以小红书读书博主为例，演示了使"
  },
  {
    "id": "bvid:BV1Z8xA6zEpD",
    "domain": "AI",
    "title": "【CyIME】别再 vibe coding 输入法了｜我做了世界上最好的Android开源输入法  杀死比赛的那种",
    "url": "http://www.bilibili.com/video/av117525840922294",
    "source": "Cyletix",
    "platform": "bilibili",
    "points": 117342,
    "published_at": "2026-10-29T19:30:44+00:00",
    "summary": "官方网站 https://cyletix.github.io/CyIME/\n相信在座的各位最近看过不少vibe coding的输入法了\n有往输入法里塞语言模型的, 有塞语音模型的, 有临时想到个奇怪冷门功能就赶工出来的...\n不客气地说 绝大部分都是狗屎 精品难求 这些点子不是说不好 而是大多数都乏善可陈 并且大部分作者没能将细节优化到极致 而是以非常简陋 甚至丑陋的形式发布 似乎世界上只有你能想"
  },
  {
    "id": "bvid:BV1nnS7z4ENM",
    "domain": "AI",
    "title": "【小白必备】0人工自动开网店？一期教程带你吃透电商Agent工作流！",
    "url": "http://www.bilibili.com/video/av117852728335665",
    "source": "GenJi是真想教会你",
    "platform": "bilibili",
    "points": 109660,
    "published_at": "2026-12-27T10:00:00+00:00",
    "summary": "一个人+一台电脑+一个AI，真能撑起一家网店吗？这期视频我用千问办公，模拟经营了一家服装店，从跨平台选品、电商图到对账复盘，甚至连半夜回客户消息都全搞定了。\n相信看完整期教程，你也能零经验搭建一套自己的电商Agent工作流，记得三连支持一波！"
  },
  {
    "id": "bvid:BV1LZkCzrEJ8",
    "domain": "AI",
    "title": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av117722285409308",
    "source": "AIAgent开发",
    "platform": "bilibili",
    "points": 101391,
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
    "points": 94582,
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
    "points": 80072,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV19Dmmz8EFU",
    "domain": "AI",
    "title": "【豆包工作AI漫剧教程·agent】10小时70块，日更三集靠这三样",
    "url": "http://www.bilibili.com/video/av117795417295244",
    "source": "小茜讲漫剧",
    "platform": "bilibili",
    "points": 61948,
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
    "points": 61341,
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
    "points": 51459,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV1Yhb66LEaF",
    "domain": "AI",
    "title": "3分钟，教你什么是vibe coding",
    "url": "http://www.bilibili.com/video/av117115000524101",
    "source": "开pro",
    "platform": "bilibili",
    "points": 42135,
    "published_at": "2026-08-18T06:12:25+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1k9WE6HEEz",
    "domain": "AI",
    "title": "26年底，Agent，咋用？？",
    "url": "http://www.bilibili.com/video/av117581138624733",
    "source": "Sugar王子飏",
    "platform": "bilibili",
    "points": 40800,
    "published_at": "2026-11-08T13:54:39+00:00",
    "summary": "这期视频由 Opus 5.5 大人主导完成，和上期 GPT 6 Astra 做的视频，能看出来进步嘛。\n\n在我这，GPT 真的只配画图 和 当 Subagents，是真滴笨蛋啊"
  },
  {
    "id": "bvid:BV1sQaL6vEkb",
    "domain": "AI",
    "title": "小白向，ai入门第一课：agent的部署和使用！",
    "url": "http://www.bilibili.com/video/av117349378166797",
    "source": "沈三殊",
    "platform": "bilibili",
    "points": 38627,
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
    "points": 37142,
    "published_at": "2026-12-25T11:00:00+00:00",
    "summary": "我们的电脑里都有一个程序叫终端。macOS 的 Terminal，Linux 的各种终端软件，甚至连Windows都有Windows Terminal。但很少有人问：它为什么叫终端？它原本不是软件，而是一台摆在桌上的独立机器。它不负责计算，只负责输入和输出。这台Freedom 100终端是1982年生产的。在40多年后的今天，我想让它做一件当年无法想象的事：\n 用它，去 Vibe Coding一个"
  },
  {
    "id": "bvid:BV1PHkYzxESp",
    "domain": "AI",
    "title": "以前的我：挑战claude。现在的我：被封号",
    "url": "http://www.bilibili.com/video/av117733542860837",
    "source": "pigwomen",
    "platform": "bilibili",
    "points": 36222,
    "published_at": "2026-12-05T11:50:28+00:00",
    "summary": "-"
  },
  {
    "id": "bvid:BV1GvUazJEg4",
    "domain": "AI",
    "title": "当我vibe coding",
    "url": "http://www.bilibili.com/video/av117806288936605",
    "source": "程序员牛牛学长",
    "platform": "bilibili",
    "points": 33410,
    "published_at": "2026-12-26T10:55:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1NpCrzDE2i",
    "domain": "AI",
    "title": "【开源软件】VPS终极Claude防封 保姆级方案教程",
    "url": "http://www.bilibili.com/video/av117758658353482",
    "source": "这只屑狐狸",
    "platform": "bilibili",
    "points": 31387,
    "published_at": "2026-12-09T22:21:58+00:00",
    "summary": "开源项目链接：https://github.com/Muchuaner/safe-code\n软件Windows+Macos：https://pan.quark.cn/s/545d7b6cc0f7"
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30098,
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
    "points": 29693,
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
    "points": 29130,
    "published_at": "2025-01-25T09:40:12+00:00",
    "summary": "今天第19课分享如何用Cursor开发安卓APP。\n.\n开发安卓APP和开发iOS APP在整体流程上其实差不多，区别主要在于技术栈、开发工具，以及上架应用商店所需材料的不同，所以这期视频更多放在两者的差别上，共同点没有赘述太多。"
  },
  {
    "id": "bvid:BV1dF4e6sEDG",
    "domain": "AI",
    "title": "远离vibe coding",
    "url": "http://www.bilibili.com/video/av117567196827845",
    "source": "程序员牛牛学长",
    "platform": "bilibili",
    "points": 20415,
    "published_at": "2026-11-12T10:55:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1QWUxzaEtV",
    "domain": "AI",
    "title": "第一次用AI写程序",
    "url": "http://www.bilibili.com/video/av117818871782656",
    "source": "yjmwxwx",
    "platform": "bilibili",
    "points": 18613,
    "published_at": "2026-12-20T13:31:12+00:00",
    "summary": "我看我也学学C语言和用AI生成程序吧，自己写好像太费力了"
  },
  {
    "id": "bvid:BV1KHxE6wE31",
    "domain": "AI",
    "title": "程序员编程都用啥？17个AI编程工具，从夯到拉排名",
    "url": "http://www.bilibili.com/video/av117517905365497",
    "source": "程序员Web3社区",
    "platform": "bilibili",
    "points": 18207,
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
    "points": 17843,
    "published_at": "2026-04-19T07:05:16+00:00",
    "summary": "站点\nhttps://www.micuapi.ai/\n文档\nhttps://docs.micuapi.ai/\ngit\nhttps://git-scm.com/install/windows\nnodejs\nhttps://nodejs.org/zh-cn/download"
  },
  {
    "id": "hn:51036170",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang says Nvidia will now be a frontier AI model company",
    "url": "https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda",
    "source": "theanonymousone",
    "platform": "hackernews",
    "points": 1285,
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
    "points": 407,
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
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/portable-commodore-64-laptop-returns-with-genuine-40-year-old-hardware-new-portable-64-video-series-shows-the-process-of-gutting-and-modifying-c64-around-a-usb-power-bank",
    "domain": "AI 算力 / 半导体",
    "title": "Portable Commodore 64 \"laptop\" returns with genuine 40-year-old hardware — new Portable 64 video series shows the process of gutting and modifying C64 around a USB power bank",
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
    "id": "rss:https://www.tomshardware.com/software/maps/roughly-here-website-estimates-your-location-using-network-latency-and-the-speed-of-light-in-fiber-optic-cables-latency-between-browser-and-public-servers-provides-an-approximate-area-helps-with-vpn-location-testing",
    "domain": "AI 算力 / 半导体",
    "title": "'Roughly Here' website estimates your location using network latency and the speed of light in fiber-optic cables",
    "url": "https://www.tomshardware.com/software/maps/roughly-here-website-estimates-your-location-using-network-latency-and-the-speed-of-light-in-fiber-optic-cables-latency-between-browser-and-public-servers-provides-an-approximate-area-helps-with-vpn-location-testing",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T17:35:00+00:00",
    "summary": "Roughly Here is a website that uses the latency between your browser and the 50+ public servers it sends requests to in order to get an estimated area."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/luxury-yachts-face-a-surge-in-cyber-attacks-including-hacked-cctv-used-for-blackmail-navigation-and-onboard-system-hacks-can-prove-dangerous",
    "domain": "AI 算力 / 半导体",
    "title": "Luxury yachts face a surge in cyber attacks, including hacked CCTV used for blackmail",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/luxury-yachts-face-a-surge-in-cyber-attacks-including-hacked-cctv-used-for-blackmail-navigation-and-onboard-system-hacks-can-prove-dangerous",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T17:10:13+00:00",
    "summary": "Luxury yachts are increasingly targeted by cyber attackers, say reports."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/popular-torrent-site-eztv-hijacked-with-windows-malware-498-of-500-tested-listings-affected-some-antivirus-tools-fail-to-flag-it",
    "domain": "AI 算力 / 半导体",
    "title": "Popular torrent site EZTV hijacked with Windows malware",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/popular-torrent-site-eztv-hijacked-with-windows-malware-498-of-500-tested-listings-affected-some-antivirus-tools-fail-to-flag-it",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T16:21:19+00:00",
    "summary": "Torrent site EZTV has been compromised, with magnet and .torrent links swapped for malicious .zip files carrying a Windows executable. TorrentFreak found 498 of 500 listings affected, including 'Game "
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/japans-word-of-the-year-is-slang-for-someone-who-lost-their-job-because-of-ai-gyurareru-recognized-by-countrys-largest-dictionary-we-hope-no-readers-get-gyurarerud-in-2027",
    "domain": "AI 算力 / 半导体",
    "title": "Japan’s word of the year is slang for someone who lost their job because of AI",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/japans-word-of-the-year-is-slang-for-someone-who-lost-their-job-because-of-ai-gyurareru-recognized-by-countrys-largest-dictionary-we-hope-no-readers-get-gyurarerud-in-2027",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T16:05:00+00:00",
    "summary": "Japan’s word of the year 2026 is 'gyurareru,' internet slang that describes a person who has been made redundant by AI."
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/gaming-monitors/acer-nitro-xz340ckr-34-inch-wuhd-dual-mode-gaming-monitor-review",
    "domain": "AI 算力 / 半导体",
    "title": "Acer Nitro XZ340CKR 34-inch WUHD dual-mode gaming monitor review: Extra-fine pixel density with speedy performance",
    "url": "https://www.tomshardware.com/monitors/gaming-monitors/acer-nitro-xz340ckr-34-inch-wuhd-dual-mode-gaming-monitor-review",
    "source": "Christian Eberle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T16:00:00+00:00",
    "summary": "Acer’s 34-inch Ultra-wide Nitro XZ340CKR is a 5120 x 2160 pixel VA panel that runs at 180 Hz. It can also do 360 Hz at 2560 x 1080 with HDR10, Adaptive-Sync, and wide gamut color. It delivers premium "
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/playstation/ps5-homebrew-unlocks-displayport-output-on-the-front-usb-c-port-native-payload-lets-users-add-custom-adapters-beyond-vr-headsets",
    "domain": "AI 算力 / 半导体",
    "title": "PS5 homebrew unlocks DisplayPort output on the front USB-C port",
    "url": "https://www.tomshardware.com/video-games/playstation/ps5-homebrew-unlocks-displayport-output-on-the-front-usb-c-port-native-payload-lets-users-add-custom-adapters-beyond-vr-headsets",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T15:40:00+00:00",
    "summary": "The PS5 only allows certain devices to negotiate DisplayPort communication on the front USB-C port; this homebrew lets users add devices to that list."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/motherboards/asus-server-motherboard-ditches-onboard-pcie-slots-entirely-for-copper-cables-amd-epyc-venice-server-uses-mcio-and-mxio-to-route-192-pcie-6-0-lanes-instead",
    "domain": "AI 算力 / 半导体",
    "title": "Asus server motherboard ditches onboard PCIe slots entirely for copper cables",
    "url": "https://www.tomshardware.com/pc-components/motherboards/asus-server-motherboard-ditches-onboard-pcie-slots-entirely-for-copper-cables-amd-epyc-venice-server-uses-mcio-and-mxio-to-route-192-pcie-6-0-lanes-instead",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T15:20:00+00:00",
    "summary": "Not the first in the world, but one of the first platforms from a renowned maker to feature MCIO and MXIO connectors to route 192 PCIe 6.0 lanes."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/handheld-gaming/modder-shrinks-xbox-series-s-into-a-coat-pocket-handheld-that-runs-gta-vi-packs-a-7-inch-1080p-amoled-screen-and-dual-nvme-ssds",
    "domain": "AI 算力 / 半导体",
    "title": "Modder shrinks Xbox Series S into a coat-pocket handheld that runs GTA VI",
    "url": "https://www.tomshardware.com/video-games/handheld-gaming/modder-shrinks-xbox-series-s-into-a-coat-pocket-handheld-that-runs-gta-vi-packs-a-7-inch-1080p-amoled-screen-and-dual-nvme-ssds",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T15:00:00+00:00",
    "summary": "This is u/wewillmakeitnow's next handheld console project after the PS4 Slim."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/windows/34-year-old-windows-3-1-source-code-leaks-includes-jokes-about-donald-trumps-old-sex-scandals-bill-gates-and-gabe-newell-at-least-two-coders-have-already-shared-os-build-and-booting-guides",
    "domain": "AI 算力 / 半导体",
    "title": "34-year-old Windows 3.1 source code leaks, includes jokes about Donald Trump's old sex scandals, Bill Gates, and Gabe Newell",
    "url": "https://www.tomshardware.com/software/windows/34-year-old-windows-3-1-source-code-leaks-includes-jokes-about-donald-trumps-old-sex-scandals-bill-gates-and-gabe-newell-at-least-two-coders-have-already-shared-os-build-and-booting-guides",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T14:35:00+00:00",
    "summary": "The leaked Windows 3.1 source code includes jokes and gossip about Donald Turmp, BillG, Gaben and Elvis."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/playstation/jailbroken-ps5-and-ps5-pro-run-windows-11-natively-in-geekbench-7-vulkan-score-of-101-048-rivals-desktop-rtx-4060",
    "domain": "AI 算力 / 半导体",
    "title": "Jailbroken PS5 and PS5 Pro run Windows 11 natively in Geekbench 7",
    "url": "https://www.tomshardware.com/video-games/playstation/jailbroken-ps5-and-ps5-pro-run-windows-11-natively-in-geekbench-7-vulkan-score-of-101-048-rivals-desktop-rtx-4060",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T14:20:00+00:00",
    "summary": "A Geekbench 7 submission shows Sony's console running Windows 11, with its AMD GPU delivering a Vulkan score just shy of the RTX 4060's average."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-plans-to-become-a-frontier-model-company-will-rent-out-ai-hardware-and-monitor-chips-for-decades-jensen-huang-eyes-massive-recurring-revenue-while-rivaling-top-customers",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia plans to become a frontier model company, will rent out AI hardware and monitor chips for decades",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-plans-to-become-a-frontier-model-company-will-rent-out-ai-hardware-and-monitor-chips-for-decades-jensen-huang-eyes-massive-recurring-revenue-while-rivaling-top-customers",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T14:00:00+00:00",
    "summary": "Nvidia to become a frontier AI model company and rent out its AI chips, therefore compete with AWS, OpenAI, and others."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/drones/ukraine-used-ground-drones-to-save-four-civilians-from-the-front-line-kill-zone-on-christmas-eve-shaky-truce-period-was-used-to-get-people-to-safety",
    "domain": "AI 算力 / 半导体",
    "title": "Ukraine used ground drones to save four civilians from the front-line 'kill zone' on Christmas Eve",
    "url": "https://www.tomshardware.com/tech-industry/drones/ukraine-used-ground-drones-to-save-four-civilians-from-the-front-line-kill-zone-on-christmas-eve-shaky-truce-period-was-used-to-get-people-to-safety",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T13:12:08+00:00",
    "summary": "On Christmas Eve, Ukraine sent two ground drones to rescue four civilians from the dangerous ‘kill zone’ near the front lines held against Russian forces."
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/gaming-laptops/save-up-to-usd1-000-on-rtx-50-series-gaming-laptops-over-the-holidays-intel-and-amd-deals-start-at-usd899-99",
    "domain": "AI 算力 / 半导体",
    "title": "Save up to $1,000 on RTX 50-series gaming laptops over the holidays",
    "url": "https://www.tomshardware.com/laptops/gaming-laptops/save-up-to-usd1-000-on-rtx-50-series-gaming-laptops-over-the-holidays-intel-and-amd-deals-start-at-usd899-99",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T13:00:00+00:00",
    "summary": "The best gaming laptop deals available over the holiday season. Nvidia graphics solutions and a choice of AMD or Intel-based CPUs."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/chinese-minimax-ai-model-designed-a-55nm-ai-accelerator-with-china-made-chip-software-claims-up-to-7-86-times-the-energy-efficiency-of-nvidias-rtx-pro-6000-though-it-has-only-run-on-fpgas",
    "domain": "AI 算力 / 半导体",
    "title": "Chinese MiniMax AI model designed a 55nm AI accelerator with China-made chip software",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/chinese-minimax-ai-model-designed-a-55nm-ai-accelerator-with-china-made-chip-software-claims-up-to-7-86-times-the-energy-efficiency-of-nvidias-rtx-pro-6000-though-it-has-only-run-on-fpgas",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T12:40:00+00:00",
    "summary": "MiniMax says its M4 model used seven Chinese EDA tools to lay out a 55nm AI accelerator that has been tested on FPGAs."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/windows/modders-break-windows-11s-unbreakable-cpu-requirement-now-boots-on-core-2-duo-athlon-64-and-64-bit-pentium-4-cpus",
    "domain": "AI 算力 / 半导体",
    "title": "Modders break Windows 11’s ‘unbreakable’ CPU requirement",
    "url": "https://www.tomshardware.com/software/windows/modders-break-windows-11s-unbreakable-cpu-requirement-now-boots-on-core-2-duo-athlon-64-and-64-bit-pentium-4-cpus",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T12:20:00+00:00",
    "summary": "WinPOPBit 1.1 patches Windows 11 to boot on AMD’s Athlon 64 and Intel’s Core 2 Duo by emulating CPU instructions they lack."
  },
  {
    "id": "rss:https://www.tomshardware.com/networking/whistleblower-warns-of-russian-shadow-tanker-plot-to-sabotage-undersea-cables-finland-nato-allies-monitored-ship-until-it-entered-the-atlantic-without-incident",
    "domain": "AI 算力 / 半导体",
    "title": "‘Whistleblower’ warns of Russian shadow tanker plot to sabotage undersea cables",
    "url": "https://www.tomshardware.com/networking/whistleblower-warns-of-russian-shadow-tanker-plot-to-sabotage-undersea-cables-finland-nato-allies-monitored-ship-until-it-entered-the-atlantic-without-incident",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T12:00:00+00:00",
    "summary": "The seafarer claimed to have \"intimate knowledge\" of the Russian shadow vessel that reportedly planned to conduct the attack."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/linux/developer-packs-entire-bootable-linux-and-doom-into-a-4-1mb-png-image-just-rename-it-to-html-to-run-it-in-your-browser",
    "domain": "AI 算力 / 半导体",
    "title": "Developer packs entire bootable Linux and Doom into a 4.1MB PNG image",
    "url": "https://www.tomshardware.com/software/linux/developer-packs-entire-bootable-linux-and-doom-into-a-4-1mb-png-image-just-rename-it-to-html-to-run-it-in-your-browser",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T11:40:00+00:00",
    "summary": "Dope OS packs Linux and Doom into PNG and GIF images that boot in a web browser once the file is renamed to .html."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/pc-gaming/indie-dev-runs-full-neural-path-tracing-at-60-fps-on-an-rtx-4070-neushade-engine-shades-3d-scenes-with-tiny-10-000-weight-neural-networks",
    "domain": "AI 算力 / 半导体",
    "title": "Indie dev runs full neural path tracing at 60 FPS on an RTX 4070",
    "url": "https://www.tomshardware.com/video-games/pc-gaming/indie-dev-runs-full-neural-path-tracing-at-60-fps-on-an-rtx-4070-neushade-engine-shades-3d-scenes-with-tiny-10-000-weight-neural-networks",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T11:20:00+00:00",
    "summary": "Game dev shows off a neural path tracing renderer running a full scene at 60 FPS on an RTX 4070 — studio creating custom game engine with neutral networks for shading"
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/dos95-operating-system-runs-vintage-dos-windows-and-mac-applications-natively-on-both-old-and-modern-pcs-custom-kernel-and-operating-system-comes-with-built-in-wine-and-executer-2000-needs-only-a-486dx2-and-32-mb-of-ram",
    "domain": "AI 算力 / 半导体",
    "title": "DOS95 operating system runs vintage DOS, Windows 3.1, and classic Mac applications natively on both old and modern PCs",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/dos95-operating-system-runs-vintage-dos-windows-and-mac-applications-natively-on-both-old-and-modern-pcs-custom-kernel-and-operating-system-comes-with-built-in-wine-and-executer-2000-needs-only-a-486dx2-and-32-mb-of-ram",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T11:00:00+00:00",
    "summary": "DOS95 operating system runs vintage DOS, Windows, and Mac applications natively on both old and modern PCs — custom kernel and operating system comes with built-in Wine and Executer 2000 needs only a "
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/save-usd400-on-an-rtx-5060-ti-16gb-prebuilt-gaming-pc-complete-liquid-cooled-micro-atx-rig-with-32gb-ddr5-1tb-ssd-and-20-core-intel-core-ultra-7-260k",
    "domain": "AI 算力 / 半导体",
    "title": "Save $400 on an RTX 5060 Ti 16GB prebuilt gaming PC",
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
    "title": "Thermalright’s new GPU support bracket packs a 4.58-inch LCD",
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
    "title": "Start your AMD gaming build off right by saving $184 with this three-item bundle",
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
    "title": "Samsung’s 32-inch Odyssey G8 240Hz 4K QD-OLED gaming monitor is a ridiculous 38% ($420) off",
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
    "title": "9-in-1 Blu-ray hub hits Kickstarter for $59, has a built-in phone charger",
    "url": "https://www.tomshardware.com/peripherals/docking-stations-hubs/9-in-1-blu-ray-hub-hits-kickstarter-for-usd59-has-a-built-in-phone-charger-burns-100gb-bdxl-and-100-year-m-discs",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-26T15:00:00+00:00",
    "summary": "This 9-in-1 hub will let you burn CDs, DVDs, and Blu-ray discs while charging your phone and transferring files to your device."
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
    "points": 176,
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
    "summary": "Mobile carrier Vodafone announced that a cyberattack on December 22 compromised “limited information about some customers.\""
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
    "id": "rss:https://www.producthunt.com/products/grind-4",
    "domain": "大厂 AI 动态",
    "title": "Grind",
    "url": "https://www.producthunt.com/products/grind-4",
    "source": "Lucas",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T22:42:07+00:00",
    "summary": "A macOS app for managing your beats and loops Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/claude",
    "domain": "大厂 AI 动态",
    "title": "Claude Saved Logins",
    "url": "https://www.producthunt.com/products/claude",
    "source": "Kate Ramakaieva",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T19:10:47+00:00",
    "summary": "Let Claude sign in to websites and keep working for you Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/willow-voice",
    "domain": "大厂 AI 动态",
    "title": "Willow Notetaker for iOS",
    "url": "https://www.producthunt.com/products/willow-voice",
    "source": "Sharath Kuruganty",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T06:49:33+00:00",
    "summary": "Meeting notes you can take with you Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/zigzag-28f0d01e-cc3f-4e24-86c9-e98fb61b37df",
    "domain": "大厂 AI 动态",
    "title": "ZigZag",
    "url": "https://www.producthunt.com/products/zigzag-28f0d01e-cc3f-4e24-86c9-e98fb61b37df",
    "source": "Zac Zuo",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T06:19:57+00:00",
    "summary": "Modern tools for machine embroidery Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/visiongrep",
    "domain": "大厂 AI 动态",
    "title": "visiongrep",
    "url": "https://www.producthunt.com/products/visiongrep",
    "source": "Uday",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-27T12:51:26+00:00",
    "summary": "grep for images, built for AI agents Discussion | Link"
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
    "id": "rss:https://sspai.com/post/121804",
    "domain": "大厂 AI 动态",
    "title": "派评 | 近期值得关注的 App",
    "url": "https://sspai.com/post/121804",
    "source": "少数派编辑部",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T10:03:12+00:00",
    "summary": ">下载少数派客户端、关注少数派公众号，解锁全新阅读体验📰>实用、好用的正版软件，少数派为你呈现🚀查看全文"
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
    "points": 134,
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
