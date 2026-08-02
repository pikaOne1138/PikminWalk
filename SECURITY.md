# 安全性與防毒誤判說明

## 官方下載與完整性驗證

請只從本 repository 的 [Releases](../../releases) 或 [官方網站](https://ooin1.life/pikmin-walk/) 下載檔案。下載後，請以 Release 提供的 SHA-256 校驗值驗證檔案；校驗值不一致時，請勿執行。

Windows PowerShell：`Get-FileHash .\filename -Algorithm SHA256`

## 防毒偵測資訊

截至 2026-07-23 的公開掃描結果：

- `PikminWalkLauncher.exe`：68 家引擎中有 10 家提出警示。
- `PikminWalkLauncher.zip`：48 家引擎中有 0 家提出警示。

掃描時間與引擎數會改變，請以 [VirusTotal 單檔版報告](https://www.virustotal.com/gui/file/6e432ac6907d10cd26bae7abc001efac7140c252d17dfd3b143c17059986e9f3) 及 [壓縮檔報告](https://www.virustotal.com/gui/file/ac3fceda147376c84563da9e30a2bb4a5dda246586e3e60f6dca417123fac338) 顯示的最新資訊為準。

本 Windows 啟動器採用 Nuitka 打包，並可能內含用於裝置連線的 ADB、Android 小幫手與 Wintun 元件；部分情況也會要求系統管理員權限。這些特性可能觸發防毒軟體的啟發式偵測，但不代表檔案必然安全或惡意。如對來源、行為或偵測結果有疑慮，請不要執行。

## 回報安全問題

請勿在公開 Issue 中張貼可被濫用的弱點細節、敏感資料或個人資訊。請先聯絡維護者，並提供受影響版本、可重現步驟與必要證據；收到回報後會進行評估與處理。