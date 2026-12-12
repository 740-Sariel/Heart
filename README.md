# BUGLAND｜失序心跳

一个可在浏览器本地运行、也可部署到 GitHub Pages 的中文乙女视觉小说原型。

## 文件
- `index.html`：完整游戏代码（HTML/CSS/JavaScript，无构建步骤）
- `assets/`：本项目生成的概念美术素材

## 本地运行
直接双击 `index.html` 即可。若浏览器限制本地资源，可在项目目录运行：

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 部署到 GitHub Pages
1. 在 GitHub 新建一个 Public 仓库，例如 `bugland-otome`。
2. 上传 `index.html`、`README.md` 和整个 `assets` 文件夹，保持目录结构不变。
3. 进入仓库 **Settings → Pages**。
4. 在 **Build and deployment** 中选择 **Deploy from a branch**。
5. Branch 选择 `main`，目录选择 `/ (root)`，点击 Save。
6. 等待部署完成，访问 GitHub Pages 显示的网址。

## 游戏说明
- 角色姓名与外观选择会写入存档。
- 三项情感数值独立变化，范围 0–100；真爱结局要求初心、慕心、恋心全部达到 80。
- 6 个手动存档位 + 自动保存，使用浏览器 `localStorage`。
- 音效由 Web Audio API 即时合成；浏览器通常要求用户先点击页面后才允许播放。
- 存档只存在当前浏览器/设备中，不会自动同步到其他设备。

## 版本范围
这是可玩的第一版原型。当前立绘以概念图裁切素材呈现，捏脸选项先作为角色档案属性保存，并非实时重绘角色模型。可继续扩展独立人物立绘、更多 CG、完整章节文本、回忆回放和更细致的音频系统。
