# 参与贡献

谢谢你愿意让 HTML LAB 更好玩。这里有两类贡献：**给已有项目提改进**，和**放进一个新项目**。

## 仓库原则

1. **单文件成品** —— 每个项目的 HTML / CSS / JS 全部在它自己的 `index.html` 里。不要引入 `package.json`、打包器、`node_modules` 或额外 JS 文件。
2. **零素材依赖** —— 图片用 canvas / SVG 程序生成，声音用 WebAudio 合成。不提交图片 / 音频 / 模型二进制；SVG 封面放项目自己的 `assets/`。
3. **零构建** —— 克隆下来双击 `index.html` 就能跑，这是这个仓库存在的意义。
4. **自带说明** —— 每个项目文件夹里必须有 `README.md`：是什么、怎么玩、怎么改。

## 放一个新项目

```bash
git checkout -b feat/your-project
mkdir your-project
# 放入 your-project/index.html 与 your-project/README.md
```

然后在两处登记：

- 根目录 `index.html` 的 `PROJECTS` 数组：`id`（= 文件夹名）、`title`、`tagline`、`tags`、`size`、`year`、`accent`、`status`、`cover`。
- 根目录 `README.md` 的「项目目录」表格。

文件夹名用小写字母 + 连字符，它同时是线上访问路径：`https://abnb0208.github.io/apex-circuit/<project-id>/`。

需要新封面类型时，在根 `index.html` 的 `coverArt()` 里加一个分支（纯内联 SVG，不引外部图片）；未知类型会回退成强调色渐变。

## 改已有项目

- **APEX CIRCUIT** 请先读 [apex-circuit/CONTRIBUTING.md](apex-circuit/CONTRIBUTING.md)。
- 其他项目：读它自己的 `README.md`，遵守它自己的约定。

## 提 PR 前请自查

- [ ] 浏览器控制台**无报错**（Chrome / Edge / Firefox 任一），手机宽度下无横向滚动。
- [ ] 走通一遍完整流程：打开 → 开始 → 玩 / 用 → 结束 → 再来一次。
- [ ] `node --check` 或浏览器确认无语法错误。
- [ ] 视觉改动请附截图或录屏；改动说明写清「改了什么、为什么」。
- [ ] 新项目已登记到 `PROJECTS` 与 README 表格，并同步更新根 `README.md` 的徽章数字。
- [ ] 提交信息建议：`feat: …` / `fix: …` / `docs: …` / `style: …` / `perf: …` / `chore: …`。

## 报告问题

用仓库的 Issue 模板（Bug report / Feature request）。请附上：浏览器与版本、操作系统、复现步骤、控制台报错截图。

## 行为准则

保持友善。针对代码，不针对人。
