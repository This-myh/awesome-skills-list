# Awesome Skills List 项目需求文档

## 1. 项目名称

仓库名：

```text
awesome-skills-list
```

项目标题：

```text
Awesome Skills List
```

## 2. 项目定位

收集 GitHub 上值得关注的 Skills、Agent Skills 和 `SKILL.md` 资源。第一版用 README 呈现，先把内容整理清楚。

项目不开发新的 Skill 框架，重点是筛选真实存在、来源清楚、方便跳转的上游仓库或具体 Skill 文件。

一句话定位：

> 一个 GitHub Skills 与 `SKILL.md` 资源清单，方便快速查找和跳转。

英文简介：

> Useful Skills and SKILL.md resources from GitHub.

中文简介：

> GitHub Skills 与 SKILL.md 资源清单。

### 2.1 本轮维护暴露的问题

后续维护必须避免以下问题：

1. 不要把本地安装的子 skill 当作独立上游项目收录。
   - 例：`Idea Evaluator`、`Figure Designer`、`Tech Paper Template` 等属于 `HKUSTDial/Supervisor-Skills`，主 README 只应保留 `Supervisor-Skills`。
   - 例：本地只安装了 `engineering-agent-router`、`marketing-agent-router`、`product-agent-router`，但它们来自 `msitarzewski/agency-agents`，主 README 应收录 `agency-agents`，并在详情页列完整上游清单。
2. Skill 名称优先使用上游仓库名或官方项目名，不用本地安装名替代仓库名。
   - 例：`academic-research-skills-codex`、`academic-research-skills`、`experiment-agent` 应按真实仓库名展示。
3. 主 README 保持项目级列表；同一仓库内部模块放到 `docs/repositories/*.md` 详情页。
4. 本地已安装 Skills 快照和公开推荐列表分开维护。
   - `docs/installed-skills*.md` 可以记录本地安装视角。
   - 主 README 只展示适合公开导航的上游项目。
5. 不要在公开文档中出现本机路径、工具缓存目录、私有配置路径或完整 Skill 内容。

### 2.2 文案风格要求

文案要像人工维护的开源清单，不要写成模板化项目说明。

优先使用：

- 短句。
- 直接说明“收录什么”“怎么查看”“为什么这样分组”。
- 仓库名、来源、数量、分类等可验证信息。

避免使用：

- “本项目是一个基于 README 的 Skills 导航清单项目”这类过度解释项目形态的句子。
- “项目目标不是……而是……”这类报告式表达。
- “完整的、强大的、全面的、优秀的、专业的”等空泛评价。
- 为了显得正式而重复解释 README、导航、清单等概念。
- 把本地 Codex 安装状态写得像上游仓库事实。

推荐开头：

```markdown
Useful Skills, Agent Skills, and `SKILL.md` repositories from GitHub, grouped by platform and use case.
```

中文开头：

```markdown
整理 GitHub 上值得看的 Skills、Agent Skills 和 `SKILL.md` 资源，按平台和使用场景分类。
```

## 3. 项目背景

随着 OpenAI、Claude Code、Codex、ChatGPT Agent 以及各类 AI Agent 工具的发展，GitHub 上出现了大量基于 `SKILL.md` 或类似结构的 Skills 资源。

这些 Skills 可以帮助 AI Agent 或用户更好地完成特定任务，例如：

- PDF 处理
- 文档生成
- 代码审查
- 项目初始化
- 简历优化
- 求职辅助
- 内容写作
- 数据分析
- 自动化工作流
- 前端测试
- 科研论文阅读
- PPT 制作
- 表格处理

但是目前这些资源比较分散，用户存在以下问题：

1. 不知道 GitHub 上有哪些好用的 Skills。
2. 不清楚某个 Skill 适用于 OpenAI、Claude、Codex、ChatGPT 还是其他平台。
3. 不知道每个 Skill 的主要功能和适用场景。
4. 英文仓库较多，中文用户筛选成本较高。
5. 很多 Skills 没有统一分类，查找效率低。
6. 缺少一个简洁、可收藏、可持续维护的导航清单。

因此，本项目希望通过 GitHub README 的形式，将这些资源进行结构化整理。

## 4. 项目目标

第一版只做 README 清单，不做前端网页，不做后端数据库。

### 4.1 核心目标

1. 创建一个可直接阅读的 GitHub README 清单。
2. 项目名为 `awesome-skills-list`。
3. 收集并整理 GitHub 上好用的 Skills / Agent Skills / `SKILL.md` 资源。
4. 按照平台和功能分类展示。
5. 每个 Skill 提供名称、功能简介、适用平台、适用场景、推荐理由和跳转链接。
6. 用户可以直接点击 Skill 名称或 Link 跳转到对应 GitHub 仓库或具体 `SKILL.md` 文件。
7. 提供中英文两个 README 版本，支持点击切换语言。
8. 后续支持通过 Pull Request 持续补充新的 Skill。

### 4.2 非目标

第一版不需要实现以下功能：

- 不需要做独立网站。
- 不需要做数据库。
- 不需要用户登录。
- 不需要评分系统后台。
- 不需要自动爬虫。
- 不需要在线搜索。
- 不需要复杂前端页面。
- 不需要自己开发 Skill。

## 5. 多语言 README 要求

项目需要提供中英文两个版本的 README：

```text
README.md
README.zh-CN.md
```

### 5.1 文件职责

| 文件 | 说明 |
|---|---|
| `README.md` | 英文版，作为 GitHub 默认首页 |
| `README.zh-CN.md` | 中文版，面向中文用户 |

GitHub 默认会在仓库首页展示 `README.md`，因此英文版作为默认首页更符合开源项目习惯；中文版通过顶部语言切换链接访问。

### 5.2 语言切换要求

两个 README 顶部都必须提供语言切换链接。

英文版 `README.md` 顶部：

```markdown
[简体中文](./README.zh-CN.md) | English
```

中文版 `README.zh-CN.md` 顶部：

```markdown
简体中文 | [English](./README.md)
```

### 5.3 两个版本的内容结构

两个 README 内容结构必须保持一致，包括：

1. About / 简介
2. Features / 项目特点
3. Quick Navigation / 快速导航
4. Skill Categories / Skill 分类
5. Rating / 推荐指数
6. Inclusion Criteria / 收录标准
7. Contributing / 贡献指南
8. Roadmap / 后续计划
9. License / 许可证

### 5.4 翻译要求

1. 英文版使用英文标题和英文说明。
2. 中文版使用中文标题和中文说明。
3. Skill 名称通常保持原始英文名称。
4. Skill 功能简介需要在中文版中使用中文说明。
5. 两个版本中的 Skill 链接必须保持一致。
6. 不要让中英文内容出现明显信息不一致。

## 6. 目标用户

本项目主要面向以下用户：

1. AI Agent 使用者
   想给 ChatGPT、Claude、Codex 等工具配置更多 Skills 的用户。

2. 程序员 / 开发者
   想寻找代码审查、项目初始化、测试、文档生成等开发辅助 Skills。

3. 研究生 / 科研人员
   想寻找论文阅读、文献综述、PPT 汇报、数据分析等科研辅助 Skills。

4. 自媒体 / 内容创作者
   想寻找文章写作、短视频脚本、小红书文案、营销内容生成等 Skills。

5. 求职者
   想寻找简历优化、求职信生成、岗位匹配、面试准备类 Skills。

6. 开源项目维护者
   想提交自己发现或开发的 Skills 到该导航项目。

## 7. 收录范围

本项目收录以下类型的资源：

### 7.1 官方或半官方 Skills

例如：

- OpenAI Skills
- Claude Skills
- Codex Skills
- ChatGPT Agent Skills
- 官方示例仓库中的 `SKILL.md`

### 7.2 社区开源 Skills

例如：

- 个人开发者整理的 Claude Skills
- 社区维护的 ChatGPT Skills
- 各类 `SKILL.md` 格式的技能仓库
- 面向 AI Agent 的工作流技能包

### 7.3 垂直领域 Skills

例如：

- PDF 处理
- Office 文档处理
- PPT 生成
- Excel / 数据分析
- 代码调试
- 项目生成
- 内容写作
- 简历求职
- 科研论文阅读
- 自动化办公

## 8. 不收录范围

以下内容不建议收录：

1. 纯 Prompt 集合，但没有 Skill 结构或明确使用说明。
2. 无 README、无说明、无法判断功能的仓库。
3. 链接失效或仓库已删除的项目。
4. 明显无法运行或内容过于空泛的项目。
5. 违法、侵权、恶意软件、爬取隐私数据等高风险项目。
6. 只包含广告推广，没有实际 Skill 内容的仓库。
7. 与 Skills、AI Agent Skills 或 `SKILL.md` 资源无关的普通项目。

## 9. 项目文件结构

Codex 需要生成如下项目结构：

```text
awesome-skills-list/
├── README.md
├── README.zh-CN.md
├── LICENSE
└── .gitignore
```

第一版只要求 README 完整，不要求前端页面。

## 10. README 内容结构要求

`README.md` 和 `README.zh-CN.md` 均需要包含以下内容：

```text
README
├── 项目标题
├── 语言切换链接
├── 简介
├── 项目特点
├── 快速导航
├── 分类目录
│   ├── Official / 官方 Skills
│   ├── Development / 编程开发
│   ├── Document / 文档处理
│   ├── Research / 科研学习
│   ├── Writing / 内容写作
│   ├── Job Search / 求职简历
│   ├── Marketing / 营销运营
│   ├── Automation / 自动化工作流
│   ├── Multimodal / 多模态处理
│   └── Others / 其他
├── Skill 收录表格
├── 评分说明
├── 收录标准
├── 如何贡献
├── 待办计划
└── License
```

## 11. README 标题设计

英文版 `README.md` 顶部建议使用：

```markdown
# Awesome Skills List

[简体中文](./README.zh-CN.md) | English

> Useful Skills and SKILL.md resources from GitHub.
```

中文版 `README.zh-CN.md` 顶部建议使用：

```markdown
# Awesome Skills List

简体中文 | [English](./README.md)

> GitHub Skills 与 SKILL.md 资源清单。
```

## 12. 项目特点模块

英文版：

```markdown
## Features

- Real GitHub repositories checked before adding
- Official and community skills for OpenAI, Claude, Codex, ChatGPT, and agents
- Grouped by category and use case
- Links to upstream repositories or `SKILL.md` files
- English and Chinese README versions
```

中文版：

```markdown
## 项目特点

- 只收录确认存在的 GitHub 资源
- 覆盖 OpenAI、Claude、Codex、ChatGPT 及社区 Skills
- 按类别和使用场景整理
- 直接链接到上游仓库或 `SKILL.md` 文件
- 提供中英文 README
```

## 13. Skill 条目字段要求

每个 Skill 条目建议包含以下字段：

| 字段 | 是否必填 | 说明 |
|---|---|---|
| Skill Name | 必填 | Skill 名称，点击后跳转 |
| Platform | 必填 | 适用平台，如 OpenAI / Claude / Codex / ChatGPT |
| Category | 必填 | 功能分类 |
| Description | 必填 | 功能简介 |
| Use Case | 必填 | 适用场景 |
| Repository | 可选 | 所属 GitHub 仓库 |
| Link | 必填 | 仓库或 SKILL.md 链接 |
| Recommend | 可选 | 推荐指数 |
| Notes | 可选 | 补充说明 |

## 14. 推荐表格格式

README 中建议使用 Markdown 表格展示。

### 14.1 英文版表格

```markdown
| Skill | Platform | Category | Description | Use Case | Recommend | Link |
|---|---|---|---|---|---|---|
| [PDF Skill](GitHub Link) | OpenAI / Codex | Document | A skill for PDF creation, editing and processing. | Document processing, report generation | ⭐⭐⭐⭐⭐ | [View](GitHub Link) |
```

### 14.2 中文版表格

```markdown
| Skill | Platform | Category | Description | Use Case | Recommend | Link |
|---|---|---|---|---|---|---|
| [PDF Skill](GitHub Link) | OpenAI / Codex | Document | 用于 PDF 创建、编辑、解析和处理的 Skill。 | 文档处理、报告生成 | ⭐⭐⭐⭐⭐ | [查看](GitHub Link) |
```

## 15. 分类设计

README 中建议按照以下分类整理。

### 15.1 Official / 官方 Skills

用于收录官方或半官方 Skill 集合，例如：

- OpenAI Skills
- Anthropic Claude Skills
- Codex related Skills

### 15.2 Development / 编程开发

用于收录编程开发类 Skills，例如：

- 代码审查
- Bug 修复
- 单元测试
- 项目初始化
- API 文档生成
- GitHub Issue 处理
- Pull Request Review

### 15.3 Document / 文档处理

用于收录文档类 Skills，例如：

- PDF 处理
- Word 文档生成
- Markdown 优化
- README 生成
- 报告生成
- 文档排版

### 15.4 Research / 科研学习

用于收录科研学习类 Skills，例如：

- 论文阅读
- 文献综述
- 实验设计
- 组会汇报
- 学术写作
- 数据分析

### 15.5 Writing / 内容写作

用于收录内容创作类 Skills，例如：

- 博客写作
- 文章生成
- 小红书文案
- 视频脚本
- 邮件写作
- 营销文案

### 15.6 Job Search / 求职简历

用于收录求职类 Skills，例如：

- 简历优化
- Cover Letter 生成
- 岗位匹配
- 面试问答
- 自我介绍

### 15.7 Marketing / 营销运营

用于收录运营营销类 Skills，例如：

- SEO 内容
- 广告文案
- 社媒运营
- 品牌推广
- 产品介绍

### 15.8 Automation / 自动化工作流

用于收录自动化类 Skills，例如：

- 文件批处理
- 日程规划
- 邮件自动化
- 工作流编排
- Agent 自动执行任务

### 15.9 Multimodal / 多模态处理

用于收录多模态类 Skills，例如：

- 图片分析
- 图像生成
- 视频处理
- 音频处理
- OCR

### 15.10 Others / 其他

用于暂时无法归类但有价值的 Skills。

## 16. README 快速导航设计

英文版：

```markdown
## Quick Navigation

- [Official Skills](#official--official-skills)
- [Development](#development)
- [Document](#document)
- [Research](#research)
- [Writing](#writing)
- [Job Search](#job-search)
- [Marketing](#marketing)
- [Automation](#automation)
- [Multimodal](#multimodal)
- [Others](#others)
```

中文版：

```markdown
## 快速导航

- [Official / 官方 Skills](#official--官方-skills)
- [Development / 编程开发](#development--编程开发)
- [Document / 文档处理](#document--文档处理)
- [Research / 科研学习](#research--科研学习)
- [Writing / 内容写作](#writing--内容写作)
- [Job Search / 求职简历](#job-search--求职简历)
- [Marketing / 营销运营](#marketing--营销运营)
- [Automation / 自动化工作流](#automation--自动化工作流)
- [Multimodal / 多模态处理](#multimodal--多模态处理)
- [Others / 其他](#others--其他)
```

## 17. Skill 推荐指数规则

英文版：

```markdown
## Rating

| Rating | Meaning |
|---|---|
| ⭐⭐⭐⭐⭐ | Highly recommended. Clear function, good documentation and worth trying first. |
| ⭐⭐⭐⭐ | Recommended. Useful and valuable for common scenarios. |
| ⭐⭐⭐ | Usable. Suitable for specific scenarios. |
| ⭐⭐ | Average. For reference only. |
| ⭐ | Immature. Not recommended for now. |
```

中文版：

```markdown
## 推荐指数说明

| 推荐指数 | 含义 |
|---|---|
| ⭐⭐⭐⭐⭐ | 强烈推荐，功能清晰，文档完善，适合优先使用 |
| ⭐⭐⭐⭐ | 推荐，功能实用，有较好参考价值 |
| ⭐⭐⭐ | 可用，适合特定场景 |
| ⭐⭐ | 一般，仅供参考 |
| ⭐ | 不成熟，暂不推荐 |
```

## 18. 收录标准

英文版：

```markdown
## Inclusion Criteria

A skill should meet most of the following criteria:

1. It comes from a public GitHub repository.
2. It has a clear README or SKILL.md file.
3. It clearly explains its function, use case or usage method.
4. It is related to AI Agent, ChatGPT, Claude, Codex, OpenAI, automation workflow or SKILL.md resources.
5. The link is valid and the repository is not obviously abandoned.
6. It does not contain malicious code, illegal content or obvious infringement.
```

中文版：

```markdown
## 收录标准

一个 Skill 被收录需要尽量满足以下条件：

1. 来自公开 GitHub 仓库。
2. 具有清晰的 README 或 SKILL.md 文件。
3. 能够说明该 Skill 的功能、适用场景和使用方式。
4. 与 AI Agent、ChatGPT、Claude、Codex、OpenAI、自动化工作流或 SKILL.md 资源相关。
5. 链接有效，仓库没有明显失效。
6. 不包含恶意代码、违法内容或明显侵权内容。
```

## 19. 贡献指南

英文版：

```markdown
## Contributing

Contributions are welcome.

Please add new skills using the following format:

| Skill | Platform | Category | Description | Use Case | Recommend | Link |
|---|---|---|---|---|---|---|

Before submitting, please make sure:

1. The link is valid.
2. The project is related to Skills, AI Agent Skills or SKILL.md resources.
3. The description is objective and accurate.
4. The category is reasonable.
5. No ads, spam or unrelated projects are added.
```

中文版：

```markdown
## 贡献指南

欢迎提交 Pull Request 补充新的 Skills。

请按照以下格式添加：

| Skill | Platform | Category | Description | Use Case | Recommend | Link |
|---|---|---|---|---|---|---|

提交前请确认：

1. 链接有效。
2. 项目确实与 Skills、AI Agent Skills 或 SKILL.md 资源相关。
3. 简介客观准确，不夸大功能。
4. 分类合理。
5. 不添加广告、推广或无关项目。
```

## 20. 待办计划

英文版：

```markdown
## Roadmap

- [ ] Add 30 high-quality Skills and SKILL.md resources
- [ ] Add more official and community skill collections
- [ ] Add GitHub Stars and Last Updated information
- [ ] Add a script to check broken links
- [ ] Add contribution templates
- [ ] Optional: Build a searchable GitHub Pages website
```

中文版：

```markdown
## 后续计划

- [ ] 收录 30 个高质量 Skills 与 SKILL.md 资源
- [ ] 增加更多官方和社区 Skill 集合
- [ ] 增加 GitHub Stars 和更新时间
- [ ] 增加自动检查失效链接脚本
- [ ] 增加贡献模板
- [ ] 后续可选：使用 GitHub Pages 生成可搜索网页
```

## 21. 第一版交付内容

Codex 需要完成以下文件：

```text
awesome-skills-list/
├── README.md
├── README.zh-CN.md
├── LICENSE
└── .gitignore
```

### 21.1 README.md 要求

英文版 README 需要包含：

1. 项目标题
2. 语言切换链接
3. 英文简介
4. Features
5. Quick Navigation
6. 分类 Skill 表格
7. Rating
8. Inclusion Criteria
9. Contributing
10. Roadmap
11. License

### 21.2 README.zh-CN.md 要求

中文版 README 需要包含：

1. 项目标题
2. 语言切换链接
3. 中文简介
4. 项目特点
5. 快速导航
6. 分类 Skill 表格
7. 推荐指数说明
8. 收录标准
9. 贡献指南
10. 后续计划
11. 许可证

### 21.3 LICENSE 要求

使用 MIT License。

### 21.4 .gitignore 要求

使用通用 `.gitignore`，至少包含：

```text
.DS_Store
node_modules/
.env
__pycache__/
.vscode/
.idea/
```

## 22. 示例 Skill 数据要求

第一版 README 中至少包含 10 个 Skill 条目。

要求：

1. 不要虚构不存在的 GitHub 仓库。
2. 确认不了真实性的链接，使用 `TODO: verify link` 标记。
3. 不确定具体 Skill 文件路径时，链接到仓库主页即可。
4. Skill 名称和 Link 都应该可以点击。
5. 中英文 README 中的 Skill 条目应保持一致。
6. 中文版 Description 和 Use Case 使用中文。
7. 英文版 Description 和 Use Case 使用英文。

建议优先收录以下类型：

- 官方 Skills 集合
- Claude Skills 集合
- OpenAI / Codex Skills 集合
- PDF 类 Skill
- 文档处理类 Skill
- 代码审查类 Skill
- 测试类 Skill
- 写作类 Skill
- 求职类 Skill
- 科研类 Skill

## 23. 对 Codex 的具体开发要求

请 Codex 按照以下要求完成项目初始化：

1. 创建标准 GitHub 仓库结构。
2. 项目名称使用 `awesome-skills-list`。
3. 重点编写 `README.md` 和 `README.zh-CN.md`。
4. README 风格需要符合 GitHub awesome-list 风格。
5. 英文版作为默认首页。
6. 中文版通过 `README.zh-CN.md` 提供。
7. 两个 README 顶部都必须提供语言切换链接。
8. 两个 README 内容结构保持一致。
9. 表格必须清晰，适合直接在 GitHub 页面阅读。
10. Skill 名称必须是可点击链接。
11. Link 字段也必须是可点击链接。
12. 不要虚构不存在的 GitHub 仓库。
13. 不确定的链接使用 `TODO: verify link` 标记。
14. 内容要准确、简洁，适合直接上传到 GitHub。
15. 分类包括：Official、Development、Document、Research、Writing、Job Search、Marketing、Automation、Multimodal、Others。
16. 第一版不要引入复杂前端，不要创建网站页面。

## 24. Codex 执行提示词

可以直接将下面这段给 Codex：

```text
请你帮我创建一个 GitHub 项目，项目名为 awesome-skills-list。

请帮我创建一个 GitHub 清单项目，用 README.md 收集 GitHub 上值得关注的 Skills，包括 OpenAI Skills、Claude Skills、Codex Skills、ChatGPT Skills，以及社区基于 SKILL.md 的 Skills。

第一版只需要 README 清单，不需要前端网站、不需要数据库、不需要爬虫。

请完成：
1. 创建 README.md，作为英文版默认首页
2. 创建 README.zh-CN.md，作为中文版
3. 创建 LICENSE，使用 MIT License
4. 创建 .gitignore
5. README 要符合 awesome-list 风格
6. 两个 README 顶部都要支持语言切换
   - README.md 顶部： [简体中文](./README.zh-CN.md) | English
   - README.zh-CN.md 顶部： 简体中文 | [English](./README.md)
7. 两个 README 内容结构保持一致
8. 按分类整理 Skills
9. 每个 Skill 使用 Markdown 表格展示
10. 表格字段包括：Skill、Platform、Category、Description、Use Case、Recommend、Link
11. Skill 名称和 Link 都应该支持点击跳转
12. 不要虚构不存在的 GitHub 仓库；不确定的链接用 TODO: verify link 标记
13. 内容要准确、简洁，适合直接上传到 GitHub
14. 分类包括：Official、Development、Document、Research、Writing、Job Search、Marketing、Automation、Multimodal、Others
15. README 需要包含：Features、Quick Navigation、Rating、Inclusion Criteria、Contributing、Roadmap、License
16. README.zh-CN.md 需要包含：项目特点、快速导航、推荐指数说明、收录标准、贡献指南、后续计划、许可证

请直接生成项目文件。
```

## 25. 后续升级方向

第一版完成后，可以继续升级：

### 25.1 增加真实 Skill 数据

手动检索 GitHub 上的 Skills，逐步替换 TODO 示例。

### 25.2 增加自动检查脚本

新增脚本：

```text
scripts/check_links.py
```

用于检查 README 中的链接是否有效。

### 25.3 增加 GitHub 元数据

后续可以增加字段：

- Stars
- Last Updated
- Language
- License
- Repository Owner

### 25.4 增加 GitHub Pages 页面

等 README 内容稳定后，可以再做可搜索网页。

### 25.5 增加贡献模板

新增文件：

```text
.github/ISSUE_TEMPLATE/add_skill.md
.github/PULL_REQUEST_TEMPLATE.md
```

方便别人提交新的 Skill。

## 26. 第一阶段验收标准

项目第一阶段完成后，需要满足：

1. 仓库名为 `awesome-skills-list`。
2. 打开 GitHub 仓库首页即可看到英文版完整导航。
3. 可以从英文版 README 点击进入中文版。
4. 可以从中文版 README 点击返回英文版。
5. 两个 README 排版清晰，没有明显格式错误。
6. 分类明确，表格可读。
7. 至少包含 10 个 Skill 条目，其中不确定的条目标记 `TODO: verify link`。
8. 官方仓库链接不能虚构。
9. 用户可以点击 Skill 名称跳转到对应资源。
10. 仓库具备基本开源项目结构：README、README.zh-CN.md、LICENSE、.gitignore。
11. 可以直接 Pin 到 GitHub 主页作为个人作品集项目。

## 27. 项目价值

该项目可以体现以下能力：

1. GitHub 项目管理能力。
2. 开源资源整理能力。
3. AI Agent 生态理解能力。
4. Markdown 文档编写能力。
5. 中英文文档组织能力。
6. 信息分类和产品化表达能力。
7. 后续可扩展为自动化导航站或 AI 工具目录。

最终目标是把 `awesome-skills-list` 打造成一个中文用户友好、同时适合国际开源社区阅读的 Skills 导航清单。
