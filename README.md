# CodeWingz redesign concepts (standalone — the live Next.js site is untouched)

Open `index.html` in Chrome (Chromium gives the full liquid-glass edge refraction; Safari/Firefox fall back to frosted glass).

| File | What it is |
|---|---|
| `00-logo.html` | Animated logo lab (wing sweep, blinking eye, letter wave, glowing W) |
| `01-midnight.html` | Concept A — dark, real 3D glass logo (Three.js from your SVG), liquid-glass UI |
| `02-editorial.html` | Concept B — giant type, scroll-reactive liquid 3D blob, horizontal rail |
| `03-clean-light.html` | Concept C — light Apple-style glass, CSS 3D devices, sticky storytelling |
| `06-skeuo-flight.html` | Concept D — plain graphite, skeuomorphic hardware UI, merged Midnight + Editorial motion, logo v1/v2/v3 (mark only) |
| `04-logo-v2.html`, `05-logo-v3.html` | Logo animation v2 (draw and flap) and v3 (particle assembly) |
| `assets/codewingz-logo-animated.svg` | Drop-in animated logo (pure SVG + CSS, works in `<img>`) |

Libraries load from jsDelivr CDN (Three.js, GSAP, Lenis) — an internet connection is needed to preview.
