# Connecting to the site

*[Italiano](Collegamento-al-sito)*

acrk-tray sends nothing until you connect it to ACRK Challenge. The connection needs no account
and no password: a new driver name is approved at once, and the organiser approves a second PC
of a name already on the site.

1. Make sure your **driver name** is set (*Settings...*): it is the name the organiser sees and
   the one on the leaderboards.
2. Right-click the app's icon and choose **Connect to the site...**.
3. A notification shows a **code** (for example `ZC8-4HH`), and the menu reads *Waiting for
   approval (code)*. Tell the organiser the code, if they ask.
4. Once it is approved, a notification says **Connected**, the menu reads *Connected as
   &lt;name&gt;* and a welcome page opens in your browser (with the game open, a click on the
   notification opens it).

The site then hands the app a key, once; the app keeps it protected with Windows DPAPI in
`%LOCALAPPDATA%\acrk-tray`, and the site keeps only a fingerprint of it.

- **A second PC**: connect it with the same driver name; once the organiser approves it, both PCs send times for
  the same driver.
- **Connection lost**: if the site stops accepting this PC (the organiser removed it), a
  notification says so. Choose **Connect to the site...** again.
- A request that nobody approves expires after a day.

## After each stage

When a stage ends, the game rewrites its save file 15-20 seconds later; acrk-tray reads the
result from there and sends it. A notification tells the outcome:

| Notification | Meaning |
| --- | --- |
| *Result sent: position N* | the time is on the board |
| *received, waiting for the stage to be added* | the site does not know that stage or car yet: the organiser adds it and the time counts from then |
| *received ... the game did not save its weather* | not your best with that car on that stage, so the game kept no weather: the organiser confirms it from the screenshot |
| *Result refused by the site* | the reason is in the notification; the result is set aside, not retried |

Without a network, results wait in a queue and go out as soon as the site is reachable.

Windows holds notifications back while a game runs full screen: you find them afterwards in the
notification centre, and meanwhile each outcome has a sound (see
[Settings and shortcuts](Settings-and-shortcuts#sounds)).
