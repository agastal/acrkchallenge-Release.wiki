# Community stages

*[Italiano](Stage-della-community)*

Besides the game's own stages, ACRK Challenge has stages of its own: the first are the 8 of
**Sardinia** (Monte Lerno, Argentiera, Aggius, Capo Caccia, each both ways). acrk-tray downloads
them, installs them into the game and removes them whenever you like.

## Installing them

1. Close the game.
2. The app's menu → **Community stages...**: the window lists the stages, how much there is to
   download (about 1.6 GB) and how much space they take in the game (about 3.7 GB).
3. **Install**. The app downloads the files, checks them and copies them into the game's `~mods`
   folder. If you close the app halfway, the download resumes where it stopped.
4. Open the game: the stages are in the menu, under the **Sardegna** location.

The stages are made for one version of the game. When Steam updates Assetto Corsa Rally, the
app turns them off by itself (an old stage can make the game fail) and tells you; when their new
version is out, **Update** downloads only what changed.

A Real Rally on community stages can only be prepared with the stages installed:
**Prepare the rally** tells you before writing the calendar.

## Removing them

Menu → **Community stages...** → **Uninstall**, with the game closed. The app removes only the
files it put there (other mods stay) and the game is back as it was. Uninstalling acrk-tray
asks whether to remove the stages too.

## If you already have Sando Rally (or other added stages)

The game takes **one list of added stages only**: whoever adds stages replaces the game's whole
list. Sando Rally (Chile BioBio) has its own, the community stages have theirs, and the two
cannot be there together. While the other list is there, the **Community stages...** window
shows a red notice with the files' names and the folder, and **Install** stays off.

To switch to the community stages:

1. Close the game.
2. Remove Sando's list with **its own** program, *Sando Rally Original Stage Manager*:
   **Clean up everything** (or uninstalling its stage). It removes its files and leaves other
   mods as they are. Keep the Sando zip you downloaded: you need it to put Sando back.

   Without Sando's manager, by hand: click the red notice, the game's `~mods` folder opens with
   the file selected. Move **out of `~mods`** (into a folder of yours, not the recycle bin) every
   file with that name: there are three, `.pak`, `.utoc` and `.ucas`. The folder is usually

   `C:\Program Files (x86)\Steam\steamapps\common\Assetto Corsa Rally\acr\Content\Paks\~mods`

3. Open **Community stages...** again: the red notice is gone, click **Install**.

To go back to Sando: **Uninstall** in the community stages window, then install Sando again with
its manager.

The same goes for **ACR Extra Stages** stages you installed yourself.

**Stages converted from WRC Generations** (*Sando Rally Stage Export Tool*) are a list of their
own too, but they are **not in `~mods`**: the tool puts them in the game's `Paks` folder, one level
up, as `pakchunk99-WrcgStages_P.pak`, `.ucas` and `.utoc`. With the game closed, move those three
files out of

`C:\Program Files (x86)\Steam\steamapps\common\Assetto Corsa Rally\acr\Content\Paks`

into a folder of yours, and put them back when you want those stages again (the community stages
are then hidden). From the next version the app sees them too: the red notice names them, and a
rally on the community stages is not prepared while they hide them.

While the community stages are installed, Chile BioBio is not in the game's menu, so you cannot
drive it for the site's time attack.
