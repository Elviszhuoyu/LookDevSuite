<p align="center"><img src="docs/images/lookdevsuite.png" width="64" height="64" alt="LookDevSuite 图标"></p>

<h1 align="center">LookDevSuite</h1>

<p align="center"><strong>在 Unreal 打光、检查材质、摆机位，把场景光带到 Painter。</strong></p>

<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>

<p align="center"><a href="https://github.com/Elviszhuoyu/LookDevSuite/releases/tag/v0.2.0"><strong>下载 Windows v0.2.0</strong></a> · <a href="INSTALL.md">安装指南</a> · <a href="docs/SHOWCASE.md">实机图集</a></p>

[![左侧是窄长的环境面板，右侧是 18% 标准灰棚中的色卡立方体和四颗材质球](docs/images/v0.2/studio-default-overview.png)](docs/images/v0.2/studio-default-overview.png)

## 工具一览

### 灯光预设

选中模型进标准棚，先用中性光检查底色和高光，再切晨光、阴天或夜间轮廓光。回到目标关卡，看同一材质在最终环境里是否读得清。

[![标准棚的光照预设，以及同一模型在棚景与目标环境中的受光](docs/images/v0.2/lighting-presets.png)](docs/images/v0.2/lighting-presets.png)

### 材质质检

切到 PBR 越界看反射率，切到 Zebra 或伪彩看曝光。也可以单看固有色、粗糙度、金属度、法线，或者按材质槽检查贴图。

[![同机位的实拍、PBR 越界与伪彩对照，以及 UE 质检控件](docs/images/v0.2/material-inspection.png)](docs/images/v0.2/material-inspection.png)

### 拍摄与审图

拖动黄色机位，UE 视口跟随取景。常用角度可存成机位组。选好画幅和质检通道后批拍，浏览器报告会按视角收齐画面。

[![3D 机位舞台、实时联动开关和取景视口](docs/images/v0.2/live-camera-stage.png)](docs/images/v0.2/live-camera-stage.png)

在报告中放大任意机位，拖卷帘对照实拍和质检图，或打开 Luma 与 RGB 示波器看全图的亮度及通道分布。角色和竖长道具可用 3:4 画幅，最长边可选 2K。 [看批拍和审图实图](docs/SHOWCASE.md#从摆机位到审图)

[![多机位批拍的网页总览。每个视角可以切换实际拍摄的质检通道](docs/images/v0.2/batch-gallery.png)](docs/images/v0.2/batch-gallery.png)

[![全屏审图的亮度波形、RGB 分量和全图曝光统计](docs/images/v0.2/report-scopes.png)](docs/images/v0.2/report-scopes.png)

### UE ↔ Painter 环境同步

在 UE 的「同步」页点「抓光并推送至 SP」，再到 Painter 的 LookDev Sync 侧栏点「刷新」和「同步 UE 环境光」。需要退回时，点「还原同步前环境」。

[![UE 同步页的「抓光并推送至 SP」按钮，以及 Painter 侧栏的「刷新」「同步 UE 环境光」和「还原同步前环境」](docs/images/v0.2/painter-sync.png)](docs/images/v0.2/painter-sync.png)

同步会保留 Painter 项目的色彩设置。

[![同一套模型和贴图在 Unreal 与 Painter 的固有色、标准棚及目标光照对照](docs/images/v0.2/painter-comparison.png)](docs/images/v0.2/painter-comparison.png)

对照图使用同一组 8 位底色贴图。不同渲染器的高光、反射和间接光会变化，交付前以 UE 目标关卡的画面为准。

需要回看贴图改动时，回到 UE 重导贴图，再用原机位对照。

## 快速开始

1. 下载 [Windows 安装包](https://github.com/Elviszhuoyu/LookDevSuite/releases/download/v0.2.0/LookDevSuite-v0.2.0-Win64.zip) 与 [SHA-256 校验文件](https://github.com/Elviszhuoyu/LookDevSuite/releases/download/v0.2.0/LookDevSuite-v0.2.0-Win64.zip.sha256)。
2. 关闭 UE 和 Painter，完整解压后运行 `LookDevSuite-Setup.exe`。也可按宿主目录手动复制包内的 `Payload`。 [安装指南](INSTALL.md)
3. 在 UE 工具栏打开 LookDevSuite。在 Painter 的「Python」菜单启用 `LookDev_SP_Sync`。

## 兼容范围

| 宿主 | 使用范围 |
| --- | --- |
| Unreal Engine 5.3.2 | 主开发与验收版本。UE 插件免 C++ 编译。 |
| Unreal Engine 5.6 / 5.8 | 只读兼容。插件母版资产在 UE 5.3 保存。 |
| Substance 3D Painter 11.0.3 | 环境同步卡片使用 Painter 自带的 Python 和 Qt。 |

## 关于与授权

LookDevSuite 与 DCC-AssetForge 独立安装。LookDevSuite 保留把 UE 资产送进标准棚的调用入口。 [DCC-AssetForge](https://github.com/Elviszhuoyu/DCC-AssetForge)

安装包附运行文件，授权以随包 `NOTICE.md` 为准。公开仓提供说明和经脱敏的展示图。

开发者 **卓雨 / Elviszhuoyu** · [Zhuoyu Labs](https://work.zhuoyulabs.com)
