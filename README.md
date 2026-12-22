# chord-finder

A browser chord recognizer for guitar. It listens through the microphone (or plays an audio file), works out the chord being played, and shows how to finger it on guitar.

**Live page:** https://tgarv.github.io/chord-finder/

## How it works

1. **Two FFTs** – a 16384-point FFT separates the low notes; an 8192-point one covers everything above 230 Hz and reacts about twice as fast.
2. **Chroma** – spectral peaks between 70 Hz and 1.8 kHz are corrected for tuning and folded into 12 pitch classes.
3. **Template matching** – the chroma is compared against 108 chord templates (12 roots × major, minor, 7, maj7, m7, sus2, sus4, dim, aug), each including its overtones. The bass note and the detected key break close calls.
4. **Quick and steady trackers** – two probability trackers run side by side. The quick one drives the display; the steady one confirms it and writes the song's memory.
5. **Up next** – the last 1–4 chords are matched against everything played so far to predict the next chord and when it's due. Expected chords need less evidence, so they appear sooner.

Everything is in a single `index.html` with no build step or dependencies.
