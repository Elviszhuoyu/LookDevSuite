<p align="center"><img src="docs/images/lookdevsuite.png" width="72" height="72" alt="LookDevSuite icon"></p>

<h1 align="center">LookDevSuite v1.0.0</h1>

<p align="center"><strong>Paint with live Unreal lighting reference. Inspect materials and deliver review sheets back in Unreal.</strong><br>An Unreal Engine 5 lighting studio, real-time PBR QA, batch review, and Substance 3D Painter sync workbench.</p>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

<p align="center">
  <a href="https://zhuoyulabs.gumroad.com/"><strong>Get v1.0.0 on Gumroad</strong></a> ·
  <a href="docs/SHOWCASE.en.md">Full Gallery</a> ·
  <a href="INSTALL.en.md">Install & CI Guide</a> ·
  <a href="docs/FAQ_AND_SUPPORT.md">FAQ & Support</a> ·
  <a href="https://github.com/Elviszhuoyu/LookDevSuite/issues">Issues</a>
</p>

> [!NOTE]
> **Repository & Edition Notice**
> - This repository serves as the official documentation portal, changelog, and issue tracker for **LookDevSuite**. Starting with **`v1.0.0`**, LookDevSuite is distributed commercially via **[Zhuoyu Labs on Gumroad](https://zhuoyulabs.gumroad.com/)** (Fab listing in preparation).
> - **Want to try the legacy preview first?** The archived early Python-only preview remains available on [GitHub Releases (`v0.2.0`)](https://github.com/Elviszhuoyu/LookDevSuite/releases/tag/v0.2.0) (with its original page snapshot preserved on the [`legacy/v0.2-preview`](https://github.com/Elviszhuoyu/LookDevSuite/tree/legacy/v0.2-preview) branch). Please note that **`v0.2.0` is frozen and no longer maintained**, and does not include v1.0's prebuilt UE 5.3–5.8 binaries, custom toolbar icons, full bilingual UI, packaging-safe hardening, or official support.

[![LookDevSuite v1.0 cover showing the 4-tab neutral charcoal sidebar alongside a real UE 5.3.2 18% gray studio capture](docs/images/v1.0/en/01_Hero_Cover.png)](docs/images/v1.0/en/01_Hero_Cover.png)

## All 4 Tabs Expanded

LookDevSuite unifies studio lighting, DaVinci-inspired material inspection, 3D camera batch capture, and Unreal-to-Painter lighting sync inside one neutral-charcoal (`R = G = B`) dockable workbench. It automatically adapts to your Windows UI language (**English / Simplified Chinese**) with live in-panel toggling, engineered to stay crisp at both 100% and 150% DPI narrow docking.

[![All 4 tabs of LookDevSuite v1.0 expanded side by side: Studio & Pipeline, Inspect, 3D Camera Capture, and Unreal to Painter Sync](docs/images/v1.0/en/02_All_4_Tabs_Workbench.png)](docs/images/v1.0/en/02_All_4_Tabs_Workbench.png)

1. **Studio & Pipeline**: One-click 18% linear neutral gray studio, 6 locked-EV100 lighting presets, 360° light orbit, and a live scene rating + 6-row render pipeline readback card.
2. **Inspect**: EV100 exposure bracketing, real-time PBR albedo & semi-metal validator, Zebra overexposure, IRE False Color, Value, Silhouette, and isolated BaseColor / Roughness / Metallic / Normal / AO channel buffers.
3. **Capture**: Interactive 3D camera stage with live UE viewport sync, 1-click 3-View / 4-View / 6-View presets, non-blocking async batch capture, and standalone interactive HTML review sheets.
4. **Sync & Review**: Transient light probe capture at your selected model's world position (auto-hides selection to prevent self-occlusion), 16-bit HDR push to Substance 3D Painter, per-slot Texture Audit, Before/After locked-camera comparison, and open EnvKit export.

---

## Core Workflow Overview

### 1. Calibrated 18% Gray Studio & Render Pipeline Readback

Evaluate base color, roughness breakup, and specular response consistently across **6 calibrated presets** (Neutral Studio, Morning Light, Midday Sun, Overcast Diffused, Sunset Warm, Night Rim) with manual `EV100` exposure locked and vignette/chromatic aberration disabled. Return to your production level cleanly without modifying your maps.

[![Real Unreal Engine 5.3.2 capture across 6 calibrated lighting presets with manual EV100 locked](docs/images/v1.0/en/03_Lighting_Presets.png)](docs/images/v1.0/en/03_Lighting_Presets.png)

Inside any production level, inspect both scene lighting health (rating, sky IBL, per-light toggles) and active engine render pipeline settings (**Shading Path, Global Illumination, Reflections, Ray Tracing, Shadows & AA, Exposure**) in a single read-only card.

[![Scene lighting score and 6-row live Unreal Engine render pipeline readback card](docs/images/v1.0/en/04_Scene_Pipeline.png)](docs/images/v1.0/en/04_Scene_Pipeline.png)

### 2. Real-Time Material & Exposure QA

Switch instantly between **Lit Reference**, **PBR Albedo & Metallic Validator**, **Zebra Overexposure**, **IRE False Color**, and material GBuffer passes — with zero shader recompilation. Every inspection volume spawned in production levels is `RF_Transient`, writing **zero** `/LookDevSuite/` references when saving (`Ctrl+S`).

[![Side-by-side capture of Lit, PBR Albedo Validator, Zebra Overexposure, and IRE False Color in Unreal Engine](docs/images/v1.0/en/05_Inspect_Modes.png)](docs/images/v1.0/en/05_Inspect_Modes.png)

### 3. 3D Camera Stage & Standalone HTML Review Desk

Drag camera markers on the interactive 3D stage to steer the Unreal viewport live, switch between **3-View / 4-View / 6-View** layouts in one click, or save reusable custom camera sets. Async Slate post-tick capture shoots **Lit + PBR + Zebra** passes up to 2K without freezing the editor.

[![Interactive 3D Camera Stage with 3-View/4-View/6-View presets and synchronized Lit/PBR batch captures](docs/images/v1.0/en/06_3D_Camera_Stage.png)](docs/images/v1.0/en/06_3D_Camera_Stage.png)

Each batch generates a self-contained offline **`lookdev_report.html`**. Share the folder with Art Directors, leads, or clients — **no Unreal Engine installation required** to toggle passes, zoom in Lightbox, wipe-compare, inspect Luma Waveform & RGB Parade scopes, toggle watermarks, or switch UI language between EN and 中文.

[![Standalone browser review desk lookdev_report.html with pass toggles, lightbox zoom, and scopes](docs/images/v1.0/en/07_HTML_Review_Desk.png)](docs/images/v1.0/en/07_HTML_Review_Desk.png)

### 4. Live Unreal Engine → Substance 3D Painter Lighting & Color Sync

Capture a 16-bit floating-point HDR panorama (`RTF_RGBA16f`) from your active Unreal level and send it directly to the included **Substance 3D Painter** companion plugin (`LookDev_SP_Sync`). Environments load as **temporary session resources** (zero Shelf pollution), automatically preserve active **OCIO** configurations (or apply native ACES tone mapping on standard sRGB projects), and restore your previous environment in one click.

[![Real Unreal Engine 5.3.2 and Substance 3D Painter swatch and sphere comparison alongside the Painter sync card](docs/images/v1.0/en/08_UE_To_Painter_Sync.png)](docs/images/v1.0/en/08_UE_To_Painter_Sync.png)

Side-by-side real captures using the exact same texture set across **BaseColor**, **18% Neutral Studio lighting**, and **Target Unreal Level lighting** in Unreal Engine and Substance 3D Painter:

[![Unreal Engine vs Substance 3D Painter comparison across BaseColor, Studio lighting, and Target Level lighting with the same texture set](docs/images/v1.0/shared/ue_painter_model_comparison.png)](docs/images/v1.0/shared/ue_painter_model_comparison.png)

> **Honest Renderer Note**: Substance 3D Painter's viewport and Unreal Engine's Deferred/Lumen renderer handle indirect bounce, specular lobes, and tone mapping differently. Synced HDRI provides an accurate lighting direction, color temperature, and value reference while painting — always perform final visual sign-off inside your target Unreal level.

---

## Commercial Release (`v1.0.0+`) vs. Legacy Preview (`v0.2.0` Frozen)

| Area | Legacy Preview ([`v0.2.0`](https://github.com/Elviszhuoyu/LookDevSuite/releases/tag/v0.2.0)) | Commercial Release ([`v1.0.0+`](https://zhuoyulabs.gumroad.com/)) |
| --- | --- | --- |
| **Maintenance & Updates** | Frozen & archived (**discontinued**, no updates) | Actively maintained, includes all `v1.x` updates and new UE version support |
| **UE Builds & Native Icons** | Early Python-only prototype, no custom toolbar icons | Minimal Editor-only C++ module + crisp multi-res brand toolbar icons; prebuilt Win64 binaries for **UE 5.3.2, 5.6.1, 5.7.4, and 5.8.4** (zero Visual Studio required) |
| **Production & Packaging Safety** | Not hardened or cook/package verified | Full `RF_Transient` protection (`0` map refs on `Ctrl+S`), headless Cook commandlet guard, verified Win64 `Development` & `Shipping` packaging (`0` errors, `0` studio assets in `.pak`), plus studio CI guide |
| **Diagnostics & Quick Views** | Basic level summary and manual sets | Live 6-row Render Pipeline readback card + 1-click 3-View / 4-View / 6-View presets |
| **Bilingual UI & High DPI** | Single-language early UI | Auto-adaptive **EN / 中文** across UE console, Painter companion, HTML report, and installer; tuned for 100% & 150% DPI narrow docking |
| **Setup & Rollback** | Early preview installer | Upgraded lightweight C# WPF bilingual Setup Assistant (auto-matches UE version DLLs + backup/uninstall + `Manual_Payload/` + `SHA256SUMS`) |
| **Support & Licensing** | As-is preview, unsupported | Official email & GitHub Issues support (48 business hours target) with clear Individual / Studio licensing |

---

## Compatibility, Availability & Packaging Safety

[![Prebuilt Win64 toolbar icon verification across UE 5.6.1, 5.7.4, and 5.8.4 with packaging-safe architecture summary](docs/images/v1.0/en/09_Compatibility_Direct.png)](docs/images/v1.0/en/09_Compatibility_Direct.png)

| Host | Verified Scope (`v1.0.0`) |
| --- | --- |
| **Unreal Engine 5.3.2, 5.6.1, 5.7.4, 5.8.4** (Win64 Editor) | Direct Win64 Edition ships matched prebuilt Win64 Editor modules for all 4 builds (no Visual Studio needed; master assets authored in UE 5.3 for forward compatibility). |
| **Substance 3D Painter 11.0.3** (Windows) | Companion plugin runs on Painter's built-in Python + PySide6 with zero third-party `pip` dependencies. |

### Where to Get LookDevSuite
- **Commercial Release `v1.0.0` (Maintained + Support)**: Available now at **[Zhuoyu Labs on Gumroad](https://zhuoyulabs.gumroad.com/)** (includes prebuilt UE 5.3–5.8 Win64 binaries, WPF Setup Assistant, Painter companion, `Manual_Payload/`, and `SHA256SUMS`). See the [Installation & Studio CI Guide](INSTALL.en.md) for deployment details.
- **Legacy Preview (`v0.2.0` — Unsupported)**: If you want to explore the earlier Python prototype first, you can still download it from the [v0.2.0 Release page](https://github.com/Elviszhuoyu/LookDevSuite/releases/tag/v0.2.0). It is frozen and no longer receives bug fixes, newer UE updates, or support.

---

## Support, Ecosystem & License

- **Support & Bug Reports**: Open an issue in [GitHub Issues](https://github.com/Elviszhuoyu/LookDevSuite/issues) or email `elvis_zhuoyu@outlook.com` (please include your exact UE version, Painter version, edition, and relevant logs; response target: within 48 business hours). Check [FAQ & Known Limitations](docs/FAQ_AND_SUPPORT.md) and [Changelog](CHANGELOG.md) first.
- **Working with DCC-AssetForge**: [DCC-AssetForge](https://github.com/Elviszhuoyu/DCC-AssetForge) handles clean model/texture handoff, while LookDevSuite handles lighting, material QA, and review delivery. Both install independently and integrate via the existing studio entry interface.
- **Copyright & License**: LookDevSuite is proprietary software (**All Rights Reserved**, not MIT/GPL open source). Commercial usage rights follow the license terms of the store where it is purchased. This public repository hosts documentation, release notes, and sanitized showcase media only.

Developed by **Elviszhuoyu (卓雨)** · [Zhuoyu Labs](https://work.zhuoyulabs.com)
