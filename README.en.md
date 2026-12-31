[Português (Brasil)](README.md) · **English**

# Letter in Code

An interactive romantic letter contained in a single `index.html`: a paper envelope on a noir background, a heart formed from code glyphs that bursts on touch, a letter typed in real time, then thousands of particles reorganized into a blooming rose alongside rotating compliments.

Designed for mobile touch and reader-controlled pacing. No build step or network dependencies. A generic portfolio showcase by **Voiden**; the private personalized letter is not included.

## Sequence

1. **Envelope:** layered ivory paper, burgundy lining, pocket and a genuinely folding 3D flap, sealed by a dense velvet-red heart of tiny monospaced glyphs.
2. **Opening:** on touch the heart compresses and bursts into glyphs, the flap opens, and the letter rises from the pocket.
3. **Letter:** serif text appears character by character with natural pauses. Touch the letter to reveal the complete text.
4. **Bloom:** the letter and envelope dissolve diagonally; particles travel along staggered, eased paths to form the rose.
5. **Rose:** overlapping petal rings with a central spiral, sepals, thorned stem and leaves, a closing phrase and softly fading compliments. Replay restores the initial scene.

## Technique

- **Native WebGL:** `gl.POINTS` and a custom shader, no rendering library. Particle attributes are uploaded once; the CPU updates uniforms each frame. The settled rose is the morph's final frame, avoiding a layer-switch flash.
- **Particle mask:** the rose target is drawn on an offscreen canvas, sampled by alpha and assigned to particles by proximity, with sinusoidal scatter and color migration during flight.
- **Glyph heart:** a fine character grid with a density ramp and burgundy tones; the burst uses radial velocity, exponential drag and per-glyph rotation.
- **Mobile performance:** capped device pixel ratio, no per-frame allocations, precomputed colors, idle preparation during reading, delta-time clamp and Canvas 2D fallback if WebGL fails.
- **Embedded OFL fonts:** Cormorant Garamond and IBM Plex Mono, with no CDN dependency.
- **Accessibility:** reduced-motion preference, alternative text and visible focus.

## Run locally

Open `index.html` in a browser or serve the directory:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Customize

- **Letter text:** edit `LETTER_PARAS` in `index.html`.
- **Envelope name and final phrase:** search for `para você`.
- **Rotating compliments:** edit their list in the script.
- **Optional audio:** add an audio file you are authorized to use at `assets/musica.mp3`. It starts only on the opening touch, at low volume, with phase-dependent dynamics and a sound control. Without that file the experience runs silently. No music is distributed with this repository.

## License

MIT code (see `LICENSE`). The embedded fonts have OFL licenses. There is no distributed music or private personalized text.
