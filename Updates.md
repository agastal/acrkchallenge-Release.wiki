# Updates

*[Italiano](Aggiornamenti)*

From version 0.11.0 acrk-tray **installs its updates itself**: with one click, or by itself if you
let it. Before 0.11.0 you install the new setup by hand, once.

## How a new version is found

About 20 seconds after it starts, and then once a day, the app asks GitHub for the latest release
of this repository. When it is newer than yours, a notification says *Update available*, and
**Install update X.Y.Z** appears at the top of the menu.

## One click

Click **Install update X.Y.Z**. The app downloads the new setup from the release, checks its
signature, then installs it: the app closes, the new version is put in its place and starts again
by itself after a few seconds, with a notice saying which version you have now (a click on it
opens what changed). Settings, connection to the site and sessions stay as they are.

The app does not update while something is going on, because installing closes it for a moment.
If the game is open, times are being recorded, a challenge attempt is armed or running, or a time
is still waiting to be sent, it says *Not now* and waits: finish, then click again.

## By itself

In *Settings*, under **Check for new versions once a day**, tick **Install them by themselves, with
the game closed** (off by default). Then there is nothing to click: when a new version is out, the
app installs it as soon as nothing is going on (it looks again every few minutes), and the notice
after the restart tells you it happened.

## The signature

Every setup is signed by the organiser with a key that never leaves the organiser's PCs; the app
carries the other half of the key and installs only a setup whose signature checks out. A file
damaged on the way, or changed by anyone else, is refused: the app says so and installs nothing.
The setup and its signature (`acrk-tray-X.Y.Z-setup.exe.sig`) are both on the release page.

## By hand

You can still download `acrk-tray-X.Y.Z-setup.exe` from the
[Releases](https://github.com/agastal/acrkchallenge-Release/releases) page and run it, as before:
the setup closes the running app (a recording in progress is stopped cleanly), replaces it and
starts the new one.

The check can be turned off in *Settings* (**Check for new versions once a day**); the app then asks
GitHub nothing, installs nothing, and you find new versions on the Releases page.

The version you have is shown in the menu (*acrk-tray X.Y.Z*) and in the file's properties.
What changed in each version: [CHANGELOG](https://github.com/agastal/acrkchallenge-Release/blob/main/CHANGELOG.md).
