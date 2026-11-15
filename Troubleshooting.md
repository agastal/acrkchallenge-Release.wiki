# Troubleshooting

*[Italiano](Risoluzione-dei-problemi)*

**I cannot find the icon.** Windows hides new icons under the `^` arrow next to the clock:
drag the grey stopwatch onto the taskbar. Starting the app a second time says *Already running*.

**Edge or Chrome blocks the download.** The setup is not code-signed and few people download
it: keep it from the downloads list (Ctrl+J). The steps for both browsers are in
[Installation](Installation#if-the-browser-blocks-the-download), with a PowerShell command that
downloads the setup without the browser.

**SmartScreen blocks the setup.** The setup is not code-signed: **More info**, then **Run
anyway**. Compare the file with `SHA256SUMS.txt` if in doubt
([Installation](Installation#checking-the-download)).

**I see no notifications while driving.** Windows holds them back while a game runs full
screen (automatic *Do not disturb*). They are in the notification centre afterwards; meanwhile
the app plays a sound for each outcome (see [Settings and shortcuts](Settings-and-shortcuts#sounds)).

**The menu says "Connect to the site..." again.** The site no longer accepts this PC, or the
connection was never approved. Connect again and ask the organiser to approve the code.

**A time did not arrive.**
- The game writes the result 15-20 seconds after the finish: wait before closing the game or
  stopping the recording.
- Was the app connected and recording (red dot)? Arming a challenge starts
  the recording; the time attack needs recording times started by hand (a click on the icon or the
  shortcut), or the automatic recording in Settings.
- Without a network, results wait in `%LOCALAPPDATA%\acrk-tray\outbox` and go out later.
- *waiting for the stage to be added*: the organiser has to add that stage or car to the site.

**"Run not saved by the game".** Now and then the game finishes a run but keeps no result of
it in its save: the app has nothing to send, and tells you so a minute after the finish. Drive the
stage again; if it happens often, send the diagnostics (below).

**Community stages: a red notice, «another list of stages is installed».** You installed
Sando Rally or other added stages, and the game takes one list only: how to switch from one to
the other is in [Community stages](Community-stages#if-you-already-have-sando-rally-or-other-added-stages).

**I do not see the overlay.** It shows only with a stage loaded and the game's window on screen,
and not in exclusive full screen: use borderless window mode. It is also left out of screenshots
and recordings on purpose.

**My attempt was retired for the wrong stage, car or conditions.** The site compares the run
with the challenge after the finish. Check stage, car and weather on the game's session screen
before driving. If the app got it wrong, ask the organiser: they can give the attempt back.

**A shortcut does not work.** Another program holds that combination (graphics driver panels
often take Ctrl+Alt+F-keys): pick another one in *Settings*.

**The screenshot is black.** The game is in exclusive full screen: switch it to borderless
window mode.

**A time or a challenge does not arrive, and you cannot tell why.** Menu → **Send diagnostics
to the organiser...**, say in the box what went wrong (stage, car, time of day) → *Send*. After a minute a notification gives you a code: tell it to the
organiser. If sending fails, the zip is on your Desktop: send it yourself. What it holds is in
[Privacy and data](Privacy-and-data#diagnostics).

**Reporting a problem.** Open an [issue](https://github.com/agastal/acrkchallenge-Release/issues)
with the app version (from the menu) and, if you can, the `events.log` of the session
(in `%TEMP%\acr-sessions`, the folder with the date and time of the session), or send the
diagnostics from the menu.
