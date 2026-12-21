# 人生博客

个人博客源码，基于 [Astro](https://astro.build) + [Fuwari](https://github.com/saicaca/fuwari) 主题。

- 站点地址：https://dragon954.github.io
- 源码分支：`main`
- 构建产物分支：`gh-pages`（由 GitHub Actions 自动生成，不要手改）

## 写文章

在 `src/content/posts/` 下新建文件夹，例如 `src/content/posts/my-post/`，里面放 `index.md` 和封面图 `cover.png`：

```yaml
---
title: "文章标题"
published: 2026-12-21
description: "文章摘要"
image: "./cover.png"
tags: ["标签1", "标签2"]
category: "分类"
draft: false
---
```

文章地址为 `/posts/my-post/`。

## 本地开发

需要 Node.js 20+ 和 pnpm。

```bash
pnpm install
pnpm dev       # 本地开发，默认 http://localhost:4321
pnpm build     # 构建到 dist/
pnpm preview   # 预览构建结果
```

## 部署

推送 `main` 分支后，`.github/workflows/deploy.yml` 会自动执行 `pnpm install`、`pnpm build`，并把 `dist/` 推送到 `gh-pages` 分支。GitHub Pages 从 `gh-pages` 分支发布。
