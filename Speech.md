# Speech

Triggers and built-in alerts can speak. Pick the voice in **Settings > Voice** or the top row of the trigger editor.

| Voice | Sounds | Setup |
|---|---|---|
| **Piper** | natural | download once (below) |
| **espeak-ng** | robotic, tiny | `sudo pacman -S espeak-ng` |
| **Off** | | |

**Volume** also sets sound files' volume (also in the Triggers menu). **Speed** is words a minute for espeak-ng, or 0.5x to 2x for Piper. **Say hello** tries it, **Silence** stops it.

## Installing Piper

<img src="https://raw.githubusercontent.com/wiki/Rizilla-OG/EQ-Linux-Parse/images/setup.png" width="560" alt="The setup window has a one-click Piper download">

**The easy way:** **File > Setup...** has a **Download Piper and a voice** button. It fetches Piper and the "Amy" voice (about 90 MB, from Piper's GitHub page and Hugging Face) into `~/.local/share/eq-linux-parse`, fixes the voice file for Piper (see below), switches to Piper and says hello. Nothing downloads until you click it. `eq-linux-parse --fetch-voice` does the same without a window.

**By hand:**

1. Download `piper_linux_x86_64.tar.gz` from [rhasspy/piper releases](https://github.com/rhasspy/piper/releases) and unpack it to `~/.local/share/eq-linux-parse/piper` (so `piper/piper` is the program).
2. Download a voice from [piper-voices](https://huggingface.co/rhasspy/piper-voices), both the `.onnx` and its `.onnx.json`, for example `en_US-amy-medium`. Put them in `~/.local/share/eq-linux-parse/voices/`.
3. Pick Piper and press **Say hello**.

Other folders or voices can be set in Settings > Voice.

### "Phonemes must be one codepoint"

The setup's download fixes this on its own. For a voice you add by hand: newer voice `.json` files list phonemes the 2023 Piper program rejects. Open the voice's `.onnx.json`, and in `phoneme_id_map` delete every key that's longer than one character. It works after that.

## Sounds

Sound files play through `pw-play` (PipeWire), at the voice volume.
