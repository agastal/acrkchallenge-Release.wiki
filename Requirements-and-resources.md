# Requirements and resources

*[Italiano](Requisiti-e-risorse)*

acrk-tray is built to stay out of the way while you drive: one small program, no services, no
drivers, nothing that runs when the app is closed.

## Minimum requirements

- **Windows 10 or 11, 64-bit.** Nothing else to install: no .NET, no Visual C++ runtime, no
  administrator rights.
- **Assetto Corsa Rally** on the same PC. Borderless window mode ("full screen windowed") is
  recommended: in exclusive full screen the screenshot of the session screen may come out
  black.
- **About 10 MB of disk** for the program, plus room for the recorded sessions (below).
- **An internet connection** only to send the runs and check for updates. Offline, the runs
  wait in the app and go out when the connection is back.

Any PC that runs the game runs acrk-tray: next to the game, its needs are negligible.

## What it uses

Measured on version 0.6.1 (Windows 11, Intel Core i7-14700KF).

| | At rest | Recording |
| --- | --- | --- |
| CPU | 0% | about 0.05% of one core, measured without the game (with it: not measured yet) |
| Memory (RAM) | about 20 MB, of which 3 MB its own | the same |
| Threads | 5 | 6 |

"At rest" is the app sitting in the notification area; "recording" is a session on:
started by hand, by a challenge attempt or, with the automatic recording, by the game opening. While recording, the app reads the game's shared memory
four times a second and its save file when the game rewrites it: it never slows the game down,
and it never writes into the game's files.

## Disk space

| What | Size | Where |
| --- | --- | --- |
| the program | about 6 MB (the setup is 3.4 MB) | `%LOCALAPPDATA%\Programs\acrk-tray` |
| settings and connection to the site | a few KB | `%LOCALAPPDATA%\acrk-tray` |
| recorded sessions | about 85 MB per hour of driving | `%TEMP%\acr-sessions` |

The recorded sessions are the detailed telemetry of each session, kept on your PC to check a
run that came out wrong. **From version 0.6.2 the app cleans them up by itself**: at the start of
each session it deletes the ones older than 30 days, then the oldest until the rest fits in
500 MB. Before 0.6.2 they stay until you delete them: type `%TEMP%\acr-sessions` in Explorer's address
bar, and empty the folder at any time (while the app is not recording).

## Network

| What | How much | When |
| --- | --- | --- |
| a run | about 1 KB | after each finished stage |
| the screenshot of the session screen | about 150 KB | once per stage load |
| update check | one small request to GitHub | once a day, can be switched off |

## Installing and uninstalling

**Installing** takes a few seconds: run the setup, read the page about your data, choose
whether to start with Windows. No administrator rights, no restart. The app goes in
`%LOCALAPPDATA%\Programs\acrk-tray`, for your Windows user only. Details in
[Installation](Installation).

**Updating** is running the newer setup over the old one: it closes the app, replaces it and
keeps settings and connection. See [Updates](Updates).

**Uninstalling**: *Settings > Apps > Installed apps > acrk-tray > Uninstall*, or from the Start
menu. The uninstaller closes the app and removes the program, its Start menu entry and its
start with Windows, then asks whether to also delete the settings, the connection to the site
and the recorded sessions (by default they stay, so reinstalling finds everything). Say yes and
nothing of acrk-tray is left on the PC.
