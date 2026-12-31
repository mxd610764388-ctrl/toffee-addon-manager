# Toffee 插件管理器

面向《上古卷轴 Online》玩家的 Windows x64 插件管理工具，支持 ESOUI 插件搜索、批量更新、依赖检查、插件分享和备份恢复。

**[下载最新安装包](https://github.com/mxd610764388-ctrl/toffee-addon-manager/releases/latest/download/Toffee-Addon-Manager-Setup.exe)**　·　[查看所有版本和更新说明](https://github.com/mxd610764388-ctrl/toffee-addon-manager/releases)

## 安装与使用

1. 下载 `Toffee-Addon-Manager-Setup.exe`，按安装向导操作。首次运行需要 Microsoft Edge WebView2 运行时。
2. 启动后在「总览」确认正式服或测试服以及 AddOns 目录。路径有误时，可在设置中更改。
3. 点「同步市场」获取插件目录。首次批量更新前，建议退出游戏，在「备份恢复」创建快照。

管理器启动时会检查新版本。也可以随时从上方的下载链接获取最新版。

## 版本与校验

请在发布页的 **Assets** 中选择 EXE 安装包。GitHub 自动生成的 Source code 压缩包仅包含本仓库的发布说明。

需要校验时，在下载目录打开 PowerShell，运行以下命令，将结果与对应发布页的 SHA-256 对比。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Toffee-Addon-Manager-Setup.exe"
```

