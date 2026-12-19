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

- 今日日期：`2026-12-19`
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
  "date": "2026-12-19",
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
    "points": 2229261,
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
    "points": 1767267,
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
    "points": 1558728,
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
    "points": 1554392,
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
    "points": 1355322,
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
    "points": 778427,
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
    "points": 599658,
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
    "points": 536387,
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
    "points": 517088,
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
    "points": 512362,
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
    "points": 477988,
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
    "points": 441952,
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
    "points": 399414,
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
    "points": 360110,
    "published_at": "2025-07-30T02:00:00+00:00",
    "summary": "【课程简介】从概念到安装，再到Claude Code的具体使用，开发效率原地起飞！"
  },
  {
    "id": "bvid:BV1468g6DEWs",
    "domain": "AI",
    "title": "【全100集】(允许白嫖) 2026最全最细的AI教程零基础入门到精通，一周带你小白变大神！全程干货无废话！存下吧，少走99%的弯路！",
    "url": "http://www.bilibili.com/video/av117115386404821",
    "source": "AI产品经理入门教程-",
    "platform": "bilibili",
    "points": 353987,
    "published_at": "2026-08-18T13:11:45+00:00",
    "summary": "【2026最新版AI教程零基础入门到精通｜配套学习路线+工具包+实战项目，看置顶评论自取】\n 本套教程专为零基础设计，从AI是什么到独立用AI解决实际问题，手把手带你系统走完从入门到精通的完整路径。 ✅ AI认知入门：什么是AI/大模型、它们能做什么不能做什么、别被营销话术忽悠\n✅ 核心技能掌握：提示词工程、多轮对话技巧、让AI稳定输出的方法论\n✅ 进阶能力突破：AI工作流搭建、智能体开发、多工具"
  },
  {
    "id": "bvid:BV1uronYREWR",
    "domain": "AI",
    "title": "MCP终极指南 - 从原理到实战，带你深入掌握MCP（基础篇）",
    "url": "http://www.bilibili.com/video/av114339210073708",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 345875,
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
    "points": 319937,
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
    "points": 301242,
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
    "points": 253574,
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
    "points": 228105,
    "published_at": "2026-04-13T09:00:00+00:00",
    "summary": "opencodeopencode使用全攻略opencode教程opencode和claudecodeopencode使用技巧opencode实战opencode coworkopencode安装opencode开发opencode使用教程opencode教程opencode安装教程opencode使用全攻略opencode和claudecodeopencode skillsopencode插件op"
  },
  {
    "id": "bvid:BV1TsUgz2ER4",
    "domain": "AI",
    "title": "【合订本】xQc最癫狂的Vibe Coding名场面合集",
    "url": "http://www.bilibili.com/video/av117791994680699",
    "source": "沄昼",
    "platform": "bilibili",
    "points": 214858,
    "published_at": "2026-12-15T19:48:02+00:00",
    "summary": "原视频链接：https://youtu.be/cDvkGrQkSs4?si=tkUQ_cIREocatfAe\n个人渣翻，xqcL\n点点关注秋梨膏"
  },
  {
    "id": "bvid:BV13R5EzbE6E",
    "domain": "AI",
    "title": "火遍全网的MCP是什么？怎么用？如何自己开发一个MCP服务？一个视频带你入门！",
    "url": "http://www.bilibili.com/video/av114358956854079",
    "source": "玄离199",
    "platform": "bilibili",
    "points": 189280,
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
    "points": 184400,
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
    "points": 168192,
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
    "points": 162935,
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
    "points": 152118,
    "published_at": "2025-02-27T03:19:03+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1VL3F6pE9K",
    "domain": "AI",
    "title": "0基础入门智能体agent测试：AI测试基础+AI智能体(Agent)测试从零入门全攻略，2026最新版！",
    "url": "http://www.bilibili.com/video/av116991151113881",
    "source": "黑马测试",
    "platform": "bilibili",
    "points": 140980,
    "published_at": "2026-07-27T09:19:37+00:00",
    "summary": "还在卷传统软件测试？2026年必学的AI智能体(Agent)测试来了！本期视频专为0基础小白打造，从软件测试基础讲起...若要本视频配套资源笔记可加up主企微（请看置顶留言最后一句话）。"
  },
  {
    "id": "bvid:BV1dpdZYBE9q",
    "domain": "AI",
    "title": "零代码让AI秒接海量MCP工具！最适合小白的MCP集合平台",
    "url": "http://www.bilibili.com/video/av114340703243255",
    "source": "AI研究室-帆哥",
    "platform": "bilibili",
    "points": 103601,
    "published_at": "2025-04-15T11:00:00+00:00",
    "summary": "最近MCP太火了，阿里直接跟进把MCP整合到百炼平台里面了，做了一个MCP的“应用商店”。\n之前不管是在cursor还是Claude上还是需要配置一下MCP服务器，现在在百炼上就可以直接无脑添加MCP工具，非常方便。\n而且因为在平台上一体化，和大模型可以打包配置，让后端的运维部署变得更轻松。\n这个视频教你怎么用阿里云百炼的MCP工具创建一个agent应用。"
  },
  {
    "id": "bvid:BV1QuZAY2EW1",
    "domain": "AI",
    "title": "10 分钟！零基础彻底学会 Cursor AI 编程 | Cursor AI 编程｜Cursor 进阶技巧 | Cursor 开发小程序 | 小白 AI 编程",
    "url": "http://www.bilibili.com/video/av114246079809849",
    "source": "Geek4Fun",
    "platform": "bilibili",
    "points": 94540,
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
    "points": 91661,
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
    "points": 72189,
    "published_at": "2026-11-27T06:07:05+00:00",
    "summary": "Claude Code保姆级教程，如何在国内稳定使用Claude Code，一次性讲透网络IP、注册、充值方式、零基础小白入门必看！少走99%的弯路！"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 61208,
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
    "points": 58458,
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
    "points": 51312,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV1aJgN6cEiv",
    "domain": "AI",
    "title": "【全748集】B站最全最细的JAVA转Agent开发全套教程，Java工程师从零搭建生产级Agent，学完即可就业！看完这一套Agent教程就够了！",
    "url": "http://www.bilibili.com/video/av117092804201279",
    "source": "AI大模型-开发",
    "platform": "bilibili",
    "points": 51180,
    "published_at": "2026-08-14T13:30:28+00:00",
    "summary": "陆陆续续整理了超多压箱底的大模型学习资源，希望能帮大家少走弯路！ 不管是AI赋能还是职业转型，都祝各位顺顺利利，一路升级✨\n看在 UP 爆肝整理的份上，求求一键三连 + 关注呀🙏\n1🗺️ 大模型入门学习路线图（附全套学习资源）\n2 📚 大模型方向必读书籍 PDF 版\n3📝 大模型面试真题合集\n4💻 大模型优质项目源码\n5🎯 超详细海量 LLM 实战项目\n6🔧 Langchain / RAG / A"
  },
  {
    "id": "bvid:BV1hmb26ZEws",
    "domain": "AI",
    "title": "DeepSeek Harness 实测  Claude Code 对比后，梁神我错了 差距比我想的大",
    "url": "http://www.bilibili.com/video/av117100337236191",
    "source": "程序员晓刘",
    "platform": "bilibili",
    "points": 50346,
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
    "points": 48117,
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
    "points": 44945,
    "published_at": "2025-03-13T15:31:17+00:00",
    "summary": "自动3D建模这个例子，是不是让大家一下子就看懂MCP的用途了。\n.\n后面会实测更多Cursor+MCP的更多玩法，欢迎继续围观\n.\n欢迎加入我的知识星球，有问必答：https://t.zsxq.com/fD4Fb\n.\nblender mcp项目：https://github.com/ahujasid/blender-mcp/tree/main"
  },
  {
    "id": "bvid:BV1LZkCzrEJ8",
    "domain": "AI",
    "title": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av117722285409308",
    "source": "AIAgent开发",
    "platform": "bilibili",
    "points": 44783,
    "published_at": "2026-12-03T12:08:33+00:00",
    "summary": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！！"
  },
  {
    "id": "bvid:BV1XiD5BQEAj",
    "domain": "AI",
    "title": "Claude Code 接入微信、一行命令把Claude Code装进微信、保姆级教程、微信支持Claude Code（cc-connect）远程开发",
    "url": "http://www.bilibili.com/video/av116350093694897",
    "source": "下班学AI",
    "platform": "bilibili",
    "points": 41976,
    "published_at": "2026-04-05T04:02:16+00:00",
    "summary": "【别再看电脑了！】一行命令，让Claude Code实现远程调用🔥\n还在守着电脑终端敲Prompt？太Low了！今天手把手教你用 cc-connect 把Claude Code接入即时通讯工具，实现远程开发。\n👉 本期视频你将学到：\n1️⃣ 一行命令极速部署，无需复杂后端\n2️⃣ 手机端直接操控：发语音、发文字，AI帮你写代码、修Bug\n3️⃣ 远程开发实战：躺在沙发上用手机调优项目\n从此手机就是"
  },
  {
    "id": "bvid:BV1k6krzVEJU",
    "domain": "AI",
    "title": "【B站强推】最全Claude防封号指南！2026最新，环境配置、账号注册、订阅会员保姆级教程，全程讲透从装到用的整套流程，建议收藏慢慢看！让你少走99%弯路！",
    "url": "http://www.bilibili.com/video/av117721312534050",
    "source": "程序员阿粟",
    "platform": "bilibili",
    "points": 41706,
    "published_at": "2026-12-03T08:00:16+00:00",
    "summary": "【B站强推】最全Claude防封号指南！2026最新，环境配置、账号注册、订阅会员保姆级教程，全程讲透从装到用的整套流程，建议收藏慢慢看！让你少走99%弯路！！"
  },
  {
    "id": "bvid:BV1EReW6pEfv",
    "domain": "AI",
    "title": "14K Star Claude Code 开源桌面端，5个AI自己分工干活了！",
    "url": "http://www.bilibili.com/video/av117276346946735",
    "source": "程序员阿江-Relakkes",
    "platform": "bilibili",
    "points": 33084,
    "published_at": "2026-09-16T03:30:00+00:00",
    "summary": "上一期让 cc-haha 自动操作电脑，这一期，我让 5 个 AI Agent 一起做开发。\n\n用的还是我一直在维护的开源 Claude Code 桌面端：cc-haha。这次重点演示 Agent Teams：我给出一个开发需求，队长拆任务，前端、后端、测试和 Code Review 分工推进。成员做完手上的工作，还能继续领取可执行的任务，直接给队友发消息。\n\n这期用一个真实任务，从组队、共享任务"
  },
  {
    "id": "bvid:BV1wMsF6NEX9",
    "domain": "AI",
    "title": "【吴恩达】全159集（完整版）耗时一个月整理的Vibe Coding课程，从入门到进阶，详细讲解，通俗易懂，适合所有零基础新人小白学习，学完即可就业！！！",
    "url": "http://www.bilibili.com/video/av117624105147913",
    "source": "吴恩达Agentic",
    "platform": "bilibili",
    "points": 32986,
    "published_at": "2026-11-16T03:57:37+00:00",
    "summary": "视频来源：DeepLearning.AI\n本课程我们将学习到：\n解决 AI 写代码无规范、项目混乱、新旧代码无法兼容、迭代失控等痛点，完整演示一套标准化 AI 软件开发流水线：从环境初始化、项目章程、功能规范编写，到 AI 自动编码、自动化校验、多轮需求迭代、MVP 交付，最后讲解遗留项目改造、自定义工作流、可替换编码 Agent 底层设计，全程带完整项目实操。"
  },
  {
    "id": "bvid:BV198mZz9Emb",
    "domain": "AI",
    "title": "我做了个能玩的 AI 编程自学网，傻子可懂！",
    "url": "http://www.bilibili.com/video/av117801893236883",
    "source": "程序员鱼皮",
    "platform": "bilibili",
    "points": 30220,
    "published_at": "2026-12-17T13:37:44+00:00",
    "summary": "我做了个免费的 AI 编程互动教程，零基础免登录就能玩！覆盖 Vibe Coding、提示词、Token 缓存、MCP、Skills、Agent 等 70 多个核心概念与实操工坊，带你边玩边学、少踩坑多省钱~\nVibe Coding 教程指路：vibefather.ai\n编程学习教程+实战项目+简历模板：codefather.cn\n免费 AI 编程教程：github.com/liyupi/ai-g"
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30080,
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
    "points": 29112,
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
    "points": 29039,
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
    "points": 28504,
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
    "points": 28289,
    "published_at": "2026-05-15T18:01:19+00:00",
    "summary": "10分钟完成Ubuntu安装Claude Code并免费使用DeepSeekV4模型\n代金券领取链接：https://cloud.siliconflow.cn/i/hkV35uvp\nnodejs下载链接：Node.js — Download Node.js®\ncc-switch下载链接：github.com/farion1231/cc-switch/releases\n安装包和笔记下载链接：http"
  },
  {
    "id": "bvid:BV15epZ61E7F",
    "domain": "AI",
    "title": "我为什么强烈推荐Cursor的Pro套餐，Grok Bot真的太好用了！",
    "url": "http://www.bilibili.com/video/av117428784862489",
    "source": "AI摸鱼的梁师傅",
    "platform": "bilibili",
    "points": 26920,
    "published_at": "2026-10-12T16:06:10+00:00",
    "summary": "这期讲清楚三件事：为什么选 Cursor（官网软件直连、支付宝付款）；Pro 的两个模型池子怎么分（Grok/Composer 一池，Claude/GPT 共享一池）；附赠的 Grok Bot 怎么用——它有自己的云端电脑，合上 Mac 也在替你干活：定时简报、盯 PR、管邮件日历，还能多 Bot 协作。\n00:00 封号焦虑，和订套餐的理由 00:35 为什么是 Cursor：直连 + 支付宝 "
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
    "id": "hn:50912915",
    "domain": "AI 算力 / 半导体",
    "title": "Jensen Huang Admitted Sex With More Foreign Women, Prompting Concerns",
    "url": "https://www.nytimes.com/2026/12/15/us/politics/nvidia-chief-affairs-testimony.html",
    "source": "jbegley",
    "platform": "hackernews",
    "points": 129,
    "published_at": "2026-12-16T00:22:37+00:00",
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
    "id": "hn:50952722",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia's Smooth Profit Margins Deserve More Scrutiny",
    "url": "https://www.wsj.com/finance/investing/nvidias-smooth-profit-margins-deserve-more-scrutiny-3e3d8138",
    "source": "JumpCrisscross",
    "platform": "hackernews",
    "points": 55,
    "published_at": "2026-12-18T15:26:17+00:00",
    "summary": ""
  },
  {
    "id": "hn:50957659",
    "domain": "AI 算力 / 半导体",
    "title": "The Issue with Nvidia No One Is Talking About",
    "url": "https://www.meidasplus.com/p/the-issue-with-nvidia-no-one-is-talking",
    "source": "mooreds",
    "platform": "hackernews",
    "points": 48,
    "published_at": "2026-12-18T21:36:10+00:00",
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
    "id": "hn:50938564",
    "domain": "AI 算力 / 半导体",
    "title": "TSMC confirms new $22.6B fab in Texas for 2nm",
    "url": "https://www.reuters.com/world/asia-pacific/tsmc-confirms-new-226-billion-factory-texas-2026-12-16/",
    "source": "alephnerd",
    "platform": "hackernews",
    "points": 21,
    "published_at": "2026-12-17T16:47:16+00:00",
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
    "id": "rss:https://www.eetimes.com/the-hidden-cost-of-idle-qubits/",
    "domain": "AI 算力 / 半导体",
    "title": "The Hidden Cost of Idle Qubits",
    "url": "https://www.eetimes.com/the-hidden-cost-of-idle-qubits/",
    "source": "Izhar Medalsy",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T16:44:45+00:00",
    "summary": "Idle qubit errors and slow measurement can erase gate-fidelity gains; design quantum hardware around full error-correction cycles. The post The Hidden Cost of Idle Qubits appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/ibm-ionq-make-the-case-for-enterprise-quantum-computing/",
    "domain": "AI 算力 / 半导体",
    "title": "IBM, IonQ Make the Case for Enterprise Quantum Computing",
    "url": "https://www.eetimes.com/ibm-ionq-make-the-case-for-enterprise-quantum-computing/",
    "source": "Pablo Valerio",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T08:45:00+00:00",
    "summary": "Quantum systems are starting to go from labs to the enterprise, and that's when CIOs start to care. The post IBM, IonQ Make the Case for Enterprise Quantum Computing appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/stmicro-hopes-its-manufacturing-expertise-will-unlock-optical-connectivity-for-ai/",
    "domain": "AI 算力 / 半导体",
    "title": "STMicro Hopes Its Manufacturing Expertise Will Unlock Optical Connectivity for AI",
    "url": "https://www.eetimes.com/stmicro-hopes-its-manufacturing-expertise-will-unlock-optical-connectivity-for-ai/",
    "source": "Pat Brans",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T19:10:12+00:00",
    "summary": "Acquiring Almae's laser capabilities, STMicroelectronics aims to scale InP production to meet growing demand from hyperscalers, starting with AWS. The post STMicro Hopes Its Manufacturing Expertise Wi"
  },
  {
    "id": "rss:https://www.eetimes.com/nordic-plugs-into-edge-ai-silent-revolution/",
    "domain": "AI 算力 / 半导体",
    "title": "Nordic Plugs Into Edge AI’s Silent Revolution",
    "url": "https://www.eetimes.com/nordic-plugs-into-edge-ai-silent-revolution/",
    "source": "Sally Ward-Foxton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T15:30:09+00:00",
    "summary": "Nordic CEO said that edge AI will come to every device. The wireless MCU company is adding NPU capabilities to all its product lines. The post Nordic Plugs Into Edge AI’s Silent Revolution appeared fi"
  },
  {
    "id": "rss:https://www.eetimes.com/de-risk-electronics-design-with-material-characterization/",
    "domain": "AI 算力 / 半导体",
    "title": "De-Risk Electronics Design with Material Characterization",
    "url": "https://www.eetimes.com/de-risk-electronics-design-with-material-characterization/",
    "source": "Waters Materials Sciences",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T15:00:00+00:00",
    "summary": "Precise Validation for Your Electronics Design. Discover how material characterization can inform decision-making for more reliable electronics, from PSAs and TIMs to materials used in flexible circui"
  },
  {
    "id": "rss:https://www.eetimes.com/trust-makes-ai-acceleration-possible-in-semiconductor-engineering/",
    "domain": "AI 算力 / 半导体",
    "title": "Trust Makes AI Acceleration Possible in Semiconductor Engineering",
    "url": "https://www.eetimes.com/trust-makes-ai-acceleration-possible-in-semiconductor-engineering/",
    "source": "Juan Rey, Jim Shiely",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T14:15:00+00:00",
    "summary": "Read how Calibre uses AI to accelerate semiconductor verification and manufacturing while maintaining the accuracy and reliability engineers trust. The post Trust Makes AI Acceleration Possible in Sem"
  },
  {
    "id": "rss:https://www.eetimes.com/biwin-to-show-ai-memory-and-high-density-storage-at-ces-2027/",
    "domain": "AI 算力 / 半导体",
    "title": "BIWIN to Show AI Memory and High-Density Storage at CES 2027",
    "url": "https://www.eetimes.com/biwin-to-show-ai-memory-and-high-density-storage-at-ces-2027/",
    "source": "BIWIN STORAGE TECHNOLOGY CO., LTD.",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T14:00:00+00:00",
    "summary": "Enabling the Next Wave of AI Computing: BIWIN Brings High-Bandwidth Memory and High-Density Storage to CES 2027 BIWIN, a leading provider of memory and storage solutions, will showcase its latest tech"
  },
  {
    "id": "rss:https://www.eetimes.com/asi-powering-implantable-medical-devices-with-ultra-low-power-asics/",
    "domain": "AI 算力 / 半导体",
    "title": "ASI Powering Implantable Medical Devices with Ultra-low-power ASICs",
    "url": "https://www.eetimes.com/asi-powering-implantable-medical-devices-with-ultra-low-power-asics/",
    "source": "Stephen Las Marias",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T14:00:00+00:00",
    "summary": "ASI develops ultra-low-power mixed-signal ASICs for implantable devices that must operate reliably for decades. The post ASI Powering Implantable Medical Devices with Ultra-low-power ASICs appeared fi"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpu-drivers/15-year-old-amd-gpus-get-a-vulkan-update-thanks-to-a-lone-valve-developer-select-radeon-hd-7000-and-rx-200-gpus-make-better-use-of-limited-vram-and-get-a-cache-sync-bug-fix",
    "domain": "AI 算力 / 半导体",
    "title": "15-year-old AMD GPUs get a Vulkan update thanks to a lone Valve developer",
    "url": "https://www.tomshardware.com/pc-components/gpu-drivers/15-year-old-amd-gpus-get-a-vulkan-update-thanks-to-a-lone-valve-developer-select-radeon-hd-7000-and-rx-200-gpus-make-better-use-of-limited-vram-and-get-a-cache-sync-bug-fix",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T21:30:00+00:00",
    "summary": "A Valve developer working on AMD drivers has released an update allowing old, low-VRAM GPUs to make better use of their limited resources."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/micron-hits-an-eye-watering-86-7-percent-gross-margin-after-a-621-percent-jump-driven-by-increased-memory-pricing-company-is-already-sold-out-for-2027-and-half-of-2028",
    "domain": "AI 算力 / 半导体",
    "title": "Micron hits an eye-watering 86.7% gross margin after a 621% jump driven by increased memory pricing",
    "url": "https://www.tomshardware.com/pc-components/dram/micron-hits-an-eye-watering-86-7-percent-gross-margin-after-a-621-percent-jump-driven-by-increased-memory-pricing-company-is-already-sold-out-for-2027-and-half-of-2028",
    "source": "Joel Loynds",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T21:00:00+00:00",
    "summary": "Micron has announced its financial results, seeing revenue jump by 366 percent, but it doesn't sound like it's good news for AI buyers."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/nintendo/nintendo-patent-filing-details-ai-trick-for-shrinking-game-files-without-losing-quality-tech-aims-to-skirt-cartridge-storage-and-cut-loading-times",
    "domain": "AI 算力 / 半导体",
    "title": "Nintendo patent filing details AI trick for shrinking game files without losing quality",
    "url": "https://www.tomshardware.com/video-games/nintendo/nintendo-patent-filing-details-ai-trick-for-shrinking-game-files-without-losing-quality-tech-aims-to-skirt-cartridge-storage-and-cut-loading-times",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T20:30:00+00:00",
    "summary": "Nintendo patent application US 2026/0406103 describes an AI-powered lossless compression method that can be applied to shrink future game downloads."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/big-tech/nvidia-reinstated-jensen-huang-because-it-was-worried-about-the-companys-future-a-letter-to-congress-shows-it-had-no-other-replacement",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia's board tells Congress it spoke with Trump admin a day after Jensen Huang resigned",
    "url": "https://www.tomshardware.com/tech-industry/big-tech/nvidia-reinstated-jensen-huang-because-it-was-worried-about-the-companys-future-a-letter-to-congress-shows-it-had-no-other-replacement",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T20:02:02+00:00",
    "summary": "Nvidia board members started talking to the Trump administration the day after Jensen Huang resigned as CEO and had no obvious replacement in mind."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/superconductors/for-the-first-time-in-7-years-research-teams-unlock-new-superconductivity-record-exotic-material-shows-onset-of-superconductivity-at-temps-exceeding-26-6-degrees-fahrenheit",
    "domain": "AI 算力 / 半导体",
    "title": "For the first time in 7 years, research teams unlock new superconductivity record",
    "url": "https://www.tomshardware.com/tech-industry/superconductors/for-the-first-time-in-7-years-research-teams-unlock-new-superconductivity-record-exotic-material-shows-onset-of-superconductivity-at-temps-exceeding-26-6-degrees-fahrenheit",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T17:45:00+00:00",
    "summary": "Three research groups from China and Germany achieved the onset of superconductivity at around 26.6 deg F, but required a pressure of 2 million ATM."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/playstation/ps5-goes-through-intense-cigarette-smoking-torture-tests-playstation-portal-shaken-in-bags-of-flour-sony-shares-qa-process-in-response-to-console-overheating-concerns-but-still-doesnt-address-gta-6-overheating-complaints",
    "domain": "AI 算力 / 半导体",
    "title": "PS5 goes through intense cigarette smoking torture tests, PlayStation Portal shaken in bags of flour",
    "url": "https://www.tomshardware.com/video-games/playstation/ps5-goes-through-intense-cigarette-smoking-torture-tests-playstation-portal-shaken-in-bags-of-flour-sony-shares-qa-process-in-response-to-console-overheating-concerns-but-still-doesnt-address-gta-6-overheating-complaints",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T17:16:44+00:00",
    "summary": "After gamers complained about console overheating, Sony revealed some of its most interesting quality and reliability tests, including a cigarette smoking test, a dust test, intense vibration testing,"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cpus/amds-22-core-medusa-point-apu-surfaces-with-radeon-960m-graphics-zen-6-engineering-sample-beats-last-gen-ryzen-ai-400-by-30-percent-in-published-multi-core-geekbench-result",
    "domain": "AI 算力 / 半导体",
    "title": "AMD’s 22-core ‘Medusa Point’ APU surfaces with Radeon 960M graphics",
    "url": "https://www.tomshardware.com/pc-components/cpus/amds-22-core-medusa-point-apu-surfaces-with-radeon-960m-graphics-zen-6-engineering-sample-beats-last-gen-ryzen-ai-400-by-30-percent-in-published-multi-core-geekbench-result",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T16:45:00+00:00",
    "summary": "AMD's next-generation mobile processor could combine a 10-core Zen 6 APU with a 12-core chiplet, while retaining RDNA 3.5 integrated graphics."
  },
  {
    "id": "rss:https://www.tomshardware.com/networking/routers/tp-link-systems-changes-name-to-arqorem-in-desperate-effort-to-skirt-us-router-ban-parent-company-cites-confusion-over-chinese-ties-for-rebrand",
    "domain": "AI 算力 / 半导体",
    "title": "TP-Link Systems changes name to Arqorem in desperate effort to skirt US router ban",
    "url": "https://www.tomshardware.com/networking/routers/tp-link-systems-changes-name-to-arqorem-in-desperate-effort-to-skirt-us-router-ban-parent-company-cites-confusion-over-chinese-ties-for-rebrand",
    "source": "Brandon Hill",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T16:30:00+00:00",
    "summary": "TP-Link Systems gets a rebrand to Arqorem in the latest effort to appease US regulators"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/nvidias-rtx-3070-ti-is-officially-back-from-the-dead-in-a-limited-run-and-it-costs-more-than-the-rtx-5060",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia's RTX 3070 Ti is officially back from the dead in a limited run",
    "url": "https://www.tomshardware.com/pc-components/gpus/nvidias-rtx-3070-ti-is-officially-back-from-the-dead-in-a-limited-run-and-it-costs-more-than-the-rtx-5060",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T16:20:00+00:00",
    "summary": "Gainward started selling a \"new\" RTX 3070 Ti in China, confirming previous rumors."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/texas-researchers-show-closed-loop-ai-data-center-cooling-reduces-water-consumption-to-nearly-zero-with-digital-3d-model-off-site-usage-still-offsets-much-of-the-benefit-of-the-cooling-system",
    "domain": "AI 算力 / 半导体",
    "title": "Texas researchers show closed-loop AI data center cooling reduces water consumption to nearly zero with digital 3D model",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/texas-researchers-show-closed-loop-ai-data-center-cooling-reduces-water-consumption-to-nearly-zero-with-digital-3d-model-off-site-usage-still-offsets-much-of-the-benefit-of-the-cooling-system",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T16:00:00+00:00",
    "summary": "Closed-loop chip cooling could reduce on-site data center water consumption to near-zero, but it doesn't address off-site water usage, which constitutes the bulk of critics' concerns. Power plants and"
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/mini-pcs/strix-halo-and-gorgon-halo-are-still-scoring-new-design-wins-but-extra-ram-cant-fix-amds-compute-gap-nvidias-gb10-and-apple-silicon-squeeze-amds-uma-socs-on-performance-despite-early-start",
    "domain": "AI 算力 / 半导体",
    "title": "Strix Halo and Gorgon Halo are still scoring new design wins, but extra RAM can’t fix AMD’s compute gap",
    "url": "https://www.tomshardware.com/desktops/mini-pcs/strix-halo-and-gorgon-halo-are-still-scoring-new-design-wins-but-extra-ram-cant-fix-amds-compute-gap-nvidias-gb10-and-apple-silicon-squeeze-amds-uma-socs-on-performance-despite-early-start",
    "source": "Jeffrey Kampman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T15:15:59+00:00",
    "summary": "Strix Halo’s widespread availability hasn’t translated to dominance among local AI trailblazers. The ongoing problem for AMD’s local AI ambitions isn't the adoption of its hardware. The problem runs d"
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/handheld-gaming/acer-predator-atlas-8-review-the-best-priced-arc-g3-extreme-handheld-yet-but-still-pricey",
    "domain": "AI 算力 / 半导体",
    "title": "Acer Predator Atlas 8 Review: The best-priced Arc G3 Extreme handheld yet, but still pricey",
    "url": "https://www.tomshardware.com/video-games/handheld-gaming/acer-predator-atlas-8-review-the-best-priced-arc-g3-extreme-handheld-yet-but-still-pricey",
    "source": "Charles Jefferies",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T15:00:00+00:00",
    "summary": "The Acer Predator Atlas 8 matches the MSI Claw 8 EX AI+ with Intel's Arc G3 Extreme at 1200p and costs $350 less at $1,449.99."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-will-charge-usd5-per-gpu-hour-to-rent-ai-servers-to-its-customers-instead-of-selling-them-to-curb-smuggling-to-china-cloud-providers-will-get-a-cut-of-usd3-per-hour-and-profit-sharing-above-usd8-but-nvidia-reportedly-retains-hardware-ownership",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia will charge $5 per GPU-hour to rent AI servers to its customers instead of selling them to curb smuggling to China",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-will-charge-usd5-per-gpu-hour-to-rent-ai-servers-to-its-customers-instead-of-selling-them-to-curb-smuggling-to-china-cloud-providers-will-get-a-cut-of-usd3-per-hour-and-profit-sharing-above-usd8-but-nvidia-reportedly-retains-hardware-ownership",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T13:52:28+00:00",
    "summary": "Nvidia is seeking to lend servers to data center providers instead of selling them to adopt a new business model and lower the risk of hardware smuggling to China."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/chinas-huawei-asks-customers-to-bring-their-own-hbm-memory-as-nvidia-pauses-shipments-targets-2-million-ai-chip-deliveries-but-chinas-homegrown-hbm3e-production-only-enough-for-800-000",
    "domain": "AI 算力 / 半导体",
    "title": "China's Huawei asks customers to bring their own HBM memory as Nvidia pauses shipments",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/chinas-huawei-asks-customers-to-bring-their-own-hbm-memory-as-nvidia-pauses-shipments-targets-2-million-ai-chip-deliveries-but-chinas-homegrown-hbm3e-production-only-enough-for-800-000",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T13:20:37+00:00",
    "summary": "The Chinese tech giant is asking some of its customers to bring their own HBM chips for the Huawei AI chips they're buying, but domestic supply remains constrained."
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/laptop-touchpads-are-bigger-than-ever-thanks-to-new-laptops-and-shifting-standards-taller-screens-higher-resolution-and-complex-gestures-are-behind-the-change",
    "domain": "AI 算力 / 半导体",
    "title": "Laptop touchpads are bigger than ever, thanks to new laptops and shifting standards",
    "url": "https://www.tomshardware.com/laptops/laptop-touchpads-are-bigger-than-ever-thanks-to-new-laptops-and-shifting-standards-taller-screens-higher-resolution-and-complex-gestures-are-behind-the-change",
    "source": "Andrew E. Freedman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T12:50:00+00:00",
    "summary": "Over the last few years, laptop touchpads have increased in size. A number of design influences and technologies are behind the change."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/chinese-ai-hyperscalers-seek-to-reduce-memory-purchases-under-long-term-commitments-3d-nand-and-dram-demand-sinks-due-to-tight-us-chip-export-restrictions",
    "domain": "AI 算力 / 半导体",
    "title": "Chinese AI hyperscalers seek to reduce memory purchases under long-term commitments",
    "url": "https://www.tomshardware.com/pc-components/dram/chinese-ai-hyperscalers-seek-to-reduce-memory-purchases-under-long-term-commitments-3d-nand-and-dram-demand-sinks-due-to-tight-us-chip-export-restrictions",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T12:30:00+00:00",
    "summary": "Demand from Chinese hyperscalers for 3D NAND and DRAM is getting weaker as CXMT and YMTC are ramping up production. But could this lower memory prices in China?"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/researchers-use-ai-to-piece-together-a-millennia-old-babylonian-text-120-recovered-lines-suggest-the-epic-may-be-propaganda",
    "domain": "AI 算力 / 半导体",
    "title": "Researchers use AI to piece together a millennia-old Babylonian text",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/researchers-use-ai-to-piece-together-a-millennia-old-babylonian-text-120-recovered-lines-suggest-the-epic-may-be-propaganda",
    "source": "Joel Loynds",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T12:30:00+00:00",
    "summary": "Professors have used AI models to dig deeper into history, uncovering an additional 20 percent of an epic about the destruction of Babylonia."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/mistral-5-flash-vies-for-the-crown-as-top-open-ai-model-outside-china-with-nvidias-help-smaller-95b-nano-fits-on-a-single-h100-and-beats-mistrals-own-1t-flagship",
    "domain": "AI 算力 / 半导体",
    "title": "Mistral 5 Flash vies for the crown as top open AI model outside China with Nvidia’s help",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/mistral-5-flash-vies-for-the-crown-as-top-open-ai-model-outside-china-with-nvidias-help-smaller-95b-nano-fits-on-a-single-h100-and-beats-mistrals-own-1t-flagship",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T12:10:00+00:00",
    "summary": "Mistral 5 Flash and Nano, pretrained with Nvidia, score 40.4 and 35.6 on Artificial Analysis’ index, and Nano runs on one H100."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/senate-summons-nvidia-board-members-and-general-counsel-in-chip-smuggling-probe-bis-boss-jeffrey-kessler-also-called-to-give-testimony",
    "domain": "AI 算力 / 半导体",
    "title": "Senate calls on Nvidia board members and general counsel to testify in China AI chip smuggling probe",
    "url": "https://www.tomshardware.com/tech-industry/policy/senate-summons-nvidia-board-members-and-general-counsel-in-chip-smuggling-probe-bis-boss-jeffrey-kessler-also-called-to-give-testimony",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T12:00:00+00:00",
    "summary": "Multiple members of the Nvidia board and its general counsel, Tim Teter, have been invited to the U.S. Senate Banking Committee to give public testimony on AI chip smuggling."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/controllers-gamepads/massive-37-percent-price-cut-lets-you-step-into-sim-racing-with-logitechs-racing-wheel-and-pedal-set-g29-and-g920-are-both-on-sale-making-an-ideal-christmas-gift",
    "domain": "AI 算力 / 半导体",
    "title": "Massive 37% price cut lets you step into sim racing with Logitech's racing wheel and pedal set",
    "url": "https://www.tomshardware.com/peripherals/controllers-gamepads/massive-37-percent-price-cut-lets-you-step-into-sim-racing-with-logitechs-racing-wheel-and-pedal-set-g29-and-g920-are-both-on-sale-making-an-ideal-christmas-gift",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T11:50:00+00:00",
    "summary": "Step into sim racing without breaking the bank"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/voyage-ais-open-source-compressor-uses-a-small-llm-to-shrink-1gb-of-ai-agent-logs-to-about-69mb-in-minutes-on-one-nvidia-h100-gzip-leaves-about-233mb-but-finishes-in-seconds",
    "domain": "AI 算力 / 半导体",
    "title": "Open-source AI tool compresses agent logs 1.4x tighter and 34x faster than top non-AI rival by using a small LLM",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/voyage-ais-open-source-compressor-uses-a-small-llm-to-shrink-1gb-of-ai-agent-logs-to-about-69mb-in-minutes-on-one-nvidia-h100-gzip-leaves-about-233mb-but-finishes-in-seconds",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T11:30:00+00:00",
    "summary": "Open-source ilogs uses a cut-down Qwen3 model to squeeze 1GB of AI agent logs to about 69MB on one Nvidia H100."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cryptocurrency/state-sponsored-north-korean-hackers-stole-83-of-all-crypto-taken-in-2026-a-single-heist-alone-accounts-for-usd6-36-billion",
    "domain": "AI 算力 / 半导体",
    "title": "State-sponsored North Korean hackers stole 83% of all crypto taken in 2026, or $7.4 billion",
    "url": "https://www.tomshardware.com/tech-industry/cryptocurrency/state-sponsored-north-korean-hackers-stole-83-of-all-crypto-taken-in-2026-a-single-heist-alone-accounts-for-usd6-36-billion",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T11:00:00+00:00",
    "summary": "2026 was a record year for crypto hack losses, with a massive 210% increase from 2025."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/lutnick-says-smuggled-nvidia-chips-went-from-dell-and-supermicro-to-china-commerce-secretary-tells-senators-that-chips-likely-did-not-go-directly-from-nvidia-to-megaspeed",
    "domain": "AI 算力 / 半导体",
    "title": "Lutnick says smuggled Nvidia chips went from Dell and Supermicro to China",
    "url": "https://www.tomshardware.com/tech-industry/policy/lutnick-says-smuggled-nvidia-chips-went-from-dell-and-supermicro-to-china-commerce-secretary-tells-senators-that-chips-likely-did-not-go-directly-from-nvidia-to-megaspeed",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T20:30:00+00:00",
    "summary": "He also partially put the blame of export control failures to other members of the Trump administration."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/consumer-ssd-prices-finally-start-falling-in-asia-japanese-brand-buffalo-slashes-external-drive-prices-by-up-to-60-percent-as-nand-pricing-falls-globally",
    "domain": "AI 算力 / 半导体",
    "title": "Consumer external SSD prices plunge by up to 60% in Japan",
    "url": "https://www.tomshardware.com/pc-components/ssds/consumer-ssd-prices-finally-start-falling-in-asia-japanese-brand-buffalo-slashes-external-drive-prices-by-up-to-60-percent-as-nand-pricing-falls-globally",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T20:00:00+00:00",
    "summary": "Buffalo's price cuts are exclusive to the Japanese market and only apply to external SSDs. Price cuts outside of Japan may be comparatively mild, but in any case, this is a good sign that consumer SSD"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/micron-announces-usd25-billion-hbm-packaging-facility-in-new-york-state-site-expected-to-begin-production-in-2031-create-18-000-jobs",
    "domain": "AI 算力 / 半导体",
    "title": "Micron announces $25 billion HBM packaging facility in New York state",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/micron-announces-usd25-billion-hbm-packaging-facility-in-new-york-state-site-expected-to-begin-production-in-2031-create-18-000-jobs",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T20:00:00+00:00",
    "summary": "This site is located less than 50 miles from the $100 billion 'megafab' Micron is building in Clay, New York."
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/gaming-monitors/lgs-45-inch-tandem-oled-pumps-peak-brightness-to-1700-nits-ultragear-45gx950c-boasts-5k2k-resolution-and-an-ai-powered-assistant",
    "domain": "AI 算力 / 半导体",
    "title": "LG's 45-inch 5K Tandem OLED pumps peak brightness to 1700 nits",
    "url": "https://www.tomshardware.com/monitors/gaming-monitors/lgs-45-inch-tandem-oled-pumps-peak-brightness-to-1700-nits-ultragear-45gx950c-boasts-5k2k-resolution-and-an-ai-powered-assistant",
    "source": "Brandon Hill",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T19:41:22+00:00",
    "summary": "LG's UltraGear 45GX950C features a Tandem OLED panel with a 5K2K resolution and 165 Hz refresh rate"
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/grand-theft-auto-and-ocarina-of-time-broke-video-game-records-in-november-spending-hits-usd7-13-billion-gta-vi-dethrones-avengers-endgame-as-highest-grossing-entertainment-launch-of-all-time",
    "domain": "AI 算力 / 半导体",
    "title": "Grand Theft Auto and Ocarina of Time broke video game records in November, spending hits $7.13 billion",
    "url": "https://www.tomshardware.com/video-games/grand-theft-auto-and-ocarina-of-time-broke-video-game-records-in-november-spending-hits-usd7-13-billion-gta-vi-dethrones-avengers-endgame-as-highest-grossing-entertainment-launch-of-all-time",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T17:13:27+00:00",
    "summary": "Video game sales rebounded after an otherwise stagnant year due to the launch of Grand Theft Auto VI and The Legend of Zelda: Ocarina of Time in November. Console and accessory sales also increased ye"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/manufacturing/broadcom-is-reportedly-adding-a-glass-substrate-pilot-line-to-its-ai-chip-supply-chain-toppan-joint-venture-plans-a-15-000-sheet-a-month-line-in-singapore-for-2027",
    "domain": "AI 算力 / 半导体",
    "title": "Broadcom-TOPPAN venture reportedly plans glass substrate pilot line for 2027",
    "url": "https://www.tomshardware.com/tech-industry/manufacturing/broadcom-is-reportedly-adding-a-glass-substrate-pilot-line-to-its-ai-chip-supply-chain-toppan-joint-venture-plans-a-15-000-sheet-a-month-line-in-singapore-for-2027",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T16:35:00+00:00",
    "summary": "Broadcom and TOPPAN’s AST joint venture reportedly plans a glass substrate pilot line in Singapore, targeting operation in 2027."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/grab-a-2tb-ssd-from-msi-for-14-cents-per-gb-right-now-saving-usd160-a-budget-friendly-upgrade-for-your-gaming-pc-is-the-cheapest-gen-5-drive-on-sale-right-now-down-to-usd279-99",
    "domain": "AI 算力 / 半导体",
    "title": "Grab a 2TB SSD from MSI for 14 cents per GB right now, saving $160",
    "url": "https://www.tomshardware.com/pc-components/ssds/grab-a-2tb-ssd-from-msi-for-14-cents-per-gb-right-now-saving-usd160-a-budget-friendly-upgrade-for-your-gaming-pc-is-the-cheapest-gen-5-drive-on-sale-right-now-down-to-usd279-99",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T16:30:00+00:00",
    "summary": "There's a $160 saving on a 2TB MSI Spatium M560 SSD to be had right now, $60 cheaper than any other Gen 5 drive and down to $279.99 right now."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/manufacturing/former-samsung-employee-sentenced-to-eight-years-in-prison-over-alleged-cxmt-information-leak-suspects-family-states-he-was-tipping-off-south-korean-intelligence-on-leaked-samsung-technologies-from-chinese-memory-maker",
    "domain": "AI 算力 / 半导体",
    "title": "Former Samsung employee sentenced to eight years in prison over alleged CXMT information leak",
    "url": "https://www.tomshardware.com/tech-industry/manufacturing/former-samsung-employee-sentenced-to-eight-years-in-prison-over-alleged-cxmt-information-leak-suspects-family-states-he-was-tipping-off-south-korean-intelligence-on-leaked-samsung-technologies-from-chinese-memory-maker",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T16:15:00+00:00",
    "summary": "A former Samsung and CXMT employee was sentenced to eight years in prison yesterday for handing over a CXMT organizational chart and employee names to South Korean intelligence."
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
    "id": "hn:50921547",
    "domain": "大厂 AI 动态",
    "title": "Gemini Titanium",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/",
    "source": "acossta",
    "platform": "hackernews",
    "points": 742,
    "published_at": "2026-12-16T16:03:28+00:00",
    "summary": ""
  },
  {
    "id": "hn:50953587",
    "domain": "大厂 AI 动态",
    "title": "Gemini Helium",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/",
    "source": "_hmj",
    "platform": "hackernews",
    "points": 679,
    "published_at": "2026-12-18T16:33:12+00:00",
    "summary": ""
  },
  {
    "id": "hn:50911482",
    "domain": "大厂 AI 动态",
    "title": "Gemini Decision 2",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/",
    "source": "ravenical",
    "platform": "hackernews",
    "points": 616,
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
    "points": 635,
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
    "id": "hn:50938539",
    "domain": "大厂 AI 动态",
    "title": "Google suspended our whole GCP project on a suspected Gemini terms violation",
    "url": "https://canarics.com/blog/google-suspended-our-gcp-project",
    "source": "attels33",
    "platform": "hackernews",
    "points": 458,
    "published_at": "2026-12-17T16:45:43+00:00",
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
    "points": 131,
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
    "points": 89,
    "published_at": "2026-12-18T16:24:46+00:00",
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
    "id": "rss:https://www.theverge.com/gadgets/1059753/googlebooks-linux-chrome-apps-lab",
    "domain": "大厂 AI 动态",
    "title": "Linux app support fixes one of the Googlebooks’ biggest problems",
    "url": "https://www.theverge.com/gadgets/1059753/googlebooks-linux-chrome-apps-lab",
    "source": "Stevie Bonifield",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T23:47:42+00:00",
    "summary": "Googlebooks finally have something they should have launched with: a full desktop version of Chrome. When we tested the first handful of Googlebooks earlier this year, they were limited to mobile brow"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1059712/openai-chatgpt-skydive-windows-voice-control",
    "domain": "大厂 AI 动态",
    "title": "ChatGPT’s Skydive voice control is now on Windows",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1059712/openai-chatgpt-skydive-windows-voice-control",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T23:04:08+00:00",
    "summary": "OpenAI just launched its Skydive voice control mode for computers on macOS earlier this week, but it's now available on the ChatGPT desktop app for Windows, OpenAI announced today. The company is also"
  },
  {
    "id": "rss:https://www.theverge.com/policy/1059671/ftc-doj-reverse-acquihires-antitrust",
    "domain": "大厂 AI 动态",
    "title": "FTC and DOJ say that reverse acquihires need to go through antitrust review",
    "url": "https://www.theverge.com/policy/1059671/ftc-doj-reverse-acquihires-antitrust",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T22:37:33+00:00",
    "summary": "Deals where one company acquires both talent and technology from another have become common for tech giants swallowing up startups, particularly in the age of AI. Now the Federal Trade Commission (FTC"
  },
  {
    "id": "rss:https://www.theverge.com/games/1059335/vampire-survivors-party-poncle",
    "domain": "大厂 AI 动态",
    "title": "Vampire Survivors’ new ‘time-waster’ party spinoff is free until Sunday",
    "url": "https://www.theverge.com/games/1059335/vampire-survivors-party-poncle",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T19:01:12+00:00",
    "summary": "Vampire Survivors developer Poncle's next title is Vampire Party, a party game with a retro style where you throw rocks at your opponents. It's out now on Steam, and you can get it for free until Dece"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1058639/amazon-fire-tv-stick-4k-plus-ozlo-sleepbuds-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "Amazon’s latest streaming sticks are over 50 percent off right now",
    "url": "https://www.theverge.com/gadgets/1058639/amazon-fire-tv-stick-4k-plus-ozlo-sleepbuds-deal-sale",
    "source": "Sheena Vasani",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T15:21:38+00:00",
    "summary": "If your holiday plans include catching up on your favorite shows, you can pick up either of Amazon’s midrange streaming sticks for less than $30. Now through December 18th, Woot is selling the latest "
  },
  {
    "id": "rss:https://www.theverge.com/entertainment/1059072/007-first-light-sequel",
    "domain": "大厂 AI 动态",
    "title": "007 First Light is getting a sequel",
    "url": "https://www.theverge.com/entertainment/1059072/007-first-light-sequel",
    "source": "Andrew Webster",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T15:18:04+00:00",
    "summary": "Hitman developer IO Interactive crafted a big hit with its take on James Bond, and now the game is getting a sequel. There aren't many details available yet, but the studio says it's making a follow-u"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1058099/snap-specs-review-ar-smart-glasses",
    "domain": "大厂 AI 动态",
    "title": "The Snap Specs are a disaster",
    "url": "https://www.theverge.com/tech/1058099/snap-specs-review-ar-smart-glasses",
    "source": "David Pierce",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T14:39:32+00:00",
    "summary": "In all my time using Snap's new augmented-reality Specs glasses, I thought I saw the future exactly once. I spent days trying to figure out why these glasses exist and why anyone would want to buy the"
  },
  {
    "id": "rss:https://www.theverge.com/games/1059045/legend-of-zelda-movie-trailer-date",
    "domain": "大厂 AI 动态",
    "title": "The first live-action Zelda movie footage is coming next week",
    "url": "https://www.theverge.com/games/1059045/legend-of-zelda-movie-trailer-date",
    "source": "Andrew Webster",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T14:21:39+00:00",
    "summary": "Nintendo has one big reveal in store for 2026. This morning the company announced that it's holding a Nintendo Direct presentation next week, and this one will be focused entirely on the live-action L"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1059042/google-pixel-11a-tensor-g6-processor-battery-life-leak",
    "domain": "大厂 AI 动态",
    "title": "Leaked specs reveal a better processor and battery life for the Google Pixel 11a",
    "url": "https://www.theverge.com/tech/1059042/google-pixel-11a-tensor-g6-processor-battery-life-leak",
    "source": "Andrew Liszewski",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T14:18:28+00:00",
    "summary": "An Australian electronics retailer appears to have leaked details about Google's next midrange Pixel phone. A Redditor snapped a photo of a display at a JB Hi-Fi store detailing the improvements comin"
  },
  {
    "id": "rss:https://www.theverge.com/games/1058487/hollow-knight-silksong-sea-of-sorrow-review",
    "domain": "大厂 AI 动态",
    "title": "Silksong’s first expansion feels like a grand pirate adventure",
    "url": "https://www.theverge.com/games/1058487/hollow-knight-silksong-sea-of-sorrow-review",
    "source": "Jay Peters",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T14:00:00+00:00",
    "summary": "Hollow Knight: Silksong was already a vast game before its new, free Sea of Sorrow expansion was released last week. With Silksong, developer Team Cherry constructed an intricately crafted world using"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/18/cybersecurity-leaders-are-not-alright/",
    "domain": "大厂 AI 动态",
    "title": "Cybersecurity leaders are not alright",
    "url": "https://techcrunch.com/2026/12/18/cybersecurity-leaders-are-not-alright/",
    "source": "Zack Whittaker",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T02:45:00+00:00",
    "summary": "A massive uptick in AI-driven cyberattacks has CISOs on notice, alarmed, and freaked out about their ability to defend against cybercriminal and government attackers. Some believe the worst is yet to "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/18/what-colossal-didnt-say-about-its-dire-wolves/",
    "domain": "大厂 AI 动态",
    "title": "What Colossal didn’t say about its dire wolves",
    "url": "https://techcrunch.com/2026/12/18/what-colossal-didnt-say-about-its-dire-wolves/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T01:10:18+00:00",
    "summary": "The dire wolf story is coming apart."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/18/a16z-star-martin-casado-on-why-we-shouldnt-fear-an-ai-security-apocalypse/",
    "domain": "大厂 AI 动态",
    "title": "a16z star Martin Casado on why we shouldn’t fear an AI security apocalypse",
    "url": "https://techcrunch.com/2026/12/18/a16z-star-martin-casado-on-why-we-shouldnt-fear-an-ai-security-apocalypse/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T23:43:27+00:00",
    "summary": "Andreessen Horowitz's star AI investor Martin Casado says of all the things that bother him about AI (and he has his list), cybersecurity doesn't scare him."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/18/sequoias-returns-hold-up-most-of-its-peers-do-not-ucs-portfolio-indicates/",
    "domain": "大厂 AI 动态",
    "title": "Sequoia’s returns hold up, most of its peers do not, UC’s portfolio indicates",
    "url": "https://techcrunch.com/2026/12/18/sequoias-returns-hold-up-most-of-its-peers-do-not-ucs-portfolio-indicates/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T22:30:13+00:00",
    "summary": "In venture, one great fund rarely guarantees the next, and breaking up with a manager is a lot harder than it sounds."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/18/eff-calls-on-google-to-let-everyone-turn-off-ai-in-search-launches-an-ai-removing-extension/",
    "domain": "大厂 AI 动态",
    "title": "EFF calls on Google to let everyone turn off AI in Search, launches an AI-removing extension",
    "url": "https://techcrunch.com/2026/12/18/eff-calls-on-google-to-let-everyone-turn-off-ai-in-search-launches-an-ai-removing-extension/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T22:19:44+00:00",
    "summary": "The digital rights group also introduced a free browser extension that removes AI-generated summaries from Google and Bing."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/18/anthropic-wants-to-pace-ai-development-wall-street-is-betting-on-acceleration/",
    "domain": "大厂 AI 动态",
    "title": "Anthropic wants to pace AI development. Wall Street is betting on acceleration.",
    "url": "https://techcrunch.com/2026/12/18/anthropic-wants-to-pace-ai-development-wall-street-is-betting-on-acceleration/",
    "source": "Rebecca Bellan",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T20:48:26+00:00",
    "summary": "Wall Street projects trillion-dollar revenues for Anthropic, even as the AI company, safety researchers, and lawmakers push for restrictions on the pace of development of increasingly powerful AI mode"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/18/techcrunchs-2027-event-calendar-features-austin-miami-nyc-and-more-along-the-road-to-disrupt/",
    "domain": "大厂 AI 动态",
    "title": "TechCrunch’s 2027 event calendar features Austin, Miami, NYC, and more along the road to Disrupt",
    "url": "https://techcrunch.com/2026/12/18/techcrunchs-2027-event-calendar-features-austin-miami-nyc-and-more-along-the-road-to-disrupt/",
    "source": "TechCrunch Events",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T19:29:10+00:00",
    "summary": "In 2027, all roads will lead to Disrupt, as we gather founders, innovators, and investors across a wider range of cities than we have in years."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/18/advancedmd-takes-healthcare-software-used-by-65000-providers-offline-over-a-security-concern/",
    "domain": "大厂 AI 动态",
    "title": "AdvancedMD takes healthcare software used by 65,000 providers offline over a ‘security concern’",
    "url": "https://techcrunch.com/2026/12/18/advancedmd-takes-healthcare-software-used-by-65000-providers-offline-over-a-security-concern/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T17:04:15+00:00",
    "summary": "The outage, now in its second day, has disrupted access to patient records, electronic prescribing, telehealth, scheduling, and billing."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/",
    "domain": "大厂 AI 动态",
    "title": "OpenAI adds live video chat to ChatGPT",
    "url": "https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T16:00:00+00:00",
    "summary": "This means users can show ChatGPT what's around them through their phone camera to get answers based on what they're seeing."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/",
    "domain": "大厂 AI 动态",
    "title": "Thinking Machines launches its real-time AI model in limited preview",
    "url": "https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T01:32:25+00:00",
    "summary": "After a bumpy year, Murati's Thinking Machines delivered a small but real win — the real-time AI model it said was coming."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/17/indias-deep-tech-ambitions-collide-with-its-vcs-risk-appetite/",
    "domain": "大厂 AI 动态",
    "title": "India’s deep tech ambitions collide with its VCs’ risk appetite",
    "url": "https://techcrunch.com/2026/12/17/indias-deep-tech-ambitions-collide-with-its-vcs-risk-appetite/",
    "source": "Jagmeet Singh",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-18T01:02:00+00:00",
    "summary": "Copperhead's fundraising struggles come as the number of Indian deep tech startups securing their first investment fell 53% in 2026."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/17/tesla-cybercab-crash-in-texas-comes-amid-robotaxi-expansion/",
    "domain": "大厂 AI 动态",
    "title": "Tesla Cybercab crash in Texas comes amid robotaxi expansion",
    "url": "https://techcrunch.com/2026/12/17/tesla-cybercab-crash-in-texas-comes-amid-robotaxi-expansion/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T22:55:45+00:00",
    "summary": "The single-vehicle crash, which did not result in any injuries, occurred in a recently expanded service area."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/17/grok-offered-suicide-advice-to-a-man-who-gambled-away-his-savings-lawsuit-says/",
    "domain": "大厂 AI 动态",
    "title": "Grok offered suicide advice to a man who gambled away his savings, lawsuit says",
    "url": "https://techcrunch.com/2026/12/17/grok-offered-suicide-advice-to-a-man-who-gambled-away-his-savings-lawsuit-says/",
    "source": "Amanda Silberling",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T22:16:36+00:00",
    "summary": "The chatbot allegedly encouraged a 27-year-old father of two to gamble every day and then let him easily bypass suicide discussion guardrails, claims a wrongful deal lawsuit."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/17/vw-spinoff-scout-motors-will-build-an-off-road-audi-for-the-us-market/",
    "domain": "大厂 AI 动态",
    "title": "VW spinoff Scout Motors will build an off-road Audi for the US market",
    "url": "https://techcrunch.com/2026/12/17/vw-spinoff-scout-motors-will-build-an-off-road-audi-for-the-us-market/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T21:03:48+00:00",
    "summary": "The announcement Thursday marks a new role for Scout Motors as a contract manufacturer."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/17/mercor-acknowledges-customers-paused-projects-after-security-incident/",
    "domain": "大厂 AI 动态",
    "title": "Mercor acknowledges customers paused projects after security incident",
    "url": "https://techcrunch.com/2026/12/17/mercor-acknowledges-customers-paused-projects-after-security-incident/",
    "source": "Jagmeet Singh",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-17T20:58:38+00:00",
    "summary": "The Mercor CEO addressed allegations over the startup's China business after an anonymous account claiming to work for a competitor retracted its claims."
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
    "id": "hn:50944081",
    "domain": "金融",
    "title": "Show HN: Kitten Red – compression ratios close to zlib -9, LZ4-like decode speed",
    "url": "https://github.com/FedNazar/KittenRed",
    "source": "FedNazar",
    "platform": "hackernews",
    "points": 77,
    "published_at": "2026-12-17T22:46:15+00:00",
    "summary": ""
  },
  {
    "id": "hn:50913292",
    "domain": "金融",
    "title": "Can AI models think creatively? Scientists fed them fake universes to find out",
    "url": "https://www.simonsfoundation.org/news/can-ai-models-think-creatively-scientists-fed-them-fake-universes-to-find-out/",
    "source": "jonbaer",
    "platform": "hackernews",
    "points": 100,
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
