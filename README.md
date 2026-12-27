# 莱茵工作台　Rhine Workbench

**V1.0 Alpha　·　Windows 11 x64　·　中文界面**

本项目从 **Uranium** 在 Steam 创意工坊发布的 [《Rhine Lab · 莱茵生命交互桌面 | Interactive Desktop》](https://steamcommunity.com/sharedfiles/filedetails/?id=3799142774) 改编而来。感谢原作和上游工程 [LBEILC/RhineLabWallpaper](https://github.com/LBEILC/RhineLabWallpaper) 的贡献者。玻璃档案阵列和日常工具来自原作，我们在此基础上开发了独立运行的 Windows 工作台。[灵感来源、资源署名与改动对照](CREDITS.md)

把常用应用、文件夹、运行窗口和计时工具放在档案卡片旁。按 **Ctrl + Alt + 空格** 切换窗口，点右上角减号返回 Windows。

[**下载一键安装程序**](https://github.com/KaiserXu666/Rhine-Workbench/releases/download/v1.0.0-alpha/Rhine-Workbench-1.0.0-alpha-Setup-x64.exe)　 ·　[便携版](https://github.com/KaiserXu666/Rhine-Workbench/releases/download/v1.0.0-alpha/Rhine-Workbench-1.0.0-alpha-Portable-x64.zip)　 ·　[完整更新报告](CHANGELOG.md)　 ·　[反馈问题](https://github.com/KaiserXu666/Rhine-Workbench/issues)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/night.png">
  <img alt="莱茵工作台主界面，左侧为应用与文件夹，中间为三维档案卡，右侧为时间和日期" src="images/day.png">
</picture>

*画面来自 Alpha 离屏检查，快捷入口使用示例应用。查看 [明亮模式](images/day.png) 或 [暗色模式](images/night.png)。*

## 安装与试用

1. 准备 Windows 11 x64、.NET Framework 4.8 和支持 DirectX 12 的硬件显卡。无需 Wallpaper Engine、WebView2 或 Blender。
2. 运行上面的安装程序，按需选择登录自启和同步底图，两项默认关闭。**一键安装**只为当前用户部署。想先预览，可取消“安装后打开工作台”，安装后在开始菜单选择“窗口预览”。
3. 便携版请完整解压，启动 `RhineNative.exe`。两种发行方式共享用户配置，请勿同时运行。GitHub 自动生成的 Source code 压缩包只包含公开文档和图片。

> Alpha 版未进行代码签名。[预发行页面](https://github.com/KaiserXu666/Rhine-Workbench/releases/tag/v1.0.0-alpha)提供 SHA-256 校验值。正式运行会在工作台接管期间隐藏 Windows 任务栏。程序不会收集登录密码或替换 Windows 身份验证。

## 日常操作

| 操作 | 效果 |
| --- | --- |
| 点击、长按、拖动卡片 | 触发波纹，双击或右键查看档案 |
| 快捷访问旁的“更换” | 更换四个常用位置，拖动整理入口 |
| Ctrl + Alt + 空格 | 切换或还原窗口，工作台已收起时直接返回 |
| 顶栏上箭头 | 按需打开 Windows 通知区 |
| Enter / F1 | 快进开场 / 打开设置 |
| Esc / 右上角减号 | 关闭当前面板或收起工作台 |
| Ctrl + Alt + F11 | 恢复 Windows 任务栏并保留偏好 |

## 系统改动与恢复

- 选择底图同步时，会先为本机单屏静态壁纸和图标显示状态创建备份。收起或退出后恢复。明暗按钮会同步 Windows 主题和跟随系统的应用。
- 正常退出可按 Alt + F4。若工作台和守护进程同时被结束，可在它们完全退出后从开始菜单选择“恢复 Windows 桌面”，或运行 `RhineNative.exe --release-windows`。
- 安装版从 Windows“已安装的应用”卸载。便携版先关闭登录自启再移走文件。用户设置与壁纸备份保存在 `%LOCALAPPDATA%\RhineDesk`。请不要在 Issues 中附上整个配置目录或未脱敏截图。

[详细指南](GUIDE.txt)　·　[测试数据及限制](CHANGELOG.md)　·　[第三方声明](THIRD-PARTY-NOTICES.txt)　·　[上游 MIT 许可](assets/LICENSE)

本仓库发布编译产物及使用文档。项目为非官方同人作品，与《明日方舟》及其权利方无官方关联。
