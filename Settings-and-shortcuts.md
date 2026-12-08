# Settings and shortcuts

*[Italiano](Impostazioni-e-scorciatoie)*

**Settings...** in the menu holds:

- **Driver name**: required, 60 characters at most; the name on the leaderboards.
- **Language**: *Automatic* follows the Windows display language when it is English, Italian,
  French, German or Spanish, English otherwise. The window switches as soon as you pick one
  (Cancel goes back).
- **Show the splash screen at startup**: on by default.
- **Start acrk-tray when I sign in to Windows**: the app starts by itself, quietly (no splash).
  The setup's *Start with Windows* option sets the same thing; change it here at any time.
- **Check for new versions once a day**: on by default. Off, the app asks GitHub nothing (see
  [Updates](Updates)).
  - **Install them by themselves, with the game closed**: off by default. On, a new version is
    installed as soon as nothing is going on, with no click.
- **Record by itself while the game is open**: off by default. On, the recording starts when you open
  Assetto Corsa Rally and stops when you close it. Stopped by hand with the game open, it starts
  again the next time the game opens.
- **Prepare the open Real Rally by itself, with the game closed**: on by default (from 0.20.0). It
  writes the open Real Rally into the game's save and turns the recording on when you start it (START
  RALLY) or load one of its stages;
  see [Challenges](Challenges#real-rally).
- **Keep the driver panel above other windows**: on by default; see [Driver panel](Driver-panel).
- **Move the mouse pointer to a corner when a run starts**: off by default. On, when the clock starts
  the pointer goes to the bottom right corner of the game's screen, out of the way for the whole stage
  (from 0.12.0; it works while the app is recording, and leaves alone a pointer on another monitor).
- **Public profile on the site**: off by default (from 0.23.0). On, the site shows everyone the page with your
  numbers (km and grade, runs, favourites, records, places) and on the boards your name leads there; see
  [Privacy and data](Privacy-and-data#public-profile-on-the-site). *My profile* in the menu opens it for you anyway.
- **Shortcuts**: global keys that work while the game is in front.

| Command | Default |
| --- | --- |
| Start recording times | Ctrl+Shift+F9 |
| Stop recording times | Ctrl+Shift+F10 |
| Place the overlay | Ctrl+Shift+F8 |

- Click a field and press the new combination; **Clear** removes it, **Defaults** restores them all.
  A key pressed without Ctrl or Alt becomes Ctrl+Alt+key.
- The same combination for Start and Stop makes it a toggle.
- A combination taken by another program is refused with a message. While acrk-tray runs, the
  game does not receive the keys used as shortcuts.

You rarely need them: with the automatic recording there is nothing to start, and arming a
challenge attempt starts the recording by itself (and stops it when the attempt ends, unless the
game keeps it on). A recording started by hand stays on until you stop it, and every run in it
reaches the time attack.

## Sounds

The app is out of sight while you drive, and Windows holds notifications back while a game is
full screen, so what matters has a sound as well:

| Sound | When |
| --- | --- |
| two notes going up / down | recording times starts / stops (shortcut or a click on the icon) |
| one low tone | a shortcut cannot run (already recording, nothing to stop, no driver name) |
| one short high note | a time reached the site |
| three notes going up | a challenge attempt closed with a valid time |
| two notes going down | an attempt was retired |
| three equal notes | warning before the start: the stage loading is not the challenge's |

## The menu

A **right click** on the icon opens the menu. A **left click** starts or stops the recording;
with an attempt armed or on, it opens the menu instead, so as not to retire it by mistake.

| Item | What it does |
| --- | --- |
| Install update X.Y.Z | only when a newer version is out: installs it now, see [Updates](Updates) |
| Start / Stop recording times | records the runs you drive, for the time attack and the challenges where every run counts |
| Connect to the site... / Connected as ... | see [Connecting to the site](Connecting-to-the-site) |
| Challenges... | see [Challenges](Challenges) |
| Driver panel... | opens the [driver panel](Driver-panel) for a second monitor |
| Game overlay | turns the [overlay on the game](Driver-panel#the-overlay-on-the-game) on or off |
| Place the overlay | only with the overlay on: makes it draggable until you fix it |
| Settings... | this page |
| acrk-tray X.Y.Z | the version you have |
| Exit | stops any recording and closes the app |

The icon in the notification area is the app's stopwatch in grey while idle, an amber dot while
waiting for the game, a red dot while recording.

Settings are saved in `%LOCALAPPDATA%\acrk-tray\config.ini`; the start at sign-in is the
`acrk-tray` value under `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`.
