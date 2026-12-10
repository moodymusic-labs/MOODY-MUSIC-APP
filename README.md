# MOODY MUSIC for Windows

**Fits in Every Mood.** Hardware-aware Hi-Fi audio player with a 10-Band Live Parametric DSP Equalizer, built-in real-time FFT spectrum analyzer, synced lyrics, multi-device playback sync, and Jams.

> This repository hosts **official Windows binary releases, installer packages (`.exe` & `.msi`), checksums, and release update tags** (`vX.Y.Z`) for MOODY MUSIC. Source code is maintained privately.

---

## Downloads (`v1.0.3`)

| Package | Description | Direct Link |
| :--- | :--- | :--- |
| **Windows Installer EXE (Recommended)** | Per-user Inno Setup x64 installer (`%LOCALAPPDATA%\Programs\MOODY MUSIC`, Start Menu & Desktop shortcuts, clean Uninstaller, no admin UAC required) | [Download MoodyMusic-Setup.exe](https://github.com/moodymusic-labs/MOODY-MUSIC-APP/releases/latest/download/MoodyMusic-Setup.exe) |
| **Windows Installer MSI** | Per-user Windows Installer `.msi` x64 package (`MoodyMusic-Setup.msi` / `MoodyMusic-1.0.3.msi`, silent deployable via `msiexec /i MoodyMusic-Setup.msi /qn`) | [Download MoodyMusic-Setup.msi](https://github.com/moodymusic-labs/MOODY-MUSIC-APP/releases/latest/download/MoodyMusic-Setup.msi) |
| **Versioned Installers** | Tag-pinned installers for `v1.0.3` | [MoodyMusic-1.0.3-setup.exe](https://github.com/moodymusic-labs/MOODY-MUSIC-APP/releases/download/v1.0.3/MoodyMusic-1.0.3-setup.exe) Â· [MoodyMusic-1.0.3.msi](https://github.com/moodymusic-labs/MOODY-MUSIC-APP/releases/download/v1.0.3/MoodyMusic-1.0.3.msi) |
| **Portable Executable** | Standalone single-file Windows x64 binary (`MoodyMusic-Portable.exe`) | [Download MoodyMusic-Portable.exe](https://github.com/moodymusic-labs/MOODY-MUSIC-APP/releases/latest/download/MoodyMusic-Portable.exe) |
| **Update Feed & Checksums** | Structured version metadata & SHA-256 verification | [latest.json](https://github.com/moodymusic-labs/MOODY-MUSIC-APP/releases/latest/download/latest.json) Â· [SHA256SUMS.txt](https://github.com/moodymusic-labs/MOODY-MUSIC-APP/releases/latest/download/SHA256SUMS.txt) |

---

## Verify SHA-256 Checksum (PowerShell)

```powershell
Get-FileHash .\MoodyMusic-Setup.exe -Algorithm SHA256
# Expected v1.0.3: 50F506D853E12A33B5E284A0975AC8AE9B6E0F35820ABE1FE8E9314F8AC8D614

Get-FileHash .\MoodyMusic-Setup.msi -Algorithm SHA256
# Expected v1.0.3: 74F6D557F8F6B77AD03C254D4641D7993B2D86F50511D8E6A892C2A9642215BF

Get-FileHash .\MoodyMusic-Portable.exe -Algorithm SHA256
# Expected v1.0.3: EA01FD8A42B2DA93817D228D21EAC9F7BBC67EE3B2FE653912EA583F97E0CEEB
```

## Windows SmartScreen & Code Signing Notice

All `MoodyMusic-Setup.exe`, `MoodyMusic-Setup.msi`, and `MoodyMusic-Portable.exe` artifacts are Authenticode SHA-256 signed with an RFC 3161 DigiCert timestamp (`CN=MOODY MUSIC, O=MOODY MUSIC, C=IN`) using a self-signed certificate.

Because releases use a **free self-signed certificate** rather than a paid EV/OV certificate authority, Windows Defender SmartScreen may show *"Windows protected your PC"* on first launch on a new computer.
1. Always compare your downloaded file hash against `SHA256SUMS.txt`.
2. Click **More info** -> **Run anyway** if the SHA-256 hash matches.

---

## Links
- Web Player & Account: [https://moodymusic.xyz](https://moodymusic.xyz)
- Releases & Update Tags: [https://github.com/moodymusic-labs/MOODY-MUSIC-APP/releases](https://github.com/moodymusic-labs/MOODY-MUSIC-APP/releases)
