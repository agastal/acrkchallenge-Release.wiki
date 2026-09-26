# Settings and shortcuts

*[Italiano](Impostazioni-e-scorciatoie)*

**Settings...** in the dot's menu holds:

- **Driver name**: required, 60 characters at most; the name on the leaderboards.
- **Language**: *Automatic* follows the Windows display language when it is English, Italian,
  French, German or Spanish, English otherwise. The window switches as soon as you pick one
  (Cancel goes back).
- **Splash** at start: on by default.
- **Shortcuts**: three global keys that work while the game is in front.

| Command | Default |
| --- | --- |
| Start session | Ctrl+Shift+F9 |
| Stop session | Ctrl+Shift+F10 |
| Add mark | Ctrl+Shift+F11 |

- Click a field and press the new combination; **Clear** removes it, **Defaults** restores all
  three. A key pressed without Ctrl or Alt becomes Ctrl+Alt+key.
- The same combination for Start and Stop makes it a toggle.
- A combination taken by another program is refused with a message. While acrk-tray runs, the
  game does not receive the keys used as shortcuts.
- Each shortcut plays a sound, since the app is out of sight: rising for start, falling for
  stop, a short beep for a mark, a low tone when the command cannot run.

You rarely need them: arming a challenge attempt starts the recording by itself, and stops it
when the attempt ends. A session started by hand stays on until you stop it, and every run in
it reaches the time attack.

## The menu

| Item | What it does |
| --- | --- |
| Download update X.Y.Z... | only when a newer version is out: opens its release page |
| Start / Stop session, Add mark | the recording (the mark stamps the next sample, for debugging) |
| Connect to the site... / Connected as ... | see [Connecting to the site](Connecting-to-the-site) |
| Challenges... | see [Challenges](Challenges) |
| Settings... | this page |
| Open sessions folder | `%TEMP%\acr-sessions`, one folder per recorded session |
| acrk-tray X.Y.Z | the version you have |
| Exit | stops any recording and closes the app |

Settings are saved in `%LOCALAPPDATA%\acrk-tray\config.ini`.
