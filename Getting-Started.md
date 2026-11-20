**English** · [Deutsch](Getting-Started-de) · [Español (España)](Getting-Started-es) · [Español (Latinoamérica)](Getting-Started-la) · [Français](Getting-Started-fr) · [Italiano](Getting-Started-it) · [Polski](Getting-Started-pl) · [Português (Brasil)](Primeiros-Passos) · [Русский](Getting-Started-ru) · [日本語](Getting-Started-ja) · [简体中文](Getting-Started-zhs) · [繁體中文](Getting-Started-zht)

# Getting started

## Download

Get the newest **WOTH2-Toybox-<version>-windows-x86_64.zip** from the [Releases page](https://github.com/mistersprinkles1/woth2-toybox/releases/latest). It's about 160 MB and free. It works on Windows 10 and 11. On Linux, get **WOTH2-Toybox-<version>-linux-x86_64.tar.gz** from the same page.

No PC, or playing on a console? Use the website: [woth2toybox.com](https://woth2toybox.com). See [Website and consoles](Website-and-Consoles).

## Install

1. Right-click the zip > **Extract All**.
2. Open the folder and double-click **WOTH2 Toybox**.
3. A card asks **Install the Toybox?**
   - **INSTALL** puts it in your Start menu and on your Desktop, like any other program. It takes a few seconds, then the Toybox opens again. After that you can delete the folder you downloaded.
   - **NOT NOW** runs it from the folder this time and asks again next time.
   - **KEEP IT HERE** runs it from the folder and never asks again.

Uninstall it any time from **Windows Settings > Apps > Installed apps**. Your notes and settings stay either way.

It runs with Windows 11 Smart App Control turned on. The only programs in the zip are the official Godot and Node.js files, both signed by their makers. Everything else is data.

**Linux:** unpack the file and run **WOTH2 Toybox**. There's no install card. It runs from the folder you unpacked.

## First start

**1. The notice.** A big notice says the Toybox is an unofficial fan-made tool. Press **I UNDERSTAND**. It shows every start until you tick **Don't show this again**. You can bring it back with **Settings > SHOW THE NOTICE AGAIN**. **JOIN THE DISCORD** on the notice opens the Toybox Discord in your browser. The notice stays up.

![Start notice](images/notice.png)

**2. Finding your save.** The Toybox finds your Way of the Hunter 2 save by itself, under:

```
%LOCALAPPDATA%\WOTH2\Saved\SaveGames\Account_<number>\SaveData.nrgs
```

If more than one Steam account plays on the PC, it uses the save of the account logged in to Steam right now.

If it can't find a save you get **No save file found** with three buttons:
- **SELECT MY SAVE FILE…** pick a save from somewhere else (.nrgs or .bak).
- **I PLAY ON CONSOLE** use it without a save: the full map, every herd and need zone, your notes and the encyclopedia.
- **TRY AGAIN** look again.

**3. Finding the game.** The Toybox reads the maps and the encyclopedia from the game's own files, so it looks for the game in your Steam libraries. If it can't find them you get **Where is the game?** Press **FIND THE GAME FOLDER** and pick the folder named "Way of the Hunter 2". To see where that is: in Steam, right-click the game > Manage > Browse local files.

**4. First time on each map.** The first time you open a map it says *First time on New Laurentia: reading the game files* with a loading bar. That only happens once. After a game update it may happen again.

**5. One-time cards.** You may see a card about what's new, and one called **Help make trophy scores better** that asks about sharing your kills. See [Settings](Settings#help-make-trophy-scores-better).

## The screen

The top bar is on every page:

| Button | What it does |
|---|---|
| **MAP** | The hunting map. See [Map](Map). |
| **STATS** | Your hunting log in numbers and charts. See [Stats](Stats). |
| **ENCYCLOPEDIA** | The game's codex plus how trophies, herds and more work. See [Encyclopedia](Encyclopedia). |
| **SAVES** | Backups and save copies. See [Saves](Saves). |
| **CHALLENGES** | Daily and weekly challenges and your rewards. See [Challenges](Challenges). |
| **LEADERBOARD** | Compare your hunting with other Toybox hunters. See [Leaderboard](Leaderboard). |
| **SETTINGS** | Every option. See [Settings](Settings). |
| **REFRESH** | Reads the save again (F5). Safe while the game runs. |
| **WHAT'S NEW · v1.3.1** | What changed, version by version. The number is the version you have. |
| **IN-GAME MOD** | Toybox Stats, the mod that puts your hunting ledger inside the game: download it and see how to put it in, for Windows and for Steam Deck / Linux. |
| **WIKI** | Opens this wiki. |
| **DISCORD** | Opens the Toybox Discord in your browser. |
| **FEEDBACK** | Send a bug report, correction, request or opinion. |
| **?** | Keys and mouse (F1). |
| **☕** (small cup, far right) | Support the Toybox. It doesn't unlock or buy anything. |

While the game is running the top bar shows **GAME RUNNING · VIEW ONLY** in red. Everything still works. Only LOAD, IMPORT A SAVE and START FRESH on the Saves page wait until the game is closed.

## Keeping up with the game

When the game saves, the Toybox sees the new save and reads it by itself (*The game saved. Showing the new save.*). You can play with the Toybox open on a second screen. If you'd rather click yourself, set **Settings > New saves** to **I click REFRESH**: the REFRESH button turns gold when there's a new save.

The game only writes to the save when it saves, so new harvests show up after your next save in the game.

## Updates

When a new version is out, a card says **New version: X**:
- **UPDATE NOW** downloads it (about 160 MB), puts it in place and opens the Toybox again. Your notes, settings and saves stay.
- **LATER** asks again next start.

On Linux the card has **DOWNLOAD** instead: get the new file and unpack it over the old one. Your notes, settings and saves stay.

Don't want to wait for the next start? **Settings > Updates > CHECK FOR UPDATES** looks right away.

After the update a message says *Updated to X.* If something went wrong it says why, and you can download the new zip from [Releases](https://github.com/mistersprinkles1/woth2-toybox/releases/latest) yourself.

Press **WHAT'S NEW** in the top bar to see what changed.

## Where things are kept

- Your notes, pins and settings stay on your PC in the Toybox's own folder. They never go in your game save.
- Copies made on the Saves page go in `%LOCALAPPDATA%\woth2-toybox\backups`.
- Want your notes on another PC or phone too? Turn on [Cloud save](Settings#cloud-save).
