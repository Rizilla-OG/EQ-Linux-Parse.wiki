# Files and Data

Everything is plain text, so you can back it up, read it or share it.

## `~/.config/eq-linux-parse/`

| File | Holds |
|---|---|
| `eq-linux-parse.ini` | every setting, window places |
| `triggers.txt` | your triggers |
| `pets.txt` | pets and their owners |
| `classes.txt` | players' classes |
| `mob_spells.txt` | named mobs' spells and their timing |
| `buffs.txt` | buffs seen on you (the Buffs tab's list; timers themselves are triggers in `triggers.txt`) |
| `buff_casters.txt` | how long each caster's buffs last on you |
| `my_spell_lengths.txt` | how long your spells last on others, per character |
| `spells_on_others.txt` | which of your spells on others show and warn |
| `worn_off.txt` | which spells say "worn off" |
| `spawns.txt` | spawn timers: zone, mob, respawn, last kill |
| `bests.txt` | personal bests |
| `records.txt` | raid records: fastest kill and top DPS per raid target |
| `raid_times.txt` | raid start and end set by hand in the raid night report, per night |

## `~/.local/share/eq-linux-parse/`

| Path | Holds |
|---|---|
| `history/` | fight history, one file per day |
| `loot.txt` | every loot line seen, kept for the loot helper |
| `archive/` | archived old parts of logs (gzipped) |
| `piper/`, `voices/` | the Piper program and voices |

## Discord voice

| Path | Holds |
|---|---|
| `~/.local/state/eq-linux-parse/discord_token` | the Discord sign-in (only you can read it; left out of settings backups) |
| `~/.cache/eq-linux-parse/avatars/` | downloaded Discord avatars; safe to delete |

The raid night report's **Post** writes its `.txt` parts to `~/.cache/eq-linux-parse` and deletes them once they are sent.

## Backing up and moving to a new computer

**File > Back up settings...** saves one `.zip` with your settings, triggers, timers, pets, classes, personal bests, loot and fight history. **File > Restore settings...** puts a backup back: the app reads the whole zip first and changes nothing if it's damaged, then closes, swaps the files in and starts again. Piper, voices and archived logs aren't in a backup; they're easy to get back.

A webhook URL is kept in your settings, so treat a backup like your settings: don't post it publicly.

## What it reads

- your `eqlog_<Character>_<server>.txt`
- `RaidRoster_<server>-<date>-<time>.txt` raid roster dumps (`/outputfile raidlist`) in the EverQuest folder, for the raid night report's attendance
- EverQuest's `spells_us.txt` and `spells_us_str.txt` (in the game folder, next to `Logs`) for buff, spell and recast lengths
- EverQuest's class pictures (`uifiles/default/<class>NN.tga`), only when **Class tags** is set to **Icons**. They're read while it runs and never copied or shipped.

It never touches the game itself, its memory or its network traffic.
