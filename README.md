# My Agent Skills

个人常用的 Agent Skills 清单。原则：**通用、低权限、高频的装全局；平台专用、带凭据、只对某一类项目成立的装项目。**

环境：Ubuntu 本地开发，Debian 服务器经 SSH 管理，偏 Web / 应用 / 软件开发。

## 全局 Skills（12 个）

| Skill | 用途 | 来源 |
| --- | --- | --- |
| answer-me-with-html | 复杂问题用一页 HTML 回答 | [QingYunA/answer-me-with-html](https://github.com/QingYunA/answer-me-with-html) |
| conventional-commit | Conventional Commits 提交规范 | [github/awesome-copilot](https://github.com/github/awesome-copilot) |
| find-skills | 查找和安装新的 skill | [vercel-labs/skills](https://github.com/vercel-labs/skills) |
| open-code-review | AI 代码审查（阿里 OCR） | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) |
| systematic-debugging | 先找根因，再修复 | [obra/superpowers](https://github.com/obra/superpowers) |
| verification-before-completion | 宣称完成前先跑验证 | [obra/superpowers](https://github.com/obra/superpowers) |
| writing-plans | 写实施计划 PLAN | [obra/superpowers](https://github.com/obra/superpowers) |
| frontend-design | 新 UI 的视觉设计方向 | [anthropics/skills](https://github.com/anthropics/skills) |
| webapp-testing | Playwright 测试本地 Web 应用 | [anthropics/skills](https://github.com/anthropics/skills) |
| react-best-practices | React / Next.js 性能规则 | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |
| sharpen | 把任务改深而非改大，并重写提示词 | [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack/skills/sharpen) |
| reframe | 用专家术语和邻近领域概念重述问题 | [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack/skills/reframe) |

### 安装

```bash
npx skills add QingYunA/answer-me-with-html -g
npx skills add github/awesome-copilot -g --skill conventional-commit
npx skills add vercel-labs/skills -g --skill find-skills
npx skills add alibaba/open-code-review -g --skill open-code-review
npx skills add obra/superpowers -g --skill systematic-debugging --skill verification-before-completion --skill writing-plans
npx skills add anthropics/skills -g --skill frontend-design --skill webapp-testing
npx skills add vercel-labs/agent-skills -g --skill react-best-practices
npx skills add cursor/plugins -g --skill sharpen --skill reframe
```

> 只装需要的单个 skill，不要整仓安装。Superpowers 整包带强制流程钩子，不装整包。`sharpen` 和 `reframe` 设了 `disable-model-invocation: true`，用 `/sharpen`、`/reframe` 手动调用。

### 管理

```bash
npx skills list -g                 # 查看全局 skill
npx skills update -g               # 更新全局 skill
npx skills remove -g <skill-name>  # 删除全局 skill
```

删除一律走 `remove`，不要手动删文件夹，否则 lock 文件会留下 Missing 记录。

## 项目级设计 Skills

在项目根目录安装，只对当前项目生效。

| Skill | 用途 | 来源 |
| --- | --- | --- |
| modern-web-guidance | 现代浏览器 API 与兼容性指南（Google Chrome） | [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) |
| apple-design | 按 Apple HIG 审查 UI/UX | [dickwu/apple-design-skill](https://github.com/dickwu/apple-design-skill) |
| kumo-design | Cloudflare Kumo UI 设计规范 | [cloudflare/kumo](https://github.com/cloudflare/kumo) |
| frontend-craft | 基于真实站点拆解的前端设计 | [官网](https://frontend-craft.pages.dev/) · [jaydendavisnc/frontend-craft](https://github.com/jaydendavisnc/frontend-craft) |

### 安装

```bash
# 现代 Web 指南（项目根目录执行）
npx modern-web-guidance@latest install

# Apple HIG 设计审查
npx skills add dickwu/apple-design-skill

# Cloudflare Kumo 设计规范（仅使用 @cloudflare/kumo 的项目）
npx skills add cloudflare/kumo --skill kumo-design

# Frontend Craft（Claude Code 项目目录）
git clone https://github.com/jaydendavisnc/frontend-craft .claude/skills/frontend-craft
```

### 注意

- `modern-web-guidance` 默认遥测开启，且每次调用执行 `@latest`。建议固定版本，并用 `.mwgrc` 或 `DISABLE_TELEMETRY=1` 关闭遥测。
- `kumo-design` 只适用于 Cloudflare 产品界面，不要装全局，避免带偏其他前端项目。
- `frontend-craft` 官网给的是全局克隆路径 `~/.claude/skills/frontend-craft`；按项目使用时克隆到项目内的 skills 目录。其他 agent 对应 `.agents/skills/`。
- 设计类 skill 分工：`frontend-design` / `frontend-craft` 定视觉方向，`apple-design` 做 HIG 审查，`modern-web-guidance` 管实现方式与兼容性，`kumo-design` 管 Cloudflare 组件规范。同一项目不要全部启用，按需选 1–2 个。
