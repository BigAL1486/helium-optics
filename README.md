# Kintsugi — Break It. Mend It With Gold.

**[Live Demo → `bigal1486.github.io/helium-optics`](https://bigal1486.github.io/helium-optics/)**

Four museum-grade vessels resting on a honed basalt plinth in a quiet Kyoto gallery: **Ming Porcelain**, **Kuro Raku**, **Imperial Jade**, and hand-blown **Venetian Murano** glass.

Click to **shatter** them into spinning, thick-edged Voronoi ceramic shards with material-matched shatter acoustics. Then **sweep the shards up with a molten gold brush** or click **`✦ Mend with Gold`** to watch every fragment fly back together and fuse along **permanent, organic 24k gold seams** that catch the moving spotlight.

Break it again and again — every impact slices straight across your old golden scars, turning each vessel into a one-of-a-kind heirloom you can **download as a museum poster PNG**.

## Controls

- **Click / Tap vessel** — Shatter at the exact point of impact (with 55ms hit-stop flash & dust burst)
- **Drag scattered shards** — Pull fragments home magnetically with the molten gold brush
- **`✦ Mend with Gold` / `Space`** — Reassemble every shard and pour glowing 24k gold along every fracture
- **Bottom bar** — Switch between **Porcelain · Kuro Raku · Jade · Murano**
- **Top right** — **Sound** (ceramic, stoneware, jade chime, glass & gold bells) · **Save** (poster PNG) · **Fresh** (pristine piece)

## How It Was Made

Built with **Gemini Helium** in **Antigravity**:
- **Studio Photography:** 5 custom medium-format-style assets (`assets/*.webp`, ~310 KB total) generated and alpha-isolated with clean edge feathering (including hollow Murano glass handle loops)
- **Fracture & Gold Engine:** Pure vanilla **HTML / CSS / Canvas2D** running exact half-plane Voronoi polygon clipping, extruded bisque edges, rigid-body bounce physics, deterministic organic crack paths, and silhouette-masked specular 24k gold glints
- **Acoustics:** Procedural **Web Audio API** synthesis generating distinct porcelain, volcanic clay, jade, and glass shatter physics plus Japanese pentatonic gold-bell chimes through a 3-second stone gallery reverb

## Embed in Any Post

```html
<iframe
  src="https://bigal1486.github.io/helium-optics/"
  title="Kintsugi — Break It. Mend It With Gold."
  style="width:100%;aspect-ratio:16/9;min-height:420px;border:0;border-radius:14px;background:#0c0b0a;"
  loading="lazy"
  allowfullscreen
></iframe>
```

*(Earlier builds preserved in git history: `9164717` He · 4.0026 optics, `98f1504` Horizon ocean/eclipse.)*
