# TargetRangeRing TC

繁中服 PromeRotation 子插件。提供目標攻擊圈、玩家判定點、自訂技能範圍、Buff 顯示條件與 ACR 身位指示器。

## 安裝

在繁中服 PR 的插件下載來源加入以下網址並重新整理，搜尋 TargetRangeRingTC。

https://raw.githubusercontent.com/Jinjyu1211/TargetRangeRing-TC/main/target.range.ring.tc.json

[下載繁中服安裝包](https://github.com/Jinjyu1211/TargetRangeRing-TC/releases/latest/download/target.range.ring.tc.zip) · [身位 API](POSITION_API.md) · [接入範例](examples/PositionClient.cs)

獨立插件 ID 為 target.range.ring.tc，設定檔為 TargetRangeRingTC.config.json。保留 TargetRangeRing.V1 IPC，僅在各自對應的客戶端載入一個版本。身位指示器預設關閉，啟用後可用預覽檢查方向。實戰提示需 ACR 提供身位。建議先使用預設 ImGui，原生 VFX 尚未在繁中服實測。

## 組建

以國服 0.6.5 為基礎，使用 PromeRotation.SDK.TC 0.1.0-preview.2、Dalamud API 13、.NET 9。使用 .NET 10 SDK 可同時編譯插件並執行模擬測試。執行時由繁中服 PR 提供依賴。

    dotnet build TargetRangeRingTC.csproj -c Release
    dotnet run --project tests/DrawerChecks.csproj -c Release
