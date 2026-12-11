# ✦ Winter Memories ✦

一棵会写代码的 3D 圣诞树。单文件、零构建，双击就能全屏运行。

- **在线玩**：<https://zeyuiuiu-source.github.io/winter-memories/>（导演模式加 `?demo=1`）
- **下载到桌面**：[christmas-tree.html](https://github.com/zeyuiuiu-source/winter-memories/releases/download/v1.0.0/christmas-tree.html) —— 双击用浏览器打开即可

- 七层冷杉造型，16,000 簇松针，随晚风轻微摆动
- 三套可丝滑切换的主题：暖金电影夜 / 樱花粉雪梦境 / 冰蓝极境
- 14 张手绘拍立得，点开飞到屏幕中央，附带日期与一句回忆
- 八音盒版《平安夜》，纯 Web Audio 实时合成，不用任何音频文件
- 内置 33.5 秒导演模式：开场生长、三个主题轮播、卡片特写，压轴把整棵树炸成星尘，重组成花体 “Merry Christmas”，最后四朵烟花收尾

## 怎么玩

直接用 Chrome / Edge / Safari 打开 `index.html`。

| 操作 | 效果 |
| --- | --- |
| 拖拽 | 360° 旋转（带阻尼） |
| 滚轮 / 双指捏合 | 缩放 |
| 点击任意拍立得 | 飞到中央放大，再点一次飞回 |
| 右上角三个按钮 | 切换主题 / 手势控制 / 背景音乐 |
| 特写里的「换这张照片」 | 选一张本地图片替换当前卡片，不上传、不联网 |

想直接看短片，在地址后面加 `?demo=1`：

```
index.html?demo=1
```

## 换成自己的照片

两种方式，任选一种。

**一、点着换（不用改代码）**

点开任意一张拍立得，下方会出现「换这张照片」，选一张图即可。图片只在本地读取，刷新后恢复原样。

**二、提前写死（发给别人时自带你的照片）**

打开 `index.html`，在 `<script type="module">` 的最上面找到 `CUSTOM_PHOTOS`，按顺序填 14 个图片地址或 Base64：

```js
const CUSTOM_PHOTOS = [
  '',            // 第 1 张，留空则用内置手绘
  'my-photo.jpg',// 第 2 张，相对路径 / https 链接 / data:image/... 都可以
  // …
];
```

照片会被自动等比裁剪铺满画框，并叠上同样的胶片颗粒与暗角。外链图片需要允许跨域（`crossorigin`），否则浏览器会拒绝处理，此时自动退回内置手绘。

卡片底部的文字在同一个文件的 `CARDS` 数组里，`cap` 是手写体短句，`date` 与 `text` 是点开后的日期和文案。

## 部署到 GitHub Pages

1. 新建一个 public 仓库，把本目录的所有文件推上去
2. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`
3. 等一两分钟，访问 `https://<你的用户名>.github.io/<仓库名>/`

首页是 `index.html` 就行，不需要任何构建步骤。加 `?demo=1` 直接播放导演模式。

## 说明

- 需要联网：Three.js 与字体走 CDN，Three.js 约 700KB，首次打开稍慢
- 手势控制需要摄像头；模型权重放在境外地址，国内可能加载失败，此时会自动降级成挥手检测，不影响其他功能
- 手机竖屏会自动隐藏左侧代码层并把树居中

## License

MIT
