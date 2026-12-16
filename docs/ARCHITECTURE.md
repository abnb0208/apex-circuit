# 架构 · Architecture

APEX CIRCUIT 的整个游戏就是一个 `index.html`：一份 CSS、一个 importmap、一个 ES Module 脚本。
脚本内部用 `/* ==== 模块名 ==== */` 注释块分节（见下表），彼此通过顶层的 `const` / `function` 共享作用域。

```
index.html
├── <head>            meta / OG / 内联 SVG favicon / Orbitron + Rajdhani 字体
├── <style>           HUD、菜单、暂停、结算、触屏按钮（玻璃拟态）
├── <body>            画布容器 #app + 各层 UI（#hud #lights #menu #pause #results #touch）
├── <script type="importmap">
│     three → https://unpkg.com/three@0.160.0/build/three.module.js
│     three/addons/ → https://unpkg.com/three@0.160.0/examples/jsm/
└── <script type="module">   ← 全部游戏逻辑
```

---

## 模块顺序

| # | 模块 | 主要标识符 | 职责 |
|---|---|---|---|
| 1 | **CONFIG** | `CFG` | 全局参数：`N` 采样数 900、`HW` 半路宽 7.5、`WALL` 护墙缓冲 5.0、`CURB` 路肩 1.1、`LAPS` 3、`CARS` 6、`GROUND_Y`。以及 `clamp / lerp / damp / angDiff / $` 工具函数。 |
| 2 | **RENDERER / SCENE** | `renderer` `scene` `camera` `makeCanvas()` | WebGLRenderer（ACES Filmic、曝光 1.28、PCFSoft 阴影）、雾、透视相机；用 canvas 程序生成贴图（沥青、路肩、草地、天空等）；天空穹顶着色器与太阳光晕。 |
| 3 | **TRACK** | `CTRL` `curve` `S` `N` `DS` `buildRibbon()` `buildWall()` `buildSkirt()` `nearestSamples()` | 赛道生成，见下文。 |
| 4 | **POST PROCESSING** | `composer` `bloomPass` `finalPass` | `RenderPass → UnrealBloomPass → 自定义 ShaderPass → OutputPass`。 |
| 5 | **PARTICLES** | `ParticlePool` `smokePool` `dustPool` `sparkPool` | 固定容量的粒子池：轮胎烟尘、出界尘土、碰撞火花。 |
| 6 | **CAR** | `createCarMesh()` | 用盒体 + 几何体拼出车模：车身、座舱、尾翼、四个车轮、发光前后灯 sprite、氮气火焰。 |
| 7 | **GAME STATE** | `DRIVERS` `GRID_ORDER` `cars` `player` `state` `raceTime` | 车手名单、发车顺位、运行时车辆数组，以及状态机 `menu → countdown → race → finished`。 |
| 8 | **INPUT** | `keys` `touch` `playerInput()` `bindTouch()` | 键盘事件 → `keys[e.code]`；触屏按钮 → `touch`；两者合并成统一的 input 对象 `{throttle, brake, steer, handbrake, boost}`。 |
| 9 | **AUDIO** | `audio` | WebAudio 合成：引擎（锯齿波 + 低通，随速度变调）、胎噪、风噪、碰撞、氮气、倒计时与完赛提示音。 |
| 10 | **PHYSICS** | `stepCar()` `aiInput()` `resolveCollisions()` `resetCar()` | 见 [PHYSICS.md](PHYSICS.md)。 |
| 11 | **VISUAL SYNC** | `syncCarMesh()` | 把物理状态写进网格：位置、朝向、roll / pitch、车轮转动、前轮转向、灯光、氮气火焰。 |
| 12 | **EFFECTS** | `emitEffects()` `skidMarks` | 漂移 / 出界时生成烟尘，重刹车与漂移时铺设胎痕（700 个实例化贴花的环形缓冲）。 |
| 13 | **CAMERA** | `updateCamera()` `camMode` | 三种镜头（追尾、远景、车头），带阻尼跟随、FOV 随速度与氮气变化、转向时轻微倾斜。 |
| 14 | **HUD** | `ui` `updateHUD()` `drawMap()` `lapPop()` `fmt()` | 名次、圈数、当前 / 最佳圈速、速度表（SVG 指针 + 数字）、氮气条、迷你地图（Canvas 2D）、圈速弹窗、逆行提示。 |
| 15 | **FLOW** | `startRace()` `resetRace()` `togglePause()` `onPlayerFinish()` `loadRecord()` `saveRecord()` `refreshRecordLine()` | 比赛开始 / 重置 / 暂停 / 完赛结算；`localStorage` 纪录读写。 |
| 16 | **MAIN LOOP** | `frame(now)` | 见下文。 |

---

## 赛道生成

1. `CTRL` 是 30 个 `[x, y, z]` 控制点，闭合的 `THREE.CatmullRomCurve3`（`centripetal`，`tension 0.5`）。
2. 沿曲线按弧长均匀采样 `N = 900` 个点，存进 `S[i]`：
   - `p` 位置、`t` 切线（单位向量）、`r` 右侧向量、`h` 朝向角（`atan2(t.x, t.z)`）、`k` 曲率。
   - `DS = TRACK_LEN / N` 是相邻采样点的间距（米）。
3. 几何体全部沿采样点扫掠生成：
   - `buildRibbon(offA, offB, yOff, …)` —— 赛道表面、路肩、草地、路缘；
   - `buildWall(off, height, …)` —— 两侧护墙；
   - `buildSkirt(offInner, offOuter, yOuter, …)` —— 路堤斜坡。
4. 环境物体：520 棵实例化树（树干 + 树冠两个 `InstancedMesh`）、160 块石头、远山、维修区建筑、灯杆、龙门架、发车线。
5. `nearestSamples(x, z, hint, win = 36)` 在 hint 附近窗口搜索最近采样点，返回 `[idx, 带符号的横向偏移]`；找不到时全量回退。这是每辆车每帧定位赛道位置的唯一入口，**O(win)**。

## 后期处理链

```js
composer = new EffectComposer(renderer);
composer.addPass(new RenderPass(scene, camera));
composer.addPass(bloomPass);            // UnrealBloomPass，泛光
composer.addPass(finalPass);            // 自定义 ShaderPass
composer.addPass(new OutputPass());     // 色调映射 + sRGB 输出
```

`finalPass` 的 uniform：

| uniform | 含义 |
|---|---|
| `tDiffuse` | 上一段的结果 |
| `uBoost` | 氮气强度 0–1 → 径向模糊 + 速度线 |
| `uDamage` | 撞击强度 0–1 → 画面边缘红色色调 |
| `uTime` | 时间，用于细微的噪点 / 抖动 |

## 主循环

```js
function frame(now){
  requestAnimationFrame(frame);
  let dt = (now - last) / 1000; last = now;
  const rawDt = dt;
  if (dt > 0.05) dt = 0.05;          // 卡顿保护
  dt *= timeScale;                   // 调试用时间缩放
  // …自适应像素比：50 帧均值 > 34ms 且像素比 > 0.75 → 降 0.25
  if (!paused) {
    // 状态机：countdown 倒计时 / lights
    // 物理子步：steps = clamp(ceil(dt / 0.022), 1, 8)，sdt = dt / steps
    //   每个子步依次：输入 → stepCar → AI → resolveCollisions → 圈数判定
    // 特效、镜头、HUD、音频、粒子、后期 uniform
  }
  composer.render();
}
```

- **固定子步长**：物理以最多 22 ms 的子步推进，高速与低帧率下都不会穿透护墙。
- **自适应分辨率**：低端设备自动把 `pixelRatio` 从最高 1.75 降到 0.75。
- **后台保护**：`dt` 钳制到 0.05 s，切回标签页不会瞬移。

## UI 分层

| 元素 | 作用 |
|---|---|
| `#hud` | 比赛中的 HUD（`pointer-events:none`） |
| `#lights` / `#goText` | 五盏发车灯与 GO! 动效 |
| `#lapPop` | 圈速弹窗（含最佳圈高亮） |
| `#menu` | 标题、操作提示、赛道纪录行 `#menuRecord`、START RACE |
| `#pause` | 暂停：RESUME / RESTART |
| `#results` | 结算卡：名次、总时间、最佳圈、极速、成绩表、RACE AGAIN |
| `#touch` | 移动端触屏按钮 |
| `.overlay.hidden` | 隐藏时 `visibility:hidden` + 子元素 `pointer-events:none`，避免遮挡点击 |

## 调试接口

```js
window.__game = {
  cars, player, S, CFG,
  get state() / set state(v),
  startRace, keys,
  setTimeScale(v),
};
```

## 本地纪录

- 键：`apex-circuit:record:v1`（`localStorage`）。
- 结构：`{ bestLap: number, races: number, wins: number }`。
- 读取 / 写入都包了 `try/catch`，隐身模式或禁用存储时静默失败。
- 模块末尾调用一次 `refreshRecordLine()`，把纪录渲染到菜单的 `#menuRecord`；完赛时 `onPlayerFinish()` 更新并在结算页副标题追加 `NEW TRACK RECORD`。

## 外部依赖

| 依赖 | 来源 | 用途 |
|---|---|---|
| three@0.160.0 | unpkg（importmap） | 渲染、几何、后期 |
| Orbitron / Rajdhani | Google Fonts | 标题与 HUD 字体（离线回退到系统字体） |

没有其他依赖。没有构建步骤。
