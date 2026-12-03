# LookDevSuite v1.0.0 — FAQ, Known Limitations & Support

> **Language**: [English](#english) · [简体中文](#简体中文)  
> **Author**: Zhuoyu Labs · Elviszhuoyu (`https://work.zhuoyulabs.com`)  
> **Support**: `elvis_zhuoyu@outlook.com` · `https://github.com/Elviszhuoyu/LookDevSuite/issues` (Response target: within 48 business hours)

---

## English

### Frequently Asked Questions

#### 1. Does LookDevSuite affect my packaged game builds or pollute my production maps?
**No.** LookDevSuite is strictly an **Editor-only** tool:
- Its minimal C++ module (`LookDevSuiteEditor`) is declared as `"Type": "Editor"` with zero Runtime/Game modules.
- All required built-in Unreal plugins (`PythonScriptPlugin`, `EditorScriptingUtilities`, `HDRIBackdrop`, `WebBrowserWidget`) are scoped to `"TargetAllowList": ["Editor"]`.
- Every temporary helper spawned inside your production levels (inspection post-process volume, light probe, calibration rig, scale reference) is created as `RF_Transient` and skipped by Unreal when saving (`Ctrl+S` writes `0` references to `/LookDevSuite/`).
- The startup Python hook automatically skips headless commandlets (`-run=Cook`), so default Unreal Engine packaging (`Development` and `Shipping`) completes cleanly with `0` errors and `0` LookDevSuite studio/inspect content inside `.pak`.

#### 2. Do I need Visual Studio to install LookDevSuite?
- **Fab Edition**: No. Install directly via the **Epic Games Launcher** (Epic cloud-compiles binaries for supported UE versions).
- **Direct Win64 Edition (Gumroad / ArtStation / Domestic)**: No, as long as you use one of the prebuilt UE versions (**5.3.2, 5.6.1, 5.7.4, or 5.8.4**). The included Windows Setup Assistant automatically matches your engine version and deploys the prebuilt DLL.

#### 3. Why does Windows SmartScreen warn when opening `LookDevSuite-Setup.exe` (Direct Edition)?
v1.0 is an independent release without a commercial EV code-signing certificate yet, so Windows SmartScreen may show an "Unknown Publisher" prompt on first launch. You can verify every file against the included `SHA256SUMS` manifest, or bypass the installer completely by copying the plugin folders from `Manual_Payload/`.

#### 4. Will the Substance 3D Painter viewport match Unreal Engine 100% identically?
**No — and we state this upfront.** Substance 3D Painter's IBL viewport renderer and Unreal Engine's Deferred/Lumen renderer handle indirect lighting, reflections, and specular lobes differently. LookDevSuite's live HDRI sync gives you an accurate **lighting direction, color temperature, and value reference** while painting. Always perform final look sign-off inside your target Unreal Engine level.

#### 5. Does LookDevSuite modify my Substance 3D Painter Shelf or overwrite my OCIO config?
**No.** Environments pushed to Painter are imported via `import_session_resource(..., Usage.ENVIRONMENT)` as temporary session resources, never polluting your permanent Shelf. If your Painter project uses **OCIO**, LookDevSuite detects it and preserves your OCIO color management without overriding it.

#### 6. How do I switch between English and Chinese?
LookDevSuite automatically matches your Windows display language on first launch (English on non-Chinese Windows, Simplified Chinese on Chinese Windows). You can switch live anytime using the **EN / 中** button in the top-right header; your preference is saved automatically across sessions.

---

### Known Limitations (v1.0.0)

1. **Windows 64-bit Editor Only**: Tested on Windows 10/11 x64. macOS and Linux are not currently supported.
2. **Painter Environment Sliders**: Substance 3D Painter 11.0.3's Python/JS API does not expose environment exposure or rotation setters; therefore, LookDevSuite pre-bakes longitude alignment and exposure gain into the exported HDR on the Unreal side.
3. **UE 5.4 / 5.5 in Direct Edition**: Prebuilt Win64 DLLs in the v1.0.0 Direct package cover **UE 5.3.2, 5.6.1, 5.7.4, and 5.8.4** (full C++ source is included for custom builds).

---

### Bug Reports & Support Checklist

When contacting `elvis_zhuoyu@outlook.com` or opening an issue at `https://github.com/Elviszhuoyu/LookDevSuite/issues`, please include:
1. Unreal Engine exact version (e.g., `5.6.1`) and channel (`Fab` or `Direct`).
2. Substance 3D Painter version (if reporting a sync issue) and whether OCIO is enabled.
3. Steps to reproduce + relevant lines from `Saved/Logs/` (feel free to redact private project paths).

---

## 简体中文

### 常见问题

#### 1. LookDevSuite 会影响我的正式游戏打包或污染关卡吗？
**不会。** LookDevSuite 严格限定为编辑器端工具：
- 唯一的极简 C++ 模块（`LookDevSuiteEditor`）声明为 `"Type": "Editor"`，无任何 Runtime/Game 模块；
- 全部官方插件依赖（`PythonScriptPlugin`、`EditorScriptingUtilities`、`HDRIBackdrop`、`WebBrowserWidget`）均限定 `"TargetAllowList": ["Editor"]`；
- 正式关卡中生成的质检体积、采光探针、临时色卡与比例参考全部采用 `RF_Transient` 瞬态对象，按 `Ctrl+S` 保存关卡写入 **0 条** `/LookDevSuite/` 引用；
- `init_unreal.py` 启动脚本自动识别无头 Commandlet（`-run=Cook`）并跳过 UI 注册，已在 UE 5.3 实机通过默认 Win64 `Development` 与 `Shipping` 打包（0 错误、0 警告，`.pak` 零棚景/质检资源污染）。

#### 2. 安装 LookDevSuite 需要装 Visual Studio 吗？
- **Fab 版**：不需要，直接通过 Epic Games Launcher 安装官方云端编译好的版本。
- **Direct Win64 直售版（Gumroad / 国内）**：使用预编译覆盖版本（**UE 5.3.2 / 5.6.1 / 5.7.4 / 5.8.4**）时**不需要** Visual Studio，双击安装助手即可按引擎版本自动投放对应 DLL。

#### 3. 直售版安装助手 `LookDevSuite-Setup.exe` 触发 Windows SmartScreen 提示怎么办？
v1.0 为独立开发者首发版本，暂未购买商业 EV 代码签名证书，首次运行可能弹出“未知发布者”提示。你可以对照压缩包内的 `SHA256SUMS` 校验文件完整性，或直接从 `Manual_Payload/` 目录手动复制安装，全程无需运行 `.exe`。

#### 4. Substance Painter 同步后的画面能 1:1 完全等同于 UE5 Lumen 吗？
**不能。** Painter 视口与 UE5 Lumen/延迟渲染对间接光、反射与高光波瓣的计算方式不同。实景抓光推送用于为你提供准确的**主光方向、色温与明暗关系绘制参考**，最终视觉定版请始终以 UE5 目标关卡为准。

#### 5. 推送环境球会弄乱我的 Painter 资产库或覆盖 OCIO 色彩配置吗？
**不会。** 插件使用临时会话资源接口导入环境球，不会写入永久 Shelf；若当前工程启用了 **OCIO**，插件会自动检测并温和提示「已由 OCIO 接管」，绝不强行覆盖。

#### 6. 如何切换中英文界面？
首次启动自动跟随 Windows 系统显示语言（中文系统默认中文，非中文系统默认英文），也可随时点击面板右上角 **EN / 中** 一键热切并自动记住偏好。

---

### 已知限制（v1.0.0）
1. 目前仅支持 **Windows 10/11 64 位** 编辑器环境，暂不支持 macOS / Linux。
2. Substance 3D Painter 11.0.3 Python/JS API 不提供环境旋转与曝光写入接口，因此方位对齐与曝光增益已在 UE 导出 `.hdr` 时预烘焙完成。
3. 直售包 v1.0.0 预编译覆盖 **UE 5.3.2 / 5.6.1 / 5.7.4 / 5.8.4**（源码完整保留，其他版本可自行使用 Visual Studio 编译或通过 Fab 获取）。

---

### 售后与问题反馈
联系 `elvis_zhuoyu@outlook.com` 或前往 `https://github.com/Elviszhuoyu/LookDevSuite/issues`（工作日 48 小时内响应），建议附上：
1. Unreal Engine 精确版本号与购买渠道（Fab / Gumroad / 国内直售）；
2. 若涉及 Painter 同步，请注明 Painter 版本与是否开启 OCIO；
3. 复现步骤与 `Saved/Logs/` 中的相关报错片段。
