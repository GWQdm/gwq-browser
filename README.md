# GWQ 浏览器

干净、轻快、够用的 Windows 浏览器。扁平界面，无渐变，无捆绑。

- 版本：2.0.0
- 平台：Windows 10 / 11（x64，免安装）
- 许可：MIT
- 作者：GWQ 工作室
- 官网：https://gwqdm.github.io/gwq-browser/

## 功能

- Win11 式分屏：左右 / 上下 / 四宫格，拖动分隔条改比例，每个窗格独立标题栏与地址输入
- 标签页：拖拽排序、中键/双击关闭、Ctrl+Shift+A 标签页搜索、重开已关闭
- 真全屏：F11 进入，鼠标顶到屏幕最上沿停留一秒落下退出按钮
- 下载管理、收藏、历史、阅读模式、朗读、翻译、截图、打印、另存为、查看源码
- 无痕窗口与逐站点权限询问（默认拒绝）
- 六种界面语言：简体中文 / 繁體中文 / English / 日本語 / 한국어 / 文言
- 应用内更新：启动、每 30 分钟、手动三处触发；与官网 version.json 比对；软件内直接下载安装，不跳浏览器

## 目录

```
index.html                     官网单页（六语言）
version.json                   更新清单，客户端据此比对版本
.github/workflows/pages.yml    发布官网到 GitHub Pages
.github/workflows/publish.yml  分片组装免安装包并发布 Release 资产
```

## 下载

https://github.com/GWQdm/gwq-browser/releases/latest

## 许可

MIT © GWQ 工作室
