# dsh-fei-pomodoro
# dsh-fei-pomodoro 1.0.0

常驻在 DeepSeek Harness Web GUI 右下角的番茄钟插件。

- 专注 / 短休息 / 长休息三种阶段，默认 25 / 5 / 15 分钟，可在面板 ⚙ 里改
- 每完成 4 个番茄自动进入长休息，显示今日番茄数
- 到点弹出提醒，正文可自定义（默认「FEI休息一下」）
- 提醒音为和弦钟声：两声 C 大三和弦 + 落在 C4/C5/G5/C6/E6 的完整和弦上，带非谐泛音与左右声场
- 设置里的「保存 / 恢复默认」有 ✓ 提示与按钮回弹反馈
- 数据保存在本机浏览器，与账号无关

## 安装

前置：DSH 的插件安装器需要 pnpm（Desktop 版内置；npm/CLI 版可先 `npm i -g pnpm`）。

1. 打开 设置 → 插件 → 添加插件；
2. 粘贴本 Release 资源地址（即本页下面那个 `.tgz` 文件的链接）：

   ```
   https://github.com/BeeBeeEdwin/dsh-fei-pomodoro/releases/download/v1.0.0/dsh-fei-pomodoro-1.0.0.tgz
   ```

   或命令行：

   ```powershell
   dsh plugin add https://github.com/BeeBeeEdwin/dsh-fei-pomodoro/releases/download/v1.0.0/dsh-fei-pomodoro-1.0.0.tgz
   ```

3. 刷新页面，右下角出现 🍅 胶囊即安装成功。

> 注意：请使用本 Release 上传的 `.tgz` 资源，不要使用 GitHub 自动生成的 “Source code (tar.gz)”——后者不是 npm 包结构，pnpm 无法安装。

## 校验

```
SHA256 c3cccf29bbe77df3efb88ee6cf1081b77419c7248d92739eda9c16aa529b7439
```

## 卸载

设置 → 插件 里关闭或卸载「番茄钟」。
