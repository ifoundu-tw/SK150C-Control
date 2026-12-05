# SK150C-WEB v1.2.3

發布日期 / Release date: 2026-12-05

## 中文

- 以使用者採用的 v1.2.2 原版為基礎調整圖表，不包含先前未採用的整套 UI 重做。
- 中間歷史圖分成上下兩塊：上方為輸出功率 W，下方為電壓／電流 V/A。
- 兩張圖共用歷史資料與時間範圍。現在 NOW 移至右端，較早的資料往左排列；曲線座標、刻度及最新值標籤同步調整。
- 右上讀值區重新分配輸出功率與計時器空間，計時器改用大型數字；小視窗會自動縮放字級，避免時間或單位被截掉。
- 輸出模式與保護狀態合併顯示，例如 `CV / 正常`、`CV / OVP`，仍保留保護警示底色。
- 新增空資料、單筆資料、最新資料保留、功率尺度、不同尺寸與亮／暗外觀的離線回歸。
- 保留既有右欄、M0～M10 操作、37 種語言、手機遠端、截止設定及內嵌更新器；未變更 Modbus 暫存器、輸出命令或硬體輪詢頻率。

本次只更新 Windows 桌機程式，沒有部署或修改 Firebase 手機網頁，也不是電源硬體韌體更新。

安裝：將 `SK150C-WEB-v1.2.3.zip` 解壓縮到可寫入的資料夾，執行 `SK150C-Control.exe`。更新器仍內嵌，不需要另行下載。

驗證範圍：背景、離線測試涵蓋圖表與讀值、37 語言、截止與布局，以及內嵌更新器與更新安全限制；測試未連接實際 COM 電源或改寫充電參數。截圖中的讀值為模擬資料。

## English

### What's new

- Based on the adopted v1.2.2 desktop UI, without the previously rejected full-interface redesign.
- The central history area now has two stacked plots: output power (W) on top and voltage/current (V/A) below.
- Both plots use the same samples and time window. NOW is at the right edge, with older data to the left; curve positions, ticks and live-value labels follow the same direction.
- Rebalanced power/timer space and a larger timer readout. Font fitting prevents clipped readings and units at small window sizes.
- Output mode and protection share one cell, such as `CV / Normal` or `CV / OVP`, while retaining protection alerts.
- Chart regression covers empty/single histories, the latest downsampled point, high-power scaling and small/large light/dark views.

Existing presets, cutoff behavior, mobile remote, languages and embedded updater remain available. Modbus commands and hardware polling frequency are unchanged. This release updates Windows software only; it does not change power-supply firmware or deploy the Firebase mobile site.

### Install and verification

Extract `SK150C-WEB-v1.2.3.zip` into a writable folder and run `SK150C-Control.exe`. The updater remains embedded and is extracted only after update consent.

Offline background verification covers charts/readouts, 37 languages, cutoff/layout behavior and updater safety. Tests did not open a physical COM port or alter charging parameters. Screenshot readings are simulated.

Mobile remote: https://sk150c-remote.web.app

Safety: remote control is not an emergency-stop system. A network or PC disconnection does not automatically turn the hardware output OFF.
