# Getting Started

<img src="https://raw.githubusercontent.com/wiki/Rizilla-OG/EQ-Linux-Parse/images/setup.png" width="640" alt="The first-run setup window: your log, a voice, the overlays">

The first time you start it, a **setup window** walks you through the steps below: your log, a voice (with a one-click download of Piper) and the overlays. You can open it again any time from **File > Setup...**. The rest of this page covers the same ground in more detail.

## 1. Turn on logging in EverQuest

Type `/log on` in game. EverQuest writes `eqlog_<Character>_<server>.txt` in its `Logs` folder and keeps adding to that one file forever.

## 2. Start the parser

Run `eq-linux-parse`. It finds the newest log in Steam's EverQuest folder (`~/.local/share/Steam/steamapps/common/Everquest F2P/Logs`). For a log somewhere else use **File > Open log...**; **File > Follow newest live log** goes back to following whichever character you play.

On start it reads the last 128 MB of the log (about two seconds), so recent fights, pets, classes and timers are there from the first second.

## 3. Play windowed or borderless

The overlays sit on top of the game window. Fullscreen EverQuest covers them, so use windowed or borderless windowed mode.

## 4. Place the overlays

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/overlay-live.png" width="300" alt="The DPS meter, locked over the game"> <img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/alerts-live.png" width="380" alt="The Alerts window over the game">

The overlays start **unlocked**: each shows a gold frame and sample text. Drag them where you want them and resize from the corner, then choose **Overlay > Lock in place**. Locked, they're see-through, the mouse clicks straight through to EverQuest, and they're invisible while they have nothing to show.

- **DPS meter**: Overlay > Show overlay
- **Alerts window**: Triggers > Show alerts window
- **Floating combat text**: Overlay > Floating combat text
- **More alert windows**: Triggers > Alert windows...

## 5. Tell it about your pets

Pet damage counts for its owner (the hits a pet takes, and its deaths, stay on its own row). Pets are learned from log lines on their own, and you can teach one at once: target it and type `/pet who leader` (have your pet say it). Pets are saved for good, since a pet's name never changes.

## 6. Triggers

Open **Triggers > Edit triggers...** to write your own or **Import...** an EQLogParser `.tgf` pack or a GINA `.gtp` package. Imported triggers come in switched off; tick the folders you want. See [[Triggers]].

## 7. Settings

**File > Settings...** has every option in one place. See [[Settings]].
