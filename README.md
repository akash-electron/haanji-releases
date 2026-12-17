# Nod releases (formerly HaanJi)

**Approve Claude Code from your phone.**

Nod shows Claude Code's permission requests on your phone. Tap **Allow** or **Deny**. It also speaks a short line when Claude asks for permission, when a task finishes, and when everything is done.

This repository holds only the downloadable builds. Source code is private for now.

## Download
Latest: **[Releases](https://github.com/akash-electron/haanji-releases/releases/latest)**

**Phone** → `Nod-vX.Y.Z.apk`
- Android 8.0 or newer
- Install: open the APK on the phone and allow "Install unknown apps" once. Later updates install from inside the app.

**Mac** → `Nod-Mac-X.Y.Z.dmg` (Apple Silicon, macOS 13+)
- Open the .dmg and drag Nod to Applications
- First open: right-click Nod → Open (not notarized yet), or System Settings → Privacy & Security → Open Anyway
- Nod sets up the hub on first run, then shows a QR code under Pair. Scan it from the phone.

**Windows** → `Nod-Windows-X.Y.Z-setup.exe`
- Per-user install, no admin needed. Not code-signed yet: if SmartScreen warns, choose More info → Run anyway.

**Linux** → `Nod-Linux-X.Y.Z-x86_64.AppImage` or `nod_X.Y.Z_amd64.deb`

**Away from home:** the phone and the computer should be on the same Wi-Fi, or set up the relay.

## What it does
- Shows every permission request as a notification with Allow and Deny
- Risky requests need an extra confirm step inside the app
- Speaks short English announcements: request, task finished, all done
- A connected phone speaks. Your computer speaks only when no phone is connected.
- Sound goes to your earphones when they are connected
- Pairs with your computer by QR code, encrypted and local. No cloud account, no analytics, no microphone.

## Check a download
Each release lists its files. Verify with `shasum -a 256 Nod-*`.

Built by Electron · Instagram [@dev_electron](https://instagram.com/dev_electron)
