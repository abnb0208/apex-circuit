<h1 align="center">HTML LAB</h1>

<p align="center">
  每个项目一个文件夹，一份 <code>index.html</code>。<br>
  游戏、交互原型与设计实验 —— 没有 npm install，没有打包器，打开就是成品。
</p>

<p align="center">
  <a href="https://abnb0208.github.io/apex-circuit/"><img alt="Live gallery" src="https://img.shields.io/badge/gallery-live-ff5a1f.svg"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-18c8ff.svg"></a>
  <img alt="projects" src="https://img.shields.io/badge/projects-1-7dffb0.svg">
  <img alt="build" src="https://img.shields.io/badge/build-none-9aa4b2.svg">
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-b06cff.svg"></a>
</p>

<p align="center">
  <b><a href="https://abnb0208.github.io/apex-circuit/">→ 在线画廊</a></b> ·
  <b><a href="#项目目录">项目目录</a></b> ·
  <b><a href="#如何新增一个项目">如何新增</a></b>
</p>

---

## 这是什么

一个**持续更新的单文件 HTML 作品集**。每个作品独占一个文件夹，自带 `index.html` 与介绍自己的 `README.md`，根目录的 [`index.html`](index.html) 是线上画廊：自动读取项目清单，生成卡片、搜索与标签筛选。

线上地址（GitHub Pages）：**<https://abnb0208.github.io/apex-circuit/>**

## 项目目录

| # | 项目 | 是什么 | 标签 | 体积 | 入口 |
|---|---|---|---|---|---|
| 01 | **APEX CIRCUIT** | 黄昏赛道 3D 赛车游戏：6 车 AI 对战、漂移物理、氮气加速、动态镜头、合成引擎声 | `游戏` `Three.js` `WebGL` | 83 KB | [apex-circuit/](apex-circuit/) · [在线玩](https://abnb0208.github.io/apex-circuit/apex-circuit/) |

> 新增项目后，请同步更新这张表和画廊页顶部 `PROJECTS` 列表（见下方说明）。

## 仓库结构

```
.
├── index.html                  # 线上画廊：卡片 / 搜索 / 标签筛选（GitHub Pages 根）
├── README.md                   # 你正在看的这份
├── CONTRIBUTING.md             # 贡献指南
├── LICENSE                     # MIT
├── .github/workflows/pages.yml # 推送 main 自动部署 GitHub Pages
└── apex-circuit/               # 项目 01
    ├── index.html              # 成品：单文件游戏，打开即玩
    ├── README.md               # 项目说明
    ├── CHANGELOG.md            # 版本记录
    ├── CONTRIBUTING.md         # 该项目的开发约定
    ├── docs/                   # ARCHITECTURE / PHYSICS / CUSTOMIZE
    └── assets/                 # 封面、图标（SVG）
```

## 如何新增一个项目

1. 新建文件夹 `<project-id>/`（小写 + 连字符，就是未来的访问路径），放入 `index.html` 和 `README.md`。
2. 在根目录 `index.html` 的 `PROJECTS` 数组里加一条记录：

```js
{
  id: "apex-circuit",              // 文件夹名
  title: "APEX CIRCUIT",
  tagline: "一句话说清它是什么、为什么酷。",
  tags: ["游戏", "Three.js"],      // 同时会变成筛选标签
  size: "83 KB",
  year: "2026",
  accent: "#ff5a1f",               // 卡片强调色
  status: "可玩",
  cover: "circuit"                 // 封面插画；未知类型时回退为渐变
}
```

3. 更新上面那张项目目录表，推送 `main` —— GitHub Pages 自动部署，新项目出现在 `<pages-url>/<project-id>/`。

## 约定（每个项目都要遵守）

- **单文件成品**：所有 HTML / CSS / JS 都在项目自己的 `index.html` 里；不提交 `node_modules`、打包产物或二进制素材（图片 / 音频 / 模型）。
- **零构建**：克隆下来双击 `index.html` 就能跑；第三方库用 `<script type="importmap">` 从 CDN 引入。
- **自带说明**：`README.md` 写清：是什么、怎么玩 / 怎么用、截图（可选）、怎么改。
- **中文为主**，代码标识符与注释用英文。
- 封面、图标用 SVG 放在项目自己的 `assets/` 里；画廊页的封面是内联 SVG，不依赖外部图片。

详细流程与 PR 自查清单见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可证

[MIT](LICENSE) © 2026 WalleyX / abnb0208
