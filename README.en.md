<p align="center"><img src="docs/images/lookdevsuite.png" width="64" height="64" alt="LookDevSuite icon"></p>

<h1 align="center">LookDevSuite</h1>

<p align="center"><strong>Light, check, and frame materials in Unreal. Bring the scene lighting into Painter.</strong></p>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

<p align="center"><a href="https://github.com/Elviszhuoyu/LookDevSuite/releases/tag/v0.2.0"><strong>Download v0.2.0 for Windows</strong></a> · <a href="INSTALL.en.md">Installation guide</a> · <a href="docs/SHOWCASE.en.md">Workflow gallery</a></p>

[![A narrow Environment panel beside the default 18% gray studio, with the color chart cube and four material spheres](docs/images/v0.2/studio-default-overview.png)](docs/images/v0.2/studio-default-overview.png)

## Toolkit

### Lighting presets

Select a model and open the studio. Start with neutral lighting to check base color and highlights, then try morning, overcast, or night rim light. Return to the target level to see how the material reads in context.

[![Lighting presets and the same model under studio and target lighting](docs/images/v0.2/lighting-presets.png)](docs/images/v0.2/lighting-presets.png)

### Material QA

Use PBR warnings to check reflectance. Switch to Zebra or False Color to check exposure. Inspect BaseColor, Roughness, Metallic, and Normal individually, or check the textures by material slot.

[![Lit, PBR warning, and False Color views from the same Unreal camera, alongside the QA controls](docs/images/v0.2/material-inspection.png)](docs/images/v0.2/material-inspection.png)

### Capture and review

Drag a yellow camera on the 3D stage and follow the framing in Unreal. Save the angles you use often as a camera set. Choose a frame and review passes, then batch capture and open the report in your browser.

[![The 3D camera stage, live viewport toggle, and the resulting Unreal framing](docs/images/v0.2/live-camera-stage.png)](docs/images/v0.2/live-camera-stage.png)

Open any view, drag the wipe to compare Lit with a captured QA pass, or use the Luma and RGB scopes to inspect the whole frame. A 3:4 frame suits characters and tall props. The 2K setting uses a 2,048-pixel long edge. [See the capture and review workflow](docs/SHOWCASE.en.md#frame-capture-and-review)

[![The browser report with five views and the inspection passes captured for each](docs/images/v0.2/batch-gallery.png)](docs/images/v0.2/batch-gallery.png)

[![Full-screen review with a luma waveform, RGB parade, and full-frame exposure statistics](docs/images/v0.2/report-scopes.png)](docs/images/v0.2/report-scopes.png)

### Unreal ↔ Painter sync

In Unreal's Sync tab, capture and send the environment to Painter. In Painter's LookDev Sync panel, click Refresh, then Sync UE Environment Lighting. Use Restore Previous Environment to switch back.

[![The environment capture button in Unreal and the refresh, sync, and restore controls in Painter’s LookDev Sync panel](docs/images/v0.2/painter-sync.png)](docs/images/v0.2/painter-sync.png)

Sync preserves the Painter project's color settings.

[![The same textured model in Unreal and Painter, compared in BaseColor, studio lighting, and target lighting](docs/images/v0.2/painter-comparison.png)](docs/images/v0.2/painter-comparison.png)

The comparisons use the same 8-bit BaseColor textures. Highlights, reflections, and indirect light vary by renderer. Check the final look in the target Unreal level.

To review texture edits, reimport them in Unreal and return to the original camera.

## Quick start

1. Download the [Windows ZIP](https://github.com/Elviszhuoyu/LookDevSuite/releases/download/v0.2.0/LookDevSuite-v0.2.0-Win64.zip) and [SHA-256 checksum](https://github.com/Elviszhuoyu/LookDevSuite/releases/download/v0.2.0/LookDevSuite-v0.2.0-Win64.zip.sha256).
2. Close Unreal and Painter. Extract the full ZIP and run `LookDevSuite-Setup.exe`, or copy the folders under `Payload` by hand. [Installation guide](INSTALL.en.md)
3. Open LookDevSuite from the Unreal toolbar. Enable `LookDev_SP_Sync` from Painter's **Python** menu.

## Compatibility

| Host | Scope |
| --- | --- |
| Unreal Engine 5.3.2 | Primary development and test version. The plugin requires no C++ compilation. |
| Unreal Engine 5.6 / 5.8 | Read-only compatibility. Master plugin assets are saved in UE 5.3. |
| Substance 3D Painter 11.0.3 | Environment sync uses Painter's built-in Python and Qt. |

## About and licensing

LookDevSuite and DCC-AssetForge install independently. LookDevSuite provides an entry point for sending an Unreal asset into the studio. [DCC-AssetForge](https://github.com/Elviszhuoyu/DCC-AssetForge)

The installer includes the files needed to run the tools. See the bundled `NOTICE.md` for usage terms. This public repository contains documentation and prepared screenshots.

Developed by **卓雨 / Elviszhuoyu** · [Zhuoyu Labs](https://work.zhuoyulabs.com)
