<p align="center">
  <a href="../README.md">← HTML LAB · 项目目录</a> · <a href="../index.html">在线画廊</a>
</p>

<p align="center">
  <img src="assets/banner.svg" alt="APEX CIRCUIT — a single-file Three.js racing game" width="100%">
</p>

<p align="center">
  <a href="../LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-ff5a1f.svg"></a>
  <img alt="three.js r160" src="https://img.shields.io/badge/three.js-r160-18c8ff.svg">
  <img alt="single file" src="https://img.shields.io/badge/single%20file-index.html-7dffb0.svg">
  <img alt="no build step" src="https://img.shields.io/badge/build-none-9aa4b2.svg">
  <img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-b06cff.svg">
</p>

<p align="center">
  <b>APEX CIRCUIT · 黄昏赛道</b> —— 一个 <b>单文件</b> 的 3D 赛车游戏，用 Three.js 写成。<br>
  程序生成的黄昏赛道 · 漂移物理 · 氮气加速 · 5 个 AI 对手 · 后期处理 · 合成引擎声。
</p>

<p align="center">
  <a href="#-立即开跑"><b>立即开跑</b></a> ·
  <a href="docs/ARCHITECTURE.md"><b>架构</b></a> ·
  <a href="docs/PHYSICS.md"><b>物理</b></a> ·
  <a href="docs/CUSTOMIZE.md"><b>自定义</b></a> ·
  <a href="CONTRIBUTING.md"><b>参与贡献</b></a>
</p>

---

## 为什么值得一看

| | |
|---|---|
| 🏁 **零构建** | 整个游戏就是一个 `index.html`（约 83 KB），双击浏览器打开就能跑。Three.js 通过 importmap 从 CDN 加载，没有 `npm install`，没有打包器。 |
| 🌇 **程序生成的黄昏赛道** | 30 个控制点的闭合样条曲线 → 900 段采样 → 约 1.9 km 的起伏赛道，带路肩、护墙、草地、520 棵实例化树、远山、维修区、灯杆与龙门架。 |
| 🏎️ **开起来像街机** | 侧滑 / 手刹漂移、出界减速、护墙与车车碰撞、氮气加速、3 种镜头，配合胎痕、烟尘、速度线径向模糊。 |
| 🤖 **5 个有性格的 AI** | 各自的车道偏好、技术系数、按弯道曲率提前刹车、互相避让、轻度的「橡皮筋」机制让比赛保持紧张。 |
| ✨ **电影感画面** | 自定义天空着色器与太阳光晕、PCF 软阴影、ACES 色调映射、UnrealBloom 泛光 + 自定义合成着色器（径向模糊 / 晕影 / 撞击色调）。 |
| 🔊 **无素材依赖** | 引擎声、胎噪、风噪、碰撞、氮气、倒计时提示音全部用 WebAudio 实时合成，没有任何音频文件。 |
| 📱 **全端可玩** | 桌面键盘、手机触屏按钮（左下转向 / 右下油门刹车）、自适应分辨率在低端设备上自动降档保持帧率。 |
| 🏆 **本地纪录** | 最佳单圈、完赛场次与胜场保存在 `localStorage`，刷新后菜单会显示你的赛道纪录。 |

---

## 🚦 立即开跑

**方式 A —— 直接打开**

```bash
git clone https://github.com/abnb0208/apex-circuit.git
cd apex-circuit/apex-circuit
open index.html          # macOS；Windows 用 start，Linux 用 xdg-open
```

**方式 B —— 本地服务器（推荐）**

```bash
npx serve .              # 或：python3 -m http.server 8080
# 然后访问 http://localhost:8080/apex-circuit/
```

然后访问 <http://localhost:3000>（或 8080）。

> 需要联网：Three.js（unpkg CDN）和 Orbitron / Rajdhani 字体（Google Fonts）通过网络加载；断网时游戏仍可运行，只是字体回退到系统字体。

**方式 C —— GitHub Pages**

仓库根目录的 `.github/workflows/pages.yml` 会在每次推送 `main` 后自动部署整个 HTML LAB（画廊 + 所有项目）。本项目的线上地址：

<https://abnb0208.github.io/apex-circuit/apex-circuit/>

---

## 🎮 操作

| 按键 | 作用 |
|---|---|
| `W` / `↑` | 油门 |
| `S` / `↓` | 刹车 / 倒车 |
| `A` `D` / `←` `→` | 转向 |
| `Space` | 手刹（漂移） |
| `Shift` / `B` | 氮气加速（消耗氮气条） |
| `C` | 切换镜头（追尾 / 远景 / 车头） |
| `R` | 回到赛道 |
| `P` / `Esc` | 暂停 |
| `M` | 静音 |
| `Enter` / `Space` | 菜单开始 / 结算再来一局 |

手机端：左下角 ◀ ▶ 转向，右下角 GAS / BRK 油门与刹车，氮气按钮在屏幕上。

---

## 🧭 文档

| 文档 | 你会看到什么 |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | 单文件里的各个模块如何协作：渲染器 / 场景、赛道生成、粒子、车辆、物理、AI、镜头、后期、HUD、音频、流程、主循环。 |
| [docs/PHYSICS.md](docs/PHYSICS.md) | 常数表、纵向与侧向速度分解、抓地力与漂移模型、护墙碰撞、圈数与进度判定、AI 决策流程。 |
| [docs/CUSTOMIZE.md](docs/CUSTOMIZE.md) | 怎么改赛道控制点、车辆参数、车手名单、配色、圈数，甚至做一个新赛道。 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 本地开发方式、提 PR 的约定、代码风格（单文件、无依赖、模块间用注释块分隔）。仓库级贡献指南见 [../CONTRIBUTING.md](../CONTRIBUTING.md)。 |
| [CHANGELOG.md](CHANGELOG.md) | 版本记录（当前 v1.0.0）。 |

---

## 🗺️ 架构一瞥

```
index.html
├── <style>            HUD / 菜单 / 结算的玻璃拟态界面（Orbitron + Rajdhani）
├── <script importmap> three@0.160.0 + addons（EffectComposer、UnrealBloom、OutputPass…）
└── <script module>
    ├── CONFIG          CFG：采样数、路宽、圈数、车辆数
    ├── RENDERER/SCENE  WebGLRenderer（ACES、软阴影）、雾、相机
    ├── TRACK           CTRL 控制点 → CatmullRomCurve3 → 900 个采样（位置 / 切线 / 右侧向量 / 曲率）
    ├── POST            RenderPass → UnrealBloomPass → SpeedShader → OutputPass
    ├── PARTICLES       烟尘 / 尾气（InstancedMesh）
    ├── CAR             程序化车模（车身、尾翼、灯、氮气火焰）
    ├── GAME STATE      cars / player / state（menu → countdown → race → finished）
    ├── INPUT           键盘 + 触屏 → 统一的 input 对象
    ├── AUDIO           WebAudio 合成引擎
    ├── PHYSICS         stepCar()：速度分解、抓地、漂移、碰撞；aiInput()、resolveCollisions()
    ├── VISUAL SYNC     车身姿态（roll / pitch）、车轮、胎痕、烟尘
    ├── CAMERA          三种镜头 + 平滑跟随
    ├── HUD             名次、圈数、圈速、速度表、迷你地图、氮气条、纪录
    ├── FLOW            开始 / 暂停 / 完赛 / 结算 / 再来一局
    └── MAIN LOOP       requestAnimationFrame + 固定子步长 + 自适应像素比
```

调试钩子（控制台可用）：

```js
__game.state                       // 'menu' | 'countdown' | 'race' | 'finished'
__game.player.vF                   // 当前前向速度 (m/s)
__game.setTimeScale(3)             // 加速演示
__game.startRace()                 // 直接开始
```

---

## 🛠️ 想改点什么？

最快上手的三处（详见 [docs/CUSTOMIZE.md](docs/CUSTOMIZE.md)）：

- **赛道形状** → 改 `CTRL` 数组（每项 `[x, 高度, z]`，闭合 Catmull-Rom 曲线）。
- **圈数 / 路宽 / 车辆数** → 改 `CFG`：`LAPS`、`HW`、`CARS`。
- **车辆与车手** → 改 `DRIVERS`：名字、车身色、强调色、极速、加速度、侧向抓地、车道偏好、AI 技术系数。

---

## 🤝 参与贡献

欢迎 Issue 与 PR！请先读 [CONTRIBUTING.md](CONTRIBUTING.md) 与仓库级 [../CONTRIBUTING.md](../CONTRIBUTING.md)。这个项目的原则很简单：**保持单文件、零依赖、零构建**。

## 📄 许可证

[MIT](../LICENSE) © 2026 WalleyX / abnb0208

## 🙏 致谢

- [Three.js](https://threejs.org/) —— 渲染与后期处理
- [Orbitron](https://fonts.google.com/specimen/Orbitron) & [Rajdhani](https://fonts.google.com/specimen/Rajdhani) —— 界面字体
- 所有开着它跑完一圈、然后回来提 PR 的人
