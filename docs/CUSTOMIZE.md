# 自定义 · Customize

所有可调参数都在 `index.html` 的 `<script type="module">` 里。改完保存、刷新浏览器即可，没有构建步骤。

> 建议：改之前先复制一份 `index.html`，或者用 `git checkout -- index.html` 随时还原。

---

## 1. 全局参数 `CFG`

```js
const CFG = {
  N: 900, HW: 7.5, WALL: 5.0, CURB: 1.1,
  LAPS: 3, CARS: 6,
  GROUND_Y: -1.6,
};
```

| 键 | 含义 | 调整建议 |
|---|---|---|
| `N` | 赛道采样点数 | 越大弯道越顺滑，代价是内存与 `nearestSamples` 搜索成本。600–1200 之间比较合适。 |
| `HW` | 赛道半宽（米） | 想更紧张就调到 6，想更宽松就 9。 |
| `WALL` | 路肩外的缓冲区宽度（米） | 护墙位置 = `HW + WALL − 1.05`。 |
| `CURB` | 路肩宽度（米） | |
| `LAPS` | 比赛圈数 | 只改这一处即可，结算页副标题也读它。 |
| `CARS` | 车辆数 | 必须等于 `DRIVERS` 的长度（实际按 `DRIVERS` 生成车辆，见下文）。 |
| `GROUND_Y` | 草地基准高度 | 影响远景与地形。 |

> ⚠️ `CARS` 目前不参与车辆生成（车辆由 `DRIVERS` 决定）。想增减车辆请直接改 `DRIVERS`。

---

## 2. 改赛道：`CTRL` 控制点

```js
const CTRL = [
  [-170, 0.0, -230], [-170, 0.0, -60], ...
];
```

- 每一项是 `[x, y, z]`：`x / z` 是平面坐标（米），`y` 是高度（米，0–2.4 目前是缓坡）。
- 数组是**闭合**的：最后一个点会自动接回第一个点，不需要重复首点。
- 曲线用 `THREE.CatmullRomCurve3(points, true, 'centripetal', 0.5)` 生成，点越密弯越紧。
- 起跑 / 过线位置固定在 `idx = 0`（第一个控制点附近）。想让发车直道更长，把前两个点拉直。

**几条经验**

- 相邻控制点距离控制在 60–150 m，太近会出现折角。
- 赛道上叠加的护墙、路肩、草地都是沿曲线扫掠的，改完 `CTRL` 其它东西会自动跟上。
- 长度会变，圈速纪录（`localStorage`）也会随之失效——用控制台 `localStorage.removeItem('apex-circuit:record:v1')` 清掉。

改完可以打开控制台看看：

```js
__game.S.length          // 900
__game.S[0].p            // 起跑线位置
```

### 换个风格：改赛道配色

赛道贴图是 canvas 程序生成的。搜 `makeCanvas(` 找到沥青（`asphaltTex`）、路肩、草地对应的绘制函数，改里面的 `fillStyle` 颜色即可（例如路肩红白换黄黑）。

---

## 3. 改车辆与车手：`DRIVERS`

```js
const DRIVERS = [
  { name:'YOU',    color:0xff5a1f, accent:0xffb347, maxSpeed:87, accel:31.0, aLat:26.5, lane: 0.0,  player:true },
  { name:'VORTEX', color:0x18c8ff, accent:0x9be8ff, maxSpeed:86, accel:30.2, aLat:25.0, lane:-2.0,  skill:1.00 },
  ...
];
```

| 字段 | 含义 |
|---|---|
| `name` | 显示在结算表与 HUD 上的名字 |
| `color` / `accent` | 车身色 / 强调色（尾翼、条纹） |
| `maxSpeed` | 极速，m/s（87 ≈ 313 km/h） |
| `accel` | 加速度，m/s² |
| `aLat` | 侧向抓地预算，决定 AI 过弯速度上限（`v = sqrt(aLat / 曲率)`） |
| `lane` | AI 的偏好车道偏移（米，右正左负） |
| `skill` | 0–1，影响目标速度（`0.94 + 0.06·skill`）、是否会用氮气（> 0.9） |
| `player: true` | 标记玩家车（`cars[0]` 即玩家） |

**加一辆车**：往 `DRIVERS` 里追加一项即可（`GRID_ORDER` 里没出现的车会自动排到发车格，或者同步更新 `GRID_ORDER`）。

**改玩家手感**：直接改第一项的 `maxSpeed` / `accel`。

---

## 4. 改物理手感

在 `stepCar()` 里（搜 `function stepCar`）：

| 想改什么 | 搜什么 |
|---|---|
| 转向灵敏度 | `2.35`（最大偏航角速度）、`1 - 0.44*speedK`（高速转向衰减） |
| 高速稳定性 | `-0.44`，绝对值越大高速越难转 |
| 手刹漂移 | `grip = 1.35`、`yaw *= 1.38` |
| 正常抓地 | `let grip = 7.4` |
| 刹车力度 | `acc -= input.brake * 50` |
| 氮气 | `canBoost` 附近的 `1.24`（极速倍率）与 `1.85`（加速倍率）、`30*dt`（消耗）、`8*dt`（回充） |
| 风阻 | `0.00042` |

更完整的公式见 [PHYSICS.md](PHYSICS.md)。

---

## 5. 改镜头

`updateCamera()` 里 `camMode` 有 3 个分支：

| `camMode` | 镜头 |
|---|---|
| 0 | 追尾（默认，位置随速度后拉） |
| 1 | 远景 / 高位 |
| 2 | 车头 / 保险杠视角 |

每个分支里的 `offX / offY / offZ` 偏移量就是镜头距离与高度。FOV 在函数末尾：

```js
camFov = damp(camFov, 60 + speedK*11 + boostAmt*8 + (camMode===1?6:0), 4, dt);
```

把 `60` 改大 → 视野更广、速度感更强；`11` / `8` 控制速度与氮气带来的 FOV 推拉。

---

## 6. 改视觉

| 想改什么 | 搜什么 |
|---|---|
| 后期曝光 | `renderer.toneMappingExposure = 1.28` |
| 泛光强度 | `new UnrealBloomPass(res, 0.55, 0.55, 0.86)` 的第 2/3/4 个参数（strength / radius / threshold） |
| 氮气径向模糊 | 自定义着色器里的 `uBoost * 0.05` |
| 撞击红色 | `uDamage * 0.03` 与 `vec3(0.20, 0.42, 0.95)`（这里是蓝色调） |
| 雾的颜色 / 距离 | `new THREE.Fog(0xe39a74, 160, 1200)` |
| 天空颜色 | `skyMat` 的 uniforms：`uTop`（天顶）、`uMid`（中段）、`uHorizon`（地平线）、`uSun`（太阳）；方向在 `SUN_DIR` |
| 树的密度 | `const COUNT = 520;` |
| 胎痕数量 | `skidMarks` 里的 `COUNT` 与池大小 |
| 粒子数量 | `smokePool / dustPool / sparkPool` 三处 `new ParticlePool(...)` 的第一个参数 |
| 自适应分辨率下限 | 搜 `pixelRatio > 0.75`（两处） |

---

## 7. 改界面文案与标题

- 页面标题：`<title>`、`og:title`。
- 菜单大标题：`#menu` 里的 `<h1>APEX<br><em>CIRCUIT</em></h1>`。
- 副标题：`<div class="sub">Dusk Grand Prix · 3 Laps · 6 Cars</div>`。
- 结算副标题：`onPlayerFinish()` 里的 `'APEX CIRCUIT · 3 LAPS'` 字符串（如需随圈数变化，可改成 `` `APEX CIRCUIT · ${CFG.LAPS} LAPS` ``）。
- 主题色：`<style>` 顶部的 `--accent`（橙 `#ff5a1f`）与 `--accent2`（青 `#18c8ff`）。

---

## 8. 部署到 GitHub Pages

1. 把改动推到 `main`。
2. 仓库 **Settings → Pages → Build and deployment → Source** 选 **GitHub Actions**。
3. `.github/workflows/pages.yml` 会自动把根目录作为静态站点发布。

也可以直接打开 `index.html`，或用任意静态服务器（`npx serve`、`python3 -m http.server`）。

---

## 9. 一个 30 秒的新赛道配方

1. 把 `CTRL` 全部替换成 8–12 个点，例如一个「8 字形」：

```js
const CTRL = [
  [-160, 0, -160], [0, 0.5, -190], [160, 1.0, -150], [190, 1.5, 0],
  [120, 1.0, 150], [0, 0.5, 90], [-120, 1.0, 150], [-190, 1.5, 0],
];
```

2. 刷新。曲线会自动闭合、扫出路面与护墙。
3. 如果太窄/太宽，调 `CFG.HW`。
4. 进游戏跑两圈，看 AI 是否会在某个弯冲出赛道——是的话把那个弯的控制点拉宽一点。
