# SK150C WEB 遠端控制版

SK150C Windows Modbus 控制台，支援 ZK-SK150C 電源控制、M0–M10 快捷組、即時曲線、充電截止設定，以及透過手機 WEB 遠端操作。

> 本倉庫是唯一正式公開下載來源，請勿從不明網站取得舊版或修改版程式。

## 快速入口

| 功能 | 入口 |
|---|---|
| Windows 最新版 | **[下載 SK150C v1.2.3](https://github.com/ifoundu-tw/SK150C-Control/releases/latest)** |
| 手機 WEB 遠端控制 | **[開啟 https://sk150c-remote.web.app](https://sk150c-remote.web.app)** |
| 版本政策 | [`version-policy.json`](version-policy.json) |

目前正式版本：`v1.2.3`。保留 `v1.2.2` 作上一版。

v1.2.3 將中間曲線改為上方 W、下方 V/A，兩張圖共用時間範圍，NOW 在右端。右上計時器放大，輸出模式與保護狀態合併一格；保留採用版的操作與右欄布局，不包含先前未採用的整套 UI 重做。

內嵌更新器及使用者同意更新流程不變：先進主介面，再背景檢查，右上角閃爍顯示新版號。點擊提示後再按一次同意，才產生更新器並下載安裝。保留 37 個語言／地區選項與淺色／深色外觀；部分長篇提示採用機器翻譯。

## Windows 安裝

1. 從 [Latest Release](https://github.com/ifoundu-tw/SK150C-Control/releases/latest) 下載 `SK150C-WEB-v1.2.3.zip`。
2. 將 ZIP 完整解壓縮到一個可寫入的資料夾，不要直接在 ZIP 內執行。
3. 執行套件內的主程式，無須額外下載更新器：

   ```text
   SK150C-Control.exe
   ```

4. 執行 `SK150C-Control.exe`。

更新器已內嵌。只有使用者同意更新後，才會在主程式旁產生 `SK150C.Updater.exe`；刪除外部檔案不會影響之後從內嵌資源重建。

## 電腦端基本操作

1. 使用 USB 轉 TTL/UART 連接 ZK-SK150C，再開啟程式。
2. 程式啟動時自動連線最高 COM 埠；也可在右側「連線／診斷」分頁選擇 COM 埠。
3. 一般通訊設定為 `115200` baud、`8N1`、站號 `1`；若設備已改過參數，請以設備實際設定為準。
4. 按「掃描」更新 COM 清單，再按「連線」。
5. 連線後可設定電壓、電流、OVP/OCP、充電截止條件與 M0–M10 快捷組。
6. 確認電源、負載與保護參數後，才使用右下角 `ON` / `OFF` 控制輸出。

![SK150C Windows 控制台 v1.2.3](docs/images/sk150c-desktop-v1.2.3.png)

圖中讀值為離線測試示例，非實際連接電源的測量結果。

## 手機 WEB 遠端控制

WEB 入口：**[https://sk150c-remote.web.app](https://sk150c-remote.web.app)**

### 首次配對

1. 電腦端先完成 COM 連線。
2. 在電腦端開啟「遠端服務」。遠端服務每次啟動程式時預設為關閉，必須手動開啟。
3. 按「產生配對連結」，以手機掃描 QR Code，或複製連結至手機開啟。
4. 配對連結有效期為 5 分鐘，請在期限內以 Google 帳號登入。
5. 手機按「向電腦提出配對」。
6. 核對手機與電腦顯示的確認碼，再回到電腦端按「允許」。
7. 配對完成後，手機可查看即時狀態、VA/W 曲線、設定電壓與電流、切換 M0–M10 及控制輸出。

每台電腦只允許一個 Google 管理者；若要更換管理者，必須從電腦端解除配對後重新進行。

![SK150C 手機 WEB 遠端操作](docs/images/sk150c-web-remote.png)

## 設備面板與參數參考

下圖為 ZK-SK150C 裝置尺寸、螢幕資訊、按鍵操作與保護參數參考。實際規格與線路連接請以手邊設備版本及原廠說明為準。

![ZK-SK150C 設備操作與參數參考](docs/images/sk150c-device-guide.png)

## 自動更新

`v1.1.0` 是第一個支援 GitHub 自動更新的基礎版本。

- 程式啟動後會在背景檢查正式最新版本。
- 有新版時在右上角顯示新版號並閃爍，不彈窗、不強制更新。
- 點擊提示後再按一次同意，才產生更新器並開始下載；下載完成後驗證 SHA-256。
- 當設備輸出為 ON 或仍有 Modbus 指令執行時，安裝會延後。
- 更新時由 `SK150C.Updater.exe` 備份舊檔、替換新版並重新啟動。

更新政策以 [`version-policy.json`](version-policy.json) 為準。

從舊版首次升級到 v1.2.2 時，仍可能顯示舊版的更新視窗；新流程在升級後生效。

## English overview

**SK150C-WEB** is a Windows desktop controller for the ZK-SK150C power supply, with a mobile browser remote at [sk150c-remote.web.app](https://sk150c-remote.web.app).

- Serial Modbus RTU control, M0–M10 presets, voltage/current settings, protection parameters and applied charge-cutoff settings.
- Live telemetry and charts, desktop/mobile synchronization, Google-account pairing, and multiple paired PCs per account.
- v1.2.3 adds stacked W (top) and V/A (bottom) history with NOW at the right edge, a larger timer and a combined mode/protection cell. The screenshot uses simulated offline data.
- 37 language/region options and light/dark appearance. Some extended messages are machine-translated.
- An embedded updater and user-controlled updates: the main window opens first, checks for updates in the background, and shows a blinking version notice in the top-right corner without a discovery popup.
- Click the notice once, then click again to consent. The updater is extracted next to the main executable only after consent. Downloads are SHA-256 verified, and installation restarts the application.
- Installation is blocked while output is ON or device commands are busy. No forced update and no automatic output shutdown to permit installation.

**Download:** [Latest Windows release](https://github.com/ifoundu-tw/SK150C-Control/releases/latest). Extract the ZIP into a writable folder and run `SK150C-Control.exe`; no separate updater download is required. Older clients may show their previous update dialog during the first upgrade to v1.2.2. This updates the Windows software, not the power supply firmware.

**Safety:** mobile remote control is not an emergency-stop system. A network/PC disconnection leaves the existing hardware output unchanged. Confirm wiring, protection limits and the connected load before enabling output.

This public repository distributes official releases and the update policy; source code is maintained privately.

## 安全提醒

- 手機遠端控制不是緊急停止系統。
- Firebase、網路、COM 或電腦斷線時，程式不會擅自改變 SK150C 當前輸出狀態。
- 手機「輸出 ON」需要再次確認；「輸出 OFF」會立即送出。
- 操作前請確認 OVP、OCP、線材、散熱、負載與輸入電源容量。
- 請勿將公開網路遠端控制當作無人值守的唯一保護機制。

## 常見問題

### 手機顯示設備離線

確認 Windows 程式仍在執行、COM 已連線，且本次程式啟動後已手動開啟遠端服務。

### 無法配對

配對憑證只有 5 分鐘效期且僅能使用一次。請從電腦端重新產生連結，並確認電腦上的確認碼。

### 無法線上更新

確認主程式資料夾可寫入、網路可連線到 GitHub，再點擊右上角提示並同意。若設備正在輸出，請先安全關閉輸出後再安裝。更新器會從主程式內重新產生。

## 支援範圍

- Windows Forms 桌面程式
- ZK-SK150C Modbus RTU / COM 連線
- 手機瀏覽器與 Google 帳號
- 單一程式執行個體與單一 COM 連線

## 原始碼

本倉庫僅用於正式版本發布與自動更新，不提供原始碼。
