# Inkpulse

[English](README.md) | [简体中文](README.zh-CN.md) | **繁體中文** | [日本語](README.ja.md)

Inkpulse 是一款與 [Inkway](https://github.com/0xnoahzhu/Inkway-Releases) 同風格的 Windows 硬體監控工具，整合 CPU、GPU、記憶體、儲存裝置、主機板風扇與電壓、網路、電源及活躍程序監控，並提供工作列膠囊控制項、遊戲浮層（OSD）、警示規則與 CSV 記錄。

本儲存庫用於發布 Inkpulse 的版本，應用程式內更新也從這裡取得。

## 下載

在 **[Releases](https://github.com/0xnoahzhu/inkpulse-release/releases/latest)** 下載
`Inkpulse-<版本>-win-x64-setup.exe` 並執行。Inkpulse 會為目前使用者安裝（不需要系統管理員權限），提供「開始」功能表項目，
並可選擇登入時啟動。支援 Windows 10 2004 以上與 Windows 11（x64）。

安裝後 Inkpulse 會自行更新：有新版本時，「Settings › About」與系統匣選單會提示，按下「Update」之前不會安裝任何東西。

## 底層感測器與內建 PawnIO 驅動程式

一般使用者權限即可讀取 CPU 負載與時脈、GPU 狀態與 VRAM、記憶體與 SMBIOS 資訊、NVMe S.M.A.R.T. 健康度與讀寫速度、實體網路卡與 Ping、電源/電池以及程序使用率。

全硬體通用的微軟 WHQL 簽署 [PawnIO](https://pawnio.eu/) 感測器驅動程式已直接內建於安裝程式與應用程式中，無需透過 `winget` 另外安裝。可在安裝精靈勾選安裝，或於 **Settings › About** / **Fans & board** 一鍵安裝，以解鎖 CPU SMU 溫度功耗、主機板 Super I/O 風扇轉速與電壓以及 ETW 影格率擷取。

## 驗證下載

每個版本的 `SHA256SUMS.txt` 列出了安裝程式的 SHA-256，可在 PowerShell 中核對：

```powershell
Get-FileHash .\Inkpulse-0.1.0-win-x64-setup.exe -Algorithm SHA256
```

應用程式內更新在執行下載的安裝程式前，會自動驗證大小與 SHA-256。

## 更新記錄

請見 [CHANGELOG.md](CHANGELOG.md) 或各版本的發布說明。

## 回報問題

請在 [Issues](https://github.com/0xnoahzhu/inkpulse-release/issues) 回報，並附上 Inkpulse 版本（Settings › About）；如果發生當機，請附上 `%LocalAppData%\Inkpulse\logs\crash.log`。
