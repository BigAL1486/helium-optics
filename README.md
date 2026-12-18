# BLADE — Slice. Parry. Unleash.

**[Live Game → `bigal1486.github.io/helium-optics`](https://bigal1486.github.io/helium-optics/)**

A fast, tactile samurai slash-and-parry arcade game set in a moonlit Kyoto courtyard. Move your cursor or finger to draw a gleaming steel blade — even slicing drifting red maple leaves right on the title screen.

## How to Play

- **Slice** crimson lanterns (`+100`), bamboo scrolls (`+120`), jade orbs (`+150`), and golden temple bells (`+250`) clean in half along your exact swipe angle
- **Dodge** sparking iron powder bombs (`BOOM!` costs 1 Spirit petal)
- **Parry** incoming 3D fire arrows as their danger ring shrinks for **`+400`**, metallic steel clang, hit-stop sparks, and **+32% Focus**
- **Blood Moon Fever** — Hit an `×8` combo to bleed the moon crimson, trigger a live taiko pulse, slow time, and double every score
- **Unleash `IAIJUTSU`** — When **Focus** hits **100%**, press **`Space`** (right-click, or tap the button) to freeze the courtyard in ink silhouette, draw a blazing razor cut across the whole screen, and split **everything** in unison after a beat of silence

## Controls

- **Mouse whip / drag / touch** — Slash & parry
- **`Space` / Right-Click** — Unleash `IAIJUTSU` Flash Cut (when Focus is full)
- **`M`** — Toggle synthesized blade, taiko, bell & metallic parry audio

## Built With

Built with **Gemini Helium** in **Antigravity**:
- Custom moonlit Kyoto courtyard artwork (`assets/dojo.webp`, 133 KB)
- Vanilla **HTML / CSS / Canvas** with continuous segment-to-circle swipe detection, directional bisection physics, hit-stop, and dynamic slash ribbons
- Procedural **Web Audio API** synthesis generating velocity-reactive blade whooshes, Japanese Hirajoshi slice bells, metallic sword parries, taiko drums, and bomb explosions

## Embed in Any Post

```html
<iframe
  src="https://bigal1486.github.io/helium-optics/"
  title="BLADE — Slice. Parry. Unleash."
  style="width:100%;aspect-ratio:16/9;min-height:420px;border:0;border-radius:14px;background:#080c16;"
  loading="lazy"
  allowfullscreen
></iframe>
```

*(Earlier builds preserved in git history: `9164717` He · 4.0026, `98f1504` Horizon, `74ac91f` Kintsugi.)*
