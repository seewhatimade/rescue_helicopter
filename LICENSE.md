# Rescue Helicopter — Asset & Audio License

## Audio (sound effects + background music)

All audio in this game is **procedurally generated at runtime** using the
Web Audio API. There are **no external audio files** — every sound
(helicopter rotor hum, sirens, splashes, thunder, the looping background
music, etc.) is synthesized by the JavaScript code embedded in
`rescue_helicopter.html`.

This means:

- No third-party music or sound effect files are bundled or downloaded.
- No royalties, attribution, or licensing fees apply for distributing the
  game.
- The audio synthesis code (oscillators, noise buffers, the music
  sequencer with its chord progression) is original work.

The background music is a 16-step loop in C major following a I–vi–IV–V
chord progression at 110 BPM, with a square-wave melody, a triangle-wave
bass, and a sine-wave kick drum.

## Visual assets

All visual elements (helicopter, ambulance, hospital, characters,
environments, particles, etc.) are drawn programmatically with the Canvas
2D API — no external images, sprites, or fonts beyond the system-installed
Comic Sans / Chalkboard fonts.

## Code & asset license

The game and all of its procedurally generated audio/visual assets are
released under the **MIT License**:

```
MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to
deal in the Software without restriction, including without limitation the
rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
sell copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.
```
