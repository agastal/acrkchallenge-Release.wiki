# Driver panel

*[Italiano](Pannello-pilota)*

The **driver panel** is a wide, short window for a second monitor, so you can start a run and
keep an eye on the essentials without alt-tabbing out of the game. It is **off by default**: open
it from the menu (right click on the icon) → **Driver panel...**.

![The driver panel](https://raw.githubusercontent.com/agastal/acrkchallenge-Release/main/media/driver-panel-en.png)

From the left:

- **The ON/OFF button**. What it does follows what you picked in the combo:
  - **Time attack**, or a challenge where every run counts: **START** begins recording, **STOP**
    ends it.
  - **A one-shot or best-of-N challenge**: **START** arms the attempt (the recording then starts
    by itself); **STOP** gives an armed attempt up. While an attempt is running the button is
    disabled, so you cannot retire it by mistake.
  You can press START before the game is open: the recorder waits for it.
- **The combo** to pick the time attack or one of your open challenges (the same list as the
  [Challenges](Challenges) window).
- **The data**, while the game is running: the condition the challenge wants, the stage clock,
  the **gap to your record** (below), your speed and gear, and two bars that grow with the
  **throttle** (green) and the **brake** (red). Before the game is open it reads *waiting for the
  game*.

## The gap to your record

Beside the clock the panel shows how far ahead (**−1.234**, green) or behind (**+0.560**, red) you
are against your best time on the same stage, with the same car and the same condition; top right
it says what it compares with (*vs my record 2:33.663 · dry*). At the finish it holds the final gap
until the next start.

The game gives no split times during a run, so the panel records your clock at every metre itself
and compares at the same point of the road. The reference comes about like this:

- it takes a run **finished with the panel open and time recording on**: your record from before
  this version has no trace, and the first finished run becomes the reference;
- from then on, every faster run on the same stage, car and condition replaces it;
- a run's weather is known only when it is your record on that stage and car (the game's save says
  so); the others stay a *weather unknown* reference. In the time attack the panel compares with
  the fastest of your references; in a challenge only with the one for the condition it requires.

These references stay on your PC (`%LOCALAPPDATA%\acrk-tray\traces`). Separately, from 0.16.0 the
recording sends each finished run's trace with its time, panel open or not: see
[Privacy and data](Privacy-and-data).

The game does not expose the live weather, so the panel shows the **condition the challenge
requires**, not the weather around you.

## Position, size and always-on-top

Drag the window to the monitor you want and resize its width (the height is fixed). The panel
**remembers its position and size**, and whether it was open, so it comes back where you left it
the next time you start the app — a panel parked on a second monitor stays there.

By default it stays **above other windows**; turn that off in
[Settings](Settings-and-shortcuts) (*Keep the driver panel above other windows*).

## The overlay on the game

Menu → **Game overlay** puts a small see-through box over the game itself, with what the game's
HUD lacks (clock, speed and gear are left to the game):

- a **dot** for the recording: yellow when times are not being recorded, green when they are and
  you are ready, red while a run is on the clock;
- the **attempt** of the challenge (*attempt 1/2 · armed*) or the **condition** it wants;
- the **gap to your record**, big, green or red as in the panel, with its trend over the last
  seconds; your **record** and the **finish** time if the gap holds;
- a bottom line when the stage you loaded is **not the challenge's**, or with what became of your
  last run: sending, waiting to be sent (offline), sent with its place on the board, not sent and
  why, attempt valid or retired.

It shows only with a stage loaded and the game on screen, and clicks go through it to the game. It
does not appear in screenshots, in the picture the app takes of the session screen, nor in screen
recordings or streams. Best with the game in borderless window mode.

**Placing it**: menu → **Place the overlay**, or the shortcut (Ctrl+Shift+F8 by default,
[Settings](Settings-and-shortcuts)). Drag it where you want it, then double-click it or press the
shortcut again to fix it. While you place it, the dot is a button that starts and stops recording
times. The overlay remembers where you put it and whether it was on.

The overlay is drawn from the same data as the panel, so the panel itself need not be open.

The panel is an extra: the icon, the menu and the [Challenges](Challenges) window keep working as
before, and it reads the same shared memory the app already uses while recording — it sends
nothing of its own (see [Privacy and data](Privacy-and-data)).
