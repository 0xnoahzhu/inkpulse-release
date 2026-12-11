# Inkpulse

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | **日本語**

Inkpulse は [Inkway](https://github.com/0xnoahzhu/Inkway-Releases) の姉妹アプリとなる Windows 向けハードウェアモニターです。CPU・GPU・メモリ・ドライブ・マザーボードのファンと電圧・ネットワーク・電力・プロセスを一覧でき、タスクバーピル、ゲームオーバーレイ、アラート、CSV 記録を備えています。

このリポジトリでは Inkpulse のリリースを公開しています。アプリ内の更新もここから取得します。

## ダウンロード

**[Releases](https://github.com/0xnoahzhu/inkpulse-release/releases/latest)** から
`Inkpulse-<バージョン>-win-x64-setup.exe` をダウンロードして実行してください。Inkpulse は現在のユーザー用に
インストールされ（管理者権限は不要）、スタートメニューに追加されます。サインイン時の自動起動も選べます。
対応 OS は Windows 10 2004 以降と Windows 11（x64）です。

インストール後は Inkpulse が自動で更新を確認します。新しいバージョンがあると「Settings › About」と
トレイメニューに表示されます。「Update」を押すまで何もインストールされません。

## センサーと PawnIO ドライバー

通常ユーザー権限のまま CPU 負荷・クロック、GPU・VRAM、メモリ、NVMe S.M.A.R.T.・ディスク速度、物理ネットワーク・Ping、電力・バッテリー、プロセスを取得できます。

汎用 Microsoft WHQL 署名済み [PawnIO](https://pawnio.eu/) センサードライバーが本体に同梱されているため、`winget` は不要です。セットアップウィザードまたは **Settings › About** / **Fans & board** からワンクリックで導入でき、CPU SMU 温度・電力、マザーボード Super I/O ファン・電圧、ETW FPS 計測が有効になります。

## ダウンロードの検証

各リリースの `SHA256SUMS.txt` にインストーラーの SHA-256 が記載されています。PowerShell で確認できます：

```powershell
Get-FileHash .\Inkpulse-0.1.0-win-x64-setup.exe -Algorithm SHA256
```

アプリ内の更新は、ダウンロードしたインストーラーを実行する前にサイズと SHA-256 を自動で確認します。

## 変更履歴

[CHANGELOG.md](CHANGELOG.md) または各リリースのノートをご覧ください。

## 問題の報告

[Issues](https://github.com/0xnoahzhu/inkpulse-release/issues) で報告してください。Inkpulse のバージョン
（Settings › About）と、クラッシュした場合は `%LocalAppData%\Inkpulse\logs\crash.log` を添えてください。
