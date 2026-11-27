# Docs Basic

一个基于 VitePress 的基础文档站模板：保留站点本身与提交相关工具链，开箱即可开始写文档。

## 目录结构

```tree
Docs-Basic
├── apps/docs                 # VitePress 文档应用
│   ├── .vitepress            # 站点配置与主题
│   ├── index.md              # 首页
│   ├── intro.md              # 本页
│   └── ...                   # 在此编写文档
├── .claude/skills            # 表格列宽 / 文档检查脚本
├── .husky                    # 提交钩子
└── package.json              # 根命令与工具链
```

## 新增一篇文档

- 在 `apps/docs` 下按主题建目录并新增 `.md`，例如 `apps/docs/guide/getting-started.md`。
- 在 `apps/docs/.vitepress/config.mts` 的 `sidebar` 中登记标题和链接。
- 运行 `pnpm docs:dev` 预览，`pnpm docs:build` 检查构建。

## 可用的 Markdown 能力

[width(26,74)]

| 能力                   | 写法                                   |
| ---------------------- | -------------------------------------- |
| 代码组标签页1 11111111 | `:::code-group`                        |
| 提示容器               | `::: tip`、`::: warning`、`::: danger` |
| Mermaid 流程图         | ` ```mermaid `                         |
| 任务列表               | `- [ ]`、`- [x]`                       |
| 脚注                   | `[^1]`                                 |
| 表格列宽               | AnyBlock 的 `[width(30,70)]`           |

## 提交校验与格式化

- **Prettier**：提交时自动格式化 Markdown、JS/TS、CSS 与 JSON。
- **markdownlint**：校验 Markdown 规范。
- **commitlint**：按 Conventional Commits 校验提交信息，可用 `pnpm commit` 交互式生成。
- **table-width**：提交时实测并回写表格列宽。
- **docs-check**：提交前检查内部链接、图片、表格列宽与中文引号。

## 部署

推送 `main` 会触发 `.github/workflows/deploy.yml`，构建并发布到 GitHub Pages。首次部署前先在仓库 **Settings → Pages → Source** 选择 **GitHub Actions**；`base` 需要与仓库名一致（当前为 `/Docs-Basic/`）。
