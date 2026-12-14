# DX Codec Master (DX 音訊編碼控制)

> Official progress tracker, release notes, and privacy policy for **DX Codec Master** on Google Play.
> 本頁面僅作為 **DX Codec Master** Google Play 正式版之開發進度發布、版本更新日誌與問題回報使用（不提供原始碼與側載 APK 下載）。

---

## Release Status / 發布進度

- **Platform**: Google Play (`com.dx.codecmaster`)
- **Current Stage**: Play Store Closed Testing / 正式上架準備中
- **Supported Languages (9)**:
  繁體中文 (`zh-TW`) · 简体中文 (`zh-CN`) · English (`en-US`) · 日本語 (`ja-JP`) · 한국어 (`ko-KR`) · Español (`es-ES`) · Português (Brasil) (`pt-BR`) · Deutsch (`de-DE`) · Français (`fr-FR`)

---

## Key Features / 核心功能

- **Live Audio Telemetry**: Real-time Bluetooth A2DP / LE Audio codec, sample rate, bit depth, bitrate, and source-vs-output SRC comparison (`LDAC`, `aptX Lossless/Adaptive/HD`, `LHDC v3–v5 / Lossless`, `Huawei L2HC / NearLink`, `Samsung SSC / SSC-UHQ`, `Qualcomm XPAN`, `vivo Wi-Fi xPlay`, `LC3`, `AAC`, `SBC`, `USB-C / Wired DAC`).
- **Phone Hardware Codec Scanner**: Scans supported Bluetooth/offload codecs on your device without needing headphones connected.
- **Manual Codec & Parameter Control**: Switch codec, sample rate, bit depth, and bitrate/quality (supports Shizuku on Android 13–16 without root).
- **Per-Device Auto-Apply Profiles (Pro)**: Automatically apply saved codec/sample-rate/bit-depth/bitrate settings whenever a specific Bluetooth headphone connects. *(Free during Play Store testing period; one-time Pro unlock after official launch.)*

---

## Changelog / 更新日誌

### v2.0.0 (Google Play Edition)
- Migrated exclusively to Google Play distribution (removed self-updater & side-load APK releases).
- Added full **9-language** localization (`zh-TW`, `zh-CN`, `en-US`, `ja-JP`, `ko-KR`, `es-ES`, `pt-BR`, `de-DE`, `fr-FR`).
- Integrated Google Play Billing for Per-Device Auto-Apply Pro unlock (free during testing period).
- Enforced codec → sample rate → bit depth → bitrate selection order with auto-hiding for fixed parameters and per-headphone capability caching.
- Added source-vs-output sample rate comparison for accurate SRC status telemetry.

---

## Privacy Policy & Support / 隱私權政策與聯絡

- **Privacy Policy / 隱私權政策**: [PRIVACY_POLICY.md](./PRIVACY_POLICY.md)
- **Developer**: DX Ecosystem (`dx9901mk5`)
- **Contact**: `dx9901mk5@gmail.com`
