# Curio · AI · 2026-12-07

> 今日 1 条头条 + 0 条备选

_今天最重要的信号有两个：一是 Nvidia 的治理危机已经从人事八卦升级成财务问题——延迟季报、PwC 审计不再可信、内部控制存在重大缺陷，叠加黄仁勋在国会听证会上的表现，AI 算力的最大单一变量正在变成不确定性来源。二是 TSMC 的 C.C. Wei 当面把 ASML、Lam、Applied Materials 的 CEO 叫到一起说"没有多余晶圆"，说明瓶颈已经从需求端彻底转到设备端。你该把注意力从"哪个模型更强"移到"算力和供应链能不能跟上"。_

---

## 🌟 今日精选

### 5. DeepSeek 开源 Super-agent，与 Claude Code 同模型对比实测差距明显

**[AI]** · ⭐⭐⭐⭐ · _程序员鱼皮_

DeepSeek Harness 团队开源了 Super-agent，鱼皮的这期视频拆了它和传统 Agent 的区别。更值得看的是另一条实测：同一个 DeepSeek Pro 0813 模型，分别跑在 Claude Code 和 DeepSeek Harness 里，任务完成质量差距比预期大——说明工具链（插件化、流程记录、缓存命中）对最终效果的影响，已经不亚于模型本身。

| ✅ 已确认 | ⚖️ 尚属判断 |
|---|---|
| DeepSeek Harness 团队开源了 Super-agent | Super-agent 的架构优势是否可复现，缺少第三方基准 |
| 该 Agent 与传统 Agent 在架构上有明确区别 | 同模型差距中模型与 Harness 的贡献占比，尚无量化拆分 |
| 社区已出现同模型跨 Harness 的对比实测 | 开源协议与商用限制需自行核对 |
| 实测覆盖 FPS Demo、沙盘、动画等多类任务 | 这套 Harness 是否会被主流 IDE 集成，尚属未知 |

**📖 主编点评**

这条对你直接有用：它给了你一个可复现的实验模板——固定模型、换 Harness、比结果。你可以把 content-curator 的选稿环节做成同样的 A/B：同一批候选，换不同的 prompt 编排和工具调用顺序，记录命中率。这种"工程变量控制"的写法，比单纯说"我用了 Claude Code"在面试里强得多。

📺 [打开原文](http://www.bilibili.com/video/av117564076202051)

---

---

## 💬 觉得 AI 这期怎么样？

[提一条反馈 Issue](https://github.com/zczxd1118/curio-app/issues/new?labels=curio-feedback) 让 Agent 下次调整。
