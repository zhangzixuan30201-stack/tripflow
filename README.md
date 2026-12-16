# 途序 TripFlow

旅行行程规划与协作 App 的可交互网页原型。由原创 Figma 界面设计转换为 HTML、CSS 与 JavaScript，包含 23 个功能页面及开屏、登录、通知、分享面板。

## 运行
直接通过 GitHub Pages 访问，或在本目录启动静态服务器：
```sh
python3 -m http.server 8000
```
打开 http://localhost:8000。

演示登录：任意 11 位数字手机号和 6 位数字验证码。验证码、地图、分享、行程数据仅用于交互演示，无真实服务器认证或导航服务。

本仓库的 index.html 是可离线运行的单文件前端（内嵌所有页面、样式、交互脚本和资源）。源码模块另见 tripflow-source.zip。

Figma 原始图标及图片保存在 assets 中。设计保留作者权利，公开可供查看不代表授予商业使用许可。
