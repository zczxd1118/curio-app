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

- 今日日期：`2026-12-07`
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
  "date": "2026-12-07",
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
    "id": "bvid:BV1ABu96JEAR",
    "domain": "AI",
    "title": "【保姆级教程】WorkBuddy彻底玩明白！只看这一期就够了！10节付费课内容全公开，完整工作流+实战技巧全揭秘，零基础一小时从入门到精通【附完整资料】",
    "url": "http://www.bilibili.com/video/av117069685262348",
    "source": "workbuddy应用实战",
    "platform": "bilibili",
    "points": 2638518,
    "published_at": "2026-08-10T06:05:50+00:00",
    "summary": "这可能是B站最全的WorkBuddy免费教程。咱们把付费课程做成了免费课程，感谢观众大老爷的两币奉上，有喜欢的也可以一键三连。 评论“蓝皮书”领取全套资料\n我花了整整一周，从安装到实战到管理思维，把WorkBuddy这个腾讯云AI桌面工作台拆成了10步，每一步都带实操。你不需要任何基础，跟着点就行。"
  },
  {
    "id": "bvid:BV1KjoxBoEQJ",
    "domain": "AI",
    "title": "8分钟搞定！Claude Code 保姆级安装+原理+真实用法（国内直连）",
    "url": "http://www.bilibili.com/video/av116447535765612",
    "source": "人工大黑",
    "platform": "bilibili",
    "points": 2199711,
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
    "points": 1539424,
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
    "points": 1526785,
    "published_at": "2026-03-07T11:28:39+00:00",
    "summary": "【2026最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！"
  },
  {
    "id": "bvid:BV1yorUYWEGD",
    "domain": "AI",
    "title": "普通人也可以看的 AI 编程指南 | Cursor 教程｜Cursor 使用技巧和思路｜如何免费使用 Cursor｜AI 编程",
    "url": "http://www.bilibili.com/video/av113786467981446",
    "source": "不正经的前端啊",
    "platform": "bilibili",
    "points": 948825,
    "published_at": "2025-01-07T10:01:48+00:00",
    "summary": "普通人也可以看的 AI 编程指南\n全网最详细的 Cursor 教程\nCursor 核心功能、使用技巧和思路\n如何免费白嫖 Cursor"
  },
  {
    "id": "bvid:BV1aeLqzUE6L",
    "domain": "AI",
    "title": "10分钟讲清楚 Prompt, Agent, MCP 是什么",
    "url": "http://www.bilibili.com/video/av114410228025650",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 921151,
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
    "points": 772395,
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
    "points": 676090,
    "published_at": "2025-05-01T04:00:00+00:00",
    "summary": "相信你已经在网上刷到过不少的 AI 工具，但如果你让我推荐最值得我们每个人学习的一款 AI 工具，那绝对就是史上最强的 AI 编程工具 —— Cursor。为此，我们录制了一个保姆级的 Cursor 新手教程，在这里免费分享给大家。即使你是一个对 AI 完全 0 基础的新手小白，看完这个视频后，你也可以彻底了解 Cursor 这个软件，并知道如何从 0 到 1 用 Cursor 做出入门级的 AI"
  },
  {
    "id": "bvid:BV1WWYE6LEzx",
    "domain": "AI",
    "title": "黑马程序员2026全网最夯VibeCoding零基础入门到实战项目开发全套视频教程，AI辅助编程从入门到实战，涵盖Claude Code、DeepSeek等内容",
    "url": "http://www.bilibili.com/video/av117251667724450",
    "source": "黑马程序员",
    "platform": "bilibili",
    "points": 666629,
    "published_at": "2026-09-14T01:00:00+00:00",
    "summary": "本套视频教程所有配套资料领取方式如下：\n2026黑马程序员AI智能应用开发学习路线图\nhttps://www.bilibili.com/opus/1156896913511940102\n\n【AI智能应用开发学习路线图】（依次向下顺序学习即可）\nJava+AI：BV1TJxCzSEEZ\nPython+AI：BV1sHU9BmEne\nJavaweb+AI：BV1yGydYEE3H\n苍穹外卖：BV1TP"
  },
  {
    "id": "bvid:BV1kr4h6fExw",
    "domain": "AI",
    "title": "DeepSeek 新出的 Super Agent 是什么？真有用么？",
    "url": "http://www.bilibili.com/video/av117564076202051",
    "source": "程序员鱼皮",
    "platform": "bilibili",
    "points": 608436,
    "published_at": "2026-11-05T13:35:56+00:00",
    "summary": "DeepSeek Harness 团队最新开源的 Super-agent 是什么？和传统 Agent 有什么区别？它是怎么工作的？真的能提升 AI 工作的效率么？一期视频带你掌握 Super-agent 智能体，对 AI 小白、AI 编程爱好者、前端和后端程序员、AI 应用开发求职者都有帮助\n编程学习教程+实战项目+简历模板：codefather.cn\n免费 AI 编程教程：github.com/"
  },
  {
    "id": "bvid:BV1aDMezREUj",
    "domain": "AI",
    "title": "Cursor使用教程，2小时玩转cursor，cursor无限续杯",
    "url": "http://www.bilibili.com/video/av114691716154833",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 598779,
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
    "points": 504787,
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
    "points": 504327,
    "published_at": "2026-11-08T09:14:07+00:00",
    "summary": "最近Claude桌面端（Claude Desktop） 有了一大波功能更新。随着一步步的迭代，它已经把 Claude Code 的编程、Claude Design 的设计，以及 Claude Cowork 的办公等核心能力，全部收入了同一个桌面客户端，特别是Claude Code已经从原本黑乎乎的命令行工具，进化成了桌面客户端的完全体形态。再搭配上超强的Opus5.5 模型，已经能称得上是地表顶级"
  },
  {
    "id": "bvid:BV13YRjBTEPb",
    "domain": "AI",
    "title": "Hermes Agent零基础、保姆级教程，小白也能轻松玩转",
    "url": "http://www.bilibili.com/video/av116503638706867",
    "source": "iwenwiki",
    "platform": "bilibili",
    "points": 443135,
    "published_at": "2026-05-02T06:51:59+00:00",
    "summary": "全B站最详细的Hermes Agent教程，从部署到玩转！零基础，小白也能轻松玩转Hermes Agent，真正的AI助手，恐怖如斯！"
  },
  {
    "id": "bvid:BV1VC7g6vE9f",
    "domain": "AI",
    "title": "Vibe Coding是什么？从AI模型、Agent到工作流，彻底搞懂AI编程工具",
    "url": "http://www.bilibili.com/video/av116796937997854",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 384699,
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
    "points": 359623,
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
    "points": 340026,
    "published_at": "2025-04-15T00:59:13+00:00",
    "summary": "MCP终极指南 - 带你深入掌握MCP（基础篇）\n\n时间轴：\n01:05 MCP简要介绍\n02:47 安装 MCP Host（Cline）\n03:15 配置 Cline 用的 API Key\n06:01 第一个 MCP 问题\n06:31 概念解释：MCP Server 和 Tool\n09:13 配置 MCP Server\n14:19 使用 MCP Server\n15:24 MCP 交互流程详解\n1"
  },
  {
    "id": "bvid:BV1f94c6uEr3",
    "domain": "AI",
    "title": "【经验开源】AI 做动画视频完全指南：原理、技巧、Skill 一次给全",
    "url": "http://www.bilibili.com/video/av117546745397436",
    "source": "code秘密花园",
    "platform": "bilibili",
    "points": 319433,
    "published_at": "2026-11-02T12:10:06+00:00",
    "summary": "Skill 仓库：https://github.com/ConardLi/garden-skills\n\n用法：把上面的链接丢给你的 Agent，说一句「帮我安装 motion-showreel Skill」，然后直接提你的视频需求就可以啦！"
  },
  {
    "id": "bvid:BV1BvR1BtEFD",
    "domain": "AI",
    "title": "Vibe Coding纯小白教程：对AI说话就做出软件。手把手带你做出1个软件！",
    "url": "http://www.bilibili.com/video/av116521405780262",
    "source": "大牙大-",
    "platform": "bilibili",
    "points": 313428,
    "published_at": "2026-05-05T10:13:18+00:00",
    "summary": "🤔如果你最近也在想一件事：我一个完全不会代码的人，真的可以用 AI 为自己做出一个软件吗？\n🌟我的答案是：当然可以！\n\n📚我把自己这4个月Vibe Coding里最重要的经验，浓缩成了一次完整实操演示。\n不是只告诉你装什么工具，而是直接带你从0到1做出一个真正能运行的软件：怎么提第一次需求，怎么让AI稳定执行，怎么一步一步把项目推进下去。\n\n如果你刚开始对Vibe Coding感兴趣，那这条就是为"
  },
  {
    "id": "bvid:BV1qGc7zwEX6",
    "domain": "AI",
    "title": "史上最强 AI 编程工具Cursor来啦！Cursor保姆级使用教程！新手友好！看到就是赚到！！！",
    "url": "http://www.bilibili.com/video/av116061928226926",
    "source": "知名的阿呆同学",
    "platform": "bilibili",
    "points": 289921,
    "published_at": "2026-02-19T07:34:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1AHDuBoE2S",
    "domain": "AI",
    "title": "锐评vibe coding工具“从夯到拉”",
    "url": "http://www.bilibili.com/video/av116347090502349",
    "source": "布鲁歇一歇",
    "platform": "bilibili",
    "points": 271408,
    "published_at": "2026-04-04T15:19:25+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1bqx76wEUM",
    "domain": "AI",
    "title": "【经验开源】Opus 5.5 做的代码动画，DeepSeek 也能做！341 种风格提示词，全部免费送",
    "url": "http://www.bilibili.com/video/av117518459015253",
    "source": "俯仰观照",
    "platform": "bilibili",
    "points": 254680,
    "published_at": "2026-10-28T12:12:36+00:00",
    "summary": "先说一句：这期送的东西全部免费。请不要拿去包装了卖课，也不要包装成什么付费 skills 去卖——严令禁止。想分享给别人，也请免费分享。\n现在用代码做动画特别火，大家都在用 Opus 5.5，但很多人用不了、只能看。其实 DeepSeek 也能做。\n这期我把这段时间整理的 341 种代码动画风格全部摆出来：有一些是从网上拿的，很多是我自己整理、自己做出来、自己总结的。分成十类：我们自己用代码做的样"
  },
  {
    "id": "bvid:BV1uhVq69EVu",
    "domain": "AI",
    "title": "【2026最新Cursor使用教程】史上最强 AI 编程工具Cursor！Cursor保姆级使用教程！从入门到实战，零基础小白也能学会",
    "url": "http://www.bilibili.com/video/av116678943839396",
    "source": "有点子is丫",
    "platform": "bilibili",
    "points": 248249,
    "published_at": "2026-06-02T05:57:01+00:00",
    "summary": "【2026最新版】这绝对是B站讲的最好的Cursor全流程实战教程， 全程干货无废话，学完即就业！\n视频教程 附 所需源码 文档 软件"
  },
  {
    "id": "bvid:BV1e3t4etExj",
    "domain": "AI",
    "title": "手摸手的AI编程cursor实战【小白教程】",
    "url": "http://www.bilibili.com/video/av113148447169565",
    "source": "秋芝2046",
    "platform": "bilibili",
    "points": 240747,
    "published_at": "2024-09-17T01:00:00+00:00",
    "summary": "喜欢的朋友可以三连+关注～这对我真的很重要"
  },
  {
    "id": "bvid:BV1oG3w6wEZB",
    "domain": "AI",
    "title": "【Codex入门】10分钟速通Codex搞定Vibe Coding!",
    "url": "http://www.bilibili.com/video/av116992023462138",
    "source": "学姐潇潇",
    "platform": "bilibili",
    "points": 164702,
    "published_at": "2026-07-27T12:55:18+00:00",
    "summary": "因为我在刚开始的阶段，碰到了很多并不是零基础的教程，所以有了这期视频~"
  },
  {
    "id": "bvid:BV1VL3F6pE9K",
    "domain": "AI",
    "title": "0基础入门智能体agent测试：AI测试基础+AI智能体(Agent)测试从零入门全攻略，2026最新版！",
    "url": "http://www.bilibili.com/video/av116991151113881",
    "source": "黑马测试",
    "platform": "bilibili",
    "points": 132029,
    "published_at": "2026-07-27T09:19:37+00:00",
    "summary": "还在卷传统软件测试？2026年必学的AI智能体(Agent)测试来了！本期视频专为0基础小白打造，从软件测试基础讲起...若要本视频配套资源笔记可加up主企微（请看置顶留言最后一句话）。"
  },
  {
    "id": "bvid:BV1Qcg6zgEhU",
    "domain": "AI",
    "title": "【AI Agent实战】从零开始教你搭建Agent智能体，小白也能学会的保姆级教程！让你少走99%弯路！",
    "url": "http://www.bilibili.com/video/av114771105945944",
    "source": "讲AI的小坛",
    "platform": "bilibili",
    "points": 132008,
    "published_at": "2025-06-30T07:26:07+00:00",
    "summary": "【AI Agent实战】从零开始的智能体搭建，小白也能学会的保姆级教程！让你少走99%弯路，最简单易懂的大模型教程"
  },
  {
    "id": "bvid:BV1YP5W6ZEP9",
    "domain": "AI",
    "title": "VibeCoding就该这么做！",
    "url": "http://www.bilibili.com/video/av116552997276199",
    "source": "隔壁的程序员老王",
    "platform": "bilibili",
    "points": 127647,
    "published_at": "2026-05-14T09:00:00+00:00",
    "summary": "UV教程：https://www.bilibili.com/video/BV1Stwfe1E7s/\n代码及知识星球：https://t.zsxq.com/ubYr8"
  },
  {
    "id": "bvid:BV1rPWd6nEpP",
    "domain": "AI",
    "title": "如何用 AI 长期开发一个复杂项目",
    "url": "http://www.bilibili.com/video/av117603150336475",
    "source": "oil欧呦",
    "platform": "bilibili",
    "points": 97527,
    "published_at": "2026-11-12T11:11:57+00:00",
    "summary": "如何用 AI 长期开发一个复杂项目"
  },
  {
    "id": "bvid:BV1QuZAY2EW1",
    "domain": "AI",
    "title": "10 分钟！零基础彻底学会 Cursor AI 编程 | Cursor AI 编程｜Cursor 进阶技巧 | Cursor 开发小程序 | 小白 AI 编程",
    "url": "http://www.bilibili.com/video/av114246079809849",
    "source": "Geek4Fun",
    "platform": "bilibili",
    "points": 94437,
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
    "points": 90096,
    "published_at": "2025-11-12T12:31:09+00:00",
    "summary": "《Cursor快速入门到实战》带你全面掌握Cursor！从安装配置到Chat对话、规则、提示词模板，再到数据可视化、文档生成、游戏开发、智能助手、Figma联动实战，全流程提升AI编程与办公效率，轻松打造高效智能开发环境。"
  },
  {
    "id": "bvid:BV1hsKzzcEkz",
    "domain": "AI",
    "title": "十分钟Cursor教程！关于Cursor你可能不知道的事",
    "url": "http://www.bilibili.com/video/av114756006448971",
    "source": "GeekHour",
    "platform": "bilibili",
    "points": 83036,
    "published_at": "2025-06-28T10:12:00+00:00",
    "summary": "十分钟Cursor教程，视频中的资料可以关注同名gzh后下载！"
  },
  {
    "id": "bvid:BV17Lap6VEUr",
    "domain": "AI",
    "title": "【全80集】Vibe Coding 零基础入门到实战教程，由浅入深（全程干货）",
    "url": "http://www.bilibili.com/video/av117353572468721",
    "source": "数据拾光屋",
    "platform": "bilibili",
    "points": 82319,
    "published_at": "2026-10-02T09:25:00+00:00",
    "summary": "本套教程专门为零基础学员而制，全程干货无废话，喜欢的小伙伴记得点赞三连喔 ~"
  },
  {
    "id": "bvid:BV16LXjYHETR",
    "domain": "AI",
    "title": "🔥【Cursor保姆级教程】新手必问10大问题❗️手把手教你快速入门💻",
    "url": "http://www.bilibili.com/video/av114182812863204",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 66167,
    "published_at": "2025-03-18T09:55:27+00:00",
    "summary": "Cursor新手必问10大问题：\n一、免费和收费的区别是什么？\n二、只用cursor就能开发了吗？\n三、如何汉化以及插件的使用？\n四、怎么配置Rules？\n五、如何解决程序错误？\n六、claude -3.7- sonet 以及 claude -3.7- sonet-thinking 如何选择？\n七、Ask、Edit、Agent 三种模式的区别？\n八、如何进行代码回滚？\n九、cursor 降智了怎么"
  },
  {
    "id": "bvid:BV19ip56WE3u",
    "domain": "AI",
    "title": "「Vibe知识大赏」先赢一次丨无助不需要习得，赢才要习得",
    "url": "http://www.bilibili.com/video/av117419892807812",
    "source": "馒头你好香",
    "platform": "bilibili",
    "points": 63622,
    "published_at": "2026-10-11T02:25:22+00:00",
    "summary": "只要赢一次，赢的记忆会跟随你，战胜一个又一个困境。本视频由opus5.5制作。"
  },
  {
    "id": "bvid:BV1AfsMzGEcb",
    "domain": "AI",
    "title": "AI编程必学，规范(spec)驱动编程入门与实战",
    "url": "http://www.bilibili.com/video/av115404613616361",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 62882,
    "published_at": "2025-10-20T04:35:34+00:00",
    "summary": "本视频将从四个方面一起探讨规范编程在 AI 编程中的重要性。\n1、什么是规范(spec)驱动开发\n2、为什么要用规范（spec)进行开发\n3、怎么用 openspec 实现规范驱动\n4、什么情况下使用 spec 进行开发"
  },
  {
    "id": "bvid:BV12NK1zMESx",
    "domain": "AI",
    "title": "如何用Cursor开发大项目，全流程讲解，干货十足",
    "url": "http://www.bilibili.com/video/av114758657246726",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 61509,
    "published_at": "2025-06-28T02:37:22+00:00",
    "summary": "视频主题&amp;项目背景\n主题： 分享个人如何使用cursor 从0到1开发一个比较大的项目，使用的技术栈是vue+小程序+java\n项目\n一个B2B的订货商城及供应链全流程管理，包含的端有：\n小程序商城端\n供应商端\n仓储物流端\n司机配送端\n销售端\n后台管理系统\n以上小程序端都是使用webview的方式\n核心功能：\n商城的基本功能: 正逆向订单、商品、购物车、优惠券、积分、钱包、充值、工单等\n供"
  },
  {
    "id": "bvid:BV1gVCuzqEJi",
    "domain": "AI",
    "title": "服务器好像有点卡",
    "url": "http://www.bilibili.com/video/av117738307585458",
    "source": "穆安_杉田",
    "platform": "bilibili",
    "points": 57080,
    "published_at": "2026-12-06T08:03:52+00:00",
    "summary": "娱乐视频切勿当真"
  },
  {
    "id": "bvid:BV1wpxq6VEXx",
    "domain": "AI",
    "title": "【AI时代的STM32教程】AI Agent 初体验",
    "url": "http://www.bilibili.com/video/av117529699682124",
    "source": "keysking",
    "platform": "bilibili",
    "points": 54462,
    "published_at": "2026-10-30T11:52:06+00:00",
    "summary": "一句话，让 AI 帮我们完成第一个 STM32C5 程序！🚀\n本期我们一起认识 AI Agent，学习如何描述开发需求，并借助开源的 STM32C5DevSkills，让 AI 完成工程创建、芯片配置、代码编写和编译烧录，让律动小板上的小灯闪烁起来！\n也特别感谢 @意法半导体中国   对本系列教程的支持～下期我们再亲手走一遍开发流程，把 Agent 替我们完成的工作，一步步搞明白！"
  },
  {
    "id": "bvid:BV12Vctz3E8Z",
    "domain": "AI",
    "title": "用了三年AI后，我总结了高效使用AI的七个习惯【深度分享】",
    "url": "http://www.bilibili.com/video/av116051325026845",
    "source": "一启-AI",
    "platform": "bilibili",
    "points": 52113,
    "published_at": "2026-02-11T11:40:00+00:00",
    "summary": "这七个使用AI的习惯都是我的血泪教训，做成一期长视频，觉得有用的可以多多一键三连！"
  },
  {
    "id": "bvid:BV1hmb26ZEws",
    "domain": "AI",
    "title": "DeepSeek Harness 实测  Claude Code 对比后，梁神我错了 差距比我想的大",
    "url": "http://www.bilibili.com/video/av117100337236191",
    "source": "程序员晓刘",
    "platform": "bilibili",
    "points": 47000,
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
    "points": 44074,
    "published_at": "2026-05-07T23:56:28+00:00",
    "summary": "claude code 桌面端安装并且配置第三方api使用教程，想体验的尽早吧，因为这公司可能不知道哪天抽风就会禁用了！#claude #ai #人工智能 #agent"
  },
  {
    "id": "bvid:BV1BygA6KEAi",
    "domain": "AI",
    "title": "DeepSeek Harness + ComfyUI：Agent开始自己跑AI工作流了！",
    "url": "http://www.bilibili.com/video/av117093508910174",
    "source": "啦啦啦的小黄瓜",
    "platform": "bilibili",
    "points": 42865,
    "published_at": "2026-08-14T11:01:16+00:00",
    "summary": "小助理联系方式：zhuli240614\nComfyUI节点详解网址：uinodes.com，网站使用教程：\n[ComfyUI]全网最详细节点测试以及参数详解，近千节点持续更新，纯干货教程总结梳理。\n\nMiniMax Music3模型以及工作流：https://pan.quark.cn/s/f19f1109a481\n所有模型以及工作流分享：https://pan.quark.cn/s/ef8c640"
  },
  {
    "id": "bvid:BV1XiD5BQEAj",
    "domain": "AI",
    "title": "Claude Code 接入微信、一行命令把Claude Code装进微信、保姆级教程、微信支持Claude Code（cc-connect）远程开发",
    "url": "http://www.bilibili.com/video/av116350093694897",
    "source": "下班学AI",
    "platform": "bilibili",
    "points": 41837,
    "published_at": "2026-04-05T04:02:16+00:00",
    "summary": "【别再看电脑了！】一行命令，让Claude Code实现远程调用🔥\n还在守着电脑终端敲Prompt？太Low了！今天手把手教你用 cc-connect 把Claude Code接入即时通讯工具，实现远程开发。\n👉 本期视频你将学到：\n1️⃣ 一行命令极速部署，无需复杂后端\n2️⃣ 手机端直接操控：发语音、发文字，AI帮你写代码、修Bug\n3️⃣ 远程开发实战：躺在沙发上用手机调优项目\n从此手机就是"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 40863,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1sQaL6vEkb",
    "domain": "AI",
    "title": "小白向，ai入门第一课：agent的部署和使用！",
    "url": "http://www.bilibili.com/video/av117349378166797",
    "source": "沈三殊",
    "platform": "bilibili",
    "points": 36347,
    "published_at": "2026-09-28T15:30:36+00:00",
    "summary": "详细的agent部署介绍：https://pan.quark.cn/s/3846914c6da7\n欢迎来到ai的世界！！\n有疑问欢迎私信。"
  },
  {
    "id": "bvid:BV1TE19zfENz",
    "domain": "AI",
    "title": "2027 最新 WorkBuddy+Harness 搭建智能体工作台精讲，API 配置、工作流编排、自动化任务实战，7 天从入门到精通，附全套案例 + 配置模板",
    "url": "http://www.bilibili.com/video/av117704753159959",
    "source": "Agent官方课程",
    "platform": "bilibili",
    "points": 35161,
    "published_at": "2026-11-30T09:51:30+00:00",
    "summary": "从安装到实战，每一步都带实操。你不需要任何基础，跟着点就行。\n如果视频对你有用的话请 一键三联【长按点赞】支持一下UP哦，拜托，这对我真的很重要！"
  },
  {
    "id": "bvid:BV1kRW3zmEv8",
    "domain": "AI",
    "title": "【即梦AI】即梦Agent杀疯了！8种玩法带你速通即梦Agent智能体模式，赶紧来学！",
    "url": "http://www.bilibili.com/video/av115229962798190",
    "source": "AI漫剧全套教程",
    "platform": "bilibili",
    "points": 31037,
    "published_at": "2025-09-19T08:17:20+00:00",
    "summary": "即梦手册、AI绘画资料、系统学习AIGC请戳：https://www.bilibili.com/read/cv41224312"
  },
  {
    "id": "bvid:BV1B97868EZK",
    "domain": "AI",
    "title": "Claude Code全流程开发实战丨MCP实战、Skills+Agent多工具协作、AI编程、自动化工作流、私有化部署、转行AI岗",
    "url": "http://www.bilibili.com/video/av116810192131401",
    "source": "博学谷",
    "platform": "bilibili",
    "points": 28750,
    "published_at": "2026-06-25T10:11:09+00:00",
    "summary": "视频配套资源领取方式戳：https://www.bilibili.com/opus/1217780115004456969\n或关注【博学谷】公综号回复关键词领取：260625\n学完本课程，你将能够独立完成AI Agent 研发与落地：深度掌握 Claude Code 辅助编程、Skill 技能包编排与 MCP 协议集成打通私有系统连接的“桥梁”，并能学会私有化部署。最终凭借“AI Coding 重"
  },
  {
    "id": "bvid:BV1spTy6DEb4",
    "domain": "AI",
    "title": "Claude code接管科研全流程：cc-kaiti 带你从 0 走到开题报告和答辩 PPT",
    "url": "http://www.bilibili.com/video/av116866278233889",
    "source": "做科研的大师兄",
    "platform": "bilibili",
    "points": 26948,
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
    "points": 2871,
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
    "points": 1715,
    "published_at": "2026-11-23T14:01:23+00:00",
    "summary": ""
  },
  {
    "id": "hn:50698903",
    "domain": "AI 算力 / 半导体",
    "title": "Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs",
    "url": "https://github.com/QuixiAI/nvdriver",
    "source": "rreyes1979",
    "platform": "hackernews",
    "points": 955,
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
    "points": 681,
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
    "points": 568,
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
    "points": 378,
    "published_at": "2026-11-29T16:24:27+00:00",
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
    "id": "hn:50690625",
    "domain": "AI 算力 / 半导体",
    "title": "Four federal cases trace $974M in Nvidia chips and servers to China",
    "url": "https://ailately.com/articles/chip-smuggling-route-to-china",
    "source": "ryanedennis",
    "platform": "hackernews",
    "points": 337,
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
    "points": 290,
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
    "id": "hn:50767641",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Delays Quarterly Report Due to Material Weaknesses in Internal Controls",
    "url": "https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645",
    "source": "recsv-heredoc",
    "platform": "hackernews",
    "points": 216,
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
    "id": "hn:50754174",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia CEO faces ridicule and rebuke from both parties over affair scandal",
    "url": "https://www.reuters.com/world/china/us-senators-grill-nvidia-ceo-jensen-huang-over-china-first-public-hearing-2026-12-03/",
    "source": "JumpCrisscross",
    "platform": "hackernews",
    "points": 59,
    "published_at": "2026-12-03T23:44:49+00:00",
    "summary": ""
  },
  {
    "id": "hn:50792257",
    "domain": "AI 算力 / 半导体",
    "title": "The Nvidia Trainwreck",
    "url": "https://www.youtube.com/watch?v=e0gg-QU7tTo",
    "source": "Betelbuddy",
    "platform": "hackernews",
    "points": 23,
    "published_at": "2026-12-07T07:28:53+00:00",
    "summary": ""
  },
  {
    "id": "hn:50776695",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia delays quarterly report, says PwC audit no longer reliable",
    "url": "https://www.afr.com/world/north-america/nvidia-delays-quarterly-report-says-pwc-audit-no-longer-reliable-20261205-p61k21",
    "source": "onemoresoop",
    "platform": "hackernews",
    "points": 17,
    "published_at": "2026-12-05T19:04:37+00:00",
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
    "id": "rss:https://www.eetimes.com/why-sk-hynix-shelved-plan-to-build-nand-fab-in-new-york/",
    "domain": "AI 算力 / 半导体",
    "title": "Why SK Hynix Shelved Plan to Build NAND Fab in New York",
    "url": "https://www.eetimes.com/why-sk-hynix-shelved-plan-to-build-nand-fab-in-new-york/",
    "source": "Majeed Ahmad",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T08:52:07+00:00",
    "summary": "Memory market dynamics and geopolitics seem to have played a vital role in the cancellation of a $45 billion memory fab project. The post Why SK Hynix Shelved Plan to Build NAND Fab in New York appear"
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/cpus/intel-lists-hyper-threading-bug-as-no-fix-for-12th-13th-and-14th-gen-core-cpus-an-abnormal-thread-delay-can-cause-unexpected-behavior-but-a-bios-update-may-mitigate-it",
    "domain": "AI 算力 / 半导体",
    "title": "Intel lists Hyper-Threading bug as 'No Fix' for 12th, 13th, and 14th Gen Core CPUs",
    "url": "https://www.tomshardware.com/pc-components/cpus/intel-lists-hyper-threading-bug-as-no-fix-for-12th-13th-and-14th-gen-core-cpus-an-abnormal-thread-delay-can-cause-unexpected-behavior-but-a-bios-update-may-mitigate-it",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T12:50:00+00:00",
    "summary": "Intel marks a Hyper-Threading erratum on 12th, 13th and 14th Gen Core and some Core Ultra CPUs as “No Fix.”"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/dev-let-claude-fly-a-usd100-sensorless-drone-with-no-floor-plan-to-find-a-hidden-picture-5-6-second-ai-thinking-time-slows-each-step-to-9-seconds",
    "domain": "AI 算力 / 半导体",
    "title": "Dev let Claude fly a $100 sensorless drone with no floor plan to find a hidden picture",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/dev-let-claude-fly-a-usd100-sensorless-drone-with-no-floor-plan-to-find-a-hidden-picture-5-6-second-ai-thinking-time-slows-each-step-to-9-seconds",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T12:25:00+00:00",
    "summary": "Developer Oleksandr Gorpynich had Anthropic’s Claude fly a Ryze Tello drone through a doorway to find a picture on a wall."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/remember-his-face-tsmc-leader-puts-ceos-of-asml-lam-research-and-applied-materials-on-the-spot-for-global-compute-shortage-points-out-that-fab-chipmaking-tool-shortages-are-root-cause-of-maxed-out-wafer-supply",
    "domain": "AI 算力 / 半导体",
    "title": "'Remember his face': TSMC leader puts CEOs of ASML, Lam Research, and Applied Materials on the spot for global compute shortage",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/remember-his-face-tsmc-leader-puts-ceos-of-asml-lam-research-and-applied-materials-on-the-spot-for-global-compute-shortage-points-out-that-fab-chipmaking-tool-shortages-are-root-cause-of-maxed-out-wafer-supply",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T12:03:08+00:00",
    "summary": "C.C. Wei walks into a room full of customers and tool CEOs and says, 'I have good news and bad news. The bad news is we have no extra wafers. The good news is, you are all here, so now everyone knows "
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/save-usd412-on-an-1080p-gaming-pc-with-an-rtx-5060-and-32gb-ram-now-usd1-187-extra-5-percent-off-the-sale-price-on-this-budget-friendly-abs-cyclone-machine-with-a-10-core-intel-cpu-and-1tb-ssd",
    "domain": "AI 算力 / 半导体",
    "title": "Save $412 on an 1080p gaming PC with a RTX 5060 and 32GB RAM, now $1,187",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/save-usd412-on-an-1080p-gaming-pc-with-an-rtx-5060-and-32gb-ram-now-usd1-187-extra-5-percent-off-the-sale-price-on-this-budget-friendly-abs-cyclone-machine-with-a-10-core-intel-cpu-and-1tb-ssd",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T11:47:05+00:00",
    "summary": "This pre-built ABS rig comes with a ten-core Intel Core i5-14400F CPU, an Nvidia GeForce RTX 5060 GPU, a 1TB SSD, and 32GB of RAM for $1,187.49."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/hdds/japanese-researchers-use-ai-to-discover-new-materials-for-60tb-hard-drives-in-just-14-experiments-machine-learning-sifts-480-combinations-for-over-3-tbit-in2-magnetic-media",
    "domain": "AI 算力 / 半导体",
    "title": "Japanese researchers use AI to discover new materials for 60TB+ hard drives in just 14 experiments",
    "url": "https://www.tomshardware.com/pc-components/hdds/japanese-researchers-use-ai-to-discover-new-materials-for-60tb-hard-drives-in-just-14-experiments-machine-learning-sifts-480-combinations-for-over-3-tbit-in2-magnetic-media",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T10:30:00+00:00",
    "summary": "How AI can help to identify the right materials for next generation of hard drives."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/amds-upcoming-fsr-diamond-might-compete-with-dlss-5-amd-wants-to-give-gamers-affordable-photorealism-potentially-offering-neural-rendering-to-older-gpus",
    "domain": "AI 算力 / 半导体",
    "title": "AMD’s upcoming FSR Diamond might compete with DLSS 5",
    "url": "https://www.tomshardware.com/pc-components/gpus/amds-upcoming-fsr-diamond-might-compete-with-dlss-5-amd-wants-to-give-gamers-affordable-photorealism-potentially-offering-neural-rendering-to-older-gpus",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T10:00:00+00:00",
    "summary": "AMD's FSR Diamond potentially competes with DLSS 5 with neural rendering; let's hope it isn't as horrifying as DLSS 5's first impressions."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/at-least-300-companies-routed-usd108-million-in-nvidia-gpus-to-russia-despite-sanctions-chips-later-found-in-ai-drones-and-cruise-missiles-jetson-chips-discovered-in-wreckage",
    "domain": "AI 算力 / 半导体",
    "title": "At least 300 companies routed $108 million in Nvidia GPUs to Russia despite sanctions",
    "url": "https://www.tomshardware.com/tech-industry/policy/at-least-300-companies-routed-usd108-million-in-nvidia-gpus-to-russia-despite-sanctions-chips-later-found-in-ai-drones-and-cruise-missiles-jetson-chips-discovered-in-wreckage",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T16:06:54+00:00",
    "summary": "Over 300 companies have sent Nvidia chips into Russia, although most of them have only exported the products once."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/gaming-headsets/edifier-hecate-g5-max-review",
    "domain": "AI 算力 / 半导体",
    "title": "Edifier Hecate G5 Max review: Battery for weeks",
    "url": "https://www.tomshardware.com/peripherals/gaming-headsets/edifier-hecate-g5-max-review",
    "source": "Christopher Coke",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T16:00:00+00:00",
    "summary": "The Edifier Hecate G5 Max offers quality sound and a giant battery at a reasonable price."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/drones/u-s-nuclear-missile-base-orders-seven-dji-drones-despite-pentagon-ban-procurement-officer-wanted-specific-chinese-brand-to-make-up-red-force-for-counter-uas-training",
    "domain": "AI 算力 / 半导体",
    "title": "U.S. nuclear missile base orders seven DJI drones despite Pentagon ban",
    "url": "https://www.tomshardware.com/tech-industry/drones/u-s-nuclear-missile-base-orders-seven-dji-drones-despite-pentagon-ban-procurement-officer-wanted-specific-chinese-brand-to-make-up-red-force-for-counter-uas-training",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T15:05:00+00:00",
    "summary": "The USAF will use the DJI drones to familiarize its security forces with their RF signature and flight characteristics."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/wearable-tech/wrist-mounted-radar-turns-your-forearm-into-a-multi-finger-force-sensitive-trackpad-millimeter-wave-radar-fits-in-a-4-to-5mm-watch-bezel-achieves-over-92-percent-gesture-accuracy-after-a-4-minute-ai-calibration",
    "domain": "AI 算力 / 半导体",
    "title": "Wrist-mounted radar turns your forearm into a multi-finger, force-sensitive trackpad",
    "url": "https://www.tomshardware.com/peripherals/wearable-tech/wrist-mounted-radar-turns-your-forearm-into-a-multi-finger-force-sensitive-trackpad-millimeter-wave-radar-fits-in-a-4-to-5mm-watch-bezel-achieves-over-92-percent-gesture-accuracy-after-a-4-minute-ai-calibration",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T14:40:00+00:00",
    "summary": "A new device called the EpiPad allows users to interact with their forearms for device control."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/pc-gaming/steam-game-lets-you-build-your-own-gpu-from-scratch-title-turns-engineering-problems-into-a-factory-simulation-while-teaching-you-about-logic",
    "domain": "AI 算力 / 半导体",
    "title": "Steam game lets you build your own GPU from scratch",
    "url": "https://www.tomshardware.com/video-games/pc-gaming/steam-game-lets-you-build-your-own-gpu-from-scratch-title-turns-engineering-problems-into-a-factory-simulation-while-teaching-you-about-logic",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T14:20:41+00:00",
    "summary": "It's an engineering game, a puzzle game, a logic game, a systems optimization game, and a factory simulation game, all in one."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/homemade-pentium-pro-class-pc-released-for-xilinx-fpga-users-z86-pc-platform-demonstrated-running-windows-95-nt-4-and-quake",
    "domain": "AI 算力 / 半导体",
    "title": "Homemade Pentium Pro-class PC released for Xilinx FPGA users",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/homemade-pentium-pro-class-pc-released-for-xilinx-fpga-users-z86-pc-platform-demonstrated-running-windows-95-nt-4-and-quake",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T13:05:00+00:00",
    "summary": "An entire late-90s Pentium Pro-class PC has been built for users of Xilinx UltraScale+ FPGA boards."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/enthusiast-showcases-their-lavish-100-graphics-card-collection-shelves-of-gpus-span-every-era-with-3dfx-ati-amd-intel-and-nvidia-samples",
    "domain": "AI 算力 / 半导体",
    "title": "Enthusiast showcases their lavish 100+ graphics card collection",
    "url": "https://www.tomshardware.com/pc-components/gpus/enthusiast-showcases-their-lavish-100-graphics-card-collection-shelves-of-gpus-span-every-era-with-3dfx-ati-amd-intel-and-nvidia-samples",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T12:44:33+00:00",
    "summary": "Graphics card collector Ornstein6990 has an enviable collection of boards, and doesn’t shy away from showcasing all 100+ of them."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpu-drivers/windows-is-getting-the-open-source-nvidia-gpu-driver-that-unlocks-huge-performance-gains-and-locked-features-in-linux-targets-desktop-and-gaming-use-while-unlocking-software-limitations",
    "domain": "AI 算力 / 半导体",
    "title": "Windows is getting the open-source Nvidia GPU driver that unlocks huge performance gains and locked features in Linux",
    "url": "https://www.tomshardware.com/pc-components/gpu-drivers/windows-is-getting-the-open-source-nvidia-gpu-driver-that-unlocks-huge-performance-gains-and-locked-features-in-linux-targets-desktop-and-gaming-use-while-unlocking-software-limitations",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T12:00:00+00:00",
    "summary": "Open-source Nvidia GPU driver on Linux gets a Windows fork focused on desktop and gaming use."
  },
  {
    "id": "rss:https://www.tomshardware.com/service-providers/tv-providers/researcher-exposes-how-hisense-smart-tvs-fingerprint-what-you-watch-every-2-7-seconds-from-ps5-games-to-google-tv-even-with-personalized-ads-disabled-units-send-72-bit-audio-codes-and-permanent-device-ids-to-nexxen",
    "domain": "AI 算力 / 半导体",
    "title": "Researcher exposes how Hisense smart TVs fingerprint what you watch every 2.7 seconds, from PS5 games to Google TV",
    "url": "https://www.tomshardware.com/service-providers/tv-providers/researcher-exposes-how-hisense-smart-tvs-fingerprint-what-you-watch-every-2-7-seconds-from-ps5-games-to-google-tv-even-with-personalized-ads-disabled-units-send-72-bit-audio-codes-and-permanent-device-ids-to-nexxen",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T11:30:00+00:00",
    "summary": "It only needs a few seconds of audio to figure out what's on your screen."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/console-gaming/taiwan-flag-in-a-gta-6-auto-shop-angers-chinese-gamers-state-media-outlet-global-times-criticizes-a-game-thats-illegal-to-purchase-or-play-in-china",
    "domain": "AI 算力 / 半导体",
    "title": "Taiwan flag in a GTA 6 auto shop angers Chinese gamers",
    "url": "https://www.tomshardware.com/video-games/console-gaming/taiwan-flag-in-a-gta-6-auto-shop-angers-chinese-gamers-state-media-outlet-global-times-criticizes-a-game-thats-illegal-to-purchase-or-play-in-china",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T11:00:00+00:00",
    "summary": "Chinese gamers, who officially do not have access to the GTA franchise because it's not licensed in China, are complaining about the presence of a Taiwanese flag in a minor auto shop in Vice City."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ssds/best-buy-accused-of-taking-4tb-samsung-ssd-during-laptop-warranty-repair-customer-files-police-report-over-missing-hardware",
    "domain": "AI 算力 / 半导体",
    "title": "Best Buy accused of taking 4TB Samsung SSD during laptop warranty repair",
    "url": "https://www.tomshardware.com/pc-components/ssds/best-buy-accused-of-taking-4tb-samsung-ssd-during-laptop-warranty-repair-customer-files-police-report-over-missing-hardware",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T21:00:00+00:00",
    "summary": "The laptop owner claims the Best Buy repair center replaced their 4TB Samsung SSD with an OEM 1TB drive, when it was submitted for repairs."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/gaming-chairs/corsair-tc80-gaming-chair-review",
    "domain": "AI 算力 / 半导体",
    "title": "Corsair TC80 Gaming Chair Review: A balance of affordability and comfort",
    "url": "https://www.tomshardware.com/peripherals/gaming-chairs/corsair-tc80-gaming-chair-review",
    "source": "Matt Keith",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T16:13:39+00:00",
    "summary": "The Corsair TC80 Gaming Chair is a budget-friendly option that prioritizes comfort over features."
  },
  {
    "id": "rss:https://www.tomshardware.com/laptops/gaming-laptops/best-buy-slashes-usd890-off-the-rtx-5070-powered-hp-hyperx-omen-15-gaming-laptop-16-core-ryzen-9-8940hx-180-hz-2-5k-display-and-upgradeable-memory",
    "domain": "AI 算力 / 半导体",
    "title": "Best Buy slashes $890 off the RTX 5070-powered HP HyperX Omen 15 gaming laptop — 16-core Ryzen 9 8940HX, 180 Hz 2.5K display, and upgradeable memory",
    "url": "https://www.tomshardware.com/laptops/gaming-laptops/best-buy-slashes-usd890-off-the-rtx-5070-powered-hp-hyperx-omen-15-gaming-laptop-16-core-ryzen-9-8940hx-180-hz-2-5k-display-and-upgradeable-memory",
    "source": "Kunal Khullar",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T15:11:20+00:00",
    "summary": "The HP HyperX Omen 15 combines a 16-core Ryzen 9 processor, RTX 5070 graphics, and an 180 Hz 2.5K display to deliver a compelling gaming experience."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/dev-revamps-45-year-old-dos-and-windows-3-1-with-drivers-that-support-modern-audio-disks-and-usb-on-new-systems-adds-nvme-usb4-thunderbolt-intel-hd-audio-and-blu-ray-udf-support",
    "domain": "AI 算力 / 半导体",
    "title": "Dev revamps 45-year-old DOS and Windows 3.1 with drivers that support modern audio, disks, and USB",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/dev-revamps-45-year-old-dos-and-windows-3-1-with-drivers-that-support-modern-audio-disks-and-usb-on-new-systems-adds-nvme-usb4-thunderbolt-intel-hd-audio-and-blu-ray-udf-support",
    "source": "Zak Killian",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T14:47:15+00:00",
    "summary": "Developer ages2001's WINDRV makes running old Windows on new hardware a much less painful proposition, adding support for modern storage, audio, and input devices to the old OSes."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/space/chinas-scientific-satellite-reportedly-tried-to-shoot-down-a-ground-launched-missile-with-a-projectile-shot-from-space-attempted-a-bullet-hitting-a-bullet-missile-intercept-from-orbit-u-s-officials-call-it-a-system-of-many-targets",
    "domain": "AI 算力 / 半导体",
    "title": "China’s ‘scientific’ satellite reportedly tried to shoot down a ground-launched missile with a projectile shot from space",
    "url": "https://www.tomshardware.com/tech-industry/space/chinas-scientific-satellite-reportedly-tried-to-shoot-down-a-ground-launched-missile-with-a-projectile-shot-from-space-attempted-a-bullet-hitting-a-bullet-missile-intercept-from-orbit-u-s-officials-call-it-a-system-of-many-targets",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T14:06:03+00:00",
    "summary": "Beijing claims that the Shiyan-33 is for \"scientific experiments related to space environment exploration.\""
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/score-a-3d-printer-for-as-low-as-usd199-before-the-holidays-thanks-to-these-huge-winter-sale-discounts-bargain-deals-on-bambu-lab-elegoo-and-creality-printers-with-filament-and-resin-models-and-consumables-on-sale",
    "domain": "AI 算力 / 半导体",
    "title": "Score a 3D printer for as low as $199 before the holidays, thanks to these huge winter sale discounts",
    "url": "https://www.tomshardware.com/3d-printing/score-a-3d-printer-for-as-low-as-usd199-before-the-holidays-thanks-to-these-huge-winter-sale-discounts-bargain-deals-on-bambu-lab-elegoo-and-creality-printers-with-filament-and-resin-models-and-consumables-on-sale",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T13:00:00+00:00",
    "summary": "Pick up a bargain 3D printer, thanks to these big discounts on resin and filament 3DP models from big names like Creality, Elegoo, Prusa and more."
  },
  {
    "id": "hn:50768190",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia NT-10Q",
    "url": "https://www.sec.gov/Archives/edgar/data/1045810/000104581026000095/q3fy27nt10-q.htm",
    "source": "petethomas",
    "platform": "hackernews",
    "points": 20,
    "published_at": "2026-12-04T23:12:54+00:00",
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
    "id": "hn:50768492",
    "domain": "AI 算力 / 半导体",
    "title": "Odds that Jensen Huang departs Nvidia again rise after congressional testimony",
    "url": "https://www.cnbc.com/2026/12/04/odds-jensen-huang-departs-nvidia-again-rise-after-testimony.html",
    "source": "MilnerRoute",
    "platform": "hackernews",
    "points": 19,
    "published_at": "2026-12-04T23:48:09+00:00",
    "summary": ""
  },
  {
    "id": "hn:50767861",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia finds 'material weakness' in controls over financial reporting",
    "url": "https://www.ft.com/content/5b6c122b-1b13-4d06-8f4e-b43705b68803",
    "source": "JumpCrisscross",
    "platform": "hackernews",
    "points": 19,
    "published_at": "2026-12-04T22:35:46+00:00",
    "summary": ""
  },
  {
    "id": "hn:50706892",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia says more than 200k GPUs to be deployed at AI sites in Israel by 2030",
    "url": "https://www.reuters.com/world/middle-east/nvidia-says-more-than-200000-gpus-be-deployed-ai-sites-israel-by-2030-2026-11-30/",
    "source": "tartoran",
    "platform": "hackernews",
    "points": 37,
    "published_at": "2026-11-30T21:43:30+00:00",
    "summary": ""
  },
  {
    "id": "rss:https://www.eetimes.com/teaching-robots-to-read-the-room/",
    "domain": "AI 算力 / 半导体",
    "title": "Teaching Robots to Read the Room",
    "url": "https://www.eetimes.com/teaching-robots-to-read-the-room/",
    "source": "Rebecca Pool",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T23:00:00+00:00",
    "summary": "From recognizing gestures to mastering conversation, researchers are giving robots the social intelligence they need to become welcome company, rather than tolerated tools. The post Teaching Robots to"
  },
  {
    "id": "rss:https://www.eetimes.com/building-smarter-more-efficient-amrs-with-integrated-ai-compute-and-software/",
    "domain": "AI 算力 / 半导体",
    "title": "Building Smarter, More Efficient AMRs with Integrated AI Compute and Software",
    "url": "https://www.eetimes.com/building-smarter-more-efficient-amrs-with-integrated-ai-compute-and-software/",
    "source": "David Olsen, Senior Manager, Product Marketing, SiMa.ai",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T15:00:00+00:00",
    "summary": "As autonomous mobile robots (AMRs) move into increasingly dynamic and unstructured environments, traditional navigation systems face growing challenges in interpreting their surroundings and respondin"
  },
  {
    "id": "rss:https://www.eetimes.com/u-s-manufacturing-activity-sustains-expansion-in-november/",
    "domain": "AI 算力 / 半导体",
    "title": "U.S. Manufacturing Activity Sustains Expansion in November",
    "url": "https://www.eetimes.com/u-s-manufacturing-activity-sustains-expansion-in-november/",
    "source": "News Desk",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T14:26:55+00:00",
    "summary": "Manufacturing hiring and new orders accelerate in November, keeping industrial growth steady. The post U.S. Manufacturing Activity Sustains Expansion in November appeared first on EE Times."
  },
  {
    "id": "rss:https://www.eetimes.com/advanced-packaging-and-ai-chips-drive-materials-innovation/",
    "domain": "AI 算力 / 半导体",
    "title": "Advanced Packaging and AI Chips Drive Materials Innovation",
    "url": "https://www.eetimes.com/advanced-packaging-and-ai-chips-drive-materials-innovation/",
    "source": "Merck KGaA, Darmstadt, Germany",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T08:52:11+00:00",
    "summary": "AI chip demand, advanced packaging and faster materials development are reshaping Merck KGaA, Darmstadt, Germany's semiconductor technology strategy. The post Advanced Packaging and AI Chips Drive Mat"
  },
  {
    "id": "rss:https://www.eetimes.com/clouds-over-quantum-security-the-dutch-bid-to-make-satellite-qkd-useful/",
    "domain": "AI 算力 / 半导体",
    "title": "Clouds Over Quantum Security: The Dutch Bid to Make Satellite QKD Useful",
    "url": "https://www.eetimes.com/clouds-over-quantum-security-the-dutch-bid-to-make-satellite-qkd-useful/",
    "source": "Pat Brans",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-04T08:39:28+00:00",
    "summary": "Experts from TNO and SES offer perspectives on satellite quantum key distribution. Security, cost, and customer demand remain open questions. The post Clouds Over Quantum Security: The Dutch Bid to Ma"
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
    "id": "hn:50687973",
    "domain": "大厂 AI 动态",
    "title": "Google account banned due to Gemini usage?",
    "url": "https://twitter.com/complex_maths/status/2126864616538165581",
    "source": "tarr11",
    "platform": "hackernews",
    "points": 597,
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
    "points": 581,
    "published_at": "2026-12-02T08:41:23+00:00",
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
    "id": "hn:50657265",
    "domain": "大厂 AI 动态",
    "title": "AMD-specific fork of llama.cpp",
    "url": "https://devnull.land/amd-specific-llama-cpp",
    "source": "julianlam",
    "platform": "hackernews",
    "points": 451,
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
    "id": "hn:50707490",
    "domain": "大厂 AI 动态",
    "title": "Homomorphic encrypted Llama 3.1 8B at 1.7 tokens per second",
    "url": "https://bel.belfortlabs.com/",
    "source": "solyin",
    "platform": "hackernews",
    "points": 264,
    "published_at": "2026-11-30T22:27:19+00:00",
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
    "id": "hn:50785466",
    "domain": "大厂 AI 动态",
    "title": "Mid-conversation system instructions in the Gemini API",
    "url": "https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/",
    "source": "gmays",
    "platform": "hackernews",
    "points": 98,
    "published_at": "2026-12-06T17:08:35+00:00",
    "summary": ""
  },
  {
    "id": "hn:50731215",
    "domain": "大厂 AI 动态",
    "title": "Finding faster quantum algorithms with agents and formal verification",
    "url": "https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/",
    "source": "rbanffy",
    "platform": "hackernews",
    "points": 140,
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
    "id": "hn:50774037",
    "domain": "大厂 AI 动态",
    "title": "Qe – Qwen3.8-Flash-Next wrote its own inference engine, 2x llama.cpp",
    "url": "https://github.com/haschka/qe",
    "source": "haschka",
    "platform": "hackernews",
    "points": 40,
    "published_at": "2026-12-05T14:41:55+00:00",
    "summary": ""
  },
  {
    "id": "hn:50780801",
    "domain": "大厂 AI 动态",
    "title": "Google Antigravity hits 5M weekly users and resets Gemini quotas",
    "url": "https://koody.co.uk/us-markets/google-antigravity-gemini-quota-reset",
    "source": "Bitvexel",
    "platform": "hackernews",
    "points": 39,
    "published_at": "2026-12-06T03:58:14+00:00",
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
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1049105/shrek-5-dragon-ai-paranoia",
    "domain": "大厂 AI 动态",
    "title": "Welcome to the age of AI paranoia",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1049105/shrek-5-dragon-ai-paranoia",
    "source": "Charles Pulliam-Moore",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T12:30:00+00:00",
    "summary": "Hollywood has increasingly embraced AI, but many people have made it clear that they won't support entertainment that in any way uses machine-generated assets, which is probably why many studios aren'"
  },
  {
    "id": "rss:https://www.theverge.com/transportation/1051133/tesla-and-spacex-give-up-on-their-mega-merger",
    "domain": "大厂 AI 动态",
    "title": "Tesla and SpaceX give up on their mega merger",
    "url": "https://www.theverge.com/transportation/1051133/tesla-and-spacex-give-up-on-their-mega-merger",
    "source": "Dominic Preston",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T12:14:03+00:00",
    "summary": "Tesla and SpaceX have ended talks on a possible merger, leaving Elon Musk's companies separate for now. Musk, who serves as CEO of both companies, had previously called the merger \"a good idea,\" but a"
  },
  {
    "id": "rss:https://www.theverge.com/entertainment/1037525/gta-6-details-hand-holding-coffee",
    "domain": "大厂 AI 动态",
    "title": "The biggest game of the year is made up of the tiniest details",
    "url": "https://www.theverge.com/entertainment/1037525/gta-6-details-hand-holding-coffee",
    "source": "Andrew Webster",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T12:00:00+00:00",
    "summary": "There is a lot you can do in Grand Theft Auto VI, and the game tracks much of it. So far during my time in Vice City I've died 30 times (twice from exploding), sold more than $10,000 worth of illegal "
  },
  {
    "id": "rss:https://www.theverge.com/entertainment/1051110/beyond-the-spider-verses-first-trailer-asks-what-makes-miles-a-hero",
    "domain": "大厂 AI 动态",
    "title": "Beyond the Spider-Verse’s first trailer asks what makes Miles a hero",
    "url": "https://www.theverge.com/entertainment/1051110/beyond-the-spider-verses-first-trailer-asks-what-makes-miles-a-hero",
    "source": "Dominic Preston",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T09:00:02+00:00",
    "summary": "The first trailer for Spider-Man: Beyond the Spider-Verse has arrived, and instead of focusing on the film's sprawling multiverse of Spider-Men, it's more interested in what happens when Miles Morales"
  },
  {
    "id": "rss:https://www.theverge.com/policy/1051105/trump-tiktok-settlement-fund-dc-makeover",
    "domain": "大厂 AI 动态",
    "title": "Trump reportedly used TikTok settlement to fund DC arch and ballroom projects",
    "url": "https://www.theverge.com/policy/1051105/trump-tiktok-settlement-fund-dc-makeover",
    "source": "Terrence O’Brien",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-07T01:05:21+00:00",
    "summary": "The New York Times is reporting that the Trump administration used $300 million from the TikTok settlement to fund its dramatic remaking of DC, including the stalled arch project and the White House b"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1051081/apple-ai-agent-app-store",
    "domain": "大厂 AI 动态",
    "title": "Apple could build an App Store for AI agents",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1051081/apple-ai-agent-app-store",
    "source": "Terrence O’Brien",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T19:11:59+00:00",
    "summary": "We know Apple is racing to turn Siri into a fully agentic AI chatbot and is working to integrate it with third-party services. There had been speculation that those third-party extensions could get th"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1051076/the-uncredited-father-of-the-cd-has-died",
    "domain": "大厂 AI 动态",
    "title": "The uncredited father of the CD has died",
    "url": "https://www.theverge.com/tech/1051076/the-uncredited-father-of-the-cd-has-died",
    "source": "Terrence O’Brien",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T18:25:27+00:00",
    "summary": "James T. Russell conceived the idea of replacing the phonograph needle with a beam of light and storing music digitally as far back as 1964. He even developed an error correction process that could go"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1051064/youtube-demonetizing-ai-music",
    "domain": "大厂 AI 动态",
    "title": "YouTube is demonetizing AI music",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1051064/youtube-demonetizing-ai-music",
    "source": "Terrence O’Brien",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T16:21:15+00:00",
    "summary": "YouTube is demonetizing AI-generated music across its platforms. The move comes after other streaming platforms including Tidal and Deezer have taken steps to remove most fully AI-generated music from"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1050996/framework-laptop-12-fedora-linux-intel-wildcat-lake-8gb-review",
    "domain": "大厂 AI 动态",
    "title": "Framework’s Laptop 12 is still flawed but it’s more fun with Linux",
    "url": "https://www.theverge.com/tech/1050996/framework-laptop-12-fedora-linux-intel-wildcat-lake-8gb-review",
    "source": "Antonio G. Di Benedetto",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T14:00:00+00:00",
    "summary": "From the modular ports to the easy repairs and upgradeability, using a Framework laptop always feels a little special. But that sense of empowerment you feel can be offset a bit by Windows 11. Windows"
  },
  {
    "id": "rss:https://www.theverge.com/column/1050556/year-recaps-spotify-apple-dunkin-too-many",
    "domain": "大厂 AI 动态",
    "title": "There are too many yearly app recaps",
    "url": "https://www.theverge.com/column/1050556/year-recaps-spotify-apple-dunkin-too-many",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T13:00:00+00:00",
    "summary": "This is The Stepback, a weekly newsletter breaking down one essential story from the tech world. For more on tech trends, follow Emma Roth. The Stepback arrives in our subscribers' inboxes at 8AM ET. "
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/06/vibe-coding-startup-anything-shuts-down-its-ai-app-builder-a-year-after-reaching-100m-valuation/",
    "domain": "大厂 AI 动态",
    "title": "Vibe-coding startup Anything shuts down its AI app builder a year after reaching $100M valuation",
    "url": "https://techcrunch.com/2026/12/06/vibe-coding-startup-anything-shuts-down-its-ai-app-builder-a-year-after-reaching-100m-valuation/",
    "source": "Jagmeet Singh",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T21:42:49+00:00",
    "summary": "Anything is recommending that its app-building customers migrate to rival Replit."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/06/snl-lampoons-the-bipartisan-whoopass-of-jensen-huangs-senate-hearing/",
    "domain": "大厂 AI 动态",
    "title": "SNL lampoons the ‘bipartisan whoopass’ of Jensen Huang’s Senate hearing",
    "url": "https://techcrunch.com/2026/12/06/snl-lampoons-the-bipartisan-whoopass-of-jensen-huangs-senate-hearing/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T21:03:40+00:00",
    "summary": "This was probably inevitable."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/06/attorney-general-todd-blanche-doesnt-think-nvidia-committed-any-crimes/",
    "domain": "大厂 AI 动态",
    "title": "Attorney General Todd Blanche doesn’t think Nvidia committed any crimes",
    "url": "https://techcrunch.com/2026/12/06/attorney-general-todd-blanche-doesnt-think-nvidia-committed-any-crimes/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T20:29:22+00:00",
    "summary": "The U.S. attorney general appeared on multiple Sunday news shows to defend Nvidia."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/06/techcrunch-mobility-motional-ceo-on-zoox-ai-and-hyundais-role-in-scaling-robotaxis/",
    "domain": "大厂 AI 动态",
    "title": "TechCrunch Mobility: Motional CEO on Zoox, AI, and Hyundai’s role in scaling robotaxis",
    "url": "https://techcrunch.com/2026/12/06/techcrunch-mobility-motional-ceo-on-zoox-ai-and-hyundais-role-in-scaling-robotaxis/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T17:05:00+00:00",
    "summary": "Welcome back to TechCrunch Mobility, your hub for the future of transportation and, now more than ever, the role AI is playing in it."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/06/pangram-ceo-says-we-should-not-pretend-its-ai-detector-is-infallible/",
    "domain": "大厂 AI 动态",
    "title": "Pangram CEO says we should ‘not pretend’ its AI detector is ‘infallible’",
    "url": "https://techcrunch.com/2026/12/06/pangram-ceo-says-we-should-not-pretend-its-ai-detector-is-infallible/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T16:32:36+00:00",
    "summary": "Even Pangram CEO Max Spero thinks that it’s a mistake to treat the startup’s AI detection tool as “infallible.”"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/06/done-obsessing-over-spotify-wrapped-meet-the-copycats/",
    "domain": "大厂 AI 动态",
    "title": "Done obsessing over Spotify Wrapped? Meet the copycats",
    "url": "https://techcrunch.com/2026/12/06/done-obsessing-over-spotify-wrapped-meet-the-copycats/",
    "source": "Lauren Forristal",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-06T16:00:00+00:00",
    "summary": "Once you're done obsessing over Spotify Wrapped 2026, and that mysterious audio twin of yours, here are other copycats to check out."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/",
    "domain": "大厂 AI 动态",
    "title": "OpenAI and Anthropic say newfound cryptography vulnerabilities ‘aren’t an immediate threat’",
    "url": "https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T20:22:40+00:00",
    "summary": "OpenAI and Anthropic released a joint statement discussing recent research that apparently set off alarms at federal security agencies."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/05/youtube-says-its-cutting-off-fully-ai-tracks-from-subscription-payouts/",
    "domain": "大厂 AI 动态",
    "title": "YouTube says it’s cutting off ‘fully AI’ tracks from subscription payouts",
    "url": "https://techcrunch.com/2026/12/05/youtube-says-its-cutting-off-fully-ai-tracks-from-subscription-payouts/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T18:51:03+00:00",
    "summary": "YouTube stopped short of removing or fully demonetizing AI-generated music."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/05/xgimi-elfin-flip-4k-projector-review-impressive-picture-quality-in-a-compact-package/",
    "domain": "大厂 AI 动态",
    "title": "XGIMI Elfin Flip 4K projector review: Impressive picture quality in a compact package",
    "url": "https://techcrunch.com/2026/12/05/xgimi-elfin-flip-4k-projector-review-impressive-picture-quality-in-a-compact-package/",
    "source": "Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T17:00:00+00:00",
    "summary": "The Elfin Flip 4K is cheaper than most 4K triple-laser projectors, which I think makes it a great option for those just getting started with laser projectors."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/05/jensen-huang-does-not-recall/",
    "domain": "大厂 AI 动态",
    "title": "Jensen Huang does not recall",
    "url": "https://techcrunch.com/2026/12/05/jensen-huang-does-not-recall/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T16:45:11+00:00",
    "summary": "Nvidia CEO Jensen Huang said, “I do not recall” 138 times and “I don’t know” 122 times during his closed door congressional testimony."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/05/pebbles-75-ring-puts-ai-agents-at-your-fingertips/",
    "domain": "大厂 AI 动态",
    "title": "Pebble’s $75 ring puts AI agents at your fingertips",
    "url": "https://techcrunch.com/2026/12/05/pebbles-75-ring-puts-ai-agents-at-your-fingertips/",
    "source": "Ivan Mehta",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T16:15:00+00:00",
    "summary": "Pebble's Index 01 can take good notes and reminders, even if you don't use AI."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/05/8-more-iphone-duo-apps-that-put-its-foldable-screen-to-good-use/",
    "domain": "大厂 AI 动态",
    "title": "8 more iPhone Duo apps that put its foldable screen to good use",
    "url": "https://techcrunch.com/2026/12/05/8-more-iphone-duo-apps-that-put-its-foldable-screen-to-good-use/",
    "source": "Sarah Perez",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-05T15:18:36+00:00",
    "summary": "With 400,000 apps now optimized for the iPhone Duo, indie developers continue to surprise us with creative uses for Apple's foldable."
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
    "id": "hn:50779630",
    "domain": "股票",
    "title": "Linux 7.3 on a stock 4 MB Macintosh Plus",
    "url": "https://github.com/ActionRetro/nugget-linux",
    "source": "hochmartinez",
    "platform": "hackernews",
    "points": 186,
    "published_at": "2026-12-06T00:37:45+00:00",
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
    "points": 109,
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
    "id": "hn:50785446",
    "domain": "股票",
    "title": "US stock market 23/5 trading begins tonight",
    "url": "https://www.theguardian.com/business/2026/dec/06/wall-street-23-hour-trading-begins",
    "source": "sahilsingla47",
    "platform": "hackernews",
    "points": 48,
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
    "points": 47,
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
    "id": "hn:50777949",
    "domain": "金融",
    "title": "Brazil Sends Google the Bill for YouTube's Fake AI Doctors",
    "url": "https://latinamericanpost.com/business-and-finance/brazil-sends-google-the-bill-for-youtubes-fake-ai-doctors/",
    "source": "gnabgib",
    "platform": "hackernews",
    "points": 203,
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
    "points": 215,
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
    "points": 45,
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
    "points": 484,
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
    "points": 30,
    "published_at": "2026-11-23T20:33:07+00:00",
    "summary": ""
  }
]
```
