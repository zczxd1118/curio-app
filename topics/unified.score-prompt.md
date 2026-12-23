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

- 今日日期：`2026-12-23`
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
  "date": "2026-12-23",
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
    "id": "bvid:BV1REx46NEc4",
    "domain": "AI",
    "title": "【全网最全】DeepSeek Harness超详细教程！50分钟吃透DSH，让SuperAgent给你干活！",
    "url": "http://www.bilibili.com/video/av117540671982699",
    "source": "Git源宝",
    "platform": "bilibili",
    "points": 4306370,
    "published_at": "2026-11-01T10:22:02+00:00",
    "summary": "DeepSeek Harness超详细教程！\n大家可以速速收藏啦~\n耗时60天制作！感谢大家的三联\n未来还会出其他AI教程，大家可以关注一下~"
  },
  {
    "id": "bvid:BV1E7wtzaEdq",
    "domain": "AI",
    "title": "从 LLM 到 Agent Skill，一期视频带你打通底层逻辑！",
    "url": "http://www.bilibili.com/video/av116227955497963",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 2388152,
    "published_at": "2026-03-14T14:22:56+00:00",
    "summary": "AI 核心概念大串联：LLM, Token, Context, Context Window, Prompt, User Prompt, System Prompt, Tool, MCP, Agent, Agent Skill，一期视频带你打通 AI 底层逻辑！"
  },
  {
    "id": "bvid:BV1DLGV6XEbH",
    "domain": "AI",
    "title": "全球首个科研全家桶 Agent：LaTeX、绘图、文献库、免费云服务器全都有丨ClawsGO Science 正式发布",
    "url": "http://www.bilibili.com/video/av117020041486082",
    "source": "Nitres",
    "platform": "bilibili",
    "points": 2102454,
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
    "points": 1795482,
    "published_at": "2026-06-02T14:20:53+00:00",
    "summary": "视频配套仔料+大模型入门到进阶全套仔料\n已经整理打包好\n如果视频对你有用的话请一键三连【长按点赞】支持一下up哦"
  },
  {
    "id": "bvid:BV1onb6zwEkk",
    "domain": "AI",
    "title": "【Ai教程】100集（全）从零开始学illustrator软件基础 (Ai2025新手入门实用版)Ai2025零基础入门教程！！！",
    "url": "http://www.bilibili.com/video/av115025985412548",
    "source": "天才AI设计鲨",
    "platform": "bilibili",
    "points": 1673687,
    "published_at": "2025-08-14T11:00:00+00:00",
    "summary": "设计行业5年 是一名资深设计师~PS学习交流 （南极有什么→ 动物 群 ：211582457）\n你的三连是我最大的动力！！你的三连是我最大的动力！！你的三连是我最大的动力！！"
  },
  {
    "id": "bvid:BV1RPET6tEp2",
    "domain": "AI",
    "title": "零基础Vibe Coding教程，vibecoding实战，Claude Code+Codex+Cursor",
    "url": "http://www.bilibili.com/video/av116711944620974",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 1565287,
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
    "points": 1560190,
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
    "points": 780089,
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
    "points": 599939,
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
    "points": 543421,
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
    "points": 530796,
    "published_at": "2019-12-16T06:50:03+00:00",
    "summary": "服务器（虚拟主机）是网站组成的基础四要素之一，也是非常关键的部分。大部分人都知道服务器就是在远程运行的计算机，跟我们本地电脑的原理是基本一致的。服务器与本地电脑到底有什么相同与区别呢？服务器、ECS、VPS、虚拟主机各有什么不同呢？企业网站到底选择使用哪个更加合适呢？"
  },
  {
    "id": "bvid:BV1vfyczoE7U",
    "domain": "AI",
    "title": "盘点外网AI高手的Skills，解读Matt跟土豆姐AI核心思想",
    "url": "http://www.bilibili.com/video/av117771492917634",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 528687,
    "published_at": "2026-12-12T04:44:25+00:00",
    "summary": "盘点外网顶尖AI高手的 Skills 仓库和背后驾驭AI的核心思想，这两位是近期外网热度最高的AI高手，左边的女生Lauren Tan，网名Poteto，中文区观众一般亲切的称她「土豆姐」。右边这位Matt Pocock，前端开发领域的知名技术大神，TypeScript 教程 Total TypeScript 的创作者。在GitHub目前已经获得了 34 万Star。土豆姐在GitHub上也有一个"
  },
  {
    "id": "bvid:BV1SRM86xEPE",
    "domain": "AI",
    "title": "一口气学会 Vibe Coding AI 编程！从开荒到做出第一个项目【附完整文档】【Cursor】【0基础教学】",
    "url": "http://www.bilibili.com/video/av116879800665673",
    "source": "Git源宝",
    "platform": "bilibili",
    "points": 520543,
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
    "points": 498237,
    "published_at": "2026-11-18T06:01:48+00:00",
    "summary": "ai生成，仅供娱乐，如有雷同，纯属巧合（（"
  },
  {
    "id": "bvid:BV1EzJf6JE9U",
    "domain": "AI",
    "title": "如何长期稳定使用Claude订阅，原理+实操教学",
    "url": "http://www.bilibili.com/video/av117471482740844",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 479650,
    "published_at": "2026-10-20T05:06:49+00:00",
    "summary": "完整版：https://youtu.be/8lNWd7PvvCU"
  },
  {
    "id": "bvid:BV1eK5DzHEWu",
    "domain": "AI",
    "title": "MCP实战指南，mcp视频教程，2小时学透mcp",
    "url": "http://www.bilibili.com/video/av114380213586544",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 442846,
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
    "points": 404562,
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
    "points": 360273,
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
    "points": 347846,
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
    "points": 322287,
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
    "points": 255462,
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
    "points": 232326,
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
    "points": 201635,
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
    "points": 189537,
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
    "points": 163015,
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
    "points": 143539,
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
    "points": 135755,
    "published_at": "2024-10-18T14:35:55+00:00",
    "summary": "👏 欢迎加入我的知识星球「AI编程：从入门到精通」：https://t.zsxq.com/BFTPI\n🤖 OpenAI API充值入口：https://platform.openai.com/settings/organization/billing/overview\n\n这期视频主要是像你介绍如何使用Cursor写自动化脚本，实现让ChatGPT为你自动化写作的目的。以小红书读书博主为例，演示了使"
  },
  {
    "id": "bvid:BV1uEK96HEWQ",
    "domain": "AI",
    "title": "claude code最舒适的图形化软件？给你codex一般的体验感",
    "url": "http://www.bilibili.com/video/av116834065976655",
    "source": "树雨自莺莺",
    "platform": "bilibili",
    "points": 97543,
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
    "points": 94551,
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
    "points": 93574,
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
    "points": 87485,
    "published_at": "2026-11-27T06:07:05+00:00",
    "summary": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！"
  },
  {
    "id": "bvid:BV1LZkCzrEJ8",
    "domain": "AI",
    "title": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av117722285409308",
    "source": "AIAgent开发",
    "platform": "bilibili",
    "points": 73652,
    "published_at": "2026-12-03T12:08:33+00:00",
    "summary": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！！"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 71944,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1bjKkzPEEA",
    "domain": "AI",
    "title": "cursor+uniapp零基础开发工作报告小程序❗️30分钟保姆级教程",
    "url": "http://www.bilibili.com/video/av114756274947612",
    "source": "智码侃侃Tom",
    "platform": "bilibili",
    "points": 68173,
    "published_at": "2025-06-28T02:00:00+00:00",
    "summary": "这期视频我们将用AI完成前端开发+后端开发，并实现用户数据隔离的功能，让小程序达到可商用的标准，理论+实操+效果演示帮助零基础的同学快速上手。"
  },
  {
    "id": "bvid:BV1CWee6WEYf",
    "domain": "AI",
    "title": "从零手搓一个Agent，看完你也会",
    "url": "http://www.bilibili.com/video/av117300120261650",
    "source": "onedayhigh",
    "platform": "bilibili",
    "points": 53459,
    "published_at": "2026-09-24T23:00:00+00:00",
    "summary": "大模型只会说，Agent才会做。从零实现智能体：LLM大脑、三层记忆与RAG、ReAct规划、Function Calling与MCP工具，几十行代码组装Agent实跑任务，附循环、幻觉、注入、成本避坑与上线评估，看完你也能搭出数字员工。"
  },
  {
    "id": "bvid:BV1SqdeBnEvV",
    "domain": "AI",
    "title": "Cursor助手｜Cursor自定义模型API｜0门槛永久免费的cursor byok",
    "url": "http://www.bilibili.com/video/av116415373778266",
    "source": "leookun",
    "platform": "bilibili",
    "points": 51375,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV1ZrXLYyEFx",
    "domain": "AI",
    "title": "自己动手写一个MCP Server，你就知道MCP怎么回事了",
    "url": "http://www.bilibili.com/video/av114183114856586",
    "source": "AI橙爆了",
    "platform": "bilibili",
    "points": 50776,
    "published_at": "2025-03-18T11:15:52+00:00",
    "summary": "视频制作不易，请一键三连！私我领取文档源码"
  },
  {
    "id": "bvid:BV1KVxv6rEHq",
    "domain": "AI",
    "title": "【人民邮电出版社】保姆级零基础入门教学！B站最全最细的AI漫剧零基础全套教程（包含剧本+分镜+静帧+视频+配音+剪辑等）手把手教你从入门到精通AI漫剧！",
    "url": "http://www.bilibili.com/video/av117529229923861",
    "source": "人邮社AI漫剧课",
    "platform": "bilibili",
    "points": 49749,
    "published_at": "2026-10-30T09:52:22+00:00",
    "summary": "本套教程从最基础的AI真人短剧核心开始，全程结合项目实战，不仅适合零基础小白学习，也适合有一定基础的同学进阶提升、巩固学习。"
  },
  {
    "id": "bvid:BV1XiD5BQEAj",
    "domain": "AI",
    "title": "Claude Code 接入微信、一行命令把Claude Code装进微信、保姆级教程、微信支持Claude Code（cc-connect）远程开发",
    "url": "http://www.bilibili.com/video/av116350093694897",
    "source": "下班学AI",
    "platform": "bilibili",
    "points": 42031,
    "published_at": "2026-04-05T04:02:16+00:00",
    "summary": "【别再看电脑了！】一行命令，让Claude Code实现远程调用🔥\n还在守着电脑终端敲Prompt？太Low了！今天手把手教你用 cc-connect 把Claude Code接入即时通讯工具，实现远程开发。\n👉 本期视频你将学到：\n1️⃣ 一行命令极速部署，无需复杂后端\n2️⃣ 手机端直接操控：发语音、发文字，AI帮你写代码、修Bug\n3️⃣ 远程开发实战：躺在沙发上用手机调优项目\n从此手机就是"
  },
  {
    "id": "bvid:BV1wMsF6NEX9",
    "domain": "AI",
    "title": "【吴恩达】全159集（完整版）耗时一个月整理的Vibe Coding课程，从入门到进阶，详细讲解，通俗易懂，适合所有零基础新人小白学习，学完即可就业！！！",
    "url": "http://www.bilibili.com/video/av117624105147913",
    "source": "吴恩达Agentic",
    "platform": "bilibili",
    "points": 33716,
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
    "points": 30089,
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
    "points": 29179,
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
    "points": 29117,
    "published_at": "2025-01-25T09:40:12+00:00",
    "summary": "今天第19课分享如何用Cursor开发安卓APP。\n.\n开发安卓APP和开发iOS APP在整体流程上其实差不多，区别主要在于技术栈、开发工具，以及上架应用商店所需材料的不同，所以这期视频更多放在两者的差别上，共同点没有赘述太多。"
  },
  {
    "id": "bvid:BV1NpCrzDE2i",
    "domain": "AI",
    "title": "【开源软件】VPS终极Claude防封 保姆级方案教程",
    "url": "http://www.bilibili.com/video/av117758658353482",
    "source": "这只屑狐狸",
    "platform": "bilibili",
    "points": 23805,
    "published_at": "2026-12-09T22:21:58+00:00",
    "summary": "开源项目链接：https://github.com/Muchuaner/safe-code\n软件Windows+Macos：https://pan.quark.cn/s/545d7b6cc0f7"
  },
  {
    "id": "bvid:BV1EhkHzSE7h",
    "domain": "AI",
    "title": "把Gemini网页端变成Coding Agent！亦可化身为子代理！0插件直省90%主力额度!100%官方MCP不封号!",
    "url": "http://www.bilibili.com/video/av117725355576219",
    "source": "最魔最奶の龙",
    "platform": "bilibili",
    "points": 22977,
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
    "points": 22009,
    "published_at": "2026-08-18T06:12:25+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1htCnY4ET6",
    "domain": "AI",
    "title": "用 Cursor AI 写 flutter 直接喂设计图就行 | flutter教程",
    "url": "http://www.bilibili.com/video/av113723805008238",
    "source": "独立开发者_猫哥",
    "platform": "bilibili",
    "points": 18273,
    "published_at": "2024-12-27T08:21:35+00:00",
    "summary": "✏️【关于本期视频】\n在上一篇文章《Flutter 使用 Cursor 和 Figma 快速生成界面代码》中，有同学提到他直接使用了设计稿的图片进行生成。我试了一下，效果确实很好。因此，我整理了一些文档，希望对大家有所帮助。\n下图展示了我没有手动编写任何代码实现的消息首页，支持上下滑动刷新数据。\n👉 文档 https://ducafecat.com/blog/use-cursor-ai-flutt"
  },
  {
    "id": "bvid:BV1KHxE6wE31",
    "domain": "AI",
    "title": "程序员编程都用啥？17个AI编程工具，从夯到拉排名",
    "url": "http://www.bilibili.com/video/av117517905365497",
    "source": "程序员Web3社区",
    "platform": "bilibili",
    "points": 17581,
    "published_at": "2026-10-28T10:45:00+00:00",
    "summary": "程序员编程都用啥？17个AI编程工具，从夯到拉排名。#程序员 #编程 #AI编程 #从夯到拉 #程序员赛道 #程序员规则 #开发工具 #程序员转型 #web3 #远程工作 #程序员赛道"
  },
  {
    "id": "bvid:BV1NwQhYeES3",
    "domain": "AI",
    "title": "MCP作者详解MCP协议 • 中英",
    "url": "http://www.bilibili.com/video/av114170968147452",
    "source": "Mindofuture",
    "platform": "bilibili",
    "points": 16978,
    "published_at": "2025-03-18T03:15:00+00:00",
    "summary": "模型上下文协议（MCP）是一个通用、开放的标准，用于连接人工智能系统与数据源，用单一协议取代零散的集成。本次来自 Anthropic（MCP 的创建者）的研讨会讨论了 MCP 背后的理念、自发布以来对更广泛生态系统的影响，以及开发人员如何使用它来构建上下文丰富的 AI 应用程序和代理体验。\n\n00:00 什么是 MCP？\n09:39 使用 MCP 构建\n26:25 MCP 与代理\n1:13:15 "
  },
  {
    "id": "bvid:BV1xA1ezMEyg",
    "domain": "AI",
    "title": "用 Claude 第一步:一台闲置 iPhone 刷成干净的美区手机,不用寄海外｜抹掉、激活、关开关、改英文",
    "url": "http://www.bilibili.com/video/av117710893614215",
    "source": "站长三月",
    "platform": "bilibili",
    "points": 16495,
    "published_at": "2026-12-01T11:50:47+00:00",
    "summary": "「人在国内稳定用 Claude」第 1 步,合集里按顺序看。\n第 2 步 美区环境(网络 / 手机号 / Apple ID)B 站没有,在博客(三月空间):3yuedaohang.com\n第 3 步 注册订阅 Claude Pro:合集里下一个视频\n\n很多人为了注册 Claude,专门把手机寄到海外。其实一台闲置的 iPhone,在家刷一次机就够了。这期把刷机走一遍:抹掉所有内容、重新激活(地区选"
  },
  {
    "id": "hn:50995231",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia and SpaceXSI Join the Frontier Model Forum",
    "url": "https://www.frontiermodelforum.org/updates/announcement-nvidia-and-spacexsi-join-the-frontier-model-forum/",
    "source": "antimora",
    "platform": "hackernews",
    "points": 186,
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
    "id": "hn:51016703",
    "domain": "AI 算力 / 半导体",
    "title": "Dory2.0 4B: A Looped Language Model That Teaches Itself – Nvidia Nemotron",
    "url": "https://research.nvidia.com/labs/nemotron/dory2.0/",
    "source": "qainsights",
    "platform": "hackernews",
    "points": 20,
    "published_at": "2026-12-23T00:55:07+00:00",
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
    "id": "rss:https://www.eetimes.com/four-giants-and-a-wedding/",
    "domain": "AI 算力 / 半导体",
    "title": "Four Giants and a Wedding",
    "url": "https://www.eetimes.com/four-giants-and-a-wedding/",
    "source": "Moshe Zalcberg",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-23T01:00:00+00:00",
    "summary": "OpenAI, Anthropic, Synopsys, and Cadence are squeezing AI-EDA startups; defensible data, proofs, and physics may decide winners. The post Four Giants and a Wedding appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/vicfuse-at-electronica-2026-powering-the-future-of-circuit-protection/",
    "domain": "AI 算力 / 半导体",
    "title": "Vicfuse at electronica 2026: Powering the Future of Circuit Protection",
    "url": "https://www.eetimes.com/vicfuse-at-electronica-2026-powering-the-future-of-circuit-protection/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T20:02:17+00:00",
    "summary": "Explore Vicfuse’s certified circuit protection solutions for reliable, low-power electronics at electronica 2026—partner with us today. The post Vicfuse at electronica 2026: Powering the Future of Cir"
  },
  {
    "id": "rss:https://www.eetimes.com/solving-supply-chain-challenges/",
    "domain": "AI 算力 / 半导体",
    "title": "Solving Supply Chain Challenges",
    "url": "https://www.eetimes.com/solving-supply-chain-challenges/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T19:52:24+00:00",
    "summary": "Learn how Fusion Worldwide helps OEMs, EMS providers, and distributors reduce supply chain risk, manage inventory, and maintain continuity. The post Solving Supply Chain Challenges appeared first on E"
  },
  {
    "id": "rss:https://www.eetimes.com/wolfspeed-at-electronica-2026-powering-the-future-of-ai-data-centers-and-grid-infrastructure/",
    "domain": "AI 算力 / 半导体",
    "title": "Wolfspeed at Electronica 2026: Powering the Future of AI Data Centers and Grid Infrastructure",
    "url": "https://www.eetimes.com/wolfspeed-at-electronica-2026-powering-the-future-of-ai-data-centers-and-grid-infrastructure/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T19:41:22+00:00",
    "summary": "Explore how Wolfspeed’s silicon carbide innovations aim to boost AI data centers and grid infrastructure efficiency—watch the discussion. The post Wolfspeed at Electronica 2026: Powering the Future of"
  },
  {
    "id": "rss:https://www.eetimes.com/mottronix-taps-cea-leti-to-scale-mott-ram-to-1-mbit/",
    "domain": "AI 算力 / 半导体",
    "title": "Mottronix Taps CEA-Leti to Scale Mott-RAM to 1 Mbit",
    "url": "https://www.eetimes.com/mottronix-taps-cea-leti-to-scale-mott-ram-to-1-mbit/",
    "source": "Gary Hilson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T14:14:32+00:00",
    "summary": "Mottronix is positioning its low-power Mott-RAM for in-memory computing at the edge rather than the data center. The post Mottronix Taps CEA-Leti to Scale Mott-RAM to 1 Mbit appeared first on EE Times"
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
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/usd8-million-computer-component-theft-ring-busted-15-suspects-indicted-after-california-warehouses-and-trucks-hit-group-also-tried-to-steal-usd5-2-million-of-gear-from-chicago-warehouses-but-failed",
    "domain": "AI 算力 / 半导体",
    "title": "$8 million computer component theft ring busted, 15 suspects indicted after California warehouses and trucks hit",
    "url": "https://www.tomshardware.com/pc-components/gpus/usd8-million-computer-component-theft-ring-busted-15-suspects-indicted-after-california-warehouses-and-trucks-hit-group-also-tried-to-steal-usd5-2-million-of-gear-from-chicago-warehouses-but-failed",
    "source": "Oliver Haslam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T20:24:05+00:00",
    "summary": "A group of 15 people has been indicted on multiple charges, including conspiracy, after they were alleged to have stolen over $8 million in computer components, including GPUs, from warehouses in Cali"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ddr5/longsys-fights-memory-shortages-with-new-lpdimm-form-factor-lpddr5x-comes-to-sodimm-style-modules",
    "domain": "AI 算力 / 半导体",
    "title": "Longsys fights memory shortages with new LPDIMM form factor",
    "url": "https://www.tomshardware.com/pc-components/ddr5/longsys-fights-memory-shortages-with-new-lpdimm-form-factor-lpddr5x-comes-to-sodimm-style-modules",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T17:20:00+00:00",
    "summary": "Longsys just launched its LPDIMM, LPDDR5/5x on a replaceable SODIMM stick, combining the convenience of SODIMM with the performance of low-power memory."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ram/g-skill-flare-x5x-ddr5-6000-c36-2x16gb-review",
    "domain": "AI 算力 / 半导体",
    "title": "G.Skill Flare X5X DDR5-6000 C36 2x16GB review: Quiet looks, strong EXPO ULL performance",
    "url": "https://www.tomshardware.com/pc-components/ram/g-skill-flare-x5x-ddr5-6000-c36-2x16gb-review",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T17:00:00+00:00",
    "summary": "Tuned EXPO ULL sub-timings make the G.Skill Flare X5X DDR5-6000 C36 one of the fastest memory kits on the Ryzen platform."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/new-gpuscope-exploit-uses-gpu-activity-to-spy-across-chrome-and-firefox-tabs-identifies-websites-and-exact-youtube-videos-with-up-to-90-percent-accuracy-using-javascript-and-machine-learning",
    "domain": "AI 算力 / 半导体",
    "title": "New ‘GPUScope’ exploit uses GPU activity to spy across Chrome and Firefox tabs",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/new-gpuscope-exploit-uses-gpu-activity-to-spy-across-chrome-and-firefox-tabs-identifies-websites-and-exact-youtube-videos-with-up-to-90-percent-accuracy-using-javascript-and-machine-learning",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T16:46:09+00:00",
    "summary": "The browser attack uses JavaScript to observe and identify delay patterns in GPU task completion. A machine learning model then correlates these patterns with specific websites, or even specific YouTu"
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/gaming-monitors/asus-teases-5-new-next-gen-rog-oled-gaming-monitors-ahead-of-ces-tandem-rgb-qd-oled-and-woled-up-to-720-hz-and-1-800-nits-peak-brightness",
    "domain": "AI 算力 / 半导体",
    "title": "Asus teases 5 new next-gen ROG OLED gaming monitors ahead of CES",
    "url": "https://www.tomshardware.com/monitors/gaming-monitors/asus-teases-5-new-next-gen-rog-oled-gaming-monitors-ahead-of-ces-tandem-rgb-qd-oled-and-woled-up-to-720-hz-and-1-800-nits-peak-brightness",
    "source": "Brandon Hill",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T16:41:10+00:00",
    "summary": "The flagship ROG Swift OLED PG32UCDN is a triple-mode Tandem RGB QD-OLED that offers an impressive refresh rate of 360 Hz at 4K, 520 Hz at QHD, and a staggering 680 Hz at Full HD."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/linux/linux-7-5-makes-cheap-usb-flash-drives-up-to-3x-faster-self-described-not-a-c-dev-fixed-a-years-long-bug-with-an-ai-assistant",
    "domain": "AI 算力 / 半导体",
    "title": "Linux 7.5 makes cheap USB flash drives up to 3x faster",
    "url": "https://www.tomshardware.com/software/linux/linux-7-5-makes-cheap-usb-flash-drives-up-to-3x-faster-self-described-not-a-c-dev-fixed-a-years-long-bug-with-an-ai-assistant",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T15:40:00+00:00",
    "summary": "Linux 7.5's new kernel patch addresses a years-long issue where USB 3.0 flash drives mounted with FAT32 could have their write speeds halved. The fix, which provides a window into how AI-assisted work"
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/playstation/dominos-teases-playstation-with-digital-pizza-treat-for-christmas-sonys-2028-disc-free-plans-continue-to-invite-ridicule",
    "domain": "AI 算力 / 半导体",
    "title": "Domino's mocks PlayStation with digital pizza offer for Christmas",
    "url": "https://www.tomshardware.com/video-games/playstation/dominos-teases-playstation-with-digital-pizza-treat-for-christmas-sonys-2028-disc-free-plans-continue-to-invite-ridicule",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T15:20:00+00:00",
    "summary": "Dominoes Pizza continues to roast PlayStation over its controversial decision to go fully digital, this time teasing it will give the gaming brand a digital pizza for Christmas."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/intel-reportedly-lands-up-to-usd22-billion-in-crescent-island-ai-gpu-commitments-from-chinese-cloud-giants-alibaba-bytedance-and-tencent-said-to-want-over-two-million-accelerators",
    "domain": "AI 算力 / 半导体",
    "title": "Intel reportedly lands up to $22 billion in Crescent Island AI GPU commitments from Chinese cloud giants",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/intel-reportedly-lands-up-to-usd22-billion-in-crescent-island-ai-gpu-commitments-from-chinese-cloud-giants-alibaba-bytedance-and-tencent-said-to-want-over-two-million-accelerators",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T14:42:21+00:00",
    "summary": "Intel hopes to sell at least two million Crescend Island AI accelerators to China, but export controls and import restrictions could complicate Intel's plans."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/phison-adds-post-quantum-cryptography-to-its-mainstream-e28-and-e37t-pcie-5-0-ssd-controllers-now-in-mass-production-pcie-6-0-x3-enterprise-controller-gets-it-from-the-start",
    "domain": "AI 算力 / 半导体",
    "title": "Phison brings NSA-grade post-quantum cryptography to consumer E28 and E37T PCIe 5.0 SSD controllers",
    "url": "https://www.tomshardware.com/pc-components/ssds/phison-adds-post-quantum-cryptography-to-its-mainstream-e28-and-e37t-pcie-5-0-ssd-controllers-now-in-mass-production-pcie-6-0-x3-enterprise-controller-gets-it-from-the-start",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T14:40:00+00:00",
    "summary": "Phison has built post-quantum cryptography into its E28 and E37T SSD controllers, now in full mass production."
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/gaming-laptops/save-usd750-on-the-asus-v16-at-best-buy-this-affordable-entry-level-gaming-laptop-comes-with-a-large-144hz-16-inch-display-and-rtx-5050-graphics",
    "domain": "AI 算力 / 半导体",
    "title": "Save $750 on the Asus V16 at Best Buy",
    "url": "https://www.tomshardware.com/laptops/gaming-laptops/save-usd750-on-the-asus-v16-at-best-buy-this-affordable-entry-level-gaming-laptop-comes-with-a-large-144hz-16-inch-display-and-rtx-5050-graphics",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T14:15:00+00:00",
    "summary": "Asus' entry-level V16 gaming laptop with an Nvidia RTX 5050 GPU is now under $900"
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/gigabyte-laptop-owner-wakes-up-to-bubbled-melted-keycaps-after-leaving-laptop-asleep-overnight-fans-stay-off-in-modern-standby-as-pbt-keys-start-melting-at-40-c",
    "domain": "AI 算力 / 半导体",
    "title": "Gigabyte laptop owner wakes up to bubbled, melted keycaps after leaving laptop asleep overnight",
    "url": "https://www.tomshardware.com/laptops/gigabyte-laptop-owner-wakes-up-to-bubbled-melted-keycaps-after-leaving-laptop-asleep-overnight-fans-stay-off-in-modern-standby-as-pbt-keys-start-melting-at-40-c",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T13:47:40+00:00",
    "summary": "A Gigabyte Aorus 15 XE4 was found with its keycaps warped and melted after being left closed without being shut down overnight."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/google-tpus-will-close-in-on-nvidias-hbm-share-for-ai-accelerators-next-year-report-claims-the-two-companies-will-consume-71-9-percent-of-global-hbm-supply-in-2027",
    "domain": "AI 算力 / 半导体",
    "title": "Custom AI chips projected to outsell AI GPUs for the first time in 2027, report claims",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/google-tpus-will-close-in-on-nvidias-hbm-share-for-ai-accelerators-next-year-report-claims-the-two-companies-will-consume-71-9-percent-of-global-hbm-supply-in-2027",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T13:40:00+00:00",
    "summary": "Shipments of custom AI accelerators from hyperscalers set to surpass shipments of AI GPUs from AMD and Nvidia in 2027, according to DigiTimes Research."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/asml-and-eu-condemn-new-us-bans-on-chipmaking-equipment-for-china-warn-servicing-curbs-could-worsen-chip-shortages-and-put-ip-at-risk",
    "domain": "AI 算力 / 半导体",
    "title": "ASML and EU condemn new US bans on chipmaking equipment for China",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/asml-and-eu-condemn-new-us-bans-on-chipmaking-equipment-for-china-warn-servicing-curbs-could-worsen-chip-shortages-and-put-ip-at-risk",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T13:20:00+00:00",
    "summary": "ASML and EU criticize U.S. MATCH Act, warn that it could accelerate development of Chinese immersion DUV lithography and harm economic security."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/amazon-goes-nuclear-with-deal-for-12-small-modular-reactors-for-ai-data-centers-up-to-960-mw-project-is-amazons-third-nuclear-deal-toward-its-5-gw-goal",
    "domain": "AI 算力 / 半导体",
    "title": "Amazon goes nuclear with deal for 12 small modular reactors for AI data centers",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/amazon-goes-nuclear-with-deal-for-12-small-modular-reactors-for-ai-data-centers-up-to-960-mw-project-is-amazons-third-nuclear-deal-toward-its-5-gw-goal",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T12:55:42+00:00",
    "summary": "The deal looks at the feasibility of deploying SMRs to add up to 960 megawatts of capacity to Beaver Valley Nuclear Power Plant in Shippingport, Pennsylvania."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks",
    "domain": "AI 算力 / 半导体",
    "title": "Anthropic’s AI agents bury themselves in bureaucracy, asking for permission 61,435 times in one day and adding 11 agents just for paperwork",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T12:50:00+00:00",
    "summary": "Anthropic says one of its internal AI agent teams asked another agent for permission 61,435 times in a single day."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/decoy-hard-drive-stuffed-with-encrypted-4k-mrbeast-videos-and-a-gps-tracker-unmasks-suspected-chinese-operatives-five-month-sting-unravels-months-long-signal-tip-line-hijack",
    "domain": "AI 算力 / 半导体",
    "title": "Decoy hard drive stuffed with a GPS tracker and encrypted 4K MrBeast videos unmasks suspected Chinese operatives",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/decoy-hard-drive-stuffed-with-encrypted-4k-mrbeast-videos-and-a-gps-tracker-unmasks-suspected-chinese-operatives-five-month-sting-unravels-months-long-signal-tip-line-hijack",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T12:26:36+00:00",
    "summary": "Chinese intelligence operatives allegedly hijacked The Intercept’s confidential Signal tip line for months via a username vulnerability to steal U.S. intelligence secrets, according to a five-month co"
  },
  {
    "id": "rss:https://www.tomshardware.com/software/applications/new-open-source-tool-revives-searching-the-shuttered-annas-archive-swarmholler-packs-11-86-million-records-into-1-71-gib-draws-ai-coding-scrutiny",
    "domain": "AI 算力 / 半导体",
    "title": "New open-source tool revives searching the shuttered Anna's Archive",
    "url": "https://www.tomshardware.com/software/applications/new-open-source-tool-revives-searching-the-shuttered-annas-archive-swarmholler-packs-11-86-million-records-into-1-71-gib-draws-ai-coding-scrutiny",
    "source": "Joel Loynds",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T12:10:00+00:00",
    "summary": "Swarmholler is an open-source tool that allows users to search the now-dead Anna's Archive for any files that might still be on the web."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/36-year-old-macintosh-classic-survives-two-years-on-a-canadian-roof-through-rain-snow-and-100-f-summers-boots-right-where-it-sat-via-extension-cord-and-passes-full-hardware-diagnostics",
    "domain": "AI 算力 / 半导体",
    "title": "36-year-old Macintosh Classic survives two years on a Canadian roof through rain, snow, and 100°F+ summers",
    "url": "https://www.tomshardware.com/desktops/36-year-old-macintosh-classic-survives-two-years-on-a-canadian-roof-through-rain-snow-and-100-f-summers-boots-right-where-it-sat-via-extension-cord-and-passes-full-hardware-diagnostics",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T11:50:00+00:00",
    "summary": "A retro tech YouTuber puts a Macintosh Classic to the test, leaving it to the Canadian weather for two years."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/score-a-usd300-saving-on-this-all-white-rtx-5060-gaming-pc-with-32gb-ddr5-now-usd1-699-liquid-cooled-abs-rig-ships-with-an-exclusive-20-core-intel-cpu-and-a-1tb-ssd",
    "domain": "AI 算力 / 半导体",
    "title": "Score a $300 saving on this all-white RTX 5060 gaming PC with 32GB DDR5, now $1,699",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/score-a-usd300-saving-on-this-all-white-rtx-5060-gaming-pc-with-32gb-ddr5-now-usd1-699-liquid-cooled-abs-rig-ships-with-an-exclusive-20-core-intel-cpu-and-a-1tb-ssd",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T11:45:00+00:00",
    "summary": "You can save $300 on this RTX 5060 gaming PC from Newegg's ABS brand, with an exclusive Intel CPU, 32GB DDR5 and a 1TB SSD for $1,699.99."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/congress-unanimously-passes-three-bill-china-ai-chip-crackdown-package-targets-asml-chipmaking-tools-adds-smuggling-safeguards-and-curbs-trumps-license-power",
    "domain": "AI 算力 / 半导体",
    "title": "Congress unanimously passes three-bill China AI chip crackdown",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/congress-unanimously-passes-three-bill-china-ai-chip-crackdown-package-targets-asml-chipmaking-tools-adds-smuggling-safeguards-and-curbs-trumps-license-power",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T11:25:00+00:00",
    "summary": "Congress unanimously approves tighter semiconductor export controls, puts President Trump in a difficult position amid trade negotiations with China."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/programming/solo-devs-open-source-gif-encoder-shrinks-files-up-to-32-percent-supergif-built-from-scratch-in-rust-beats-ffmpeg-and-gifski-by-using-lzw-to-guide-intentional-color-errors",
    "domain": "AI 算力 / 半导体",
    "title": "Solo dev's open-source GIF encoder shrinks files up to 32%",
    "url": "https://www.tomshardware.com/software/programming/solo-devs-open-source-gif-encoder-shrinks-files-up-to-32-percent-supergif-built-from-scratch-in-rust-beats-ffmpeg-and-gifski-by-using-lzw-to-guide-intentional-color-errors",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T11:00:00+00:00",
    "summary": "Supergif takes an almost backwards approach to compression, using the LZW algorithm, which is usually the last step in the process, to guide color choices and make intentional color \"errors\" where hum"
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
    "id": "hn:50986171",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Open Computer Agent (NOCA)",
    "url": "https://github.com/NVIDIA/NOCA",
    "source": "diginova",
    "platform": "hackernews",
    "points": 28,
    "published_at": "2026-12-21T05:32:57+00:00",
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
    "points": 851,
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
    "id": "hn:51012173",
    "domain": "大厂 AI 动态",
    "title": "Google got Gemini back to the frontier",
    "url": "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/",
    "source": "xnx",
    "platform": "hackernews",
    "points": 415,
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
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1061790/grammarly-expert-review-ai-lawsuit-settlement",
    "domain": "大厂 AI 动态",
    "title": "Grammarly settles lawsuit from authors over its AI ‘expert review’ feature",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1061790/grammarly-expert-review-ai-lawsuit-settlement",
    "source": "Stevie Bonifield",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T22:54:35+00:00",
    "summary": "Grammarly parent company Superhuman has agreed to pay $3 million to $3.5 million to settle a lawsuit over its \"Expert Review\" AI feature that used the names of Verge staff members and other experts wi"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1061344/mathematicians-challenge-openai-to-show-receipts-millennium-prize",
    "domain": "大厂 AI 动态",
    "title": "Mathematicians challenge OpenAI to show its receipts",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1061344/mathematicians-challenge-openai-to-show-receipts-millennium-prize",
    "source": "Robert Hart",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T19:43:10+00:00",
    "summary": "OpenAI and Anthropic claim to have solved some of the biggest mathematics problems in the world. But they seem reluctant to follow the field's cardinal rule - \"show your work,\" a basic step that any s"
  },
  {
    "id": "rss:https://www.theverge.com/games/1060896/xbox-live-down-outage-sign-in-issues",
    "domain": "大厂 AI 动态",
    "title": "Xbox service is ‘back to normal’ after this morning’s outage",
    "url": "https://www.theverge.com/games/1060896/xbox-live-down-outage-sign-in-issues",
    "source": "Jess Weatherbed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T19:33:44+00:00",
    "summary": "Xbox Live experienced a \"major\" outage that left players unable to sign into their accounts and play games. The issue was first reported at around 5:30AM ET according to the Xbox support page, with re"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1060604/steam-winter-sale-2026-pc-game-deals-shark-chillpill-fan-sale",
    "domain": "大厂 AI 动态",
    "title": "Steam’s Winter Sale is a great chance to grab some of our favorite games of 2026",
    "url": "https://www.theverge.com/gadgets/1060604/steam-winter-sale-2026-pc-game-deals-shark-chillpill-fan-sale",
    "source": "Brandon Widder",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T17:49:44+00:00",
    "summary": "Like clockwork, Steam’s annual Winter Sale has returned. The ongoing promotion — which kicked off last week and runs through 10AM PT on January 4th — is a great opportunity for PC gamers to save on a "
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1059690/amazon-prime-video-digital-deals-week-2026-amc-crunchyroll-starz-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "Amazon is now knocking more than 80 percent off select streaming services",
    "url": "https://www.theverge.com/gadgets/1059690/amazon-prime-video-digital-deals-week-2026-amc-crunchyroll-starz-deal-sale",
    "source": "Sheena Vasani",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T16:00:00+00:00",
    "summary": "Whether you’re in the mood for a cheesy Christmas movie marathon or need to keep the kids entertained over winter break, Amazon’s Digital Deals Week event has you covered. Now through January 2nd, Ama"
  },
  {
    "id": "rss:https://www.theverge.com/policy/1060985/roblox-ftc-child-safety-lawsuit",
    "domain": "大厂 AI 动态",
    "title": "FTC sues Roblox for allegedly misleading parents about child safety",
    "url": "https://www.theverge.com/policy/1060985/roblox-ftc-child-safety-lawsuit",
    "source": "Stevie Bonifield",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T15:19:40+00:00",
    "summary": "The FTC filed a lawsuit with Pennsylvania and Utah on Monday against Roblox and its CEO, David Baszucki, for allegedly engaging in deceptive trade practices, deceiving parents about its safety feature"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1059105/cheap-gadgets-tech-under-50-controllers-chargers-bluetooth-trackers",
    "domain": "大厂 AI 动态",
    "title": "Cheap stuff that doesn’t suck, take 4",
    "url": "https://www.theverge.com/gadgets/1059105/cheap-gadgets-tech-under-50-controllers-chargers-bluetooth-trackers",
    "source": "Cameron Faulkner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T14:44:11+00:00",
    "summary": "We live in a world where there’s no shortage of inexpensive goods. Much of it is bad, but some of it isn’t. In fact, some of it is just fantastic. While we don’t deliberately seek out cheap stuff here"
  },
  {
    "id": "rss:https://www.theverge.com/entertainment/1060930/the-legend-of-zelda-movie-trailer",
    "domain": "大厂 AI 动态",
    "title": "Hyrule comes to life in the first Legend of Zelda movie trailer",
    "url": "https://www.theverge.com/entertainment/1060930/the-legend-of-zelda-movie-trailer",
    "source": "Andrew Webster",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T14:09:36+00:00",
    "summary": "Nintendo is capping off The Legend of Zelda's 40th anniversary in a big way: Today, the company released the very first trailer for the upcoming live-action film. The trailer included sweeping looks a"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1060907/google-admits-ai-reducing-search-traffic-websites",
    "domain": "大厂 AI 动态",
    "title": "Google admits AI search is making ‘far fewer people’ visit websites",
    "url": "https://www.theverge.com/tech/1060907/google-admits-ai-reducing-search-traffic-websites",
    "source": "Jess Weatherbed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T13:27:18+00:00",
    "summary": "Google has acknowledged that AI search features are actively reducing traffic to the publishers and websites they're sourcing information from. In a now-deleted Google Cloud blog post, published on De"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1060746/arc-browser-shutdown-alternatives-legacy",
    "domain": "大厂 AI 动态",
    "title": "The Arc browser is dead. It’s also everywhere",
    "url": "https://www.theverge.com/tech/1060746/arc-browser-shutdown-alternatives-legacy",
    "source": "David Pierce",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T13:00:00+00:00",
    "summary": "There are two important things to understand about Arc, the web browser that is officially going out of service this week after more than five years in development. First, it was a beloved browser wit"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/friends-ai-pendant-now-does-errands-for-a-whopping-999-a-month/",
    "domain": "大厂 AI 动态",
    "title": "Friend’s AI pendant now does errands — for a whopping $999 a month",
    "url": "https://techcrunch.com/2026/12/22/friends-ai-pendant-now-does-errands-for-a-whopping-999-a-month/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T21:13:30+00:00",
    "summary": "The AI companion is adding web browsing and shopping capabilities, as the startup shifts to a premium subscription model."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/ai-agents-are-asking-questions-about-their-consciousness/",
    "domain": "大厂 AI 动态",
    "title": "AI agents are asking questions about their consciousness",
    "url": "https://techcrunch.com/2026/12/22/ai-agents-are-asking-questions-about-their-consciousness/",
    "source": "Amanda Silberling",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T20:43:51+00:00",
    "summary": "AI agents are ultimately made up of math and do not have feelings — but it sure is unsettling when they try to persuade us otherwise."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/spacex-recovered-starship-and-its-booster-together-for-the-first-time/",
    "domain": "大厂 AI 动态",
    "title": "SpaceX recovered Starship and its booster together for the first time",
    "url": "https://techcrunch.com/2026/12/22/spacex-recovered-starship-and-its-booster-together-for-the-first-time/",
    "source": "Tim Fernholz",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T20:30:12+00:00",
    "summary": "SpaceX's 16th flight test of the Starship rocket saw the company recover both the heavy booster and the spacecraft itself for the first time."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/uber-and-weride-expand-self-driving-vehicle-partnership-to-london/",
    "domain": "大厂 AI 动态",
    "title": "Uber and WeRide expand self-driving vehicle partnership to London",
    "url": "https://techcrunch.com/2026/12/22/uber-and-weride-expand-self-driving-vehicle-partnership-to-london/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T17:21:13+00:00",
    "summary": "WeRide is expected to bring its GXR autonomous vehicles to London in the coming weeks."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/",
    "domain": "大厂 AI 动态",
    "title": "Cognition brings its AI coding agent Devin to iPhone and iPad",
    "url": "https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T16:41:50+00:00",
    "summary": "Developers can now delegate coding tasks, review pull requests, and merge code without having to sit down at their computers."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/ftc-sues-roblox-for-allegedly-deceiving-parents-about-child-safety/",
    "domain": "大厂 AI 动态",
    "title": "FTC sues Roblox for allegedly deceiving parents about child safety",
    "url": "https://techcrunch.com/2026/12/22/ftc-sues-roblox-for-allegedly-deceiving-parents-about-child-safety/",
    "source": "Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T16:36:21+00:00",
    "summary": "The lawsuit, filed in Utah federal court on Monday, alleges that Roblox misled parents about their ability to prevent their children from connecting with adults and sexual predators."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/have-your-muse-talk-to-my-muse-and-well-get-something-on-the-calendar/",
    "domain": "大厂 AI 动态",
    "title": "Have your Muse talk to my Muse, and we’ll get something on the calendar",
    "url": "https://techcrunch.com/2026/12/22/have-your-muse-talk-to-my-muse-and-well-get-something-on-the-calendar/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T15:45:15+00:00",
    "summary": "Meta's vision for the future of social networking involves your AI agent making connections with those of your friends and family."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/are-we-in-the-middle-of-the-next-crypto-war/",
    "domain": "大厂 AI 动态",
    "title": "Are we in the middle of the next crypto war?",
    "url": "https://techcrunch.com/2026/12/22/are-we-in-the-middle-of-the-next-crypto-war/",
    "source": "Lucas Ropek",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T15:00:00+00:00",
    "summary": "Restrictions on cryptanalysis recently introduced by major AI labs have riled the American cryptography community. Many see it as the latest iteration in a long-standing fight over who controls encryp"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/22/indian-nonprofit-asks-competition-regulator-to-block-muse-on-whatsapp-unless-rival-ai-assistants-are-allowed/",
    "domain": "大厂 AI 动态",
    "title": "Indian nonprofit asks competition regulator to block Muse on WhatsApp unless rival AI assistants are allowed",
    "url": "https://techcrunch.com/2026/12/22/indian-nonprofit-asks-competition-regulator-to-block-muse-on-whatsapp-unless-rival-ai-assistants-are-allowed/",
    "source": "Jagmeet Singh",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-22T13:33:18+00:00",
    "summary": "Meta’s Muse faces an antitrust challenge in India just days after its debut."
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
    "points": 326,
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
    "id": "hn:51018962",
    "domain": "股票",
    "title": "Meta's Secretive Expansion into Alberta Deserves a Federal Investigation",
    "url": "https://thewalrus.ca/meta-alberta-data-centre/",
    "source": "emptybits",
    "platform": "hackernews",
    "points": 11,
    "published_at": "2026-12-23T05:57:52+00:00",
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
    "id": "hn:50632962",
    "domain": "金融",
    "title": "CEO Colette Kress was left in the dark about Jensen Huang's return",
    "url": "https://finance.yahoo.com/markets/stocks/article/nvidias-longtime-cfo-and-now-former-interim-ceo-colette-kress-was-left-in-the-dark-about-jensen-huangs-return-report-144057460.html",
    "source": "Betelbuddy",
    "platform": "hackernews",
    "points": 17,
    "published_at": "2026-11-24T19:09:20+00:00",
    "summary": ""
  },
  {
    "id": "hn:50715370",
    "domain": "金融",
    "title": "AI is now the biggest threat to global finance",
    "url": "https://www.ft.com/content/2775844a-b8ee-408f-86a4-48e642521202",
    "source": "samizdis",
    "platform": "hackernews",
    "points": 15,
    "published_at": "2026-12-01T14:21:36+00:00",
    "summary": ""
  }
]
```
