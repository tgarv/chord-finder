# chord-finder

A browser chord recognizer for guitar. It listens through the microphone (or plays an audio file), works out the chord being played, and shows how to finger it on guitar.

**Live page:** https://tgarv.github.io/chord-finder/

**Experimental fast version:** https://tgarv.github.io/chord-finder/fast/ (`fast/index.html`) reacts to changes in about half the time, predicts the next chord and collects the song's chords. It doesn't have the extended chords.

## How it works

1. **FFT** – a 16384-point FFT (about 3 Hz per bin) from the Web Audio `AnalyserNode`.
2. **Chroma** – spectral peaks between 70 Hz and 1.8 kHz are mapped to their note and folded into 12 pitch classes.
3. **Template matching** – the chroma is compared against a template for every chord, each including its overtones. All modes know major, minor, 7, maj7, m7, sus2, sus4, dim and aug; Guitar mode adds 5, 6, m6, add9, 9, maj9, m9, 13, 7sus4, 7#9, m7b5, dim7 and mmaj7. A strong bass note favours that root.
4. **Smoothing** – a new chord must win for about 0.2 s before the display changes.

Each version is a single `index.html` with no build step or dependencies.
