# Dazhiblog

BigZhi 的技术博客：**GitHub Pages + Hugo**，上线地址 https://zhiji0925.github.io/Dazhiblog/

## 写文章

在 `content/posts/` 下新建 Markdown 文件（也可用 `hugo new content posts/<slug>.md` 生成骨架），front matter 四个字段：

```yaml
---
title: "文章标题"
date: 2026-12-27T10:00:00+08:00
tags: ["标签一", "标签二"]
author: "BigZhi"
---
```

图片放 `static/images/<slug>/`，正文引用 `/Dazhiblog/images/<slug>/xx.png`。

## 发布流程

1. 从最新 `main` 切分支，加文章后提 PR
2. PR 合并到 `main` 后自动触发 `.github/workflows/deploy.yml`（Hugo 构建 → GitHub Pages 部署）

本地预览（Hugo ≥ 0.173）：

```bash
hugo server -D
```

## 目录

- `hugo.toml` 站点配置
- `layouts/` 模板（自建极简主题，无外部依赖）
- `content/` 内容（文章在 `content/posts/`）
- `static/` 静态资源
- `archetypes/` 新文章骨架
