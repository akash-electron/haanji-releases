# HaanJi releases

**Say "haan" to your AI coder from your phone.**

HaanJi reads your AI coding agent's permission requests (Claude Code first) aloud on your phone. Answer by voice or with a tap, from anywhere in the house.

This repository holds only the downloadable builds. Source code is private for now.

## Download
Latest: **[Releases](https://github.com/akash-electron/haanji-releases/releases/latest)**

**Phone** → `HaanJi-vX.Y.Z.apk`
- Android 8.0 or newer (64-bit phone for the "Hi Electron" wake word)
- Install: open the APK on the phone and allow "Install unknown apps" once

**Mac** → `HaanJi-Mac-X.Y.Z.dmg` (Apple Silicon, macOS 13+)
- Open the .dmg and drag HaanJi to Applications
- First open: right-click HaanJi → Open (not notarized yet), or System Settings → Privacy & Security → Open Anyway
- HaanJi sets up the hub on first run, then shows a QR under Pair; scan it from the phone

**Away from home:** install [Tailscale](https://tailscale.com/download) on the Mac and the phone (same account), scan a new QR once, and keep the Mac awake.

## What it does
- Speaks each request: "Sir, 3 requests are pending. Shall I read them?"
- Understands Hindi, English and Hinglish answers
- Dangerous commands need "haan" + a 2-digit code
- Pairs with your Mac by QR, encrypted and local; no cloud account

## Check a download
Each release lists the SHA-256 of its APK: `shasum -a 256 HaanJi-*`

Built by Electron · Instagram [@dev_electron](https://instagram.com/dev_electron)
