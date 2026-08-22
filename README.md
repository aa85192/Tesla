# TeslaBuddy — 特斯拉車主 Webapp（規劃階段）

對標「特特助手 / 特特管家 / 小特 / Tessie / TeslaMate」的第三方特斯拉車主 Webapp。
本 repo 目前為**規劃文件**，尚未開始實作。

> ⚠️ 非 Tesla 官方應用程式，與 Tesla, Inc. 無隸屬關係。

## 文件

| 文件 | 內容 |
|---|---|
| [01-可行性評估](docs/01-可行性評估.md) | 難度評分、Tesla Fleet API 現況、對標功能盤點、**Webapp 做不到的事**、技術難點、法遵風險 |
| [02-產品需求PRD](docs/02-產品需求PRD.md) | 定位、資訊架構、功能清單（含優先級與驗收條件）、非功能需求、商業模式 |
| [03-技術架構](docs/03-技術架構.md) | 技術選型、系統架構圖、資料模型、關鍵演算法、目錄結構 |
| [04-開發路線圖](docs/04-開發路線圖.md) | M0–M6 里程碑、工作分解、團隊編制、營運成本估算 |

## 30 秒摘要

- **可行**：Tesla 官方 Fleet API 覆蓋約 8 成需求。
- **難度中偏難（5.5/10）**：難點在授權鏈路、車輛睡眠管理、時序資料、成本控制，不在 UI。
- **時程**：1 人全職 → MVP 6–8 週、v1.0 約 9 週、v1.5 約 14 週。
- **三個必知的坑**：
  1. 2021+ 車輛需端到端簽章命令，車主要親自在車上加鑰匙（轉換率門檻）。
  2. 輪詢會把車叫醒吸電 → 必須做自適應輪詢，並儘早遷移到 Telemetry Streaming。
  3. 哨兵/行車記錄器影片、藍牙離線控制、Siri 捷徑 **Webapp 一律做不到**，需原生 App。
- **成本**：Tesla 已改 pay-per-use，約 $1.5–4.5 / 車 / 月 → **不要做無限用量的免費方案**。
- **差異化建議**：AI 用車顧問、費用/報帳中心、小車隊管理。

## 參考

- [Tesla Fleet API 官方文件](https://developer.tesla.com/docs/fleet-api)
- [teslamotors/vehicle-command（官方 Go SDK）](https://github.com/teslamotors/vehicle-command)
- [TeslaMate（開源對標）](https://docs.teslamate.org)
