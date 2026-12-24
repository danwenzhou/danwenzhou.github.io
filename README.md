# The Quiet Journal

一个以 Astro + Markdown 构建、可部署到 GitHub Pages 的个人博客。

## 本地运行

需要先安装 Node.js（建议当前 LTS 版本）。

```bash
npm install
npm run dev
```

终端会显示本地预览地址，通常是 `http://localhost:4321`。

## 写文章

在 `src/content/blog/` 下新建 `.md` 文件：

```md
---
title: "文章标题"
date: 2026-12-24
description: "一句话摘要"
tags:
  - 随笔
  - 思考
---

正文从这里开始。支持 Markdown。
```

保存后，首页、归档和搜索会自动读取文章。草稿可以设置 `draft: true`。

## 添加图片

把图片放入 `public/images/`，文章中使用：

```md
![图片说明](/images/your-image.jpg)
```

当前猫咪形象位于 `public/images/cat-head.png`，可以直接替换同名文件来更新。

## GitHub Pages 部署

1. 将项目推送到 GitHub 仓库。
2. 修改 `astro.config.mjs` 的 `site` 为你的 GitHub Pages 域名。
3. 如果使用 `https://用户名.github.io/` 这种用户主页仓库（仓库名为 `用户名.github.io`），保持 `base: "/"`。
4. 如果使用项目仓库地址（例如 `https://用户名.github.io/仓库名/`），需要把 `base` 改成 `"/仓库名"`，并同步调整资源路径策略。
5. 在仓库 Settings → Pages → Build and deployment 中选择 GitHub Actions。
6. 新建 `.github/workflows/deploy.yml`，使用 Astro 官方 GitHub Pages 部署流程（可参考 Astro 文档）。

## 重要说明

- 文章以 Markdown 文件形式保存在 Git 仓库中，不需要数据库。
- 搜索为前端本地全文检索，构建时将文章正文放入页面数据属性；文章量很大时可改为独立 JSON 索引。
- 邮件、评论系统暂未接入，避免引入不必要的第三方服务。
