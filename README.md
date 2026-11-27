# Docs-Basic

[![Deploy VitePress site to Pages](https://github.com/sentibeitaokong/Docs-Basic/actions/workflows/deploy.yml/badge.svg)](https://github.com/sentibeitaokong/Docs-Basic/actions/workflows/deploy.yml)

基于 [VitePress](https://vitepress.dev/zh/) 的中文文档站模板。主题样式、Markdown 扩展、本地搜索、提交前校验和 GitHub Pages 自动部署都已配好，安装依赖后即可开始写文档。

在线预览：<https://sentibeitaokong.github.io/Docs-Basic/>

## 功能

- **自定义主题**：在默认主题之上覆盖品牌色与暗色模式，统一代码块、表格、滚动条等外观。
- **Markdown 增强**：Mermaid 图表、任务列表、脚注、图片灯箱，以及 AnyBlock 表格列宽。
- **本地搜索**：使用 VitePress 内置的本地索引，无需 Algolia 等外部服务。
- **提交校验**：husky + lint-staged + commitlint，提交前自动格式化和检查。
- **文档体检**：检查内部链接、图片引用、表格列宽和中文引号。
- **自动部署**：推送 `main` 分支后由 GitHub Actions 构建并发布到 GitHub Pages。

## 技术栈

| 组件                  | 版本     | 用途                              |
| --------------------- | -------- | --------------------------------- |
| VitePress             | 1.6.x    | 站点框架与默认主题                |
| Vue                   | 3.5.38   | 主题运行时                        |
| Mermaid               | 11.x     | 流程图渲染                        |
| markdown-it-any-block | 3.5.0    | 表格 `[width(...)]` 列宽          |
| viewerjs              | 1.11.x   | 正文图片灯箱放大                  |
| husky / lint-staged   | 9.x/17.x | Git 钩子与暂存文件处理            |
| commitlint            | 21.x     | 提交信息规范校验                  |
| Node.js               | 22.22.3  | 运行时（CI 使用该版本）           |
| pnpm                  | 11.2.2   | 包管理器（`packageManager` 锁定） |

## 目录结构

```text
Docs-Basic
├── apps/docs                 # VitePress 文档应用
│   ├── .vitepress
│   │   ├── config.mts        # 站点、导航、侧边栏、Markdown 与搜索配置
│   │   └── theme             # 主题入口、style.css、custom.css
│   ├── public/img            # 静态图片，引用为 /img/xxx.svg
│   ├── index.md              # 首页
│   └── intro.md              # 文档站简介
├── .claude/skills            # table-width / docs-check 脚本
├── .github/workflows         # GitHub Pages 部署工作流
├── .husky                    # pre-commit、commit-msg 钩子
├── package.json              # 根命令、依赖与 lint-staged 配置
└── pnpm-workspace.yaml       # workspace 定义
```

## 快速开始

```bash
pnpm install     # 安装依赖，同时通过 prepare 初始化 husky
pnpm docs:dev    # 启动开发服务器（终端会输出本地地址，默认端口 5173）
```

开发服务器支持热更新；修改 `apps/docs` 下的 Markdown 或主题文件后页面会立即刷新。

## 常用命令

| 命令                | 作用                                                         |
| ------------------- | ------------------------------------------------------------ |
| `pnpm docs:dev`     | 启动开发服务器（等价于 `pnpm dev`）                          |
| `pnpm docs:build`   | 构建到 `apps/docs/.vitepress/dist`（等价于 `pnpm build`）    |
| `pnpm docs:preview` | 在本地预览构建产物                                           |
| `pnpm docs:lint`    | 用 markdownlint 检查 `apps/docs/**/*.md` 与 `README.md`      |
| `pnpm docs:clean`   | 清理 `.vitepress/cache`、`.vitepress/.temp` 与 Vite 缓存     |
| `pnpm docs:rebuild` | 先清理再构建，用于排查缓存导致的异常                         |
| `pnpm commit`       | 用 commitizen 交互式生成符合 Conventional Commits 的提交信息 |

## 编写文档

1. 在 `apps/docs` 下按主题建目录并新增 `.md`，例如 `apps/docs/guide/getting-started.md`。
2. 在 `apps/docs/.vitepress/config.mts` 的 `sidebar` 中登记标题和链接；数组顺序就是显示顺序。
3. 交叉链接使用根绝对路径且不带扩展名，例如 `[快速开始](/guide/getting-started)`。
4. 图片放在 `apps/docs/public/img/`，引用为 `![中文描述](/img/example.png)`；alt 要写描述内容，不要用 `Logo` 之类的占位词。正文图片的点击放大由 lightbox 自动处理。

站点已启用的 Markdown 能力：

| 能力         | 写法                                          |
| ------------ | --------------------------------------------- |
| 代码组标签页 | `:::code-group`，每个代码块用 `[文件名]` 标记 |
| 提示容器     | `::: tip`、`::: warning`、`::: danger`        |
| 可折叠内容   | `:::details 标题`                             |
| Mermaid 图表 | ` ```mermaid `                                |
| 任务列表     | `- [ ]`、`- [x]`                              |
| 脚注         | `[^1]`                                        |
| 表格列宽     | 表格上方单独一行 `[width(30,70)]`             |

### 表格列宽

`[width(...)]` 的值个数必须等于表格列数，总和为 100，且每个值不小于 8。提交时 `table-width` 会实测并回写最优宽度；也可以手动运行：

```bash
node .claude/skills/table-width/scripts/fix-widths.mjs apps/docs/intro.md --dry
node .claude/skills/table-width/scripts/fix-widths.mjs apps/docs/intro.md
```

`--dry` 只报告不写文件。该工具会启动（或复用）开发服务器并用浏览器实测，取不到结果时只告警，不会拦提交。

## 提交校验与文档体检

`.husky/pre-commit` 执行 `lint-staged`，对暂存文件做以下处理：

| 文件范围                            | 处理                                                       |
| ----------------------------------- | ---------------------------------------------------------- |
| `*.{js,mjs,cjs,ts,mts,tsx,jsx,vue}` | Prettier 格式化                                            |
| `apps/docs/**/*.md`                 | Prettier、`table-width --auto` 回写列宽、`docs-check` 体检 |
| 其他 `*.md`                         | Prettier 格式化                                            |
| `*.{css,less,scss,json}`            | Prettier 格式化                                            |

`.husky/commit-msg` 用 commitlint 校验提交信息，类型限定为 `feat`、`fix`、`docs`、`style`、`refactor`、`perf`、`test`、`chore`、`revert`、`build`。手写提交信息或直接运行 `pnpm commit` 都可以。

文档体检也可以手动运行：

```bash
node .claude/skills/docs-check/scripts/check.mjs              # 检查相对 HEAD 有改动的文档
node .claude/skills/docs-check/scripts/check.mjs apps/docs/intro.md
node .claude/skills/docs-check/scripts/check.mjs --all        # 全仓库
```

它会检查内部链接和图片是否存在、`[width(...)]` 是否与表格列数匹配、中文引号是否被批量改成直引号，以及代码块语法是否相对 HEAD 出现回归。脚本细节见 `.claude/skills/docs-check/SKILL.md`。

## 站点配置

主要配置集中在 `apps/docs/.vitepress/config.mts`：

- **站点信息**：`lang`、`title`、`description` 与首页 `index.md` 的 hero、features。
- **导航与侧边栏**：`nav` 与 `sidebar` 纯手工维护，新增页面后需要登记。
- **本地搜索**：`search.provider` 为 `local`，中文文案在 `search.options.translations` 中调整。
- **GitHub 地址**：修改 `repoUrl` 后，导航栏图标、编辑链接和 `editLink.pattern` 会一起生效。
- **部署路径**：`base` 必须与 GitHub 仓库名一致，当前为 `/Docs-Basic/`；只在本地预览时可改成 `/`。
- **Markdown**：Shiki 主题、图片懒加载、Mermaid、任务列表、脚注、lightbox 与 AnyBlock 都在 `markdown` 段启用。
- **首屏优化**：`transformHtml` 会移除 Mermaid 的 modulepreload，避免每个页面预取较大的图表运行时。

主题相关文件：

- `apps/docs/.vitepress/theme/index.ts`：在默认主题上挂载 Viewer.js 图片放大。
- `apps/docs/.vitepress/theme/style.css`：主题变量与基础样式。
- `apps/docs/.vitepress/theme/custom.css`：品牌色（紫色）、代码块与滚动条等定制。

## 部署

推送 `main` 分支会触发 `.github/workflows/deploy.yml`：

1. 检查代码，安装 pnpm 与 Node.js 22.22.3，缓存依赖；
2. 执行 `pnpm install --frozen-lockfile`；
3. 运行 `pnpm docs:lint`，Markdown 规范检查失败则不部署；
4. 执行 `pnpm docs:build`，把 `apps/docs/.vitepress/dist` 上传为 Pages 产物；
5. 由 `actions/deploy-pages` 发布。

首次部署前，需要在仓库 **Settings → Pages → Build and deployment → Source** 中选择 **GitHub Actions**。默认的 `GITHUB_TOKEN` 没有创建 Pages 站点的管理员权限，无法由工作流自动开启。

克隆到新仓库后，记得同步修改 `config.mts` 中的 `base` 与 `repoUrl`。

## 常见问题

- **新页面不出现在侧边栏**：侧边栏不会自动生成，需要在 `sidebar` 中登记。
- **图片 404**：确认文件在 `apps/docs/public/img/` 下，引用路径以 `/img/` 开头；构建时会自动加上 `base` 前缀。
- **提交被拦截**：先看 commitlint 的提交类型是否合法，再看 `docs-check` 输出的 error；`[width(...)]` 相关问题可手动跑 `table-width` 重新计算。
- **表格宽度没有自动更新**：`table-width` 需要浏览器环境，失败时只告警不会拦提交，可在本地手动运行。
- **GitHub Pages 白屏或样式丢失**：通常是 `base` 与仓库名不一致，或 Pages Source 没有选择 **GitHub Actions**。

## 版权与致谢

首页功能区图标来自 [Twemoji](https://github.com/jdecked/twemoji)（Copyright 2020 Twitter, Inc and other contributors，[CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/)），经 SVGO 压缩后使用。
