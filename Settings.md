# Settings

<img src="https://raw.githubusercontent.com/wiki/Rizilla-OG/EQ-Linux-Parse/images/settings.png" width="560" alt="The settings window, General section">

**File > Settings...** has every setting, in sections. Changes save at once. The menus keep quick toggles for the common ones.

## General
- the log being followed, **Open log...**, **Follow newest live log**
- class colors, class tags, hiding fights under 1k damage
- text size (takes effect next start)
- **Tray**: closing the window keeps it running in the tray (see [[Installation]] for what the tray needs)

## Overlay
- show the DPS meter, lock in place, hide the meter when there's no fight
- what it shows (damage, healing, tanking), rows, background opacity
- overlay frame rate in fights (10 to 60, default 30): how often the meter, alerts and combat text redraw
- the exp and AA line
- floating combat text
- Discord voice: show who's talking, show everyone in the channel, the Discord status and Sign out

## Alerts
- show the Alerts window, how long text stays up, text size
- death recap, **Show my last death**
- **Alert windows...**, **Edit triggers...**

## General: tray
- **Start hidden**: the main window starts in the tray (minimized with no tray icon)
- closing the window keeps it running in the tray

## Voice
- engine, volume, speed, Say hello, Silence
- Piper folder and voice file

## Timers
- melee range coach
- recast timers, and saying when they're ready
- your spells on others, and the warning before they fade
- spawn bars, saying when one is up, timing every mob

## Buffs
- fading alerts and how many seconds before, buff bars, **Choose buffs...**
- zones that stop buffs

## Sharing
- the Copy for chat format
- the raid night report's webhook (posts go out part by part, in order)

## Boxing
- add other characters' fights to the parse, **Characters...**

Everything is kept in `~/.config/eq-linux-parse/eq-linux-parse.ini` (see [[Files and Data]]).
