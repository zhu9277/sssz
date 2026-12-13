# 猜数字游戏 🎯

一个手机友好的网页版猜数字小游戏：心里想一个 1~100 的数字，看你在 10 次机会内能否猜中。

## 玩法

- 随机生成 1~100 之间的一个数
- 输入你的猜测，会提示「大了 / 小了」
- 猜对即胜；10 次机会用完则公布答案

## 这是单文件静态网页

- 入口：`index.html`（唯一文件，零依赖，无需构建）
- 打开即玩，适合部署到 GitHub Pages 后在微信等直接分享

## 部署到 GitHub Pages（免 Vercel）

1. 新建一个 **Public** 仓库，例：`guess-number`
2. 将本文件夹内容推送到仓库（需含 `index.html`）
3. 仓库 → **Settings → Pages** → `Source` 选 `Deploy from a branch` → 分支 `main`、目录 `/` → **Save**
4. 访问 `https://<你的用户名>.github.io/guess-number/`

> 提示：`index.html` 必须位于仓库根目录；`.nojekyll` 用于避免 Jekyll 处理。