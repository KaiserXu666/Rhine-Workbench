# 灵感来源与改编说明

**莱茵工作台 Rhine Workbench · V1.0 Alpha**

这套工作台从 Wallpaper Engine 的一张交互壁纸起步。在原作里，可以拖动玻璃卡片浏览档案，也可以从页脚切换到放着时钟、事项和专注计时器的工作台。我们想沿着这个设计再走一步，让人从同一个界面打开程序、找回最小化的窗口，也能随时回到自己的 Windows 桌面。

## 作品与署名

- **直接改编来源**　[《Rhine Lab · 莱茵生命交互桌面 | Interactive Desktop》](https://steamcommunity.com/sharedfiles/filedetails/?id=3799142774)，Wallpaper Engine 创意工坊项目 `3799142774`。Steam 页面创作者署名为 **Uranium**。
- **上游工程**　[LBEILC/RhineLabWallpaper](https://github.com/LBEILC/RhineLabWallpaper)。它的[项目说明](https://github.com/LBEILC/RhineLabWallpaper/blob/6419d4c946b32ced6d6ea0401d983ff83f552f2e/README.md)链接到上述创意工坊项目，也记录了从 [RhineLabUI](https://github.com/LBEILC/RhineLabUI) 壁纸分支迁移的过程。上游许可中的版权署名为 **Copyright (c) 2026 LBEILC**。
- **更早的视觉参考**　上游作者在[参考说明](https://github.com/LBEILC/RhineLabWallpaper/blob/6419d4c946b32ced6d6ea0401d983ff83f552f2e/README.md#参考与资源说明)中列出《明日方舟》特别映像[《莱茵生命：访问》](https://www.bilibili.com/video/BV1rr4y1b7sz/)。开场的终端感、玻璃档案阵列和信息排版从这条创作脉络延续而来。

感谢原作创作者和上游项目贡献者，让这套档案终端成为可以每天使用的桌面。**V1.0 Alpha 是 Rhine Workbench 自己的预发行编号。** 本项目独立维护，与上游项目及《明日方舟》官方均无隶属关系。

## 从原作到 Windows 版

| 范围 | 原作已有 | Rhine Workbench 的改动 |
| --- | --- | --- |
| 档案与日常工具 | 交互式玻璃卡片、40 份档案、时间日期、事项、日程与专注计时 | 延续工作台和档案两种视图，加入可自定义的四个常用入口、应用库和文件夹整理 |
| 开场与明暗 | 终端开场动画、明暗配色、重播和模式切换 | 配合 Windows 登录及解锁后的窗口交接，将开场编排为约 8 秒，支持 Enter 快进。手动切换明暗时同步系统主题 |
| 桌面与窗口 | 在 Wallpaper Engine 内显示交互壁纸和工作台 | 增加窗口切换、最小化与还原、通知区入口，以及收起或退出时交还 Windows 桌面的流程 |
| 运行与渲染 | Wallpaper Engine Web 壁纸，基于网页技术实现三维场景 | 经独立 WebView2 版本过渡到 C# 宿主、C++ / DirectX 12 渲染与 DirectComposition 合成，加入局部重绘、遮挡暂停和按需唤醒 |
| 安装与恢复 | 通过创意工坊订阅或在 Wallpaper Engine 中加载 | 提供独立安装版、便携版、可选的登录自启与单屏静态底图同步 |

本版保留了普通卡片波纹，移除了波纹接力小游戏。原作的 Wallpaper Engine 属性、音乐律动、独立 360° 查看器等功能不列入本版功能承诺。想体验原壁纸的完整交互，可访问[创意工坊原页](https://steamcommunity.com/sharedfiles/filedetails/?id=3799142774)。

## 随包资源的来历

- **档案文本**　沿用原组件的 40 个档案编号。每份各有中文、英文文本，共 80 个文件。Alpha 的档案阅读界面当前显示中文。
- **模型与贴图**　从上游档案卡 GLB 模型出发，在 Blender 中重建三档运行网格并烘焙颜色和法线贴图，转换为原生引擎使用的资源。
- **配乐**　沿用上游[《观测室》](https://github.com/LBEILC/RhineLabWallpaper/blob/6419d4c946b32ced6d6ea0401d983ff83f552f2e/public/audio/README.md)的三个声部，在构建时混为一条音轨。配乐创作归上游，Alpha 的工作是离线混音和播放接入。包内未收录原片逐字输入的采样短音。

## 许可与第三方权利

保留上游版权声明 **Copyright (c) 2026 LBEILC** 和 [MIT 许可全文](assets/LICENSE)。按[壁纸仓库的许可说明](https://github.com/LBEILC/RhineLabWallpaper/blob/6419d4c946b32ced6d6ea0401d983ff83f552f2e/README.md#开源许可)，其 MIT 声明适用于上游有权授权的程序代码、建模脚本及配套技术文档。模型、图像等素材的许可需分别核对，不能从脚本许可推定。相关名称、标志、角色、设定、影片与原作视觉设计归各自权利人所有。

[阅读 V1.0 Alpha 更新报告](CHANGELOG.md) · [查看第三方声明](THIRD-PARTY-NOTICES.txt)
