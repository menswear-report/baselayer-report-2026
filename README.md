# 打底 / 压缩 · 二级类目趋势与月度爆款分析（2026）

单文件报告改造成的静态网站版本：纯 HTML + CSS + JS，无构建依赖、无外部 CDN，双击即可打开，也可直接托管到 GitHub Pages。

## 目录结构

```
base-layer-report-2026/
├── index.html          # 站点入口（七章内容 + 导航 + 灯箱）
├── assets/
│   ├── site.css        # 全部样式
│   ├── site.js         # 滚动进度、目录高亮、类目切换、图片放大
│   └── img/            # 64 张商品图 + 1 张微信二维码（wx-qr.jpg）
└── README.md
```

## 本地预览

- 直接双击 `index.html`；
- 或在该目录执行 `python3 -m http.server 8000`，浏览器访问 `http://localhost:8000`。

## 发布到 GitHub Pages（约 3 分钟）

1. 在 GitHub 新建一个仓库，例如 `base-layer-report-2026`（Public）。
2. 把这个文件夹里的**全部内容**（`index.html`、`assets/`）上传到仓库根目录：
   - 网页端：仓库页 → Add file → Upload files → 把 `index.html` 和 `assets` 文件夹一起拖进去 → Commit；
   - 或用命令行：`git init && git add . && git commit -m "init" && git remote add origin <仓库地址> && git push -u origin main`。
3. 仓库 → Settings → Pages → Source 选 `Deploy from a branch`，Branch 选 `main` + `/ (root)` → Save。
4. 等 1–2 分钟，访问 `https://<用户名>.github.io/base-layer-report-2026/`。

> 想用短一点的地址（`https://<用户名>.github.io/`），把仓库名改成 `<用户名>.github.io` 即可。
> 页面里的章节可以直接分享：`.../base-layer-report-2026/#ch05` 会跳到第五章。

## 页面都加了什么

- 顶部吸顶目录（01–07），滚动时自动高亮当前章节；屏幕窄于 1080px 时收进右侧抽屉菜单。
- 顶部细进度条 + 右下角「返回顶部」。
- 章节锚点 `#ch01` – `#ch07`，和原报告的章节一一对应。
- 第五章（48 款月度 TOP1）、第六章（长红爆款）按 套装 / 上衣 / 短裤 / 长裤 做了切换 tab，不用再滚一屏。
- 商品卡点击放大，支持 ← → 翻页、Esc / 点击空白关闭。
- 滚动入场动效、柱状图生长动画；系统开启「减弱动态效果」时自动关闭。
- 支持打印/导出 PDF（自动展开所有 tab、隐藏导航）。

## 想改内容的话

- 文案：直接改 `index.html` 里对应 `<section>` 的文字。
- 配色/字号：改 `assets/site.css` 顶部 `:root` 里的变量（`--accent` 是主橙色，`--paper` 是米色底）。
- 新增章节：复制一个 `<section class="sec" id="ch07">…</section>`，再在 `index.html` 的 `.navlinks`、`.drawer .panel` 和底部 `.fnav` 里各补一条链接。
