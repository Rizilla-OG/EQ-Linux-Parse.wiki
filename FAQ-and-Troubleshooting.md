# FAQ and Troubleshooting

### The overlays don't show over the game
Play EverQuest **windowed** or **borderless windowed**. Fullscreen covers everything.

### Does it work on Wayland?
Yes, through XWayland. Wayland doesn't let a window stay on top or place itself, so the app uses X11 for its windows. It's automatic.

### My log is huge. Will it be slow?
At start it reads only the last 128 MB (about two seconds), then follows new lines. **File > Archive old log...** zips the old part away (with EverQuest closed).

### Is it allowed?
It only reads the log file EverQuest writes for you, as EQLogParser and GINA do. It never touches the game's memory or network traffic.

### Does it work on TLP servers?
Yes. Pets, classes and NPC names from any era are learned as they show up.

### Someone's damage is missing or low
EverQuest only logs other players' hits within range and through your chat filters. For your own boxes, use [[Boxing]] to count them from their own logs. Pets count for their owner once known: have the pet `/pet who leader`.

### A buff's "fading" alert comes at the wrong time
Lengths are learned as buffs fade; the first few may be off. After new gear, use **Settings > Buffs > Learned lengths > Reset**. In the Nexus, PoK, the Bazaar and guild zones, timers hold still like the game's.

### Piper says "Phonemes must be one codepoint"
See [[Speech]]: delete the longer-than-one-character keys from the voice's `phoneme_id_map`.

### No voice at all
Pick a voice in Settings > Voice and press **Say hello**. The line beside it says what's missing (no Piper folder, no voice file, no espeak-ng).

### Does anything leave my computer?
No. No accounts, no telemetry, no update checks. The only exception is a webhook you set up yourself.

### Is there a Windows version?
Not yet. It's on the roadmap "if there's enough interest". Say so in [Discussions](https://github.com/Rizilla-OG/EQ-Linux-Parse/discussions) (Ideas).
