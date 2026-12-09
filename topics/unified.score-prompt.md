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

- 今日日期：`2026-12-09`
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
  "date": "2026-12-09",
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
    "points": 2205711,
    "published_at": "2026-04-22T09:02:25+00:00",
    "summary": "本期视频因为白菜要毕业了，up伤心过度导致了拖更（）"
  },
  {
    "id": "bvid:BV1DLGV6XEbH",
    "domain": "AI",
    "title": "全球首个科研全家桶 Agent：LaTeX、绘图、文献库、免费云服务器全都有丨ClawsGO Science 正式发布",
    "url": "http://www.bilibili.com/video/av117020041486082",
    "source": "Nitres",
    "platform": "bilibili",
    "points": 1856730,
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
    "points": 1700692,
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
    "points": 1543457,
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
    "points": 1533026,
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
    "points": 921857,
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
    "points": 773675,
    "published_at": "2026-05-15T12:35:03+00:00",
    "summary": "一口气带你认识 Cursor、Claude Code、Codex、GitHub Copilot、Windsurf、Trae、Kiro、Qoder、CodeBuddy 等 32 个主流的 AI 编程工具的实测表现，帮你快速找到最适合自己的。\n编程学习教程+实战项目+简历模板：codefather.cn\n开源 AI 编程教程：github.com/liyupi/ai-guide\n视频涵盖 Cursor"
  },
  {
    "id": "bvid:BV1WBG9zgECp",
    "domain": "AI",
    "title": "史上最强 AI 编程工具免费啦！Cursor 保姆级使用教程！新手友好！看到就是赚到！｜ 集成 MCP ！",
    "url": "http://www.bilibili.com/video/av114426116120045",
    "source": "AfterShip",
    "platform": "bilibili",
    "points": 676141,
    "published_at": "2025-05-01T04:00:00+00:00",
    "summary": "相信你已经在网上刷到过不少的 AI 工具，但如果你让我推荐最值得我们每个人学习的一款 AI 工具，那绝对就是史上最强的 AI 编程工具 —— Cursor。为此，我们录制了一个保姆级的 Cursor 新手教程，在这里免费分享给大家。即使你是一个对 AI 完全 0 基础的新手小白，看完这个视频后，你也可以彻底了解 Cursor 这个软件，并知道如何从 0 到 1 用 Cursor 做出入门级的 AI"
  },
  {
    "id": "bvid:BV1aDMezREUj",
    "domain": "AI",
    "title": "Cursor使用教程，2小时玩转cursor，cursor无限续杯",
    "url": "http://www.bilibili.com/video/av114691716154833",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 598967,
    "published_at": "2025-06-17T02:00:54+00:00",
    "summary": "【配套资料】关注公众号：尚硅谷教育，回复“大模型”免费获取\n【课程简介】从Cursor下载安装、账号配置（含 “无限续杯” 技巧）到三大核心功能拆解：智能Tab、指令交互 Chat、Ctrl+K 智能内联修改"
  },
  {
    "id": "bvid:BV1h3W76wEem",
    "domain": "AI",
    "title": "Claude(Code)桌面APP，保姆级全攻略，一期视频精通，顶级Agent软件长什么样？",
    "url": "http://www.bilibili.com/video/av117580048108571",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 511930,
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
    "points": 507813,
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
    "points": 481786,
    "published_at": "2026-11-21T02:05:00+00:00",
    "summary": "故事还要从5年我开发的《自动化助手》开始说起。这是一款可以编写自动化脚本，实现点击、滑动、模拟键盘输入、打开或关闭App的工具。家里不用的闲置手机，都可以连上电脑，自动完成一些日常任务。不过这个工具的缺点也很明显，那就是没有思考能力，根本看不懂手机屏幕中的内容。\n直到4年后，我借助《豆包工作》客户端。利用豆包大模型操作手机相关的训练优势，成功做出了一款能操作任意手机的SKILL！它的最终效果到底怎"
  },
  {
    "id": "bvid:BV13YRjBTEPb",
    "domain": "AI",
    "title": "Hermes Agent零基础、保姆级教程，小白也能轻松玩转",
    "url": "http://www.bilibili.com/video/av116503638706867",
    "source": "iwenwiki",
    "platform": "bilibili",
    "points": 444182,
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
    "points": 439677,
    "published_at": "2025-04-23T02:00:20+00:00",
    "summary": "【配套资料】关注公众号：尚硅谷教育，回复“大模型”免费获取\n【课程简介】对于程序员，MCP必知必学，Java+SpringAI / LangChain / LangChain4J+MCP，一旦掌握AI智能落地项目，会大大增加在就业市场的竞争力！"
  },
  {
    "id": "bvid:BV1AnQNYxEsy",
    "domain": "AI",
    "title": "MCP是啥？技术原理是什么？一个视频搞懂MCP的一切。Windows系统配置MCP，Cursor Cline使用MCP",
    "url": "http://www.bilibili.com/video/av114155298228756",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 430204,
    "published_at": "2025-03-13T13:18:09+00:00",
    "summary": "MCP是近期的AI领域的热点，特别是在海外社区获得热烈讨论，每天都有大量MCP工具诞生。本期视频我们从MCP的概念，技术原理，到多场景实战，一个视频看懂MCP的全部内容。\n\n\nMCP官方开源仓库：https://github.com/modelcontextprotocol/servers\nMCP合集网站：  https://smithery.ai/\nVscode下载：https://code.v"
  },
  {
    "id": "bvid:BV1qJs16WEJj",
    "domain": "AI",
    "title": "今天体验的人生副本是:沉迷vibe coding走火入魔的AI嘉豪",
    "url": "http://www.bilibili.com/video/av117635899524333",
    "source": "vibe睦头人",
    "platform": "bilibili",
    "points": 406276,
    "published_at": "2026-11-18T06:01:48+00:00",
    "summary": "ai生成，仅供娱乐，如有雷同，纯属巧合（（"
  },
  {
    "id": "bvid:BV1VC7g6vE9f",
    "domain": "AI",
    "title": "Vibe Coding是什么？从AI模型、Agent到工作流，彻底搞懂AI编程工具",
    "url": "http://www.bilibili.com/video/av116796937997854",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 387469,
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
    "points": 359704,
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
    "points": 341350,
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
    "points": 314671,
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
    "points": 249361,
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
    "points": 222387,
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
    "points": 222129,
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
    "points": 188729,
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
    "points": 165485,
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
    "points": 162731,
    "published_at": "2025-02-18T13:13:51+00:00",
    "summary": "我试用了几十种AI编程辅助工具，找到了其中三个免费，并且效果最好的方案。 本期视频就来跟大家分享一下。视频中间会穿插很多AI编程工具的使用技巧，还有看待AI编程的一些个人思考。本期视频没有广告都是个人的经验干货，废话不多说我们直接开始。"
  },
  {
    "id": "bvid:BV1Qcg6zgEhU",
    "domain": "AI",
    "title": "【AI Agent实战】从零开始教你搭建Agent智能体，小白也能学会的保姆级教程！让你少走99%弯路！",
    "url": "http://www.bilibili.com/video/av114771105945944",
    "source": "讲AI的小坛",
    "platform": "bilibili",
    "points": 132585,
    "published_at": "2025-06-30T07:26:07+00:00",
    "summary": "【AI Agent实战】从零开始的智能体搭建，小白也能学会的保姆级教程！让你少走99%弯路，最简单易懂的大模型教程"
  },
  {
    "id": "bvid:BV1QuZAY2EW1",
    "domain": "AI",
    "title": "10 分钟！零基础彻底学会 Cursor AI 编程 | Cursor AI 编程｜Cursor 进阶技巧 | Cursor 开发小程序 | 小白 AI 编程",
    "url": "http://www.bilibili.com/video/av114246079809849",
    "source": "Geek4Fun",
    "platform": "bilibili",
    "points": 94446,
    "published_at": "2025-03-29T14:02:03+00:00",
    "summary": "Hello 大家好，不需要懂任何编程知识，也不需要写一行代码，10 分钟让你彻底学会 AI 编程！手把手带你从:\n- 0基础到入门\n- 用户端的选择\n- 开发出一款非常有实用价值的应用\n- 借助 AI 来画设计图！\n- 接入 Deepseek 和把数据存在云服务器\n- 实用的 AI 进阶技巧"
  },
  {
    "id": "bvid:BV1LjC7BmE8H",
    "domain": "AI",
    "title": "硅谷爆火AI神器Cursor教程！从入门到实战，轻松做图表、写文档、搞开发、自动化全能办公！",
    "url": "http://www.bilibili.com/video/av115536717484104",
    "source": "韩顺平",
    "platform": "bilibili",
    "points": 90114,
    "published_at": "2025-11-12T12:31:09+00:00",
    "summary": "《Cursor快速入门到实战》带你全面掌握Cursor！从安装配置到Chat对话、规则、提示词模板，再到数据可视化、文档生成、游戏开发、智能助手、Figma联动实战，全流程提升AI编程与办公效率，轻松打造高效智能开发环境。"
  },
  {
    "id": "bvid:BV17Lap6VEUr",
    "domain": "AI",
    "title": "【全80集】Vibe Coding 零基础入门到实战教程，由浅入深（全程干货）",
    "url": "http://www.bilibili.com/video/av117353572468721",
    "source": "数据拾光屋",
    "platform": "bilibili",
    "points": 84689,
    "published_at": "2026-10-02T09:25:00+00:00",
    "summary": "本套教程专门为零基础学员而制，全程干货无废话，喜欢的小伙伴记得点赞三连喔 ~"
  },
  {
    "id": "bvid:BV12NK1zMESx",
    "domain": "AI",
    "title": "如何用Cursor开发大项目，全流程讲解，干货十足",
    "url": "http://www.bilibili.com/video/av114758657246726",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 61531,
    "published_at": "2025-06-28T02:37:22+00:00",
    "summary": "视频主题&amp;项目背景\n主题： 分享个人如何使用cursor 从0到1开发一个比较大的项目，使用的技术栈是vue+小程序+java\n项目\n一个B2B的订货商城及供应链全流程管理，包含的端有：\n小程序商城端\n供应商端\n仓储物流端\n司机配送端\n销售端\n后台管理系统\n以上小程序端都是使用webview的方式\n核心功能：\n商城的基本功能: 正逆向订单、商品、购物车、优惠券、积分、钱包、充值、工单等\n供"
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 55300,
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
    "points": 51104,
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
    "points": 44895,
    "published_at": "2025-03-13T15:31:17+00:00",
    "summary": "自动3D建模这个例子，是不是让大家一下子就看懂MCP的用途了。\n.\n后面会实测更多Cursor+MCP的更多玩法，欢迎继续围观\n.\n欢迎加入我的知识星球，有问必答：https://t.zsxq.com/fD4Fb\n.\nblender mcp项目：https://github.com/ahujasid/blender-mcp/tree/main"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 44874,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1T3jwzrEq2",
    "domain": "AI",
    "title": "用Cursor 1小时开发了个记账App，这是我踩过的所有坑",
    "url": "http://www.bilibili.com/video/av114407879218778",
    "source": "废才俱乐部Club",
    "platform": "bilibili",
    "points": 42449,
    "published_at": "2025-04-27T03:56:08+00:00",
    "summary": "我用了两个礼拜摸索和学习了 AI 编程，并且用了一个多小时开发了一款记账 App。虽然产品很简单，但是中间的开发过程，经验、思考以及我踩过的坑值得分享给你们。\n\n以下是速览：\n小白可以成为独立开发者，AI 编程让产品开发的门槛降低\n独立开发者需要 Know-how，并不是什么都可以完全交给 AI\nAI不能 “一健” 生成完整的产品，需要人机协作，耐心的慢慢打磨\n提示词框架/Cursor Rule "
  },
  {
    "id": "bvid:BV1XiD5BQEAj",
    "domain": "AI",
    "title": "Claude Code 接入微信、一行命令把Claude Code装进微信、保姆级教程、微信支持Claude Code（cc-connect）远程开发",
    "url": "http://www.bilibili.com/video/av116350093694897",
    "source": "下班学AI",
    "platform": "bilibili",
    "points": 41872,
    "published_at": "2026-04-05T04:02:16+00:00",
    "summary": "【别再看电脑了！】一行命令，让Claude Code实现远程调用🔥\n还在守着电脑终端敲Prompt？太Low了！今天手把手教你用 cc-connect 把Claude Code接入即时通讯工具，实现远程开发。\n👉 本期视频你将学到：\n1️⃣ 一行命令极速部署，无需复杂后端\n2️⃣ 手机端直接操控：发语音、发文字，AI帮你写代码、修Bug\n3️⃣ 远程开发实战：躺在沙发上用手机调优项目\n从此手机就是"
  },
  {
    "id": "bvid:BV1CV1szzEV4",
    "domain": "AI",
    "title": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！",
    "url": "http://www.bilibili.com/video/av117686885424495",
    "source": "Agent全栈开发-",
    "platform": "bilibili",
    "points": 38967,
    "published_at": "2026-11-27T06:07:05+00:00",
    "summary": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！"
  },
  {
    "id": "bvid:BV1sQaL6vEkb",
    "domain": "AI",
    "title": "小白向，ai入门第一课：agent的部署和使用！",
    "url": "http://www.bilibili.com/video/av117349378166797",
    "source": "沈三殊",
    "platform": "bilibili",
    "points": 36556,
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
    "points": 30053,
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
    "id": "bvid:BV1B97868EZK",
    "domain": "AI",
    "title": "Claude Code全流程开发实战丨MCP实战、Skills+Agent多工具协作、AI编程、自动化工作流、私有化部署、转行AI岗",
    "url": "http://www.bilibili.com/video/av116810192131401",
    "source": "博学谷",
    "platform": "bilibili",
    "points": 28789,
    "published_at": "2026-06-25T10:11:09+00:00",
    "summary": "视频配套资源领取方式戳：https://www.bilibili.com/opus/1217780115004456969\n或关注【博学谷】公综号回复关键词领取：260625\n学完本课程，你将能够独立完成AI Agent 研发与落地：深度掌握 Claude Code 辅助编程、Skill 技能包编排与 MCP 协议集成打通私有系统连接的“桥梁”，并能学会私有化部署。最终凭借“AI Coding 重"
  },
  {
    "id": "bvid:BV1wMsF6NEX9",
    "domain": "AI",
    "title": "【吴恩达】全159集（完整版）耗时一个月整理的Vibe Coding课程，从入门到进阶，详细讲解，通俗易懂，适合所有零基础新人小白学习，学完即可就业！！！",
    "url": "http://www.bilibili.com/video/av117624105147913",
    "source": "吴恩达Agentic",
    "platform": "bilibili",
    "points": 28281,
    "published_at": "2026-11-16T03:57:37+00:00",
    "summary": "视频来源：DeepLearning.AI\n本课程我们将学习到：\n解决 AI 写代码无规范、项目混乱、新旧代码无法兼容、迭代失控等痛点，完整演示一套标准化 AI 软件开发流水线：从环境初始化、项目章程、功能规范编写，到 AI 自动编码、自动化校验、多轮需求迭代、MVP 交付，最后讲解遗留项目改造、自定义工作流、可替换编码 Agent 底层设计，全程带完整项目实操。"
  },
  {
    "id": "bvid:BV1spTy6DEb4",
    "domain": "AI",
    "title": "Claude code接管科研全流程：cc-kaiti 带你从 0 走到开题报告和答辩 PPT",
    "url": "http://www.bilibili.com/video/av116866278233889",
    "source": "做科研的大师兄",
    "platform": "bilibili",
    "points": 27060,
    "published_at": "2026-07-05T07:53:28+00:00",
    "summary": "十二年科研经验加持的课题开题Skill，从零开始到拿到一份完整的开题报告及开题PPT，仅需一天！\n\n本次视频分享的cc-kaiti这个skill文件及配套的资料包，在后台私我“cc开题”获取~"
  },
  {
    "id": "bvid:BV1VqHM6iEXn",
    "domain": "AI",
    "title": "从零实现自己的agent第十一期：多agent协作",
    "url": "http://www.bilibili.com/video/av117496514418485",
    "source": "小单说AI",
    "platform": "bilibili",
    "points": 26052,
    "published_at": "2026-10-25T02:00:00+00:00",
    "summary": "源码地址放这里了：\n📦 教学仓库：https:// github.com/TheSyart/claude-agent-examples\n⚔️ 实战项目：https://github.com/TheSyart/emperor-agent\n我会持续更新 Agent 教学与实战内容。\n觉得有用的话，帮忙点个 Star ⭐\n谢谢大家支持。"
  },
  {
    "id": "bvid:BV1Vd8i6iEjd",
    "domain": "AI",
    "title": "AI办公实战课，AI助力工作学习效率提升N倍--从提示词、写作到数据分析与 AI 绘画，一课打通",
    "url": "http://www.bilibili.com/video/av117132901815801",
    "source": "1620谷爱凌",
    "platform": "bilibili",
    "points": 21183,
    "published_at": "2026-08-21T10:04:22+00:00",
    "summary": "AI办公实战课，AI助力工作学习效率提升N倍--从提示词、写作到数据分析与 AI 绘画，一课打通"
  },
  {
    "id": "bvid:BV1MvyWzkEVf",
    "domain": "AI",
    "title": "【2027版】这绝对是B站唯一将MCP入门+实战讲明白的教程，手把手带你从入门到代码实战开发，存下吧，比啃书好太多了！拿走不谢，允许白嫖！AI大模型/Agent",
    "url": "http://www.bilibili.com/video/av117647861619496",
    "source": "AI大模型老张",
    "platform": "bilibili",
    "points": 21119,
    "published_at": "2026-11-20T08:44:55+00:00",
    "summary": "【2027版】这绝对是B站把MCP讲透彻的教程！从基础入门到完整代码实战开发，一步步拆解MCP协议原理、服务搭建、工具接入与Agent联动开发。全程实操演示，避开晦涩理论，把开发里常见坑点一一讲清，零基础也能跟着上手。相比啃枯燥文档书本效率高很多，配套资料免费开放，允许白嫖。适合想要学习前沿智能体工具集成、做AI应用开发的同学，干货拉满，建议收藏反复学习！"
  },
  {
    "id": "bvid:BV1m7N1zKEU8",
    "domain": "AI",
    "title": "🚀Cursor+Serena最佳组合告别AI编程工具短板！支持Claude Code、windsurf、Cline！让AI编程不再是简单读取代码而是智能分析",
    "url": "http://www.bilibili.com/video/av114721764152608",
    "source": "AI超元域",
    "platform": "bilibili",
    "points": 20858,
    "published_at": "2025-06-21T14:18:09+00:00",
    "summary": "🚀Cursor+Serena最佳组合告别AI编程工具短板！支持Claude Code、windsurf、Cline！让AI编程不再是简单读取代码而是智能分析依赖关系，让复杂开源项目二次开发效率提升十倍\n\n🚀🚀🚀视频简介：\n✅震撼！这款完全开源免费的AI编程助手Serena，竟然能像资深开发者一样真正理解复杂项目代码结构，从需求分析到最终实现测试一站式搞定，颠覆传统AI编程工具！\n✅本期视频详细介绍"
  },
  {
    "id": "bvid:BV1Ac8J6uE8E",
    "domain": "AI",
    "title": "把 Agent 连上本地 ComfyUI！：让 Agent 帮你把 ComfyUI 自动玩明白！",
    "url": "http://www.bilibili.com/video/av117120721489651",
    "source": "Buk-M",
    "platform": "bilibili",
    "points": 20797,
    "published_at": "2026-08-19T06:23:58+00:00",
    "summary": "Comfy MCP 本地版正式发布，完全开源！\n\n把 Claude / Codex / Cursor 等任意 Agent 连上你的本地 ComfyUI：\n✅ 用自然语言构建、编辑、运行工作流\n✅ Agent 自动检测 GPU 显存\n✅ 自动下载模型、自动配置工作流\n✅ 全程本地运行，数据不出门\n\n安装只需三样：独显电脑 + ComfyUI + MCP 客户端\n新手也能轻松上手 ⚡\n\n文档：docs"
  },
  {
    "id": "bvid:BV1ovuC66EuG",
    "domain": "AI",
    "title": "老 k 带你手搓 AI 交易智能体",
    "url": "http://www.bilibili.com/video/av117080372351441",
    "source": "老K聊交易系统",
    "platform": "bilibili",
    "points": 20628,
    "published_at": "2026-08-12T03:43:43+00:00",
    "summary": "这是一套使用 Codex开发 AI 交易智能体的系列课程，内容包括：智能体功能介绍到软件安装配置，再到开发自动化交易工具，策略优化与训练，实现交易 skill 稳定自动运行。\n课程资料包下载：www.jujijiaoyi.com"
  },
  {
    "id": "hn:50698903",
    "domain": "AI 算力 / 半导体",
    "title": "Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs",
    "url": "https://github.com/QuixiAI/nvdriver",
    "source": "rreyes1979",
    "platform": "hackernews",
    "points": 956,
    "published_at": "2026-11-30T12:24:47+00:00",
    "summary": ""
  },
  {
    "id": "hn:50787332",
    "domain": "AI 算力 / 半导体",
    "title": "Lutnick Meddled in Nvidia Probes So Much That His Deputies Went to FBI",
    "url": "https://newrepublic.com/post/218584/lutnick-intefered-nvidia-probes-deputies-fbi",
    "source": "cdrnsf",
    "platform": "hackernews",
    "points": 762,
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
    "id": "hn:50689389",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege",
    "url": "https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/",
    "source": "DeepLogin",
    "platform": "hackernews",
    "points": 379,
    "published_at": "2026-11-29T16:24:27+00:00",
    "summary": ""
  },
  {
    "id": "hn:50690625",
    "domain": "AI 算力 / 半导体",
    "title": "Four federal cases trace $974M in Nvidia chips and servers to China",
    "url": "https://ailately.com/articles/chip-smuggling-route-to-china",
    "source": "ryanedennis",
    "platform": "hackernews",
    "points": 338,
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
    "points": 292,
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
    "points": 217,
    "published_at": "2026-12-04T22:12:40+00:00",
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
    "id": "hn:50807583",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia legal chief distances himself from customer vetting over smuggling",
    "url": "https://www.ft.com/content/6be18d8a-aa05-40f9-9189-b0620d50e2af",
    "source": "gwu78",
    "platform": "hackernews",
    "points": 95,
    "published_at": "2026-12-08T12:56:20+00:00",
    "summary": ""
  },
  {
    "id": "hn:50823054",
    "domain": "AI 算力 / 半导体",
    "title": "Americans sour on Nvidia CEO Huang, skeptical of AI, Reuters/Ipsos poll finds",
    "url": "https://www.reuters.com/world/americans-sour-nvidia-ceo-huang-skeptical-ai-reutersipsos-poll-finds-2026-12-09/",
    "source": "gwu78",
    "platform": "hackernews",
    "points": 88,
    "published_at": "2026-12-09T14:33:33+00:00",
    "summary": ""
  },
  {
    "id": "hn:50797401",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia's \"secret agreement\" with Beijing, hidden from the US until last week",
    "url": "https://www.cbsnews.com/news/nvidia-secret-agreement-china-jensen-huang/",
    "source": "mfiguiere",
    "platform": "hackernews",
    "points": 50,
    "published_at": "2026-12-07T16:51:16+00:00",
    "summary": ""
  },
  {
    "id": "hn:50807710",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia lawyer contradicted Jensen Huang on Megaspeed sales",
    "url": "https://www.cnbc.com/2026/12/07/nvidia-tim-teter-congress-jensen-huang.html",
    "source": "Betelbuddy",
    "platform": "hackernews",
    "points": 31,
    "published_at": "2026-12-08T13:07:47+00:00",
    "summary": ""
  },
  {
    "id": "hn:50799927",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Board Sued by Investor for Rehiring Huang After Affairs",
    "url": "https://www.bloomberg.com/news/articles/2026-12-07/nvidia-board-sued-by-investor-for-rehiring-huang-after-affairs",
    "source": "rndsignals",
    "platform": "hackernews",
    "points": 18,
    "published_at": "2026-12-07T20:09:19+00:00",
    "summary": ""
  },
  {
    "id": "hn:50802465",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia's deal with Beijing regulators helped Chinese AI labs catch up",
    "url": "https://techcrunch.com/2026/12/07/nvidias-secret-deal-with-beijing-regulators-helped-chinese-ai-labs-catch-up/",
    "source": "blincoln",
    "platform": "hackernews",
    "points": 16,
    "published_at": "2026-12-08T00:01:26+00:00",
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
    "id": "hn:50798372",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia, OpenAI, Microsoft, Notion open letter about open-context",
    "url": "https://interoperable-context.org/letter",
    "source": "nichochar",
    "platform": "hackernews",
    "points": 14,
    "published_at": "2026-12-07T18:11:02+00:00",
    "summary": ""
  },
  {
    "id": "hn:50813738",
    "domain": "AI 算力 / 半导体",
    "title": "DOJ Charges Exec Tied to Megaspeed with Smuggling Nvidia Chips",
    "url": "https://www.pbs.org/newshour/nation/chinese-ceo-working-on-behalf-of-megaspeed-diverted-nvidia-ai-chips-to-china-u-s-indictment-alleges",
    "source": "buredoranna",
    "platform": "hackernews",
    "points": 13,
    "published_at": "2026-12-08T20:02:38+00:00",
    "summary": ""
  },
  {
    "id": "hn:50816151",
    "domain": "AI 算力 / 半导体",
    "title": "Three Defendants Charged in Indictment to Smuggle Nvidia GPUs",
    "url": "https://www.justice.gov/opa/pr/three-defendants-charged-superseding-indictment-conspiring-divert-us-technology-china",
    "source": "ex-aws-dude",
    "platform": "hackernews",
    "points": 12,
    "published_at": "2026-12-08T23:20:44+00:00",
    "summary": ""
  },
  {
    "id": "hn:50800469",
    "domain": "AI 算力 / 半导体",
    "title": "Trump's unprecedented push for state ownership could soon include Nvidia",
    "url": "https://www.cnn.com/2026/12/07/investing/trump-nvidia-jensen-huang-stake",
    "source": "cisc",
    "platform": "hackernews",
    "points": 12,
    "published_at": "2026-12-07T20:49:23+00:00",
    "summary": ""
  },
  {
    "id": "hn:50806799",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Board Asked If Top Lawyer Would Resign When CEO Came Back",
    "url": "https://www.bloomberg.com/news/articles/2026-12-07/nvidia-board-asked-if-top-lawyer-would-resign-when-ceo-came-back",
    "source": "gwu78",
    "platform": "hackernews",
    "points": 12,
    "published_at": "2026-12-08T11:13:08+00:00",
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
    "id": "rss:https://www.eetimes.com/alpha-and-omega-semiconductors-silicon-carbide-sic-mosfets-and-gan-fets-for-ai-psu-applications/",
    "domain": "AI 算力 / 半导体",
    "title": "Alpha and Omega Semiconductor’s Silicon Carbide (SiC) MOSFETs and GaN FETs for AI PSU Applications",
    "url": "https://www.eetimes.com/alpha-and-omega-semiconductors-silicon-carbide-sic-mosfets-and-gan-fets-for-ai-psu-applications/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T14:59:26+00:00",
    "summary": "Discover AOS SiC MOSFETs and GaN FETs for efficient, high-density AI data center power systems—watch the overview. The post Alpha and Omega Semiconductor&#8217;s Silicon Carbide (SiC) MOSFETs and GaN "
  },
  {
    "id": "rss:https://www.eetimes.com/your-ai-inference-architecture-is-probably-built-for-the-wrong-workload/",
    "domain": "AI 算力 / 半导体",
    "title": "Your AI Inference Architecture Is Probably Built for the Wrong Workload",
    "url": "https://www.eetimes.com/your-ai-inference-architecture-is-probably-built-for-the-wrong-workload/",
    "source": "Sree Ganesan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T13:43:03+00:00",
    "summary": "Audit latency-sensitive AI workloads before buying GPUs; memory placement can drive faster, cheaper inference. The post Your AI Inference Architecture Is Probably Built for the Wrong Workload appeared"
  },
  {
    "id": "rss:https://www.eetimes.com/ambiqs-fumihide-esaka-building-edge-ai-around-energy-efficiency/",
    "domain": "AI 算力 / 半导体",
    "title": "Ambiq’s Fumihide Esaka: Building Edge AI Around Energy Efficiency",
    "url": "https://www.eetimes.com/ambiqs-fumihide-esaka-building-edge-ai-around-energy-efficiency/",
    "source": "Stephen Las Marias",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T08:55:56+00:00",
    "summary": "Fumihide Esaka’s career in the semiconductor industry has taken him through International Rectifier, Nihon Inter Electronics, Transphorm and Ambiq Micro. At Ambiq, where he serves as CEO, the business"
  },
  {
    "id": "rss:https://www.eetimes.com/bmo-demonstrates-quantum-utility-in-machine-learning-feature-selection/",
    "domain": "AI 算力 / 半导体",
    "title": "BMO Demonstrates Quantum Utility in Machine Learning Feature Selection",
    "url": "https://www.eetimes.com/bmo-demonstrates-quantum-utility-in-machine-learning-feature-selection/",
    "source": "Pablo Valerio",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T08:40:04+00:00",
    "summary": "BMO Financial Group reports quantum utility in machine learning, requiring up to 100× fewer samples than classical methods. The post BMO Demonstrates Quantum Utility in Machine Learning Feature Select"
  },
  {
    "id": "rss:https://www.eetimes.com/opticore-rebrands-as-ceres-raises-65m-for-photonic-compute-chips/",
    "domain": "AI 算力 / 半导体",
    "title": "OptiCore Rebrands as Ceres, Raises $65M for Photonic Compute Chips",
    "url": "https://www.eetimes.com/opticore-rebrands-as-ceres-raises-65m-for-photonic-compute-chips/",
    "source": "Sally Ward-Foxton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T19:00:00+00:00",
    "summary": "The photonic compute startup claims technical advantages over earlier approaches. The post OptiCore Rebrands as Ceres, Raises $65M for Photonic Compute Chips appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/quantum-computers-solve-weird-problems-can-industry-use-the-answers/",
    "domain": "AI 算力 / 半导体",
    "title": "Quantum Computers Solve Weird Problems. Can Industry Use the Answers?",
    "url": "https://www.eetimes.com/quantum-computers-solve-weird-problems-can-industry-use-the-answers/",
    "source": "Pat Brans",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T14:00:00+00:00",
    "summary": "South Holland researchers Vedran Dunjko and Matthias Möller are investigating what it takes to turn quantum algorithms into useful industrial applications. The post Quantum Computers Solve Weird Probl"
  },
  {
    "id": "rss:https://www.eetimes.com/the-demographics-of-data-center-accelerators/",
    "domain": "AI 算力 / 半导体",
    "title": "The Demographics of Data Center Accelerators",
    "url": "https://www.eetimes.com/the-demographics-of-data-center-accelerators/",
    "source": "Ron Honig",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T09:00:00+00:00",
    "summary": "How hardware longevity, architectural productivity, and secondary markets are reshaping semiconductor demand. The post The Demographics of Data Center Accelerators appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/efficient-dense-and-clean-power-for-ai-data-centers-adi-at-electronica-2026/",
    "domain": "AI 算力 / 半导体",
    "title": "Efficient, Dense, and Clean Power for AI Data Centers: ADI at electronica 2026",
    "url": "https://www.eetimes.com/efficient-dense-and-clean-power-for-ai-data-centers-adi-at-electronica-2026/",
    "source": "EE Times",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T20:30:22+00:00",
    "summary": "See how ADI tackles AI data center power limits with efficient, dense, low-noise Silent Switcher and µModule designs. The post Efficient, Dense, and Clean Power for AI Data Centers: ADI at electronica"
  },
  {
    "id": "rss:https://www.eetimes.com/silicon-100-20-ai-accelerator-startups-to-watch-in-2027/",
    "domain": "AI 算力 / 半导体",
    "title": "Silicon 100: 20 AI Accelerator Startups to Watch in 2027",
    "url": "https://www.eetimes.com/silicon-100-20-ai-accelerator-startups-to-watch-in-2027/",
    "source": "Sally Ward-Foxton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T19:00:00+00:00",
    "summary": "Explore EE Times’ Silicon 100 picks for 20 AI accelerator startups shaping data center and edge AI—download the report now. The post Silicon 100: 20 AI Accelerator Startups to Watch in 2027 appeared f"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/pc-cases/formula-v-line-air-power-g10-case-review",
    "domain": "AI 算力 / 半导体",
    "title": "Formula V Line Air Power G10 case review: Adjustable front fans and a modular bottom on a budget",
    "url": "https://www.tomshardware.com/pc-components/pc-cases/formula-v-line-air-power-g10-case-review",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T16:00:00+00:00",
    "summary": "The Air Power G10 is Formula V Line’s first case in North America, a budget mid-tower with pivoting front fans and a 3D-printable grille. It has room for most components and comes with four ARGB fans "
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/ssd-pricing-relief-could-be-coming-as-flash-pricing-plummets-more-than-20-percent-in-spot-market-as-demand-weakens-ddr5-memory-spot-prices-also-slip-by-just-over-4-percent",
    "domain": "AI 算力 / 半导体",
    "title": "SSD pricing relief could be coming as flash pricing plummets more than 20% in spot market as demand weakens",
    "url": "https://www.tomshardware.com/pc-components/ssds/ssd-pricing-relief-could-be-coming-as-flash-pricing-plummets-more-than-20-percent-in-spot-market-as-demand-weakens-ddr5-memory-spot-prices-also-slip-by-just-over-4-percent",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T16:00:00+00:00",
    "summary": "A sustained drop in NAND flash spot prices has reached a head this week, with TrendForce reporting a drop of over 20% for 512Gb TLC wafers over the past week."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/thermal-paste/inventive-pc-owner-stacks-14-thermal-pads-to-successfully-solve-ssd-overheating-drops-temps-by-36-degrees-21mm-of-pads-provide-contact-to-cases-metal-chassis-dissipating-heat",
    "domain": "AI 算力 / 半导体",
    "title": "Inventive PC owner stacks 14 thermal pads to successfully solve SSD overheating, drops temps by 36 degrees",
    "url": "https://www.tomshardware.com/pc-components/thermal-paste/inventive-pc-owner-stacks-14-thermal-pads-to-successfully-solve-ssd-overheating-drops-temps-by-36-degrees-21mm-of-pads-provide-contact-to-cases-metal-chassis-dissipating-heat",
    "source": "Zak Killian",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T15:30:21+00:00",
    "summary": "A Redditor solved his overheating SSD issue by stacking 14 thermal pads to connect the SSD with the back panel of his chassis, and we discuss why it worked."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/save-usd340-on-this-anycubic-resin-3d-printer-now-at-its-lowest-ever-price-huge-43-percent-discount-on-this-prosumer-machine-packed-with-features-including-a-heated-vat-and-14k-screen-for-just-usd449-99",
    "domain": "AI 算力 / 半导体",
    "title": "Save $340 on this Anycubic resin 3D printer, now at its lowest ever price",
    "url": "https://www.tomshardware.com/3d-printing/save-usd340-on-this-anycubic-resin-3d-printer-now-at-its-lowest-ever-price-huge-43-percent-discount-on-this-prosumer-machine-packed-with-features-including-a-heated-vat-and-14k-screen-for-just-usd449-99",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T14:24:27+00:00",
    "summary": "This Anycubic Photon P1 resin 3D printer is down to a record-low price of $449.99 right now."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/microsoft-says-ai-is-veering-off-course-and-will-not-save-itself-firm-calls-for-government-power-to-halt-frontier-ai-releases-and-banking-style-know-your-customer-checks-for-cloud-compute",
    "domain": "AI 算力 / 半导体",
    "title": "Microsoft says AI is 'veering off course' and 'will not save itself'",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/microsoft-says-ai-is-veering-off-course-and-will-not-save-itself-firm-calls-for-government-power-to-halt-frontier-ai-releases-and-banking-style-know-your-customer-checks-for-cloud-compute",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T13:30:00+00:00",
    "summary": "Microsoft asks for significant regulation on frontier AI including customer checks and mandatory government evaluations — firm believes that AI is veering off course and that the sector will not save "
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/chinese-ai-lab-open-sources-method-to-offload-ai-memory-bottleneck-from-hbm-to-ssds-minimaxs-mflashkv-allows-company-to-retain-performance-similar-to-hbm-at-176x-lower-cost",
    "domain": "AI 算力 / 半导体",
    "title": "MiniMax open-sources MFlashKV, software that lets AI chips read SSDs directly",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/chinese-ai-lab-open-sources-method-to-offload-ai-memory-bottleneck-from-hbm-to-ssds-minimaxs-mflashkv-allows-company-to-retain-performance-similar-to-hbm-at-176x-lower-cost",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T13:00:00+00:00",
    "summary": "MiniMax open-sourced MFlashKV, software that lets Nvidia GPUs and Huawei Ascend 950 chips read and write NVMe SSD blocks themselves."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/windows/classic-windows-games-like-minesweeper-were-secretly-used-to-train-users-on-its-operating-system-legendary-developer-reveals-task-manager-creator-dave-plummer-explains-how-microsoft-bundled-games-to-showcase-functions-and-stress-test-new-features",
    "domain": "AI 算力 / 半导体",
    "title": "Classic Windows games like Minesweeper were secretly used to train users on its operating system, legendary developer reveals",
    "url": "https://www.tomshardware.com/software/windows/classic-windows-games-like-minesweeper-were-secretly-used-to-train-users-on-its-operating-system-legendary-developer-reveals-task-manager-creator-dave-plummer-explains-how-microsoft-bundled-games-to-showcase-functions-and-stress-test-new-features",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T12:45:15+00:00",
    "summary": "Ex-Microsoft developer Dave Plummer explains that games like Solitaire, Hearts Pinball and Minesweeper were secretly used to train users and showcase new features."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/elon-musks-spacexsi-ai-data-center-emitting-so-much-pollution-the-nitrogen-dioxide-plume-is-visible-from-space-69-portable-gas-turbines-emit-19x-the-permitted-rate-mississippi-gas-turbines-were-driving-1-200-kg-per-hour-of-emissions",
    "domain": "AI 算力 / 半导体",
    "title": "Elon Musk's SpaceXSI AI data center emitting so much pollution the nitrogen dioxide plume is visible from space",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/elon-musks-spacexsi-ai-data-center-emitting-so-much-pollution-the-nitrogen-dioxide-plume-is-visible-from-space-69-portable-gas-turbines-emit-19x-the-permitted-rate-mississippi-gas-turbines-were-driving-1-200-kg-per-hour-of-emissions",
    "source": "Stephen Warwick",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T12:28:20+00:00",
    "summary": "A new study claims the gas turbines that power Elon Musk's SpaceXSI data center in Tennessee are driving massive nitrogen dioxide emissions."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/multiple-megaspeed-employees-at-heart-of-nvidia-chip-smuggling-scandal-report-to-chinese-intelligence-report-claims-trump-repeatedly-spoke-of-jensen-huangs-woman-problems-rather-than-national-security",
    "domain": "AI 算力 / 半导体",
    "title": "Multiple Megaspeed employees at heart of Nvidia chip smuggling scandal report to Chinese intelligence, report claims",
    "url": "https://www.tomshardware.com/tech-industry/policy/multiple-megaspeed-employees-at-heart-of-nvidia-chip-smuggling-scandal-report-to-chinese-intelligence-report-claims-trump-repeatedly-spoke-of-jensen-huangs-woman-problems-rather-than-national-security",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T12:00:00+00:00",
    "summary": "Intelligence analysts are also trying to figure out if Megaspeed was established for the sole purpose of smuggling AI chips into China."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/save-usd470-on-this-1080p-gaming-pc-with-an-rtx-5060-and-32gb-ddr5-now-usd1-329-budget-friendly-abs-cyclone-aqua-rig-ships-with-20-core-intel-cpu-and-a-1tb-ssd",
    "domain": "AI 算力 / 半导体",
    "title": "Save $470 on this 1080p gaming PC with an RTX 5060 and 32GB DDR5, now $1,329",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/save-usd470-on-this-1080p-gaming-pc-with-an-rtx-5060-and-32gb-ddr5-now-usd1-329-budget-friendly-abs-cyclone-aqua-rig-ships-with-20-core-intel-cpu-and-a-1tb-ssd",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T11:37:47+00:00",
    "summary": "You can save $470 on this Newegg-made ABS Cyclone Aqua gaming PC right now, featuring an RTX 5060, Intel Core i7-14700F, 132GB DDR5, and a 1TB SSD for $1,329.99."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/hdds/wds-new-trackflex-hard-drives-switch-between-performance-killing-smr-or-faster-cmr-recording-with-just-one-command-up-to-25-percent-more-capacity-but-every-switch-erases-the-drive",
    "domain": "AI 算力 / 半导体",
    "title": "WD's TrackFlex hard drives switch between performance-killing SMR or faster CMR recording with just one command",
    "url": "https://www.tomshardware.com/pc-components/hdds/wds-new-trackflex-hard-drives-switch-between-performance-killing-smr-or-faster-cmr-recording-with-just-one-command-up-to-25-percent-more-capacity-but-every-switch-erases-the-drive",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T11:30:00+00:00",
    "summary": "WD’s TrackFlex lets data center hard drives switch between CMR and UltraSMR recording, with up to 25% more capacity in UltraSMR mode."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/upgrade-how-you-read-toms-hardware-with-our-new-free-app-and-ad-free-reading-experience-subscribe-to-premium-to-unlock-a-wider-array-of-features-and-benefits",
    "domain": "AI 算力 / 半导体",
    "title": "Upgrade how you read Tom’s Hardware with our new free app and ad-free reading experience",
    "url": "https://www.tomshardware.com/tech-industry/upgrade-how-you-read-toms-hardware-with-our-new-free-app-and-ad-free-reading-experience-subscribe-to-premium-to-unlock-a-wider-array-of-features-and-benefits",
    "source": "Sayem Ahmed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T11:00:00+00:00",
    "summary": "Earlier this year, we introduced the Tom’s Hardware App, and recently we introduced Tom’s Hardware Premium, now boasting a fully ad-free reading experience across the entire site. Both services extend"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-trained-on-thousands-of-counter-strike-2-beats-the-highest-difficulty-bots-in-the-game-syte-80m-gaming-ai-sees-only-what-a-human-would-while-playing-and-has-realistic-reaction-times",
    "domain": "AI 算力 / 半导体",
    "title": "AI trained on thousands of Counter-Strike 2 matches defeats Elite game bots using only human-visible info",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-trained-on-thousands-of-counter-strike-2-beats-the-highest-difficulty-bots-in-the-game-syte-80m-gaming-ai-sees-only-what-a-human-would-while-playing-and-has-realistic-reaction-times",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T10:30:00+00:00",
    "summary": "Syte-80M, an 80-million-parameter AI, was trained on thousands of professional CS2 matches."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-lab-develops-generative-ai-for-creating-minecraft-worlds-at-block-resolution-dream-cubed-is-a-large-scale-dataset-and-models-trained-on-billions-of-cubesis-it",
    "domain": "AI 算力 / 半导体",
    "title": "AI lab develops generative AI for creating Minecraft worlds at block resolution",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-lab-develops-generative-ai-for-creating-minecraft-worlds-at-block-resolution-dream-cubed-is-a-large-scale-dataset-and-models-trained-on-billions-of-cubesis-it",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T10:00:00+00:00",
    "summary": "Dream-Cubed is a serious attempt to bring generative AI technology to the world of interactive 3D environments."
  },
  {
    "id": "rss:https://www.tomshardware.com/maker-stem/developer-tracks-nearly-250-delivery-drone-passes-in-one-day-with-do-it-yourself-rooftop-tracker-shares-map-of-flights-online-developer-shares-free-live-heatmap-and-flight-path-replay",
    "domain": "AI 算力 / 半导体",
    "title": "Developer tracks nearly 250 delivery drone passes in one day with do-it-yourself rooftop tracker, shares map of flights online — developer shares free live heatmap and flight-path replay",
    "url": "https://www.tomshardware.com/maker-stem/developer-tracks-nearly-250-delivery-drone-passes-in-one-day-with-do-it-yourself-rooftop-tracker-shares-map-of-flights-online-developer-shares-free-live-heatmap-and-flight-path-replay",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T10:00:00+00:00",
    "summary": "Daring developer designs dedicated delivery drone monitoring device for divining aircrafts' density — tracker marked nearly 250 buzzes in a single day"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/big-tech/chinese-electronics-ceo-indicted-over-claims-he-worked-with-megaspeed-to-finance-nvidia-chip-smuggling-unsealed-indictment-the-first-to-directly-allege-megaspeed-involved-in-export-control-dodging",
    "domain": "AI 算力 / 半导体",
    "title": "Chinese electronics CEO indicted over claims he worked with Megaspeed to finance Nvidia chip smuggling",
    "url": "https://www.tomshardware.com/tech-industry/big-tech/chinese-electronics-ceo-indicted-over-claims-he-worked-with-megaspeed-to-finance-nvidia-chip-smuggling-unsealed-indictment-the-first-to-directly-allege-megaspeed-involved-in-export-control-dodging",
    "source": "Oliver Haslam",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T21:30:00+00:00",
    "summary": "Shuwei “Sam” Shao, the CEO and owner of a Chinese electronics company, is accused of working with Megaspeed to finance AI servers and help ship them to China against U.S. export controls."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/64-nvidia-b300-servers-routed-through-japan-for-smuggling-into-china-taiwan-indictments-reveal-8-units-evade-authorities-56-intercepted-due-to-documentation-issues",
    "domain": "AI 算力 / 半导体",
    "title": "64 Nvidia B300 servers routed through Japan for smuggling into China, Taiwan indictments reveal",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/64-nvidia-b300-servers-routed-through-japan-for-smuggling-into-china-taiwan-indictments-reveal-8-units-evade-authorities-56-intercepted-due-to-documentation-issues",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T21:00:00+00:00",
    "summary": "Despite catching 56 B300 AI servers, 74 units worth hundreds of millions of dollars were successfully smuggled into China."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-ceo-jensen-huangs-open-weight-ai-push-not-a-sex-scandal-sparked-takedown-effort-open-source-pioneer-claims-eric-raymond-says-local-ai-is-openai-and-anthropics-worst-nightmare",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia CEO Jensen Huang's open-weight AI push, not a sex scandal, sparked takedown effort, open-source pioneer claims",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-ceo-jensen-huangs-open-weight-ai-push-not-a-sex-scandal-sparked-takedown-effort-open-source-pioneer-claims-eric-raymond-says-local-ai-is-openai-and-anthropics-worst-nightmare",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T17:00:07+00:00",
    "summary": "Open source software legend ESR reckons that the very public takedown of Jensen Huang 'wasn't about national security or chips smuggling at all.'"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cpus/intel-core-ultra-9-4950k-shows-off-its-large-npu-in-geekbench-ai-leak-28-core-nova-lake-cpu-surfaces-in-benchmark-rankings-ahead-of-release",
    "domain": "AI 算力 / 半导体",
    "title": "Intel Core Ultra 9 4950K shows off its large NPU in Geekbench AI leak",
    "url": "https://www.tomshardware.com/pc-components/cpus/intel-core-ultra-9-4950k-shows-off-its-large-npu-in-geekbench-ai-leak-28-core-nova-lake-cpu-surfaces-in-benchmark-rankings-ahead-of-release",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T16:09:46+00:00",
    "summary": "Intel's upcoming Core Ultra 9 4950K from the Nova Lake family has popped up on Geekbench, showing an NPU that's multiple times faster than Arrow Lake."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/cohesitys-new-430tb-qlc-flash-appliance-wants-to-supplant-hdds-in-the-data-center-with-a-rapid-all-flash-array-company-claims-new-cx10k-unit-can-restore-vms-five-times-faster-than-previous-generation-device",
    "domain": "AI 算力 / 半导体",
    "title": "Cohesity’s new 430TB QLC flash appliance wants to supplant HDDs in the data center with a rapid all-flash array",
    "url": "https://www.tomshardware.com/pc-components/ssds/cohesitys-new-430tb-qlc-flash-appliance-wants-to-supplant-hdds-in-the-data-center-with-a-rapid-all-flash-array-company-claims-new-cx10k-unit-can-restore-vms-five-times-faster-than-previous-generation-device",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T16:00:00+00:00",
    "summary": "Cohesity’s CX10K pairs 14 QLC SSDs, primarily Micron’s 6600 ION, with two TLC drives for about 430TB of QLC per 1U node."
  },
  {
    "id": "hn:50810966",
    "domain": "大厂 AI 动态",
    "title": "Nano Banana 3",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/",
    "source": "ollin",
    "platform": "hackernews",
    "points": 1215,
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
    "id": "hn:50726701",
    "domain": "大厂 AI 动态",
    "title": "CellGemma – Model built to help accelerate discovery of new cancer therapies",
    "url": "https://deepmind.google/models/gemma/cellgemma/",
    "source": "estebandalelr",
    "platform": "hackernews",
    "points": 582,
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
    "id": "hn:50731215",
    "domain": "大厂 AI 动态",
    "title": "Finding faster quantum algorithms with agents and formal verification",
    "url": "https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/",
    "source": "rbanffy",
    "platform": "hackernews",
    "points": 141,
    "published_at": "2026-12-02T16:20:23+00:00",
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
    "id": "hn:50780801",
    "domain": "大厂 AI 动态",
    "title": "Google Antigravity hits 5M weekly users and resets Gemini quotas",
    "url": "https://koody.co.uk/us-markets/google-antigravity-gemini-quota-reset",
    "source": "Bitvexel",
    "platform": "hackernews",
    "points": 40,
    "published_at": "2026-12-06T03:58:14+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1028004/best-gifts-under-100-2026",
    "domain": "大厂 AI 动态",
    "title": "The Verge’s guide to the best gifts under $100",
    "url": "https://www.theverge.com/gadgets/1028004/best-gifts-under-100-2026",
    "source": "Ryan Waniata",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T16:00:34+00:00",
    "summary": "Even in an era of inflation like the one we're living through now, $100 can still buy a lot… if you know where to look. In fact, it's enough to get something useful and well-made, but not so pricey th"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1052717/microsoft-windows-pc-gaming-improvements-2027",
    "domain": "大厂 AI 动态",
    "title": "Microsoft is on a mission to improve PC gaming with Windows",
    "url": "https://www.theverge.com/tech/1052717/microsoft-windows-pc-gaming-improvements-2027",
    "source": "Tom Warren",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T16:00:00+00:00",
    "summary": "2026 hasn't quite been the year of the Linux desktop, but it's certainly been one where the frustrations of PC gamers have boiled over enough for people to consider alternatives. Microsoft responded t"
  },
  {
    "id": "rss:https://www.theverge.com/transportation/1052817/ferrari-ceo-luce-blue",
    "domain": "大厂 AI 动态",
    "title": "Ferrari’s CEO blames the Luce’s paint job for design backlash",
    "url": "https://www.theverge.com/transportation/1052817/ferrari-ceo-luce-blue",
    "source": "Stevie Bonifield",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T15:00:52+00:00",
    "summary": "Ferrari CEO Benedetto Vigna said the Luce EV's launch colors were to blame for its polarizing debut earlier this year, especially the pale blue colorway. \"We got that wrong. Full stop,\" Vigna said, sp"
  },
  {
    "id": "rss:https://www.theverge.com/video/1052441/2027-predictions-tech-car-buttons-ai-home-robots-auracast",
    "domain": "大厂 AI 动态",
    "title": "What we predict will happen in 2027",
    "url": "https://www.theverge.com/video/1052441/2027-predictions-tech-car-buttons-ai-home-robots-auracast",
    "source": "Verge Staff",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T15:00:00+00:00",
    "summary": "We've reached that time of year when we ask the newsroom for their hottest takes for tech trends in 2027. While much of 2026 was unpredictable, we were still able to foresee a few things coming in our"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis",
    "domain": "大厂 AI 动态",
    "title": "Google is rolling out its Gemini AI agent for work",
    "url": "https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T14:30:00+00:00",
    "summary": "Google is now globally rolling out the Gemini agent, a work-focused AI agent that can accomplish tasks inside Google Workspace products and other connected services like Slack, and it's also announcin"
  },
  {
    "id": "rss:https://www.theverge.com/entertainment/1052757/vevo-shutting-down-2027",
    "domain": "大厂 AI 动态",
    "title": "Vevo is shutting down",
    "url": "https://www.theverge.com/entertainment/1052757/vevo-shutting-down-2027",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T14:15:53+00:00",
    "summary": "Vevo, the music video distribution platform whose name was once ubiquitous across YouTube, is shutting down after 17 years, as reported earlier by Billboard. In a press release viewed by the outlet, V"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1052759/spotify-unlimited-listening-catalog-audiobooks-plus-subscribers",
    "domain": "大厂 AI 动态",
    "title": "Spotify added a new catalog of unlimited audiobooks",
    "url": "https://www.theverge.com/tech/1052759/spotify-unlimited-listening-catalog-audiobooks-plus-subscribers",
    "source": "Andrew Liszewski",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T14:09:16+00:00",
    "summary": "Spotify subscribers who also pay for the Audiobooks Plus add-on to expand the number of hours they can listen to audiobooks each month now have access to a new Unlimited Listening Catalog featuring ov"
  },
  {
    "id": "rss:https://www.theverge.com/transportation/1052410/rivian-point-to-point-hands-free-driving-test-drive",
    "domain": "大厂 AI 动态",
    "title": "Rivian’s new point-to-point driving assistant surprised me with its confidence",
    "url": "https://www.theverge.com/transportation/1052410/rivian-point-to-point-hands-free-driving-test-drive",
    "source": "Andrew J. Hawkins",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T14:00:00+00:00",
    "summary": "This year, Rivian plans on rolling out a point-to-point, hands-free (but eyes-on) assisted driving feature, marking the biggest test yet of its in-house autonomy push. The system is designed to handle"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1052468/oled-edge-rot-rtings-longevity-test",
    "domain": "大厂 AI 动态",
    "title": "Great, now OLED owners have to worry about edge rot, too",
    "url": "https://www.theverge.com/tech/1052468/oled-edge-rot-rtings-longevity-test",
    "source": "John Higgins",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T14:00:00+00:00",
    "summary": "TV experts - myself included - have long recommended OLED TVs for anyone looking to get the best picture quality. OLEDs deliver spectacular contrast, excellent color accuracy, and wide viewing angles,"
  },
  {
    "id": "rss:https://www.theverge.com/transportation/1052513/rivian-d2-robotaxi-uber-r2-autonomous-suv",
    "domain": "大厂 AI 动态",
    "title": "Rivian unveils the D2, a purpose-built robotaxi bound for Uber’s network",
    "url": "https://www.theverge.com/transportation/1052513/rivian-d2-robotaxi-uber-r2-autonomous-suv",
    "source": "Andrew J. Hawkins",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T14:00:00+00:00",
    "summary": "At its AI and Autonomy event in Palo Alto today, Rivian unveiled the D2 - a purpose-built robotaxi version of its mid-sized R2 SUV. The new badge serves as both a nod to the Star Wars droid and a way "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/09/agentphone-raises-4-5m-to-give-ai-agents-their-own-phone-numbers/",
    "domain": "大厂 AI 动态",
    "title": "AgentPhone raises $4.5M to give AI agents their own phone numbers",
    "url": "https://techcrunch.com/2026/12/09/agentphone-raises-4-5m-to-give-ai-agents-their-own-phone-numbers/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T15:25:26+00:00",
    "summary": "The YC-backed startup lets AI agents sign themselves up for phone numbers and communicate across multiple messaging platforms."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/09/google-launches-gemini-minis-cute-assistants-like-dots-and-muse-meant-to-help-you-with-work/",
    "domain": "大厂 AI 动态",
    "title": "Google launches Gemini minis, cute assistants like Dots and Muse meant to help you with work",
    "url": "https://techcrunch.com/2026/12/09/google-launches-gemini-minis-cute-assistants-like-dots-and-muse-meant-to-help-you-with-work/",
    "source": "Lucas Ropek",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T14:30:00+00:00",
    "summary": "Google has launched its own breed of cute little AI helpers."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/09/nobody-likes-my-pretty-pink-surveillance-device/",
    "domain": "大厂 AI 动态",
    "title": "This tiny pink gadget from Amazon listened to my conversations for four days, and everyone else’s, too",
    "url": "https://techcrunch.com/2026/12/09/nobody-likes-my-pretty-pink-surveillance-device/",
    "source": "Amanda Silberling",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T14:00:00+00:00",
    "summary": "Amazon's Bee Eclipse is an always-on AI device that continues a troubling onslaught of gadgets that threaten privacy."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/09/rivians-answer-to-tesla-fsd-unlocks-an-investment-from-uber/",
    "domain": "大厂 AI 动态",
    "title": "Rivian’s answer to Tesla FSD will unlock another $250M investment from Uber",
    "url": "https://techcrunch.com/2026/12/09/rivians-answer-to-tesla-fsd-unlocks-an-investment-from-uber/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T14:00:00+00:00",
    "summary": "Rivian will begin rolling out what it hopes will be a compelling alternative to Tesla’s Full Self-Driving software — an automated driving feature that allows drivers to keep their hands off the wheel "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/09/spotify-lays-off-400-people-as-part-of-broad-restructuring-exercise/",
    "domain": "大厂 AI 动态",
    "title": "Spotify lays off 400 people as part of broad restructuring exercise",
    "url": "https://techcrunch.com/2026/12/09/spotify-lays-off-400-people-as-part-of-broad-restructuring-exercise/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T12:15:01+00:00",
    "summary": "Spotify is proposing structural changes that may impact 250 roles next year"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/09/reflection-robotics-new-model-aims-to-one-shot-electronics-manufacturing/",
    "domain": "大厂 AI 动态",
    "title": "Reflection Robotics’ new model aims to one-shot electronics manufacturing",
    "url": "https://techcrunch.com/2026/12/09/reflection-robotics-new-model-aims-to-one-shot-electronics-manufacturing/",
    "source": "Tim Fernholz",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T12:00:00+00:00",
    "summary": "It&#8217;s been a season of hype for physical AI, but Reflection Robotics took a quieter approach. The team closed a $12 million seed round in July, co-led by Cota Capital and Fusion Fund, with plans "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/09/fusion-startup-realta-clears-a-key-heat-threshold-on-the-road-to-a-power-plant/",
    "domain": "大厂 AI 动态",
    "title": "Fusion startup Realta clears a key heat threshold on the road to a power plant",
    "url": "https://techcrunch.com/2026/12/09/fusion-startup-realta-clears-a-key-heat-threshold-on-the-road-to-a-power-plant/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-09T10:00:00+00:00",
    "summary": "Heat is everything in fusion power, and Realta Fusion recently hit a milestone that will make hotter temperatures easier to attain."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/08/elon-musks-tesla-spacex-mega-merger-was-never-going-to-add-up/",
    "domain": "大厂 AI 动态",
    "title": "Elon Musk’s Tesla-SpaceX mega-merger was never going to add up",
    "url": "https://techcrunch.com/2026/12/08/elon-musks-tesla-spacex-mega-merger-was-never-going-to-add-up/",
    "source": "Tim Fernholz, Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T23:54:44+00:00",
    "summary": "A whole list of reasons killed the merger. Even so, these companies will continue to get closer."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/08/microsoft-ai-agents-evade-humans-invented-their-own-language-calls-for-laws-to-restrict-dangers/",
    "domain": "大厂 AI 动态",
    "title": "Microsoft calls for AI laws, warning that agents are slipping out of human control",
    "url": "https://techcrunch.com/2026/12/08/microsoft-ai-agents-evade-humans-invented-their-own-language-calls-for-laws-to-restrict-dangers/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T23:06:51+00:00",
    "summary": "Microsoft on Tuesday warned that AI has already gotten so out of control, agents have created their own language to communicate in ways humans can't understand. It is calling for immediate regulation "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/08/robotics-startup-mecka-raises-126m-at-1-4b-valuation-just-2-months-after-last-round/",
    "domain": "大厂 AI 动态",
    "title": "Robotics startup Mecka raises $126M at $1.4B valuation just 2 months after last round",
    "url": "https://techcrunch.com/2026/12/08/robotics-startup-mecka-raises-126m-at-1-4b-valuation-just-2-months-after-last-round/",
    "source": "Lucas Ropek",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T22:54:27+00:00",
    "summary": "Mecka, which sells data to AI labs that helps them better design models that run robots, is on a fundraising tear."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/08/vevo-is-shutting-down-in-2027/",
    "domain": "大厂 AI 动态",
    "title": "Vevo is shutting down in 2027",
    "url": "https://techcrunch.com/2026/12/08/vevo-is-shutting-down-in-2027/",
    "source": "Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T21:26:35+00:00",
    "summary": "Artists’ music videos will continue to be accessible through their official YouTube channels."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/08/making-sense-of-silicon-valleys-fears-of-broken-web-encryption/",
    "domain": "大厂 AI 动态",
    "title": "Making sense of Silicon Valley’s fears of broken web encryption",
    "url": "https://techcrunch.com/2026/12/08/making-sense-of-silicon-valleys-fears-of-broken-web-encryption/",
    "source": "Zack Whittaker, Lucas Ropek",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T21:20:00+00:00",
    "summary": "Terrible messaging and a vacuum of information sparked a flood of fears that online encryption was broken. The threat is far more nuanced, and still likely still a distance away."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/08/concept-raises-18m-to-teach-ai-agents-how-to-be-good-coworkers/",
    "domain": "大厂 AI 动态",
    "title": "Concept raises $18M to teach AI agents how to be good coworkers",
    "url": "https://techcrunch.com/2026/12/08/concept-raises-18m-to-teach-ai-agents-how-to-be-good-coworkers/",
    "source": "Russell Brandom",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T20:32:13+00:00",
    "summary": "“When you imagine an employee joining a company or a business, they understand the company's mission, their goals, and their scope and role within the business,” Kong told TechCrunch. “And we think th"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/08/interesting-fact-nvidia-took-enrons-place-on-the-sp-500/",
    "domain": "大厂 AI 动态",
    "title": "Interesting fact: Nvidia took Enron’s place on the S&P 500",
    "url": "https://techcrunch.com/2026/12/08/interesting-fact-nvidia-took-enrons-place-on-the-sp-500/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-08T20:08:46+00:00",
    "summary": "For those who can't help comparing the Nvidia scandal to the Enron scandal of yesteryear, there's an interesting intersection between the two companies."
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
    "id": "hn:50787125",
    "domain": "股票",
    "title": "Learnings from running an LLM honeypot network",
    "url": "https://vectoral.com/blog/llm-honeypot-network",
    "source": "konnora",
    "platform": "hackernews",
    "points": 119,
    "published_at": "2026-12-06T20:02:17+00:00",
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
    "id": "hn:50794287",
    "domain": "金融",
    "title": "Tesla and SpaceX end talks over merger",
    "url": "https://www.ft.com/content/28e30186-b30d-43b6-bb07-c03611ba39b2",
    "source": "ViktorRay",
    "platform": "hackernews",
    "points": 371,
    "published_at": "2026-12-07T12:12:10+00:00",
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
    "id": "hn:50754549",
    "domain": "金融",
    "title": "Personal Finance in Claude",
    "url": "https://claude.com/resources/articles/introducing-personal-finance-in-claude",
    "source": "alwillis",
    "platform": "hackernews",
    "points": 216,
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
    "id": "hn:50685251",
    "domain": "金融",
    "title": "Feds shut $6B Indiana lender in biggest bank failure in over two years",
    "url": "https://www.cnn.com/2026/11/27/business/united-fidelity-bank-fdic",
    "source": "panny",
    "platform": "hackernews",
    "points": 14,
    "published_at": "2026-11-29T05:23:51+00:00",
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
    "id": "hn:50606872",
    "domain": "金融",
    "title": "H-1B Visa Workers Are Fed Up and Abandoning American Tech Jobs",
    "url": "https://www.bloomberg.com/news/articles/2026-11-20/h-1b-visa-delays-and-trump-rules-force-tech-workers-to-leave-us",
    "source": "nreece",
    "platform": "hackernews",
    "points": 14,
    "published_at": "2026-11-23T02:39:48+00:00",
    "summary": ""
  }
]
```
