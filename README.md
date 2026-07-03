# html-site-deploy

> Hermes Skill：一键部署 HTML 文件夹到 Cloudflare Pages

## 触发词

"部署这个文件夹" / "发布网站" / "帮我部署成网站"

## 功能

把任意包含 HTML 文件的文件夹变成一个带首页导航的线上网站：

- 自动生成 index.html 首页（卡片式导航 + Hero 区）
- 自动修正跨文件相对路径
- 每页底部加「← 返回首页」导航
- 自动检测并修复缺失的链接
- 一键部署到 Cloudflare Pages（免费）

## 已部署案例

| 项目 | 网址 |
|------|------|
| 第一性原理课程（6文件） | first-principles-71o.pages.dev |
| 工程治理课程（6文件） | engineering-governance.pages.dev |

## 前置要求（一次性）

```bash
npm i -g wrangler
wrangler login
```

## 使用方法

对 Hermes Agent 说：

> "帮我把这个文件夹部署成网站，路径是：~/my-html-folder/"

全程自动，最后给你一个网址。
