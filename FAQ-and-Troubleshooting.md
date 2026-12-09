# FAQ and Troubleshooting

### The overlays don't show over the game
Play EverQuest **windowed** or **borderless windowed**. Fullscreen covers everything.

### Does it work on Wayland?
Yes, through XWayland. Wayland doesn't let a window stay on top or place itself, so the app uses X11 for its windows. It's automatic.

### My log is huge. Will it be slow?
At start it reads only the last 128 MB, then follows new lines. The windows show right away while it reads (a progress bar in the status line; about a second for 90 MB). **File > Archive old log...** zips the old part away (with EverQuest closed).

### Is it allowed?
It only reads the log file EverQuest writes for you, as EQLogParser and GINA do. It never touches the game's memory or network traffic.

### Does it work on TLP servers?
Yes. Pets, classes and NPC names from any era are learned as they show up.

### Someone's damage is missing or low
EverQuest only logs other players' hits within range and through your chat filters. For your own boxes, use [[Boxing]] to count them from their own logs. Pets' damage counts for their owner once known: have the pet `/pet who leader`. Until then a summoned pet shows on its own row as "Name (pet)".

### A buff's "fading" alert comes at the wrong time
Lengths come from the game's spell file, so focus items and AAs that stretch a buff aren't counted: change that buff's trigger (its timer length or warning) in the Buffs folders of the trigger list.

### The raid night report is missing people
EverQuest doesn't always list everyone already in the raid when you join. Type `/outputfile raidlist` in game: the report reads the dump from your EverQuest folder and fills them in. See [[Raid Tools]].

### Discord Rich Presence doesn't show
Check that the Discord desktop app is running, the **Application ID** in Settings > Overlay is your app's (numbers only), and in Discord **User Settings > Activity Privacy > Share your detected activities with others** is on. The status line in Settings says what's wrong. See [[Overlays#discord-rich-presence]].

### Class icons don't show
**Class tags** must be on **Icons** (Settings > General > Meters, or Overlay > Class tags). The pictures come from your own EverQuest folder (`uifiles/default`, next to `Logs`), so the log you follow has to be inside the game's folder. With no EverQuest folder, or for a class with no picture, the text tag ("MNK") shows instead.

### Piper says "Phonemes must be one codepoint"
See [[Speech]]: delete the longer-than-one-character keys from the voice's `phoneme_id_map`.

### No voice at all
Pick a voice in Settings > Voice and press **Say hello**. The line beside it says what's missing (no Piper folder, no voice file, no espeak-ng).

### There's no tray icon
Install the AppIndicator library (`libayatana-appindicator` on Arch) and restart. On GNOME you also need the AppIndicator extension. See [[Installation]].

### I started it again and only the old window came up
That's on purpose: one copy at a time. A second start brings the running one to the front.

### Can I show a fight to someone who doesn't have the parser?
Yes: Replay tab, **Export replay...**. It's one web page that opens in any browser. See [[Fight Replay]].

### Does anything leave my computer?
No accounts, no telemetry, no update checks. Only what you turn on yourself talks to anything: webhooks you set up, the Discord voice window and Rich Presence (through your Discord desktop app; voice also downloads people's Discord avatars), and the Piper download in setup.

### Is there a Windows version?
Not yet. It's on the roadmap "if there's enough interest". Say so in [Discussions](https://github.com/Rizilla-OG/EQ-Linux-Parse/discussions) (Ideas).
