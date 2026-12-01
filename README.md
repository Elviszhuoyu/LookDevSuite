<p align="center"><img src="docs/images/lookdevsuite.png" width="72" height="72" alt="LookDevSuite 图标"></p>

<h1 align="center">LookDevSuite</h1>

<p align="center"><strong>用 UE 的环境光做 Painter 的绘制参考，改完贴图回 UE 对照。</strong><br>给材质美术和 TA 的灯光、质检与审图工作台。</p>

<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>

<p align="center"><a href="#工具一览">工具一览</a> · <a href="#快速开始">快速开始</a> · <a href="#兼容范围">兼容范围</a> · <a href="INSTALL.md">安装指南</a></p>

## 在标准棚里看材质

做材质时，换一盏灯就可能看不清变化来自贴图还是光线。LookDevSuite 提供一间 18% 中灰棚、一组能随时切换的材质通道，以及固定机位的改前改后回看。需要在 Painter 里继续画时，也可以把当前 UE 场景的环境光带过去做参考。

[![UE 与 Substance 3D Painter 实拍对照。上排是八个色块，下排是镜面球和漫反射球](docs/images/studio-calibration.png)](docs/images/studio-calibration.png)

这张图来自 UE 5.3.2 与 Substance 3D Painter 的标准棚实拍。上排观察无光照色卡，下排两侧使用同一份软箱环境，Painter 手动启用了棚拍预览。镜面球可以核对反光的位置，漫反射球适合观察明暗过渡。高光形状、反射和间接光仍随渲染器变化，交付前以 UE 项目中的表现为准。

## 工具一览

### 灯光预设

把模型放进 **18% 中灰棚**，先在中性灯光下看底色和材质层次，再换晨光、正午、阴天或夜间轮廓光。转动灯光看高光怎么走，就能判断粗糙度的变化是否符合预期。检查完可以回到原关卡继续工作。

### 材质质检

从最终光照切到 **BaseColor、粗糙度或金属度**，先找到问题来自哪个通道。用斑马纹找过亮的高光，用 False Color 看曝光层级。贴图体检会先列出异常，可以按材质槽展开查看源文件和贴图设置。

### 拍摄与审图

锁定机位给模型拍下改前图。覆盖导出贴图后，回 UE 重导并用同一机位拍改后，两张图并排看细节变化。需要发给同事审阅时，可批量出图，并在浏览器审图台切换画面和查看亮度波形。

### UE ↔ Painter 同步

在 UE 捕获模型所在位置的环境光，送到 Painter 作为绘制参考。Painter 保留已有工程的色彩管理设置，随时可以还原同步前的环境。改完贴图，回 UE 的目标关卡看最终光照表现。

## 快速开始

v0.1.0 安装包完成发布准备后，将在 [Releases](https://github.com/Elviszhuoyu/LookDevSuite/releases) 提供下载。

1. 完整解压 Windows 发布包。运行安装助手选择 UE 和 Painter 的安装位置，也可以直接用包内的 `Payload` 手动安装。点击前先关闭相应宿主。 [安装指南](INSTALL.md)
2. 在 UE 的「编辑 → 插件」启用 LookDevSuite，重开后从编辑器工具栏打开面板。在 Painter 的「Python」菜单启用 `LookDev_SP_Sync`。
3. 在 UE 大纲选中模型，打开标准棚。先切一次固有色确认底色，再回到实拍光照。进入「同步」，可把当前环境发送到 Painter。

## 兼容范围

| 宿主 | 验证口径 |
| --- | --- |
| Unreal Engine 5.3.2 | 主基准版本。纯 Content + Python，插件免 C++ 编译。 |
| Unreal Engine 5.6 / 5.8 | 只读兼容范围。插件母版资产由 UE 5.3 保存。 |
| Substance 3D Painter 11.0.3 | 伴侣插件实测版本。使用宿主 Python 与 Qt。 |

## 和 DCC-AssetForge 一起用

DCC-AssetForge 负责交接模型和贴图，LookDevSuite 负责看灯光、查材质和记录改动。两套工具独立安装，上游可按需通过现有接口把 UE 资产送进 LookDevSuite 的标准棚。 [DCC-AssetForge](https://github.com/Elviszhuoyu/DCC-AssetForge)

开发者 **卓雨 / Elviszhuoyu** · [Zhuoyu Labs](https://work.zhuoyulabs.com)
