# Settings

<img src="https://raw.githubusercontent.com/wiki/Rizilla-OG/EQ-Linux-Parse/images/settings.png" width="560" alt="The settings window, General section">

**File > Settings...** has every setting, in sections. Changes save at once. The menus keep quick toggles for the common ones.

## General
- **Log**: the log being followed, **Open log...**, **Follow newest live log**
- **Tray**: **Start hidden** (the main window starts in the tray, or minimized with no tray icon), and closing the window keeps it running in the tray (see [[Installation]] for what the tray needs)
- **Meters**: class colors, **Class tags** (**Off**, **Text** or **Icons**, see [[Main Window#class-tags-and-icons]]), hiding fights under 1k damage, text size (takes effect next start)

## Overlay
- show the DPS meter, lock in place, hide the meter when there's no fight; its damage DPS over the whole fight (SDPS) or each player's own time (DPS)
- what it shows (damage, healing, tanking), rows, background opacity
- overlay frame rate in fights (10 to 60, default 30): how often the meter, alerts and combat text redraw
- the exp and AA line
- floating combat text
- Discord voice: show who's talking, show everyone in the channel, the Discord status and Sign out
- Discord Rich Presence: **Show what I'm doing on my Discord profile**, **Shows** (average DPS, average heals, zone, this fight's DPS or custom text), **Last fights**, **"Fighting <mob>" while fighting**, the Application ID, and its status (see [[Overlays#discord-rich-presence]])

## Alerts
- show the Alerts window, **Show bars for buffs on you** (off: no green bars, fading warnings still go), how long text stays up, text size
- death recap, **Show my last death**
- **Alert windows...**, **Edit triggers...**

## Voice
- engine, volume, speed, Say hello, Silence
- Piper folder and voice file

## Timers
- melee range coach
- recast timers, and saying when they're ready
- your spells on others, and the warning before they fade
- spawn bars, showing and saying when one is up, timing every mob, **Spawn timers...**

## Buffs
- **Buff timers...** opens the trigger editor's Buffs tab: buff timers are triggers (see [[Timers]])

## Sharing
- the Copy for chat format
- **Post to Discord**: your parse channel's webhook, for the header's **Post to Discord** button (greyed out while empty).
- **Raid night report**: where the report's **Post** button sends it (one message with a `.txt` per part). Empty: no posting.

## Boxing
- add other characters' fights to the parse, **Characters...**

Everything is kept in `~/.config/eq-linux-parse/eq-linux-parse.ini` (see [[Files and Data]]).
