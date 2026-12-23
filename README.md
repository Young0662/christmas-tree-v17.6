# christmas-tree-v17.6

蓝白淡粉粒子圣诞树 · Three.js + MediaPipe Hands 手势交互，纯静态页面。

## 在线预览

部署到 GitHub Pages 后访问：

```
https://<你的GitHub用户名>.github.io/christmas-tree-v17.6/
```

## 功能

- 粒子构成的 3D 圣诞树，配合 UnrealBloom 辉光
- 摄像头手势识别（MediaPipe Hands），手势可控制树的旋转、缩放与星芒
- 同目录 `music.mp3` 背景音乐（浏览器策略要求先点击页面才能播放）
- 支持上传照片挂到树上

## 本地运行

直接双击 `index.html` 打不开摄像头：`getUserMedia` 和 wasm 在 `file://` 下会被浏览器拦截。
必须在本地开一个 HTTP 服务：

```bash
# 任选一种，然后访问 http://localhost:8848/
python -m http.server 8848
```

Windows 下也可以运行仓库内附带的 `start_server.bat`。

## 文件结构

```
index.html              # 主页面（与 christmas_tree.html 相同）
christmas_tree.html     # 同内容备份，便于直接打开外链
music.mp3               # 背景音乐
lib/three.min.js        # Three.js 及其后期处理依赖
lib/hands/              # MediaPipe Hands 离线资源（含约 40MB wasm / 模型，勿删）
.nojekyll               # 关闭 GitHub Pages 的 Jekyll 处理
```

## 说明

`lib/hands/` 内的模型文件体积较大（最大单文件约 24.7MB），首次加载稍慢，之后由浏览器缓存。
