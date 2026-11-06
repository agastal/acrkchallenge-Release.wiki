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
   starts after the restart counts as that one, and a notification says so.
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

## Rally (Rally Weekend)

From 0.19.0 a rally of the site is driven in the game's **Rally Weekend**, which has a weather and an
hour for each stage, the service park and the race rules. In the *Challenges* window it has a card of
its own (violet when it is a test) and the button **Prepare the rally**:

1. close the game: the app writes into its save, and the game rewrites the save when it closes;
2. *Prepare the rally* and confirm: the app keeps a copy of the save in
   `%LOCALAPPDATA%\acrk-tray\save-backups`, writes stages, weather, hour, car and rules into the Rally
   Weekend and starts recording times;
3. open the game: **Racing > Rally > Rally Weekend > START RALLY**, pick the tyres and confirm;
4. drive the stages in order. **Do not change weather, hour, car or rules in the menu**: the stage
   would not count.

There is nothing to arm and restarts are allowed: the **first saved result** of each stage inside the
rally's window counts. After each stage a balloon says whether it is valid or why it does not count
(weather, hour, car or rules other than the rally's). If the rally is already under way in the game,
the app only tells you to carry on. A stage not driven before the close counts as a retirement.
