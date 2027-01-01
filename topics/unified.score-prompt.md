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

- 今日日期：`2027-01-01`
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
  "date": "2027-01-01",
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
    "points": 2953780,
    "published_at": "2026-08-10T06:05:50+00:00",
    "summary": "这可能是B站最全的WorkBuddy免费教程。咱们把付费课程做成了免费课程，感谢观众大老爷的两币奉上，有喜欢的也可以一键三连。 评论“蓝皮书”领取全套资料\n我花了整整一周，从安装到实战到管理思维，把WorkBuddy这个腾讯云AI桌面工作台拆成了10步，每一步都带实操。你不需要任何基础，跟着点就行。"
  },
  {
    "id": "bvid:BV1xwVr6FEh4",
    "domain": "AI",
    "title": "【全748集】目前B站最全最细的AI Agent开发零基础教程，2026最新版，包含所有干货！七天就能从小白到大神！少走99%的弯路！学完即就业，带你玩转AI！",
    "url": "http://www.bilibili.com/video/av116680671890321",
    "source": "AI大模型码农",
    "platform": "bilibili",
    "points": 1859363,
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
    "points": 1577908,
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
    "points": 1571174,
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
    "points": 784205,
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
    "points": 600512,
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
    "points": 557454,
    "published_at": "2026-11-08T09:14:07+00:00",
    "summary": "最近Claude桌面端（Claude Desktop） 有了一大波功能更新。随着一步步的迭代，它已经把 Claude Code 的编程、Claude Design 的设计，以及 Claude Cowork 的办公等核心能力，全部收入了同一个桌面客户端，特别是Claude Code已经从原本黑乎乎的命令行工具，进化成了桌面客户端的完全体形态。再搭配上超强的Opus5.5 模型，已经能称得上是地表顶级"
  },
  {
    "id": "bvid:BV1468g6DEWs",
    "domain": "AI",
    "title": "【全100集】(允许白嫖) 2026最全最细的AI教程零基础入门到精通，一周带你小白变大神！全程干货无废话！存下吧，少走99%的弯路！",
    "url": "http://www.bilibili.com/video/av117115386404821",
    "source": "AI产品经理入门教程-",
    "platform": "bilibili",
    "points": 399375,
    "published_at": "2026-08-18T13:11:45+00:00",
    "summary": "【2026最新版AI教程零基础入门到精通｜配套学习路线+工具包+实战项目，看置顶评论自取】\n 本套教程专为零基础设计，从AI是什么到独立用AI解决实际问题，手把手带你系统走完从入门到精通的完整路径。 ✅ AI认知入门：什么是AI/大模型、它们能做什么不能做什么、别被营销话术忽悠\n✅ 核心技能掌握：提示词工程、多轮对话技巧、让AI稳定输出的方法论\n✅ 进阶能力突破：AI工作流搭建、智能体开发、多工具"
  },
  {
    "id": "bvid:BV1vG8QzcE5X",
    "domain": "AI",
    "title": "Claude使用指南，claude code零基础教程，claude code安装配置到实战",
    "url": "http://www.bilibili.com/video/av114933744272468",
    "source": "尚硅谷",
    "platform": "bilibili",
    "points": 360715,
    "published_at": "2025-07-30T02:00:00+00:00",
    "summary": "【课程简介】从概念到安装，再到Claude Code的具体使用，开发效率原地起飞！"
  },
  {
    "id": "bvid:BV1Cx6oBAETu",
    "domain": "AI",
    "title": "AI 编程工具巅峰对决",
    "url": "http://www.bilibili.com/video/av115876875469556",
    "source": "数字游牧人",
    "platform": "bilibili",
    "points": 260517,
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
    "points": 258806,
    "published_at": "2026-06-02T05:57:01+00:00",
    "summary": "【2026最新版】这绝对是B站讲的最好的Cursor全流程实战教程， 全程干货无废话，学完即就业！\n视频教程 附 所需源码 文档 软件"
  },
  {
    "id": "bvid:BV13A2WzHEwS",
    "domain": "AI",
    "title": "2027年AI学习指南：换个视角掌握所有AI Agent",
    "url": "http://www.bilibili.com/video/av117861989221779",
    "source": "Topbook",
    "platform": "bilibili",
    "points": 182711,
    "published_at": "2026-12-28T04:23:45+00:00",
    "summary": "这张图，在最近一年帮我用完全不同的视角，理解和掌握了目前市面上几乎所有 AI Agent 工具。让我知道到底应该拿它们来帮我做哪些事情，以及要用好它们，我到底应该具备哪些能力，又该如何习得这些能力。简单来说，现在大部分的 AI Agent 工具都是一种「元工具」（Meta Tool）。具体而言，它们是制造工具的工具、驱动工具的工具、连接工具的工具、摧毁工具的工具，最后，他们本身也是成为工具的工具。"
  },
  {
    "id": "bvid:BV1PgCmY9EKu",
    "domain": "AI",
    "title": "Cursor教程：实现自动化写文章，让AI 7*24小时为你打工｜ChatGPT｜AI进化论-花生",
    "url": "http://www.bilibili.com/video/av113328902905646",
    "source": "花叔v",
    "platform": "bilibili",
    "points": 135854,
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
    "points": 118104,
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
    "points": 101666,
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
    "points": 84021,
    "published_at": "2026-11-19T09:13:50+00:00",
    "summary": "这个合集用大白话讲清 Claude Code，先说清楚它到底是什么、能帮你做什么，再带你装好并配好环境；接着讲权限与控制模式、内置命令的用法，让它按你的规矩干活；然后一步步接上 MCP 用外部工具、写 Skill 复用常用能力、配 Hooks 做自动化、拆子智能体分工，最后用 SDD 规范把需求到代码的流程固定下来。全程按真实操作演示，每集都能跟着做，遇到坑也能提前避开，建议先收藏慢慢看。"
  },
  {
    "id": "bvid:BV1uVSUBkEfZ",
    "domain": "AI",
    "title": "Microsoft Copilot完整教程(上) 从入门到Agent 一站式掌握AI办公",
    "url": "http://www.bilibili.com/video/av116351721084069",
    "source": "星小脉",
    "platform": "bilibili",
    "points": 57994,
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
    "points": 51497,
    "published_at": "2026-04-16T17:16:48+00:00",
    "summary": "Cursor 助手已发布！下载使用文档：https://docs.leokun.cn\n\n我在本地实现了Cursor 的大部分官方服务(主要是bidi+runSSE的grpc)，然后以标准的 Openai API 或Anthropic接口直接发送给其他 API，全程流量都没有到 cursor官方，真正的 local first，支持思维链，支持局域网地址"
  },
  {
    "id": "bvid:BV1vm2DzKEwd",
    "domain": "AI",
    "title": "我被 AI 虐成狗的一年。。鱼皮 26 年终总结",
    "url": "http://www.bilibili.com/video/av117879001391097",
    "source": "程序员鱼皮",
    "platform": "bilibili",
    "points": 38451,
    "published_at": "2026-12-31T04:29:38+00:00",
    "summary": "程序员鱼皮 2026 年终复盘，聊聊 AI 时代程序员工作、带团队创业和产品出海的真实经历，包括开源 AI 编程教程、开发多款软件产品、平台突破 100 万粉、利用 Agent 优化工作流、出海做产品变现等等，希望能给你带来收获。\n编程学习教程+实战项目+简历模板：codefather.cn\n免费 AI 编程教程：github.com/liyupi/ai-guide\n记得三连支持、关注鱼皮，让更多"
  },
  {
    "id": "bvid:BV1NpubzYE8c",
    "domain": "AI",
    "title": "Cursor用不了？三款AI编程工具完美代替Cursor",
    "url": "http://www.bilibili.com/video/av114863061864380",
    "source": "AI随风随风",
    "platform": "bilibili",
    "points": 30110,
    "published_at": "2025-07-16T13:10:54+00:00",
    "summary": "Cursor用不了？三款AI编程工具完美代替Cursor\naugmentCode\nTrae\nKiro"
  },
  {
    "id": "bvid:BV1spTy6DEb4",
    "domain": "AI",
    "title": "Claude code接管科研全流程：cc-kaiti 带你从 0 走到开题报告和答辩 PPT",
    "url": "http://www.bilibili.com/video/av116866278233889",
    "source": "做科研的大师兄",
    "platform": "bilibili",
    "points": 27786,
    "published_at": "2026-07-05T07:53:28+00:00",
    "summary": "十二年科研经验加持的课题开题Skill，从零开始到拿到一份完整的开题报告及开题PPT，仅需一天！\n\n本次视频分享的cc-kaiti这个skill文件及配套的资料包，在后台私我“cc开题”获取~"
  },
  {
    "id": "bvid:BV1hHSEzyEGZ",
    "domain": "AI",
    "title": "🚀全网首发！我彻底破解了claude的风控上报！来看它都会采集你的哪些数据？",
    "url": "http://www.bilibili.com/video/av117851788745387",
    "source": "WJZ_P",
    "platform": "bilibili",
    "points": 27559,
    "published_at": "2026-12-26T09:02:50+00:00",
    "summary": "我用了五个月的Ultra号在12月16日被封了，后面又注册了个pro的，只活了三天，A/你不是人啊！为了你，我要搓一个插件反检测😡！\n\n数年前接触过LiteloaderQQNT项目，最近想到应该可以在claude code的桌面端复刻出来，花了几天成功实现了，并且逆向了桌面端A➗的加密代码，发现里面上报了一百多项本地数据，几乎可以肯定就是用来风控账号的，所以做了个插件anti-check，反检测，"
  },
  {
    "id": "bvid:BV1KHxE6wE31",
    "domain": "AI",
    "title": "程序员编程都用啥？17个AI编程工具，从夯到拉排名",
    "url": "http://www.bilibili.com/video/av117517905365497",
    "source": "程序员Web3社区",
    "platform": "bilibili",
    "points": 18592,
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
    "points": 17872,
    "published_at": "2026-04-19T07:05:16+00:00",
    "summary": "站点\nhttps://www.micuapi.ai/\n文档\nhttps://docs.micuapi.ai/\ngit\nhttps://git-scm.com/install/windows\nnodejs\nhttps://nodejs.org/zh-cn/download"
  },
  {
    "id": "bvid:BV1NF2SzJE9e",
    "domain": "AI",
    "title": "【APEX英雄】房区实战｜顶门反打什么时候撤？看门板裂纹，抓准踹门时机，斜后跳滑抢先开枪｜Vibe Coding动画详解",
    "url": "http://www.bilibili.com/video/av117877826914830",
    "source": "信标电竞-APEX",
    "platform": "bilibili",
    "points": 17011,
    "published_at": "2026-12-30T23:22:01+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1aN2xzZEcD",
    "domain": "AI",
    "title": "vibe coding 蛇运动方式中的数学",
    "url": "http://www.bilibili.com/video/av117879974462572",
    "source": "金牛掰掰的多维宇宙",
    "platform": "bilibili",
    "points": 11665,
    "published_at": "2026-12-31T08:33:56+00:00",
    "summary": "-"
  },
  {
    "id": "bvid:BV1KF2SzJEa6",
    "domain": "AI",
    "title": "【APEX英雄】倒地盾的三种实战用法｜墙角架盾掩护换弹、霰弹枪盾边闪身，对手借盾时怎么配合收盾？｜Vibe Coding动画详解",
    "url": "http://www.bilibili.com/video/av117877826913254",
    "source": "信标电竞-APEX",
    "platform": "bilibili",
    "points": 7567,
    "published_at": "2027-01-01T00:00:00+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV16B2aztE7u",
    "domain": "AI",
    "title": "“我预算无限”！xQc用Grok 5做的网页游戏被2300人挤崩服，下一款AI只报价10.5美元，他张口就要最贵的服务器",
    "url": "http://www.bilibili.com/video/av117884269629020",
    "source": "阿尔伯特爱笑",
    "platform": "bilibili",
    "points": 7293,
    "published_at": "2027-01-01T02:42:26+00:00",
    "summary": "xQc让Grok 5做了个网页赛车游戏，把链接发给直播间，结果服务器内存爆了两回。轮到下一款坦克游戏，AI问要不要开每月10.5美元的服务器，他回：不在乎，上最贵的。中英字幕。"
  },
  {
    "id": "bvid:BV1QTywzHEXp",
    "domain": "AI",
    "title": "【吊打付费】绝对是B站讲的最细的Claude Code保姆级教程，从安装配置到企业级实战全流程，2027最新版，包含所有干货！七天就能从小白到大神！",
    "url": "http://www.bilibili.com/video/av117771744647871",
    "source": "Agent-智能体开发",
    "platform": "bilibili",
    "points": 5730,
    "published_at": "2026-12-12T05:47:15+00:00",
    "summary": "【吊打付费】绝对是B站讲的最细的Claude Code保姆级教程，从安装配置到企业级实战全流程，2027最新版，包含所有干货！七天就能从小白到大神！"
  },
  {
    "id": "bvid:BV1HMpM6JEFu",
    "domain": "AI",
    "title": "Cursor深度解析：资深工程师如何用Cursor实现10倍效率",
    "url": "http://www.bilibili.com/video/av117398569026478",
    "source": "莉雅水嘟嘟",
    "platform": "bilibili",
    "points": 4322,
    "published_at": "2026-10-07T08:09:27+00:00",
    "summary": "https://www.youtube.com/watch?v=CZUtIIK4fdw\n本期深度解析 Cursor：把 Cursor 里的 AI 想象成刚加入团队的天才工程师——它懂各种语言和框架，但不了解你的代码库、约定和目录结构。关键在于快速给它补齐上下文。\n\n视频将讲解 Cursor 的心智模型、Tab / Command K / Chat 三层 AI 参与方式，以及资深工程师如何借此大幅提"
  },
  {
    "id": "bvid:BV1YCCjzFE81",
    "domain": "AI",
    "title": "Cursor正式改名Grok Build，IDE时代结束。",
    "url": "http://www.bilibili.com/video/av117761510481285",
    "source": "王二讲Agent",
    "platform": "bilibili",
    "points": 4286,
    "published_at": "2026-12-10T10:23:21+00:00",
    "summary": "桌面端现在叫 Grok Build Desktop，终端版叫 Grok Build TUI。我只能说，AI 时代，一切都来得快，去得也快。"
  },
  {
    "id": "bvid:BV1Hx2UzkE85",
    "domain": "AI",
    "title": "为什么有的程序员一聊到Vibe Coding让 “文科生”接触到了编程会“破防”？",
    "url": "http://www.bilibili.com/video/av117878128904439",
    "source": "阿强的工作室",
    "platform": "bilibili",
    "points": 3495,
    "published_at": "2026-12-31T00:43:05+00:00",
    "summary": ""
  },
  {
    "id": "hn:51080837",
    "domain": "AI",
    "title": "Anthropic engineer confirms putting a trojan in Claude Desktop",
    "url": "https://twitter.com/addyosmani/status/2137276318526148657",
    "source": "stefan_",
    "platform": "hackernews",
    "points": 3098,
    "published_at": "2026-12-28T02:32:15+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1Q4kazAE8i",
    "domain": "AI",
    "title": "【cursor】2026年最新版免费永久使用cursor使用教程，程序员编程必备，史上最强AI编程工具(附安装包)",
    "url": "http://www.bilibili.com/video/av117731999421870",
    "source": "一月还会远吗",
    "platform": "bilibili",
    "points": 3028,
    "published_at": "2026-12-05T05:20:05+00:00",
    "summary": ""
  },
  {
    "id": "hn:50965083",
    "domain": "AI",
    "title": "Anthropic is becoming one of the greatest threats to scientific freedom",
    "url": "https://twitter.com/mark_k/status/2134189805395120497",
    "source": "fauigerzigerk",
    "platform": "hackernews",
    "points": 2953,
    "published_at": "2026-12-19T14:06:24+00:00",
    "summary": ""
  },
  {
    "id": "hn:51086611",
    "domain": "AI",
    "title": "Anthropic is stealing researchers' work and banning their accounts?",
    "url": "https://twitter.com/centendwiz/status/2137249654743941211",
    "source": "helsinkiandrew",
    "platform": "hackernews",
    "points": 2075,
    "published_at": "2026-12-28T12:36:17+00:00",
    "summary": ""
  },
  {
    "id": "hn:50968353",
    "domain": "AI",
    "title": "Tell HN: Opus 5.5 refuses to work on any “biology-adjacent” code",
    "url": "https://news.ycombinator.com/item?id=50968353",
    "source": "f6v",
    "platform": "hackernews",
    "points": 1894,
    "published_at": "2026-12-19T18:29:30+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV1LYja6ZEUd",
    "domain": "AI",
    "title": "【中英双语】28分钟掌握95% Claude Code技能，效率翻倍实战全流程 | Nate Herk | AI Automation",
    "url": "http://www.bilibili.com/video/av116772007056451",
    "source": "名校课程-顶级中配",
    "platform": "bilibili",
    "points": 1908,
    "published_at": "2026-06-19T03:44:00+00:00",
    "summary": "Claude Code技能是提升编程效率的利器，本视频从零开始讲解技能的概念、原理和构建方法，并现场演示完整搭建过程。无论你是AI新手还是老手，都能快速掌握95%的核心技能，实现自动化编程，让生产力翻倍。\n\n🎬 章节\n00:00 开场与现场演示\n02:41 什么是技能\n03:35 为什么你应该关心\n05:24 技能的结构剖析\n06:45 参考文件\n11:00 Claude如何判断使用技能\n13:1"
  },
  {
    "id": "hn:50983207",
    "domain": "AI",
    "title": "Goodbye, Anthropic",
    "url": "https://verne.sh/goodbye-anthropic/",
    "source": "v_e_r_n_e",
    "platform": "hackernews",
    "points": 1797,
    "published_at": "2026-12-20T23:50:36+00:00",
    "summary": ""
  },
  {
    "id": "hn:51002442",
    "domain": "AI",
    "title": "Claude won't finish an XSS audit on my own website without “Defense Access”",
    "url": "https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27",
    "source": "hoodied",
    "platform": "hackernews",
    "points": 1777,
    "published_at": "2026-12-22T06:05:14+00:00",
    "summary": ""
  },
  {
    "id": "hn:50976255",
    "domain": "AI",
    "title": "Block Anthropic traffic from your websites",
    "url": "https://github.com/LEXUGE/robotic",
    "source": "ashbreaker",
    "platform": "hackernews",
    "points": 1664,
    "published_at": "2026-12-20T12:37:23+00:00",
    "summary": ""
  },
  {
    "id": "hn:51019938",
    "domain": "AI",
    "title": "Tell HN: Claude is stopping my everything",
    "url": "https://news.ycombinator.com/item?id=51019938",
    "source": "cik",
    "platform": "hackernews",
    "points": 1651,
    "published_at": "2026-12-23T08:07:08+00:00",
    "summary": ""
  },
  {
    "id": "bvid:BV117USz9E9z",
    "domain": "AI",
    "title": "【豆包工作agent实操教学】拆解AI完整工作流，零基础也能一次跑通！（第四集）",
    "url": "http://www.bilibili.com/video/av117833904168405",
    "source": "豆包工作进阶训练营",
    "platform": "bilibili",
    "points": 1539,
    "published_at": "2026-12-31T03:00:00+00:00",
    "summary": "想把一套工作流程亲手跑一遍，却卡在配音、开源应用报错、排会和复核清单？《豆包工作agent全套实操教程》用AI备音轨、解释依赖报错、写排会指令，并整理简历疑点与财报核查，让流程顺畅跑通、逐项可复核。"
  },
  {
    "id": "bvid:BV1vb1fz4Edg",
    "domain": "AI",
    "title": "豆包工作agent实战案例解析，AI新手直接照着做！建议收藏！（第四集）",
    "url": "http://www.bilibili.com/video/av117862626757029",
    "source": "豆包工作进阶路线图",
    "platform": "bilibili",
    "points": 1509,
    "published_at": "2026-12-31T03:00:00+00:00",
    "summary": "一篇内容改多版费劲？《豆包工作agent多格式内容创作实操教程》用AI定选题角度、搭结构写正文、改短视频脚本，一稿多版分发并去AI味、收口交付格式，帮你高效完成多格式交付。"
  },
  {
    "id": "bvid:BV1KJUSzWEKU",
    "domain": "AI",
    "title": "【豆包工作agent实战教学】拆解AI工作流，零基础小白也能快速上手！（第四集）",
    "url": "http://www.bilibili.com/video/av117833954564656",
    "source": "豆包工作进阶实战课",
    "platform": "bilibili",
    "points": 1436,
    "published_at": "2026-12-31T03:00:00+00:00",
    "summary": "写教案没头绪？《豆包工作agent教案设计实操教程》用AI解读课标教材、细化学情目标、设计重难点与问题链作业、排版板书并反思迭代，六集教你做出教案模板 SOP。"
  },
  {
    "id": "bvid:BV1DdUkzyE5u",
    "domain": "AI",
    "title": "【AI提效干货】豆包工作agent实战全拆解，小白学完直接上手！（第四集）",
    "url": "http://www.bilibili.com/video/av117829223319114",
    "source": "豆包工作进阶路线图",
    "platform": "bilibili",
    "points": 1386,
    "published_at": "2026-12-31T03:00:00+00:00",
    "summary": "明天要讲方案，材料却散在各处？《豆包工作agent超全实操教程》用AI保留金句出处、对照忙闲约评审、整理展示页，并交叉核对财报、写清量化验收，帮你把材料收齐、讲得清楚。"
  },
  {
    "id": "bvid:BV13xUUz8EGc",
    "domain": "AI",
    "title": "豆包工作agent深度实战课，AI提效技巧大公开！全程干货0废话！速存（第三集）",
    "url": "http://www.bilibili.com/video/av117834541695910",
    "source": "豆包工作避雷指南",
    "platform": "bilibili",
    "points": 1374,
    "published_at": "2026-12-31T03:00:00+00:00",
    "summary": "面试撞档、报名超员、补货预算和加班记录易漏？《豆包工作agent全新升级版实操教程》用AI核面试排期、去重内训名单、重算补货预算、复核未提交加班并标明归还条件，批量核对规避疏漏。学完可复用到日常事务，减少漏项与重复核对，提升效率与结果一致性。"
  },
  {
    "id": "hn:51002896",
    "domain": "AI",
    "title": "Ask HN: Where did you move to from Claude Code",
    "url": "https://news.ycombinator.com/item?id=51002896",
    "source": "fnoef",
    "platform": "hackernews",
    "points": 1422,
    "published_at": "2026-12-22T07:21:28+00:00",
    "summary": ""
  },
  {
    "id": "hn:51002983",
    "domain": "AI",
    "title": "I'm canceling my Anthropic Max subscription",
    "url": "https://news.ycombinator.com/item?id=51002983",
    "source": "Can_K",
    "platform": "hackernews",
    "points": 1315,
    "published_at": "2026-12-22T07:34:38+00:00",
    "summary": ""
  },
  {
    "id": "hn:51000839",
    "domain": "AI",
    "title": "DeepSeek prices may be causing Anthropic to influence government regulations",
    "url": "https://mutable.cc/blog/deepseek-is-crushing-anthropic/",
    "source": "0xbadcafebee",
    "platform": "hackernews",
    "points": 1244,
    "published_at": "2026-12-22T02:18:16+00:00",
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
    "id": "rss:https://www.tomshardware.com/software/linux/open-source-nouveau-linux-driver-reaches-60-percent-of-nvidias-binary-performance-year-on-year-10-percent-speed-bump-is-welcome-news-for-open-source-gamers",
    "domain": "AI 算力 / 半导体",
    "title": "Open-source Nouveau Linux driver reaches 60% of Nvidia's binary performance",
    "url": "https://www.tomshardware.com/software/linux/open-source-nouveau-linux-driver-reaches-60-percent-of-nvidias-binary-performance-year-on-year-10-percent-speed-bump-is-welcome-news-for-open-source-gamers",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T13:20:00+00:00",
    "summary": "Nouveau Linux graphics driver bumps performance to 60% of Nvidia's 620.73 binaries — year-on-year 10% speed bump is welcome news for open-source gamers."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/gtx-1650-owner-unlocks-full-rtx-2070-core-count-from-salvaged-tu106-silicon-on-budget-card-software-tool-takes-card-from-896-to-2-304-cuda-cores-and-wakes-up-dormant-tensor-cores",
    "domain": "AI 算力 / 半导体",
    "title": "Budget GTX 1650 unlocked to full RTX 2070 core count via USB tool",
    "url": "https://www.tomshardware.com/pc-components/gpus/gtx-1650-owner-unlocks-full-rtx-2070-core-count-from-salvaged-tu106-silicon-on-budget-card-software-tool-takes-card-from-896-to-2-304-cuda-cores-and-wakes-up-dormant-tensor-cores",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T13:00:00+00:00",
    "summary": "A GeForce GTX 1650 owner has used the free nv-uefi-unlocker tool to enable 2,304 CUDA cores and dormant Tensor Cores on their card's salvaged Nvidia TU106 GPU, matching the core count of the RTX 2070 "
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/data-centers/smuggling-operation-sets-fire-to-data-center-as-part-of-ploy-to-move-nvidia-ai-chips-into-china-chips-allegedly-sold-at-a-50-percent-markup-fire-erases-paper-trail",
    "domain": "AI 算力 / 半导体",
    "title": "Smuggling operation sets fire to data center as part of ploy to move Nvidia AI chips into China",
    "url": "https://www.tomshardware.com/tech-industry/data-centers/smuggling-operation-sets-fire-to-data-center-as-part-of-ploy-to-move-nvidia-ai-chips-into-china-chips-allegedly-sold-at-a-50-percent-markup-fire-erases-paper-trail",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T12:44:28+00:00",
    "summary": "How far would smugglers go now that the U.S. Congress passed a much tighter export control law?"
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/semiconductors/silver-smuggling-seizures-surge-7x-in-hong-kong-semiconductor-and-electronics-industries-drive-demand-for-precious-metal",
    "domain": "AI 算力 / 半导体",
    "title": "Silver smuggling seizures surge 7X in Hong Kong",
    "url": "https://www.tomshardware.com/tech-industry/semiconductors/silver-smuggling-seizures-surge-7x-in-hong-kong-semiconductor-and-electronics-industries-drive-demand-for-precious-metal",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T12:40:00+00:00",
    "summary": "Hong Kong customers seize more smuggled silver than ever, but final customers for this metail are unclear."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/nintendo/software-engineer-cracks-nintendo-switch-2-dock-check-with-gpt-6-3-astra-and-gemini-neon-1-907-byte-patch-turns-baseus-usb-c-hub-into-a-4k-60hz-hdr-dock",
    "domain": "AI 算力 / 半导体",
    "title": "Software engineer cracks Nintendo Switch 2 dock check with GPT-6.3 Astra and Gemini Neon",
    "url": "https://www.tomshardware.com/video-games/nintendo/software-engineer-cracks-nintendo-switch-2-dock-check-with-gpt-6-3-astra-and-gemini-neon-1-907-byte-patch-turns-baseus-usb-c-hub-into-a-4k-60hz-hdr-dock",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T12:20:00+00:00",
    "summary": "A software engineer used AI tools to patch a Baseus USB-C hub’s firmware so it works as a Nintendo Switch 2 dock with 4K HDR."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/storage/micron-swaps-eight-year-old-2tb-sata-ssd-for-a-4tb-pcie-5-0-crucial-t710-worth-usd794-customer-endures-57-day-rma-ordeal-and-contacts-regulators-to-get-warranty-honored",
    "domain": "AI 算力 / 半导体",
    "title": "Micron swaps eight-year-old 2TB SATA SSD for a 4TB PCIe 5.0 Crucial T710 worth $794",
    "url": "https://www.tomshardware.com/pc-components/storage/micron-swaps-eight-year-old-2tb-sata-ssd-for-a-4tb-pcie-5-0-crucial-t710-worth-usd794-customer-endures-57-day-rma-ordeal-and-contacts-regulators-to-get-warranty-honored",
    "source": "Bruno Ferreira",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T12:00:00+00:00",
    "summary": "A Tom's Hardware reader recently sent off his Crucial MX500 SATA SSD for a warranty replacement. But after the company extended him a generous replacement offer with a newer drive, he had to embark on"
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/retro-gaming/streamer-stages-all-29-440-words-of-hamlet-inside-an-unmodified-40kb-super-mario-bros-cartridge-ace-glitch-feeds-audio-and-visuals-through-controller-ports-at-15-700-checks-per-second",
    "domain": "AI 算力 / 半导体",
    "title": "Streamer stages all 29,440 words of Hamlet inside an unmodified 40KB Super Mario Bros. cartridge",
    "url": "https://www.tomshardware.com/video-games/retro-gaming/streamer-stages-all-29-440-words-of-hamlet-inside-an-unmodified-40kb-super-mario-bros-cartridge-ace-glitch-feeds-audio-and-visuals-through-controller-ports-at-15-700-checks-per-second",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T11:30:00+00:00",
    "summary": "A streamer used a glitch in Super Mario Bros. to stage all of Shakespeare’s Hamlet, voices included, with only controller inputs."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/space/elon-musks-spacex-reveals-605-satellite-lunarlink-constellation-to-bring-high-speed-internet-to-the-moon-lunar-satellite-constellation-would-connect-to-starlink-using-optical-links",
    "domain": "AI 算力 / 半导体",
    "title": "Elon Musk's SpaceX reveals 605-satellite Lunarlink constellation to bring high-speed internet to the Moon",
    "url": "https://www.tomshardware.com/tech-industry/space/elon-musks-spacex-reveals-605-satellite-lunarlink-constellation-to-bring-high-speed-internet-to-the-moon-lunar-satellite-constellation-would-connect-to-starlink-using-optical-links",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T11:00:00+00:00",
    "summary": "These satellites will support lunar missions and, eventually, the lunar surface, too."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-is-destroying-the-job-market-in-the-uk-a-recruitment-firm-reports-a-near-80-drop-in-jobs-for-graduates-and-programming-roles-are-among-the-most-impacted",
    "domain": "AI 算力 / 半导体",
    "title": "AI is destroying the UK job market — recruitment firm reports a near 80% drop in jobs for graduates, and programming roles are among the most impacted",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-is-destroying-the-job-market-in-the-uk-a-recruitment-firm-reports-a-near-80-drop-in-jobs-for-graduates-and-programming-roles-are-among-the-most-impacted",
    "source": "Monica J White",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T18:59:33+00:00",
    "summary": "UK's biggest recruitment firm Reed says that the number of graduate jobs advertised on its website dropped drastically."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/early-moore-threads-s180-rt-performance-falls-short-of-its-paper-potential-new-chinese-flagship-card-trades-blows-with-the-rtx-5060-in-ray-traced-3dmark-speed-way-test",
    "domain": "AI 算力 / 半导体",
    "title": "Early Moore Threads S180 RT performance falls short of its paper potential",
    "url": "https://www.tomshardware.com/pc-components/gpus/early-moore-threads-s180-rt-performance-falls-short-of-its-paper-potential-new-chinese-flagship-card-trades-blows-with-the-rtx-5060-in-ray-traced-3dmark-speed-way-test",
    "source": "Jeffrey Kampman",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T18:15:00+00:00",
    "summary": "Moore Threads' brand-new S180 GPU trades blows with the RTX 5080 on paper, but an early performance result from the ray-traced 3DMark Speed Way benchmark puts its RT performance closer to that of the "
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/policy/chinese-chip-smuggler-builds-legitimate-data-center-business-while-selling-usd400-million-worth-of-banned-b200-chips-increasingly-common-scheme-gives-front-companies-financing-and-political-backing-to-buy-substantial-quantity-of-ai-chips",
    "domain": "AI 算力 / 半导体",
    "title": "Chinese chip smuggler builds legitimate data center business while selling $400 million worth of banned Nvidia chips",
    "url": "https://www.tomshardware.com/tech-industry/policy/chinese-chip-smuggler-builds-legitimate-data-center-business-while-selling-usd400-million-worth-of-banned-b200-chips-increasingly-common-scheme-gives-front-companies-financing-and-political-backing-to-buy-substantial-quantity-of-ai-chips",
    "source": "Jowi Morales",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T17:45:00+00:00",
    "summary": "The intersection of chip smuggling and legitimate businesses highlight the complexity that U.S. export controls face."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/drones/australian-engineer-takes-451-mph-drone-speed-world-record-with-3d-printed-bullet-shaped-quadcopter-acclaimed-drone-pilot-teamed-up-with-bambu-lab-to-secure-the-printers-and-funding-needed-to-realize-his-winning-design",
    "domain": "AI 算力 / 半导体",
    "title": "Australian engineer takes 451 MPH drone speed world record with 3D-printed, bullet-shaped quadcopter",
    "url": "https://www.tomshardware.com/tech-industry/drones/australian-engineer-takes-451-mph-drone-speed-world-record-with-3d-printed-bullet-shaped-quadcopter-acclaimed-drone-pilot-teamed-up-with-bambu-lab-to-secure-the-printers-and-funding-needed-to-realize-his-winning-design",
    "source": "Mark Tyson",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T17:09:48+00:00",
    "summary": "3D printer maker Bambu Lab is crowing about its successful Let’s Make It Fund drone race. Aerospace engineer Ben Biggs won the event with his Blackbird drone achieving a top speed of 727.4 km/h (451 m"
  },
  {
    "id": "rss:https://www.tomshardware.com/monitors/gaming-monitors/get-usd220-off-this-32-inch-samsung-4-5-star-4k-qd-oled-gaming-monitor-240-hz-odyssey-oled-g8-g80sh-drops-to-usd679-at-woot",
    "domain": "AI 算力 / 半导体",
    "title": "Get $220 off this 32-inch Samsung 4.5-star 4K QD-OLED gaming monitor — 240 Hz Odyssey OLED G8 G80SH drops to $679 at Woot",
    "url": "https://www.tomshardware.com/monitors/gaming-monitors/get-usd220-off-this-32-inch-samsung-4-5-star-4k-qd-oled-gaming-monitor-240-hz-odyssey-oled-g8-g80sh-drops-to-usd679-at-woot",
    "source": "Matt Safford",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T16:39:16+00:00",
    "summary": "Our monitor expert called this \"one of the best HDR OLEDs I’ve reviewed\" and a \"good value\" just last month when it was $900."
  },
  {
    "id": "rss:https://www.tomshardware.com/peripherals/docking-stations-hubs/wavlink-wl-utd62m-15-port-thunderbolt-5-dock-review",
    "domain": "AI 算力 / 半导体",
    "title": "Wavlink WL-UTD62M 15-port Thunderbolt 5 dock review: Delivering an internal M.2 SSD slot and support for up to four 4K monitors",
    "url": "https://www.tomshardware.com/peripherals/docking-stations-hubs/wavlink-wl-utd62m-15-port-thunderbolt-5-dock-review",
    "source": "Brandon Hill",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T16:00:00+00:00",
    "summary": "The WL-UTD62M is a solid Thunderbolt 5 dock from Wavlink, offering port variety and consistent performance."
  },
  {
    "id": "rss:https://www.tomshardware.com/video-games/handheld-gaming/handheld-enthusiast-taps-the-npu-for-frame-generation-on-the-rog-xbox-ally-x-ally-framegen-reduces-fps-losses-and-input-lag-compared-to-gpu-based-frame-generation-on-ryzen-ai-z2-extreme",
    "domain": "AI 算力 / 半导体",
    "title": "Handheld enthusiast taps the NPU for frame generation on the ROG Xbox Ally X",
    "url": "https://www.tomshardware.com/video-games/handheld-gaming/handheld-enthusiast-taps-the-npu-for-frame-generation-on-the-rog-xbox-ally-x-ally-framegen-reduces-fps-losses-and-input-lag-compared-to-gpu-based-frame-generation-on-ryzen-ai-z2-extreme",
    "source": "Jhet Borja",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T15:45:11+00:00",
    "summary": "An enthusiast wanted more FPS without cranking up the power on their ROG Xbox Ally X, so they let the underutilized NPU handle frame generation."
  },
  {
    "id": "rss:https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype",
    "domain": "AI 算力 / 半导体",
    "title": "AI researcher claims to have ‘completely solved’ the KV cache problem with 10x savings",
    "url": "https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype",
    "source": "Shane Downing",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T15:08:53+00:00",
    "summary": "LastKV cuts a test model’s KV cache from 36 GiB to 3.75 GiB at 128K tokens by having its layers share one copy."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/dram/chinas-innosilicon-demos-shipping-dram-on-logic-chip-with-32-tb-s-of-bandwidth-matches-16-stacks-of-hbm4-mystery-client-and-application-kept-under-wraps",
    "domain": "AI 算力 / 半导体",
    "title": "China's Innosilicon demos shipping DRAM-on-Logic chip with 32 TB/s of bandwidth, matches 16 stacks of HBM4",
    "url": "https://www.tomshardware.com/pc-components/dram/chinas-innosilicon-demos-shipping-dram-on-logic-chip-with-32-tb-s-of-bandwidth-matches-16-stacks-of-hbm4-mystery-client-and-application-kept-under-wraps",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T13:20:00+00:00",
    "summary": "Innosilicon put DRAM on top of a logic processor, claims 32 TB/s of memory bandwidth, but does not disclose client or application."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/gpus/free-tool-gives-nvidia-rtx-20-series-and-16-series-cards-the-resizable-bar-support-nvidia-never-did-rtx-2070-owner-reports-17-percent-higher-fps-in-dead-space-remake-after-driver-tweaks",
    "domain": "AI 算力 / 半导体",
    "title": "Free tool gives Nvidia RTX 20-series and 16-series cards the Resizable BAR support Nvidia never did",
    "url": "https://www.tomshardware.com/pc-components/gpus/free-tool-gives-nvidia-rtx-20-series-and-16-series-cards-the-resizable-bar-support-nvidia-never-did-rtx-2070-owner-reports-17-percent-higher-fps-in-dead-space-remake-after-driver-tweaks",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T13:00:00+00:00",
    "summary": "Scorpion’s Rebar enables Resizable BAR on Nvidia GeForce RTX 20- and GTX 16-series graphics cards from a USB stick, with no BIOS flash required."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/liquid-cooling/broadcoms-upcoming-ai-chip-packages-to-consume-3-000w-ai-xpus-pack-6-000-mm2-of-stacked-silicon-and-12-hbm-stacks-frores-multistage-liquidjet-coldplates-step-in-to-cool-extreme-hotspots",
    "domain": "AI 算力 / 半导体",
    "title": "Broadcom's upcoming AI chip packages to consume 3,000W",
    "url": "https://www.tomshardware.com/pc-components/liquid-cooling/broadcoms-upcoming-ai-chip-packages-to-consume-3-000w-ai-xpus-pack-6-000-mm2-of-stacked-silicon-and-12-hbm-stacks-frores-multistage-liquidjet-coldplates-step-in-to-cool-extreme-hotspots",
    "source": "Anton Shilov",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T12:40:00+00:00",
    "summary": "Frore Systems develops custom LiquidJet coldplate for Broadcom's upcoming 3,000W XPU."
  },
  {
    "id": "rss:https://www.tomshardware.com/pc-components/motherboards/developer-brings-legacy-bios-back-to-uefi-only-pcs-with-open-source-tool-rebios-lets-modern-machines-boot-windows-98-xp-and-other-legacy-operating-systems",
    "domain": "AI 算力 / 半导体",
    "title": "Developer brings legacy BIOS back to UEFI-only PCs with open-source tool",
    "url": "https://www.tomshardware.com/pc-components/motherboards/developer-brings-legacy-bios-back-to-uefi-only-pcs-with-open-source-tool-rebios-lets-modern-machines-boot-windows-98-xp-and-other-legacy-operating-systems",
    "source": "Zhiye Liu",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T12:20:00+00:00",
    "summary": "ReBIOS is a free, open-source tool that allows legacy BIOS booting back from UEFI-only PCs by running SeaBIOS under a minimal hypervisor."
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
    "id": "rss:https://www.theverge.com/policy/1063798/epa-web-archive-delay",
    "domain": "大厂 AI 动态",
    "title": "The EPA won’t pull the plug on its online archive just yet",
    "url": "https://www.theverge.com/policy/1063798/epa-web-archive-delay",
    "source": "Justine Calma",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T22:59:07+00:00",
    "summary": "After initially setting a December 31st deadline to shutter its searchable web archive , the Environmental Protection Agency (EPA) now says it's going to keep the repository of tens of thousands of hi"
  },
  {
    "id": "rss:https://www.theverge.com/news/1063637/death-bets-prediction-market-law",
    "domain": "大厂 AI 动态",
    "title": "Trump signs ban on prediction market gambling involving war and death",
    "url": "https://www.theverge.com/news/1063637/death-bets-prediction-market-law",
    "source": "Richard Lawler",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T18:25:25+00:00",
    "summary": "On Tuesday night, the White House announced that the president has signed new legislation widening the bans on what contracts Commodity Futures Trading Commission (CFTC)-registered prediction markets "
  },
  {
    "id": "rss:https://www.theverge.com/tech/1063552/snapchat-child-safety-lawsuit-settlement",
    "domain": "大厂 AI 动态",
    "title": "Snapchat will add a 90-minute time limit for teens as part of child safety settlement",
    "url": "https://www.theverge.com/tech/1063552/snapchat-child-safety-lawsuit-settlement",
    "source": "Emma Roth",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T15:23:46+00:00",
    "summary": "Snapchat has agreed to implement a 90-minute daily time limit for teens, nighttime restrictions, and new controls over its algorithmic feed as part of the child safety settlement it reached with state"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1063534/google-gemini-hydrogen-carbon-ai-code-theft-fbi",
    "domain": "大厂 AI 动态",
    "title": "Google’s Gemini AI code breach is being investigated by the FBI",
    "url": "https://www.theverge.com/tech/1063534/google-gemini-hydrogen-carbon-ai-code-theft-fbi",
    "source": "Jess Weatherbed",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T14:28:47+00:00",
    "summary": "The FBI is reportedly investigating the cyberattack against Google that enabled hackers to steal code from two recently released Gemini AI models. Citing \"a person familiar with the matter,\" the Finan"
  },
  {
    "id": "rss:https://www.theverge.com/tech/1056125/switchbot-e-ink-ai-art-frame-2-hands-on",
    "domain": "大厂 AI 动态",
    "title": "SwitchBot’s new AI Art Frame made me rethink color E Ink",
    "url": "https://www.theverge.com/tech/1056125/switchbot-e-ink-ai-art-frame-2-hands-on",
    "source": "Sheena Vasani",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T14:00:00+00:00",
    "summary": "Ihave never been a big fan of color E Ink displays. I love artwork and photographs with rich, vibrant colors, and E Ink's muted palette has never appealed to me. But after spending some time with Swit"
  },
  {
    "id": "rss:https://www.theverge.com/ai-artificial-intelligence/1063028/nvidia-neocloud-coreweave-financing",
    "domain": "大厂 AI 动态",
    "title": "Nvidia funded an explosion of AI companies — now it might leave them hanging",
    "url": "https://www.theverge.com/ai-artificial-intelligence/1063028/nvidia-neocloud-coreweave-financing",
    "source": "Elizabeth Lopatto",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T13:00:00+00:00",
    "summary": "Neoclouds, the companies that buy Nvidia chips and rent the compute to companies developing and running AI models, are poised for a tumultuous 2027. The industry was built with a great deal of support"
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
    "id": "rss:https://techcrunch.com/2026/12/30/is-kalshi-stacked-against-the-little-guy/",
    "domain": "大厂 AI 动态",
    "title": "Is Kalshi stacked against the little guy?",
    "url": "https://techcrunch.com/2026/12/30/is-kalshi-stacked-against-the-little-guy/",
    "source": "Connie Loizos",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T18:49:46+00:00",
    "summary": "Kalshi says everyone gets a fair shake, but a Wall Street Journal investigation suggests some players have a big edge."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/30/the-worst-hacks-breaches-and-cyberattacks-of-2026/",
    "domain": "大厂 AI 动态",
    "title": "The worst hacks, breaches, and cyberattacks of 2026",
    "url": "https://techcrunch.com/2026/12/30/the-worst-hacks-breaches-and-cyberattacks-of-2026/",
    "source": "Zack Whittaker",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T17:05:00+00:00",
    "summary": "From the massive DOGE data breach and the compromise of critical infrastructure to the hack of federal agencies, here are the most damaging security incidents and data breaches of 2026."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/30/geothermal-promises-to-start-reshaping-the-grid-in-2027/",
    "domain": "大厂 AI 动态",
    "title": "Geothermal promises to start reshaping the grid in 2027",
    "url": "https://techcrunch.com/2026/12/30/geothermal-promises-to-start-reshaping-the-grid-in-2027/",
    "source": "Tim De Chant",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T16:45:00+00:00",
    "summary": "Geothermal power made big strides in the past year, setting it up for a big 2027."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/30/treating-yourself-after-the-holidays-how-oura-ring-5-and-ringconn-gen-3-compare/",
    "domain": "大厂 AI 动态",
    "title": "Treating yourself after the holidays? How Oura Ring 5 and RingConn Gen 3 compare",
    "url": "https://techcrunch.com/2026/12/30/treating-yourself-after-the-holidays-how-oura-ring-5-and-ringconn-gen-3-compare/",
    "source": "Aisha Malik",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T15:43:18+00:00",
    "summary": "While both have plenty to offer, there are differences that could make one a better fit than the other for you."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/30/how-to-turn-off-ai-in-your-google-docs/",
    "domain": "大厂 AI 动态",
    "title": "How to get the AI pop-ups in your Google Docs to go away",
    "url": "https://techcrunch.com/2026/12/30/how-to-turn-off-ai-in-your-google-docs/",
    "source": "Amanda Silberling",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T15:27:00+00:00",
    "summary": "Here's what you need to do to get those pesky \"write with Gemini\" pop-ups to go away."
  },
  {
    "id": "rss:https://techcrunch.com/2026/12/30/the-21-top-fintech-proptech-smart-cities-startups-from-disrupt-startup-battlefield/",
    "domain": "大厂 AI 动态",
    "title": "The 21 top fintech, proptech, smart cities startups from Disrupt Startup Battlefield",
    "url": "https://techcrunch.com/2026/12/30/the-21-top-fintech-proptech-smart-cities-startups-from-disrupt-startup-battlefield/",
    "source": "Julie Bort",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T15:00:00+00:00",
    "summary": "Every year, TechCrunch’s Startup Battlefield pitch contest draws thousands of applicants. Here is the full list of the 21 fintech, proptech, smart cities Startup Battlefield 200 selectees, along with "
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
    "id": "rss:https://arstechnica.com/science/2026/12/do-drummers-face-higher-death-risk-an-analysis-of-the-spinal-tap-curse/",
    "domain": "大厂 AI 动态",
    "title": "Do drummers face higher death risk? An analysis of the Spinal Tap curse",
    "url": "https://arstechnica.com/science/2026/12/do-drummers-face-higher-death-risk-an-analysis-of-the-spinal-tap-curse/",
    "source": "Jennifer Ouellette",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T21:07:58+00:00",
    "summary": "\"Dozens of people spontaneously combust each year; it's just not widely reported.\""
  },
  {
    "id": "rss:https://arstechnica.com/science/2026/12/the-trump-administration-doesnt-have-a-science-policy-it-has-four/",
    "domain": "大厂 AI 动态",
    "title": "The Trump Administration doesn't have a science policy; it has four",
    "url": "https://arstechnica.com/science/2026/12/the-trump-administration-doesnt-have-a-science-policy-it-has-four/",
    "source": "John Timmer",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T20:12:33+00:00",
    "summary": "The administration's approach to science is even more confused than it needs to be."
  },
  {
    "id": "rss:https://arstechnica.com/gadgets/2026/12/smart-gadget-vendors-made-dumb-devices-feel-smart-in-2026/",
    "domain": "大厂 AI 动态",
    "title": "Customers paid the price for smart gadget companies’ growing pains in 2026",
    "url": "https://arstechnica.com/gadgets/2026/12/smart-gadget-vendors-made-dumb-devices-feel-smart-in-2026/",
    "source": "Scharon Harding",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T13:00:27+00:00",
    "summary": "Op-ed: A fridge should keep food cold, even without the latest software."
  },
  {
    "id": "rss:https://arstechnica.com/tech-policy/2026/12/prediction-markets-in-2026-we-dont-offer-gambling-judges-yes-you-do/",
    "domain": "大厂 AI 动态",
    "title": "Prediction markets in 2026: We don't offer gambling. Judges: Yes you do.",
    "url": "https://arstechnica.com/tech-policy/2026/12/prediction-markets-in-2026-we-dont-offer-gambling-judges-yes-you-do/",
    "source": "Jon Brodkin",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T12:00:04+00:00",
    "summary": "One court after another rejects claim that sports event contracts aren't gambling."
  },
  {
    "id": "rss:https://www.producthunt.com/products/blober-io",
    "domain": "大厂 AI 动态",
    "title": "Blober.io",
    "url": "https://www.producthunt.com/products/blober-io",
    "source": "Kabui Charles",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-30T21:22:33+00:00",
    "summary": "Move files between 25+ clouds, iCloud and Proton included Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/lucebox",
    "domain": "大厂 AI 动态",
    "title": "Lucebox",
    "url": "https://www.producthunt.com/products/lucebox",
    "source": "Nico Lumma",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T16:40:55+00:00",
    "summary": "Run your coding agents on a box under your desk Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/mindmirror-4",
    "domain": "大厂 AI 动态",
    "title": "mindmirror",
    "url": "https://www.producthunt.com/products/mindmirror-4",
    "source": "Raj Parekh",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T18:49:02+00:00",
    "summary": "A Mac notes app where your agent answers in the note Discussion | Link"
  },
  {
    "id": "rss:https://www.producthunt.com/products/dotell",
    "domain": "大厂 AI 动态",
    "title": "DoTell",
    "url": "https://www.producthunt.com/products/dotell",
    "source": "Luka Prijatelj",
    "platform": "rss",
    "points": null,
    "published_at": "2026-12-31T23:26:03+00:00",
    "summary": "An endless canvas where AI maps out your ideas Discussion | Link"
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
    "id": "hn:51133483",
    "domain": "金融",
    "title": "US enacts first law banning prediction market contracts tied to war, terrorism",
    "url": "https://finance.yahoo.com/markets/article/us-enacts-first-law-regulating-prediction-market-bets-banning-contracts-tied-to-war-terrorism-203922227.html",
    "source": "cainxinth",
    "platform": "hackernews",
    "points": 428,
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
    "id": "hn:51131263",
    "domain": "金融",
    "title": "I just stole $960 from the lemmy.1095.me spambots",
    "url": "https://fedia.io/m/fediverse@lemmy.world/t/4716636",
    "source": "jeena",
    "platform": "hackernews",
    "points": 211,
    "published_at": "2026-12-31T11:11:00+00:00",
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
    "points": 70,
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
