# 莱茵工作台 · Rhine Workbench

**V1.0 Alpha · Windows 11 x64**

在三维档案卡旁启动应用、整理文件夹、切换窗口。点右上角减号即可收起工作台，回到 Windows。

[**一键安装**](https://github.com/KaiserXu666/Rhine-Workbench/releases/download/v1.0.0-alpha/Rhine-Workbench-1.0.0-alpha-Setup-x64.exe)　·　[便携版](https://github.com/KaiserXu666/Rhine-Workbench/releases/download/v1.0.0-alpha/Rhine-Workbench-1.0.0-alpha-Portable-x64.zip)　·　[全部下载](https://github.com/KaiserXu666/Rhine-Workbench/releases/tag/v1.0.0-alpha)　·　[对比原作，查看完整改进](CHANGELOG.md)

改编自 **Uranium** 的[《Rhine Lab · 莱茵生命交互桌面》](https://steamcommunity.com/sharedfiles/filedetails/?id=3799142774)。感谢上游项目 [LBEILC/RhineLabWallpaper](https://github.com/LBEILC/RhineLabWallpaper)。[原作署名与许可](CREDITS.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/night.png">
  <img alt="莱茵工作台，左侧为常用应用和文件夹，中央为玻璃档案阵列，右侧为时间和日程" src="images/day.png">
</picture>

[明亮模式](images/day.png) · [暗色模式](images/night.png)　截图使用示例应用。

## 开始使用

需要 .NET Framework 4.8 和支持 DirectX 12 的显卡。无需 Wallpaper Engine 或 WebView2。安装版可从开始菜单选择“窗口预览”，便携版完整解压后运行 `RhineNative.exe`。

正式运行会临时接管任务栏。登录自启和底图同步默认关闭。底图同步仅支持单屏静态壁纸。切换明暗会同步 Windows 主题。

| 快捷键 | 用途 |
| --- | --- |
| Ctrl + K | 搜索应用和文件夹 |
| Ctrl + Alt + 空格 | 切换窗口或唤回工作台 |
| Esc | 关闭面板或收起工作台 |
| Ctrl + Alt + F11 | 恢复并保留 Windows 任务栏 |

程序未签名。[校验文件](https://github.com/KaiserXu666/Rhine-Workbench/releases/download/v1.0.0-alpha/SHA256SUMS.txt) · [使用与恢复](GUIDE.txt) · [反馈问题](https://github.com/KaiserXu666/Rhine-Workbench/issues)

非官方同人作品。Copyright (c) 2026 LBEILC（上游项目）。[上游许可](assets/LICENSE) · [第三方声明](THIRD-PARTY-NOTICES.txt)
