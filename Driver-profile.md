# Driver profile

From 0.23.0 every connected driver has a page on the site with the numbers of their runs. It is **private by
default**: everyone sees it only if you turn on *Public profile on the site* in [Settings](Settings-and-shortcuts),
and *My profile* in the menu opens it for you even while it is private (see
[Privacy and data](Privacy-and-data#public-profile-on-the-site)).

The site works it all out from the runs the app already sent: there is nothing to do. The page updates with your
next run, and within an hour anyway (other drivers' runs move the places).

## What it shows, most important first

1. **Real Rally**: wins, podiums and Real Rallies played.
2. **Weekly**: wins, podiums and weeklies played (the old multi-stages apart, if you drove any).
3. **Records**: the stage + car combos of the time attack where you are first, and your place in the time attack's
   points standing.
4. **Km driven and grade**, then runs, distinct stages and cars, the stages and cars you use most, consistency.

Wins and podiums count only once a challenge has **closed**: an open one is listed, but its place is not final.

## Km driven

The km are the sum, run by run, of the stage's length:

- every run **finished and accepted** by the site counts, on **any stage**: the game's own, the recognised mods'
  and the [community stages](Community-stages). Not only ours;
- runs that were not finished (restart, back to the menu, retirements) do not count, nor runs still waiting (names to
  recognise, runs the game did not save to be validated) until the organiser settles them;
- only runs recorded by acrk-tray after connecting to the site count: the site does not know runs driven before, or
  with the app off;
- a stage's length is the one the game measured during the runs (the longest trace recorded there); until someone has
  measured it, the catalogue's length counts.

## Grade

The grade depends **only on the km driven**, and it **only goes up**: if a run is taken away and the km drop, the
grade reached stays.

| Grade | From |
| --- | --- |
| Rookie | 0 km |
| Amateur | 200 km |
| Expert | 500 km |
| Pro | 1000 km |
| Champion | 2000 km |
| Legend | 3500 km |

When a run takes you up a grade the app tells you. With a public profile, your name on the boards carries the grade's
badge.

## Consistency

How far your average is from your best time, in percent: **+0%** means every run as fast as the best. It is computed
on the stage + car combos you drove **at least 3 times**, each weighted by its runs. With fewer runs it shows «—».

## Records and places

- **Records**: for every stage + car you drove, your best time, the average, how many runs and your place on the time
  attack's board (which ignores the weather).
- **Places**: every published weekly, multi-stage and Real Rally whose board you are on, with place, time or
  retirement.
