# Inkpulse

[English](README.md) | **简体中文** | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md)

Inkpulse 是一款与 [Inkway](https://github.com/0xnoahzhu/Inkway-Releases) 同风格的 Windows 硬件监控工具，集成了 CPU、GPU、内存、存储、主板风扇与电压、网络、电源与活跃进程监控，以及任务栏胶囊控件、游戏浮层（OSD）、告警规则与 CSV 记录。

本仓库用于发布 Inkpulse 的版本，应用内更新也从这里获取。

## 下载

在 **[Releases](https://github.com/0xnoahzhu/inkpulse-release/releases/latest)** 下载
`Inkpulse-<版本>-win-x64-setup.exe` 并运行。Inkpulse 会为当前用户安装（无需管理员权限），提供开始菜单入口，
可选择开机启动。支持 Windows 10 2004 及以上和 Windows 11（x64）。

安装后 Inkpulse 会自行更新：有新版本时，“Settings › About”和托盘菜单会提示，点击“Update”之前不会安装任何东西。

## 底层传感器与内置 PawnIO 驱动

普通用户权限即可直接读取 CPU 负载与频率、GPU 状态与显存/引擎占用、内存与 SMBIOS 信息、NVMe S.M.A.R.T. 健康度与读写速率、物理网卡与 Ping 延迟、电源/电池及进程占用。

全硬件通用的微软 WHQL 签名 [PawnIO](https://pawnio.eu/) 传感器驱动已直接内置在安装包和程序内（无需额外使用 `winget`）。你可以在安装向导中勾选一并安装，或在软件内 **Settings › About** / **Fans & board** 点击一键安装，以解锁 CPU SMU 温度功耗、主板 Super I/O 风扇转速与电压及 ETW 帧率统计。

## 校验下载

每个版本的 `SHA256SUMS.txt` 列出了安装包的 SHA-256，可在 PowerShell 中核对：

```powershell
Get-FileHash .\Inkpulse-0.1.0-win-x64-setup.exe -Algorithm SHA256
```

应用内更新在运行下载的安装包前会自动校验大小和 SHA-256。

## 更新日志

见 [CHANGELOG.md](CHANGELOG.md) 或各版本的发布说明。

## 反馈问题

请在 [Issues](https://github.com/0xnoahzhu/inkpulse-release/issues) 反馈，并附上 Inkpulse 版本号（Settings › About）；如果发生崩溃，请附上 `%LocalAppData%\Inkpulse\logs\crash.log`。
