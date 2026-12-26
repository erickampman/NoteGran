# Building NoteGran

NoteGran builds the same way on Linux and macOS: CMake + Ninja, git submodules, C++20. The build
makes the core library `notegran_core`, the plugin `NoteGran.clap` (NoteGran Cloud, Chords, Grid,
Burst and Buffer, with their editors), and two test programs: `notegran-core-tests` (the core) and
`notegran-clap-tests` (a headless host that loads the built `.clap`). On macOS it also makes
`NoteGran.component`, the same five effects as AUv2 MIDI effects.

## What you need

**macOS:** macOS 26 or later on Apple Silicon (arm64). Intel Macs aren't supported.

- The Xcode Command Line Tools: `xcode-select --install`. They bring clang, the macOS SDK, git and
  Python 3.
- [Homebrew](https://brew.sh), then `brew install cmake ninja`.
- Full Xcode isn't needed.

**Linux:** a C++20 compiler (GCC 11+ or Clang 14+), CMake 3.21+, Ninja, Python 3 and git. On Debian
or Ubuntu this installs them and every library the build needs:

```bash
sudo apt install build-essential cmake ninja-build pkg-config python3 git \
  libgl1-mesa-dev libx11-dev libxext-dev libxrandr-dev libxcursor-dev libxinerama-dev \
  libxcb1-dev libx11-xcb-dev libxcb-util-dev libxkbcommon-dev libxkbcommon-x11-dev \
  libfontconfig1-dev libasound2-dev libjack-jackd2-dev \
  libxfixes-dev libxi-dev libxss-dev libxtst-dev libwayland-dev wayland-protocols \
  libegl1-mesa-dev libgles2-mesa-dev libdrm-dev libgbm-dev libdecor-0-dev libudev-dev \
  libdbus-1-dev libibus-1.0-dev
```

It's one list for every Unlikelyware project (the same one CI installs), so it covers more than
NoteGran needs. On other distros, install the same libraries under their own names.

Of those libraries NoteGran uses only the X11 and OpenGL ones, for the editors. It builds uw-core
with `UW_CORE_UMP_ONLY`, which makes only `uw::ump` (no JACK, ALSA, CoreAudio or CoreMIDI). The
editors use DPF (`external/dpf`) for drawing only: DGL, NanoVG and pugl, as StruckSynth does. DPF is
the author's fork (`erickampman/DPF`, which pins the pugl fork `erickampman/pugl`), as every DPF
user's is. Python 3 embeds the logo at build time.

## Get the source

```bash
git clone https://github.com/erickampman/NoteGran.git
cd NoteGran
tools/fetch_deps.sh
```

`tools/fetch_deps.sh` checks out the git submodules at their pinned commits, with DPF's own pugl
submodule. Run it again after a `git pull` that moves, adds or re-points a submodule: a plain pull
leaves them where they were.

## Build and test

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

The same three commands on both platforms. Everything goes in `build/` (ignored by git).

The plugin is `build/NoteGran.clap`: a shared object on Linux, a bundle directory on macOS. On
macOS the AUv2 is `build/NoteGran.component`.

## Installing the plugin for hosts

A plain `cmake --build build` writes nothing outside `build/`. These targets put the plugin where
hosts look for it:

```bash
cmake --build build --target install-clap
cmake --build build --target install-auv2     # macOS
```

| | Linux | macOS |
|---|---|---|
| CLAP | `~/.clap` | `~/Library/Audio/Plug-Ins/CLAP` |
| AUv2 | — | `~/Library/Audio/Plug-Ins/Components` |

`install-clap` symlinks the plugin in `build/`, so a host picks up a rebuild after a rescan. The
link points into this clone: delete the clone and the host loses the plugin, and running the
target in another build folder points the host there instead. `install-auv2` copies the component
(AU hosts don't reliably follow symlinks), so run it again after a rebuild. In Logic, NoteGran is
under MIDI FX, in front of an instrument.

To keep the plugin without the clone, copy it instead (the `rm` clears a link the targets left):

```bash
# Linux
mkdir -p ~/.clap
rm -rf ~/.clap/NoteGran.clap
cp build/NoteGran.clap ~/.clap/
```

```bash
# macOS
mkdir -p ~/Library/Audio/Plug-Ins/CLAP
rm -rf ~/Library/Audio/Plug-Ins/CLAP/NoteGran.clap
cp -R build/NoteGran.clap ~/Library/Audio/Plug-Ins/CLAP/
```

For every user instead, the same folders without `~` (`/usr/lib/clap` on Linux,
`/Library/Audio/Plug-Ins/...` on macOS), with `sudo`. Then rescan in the host. A host that is
already running keeps the plugin it loaded first: quit and restart it after a rebuild.

## Options

Pass these to the first command (`cmake -B build ... -DNAME=VALUE`).

| Option | Default | Effect |
|---|---|---|
| `NOTEGRAN_BUILD_AUV2` | `ON` on macOS, `OFF` elsewhere | Build `NoteGran.component` through clap-wrapper: the five effects, each an AUv2 MIDI effect (`aumi`, under `nLKL`): Cloud `NGCl`, Chords `NGCh`, Grid `NGGr`, Burst `NGBs`, Buffer `NGBf`. **macOS only**: turning it on elsewhere stops the configure. The first configure downloads Apple's AudioUnitSDK; `-DAUDIOUNIT_SDK_ROOT=...` uses a local copy. |
| `NOTEGRAN_UW_CORE_DIR` | `external/uw-core` | Build against another uw-core clone (below). |
| `NOTEGRAN_UW_UI_DIR` | `external/uw-ui` | Build against another uw-ui clone, the same way. |

clap-wrapper is Unlikelyware's fork (github.com/erickampman/clap-wrapper, `unlikelyware` branch, from
v0.16.0), whose AUv2 asks the host for MIDI 2.0 and passes MIDI 2.0 output whole: NoteGran prefers
MIDI 2.0, so in a host that takes it (Logic) its microtonal notes (Pitch 7.9) reach the next plugin
unrounded.

## Checking a build

```bash
clap-validator validate build/NoteGran.clap   # 159 passed, 0 failed, 0 warnings, 33 skipped
for s in NGCl NGCh NGGr NGBs NGBf; do auval -v aumi $s nLKL | tail -2; done   # AU VALIDATION SUCCEEDED x5 (macOS)
```

The skipped tests are for audio ports, presets and 64-bit audio, which a note effect doesn't have.
[clap-validator](https://github.com/free-audio/clap-validator) is free-audio's CLAP checker.

## Building against a local uw-core

To try a uw-core change that isn't pushed and pinned yet, point the build at another clone:

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DNOTEGRAN_UW_CORE_DIR=../uw-core
```

When the change is ready, push uw-core first, then move NoteGran's submodule pin
(uw-core's README, "Pushing: uw-core first").

## Making a release package

For the maintainer only: a release package is signed with the Developer ID certificate and
published to the [downloads repo](https://github.com/erickampman/unlikelyware), so these steps
need that keychain setup and write access there. Building from source, as above, needs neither.

Once per machine, point `UW_DOWNLOADS_DIR` at a checkout of the downloads repo, in your shell's
startup file (`~/.zprofile` or `~/.zshrc` with zsh, `~/.bashrc` with bash):

```bash
export UW_DOWNLOADS_DIR=~/path/to/unlikelyware
```

Then, in this checkout, after building the release tag as above:

```bash
"$UW_DOWNLOADS_DIR/scripts/package.sh"
```

```bash
"$UW_DOWNLOADS_DIR/scripts/publish.sh" v0.9.0
```

The first makes this platform's package (on macOS, signed and notarized); the second uploads it
to the release. The details are in the downloads repo's
[README](https://github.com/erickampman/unlikelyware#making-a-release-package).

## How this differs from the other projects

Every Unlikelyware project builds the same way: `git clone`, `tools/fetch_deps.sh`, the three
commands under "Build and test", and for a plugin `cmake --build build --target install-clap`. The
same package list, the same `build/` folder, the same option names (`<PROJECT>_BUILD_VST3`,
`<PROJECT>_UW_CORE_DIR` and so on). What's different here, and why:

- CLAP, and on the Mac an AUv2 MIDI effect (`install-auv2`), but no VST® 3 yet (its milestone M9), so no `install-vst3` and no VST3 SDK submodule. The clap-wrapper submodule is Unlikelyware's fork (`unlikelyware`), whose AUv2 keeps MIDI 2.0 output whole.
- Five plugins in one `.clap` (Cloud, Chords, Grid, Burst, Buffer), so a host lists five entries from one file.
- No `_WERROR` option: the seven synths have one and their CI turns it on; this project's build still has a few warnings in its own sources, so it comes once they're fixed.
- CI (`.github/workflows/ci.yml`) runs on `ubuntu-24.04`, the oldest Ubuntu supported, not `ubuntu-latest`, and on `macos-26`.

VST is a registered trademark of Steinberg Media Technologies GmbH.
