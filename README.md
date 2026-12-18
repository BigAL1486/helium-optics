# He · 4.0026 — Interactive Optical Physics

**[Live Demo → `bigal1486.github.io/helium-optics`](https://bigal1486.github.io/helium-optics/)**

A **zero-dependency, single-file** interactive WebGL optical simulation and procedural Web Audio instrument exploring element **Helium (`Z = 2`)** across four live physical states:

1. **`01 SUPERFLUID` (`2.17 K`)** — Raymarched liquid-helium droplet with spherical-harmonic capillary waves, 3-channel RGB Fresnel dispersion, internal quantized vortex filaments, thin-film iridescence, and live rainbow caustics on an anodized optical bench.
2. **`02 SPECTRUM` (`1868`)** — Gas-discharge plasma filaments arcing toward your cursor using real **NIST Helium-I emission lines** (`388.9–706.5 nm`, including the solar `D₃` `587.5 nm` line). Hover to preview, click to lock any line, or play the spectrum as a resonant chord.
3. **`03 IGNITION` (`10⁸ K`)** — Convective blackbody solar plasma orbited by three `⁴He` alpha nuclei. Click or press `Space` to trigger a **`3⁴He → ¹²C`** fusion flash with shockwave ring, sub-bass boom, Hoyle-resonance chord, and live `+7.275 MeV` counter.
4. **`04 ANATOMY`** — A draggable, camera-aligned **laser cutaway blade** slicing the running simulation: photorealistic optics on the left, geodesic wireframe and SDF iso-contours on the right, plus a live **Snell's Law R/G/B ray-dispersion diagram** tied directly to the **Lab** controls.

## Controls

- **Drag** — Orbit camera (or drag the `↔` laser slice blade in `Anatomy`)
- **Click / Tap / `Space`** — Quantum ripple (`Superfluid`), chord (`Spectrum`), or `3⁴He → ¹²C` fusion (`Ignition`)
- **Scroll / Keys `1`–`4`** — Switch physical states
- **`M`** — Toggle procedural Web Audio synthesis & 2.7s convolution reverb
- **`T`** — Start/stop the 28-second choreographed **Tour** loop
- **Lab (top right)** — Adjust refractive index (`n₂`), dispersion, turbulence, radius, view the live audio oscilloscope, or copy a self-contained `<iframe>` embed snippet

## Technical Stack

Built with **Gemini Helium** in **Antigravity** as a single ~93 KB HTML file with **0 KB external dependencies**:

- **Graphics:** Hand-written **WebGL1 / GLSL ES 1.00** raymarcher with ACES filmic tone mapping and adaptive resolution scaling
- **Overlays & Fallback:** **Canvas2D** for camera-aligned Snell's Law rays, `⁴He` orbital markers, oscilloscope, and automatic 2D fallback
- **Audio:** Procedural **Web Audio API** synthesizer with glass-harmonic drones, plasma crackle, sub-bass fusion booms, and generated stereo convolution reverb impulse response
- **Physics & UI:** Vanilla **HTML, CSS, and JavaScript** grounded in NIST Helium-I emission wavelengths and triple-alpha fusion energetics (`7.275 MeV`)

## Hosting & Embedding

- **GitHub Pages:** Serve the root directory from `main` (`.nojekyll` is included).
- **Direct embed:** Open **Lab → Copy Embed** inside the running app to copy a self-contained `<iframe sandbox="allow-scripts" srcdoc="...">` snippet.
