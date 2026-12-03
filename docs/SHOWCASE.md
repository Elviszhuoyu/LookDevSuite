# LookDevSuite v1.0.0 全景实机图集

[返回首页](../README.md) · [English](SHOWCASE.en.md) · [获取商业正式版 (Gumroad)](https://zhuoyulabs.gumroad.com/) · [旧版预览 v0.2.0（已停更）](https://github.com/Elviszhuoyu/LookDevSuite/releases/tag/v0.2.0)

本页完整收录 **LookDevSuite v1.0.0** 全套 9 张 1920×1080 真机展示图，按日常 LookDev 工作流依次呈现。所有 UE 棚拍图均来自 UE 5.3.2 真机捕获，工具栏原生图标验证覆盖 UE 5.3.2 / 5.6.1 / 5.7.4 / 5.8.4。

---

## 1. 主视觉与 18% 标准灰棚概览

一键进入线性 `0.18` 中灰校准棚，锁定手动 `EV100` 曝光，四合一纯中性炭灰侧边栏停靠在 UE 编辑器一侧即可完成全部工作。

[![主视觉封面与 18% 标准灰棚实拍](images/v1.0/zh/01_Hero_Cover.png)](images/v1.0/zh/01_Hero_Cover.png)

## 2. 四大核心模块完整展开图

「环境 · 质检 · 拍摄 · 同步」四个标签页完整展开。界面按 Windows 系统语言自动切换中英文，支持右上角一键热切，在 100% 与 150% DPI 窄停靠下均清晰不裁切。

[![四大核心标签页完整展开](images/v1.0/zh/02_All_4_Tabs_Workbench.png)](images/v1.0/zh/02_All_4_Tabs_Workbench.png)

## 3. 六套专业校准光照预设

同一锁定机位下快速对比中性棚拍（6500K）、上午晨光（5200K）、正午强光（5800K）、阴天散射（6000K）、傍晚日落（3200K）与夜晚轮廓光，配合 360° 光源走光检查高光与粗糙度过渡。

[![六套标准校准光照预设实拍](images/v1.0/zh/03_Lighting_Presets.png)](images/v1.0/zh/03_Lighting_Presets.png)

## 4. 场景评分与 6 项实时渲染管线只读诊断

无需翻项目设置或敲控制台命令，一屏同时读出当前关卡的灯光健康度、天光 IBL、单灯开关，以及着色路径、全局光照、反射方案、光线追踪、阴影抗锯齿与曝光模式。

[![场景评分与实时渲染管线只读诊断](images/v1.0/zh/04_Scene_Pipeline.png)](images/v1.0/zh/04_Scene_Pipeline.png)

## 5. 达芬奇级 PBR、斑马纹与 IRE 假色质检

无需重编材质实时切换质检模式，秒抓过暗/过亮固有色、非法半金属过渡与高光裁切；正式关卡全部采用 `RF_Transient` 瞬态体积，`Ctrl+S` 保存关卡写入 0 条引用。

[![实拍、PBR 越界、斑马纹与 IRE 假色曝光四格对照](images/v1.0/zh/05_Inspect_Modes.png)](images/v1.0/zh/05_Inspect_Modes.png)

## 6. 3D 交互机位舞台与一键三/四/六视图

拖动 3D 舞台黄球实时驱动 UE 视口摄像机，内置三视图 / 四视图 / 六视图快捷入口与自定义机位组；基于 `Slate Post-Tick` 异步批拍，绝不卡死编辑器。

[![3D 机位舞台与多视图异步批拍](images/v1.0/zh/06_3D_Camera_Stage.png)](images/v1.0/zh/06_3D_Camera_Stage.png)

## 7. 免 UE 离线交互式浏览器审图台（`lookdev_report.html`）

将报告文件夹发给主美或甲方，对方无需装 UE，浏览器直接切换实拍 / PBR / 斑马纹通道、放大 Lightbox、拖动卷帘对照、查看亮度波形与 RGB 分量图，并支持顶栏中英切换。

[![独立交互式浏览器审图台实机界面](images/v1.0/zh/07_HTML_Review_Desk.png)](images/v1.0/zh/07_HTML_Review_Desk.png)

## 8. UE 实景抓光与 Substance 3D Painter 色彩 / 环境同步实拍对照

在 UE 选中模型处捕获 16-bit 浮点全景 HDR 推送至 Painter 伴侣插件（临时会话加载不污染 Shelf、自动尊重 OCIO / 常规工程原生 ACES）。同步环境球提供主光方向与明暗绘制参考，最终视觉定版请以 UE 目标关卡为准。

[![UE 5.3.2 与 Substance 3D Painter 色卡及球体实拍对照](images/v1.0/zh/08_UE_To_Painter_Sync.png)](images/v1.0/zh/08_UE_To_Painter_Sync.png)

同一套贴图在 **固有色（BaseColor）**、**标准棚受光** 与 **正式关卡目标受光** 三种条件下的 UE 与 Painter 实拍对照：

[![同一套贴图在 UE 与 Painter 的固有色、标准棚受光与目标光照受光三组实拍对照](images/v1.0/shared/ue_painter_model_comparison.png)](images/v1.0/shared/ue_painter_model_comparison.png)

## 9. 四版 UE 预编译实机验证与游戏打包零污染

覆盖 UE 5.3.2 / 5.6.1 / 5.7.4 / 5.8.4 的原创品牌工具栏图标与预编译 Win64 Editor 模块、原生轻量 WPF 双端安装助手、以及经真机验证的 Win64 `Development` / `Shipping` 零污染打包架构。

[![四版 UE 工具栏原生图标实机验证与打包零污染架构](images/v1.0/zh/09_Compatibility_Direct.png)](images/v1.0/zh/09_Compatibility_Direct.png)
