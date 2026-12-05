# MOODY MUSIC for Windows

**Fits in Every Mood.** Hardware-aware Hi-Fi audio player with a 10-Band Live Parametric DSP Equalizer, built-in real-time FFT spectrum analyzer, synced lyrics, multi-device playback sync, and Jams.

> This repository hosts **official Windows binary releases, installer packages, checksums, and release update tags** (`vX.Y.Z`) for MOODY MUSIC. Source code is maintained privately.

---

## Downloads (`v1.0.0`)

| Package | Description | Direct Link |
| :--- | :--- | :--- |
| **Windows Installer (Recommended)** | Per-user Inno Setup x64 installer (`%LOCALAPPDATA%\Programs\MOODY MUSIC`, Start Menu & Desktop shortcuts, clean Uninstaller, no admin UAC required) | [Download MoodyMusic-Setup.exe](https://github.com/wynoislive/MOODY-MUSIC-APP/releases/latest/download/MoodyMusic-Setup.exe) |
| **Versioned Installer** | Tag-pinned installer for `v1.0.0` | [Download MoodyMusic-1.0.0-setup.exe](https://github.com/wynoislive/MOODY-MUSIC-APP/releases/download/v1.0.0/MoodyMusic-1.0.0-setup.exe) |
| **Portable Executable** | Standalone single-file Windows x64 binary (`MoodyMusic-Portable.exe`) | [Download MoodyMusic-Portable.exe](https://github.com/wynoislive/MOODY-MUSIC-APP/releases/latest/download/MoodyMusic-Portable.exe) |
| **Update Feed & Checksums** | Structured version metadata & SHA-256 verification | [latest.json](https://github.com/wynoislive/MOODY-MUSIC-APP/releases/latest/download/latest.json) · [SHA256SUMS.txt](https://github.com/wynoislive/MOODY-MUSIC-APP/releases/latest/download/SHA256SUMS.txt) |

---

## Verify SHA-256 Checksum (PowerShell)

```powershell
Get-FileHash .\MoodyMusic-Setup.exe -Algorithm SHA256
# Expected v1.0.0: 66714285AC0ABB868A7E7D1006859A25BC96B3AEB8EDC1E10C9A16D1A0ED5E74

Get-FileHash .\MoodyMusic-Portable.exe -Algorithm SHA256
# Expected v1.0.0: 3F9E7BA544F87EE3ACCE9BBE1C37812BAD853CA809C82D398328951DDEE63A8F
```

## Windows SmartScreen & Code Signing Notice

Both `MoodyMusic-Setup.exe` and `MoodyMusic-Portable.exe` are Authenticode SHA-256 signed with an RFC 3161 DigiCert timestamp (`CN=MOODY MUSIC, O=MOODY MUSIC, C=IN`) using a self-signed certificate.

Because this first release uses a **free self-signed certificate** rather than a paid EV/OV certificate authority, Windows Defender SmartScreen may show *"Windows protected your PC"* on first launch on a new computer.
1. Always compare your downloaded file hash against `SHA256SUMS.txt`.
2. Click **More info** -> **Run anyway** if the SHA-256 hash matches.

---

## Links
- Web Player & Account: [https://moodymusic.xyz](https://moodymusic.xyz)
- Releases & Update Tags: [https://github.com/wynoislive/MOODY-MUSIC-APP/releases](https://github.com/wynoislive/MOODY-MUSIC-APP/releases)
