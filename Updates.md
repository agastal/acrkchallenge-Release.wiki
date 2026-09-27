# Updates

*[Italiano](Aggiornamenti)*

acrk-tray checks for new versions by itself and **never installs anything on its own**.

- About 20 seconds after it starts, and then once a day, the app asks GitHub for the latest
  release of this repository.
- When it is newer than yours, a notification says *Update available*, and **Download update
  X.Y.Z...** appears at the top of the menu. Clicking either opens the release page.
- Download `acrk-tray-X.Y.Z-setup.exe` and run it. The setup closes the running app (a
  recording in progress is stopped cleanly), replaces it and starts the new one. Settings,
  connection to the site and sessions stay as they are.

The check can be turned off in *Settings* (**Check for new versions once a day**); the app then
asks GitHub nothing, and you find new versions on the
[Releases](https://github.com/agastal/acrkchallenge-Release/releases) page.

Avoid updating in the middle of a challenge attempt: closing the app while you drive it counts
as leaving the stage.

The version you have is shown in the menu (*acrk-tray X.Y.Z*) and in the file's properties.
What changed in each version: [CHANGELOG](https://github.com/agastal/acrkchallenge-Release/blob/main/CHANGELOG.md).
