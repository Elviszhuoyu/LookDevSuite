<p align="center"><img src="docs/images/lookdevsuite.png" width="72" height="72" alt="LookDevSuite icon"></p>

<h1 align="center">LookDevSuite</h1>

<p align="center"><strong>Check materials in Unreal, bring the lighting into Painter, and review your edits from the same camera.</strong><br>A lighting, material QA, and review workbench for artists and technical artists.</p>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

<p align="center"><a href="https://github.com/Elviszhuoyu/LookDevSuite/releases/tag/v0.1.0"><strong>Download v0.1.0 for Windows</strong></a> · <a href="INSTALL.en.md">Installation guide</a> · <a href="#toolkit">See it in use</a> · <a href="#compatibility">Compatibility</a></p>

## Toolkit

### Lighting presets

Select your model and open the **18% gray studio**. Start under the neutral preset to check diffuse response and highlights. Switch to morning, overcast, or night rim light to see what happens as the lighting changes. Return to the target level to check the final look.

[![The actual Unreal lighting controls, with the same model in a neutral studio and target lighting](docs/images/lighting-workflow.png)](docs/images/lighting-workflow.png)

### Material QA

Switch between Lit, PBR validation, and False Color from the QA tab. In the example, PBR validation marks a reflectance warning on the visor, while False Color shows exposure across the surface. Inspect BaseColor, Roughness, Metallic, and Normal individually, or expand a material slot in Texture Audit.

[![The Unreal material QA controls with Lit, PBR validation, and False Color captures from one camera](docs/images/inspection-workflow.png)](docs/images/inspection-workflow.png)

### Capture and review

Frame the model and record a before image. Export your changes from Painter over the source textures, then reimport and capture the after image. The two views use the same camera. In the example, a cyan stroke appears on the top rim of the helmet after reimport, in both the studio and target lighting. For team review, batch capture views and open the browser-based review desk.

[![The actual before-and-after review controls and reimport results under target lighting](docs/images/review-workflow.png)](docs/images/review-workflow.png)

### Unreal ↔ Painter sync

Capture the environment in Unreal and send it to Painter. In the Painter panel, click Refresh, then sync the UE environment to use it as a painting reference. The project's color settings are preserved, and you can restore the previous environment.

[![The capture button in Unreal and sync button in Painter, shown in workflow order](docs/images/sync-workflow.png)](docs/images/sync-workflow.png)

This example uses the same 8-bit BaseColor textures in both apps. Start with the unlit BaseColor pair, then compare the neutral studio and target lighting. Highlights, reflections, and indirect light vary by renderer. Review the final material in the target Unreal level.

[![Three actual Unreal and Painter comparisons showing BaseColor, neutral studio lighting, and target lighting](docs/images/material-lighting-comparison.png)](docs/images/material-lighting-comparison.png)

[See the studio color chart and chrome and diffuse sphere comparison](docs/images/studio-calibration.png)

## Quick start

1. Download the Windows ZIP and SHA-256 file from the [v0.1.0 release](https://github.com/Elviszhuoyu/LookDevSuite/releases/tag/v0.1.0).
2. Close Unreal and Painter. Extract the full ZIP and run `LookDevSuite-Setup.exe`, or copy the folders under `Payload`. [Installation guide](INSTALL.en.md)
3. Open LookDevSuite from the Unreal toolbar. Enable `LookDev_SP_Sync` from Painter's **Python** menu.

## Compatibility

| Host | Verification scope |
| --- | --- |
| Unreal Engine 5.3.2 | Primary test version. Content and Python plug-in, with no C++ compilation. |
| Unreal Engine 5.6.1 / 5.8.4 | Read-only editor verification. Master plug-in assets are saved in UE 5.3. |
| Substance 3D Painter 11.0.3 | Verified sync panel, using Python and Qt provided by Painter. |

## Working with DCC-AssetForge

DCC-AssetForge hands off models and textures. LookDevSuite helps artists check lighting and materials and record changes. Each tool installs independently. AssetForge can optionally send an Unreal asset to the LookDevSuite studio through the existing interface. [DCC-AssetForge](https://github.com/Elviszhuoyu/DCC-AssetForge)

Developed by **卓雨 / Elviszhuoyu** · [Zhuoyu Labs](https://work.zhuoyulabs.com)
