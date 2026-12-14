# Privacy Policy — DX Codec Master

**Effective Date:** December 14, 2026  
**Developer:** DX Ecosystem (`dx9901mk5`)  
**Package Name:** `com.dx.codecmaster`  
**Contact:** `dx9901mk5@gmail.com`

---

## 1. Overview
DX Codec Master ("the App") is a local audio codec monitoring and Bluetooth A2DP configuration utility for Android. We respect your privacy and are committed to protecting it.

## 2. Data Collection & Sharing
- **No Personal Data Collected:** The App does **not** collect, store on external servers, sell, or share any personally identifiable information (PII), location data, contacts, audio recordings, or usage analytics.
- **Local Storage Only:** Per-device Bluetooth codec profiles (device name, Bluetooth MAC address, preferred codec parameters) and language preferences are stored strictly locally on your device using Android `SharedPreferences`.
- **Google Play Billing:** In-app purchase transactions (Pro unlock for Per-Device Auto-Apply) are processed exclusively by Google Play Billing. We do not receive or store your credit card or payment details.

## 3. Permissions Used
- **Bluetooth (`BLUETOOTH_CONNECT`, `BLUETOOTH`, `BLUETOOTH_ADMIN`)**: Used strictly to read connected Bluetooth audio devices, inspect active/supported A2DP codecs, and apply user-selected codec preferences.
- **Foreground Service (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_CONNECTED_DEVICE`) & Notifications (`POST_NOTIFICATIONS`)**: Used only when you enable the optional Per-Device Auto-Apply background monitor so the App can detect when your configured headphones connect and apply your saved codec profile.
- **Shizuku (Optional)**: If you voluntarily grant Shizuku permission, the App uses it solely on-device to invoke Android's `IBluetoothA2dp` codec configuration APIs and read local `dumpsys audio` telemetry without root. No shell output is ever transmitted off your device.

## 4. Children's Privacy
The App does not knowingly collect any personal information from children under 13 (or the applicable age in your jurisdiction).

## 5. Changes to This Policy
We may update this Privacy Policy from time to time. Any changes will be posted on this page with an updated effective date.

---

# 隱私權政策 — DX 音訊編碼控制 (DX Codec Master)

**生效日期：** 2026 年 12 月 14 日  
**開發者：** DX Ecosystem (`dx9901mk5`)  
**聯絡信箱：** `dx9901mk5@gmail.com`

1. **不收集個人資料**：本應用程式為純本機運作之音訊編碼監測與藍牙參數設定工具，不會收集、上傳、販售或向第三方分享您的任何個人資料、位置資訊、錄音內容或行為追蹤資料。
2. **僅本機儲存**：您所建立的藍牙耳機自動套用設定檔（耳機名稱、MAC 位址與編碼參數）及語系偏好，僅儲存於您的手機本機。
3. **Google Play 內購**：所有 Pro 進階功能買斷交易皆由 Google Play 官方帳單系統處理，本應用程式不會接觸或儲存您的付款資訊。
4. **權限用途**：
   - **藍牙權限**：僅用於讀取已連線耳機的編碼狀態與套用您選擇的編碼參數。
   - **前景服務與通知權限**：僅在您手動開啟「耳機自動套用」功能時，於背景偵測指定耳機連線並自動套用您儲存的設定檔。
   - **Shizuku（選用）**：僅於您主動授權後，在本機執行系統藍牙編碼設定與音訊取樣率讀取，資料不會傳送至任何外部伺服器。
