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

- 今日日期：`2026-11-30`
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
  "date": "2026-11-30",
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
    "id": "bvid:BV1E7wtzaEdq",
    "domain": "AI",
    "title": "从 LLM 到 Agent Skill，一期视频带你打通底层逻辑！",
    "url": "http://www.bilibili.com/video/av116227955497963",
    "source": "马克的技术工作坊",
    "platform": "bilibili",
    "points": 2310144,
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
    "points": 2177816,
    "published_at": "2026-04-22T09:02:25+00:00",
    "summary": "本期视频因为白菜要毕业了，up伤心过度导致了拖更（）"
  },
  {
    "id": "bvid:BV1RPET6tEp2",
    "domain": "AI",
    "title": "零基础Vibe Coding教程，vibecoding实战，Claude Code+Codex+Cursor",
    "url": "http://www.bilibili.com/video/av116711944620974",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 1527163,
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
    "points": 1508354,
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
    "points": 1350649,
    "published_at": "2026-01-25T08:55:20+00:00",
    "summary": "时间戳如下，方便大家跳转观看：\n \n第一部分：环境搭建与基础交互\n- 01:09 安装 Claude Code\n- 01:43 登录与授权\n- 02:55 第一个实战问题\n- 03:12 三种模式详解 (默认/自动/规划)\n \n第二部分：复杂任务处理与终端控制\n- 06:00 执行终端命令 (Bash)\n- 06:49 使用规划模式 (Plan Mode)\n- 11:06 跳过所有权限检测 (da"
  },
  {
    "id": "bvid:BV1aeLqzUE6L",
    "domain": "AI",
    "title": "10分钟讲清楚 Prompt, Agent, MCP 是什么",
    "url": "http://www.bilibili.com/video/av114410228025650",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 918971,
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
    "points": 767886,
    "published_at": "2026-05-15T12:35:03+00:00",
    "summary": "一口气带你认识 Cursor、Claude Code、Codex、GitHub Copilot、Windsurf、Trae、Kiro、Qoder、CodeBuddy 等 32 个主流的 AI 编程工具的实测表现，帮你快速找到最适合自己的。\n编程学习教程+实战项目+简历模板：codefather.cn\n开源 AI 编程教程：github.com/liyupi/ai-guide\n视频涵盖 Cursor"
  },
  {
    "id": "bvid:BV1Vd15zcErL",
    "domain": "AI",
    "title": "【小白必看】一口气搞懂：AI到底怎么帮你做自媒体！",
    "url": "http://www.bilibili.com/video/av117697287298784",
    "source": "GenJi是真想教会你",
    "platform": "bilibili",
    "points": 665643,
    "published_at": "2026-11-29T03:00:00+00:00",
    "summary": "从发出第一条爆款视频开始，我就在琢磨两件事：自媒体真正的流量逻辑是什么？平台上，还有哪些值得做却没有人做好的内容？\n做自媒体的第七年，在一次次创作、复盘和总结中，也算积攒了一些自己的小心得。选题、写稿、数据复盘、接广报价…我把这些年的经验结合AI，重新梳理成了一套可以直接上手的工作流，借着这次课堂的机会，系统地分享给大家，祝你早日发出属于自己的第一个爆款！！"
  },
  {
    "id": "bvid:BV1aDMezREUj",
    "domain": "AI",
    "title": "Cursor使用教程，2小时玩转cursor，cursor无限续杯",
    "url": "http://www.bilibili.com/video/av114691716154833",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 598218,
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
    "points": 496351,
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
    "points": 478771,
    "published_at": "2026-11-08T09:14:07+00:00",
    "summary": "最近Claude桌面端（Claude Desktop） 有了一大波功能更新。随着一步步的迭代，它已经把 Claude Code 的编程、Claude Design 的设计，以及 Claude Cowork 的办公等核心能力，全部收入了同一个桌面客户端，特别是Claude Code已经从原本黑乎乎的命令行工具，进化成了桌面客户端的完全体形态。再搭配上超强的Opus5.5 模型，已经能称得上是地表顶级"
  },
  {
    "id": "bvid:BV1AnQNYxEsy",
    "domain": "AI",
    "title": "MCP是啥？技术原理是什么？一个视频搞懂MCP的一切。Windows系统配置MCP，Cursor Cline使用MCP",
    "url": "http://www.bilibili.com/video/av114155298228756",
    "source": "技术爬爬虾",
    "platform": "bilibili",
    "points": 429514,
    "published_at": "2025-03-13T13:18:09+00:00",
    "summary": "MCP是近期的AI领域的热点，特别是在海外社区获得热烈讨论，每天都有大量MCP工具诞生。本期视频我们从MCP的概念，技术原理，到多场景实战，一个视频看懂MCP的全部内容。\n\n\nMCP官方开源仓库：https://github.com/modelcontextprotocol/servers\nMCP合集网站：  https://smithery.ai/\nVscode下载：https://code.v"
  },
  {
    "id": "bvid:BV1nkXkYfEfF",
    "domain": "AI",
    "title": "零基础也能用AI编程!豆包电脑版让你3分钟做出实用工具",
    "url": "http://www.bilibili.com/video/av114200730933577",
    "source": "花叔v",
    "platform": "bilibili",
    "points": 388249,
    "published_at": "2025-03-22T04:02:08+00:00",
    "summary": "很多人都想学编程,但被高门槛劝退。本期给大家介绍一款零门槛的AI编程工具-豆包电脑版。通过3个实战案例,带你体验如何用AI轻松实现编程。\n\n豆包电脑版特点:\n- 中文界面,所见即所得\n- 支持html代码预览\n- 支持Python运行\n- 可生成完整项目代码\n- 历史版本管理\n- 代码一键导出\n\n时间戳\n00:00 为什么要学AI编程\n03:19 案例1:图片压缩网站实战\n04:15 案例2:数据"
  },
  {
    "id": "bvid:BV1VC7g6vE9f",
    "domain": "AI",
    "title": "Vibe Coding是什么？从AI模型、Agent到工作流，彻底搞懂AI编程工具",
    "url": "http://www.bilibili.com/video/av116796937997854",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 375625,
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
    "points": 359335,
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
    "points": 336326,
    "published_at": "2025-04-15T00:59:13+00:00",
    "summary": "MCP终极指南 - 带你深入掌握MCP（基础篇）\n\n时间轴：\n01:05 MCP简要介绍\n02:47 安装 MCP Host（Cline）\n03:15 配置 Cline 用的 API Key\n06:01 第一个 MCP 问题\n06:31 概念解释：MCP Server 和 Tool\n09:13 配置 MCP Server\n14:19 使用 MCP Server\n15:24 MCP 交互流程详解\n1"
  },
  {
    "id": "bvid:BV1phaq6bEyQ",
    "domain": "AI",
    "title": "自费实测！这堆 AI Agent，到底哪个值得你用？【Agent大横评】",
    "url": "http://www.bilibili.com/video/av117346291157971",
    "source": "三颗门牙X",
    "platform": "bilibili",
    "points": 314286,
    "published_at": "2026-09-28T11:00:00+00:00",
    "summary": "现在的 AI Agent，一个比一个能吹，到底哪个真能干活？\n这期我自费充了会员，把 Codex、WorkBuddy、DeepSeek Harness、千问办公、豆包工作、Kimi、GLM、MiniMax 拉出来试了一圈。从 PPT、Excel、网页，到动画、3D 看房和交互原型，看看实际效果，也聊聊日常用起来顺不顺手。\n同一个模型，换个 Agent，效果和花费能差多少？模型够强，软件就一定好用？"
  },
  {
    "id": "bvid:BV1qJs16WEJj",
    "domain": "AI",
    "title": "今天体验的人生副本是:沉迷vibe coding走火入魔的AI嘉豪",
    "url": "http://www.bilibili.com/video/av117635899524333",
    "source": "vibe睦头人",
    "platform": "bilibili",
    "points": 311917,
    "published_at": "2026-11-18T06:01:48+00:00",
    "summary": "ai生成，仅供娱乐，如有雷同，纯属巧合（（"
  },
  {
    "id": "bvid:BV1BvR1BtEFD",
    "domain": "AI",
    "title": "Vibe Coding纯小白教程：对AI说话就做出软件。手把手带你做出1个软件！",
    "url": "http://www.bilibili.com/video/av116521405780262",
    "source": "大牙大-",
    "platform": "bilibili",
    "points": 308885,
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
    "points": 295111,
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
    "points": 244220,
    "published_at": "2026-06-02T05:57:01+00:00",
    "summary": "【2026最新版】这绝对是B站讲的最好的Cursor全流程实战教程， 全程干货无废话，学完即就业！\n视频教程 附 所需源码 文档 软件"
  },
  {
    "id": "bvid:BV16zPuzHE9n",
    "domain": "AI",
    "title": "Vibe Coding快速入门-喂饭级实操课（9节完）",
    "url": "http://www.bilibili.com/video/av116154538398331",
    "source": "桥哥聊AI",
    "platform": "bilibili",
    "points": 166960,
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
    "points": 162496,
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
    "points": 161792,
    "published_at": "2026-07-27T12:55:18+00:00",
    "summary": "因为我在刚开始的阶段，碰到了很多并不是零基础的教程，所以有了这期视频~"
  },
  {
    "id": "bvid:BV1PgCmY9EKu",
    "domain": "AI",
    "title": "Cursor教程：实现自动化写文章，让AI 7*24小时为你打工｜ChatGPT｜AI进化论-花生",
    "url": "http://www.bilibili.com/video/av113328902905646",
    "source": "花叔v",
    "platform": "bilibili",
    "points": 135609,
    "published_at": "2024-10-18T14:35:55+00:00",
    "summary": "👏 欢迎加入我的知识星球「AI编程：从入门到精通」：https://t.zsxq.com/BFTPI\n🤖 OpenAI API充值入口：https://platform.openai.com/settings/organization/billing/overview\n\n这期视频主要是像你介绍如何使用Cursor写自动化脚本，实现让ChatGPT为你自动化写作的目的。以小红书读书博主为例，演示了使"
  },
  {
    "id": "bvid:BV1Qcg6zgEhU",
    "domain": "AI",
    "title": "【AI Agent实战】从零开始教你搭建Agent智能体，小白也能学会的保姆级教程！让你少走99%弯路！",
    "url": "http://www.bilibili.com/video/av114771105945944",
    "source": "讲AI的小坛",
    "platform": "bilibili",
    "points": 130136,
    "published_at": "2025-06-30T07:26:07+00:00",
    "summary": "【AI Agent实战】从零开始的智能体搭建，小白也能学会的保姆级教程！让你少走99%弯路，最简单易懂的大模型教程"
  },
  {
    "id": "bvid:BV1VL3F6pE9K",
    "domain": "AI",
    "title": "0基础入门智能体agent测试：AI测试基础+AI智能体(Agent)测试从零入门全攻略，2026最新版！",
    "url": "http://www.bilibili.com/video/av116991151113881",
    "source": "黑马测试",
    "platform": "bilibili",
    "points": 126322,
    "published_at": "2026-07-27T09:19:37+00:00",
    "summary": "还在卷传统软件测试？2026年必学的AI智能体(Agent)测试来了！本期视频专为0基础小白打造，从软件测试基础讲起...若要本视频配套资源笔记可加up主企微（请看置顶留言最后一句话）。"
  },
  {
    "id": "bvid:BV1VQWb6eEeo",
    "domain": "AI",
    "title": "全网最详细的 AI 入门课：一期视频搞懂 58 个 AI 术语，从大模型到 Agent、MCP、Skill",
    "url": "http://www.bilibili.com/video/av117587144940374",
    "source": "亚里今天也要AI",
    "platform": "bilibili",
    "points": 119569,
    "published_at": "2026-11-09T15:20:10+00:00",
    "summary": "这可能是你看过的，最详细的 AI 入门课。\n一期视频，带你搞懂 AI 里最常见的 58 个概念和名词：从最基础的大模型、Token，到现在最火的 Agent、MCP、Skill，每一个都讲清楚它是什么、怎么工作，和其他概念有什么区别。\n五个部分循序渐进，最后用学到的词，一句一句读懂一页真的模型更新日志。\n\n00:00 开场\n00:27 课程路线：五个部分\n【第一部分 AI 和大模型是什么】\n00:"
  },
  {
    "id": "bvid:BV1kGo6BdEsT",
    "domain": "AI",
    "title": "如何用Claude Skill 做高质量 PPT（附完整教程）",
    "url": "http://www.bilibili.com/video/av116474832361424",
    "source": "阿西_出海",
    "platform": "bilibili",
    "points": 105411,
    "published_at": "2026-04-27T04:45:20+00:00",
    "summary": "很多人问我上期爆了的那条视频里，那个 PPT 是怎么做的。\n其实我是用 Anthropic 最近出的 Claude Design 做的，这个功能一发出来就在全网传疯了，一条推文就冲上了 6000 多万曝光。\n本期视频我会带你手把手从 0 到 1 把这个Skill 装好，然后一起跑一个成品效果出来。"
  },
  {
    "id": "bvid:BV1QuZAY2EW1",
    "domain": "AI",
    "title": "10 分钟！零基础彻底学会 Cursor AI 编程 | Cursor AI 编程｜Cursor 进阶技巧 | Cursor 开发小程序 | 小白 AI 编程",
    "url": "http://www.bilibili.com/video/av114246079809849",
    "source": "Geek4Fun",
    "platform": "bilibili",
    "points": 94402,
    "published_at": "2025-03-29T14:02:03+00:00",
    "summary": "Hello 大家好，不需要懂任何编程知识，也不需要写一行代码，10 分钟让你彻底学会 AI 编程！手把手带你从:\n- 0基础到入门\n- 用户端的选择\n- 开发出一款非常有实用价值的应用\n- 借助 AI 来画设计图！\n- 接入 Deepseek 和把数据存在云服务器\n- 实用的 AI 进阶技巧"
  },
  {
    "id": "bvid:BV143wwz6E8F",
    "domain": "AI",
    "title": "Claude code科研使用展示与思路分享（提速就靠Ai）",
    "url": "http://www.bilibili.com/video/av116211882920985",
    "source": "科研推土机",
    "platform": "bilibili",
    "points": 77277,
    "published_at": "2026-03-11T18:12:00+00:00",
    "summary": "本期给大家带来的是Claude在Vscode的科研应用演示与我最近的一些心得使用心得，科研速度嘎嘎提升。论文复现画图、数据分析就靠Claude code。这个课程也是科研推土机「系统管理文献课程2.0」学员催我更新的内容，希望能帮助到大家～，这个视频重点讲两个事情：\n1️⃣ 资料获取，free不用怀疑，我是良心可言博主，，关注我(GZTSHNR)～\n2️⃣ 展示如何在VS code实操应用clau"
  },
  {
    "id": "bvid:BV17Lap6VEUr",
    "domain": "AI",
    "title": "【全80集】Vibe Coding 零基础入门到实战教程，由浅入深（全程干货）",
    "url": "http://www.bilibili.com/video/av117353572468721",
    "source": "数据拾光屋",
    "platform": "bilibili",
    "points": 73922,
    "published_at": "2026-10-02T09:25:00+00:00",
    "summary": "本套教程专门为零基础学员而制，全程干货无废话，喜欢的小伙伴记得点赞三连喔 ~"
  },
  {
    "id": "bvid:BV1bjKkzPEEA",
    "domain": "AI",
    "title": "cursor+uniapp零基础开发工作报告小程序❗️30分钟保姆级教程",
    "url": "http://www.bilibili.com/video/av114756274947612",
    "source": "智码侃侃Tom",
    "platform": "bilibili",
    "points": 68025,
    "published_at": "2025-06-28T02:00:00+00:00",
    "summary": "这期视频我们将用AI完成前端开发+后端开发，并实现用户数据隔离的功能，让小程序达到可商用的标准，理论+实操+效果演示帮助零基础的同学快速上手。"
  },
  {
    "id": "bvid:BV1yNyUzuEym",
    "domain": "AI",
    "title": "DeepSeek Harness 小白上手教程！！！村里姑姑也能学会用AI智能体",
    "url": "http://www.bilibili.com/video/av117682036808971",
    "source": "喵喵折-好物清单",
    "platform": "bilibili",
    "points": 64554,
    "published_at": "2026-11-26T09:36:58+00:00",
    "summary": "喵喵折\nDeepseekHarness超详细小白教程！\n没有技术术语\n不需要很强的电脑\n不需要会英语\n不需要程序员基础\n村里姑姑都能学会"
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 51215,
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
    "points": 50916,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV1TyfuBnEEY",
    "domain": "AI",
    "title": "ClaudeCode接入第三方中转API使用官方模型配置教程；省下一半费用还能用官方模型",
    "url": "http://www.bilibili.com/video/av116102092822203",
    "source": "掌舵者AI实验室",
    "platform": "bilibili",
    "points": 50460,
    "published_at": "2026-02-20T08:52:21+00:00",
    "summary": "很多小伙伴问怎么用中转API调用Claude官方模型， 本期视频手把手教你配置。"
  },
  {
    "id": "bvid:BV1NP546xEUj",
    "domain": "AI",
    "title": "5分钟安装Claudecode并进入deepseek",
    "url": "http://www.bilibili.com/video/av116555396419337",
    "source": "宝藏女嗨沈幼楚",
    "platform": "bilibili",
    "points": 50402,
    "published_at": "2026-05-11T10:11:25+00:00",
    "summary": "-"
  },
  {
    "id": "bvid:BV1hmb26ZEws",
    "domain": "AI",
    "title": "DeepSeek Harness 实测  Claude Code 对比后，梁神我错了 差距比我想的大",
    "url": "http://www.bilibili.com/video/av117100337236191",
    "source": "程序员晓刘",
    "platform": "bilibili",
    "points": 45009,
    "published_at": "2026-08-15T16:01:38+00:00",
    "summary": "这期用同一个 DeepSeek Pro 0813 模型，分别在 Claude Code 和 DeepSeek Harness 里完成同样的任务，对比工具链对最终效果的影响。\n实测内容包括：\nFPS 游戏 Demo、灯塔预警沙盘、手枪组装动画、显示器组装动画，以及 DeepSeek Harness 的插件化源码流程。\n整体看下来，模型本身当然重要，但 Harness 在插件化、流程记录、缓存命中和任"
  },
  {
    "id": "bvid:BV1thQPYfEYC",
    "domain": "AI",
    "title": "全流程演示Cursor + Blender MCP实现自动3D建模",
    "url": "http://www.bilibili.com/video/av114155835103525",
    "source": "Next蔡蔡",
    "platform": "bilibili",
    "points": 44859,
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
    "points": 41698,
    "published_at": "2026-04-05T04:02:16+00:00",
    "summary": "【别再看电脑了！】一行命令，让Claude Code实现远程调用🔥\n还在守着电脑终端敲Prompt？太Low了！今天手把手教你用 cc-connect 把Claude Code接入即时通讯工具，实现远程开发。\n👉 本期视频你将学到：\n1️⃣ 一行命令极速部署，无需复杂后端\n2️⃣ 手机端直接操控：发语音、发文字，AI帮你写代码、修Bug\n3️⃣ 远程开发实战：躺在沙发上用手机调优项目\n从此手机就是"
  },
  {
    "id": "bvid:BV1sQaL6vEkb",
    "domain": "AI",
    "title": "小白向，ai入门第一课：agent的部署和使用！",
    "url": "http://www.bilibili.com/video/av117349378166797",
    "source": "沈三殊",
    "platform": "bilibili",
    "points": 35669,
    "published_at": "2026-09-28T15:30:36+00:00",
    "summary": "详细的agent部署介绍：https://pan.quark.cn/s/3846914c6da7\n欢迎来到ai的世界！！\n有疑问欢迎私信。"
  },
  {
    "id": "bvid:BV1qbWR6LEUm",
    "domain": "AI",
    "title": "【中配】我们只有一条规则……绝不重启这台服务器 - BugX",
    "url": "http://www.bilibili.com/video/av117603200795527",
    "source": "AI译片君",
    "platform": "bilibili",
    "points": 32634,
    "published_at": "2026-11-12T11:26:42+00:00",
    "summary": "原视频：We Had One Rule...NEVER Restart This Server\n原作者：BugX\n发布日期：2026-11-08\n视频链接：https://www.youtube.com/watch?v=qsSSpg0KGsg\n\n一个神秘服务器Legacy01，无档案记录，却默默运行了2561天。员工间流传一条铁律：绝对不能重启。新员工接手清理旧设施，查不到任何用途文档，资深工程师"
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30025,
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
    "points": 29089,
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
    "points": 28528,
    "published_at": "2026-06-25T10:11:09+00:00",
    "summary": "视频配套资源领取方式戳：https://www.bilibili.com/opus/1217780115004456969\n或关注【博学谷】公综号回复关键词领取：260625\n学完本课程，你将能够独立完成AI Agent 研发与落地：深度掌握 Claude Code 辅助编程、Skill 技能包编排与 MCP 协议集成打通私有系统连接的“桥梁”，并能学会私有化部署。最终凭借“AI Coding 重"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 26818,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1VqHM6iEXn",
    "domain": "AI",
    "title": "从零实现自己的agent第十一期：多agent协作",
    "url": "http://www.bilibili.com/video/av117496514418485",
    "source": "小单说AI",
    "platform": "bilibili",
    "points": 19943,
    "published_at": "2026-10-25T02:00:00+00:00",
    "summary": "源码地址放这里了：\n📦 教学仓库：https:// github.com/TheSyart/claude-agent-examples\n⚔️ 实战项目：https://github.com/TheSyart/emperor-agent\n我会持续更新 Agent 教学与实战内容。\n觉得有用的话，帮忙点个 Star ⭐\n谢谢大家支持。"
  },
  {
    "id": "bvid:BV1wMsF6NEX9",
    "domain": "AI",
    "title": "【吴恩达】全159集（完整版）耗时一个月整理的Vibe Coding课程，从入门到进阶，详细讲解，通俗易懂，适合所有零基础新人小白学习，学完即可就业！！！",
    "url": "http://www.bilibili.com/video/av117624105147913",
    "source": "吴恩达Agentic",
    "platform": "bilibili",
    "points": 17571,
    "published_at": "2026-11-16T03:57:37+00:00",
    "summary": "视频来源：DeepLearning.AI\n本课程我们将学习到：\n解决 AI 写代码无规范、项目混乱、新旧代码无法兼容、迭代失控等痛点，完整演示一套标准化 AI 软件开发流水线：从环境初始化、项目章程、功能规范编写，到 AI 自动编码、自动化校验、多轮需求迭代、MVP 交付，最后讲解遗留项目改造、自定义工作流、可替换编码 Agent 底层设计，全程带完整项目实操。"
  },
  {
    "id": "bvid:BV1u5ddB2EkW",
    "domain": "AI",
    "title": "【AI使用】2026年4月claude code与codex安装配置",
    "url": "http://www.bilibili.com/video/av116430087457686",
    "source": "Alice_西风",
    "platform": "bilibili",
    "points": 17463,
    "published_at": "2026-04-19T07:05:16+00:00",
    "summary": "站点\nhttps://www.micuapi.ai/\n文档\nhttps://docs.micuapi.ai/\ngit\nhttps://git-scm.com/install/windows\nnodejs\nhttps://nodejs.org/zh-cn/download"
  },
  {
    "id": "hn:50611576",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Reinstates Jensen Huang as CEO",
    "url": "https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html",
    "source": "jaz",
    "platform": "hackernews",
    "points": 2867,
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
    "id": "hn:50689389",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege",
    "url": "https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/",
    "source": "DeepLogin",
    "platform": "hackernews",
    "points": 346,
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
    "points": 302,
    "published_at": "2026-11-29T18:28:11+00:00",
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
    "id": "hn:50694304",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia reportedly cuts gaming GPU supply by another 20-30% for Q4",
    "url": "https://videocardz.com/newz/nvidia-reportedly-cuts-gaming-gpu-supply-by-another-20-30-for-q4",
    "source": "extasetoi12",
    "platform": "hackernews",
    "points": 234,
    "published_at": "2026-11-30T00:53:27+00:00",
    "summary": ""
  },
  {
    "id": "hn:50626861",
    "domain": "AI 算力 / 半导体",
    "title": "Who in Washington owns and trades Nvidia stock",
    "url": "https://www.kadoa.com/congress/insights/trump-nvidia",
    "source": "hubraumhugo",
    "platform": "hackernews",
    "points": 293,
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
    "points": 132,
    "published_at": "2026-11-24T16:08:29+00:00",
    "summary": ""
  },
  {
    "id": "hn:50698903",
    "domain": "AI 算力 / 半导体",
    "title": "Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs",
    "url": "https://github.com/QuixiAI/nvdriver",
    "source": "rreyes1979",
    "platform": "hackernews",
    "points": 56,
    "published_at": "2026-11-30T12:24:47+00:00",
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
    "id": "rss:https://www.eetimes.com/heronic-uses-ai-to-bring-specialized-ai-hardware-within-reach-for-small-volumes/",
    "domain": "AI 算力 / 半导体",
    "title": "Heronic Uses AI to Bring Specialized AI Hardware Within Reach for Small Volumes",
    "url": "https://www.eetimes.com/heronic-uses-ai-to-bring-specialized-ai-hardware-within-reach-for-small-volumes/",
    "source": "Sally Ward-Foxton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T13:05:00+00:00",
    "summary": "AI is bringing custom chips closer to the user, Heronic CEO Alex Montgomerie-Corcoran told EE Times. The post Heronic Uses AI to Bring Specialized AI Hardware Within Reach for Small Volumes appeared f"
  },
  {
    "id": "rss:https://www.eetimes.com/cim-chips-hit-millions-shipped-actions-technology-overtakes-rivals-in-edge-ai/",
    "domain": "AI 算力 / 半导体",
    "title": "CIM Chips Hit Millions Shipped: Actions Technology Overtakes Rivals in Edge AI",
    "url": "https://www.eetimes.com/cim-chips-hit-millions-shipped-actions-technology-overtakes-rivals-in-edge-ai/",
    "source": "Jimmy Zhang",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T10:06:06+00:00",
    "summary": "Actions Technology set an industry benchmark as the first company to bring CIM technology to commercial deployment. The post CIM Chips Hit Millions Shipped: Actions Technology Overtakes Rivals in Edge"
  },
  {
    "id": "rss:https://www.eetimes.com/lorawan-reaches-150-million-connected-devices-with-low-power-iot/",
    "domain": "AI 算力 / 半导体",
    "title": "LoRaWAN Reaches 150 Million Connected Devices with Low-Power IoT",
    "url": "https://www.eetimes.com/lorawan-reaches-150-million-connected-devices-with-low-power-iot/",
    "source": "Pablo Valerio",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T08:30:00+00:00",
    "summary": "With 150 million connected devices, LoRaWAN is expanding across cities seeking low-cost IoT networks and greater data sovereignty. The post LoRaWAN Reaches 150 Million Connected Devices with Low-Power"
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/mechanical-keyboards/add-some-retro-charm-to-your-gaming-setup-with-this-great-deal-8bitdos-retro-mechanical-keyboard-is-now-just-usd69",
    "domain": "AI 算力 / 半导体",
    "title": "Add some retro charm to your gaming setup with this great deal",
    "url": "https://www.tomshardware.com/peripherals/mechanical-keyboards/add-some-retro-charm-to-your-gaming-setup-with-this-great-deal-8bitdos-retro-mechanical-keyboard-is-now-just-usd69",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T12:59:35+00:00",
    "summary": "8BitDo's Retro M Edition mechanical keyboard combines a classic white-and-gray design with modern features, including Bluetooth and 2.4GHz wireless connectivity, customizable switches, and a battery r"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/samsung-to-reveal-500-plus-layer-nand-with-1-5tb-per-die-in-february-50-percent-more-capacity-per-chip-and-21-percent-faster-i-o-than-its-400-plus-layer-design",
    "domain": "AI 算力 / 半导体",
    "title": "Samsung to reveal 500-plus-layer NAND with 1.5Tb per die in February",
    "url": "https://www.tomshardware.com/pc-components/ssds/samsung-to-reveal-500-plus-layer-nand-with-1-5tb-per-die-in-february-50-percent-more-capacity-per-chip-and-21-percent-faster-i-o-than-its-400-plus-layer-design",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T12:30:00+00:00",
    "summary": "Samsung will present a 500-plus-layer, 1.5Tb TLC 3D NAND die at ISSCC 2027 with 42 Gb/mm² density and 6.8 Gb/s per-pin I/O."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/grab-this-cyberpowerpc-9800x3d-gaming-rig-at-a-nearly-pre-ai-shortage-price-radeon-rx-9070-gre-powered-gaming-pc-is-just-usd1599",
    "domain": "AI 算力 / 半导体",
    "title": "Grab this CyberPowerPC 9800X3D gaming rig at a nearly pre-AI shortage price",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/grab-this-cyberpowerpc-9800x3d-gaming-rig-at-a-nearly-pre-ai-shortage-price-radeon-rx-9070-gre-powered-gaming-pc-is-just-usd1599",
    "source": "Zak Killian",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T11:51:51+00:00",
    "summary": "With 32GB of fast DDR5, a 2TB SSD, and one of the fastest gaming CPUs on the planet, this machine is an absolute steal at $1,599."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/upgrade-your-home-network-for-usd6-99-with-this-5-port-network-switch-the-cheapest-ever-gigabit-ethernet-unmanaged-switch-is-61-percent-off-ends-today",
    "domain": "AI 算力 / 半导体",
    "title": "Upgrade your home network for $6.99 with this 5-port network switch, the cheapest ever",
    "url": "https://www.tomshardware.com/pc-components/upgrade-your-home-network-for-usd6-99-with-this-5-port-network-switch-the-cheapest-ever-gigabit-ethernet-unmanaged-switch-is-61-percent-off-ends-today",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T11:36:36+00:00",
    "summary": "Wavlink's 5-Port Gigabit Ethernet Unmanaged Switch is only $6.99 on Amazon for Cyber Monday. That's less than $1.40 a port."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/rapid-4tb-gen5-ssd-plunges-27-percent-in-new-weekend-sale-now-16-cents-per-gb-sandisk-optimus-gx-pro-8100-just-usd689",
    "domain": "AI 算力 / 半导体",
    "title": "Rapid 4TB Gen5 SSD plunges 27% in new weekend sale, now 16 cents per GB",
    "url": "https://www.tomshardware.com/pc-components/ssds/rapid-4tb-gen5-ssd-plunges-27-percent-in-new-weekend-sale-now-16-cents-per-gb-sandisk-optimus-gx-pro-8100-just-usd689",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T10:59:26+00:00",
    "summary": "SanDisk's Optimus GX Pro 8100 delivers excellent all-around performance and impressive power efficiency, and you can now grab the 4TB model for $260 less than its usual list price."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/maker-designs-a-working-3d-printed-pocket-watch-packs-a-tunable-escapement-glow-in-the-dark-dial-and-clear-exhibition-windows",
    "domain": "AI 算力 / 半导体",
    "title": "Maker designs a working 3D-printed pocket watch",
    "url": "https://www.tomshardware.com/3d-printing/maker-designs-a-working-3d-printed-pocket-watch-packs-a-tunable-escapement-glow-in-the-dark-dial-and-clear-exhibition-windows",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T10:30:00+00:00",
    "summary": "Nerdy3D designs and builds his first 3D-printed pocket watch the size of an apple."
  },
  {
    "id": "rss:https://www.tomshardware.com/live/news/best-cyber-monday-2026-3d-printer-deals",
    "domain": "AI 算力 / 半导体",
    "title": "Best Cyber Monday 2026 3D Printer deals live",
    "url": "https://www.tomshardware.com/live/news/best-cyber-monday-2026-3d-printer-deals",
    "source": "The Editors of Tom&#039;s Hardware",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T10:07:23+00:00",
    "summary": "The best Cyber Monday 3D printer deals still available."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/drones/russian-firm-deploys-brain-implanted-pigeons-as-remote-controlled-biodrones-with-cameras-pigeons-offer-hours-long-aerial-photography-services-without-drone-permits",
    "domain": "AI 算力 / 半导体",
    "title": "Russian firm deploys brain-implanted pigeons as remote-controlled biodrones with cameras",
    "url": "https://www.tomshardware.com/tech-industry/drones/russian-firm-deploys-brain-implanted-pigeons-as-remote-controlled-biodrones-with-cameras-pigeons-offer-hours-long-aerial-photography-services-without-drone-permits",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T10:00:00+00:00",
    "summary": "The biodrone pigeon is controlled via electrical stimulation to its brain, while a camera strapped to its chest takes photos."
  },
  {
    "id": "rss:https://www.tomshardware.com/live/news/best-cyber-monday-gaming-pc-deals-2026",
    "domain": "AI 算力 / 半导体",
    "title": "Best Cyber Monday Gaming PC Deals live",
    "url": "https://www.tomshardware.com/live/news/best-cyber-monday-gaming-pc-deals-2026",
    "source": "The Editors of Tom&#039;s Hardware",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T09:06:43+00:00",
    "summary": "The best Cyber Monday gaming PC deals on the final day of sales."
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/gaming-laptops/this-rtx-5050-alienware-gaming-laptop-is-just-usd899-an-astonishing-price-in-the-current-market-usd800-off-this-1200p-15-inch-gaming-machine-with-16gb-ddr5",
    "domain": "AI 算力 / 半导体",
    "title": "This RTX 5050 Alienware gaming laptop is just $899, an astonishing price in the current market",
    "url": "https://www.tomshardware.com/laptops/gaming-laptops/this-rtx-5050-alienware-gaming-laptop-is-just-usd899-an-astonishing-price-in-the-current-market-usd800-off-this-1200p-15-inch-gaming-machine-with-16gb-ddr5",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T08:14:55+00:00",
    "summary": "This $899 Alienware gaming laptop is one of the cheapest laptops with current-gen Nvidia RTX GPUs on the market, with an RTX 5050 and 16GB DDR."
  },
  {
    "id": "rss:https://www.tomshardware.com/live/news/best-cyber-monday-gaming-laptop-deals-2026",
    "domain": "AI 算力 / 半导体",
    "title": "Best Cyber Monday Gaming laptop deals live",
    "url": "https://www.tomshardware.com/live/news/best-cyber-monday-gaming-laptop-deals-2026",
    "source": "The Editors of Tom&#039;s Hardware",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T08:06:35+00:00",
    "summary": "Grab a gaming laptop deal this Cyber Monday."
  },
  {
    "id": "rss:https://www.tomshardware.com/live/news/best-cyber-monday-tech-deals-2026",
    "domain": "AI 算力 / 半导体",
    "title": "Best Cyber Monday 2026 tech deals live",
    "url": "https://www.tomshardware.com/live/news/best-cyber-monday-tech-deals-2026",
    "source": "The Editors of Tom&#039;s Hardware",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T07:19:43+00:00",
    "summary": "Cyber Monday is officially here, and so are the deals."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/get-a-corsair-desktop-pc-loaded-with-an-rtx-5090-a-ryzen-9-9800x3d-and-64-gb-of-ram-and-a-massive-4tb-ssd-for-usd2-100-off-fully-loaded-machine-around-the-graphics-card-is-exceedingly-discounted",
    "domain": "AI 算力 / 半导体",
    "title": "Get a Corsair desktop PC loaded with an RTX 5090, a Ryzen 9 9800X3D, and 64 GB of RAM and a massive 4TB SSD for $2,100 off",
    "url": "https://www.tomshardware.com/pc-components/get-a-corsair-desktop-pc-loaded-with-an-rtx-5090-a-ryzen-9-9800x3d-and-64-gb-of-ram-and-a-massive-4tb-ssd-for-usd2-100-off-fully-loaded-machine-around-the-graphics-card-is-exceedingly-discounted",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T01:00:00+00:00",
    "summary": "Get a Corsair desktop PC loaded with an RTX 5090, a Ryzen 9 9800X3D, and 64 GB of RAM for $8,999.99 — fully loaded machine around the graphics card is exceedingly discounted"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/get-the-legendary-logitech-g502-hero-this-cyber-monday-at-57-percent-off-dont-miss-out-on-this-sleeper-deal-that-cuts-usd40-off-the-msrp-and-brings-the-price-down-to-just-usd29-99",
    "domain": "AI 算力 / 半导体",
    "title": "Get the legendary Logitech G502 Hero this Cyber Monday at 57% off",
    "url": "https://www.tomshardware.com/pc-components/get-the-legendary-logitech-g502-hero-this-cyber-monday-at-57-percent-off-dont-miss-out-on-this-sleeper-deal-that-cuts-usd40-off-the-msrp-and-brings-the-price-down-to-just-usd29-99",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T23:54:02+00:00",
    "summary": "This legendary gaming mouse is currently at a massive discount for a limited time."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/microsd-cards/best-nintendo-switch-2-microsd-express-card-deals-2026-2tb-1tb-512gb",
    "domain": "AI 算力 / 半导体",
    "title": "Best Cyber Monday Nintendo Switch 2 microSD Express card deals 2026",
    "url": "https://www.tomshardware.com/pc-components/microsd-cards/best-nintendo-switch-2-microsd-express-card-deals-2026-2tb-1tb-512gb",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T23:13:30+00:00",
    "summary": "Grab one of these brand-new microSD Express cards for the Nintendo Switch 2 during thisCyber Monday sales event. We're constantly updating this list with the best deals across all of the big retailers"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/best-gaming-graphics-card-gpu-deals-nvidia-rtx-amd-intel",
    "domain": "AI 算力 / 半导体",
    "title": "Best Cyber Monday gaming GPU deals 2026",
    "url": "https://www.tomshardware.com/pc-components/gpus/best-gaming-graphics-card-gpu-deals-nvidia-rtx-amd-intel",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T22:51:12+00:00",
    "summary": "Save money on GeForce, Radeon, and Arc graphics cards. We're constantly updating this list with the best Cyber Monday GPU deals across all sales at all retailers."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/gaming-chairs/best-gaming-chair-deals-2026-discounts",
    "domain": "AI 算力 / 半导体",
    "title": "Best Cyber Monday gaming chair deals 2026",
    "url": "https://www.tomshardware.com/peripherals/gaming-chairs/best-gaming-chair-deals-2026-discounts",
    "source": "Sarah Jacobsson Purewal",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T22:28:05+00:00",
    "summary": "The best Cyber Monday deals on gaming chairs for every budget, style, and comfort level. Upgrade your gaming chair with something high-quality."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/top-spec-corsair-rtx-5090-gaming-desktop-drops-by-usd2-400-and-includes-free-msi-monitor-get-the-ultimate-gaming-pc-with-ryzen-9-9950x3d-64gb-ddr5-and-4tb-of-storage-for-less",
    "domain": "AI 算力 / 半导体",
    "title": "Top-spec Corsair RTX 5090 gaming desktop drops by $2,400 and includes free MSI monitor",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/top-spec-corsair-rtx-5090-gaming-desktop-drops-by-usd2-400-and-includes-free-msi-monitor-get-the-ultimate-gaming-pc-with-ryzen-9-9950x3d-64gb-ddr5-and-4tb-of-storage-for-less",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T21:25:02+00:00",
    "summary": "Corsair is sweetening the pot on its Millennium RTX 5090 desktop with $2,400 off and a free MSI monitor. The machine also includes a Ryzen 9 9950X3D, 4TB of storage, and 64GB of DDR5."
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/deep-sale-on-dells-xps-13-drops-the-price-even-lower-to-just-usd499-99-save-usd50-and-get-twice-as-much-storage-at-best-buy",
    "domain": "AI 算力 / 半导体",
    "title": "Deep sale on Dell’s XPS 13 drops the price even lower to just $499.99",
    "url": "https://www.tomshardware.com/laptops/deep-sale-on-dells-xps-13-drops-the-price-even-lower-to-just-usd499-99-save-usd50-and-get-twice-as-much-storage-at-best-buy",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T20:03:40+00:00",
    "summary": "The Dell XPS 13 has dropped even lower to just $499.99, and it now comes with twice the storage space at 512GB."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/hp-omen-35l-gaming-desktop-with-rtx-5080-and-64gb-of-ram-is-usd3-000-off-deep-46-percent-discount-makes-this-285k-based-system-one-of-the-best-5080-prebuilt-deals-at-usd3-499-99",
    "domain": "AI 算力 / 半导体",
    "title": "HP Omen 35L gaming desktop with RTX 5080 and 64GB of RAM is $3,000 off",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/hp-omen-35l-gaming-desktop-with-rtx-5080-and-64gb-of-ram-is-usd3-000-off-deep-46-percent-discount-makes-this-285k-based-system-one-of-the-best-5080-prebuilt-deals-at-usd3-499-99",
    "source": "Joe Shields",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T19:17:58+00:00",
    "summary": "Snag HP's Omen 35L Gaming Desktop for $3,000 on Black Friday/Cyber Monday, now just $3,499. You get a Core Ultra i9-285K, 64GB DDR5, an RTX 5080 16GB, and 2TB storage. It's an awesome price for a pote"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cpus/intels-flagship-core-i9-14900k-drops-to-all-time-low-price-of-usd359-99-deal-on-raptor-lake-refresh-cpu-beats-previous-best-by-usd40",
    "domain": "AI 算力 / 半导体",
    "title": "Intel's flagship Core i9-14900K drops to all-time low price of $359.99",
    "url": "https://www.tomshardware.com/pc-components/cpus/intels-flagship-core-i9-14900k-drops-to-all-time-low-price-of-usd359-99-deal-on-raptor-lake-refresh-cpu-beats-previous-best-by-usd40",
    "source": "Jake Roach",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T19:00:00+00:00",
    "summary": "The Intel Core i9-14900K is down to its lowest price ever for Cyber Monday at $359.99, beating its previous all-time low by around $40."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/save-usd300-when-you-get-the-msi-claw-a8-for-cyber-monday-this-8-inch-ryzen-z2-handheld-is-currently-23-percent-off-putting-its-price-down-to-usd999",
    "domain": "AI 算力 / 半导体",
    "title": "Save $300 when you get the MSI Claw A8 for Cyber Monday",
    "url": "https://www.tomshardware.com/pc-components/save-usd300-when-you-get-the-msi-claw-a8-for-cyber-monday-this-8-inch-ryzen-z2-handheld-is-currently-23-percent-off-putting-its-price-down-to-usd999",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T17:09:23+00:00",
    "summary": "Newegg is putting the MSI Claw A8 on sale for Cyber Monday, slashing $300 off its $1,299 MSRP and giving gamers a massive 23% discount."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/snag-a-quality-prebuilt-gaming-pc-with-an-rtx-5070-32gb-of-ram-and-ryzen-9-9700f-for-24-percent-off-build-would-set-you-back-usd550-more-if-you-did-it-yourself",
    "domain": "AI 算力 / 半导体",
    "title": "Snag a quality prebuilt gaming PC with an RTX 5070, 32GB of RAM, and Ryzen 9 9700F for 24% off",
    "url": "https://www.tomshardware.com/pc-components/snag-a-quality-prebuilt-gaming-pc-with-an-rtx-5070-32gb-of-ram-and-ryzen-9-9700f-for-24-percent-off-build-would-set-you-back-usd550-more-if-you-did-it-yourself",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T16:50:00+00:00",
    "summary": "Nab a quality prebuilt desktop with a Ryzen 9 9700F, an RTX 5070, and 32 GB of RAM for only $1,749 — build would set you back $550 more if you'd done it yourself."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/mechanical-keyboards/get-usd70-off-keychrons-wood-bezelled-k2-he-wireless-magnetic-keyboard-wallmarts-usd109-deal-bundles-a-matching-lightweight-m3-bluetooth-mouse",
    "domain": "AI 算力 / 半导体",
    "title": "Get $70 off Keychron's wood-bezelled K2 HE wireless magnetic keyboard",
    "url": "https://www.tomshardware.com/peripherals/mechanical-keyboards/get-usd70-off-keychrons-wood-bezelled-k2-he-wireless-magnetic-keyboard-wallmarts-usd109-deal-bundles-a-matching-lightweight-m3-bluetooth-mouse",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T16:35:00+00:00",
    "summary": "Keychron's stylish wood-accented K2 HE wireless magnetic keyboard is on offer in a great Black Friday deal at Walmart. It is reduced from $179 to $109 and a matching wireless mouse is bundled."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/north-korea-shows-off-new-fountain-of-wisdom-ai-chatbot-homegrown-llm-bans-socio-political-queries-and-warns-users-they-are-fully-responsible-for-consequences",
    "domain": "AI 算力 / 半导体",
    "title": "North Korea shows off 'Fountain of Wisdom' AI chatbot",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/north-korea-shows-off-new-fountain-of-wisdom-ai-chatbot-homegrown-llm-bans-socio-political-queries-and-warns-users-they-are-fully-responsible-for-consequences",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T16:22:19+00:00",
    "summary": "The Hermit Kingdom calls it a \"development of our style generative AI model.\""
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/gaming-monitors/best-gaming-monitor-deals-oled-discount",
    "domain": "AI 算力 / 半导体",
    "title": "Best Cyber Monday gaming monitor deals 2026",
    "url": "https://www.tomshardware.com/monitors/gaming-monitors/best-gaming-monitor-deals-oled-discount",
    "source": "Stewart Bendle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T16:04:14+00:00",
    "summary": "Save big with one of these great Cyber Monday monitor deals. We’re hard at work updating this list with the best deals across all your favorite big tech retailers."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/led-embedded-credit-cards-light-up-when-you-tap-an-nfc-reader-samples-of-these-led-infused-bank-cards-will-be-shown-at-trustech-in-paris-this-week",
    "domain": "AI 算力 / 半导体",
    "title": "LED-embedded credit cards light up when you tap an NFC reader",
    "url": "https://www.tomshardware.com/tech-industry/led-embedded-credit-cards-light-up-when-you-tap-an-nfc-reader-samples-of-these-led-infused-bank-cards-will-be-shown-at-trustech-in-paris-this-week",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T15:35:44+00:00",
    "summary": "AUSTRIACARD is making payment cards with LEDs powered by NFC terminals using Infineon's SECORA Pay solutions."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/melting-rtx-5090-cable-sets-off-users-air-quality-monitor-alarm-due-to-hazardous-airborne-particles-alarm-came-too-late-to-save-the-gpu-but-potentially-prevented-a-house-fire",
    "domain": "AI 算力 / 半导体",
    "title": "Melting RTX 5090 cable sets off user’s air quality monitor alarm due to ‘hazardous airborne particles’",
    "url": "https://www.tomshardware.com/pc-components/gpus/melting-rtx-5090-cable-sets-off-users-air-quality-monitor-alarm-due-to-hazardous-airborne-particles-alarm-came-too-late-to-save-the-gpu-but-potentially-prevented-a-house-fire",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T14:18:57+00:00",
    "summary": "A PC DIYer's indoor air quality monitor alarm alerted them of their melting GPU power cables."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/its-your-last-chance-to-score-up-to-usd1-650-off-ibuypower-gaming-pcs-ahead-of-cyber-monday-beat-black-friday-week-prices-with-further-cuts-to-pre-built-rigs-with-top-spec-amd-and-nvidia-components",
    "domain": "AI 算力 / 半导体",
    "title": "It’s your last chance to score up to $1,650 off iBuyPower gaming PCs ahead of Cyber Monday",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/its-your-last-chance-to-score-up-to-usd1-650-off-ibuypower-gaming-pcs-ahead-of-cyber-monday-beat-black-friday-week-prices-with-further-cuts-to-pre-built-rigs-with-top-spec-amd-and-nvidia-components",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T14:12:20+00:00",
    "summary": "It's your last chance to pick up an iBuyPower gaming PC with a big discount for Cyber Monday."
  },
  {
    "id": "rss:https://www.tomshardware.com/service-providers/network-providers/iran-reportedly-used-starlink-to-attack-u-s-forces-with-drones-in-the-middle-east-analysts-say-washington-hesitant-on-geo-blocking-country-due-to-dissident-use",
    "domain": "AI 算力 / 半导体",
    "title": "Iran reportedly used Starlink to attack U.S. forces with drones in the Middle East",
    "url": "https://www.tomshardware.com/service-providers/network-providers/iran-reportedly-used-starlink-to-attack-u-s-forces-with-drones-in-the-middle-east-analysts-say-washington-hesitant-on-geo-blocking-country-due-to-dissident-use",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T13:40:00+00:00",
    "summary": "A drone strike on a Kuwaiti port that killed six U.S. military service members reportedly used Starlink to enable the attack."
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
    "id": "hn:50687973",
    "domain": "大厂 AI 动态",
    "title": "Google account banned due to Gemini usage?",
    "url": "https://twitter.com/complex_maths/status/2126864616538165581",
    "source": "tarr11",
    "platform": "hackernews",
    "points": 585,
    "published_at": "2026-11-29T14:01:07+00:00",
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
    "points": 448,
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
    "points": 378,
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
    "id": "hn:50691211",
    "domain": "大厂 AI 动态",
    "title": "Leaked Gemini API Key Could Lead to Entire Google Account Suspension",
    "url": "https://twitter.com/edandersen/status/2127012038471987306",
    "source": "nomilk",
    "platform": "hackernews",
    "points": 48,
    "published_at": "2026-11-29T19:27:42+00:00",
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
    "id": "hn:50695970",
    "domain": "大厂 AI 动态",
    "title": "Google CEO promises to review Gemini-related Google account bans",
    "url": "https://twitter.com/sundarpichai/status/2127253022636130380",
    "source": "cft",
    "platform": "hackernews",
    "points": 42,
    "published_at": "2026-11-30T05:12:15+00:00",
    "summary": ""
  },
  {
    "id": "hn:50693631",
    "domain": "大厂 AI 动态",
    "title": "Porting Old Llamasoft Games to iOS",
    "url": "https://blog.gingerbeardman.com/2026/11/29/porting-old-llamasoft-games-to-ios/",
    "source": "ingve",
    "platform": "hackernews",
    "points": 41,
    "published_at": "2026-11-29T23:37:49+00:00",
    "summary": ""
  },
  {
    "id": "hn:50684551",
    "domain": "大厂 AI 动态",
    "title": "Show HN: WebBrain – Open-source browser agent for local LLMs (Ollama, llama.cpp)",
    "url": "https://github.com/webbrain-one/webbrain",
    "source": "webbrain-one",
    "platform": "hackernews",
    "points": 29,
    "published_at": "2026-11-29T02:52:45+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1045263/oled-gaming-monitor-deal-sale-cyber-monday",
    "domain": "大厂 AI 动态",
    "title": "The OLED gaming monitor deals are plentiful during Cyber Monday",
    "url": "https://www.theverge.com/gadgets/1045263/oled-gaming-monitor-deal-sale-cyber-monday",
    "source": "Cameron Faulkner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T13:15:00+00:00",
    "summary": "Even as prices for GPUs, SSDs, RAM (and consoles, for crying out loud) remain unreasonably high as we enter the holiday gifting period, there’s one type of cutting-edge tech that’s getting cheaper all"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1046293/amazon-aws-quick-workspace-apps-docs-sheets-slides",
    "domain": "大厂 AI 动态",
    "title": "Amazon launches AI office apps to challenge Microsoft and Google",
    "url": "https://www.theverge.com/tech/1046293/amazon-aws-quick-workspace-apps-docs-sheets-slides",
    "source": "Jess Weatherbed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T13:14:30+00:00",
    "summary": "Amazon has introduced a new suite of office apps for documents, spreadsheets, and slideshows in its latest effort to challenge Microsoft 365 and Google Workspace. The Quick Docs, Quick Sheets, and Qui"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1045983/nex-playground-console-bundle-cyber-monday-deal-2026",
    "domain": "大厂 AI 动态",
    "title": "The very fun Nex Playground is 30 percent off during Cyber Monday",
    "url": "https://www.theverge.com/gadgets/1045983/nex-playground-console-bundle-cyber-monday-deal-2026",
    "source": "Brad Bourque",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T12:15:00+00:00",
    "summary": "The Nex Playground motion-controlled game console made for kids is on sale for $209 during Cyber Monday at Amazon, Best Buy, and Target, a $90 discount from its usual price, and the lowest we’ve seen "
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1046057/best-cyber-monday-deals-2026-tech-gadgets-gift-ideas",
    "domain": "大厂 AI 动态",
    "title": "The best Cyber Monday deals we’ve found so far",
    "url": "https://www.theverge.com/gadgets/1046057/best-cyber-monday-deals-2026-tech-gadgets-gift-ideas",
    "source": "Brad Bourque",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T11:27:20+00:00",
    "summary": "Cyber Monday is here, capping off the weekend full of holiday deals and discounts with one final round of offers. Only a few of the best deals expired over the course of the last few days, though in m"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1046222/apple-usbc-earpods-wired-earbuds-cyber-monday-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "Apple’s trusty USB-C EarPods are half off during Cyber Monday",
    "url": "https://www.theverge.com/gadgets/1046222/apple-usbc-earpods-wired-earbuds-cyber-monday-deal-sale",
    "source": "Cameron Faulkner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T11:15:00+00:00",
    "summary": "Not all great gifts cost a ton of money. If you know someone constantly plagued by dead (or misplaced) wireless earbuds, snag them a pair of wired USB-C Apple EarPods while they’re down to just $9.99 "
  },
  {
    "id": "rss:https://www.theverge.com/tech/1046182/cyberattack-cook-county-court-paper-only-filings",
    "domain": "大厂 AI 动态",
    "title": "US county court is now paper-only following cybersecurity incident",
    "url": "https://www.theverge.com/tech/1046182/cyberattack-cook-county-court-paper-only-filings",
    "source": "Jess Weatherbed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T10:35:46+00:00",
    "summary": "The Cook County Circuit Court clerk's office is temporarily switching to paper-only operations after a cybersecurity incident knocked its case management system offline. The move to manually process \""
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1045423/best-early-cyber-monday-2026-deals-tech-gadgets-gift-ideas",
    "domain": "大厂 AI 动态",
    "title": "The best Cyber Monday deals you can already shop",
    "url": "https://www.theverge.com/gadgets/1045423/best-early-cyber-monday-2026-deals-tech-gadgets-gift-ideas",
    "source": "Cameron Faulkner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T22:21:43+00:00",
    "summary": "Editor’s note: Cyber Monday is now happening, but we’re not celebrating on this page. We’ve moved location to a new post where we’re adding and subtracting deals live, so head over there to keep up wi"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1046023/jensen-huang-scheduled-to-testify-before-congress-this-week",
    "domain": "大厂 AI 动态",
    "title": "Jensen Huang scheduled to testify before Congress this week",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1046023/jensen-huang-scheduled-to-testify-before-congress-this-week",
    "source": "Terrence O’Brien",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T21:43:48+00:00",
    "summary": "Nvidia's on-again, off-again CEO is scheduled to testify before both houses of Congress this week. Nvidia General Counsel Tim Teter will also face questioning from members of select House committees i"
  },
  {
    "id": "rss:https://www.theverge.com/entertainment/1045986/lip-critic-theft-world-review",
    "domain": "大厂 AI 动态",
    "title": "Lip Critic’s Theft World is a thrilling blast of electro-punk",
    "url": "https://www.theverge.com/entertainment/1045986/lip-critic-theft-world-review",
    "source": "Terrence O’Brien",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T21:01:01+00:00",
    "summary": "I won't lie, I do feel like this weekend's pick is cheating. I did recommend it when it dropped in May in a Bandcamp Friday thread. But for those who missed it - go listen to Theft World by Lip Critic"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1045877/why-i-bought-a-hisense-canvastv-over-a-samsung-frame-art-tv-black-friday-cyber-monday",
    "domain": "大厂 AI 动态",
    "title": "My Frame TV died on Black Friday, so I bought a Hisense instead",
    "url": "https://www.theverge.com/gadgets/1045877/why-i-bought-a-hisense-canvastv-over-a-samsung-frame-art-tv-black-friday-cyber-monday",
    "source": "Jennifer Pattison Tuohy",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T20:30:00+00:00",
    "summary": "It was 4PM on Black Friday. I’d just prepped two towering plates of Thanksgiving leftovers for me and my husband, Brian, and was about to sit down on the couch to watch Florida and Florida State battl"
  },
  {
    "id": "rss:https://techcrunch.com/2026/11/29/indias-astrobase-raises-75m-to-build-spacex-style-reusable-rockets/",
    "domain": "大厂 AI 动态",
    "title": "India’s Astrobase raises $75M to build SpaceX-style reusable rockets",
    "url": "https://techcrunch.com/2026/11/29/indias-astrobase-raises-75m-to-build-spacex-style-reusable-rockets/",
    "source": "Jagmeet Singh",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-30T00:00:00+00:00",
    "summary": "The Bengaluru-based startup is targeting its first orbital launch in 2029 with a rocket powered by an engine using the same combustion cycle as SpaceX's Raptor."
  },
  {
    "id": "rss:https://techcrunch.com/2026/11/29/from-smart-contact-lenses-to-smart-bandages-tech-is-getting-closer-to-the-human-body/",
    "domain": "大厂 AI 动态",
    "title": "From smart contact lenses to smart bandages, tech is getting closer to the human body",
    "url": "https://techcrunch.com/2026/11/29/from-smart-contact-lenses-to-smart-bandages-tech-is-getting-closer-to-the-human-body/",
    "source": "Kate Park",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T21:54:57+00:00",
    "summary": "Two startups are exploring the next frontier of wearable technology, bringing electronics directly onto the human eye and skin."
  },
  {
    "id": "rss:https://techcrunch.com/2026/11/29/whatever-you-do-with-ai-dont-use-it-to-secretly-record-your-dates/",
    "domain": "大厂 AI 动态",
    "title": "Whatever you do with AI, don’t use it to secretly record your dates",
    "url": "https://techcrunch.com/2026/11/29/whatever-you-do-with-ai-dont-use-it-to-secretly-record-your-dates/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T21:29:31+00:00",
    "summary": "A hedge fund manager was so obsessed with optimizing his pursuit of romance that he secretly recorded his dates."
  },
  {
    "id": "rss:https://techcrunch.com/2026/11/29/is-the-newsletter-business-slowing-down/",
    "domain": "大厂 AI 动态",
    "title": "Is the newsletter business slowing down?",
    "url": "https://techcrunch.com/2026/11/29/is-the-newsletter-business-slowing-down/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T20:20:12+00:00",
    "summary": "Platforms like Substack and Beehiiv are navigating crowded inboxes, a maturing business, and AI."
  },
  {
    "id": "rss:https://techcrunch.com/2026/11/29/iran-reportedly-used-starlink-in-military-operations-against-u-s/",
    "domain": "大厂 AI 动态",
    "title": "SpaceX denies that Starlink was used by Iranian military against U.S.",
    "url": "https://techcrunch.com/2026/11/29/iran-reportedly-used-starlink-in-military-operations-against-u-s/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T19:46:59+00:00",
    "summary": "Sounds like SpaceX CEO Elon Musk was not happy when he found out."
  },
  {
    "id": "rss:https://techcrunch.com/2026/11/29/trump-backed-crypto-token-takes-another-dive/",
    "domain": "大厂 AI 动态",
    "title": "Trump-backed crypto token takes another dive",
    "url": "https://techcrunch.com/2026/11/29/trump-backed-crypto-token-takes-another-dive/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T18:38:49+00:00",
    "summary": "The WLFI token has fallen more than 90% from its all-time high."
  },
  {
    "id": "rss:https://techcrunch.com/2026/11/29/quieton-4-noise-cancellation-buds-work-well-in-indias-loud-surroundings-but-i-have-one-big-gripe/",
    "domain": "大厂 AI 动态",
    "title": "QuietOn 4 noise cancellation buds work well in India’s loud surroundings, but I have one big gripe",
    "url": "https://techcrunch.com/2026/11/29/quieton-4-noise-cancellation-buds-work-well-in-indias-loud-surroundings-but-i-have-one-big-gripe/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T18:00:00+00:00",
    "summary": "At over $300, the QuietOn are a pricey purchase."
  },
  {
    "id": "rss:https://techcrunch.com/2026/11/29/the-cadillac-vistiq-is-a-luxuriously-good-deal-but-maybe-not-for-long/",
    "domain": "大厂 AI 动态",
    "title": "The Cadillac Vistiq is a luxuriously good deal, but maybe not for long",
    "url": "https://techcrunch.com/2026/11/29/the-cadillac-vistiq-is-a-luxuriously-good-deal-but-maybe-not-for-long/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T17:35:00+00:00",
    "summary": "The Cadillac Vistiq is an excellent luxury EV SUV with a surprisingly reasonable price tag. But that advantage may not last."
  },
  {
    "id": "rss:https://techcrunch.com/2026/11/29/techcrunch-mobility-uber-and-nuro-enter-waymos-turf/",
    "domain": "大厂 AI 动态",
    "title": "TechCrunch Mobility: Uber and Nuro enter Waymo’s turf",
    "url": "https://techcrunch.com/2026/11/29/techcrunch-mobility-uber-and-nuro-enter-waymos-turf/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T17:06:00+00:00",
    "summary": "Welcome back to TechCrunch Mobility, your hub for the future of transportation and, now more than ever, the role AI is playing in it."
  },
  {
    "id": "rss:https://techcrunch.com/2026/11/29/rocket-an-indian-rival-to-lovable-and-replit-is-shutting-down/",
    "domain": "大厂 AI 动态",
    "title": "Rocket, an Indian rival to Lovable and Replit, is shutting down",
    "url": "https://techcrunch.com/2026/11/29/rocket-an-indian-rival-to-lovable-and-replit-is-shutting-down/",
    "source": "Jagmeet Singh",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T15:36:00+00:00",
    "summary": "Backed by Accel and Salesforce Ventures, Rocket says it was left with just months of runway after investors canceled a planned funding round."
  },
  {
    "id": "rss:https://techcrunch.com/2026/11/29/the-6-best-gifts-for-book-lovers-this-holiday-season/",
    "domain": "大厂 AI 动态",
    "title": "The best gadgets to gift the readers in your life this holiday season",
    "url": "https://techcrunch.com/2026/11/29/the-6-best-gifts-for-book-lovers-this-holiday-season/",
    "source": "Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2026-11-29T15:04:15+00:00",
    "summary": "When it comes to gift shopping for the reader in your life, you can never go wrong with a book from their wish list. But if you want to think outside the pages, there are plenty of other gifts worth c"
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
    "id": "hn:50562528",
    "domain": "股票",
    "title": "Anthropic (ANT) stock lists at nearly $2T valuation",
    "url": "https://news.ycombinator.com/item?id=50562528",
    "source": "_hmj",
    "platform": "hackernews",
    "points": 39,
    "published_at": "2026-11-19T16:47:32+00:00",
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
    "id": "hn:50326281",
    "domain": "股票",
    "title": "Ant: Can unprecedented revenue growth outrun irresponsibly large investment",
    "url": "https://leonlins.com/writing/anthropic_ipo",
    "source": "avoidboringppl",
    "platform": "hackernews",
    "points": 16,
    "published_at": "2026-11-01T14:56:13+00:00",
    "summary": ""
  },
  {
    "id": "hn:50323575",
    "domain": "股票",
    "title": "We're Living in the Age of the Imperial CEO",
    "url": "https://www.wsj.com/tech/ai/anthropic-ipo-dual-class-stock-founder-control-4c43a56d",
    "source": "pretext",
    "platform": "hackernews",
    "points": 16,
    "published_at": "2026-11-01T08:09:48+00:00",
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
    "points": 72,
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
    "id": "hn:50626578",
    "domain": "电子信息与芯片",
    "title": "Investigation of Polymarket Insider Trading on the Reinstatement of Jensen Huang",
    "url": "https://deucalionn.vercel.app/polymarket-delit-initie-jensen-huang-nvidia/",
    "source": "oska",
    "platform": "hackernews",
    "points": 483,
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
