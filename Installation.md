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
   official. If Edge or Chrome blocks the download, see [below](#if-the-browser-blocks-the-download).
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

## If the browser blocks the download

Edge and Chrome block executables without a digital signature that few people have downloaded,
and the acrk-tray setup is one of them. It does not mean it holds a virus: the warning is about
where the file *comes from*, not what is in it. To be sure, compare the file with
`SHA256SUMS.txt` ([below](#checking-the-download)).

**Microsoft Edge**

1. Open the downloads: the icon at the top right, or **Ctrl+J**.
2. Hover over the blocked file and click **…** (*More actions*), then **Keep**.
3. In the window that opens, click **Show more**, then **Keep anyway**.

**Google Chrome**

1. Open the downloads: the icon at the top right, or **Ctrl+J**.
2. On the blocked file, choose the option to keep it: depending on the Chrome version it is
   **Keep**, **Download anyway** or **Download unverified file**. Confirm if asked.

Then run it as in step 2 above (and get past SmartScreen the same way, if it shows up).

**Or, without the browser**

Open **PowerShell** (Windows key, type `PowerShell`, Enter), paste this command and press Enter.
It downloads the latest setup from the
[Releases](https://github.com/agastal/acrkchallenge-Release/releases) page into your Downloads
folder and starts it:

```powershell
$ProgressPreference='SilentlyContinue'; [Net.ServicePointManager]::SecurityProtocol='Tls12'; $r=Invoke-RestMethod https://api.github.com/repos/agastal/acrkchallenge-Release/releases/latest; $a=$r.assets | ?{$_.name -like '*-setup.exe'}; $f="$env:USERPROFILE\Downloads\$($a.name)"; Invoke-WebRequest $a.browser_download_url -OutFile $f; Start-Process $f
```

Downloaded this way, the setup skips the browser's check, and SmartScreen usually does not warn
either. To check it before running it, drop `; Start-Process $f` from the end and compare the
fingerprint ([below](#checking-the-download)).

If the warning speaks of a **virus** or a **threat** instead (Windows Defender, e.g.
*Trojan:Win32/...*), do not force it: tell the organiser or open an
[issue](https://github.com/agastal/acrkchallenge-Release/issues), so that the false positive is
reported to Microsoft.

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
