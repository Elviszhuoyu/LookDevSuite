# LookDevSuite workflow gallery

[Back to the home page](../README.en.md) · [简体中文](SHOWCASE.md) · [Download v0.2.0](https://github.com/Elviszhuoyu/LookDevSuite/releases/tag/v0.2.0)

## Check the material in both environments

Use neutral studio light to check the base color, roughness, and highlights. Then check the same material in its target level. PBR validation helps locate reflectance warnings, and False Color shows how brightness is distributed.

[![The same model under studio and target lighting](images/v0.2/lighting-presets.png)](images/v0.2/lighting-presets.png)
[![Lit and QA passes for the same view](images/v0.2/material-inspection.png)](images/v0.2/material-inspection.png)

## Frame, capture, and review

Drag a yellow camera on the 3D stage and watch the framing in Unreal. Save camera sets you want to reuse. Before capturing, choose a frame and select the QA passes you want to compare.

[![The 3D camera stage updating the Unreal view](images/v0.2/live-camera-stage.png)](images/v0.2/live-camera-stage.png)

Open the batch report to switch passes for each view. In the lightbox, the wipe compares two images from the same camera under the same lighting.

[![The browser report generated from multiple Unreal cameras](images/v0.2/batch-gallery.png)](images/v0.2/batch-gallery.png)
[![A lightbox wipe comparing Lit with a captured QA pass](images/v0.2/report-wipe.png)](images/v0.2/report-wipe.png)

Use Luma to see how brightness is distributed and the RGB scopes to inspect each channel. Exposure statistics include the studio backdrop.

[![Luma and RGB scopes alongside whole-frame exposure statistics](images/v0.2/report-scopes.png)](images/v0.2/report-scopes.png)

## Bring target lighting into Painter

Capture and send the environment from Unreal, then sync it in Painter. Start with BaseColor, then compare studio and target lighting. Both sides use the same model and textures.

[![The Unreal capture control and Painter environment sync](images/v0.2/painter-sync.png)](images/v0.2/painter-sync.png)
[![Unreal and Painter compared in BaseColor, studio lighting, and target lighting](images/v0.2/painter-comparison.png)](images/v0.2/painter-comparison.png)

Highlights, reflections, and indirect light vary by renderer. Check the final look in the target Unreal level.
