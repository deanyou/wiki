---
layout: default
title: 如何新增一篇文章
nav_order: 9
---

# 如何新增一篇文章

> English version: [How to Add an Article](en/contributing.md)

1. Fork 本仓库（只给自己用时可跳过，直接在主仓库改）。
2. 在对应分类的文件夹里新建 `.md` 文件。分类不存在时，先新建文件夹和分类页。
3. 文件头部写上 front matter，至少包含标题与所属分类：

   ```yaml
   ---
   layout: default
   title: 文章标题
   parent: 分类名
   nav_order: 1
   ---
   ```

4. 图片等附件放在与文章同名的文件夹里。例如文章是 `/eda/rule2drc.md`，附件放在 `/eda/rule2drc/示意图.png`。
5. 在分类页的文章列表里加上这篇文章的链接。
6. 提交 Pull Request，附一句改动说明。

## 技术细节

- 内容用 Markdown 写，Jekyll 渲染，主题是 just-the-docs，托管在 GitHub Pages。
- 本地预览：装好 Ruby 后在仓库根目录跑 `bundle install` 与 `bundle exec jekyll serve`。
- 每页底部有「在 GitHub 上编辑此页」，小改动可以直接在网页上改。
