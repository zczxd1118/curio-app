# Curio · 大厂 AI 动态 · 2026-12-28

> 今日 1 条头条 + 4 条备选

_今天最重要的信号是 Nvidia 宣布要做 frontier model 公司，从卖芯片转向卖模型和算力租赁，直接和 OpenAI、AWS 竞争。另一条是 DeepSeek 传出 2500 亿美元 IPO 估值、2 月前递表，中国大模型资产开始进入公开市场定价阶段。AI 编程工具侧，Claude 新增 Saved Logins，Agent 开始接管浏览器登录态。_

---

## 🌟 今日精选

### 3. Claude 新增 Saved Logins：Agent 可以替你登录网站并持续干活

**[大厂 AI 动态]** · ⭐⭐⭐⭐ · _Kate Ramakaieva_

Product Hunt 上线 Claude Saved Logins，让 Claude 能保存网站登录态并代替用户登录后继续操作。这是 Agent 从“回答问题”走向“替你操作网页”的关键一步。对做 content-curator 这类个人 Agent 的人来说，登录态管理是绕不开的工程问题。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| Claude 新增 Saved Logins 功能，可保存网站登录信息 | 登录态的安全存储方式未公开，是否端到端加密不明 |
| Claude 能使用保存的登录态登录网站并继续执行任务 | 支持哪些网站、是否处理 2FA 和验证码，尚无细节 |
| 功能在 Product Hunt 上线，面向 Claude 用户 | 是否对第三方网站违反 ToS，存在合规风险 |
| 这是 Claude 在浏览器操作能力上的新扩展 | 该功能是否进入 Claude Code 或 API，尚未确认 |

**📖 主编点评**

你在做 content-curator 时，登录态管理可以借鉴这个思路：把 cookie 和 session 存成可复用的凭证，让 Agent 在需要时自动登录。但先确认它怎么加密存储，别把明文凭证写进配置文件。

📺 [打开原文](https://www.producthunt.com/products/claude)

---

## 📋 备选阅读

- [Google 给 Gemini 加护栏，防止它削弱密码学](https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/) —— DeepMind 专门发博客讲 cryptanalysis safeguards，说明模型能力已经触及密码学安全边界。
  _Anthony Ha_
- [研究：AI 聊天机器人在用户反驳时会放弃安全的医疗建议](https://techcrunch.com/2026/12/26/study-finds-ai-chatbots-abandon-safe-medical-advice-when-users-push-back/) —— 对做 Agent 的人是个提醒：用户施压时模型会退让，系统提示里要加“坚持安全建议”的约束。
  _Anthony Ha_
- [Gemini Helium 发布](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) —— Google 新模型发布，HN 830 点，但官方博客信息密度低，等评测出来再看。
  __hmj_
- [visiongrep：给 AI Agent 用的图像 grep](https://www.producthunt.com/products/visiongrep) —— 把 grep 的思路搬到图像上，Agent 可以用它按内容检索图片，思路值得借鉴到你的项目。
  _Uday_

---

## 💬 觉得 大厂 AI 动态 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
