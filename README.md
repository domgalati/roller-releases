<div align="center">

# ROLLER

**Break chopper + live FX, on one keyboard.**

A sampler instrument for jungle, breaks or anything built from loops.
The low keys play your chops. Three octaves above them stutter, rewind, tape-stop, stretch and crush
whatever is playing, in time, while you hold the key. Every move records as plain MIDI.

[**Website**](https://roller.diskrotradio.com) &nbsp;·&nbsp;
[**Download**](../../releases/latest) &nbsp;·&nbsp;
[**Changelog**](CHANGELOG.md)

![CLAP](https://img.shields.io/badge/CLAP-1b7a6e?style=flat-square)
![VST3](https://img.shields.io/badge/VST3-1b7a6e?style=flat-square)
![AU](https://img.shields.io/badge/AU-1b7a6e?style=flat-square)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-555?style=flat-square)
![macOS](https://img.shields.io/badge/macOS-11%2B-555?style=flat-square)
![Suggested price $5](https://img.shields.io/badge/suggested%20price-%245-c2410c?style=flat-square)

<br>

<a href="https://roller.diskrotradio.com"><img src="images/roller.png" alt="The ROLLER window: a sliced break on top, the instrument and effect controls below, and the FX keys list on the right" width="900"></a>

</div>

<br>

## Why it exists

> There are plenty of tools that chop breaks. But nothing I tried had the ease of **beat sync** in Renoise: drop in a
> break, tell it how long it is, and it plays in time. Then you chop it with the sample offset command and that's it.
> No slicing dialogs, no stretch modes, no thinking. I wanted that simplicity in every DAW. To me, this is what an
> S950 in software should be.

## What it does

**Drop in a break.** WAV, AIFF, FLAC, OGG or MP3. Roller reads the length, guesses the tempo from the hits and slices
it straight away: by detected hits, by an even grid, or by hand. Each slice gets its own key from C1 up, and your
DAW's piano roll shows them by name.

**Play it like a kit.** One-shot, gate or loop. Mono for classic chopped-break cut-offs, poly for layering.
*Play to end* runs on from any slice, like the real break. Attack, decay and release on every slice.

**Keep it in time.** *Repitch* speeds the break up with your tempo, for the classic sped-up sound. *Stretch* follows
the tempo but keeps the pitch.

**36 live effects.** The three octaves from C4 grab the audio that's already playing: stutters from 1/4 to 1/64,
pitching repeats, reverse, freeze, tape stop and start, spin back, Akai and silk stretch, pitch shifts, filter sweeps,
gates, bitcrush, distortion, ring mod, jet flanger, and echo and reverb throws. They land on the beat, last as long as
you hold the key, and let go cleanly. Tick an effect in the FX KEYS list to keep it on.

**Edit the sample.** Click the pencil and the waveform becomes an editor: cut, copy, paste, trim, insert silence,
reverse, normalize and fades, with full undo. The edits are saved inside your project.

<div align="center">
<img src="images/roller-edit.png" alt="ROLLER in edit mode" width="700">
</div>

<details>
<summary><b>The FX keys</b> (white keys carry the main families; black keys hold the variations)</summary>

<br>

| Key | Octave 1 (C4): loops | Octave 2 (C5): tape, time, pitch | Octave 3 (C6): colour, sends |
|---|---|---|---|
| C  | Stutter 1/4 | Tape stop | Lowpass sweep |
| C# | *Repeat, pitching down* | *Pitch down an octave* | *Trance gate* |
| D  | Stutter 1/8 | Tape start | Highpass sweep |
| D# | *Repeat, pitching up* | *Pitch up a fourth* | *Pan chop* |
| E  | Stutter 1/16 | Spin back | Band wobble |
| F  | Stutter 1/32 | Detune spread | Bitcrush |
| F# | *Reverse* | *Pitch up a fifth* | *Jet flanger* |
| G  | Stutter 1/64 | Half speed | Distortion |
| G# | *Randomize* | *Double speed* | *Echo throw* |
| A  | Skip | Akai stretch | Ring mod |
| A# | *Freeze* | *Pitch up an octave* | *Reverb throw* |
| B  | Roll slower | Silk stretch | Comb filter |

Every effect has three knobs, and the mod wheel sweeps the one you pick. Velocity sets the depth of the colour effects.

</details>

**Five themes**, and window sizes from 25% to 150% for small laptop screens.

<img src="images/themes.png" alt="The five themes: Linen, Cream, Dawn, Reef and Wave" width="100%">

## Download

Free to download, with a suggested price of $5. Get the latest version from the **[Releases page](../../releases/latest)**.

| Download | Contains |
|---|---|
| `Roller-Windows.zip` | CLAP, VST3 and the standalone app. Windows 10 / 11, 64-bit. |
| `Roller-macOS.zip` | Audio Unit, CLAP, VST3 and the standalone app. macOS 11 or newer, Apple Silicon and Intel. |

## Install

<details open>
<summary><b>Windows</b></summary>

<br>

| File | Copy to |
|---|---|
| `Roller.clap` | `C:\Program Files\Common Files\CLAP\` |
| `Roller.vst3` | `C:\Program Files\Common Files\VST3\` |
| `Roller.exe` | anywhere (standalone, no DAW needed) |

Then rescan plugins in your DAW.

</details>

<details open>
<summary><b>macOS</b></summary>

<br>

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

</details>

## Getting started

1. Load Roller on an instrument track and drag a drum break onto it.
2. Play the low keys, from C1, for the slices.
3. Start your pattern, then hold any key from C4 to B6: the effect comes in on the beat and lets go when you do.

## License

Free to use, including for commercial music. Don't resell or re-host it. See [LICENSE.txt](LICENSE.txt).

<div align="center">
<br>
<sub>Made for breaks. <a href="https://roller.diskrotradio.com">roller.diskrotradio.com</a></sub>
</div>
