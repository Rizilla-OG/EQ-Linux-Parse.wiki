# Command Line

```
eq-linux-parse [--log FILE] [--player NAME] [--import PACK] [--replay N]
               [--shot DIR] [--fight N] [--fights 1,2,3] [--day YYYY-MM-DD] [--zone ZONE] [--tab N] [--replay-mode N] [--person NAME]
               [--triggers] [--log-window] [--spawns] [--exp] [--report] [--report-text] [--records] [--bests] [--buff-check] [--loot-helper] [--settings] [--setup] [--last-death]
eq-linux-parse --fetch-voice
```

| Option | Does |
|---|---|
| `--log FILE` | open this log |
| `--player NAME` | who "You" is, when the file name doesn't say |
| `--import PACK` | import a `.tgf` or `.gtp` trigger pack |
| `--replay N` | run triggers on the last N lines of the log (never posts webhooks) |
| `--shot DIR` | draw every window to PNG files in DIR and quit, without opening any windows |
| `--fight N`, `--fights 1,2,3` | pick fights |
| `--day YYYY-MM-DD` | show a day from history |
| `--zone ZONE` | set the fight list's zone picker, as `--zone "The Ashen Vault"` |
| `--tab N` | main window tab (0 Damage, 1 Healing, 2 Tanking, 3 Charts, 4 Timeline, 5 Hits & deaths, 6 Casts, 7 NPCs, 8 Replay) |
| `--replay-mode N` | the Replay tab's view (0 Damage, 1 Healing, 2 Taken, 3 Damage by ability, 4 Healing by spell, 5 What each did, 6 Casts) |
| `--person NAME` | pick a player in the tab |
| `--triggers`, `--log-window`, `--spawns`, `--exp`, `--report`, `--records`, `--bests`, `--buff-check`, `--loot-helper`, `--settings`, `--setup` | open that window |
| `--report-text` | print the newest night's raid night report as text, and quit |
| `--fetch-voice` | download Piper and the Amy voice, fix the voice, and quit |
| `--last-death` | show your last death's recap |

`--shot` never saves history, spawns or bests, and keeps quiet.

## eqlp_dump

`./build/eqlp_dump LOG` prints every fight in a log as text, handy for checking the parser against a log.
