# Inkpulse

**English** | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md)

A loud, playful hardware monitor for Windows (a sibling of [Inkway](https://github.com/0xnoahzhu/Inkway-Releases)): CPU, GPU, memory, drives, fans, network, power and busiest processes on one board, with a taskbar pill, always-on-top game overlay, alerts and CSV recording.

This repository hosts Inkpulse's **releases**; the app also updates itself from here.

## Download

Get `Inkpulse-<version>-win-x64-setup.exe` from
**[Releases](https://github.com/0xnoahzhu/inkpulse-release/releases/latest)** and run it.
Inkpulse installs for your account (no admin rights needed), with a Start menu entry and an optional
"start at sign-in". Windows 10 2004 or later and Windows 11, x64.

Once installed, Inkpulse updates itself: when a new version is out, Settings › About and the
tray menu offer it. Nothing is installed until you press Update.

## Hardware sensors & PawnIO driver

Standard user mode reads CPU load and clocks, GPU telemetry, VRAM and D3D engines, memory and SMBIOS
DIMMs, NVMe S.M.A.R.T. health and disk throughput, physical network adapters and ping, power/battery,
and busiest processes out of the box.

The universal Microsoft WHQL-signed [PawnIO](https://pawnio.eu/) sensor driver is bundled directly
with Inkpulse (`Assets\Drivers\PawnIO_setup.exe`, works across AMD and Intel CPUs and motherboards).
You can install it during setup or with one click inside **Settings › About** or **Fans & board** to
unlock ring-0 CPU SMU temperatures/power, motherboard Super I/O fan headers and voltages, and ETW FPS
capture.

## Verify a download

Each release lists the SHA-256 of its installer in `SHA256SUMS.txt`. In PowerShell:

```powershell
Get-FileHash .\Inkpulse-0.1.0-win-x64-setup.exe -Algorithm SHA256
```

The in-app updater checks the size and SHA-256 of every download before running it.

## Changes

See [CHANGELOG.md](CHANGELOG.md) or the notes of each release.

## Issues

Report problems in [Issues](https://github.com/0xnoahzhu/inkpulse-release/issues). Please include the
Inkpulse version (Settings › About) and, after a crash, `%LocalAppData%\Inkpulse\logs\crash.log`.
