<p align="center"><img src="docs/images/lookdevsuite.png" width="72" height="72" alt="LookDevSuite icon"></p>

<h1 align="center">LookDevSuite</h1>

<p align="center"><strong>Paint with a lighting reference from Unreal. Review texture changes back in Unreal.</strong><br>A lighting, material QA, and review workbench for artists and technical artists.</p>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

<p align="center"><a href="#toolkit">Toolkit</a> · <a href="#quick-start">Quick start</a> · <a href="#compatibility">Compatibility</a> · <a href="INSTALL.en.md">Installation guide</a></p>

## See the material in a neutral studio

Under a new light, it can be hard to tell whether a change came from the texture or the scene. LookDevSuite gives you an 18% gray studio, quick access to material channels, and a fixed camera for before-and-after review. When you return to painting, bring the current Unreal environment into Painter as a lighting reference.

[![Real Unreal and Painter captures showing eight swatches above a chrome sphere and a diffuse sphere](docs/images/studio-calibration.png)](docs/images/studio-calibration.png)

The studio comparison was captured in Unreal Engine 5.3.2 and Substance 3D Painter. The top row shows unlit color swatches. The spheres use the same softbox environment, with the optional studio preview enabled manually in Painter. The chrome sphere shows where the lights reflect. The diffuse sphere shows the falloff. Highlight shapes, reflections, and indirect lighting vary by renderer. Review the final look in the target Unreal level.

## Toolkit

### Lighting presets

Place the model in the **18% gray studio**. Start with neutral light to judge base color and material definition, then try morning, midday, overcast, or night rim light. Rotate the lights to see how the highlights travel over the surface. Return to the original level when you are done.

### Material QA

Switch from the lit view to **BaseColor, Roughness, or Metallic** to isolate a problem. Use Zebra to flag bright highlights and False Color to see exposure levels. Texture Audit brings warnings to the top and lets you expand each material slot to inspect its settings and source files.

### Capture and review

Capture the model before editing. After exporting your updated textures, reimport them in Unreal and capture a second frame from the same camera. Compare the images side by side. For team review, batch capture your views and use the browser-based review desk to switch between images and check the luma waveform.

### Unreal ↔ Painter sync

Capture the environment at the model's position in Unreal and send it to Painter as a reference. Painter keeps the project's color management, and you can restore the previous environment. After painting, review the updated material in the target Unreal level.

## Quick start

The v0.1.0 installer will be available under [Releases](https://github.com/Elviszhuoyu/LookDevSuite/releases) when the download is published.

1. Extract the Windows release. Close the hosts and use the setup assistant to choose installation locations, or copy the folders in `Payload` by hand. [Installation guide](INSTALL.en.md)
2. Enable LookDevSuite in Unreal under **Edit → Plugins**, reopen the project, and open the panel from the toolbar. Enable `LookDev_SP_Sync` from Painter's **Python** menu.
3. Select a model in the Unreal Outliner and open the studio. Check BaseColor, then return to the lit view. The sync tab sends the current environment to Painter.

## Compatibility

| Host | Verification scope |
| --- | --- |
| Unreal Engine 5.3.2 | Primary test version. Content and Python, with no C++ compilation for the plug-in. |
| Unreal Engine 5.6 / 5.8 | Read-only compatibility scope. Master plug-in assets are saved in UE 5.3. |
| Substance 3D Painter 11.0.3 | Tested companion plug-in version. Uses Python and Qt provided by Painter. |

## Working with DCC-AssetForge

DCC-AssetForge hands off models and textures. LookDevSuite helps artists check lighting and materials and record changes. Each tool is installed independently. AssetForge can optionally send an Unreal asset to the LookDevSuite studio through the existing interface. [DCC-AssetForge](https://github.com/Elviszhuoyu/DCC-AssetForge)

Developed by **卓雨 / Elviszhuoyu** · [Zhuoyu Labs](https://work.zhuoyulabs.com)
