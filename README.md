# ZeroTrace Vault

> **Encrypt everything. Trust no one. Own your files.**

ZeroTrace Vault is a privacy-first encrypted file vault for Android. Every file you store is protected with AES-256-GCM military-grade encryption — readable only by you, only on your device.

---

## Features

- 🔒 **AES-256-GCM encryption** — military-grade, zero compromise
- 🪪 **Self-sovereign identity** — no accounts, no passwords stored anywhere
- 📁 **Any file type** — images, videos, documents, audio, anything
- 👁️ **Secure preview** — view files without decrypting to disk
- 📡 **P2P vault transfer** — share encrypted files directly, no cloud middleman
- 🧹 **Metadata stripping** — EXIF and file metadata removed on encrypt
- 📴 **Fully offline** — works with zero internet connection
- 🚫 **Zero telemetry** — no analytics, no tracking, no ads, ever

---

## Privacy Guarantee

| What we collect | Amount |
|---|---|
| Personal data | None |
| File contents | None |
| Usage statistics | None |
| Crash reports | None |
| Location data | None |

No servers. No cloud. No backdoors. Your files never leave your device unencrypted.

🔗 [Full Privacy Policy](https://yourusername.github.io/zerotrace-vault/)

---

## Download

[![Get it on Google Play](https://img.shields.io/badge/Google%20Play-ZeroTrace%20Vault-6c47ff?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=io.zerotrace.vault)

---

## How It Works

```
Your File
    │
    ▼
AES-256-GCM Encryption  ←  Your Private Key (stored locally, never leaves device)
    │
    ▼
.ztc Encrypted File  →  Stored on device  /  Shared via P2P
```

The `.ztc` format is ZeroTrace's proprietary encrypted container. It is unreadable without your private key — even if someone takes your phone storage, they get nothing.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Encryption | AES-256-GCM via WebCrypto API |
| Identity | Self-generated keypair, PIN-protected |
| P2P Transfer | WebRTC + PeerJS signaling |
| Android Shell | WebView + Java bridge (minSdk 24) |
| Storage | IndexedDB (local only) |
| File format | `.ztc` (proprietary encrypted container) |

---

## Permissions

| Permission | Why |
|---|---|
| `INTERNET` | P2P signaling for optional vault transfer only |
| `READ_EXTERNAL_STORAGE` | Import files to encrypt (Android ≤ 12) |
| `READ_MEDIA_*` | Import files to encrypt (Android 13+) |
| `WRITE_EXTERNAL_STORAGE` | Save decrypted files to Downloads (Android ≤ 9) |

No permission is used to collect or transmit your data.

---

## Build From Source

```bash
# Requirements: Android Studio Hedgehog+, JDK 17, Android SDK 34

git clone https://github.com/yourusername/zerotrace-vault.git
cd zerotrace-vault

# Open in Android Studio → Build → Build APK
```

- Min SDK: **API 24** (Android 7.0+)
- Target SDK: **API 34** (Android 14)
- Package: `io.zerotrace.vault`

---

## ZeroTrace Ecosystem

ZeroTrace Vault is part of a growing suite of privacy-first apps:

| App | Description | Status |
|---|---|---|
| **ZeroTrace Vault** | Encrypted file vault | ✅ Live |
| **ZeroTrace Messenger** | Encrypted P2P messaging | 🔨 In development |
| **ZeroTrace Cam** | Privacy camera with encrypted gallery | 🔨 In development |
| **ZeroTrace Maps** | P2P location sharing, no tracking | 🔨 In development |
| **ZeroTrace Mail** | Encrypted email with Web3 identity | 🔨 In development |

---

## License

```
Copyright (c) 2026 ZeroTrace

This software is provided for personal use only.
Redistribution, modification, or commercial use without
explicit written permission from ZeroTrace is prohibited.
```

---

## Contact

- 📧 Privacy questions: privacy@zerotrace.io
- 🐛 Bug reports: [Open an issue](https://github.com/yourusername/zerotrace-vault/issues)

---

<p align="center">
  Built with privacy as the default, not a feature.
</p>
