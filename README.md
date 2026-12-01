# ROLLER

A sampler instrument for jungle, breaks or anything built from loops. The low keys play your chops. Three octaves
above them stutter, rewind, tape-stop, stretch and crush whatever is playing, in time, while you hold the key. Every
move records as plain MIDI.

This repository only holds the downloads. Roller is free; if you like it, a tip is welcome.

## Download

Get the latest version from the **[Releases page](../../releases/latest)**:

| Download | Contains |
|---|---|
| `Roller-Windows.zip` | CLAP, VST3 and the standalone app, Windows 10 / 11, 64-bit |
| `Roller-macOS.zip` | Audio Unit, CLAP, VST3 and the standalone app, macOS 11 or newer, Apple Silicon and Intel |

## Install

**Windows**

| File | Copy to |
|---|---|
| `Roller.clap` | `C:\Program Files\Common Files\CLAP\` |
| `Roller.vst3` | `C:\Program Files\Common Files\VST3\` |
| `Roller.exe` | anywhere (standalone, no DAW needed) |

Then rescan plugins in your DAW.

**macOS**

| File | Copy to |
|---|---|
| `Roller.component` | `~/Library/Audio/Plug-Ins/Components/` |
| `Roller.vst3` | `~/Library/Audio/Plug-Ins/VST3/` |
| `Roller.clap` | `~/Library/Audio/Plug-Ins/CLAP/` |
| `Roller.app` | `/Applications/` |

`~/Library` is hidden: in Finder press **Cmd+Shift+G** and paste the path. Create the `CLAP` folder if it isn't there.

The Mac build isn't signed by Apple yet, so macOS blocks it the first time. Open **Terminal** and run this for each
file you installed:

```sh
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/Roller.component
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/Roller.vst3
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/CLAP/Roller.clap
xattr -dr com.apple.quarantine /Applications/Roller.app
```

Logic or GarageBand not showing it? Run `killall -9 AudioComponentRegistrar` in Terminal, then restart Logic.

## Getting started

1. Load Roller on an instrument track and drag a drum break (WAV, AIFF, FLAC, OGG or MP3) onto it.
2. The low keys, from C1, play the slices.
3. The three octaves from C4 (C4 to B6) are effects: hold one while the break plays. Tick the box next to an effect
   in the FX KEYS list to keep it on.

## Changes

See [CHANGELOG.md](CHANGELOG.md).

## License

Free to use, including for commercial music. Don't resell or re-host it. See [LICENSE.txt](LICENSE.txt).
