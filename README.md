# chord-finder

A browser chord recognizer for guitar. It listens through the microphone (or plays an audio file), works out the chord being played, and shows how to finger it on guitar.

**Live page:** https://tgarv.github.io/chord-finder/

## How it works

1. **FFT** – a 16384-point FFT (about 3 Hz per bin) from the Web Audio `AnalyserNode`.
2. **Chroma** – spectral peaks between 70 Hz and 1.8 kHz are mapped to their note and folded into 12 pitch classes.
3. **Template matching** – the chroma is compared against 108 chord templates (12 roots × major, minor, 7, maj7, m7, sus2, sus4, dim, aug), each including its overtones. A strong bass note favours that root.
4. **Smoothing** – a new chord must win for about 0.2 s before the display changes.

Everything is in a single `index.html` with no build step or dependencies.
