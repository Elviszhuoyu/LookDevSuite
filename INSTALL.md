# 安装 LookDevSuite 1.0.0

[返回首页](README.md) · [English](INSTALL.en.md)

安装前关闭 Unreal Editor 和 Substance 3D Painter。直售用户完整解压 Windows ZIP，保留安装助手与 `Payload` 文件夹的相对位置，并核对 SHA-256。Fab 用户从 Epic Games Launcher 安装 UE 插件，Painter 端按附加包内的两步说明手动安装。

## 用安装助手

双击 **LookDevSuite-Setup.exe**。在 **Unreal Engine** 页选择一个 UE 工程或引擎，在 **Substance 3D Painter** 页确认插件文件夹。点击「安装／更新两端」，核对两个目标位置并确认。只需安装其中一端时，在对应页点击「安装 / 更新」。建议首次只装到一个工程，便于检查启用状态和升级结果。安装完成后看回执，确认目标路径和版本。

### 遇到 Windows SmartScreen

首版安装助手未签名。若出现「Windows 已保护你的电脑」，先对照官方发布页的 SHA-256。来源和校验值确认一致时，可在该窗口点「更多信息 → 仍要运行」。如果由公司策略拦截或你希望跳过运行程序，可按下文手动安装。

解压目录可以含中文和空格。在 OneDrive 上，请先把 ZIP 和 Payload 完整下载；遇到云端占位或目录联接提示时，复制到普通本地文件夹后重试。已有联接形式的插件安装需要手工管理。

`Install-LookDevSuite.ps1` 是同一安装助手的脚本入口，供批量安装使用。双击 EXE 即可完成个人安装。覆盖升级先备份旧插件，卸载也会保留可恢复的备份。备份路径见回执。

## 手动安装

### Unreal Engine

1. 在直售包的 `Manual_Payload/UE` 下，打开与引擎主次版本一致的目录（例如 `5.3`），找到 `LookDevSuite` 文件夹，把整个文件夹放到目标工程的 `Plugins` 下。装到引擎时，选择引擎的 `Engine/Plugins/Marketplace`。
2. 打开工程，从 **编辑 → 插件** 搜索并启用 LookDevSuite。按编辑器提示重开。
3. 在 UE 工具栏点 **LookDevSuite**。顶部版本号打开关于页。

同一工程使用一份 LookDevSuite 安装。工程和引擎里都装有副本时，先确认要保留的位置。

### Substance 3D Painter

1. 用 Painter 的 **Python → Plugins Folder** 打开实际的用户插件目录。Windows 默认位置在 **文档 → Adobe → Adobe Substance 3D Painter → python → plugins**。
2. 把直售包的 `Manual_Payload/SP/LookDev_SP_Sync` 或 Fab 附加包的 `LookDev_SP_Sync` 文件夹整个放进去，确认入口为 `plugins/LookDev_SP_Sync/__init__.py`。
3. 用 **Python → Reload Plugins Folder** 刷新，在 Python 菜单启用 **LookDev_SP_Sync**。

## 游戏打包与工作室 CI

- 个人工程保持 LookDevSuite 启用即可按常规方式打包。插件的 C++ 模块只在编辑器加载。正式关卡中的临时质检、采光探针与校准辅助体不会写入保存的地图。避免在游戏地图、蓝图或材质里硬引用或软引用 `/LookDevSuite/` 资产，也不要把该目录加入「始终 Cook」清单。
- CI 机无插件时，只在美术机引擎级安装并使用本地启用配置。引擎级安装和启用是两个步骤。若编辑器把启用项写进 `.uproject`，请把该项保留在美术机的本地副本，提交到 CI 的共享描述符应能在没有该插件时打开和 Cook。先在实际构建节点验证一次。
- CI 机装有插件时，可在项目设置的 **Packaging → Directories to never cook** 添加 `/LookDevSuite`，或在 CI 使用的 `Config/DefaultGame.ini` 加入下面的条目。先移除游戏对该路径的引用，再核对 Cook 清单与打包内容。

```ini
[/Script/UnrealEd.ProjectPackagingSettings]
+DirectoriesToNeverCook=(Path="/LookDevSuite")
```

## 更新与卸载

手动升级前备份原插件文件夹。卸载前在宿主中停用并关闭它，再用安装助手选择原安装位置，或手动移走对应的插件文件夹。保留已生成的审图报告和桥接缓存，后续仍可查阅。
