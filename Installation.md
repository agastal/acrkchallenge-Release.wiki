# Installation

*[Italiano](Installazione)*

## Requirements

- Windows 10 or 11, 64-bit.
- Assetto Corsa Rally on the same PC. Borderless window mode ("full screen windowed") is
  recommended: in exclusive full screen the screenshot of the session screen may come out
  black.

Memory, CPU, disk space and network: [Requirements and resources](Requirements-and-resources).

## Install

1. Download `acrk-tray-<version>-setup.exe` from the
   [Releases](https://github.com/agastal/acrkchallenge-Release/releases) page. Only that page is
   official.
2. Run it. The setup is not code-signed, so SmartScreen may say *Windows protected your PC*:
   choose **More info**, then **Run anyway**.
3. The first page explains what the app does with your data (see
   [Privacy and data](Privacy-and-data)). Read it and continue.
4. Choose whether acrk-tray should **start with Windows** (on by default; you can change it
   later in Settings) and whether you want a desktop icon.
5. At the end, leave **Launch acrk-tray** ticked.

The app goes to `%LOCALAPPDATA%\Programs\acrk-tray`, for your Windows user only; no
administrator rights are needed. It appears in the Start menu and in *Settings > Apps >
Installed apps*.

## First start

- A splash shows for a few seconds (it can be turned off in Settings).
- The app's stopwatch appears in the notification area, next to the clock. Windows may hide it
  under the
  `^` arrow: drag it onto the taskbar to keep it in sight.
- The first time, **Settings** opens by itself: enter your **driver name**, the one shown on
  the leaderboards. Nothing is recorded without it.

Then [connect the app to the site](Connecting-to-the-site).

The icon tells the state: the **grey** stopwatch idle, an **amber** dot waiting for the game, a **red** dot
recording.

## Uninstall

From *Settings > Apps > Installed apps > acrk-tray > Uninstall*, or from the Start menu. The
uninstaller closes the app and asks whether to delete settings, the connection to the site and
the recorded sessions as well (by default they stay, so a reinstall finds everything).

## Checking the download

`SHA256SUMS.txt`, attached to each release, holds the fingerprint of the setup. In PowerShell:

```powershell
Get-FileHash .\acrk-tray-0.5.0-setup.exe -Algorithm SHA256
```

The value must match the one in the file.
