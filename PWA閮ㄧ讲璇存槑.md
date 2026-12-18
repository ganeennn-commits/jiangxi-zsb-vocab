# 赣升词场 PWA 版部署说明

## 当前版本

这是基于 V5 参考词库扩充版增加 PWA 能力的版本。保留原来的单词学习、短语学习、闪卡、间隔复习、Boss、闪电战、宠物养成、错题复仇和学习报告。

新增文件：
- `manifest.webmanifest`：应用名称、图标、桌面启动方式。
- `sw.js`：Service Worker，缓存页面和静态文件，支持断网重新打开。
- `icons/`：Android / Chrome / iPhone 桌面图标。

## 先在电脑本地预览

不能直接双击 `index.html` 来测试 PWA 安装，因为浏览器会将 `file://` 页面视为本地文件，Service Worker 不会运行。

在此文件夹中打开终端，运行：

```bash
python -m http.server 8000
```

然后在电脑浏览器打开 `http://localhost:8000`。本地 localhost 可用于测试 Service Worker；手机无法直接使用电脑的 localhost 地址。

## 发布到 GitHub Pages（推荐）

1. 登录 GitHub，新建一个公开仓库，例如 `jiangxi-zsb-vocab`。
2. 将本文件夹内的所有文件和 `icons` 文件夹整体上传到仓库根目录。不要只上传 `index.html`。
3. 进入仓库 **Settings → Pages**。
4. 在 **Build and deployment** 中选择 **Deploy from a branch**。
5. Branch 选择 `main`，目录选择 `/(root)`，点击 Save。
6. 等待 GitHub Pages 发布完成，页面会给出一个 `https://用户名.github.io/仓库名/` 地址。
7. 用手机打开这个 HTTPS 地址即可安装。

## 手机安装

### Android

使用 Chrome 打开 HTTPS 地址。出现“安装到手机”按钮时点击；也可打开 Chrome 右上角菜单，选择“安装应用”或“添加到主屏幕”。

### iPhone / iPad

使用 Safari 打开 HTTPS 地址 → 分享 → 添加到主屏幕 → 添加。

## 离线能力与数据说明

- 首次必须联网打开一次，等页面加载完并让 Service Worker 完成缓存。
- 之后页面和已缓存的词组模板可离线打开。
- 首次联网加载的 GitHub 原始参考单词 CSV 仍依赖网络；若此前已成功导入，词条会保存在该浏览器本地。
- 学习进度保存在当前设备、当前浏览器的 localStorage 中，不会自动跨设备同步。请定期使用网站内的“备份 JSON”导出数据。
- 清理浏览器网站数据、换浏览器或换设备可能导致本地进度不可见；导入之前的 JSON 备份可恢复。

## 重要说明

PWA 是网页应用安装方式，不是通过 App Store / 应用商店发布的原生 App。此包已包含 PWA 所需文件，但还没有自动发布到公网；需要先完成 GitHub Pages 或其他 HTTPS 静态托管发布。


## V7 自动发音说明
V7 已新增手机自动英文朗读。部署更新后，`sw.js` 缓存版本已升级为 `gsc-pwa-v1.1.0`，Service Worker 会重新缓存新版首页。用户需要联网重新打开一次站点以取得新版脚本。浏览器语音优先，语音服务不可用时尝试在线备用语音。
