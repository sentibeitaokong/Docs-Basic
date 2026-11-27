---
# https://vitepress.dev/reference/default-theme-home-page
layout: home

hero:
  name: 'Docs Basic'
  text: 'VitePress 文档站模板'
  tagline: 开箱即用的文档站基础：自定义主题、Markdown 增强、本地搜索、提交校验与代码格式化。
  image:
    src: /img/docs.svg
    alt: Python Docs
  actions:
    - theme: brand
      text: 开始阅读
      link: /intro
    - theme: alt
      text: GitHub
      link: https://github.com/sentibeitaokong/Docs-Basic

features:
  - title: 自定义主题
    icon:
      src: /img/theme.svg
      alt: 自定义主题
      wrap: true
    details: 在默认主题之上覆盖样式，统一字体、配色、代码块与表格外观。
    link: /intro

  - title: Markdown 增强
    icon:
      src: /img/markdown.svg
      alt: Markdown 增强
      wrap: true
    details: Mermaid 图表、任务列表、脚注、图片灯箱，以及 AnyBlock 表格列宽。
    link: /intro

  - title: 提交校验
    icon:
      src: /img/commit-check.svg
      alt: 提交校验
      wrap: true
    details: husky + lint-staged + commitlint，提交前自动检查并规范提交信息。
    link: /intro

  - title: 文档体检
    icon:
      src: /img/docs-check.svg
      alt: 文档体检
      wrap: true
    details: 检查内部链接、图片引用、表格列宽和中文引号，避免改坏文档。
    link: /intro

  - title: 格式化
    icon:
      src: /img/format.svg
      alt: 格式化
      wrap: true
    details: Prettier + markdownlint，统一 Markdown、JS/TS 与样式文件格式。
    link: /intro

  - title: 搜索与部署
    icon:
      src: /img/deploy.svg
      alt: 搜索与部署
      wrap: true
    details: 内置本地搜索，附带 GitHub Pages 自动部署工作流。
    link: /intro
---
