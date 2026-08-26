# 左右空间（gallery.bio-spring.top）

左左和右右（双胞胎）的成长档案馆：**画作画廊 + 作文集**。
静态 Hugo 站，基于 [bep/gallerydeluxe](https://github.com/bep/gallerydeluxe) 模块（不是主题，是独立工程），外加自建的 essays 区块。

## 架构

- **画廊（首页）**：`content/images/` 是 headless bundle，直接放照片即入展。Gallery Deluxe JS 用 transform 从 body 顶点绝对布局（所以页头用 `border-top` 把画压下去，padding 无效）。
- **作文集（`/essays/`）**：每篇一个 page bundle `content/essays/<date>-<标题>/index.md`（+ 可选原稿照片）。模板在 `layouts/essays/`。
- **统一页头**：`layouts/partials/site-header.html`（画廊页"作文集 →"，作文页"画廊 →"）。
- **品牌**：logo 为 PNG（`assets/images/zuoyou-logo.png`，原图 `logo-src.png`），favicon 为 `static/favicon.png`（从 logo 图标部分裁出）。

## 作文 front matter 约定（模板依赖，勿改名）

```yaml
title: "呀！理发！"        # 必填
slug: "ya-li-fa"          # 必填，小写字母/数字/连字符，URL = /essays/<slug>/，保持纯英文
date: 2025-07-26          # 必填
author: "左左"            # 左左 / 右右
comment: "一句话背景"
photos:                   # 可选，手写原稿，文件须在同 bundle 目录
  - "yuan-gao-1.jpg"
```

- 正文段落自动首行缩进 2em；诗歌用 `{{< poem >}} ... {{< /poem >}}` shortcode 包裹（不缩进）。
- 正文为空是合法状态（显示"文字版待誊录"），可先发原稿照片后补文字。
- 文章页底部自动生成"上一篇/下一篇"导航（按日期，Hugo `.Prev`=更早、`.Next`=更晚——与直觉相反，模板已校准）。

## 发布流程

日常发布（照片/作文）遵循 monorepo 技能 **`.claude/skills/create-new-post/`**（含脚手架脚本 `new-essay.py`，自动建 bundle、写 front matter、复制原稿、校验 slug）。

```bash
hugo --gc --minify --cleanDestinationDir   # 推送前必须本地构建通过；不加 clean 会残留已删页面
git push                                   # Netlify 自动构建发布，约 1-2 分钟生效
```

## 部署

- **Netlify**：push 到 GitHub `gaospecial/gallery.bio-spring.top` main 自动构建（`netlify.toml`，`HUGO_VERSION = "0.136.5"`——模板语法须与之兼容，本地 Hugo 大版本升级时同步修改）。
- 不是自有服务器托管（monorepo 文档曾经过时）。
- 线上验证：`curl -s https://gallery.bio-spring.top/essays/ | grep -o "<新标题>"`。

## Gotchas

- 需要 Hugo **extended** + Go（模块依赖 gallerydeluxe）。
- 画廊 300+ 张图冷缓存构建会超 30s：`config.toml` 已设 `timeout = "10m"`，勿删。
- 无 slug 的页面 Hugo 会把 URL 标点剥离（"呀！理发！"→"呀理发"），所以 slug 必填。
- `public/`、`resources/` 已在 .gitignore，只提交源文件。
