# BUGLAND｜失序心跳

一款可部署到 GitHub Pages 的中文单机乙女视觉小说。无需后端，解压后将 `bugland_game` 文件夹内所有内容上传到 GitHub 仓库根目录即可。

## 本版内容
- 场景式视觉小说界面：背景场景、Anthony 独立全身立绘、逐句对话、分支选择。
- 女主仅保留命名功能；名字会自动代入剧情文本，Anthony 会在关键对白中直接称呼玩家名字。
- 三项情感数值：初心、慕心、恋心；各自上限 100。
- 六个本地存档位、自动存档、读档、音效/音乐音量、文字速度、自动播放、全屏。
- 适配桌面和手机浏览器。

## 文件
- `index.html`：游戏主程序。
- `assets/anthony-full.png`：Anthony 全身人物立绘。
- `assets/bg-*.jpg`：章节场景背景。
- 其余 `assets` 图片：标题、结局及辅助插画。

## GitHub Pages 部署
1. 创建 GitHub 仓库。
2. 上传本目录内的 `index.html`、`README.md` 和整个 `assets` 文件夹。
3. 仓库 Settings → Pages → Deploy from a branch。
4. Branch 选择 `main`，目录选择 `/ (root)`，保存。
5. 等待部署完成后打开 GitHub Pages 提供的网址。

存档保存在当前浏览器的 localStorage 中。清理浏览器数据或更换设备不会自动同步存档。
