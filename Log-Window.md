# Log Window

<img src="https://raw.githubusercontent.com/Rizilla-OG/EQ-Linux-Parse/master/docs/assets/img/logwin.png" width="700" alt="The log window: chat by channel, search, loot, rolls">

**Log > Chat and search...** Four tabs.

## Chat

Chat by channel: tells, group, raid, guild, say, out of character, auctions and custom channels. Tick which to show and filter by speaker or text.

## Search

Searches the whole log file, not just the last 128 MB, in the background. Plain text or regex, newest first.

Right-click any line (here, or what was said in Chat) > **Make trigger from this line**; see [[Triggers]].

## Loot

Every loot line: when, who, how many, what and from which corpse. Items given to you ("A Sword was given to you.") are yours. Filter by name or item.

## Rolls

Every `/random` roll: who rolled, the range and the result, in the older two-line form or the one line today's client writes. Each round shows with the winner on top.

## Archiving an old log

EverQuest adds to one log file forever. **File > Archive old log...** moves everything but the newest part (128 MB by default) into a gzipped file in `~/.local/share/eq-linux-parse/archive/`, named by its first and last day. It refuses while EverQuest is running, and leaves the log unchanged if anything goes wrong. Fights already in history stay there.
