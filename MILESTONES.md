# NoteGran milestones

## Tests
- all: cmake -S . -B build -G Ninja && ninja -C build && ctest --test-dir build --output-on-failure
- validator: clap-validator validate build/NoteGran.clap (no failures; skipped: audio ports, presets, 64-bit audio)
- install: ninja -C build install-clap (symlinked)

## M0: Plan
- [x] docs/design.md: note sets and assigners, the shared core, the five effects (2026-10-21)
- [x] Counter-based random draws, keyed on the clock, so output is seekable and block-size independent
- [x] Voices (1–32, default 8) and When full (Skip | Steal) in every effect
- [x] UMP code from uw-core's uw::ump, not NoteGran's own

## M1: Core library
- [x] The set: hold-over, pitch moves, latch, set and trigger channels, Dry
- [x] Clock: Free and Beats, from an absolute sample count; transport stops and jumps
- [x] Owned-note table, Voices, the same-key rule
- [x] Pitch: 7.9 maths, Octaves, Transpose, Scatter, Quantize (EDO, Set), nearest free key
- [x] Tests: notes always end, repeated strikes keep the set, any block size gives the same notes, same seed same notes, MIDI 1.0 / 2.0 / CLAP dialects

## M2: NoteGran Cloud
- [x] CLAP plugin: factory, note ports, 25 parameters, state; clap-validator clean; headless host test
- [x] Heard in StageHand: KeyboardEDO → Cloud → a synth (2026-10-21)
- [x] Heard in Bitwig with notes (2026-10-24)
- [x] Heard: a one-slot sequence as the set; KeyboardEDO in 31-EDO with Quantize EDO

## M3: NoteGran Chords
- [x] Familiar scales stored spelled, mapped into any EDO (By fifths | Nearest); scale from a channel
- [x] Size, Stack, Inversion, Voicing, Octave; Off-scale Pass | Nearest degree | Drop
- [x] Tested in the core and through the .clap; clap-validator clean
- [x] Heard in StageHand: KeyboardEDO → Chords → a synth (2026-10-21)
- [x] Heard: C lydian dominant in 19-EDO from a 12-EDO keyboard; KeyboardEDO in 19-EDO with Input EDO; Chords → Cloud (2026-11-07)
- [x] The 29 familiar scales KeyboardEDO and EDOSpread12 share: the diminished scales (whole-half, half-whole, from the 2nd) and Blues after Whole tone, the menu in balanced columns (branch `more-scales`, 2026-11-04, merged 2026-11-14); builds, tests pass, clap-validator clean
- [x] By hand: the Scale menu's columns, Diminished (from the 2nd)'s empty ring at the key, and Blues heard in a non-12 EDO (2026-11-14, on the Mac)

## M4: NoteGran Grid
- [x] Meters and tiers after PolygraphModular's ClockGran; per-tier Probability, Level, Offset, Chaos, Pick
- [x] Tested in the core and through the .clap; clap-validator clean
- [x] Heard in StageHand: KeyboardEDO → Grid → a synth (2026-10-21)

## M5: NoteGran Burst
- [x] IFS attractor phrases, Release Finish | Stop | Loop, Vary; tested; clap-validator clean
- [x] Heard with notes (2026-10-24)
- [x] Checked: Loop and Stop; a trigger channel

## M6: NoteGran Buffer
- [x] Capture ring, Freeze, Position / Scan / Spray, Note and Fragment grains, Gate; tested
- [x] Heard: StageHand looper feeding it, Freeze, REAPER (12-EDO only), Bitwig (microtonal output intact)
- [x] Fragment notes keep their real length instead of being cut at the grain's end (decided 2026-10-24); replaced or reset fragments still end their sounding notes
- [x] An editor view of its own: the capture on a timeline, the read point and spray, the fragment's span (2026-11-07)

## M7: Editors
- [x] DPF for drawing only (DGL, NanoVG, pugl); the house widget kit; one shell, an accent per effect
- [x] Cloud, Chords, Grid and Burst editors with live views and previews
- [x] All five checked with notes playing in Bitwig (2026-10-24)
- [x] Help: one page for the five effects (resources/help.md → help.html, the shared template), a Help button in each editor opening its section (2026-11-03); a page per effect instead (tools/help_pages.py → help-<effect>.html), the logo inside it, since snap Firefox on Linux gets only the file opened (2026-11-04)

## M8: Hosts (by hand)
- [x] Bitwig, Linux, CLAP: all five effects, microtonal output reaches the synth (2026-10-24)
- [x] REAPER, Linux: works, but plays the output as 12-EDO (2026-10-24)
- [x] Bitwig and REAPER on macOS. REAPER 7.79 on the Mac (2026-11-12): all five effects (Cloud, Chords, Grid, Burst, Buffer) drive StruckSynth's AUv2 and its CLAP with notes, and the parameters work. A saved project reopens with its settings. The synths' side was covered by Retune's CLAP in front of all seven (VST3 and AUv2). Bitwig on the Mac, CLAP (2026-11-12): Chords in a non-12 EDO plays the microtonal notes, the editors move (Chords' circle, the live views: the timer fallback, `78e9db2`), and a saved project reopens with its settings. StageHand on the Mac (2026-11-12): Chords in a non-12 EDO plays its microtonal notes, and a saved set reopens as saved (ReleaseUMP R3-4)
- [ ] StageHand on both platforms, KeyboardEDO driving it

## M9: Other formats (clap-wrapper)
- [x] AUv2 (macOS) via clap-wrapper, keeping MIDI 2.0: Unlikelyware's clap-wrapper fork (`unlikelyware` branch, as EDOSpread12's and Retune's) asks the host for MIDI 2.0 and passes NoteGran's MIDI 2.0 output whole, so Pitch 7.9 reaches the next plugin in Logic. Ready-built in 0.9.1
- [ ] VST3 via clap-wrapper, MIDI 1.0 (rounded) only, as Retune's
- [x] The AUv2 build: clap-wrapper as a submodule (`external/clap-wrapper`); `NOTEGRAN_BUILD_AUV2` (on on macOS only, an error elsewhere) making `NoteGran.component`, one AUv2 MIDI effect (`aumi`, under `nLKL`) per plugin: Cloud `NGCl`, Chords `NGCh`, Grid `NGGr`, Burst `NGBs`, Buffer `NGBf`, from the plugin's clap-wrapper AUv2 factory info; `install-auv2` (copy) beside `install-clap`; auval passes for all five
- [x] Checked in Logic: each of the five as MIDI FX in front of a synth's AUv2 (StruckSynth, PlainOldSynth), played from KeyboardEDO in 12-EDO and other EDOs, the microtonal notes reaching the synth intact (2026-11-26)
- [ ] The VST3 build, as Retune's: the VST3 SDK as a submodule (`tools/fetch_deps.sh` fetching only the SDK's base, cmake, pluginterfaces and public.sdk); `NOTEGRAN_BUILD_VST3` (on) making `NoteGran.vst3`; `install-vst3` (symlink); Steinberg's validator passes
- [ ] BUILDING.md revamped to match the other plugins' (Retune's shape): what the build makes in every format, a VST3 and AUv2 options table, and "Installing the plugin for hosts" with the CLAP, VST3 and AUv2 install commands together in one block and the plugin folders for each format on Linux and macOS

## Later
- [ ] NoteGran Echo: a Markov generator that answers in the style of what's played
- [ ] Glides: each grain bends with MIDI 2.0 per-note pitch bend over its life
- [ ] Modal quantize: grains on the partial ratios of struck materials (pairs with StruckSynth)
- [ ] Chords: Inversion Nearest (voice leading), chord shapes (4:5:6:7, neutral triads), related chords
- [ ] Chords: Slop, after 0.9.6 (2026-12-31): spread a chord's notes over a few milliseconds instead of
  sending them at once. Notes struck together sum in phase in the struck synths, so a three-note chord's
  strike peaks about 9 dB above one note's and pushes into their output's soft knee; a little spread
  softens that, and adds a little human feel, as a player's fingers never land together. Random within
  the amount, or in order as a strum
- [ ] Native EDO scales (MOS) beside the familiar ones
