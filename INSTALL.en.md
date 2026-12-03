# Install LookDevSuite 1.0.0

[Back to the homepage](README.en.md) · [简体中文](INSTALL.md)

Close Unreal Editor and Substance 3D Painter. For Direct, extract the entire Windows ZIP, keep Setup next to `Payload`, and verify the SHA-256 checksum. For Fab, install the Unreal plug-in from the Epic Games Launcher and follow the two-step guide in the Painter companion ZIP.

## Use the setup assistant

Run **LookDevSuite-Setup.exe**. Choose a project or engine on the **Unreal Engine** page. Confirm the plug-ins folder on the **Substance 3D Painter** page. Choose **Install / Update Both**, review both locations, and confirm. To install one plug-in, use **Install / Update** on its tab. For a first install, start with one Unreal project. Check the destination and version shown in the installation receipt.

### Windows SmartScreen

Setup is unsigned. If Windows shows a SmartScreen prompt, first match the ZIP's SHA-256 against the official release. After verifying the source and checksum, you can choose **More info → Run anyway** for this installer. Manual installation is available when that option is restricted.

Chinese characters and spaces in folder names are supported. In OneDrive, download all package files before extracting. Move the extracted package to a local folder if Windows presents placeholders or links. Use manual installation to manage an existing directory junction.

`Install-LookDevSuite.ps1` calls the same assistant for scripted installs. Double-click the EXE for interactive setup. Upgrade and uninstall keep a recoverable copy of the previous plug-in and report its location.

## Install manually

### Unreal Engine

1. In the Direct ZIP, open the folder under `Manual_Payload/UE` that matches your engine's major and minor version, such as `5.3`. Find the `LookDevSuite` folder. Copy the whole folder into the project's `Plugins` folder, or into `Engine/Plugins/Marketplace` for an engine-wide installation.
2. Open the project and enable LookDevSuite under **Edit → Plugins**. Restart when Unreal prompts you.
3. Open **LookDevSuite** from the Unreal toolbar. Select its version in the header to open the About page.

Keep one installation of LookDevSuite available to each project. If the project and engine both have copies, choose the location you want to keep.

### Substance 3D Painter

1. Open the active plug-ins folder from **Python → Plugins Folder**. The default Windows location is **Documents → Adobe → Adobe Substance 3D Painter → python → plugins**.
2. Copy the whole `Manual_Payload/SP/LookDev_SP_Sync` folder from Direct or `LookDev_SP_Sync` from the Fab companion ZIP so its entry point is `plugins/LookDev_SP_Sync/__init__.py`.
3. Choose **Python → Reload Plugins Folder** and enable **LookDev_SP_Sync** in the Python menu.

## Game packaging and studio CI

- For personal projects, package your game as usual with LookDevSuite enabled. Its C++ module is Editor-only. Unreal skips temporary inspection volumes, light probes, and calibration helpers when saving production maps. Keep hard and soft references to `/LookDevSuite/` out of game maps, Blueprints, and materials. Keep the mount out of always-cook lists.
- For plug-in-free CI, install at engine level on artist workstations and keep enablement local. Engine-wide installation and enablement are separate. If the Editor writes an enabled entry into the `.uproject`, keep it in the artist's local copy so the version-controlled descriptor opens and cooks on CI without the plug-in. Validate on the actual build worker.
- If CI has LookDevSuite installed, add `/LookDevSuite` in **Packaging → Directories to never cook**, or use the following setting in the CI project's `Config/DefaultGame.ini`. Remove any runtime references to the mount first, then check the cook manifest and packaged contents.

```ini
[/Script/UnrealEd.ProjectPackagingSettings]
+DirectoriesToNeverCook=(Path="/LookDevSuite")
```

## Update and uninstall

Back up the previous plug-in folders before a manual update. For removal, disable the plug-in and close the host. Select the original installation in the assistant or move the relevant plug-in folder out by hand. Generated reports and bridge cache data stay available.
