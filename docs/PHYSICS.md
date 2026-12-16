# 物理 · Physics

全部车辆物理都在 `stepCar(c, input, dt)` 里，约 140 行，纯 2D（XZ 平面）街机模型，高度 `c.y` 只跟随赛道采样点的 `y` 做阻尼插值。

## 状态量

| 字段 | 含义 |
|---|---|
| `x, z, y` | 世界坐标 |
| `heading` | 朝向角（弧度），前向向量 `forward(h) = (sin h, cos h)` |
| `vx, vz` | 世界速度 |
| `vF, vL` | 车身坐标系下的前向 / 侧向速度 |
| `steer` | 当前转向量（对输入做阻尼，`k = 9`） |
| `idx, lat` | 最近的赛道采样点索引与带符号横向偏移 |
| `laps, progress` | 已过线圈数、`laps + idx/N` 的连续进度 |
| `boost, boostOn` | 氮气 0–100 与是否正在喷射 |
| `offTrack, drifting, wrongWay` | 派生标志 |

## 每帧步骤

```
1. steer ← damp(steer, input.steer, 9, dt)
2. 氮气：消耗 30/s，松开后回充 8/s，上限 100；喷射时 maxSpeed ×1.24、accel ×1.85
3. 把世界速度投影到车身坐标 → vF, vL
4. 纵向：
     throttle → accel × (1 − t²·0.88) 加速（t = vF/maxV，越接近极速越弱）
     brake    → vF > 0.6 时 −50；否则倒车 −14（倒车极速 −22 m/s）
     handbrake→ −26
     无输入   → 滚动阻力 3.2 m/s²（出界 9）
     风阻     → −vF·|vF|·0.00042（出界 ×2.4）
     超速     → 向 maxV 阻尼（k = 2.5）
5. 侧向：vL ← vL · e^(−grip·dt)
6. 偏航：heading += steer × 2.35 × clamp(|vF|/7, 0, 1) × (1 − 0.44·speedK) × sign(vF) × dt
         手刹 ×1.38，出界 ×0.78
7. 用「旧朝向」把 vF / vL 合成为世界速度，再用「新朝向」推进位置 → 朝向领先于速度，自然产生侧滑
8. 赛道约束：nearestSamples → 护墙 / 出界 / 高度
9. 圈数与进度、极速统计、漂移 / 逆行标志
```

## 关键常数

| 名称 | 值 | 说明 |
|---|---|---|
| `HW` | 7.5 m | 赛道半宽（沥青边缘） |
| `CURB` | 1.1 m | 路肩宽度 |
| `WALL` | 5.0 m | 路肩外的缓冲区 |
| 护墙位置 | `HW + WALL − 1.05` = 11.45 m | `|lat|` 超过即被推回 |
| 出界阈值 | `HW + CURB + 0.25` = 8.85 m | 超过即 `offTrack` |
| 出界惩罚 | maxSpeed ×0.62、accel ×0.5、grip 3.0、风阻 ×2.4 | |
| 正常抓地 `grip` | 7.4 | 侧向速度指数衰减 |
| 手刹抓地 | 1.35 | 漂移 |
| 非比赛抓地 | 20 | 倒计时 / 菜单里车被「钉住」 |
| 最大转向角速度 | 2.35 rad/s | 低速 / 高速按上式计算 |
| 手刹转向加成 | ×1.38 | |
| 风阻系数 | 0.00042 | |
| 倒车极速 | −22 m/s | |
| 氮气 | 上限 100，耗 30/s，回 8/s | 极速 ×1.24、加速 ×1.85 |
| 碰撞半径 | 2.5 m | 车与车 |
| 护墙能量损失 | ×0.86 | 并清除朝墙的横向速度 |

> 极速参照：玩家 `maxSpeed = 87 m/s ≈ 313 km/h`，氮气下约 388 km/h（实际受风阻与弯道影响会低一些）。

## 护墙碰撞

`|lat| > HW + WALL − 1.05` 时：

1. 沿赛道右侧向量把车推回到边界上；
2. 若速度仍有朝墙分量，则消掉该分量，整体速度 ×0.86；
3. 记录 `impact`（0–1，`|vl|/18`），玩家碰撞时喷火花并触发后期红色色调；
4. 重新用新朝向计算 `vF / vL`。

## 车车碰撞

两两检查，距离 < 2.5 m 时：

- 各推开一半重叠量（`(R − d)/2`）；
- 沿法线交换 `0.6 × rel` 的速度分量；
- 涉及玩家时给 `player.impact` 至少 0.25。

## 圈数与进度

赛道是闭合环，用 `idx / N` 作为位置 `p`：

- `prevP > 0.72 && p < 0.28` → 过线，`laps++`。
  - 第 1 次过线只记录 `lapStart`（发车格在线后）；
  - 之后每次过线计算 `lapTime = raceTime − lapStart`，更新 `bestLap`（忽略 < 5 s 的异常值），玩家弹出圈速；
  - `laps > LAPS` → `finished = true`，玩家触发 `onPlayerFinish()`。
- `prevP < 0.28 && p > 0.72` → 倒车过线，`laps--`，防止倒车刷圈。

`progress = laps + p` 用于实时名次与 AI 橡皮筋。

## 复位 `resetCar(c)`

把车放回最近的赛道中心线、朝向对齐赛道切线，速度清零。`R` 键（仅玩家）与 AI 卡住 2 秒时调用。

## AI 决策 `aiInput(c, dt)`

```
look    = 9 + speed × 0.42          // 预瞄距离（米）
ahead   = round(look / DS)
target  = S[(idx + ahead) % N]

lane    = c.lane + 弯道内切偏移（按目标点曲率符号 ±1.6）
avoid   ：前方 9.5 m 内有车时，向另一侧偏移 ±2.4 m
lane    = clamp(lane, −HW+1.6, HW−1.6)

desired = atan2(目标点 + 右侧向量·lane − 自身位置)
steer   = clamp(angDiff(desired, heading) × 2.4, −1, 1)

目标速度：向前扫 80 m 的采样点，按 vmax = sqrt(aLat / |k|) 与制动距离
          allowed = sqrt(vmax² + 2·30·d) 取最小值；
          再乘 (0.94 + 0.06·skill)，出界时 ×0.7

throttle / brake：speed < targetV 油门，speed > targetV × 1.06 刹车

橡皮筋：aiGrip = clamp(1 + (player.progress − c.progress) × 0.10, 0.9, 1.12)
        （玩家完赛后停止修正）→ 乘进 aLat

卡住恢复：speed < 1.5 持续 2 s → resetCar

直线氮气：skill > 0.9 且氮气 > 55 且前方曲率 < 0.0018 且 speed > 40
```

每个 AI 的 `maxSpeed / accel / aLat / lane / skill` 定义在 `DRIVERS` 里，见 [CUSTOMIZE.md](CUSTOMIZE.md)。

## 发车与完赛

- 发车格在起跑线后 `N − 9 − 4·slot` 处，左右交错 ±2.3 m；玩家从第 3 位发车（`GRID_ORDER = [1, 2, 0, 3, 4, 5]`，0 号玩家在下标 2）。
- 倒计时 4.2 s，每 0.75 s 亮一盏灯，五灯全亮后切到 `race` 并显示 GO!。
- 玩家完赛后 `onPlayerFinish()`：冻结圈速计时，结算名次按 `finishTime` 排序（未完赛的按 `progress` 排在后面），并更新本地纪录。
