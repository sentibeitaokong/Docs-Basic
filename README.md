# Docs-Basic

基于 VitePress 的基础文档站模板，包含自定义主题样式、Markdown 增强、提交校验与代码格式化：

- pnpm workspace
- husky + lint-staged + commitlint
- Prettier + markdownlint
- AnyBlock 表格列宽（table-width）
- docs-check 文档体检
- GitHub Pages 自动部署

## 目录结构

```text
Docs-Basic
├── apps/docs                 # VitePress 文档应用
│   ├── .vitepress            # 站点配置与主题
│   ├── index.md              # 首页
│   ├── intro.md              # 简介
│   └── ...                   # 在此编写文档
├── .claude/skills            # 表格列宽 / 文档检查脚本
├── .husky                    # 提交钩子
└── package.json              # 根命令与工具链
```

## 常用命令

```bash
pnpm install          # 安装依赖
pnpm docs:dev         # 本地开发
pnpm docs:build       # 构建到 apps/docs/.vitepress/dist
pnpm docs:preview     # 预览构建产物
pnpm docs:lint        # Markdown 规范检查
pnpm commit           # 交互式生成符合规范的提交信息
```

## 编写文档

1. 在 `apps/docs` 下按主题建目录并新增 `.md`。
2. 在 `apps/docs/.vitepress/config.mts` 的 `sidebar` 中登记链接。
3. 提交前 husky 会自动执行 Prettier、表格列宽回写和文档检查。

## 自定义

- **站点信息**：`apps/docs/.vitepress/config.mts` 中的 `title`、`description`、`nav`、`sidebar`。
- **GitHub 地址**：把 `repoUrl` 改成实际仓库地址（导航栏图标与编辑链接都会用到）。
- **样式**：`apps/docs/.vitepress/theme/style.css` 与 `custom.css`。
- **部署路径**：`base` 必须与仓库名一致；本模板默认 `/Docs-Basic/`。

## 部署

推送 `main` 分支会自动触发 `.github/workflows/deploy.yml` 构建并发布到 GitHub Pages。首次部署前，需要在仓库 **Settings → Pages → Build and deployment → Source** 中选择 **GitHub Actions**（默认的 `GITHUB_TOKEN` 没有创建 Pages 站点的管理员权限，无法由工作流自动开启）。
