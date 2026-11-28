# GitHub Pages 设置说明

## 当前状态

由于此仓库是私有的，GitHub Pages 需要手动启用。自动化工具无法通过 API 配置私有仓库的 Pages 设置。

## 手动启用步骤

1. 访问仓库设置页面：https://github.com/alfredyuan/gomoku/settings/pages

2. 在 "Build and deployment" 部分：
   - **Source**: 选择 "Deploy from a branch"
   - **Branch**: 选择 `main` 分支
   - **Folder**: 选择 `/ (root)`

3. 点击 "Save" 保存设置

4. 等待几分钟，让 GitHub Pages 构建和部署站点

5. 访问 https://alfredyuan.github.io/gomoku/ 查看游戏

## 注意事项

- **私有仓库**: 此仓库当前是私有的。GitHub Pages 在私有仓库上需要 GitHub Pro、Team 或 Enterprise 账户。如果你没有这些账户，你需要：
  - 升级你的 GitHub 账户，或者
  - 将仓库设置为公开（不推荐，除非你想公开分享游戏）

- **站点可见性**: 即使仓库是私有的，GitHub Pages 站点默认是公开的（任何有链接的人都可以访问）。你可以在 Pages 设置中配置站点可见性。

## 验证部署

部署完成后，你应该能够：
- 访问 https://alfredyuan.github.io/gomoku/
- 看到完整的五子棋游戏界面
- 正常游玩，AI 对战正常工作
- 听到音效（点击后）
- 使用所有控制按钮

如果遇到问题，检查：
1. GitHub Pages 设置中的部署状态
2. Actions 标签页中的部署日志
3. 浏览器控制台是否有错误信息
