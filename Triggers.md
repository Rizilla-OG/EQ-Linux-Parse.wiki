# Triggers

A trigger watches the log for a line and then shows text, speaks, plays a sound and/or starts a timer. Open **Triggers > Edit triggers...**.

## The editor

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/triggers.png" width="700" alt="The trigger editor">

Folders on the left (tick a folder to turn its triggers on or off), the picked trigger on the right. **Test** tries the pattern against a line you type; **Test on my log** runs it over your log and shows what it would have matched. **Save** keeps your changes.

## Patterns

Plain text matches anywhere in the line, in any case. Tick **Regex** for full PCRE2. Both can use these codes:

| Code | Matches, and shows again as |
|---|---|
| `{C}` | your character's name |
| `{S}` `{S1}`... | any text: `{S}` in the outputs |
| `{N}` `{N1}`... | a whole number |
| `{N>=50}` `{10<=N2<20}` | a number that must pass the test |
| `{TS}` | a time like `90`, `1:30` or `2m:10s`; it sets the timer's length |
| `(?<who>...)` | a regex named group: `{who}` |
| `(...)` | a regex group with no name: `{1}`, `{2}`... |
| `{L}` | the whole line |
| `{COUNTER}` | how many times it fired close together: within 0.75 s of the first by default (set per trigger; tick **Each fire restarts it** for GINA's way of counting) |
| `{var:name}` | a variable another trigger set or counted |

**Line before**: a second pattern the line just before must match.

## What a trigger does

- **Show**: text in the Alerts window (or its own **Window**)
- **Say**: spoken (see [[Speech]])
- **Sound**: a sound file, played through PipeWire
- **Timer**: seconds (or `{TS}`), a bar name, a warning some seconds before the end with its own text and speech (skipped when it's as long as the timer), and what to do when it fires again: restart the bar, or ignore the new one. **Repeats** start the bar over and fire the trigger's own text again each time round
- **Ends early**: lines that stop the timer. Codes from the line that started it are filled in, so with `{S} has been mesmerized.` and an end line `{S} has been slain`, one mob dying ends only that mob's bar. **Early show** and **Early say** are what it shows and says then; left empty it uses the end text, and `{null}` says nothing
- **Lockout**: don't fire again for this long
- **Priority**: 1 is most urgent. A trigger's speech drops less urgent lines still waiting and cuts off a less urgent line being said; lines as urgent or more wait their turn (as in EQLogParser). Urgent ones show in red
- **Characters**: only for these characters (`Rizilla, Fennick`), empty for everyone
- **Variable**: set, add (count) or clear one, shown as `{var:name}`. A set can **forget after** some seconds, and the name can hold codes (`cast {spell}`)
- **Only if**: a condition on a variable, like `adds >= 3` or `phase == two`
- **Webhook**: post its text to a Discord webhook (https only)

## Example: a boss AE

```
Pattern   {S} begins casting Shadow Tempest
Show      TEMPEST - spread out!
Say       Tempest, spread
Window    Raid calls
Timer     30 s  "Next Shadow Tempest"
          warn at 5 s: "Tempest in five"
```

## Importing packs

**Import...** in the editor takes:

- **EQLogParser** `.tgf` packs (also `.tgf.gz`), with folders, timers (fast countdowns too), warnings, cancel lines and their own text, `{COUNTER}` windows, sounds and speech. A 2,700-trigger raid pack runs with no slowdown.
- **GINA** `.gtp` packages.

Imported triggers come in **switched off**; tick the folders you want, then Save. A pack's webhook URL is never imported, so a pack can't send your log anywhere.

Packs are never fully trusted: odd numbers in them (huge, negative, not a number) are brought into sensible ranges, a pattern that would take forever on a line gives up on that line instead of freezing the app, and a file that unpacks to over 256 MB is refused.

## Sharing your triggers

**Export...** in the editor saves triggers as a pack: everything, only the switched-on ones, or one folder and the folders inside it. It's EQLogParser's own format (`.tgf.gz`), so your guildmates can import it in EQLogParser on Windows or EQ-Linux-Parse on Linux.

Things that could be private stay out of a shared pack: webhook addresses are never written, sounds go by file name only (not the folder on your disk), and per-character limits are left off.

## Triggers you don't need to write

These come built in, no trigger needed (see [[Timers]]): recasts, spawns and the melee range coach.

Buff timers are triggers you make in one click: the editor's **Buffs** tab makes them from the game's spell file (your buffs and disciplines, your spells on others, "worn off" alerts). See [[Timers]].

## A trigger from a log line

Right-click a line in the [[Log Window]] (Search, or what was said in Chat) > **Make trigger from this line**. Your name becomes `{C}` and each number `{N}`, `{N2}`..., so the same line with other numbers fires too. It lands unsaved in a "From the log" folder; set what it shows or says, then Save.

## Stopping speech

**Silence** in the editor stops speech and every running trigger timer.
