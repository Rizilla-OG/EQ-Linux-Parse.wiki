# Building and Contributing

## Layout

| Folder | What's in it |
|---|---|
| `src/` | the parser and engine, no UI: log lines (`eq_log`), fights (`fight`), event records, the session that follows the log, triggers, pack import (EQLogParser JSON, GINA XML), the spell file reader, spawn, exp and personal-best logic, raid attendance, raid targets and records, the replay and its export |
| `app/` | the SDL3 + Dear ImGui app: windows, overlays, alerts, speech, settings, every tab and tool window |
| `tests/` | `tests.cpp` and made-up fixtures (a log, spell files, a trigger pack) |
| `tools/` | `eqlp_dump`, `make_demo_log.py` for the made-up demo log, `run_cppcheck.sh`, `make_appimage.sh`, `update_install.sh` |
| `docs/` | the website (GitHub Pages), its screenshots, the demo log |
| `thirdparty/imgui` | Dear ImGui, unmodified |

## Tests

```sh
./build/eqlp_tests tests/fixtures
```

Every parser, trigger and timer change comes with a test. Test data uses made-up names only.

## Screenshots without windows

`--shot DIR` draws every window offscreen to PNG files (see [[Command Line]]). The website's screenshots come from the demo log:

```sh
./build/eq-linux-parse --log docs/demo/Logs/eqlog_Tester_demoserver.txt --shot /tmp/shots --fight 5
```

## Code style

- C-style C++17, in the spirit of id Software's code: plain structs and functions, `Module_Verb` names (`Session_Poll`, `Trig_Line`).
- Readable variable names someone can understand at a glance.
- Every file starts with a comment saying what it's for; comments say why, not what.
- No shells: child programs start with `posix_spawn` and an argument list.

## Code checks

The source is formatted with clang-format (`.clang-format`) and cppcheck-clean. Turn on the git hooks once per clone:

```sh
git config core.hooksPath .githooks
```

- **pre-commit** formats the changed lines you staged and cppchecks the staged files. A finding stops the commit.
- **pre-merge-commit** runs `tools/run_cppcheck.sh` on the whole repo (about 30 s) before a merge commit.

Run `tools/run_cppcheck.sh` by hand any time. No output means clean. Fix what it finds; don't silence it.

## Changes

Note every change in `CHANGES.md`, under the next version's heading (there's no "Unreleased").

## Ideas and bugs

Ideas go in [Discussions](https://github.com/Rizilla-OG/EQ-Linux-Parse/discussions), bugs in [Issues](https://github.com/Rizilla-OG/EQ-Linux-Parse/issues).
