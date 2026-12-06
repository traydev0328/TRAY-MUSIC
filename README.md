# TRAY MUSIC

[한국어 (README.ko.md)](README.ko.md) · **English**

A personal music manager for **Galaxy S23 Ultra** and **Galaxy Watch5 Pro**: local library and playlist control,
automatic sync, EQ, lyrics and visualisation, plus a Wear OS remote. The same repository also holds
[`tray-fps/`](tray-fps/README.md) — **TRAY BLACK RAIN**, a browser 3D FPS for mobile and PC with single-player and
co-op multiplayer, published to GitHub Pages.

Reference document: `docs/TRAY_MUSIC_ULTIMATE_v1.0.md`

## Honest status

| Stage | State |
|---|---|
| P0 core phone app | Implemented · CI build passing · not yet verified on a real device |
| P1 auto sync / licensed-track matching / EQ, lyrics, visualisation | Implemented (crossfade and Commons/Archive excluded) · CI passing · not verified on device |
| P2 Wear OS app / transfer / AAC conversion / remote | Implemented · CI passing · not verified on device |
| P3 real-device failure testing and stabilisation | **Needs real devices — not done** (`docs/TEST_PLAN.md`) |

Per-feature detail: [`docs/STATUS.md`](docs/STATUS.md).

## Getting the APKs (GitHub Actions)

1. Repository **Actions** tab → `Build TRAY MUSIC APK` → latest green run.
2. Download the `TRAY_MUSIC_APKS` artifact and unzip it:
   - `TRAY_MUSIC_MOBILE.apk` → install on the phone (allow "install unknown apps").
   - `TRAY_MUSIC_WEAR.apk` → install on the watch over adb (`docs/SETUP_GOOGLE_CLOUD.md` §5).

Google sign-in needs the signing-key secrets registered and a Google Cloud setup — see
[`docs/SETUP_GOOGLE_CLOUD.md`](docs/SETUP_GOOGLE_CLOUD.md).

## Local build (Windows 11)

```powershell
# Open this folder in Android Studio (latest stable), or from PowerShell:
.\scripts\build-mobile.ps1
```

## Stack

Kotlin 2.1 · Jetpack Compose (Material3) · Media3 ExoPlayer/MediaSession · Room · WorkManager · DataStore · OkHttp ·
Google Identity AuthorizationClient · YouTube Data API v3

## Policy

- YouTube is used for **metadata lookup and opening the official app/web player only**. No audio extraction,
  conversion or download is implemented.
- Downloads handle only **direct https URLs whose usage rights the user has entered and confirmed**.
- Secrets (`secrets.properties`, `keystore.properties`, `*.jks`) are never committed.

## License

MIT — Copyright (c) 2026 TRAY. See [`LICENSE`](LICENSE).
