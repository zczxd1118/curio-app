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

- 今日日期：`2026-12-30`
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
  "date": "2026-12-30",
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
    "id": "bvid:BV178Ey6KEtZ",
    "domain": "AI",
    "title": "再也不想来这个服务器了【AI偶像】",
    "url": "http://www.bilibili.com/video/av116735214622593",
    "source": "地球Online抢修版",
    "platform": "bilibili",
    "points": 2285487,
    "published_at": "2026-06-12T04:22:38+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1xwVr6FEh4",
    "domain": "AI",
    "title": "【全748集】目前B站最全最细的AI Agent开发零基础教程，2026最新版，包含所有干货！七天就能从小白到大神！少走99%的弯路！学完即就业，带你玩转AI！",
    "url": "http://www.bilibili.com/video/av116680671890321",
    "source": "AI大模型码农",
    "platform": "bilibili",
    "points": 1848685,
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
    "points": 1575706,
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
    "points": 1569544,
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
    "points": 1357809,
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
    "points": 1115969,
    "published_at": "2025-12-23T11:55:45+00:00",
    "summary": "如果这个视频对你有帮助，记得【一键三连】，支持一下老韩\n【视频配套工具包+学习资料，”评论区置顶” 免费领取】"
  },
  {
    "id": "bvid:BV1aeLqzUE6L",
    "domain": "AI",
    "title": "10分钟讲清楚 Prompt, Agent, MCP 是什么",
    "url": "http://www.bilibili.com/video/av114410228025650",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 929339,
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
    "points": 783385,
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
    "points": 621159,
    "published_at": "2026-12-12T04:44:25+00:00",
    "summary": "盘点外网顶尖AI高手的 Skills 仓库和背后驾驭AI的核心思想，这两位是近期外网热度最高的AI高手，左边的女生Lauren Tan，网名Poteto，中文区观众一般亲切的称她「土豆姐」。右边这位Matt Pocock，前端开发领域的知名技术大神，TypeScript 教程 Total TypeScript 的创作者。在GitHub目前已经获得了 34 万Star。土豆姐在GitHub上也有一个"
  },
  {
    "id": "bvid:BV1CeqaY8EG4",
    "domain": "AI",
    "title": "香港永久型云服务器介绍 送高防IP地址 加送带宽 免费协助搭建自己私有的对话大模型",
    "url": "http://www.bilibili.com/video/av113640254479721",
    "source": "天霆网络",
    "platform": "bilibili",
    "points": 617843,
    "published_at": "2024-12-12T14:13:14+00:00",
    "summary": "香港永久型云服务器介绍 赠送50G DDOS高防IP地址 免费协助搭建自己私有的对话大模型\n永久型云服务器开通后永久加赠10Mbps带宽"
  },
  {
    "id": "bvid:BV1aDMezREUj",
    "domain": "AI",
    "title": "Cursor使用教程，2小时玩转cursor，cursor无限续杯",
    "url": "http://www.bilibili.com/video/av114691716154833",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 600445,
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
    "points": 554919,
    "published_at": "2026-11-08T09:14:07+00:00",
    "summary": "最近Claude桌面端（Claude Desktop） 有了一大波功能更新。随着一步步的迭代，它已经把 Claude Code 的编程、Claude Design 的设计，以及 Claude Cowork 的办公等核心能力，全部收入了同一个桌面客户端，特别是Claude Code已经从原本黑乎乎的命令行工具，进化成了桌面客户端的完全体形态。再搭配上超强的Opus5.5 模型，已经能称得上是地表顶级"
  },
  {
    "id": "bvid:BV13J41167Ty",
    "domain": "AI",
    "title": "服务器全套基础知识",
    "url": "http://www.bilibili.com/video/av79483726",
    "source": "米拓建站",
    "platform": "bilibili",
    "points": 531425,
    "published_at": "2019-12-16T06:50:03+00:00",
    "summary": "服务器（虚拟主机）是网站组成的基础四要素之一，也是非常关键的部分。大部分人都知道服务器就是在远程运行的计算机，跟我们本地电脑的原理是基本一致的。服务器与本地电脑到底有什么相同与区别呢？服务器、ECS、VPS、虚拟主机各有什么不同呢？企业网站到底选择使用哪个更加合适呢？"
  },
  {
    "id": "bvid:BV1AnQNYxEsy",
    "domain": "AI",
    "title": "MCP是啥？技术原理是什么？一个视频搞懂MCP的一切。Windows系统配置MCP，Cursor Cline使用MCP",
    "url": "http://www.bilibili.com/video/av114155298228756",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 431815,
    "published_at": "2025-03-13T13:18:09+00:00",
    "summary": "MCP是近期的AI领域的热点，特别是在海外社区获得热烈讨论，每天都有大量MCP工具诞生。本期视频我们从MCP的概念，技术原理，到多场景实战，一个视频看懂MCP的全部内容。\n\n\nMCP官方开源仓库：https://github.com/modelcontextprotocol/servers\nMCP合集网站：  https://smithery.ai/\nVscode下载：https://code.v"
  },
  {
    "id": "bvid:BV1ofR5B6E72",
    "domain": "AI",
    "title": "WebRTC 泄漏：挂着美国服务器，对方却能看到你在中国哪座城市 ｜附全平台修复教程",
    "url": "http://www.bilibili.com/video/av116502514632496",
    "source": "无人知晓的Luke",
    "platform": "bilibili",
    "points": 412228,
    "published_at": "2026-05-02T02:06:46+00:00",
    "summary": "你以为开着网络工具就安全了？其实你的真实 IP 地址可能正在被 WebRTC 技术悄悄泄露给你访问的每一个网站——精确到哪座城市、哪条街道，而你完全不知情。\n\n🔗 视频相关链接\n◎ IP 质量检测 / WebRTC 泄露检测：ippure.com \n◎ WebRTC 泄露检测（备用）：ipleak.net \n◎ WebRTC Control 插件（Chrome 应用商店搜索同名插件即可） \n◎ 上"
  },
  {
    "id": "bvid:BV1siU5zREh7",
    "domain": "AI",
    "title": "一眼望不到服务器的未来",
    "url": "http://www.bilibili.com/video/av117812865599470",
    "source": "穆安_杉田",
    "platform": "bilibili",
    "points": 411720,
    "published_at": "2026-12-19T12:05:28+00:00",
    "summary": "娱乐视频切勿当真"
  },
  {
    "id": "bvid:BV1468g6DEWs",
    "domain": "AI",
    "title": "【全100集】(允许白嫖) 2026最全最细的AI教程零基础入门到精通，一周带你小白变大神！全程干货无废话！存下吧，少走99%的弯路！",
    "url": "http://www.bilibili.com/video/av117115386404821",
    "source": "AI产品经理入门教程-",
    "platform": "bilibili",
    "points": 395677,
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
    "points": 388564,
    "published_at": "2025-03-22T04:02:08+00:00",
    "summary": "很多人都想学编程,但被高门槛劝退。本期给大家介绍一款零门槛的AI编程工具-豆包电脑版。通过3个实战案例,带你体验如何用AI轻松实现编程。\n\n豆包电脑版特点:\n- 中文界面,所见即所得\n- 支持html代码预览\n- 支持Python运行\n- 可生成完整项目代码\n- 历史版本管理\n- 代码一键导出\n\n时间戳\n00:00 为什么要学AI编程\n03:19 案例1:图片压缩网站实战\n04:15 案例2:数据"
  },
  {
    "id": "bvid:BV1vG8QzcE5X",
    "domain": "AI",
    "title": "Claude使用指南，claude code零基础教程，claude code安装配置到实战",
    "url": "http://www.bilibili.com/video/av114933744272468",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 360623,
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
    "points": 353828,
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
    "points": 260512,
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
    "points": 258298,
    "published_at": "2026-06-02T05:57:01+00:00",
    "summary": "【2026最新版】这绝对是B站讲的最好的Cursor全流程实战教程， 全程干货无废话，学完即就业！\n视频教程 附 所需源码 文档 软件"
  },
  {
    "id": "bvid:BV1sZMq6qEko",
    "domain": "AI",
    "title": "从0做出你的第一个App ｜ 零基础AI编程保姆教程",
    "url": "http://www.bilibili.com/video/av117038647352026",
    "source": "木子不写代码",
    "platform": "bilibili",
    "points": 249972,
    "published_at": "2026-08-07T12:15:00+00:00",
    "summary": "这期视频，我会手把手带你，用 AI 做出你的第一个 App。\n全程假设你没有任何编程和AI的基础，\n我们从如何写需求提示词开始，\n到确定页面结构和设计，\n产品需求文档，\n开发计划，\n第一版APP验收，\ngit代码存档，\n二次开发，\n界面美化，\n做好的APP也会开源给到大家，\n我也会演示如何获取这个项目源代码并且用AI继续定制开发，\n视频到最后，\n你会收获一个为自己的工作和生活定制的专属APP！\n和"
  },
  {
    "id": "bvid:BV15XDfBSE2t",
    "domain": "AI",
    "title": "ClaudeCode平替:OpenCode详细使用教程看这一个就够了（内含超详细安装文档+软件安装包）",
    "url": "http://www.bilibili.com/video/av116379604881806",
    "source": "鹏哥C语言",
    "platform": "bilibili",
    "points": 235380,
    "published_at": "2026-04-13T09:00:00+00:00",
    "summary": "opencodeopencode使用全攻略opencode教程opencode和claudecodeopencode使用技巧opencode实战opencode coworkopencode安装opencode开发opencode使用教程opencode教程opencode安装教程opencode使用全攻略opencode和claudecodeopencode skillsopencode插件op"
  },
  {
    "id": "bvid:BV1KDNA6eEgr",
    "domain": "AI",
    "title": "Claude Code 暗藏监控后门！专门标记中国用户｜Unicode 隐写 + 时区检测深度拆解",
    "url": "http://www.bilibili.com/video/av116901594337479",
    "source": "网络小白_Uncle城",
    "platform": "bilibili",
    "points": 232588,
    "published_at": "2026-07-12T03:30:00+00:00",
    "summary": "2026年6月30日，Reddit用户逆向Claude Code时撞见了一套隐藏的检测代码：每次AI请求，用一个肉眼无法分辨的Unicode字符，标记出你是不是【中国用户】。这个后门从4月2日运行到被发现，整整三个月。\n这期视频拆解了完整技术链路：\n├ 时区检测 + 147条加密域名黑名单（XOR key=91）\n├ Unicode隐写术：U+0027 → U+2019/U+02BC/U+02B9"
  },
  {
    "id": "bvid:BV1TTR8BaEnL",
    "domain": "AI",
    "title": "Claude Code 零基础终极教程：安装、换模型、插件、Hooks、Skills、Subagents、实战项目一次讲透！",
    "url": "http://www.bilibili.com/video/av116529475622752",
    "source": "木子不写代码",
    "platform": "bilibili",
    "points": 226238,
    "published_at": "2026-05-07T08:00:00+00:00",
    "summary": "这是你能看到的最完整的 Claude Code 零基础系统教程。\n\n\n我们将深度拆解：\n\n1️⃣ 基础入门：安装、第三方模型接入、权限系统。\n\n2️⃣ 核心进阶：Tools、Hooks、Skills、Subagents 及自动化流程。\n\n3️⃣ 项目实战：从零构建一个真实可用的 AI 网页 App。\n\n\n视频跟到最后，你不只是学会写代码，而是掌握 AI 智能体的工作逻辑。我是木子，只提供 AI 时"
  },
  {
    "id": "bvid:BV1b5AeeGEFc",
    "domain": "AI",
    "title": "Cursor太贵？分享三个免费AI编程方案+海量编程技巧【如何看待AI编程】",
    "url": "http://www.bilibili.com/video/av114025056699722",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 163162,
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
    "points": 156165,
    "published_at": "2025-04-19T14:16:51+00:00",
    "summary": "MCP终极指南   带你深入掌握MCP（进阶篇） #mcp #llm #ai #编程 #代码 #教程 #deepseek #cline #vscode \n\n时间轴：\n00:00 视频内容介绍\n01:12 自己动手写一个 MCP Server\n11:00 MCP 底层协议分析的原理与方法\n12:48 实战解析：MCP 底层协议的完整剖析过程\n20:54 使用 MCP 底层协议直接与 MCP Serv"
  },
  {
    "id": "bvid:BV1VL3F6pE9K",
    "domain": "AI",
    "title": "0基础入门智能体agent测试：AI测试基础+AI智能体(Agent)测试从零入门全攻略，2026最新版！",
    "url": "http://www.bilibili.com/video/av116991151113881",
    "source": "黑马测试",
    "platform": "bilibili",
    "points": 148195,
    "published_at": "2026-07-27T09:19:37+00:00",
    "summary": "还在卷传统软件测试？2026年必学的AI智能体(Agent)测试来了！本期视频专为0基础小白打造，从软件测试基础讲起...若要本视频配套资源笔记可加up主企微（请看置顶留言最后一句话）。"
  },
  {
    "id": "bvid:BV1PgCmY9EKu",
    "domain": "AI",
    "title": "Cursor教程：实现自动化写文章，让AI 7*24小时为你打工｜ChatGPT｜AI进化论-花生",
    "url": "http://www.bilibili.com/video/av113328902905646",
    "source": "花叔v",
    "platform": "bilibili",
    "points": 135835,
    "published_at": "2024-10-18T14:35:55+00:00",
    "summary": "👏 欢迎加入我的知识星球「AI编程：从入门到精通」：https://t.zsxq.com/BFTPI\n🤖 OpenAI API充值入口：https://platform.openai.com/settings/organization/billing/overview\n\n这期视频主要是像你介绍如何使用Cursor写自动化脚本，实现让ChatGPT为你自动化写作的目的。以小红书读书博主为例，演示了使"
  },
  {
    "id": "bvid:BV1nS411A7LJ",
    "domain": "AI",
    "title": "90%的人不知道，轻量服务器和云服务器的区别？5分钟带你速通选购指南！",
    "url": "http://www.bilibili.com/video/av1905903642",
    "source": "IT咖啡馆",
    "platform": "bilibili",
    "points": 134766,
    "published_at": "2024-06-28T10:07:28+00:00",
    "summary": "云服务器是云计算最基础的内容之一，用过的朋友们应该也听过一个产品：轻量应⽤服务器。它的价格比一般云服务器价格更便宜，看起来非常诱人。今天我用一个视频带你搞懂轻量应⽤服务器，我会从产品功能、购买形态、付费方式等方面解析，轻量应用服务器相较于传统云服务器的差别。"
  },
  {
    "id": "bvid:BV13A2WzHEwS",
    "domain": "AI",
    "title": "2027年AI学习指南：换个视角掌握所有AI Agent",
    "url": "http://www.bilibili.com/video/av117861989221779",
    "source": "Topbook",
    "platform": "bilibili",
    "points": 119058,
    "published_at": "2026-12-28T04:23:45+00:00",
    "summary": "这张图，在最近一年帮我用完全不同的视角，理解和掌握了目前市面上几乎所有 AI Agent 工具。让我知道到底应该拿它们来帮我做哪些事情，以及要用好它们，我到底应该具备哪些能力，又该如何习得这些能力。简单来说，现在大部分的 AI Agent 工具都是一种「元工具」（Meta Tool）。具体而言，它们是制造工具的工具、驱动工具的工具、连接工具的工具、摧毁工具的工具，最后，他们本身也是成为工具的工具。"
  },
  {
    "id": "bvid:BV1LZkCzrEJ8",
    "domain": "AI",
    "title": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av117722285409308",
    "source": "AIAgent开发",
    "platform": "bilibili",
    "points": 111311,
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
    "points": 94588,
    "published_at": "2025-03-29T14:02:03+00:00",
    "summary": "Hello 大家好，不需要懂任何编程知识，也不需要写一行代码，10 分钟让你彻底学会 AI 编程！手把手带你从:\n- 0基础到入门\n- 用户端的选择\n- 开发出一款非常有实用价值的应用\n- 借助 AI 来画设计图！\n- 接入 Deepseek 和把数据存在云服务器\n- 实用的 AI 进阶技巧"
  },
  {
    "id": "bvid:BV19ym1zdECb",
    "domain": "AI",
    "title": "【2027最新】B站最全最细的AI教程零基础入门到精通，一周带你从小白到大神！手把手教你快速掌握AI核心技能，一次性搞懂AI应用开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av117794578436043",
    "source": "大模型官方课程",
    "platform": "bilibili",
    "points": 84430,
    "published_at": "2026-12-16T06:36:21+00:00",
    "summary": "【2027 全新 AI 系统课｜零基础从入门到落地，全套资料看置顶自取】 \n专为 AI 零基础人群打造，从基础概念到独立解决真实问题，手把手带你走完完整成长路径。\n✅ 认知扫盲：搞懂 AI 与大模型的本质、能力边界，避开营销噱头踩坑 \n✅ 核心技能：提示词工程、多轮对话方法论，搞定 AI 稳定高质量输出 \n✅ 进阶突破：AI 工作流搭建、智能体开发、多工具协同提效 \n✅ 全场景实战：办公写作、数据"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 82432,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 62084,
    "published_at": "2026-10-30T11:52:06+00:00",
    "summary": "一句话，让 AI 帮我们完成第一个 STM32C5 程序！🚀\n本期我们一起认识 AI Agent，学习如何描述开发需求，并借助开源的 STM32C5DevSkills，让 AI 完成工程创建、芯片配置、代码编写和编译烧录，让律动小板上的小灯闪烁起来！\n也特别感谢 @意法半导体中国   对本系列教程的支持～下期我们再亲手走一遍开发流程，把 Agent 替我们完成的工作，一步步搞明白！"
  },
  {
    "id": "bvid:BV1hmb26ZEws",
    "domain": "AI",
    "title": "DeepSeek Harness 实测  Claude Code 对比后，梁神我错了 差距比我想的大",
    "url": "http://www.bilibili.com/video/av117100337236191",
    "source": "程序员晓刘",
    "platform": "bilibili",
    "points": 51721,
    "published_at": "2026-08-15T16:01:38+00:00",
    "summary": "这期用同一个 DeepSeek Pro 0813 模型，分别在 Claude Code 和 DeepSeek Harness 里完成同样的任务，对比工具链对最终效果的影响。\n实测内容包括：\nFPS 游戏 Demo、灯塔预警沙盘、手枪组装动画、显示器组装动画，以及 DeepSeek Harness 的插件化源码流程。\n整体看下来，模型本身当然重要，但 Harness 在插件化、流程记录、缓存命中和任"
  },
  {
    "id": "bvid:BV1SqdeBnEvV",
    "domain": "AI",
    "title": "Cursor助手｜Cursor自定义模型API｜0门槛永久免费的cursor byok",
    "url": "http://www.bilibili.com/video/av116415373778266",
    "source": "leookun",
    "platform": "bilibili",
    "points": 51479,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV1oLGcz5EEb",
    "domain": "AI",
    "title": "详解8款AI编程工具：哪款更适合你？",
    "url": "http://www.bilibili.com/video/av114822561662583",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 51192,
    "published_at": "2025-07-09T09:35:12+00:00",
    "summary": "详解8款AI编程工具：哪款更适合你？\n如何选择\n从需求层面\n1）如果是小项目，小脚本，练手，选择顺序如下\ntrae&gt;windsurf&gt;trae国内版&gt;灵码&gt;codebuddy\n2）如果是中大型项目，且你没有编程基础，那么选择放弃\n如果是中大型项目，且你有编程基础，预算一般，则选择如下优先级\n cursor&gt;augment-code&gt;trae\n预算充足，则选择如下"
  },
  {
    "id": "bvid:BV1EF1ZztEWh",
    "domain": "AI",
    "title": "盘点2026年GitHub 50大开源项目，附实机演示和个人点评【GitHub｜存档2026】",
    "url": "http://www.bilibili.com/video/av117863398510543",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 43080,
    "published_at": "2026-12-28T10:20:05+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1Yhb66LEaF",
    "domain": "AI",
    "title": "3分钟，教你什么是vibe coding",
    "url": "http://www.bilibili.com/video/av117115000524101",
    "source": "开pro",
    "platform": "bilibili",
    "points": 42669,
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
    "points": 42097,
    "published_at": "2026-04-05T04:02:16+00:00",
    "summary": "【别再看电脑了！】一行命令，让Claude Code实现远程调用🔥\n还在守着电脑终端敲Prompt？太Low了！今天手把手教你用 cc-connect 把Claude Code接入即时通讯工具，实现远程开发。\n👉 本期视频你将学到：\n1️⃣ 一行命令极速部署，无需复杂后端\n2️⃣ 手机端直接操控：发语音、发文字，AI帮你写代码、修Bug\n3️⃣ 远程开发实战：躺在沙发上用手机调优项目\n从此手机就是"
  },
  {
    "id": "bvid:BV1ecSYzsEem",
    "domain": "AI",
    "title": "用40年前的古董Vibe Coding做游戏 ?",
    "url": "http://www.bilibili.com/video/av117845178456007",
    "source": "GeekLogic",
    "platform": "bilibili",
    "points": 41288,
    "published_at": "2026-12-25T11:00:00+00:00",
    "summary": "我们的电脑里都有一个程序叫终端。macOS 的 Terminal，Linux 的各种终端软件，甚至连Windows都有Windows Terminal。但很少有人问：它为什么叫终端？它原本不是软件，而是一台摆在桌上的独立机器。它不负责计算，只负责输入和输出。这台Freedom 100终端是1982年生产的。在40多年后的今天，我想让它做一件当年无法想象的事：\n 用它，去 Vibe Coding一个"
  },
  {
    "id": "bvid:BV1GvUazJEg4",
    "domain": "AI",
    "title": "当我vibe coding",
    "url": "http://www.bilibili.com/video/av117806288936605",
    "source": "程序员牛牛学长",
    "platform": "bilibili",
    "points": 39155,
    "published_at": "2026-12-26T10:55:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1sQaL6vEkb",
    "domain": "AI",
    "title": "小白向，ai入门第一课：agent的部署和使用！",
    "url": "http://www.bilibili.com/video/av117349378166797",
    "source": "沈三殊",
    "platform": "bilibili",
    "points": 38888,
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
    "points": 30102,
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
    "points": 29839,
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
    "id": "hn:51036170",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang says Nvidia will now be a frontier AI model company",
    "url": "https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda",
    "source": "theanonymousone",
    "platform": "hackernews",
    "points": 1287,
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
    "points": 437,
    "published_at": "2026-12-27T13:29:24+00:00",
    "summary": ""
  },
  {
    "id": "hn:51106320",
    "domain": "AI 算力 / 半导体",
    "title": "TSMC is looking to raise prices by 5% to 10% next year",
    "url": "https://www.neowin.net/news/tsmcs-reported-2027-price-hike-could-make-your-next-pc-or-phone-cost-more/",
    "source": "giuliomagnifico",
    "platform": "hackernews",
    "points": 129,
    "published_at": "2026-12-29T16:49:53+00:00",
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
    "id": "hn:51110632",
    "domain": "AI 算力 / 半导体",
    "title": "NVIDIA open weight model Nemotron 4 reported to beat Claude Fable 5.2",
    "url": "https://twitter.com/QadmiriOmar/status/2137953039151755546",
    "source": "bigwheels",
    "platform": "hackernews",
    "points": 26,
    "published_at": "2026-12-29T21:48:17+00:00",
    "summary": ""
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
    "id": "rss:https://www.eetimes.com/ai-demand-pushes-lead-times-for-motion-control-components-to-12-months/",
    "domain": "AI 算力 / 半导体",
    "title": "AI Demand Pushes Lead Times for Motion Control Components to 12 Months",
    "url": "https://www.eetimes.com/ai-demand-pushes-lead-times-for-motion-control-components-to-12-months/",
    "source": "Yashasvini Razdan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T09:00:00+00:00",
    "summary": "Chip tool makers wait on encoders and bearings as AI demand outpaces suppliers. The post AI Demand Pushes Lead Times for Motion Control Components to 12 Months appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/macdermid-alpha-brings-sic-gan-packaging-materials-to-india/",
    "domain": "AI 算力 / 半导体",
    "title": "MacDermid Alpha Brings SiC, GaN Packaging Materials to India",
    "url": "https://www.eetimes.com/macdermid-alpha-brings-sic-gan-packaging-materials-to-india/",
    "source": "Yashasvini Razdan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T16:00:00+00:00",
    "summary": "MacDermid Alpha’s Bengaluru applications lab and localization plans aim to serve demand from EVs, data centers, and renewable energy. The post MacDermid Alpha Brings SiC, GaN Packaging Materials to In"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/elon-musk-denies-that-spacexsi-gets-discounts-from-nvidia-on-ai-hardware-were-paying-the-same-price-as-everyone-else-says-ceo-but-doesnt-address-other-possible-perks",
    "domain": "AI 算力 / 半导体",
    "title": "Elon Musk denies that SpaceXSI gets discounts from Nvidia on AI hardware — ‘We’re paying the same price as everyone else’, says CEO, but doesn't address other possible perks",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/elon-musk-denies-that-spacexsi-gets-discounts-from-nvidia-on-ai-hardware-were-paying-the-same-price-as-everyone-else-says-ceo-but-doesnt-address-other-possible-perks",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T20:49:42+00:00",
    "summary": "SpaceXSI CEO Elon Musk has denied that his company receives discounts from Nvidia on the company's AI GPUs, although he didn't address whether the company is getting other forms of preferential treatm"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/moore-threads-s180-graphics-card-touts-rtx-5080-class-performance-with-96gb-of-vram-new-high-end-chinese-gpu-promises-to-do-it-all-for-gaming-and-local-ai",
    "domain": "AI 算力 / 半导体",
    "title": "Moore Threads S180 graphics card touts RTX 5080-class performance with 96GB of VRAM — new high-end Chinese GPU promises to do it all for gaming and local AI",
    "url": "https://www.tomshardware.com/pc-components/gpus/moore-threads-s180-graphics-card-touts-rtx-5080-class-performance-with-96gb-of-vram-new-high-end-chinese-gpu-promises-to-do-it-all-for-gaming-and-local-ai",
    "source": "Jeffrey Kampman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T19:59:46+00:00",
    "summary": "Chinese GPU and AI accelerator company Moore Threads has unveiled its S180 GPU, a new high-end graphics card that promises RTX 5080-class gaming and compute performance alongside a large 96GB memory p"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/samsungs-speedy-32-inch-odyssey-g7-gaming-monitor-is-an-incredible-usd400-off-an-all-time-low-upgrade-to-a-dual-mode-165-330hz-oled-display-only-usd599",
    "domain": "AI 算力 / 半导体",
    "title": "Samsung’s speedy 32-inch Odyssey G7 gaming monitor is an incredible $400 off, an all-time low",
    "url": "https://www.tomshardware.com/pc-components/samsungs-speedy-32-inch-odyssey-g7-gaming-monitor-is-an-incredible-usd400-off-an-all-time-low-upgrade-to-a-dual-mode-165-330hz-oled-display-only-usd599",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T17:00:00+00:00",
    "summary": "Upgrade your display with Samsung’s 32-inch Odyssey OLED G7 that's over $400 (45%) off. Snag a dual-mode 4K gaming monitor with a fast 165Hz refresh rate and speedy 330Hz at FHD for only $599 at Samsu"
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/mysterious-ps3-disc-error-prevents-pre-2010-games-from-running-on-original-consoles-collectors-blame-a-latent-flaw-in-black-label-pressings-that-damages-discs-encryption-keys",
    "domain": "AI 算力 / 半导体",
    "title": "Mysterious PS3 disc error prevents pre-2010 games from running on original consoles",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/mysterious-ps3-disc-error-prevents-pre-2010-games-from-running-on-original-consoles-collectors-blame-a-latent-flaw-in-black-label-pressings-that-damages-discs-encryption-keys",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T16:45:00+00:00",
    "summary": "Widespread reports of PS3 error 80010514 may be related to a latent manufacturing flaw in early game pressings. Some games released before 2010 fail to run even when in seemingly perfect condition. Af"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ram/soaring-pc-hardware-prices-fuel-workplace-gpu-ram-and-ssd-hardware-theft-in-south-korea-usd128-000-sk-hynix-ram-heist-stolen-battery-plant-ssds-and-warehouse-gpu-theft-detailed",
    "domain": "AI 算力 / 半导体",
    "title": "Soaring PC hardware prices fuel workplace GPU, RAM, and SSD hardware theft in South Korea",
    "url": "https://www.tomshardware.com/pc-components/ram/soaring-pc-hardware-prices-fuel-workplace-gpu-ram-and-ssd-hardware-theft-in-south-korea-usd128-000-sk-hynix-ram-heist-stolen-battery-plant-ssds-and-warehouse-gpu-theft-detailed",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T16:06:35+00:00",
    "summary": "Thieves in South Korea are increasingly targeting used PC components, and even stealing SSDs, GPUs, and memory from machines on the factory floor."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/gaming-headsets/razer-barracuda-v2-pro-review",
    "domain": "AI 算力 / 半导体",
    "title": "Razer Barracuda V2 Pro review: Even more portable",
    "url": "https://www.tomshardware.com/peripherals/gaming-headsets/razer-barracuda-v2-pro-review",
    "source": "Sarah Jacobsson Purewal",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T16:00:00+00:00",
    "summary": "Razer's Barracuda V2 Pro is a wireless headset with simultaneous audio, built-in and detachable mics, ANC, 70 hours of battery life, and a foldable design."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/pc-building/premium-build-atlas-eyrie-building-a-boutique-home-server-with-consumer-components",
    "domain": "AI 算力 / 半导体",
    "title": "Premium Build: Atlas’ Eyrie – building a boutique home server with consumer components",
    "url": "https://www.tomshardware.com/desktops/pc-building/premium-build-atlas-eyrie-building-a-boutique-home-server-with-consumer-components",
    "source": "Niels Broekhuijsen",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T15:30:19+00:00",
    "summary": "Somebody once gave me free will, and it was universally agreed that this was a bad idea."
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/gaming-laptops/lg-teases-the-worlds-lightest-3-46-pound-17-inch-rtx-5060-laptop-it-weighs-less-than-a-14-inch-razer-blade",
    "domain": "AI 算力 / 半导体",
    "title": "LG teases 3.46-pound, 17-inch RTX 5060 laptop — ‘world’s lightest 17-inch Aerominum laptop with GeForce RTX 5060 graphics’ weighs less than the 14-inch Razer Blade",
    "url": "https://www.tomshardware.com/laptops/gaming-laptops/lg-teases-the-worlds-lightest-3-46-pound-17-inch-rtx-5060-laptop-it-weighs-less-than-a-14-inch-razer-blade",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T15:25:41+00:00",
    "summary": "The LG gram Pro 17-inch is light for a laptop with discrete graphics, but a few details remain unknown."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/kioxia-exceria-g3-4tb-ssd-review",
    "domain": "AI 算力 / 半导体",
    "title": "Kioxia Exceria G3 4TB SSD review: PCIe 5.0 Speed, QLC Limits",
    "url": "https://www.tomshardware.com/pc-components/ssds/kioxia-exceria-g3-4tb-ssd-review",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T15:03:14+00:00",
    "summary": "Kioxia’s Exceria G3 brings PCIe 5.0 speeds to the value end of the market and our ample 4TB sample proved capable in bursty, everyday use, but the drive has the usual QLC caveats and lackluster perfor"
  },
  {
    "id": "rss:https://www.tomshardware.com/software/programming/hobbyists-run-neural-networks-and-doom-inside-1985s-super-mario-bros-game-controller-only-memory-exploit-injects-code-right-into-nes-ram",
    "domain": "AI 算力 / 半导体",
    "title": "Hobbyists run neural networks and DOOM inside 1985's Super Mario Bros. game",
    "url": "https://www.tomshardware.com/software/programming/hobbyists-run-neural-networks-and-doom-inside-1985s-super-mario-bros-game-controller-only-memory-exploit-injects-code-right-into-nes-ram",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T14:46:22+00:00",
    "summary": "A tool-assisted speedrun uncovered a new arbitrary code execution method in 'Super Mario Bros.,' letting players inject 6502 instructions with controller inputs alone. Hobbyists are now using the expl"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/silicon-powers-4tb-pcie-4-0-ssd-is-now-less-than-usd0-12-cents-per-gb-at-almost-usd100-off-its-one-of-the-best-deals-available-for-a-4tb-pcie-4-0-m-2-ssd",
    "domain": "AI 算力 / 半导体",
    "title": "Silicon Power’s 4TB PCIe 4.0 SSD is now less than $0.12 cents per GB – at almost $100 off, it’s one of the best deals available for a 4TB PCIe 4.0 M.2 SSD",
    "url": "https://www.tomshardware.com/pc-components/silicon-powers-4tb-pcie-4-0-ssd-is-now-less-than-usd0-12-cents-per-gb-at-almost-usd100-off-its-one-of-the-best-deals-available-for-a-4tb-pcie-4-0-m-2-ssd",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T14:45:46+00:00",
    "summary": "The Silicon Power 4TB UD90 PCIe 4.0 SSD is only 11.5 cents per GB at Newegg. It's a great option for anyone who doesn't need the fastest (or most expensive) drive."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/big-tech-offers-up-to-usd295-000-a-year-salaries-for-community-managers-to-win-over-residents-near-data-centers-anthropic-openai-and-meta-ramp-up-local-outreach-amid-over-500-bans-and-moratoriums",
    "domain": "AI 算力 / 半导体",
    "title": "Big Tech offers up to $295,000 a year salaries for community managers to win over residents near data centers",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/big-tech-offers-up-to-usd295-000-a-year-salaries-for-community-managers-to-win-over-residents-near-data-centers-anthropic-openai-and-meta-ramp-up-local-outreach-amid-over-500-bans-and-moratoriums",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T14:15:49+00:00",
    "summary": "Anthropic, OpenAI, and other tech companies are spending hundreds of thousands of dollars on people who will help make their data centers more acceptable to surrounding communities."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cryptomining/china-plans-to-ban-bitcoin-mining-hardware-production-sales-and-storage-worlds-three-largest-bitcoin-miner-suppliers-may-have-to-shift-more-output-overseas",
    "domain": "AI 算力 / 半导体",
    "title": "China plans to ban Bitcoin mining hardware production, sales, and storage",
    "url": "https://www.tomshardware.com/tech-industry/cryptomining/china-plans-to-ban-bitcoin-mining-hardware-production-sales-and-storage-worlds-three-largest-bitcoin-miner-suppliers-may-have-to-shift-more-output-overseas",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T13:21:23+00:00",
    "summary": "Proposed restrictions in China could force world's largest suppliers to move manufacturing of Bitcoin miners overseas."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores",
    "domain": "AI 算力 / 半导体",
    "title": "Free tool unlocks disabled CUDA cores on RTX 40-series GPUs without a VBIOS flash",
    "url": "https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T13:00:00+00:00",
    "summary": "Modders are enabling disabled CUDA cores on Nvidia GeForce RTX 40-series GPUs with the free nv-uefi-unlocker tool."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/asus-acer-and-msi-inventories-rocket-as-they-seek-to-protect-themselves-from-price-rises-but-consumers-are-losing-interest-in-their-pricey-pcs",
    "domain": "AI 算力 / 半导体",
    "title": "Asus, Acer, and MSI inventories rocket as they seek to protect themselves from price rises",
    "url": "https://www.tomshardware.com/pc-components/asus-acer-and-msi-inventories-rocket-as-they-seek-to-protect-themselves-from-price-rises-but-consumers-are-losing-interest-in-their-pricey-pcs",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T12:42:51+00:00",
    "summary": "Taiwan’s biggest PC brands have been stockpiling components to ensure they have enough parts to assemble laptops and desktops for the markets they serve. At the same time, the PCs they market are beco"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/researchers-stand-48-dram-dies-on-edge-aim-to-put-336gb-of-memory-directly-atop-a-gpu-rivals-hbm4e-without-tsvs-targets-84gb-and-3-1-tb-s-per-stack-at-less-than-half-the-energy",
    "domain": "AI 算力 / 半导体",
    "title": "Researchers stand 48 DRAM dies on edge, aim to put 336GB of memory directly atop a GPU",
    "url": "https://www.tomshardware.com/pc-components/dram/researchers-stand-48-dram-dies-on-edge-aim-to-put-336gb-of-memory-directly-atop-a-gpu-rivals-hbm4e-without-tsvs-targets-84gb-and-3-1-tb-s-per-stack-at-less-than-half-the-energy",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T12:30:00+00:00",
    "summary": "Japanese researchers propose HBM-like memory cubes that offer 84GB capacity and 3.1 TB/s bandwidth."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/south-korea-emerges-as-a-new-route-for-rtx-5090-smuggling-into-china-gpus-reportedly-surface-with-korean-market-warranty-stickers",
    "domain": "AI 算力 / 半导体",
    "title": "South Korea emerges as a new route for RTX 5090 smuggling into China, triples prices to $12,000",
    "url": "https://www.tomshardware.com/pc-components/gpus/south-korea-emerges-as-a-new-route-for-rtx-5090-smuggling-into-china-gpus-reportedly-surface-with-korean-market-warranty-stickers",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T12:00:00+00:00",
    "summary": "RTX 5090 graphics cards bearing Korean warranty stickers have reportedly surfaced in Shenzhen, raising concerns that South Korea could become a major GPU diversion route."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/linux/open-source-linux-on-mac-project-claims-1-5-2-8x-battery-life-improvement-on-m4-max-macs-aurora-silicon-linux-found-the-biggest-gains-from-dropping-gpu-wakes-by-99-8-percent",
    "domain": "AI 算力 / 半导体",
    "title": "Open-source Linux project nearly triples battery life on M4 Max MacBook Pro",
    "url": "https://www.tomshardware.com/software/linux/open-source-linux-on-mac-project-claims-1-5-2-8x-battery-life-improvement-on-m4-max-macs-aurora-silicon-linux-found-the-biggest-gains-from-dropping-gpu-wakes-by-99-8-percent",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T11:30:00+00:00",
    "summary": "Linux-on-Mac project Aurora Silicon says it has achieved significant battery life improvements with a wide range of patches to the drivers included in the package."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/programming/gpu-accelerated-c-compiler-produces-a-linux-kernel-49x-faster-than-an-epyc-cpu-with-only-an-rtx-3090-experimental-effort-yields-impressive-results-but-currently-produces-in-slower-binaries",
    "domain": "AI 算力 / 半导体",
    "title": "RTX 3090 compiles 1.46 million lines of Linux kernel code 49x faster than an AMD EPYC CPU",
    "url": "https://www.tomshardware.com/software/programming/gpu-accelerated-c-compiler-produces-a-linux-kernel-49x-faster-than-an-epyc-cpu-with-only-an-rtx-3090-experimental-effort-yields-impressive-results-but-currently-produces-in-slower-binaries",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T11:00:00+00:00",
    "summary": "The new gpucc, a CUDA-based C compiler, can tear through compilation up to 61x faster than an AMD Epyc 7H12 CPU, though the resulting binary runs up to 7.2x slower than expected right now."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/us-navy-highlights-benefits-of-shipboard-3d-printing-for-mission-readiness-onboard-workshops-can-make-critical-parts-in-hours-avoiding-weeks-long-waits-for-traditional-logistics-supply-chains",
    "domain": "AI 算力 / 半导体",
    "title": "US Navy highlights benefits of shipboard 3D printing for mission readiness",
    "url": "https://www.tomshardware.com/3d-printing/us-navy-highlights-benefits-of-shipboard-3d-printing-for-mission-readiness-onboard-workshops-can-make-critical-parts-in-hours-avoiding-weeks-long-waits-for-traditional-logistics-supply-chains",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T20:30:49+00:00",
    "summary": "The high seas aren't the first place you might expect to find a 3D printer, but the US Navy is highlighting how it's deploying the technology to cut down wait times for key parts from weeks to hours."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-powered-traffic-lights-cause-gridlock-in-montreal-suburb-during-holiday-shopping-rush-city-officials-claim-traffic-volume-overwhelmed-system-undergoing-pilot-program",
    "domain": "AI 算力 / 半导体",
    "title": "AI-powered traffic lights cause gridlock in Montréal suburb during holiday shopping rush",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-powered-traffic-lights-cause-gridlock-in-montreal-suburb-during-holiday-shopping-rush-city-officials-claim-traffic-volume-overwhelmed-system-undergoing-pilot-program",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T20:00:00+00:00",
    "summary": "An AI-powered traffic light control system caused a traffic jam at a busy intersection in a Montréal suburb during the holiday rush. Saint-Jérôme city officials attribute the failure to unexpected tra"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/donald-trump-says-he-wont-sign-or-veto-new-ai-chip-restrictions-on-china-but-its-set-to-become-law-anyway-bundled-ai-legislation-will-pass-in-2027-with-veto-proof-majority",
    "domain": "AI 算力 / 半导体",
    "title": "Donald Trump says he won’t sign or veto new AI chip restrictions on China, but it’s set to become law anyway",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/donald-trump-says-he-wont-sign-or-veto-new-ai-chip-restrictions-on-china-but-its-set-to-become-law-anyway-bundled-ai-legislation-will-pass-in-2027-with-veto-proof-majority",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T18:38:36+00:00",
    "summary": "AI Overwatch Act, the Chip Security Act, and the MATCH Act set to become laws even without Trump's approval."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/china-calls-for-international-cooperation-in-new-all-encompassing-ai-bill-draft-guardrails-have-been-in-development-since-2017",
    "domain": "AI 算力 / 半导体",
    "title": "China calls for ‘international cooperation’ in new all-encompassing 81-article law",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/china-calls-for-international-cooperation-in-new-all-encompassing-ai-bill-draft-guardrails-have-been-in-development-since-2017",
    "source": "Chandraveer Mathur",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T18:00:00+00:00",
    "summary": "China's top legislators set to review a sweeping AI law draft that hopes to unify existing rules, create an oversight body, and set tiered safety standards for domestic and foreign AI. The law is expe"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/big-tech/u-s-sanctioned-irish-kinahan-cartel-allegedly-bribed-senior-nvidia-employee-for-ai-chips-for-middle-eastern-supply-chain-report-cites-usd100-000-cash-payment-perks-and-fixer-photo",
    "domain": "AI 算力 / 半导体",
    "title": "U.S.-sanctioned Irish Kinahan cartel allegedly bribed senior Nvidia employee for AI chips for Middle Eastern supply chain",
    "url": "https://www.tomshardware.com/tech-industry/big-tech/u-s-sanctioned-irish-kinahan-cartel-allegedly-bribed-senior-nvidia-employee-for-ai-chips-for-middle-eastern-supply-chain-report-cites-usd100-000-cash-payment-perks-and-fixer-photo",
    "source": "Oliver Haslam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T17:35:00+00:00",
    "summary": "Nvidia's Middle Eastern supply chain may have been infiltrated by the Kinahan cartel amid claims that a senior employee has been bribed in exchange for the company's AI chips."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/us-removes-ban-from-chinas-premiere-memory-chip-maker-to-allow-more-dram-to-flow-to-federal-contractors-cxmt-removed-from-list-of-barred-chinese-military-companies",
    "domain": "AI 算力 / 半导体",
    "title": "US removes ban from China’s premiere memory chip maker to allow more DRAM to flow to federal contractors",
    "url": "https://www.tomshardware.com/pc-components/dram/us-removes-ban-from-chinas-premiere-memory-chip-maker-to-allow-more-dram-to-flow-to-federal-contractors-cxmt-removed-from-list-of-barred-chinese-military-companies",
    "source": "Sayem Ahmed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T17:15:00+00:00",
    "summary": "The U.S. Department of Defense issued a notice removing Chinese memory maker ChangXin Memory Technologies, or CXMT, from a list of Chinese military companies."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/motherboards/asrock-shows-off-new-intel-z990-motherboards-other-pc-components-ahead-of-ces-2027-next-gen-boards-520hz-triple-mode-gaming-monitor-3-000w-supply-and-more-teased-before-the-show-opens",
    "domain": "AI 算力 / 半导体",
    "title": "ASRock shows off new Intel Z990 motherboards, other PC components ahead of CES 2027",
    "url": "https://www.tomshardware.com/pc-components/motherboards/asrock-shows-off-new-intel-z990-motherboards-other-pc-components-ahead-of-ces-2027-next-gen-boards-520hz-triple-mode-gaming-monitor-3-000w-supply-and-more-teased-before-the-show-opens",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T16:50:00+00:00",
    "summary": "ASRock's sneak peek gives us a lot to look forward to at CES 2027. From new Z990 boards with M.2 sockets above the PCIe slot to massive 3,000W power supplies, new monitors, and AIOs, we'll be busy at "
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-engineer-says-claude-should-be-allowed-to-kill-in-some-circumstances-compares-lethal-ai-autonomy-to-police-military-and-congressionally-authorized-acts-of-war",
    "domain": "AI 算力 / 半导体",
    "title": "Anthropic engineer says Claude 'should be allowed to kill in some circumstances'",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-engineer-says-claude-should-be-allowed-to-kill-in-some-circumstances-compares-lethal-ai-autonomy-to-police-military-and-congressionally-authorized-acts-of-war",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T16:27:53+00:00",
    "summary": "In a now-deleted X post, Anthropic engineer Michael Graczyk said that Claude \"should be allowed to kill in some circumstances,\" with guardrails similar to those employed for police, the military, or g"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/power-supplies/cooler-master-mwe-gold-1000-v4-power-supply-review",
    "domain": "AI 算力 / 半导体",
    "title": "Cooler Master MWE Gold 1000 V4 power supply review: Platinum certified, sensibly priced",
    "url": "https://www.tomshardware.com/pc-components/power-supplies/cooler-master-mwe-gold-1000-v4-power-supply-review",
    "source": "E. Fylladitakis",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T16:00:00+00:00",
    "summary": "Cooler Master scales its fourth-generation MWE Gold up to 1000W, keeping GPU Shield and the compact 140 mm chassis while adding Cybenetics Platinum certification at a sensible price."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/nintendo/unreleased-nintendo-switch-2-homebrew-said-to-put-pc-games-on-the-console-ounce86-runs-linux-with-windows-and-x86-translation-layers-to-play-various-3d-titles-smoothly",
    "domain": "AI 算力 / 半导体",
    "title": "Unreleased Nintendo Switch 2 homebrew said to put PC games on the console",
    "url": "https://www.tomshardware.com/video-games/nintendo/unreleased-nintendo-switch-2-homebrew-said-to-put-pc-games-on-the-console-ounce86-runs-linux-with-windows-and-x86-translation-layers-to-play-various-3d-titles-smoothly",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T15:35:12+00:00",
    "summary": "Ounce86 is an upcoming homebrew for the Switch 2, making PC games playable using Linux and Windows compatibility layers."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/seagate-replaces-customers-limited-edition-cyberpunk-2077-ssd-after-online-backlash-but-the-original-usd1-000-drive-was-destroyed-along-with-all-data",
    "domain": "AI 算力 / 半导体",
    "title": "Seagate replaces rare $1,000 Cyberpunk 2077 SSD after YouTube backlash",
    "url": "https://www.tomshardware.com/pc-components/ssds/seagate-replaces-customers-limited-edition-cyberpunk-2077-ssd-after-online-backlash-but-the-original-usd1-000-drive-was-destroyed-along-with-all-data",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T15:29:41+00:00",
    "summary": "YouTuber details a difficult warranty process that turned around when the case blew up online."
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
    "points": 133,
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
    "id": "rss:https://www.theverge.com/news/1063453/cuba-us-strikes-energy-gas-shipping-costs",
    "domain": "大厂 AI 动态",
    "title": "Trump’s strikes on Cuba put key energy shipping routes at risk",
    "url": "https://www.theverge.com/news/1063453/cuba-us-strikes-energy-gas-shipping-costs",
    "source": "Justine Calma",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T23:24:45+00:00",
    "summary": "The Trump administration's attacks on Cuban military facilities this week suddenly thrust the security of major oil and gas shipping lanes into question. The US is the world's biggest exporter of liqu"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1063402/meta-ai-alexandr-wang-recording",
    "domain": "大厂 AI 动态",
    "title": "Meta’s AI chief called humans ‘stupid’ and predicted a post-AI society where humans don’t work",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1063402/meta-ai-alexandr-wang-recording",
    "source": "Richard Lawler",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T22:44:41+00:00",
    "summary": "Alexandr Wang, Meta's 29-year-old AI chief, told a room of startup founders at a private event this year that the AI his company and others are developing would \"obviously\" outrun their capabilities a"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1063007/beats-powerbeats-pro-2-google-nest-thermostat-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "The Beats Powerbeats Pro 2 are $80 off, marking a new low price",
    "url": "https://www.theverge.com/gadgets/1063007/beats-powerbeats-pro-2-google-nest-thermostat-deal-sale",
    "source": "Sheena Vasani",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T16:30:00+00:00",
    "summary": "If getting more exercise is on your list of New Year’s resolutions, some of our favorite fitness earbuds, the Beats Powerbeats Pro 2, have dropped to a new low price. Now through December 31st, you ca"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1063259/wooting-100he-gaming-keyboard",
    "domain": "大厂 AI 动态",
    "title": "Wooting’s 100HE is its next full-size keyboard, coming in 2027",
    "url": "https://www.theverge.com/tech/1063259/wooting-100he-gaming-keyboard",
    "source": "Stevie Bonifield",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T16:04:50+00:00",
    "summary": "Wooting is returning to full-size keyboards with the 100HE, the successor to the Wooting Two HE it launched nearly six years ago. The 100HE is slated to launch in Q3 2027, but Wooting hasn't announced"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1059344/steelseries-aeon-pro-xbox-pc-controller-review",
    "domain": "大厂 AI 动态",
    "title": "The Aeon Pro is an elite controller for the gamer who has everything else",
    "url": "https://www.theverge.com/tech/1059344/steelseries-aeon-pro-xbox-pc-controller-review",
    "source": "Brad Bourque",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T14:00:00+00:00",
    "summary": "SteelSeries has spent the last few years focused on high-end gaming audio, so the Aeon Pro came as a bit of a surprise when it was announced in September. The controller nails the fundamentals, though"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1062735/catch-app-phone-calls-clicks",
    "domain": "大厂 AI 动态",
    "title": "A new app tries to redefine your relationship with phone calls",
    "url": "https://www.theverge.com/tech/1062735/catch-app-phone-calls-clicks",
    "source": "Allison Johnson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T14:00:00+00:00",
    "summary": "Every new app or startup says they'll improve your life in some way; Catch is the rare service that sounds like it actually might. It's a phone dialer app from one of the cofounders of Clicks, and it'"
  },
  {
    "id": "rss:https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training",
    "domain": "大厂 AI 动态",
    "title": "PlayStation has been training AI on your personal data for months",
    "url": "https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training",
    "source": "Jess Weatherbed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T13:57:14+00:00",
    "summary": "Sony may have been using personal data it automatically collects from PlayStation accounts to train its AI systems for the last few months despite informing users of the change only last week. Accordi"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1058674/claude-docs-slides-office-suite-ai-slop",
    "domain": "大厂 AI 动态",
    "title": "Claude’s office suite is a logical step toward workplace slopification",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1058674/claude-docs-slides-office-suite-ai-slop",
    "source": "Allison Johnson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T13:00:00+00:00",
    "summary": "Claude's version of Google Docs makes perfect sense. If you spend a lot of time with Claude at work, and I know people who do, then why not have a handy place to build shareable documents right alongs"
  },
  {
    "id": "rss:https://www.theverge.com/policy/1062287/democrats-congress-tech-policy-ai-data-centers",
    "domain": "大厂 AI 动态",
    "title": "A guide to Congress’ big plans for Big Tech",
    "url": "https://www.theverge.com/policy/1062287/democrats-congress-tech-policy-ai-data-centers",
    "source": "Lauren Feiner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T13:00:00+00:00",
    "summary": "Democrats talked a big game in the 2026 midterm elections about Big Tech and AI regulation. Come January 3rd, they'll get a chance to put those plans into action. The election was dominated by messagi"
  },
  {
    "id": "rss:https://www.theverge.com/entertainment/1055966/2026-movies-best-most-important",
    "domain": "大厂 AI 动态",
    "title": "The movies we couldn’t stop talking about in 2026",
    "url": "https://www.theverge.com/entertainment/1055966/2026-movies-best-most-important",
    "source": "Marina Galperina",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T12:00:00+00:00",
    "summary": "2026 really brought new meaning to \"let's all go to the movies.\" Sure, there were (as always) IP-driven four-quadrant hits with something for everyone - the feat Hollywood has been trying to achieve s"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/meta-has-been-selling-a-sunny-story-about-ai-but-in-private-its-chief-ai-officer-painted-a-different-picture/",
    "domain": "大厂 AI 动态",
    "title": "Meta has been selling a sunny story about AI, but in private, its chief AI officer painted a different picture",
    "url": "https://techcrunch.com/2026/12/29/meta-has-been-selling-a-sunny-story-about-ai-but-in-private-its-chief-ai-officer-painted-a-different-picture/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T00:02:26+00:00",
    "summary": "If you think anything is private anymore, ask Alexandr Wang how his day is going."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/we-dug-we-pestered-we-published-our-favorite-scoops-of-2026/",
    "domain": "大厂 AI 动态",
    "title": "We dug, we pestered, we published: our favorite scoops of 2026",
    "url": "https://techcrunch.com/2026/12/29/we-dug-we-pestered-we-published-our-favorite-scoops-of-2026/",
    "source": "Zack Whittaker",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T23:23:56+00:00",
    "summary": "Below is a list of some of our favorites that covered cybersecurity and defense, AI, EVs and autonomous vehicles, venture capital, and climate tech."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/xpeng-ceo-says-humanoid-robots-could-become-more-profitable-than-its-cars/",
    "domain": "大厂 AI 动态",
    "title": "XPeng CEO says humanoid robots could become more profitable than its cars",
    "url": "https://techcrunch.com/2026/12/29/xpeng-ceo-says-humanoid-robots-could-become-more-profitable-than-its-cars/",
    "source": "Kate Park",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T20:15:00+00:00",
    "summary": "XPeng founder and CEO He Xiaopeng told TechCrunch that he expects the company’s humanoid robotics business to generate more profit than its automotive business within three to four years."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/spacex-made-future-ventures-investors-a-lot-of-money-now-they-want-more/",
    "domain": "大厂 AI 动态",
    "title": "SpaceX made Future Ventures’ investors a lot of money. Now they want more.",
    "url": "https://techcrunch.com/2026/12/29/spacex-made-future-ventures-investors-a-lot-of-money-now-they-want-more/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T19:44:30+00:00",
    "summary": "Steve Jurvetson and Maryanna Saenko have made their Future Ventures investors a lot of money, largely thanks to SpaceX. And although plenty more people now want in, the two are keeping their new fund "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/why-nuclear-startups-are-supersizing-their-small-modular-reactors/",
    "domain": "大厂 AI 动态",
    "title": "Why nuclear startups are supersizing their small modular reactors",
    "url": "https://techcrunch.com/2026/12/29/why-nuclear-startups-are-supersizing-their-small-modular-reactors/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T16:17:00+00:00",
    "summary": "Nuclear startups are hoping that small modular reactors will bring costs down, but it is still unclear whether the approach will offer a significant cost advantage over conventional nuclear power plan"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/nvidias-ai-empire-a-look-at-its-top-startup-investments/",
    "domain": "大厂 AI 动态",
    "title": "Nvidia’s biggest startup bets since 2023, from AI labs to robots",
    "url": "https://techcrunch.com/2026/12/29/nvidias-ai-empire-a-look-at-its-top-startup-investments/",
    "source": "Marina Temkin",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T16:05:00+00:00",
    "summary": "Over the last few years, Nvidia has used its ballooning fortunes to invest in more than 100 AI startups. Here are the semiconductor giant's largest investments."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/the-18-top-logistics-and-industrial-startups-from-disrupt-startup-battlefield/",
    "domain": "大厂 AI 动态",
    "title": "The 18 top logistics and industrial startups from Disrupt Startup Battlefield",
    "url": "https://techcrunch.com/2026/12/29/the-18-top-logistics-and-industrial-startups-from-disrupt-startup-battlefield/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T16:00:00+00:00",
    "summary": "Every year, TechCrunch’s Startup Battlefield pitch contest draws thousands of applicants. Here is the full list of the 18 logistics and industrial Startup Battlefield 200 selectees, along with a note "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/ai-will-get-cheaper-to-use-and-pricier-to-build-in-2027/",
    "domain": "大厂 AI 动态",
    "title": "AI will get cheaper to use, and pricier to build, in 2027",
    "url": "https://techcrunch.com/2026/12/29/ai-will-get-cheaper-to-use-and-pricier-to-build-in-2027/",
    "source": "Rebecca Bellan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T15:45:00+00:00",
    "summary": "AI investors and founders predict cheaper intelligence, infrastructure consolidation, and pressure on frontier labs’ pricing power in 2027, reshaping how AI companies compete and where investors place"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/29/the-31-top-enterprise-human-resources-and-recruiting-startups-from-disrupt-startup-battlefield/",
    "domain": "大厂 AI 动态",
    "title": "The 31 top enterprise, human resources, and recruiting startups from Disrupt Startup Battlefield",
    "url": "https://techcrunch.com/2026/12/29/the-31-top-enterprise-human-resources-and-recruiting-startups-from-disrupt-startup-battlefield/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T15:00:00+00:00",
    "summary": "While only one startup is crowned the winner of TechCrunch's annual pitch contest, the rest of the Startup Battlefield 200 contenders are notable too. Here are the 31 top enterprise and HR selectees, "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/ais-gift-to-workers-in-2027-could-be-more-security-holes-to-patch/",
    "domain": "大厂 AI 动态",
    "title": "AI’s gift to workers in 2027 could be more security holes to patch",
    "url": "https://techcrunch.com/2026/12/28/ais-gift-to-workers-in-2027-could-be-more-security-holes-to-patch/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T22:30:28+00:00",
    "summary": "AI hasn't brought a job apocalypse yet, but it's squeezing junior programmers while creating construction work and, potentially, more demand for people to defend against cyber threats."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/openai-thinks-perplexity-could-help-put-a-speed-limit-on-ai-researchers-see-some-blind-spots/",
    "domain": "大厂 AI 动态",
    "title": "Can a word-guessing game keep AI under control?",
    "url": "https://techcrunch.com/2026/12/28/openai-thinks-perplexity-could-help-put-a-speed-limit-on-ai-researchers-see-some-blind-spots/",
    "source": "Aditya Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T21:27:00+00:00",
    "summary": "Perplexity offers a way to accurately measure the capabilities of frontier AI models — but it's not as simple as it sounds."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/megaspeed-now-faces-criminal-charges-in-singapore/",
    "domain": "大厂 AI 动态",
    "title": "Megaspeed now faces criminal charges in Singapore",
    "url": "https://techcrunch.com/2026/12/28/megaspeed-now-faces-criminal-charges-in-singapore/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T21:24:37+00:00",
    "summary": "Singapore has charged Megaspeed, the company tied to the Nvidia scandal, over the alleged illegal transfer of about $162 million in servers containing Nvidia chips. The case is separate from the U.S. "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/when-openai-ships-your-roadmap-5-lessons-for-ai-founders-in-2027/",
    "domain": "大厂 AI 动态",
    "title": "When OpenAI ships your roadmap: 5 lessons for AI founders in 2027",
    "url": "https://techcrunch.com/2026/12/28/when-openai-ships-your-roadmap-5-lessons-for-ai-founders-in-2027/",
    "source": "Rebecca Bellan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T20:33:01+00:00",
    "summary": "As OpenAI and Anthropic expand into new markets, a venture capitalist and two tech executives share five lessons for AI startup founders looking to stay competitive and succeed in 2027."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/talk-softly-and-carry-a-smart-ring-six-dictation-gadgets-for-the-new-year/",
    "domain": "大厂 AI 动态",
    "title": "Talk softly and carry a smart ring? Six dictation gadgets for the new year",
    "url": "https://techcrunch.com/2026/12/28/talk-softly-and-carry-a-smart-ring-six-dictation-gadgets-for-the-new-year/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T19:41:10+00:00",
    "summary": "Dictation gadgets are coming in different form factors, like rings, keypads, and earbuds."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/how-hinge-is-courting-an-ai-wary-gen-z/",
    "domain": "大厂 AI 动态",
    "title": "How Hinge is courting an AI-wary Gen Z",
    "url": "https://techcrunch.com/2026/12/28/how-hinge-is-courting-an-ai-wary-gen-z/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T19:08:14+00:00",
    "summary": "Hinge is still growing while the dating app business struggles, and CEO Jackie Jantos says that comes from focusing on what users want, which includes going easy on AI for a wary Gen Z, beefing up saf"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/the-16-top-e-commerce-retail-marketing-advertising-entertainment-and-media-startups-from-disrupt-startup-battlefield/",
    "domain": "大厂 AI 动态",
    "title": "The 16 top e-commerce, retail, marketing, advertising, entertainment, and media startups from Disrupt Startup Battlefield",
    "url": "https://techcrunch.com/2026/12/28/the-16-top-e-commerce-retail-marketing-advertising-entertainment-and-media-startups-from-disrupt-startup-battlefield/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T16:00:00+00:00",
    "summary": "Every year, TechCrunch’s Startup Battlefield pitch contest draws thousands of applicants. Here is the full list of the e-commerce, retail, ad, and entertainment Startup Battlefield 200 selectees, alon"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/the-20-top-cybersecurity-government-legal-and-regulatory-startups-from-disrupt-startup-battlefield/",
    "domain": "大厂 AI 动态",
    "title": "The 20 top cybersecurity, government, legal, and regulatory startups from Disrupt Startup Battlefield",
    "url": "https://techcrunch.com/2026/12/28/the-20-top-cybersecurity-government-legal-and-regulatory-startups-from-disrupt-startup-battlefield/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T15:00:00+00:00",
    "summary": "Every year, TechCrunch’s Startup Battlefield pitch contest draws thousands of applicants. Here is the full list of the cybersecurity, legal, and regulatory Startup Battlefield 200 selectees, along wit"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/28/energy-storage-had-a-big-2026-its-future-looks-even-brighter/",
    "domain": "大厂 AI 动态",
    "title": "Energy storage had a big 2026. Its future looks even brighter.",
    "url": "https://techcrunch.com/2026/12/28/energy-storage-had-a-big-2026-its-future-looks-even-brighter/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-28T14:04:00+00:00",
    "summary": "Lithium-ion batteries have rewritten the rules of the grid, but a fresh crop of energy-storage technologies could take the changes even further."
  },
  {
    "id": "rss:https://arstechnica.com/science/2026/12/rfk-jr-may-have-exacerbated-partisan-polarization-on-antidepressants/",
    "domain": "大厂 AI 动态",
    "title": "Politics overrules personal experience: partisanship and antidepressants",
    "url": "https://arstechnica.com/science/2026/12/rfk-jr-may-have-exacerbated-partisan-polarization-on-antidepressants/",
    "source": "John Timmer",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-29T20:41:40+00:00",
    "summary": "Reading people info on RFK Jr.'s statements makes an existing polarization worse."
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
    "id": "hn:51094527",
    "domain": "金融",
    "title": "Federal law enforcement is trying to unmask anonymous online critics of ICE",
    "url": "https://www.cnn.com/2026/12/28/politics/federal-law-enforcement-tries-to-unmask-ice-critics-social-media",
    "source": "1659447091",
    "platform": "hackernews",
    "points": 69,
    "published_at": "2026-12-28T21:22:32+00:00",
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
