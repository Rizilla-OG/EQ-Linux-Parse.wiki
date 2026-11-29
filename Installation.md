# Installation

**We recommend [building from source](#building-from-source).** It takes a minute or two, and it's good Linux practice not to run programs you didn't build or can't check, from us or anyone else. The AppImage is there if you'd rather not, below.

## The quick way: the AppImage

Download **`EQ-Linux-Parse-x86_64.AppImage`** from the [releases page](https://github.com/Rizilla-OG/EQ-Linux-Parse/releases). It's a single file with the program and everything it needs inside, so there's nothing to install.

Check it first: `sha256sum EQ-Linux-Parse-x86_64.AppImage` should print the checksum in the release notes. Then:

```sh
chmod +x EQ-Linux-Parse-x86_64.AppImage
./EQ-Linux-Parse-x86_64.AppImage
```

It's built on Ubuntu 22.04, so it runs on nearly any distro from the last few years (it needs glibc 2.34 or newer): Ubuntu 22.04+, Mint 21+, Debian 12+, Fedora 35+, Arch, CachyOS, Manjaro, the Steam Deck and more. To update, download the new one and replace the file; your settings live outside it.

If it complains about FUSE, install it (`libfuse2` on Ubuntu/Debian, `fuse2` on Arch, `fuse` on Fedora), or run it with `--appimage-extract-and-run`.

It's **beta** software for now. Voices aren't bundled; see the end of this page.

## Building from source

Building takes a minute or two.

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

## Updating a source build

```sh
git pull
cmake --build build -j
```

## Making the AppImage yourself

Install podman and run `tools/make_appimage.sh`. It builds inside an Ubuntu 22.04 container and writes `dist/EQ-Linux-Parse-x86_64.AppImage`. If your network can't reach `archive.ubuntu.com`, point it at another mirror:

```sh
UBUNTU_MIRROR=http://mirror.math.princeton.edu/pub/ubuntu tools/make_appimage.sh
```

Your settings, triggers and history live outside the source folder (see [[Files and Data]]), so updating never touches them.

## A voice for alerts (optional)

Triggers can speak. Pick one or both; see [[Speech]] for details.

- **Piper** (natural voice): download `piper_linux_x86_64.tar.gz` from [rhasspy/piper releases](https://github.com/rhasspy/piper/releases) and unpack it to `~/.local/share/eq-linux-parse/piper`. Put a voice (for example `en_US-amy-medium.onnx` and its `.onnx.json` from [piper-voices](https://huggingface.co/rhasspy/piper-voices)) in `~/.local/share/eq-linux-parse/voices/`.
- **espeak-ng** (robotic, tiny): `sudo pacman -S espeak-ng`

Sound files play through `pw-play` (PipeWire).

Next: [[Getting Started]]
