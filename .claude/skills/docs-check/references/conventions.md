# apps/docs 写文档的约定

这是一份文档站模板，下面的约定保证新页面与现有配置保持一致。

## 新页面

1. **路径**：`apps/docs/<分类>/<名字>.md`，文件名使用小写短横线或 camelCase，保持同一目录内风格一致。
2. **frontmatter 可选**：需要调整页面大纲时写

   ```
   ---
   outline: [2, 3]
   ---
   ```

   不需要就直接以 `# 标题` 开头。

3. **正文**：`# 中文标题`，紧跟 1–2 句概括。
4. **交叉链接**：根绝对路径、不带扩展名 —— `[快速开始](/guide/getting-started)`。
5. **注册侧边栏**：`apps/docs/.vitepress/config.mts` 的 `sidebar` 数组是纯手工维护的，
   加一行 `{text: '中文标题', link: '/guide/getting-started'}` 到对应的 `items` 里。
   **数组顺序就是显示顺序**；`link` 带前导斜杠、不带 `.md`。
   prettier 会把长条目拆成多行，不用手写多行格式。

## 代码块

- 语言标记按实际内容写（`js`、`ts`、`bash`、`json` 等），同一项目内保持一致。
- 多版本对比用 `:::code-group`，每个 fence 带上文件名作为 tab 标签：
  ` ```js [main.js] `，方括号前保留一个空格。
- 可折叠的进阶内容用 `:::details 标题`；行内提示用 `> [!NOTE]` / `> [!TIP]`。

## 表格

- 需要控制列宽时，在表格**上一行**（中间可空一行）写独立的一行 `[width(20,80)]`，
  值个数必须等于列数，和为 100，每个 ≥ 8。
- AnyBlock 只启用 `[width]` 这一个特性。
- 推荐分隔行统一左对齐：`| :--- | :--- |`。
- 宽度不是随手写的估计值，提交时 `table-width` 会实测回写，也可以手动跑。

## 图片

- 放在 `apps/docs/public/img/`，引用用根绝对路径：`![中文描述](/img/example.png)`。
- **alt 必须是描述内容的中文短语**，不要写 `Logo` 这类占位词。
- 点击放大由 `vitepress-plugin-lightbox` 自动处理，markdown 里不用额外写。

## 格式

- `.prettierrc`：`semi: false`、`singleQuote: true`、`arrowParens: 'avoid'`。
  Prettier 会重排表格的管道对齐。
- `.markdownlint-cli2.jsonc`：`default: true` 并关闭了部分规则，其中影响写法的：
  - **MD013 行长**关 → 正文可以写成很长的一行，不强制换行。
  - **MD033 内联 HTML** 关 → 表格里可以用 `<br>`。
  - **MD041 首行必须 H1** 关 → 允许 frontmatter 开头，也允许没有 frontmatter。
  - **MD024** 改成 `siblings_only` → 同一个父标题下可以有重复的子标题。
