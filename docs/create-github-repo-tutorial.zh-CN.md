# 从需求文档创建 GitHub README 项目教程

本文记录本项目从需求文档到 GitHub 仓库的创建流程，便于之后复盘和复用。

## 1. 明确目标

需求文档指定的第一版目标如下：

- 仓库名：`awesome-skills-list`
- 默认首页：英文版 `README.md`
- 中文说明：`README.zh-CN.md`
- 许可证：MIT License
- 忽略文件：`.gitignore`
- 第一版只做 README 导航，不做网站、不做数据库、不做爬虫
- README 至少收录 10 个真实存在的 Skills / SKILL.md 相关 GitHub 资源

## 2. 确认 GitHub 账号和仓库状态

本次使用 GitHub 连接器确认的账号为：

```text
This-myh
```

先搜索是否已经存在同名仓库：

```text
awesome-skills-list
```

结果：当前账号安装范围内没有发现同名仓库，因此可以创建新仓库。

本次执行环境检查结果：

```text
GitHub connector profile: This-myh
gh CLI: not available
GH_TOKEN: not available
GITHUB_TOKEN: not available
Git Credential Manager account: not available
Target remote: https://github.com/This-myh/awesome-skills-list.git
Remote repository status: created on GitHub, then pushed from local main
```

这意味着：本地项目可以完整创建并提交，`origin` 也可以提前配置；但如果要由命令行自动创建 GitHub 远端仓库，需要额外满足以下任一条件：

1. 已安装并登录 GitHub CLI。
2. 当前 shell 中有具备 `repo` 创建权限的 `GH_TOKEN` 或 `GITHUB_TOKEN`。
3. GitHub 连接器暴露了“创建仓库”动作。

本次尝试过 Git Credential Manager 登录：

```bash
git credential-manager github login
git credential-manager github login --no-ui
```

结果：两个登录流程都没有在当前自动化环境中完成授权，也没有写入 GitHub 账号凭据。

## 3. 验证首版收录链接

为了避免 README 中出现虚构仓库，先通过 GitHub 连接器验证候选仓库是否存在。

本次确认存在的首版资源包括：

| Repository | Purpose |
|---|---|
| `openai/skills` | OpenAI 官方 Skills 资源 |
| `anthropics/skills` | Anthropic 官方 Skills 资源 |
| `claude-office-skills/skills` | Office 文档、表格、演示文稿 Skills |
| `am-will/codex-skills` | Codex 社区 Skills |
| `obra/superpowers` | 工程流程类 Skills |
| `WenyuChiou/ai-research-skills` | 科研工作流 Skills |
| `Weizhena/Deep-Research-skills` | 深度研究 Skills |
| `alirezarezvani/claude-skills` | Claude Skills 社区集合 |
| `varunr89/resume-tailoring-skill` | 简历定制 Skill |
| `robertbstillwell/marketing-skills` | 营销工作流 Skills |
| `akillness/oh-my-skills` | 社区 Skills 集合 |
| `jakenuts/agent-skills` | Agent 工作流 Skills |
| `huggingface/skills` | Hugging Face Skills |
| `VoltAgent/awesome-agent-skills` | Agent Skills 导航清单 |
| `BehiSecc/awesome-claude-skills` | Claude Skills 导航清单 |

操作原则：

1. 能确认仓库存在的资源，直接链接到 GitHub 仓库。
2. 不确定具体 `SKILL.md` 路径时，优先链接仓库首页。
3. 不能确认真实性的资源不写入 README；必要时使用 `TODO: verify link` 标记。

## 4. 创建项目文件

根据需求创建以下文件：

```text
README.md
README.zh-CN.md
LICENSE
.gitignore
docs/create-github-repo-tutorial.zh-CN.md
```

其中：

- `README.md` 是英文版，作为 GitHub 默认首页。
- `README.zh-CN.md` 是中文版，通过顶部链接从英文版跳转。
- `LICENSE` 使用 MIT License。
- `.gitignore` 记录常见系统、编辑器、依赖和环境文件。
- `docs/create-github-repo-tutorial.zh-CN.md` 记录完整创建流程。

## 5. 初始化本地 Git 仓库

在项目目录执行：

```bash
git init
git branch -M main
```

查看状态：

```bash
git status --short
```

只把要进入开源仓库的文件加入版本控制：

```bash
git add README.md README.zh-CN.md LICENSE .gitignore docs/create-github-repo-tutorial.zh-CN.md
```

提交：

```bash
git commit -m "feat: initialize awesome skills list"
```

说明：需求文档本身用于本地开发参考，不一定适合公开发布，所以默认不加入首个提交。

本次实际创建的首次提交为：

```text
48bafcf feat: initialize awesome skills list
```

## 6. 创建 GitHub 远端仓库

推荐创建公开仓库：

```text
Owner: This-myh
Repository name: awesome-skills-list
Visibility: Public
Initialize with README: No
Add .gitignore: No
Choose a license: No
```

如果本机已安装并登录 GitHub CLI，可以使用：

```bash
gh repo create This-myh/awesome-skills-list --public --source . --remote origin --push
```

如果不能使用 GitHub CLI，也可以在 GitHub 网页创建空仓库，然后回到本地执行：

```bash
git remote add origin https://github.com/This-myh/awesome-skills-list.git
git push -u origin main
```

本次已经完成：

```bash
git remote add origin https://github.com/This-myh/awesome-skills-list.git
git push -u origin main
```

本次远端仓库由用户在 GitHub 网页创建为空仓库。仓库创建完成后，本地 `git push -u origin main` 成功把 `main` 分支推送到 GitHub，并设置了本地分支跟踪 `origin/main`。

## 7. 推送后检查

推送完成后，在 GitHub 仓库首页检查：

1. 仓库名是 `awesome-skills-list`。
2. 首页默认显示英文 `README.md`。
3. 英文 README 顶部可以点击进入 `README.zh-CN.md`。
4. 中文 README 顶部可以点击返回 `README.md`。
5. Skill 表格排版清晰。
6. Skill 名称和 Link 字段都可以点击。
7. 至少包含 10 个真实存在的资源条目。
8. `LICENSE` 显示为 MIT License。

## 8. 维护已安装 Skills 映射

当本地安装的 Skill 来自一个上游仓库的内部模块时，主 README 应按“上游仓库 / 项目”收录，而不是按本地子 skill 名称重复收录。

本次维护中修正过两个典型情况：

1. `msitarzewski/agency-agents` 是完整上游仓库，本地只安装了 Engineering、Marketing、Product 等路由子集；主 README 只保留 `agency-agents` 一条，完整清单放到 `docs/repositories/agency-agents*.md`。
2. `HKUSTDial/Supervisor-Skills` 是完整上游仓库，`idea-evaluator`、`tech-paper-template`、`figure-designer` 等只是内部模块；主 README 只保留 `Supervisor-Skills` 一条，模块说明放到 `docs/repositories/supervisor-skills*.md`。

维护时建议按以下顺序操作：

```bash
git status --short --branch
git diff -- README.md README.zh-CN.md docs/installed-skills.md docs/installed-skills.zh-CN.md
git diff --check
git add README.md README.zh-CN.md docs/installed-skills.md docs/installed-skills.zh-CN.md docs/repositories/<repo>.md docs/repositories/<repo>.zh-CN.md
git commit -m "docs: collapse subskills under source repo"
git push
```

提交前必须检查：

- 主 README 中不能把同一上游仓库的内部子 skill 当作独立项目重复列出。
- 详情页可以列内部模块，但要明确这些模块属于同一个来源仓库。
- 不要提交本地绝对路径、用户目录、工具缓存目录或私有配置路径。
- 需求文档如果只用于本地参考，继续保持未跟踪状态，不加入公开仓库。

## 9. 后续维护建议

后续可以逐步补充：

- `.github/ISSUE_TEMPLATE/add_skill.md`
- `.github/PULL_REQUEST_TEMPLATE.md`
- `scripts/check_links.py`
- GitHub Stars、Last Updated、License 等元数据字段
- 可选的 GitHub Pages 搜索页面
