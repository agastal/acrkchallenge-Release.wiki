# Challenges

*[Italiano](Sfide)*

ACRK Challenge has three kinds of events:

- **Time attack**: always open. Every stage, car, conditions and direction has its board, and
  every run you drive counts, as long as acrk-tray is recording (below).
- **Weekly**: one stage in a time window.
- **Multi-stage**: several stages, each with its own window, sometimes to be driven in order
  or with the car of the first stage.

A weekly or multi-stage event can count **every run** in the window, or give a limited number
of **attempts** (one-shot, or best of N). With limited attempts you have to **arm** the
attempt in the app before driving: that is what the Challenges window is for.

▶ **[The video](https://youtu.be/zv3PF5JNkZ8)** shows all this in three minutes: recording the time attack,
arming an attempt, what retires it and the multi-stage rules (in Italian, with English subtitles).

## Time attack

Nothing to arm and nothing to choose in the Challenges window: what counts is that acrk-tray **is
recording** while you drive.

1. Before driving, click the app's icon, or choose **Start recording times** from the menu (right click)
   or press the shortcut (Ctrl+Shift+F9 by default). The icon turns amber, then red once the game
   is found.
2. Drive as many stages as you like: every finished stage reaches the site with its time, and your
   best on each combination of stage, car, conditions and direction goes on its board.
3. When you are done, click the icon again, **Stop recording times** or Ctrl+Shift+F10, or leave it on.

Not to have to think about it, turn on *Record by itself while the game is open* in
[Settings](Settings-and-shortcuts): the recording starts when you open the game and stops when
you close it.

Without recording times on, the runs you drive are not sent. The same goes for a weekly or multi-stage
event that counts every run. Arming an attempt (below) starts the recording by itself and stops it
when the attempt ends, unless the game is open and the automatic recording is on.

![Starting and stopping recording times from the app's menu](https://raw.githubusercontent.com/agastal/acrkchallenge-Release/main/media/time-attack-en.png)

---

## Weekly and multi-stage

### The window

Open it from the app's menu: **Challenges...** (it needs the app to be
[connected](Connecting-to-the-site)). Each card is one stage:

- the event on top, the stage below (`SS2` in a multi-stage event);
- conditions, cars allowed, closing date and attempts;
- the status on the right:

| Status | Meaning |
| --- | --- |
| **Ready** | you can arm an attempt |
| **Armed** / **Running** | your attempt is armed / you are driving it |
| **Waiting for validation** | the game did not save your run: the organiser checks it and closes the attempt; just wait |
| **Done** | you finished it |
| **Retired** | the attempt ended without a valid finish |
| **No attempts left** | all attempts used |
| **Every run counts** | nothing to arm: your best run in the window counts |
| **Not open yet** / **Closed** | outside the stage's window |
| **Close the previous stage first** | a multi-stage event to be driven in order |

![Challenges window](https://raw.githubusercontent.com/agastal/acrkchallenge-Release/main/media/challenges-en.png)

The box under the list gives the rule of the selected stage. **Refresh** reloads the list.

### Driving an attempt

1. Select a **Ready** stage and press **Start my attempt** (or double-click it).
2. Confirm. The warning is explicit on purpose: with one attempt, a restart is a retirement.
   With more than one, a restart retires this attempt and arms the next at once: the run that
   starts after the restart counts as that one, and a notification says so. The same after the
   finish: with attempts left, driving the stage again without leaving it (from the results screen,
   say) makes the run that starts the next attempt, armed by the app (from version 0.21.0). Going
   back to the menu ends the wait: arm the next one from the window.
3. The app arms the attempt on the site, starts recording if it was not on, and shows
   *Attempt armed: drive the stage now, without restarting*.
4. In the game, load **that stage with an allowed car and the challenge's conditions**, and
   drive it to the finish.
5. After the finish (about 20 seconds, the time the game takes to save) a notification says
   *Attempt closed* with the time that counts.

An armed attempt you have not started yet can be given up with **Cancel attempt**.

### What retires an attempt

| Reason | When |
| --- | --- |
| restart mid-stage | you restarted the stage |
| left the stage | you went back to the menu, or stopped the recording, before the finish |
| wrong stage / conditions / car | the run does not match the challenge |
| car changed since the first stage | a multi-stage event that binds the car of SS1 |
| game closed | the game was closed before the finish |
| time limit reached | a started attempt with no result after 45 minutes |

A pause is not a retirement. An armed attempt nobody starts lapses after 6 hours or when the
stage closes. The organiser can give an attempt back if something went wrong on the app's
side.

**In a multi-stage event** a retirement, or a stage that closes without your run, follows the
event's rule, written on its page:

- **back in with a penalty**: on that stage you get the time of the slowest driver who finished it,
  plus the event's penalty (e.g. +5:00), and you stay in the overall standing. While the stage is
  open that time can still grow;
- **out of the rally**: you leave the overall standing and are listed last, with no position.

### Warning before the start

With an attempt armed, when a stage starts loading the app compares it with the challenge's. If
it is clearly another stage, it plays three equal notes and shows *Check the stage*: go back to
the menu **before the start** and load the right one. Leaving before the start costs nothing;
once you drive it, the site retires the attempt as *wrong stage*.

The check is on the stage's name only: the direction (normal or reverse) and the car cannot be
told apart from what the game shows, since those words are in your language. The site still
checks all of them after the run, so look at the game's session screen before you drive.

## Real Rally

A **Real Rally** is a real rally over several days, driven whenever you like during the week: it runs in
the game's **Rally Weekend** mode, which has a weather, an hour and track conditions for each stage, the
service parks and the race rules (damage, wear, failures, penalties). The full guide for drivers is on
the site: <https://ch.acrkhotlap.workers.dev/real-rally>.

It needs acrk-tray **0.20.0** or later. In the *Challenges* window the Real Rally has a card of its own,
in violet, with the state of each stage and the button **Prepare the rally**.

### Prepared by the app

With *Prepare the open Real Rally by itself* (in [Settings](Settings-and-shortcuts), on by default)
there is nothing to press: with the game closed the app writes the open Real Rally into the game's save
(stages, weather, hour, track conditions, car, rules), after keeping a copy in
`%LOCALAPPDATA%\acrk-tray\save-backups`. It tries at start, when you close the game and every 30
minutes with the game closed; a balloon says when it is ready, and when the game opens the recording of
times starts by itself. Free practice and time attack results are not touched.

- A Real Rally that has closed and is still under way in the game is replaced by the new one: its
  stages not driven count as retirements.
- A Rally Weekend of your own in progress is left alone: a balloon asks you to finish it or retire,
  and the Real Rally is prepared the next time the game closes.

By hand: close the game, *Challenges...* → the Real Rally card → **Prepare the rally** → confirm.

### In the game

1. **Racing > Rally > Rally Weekend**: stages, weather, hours and car are already set. **Change
   nothing in the menu** (weather, track conditions, hour, car, rules): the stage would not count.
2. **START RALLY**, pick the tyres (J) and **CONFIRM**.
3. Drive the stages in order. After the finish wait about twenty seconds: the game saves the result,
   the app sends it and a balloon says whether the stage is valid or why it does not count.
4. At the service parks repair the car and change tyres: damage and wear carry over to the next park.

You can stop and carry on another day, but **only from a service park**: quit the game from there and the
rally stays under way. Closing the game any other way (Alt+F4, or mid-stage) makes the game start again
from the first stage: the stages already driven stay valid, driving them again does not count.

### Rules

- **Every stage at the first go.** A restart from the pause menu, or the game closed mid-stage or
  before the result is saved, retires the stage (*restart mid-stage*). Going back to the menu mid-stage is a retirement for
  the game too.
- The **first result** of each stage inside the rally's window counts; a stage driven again does not
  (*already driven, the first result counts*).
- Weather, hour, track conditions, car and rules must be the rally's: otherwise the stage is retired
  (*conditions differ from the challenge*, *car not allowed*, *race rules changed in the menu*).
- A stage not driven before the close counts as a retirement; the overall standing follows the rally's
  rule for retirements (see *In a multi-stage event* above), written on its page.
- There is nothing to arm. The app must however **record from the start of the stage**: with
  *Prepare by itself* the recording starts by itself when you press START RALLY, or when a stage of the
  rally loads with the Rally Weekend in progress (as when you take it up again from the service park).
  Opening the game, or driving in another mode, does not start it.
- The stages of a Real Rally arrive **with no pictures**: weather, hour, conditions and rules are read
  by the app from the save and checked by the site.

