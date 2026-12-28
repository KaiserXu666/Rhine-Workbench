# 莱茵工作台 · Rhine Workbench

**V1.0.0 Gamma　/　Windows 11 x64　/　预发行版**

把项目文件夹放进三维档案阵列。滚动选文件，向左展开目录，向右读正文。收起预览后，接着浏览刚才的分支。

[**下载一键安装程序**](https://github.com/KaiserXu666/Rhine-Workbench/releases/download/v1.0.0-gamma/Rhine-Workbench-1.0.0-gamma-Setup-x64.exe)　·　[窗口预览](https://github.com/KaiserXu666/Rhine-Workbench/releases/download/v1.0.0-gamma/Rhine-Workbench-V1.0.0-gamma.zip)　·　[完整便携版](https://github.com/KaiserXu666/Rhine-Workbench/releases/download/v1.0.0-gamma/Rhine-Workbench-V1.0.0-gamma-Native-x64.zip)　·　[全部下载与校验](https://github.com/KaiserXu666/Rhine-Workbench/releases/tag/v1.0.0-gamma)

![Gamma 显示本地示例目录，卡片顶边标出文件名，两侧保留日程、快捷访问、窗口和系统状态](images/gamma-desktop.png)

## 从桌面找到文件，再回到原位

- **文件管理**　从「我的文件」进入本机目录。分支向左延伸，保留父节点。右侧先显示属性，打开详情再读正文。按 Ctrl + E 切到列表，支持多选、整理和暂存还原。
- **交互动效**　抽出档案时两栏滑出，属性卡沿原轮廓移动到中央，背景逐渐虚化。过渡尚未结束时也能反向收回。
- **日常使用**　应用库、窗口切换、日程和本机状态集中在工作台。正式版关闭窗口后留在托盘，单击图标返回，右键选择「退出工作台」才能完全退出。

![深色界面，文件夹沿连接线展开，资料卡显示文件夹大小与时间](images/gamma-tree.png)

| 焦点位置 | ↑ ↓ | ← | → |
| --- | --- | --- | --- |
| 中央档案 | 选文件 | 展开分支 | 打开详情 |
| 左侧分支 | 选同级项 | 深入子目录或阅读文件 | 返回上一级 |
| 内容详情 | 翻页 | 保持阅读 | 收起详情，回到来源 |

## Gamma 的性能变化

在同机 1920 × 1080 离屏文件树测试中，连续滚动 72 次，Gamma 相对 **Beta 最终版** 的进程累计 CPU 时间减少 **42.0%**。两轮合计，超过 22 毫秒的绘制间隔由 **17 / 1,487** 降至 **2 / 1,551**。

CPU 封装与显卡板卡的采样功率峰值分别下降 15.1% 和 7.8%。两项平均功率均略升，尚不能推断续航改善。Alpha 没有文件树，原版壁纸与 Alpha 的历史拖动数据单独列出。

[**Alpha、Beta 与 Gamma 详细对照**](CHANGELOG.md)　·　[离线图文报告](https://github.com/KaiserXu666/Rhine-Workbench/releases/download/v1.0.0-gamma/Rhine-Workbench-1.0.0-gamma-Report.html)　·　[实测 CSV 与诊断数据](https://github.com/KaiserXu666/Rhine-Workbench/releases/download/v1.0.0-gamma/Rhine-Workbench-1.0.0-gamma-Benchmark.zip)　·　[工坊原作与 Alpha 实测](PERFORMANCE.md)

## 安装与恢复

需要 Windows 11 x64、.NET Framework 4.8 和支持 DirectX 12 的显卡。原生 DirectComposition 合成，运行无需 Wallpaper Engine 或 WebView2。安装程序未签名，可对照 [SHA-256](https://github.com/KaiserXu666/Rhine-Workbench/releases/download/v1.0.0-gamma/SHA256SUMS.txt) 核验。

1. 安装版默认在完成后打开，登录自启和底图同步按需选择。升级前先退出工作台。便携版请先关闭原有登录自启，再使用安装版。
2. 正式版会临时接管任务栏。按 Ctrl + Alt + 空格打开切换面板，按 Ctrl + Alt + F11 恢复系统任务栏。切换明暗会同步 Windows 主题。
3. 只想先看看界面，可解压窗口预览版，运行 `RhinePreview.exe`。**两种模式的文件操作都作用于真实文件。** 莱茵暂存区独立于 Windows 回收站，建议先用测试目录试用。

[使用指南](GUIDE.txt) · [反馈问题](https://github.com/KaiserXu666/Rhine-Workbench/issues) · [Alpha 版本记录](ALPHA.md)

## 来源与许可

改编自 **Uranium** 在 Steam 创意工坊发布的[《Rhine Lab · 莱茵生命交互桌面》](https://steamcommunity.com/sharedfiles/filedetails/?id=3799142774)。感谢 [LBEILC/RhineLabWallpaper](https://github.com/LBEILC/RhineLabWallpaper) 及上游贡献者。非官方同人作品，独立维护。

本仓库公开使用说明、实机图、更新报告及测量资料。发行包含编译后的应用和运行资源。核心工程未公开。

[署名与来源](CREDITS.md) · [上游许可](assets/LICENSE) · [第三方声明](THIRD-PARTY-NOTICES.txt)
