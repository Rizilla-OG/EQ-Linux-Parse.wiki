# Installation

For now EQ-Linux-Parse is built from source. It takes a minute or two.

## What you need

- A C++17 compiler (GCC or Clang)
- CMake 3.20 or newer
- Development packages for **SDL3**, **PCRE2**, **zlib**, **libzip**, **libX11** and **libXext**

Dear ImGui comes with the source (`thirdparty/imgui`).

### Arch, CachyOS, Manjaro

```sh
sudo pacman -S --needed base-devel cmake sdl3 pcre2 zlib libzip libx11 libxext
```

### Other distributions

Install the same libraries with your package manager. SDL3 is new; if your distribution doesn't package it yet, build it from [libsdl.org](https://libsdl.org).

## Build

```sh
git clone https://github.com/Rizilla-OG/EQ-Linux-Parse
cd EQ-Linux-Parse
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/eqlp_tests tests/fixtures      # optional: the test suite
./build/eq-linux-parse
```

## Updating

```sh
git pull
cmake --build build -j
```

Your settings, triggers and history live outside the source folder (see [[Files and Data]]), so updating never touches them.

## A voice for alerts (optional)

Triggers can speak. Pick one or both; see [[Speech]] for details.

- **Piper** (natural voice): download `piper_linux_x86_64.tar.gz` from [rhasspy/piper releases](https://github.com/rhasspy/piper/releases) and unpack it to `~/.local/share/eq-linux-parse/piper`. Put a voice (for example `en_US-amy-medium.onnx` and its `.onnx.json` from [piper-voices](https://huggingface.co/rhasspy/piper-voices)) in `~/.local/share/eq-linux-parse/voices/`.
- **espeak-ng** (robotic, tiny): `sudo pacman -S espeak-ng`

Sound files play through `pw-play` (PipeWire).

Next: [[Getting Started]]
