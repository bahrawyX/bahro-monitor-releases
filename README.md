<p align="center"><img src="icon.png" width="88" alt="Bahro Monitor icon" /></p>

<h1 align="center">Bahro Monitor</h1>

<p align="center">
  Lightweight hardware widgets for Windows 10 and 11 (64-bit): CPU, GPU, memory, fans, storage, network and top
  processes on your desktop, with a top bar, alerts, a memory cleaner, 24 h history and an FPS counter for games.
</p>

<p align="center"><a href="https://github.com/bahrawyX/bahro-monitor-releases/releases/latest"><b>⬇ Download the latest version</b></a></p>

This repository only hosts the installers and the update feed. Installed copies update themselves from here.

## Install

1. Download **`Bahro-Monitor-Setup-x.y.z.exe`** from the [latest release](https://github.com/bahrawyX/bahro-monitor-releases/releases/latest).
2. Run it. If Windows says **"Windows protected your PC"**, click **More info → Run anyway** (the installer is not
   code-signed yet).
3. Click **Yes** when Windows asks for permission: the installer sets up the small background service that reads
   your sensors. Bahro never asks again.
4. Bahro starts on its own. Right-click a widget, or open **Control Center** from the tray icon.

Coming from Bahro 1.0.x? Run the installer once; it replaces the old version and keeps your settings.

## Uninstall

Windows Settings → Apps → **Bahro Monitor** → Uninstall. Your settings stay in `%APPDATA%\bahro-monitor`.

## Feedback

Found a bug or something odd? [Open an issue](https://github.com/bahrawyX/bahro-monitor-releases/issues/new) with:
- your Windows version and Bahro version (Control Center → About),
- what you did and what you saw (a screenshot helps).

## Privacy

Everything stays on your PC. The sensor service only listens on this computer (`127.0.0.1`), and the only network
request Bahro makes is the update check to this page, which you can turn off.
