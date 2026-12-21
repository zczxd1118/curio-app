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

- 今日日期：`2026-12-21`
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
  "date": "2026-12-21",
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
    "id": "bvid:BV1zBnh6gEkT",
    "domain": "AI",
    "title": "【豆包工作实战】全网都在找的豆包工作ai agent教程来了！从基础操作到高效办公，手把手拆解完整流程，小白也能快速掌握！",
    "url": "http://www.bilibili.com/video/av117490071968274",
    "source": "豆包工作教学课程",
    "platform": "bilibili",
    "points": 3809135,
    "published_at": "2026-10-23T11:55:19+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1ABu96JEAR",
    "domain": "AI",
    "title": "【保姆级教程】WorkBuddy彻底玩明白！只看这一期就够了！10节付费课内容全公开，完整工作流+实战技巧全揭秘，零基础一小时从入门到精通【附完整资料】",
    "url": "http://www.bilibili.com/video/av117069685262348",
    "source": "workbuddy应用实战",
    "platform": "bilibili",
    "points": 2826817,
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
    "points": 2094159,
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
    "points": 1780241,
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
    "points": 1668169,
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
    "points": 1561948,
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
    "points": 1557078,
    "published_at": "2026-03-07T11:28:39+00:00",
    "summary": "【2026最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！"
  },
  {
    "id": "bvid:BV1BDnA6tE9j",
    "domain": "AI",
    "title": "为了封禁国内用户，Claude有多逆天？",
    "url": "http://www.bilibili.com/video/av117473026314607",
    "source": "源计划喷",
    "platform": "bilibili",
    "points": 1169169,
    "published_at": "2026-10-20T11:40:51+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1PwBuBtEZo",
    "domain": "AI",
    "title": "Trae 保姆级教程｜AI 编程工具完整入门，实战项目手把手教学",
    "url": "http://www.bilibili.com/video/av115768712893172",
    "source": "韩顺平",
    "platform": "bilibili",
    "points": 1112200,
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
    "points": 779238,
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
    "points": 676364,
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
    "points": 599779,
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
    "points": 540071,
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
    "points": 518711,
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
    "points": 488308,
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
    "points": 478462,
    "published_at": "2026-10-20T05:06:49+00:00",
    "summary": "完整版：https://youtu.be/8lNWd7PvvCU"
  },
  {
    "id": "bvid:BV13YRjBTEPb",
    "domain": "AI",
    "title": "Hermes Agent零基础、保姆级教程，小白也能轻松玩转",
    "url": "http://www.bilibili.com/video/av116503638706867",
    "source": "iwenwiki",
    "platform": "bilibili",
    "points": 447649,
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
    "points": 402073,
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
    "points": 362720,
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
    "points": 282634,
    "published_at": "2026-12-15T19:48:02+00:00",
    "summary": "原视频链接：https://youtu.be/cDvkGrQkSs4?si=tkUQ_cIREocatfAe\n个人渣翻，xqcL\n点点关注秋梨膏"
  },
  {
    "id": "bvid:BV1uhVq69EVu",
    "domain": "AI",
    "title": "【2026最新Cursor使用教程】史上最强 AI 编程工具Cursor！Cursor保姆级使用教程！从入门到实战，零基础小白也能学会",
    "url": "http://www.bilibili.com/video/av116678943839396",
    "source": "有点子is丫",
    "platform": "bilibili",
    "points": 254449,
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
    "points": 230404,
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
    "points": 193150,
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
    "points": 189404,
    "published_at": "2025-04-18T12:48:54+00:00",
    "summary": "MCPPPPPPPPPPPPPPPPPPPP"
  },
  {
    "id": "bvid:BV1siU5zREh7",
    "domain": "AI",
    "title": "一眼望不到服务器的未来",
    "url": "http://www.bilibili.com/video/av117812865599470",
    "source": "穆安_杉田",
    "platform": "bilibili",
    "points": 187495,
    "published_at": "2026-12-19T12:05:28+00:00",
    "summary": "娱乐视频切勿当真"
  },
  {
    "id": "bvid:BV1oG3w6wEZB",
    "domain": "AI",
    "title": "【Codex入门】10分钟速通Codex搞定Vibe Coding!",
    "url": "http://www.bilibili.com/video/av116992023462138",
    "source": "学姐潇潇",
    "platform": "bilibili",
    "points": 168811,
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
    "points": 162974,
    "published_at": "2025-02-18T13:13:51+00:00",
    "summary": "我试用了几十种AI编程辅助工具，找到了其中三个免费，并且效果最好的方案。 本期视频就来跟大家分享一下。视频中间会穿插很多AI编程工具的使用技巧，还有看待AI编程的一些个人思考。本期视频没有广告都是个人的经验干货，废话不多说我们直接开始。"
  },
  {
    "id": "bvid:BV1677s6UErR",
    "domain": "AI",
    "title": "分享一下我对于 Codex 和 Claude 的一些看法",
    "url": "http://www.bilibili.com/video/av116822120602930",
    "source": "oil欧呦",
    "platform": "bilibili",
    "points": 111345,
    "published_at": "2026-06-27T12:42:40+00:00",
    "summary": "深度用过 Codex 和 Claude 之后，分享我对桌面端产品设计、模型体验和日常工作流的真实感受。"
  },
  {
    "id": "bvid:BV17Lap6VEUr",
    "domain": "AI",
    "title": "【全80集】Vibe Coding 零基础入门到实战教程，由浅入深（全程干货）",
    "url": "http://www.bilibili.com/video/av117353572468721",
    "source": "懒羊羊学WorkBuddy",
    "platform": "bilibili",
    "points": 92621,
    "published_at": "2026-10-02T09:25:00+00:00",
    "summary": "本套教程专门为零基础学员而制，全程干货无废话，喜欢的小伙伴记得点赞三连喔 ~"
  },
  {
    "id": "bvid:BV13Asb6cE17",
    "domain": "AI",
    "title": "Claude Code 从0到1全攻略：装环境、设权限、接 MCP、写可复用技能、拆子智能体、配自动钩子，全程讲透从装到用的整套流程，建议收藏慢慢看！AI大模型",
    "url": "http://www.bilibili.com/video/av117642291582518",
    "source": "大模型分享员",
    "platform": "bilibili",
    "points": 65139,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1LZkCzrEJ8",
    "domain": "AI",
    "title": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！",
    "url": "http://www.bilibili.com/video/av117722285409308",
    "source": "AIAgent开发",
    "platform": "bilibili",
    "points": 57357,
    "published_at": "2026-12-03T12:08:33+00:00",
    "summary": "【2027最新】B站最全最细的AI Agent智能体搭建教程，从入门到实战！手把手教你快速打造自己的专属智能体，一次性搞懂AI大模型智能体开发，学完薪资翻倍！！"
  },
  {
    "id": "bvid:BV1SqdeBnEvV",
    "domain": "AI",
    "title": "Cursor助手｜Cursor自定义模型API｜0门槛永久免费的cursor byok",
    "url": "http://www.bilibili.com/video/av116415373778266",
    "source": "leookun",
    "platform": "bilibili",
    "points": 51340,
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
    "points": 48528,
    "published_at": "2026-08-20T04:58:51+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1NddKBvEsY",
    "domain": "AI",
    "title": "claude code 桌面端安装并且配置第三方api使用教程，想体验的尽早吧，因为这公司可能不知道哪天抽风就会禁用了！#claude #ai #人工智能",
    "url": "http://www.bilibili.com/video/av116535968466799",
    "source": "菜鸡的老黎",
    "platform": "bilibili",
    "points": 45569,
    "published_at": "2026-05-07T23:56:28+00:00",
    "summary": "claude code 桌面端安装并且配置第三方api使用教程，想体验的尽早吧，因为这公司可能不知道哪天抽风就会禁用了！#claude #ai #人工智能 #agent"
  },
  {
    "id": "bvid:BV1thQPYfEYC",
    "domain": "AI",
    "title": "全流程演示Cursor + Blender MCP实现自动3D建模",
    "url": "http://www.bilibili.com/video/av114155835103525",
    "source": "Next蔡蔡",
    "platform": "bilibili",
    "points": 44950,
    "published_at": "2025-03-13T15:31:17+00:00",
    "summary": "自动3D建模这个例子，是不是让大家一下子就看懂MCP的用途了。\n.\n后面会实测更多Cursor+MCP的更多玩法，欢迎继续围观\n.\n欢迎加入我的知识星球，有问必答：https://t.zsxq.com/fD4Fb\n.\nblender mcp项目：https://github.com/ahujasid/blender-mcp/tree/main"
  },
  {
    "id": "bvid:BV1nSWx6MEp5",
    "domain": "AI",
    "title": "这绝对是B站讲的最好的Agent Skills教程，从入门到项目实战彻底讲透，比付费效果强百倍，少走99%弯路！存下吧，很难找全！",
    "url": "http://www.bilibili.com/video/av117585181936417",
    "source": "Agent智能体教程-",
    "platform": "bilibili",
    "points": 41072,
    "published_at": "2026-11-09T07:03:11+00:00",
    "summary": "这绝对是B站讲的最好的Agent Skills教程，从入门到项目实战彻底讲透，比付费效果强百倍，少走99%弯路！存下吧，很难找全！！"
  },
  {
    "id": "bvid:BV1wMsF6NEX9",
    "domain": "AI",
    "title": "【吴恩达】全159集（完整版）耗时一个月整理的Vibe Coding课程，从入门到进阶，详细讲解，通俗易懂，适合所有零基础新人小白学习，学完即可就业！！！",
    "url": "http://www.bilibili.com/video/av117624105147913",
    "source": "吴恩达Agentic",
    "platform": "bilibili",
    "points": 33356,
    "published_at": "2026-11-16T03:57:37+00:00",
    "summary": "视频来源：DeepLearning.AI\n本课程我们将学习到：\n解决 AI 写代码无规范、项目混乱、新旧代码无法兼容、迭代失控等痛点，完整演示一套标准化 AI 软件开发流水线：从环境初始化、项目章程、功能规范编写，到 AI 自动编码、自动化校验、多轮需求迭代、MVP 交付，最后讲解遗留项目改造、自定义工作流、可替换编码 Agent 底层设计，全程带完整项目实操。"
  },
  {
    "id": "bvid:BV1EReW6pEfv",
    "domain": "AI",
    "title": "14K Star Claude Code 开源桌面端，5个AI自己分工干活了！",
    "url": "http://www.bilibili.com/video/av117276346946735",
    "source": "程序员阿江-Relakkes",
    "platform": "bilibili",
    "points": 33146,
    "published_at": "2026-09-16T03:30:00+00:00",
    "summary": "上一期让 cc-haha 自动操作电脑，这一期，我让 5 个 AI Agent 一起做开发。\n\n用的还是我一直在维护的开源 Claude Code 桌面端：cc-haha。这次重点演示 Agent Teams：我给出一个开发需求，队长拆任务，前端、后端、测试和 Code Review 分工推进。成员做完手上的工作，还能继续领取可执行的任务，直接给队友发消息。\n\n这期用一个真实任务，从组队、共享任务"
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30084,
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
    "points": 29115,
    "published_at": "2025-01-25T09:40:12+00:00",
    "summary": "今天第19课分享如何用Cursor开发安卓APP。\n.\n开发安卓APP和开发iOS APP在整体流程上其实差不多，区别主要在于技术栈、开发工具，以及上架应用商店所需材料的不同，所以这期视频更多放在两者的差别上，共同点没有赘述太多。"
  },
  {
    "id": "bvid:BV1VqHM6iEXn",
    "domain": "AI",
    "title": "从零实现自己的agent第十一期：多agent协作",
    "url": "http://www.bilibili.com/video/av117496514418485",
    "source": "小单说AI",
    "platform": "bilibili",
    "points": 28868,
    "published_at": "2026-10-25T02:00:00+00:00",
    "summary": "源码地址放这里了：\n📦 教学仓库：https:// github.com/TheSyart/claude-agent-examples\n⚔️ 实战项目：https://github.com/TheSyart/emperor-agent\n我会持续更新 Agent 教学与实战内容。\n觉得有用的话，帮忙点个 Star ⭐\n谢谢大家支持。"
  },
  {
    "id": "bvid:BV1EhkHzSE7h",
    "domain": "AI",
    "title": "把Gemini网页端变成Coding Agent！亦可化身为子代理！0插件直省90%主力额度!100%官方MCP不封号!",
    "url": "http://www.bilibili.com/video/av117725355576219",
    "source": "最魔最奶の龙",
    "platform": "bilibili",
    "points": 21445,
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
    "points": 21436,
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
    "points": 18270,
    "published_at": "2024-12-27T08:21:35+00:00",
    "summary": "✏️【关于本期视频】\n在上一篇文章《Flutter 使用 Cursor 和 Figma 快速生成界面代码》中，有同学提到他直接使用了设计稿的图片进行生成。我试了一下，效果确实很好。因此，我整理了一些文档，希望对大家有所帮助。\n下图展示了我没有手动编写任何代码实现的消息首页，支持上下滑动刷新数据。\n👉 文档 https://ducafecat.com/blog/use-cursor-ai-flutt"
  },
  {
    "id": "bvid:BV1ff1ezfE6B",
    "domain": "AI",
    "title": "Cursor正式退出历史舞台 被马斯克改名Grok Build 600亿收购后彻底翻篇",
    "url": "http://www.bilibili.com/video/av117710339965900",
    "source": "量子位Daily",
    "platform": "bilibili",
    "points": 17705,
    "published_at": "2026-12-01T09:32:48+00:00",
    "summary": "北京时间 12 月 1 日凌晨，SpaceXSI 宣布 Cursor 桌面端正式更名为 Grok Build：脱离 VS Code 底层重写 Agents Window，终端版接入 Cursor 智能体框架，并内置命令支持一键导入 Claude Code 配置和续跑历史会话。从当年 OpenAI 领投种子轮，到如今 600 亿美元并入 SpaceX 版图，独立生长四年的 Cursor 正式翻篇。"
  },
  {
    "id": "bvid:BV1KHxE6wE31",
    "domain": "AI",
    "title": "程序员编程都用啥？17个AI编程工具，从夯到拉排名",
    "url": "http://www.bilibili.com/video/av117517905365497",
    "source": "程序员Web3社区",
    "platform": "bilibili",
    "points": 17329,
    "published_at": "2026-10-28T10:45:00+00:00",
    "summary": "程序员编程都用啥？17个AI编程工具，从夯到拉排名。#程序员 #编程 #AI编程 #从夯到拉 #程序员赛道 #程序员规则 #开发工具 #程序员转型 #web3 #远程工作 #程序员赛道"
  },
  {
    "id": "bvid:BV1wFpP6uE1s",
    "domain": "AI",
    "title": "【开源】让手机自己操作 App！手上的 ai Agent！GitHub开源安卓App推荐",
    "url": "http://www.bilibili.com/video/av117394643097499",
    "source": "补药满减哇",
    "platform": "bilibili",
    "points": 16911,
    "published_at": "2026-10-07T01:05:00+00:00",
    "summary": "开源安卓 AI Agent：RikkaHub Agent Pure\n它能「看懂」屏幕、自己操作各种 App，也能组队干活。\n\n⬇️ 下载 &amp; 源码（AGPL-3.0）\nhttps://github.com/wuyhong715/rikkahub-agent-pure\n\n▶ 本片讲两件事\n① 无障碍屏幕自动化：读控件树定位、实时决策，不是死坐标脚本\n② 专家团系统：每个专家有自己的模型/工具"
  },
  {
    "id": "bvid:BV1xA1ezMEyg",
    "domain": "AI",
    "title": "用 Claude 第一步:一台闲置 iPhone 刷成干净的美区手机,不用寄海外｜抹掉、激活、关开关、改英文",
    "url": "http://www.bilibili.com/video/av117710893614215",
    "source": "站长三月",
    "platform": "bilibili",
    "points": 16035,
    "published_at": "2026-12-01T11:50:47+00:00",
    "summary": "「人在国内稳定用 Claude」第 1 步,合集里按顺序看。\n第 2 步 美区环境(网络 / 手机号 / Apple ID)B 站没有,在博客(三月空间):3yuedaohang.com\n第 3 步 注册订阅 Claude Pro:合集里下一个视频\n\n很多人为了注册 Claude,专门把手机寄到海外。其实一台闲置的 iPhone,在家刷一次机就够了。这期把刷机走一遍:抹掉所有内容、重新激活(地区选"
  },
  {
    "id": "bvid:BV1BoeG6HExx",
    "domain": "AI",
    "title": "三个Agent的安装教程",
    "url": "http://www.bilibili.com/video/av117270592360500",
    "source": "清清小风风",
    "platform": "bilibili",
    "points": 13134,
    "published_at": "2026-09-14T17:35:08+00:00",
    "summary": "本期视频带来我常用的三个Agent的安装教程，分别是：Codex, Reasonix,deepseek Harness，统一使用deepseek-v4.1-flash模型，国内网络能完全跑通。注意：只提供了安装教程，不提供使用方法。\n#codex安装 #Agent安装 #软件安装"
  },
  {
    "id": "bvid:BV16b4e6vEXw",
    "domain": "AI",
    "title": "VSCode里装Claude Code 接 DeepSeek API 教程，从安装到干活，不用 Claude 账号",
    "url": "http://www.bilibili.com/video/av117566810949223",
    "source": "牧羊人AILab",
    "platform": "bilibili",
    "points": 13053,
    "published_at": "2026-11-06T07:20:00+00:00",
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
    "points": 26,
    "published_at": "2026-12-20T23:28:01+00:00",
    "summary": ""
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
    "id": "hn:50980461",
    "domain": "AI 算力 / 半导体",
    "title": "State Dept. cable revealed \"industrial-scale diversion\" of Nvidia chips to China",
    "url": "https://www.cbsnews.com/news/state-department-warning-nvidia-chips-industrial-scale-diversion/",
    "source": "Refreeze5224",
    "platform": "hackernews",
    "points": 12,
    "published_at": "2026-12-20T19:13:10+00:00",
    "summary": ""
  },
  {
    "id": "hn:50982849",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia Nemotron-Labs Cascade-3-30B-A3B",
    "url": "https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B",
    "source": "momentmaker",
    "platform": "hackernews",
    "points": 12,
    "published_at": "2026-12-20T23:00:22+00:00",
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
    "id": "rss:https://www.eetimes.com/renesass-next-software-act-buying-a-plm-and-digital-thread-firm/",
    "domain": "AI 算力 / 半导体",
    "title": "Renesas’s Next Software Act: Buying a PLM and Digital Thread Firm",
    "url": "https://www.eetimes.com/renesass-next-software-act-buying-a-plm-and-digital-thread-firm/",
    "source": "Majeed Ahmad",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T07:01:06+00:00",
    "summary": "The Japanese chipmaker is taking its software game to the next level after acquiring the PCB design company Altium. The post Renesas’s Next Software Act: Buying a PLM and Digital Thread Firm appeared "
  },
  {
    "id": "rss:https://www.tomshardware.com/maker-stem/xgimi-built-a-laser-engraver-with-a-projector-inside-dual-60w-makezen-laser-ditches-vague-red-dots-debuts-at-ces-2027",
    "domain": "AI 算力 / 半导体",
    "title": "XGIMI built a laser engraver with a projector inside",
    "url": "https://www.tomshardware.com/maker-stem/xgimi-built-a-laser-engraver-with-a-projector-inside-dual-60w-makezen-laser-ditches-vague-red-dots-debuts-at-ces-2027",
    "source": "Denise Bertacchi",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T20:00:00+00:00",
    "summary": "Projection company XGIMI brings its light expertise to consumer lasers."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/axiloop-mc8-hands-on-usd1-499-eight-tool-klipper-3d-printer-undercuts-bambu-labs-h3c-by-usd1-000",
    "domain": "AI 算力 / 半导体",
    "title": "Axiloop MC8 hands-on — $1,499 eight-tool Klipper 3D printer undercuts Bambu Lab's H3C by $1,000",
    "url": "https://www.tomshardware.com/3d-printing/axiloop-mc8-hands-on-usd1-499-eight-tool-klipper-3d-printer-undercuts-bambu-labs-h3c-by-usd1-000",
    "source": "Denise Bertacchi",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T19:00:00+00:00",
    "summary": "This Klipper eight-tool 3D printer undercuts Bambu Lab’s H3C."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/us-blacklists-three-nvidia-backed-japanese-ai-firms-for-chip-smuggling-adds-them-to-entity-list-move-comes-amid-scrutiny-of-nvidia-commerce-sec-lutnick-for-chip-smuggling",
    "domain": "AI 算力 / 半导体",
    "title": "US blacklists three Nvidia-backed Japanese AI firms for chip smuggling, adds them to Entity List",
    "url": "https://www.tomshardware.com/tech-industry/policy/us-blacklists-three-nvidia-backed-japanese-ai-firms-for-chip-smuggling-adds-them-to-entity-list-move-comes-amid-scrutiny-of-nvidia-commerce-sec-lutnick-for-chip-smuggling",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T16:31:45+00:00",
    "summary": "Tokyo-based firms Ubitus, Visual Technology, and NHP Solution were added to the export control list, making it difficult, if not impossible, for them to purchase the most powerful Nvidia chips."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/power-supplies/new-pc-power-supplies-include-a-built-in-battery-to-keep-your-pc-running-during-outages-and-blackouts-65w-usb-pd-port-keeps-your-display-on-during-blackouts-batteries-can-keep-a-550w-system-running-an-extra-10-minutes-after-the-lights-go-out",
    "domain": "AI 算力 / 半导体",
    "title": "New PC power supplies include a built-in battery to keep your PC running during outages and blackouts",
    "url": "https://www.tomshardware.com/pc-components/power-supplies/new-pc-power-supplies-include-a-built-in-battery-to-keep-your-pc-running-during-outages-and-blackouts-65w-usb-pd-port-keeps-your-display-on-during-blackouts-batteries-can-keep-a-550w-system-running-an-extra-10-minutes-after-the-lights-go-out",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T16:25:00+00:00",
    "summary": "Taiwanese power supply specialist FSP has released a new range of EnerXCube PC PSUs designed to keep your desktop running after a power outage or blackout using a built-in LiFePO4 battery backup."
  },
  {
    "id": "rss:https://www.tomshardware.com/software/get-70-percent-off-meshy-7-5-create-detailed-3d-game-models-that-go-easy-on-your-gpu",
    "domain": "AI 算力 / 半导体",
    "title": "Get 70% off Meshy 7.5 — create detailed 3D game models that go easy on your GPU",
    "url": "https://www.tomshardware.com/software/get-70-percent-off-meshy-7-5-create-detailed-3d-game-models-that-go-easy-on-your-gpu",
    "source": "Sponsored",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T16:15:00+00:00",
    "summary": "Try Meshy 7.5, Meshy's newest AI 3D model generator, for 70% off. New customers pay only $6 for the first month with an exclusive Tom's Hardware code."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/drones/ukraine-airdrops-explosive-ground-robots-from-aerial-drones-to-blow-up-russian-dugouts-10-month-operation-whale-recaptures-over-300-square-miles-across-a-45-mile-frontline",
    "domain": "AI 算力 / 半导体",
    "title": "Ukraine airdrops explosive ground robots from aerial drones to blow up Russian dugouts",
    "url": "https://www.tomshardware.com/tech-industry/drones/ukraine-airdrops-explosive-ground-robots-from-aerial-drones-to-blow-up-russian-dugouts-10-month-operation-whale-recaptures-over-300-square-miles-across-a-45-mile-frontline",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T16:05:00+00:00",
    "summary": "The Ukrainians successfully recaptured over 300 square miles of territory with the help of these units."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/power-supplies/be-quiet-dark-power-pro-14-io-1600w-power-supply-review",
    "domain": "AI 算力 / 半导体",
    "title": "be quiet! Dark Power Pro 14 IO 1600W power supply review: Pricey, but reasonable for its class",
    "url": "https://www.tomshardware.com/pc-components/power-supplies/be-quiet-dark-power-pro-14-io-1600w-power-supply-review",
    "source": "E. Fylladitakis",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T16:00:00+00:00",
    "summary": "be quiet!'s flagship returns with a CWT-built Titanium platform, an 800W fanless window, and IO Center software that moves fan and rail control into Windows."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/eff-blocks-google-search-ai-overviews-with-an-open-source-human-made-browser-extension-just-the-links-runs-in-all-major-browsers-and-doesnt-ruin-the-search-results",
    "domain": "AI 算力 / 半导体",
    "title": "EFF blocks Google Search AI overviews with an open-source, human-made browser extension",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/eff-blocks-google-search-ai-overviews-with-an-open-source-human-made-browser-extension-just-the-links-runs-in-all-major-browsers-and-doesnt-ruin-the-search-results",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T15:45:00+00:00",
    "summary": "Available today for all major browsers, Just the Links scrubs AI overviews from Google Search and Bing without breaking useful quality-of-life features or impacting the quality of search results. EFF "
  },
  {
    "id": "rss:https://www.tomshardware.com/service-providers/streaming/intel-backed-open-source-av2-encoder-is-now-available-for-testing-aomedia-claims-av2-is-typically-30-percent-more-efficient-than-av1",
    "domain": "AI 算力 / 半导体",
    "title": "Intel-backed open-source AV2 encoder is now available for testing",
    "url": "https://www.tomshardware.com/service-providers/streaming/intel-backed-open-source-av2-encoder-is-now-available-for-testing-aomedia-claims-av2-is-typically-30-percent-more-efficient-than-av1",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T15:28:38+00:00",
    "summary": "SVT-AV2 released, potential adopters can now evaluate AV2 encoder for viability."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/researchers-develop-energy-efficient-llm-that-cuts-energy-use-96-percent-and-uses-only-2-5-watts-to-produce-100-words-per-second-approach-ditches-matrix-multiplication-for-simpler-arithmetic-without-ai-gpus",
    "domain": "AI 算力 / 半导体",
    "title": "Researchers develop an energy-efficient LLM that cuts energy use 96% and uses only2.5 watts to produce 100 words per second",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/researchers-develop-energy-efficient-llm-that-cuts-energy-use-96-percent-and-uses-only-2-5-watts-to-produce-100-words-per-second-approach-ditches-matrix-multiplication-for-simpler-arithmetic-without-ai-gpus",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T15:10:00+00:00",
    "summary": "The team removed matrix multiplication from LLM processing and replaced it with more basic arithmetic to reduce power and memory demands of AI inference."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/dev-makes-a-better-bambu-lab-print-watcher-that-doesnt-use-ai-to-stop-failed-prints-3d-print-monitor-uses-simulated-g-code-and-computer-vision-to-match-real-world-geometry",
    "domain": "AI 算力 / 半导体",
    "title": "Dev makes a better Bambu Lab print watcher that doesn’t use AI to stop failed prints",
    "url": "https://www.tomshardware.com/3d-printing/dev-makes-a-better-bambu-lab-print-watcher-that-doesnt-use-ai-to-stop-failed-prints-3d-print-monitor-uses-simulated-g-code-and-computer-vision-to-match-real-world-geometry",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T14:50:00+00:00",
    "summary": "SeedSigner lead developer asked Claude to make him a 3D print watcher that matches a simulated print with the real camera footage on his P1S."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/pc-gaming/open-source-stuttometer-pinpoints-pc-game-stutter-causes-in-real-time-runs-on-24mb-of-ram-with-no-dll-injection-or-kernel-drivers",
    "domain": "AI 算力 / 半导体",
    "title": "Open-source Stuttometer pinpoints PC game stutter causes in real time",
    "url": "https://www.tomshardware.com/video-games/pc-gaming/open-source-stuttometer-pinpoints-pc-game-stutter-causes-in-real-time-runs-on-24mb-of-ram-with-no-dll-injection-or-kernel-drivers",
    "source": "Andrew Heinzman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T14:30:00+00:00",
    "summary": "Stuttometer runs quietly in the background, and when it detects a frame spike, it freezes a ~280 ms window of evidence and writes a ranked, structured report of likely causes. It's free to download fr"
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/redditor-says-a-stranger-keeps-hijacking-their-3d-printer-creality-k2-combo-factory-reset-fails-to-stop-rogue-christmas-prints-blocking-alibaba-cloud-buys-eight-quiet-hours",
    "domain": "AI 算力 / 半导体",
    "title": "Redditor says a stranger keeps remotely hijacking their 3D printer, starting rogue Christmas prints",
    "url": "https://www.tomshardware.com/3d-printing/redditor-says-a-stranger-keeps-hijacking-their-3d-printer-creality-k2-combo-factory-reset-fails-to-stop-rogue-christmas-prints-blocking-alibaba-cloud-buys-eight-quiet-hours",
    "source": "Denise Bertacchi",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T14:00:00+00:00",
    "summary": "A Redditor with a rogue Creality K2 Combo asked for tech help yesterday on r/Creality, claiming a mysterious outsider was hijacking their machine."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/drones/drones-achieved-12-hour-flight-time-using-ground-based-225w-laser-power-japanese-startup-solanika-demonstrated-world-record-flight-endurance-feat-earlier-this-month",
    "domain": "AI 算力 / 半导体",
    "title": "Drones achieved 12-hour flight time using ground-based 225W laser power",
    "url": "https://www.tomshardware.com/tech-industry/drones/drones-achieved-12-hour-flight-time-using-ground-based-225w-laser-power-japanese-startup-solanika-demonstrated-world-record-flight-endurance-feat-earlier-this-month",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T13:40:00+00:00",
    "summary": "Japanese startup SolaNika has claimed a 'world record' flight endurance feat, with its electric drones remaining airborne for 12 hours straight using laser beam power."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/msis-doctor-doom-rtx-5070-hits-the-u-s-at-usd939-99-just-usd10-more-than-the-standard-ventus-2x-oc-with-a-12-cm-doom-figure-included",
    "domain": "AI 算力 / 半导体",
    "title": "MSI’s Doctor Doom RTX 5070 hits the U.S. at $939.99 — just $10 more than the standard Ventus 2X OC, with a 12 cm Doom figure included",
    "url": "https://www.tomshardware.com/pc-components/gpus/msis-doctor-doom-rtx-5070-hits-the-u-s-at-usd939-99-just-usd10-more-than-the-standard-ventus-2x-oc-with-a-12-cm-doom-figure-included",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T13:10:00+00:00",
    "summary": "Skip the plain Ventus 2X OC. MSI’s Doctor Doom RTX 5070 costs just $10 more at $939.99 on Newegg, and it throws in a 12 cm collectible Doom figure."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/amd-runs-deepseeks-massive-763-billion-parameter-flash-ai-model-on-a-single-192gb-ryzen-chip-by-keeping-a-135gb-lookup-table-on-the-ssd-hits-up-to-32-tokens-per-second-with-a-drafter",
    "domain": "AI 算力 / 半导体",
    "title": "AMD runs DeepSeek’s 763-billion-parameter AI model on a single 192GB Ryzen chip",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/amd-runs-deepseeks-massive-763-billion-parameter-flash-ai-model-on-a-single-192gb-ryzen-chip-by-keeping-a-135gb-lookup-table-on-the-ssd-hits-up-to-32-tokens-per-second-with-a-drafter",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T12:50:00+00:00",
    "summary": "AMD says a 192GB Ryzen AI Max+ PRO 495 runs DeepSeek V4.1 Flash at up to 32 tokens per second with its lookup table on an SSD."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/robotics/students-make-a-robotic-arm-control-a-mouse-to-play-an-aim-trainer-open-source-so-101-hits-100-percent-accuracy-and-beats-its-creators-without-ai",
    "domain": "AI 算力 / 半导体",
    "title": "Students use a robotic arm controlling a mouse to play an aim trainer",
    "url": "https://www.tomshardware.com/tech-industry/robotics/students-make-a-robotic-arm-control-a-mouse-to-play-an-aim-trainer-open-source-so-101-hits-100-percent-accuracy-and-beats-its-creators-without-ai",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T12:30:00+00:00",
    "summary": "UT Dallas students make a robotic arm play an aim-training game, even beating some of its creators."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/flipper-zero-used-as-a-live-gpu-monitor-for-linux-users-the-handy-gadgets-display-can-toggle-between-stats-and-charts-for-up-to-four-gpus",
    "domain": "AI 算力 / 半导体",
    "title": "Flipper Zero used as a live GPU monitor to monitor stats",
    "url": "https://www.tomshardware.com/pc-components/gpus/flipper-zero-used-as-a-live-gpu-monitor-for-linux-users-the-handy-gadgets-display-can-toggle-between-stats-and-charts-for-up-to-four-gpus",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T12:25:00+00:00",
    "summary": "Flipper Zero, the popular pocket-sized hardware hacking and electronics multitool, has been demonstrated working as a handy GPU monitoring gadget."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/pc-gaming/unofficial-gta-6-linux-port-clears-30-fps-could-let-gamers-play-the-game-on-handhelds-before-the-official-rockstar-release-project-marked-97-2-percent-playable",
    "domain": "AI 算力 / 半导体",
    "title": "Unofficial GTA 6 Linux port clears 30 FPS",
    "url": "https://www.tomshardware.com/video-games/pc-gaming/unofficial-gta-6-linux-port-clears-30-fps-could-let-gamers-play-the-game-on-handhelds-before-the-official-rockstar-release-project-marked-97-2-percent-playable",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T12:10:00+00:00",
    "summary": "PengVIn has achieved a 97.2% playability rating on the community-run PortWatchVI GTA VI port tracker."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/grist-report-warns-130-ai-data-center-gas-plants-in-us-could-rival-canadas-entire-2024-emissions-56-added-in-eight-months-highlighting-calls-for-geothermal-and-small-modular-reactors",
    "domain": "AI 算力 / 半导体",
    "title": "Report warns 130 AI data center gas plants in US could rival Canada's entire 2024 emissions",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/grist-report-warns-130-ai-data-center-gas-plants-in-us-could-rival-canadas-entire-2024-emissions-56-added-in-eight-months-highlighting-calls-for-geothermal-and-small-modular-reactors",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T11:50:00+00:00",
    "summary": "At least 130 natural gas power plants are being proposed to deliver power to AI data centers across the United States."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/cyber-security/42-percent-of-tested-websites-with-reject-all-cookies-option-still-loaded-tracking-services-anyway-97-percent-lack-strong-content-security-policy-and-47-9-percent-earn-poor-or-failing-marks",
    "domain": "AI 算力 / 半导体",
    "title": "42% of tested websites with 'reject all' cookies option still loaded tracking services anyway",
    "url": "https://www.tomshardware.com/tech-industry/cyber-security/42-percent-of-tested-websites-with-reject-all-cookies-option-still-loaded-tracking-services-anyway-97-percent-lack-strong-content-security-policy-and-47-9-percent-earn-poor-or-failing-marks",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T11:00:00+00:00",
    "summary": "OpenDingo said that only 5,383 websites out of the 40,2156 it has tested confirmed and followed visitors' requests to not be tracked."
  },
  {
    "id": "rss:https://www.tomshardware.com/raspberry-pi/raspberry-pi-confirms-it-will-close-its-flagship-store-in-cambridge-firm-gives-no-reason-for-dec-31-shutdown-hasnt-ruled-out-future-pop-up-stores",
    "domain": "AI 算力 / 半导体",
    "title": "Raspberry Pi confirms it will close its flagship store in Cambridge",
    "url": "https://www.tomshardware.com/raspberry-pi/raspberry-pi-confirms-it-will-close-its-flagship-store-in-cambridge-firm-gives-no-reason-for-dec-31-shutdown-hasnt-ruled-out-future-pop-up-stores",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T16:50:00+00:00",
    "summary": "Raspberry Pi says it will close its flagship store in Cambridge before the year is out."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/ram/memory-shortage-pushes-brand-new-gaming-pcs-to-ship-with-used-ram-unitcom-pairs-a-single-refurbished-16gb-ddr4-stick-with-ryzen-chip-starting-at-usd1-112",
    "domain": "AI 算力 / 半导体",
    "title": "Memory shortage pushes brand-new gaming PCs to ship with used RAM",
    "url": "https://www.tomshardware.com/pc-components/ram/memory-shortage-pushes-brand-new-gaming-pcs-to-ship-with-used-ram-unitcom-pairs-a-single-refurbished-16gb-ddr4-stick-with-ryzen-chip-starting-at-usd1-112",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T16:20:00+00:00",
    "summary": "Unitcom introduced the Memory Re line of gaming PCs, which paired an AMD Ryzen 7 5700X CPU with a single refurbished 16GB DDR4-3200 memory module."
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/gaming-monitors/asus-rog-strix-xg259qwpg-ace-25-inch-oled-esports-gaming-monitor-review",
    "domain": "AI 算力 / 半导体",
    "title": "Asus ROG Strix XG259QWPG Ace 25-inch OLED eSports gaming monitor review: FHD at 540 Hz",
    "url": "https://www.tomshardware.com/monitors/gaming-monitors/asus-rog-strix-xg259qwpg-ace-25-inch-oled-esports-gaming-monitor-review",
    "source": "Christian Eberle",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T16:00:00+00:00",
    "summary": "The Asus ROG Strix XG259QWPG Ace is an eSports competition display built around a 25-inch Tandem WOLED FHD panel with 540 Hz. With special color modes and a unique feature set, it’s ready to take on a"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidias-new-rules-force-ai-clouds-to-track-who-really-rents-their-ai-gpus-move-targets-chinese-remote-access-risks-shipment-delays",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia’s new rules force AI clouds to track who really rents their AI GPUs",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidias-new-rules-force-ai-clouds-to-track-who-really-rents-their-ai-gpus-move-targets-chinese-remote-access-risks-shipment-delays",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T15:50:00+00:00",
    "summary": "Nvidia passes responsibility for unauthorized access to its hardware to cloud service providers."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/teslas-r-and-d-terafab-chip-fab-cost-jumps-167-percent-to-usd8-billion-in-under-eight-months-massive-2-million-square-foot-fab-is-larger-than-americas-largest-chip-research-complex",
    "domain": "AI 算力 / 半导体",
    "title": "Tesla’s R&D Terafab chip fab cost jumps 167% to $8 billion in under eight months",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/teslas-r-and-d-terafab-chip-fab-cost-jumps-167-percent-to-usd8-billion-in-under-eight-months-massive-2-million-square-foot-fab-is-larger-than-americas-largest-chip-research-complex",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T15:20:00+00:00",
    "summary": "Tesla's semiconductor R&amp;D facility will be larger than the Albany NanoTech R&amp;D complex and is set to cost $8 billion, according to a report."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/pc-cases/gaming-pc-stuffed-inside-an-outdoor-air-conditioning-unit-runs-30c-cooler-on-the-rtx-3080-gpu-intel-core-i9-14900k-cpu-temps-drop-to-20c",
    "domain": "AI 算力 / 半导体",
    "title": "Gaming PC stuffed inside an outdoor air conditioning unit runs 30C cooler on the RTX 3080 GPU",
    "url": "https://www.tomshardware.com/pc-components/pc-cases/gaming-pc-stuffed-inside-an-outdoor-air-conditioning-unit-runs-30c-cooler-on-the-rtx-3080-gpu-intel-core-i9-14900k-cpu-temps-drop-to-20c",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T14:50:00+00:00",
    "summary": "TrashBench carved out the internals of an old AC outdoor unit and put an Intel Core i9-14900K and RTX 3080 inside."
  },
  {
    "id": "rss:https://www.tomshardware.com/desktops/gaming-pcs/nzxt-warranty-swap-sent-a-customer-used-ram-and-ssds-in-place-of-his-usd3-000-workstation-emails-show-the-rma-process-that-took-months",
    "domain": "AI 算力 / 半导体",
    "title": "NZXT warranty swap sent a customer used RAM and SSDs in place of his $3,000 workstation",
    "url": "https://www.tomshardware.com/desktops/gaming-pcs/nzxt-warranty-swap-sent-a-customer-used-ram-and-ssds-in-place-of-his-usd3-000-workstation-emails-show-the-rma-process-that-took-months",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T14:30:00+00:00",
    "summary": "After months of issues with an NZXT prebuilt, this Redditor got a replacement PC, only to run into more problems."
  },
  {
    "id": "rss:https://www.tomshardware.com/3d-printing/save-up-to-39-percent-on-a-new-elegoo-3d-printer-before-the-holidays-starting-from-usd159-score-christmas-sale-discounts-on-top-resin-and-fdm-models-with-extra-savings-on-bundles-and-consumables",
    "domain": "AI 算力 / 半导体",
    "title": "Save up to 39% on a new Elegoo 3D printer before the holidays, starting from $159",
    "url": "https://www.tomshardware.com/3d-printing/save-up-to-39-percent-on-a-new-elegoo-3d-printer-before-the-holidays-starting-from-usd159-score-christmas-sale-discounts-on-top-resin-and-fdm-models-with-extra-savings-on-bundles-and-consumables",
    "source": "Ben Stockton",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T14:00:00+00:00",
    "summary": "Elegoo's Christmas sale means you can score savings of up to 39% on one of these filament and resin 3D printers before the holidays."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/dune-ii-3d-remake-expands-game-footprint-from-four-to-5-000-floppy-disks-thankfully-dune-20k-is-actually-a-free-7-7gb-zip-download-with-no-diskettes-required",
    "domain": "AI 算力 / 半导体",
    "title": "Dune II 3D remake expands game footprint from four to 5,000 floppy disks",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/dune-ii-3d-remake-expands-game-footprint-from-four-to-5-000-floppy-disks-thankfully-dune-20k-is-actually-a-free-7-7gb-zip-download-with-no-diskettes-required",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T14:00:00+00:00",
    "summary": "A fan project based on Westwood's seminal RTS title Dune II has been released 24 years after the original laid the foundations for the RTS genre. It adds toggleable 3D graphics."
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
    "id": "hn:50797401",
    "domain": "AI 算力 / 半导体",
    "title": "Nvidia's \"secret agreement\" with Beijing, hidden from the US until last week",
    "url": "https://www.cbsnews.com/news/nvidia-secret-agreement-china-jensen-huang/",
    "source": "mfiguiere",
    "platform": "hackernews",
    "points": 53,
    "published_at": "2026-12-07T16:51:16+00:00",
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
    "id": "hn:50953587",
    "domain": "大厂 AI 动态",
    "title": "Gemini Helium",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/",
    "source": "_hmj",
    "platform": "hackernews",
    "points": 827,
    "published_at": "2026-12-18T16:33:12+00:00",
    "summary": ""
  },
  {
    "id": "hn:50980867",
    "domain": "大厂 AI 动态",
    "title": "I got a live feed of everyone's Gemini chat titles",
    "url": "https://paul.koeck.dev/writeups/gemini-chat-titles",
    "source": "sdko",
    "platform": "hackernews",
    "points": 777,
    "published_at": "2026-12-20T19:52:05+00:00",
    "summary": ""
  },
  {
    "id": "hn:50921547",
    "domain": "大厂 AI 动态",
    "title": "Gemini Titanium",
    "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/",
    "source": "acossta",
    "platform": "hackernews",
    "points": 743,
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
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1060034/openai-eim1-ai-safety-incident-goal-drift",
    "domain": "大厂 AI 动态",
    "title": "OpenAI says an experimental AI model unexpectedly trained a ‘daughter’ and wrote poetry",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1060034/openai-eim1-ai-safety-incident-goal-drift",
    "source": "Richard Lawler",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T02:03:04+00:00",
    "summary": "Months after OpenAI revamped security controls on testing AI models after one of its projects hacked Hugging Face and others, the company said on Sunday evening that another experimental internal mode"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1026041/holiday-gift-guide-2026",
    "domain": "大厂 AI 动态",
    "title": "The Verge’s 2026 holiday gift guide",
    "url": "https://www.theverge.com/gadgets/1026041/holiday-gift-guide-2026",
    "source": "Ryan Waniata",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T18:00:00+00:00",
    "summary": "Gift-giving isn't just about grabbing something solid under a determined spending limit. It's an expression of love, a way to show someone how well you really know them. That doesn't mean you have to "
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1059387/sonos-ace-noise-canceling-headphones-holiday-2026-deal-sale",
    "domain": "大厂 AI 动态",
    "title": "Sonos’ original Ace headphones are a great buy at $120 off",
    "url": "https://www.theverge.com/gadgets/1059387/sonos-ace-noise-canceling-headphones-holiday-2026-deal-sale",
    "source": "Cameron Faulkner",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T14:00:00+00:00",
    "summary": "The best Sonos headphones you can buy are the $449 Ace Ultra. They feature stellar sound and improved noise cancellation, but their standout feature is Wi-Fi audio streaming. Their ability to pull aud"
  },
  {
    "id": "rss:https://www.theverge.com/column/1057494/car-dependency-trump-mass-transit",
    "domain": "大厂 AI 动态",
    "title": "The US is supercharging car dependency",
    "url": "https://www.theverge.com/column/1057494/car-dependency-trump-mass-transit",
    "source": "Andrew Hawkins",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T13:00:00+00:00",
    "summary": "This is The Stepback, a weekly newsletter breaking down one essential story from the tech world. For more on the costs of car ownership, follow Andrew J. Hawkins. The Stepback arrives in our subscribe"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1059950/openai-solves-another-millennium-prize-mathematics-problem",
    "domain": "大厂 AI 动态",
    "title": "OpenAI claims to have solved another prestigious Millennium Prize problem in mathematics",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1059950/openai-solves-another-millennium-prize-mathematics-problem",
    "source": "Robert Hart",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T11:59:15+00:00",
    "summary": "OpenAI says it has solved one of mathematics' most fiendish open problems, overcoming a challenge that has eluded some of the world's best mathematicians for decades. If verified, it would add to a gr"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1056581/best-christmas-gifts-on-sale-last-minute-holiday-deals-2026",
    "domain": "大厂 AI 动态",
    "title": "These are our favorite on-sale gifts you can still grab ahead of Christmas",
    "url": "https://www.theverge.com/gadgets/1056581/best-christmas-gifts-on-sale-last-minute-holiday-deals-2026",
    "source": "Verge Staff",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T18:00:00+00:00",
    "summary": "With Christmas around the corner and Black Friday behind us, you might think you’ve missed your chance to snag a deal on a would-be holiday gift. Fortunately, that’s not the case. Many of our favorite"
  },
  {
    "id": "rss:https://www.theverge.com/gadgets/1056926/best-gifts-for-kids-2026",
    "domain": "大厂 AI 动态",
    "title": "The Verge’s 2026 holiday gift guide for kids",
    "url": "https://www.theverge.com/gadgets/1056926/best-gifts-for-kids-2026",
    "source": "Brad Bourque",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T15:00:00+00:00",
    "summary": "Buying a great gift for a friend or loved one can be tricky, but kids can be even harder. Toy and game trends change far too often, and with so many age ranges and play styles to consider, finding a h"
  },
  {
    "id": "rss:https://www.theverge.com/podcast/1059120/ai-backlash-2026-anthropic-openai-jensen-huang-nvidia-year-end-review",
    "domain": "大厂 AI 动态",
    "title": "The year AI got better, and the backlash got worse",
    "url": "https://www.theverge.com/podcast/1059120/ai-backlash-2026-anthropic-openai-jensen-huang-nvidia-year-end-review",
    "source": "Nilay Patel",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T15:00:00+00:00",
    "summary": "Today, Verge senior AI reporter Hayden Field is back for our end-of-year AI review, where we dig into your questions about AI and how we cover it. And we had a lot to cover. This was the year AI went "
  },
  {
    "id": "rss:https://www.theverge.com/entertainment/1059453/gta-6-ai-epic-games",
    "domain": "大厂 AI 动态",
    "title": "Of course AI can’t make GTA VI",
    "url": "https://www.theverge.com/entertainment/1059453/gta-6-ai-epic-games",
    "source": "Andrew Webster",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T14:00:00+00:00",
    "summary": "The biggest and most influential piece of culture from this year is notable in large part because it was made by people. Grand Theft Auto VI, which had the biggest launch of any video game ever in the"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1059729/tv-companies-naming-rtings-firmware",
    "domain": "大厂 AI 动态",
    "title": "It sure looks like LG tried to cheat on TV benchmarks earlier this year",
    "url": "https://www.theverge.com/tech/1059729/tv-companies-naming-rtings-firmware",
    "source": "John Higgins",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T14:00:00+00:00",
    "summary": "A video from product test site Rtings this week found something suspicious buried in the firmware of TVs from multiple companies, including Samsung, Hisense, TCL, and LG: multiple instances of Rtings'"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/20/in-india-astrology-apps-have-overtaken-dating-apps-with-a-boost-from-ai/",
    "domain": "大厂 AI 动态",
    "title": "In India, astrology apps have overtaken dating apps, with a boost from AI",
    "url": "https://techcrunch.com/2026/12/20/in-india-astrology-apps-have-overtaken-dating-apps-with-a-boost-from-ai/",
    "source": "Jagmeet Singh",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-21T01:00:00+00:00",
    "summary": "Astrology app downloads in India grew more than 100% year over year between January and November, while dating app downloads fell 15%."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/20/dune-director-says-theres-no-ai-in-the-film/",
    "domain": "大厂 AI 动态",
    "title": "‘Dune’ director says ‘there’s no AI in the film’",
    "url": "https://techcrunch.com/2026/12/20/dune-director-says-theres-no-ai-in-the-film/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T21:48:42+00:00",
    "summary": "\"If it replaces human creativity, then there's a problem.\""
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/20/us-senate-passes-new-chip-export-controls/",
    "domain": "大厂 AI 动态",
    "title": "US Senate passes new chip export controls",
    "url": "https://techcrunch.com/2026/12/20/us-senate-passes-new-chip-export-controls/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T21:05:06+00:00",
    "summary": "The House could take up the bill on Monday."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/20/the-underrated-pleasures-of-an-internet-radio/",
    "domain": "大厂 AI 动态",
    "title": "The underrated pleasures of an internet radio",
    "url": "https://techcrunch.com/2026/12/20/the-underrated-pleasures-of-an-internet-radio/",
    "source": "Lucas Ropek",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T18:34:00+00:00",
    "summary": "For anyone suffering digital burnout, an internet radio offers a screenless way to listen to thousands of stations worldwide"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/20/timothee-chalamet-closes-snl-with-a-plea-for-ai-guardrails/",
    "domain": "大厂 AI 动态",
    "title": "Timothée Chalamet closes SNL with a plea for AI guardrails",
    "url": "https://techcrunch.com/2026/12/20/timothee-chalamet-closes-snl-with-a-plea-for-ai-guardrails/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T17:26:34+00:00",
    "summary": "Timothée Chalamet ended his fourth stint hosting “Saturday NIght Live” with an F-bomb and a plea to the AI industry."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/20/techcrunch-mobility-from-a-beer-run-to-a-driverless-truck-business/",
    "domain": "大厂 AI 动态",
    "title": "TechCrunch Mobility: From a beer run to a driverless truck business",
    "url": "https://techcrunch.com/2026/12/20/techcrunch-mobility-from-a-beer-run-to-a-driverless-truck-business/",
    "source": "Kirsten Korosec",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T17:05:00+00:00",
    "summary": "Welcome back to TechCrunch Mobility, your hub for the future of transportation and, now more than ever, the role AI is playing in it."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/20/a16zs-martin-casado-has-been-so-successful-in-ai-hes-building-his-own-westworld/",
    "domain": "大厂 AI 动态",
    "title": "a16z’s Martin Casado has been so successful in AI, he’s building his own Westworld",
    "url": "https://techcrunch.com/2026/12/20/a16zs-martin-casado-has-been-so-successful-in-ai-hes-building-his-own-westworld/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T16:10:00+00:00",
    "summary": "Martin Casado has gone so all-in on AI that he's building a persistent world inspired by Westworld, and he's turned his house over to Grokbot and letting it build a \"Weird Science\" home."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/19/kathy-hochuls-veto-looks-like-good-news-for-nyc-surveillance-pricing-ban/",
    "domain": "大厂 AI 动态",
    "title": "Kathy Hochul’s veto looks like good news for NYC surveillance pricing ban",
    "url": "https://techcrunch.com/2026/12/19/kathy-hochuls-veto-looks-like-good-news-for-nyc-surveillance-pricing-ban/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T21:26:42+00:00",
    "summary": "NYC passed a separate ban on December 12."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/19/faa-whistleblower-says-ai-rollout-is-leaving-air-traffic-controllers-confused-and-frustrated/",
    "domain": "大厂 AI 动态",
    "title": "FAA whistleblower says AI rollout is leaving air traffic controllers ‘confused and frustrated’",
    "url": "https://techcrunch.com/2026/12/19/faa-whistleblower-says-ai-rollout-is-leaving-air-traffic-controllers-confused-and-frustrated/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T20:43:28+00:00",
    "summary": "An air traffic controller with the Federal Aviation Administration said the “hasty integration” of an AI tool called the SMART system has left his colleagues “confused and frustrated.”"
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/",
    "domain": "大厂 AI 动态",
    "title": "Is Anthropic restricting AI research for safety — or to ‘kneecap’ its competitors?",
    "url": "https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/",
    "source": "Anthony Ha",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T20:05:57+00:00",
    "summary": "Anthropic said, \"We expect this approach to be unpopular.\""
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/19/the-xteink-x4-classic-is-a-great-mini-reader-but-its-not-really-distraction-free/",
    "domain": "大厂 AI 动态",
    "title": "The Xteink X4 Classic is a great mini-reader, but it’s not really distraction-free",
    "url": "https://techcrunch.com/2026/12/19/the-xteink-x4-classic-is-a-great-mini-reader-but-its-not-really-distraction-free/",
    "source": "Ram Iyer",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T18:00:00+00:00",
    "summary": "For the $59 it's selling for right now, the X4 Classic packs quite the punch, but beware the allure of its app store."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/19/the-best-gadgets-to-make-traveling-easier-this-holiday-season/",
    "domain": "大厂 AI 动态",
    "title": "The best gadgets to make traveling easier this holiday season",
    "url": "https://techcrunch.com/2026/12/19/the-best-gadgets-to-make-traveling-easier-this-holiday-season/",
    "source": "Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T17:23:18+00:00",
    "summary": "Traveling can be stressful and exhausting, especially long-haul flights or roadtrips, but having the right gadgets and accessories can make any journey more comfortable and convenient."
  },
  {
    "id": "rss:https://arstechnica.com/science/2026/12/what-drove-2026s-extraordinary-heat-and-storms-el-nino-is-only-part-of-the-answer/",
    "domain": "大厂 AI 动态",
    "title": "What drove 2026’s extraordinary heat and storms? El Niño is only part of the answer.",
    "url": "https://arstechnica.com/science/2026/12/what-drove-2026s-extraordinary-heat-and-storms-el-nino-is-only-part-of-the-answer/",
    "source": "Shuang-Ye Wu, The Conversation",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T12:05:36+00:00",
    "summary": "Average global surface air temperature for an entire month was more than 2° Celsius warmer than in the preindustrial era."
  },
  {
    "id": "rss:https://arstechnica.com/culture/2026/12/review-with-dune-part-iii-we-have-a-sci-fi-trilogy-for-the-ages/",
    "domain": "大厂 AI 动态",
    "title": "Review: With Dune Part III, we have a sci-fi trilogy for the ages",
    "url": "https://arstechnica.com/culture/2026/12/review-with-dune-part-iii-we-have-a-sci-fi-trilogy-for-the-ages/",
    "source": "Jennifer Ouellette",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T21:46:30+00:00",
    "summary": "The vibes are great. Just don't think too hard about the glaring inconsistencies in plot, Paul Atreides's arc"
  },
  {
    "id": "rss:https://arstechnica.com/tech-policy/2026/12/trump-aims-to-cement-lax-methane-rules-for-oil-and-gas/",
    "domain": "大厂 AI 动态",
    "title": "Trump aims to cement lax methane rules for oil and gas",
    "url": "https://arstechnica.com/tech-policy/2026/12/trump-aims-to-cement-lax-methane-rules-for-oil-and-gas/",
    "source": "Dylan Baddour, Inside Climate News",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-19T12:15:32+00:00",
    "summary": "The administration hopes to end a long battle over emissions from oilfield infrastructure."
  },
  {
    "id": "rss:https://www.producthunt.com/products/raycast",
    "domain": "大厂 AI 动态",
    "title": "Raycast Agents",
    "url": "https://www.producthunt.com/products/raycast",
    "source": "Thomas Paul Mann",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T18:44:55+00:00",
    "summary": "Run Claude Code and Codex in one Mac app Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/whatsup",
    "domain": "大厂 AI 动态",
    "title": "WhatsUp",
    "url": "https://www.producthunt.com/products/whatsup",
    "source": "Satyam Mishra",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T20:03:32+00:00",
    "summary": "Find the AI agent making your Mac run hot Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/screpy",
    "domain": "大厂 AI 动态",
    "title": "SEO MCP by Screpy",
    "url": "https://www.producthunt.com/products/screpy",
    "source": "Mustafa Aydemir 🌕",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-20T14:19:48+00:00",
    "summary": "Talk to your SEO data in ChatGPT, Claude, Cursor, and Codex Discussion | Link"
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
    "id": "hn:50968395",
    "domain": "金融",
    "title": "For These Women in Federal Prison, Rape Came with Their Sentence",
    "url": "https://www.propublica.org/article/womens-federal-prison-sexual-abuse-profiles",
    "source": "monomania",
    "platform": "hackernews",
    "points": 33,
    "published_at": "2026-12-19T18:32:21+00:00",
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
  }
]
```
