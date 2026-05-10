# Hux Blog — Code Wiki

> **项目名称**: Hux Blog
> **版本**: v1.8.2
> **作者**: Hux (黄玄) <huxpro@gmail.com>
> **许可证**: Apache License 2.0
> **在线地址**: [https://huangxuan.me](https://huangxuan.me)
> **源码仓库**: [https://github.com/Huxpro/huxpro.github.io](https://github.com/Huxpro/huxpro.github.io)

---

## 目录

1. [项目概述](#1-项目概述)
2. [整体架构](#2-整体架构)
3. [目录结构](#3-目录结构)
4. [主要模块职责](#4-主要模块职责)
   - 4.1 [布局系统 (`_layouts/`)](#41-布局系统-_layouts)
   - 4.2 [组件系统 (`_includes/`)](#42-组件系统-_includes)
   - 4.3 [页面 (`根目录 HTML`)](#43-页面-根目录-html)
   - 4.4 [内容系统 (`_posts/`)](#44-内容系统-_posts)
   - 4.5 [前端脚本 (`js/`)](#45-前端脚本-js)
   - 4.6 [样式系统 (`less/` / `css/`)](#46-样式系统-less--css)
   - 4.7 [PWA 系统 (`sw.js` / `pwa/`)](#47-pwa-系统-swjs--pwa)
   - 4.8 [构建系统](#48-构建系统)
   - 4.9 [CI/CD 系统 (`.github/`)](#49-cicd-系统-github)
5. [关键类与函数说明](#5-关键类与函数说明)
   - 5.1 [JavaScript 函数](#51-javascript-函数)
   - 5.2 [Service Worker 核心函数](#52-service-worker-核心函数)
   - 5.3 [Liquid 模板关键逻辑](#53-liquid-模板关键逻辑)
6. [依赖关系](#6-依赖关系)
   - 6.1 [Ruby 依赖](#61-ruby-依赖)
   - 6.2 [Node.js 开发依赖](#62-nodejs-开发依赖)
   - 6.3 [前端 CDN 依赖](#63-前端-cdn-依赖)
   - 6.4 [模块间依赖关系图](#64-模块间依赖关系图)
7. [项目运行方式](#7-项目运行方式)
   - 7.1 [环境准备](#71-环境准备)
   - 7.2 [本地开发](#72-本地开发)
   - 7.3 [构建与部署](#73-构建与部署)
   - 7.4 [创建新文章](#74-创建新文章)
8. [配置参考](#8-配置参考)
9. [架构设计亮点](#9-架构设计亮点)

---

## 1. 项目概述

Hux Blog 是一个基于 **Jekyll** 的个人博客系统，由黄玄（Hux）开发并维护。该项目从 [Clean Blog Jekyll Theme](https://github.com/BlackrockDigital/startbootstrap-clean-blog-jekyll/) 派生而来，经过大量定制化改造，成为一个功能丰富的静态博客站点。

核心特性包括：

- **Jekyll 静态站点生成** — 基于 Markdown + Liquid 模板引擎
- **PWA 支持** — 完整的 Service Worker 缓存策略，支持离线访问
- **响应式设计** — 基于 Bootstrap 的移动端优先设计，含 Material Design 风格导航动画
- **多语言支持** — 中英双语内容切换机制
- **搜索功能** — 基于 Simple Jekyll Search 的客户端全文搜索
- **评论系统** — Disqus 与网易云跟帖双系统支持
- **SEO 优化** — Open Graph 元数据、Google Analytics、百度统计
- **代码高亮** — 基于 Rouge（兼容 Pygments 主题）
- **数学公式** — MathJax 支持
- **标签系统** — 带筛选功能的标签云与归档页面

---

## 2. 整体架构

Hux Blog 采用经典的 **Jekyll 静态站点生成架构**，整体分为以下层次：

```
┌─────────────────────────────────────────────────────────┐
│                    GitHub Pages 部署层                     │
│              (.github/workflows/jekyll.yml)              │
├─────────────────────────────────────────────────────────┤
│                     Jekyll 构建层                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │ _config  │  │ _layouts │  │ _includes│  │ _posts  │ │
│  │  .yml    │  │  (模板)   │  │ (组件)   │  │ (内容)  │ │
│  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │
├─────────────────────────────────────────────────────────┤
│                     前端表现层                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │  Less/   │  │ JS 模块  │  │  PWA/    │  │ 静态资源│ │
│  │  CSS     │  │ (交互)    │  │  SW      │  │ (img等) │ │
│  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │
├─────────────────────────────────────────────────────────┤
│                     构建工具层                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │  Grunt   │  │  Bundler │  │  Rake    │              │
│  │ (前端构建)│  │(Ruby依赖) │  │(任务自动化)│              │
│  └──────────┘  └──────────┘  └──────────┘              │
└─────────────────────────────────────────────────────────┘
```

**数据流**：

1. 开发者编写 Markdown 文章（`_posts/`）和 Liquid 模板（`_layouts/`、`_includes/`）
2. Jekyll 读取 `_config.yml` 配置，将 Markdown + Liquid 模板编译为静态 HTML
3. Grunt 负责 Less→CSS 编译、JS 压缩、Banner 注入
4. GitHub Actions 自动构建并部署到 GitHub Pages
5. Service Worker 在客户端提供缓存与离线支持

---

## 3. 目录结构

```
hux-blog/
├── _config.yml          # Jekyll 全局配置文件
├── _layouts/            # 页面布局模板
│   ├── default.html     # 基础布局（所有页面的根模板）
│   ├── post.html        # 文章详情布局
│   ├── page.html        # 普通页面布局
│   └── keynote.html     # Keynote/iframe 嵌入布局
├── _includes/           # 可复用组件（Liquid 局部模板）
│   ├── head.html        # HTML <head> 区域
│   ├── nav.html         # 导航栏
│   ├── intro-header.html# 页面头部横幅
│   ├── footer.html      # 页脚 + 脚本加载
│   ├── search.html      # 搜索浮层
│   ├── featured-tags.html# 标签云组件
│   ├── friends.html     # 友链组件
│   ├── sns-links.html   # 社交链接组件
│   ├── short-about.html # 侧边栏简介组件
│   ├── ads.html         # 广告组件
│   ├── multilingual-sel.html # 多语言选择器
│   └── mathjax_support.html  # MathJax 公式支持
├── _posts/              # 博客文章（Markdown）
│   ├── cs_idols/        # 计算机科学偶像系列
│   ├── data_rep/        # 数据表示系列
│   ├── read_sf_lf/      # Software Foundations 读书笔记
│   ├── read_sf_plf/     # PLF 读书笔记
│   ├── read_sf_qc/      # QC 读书笔记
│   └── *.md/markdown    # 独立文章
├── _doc/                # 项目文档
├── css/                 # 编译后的 CSS
│   ├── bootstrap.min.css
│   ├── hux-blog.css     # 未压缩版
│   └── hux-blog.min.css # 压缩版
├── less/                # Less 源文件
│   ├── hux-blog.less    # 主入口（导入所有子模块）
│   ├── variables.less   # Less 变量定义
│   ├── mixins.less      # Less Mixin 定义
│   ├── sidebar.less     # 侧边栏样式
│   ├── side-catalog.less# 侧边目录样式
│   ├── snackbar.less    # Snackbar 通知样式
│   ├── highlight.less   # 代码高亮样式
│   └── search.less      # 搜索浮层样式
├── js/                  # JavaScript 文件
│   ├── hux-blog.js      # 主题核心交互逻辑
│   ├── sw-registration.js# Service Worker 注册
│   ├── snackbar.js      # Snackbar 通知组件
│   ├── archive.js       # 归档页标签筛选
│   ├── jquery.nav.js    # 单页导航（目录跳转）
│   ├── jquery.tagcloud.js# 标签云效果
│   ├── simple-jekyll-search.min.js # 全文搜索
│   ├── bootstrap.min.js # Bootstrap JS
│   └── jquery.min.js    # jQuery
├── pwa/                 # PWA 资源
│   ├── manifest.json    # Web App Manifest
│   └── icons/           # PWA 图标
├── img/                 # 图片资源
├── fonts/               # 字体文件
├── sw.js                # Service Worker 主文件
├── index.html           # 首页
├── about.html           # 关于页
├── archive.html         # 归档页
├── offline.html         # 离线页面
├── 404.html             # 404 页面
├── search.json          # 搜索数据索引
├── feed.xml             # RSS 订阅源
├── Gemfile              # Ruby 依赖声明
├── package.json         # Node.js 项目配置
├── Gruntfile.js         # Grunt 构建配置
├── Rakefile             # Rake 任务定义
└── .github/workflows/   # GitHub Actions CI/CD
    └── jekyll.yml       # 自动部署工作流
```

---

## 4. 主要模块职责

### 4.1 布局系统 (`_layouts/`)

布局系统采用 **模板继承** 模式，`default.html` 是所有布局的根模板。

#### `default.html` — 基础布局

所有页面的最外层骨架，组装了核心组件：

```
<html>
  {% include head.html %}      → HTML <head> 区域
  <body>
    {% include nav.html %}      → 顶部导航栏
    {% include search.html %}   → 搜索浮层
    {{ content }}               → 子布局/页面内容（占位符）
    {% include footer.html %}   → 页脚 + 全局脚本
  </body>
</html>
```

#### `post.html` — 文章详情布局

继承 `default.html`，为博客文章提供完整阅读体验：

| 区域 | 功能 |
|------|------|
| `intro-header.html (type='post')` | 文章标题头图区（含标签、标题、副标题、日期） |
| `post-container` | 文章正文内容 |
| `multilingual-sel.html` | 多语言切换器（按需加载） |
| 上一篇/下一篇导航 | 文章间切换 |
| Disqus/网易云跟帖 | 评论区 |
| `catalog-container` | 侧边目录（可折叠） |
| `featured-tags.html` | 标签云 |
| `friends.html` | 友情链接 |
| `mathjax_support.html` | 数学公式渲染（按需加载） |
| Anchor.js | 标题锚点链接（按需加载） |

#### `page.html` — 普通页面布局

继承 `default.html`，支持两种模式：

- **无侧边栏模式** (`sidebar: false`)：内容居中展示，标签云和友链在内容下方
- **有侧边栏模式** (`sidebar: true`)：内容偏左，右侧展示标签云、简介、友链和广告

#### `keynote.html` — Keynote 嵌入布局

继承 `default.html`，用于嵌入 iframe 形式的 Keynote 演示文稿。头部区域通过 iframe 全屏展示，并自动调整高度为 `window.innerHeight - 85px`。

### 4.2 组件系统 (`_includes/`)

组件系统是项目的核心复用单元，所有可复用的 HTML 片段都以 Liquid 局部模板形式组织。

| 组件文件 | 职责 | 参数 | 被引用位置 |
|----------|------|------|-----------|
| `head.html` | HTML `<head>` 区域：元信息、CSS、OG 标签、Favicon、Manifest | 无 | `default.html` |
| `nav.html` | 顶部导航栏：品牌名、页面链接、搜索图标、移动端 Material Design 动画 | 读取 `page.nav-style` / `page.header-style` | `default.html` |
| `intro-header.html` | 页面头部横幅：支持 `post`/`page`/`keynote` 三种类型渲染 | `type`, `short` | 所有布局 |
| `footer.html` | 页脚：版权信息、SNS 链接、全局 JS 加载、GA/BA 统计、目录生成、搜索初始化 | 无 | `default.html` |
| `search.html` | 搜索浮层 UI：输入框 + 结果容器 | 无 | `default.html` |
| `featured-tags.html` | 标签云：按文章数量排序，仅显示超过阈值的标签 | `bottom`（是否渲染分割线） | `post.html`, `page.html` |
| `friends.html` | 友情链接列表 | 无 | `post.html`, `page.html` |
| `sns-links.html` | 社交网络图标链接（RSS/Twitter/知乎/微博/GitHub 等） | `center`（是否居中） | `footer.html`, `short-about.html` |
| `short-about.html` | 侧边栏简介：头像 + 描述 + SNS 链接 | 无 | `page.html`（侧边栏模式） |
| `ads.html` | Google AdSense 广告单元 | 无 | `page.html`（侧边栏模式） |
| `multilingual-sel.html` | 中英双语切换下拉选择器 | 无 | `post.html`, `about.html` |
| `mathjax_support.html` | MathJax 公式渲染脚本配置 | 无 | `post.html`（按需） |

### 4.3 页面（根目录 HTML）

| 页面文件 | 布局 | 路由 | 功能 |
|----------|------|------|------|
| `index.html` | `page` | `/` | 首页，分页展示文章列表（每页 10 篇） |
| `about.html` | `page` | `/about/` | 关于页，中英双语内容 |
| `archive.html` | `default` | `/archive/` | 归档页，按年份分组展示所有文章，支持标签筛选 |
| `offline.html` | `default` | `/offline.html` | 离线提示页（PWA 离线时展示） |
| `404.html` | `default` | `/404.html` | 404 错误页，全屏背景图 |
| `search.json` | `null` | `/search.json` | 搜索数据索引（JSON 格式） |
| `feed.xml` | `null` | `/feed.xml` | RSS 订阅源 |

### 4.4 内容系统 (`_posts/`)

文章遵循 Jekyll 命名规范：`YYYY-MM-DD-title.md`，每篇文章包含 YAML Front Matter：

```yaml
---
layout: post
title: "文章标题"
subtitle: "副标题"
date: 2016-06-05
author: "Hux"
header-img: "img/post-bg-web.jpg"
tags: [PWA, Web]
---
```

文章按主题组织为子目录：

| 子目录 | 内容 |
|--------|------|
| `cs_idols/` | 计算机科学先驱人物介绍 |
| `data_rep/` | 数据表示（整型、浮点数等底层原理） |
| `read_sf_lf/` | Software Foundations — Logical Foundations 读书笔记（16 篇） |
| `read_sf_plf/` | Software Foundations — Programming Language Foundations 读书笔记（19 篇） |
| `read_sf_qc/` | Software Foundations — QuickChick 读书笔记 |
| `hidden/` | 隐藏文章（如编程语言流行度图表） |

### 4.5 前端脚本 (`js/`)

| 脚本文件 | 类型 | 职责 |
|----------|------|------|
| `hux-blog.js` | 主题核心 | 响应式表格包装、视频嵌入响应式、导航栏滚动显隐、侧边目录固定 |
| `sw-registration.js` | PWA | Service Worker 注册、更新检测、Snackbar 通知 |
| `snackbar.js` | UI 组件 | Material Design 风格的底部通知条 |
| `archive.js` | 归档页 | 标签筛选逻辑、URL 查询参数同步 |
| `jquery.nav.js` | 导航 | 单页目录导航（One Page Nav），支持滚动高亮 |
| `jquery.tagcloud.js` | 视觉效果 | 标签云颜色渐变效果 |
| `simple-jekyll-search.min.js` | 搜索 | 客户端全文搜索引擎 |
| `bootstrap.min.js` | 框架 | Bootstrap JS（仅导航栏依赖） |
| `jquery.min.js` | 依赖库 | jQuery |

### 4.6 样式系统 (`less/` / `css/`)

样式系统采用 **Less 预处理器**，以模块化方式组织：

```
hux-blog.less (主入口)
├── variables.less    → 全局变量（颜色、字体等）
├── mixins.less       → 可复用 Mixin（.sans-serif, .serif, .monospace, .background-cover）
├── sidebar.less      → 侧边栏布局与样式
├── side-catalog.less → 侧边目录样式
├── snackbar.less     → Snackbar 通知条样式
├── highlight.less    → 代码语法高亮主题（兼容 Pygments）
└── search.less       → 搜索浮层样式
```

`hux-blog.less` 主文件还包含以下核心样式模块：

| 样式模块 | 说明 |
|----------|------|
| 全局排版 | body、p、h1-h6、a、blockquote、code 基础样式 |
| 文章容器 `.post-container` | 文章内标题间距、链接颜色、列表缩进、分页导航 |
| 导航栏 `.navbar-custom` | Material Design 动画（移动端 scaleX/scaleY 过渡）、滚动固定/显隐 |
| 头部横幅 `.intro-header` | 全屏背景图、文字样式、`style-text` 纯文本模式 |
| 文章预览 `.post-preview` | 首页文章列表卡片样式 |
| 标签系统 `.tags` / `#tag_cloud` | 标签胶囊样式、标签云交互 |
| 全屏模式 `.page-fullscreen` | 404/Offline 页面全屏布局 |
| 页脚 `footer` | 版权信息区域 |

### 4.7 PWA 系统 (`sw.js` / `pwa/`)

Hux Blog 实现了完整的 **Progressive Web App** 支持，是该项目的一大技术亮点。

#### `sw.js` — Service Worker 主文件

采用 **Stale-While-Revalidate** 缓存策略，核心架构：

```
┌─────────────────────────────────────────────┐
│              Service Worker 生命周期           │
├─────────────┬───────────────┬───────────────┤
│   Install   │   Activate    │     Fetch     │
│ (预缓存资源) │ (清理旧缓存)   │ (拦截请求)    │
└─────────────┴───────────────┴───────────────┘
```

**缓存策略**：

| 策略 | 适用场景 | 实现方式 |
|------|---------|---------|
| Pre-cache | App Shell 静态资源 | `install` 事件中 `cache.addAll(PRECACHE_LIST)` |
| Stale-While-Revalidate | HTML 页面 | `Promise.race([fetched.catch(→cached), cached])`，后台更新缓存 |
| Cache-First | `ys.static` 静态资源 | 优先从缓存读取，未命中再网络请求 |
| Network-First (fallback) | 离线兜底 | 网络和缓存都失败时返回 `offline.html` |

**关键常量**：

| 常量 | 值 | 说明 |
|------|----|------|
| `CACHE_NAMESPACE` | `'main-'` | 缓存命名空间，防止同域冲突 |
| `CACHE` | `'main-precache-then-runtime'` | 当前使用的缓存名称 |
| `PRECACHE_LIST` | 11 个核心资源 | 预缓存的 App Shell 资源列表 |
| `HOSTNAME_WHITELIST` | 4 个域名 | 允许 SW 拦截的域名白名单 |
| `DEPRECATED_CACHES` | 4 个旧缓存名 | 激活时需要清理的旧缓存 |

**内容更新通知**：通过 `revalidateContent()` 比较缓存与网络响应的 `Last-Modified` 头，若内容变化则通过 `postMessage` 广播 `UPDATE_FOUND` 事件给所有客户端。

#### `sw-registration.js` — Service Worker 注册

负责在页面端注册 Service Worker，并监听其消息：

- 首次安装成功 → 显示 "App ready for offline use." Snackbar
- 检测到内容更新 → 显示 "Content updated." Snackbar，提供刷新按钮

#### `pwa/manifest.json` — Web App Manifest

```json
{
  "name": "Hux Blog",
  "short_name": "Hux Blog",
  "start_url": "/",
  "display": "standalone",
  "orientation": "portrait",
  "theme_color": "#000",
  "background_color": "#fff",
  "icons": [128x128, 512x512]
}
```

### 4.8 构建系统

项目使用 **双构建系统**：Grunt（前端资源）+ Jekyll（站点生成）+ Rake（任务自动化）。

#### Grunt (`Gruntfile.js`)

| 任务 | 功能 | 输入 | 输出 |
|------|------|------|------|
| `uglify` | JS 压缩 | `js/hux-blog.js` | `js/hux-blog.min.js` |
| `less:expanded` | Less 编译（开发版） | `less/hux-blog.less` | `css/hux-blog.css` |
| `less:minified` | Less 编译 + CSS 压缩 | `less/hux-blog.less` | `css/hux-blog.min.css` |
| `usebanner` | 添加版权声明头 | CSS/JS 产物 | 同文件（覆盖） |
| `watch` | 文件监听 | `js/hux-blog.js`, `less/*.less` | 自动触发对应任务 |

默认任务：`grunt` → `['uglify', 'less', 'usebanner']`

#### Rake (`Rakefile`)

| 任务 | 命令 | 功能 |
|------|------|------|
| `rake post` | `rake post title="Title" subtitle="Sub"` | 创建新文章模板 |
| `rake preview` | `rake preview` | 启动 Jekyll 预览服务器 |

### 4.9 CI/CD 系统 (`.github/`)

采用 **GitHub Actions** 自动部署到 GitHub Pages：

```
push to master
    │
    ▼
┌─────────┐     ┌──────────────┐     ┌──────────────┐
│ Checkout │────▶│ Setup Ruby   │────▶│ Build Jekyll │
│          │     │ + Bundler    │     │ (JEKYLL_ENV  │
│          │     │ + Cache Gems │     │  =production)│
└─────────┘     └──────────────┘     └──────┬───────┘
                                            │
                                    ┌───────▼────────┐
                                    │ Upload Artifact │
                                    └───────┬────────┘
                                            │
                                    ┌───────▼────────┐
                                    │ Deploy to       │
                                    │ GitHub Pages    │
                                    └────────────────┘
```

- **触发条件**: push 到 `master` 分支 或 手动触发
- **Ruby 版本**: 3.1
- **并发控制**: 仅允许一个部署流程运行，不取消进行中的部署

---

## 5. 关键类与函数说明

### 5.1 JavaScript 函数

#### `hux-blog.js`

| 函数/逻辑 | 说明 |
|-----------|------|
| `$(document).ready(function() { $("table").wrap(...) })` | 将所有 `<table>` 包装为响应式容器并添加 Bootstrap table 类 |
| `$(document).ready(function() { $('iframe[src*="youtube.com"]')... })` | 将 YouTube/Vimeo iframe 包装为响应式嵌入 |
| 导航栏滚动显隐逻辑 | 监听 `scroll` 事件，向上滚动时显示导航栏（`.is-visible`），向下滚动时隐藏（移除 `.is-visible`），超过头部高度后固定导航栏（`.is-fixed`） |
| 侧边目录固定逻辑 | 滚动超过 banner 高度 + 41px 时，为 `.side-catalog` 添加 `.fixed` 类 |

#### `nav.html` 内嵌脚本

| 函数 | 说明 |
|------|------|
| `__HuxNav__.close()` | 关闭移动端导航菜单（先移除 `in` 类，400ms 后设置高度为 0） |
| `__HuxNav__.open()` | 打开移动端导航菜单（设置高度为 auto，添加 `in` 类） |
| 全局 click 监听 | 点击导航栏外部区域时自动关闭菜单（兼容 FastClick） |

#### `footer.html` 内嵌脚本

| 函数 | 说明 |
|------|------|
| `async(u, c)` | 异步加载脚本工具函数，创建 `<script>` 标签并插入到文档中 |
| `generateCatalog(selector)` | 根据文章中的 h1-h6 标题生成侧边目录 HTML，支持多语言容器选择 |
| `htmlDecode(input)` | HTML 实体解码（用于搜索结果中的转义字符） |
| `SimpleJekyllSearch({...})` | 初始化全文搜索，配置搜索输入框、结果容器、模板和中间件 |
| 搜索 UI 交互逻辑 | 搜索图标的打开/关闭、body 滚动锁定 |
| `onLanChange(index)` | 多语言切换处理函数 |
| `getLang()` / `setLang(newLang)` | 读取/设置 URL 查询参数中的语言标识 |

#### `snackbar.js`

| 函数 | 说明 |
|------|------|
| `createSnackbar(config)` | 创建 Material Design 风格底部通知条。参数：`message`（消息文本）、`actionText`（操作按钮文本）、`action`（操作回调）、`duration`（显示时长，默认 5000ms）。同一时间只显示一个 Snackbar，新的会替换旧的。 |

#### `archive.js`

| 函数 | 说明 |
|------|------|
| `queryString()` | 解析 URL 查询参数为对象，支持同名参数的数组合并 |
| `setUrlQuery(query)` | 使用 `history.replaceState` 更新 URL 查询参数（不刷新页面） |
| `tagSelect(tag, target)` | 核心筛选逻辑：根据标签显示/隐藏文章和年份分组，更新 URL 参数 |
| `searchButtonsByTag(_tag)` | 根据标签名查找对应的标签按钮元素 |
| `buttonFocus(target)` | 管理标签按钮的焦点状态 |
| `init()` | 初始化年份分组索引 |

### 5.2 Service Worker 核心函数

#### `sw.js`

| 函数 | 说明 |
|------|------|
| `getCacheBustingUrl(req)` | 为请求 URL 添加 `cache-bust` 时间戳查询参数，并强制使用当前协议（解决 HTTP→HTTPS 混合内容问题） |
| `isNavigationReq(req)` | 判断请求是否为 HTML 导航请求（兼容 Chrome < 49 的 `mode: 'navigate'` 不支持问题） |
| `endWithExtension(req)` | 判断请求 URL 是否以文件扩展名结尾（用于区分静态资源请求和目录请求） |
| `shouldRedirect(req)` | 判断是否需要重定向（修复 GitHub Pages 对 `repo?blah` 形式 URL 的 404 问题） |
| `getRedirectUrl(req)` | 生成重定向 URL（在路径末尾添加 `/`） |
| `fetchHelper.fetchThenCache(request)` | 网络优先策略：发起网络请求，成功后克隆响应存入缓存，返回原始响应 |
| `fetchHelper.cacheFirst(url)` | 缓存优先策略：先查缓存，未命中再走 `fetchThenCache` |
| `sendMessageToAllClients(msg)` | 通过 `postMessage` 向所有客户端广播消息 |
| `sendMessageToClientsAsync(msg)` | 延迟 1 秒后广播消息（等待新客户端激活） |
| `revalidateContent(cachedResp, fetchedResp)` | 比较缓存与网络响应的 `Last-Modified` 头，检测内容是否更新 |

#### `sw-registration.js`

| 函数 | 说明 |
|------|------|
| `handleRegistration(registration)` | 处理 SW 注册成功回调，监听 `onupdatefound` 事件，区分首次安装和更新 |

### 5.3 Liquid 模板关键逻辑

#### `intro-header.html` — 三种头部类型

| 类型 | 渲染逻辑 |
|------|---------|
| `post` | 背景图 + 标签列表 + h1 标题 + h2 副标题 + 作者/日期元信息；支持 `header-style: 'text'` 纯文本模式和 `header-mask` 遮罩透明度 |
| `page` | 背景图 + h1 标题 + 副标题描述；支持 `short` 参数（用于归档页的紧凑模式） |
| `keynote` | iframe 全屏嵌入 + 隐藏的 SEO 文本内容 |

#### `featured-tags.html` — 标签排序算法

使用 Liquid 的 `capture` + `split` + `sort` 实现按文章数量排序：

1. 为每个标签计算 `data-sort` 值：`site.posts.size - tag.size`，补零到 4 位
2. 用 `__SEPARATOR__` 分隔符拼接所有标签 HTML
3. 通过 `split` + `sort` 按 `data-sort` 属性字典序排序（文章越少值越大，排序越靠后）

#### `archive.html` — 年份分组逻辑

使用 Liquid 的 `assign` + `date` 过滤器实现按年份分组：

1. 遍历所有文章，按日期降序排列
2. 比较当前文章年份与上一篇是否相同
3. 不同则关闭上一个 `<section>` 并开启新的 `<section>`

---

## 6. 依赖关系

### 6.1 Ruby 依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `jekyll` | ~> 4.0 | 静态站点生成器 |
| `jekyll-paginate` | 最新 | 文章分页功能 |
| `rake` | 最新 | 任务自动化（创建文章等） |
| `webrick` | ~> 1.7 | Jekyll 4.x 开发服务器依赖 |

### 6.2 Node.js 开发依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `grunt` | >= 1.3.0 | 构建任务运行器 |
| `grunt-banner` | ~0.2.3 | 文件头 Banner 注入 |
| `grunt-contrib-less` | ^2.0.0 | Less 编译 |
| `grunt-contrib-uglify` | ^4.0.1 | JS 压缩 |
| `grunt-contrib-watch` | ^1.1.0 | 文件变更监听 |

### 6.3 前端 CDN 依赖

| 依赖 | CDN 地址 | 用途 |
|------|---------|------|
| Font Awesome 4.6.3 | `cdnjs.cloudflare.com` | 图标字体 |
| Anchor.js 1.1.1 | `cdnjs.cloudflare.com` | 标题锚点链接 |
| FastClick 1.0.6 | `cdnjs.cloudflare.com` | 消除移动端 300ms 点击延迟 |
| MathJax 2.7.5 | `cdnjs.cloudflare.com` | 数学公式渲染 |
| Google Analytics | `google-analytics.com` | 网站统计 |
| Google AdSense | `pagead2.googlesyndication.com` | 广告 |
| Disqus | `disqus.com` | 评论系统 |

### 6.4 模块间依赖关系图

```
default.html
├── head.html
│   ├── bootstrap.min.css
│   ├── hux-blog.min.css
│   ├── font-awesome (CDN)
│   └── pwa/manifest.json
├── nav.html
│   └── (内嵌 JS: __HuxNav__)
├── search.html
├── footer.html
│   ├── sns-links.html
│   ├── jquery.min.js
│   ├── bootstrap.min.js
│   ├── hux-blog.min.js
│   ├── simple-jekyll-search.min.js
│   ├── snackbar.js (if service-worker)
│   ├── sw-registration.js (if service-worker)
│   ├── FastClick (CDN)
│   ├── Google Analytics (if ga_track_id)
│   ├── Baidu Analytics (if ba_track_id)
│   ├── jquery.nav.js (if !no-catalog)
│   ├── jquery.tagcloud.js (if Archive page)
│   └── archive.js (if Archive page)
└── content placeholder

post.html (extends default)
├── intro-header.html (type='post')
├── multilingual-sel.html (if multilingual)
├── featured-tags.html (bottom=true)
├── friends.html
├── mathjax_support.html (if mathjax)
└── Anchor.js (if anchorjs)

page.html (extends default)
├── intro-header.html (type='page')
├── featured-tags.html
├── short-about.html (if sidebar)
├── friends.html
└── ads.html (if sidebar)

keynote.html (extends default)
├── intro-header.html (type='keynote')
├── featured-tags.html
└── friends.html
```

---

## 7. 项目运行方式

### 7.1 环境准备

**前置要求**：

- [Ruby](https://www.ruby-lang.org/en/) (推荐 3.1+)
- [Bundler](https://bundler.io/) (`gem install bundler`)
- [Node.js](https://nodejs.org/) (用于 Grunt 前端构建，可选)
- [Git](https://git-scm.com/)

### 7.2 本地开发

**1. 安装 Ruby 依赖**：

```bash
bundle install
```

**2. 启动 Jekyll 开发服务器**：

```bash
bundle exec jekyll serve
# 或
npm start
```

默认访问 `http://localhost:4000`

**3. 启动前端热重载开发（可选）**：

```bash
npm run dev
```

此命令同时启动 Grunt watch（监听 JS/Less 变更）和 Jekyll serve。

**4. 单独运行前端构建**：

```bash
grunt              # 执行 uglify + less + usebanner
grunt watch        # 监听文件变更并自动构建
grunt uglify       # 仅压缩 JS
grunt less         # 仅编译 Less
```

### 7.3 构建与部署

**生产构建**：

```bash
bundle exec jekyll build
```

输出目录：`_site/`

**自动部署**：推送到 `master` 分支后，GitHub Actions 自动构建并部署到 GitHub Pages。

### 7.4 创建新文章

使用 Rake 任务快速创建文章模板：

```bash
rake post title="My New Post" subtitle="A subtitle"
```

将在 `_posts/` 目录下生成如下文件：

```markdown
---
layout: post
title: "My New Post"
subtitle: "A subtitle"
date: 2026-05-10
author: "Hux"
header-img: "img/post-bg-2015.jpg"
tags: []
---
```

也可指定日期：

```bash
rake post title="My Post" date="2026-01-01"
```

---

## 8. 配置参考

所有核心配置集中在 `_config.yml`：

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `title` | `Hux Blog` | 站点标题 |
| `SEOTitle` | `黄玄的博客 \| Hux Blog` | SEO 标题 |
| `header-img` | `img/home-bg.jpg` | 默认头图 |
| `email` | `huxpro@gmail.com` | 联系邮箱 |
| `description` | (中文描述) | 站点描述 |
| `keyword` | (关键词列表) | SEO 关键词 |
| `url` | `https://huangxuan.me` | 站点 URL |
| `baseurl` | `""` | 子路径（部署在子目录时使用） |
| `highlighter` | `rouge` | 代码高亮引擎 |
| `permalink` | `pretty` | 文章 URL 格式 |
| `paginate` | `10` | 首页每页文章数 |
| `anchorjs` | `true` | 是否启用标题锚点 |
| `markdown` | `kramdown` | Markdown 引擎 |
| `kramdown.input` | `GFM` | GitHub Flavored Markdown |
| `disqus_username` | `hux` | Disqus 评论用户名 |
| `netease_comment` | `false` | 是否启用网易云跟帖 |
| `ga_track_id` | `UA-49627206-1` | Google Analytics 跟踪 ID |
| `ga_domain` | `huangxuan.me` | GA 域名 |
| `sidebar` | `true` | 是否启用侧边栏 |
| `sidebar-about-description` | (描述文本) | 侧边栏简介 |
| `sidebar-avatar` | GitHub 头像 URL | 侧边栏头像 |
| `featured-tags` | `true` | 是否启用特色标签 |
| `featured-condition-size` | `1` | 标签显示最小文章数阈值 |
| `chrome-tab-theme-color` | `#000000` | Chrome 标签页主题色 |
| `service-worker` | `true` | 是否启用 Service Worker |
| `page-mathjax` | `false` | 页面级 MathJax 默认开关 |
| `friends` | (友链列表) | 友情链接数据 |

**页面级 Front Matter 配置**：

| 字段 | 说明 |
|------|------|
| `layout` | 布局类型：`post` / `page` / `keynote` / `default` |
| `title` | 页面标题 |
| `subtitle` | 副标题 |
| `description` | 页面描述 |
| `header-img` | 头图路径 |
| `header-mask` | 头图遮罩透明度（0-1） |
| `header-style` | 头部样式：`text`（纯文本模式） |
| `header-bg-css` | 自定义头部 CSS 背景 |
| `header-img-credit` | 头图署名 |
| `header-img-credit-href` | 头图署名链接 |
| `nav-style` | 导航样式：`invert`（深色导航） |
| `multilingual` | 是否启用多语言切换 |
| `mathjax` | 是否启用 MathJax |
| `no-catalog` | 是否禁用侧边目录 |
| `hide-in-nav` | 是否在导航栏中隐藏 |
| `tags` | 文章标签数组 |
| `author` | 文章作者 |
| `iframe` | Keynote iframe URL（仅 keynote 布局） |
| `plchart` | 是否启用图表 iframe |

---

## 9. 架构设计亮点

### 9.1 Service Worker 缓存策略

项目实现了业界最佳实践的 **Stale-While-Revalidate** 策略，在保证加载速度的同时确保内容新鲜度：

- 用户访问时优先返回缓存（快速响应）
- 同时在后台发起网络请求更新缓存
- 内容变化时通过 `postMessage` 通知客户端，Snackbar 提示用户刷新
- 针对 GitHub Pages 的 `Cache-Control: max-age=600` 问题，使用 `cache-bust` 查询参数绕过浏览器缓存

### 9.2 GitHub Pages 404 修复

Service Worker 中巧妙地处理了 GitHub Pages 的一个已知问题：当访问 `repo?blah` 形式的 URL 时，GitHub Pages 会返回 404。SW 通过检测导航请求的 URL 路径，对不以 `/` 或 `.ext` 结尾的路径自动重定向到 `url/`。

### 9.3 Material Design 导航动画

移动端导航栏采用纯 CSS3 实现的 Material Design 动画效果：

- 使用 `scaleX`/`scaleY` 变换替代传统的 `height` 动画（性能更优）
- 使用 `cubic-bezier` 自定义缓动曲线模拟 Material Design 弹性效果
- 列表项使用 `opacity` 延迟过渡实现交错动画

### 9.4 Liquid 模板排序技巧

在 Liquid 模板语言不支持自定义排序的情况下，通过以下技巧实现标签按文章数量排序：

1. 为每个标签生成 `data-sort` 属性（补零的差值字符串）
2. 用特殊分隔符拼接后通过 `split` + `sort` 实现字典序排序

### 9.5 多语言支持

通过 URL 查询参数（`?lang=en`）实现中英双语切换，与目录锚点（`#hash`）兼容：

- 语言状态存储在 URL 查询参数中，不与 hash 冲突
- 切换语言时重新生成侧边目录（因为中英文标题不同）
- 使用 `URLSearchParams` API 进行参数操作

### 9.6 渐进增强设计

多项功能采用渐进增强方式加载：

- MathJax：仅在 `page.mathjax: true` 时加载
- Anchor.js：仅在 `site.anchorjs: true` 时加载
- Service Worker：仅在 `site.service-worker: true` 时注册
- Disqus/网易云跟帖：仅在配置了用户名时加载
- Google/百度统计：仅在配置了跟踪 ID 时加载
- 侧边目录：可通过 `page.no-catalog: true` 禁用
