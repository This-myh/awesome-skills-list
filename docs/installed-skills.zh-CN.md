# 当前已安装 Skills 清单

简体中文 | [English](./installed-skills.md)

本文记录 2026-06-05 当前 Codex 环境中已安装的 Skills。

这里只发布适合公开的元数据：技能名称、来源分组和简要用途。不发布本机绝对路径，也不上传 Skill 全文内容。

## 汇总

| 来源分组 | 数量 |
|---|---:|
| System | 5 |
| User-installed | 12 |
| Build Web Apps plugin | 6 |
| Codex Security plugin | 8 |
| Documents runtime | 1 |
| GitHub plugin | 4 |
| Presentations runtime | 1 |
| Spreadsheets runtime | 1 |
| Superpowers plugin | 14 |
| Zotero plugin | 1 |
| **合计** | **53** |

## 已验证来源仓库

这些链接把本地已安装的用户技能和路由技能对应到公开 GitHub 仓库。

| 本地 Skill | 来源仓库 | 说明 |
|---|---|---|
| academic-research-suite | [Imbad0202/academic-research-skills-codex](https://github.com/Imbad0202/academic-research-skills-codex) | 本地安装的 Codex adapter 包。 |
| academic-research-suite upstream | [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | 被 Codex 包 vendored 的上游 ARS 工作流套件。 |
| experiment-agent | [Imbad0202/experiment-agent](https://github.com/Imbad0202/experiment-agent) | 被 Codex 包引入的实验规划资源。 |
| supervisor and subskills | [HKUSTDial/Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills) | supervisor、idea-evaluator、tech-paper-template、benchmark-paper-template、intro-drafter、figure-designer、pre-submission-reviewer、vibe-research-workflow 的来源仓库。 |
| engineering-agent-router | [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | 本地路由 Skill，改编自工程角色参考。 |
| marketing-agent-router | [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | 本地路由 Skill，改编自营销角色参考。 |
| product-agent-router | [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | 本地路由 Skill，改编自产品角色参考。 |

## Skills

| Skill | 来源分组 | 简要用途 |
|---|---|---|
| imagegen | System | 生成或编辑位图图片、插画、纹理、素材、模型图和视觉变体。 |
| openai-docs | System | 查询 OpenAI API、模型、Codex 和产品相关的官方文档。 |
| plugin-creator | System | 创建和初始化本地 Codex 插件、manifest 和市场元数据。 |
| skill-creator | System | 创建或更新 Codex Skills，编写可复用的技能说明和工作流。 |
| skill-installer | System | 从精选来源或 GitHub 仓库路径安装 Codex Skills。 |
| academic-research-suite | User-installed | 支持学术研究、文献综述、论文写作、稿件审查、引用检查和实验规划。 |
| benchmark-paper-template | User-installed | 使用五支柱框架组织 benchmark 和 evaluation 论文。 |
| engineering-agent-router | User-installed | 将工程实现任务路由到前端、后端、快速原型或微信小程序指导。 |
| figure-designer | User-installed | 设计技术论文中的动机示例图、方法总览图和实验结果图。 |
| idea-evaluator | User-installed | 从新颖性、可行性、影响力和致命缺陷等角度评估研究想法。 |
| intro-drafter | User-installed | 根据结构化逻辑链起草技术论文六段式 Introduction 大纲。 |
| marketing-agent-router | User-installed | 路由小红书/RedNote、生活方式内容、达人合作、社交电商和活动策划任务。 |
| pre-submission-reviewer | User-installed | 从逻辑、写作、语法、LaTeX 和图表质量等维度审查投稿前论文。 |
| product-agent-router | User-installed | 路由 PRD、路线图、机会评估、指标、GTM 和产品规划任务。 |
| supervisor | User-installed | 面向研究写作、论文逻辑、图表、想法评估和 AI 辅助研究的导师式技能套件。 |
| tech-paper-template | User-installed | 在正式写作前构建技术论文完整逻辑骨架。 |
| vibe-research-workflow | User-installed | 指导 AI 辅助研究中的 Vibe Coding、Vibe Figure 和 Vibe Writing 流程。 |
| frontend-app-builder | Build Web Apps plugin | 构建前端应用、仪表盘、游戏、创意网站和视觉化 UI。 |
| frontend-testing-debugging | Build Web Apps plugin | 测试和调试前端渲染、UI 回归、控制台错误、响应式布局和视觉 QA。 |
| react-best-practices | Build Web Apps plugin | 应用 Vercel Engineering 的 React 和 Next.js 性能最佳实践。 |
| shadcn | Build Web Apps plugin | 管理 shadcn/ui 组件、registry、preset、文档、样式和调试。 |
| stripe-best-practices | Build Web Apps plugin | 指导 Stripe 支付、Checkout、PaymentIntents、Connect、订阅和账单集成。 |
| supabase-postgres-best-practices | Build Web Apps plugin | 基于 Supabase 指南优化 Postgres 查询、schema 和数据库配置。 |
| attack-path-analysis | Codex Security plugin | 对已验证安全问题做 source-to-sink 攻击路径分析和严重性校准。 |
| deep-security-scan | Codex Security plugin | 执行多轮、仓库级、深度安全扫描和验证。 |
| finding-discovery | Codex Security plugin | 在仓库或代码变更中发现候选安全问题。 |
| fix-finding | Codex Security plugin | 修复并验证已确认或可信的安全问题。 |
| security-diff-scan | Codex Security plugin | 对 PR、commit、分支或工作区 diff 做安全审查。 |
| security-scan | Codex Security plugin | 对整个仓库或指定路径做安全扫描。 |
| threat-model | Codex Security plugin | 创建、更新或持久化仓库威胁模型。 |
| validation | Codex Security plugin | 验证候选安全问题是否成立。 |
| documents | Documents runtime | 创建、编辑、批注、渲染并验证 Word 或 Google Docs 目标文档。 |
| gh-address-comments | GitHub plugin | 检查并处理 GitHub PR review comments 和未解决线程。 |
| gh-fix-ci | GitHub plugin | 调试和修复 GitHub Actions PR 检查失败。 |
| github | GitHub plugin | 整理 GitHub 仓库、PR、Issue、评论、标签和元数据。 |
| yeet | GitHub plugin | 提交、推送本地变更并创建 draft PR。 |
| Presentations | Presentations runtime | 使用 presentation JSX 构建 PowerPoint PPTX 幻灯片。 |
| Spreadsheets | Spreadsheets runtime | 创建、修改、分析、可视化并重算 spreadsheet 文件。 |
| brainstorming | Superpowers plugin | 在实现前梳理意图、需求、方案和设计。 |
| dispatching-parallel-agents | Superpowers plugin | 分派彼此独立、无需共享状态或顺序依赖的任务。 |
| executing-plans | Superpowers plugin | 按检查点逐步执行已写好的实现计划。 |
| finishing-a-development-branch | Superpowers plugin | 在开发完成后决定 merge、PR 或清理分支。 |
| receiving-code-review | Superpowers plugin | 严谨评估并实现代码审查反馈。 |
| requesting-code-review | Superpowers plugin | 在重大变更或合并前请求代码审查。 |
| subagent-driven-development | Superpowers plugin | 使用独立 subagent 和复审检查点执行实现计划。 |
| systematic-debugging | Superpowers plugin | 在修复前系统调查 bug、失败和异常行为。 |
| test-driven-development | Superpowers plugin | 用测试先行流程实现功能或修复问题。 |
| using-git-worktrees | Superpowers plugin | 在功能开发或计划执行前创建隔离工作区。 |
| using-superpowers | Superpowers plugin | 建立开始工作时的技能选择流程。 |
| verification-before-completion | Superpowers plugin | 在声称完成或推送前用新鲜证据验证结果。 |
| writing-plans | Superpowers plugin | 根据规格在编码前编写详细实现计划。 |
| writing-skills | Superpowers plugin | 创建、编辑并验证 Codex Skills。 |
| Zotero | Zotero plugin | 使用 Zotero Desktop、引用、BibTeX、本地库搜索和参考文献导入。 |
