<p align="center"><img src="docs/images/lookdevsuite.png" width="72" height="72" alt="LookDevSuite 图标"></p>

<h1 align="center">LookDevSuite v1.0.0</h1>

<p align="center"><strong>用 UE 的环境光做 Painter 的绘制参考，改完贴图回 UE 校准棚对照与审图。</strong><br>面向 3D 美术、材质师与 TA 的 Unreal Engine 5 灯光、PBR 质检与跨软件同步工作台。</p>

<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>

<p align="center">
  <a href="https://zhuoyulabs.gumroad.com/"><strong>获取商业正式版 (Gumroad)</strong></a> ·
  <a href="docs/SHOWCASE.md">全功能实机图集</a> ·
  <a href="INSTALL.md">安装与 CI 指南</a> ·
  <a href="docs/FAQ_AND_SUPPORT.md">常见问题</a> ·
  <a href="https://github.com/Elviszhuoyu/LookDevSuite/issues">问题反馈 (Issues)</a>
</p>

> [!NOTE]
> **版本与仓库说明**
> - 本仓库现作为 **LookDevSuite** 的官方门户、双语文档、更新日志与售后反馈中心；自 **`v1.0.0`** 起以商业正式版形式发行，请前往 **[Zhuoyu Labs Gumroad 官方商店](https://zhuoyulabs.gumroad.com/)** 获取最新版本与后续更新（Fab 官方商城及国内直售通道筹备上线中）。
> - **想先下载体验核心流程？** 你依然可以前往 [GitHub Releases 下载早期 `v0.2.0` 纯 Python 预览版](https://github.com/Elviszhuoyu/LookDevSuite/releases/tag/v0.2.0)（旧版页面快照保留于 [`legacy/v0.2-preview`](https://github.com/Elviszhuoyu/LookDevSuite/tree/legacy/v0.2-preview) 分支）。请注意：**`v0.2.0` 为早期开发预览基线，已冻结并停止维护与更新**，不包含 `v1.0` 的 UE 5.3–5.8 多版本预编译、原创工具栏图标、全栈双语、游戏打包零污染加固与官方售后支持。

[![LookDevSuite v1.0 主视觉：左侧为四合一中性炭灰侧边栏，右侧为 UE 5.3.2 18% 校准中灰棚中的原创色卡组与雕像实拍](docs/images/v1.0/zh/01_Hero_Cover.png)](docs/images/v1.0/zh/01_Hero_Cover.png)

## 四大核心模块一屏展开

LookDevSuite 将日常材质检视、曝光校验、多机位交图与 Substance Painter 同步收进同一个纯中性炭灰（`R = G = B`）可停靠侧边栏。首次启动按 Windows 系统语言自动切换中/英文，支持顶栏一键热切，在 100% 与 150% 高分屏窄侧栏下均清晰无裁切。

[![LookDevSuite v1.0 四大核心标签页完整展开：环境与渲染管线、达芬奇级质检、3D 机位与批拍、UE 到 Painter 同步与改后对比](docs/images/v1.0/zh/02_All_4_Tabs_Workbench.png)](docs/images/v1.0/zh/02_All_4_Tabs_Workbench.png)

1. **环境（Studio & Pipeline）**：一键进出 18% 线性中灰棚、6 套锁定 EV100 光照预设、360° 旋光、以及当前关卡灯光评分与 6 项实时渲染管线只读诊断。
2. **质检（Inspect）**：达芬奇式 EV100 曝光包围、PBR 越界与半金属告警、Zebra 斑马纹、IRE 假色曝光、明度素描、纯黑剪影，以及 BaseColor / Roughness / Metallic / Normal / AO 实时通道速切。
3. **拍摄（Capture）**：交互式 3D 球面机位舞台（拖拽黄球实时联动 UE 视口）、一键三视图 / 四视图 / 六视图预设、异步非阻塞批拍与离线交互式 HTML 审图报告。
4. **同步（Sync）**：在 UE 正式关卡选中模型处生成瞬态采光探针（自动隐藏自身防自遮挡），导出 16-bit HDR 推至 Substance 3D Painter；内置材质槽贴图体检、同机位改前/改后对比与开放式 EnvKit 导出。

---

## 核心工作流一览

### 1. 18% 校准灰棚与场景管线诊断

做材质时换一盏灯就容易分不清变化来自贴图还是光线。LookDevSuite 提供线性 `0.18` 中灰棚与 6 套实测光照预设（中性棚拍 / 上午晨光 / 正午强光 / 阴天散射 / 傍晚日落 / 夜晚轮廓），全程强制锁定手动 `EV100`、关闭暗角与色散，审完一键返回原关卡且不留改动。

[![6 套专业校准光照预设在同一锁定位下的真机对比：中性棚拍、上午晨光、正午强光、阴天散射、傍晚日落与夜晚轮廓](docs/images/v1.0/zh/03_Lighting_Presets.png)](docs/images/v1.0/zh/03_Lighting_Presets.png)

回到正式关卡时，同一卡片一屏汇总**环境评分、光感、天光 IBL、单灯独立开关**以及**着色路径、全局光照、反射方案、光线追踪、阴影与抗锯齿、曝光状态** 6 项只读渲染管线诊断，无需翻找项目设置或控制台变量即可定位不同电脑/关卡间的画面差异。

[![正式关卡评分与 6 项实时渲染管线只读诊断界面展示](docs/images/v1.0/zh/04_Scene_Pipeline.png)](docs/images/v1.0/zh/04_Scene_Pipeline.png)

### 2. 达芬奇级实时 PBR 与曝光质检

无需重编材质，实时切换 **实拍光照（Lit）、PBR 越界与半金属检测、Zebra 过曝斑马纹、IRE 假色曝光图**，以及 **BaseColor / Roughness / Metallic / Normal / AO** 单通道与材质槽贴图体检。所有正式关卡质检均通过 `RF_Transient` 瞬态后期体积实现，按 `Ctrl+S` 保存关卡写入 **0 条**插件引用。

[![实拍光照、PBR 越界与半金属检测、Zebra 过曝斑马纹与 IRE 假色曝光图四格真机对比](docs/images/v1.0/zh/05_Inspect_Modes.png)](docs/images/v1.0/zh/05_Inspect_Modes.png)

### 3. 3D 机位舞台与免 UE 交互式审图台

在 3D 舞台拖动机位即可同步预览 UE 视口，支持一键切换 **三视图 / 四视图 / 六视图** 或保存自定义机位组。批拍基于 UE `Slate Post-Tick` 异步状态机逐帧收敛，全程不卡死主线程，最高支持 2K 与 1:1 / 16:9 / 9:16（3:4 竖版）画幅。

[![3D 交互机位舞台、一键三/四/六视图快捷切换与多角度 PBR 同步通道批拍展示](docs/images/v1.0/zh/06_3D_Camera_Stage.png)](docs/images/v1.0/zh/06_3D_Camera_Stage.png)

批拍自动输出独立离线单页 **`lookdev_report.html`**。直接发给主美、外包或甲方，**对方无需安装 Unreal Engine**，浏览器打开即可切换实拍 / PBR / 斑马纹通道、放大 Lightbox、拖动卷帘对比、查看 Luma 亮度波形图与 RGB 分量图，并支持顶栏中英即时切换与一键导出带水印裁切图。

[![独立离线交互式浏览器审图台 lookdev_report.html 实机界面，含多通道切换、Lightbox 放大与示波器](docs/images/v1.0/zh/07_HTML_Review_Desk.png)](docs/images/v1.0/zh/07_HTML_Review_Desk.png)

### 4. UE 正式关卡实景抓光与 Painter 色彩 / 环境同步

在 UE 选中模型生成瞬态探针（自动剔除自身防自遮挡），捕获 16-bit 线性全景 HDR 并推送至 Painter 伴侣插件（`LookDev_SP_Sync`）。Painter 端以**临时会话资源**加载（不污染永久资产库），自动尊重工程 **OCIO** 色彩配置（常规 sRGB 工程采用原生 ACES 色调映射），画完一键还原原环境；导出贴图后回 UE 可用**同机位改前 / 改后对比**快速复核细节变化。

[![UE 5.3.2 与 Substance 3D Painter 色卡及镜面/漫反射球实拍对照，以及 Painter 端 LookDev Sync 停靠卡片](docs/images/v1.0/zh/08_UE_To_Painter_Sync.png)](docs/images/v1.0/zh/08_UE_To_Painter_Sync.png)

下面使用同一套 8 位底色与 PBR 贴图，依次对比 **固有色（BaseColor）**、**18% 标准棚受光** 与 **UE 正式关卡目标光照** 三种观察方式下的 UE 与 Painter 实拍画面，直观验证色彩还原与主光方位同步效果：

[![同一套贴图在 Unreal Engine 与 Substance 3D Painter 的固有色、标准棚受光与目标光照受光三组实拍对照](docs/images/v1.0/shared/ue_painter_model_comparison.png)](docs/images/v1.0/shared/ue_painter_model_comparison.png)

> **诚实渲染说明**：Substance 3D Painter 视口与 UE5 Lumen / 延迟渲染对间接光、反射与高光波瓣的计算存在差异。同步环境球用于提供准确的主光方向、色温与明暗绘制参考，最终视觉定版请始终以 UE5 目标关卡为准。

---

## 商业正式版（`v1.0.0+`）vs 早期预览版（`v0.2.0` 已停更）

| 对比维度 | 早期预览版（[`v0.2.0`](https://github.com/Elviszhuoyu/LookDevSuite/releases/tag/v0.2.0)） | 商业正式版（[`v1.0.0+`](https://zhuoyulabs.gumroad.com/)） |
| --- | --- | --- |
| **维护与更新状态** | 已冻结归档，**停止更新与维护** | 持续维护，包含 `v1.x` 全周期更新与 UE 新版本适配 |
| **UE 版本支持与原生图标** | 早期纯 Python 原型，无品牌工具栏图标 | 极简 Editor C++ 壳 + 原创品牌工具栏图标；直售预编译覆盖 **UE 5.3.2 / 5.6.1 / 5.7.4 / 5.8.4**，免 Visual Studio 开箱即用 |
| **正式关卡与游戏打包安全** | 未做全量瞬态与打包隔离验证 | 全量 `RF_Transient` 防污染（`Ctrl+S` 零引用）、Commandlet Cook 守卫、已实机通过 Win64 `Development` / `Shipping` 打包（0 错误 0 警告）并附工作室 CI 方案 |
| **场景诊断与快捷拍** | 基础场景摘要与手动机位 | 新增 6 项实时渲染管线只读诊断同卡展示、一键三视图 / 四视图 / 六视图快捷拍 |
| **中英双语与高分屏** | 单语种早期界面 | UE 主控台、Painter 伴侣、HTML 审图台与安装助手全栈中英双语自适应，精修 150% DPI 窄停靠排版 |
| **安装与卸载体验** | 早期预览安装包 | 升级版原生轻量 C# WPF 双端一键安装 / 升级 / 卸载助手（自动匹配 UE 版本投放 DLL + 保留 `Manual_Payload` 手动包与 `SHA256SUMS`） |
| **技术支持与商用许可** | 按原样提供，无售后支持 | 官方邮件与 GitHub Issues 支持（工作日 48 小时内响应），附规范个人 / 团队商用许可 |

---

## 兼容范围、获取方式与游戏打包安全

[![UE 5.6.1 / 5.7.4 / 5.8.4 预编译工具栏原生品牌图标实机验证与游戏打包零污染架构说明](docs/images/v1.0/zh/09_Compatibility_Direct.png)](docs/images/v1.0/zh/09_Compatibility_Direct.png)

| 宿主 | `v1.0.0` 验证范围 |
| --- | --- |
| **Unreal Engine 5.3.2、5.6.1、5.7.4、5.8.4**（Win64 Editor） | 直售完整包内置上述 4 个版本的预编译 Win64 Editor 模块（免 VS 编译，母版资产由 UE 5.3 保存以保证向前兼容）。 |
| **Substance 3D Painter 11.0.3**（Windows） | 伴侣插件使用宿主自带 Python 与 PySide6，零第三方 pip 依赖。 |

### 获取方式
- **商业正式版 `v1.0.0`（持续更新 + 售后）**：前往 **[Zhuoyu Labs Gumroad 官方商店](https://zhuoyulabs.gumroad.com/)** 获取（包含四版 UE 预编译模块、WPF 一键双端安装助手、Painter 伴侣插件、手动安装兜底包与 `SHA256SUMS`）。详细安装与工作室无插件 CI 配置见 [安装指南](INSTALL.md)。
- **旧版预览体验（已停止维护）**：如想先体验早期工作流原型，可前往 [v0.2.0 Release 页面](https://github.com/Elviszhuoyu/LookDevSuite/releases/tag/v0.2.0) 下载历史预览包。该版本不再接收功能更新、新版 UE 适配或问题排查。

---

## 售后支持、生态协同与版权声明

- **问题反馈与支持**：请在本仓库提交 [GitHub Issue](https://github.com/Elviszhuoyu/LookDevSuite/issues)，或发送邮件至 `elvis_zhuoyu@outlook.com`（附上 UE 精确版本、Painter 版本、获取渠道与报错日志；工作日 48 小时内响应）。常见排查请先查阅 [FAQ 与已知限制](docs/FAQ_AND_SUPPORT.md) 及 [更新日志](CHANGELOG.md)。
- **与 DCC-AssetForge 协同**：[DCC-AssetForge](https://github.com/Elviszhuoyu/DCC-AssetForge) 负责模型与贴图的跨软件规范交接，LookDevSuite 负责看光、质检与审图交付；两套工具独立安装，可按需通过现有接口将 UE 资产一键送入标准棚。
- **版权与许可**：LookDevSuite 为版权所有软件（All Rights Reserved），非 MIT / GPL 开源项目。商业版授权范围以对应官方商店条款为准，本仓库仅公开文档、更新记录与经脱敏的实机展示素材。

开发者 **卓雨 / Elviszhuoyu** · [Zhuoyu Labs](https://work.zhuoyulabs.com)
