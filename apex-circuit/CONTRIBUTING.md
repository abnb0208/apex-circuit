# APEX CIRCUIT · 参与贡献

谢谢你愿意一起把 APEX CIRCUIT 做得更快、更好看。🎉

> 仓库级贡献指南（新增项目、目录结构、PR 流程）见 [../CONTRIBUTING.md](../CONTRIBUTING.md)。本文件只讲这个游戏自己的约定。

## 三条底线

1. **单文件** —— 游戏逻辑全部留在 `index.html` 里。不要引入 `package.json`、打包器、`node_modules` 或额外的 JS 文件。
2. **零素材依赖** —— 贴图用 canvas 程序生成，声音用 WebAudio 合成。不要提交图片 / 音频 / 模型二进制。
3. **零构建** —— 克隆下来双击 `index.html` 就能玩，这是这个项目存在的意义。

## 开始之前

```bash
git clone https://github.com/abnb0208/apex-circuit.git
cd apex-circuit/apex-circuit
git checkout -b feat/your-idea
python3 -m http.server 8080     # 或 npx serve .
# 打开 http://localhost:8080/ 即可
```

打开 <http://localhost:8080>，在浏览器控制台用 `__game` 调试（见 README）。

## 提 PR 前请自查

- [ ] 浏览器控制台**无报错**（Chrome / Edge / Firefox 任一）。
- [ ] 走通一遍完整流程：菜单 → 倒计时 → 比赛 → 完赛 → 结算 → 再来一局。
- [ ] 用 `node --check` 或浏览器确认没有语法错误。
- [ ] 截图或录屏贴在 PR 描述里（如果是视觉改动）。
- [ ] 改动同步到 `CHANGELOG.md` 的 `Unreleased` 段落。
- [ ] 新增的调参放进 `CFG` 或对应的常量区，不要散落在逻辑里。

## 代码约定

- 文件按 `/* ==== 模块名 ==== */` 注释块分节，新代码请放在对应模块里。
- 命名：常量 `UPPER_SNAKE`，函数 `camelCase`，车辆字段与 `cars[]` 现有字段保持同名风格。
- 不要改 `window.__game` 已有的键名（调试与自动化依赖它），可以新增。
- 中文注释与英文注释都欢迎，和所在模块保持一致即可。
- 提交信息建议：`feat: …` / `fix: …` / `docs: …` / `style: …` / `perf: …`。

## 报告问题

用仓库的 Issue 模板（Bug report / Feature request）。如果可能，请附上：

- 浏览器与版本、操作系统、是否使用独立显卡
- 复现步骤
- 控制台报错截图

## 行为准则

保持友善。针对代码，不针对人。
