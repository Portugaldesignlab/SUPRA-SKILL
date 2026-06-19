# Aesthetics — pick ONE direction and commit

Blending directions is the most common reason a site reads as "nice template" instead of award-grade. Choose one, set its tokens, and let it govern type, color, spacing, and motion.

---

## 1. Editorial Brutalist

Raw, confident, type-forward. Big serif or grotesque, hard edges, near-monochrome with one loud accent. Visible grid lines, oversized numbers, exposed structure.

```css
:root{
  --bg:#0a0a0a; --ink:#f2f2f0; --muted:#8a8a85; --line:#222;
  --accent:#ff4d00;            /* one loud accent */
}
```
- **Type:** A heavy grotesque (Neue Haas / Archivo / Space Grotesk) or a sharp serif (Fraunces, GT Sectra vibe). Headlines `clamp(3rem,12vw,11rem)`, tight tracking, near-touching the edges.
- **Motion:** Snappy, mechanical easings. Text that snaps and locks. Marquee/ticker rows.

## 2. Refined Minimal (Linear / Stripe lineage)

Restraint as luxury. Lots of negative space, a near-neutral palette, one subtle gradient or glow, immaculate spacing, micro-interactions over spectacle.

```css
:root{
  --bg:#fafafa; --ink:#111114; --muted:#6b6b73; --line:#e7e7ea;
  --accent:#5b5bd6;            /* a single refined hue */
}
```
- **Type:** Inter / Geist / a clean grotesque. Modest sizes, perfect rhythm, optical alignment.
- **Motion:** Tiny, precise. Buttons with soft spring, gradient that drifts, cards that lift 2px. Nothing loud.

## 3. Maximalist Kinetic

Loud, joyful, color-saturated, motion everywhere — but choreographed. The exception where expressive gradients and big color are *right*.

```css
:root{
  --bg:#0d0221; --ink:#fff; --muted:#b3a7d9;
  --a1:#ff2d75; --a2:#6a5cff; --a3:#1effd6;   /* a real palette */
}
```
- **Type:** Variable display fonts pushed to extremes; mixed weights, outlines, fills.
- **Motion:** Constant but intentional — kinetic type, blob/gradient fields, hover explosions. Respect reduced-motion hard.

## 4. Dark Luxury

Expensive, cinematic, warm-dark. Black with gold/bronze, large photographic imagery under gradient overlays, slow confident motion. (Good for hospitality, spirits, fashion, premium product.)

```css
:root{
  --bg:#0e0d0b; --surface:#1a1815; --ink:#f4f0e8; --muted:#a39e92; --line:#2a2722;
  --accent:#c9a24b; --accent-soft:#e0c477;    /* gold */
}
```
- **Type:** High-contrast serif display (Fraunces, Playfair-grade) + restrained sans body.
- **Motion:** Slow image scale, gentle parallax, elegant fades. Calm, never busy.

## 5. Swiss Grid

International Typographic Style — strict columns, Helvetica-lineage type, red/black/white discipline, ruthless alignment. Award-worthy through precision, not effects.

```css
:root{
  --bg:#fff; --ink:#0a0a0a; --muted:#555; --line:#000;
  --accent:#e2001a;            /* Swiss red */
}
```
- **Type:** Helvetica Now / Inter / Söhne. Set on a visible baseline grid; everything aligns.
- **Motion:** Minimal and rational — content snapping to grid, measured reveals.

---

## Universal type rules (all directions)

- **Two families max.** A display and a text face. A mono for labels/meta is an optional third.
- **One signature face does the heavy lifting.** Variable fonts earn their keep — animate weight/optical-size.
- **Aggressive scale on the hero.** `clamp()` so it stays bold on mobile. Award sites are unafraid of size.
- **Tight tracking on big display, generous leading on body.**
- Load only the weights you use. Preconnect to the font host.

## Universal color rules

- **Commit to a tight palette.** Background, ink, muted, one or two accents, hairline. That's usually enough.
- **No accidental rainbow.** If you want color, it's the Maximalist direction and it's deliberate.
- **Contrast must pass.** Light text on imagery needs an overlay gradient.

## Imagery

Photographic, high-quality, on-concept. Placeholders from Unsplash/Pexels CDN, each marked `<!-- REPLACE -->`. Treat images: consistent grade, an overlay for legibility, reveal them with motion (clip-path/scale) rather than dropping them in flat.
