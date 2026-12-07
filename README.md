<p align="center"><img src="icon.png" width="88" alt="Bahro Monitor icon" /></p>

<h1 align="center">Bahro Monitor</h1>

<p align="center">
  Lightweight hardware widgets for Windows 10 and 11 (64-bit): CPU, GPU, memory, fans, storage, network and top
  processes on your desktop, with a top bar, alerts, a memory cleaner, 24 h history and an FPS counter for games.
</p>

<p align="center"><a href="https://github.com/bahrawyX/bahro-monitor-releases/releases/latest"><b>⬇ Download the latest version</b></a></p>

![Bahro Monitor widgets: CPU, GPU, memory, fans, network with Test speed, storage and processes](screenshot.png)

This repository only hosts the installers and the update feed. Installed copies update themselves from here.

## What you get

- **Widgets on your desktop** for CPU, GPU, memory, fans, storage, network and the busiest programs, in three sizes.
  Drag them anywhere; they snap to each other and to the screen edges.
- **Network** speed with the peak of the last 5 minutes, and a **Test speed** button that measures your connection
  like fast.com.
- **Memory cleaner**: one click (or Ctrl+Alt+M) frees RAM held by programs and the Windows cache.
- **Top bar** with your key readings, network speed, date and time. It slides away for full-screen apps.
- **Alerts** for hot parts, full memory or a stopped fan, with quiet hours and a quiet mode while you game.
- **24 h history** of temperatures, loads and network, with an optional CSV log.
- **FPS counter** for games: frames per second, 1% low and frame time.
- **Light**: the app is native Rust (Win32 + Direct2D) and uses about 20 MB of memory and 0.1 % CPU.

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
requests Bahro makes are the update check to this page, which you can turn off, and the speed test when you click
**Test speed** (it downloads and uploads test data to Cloudflare's speed test, speed.cloudflare.com).
