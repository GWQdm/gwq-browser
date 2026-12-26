# GWQ 浏览器 2.1.0

轻、快、干净的多标签浏览器。Windows / Linux / Android 三端同源，界面与功能保持一致。

## 这一版新增

- **站点图标自动识别**：新标签页快捷方式与书签会抓取各站自己的图标并缓存，抓不到显示问号。
- **Windows 改为安装程序分发**：不再提供免安装压缩包。覆盖安装保留书签、历史与设置。
- **Linux 双格式**：`deb`（Debian / Ubuntu / 深度）与 `tar.xz`（其他发行版通用）。
- **Android 端首发**：多标签、无痕、书签、历史、下载、检查更新。调用系统 WebView，安装包 53 KB。
- **检查更新三端可用**：启动时、每 30 分钟、手动触发；版本号逐段比对；软件内分块高速下载，显示实时速度与剩余时间，不跳浏览器。
- **真全屏退出改进**：鼠标贴到屏幕最顶端停住约 1 秒才落下关闭按钮，移开即收回，点叉直接退出全屏。

## 下载

| 平台 | 文件 | 体积 |
| --- | --- | --- |
| Windows x64 | `GWQ-Browser-2.1.0-setup.exe` | 68.7 MB |
| Linux x64 | `GWQ-Browser-2.1.0-amd64.deb` | 72.7 MB |
| Linux x64 | `GWQ-Browser-2.1.0-linux-x64.tar.xz` | 72.7 MB |
| Android | `GWQ-Browser-2.1.0.apk` | 53 KB |

校验值见 `version.json`。

## 安装

- Windows：双击安装程序，装到当前用户目录，无需管理员权限。发行包未做数字签名，首次运行若提示“未知发布者”，选择“更多信息 → 仍要运行”。
- Linux：`sudo dpkg -i GWQ-Browser-2.1.0-amd64.deb`，或解压 `tar.xz` 后运行目录中的 `gwq-browser`。
- Android：允许“安装未知应用”后安装 APK；应用内更新下载也需要该权限。

## 数据位置

- Windows：`%APPDATA%\GWQ浏览器`
- Linux：`~/.config/GWQ浏览器`

覆盖升级不会触碰这些目录。

MIT License · GWQ 工作室
