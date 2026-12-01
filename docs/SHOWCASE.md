# LookDevSuite 实机图集

[返回首页](../README.md) · [English](SHOWCASE.en.md) · [下载 v0.2.0](https://github.com/Elviszhuoyu/LookDevSuite/releases/tag/v0.2.0)

## 在两种环境里看材质

标准棚的中性光便于看清底色、粗糙度和高光。切换到目标关卡后，再看材质在实际受光条件下是否合适。质检视图可以把具体问题标出来，例如用 PBR 越界定位反射率异常，用伪彩看亮度集中在哪些区间。

[![同一模型在标准棚和目标关卡中的受光](images/v0.2/lighting-presets.png)](images/v0.2/lighting-presets.png)
[![同一机位切换实拍与质检通道](images/v0.2/material-inspection.png)](images/v0.2/material-inspection.png)

## 从摆机位到审图

拖动 3D 舞台里的黄色摄像机，看看模型轮廓有没有被裁掉。找到好用的组合就存成机位组。批拍前选画幅，并勾选需要一并查看的质检通道。

[![拖动 3D 舞台机位时，UE 同步更新取景](images/v0.2/live-camera-stage.png)](images/v0.2/live-camera-stage.png)

打开批拍生成的报告，每个机位可以切换自己的通道。放大后，卷帘的两边是同一机位、同一光照下的画面。

[![真实 Unreal 多机位批拍生成的浏览器审图报告](images/v0.2/batch-gallery.png)](images/v0.2/batch-gallery.png)
[![灯箱用卷帘并排对照实拍与质检图](images/v0.2/report-wipe.png)](images/v0.2/report-wipe.png)

示波器用来判断亮部和暗部各占了多少画面。Luma 看亮度，RGB 看各颜色通道，统计包含棚景背景。

[![Luma、RGB 示波器和画面的曝光统计](images/v0.2/report-scopes.png)](images/v0.2/report-scopes.png)

## 把目标光照带到 Painter

在 UE 里抓光，把环境推送到 Painter。同步后先看固有色，再看标准棚和目标光照下的受光。两边使用同一套模型和贴图，便于判断差异来自哪里。

[![UE 抓光和 Painter 同步环境光的操作入口](images/v0.2/painter-sync.png)](images/v0.2/painter-sync.png)
[![UE 与 Painter 的固有色、标准棚与目标光照三组对照](images/v0.2/painter-comparison.png)](images/v0.2/painter-comparison.png)

金属高光、反射和间接光会随渲染器变化，最终效果在 Unreal 目标关卡确认。
