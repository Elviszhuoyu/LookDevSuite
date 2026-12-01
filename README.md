<p align="center"><img src="docs/images/lookdevsuite.png" width="72" height="72" alt="LookDevSuite 图标"></p>

<h1 align="center">LookDevSuite</h1>

<p align="center"><strong>在 UE 看灯光和材质，把当前环境带到 Painter，改完贴图再回同一机位看。</strong><br>面向材质美术和 TA 的布光、质检与审图工作台。</p>

<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>

<p align="center"><a href="https://github.com/Elviszhuoyu/LookDevSuite/releases/tag/v0.1.0"><strong>下载 Windows v0.1.0</strong></a> · <a href="INSTALL.md">安装指南</a> · <a href="#工具一览">实机图解</a> · <a href="#兼容范围">兼容范围</a></p>

## 工具一览

### 灯光预设

在 UE 选中模型，点「打开标准棚」。先用中性棚拍检查漫反射与高光，再切晨光、阴天或夜间轮廓光看材质在不同灯光下是否读得清。确认后回到目标关卡看实际受光。

[![UE 的灯光预设面板，以及同一模型在中性标准棚和目标光照环境的实拍](docs/images/lighting-workflow.png)](docs/images/lighting-workflow.png)

### 材质质检

在「质检」里依次切换 Lit、PBR 越界和 False Color。图中的 PBR 越界标出了面罩上的反射率异常，False Color 显示不同区域的曝光分布。想追到贴图，可单看 BaseColor、粗糙度、金属度或法线，也可在贴图体检中展开对应材质槽。

[![真实的 UE 后处理质检面板和同机位 Lit、PBR 越界与 False Color 对比](docs/images/inspection-workflow.png)](docs/images/inspection-workflow.png)

### 拍摄与审图

选中模型并调整机位，点击「拍下改前」。在 Painter 改好后导出覆盖源图，回 UE 点「重导并看改后」。两张图用同一机位拍摄。示例里，重导后头盔上沿多了一笔青色，标准棚和目标环境都能看到。需要发给同事审阅时，也可批拍并在浏览器审图台查看。

[![UE 回看按钮以及目标光照环境中的同机位改前与重导后画面](docs/images/review-workflow.png)](docs/images/review-workflow.png)

### UE ↔ Painter 环境同步

在 UE 点「抓光并推送至 SP」，回到 Painter 点「刷新」，再点「同步 UE 环境光」。Painter 保留工程色彩设置，随时可以还原同步前的环境。

[![UE 的抓光并推送和 Painter 的同步环境光按钮，以及实际操作顺序](docs/images/sync-workflow.png)](docs/images/sync-workflow.png)

下面用同一套 8 位底色贴图做实机对照。第一组看无光照的固有色，后两组看标准棚与目标光照下的受光。金属高光、反射和间接光会随宿主变化，贴图交付前以 UE 目标关卡的画面为准。

[![同一模型在 UE 与 Painter 中的固有色、标准棚受光和目标光照环境受光对照](docs/images/material-lighting-comparison.png)](docs/images/material-lighting-comparison.png)

[查看色卡、镜面球与漫反射球的标准棚补充对照](docs/images/studio-calibration.png)

## 快速开始

1. 从 [v0.1.0 发布页](https://github.com/Elviszhuoyu/LookDevSuite/releases/tag/v0.1.0) 下载 Windows ZIP 和 SHA-256 文件。
2. 关闭 UE 和 Painter，完整解压后双击 `LookDevSuite-Setup.exe`。也可以手动复制包内的 `Payload`。 [安装指南](INSTALL.md)
3. 在 UE 工具栏打开 LookDevSuite，在 Painter 的「Python」菜单启用 `LookDev_SP_Sync`。

## 兼容范围

| 宿主 | 验证范围 |
| --- | --- |
| Unreal Engine 5.3.2 | 实机基准。Content + Python，UE 插件免 C++ 编译。 |
| Unreal Engine 5.6.1／5.8.4 | 只读实机验证。母版资产以 UE 5.3 保存。 |
| Substance 3D Painter 11.0.3 | 同步卡片已实测，使用 Painter 提供的 Python 和 Qt。 |

## 和 DCC-AssetForge 一起用

DCC-AssetForge 负责交接模型和贴图，LookDevSuite 负责看灯光、查材质和记录改动。两套工具独立安装，上游可以按需将 UE 资产送进 LookDevSuite 的标准棚。 [DCC-AssetForge](https://github.com/Elviszhuoyu/DCC-AssetForge)

开发者 **卓雨 / Elviszhuoyu** · [Zhuoyu Labs](https://work.zhuoyulabs.com)
