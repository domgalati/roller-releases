# Changelog

## 1.0.0 (not released yet)

First public version.

- Drop in a break (WAV, AIFF, FLAC, OGG, MP3): Roller reads its length, guesses the tempo and slices it.
- Slice by detected hits, by an even grid, or by hand. Each slice plays from its own key, starting at C1.
- Beat sync: repitch (speed follows the host tempo) or stretch (tempo follows, pitch stays).
- One-shot, gate or loop playback; mono choke or poly; attack, decay and release.
- Sample editor: cut, copy, paste, trim, insert silence, reverse, normalize and fades, with undo.
- 36 live effects on three octaves of keys (stutters, tape stop, spin back, pitch, stretch, filters, crush,
  distortion, jet flanger, echo and reverb throws). They quantize to the beat. Any of them can be set to stay on.
- Keys are named in the host's piano roll (CLAP and VST3).
- Themes and window sizes from 25% to 150%.
- CLAP, VST3, Audio Unit (Mac) and standalone.
