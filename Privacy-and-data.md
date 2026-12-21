# Privacy and data

*[Italiano](Privacy-e-dati)*

**acrk-tray does not collect personal data.** It asks for no e-mail, account or password, reads
nothing about your PC (computer name, Windows user, hardware) and does not track how you use
it. The setup shows this page before installing.

## What is sent to the site

Nothing, until you [connect the app](Connecting-to-the-site). After that, only:

| Data | When | Why |
| --- | --- | --- |
| the driver name you choose | when connecting | the name on the leaderboards: a nickname is fine |
| time, intermediate times, penalty, stage, car, weather, time of day, date of the run, app version | after each finished stage | the leaderboards and the challenges |
| the run's trace: the distance covered about four times a second, from the start line to the finish (no position on the map, no steering, throttle or brake); the site keeps it for your best time on each stage, car and conditions only | after each finished stage (from 0.16.0) | the gap to that time while driving, also for other drivers racing against it |
| the time on the app's clock, stage and car as the game shows them | after a finished stage the game did not save | the organiser, who checks it before it counts |
| screenshot of the game's session screen | when a stage loads | checking the setup of the run (below) |
| arming, start, restart or quit of a challenge attempt | during an attempt | the rules of the challenge |
| the Rally Weekend's race rules (damage, wear, failures, penalties, restart, Hardcore) | after a stage of a rally the app prepared (from 0.19.0) | checking they are the rally's |

The site (ACRK Challenge, hosted on Cloudflare) does not record IP addresses. Times and driver
names are public on the leaderboards.

## Automatic screenshots

The game does not always save the weather of a run: it keeps it only for your best time with
that car on that stage. So, when you start a stage from the game's **session screen** (the one
showing stage, car, forecast weather and time of day, before the stage loads), acrk-tray takes
a picture of that screen and sends it with the runs of that stage. The organiser uses it to
check stage, car, weather and time of day.

- It captures **only the Assetto Corsa Rally window**, and only while the game is in front.
  Never the desktop, other programs or other screens.
- It shows what the game shows at that moment, **your in-game profile name included** if the
  game displays it there.
- It is a JPEG of about 150 KB, 1600 pixels wide.
- **Only the organiser sees it**, in the site's console. It does not appear on public pages.
- A copy stays in the session folder on your PC.
- The app watches for that screen while it is open, also when it is not recording, so that a
  recording started once you are already in the stage still has the picture. Until a run is
  sent the picture stays in the app's memory and goes nowhere.

The app also takes **two small pictures of the game window** (800 pixels wide): one at the start
line, before the run starts, and one a few seconds after each finish, while you slow down after the
line. They go with that run beside the session screen: they show how much snow or water is on the
road, and whether it changed during the stage, which the session screen does not say. The one after
the finish is not taken if you restart or go back to the menu right after the line. Same rules as
above (from 0.12.0).

When the app did not see the session screen before the stage loaded (another mode, the app
started in the stage, the game not in front), that picture after the finish goes in its place,
whole: the road shows the weather, and the game's display the time of day and the time. With it,
or without any picture, goes a short technical note on why the session screen was missing (window
size, the colour where the red bar was looked for, whether the capture came out black), which only
the organiser sees (the note from 0.9.0; until 0.11 the picture was taken at the start line).

In exclusive full screen the capture may come out black; borderless window mode avoids it.

## Rallies prepared by the app

From 0.19.0, for a rally of the site, *Prepare the rally* in the [Challenges](Challenges) window writes
the rally (stages, weather and hour of each, car, race rules) into the **Rally Weekend of the game's save
file** (`PlayerDataSaveSlot.sav`), after a confirmation and **with the game closed**: the game rewrites
its save when it closes. From 0.20.0 the app also does it by itself for the open Real Rally: at start,
when the game closes and every 30 minutes, always with the game closed (it can be turned off in Settings,
*Prepare the open Real Rally by itself*). A Rally Weekend of your own in progress is left alone; a rally of
the site that has closed and is still under way in the game is replaced, and its stages not driven count
as retirements. The app keeps a copy of the save first in
`%LOCALAPPDATA%\acrk-tray\save-backups` (the latest 15), which you can put back by hand. Only the Rally
Weekend changes: free practice and time attack results stay as they are.

## What stays on your PC

| Data | Where | Leaves the PC? |
| --- | --- | --- |
| settings (driver name, language, shortcuts) | `%LOCALAPPDATA%\acrk-tray\config.ini` | no |
| connection key, protected with Windows DPAPI (readable only by your Windows account) | `%LOCALAPPDATA%\acrk-tray\account.ini` | no: the site keeps only a fingerprint of it |
| results waiting to be sent | `%LOCALAPPDATA%\acrk-tray\outbox` | yes, as listed above |
| the [driver panel](Driver-panel)'s traces (your clock at every metre of your records, for the gap) | `%LOCALAPPDATA%\acrk-tray\traces` | no |
| copies of the game's save file before preparing a rally (the latest 15) | `%LOCALAPPDATA%\acrk-tray\save-backups` | no |
| what the rally preparation did (rally names, written or why not) | `%LOCALAPPDATA%\acrk-tray\rally.log` | only with the diagnostics |
| recorded sessions: telemetry, copies of the game's save file, screenshots, a log; deleted by the app after 30 days or beyond 500 MB (from 0.6.2) | `%TEMP%\acr-sessions` | no, apart from the results and screenshots listed above |

Type `%TEMP%\acr-sessions` in Explorer's address bar to open it. You can delete it at any time.
Uninstalling offers to delete both folders.

## Public profile on the site

From 0.23.0. **Off by default.** Only if you turn it on in [Settings](Settings-and-shortcuts) (*Public profile on
the site*), the site shows everyone a page with the numbers of your runs: km driven and grade, runs, favourite stages
and cars, consistency (the average against the best), records and places in the challenges and Real Rallies. On the
boards your name leads to that page, with your grade's badge. They are worked out from what the site already has: the
app only sends the choice, on or off.

Turn it off whenever you like and the page stops being visible at once; times and places stay on the boards as always,
as for anyone who never turned it on. If you change it while the app is offline, the choice goes at the first
connection. *My profile* in the menu opens your page with a personal link valid for 24 hours, which shows it to you
even while it is private. How the numbers are worked out: [Driver profile](Driver-profile).

## Community stages

Only if you choose it from the menu (*Community stages...*), the app downloads from GitHub (the public
repository [agastal/acrkchallenge-Stages](https://github.com/agastal/acrkchallenge-Stages)) the stages
made by the organiser, checks their signature and every file's SHA-256 and copies them, with the game
closed, into the game's folder (`acr\Content\Paks\~mods`, files `zz_acrxs_*`). Nothing about you is
sent. The downloaded files stay in `%LOCALAPPDATA%\acrk-tray\stages`.

With stages installed, when the app starts and when the game closes it asks GitHub whether new ones
are out, and removes them from the game if Steam updated it, until those for the new version are out.
*Uninstall* in the same window, or uninstalling the app, removes them from the game. See
[Community stages](Community-stages).

## Diagnostics

When a time or an attempt does not reach the site, **Send diagnostics to the organiser...** in
the menu sends the organiser what they need to find out why. Only when you choose it, and after
a confirmation, where a box lets you describe the problem (optional). The zip holds:

- what you wrote in that box, if anything (`message.txt`);
- the log (`events.log`), the results read and the telemetry of your latest sessions, with the
  last copies of the save file and the session-screen screenshots;
- the app's settings (`config.ini`), what the rally preparation did (`rally.log`) and the times
  still waiting to be sent (`outbox`, refused ones included, with the reason);
- the game's save file (`PlayerDataSaveSlot.sav`);
- a report: versions of the app and Windows, language, time and time zone, whether the game is
  open, the state of the connection (whether the key is there and decrypts, **never the key**),
  the list of the files in those folders, and where the game is installed (Steam's libraries, the
  game's folder and version) with the files of its `~mods` folder and the [community stages](Community-stages)
  the app installed there.

Your Windows user folder shows as `%USERPROFILE%` in paths. Telemetry and save file come from the
game and may contain your in-game profile name. **Only the organiser sees it**, in the site's
console, and it is deleted after 30 days. If sending fails, the zip stays on your Desktop and you
decide whether to send it.

## Update check

Once a day, starting 20 seconds after the app starts, acrk-tray asks GitHub
(`api.github.com`) for the latest release of this repository. The request carries nothing
about you; GitHub sees it as any web request. When there is a newer version the app tells
you. Installing it (one click in the menu, or by itself with the game closed if you turn that on)
downloads the setup from the same GitHub release, again with nothing about you, and runs it only
if it carries the organiser's signature. *Settings* can turn the check off. See [Updates](Updates).

## Questions

Open an [issue](https://github.com/agastal/acrkchallenge-Release/issues) in this repository.
