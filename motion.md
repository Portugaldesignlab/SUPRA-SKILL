# Motion playbook — the heart of award sites

Motion is what most separates a nominated site from a clean one. But motion without a concept is noise. Pick ONE signature moment and 2–3 supporting motions that serve it. Everything must respect `prefers-reduced-motion`.

## Easing — never use default `ease`

Award motion feels physical. Use custom curves:

```css
:root{
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);     /* confident arrivals */
  --ease-in-out-quart: cubic-bezier(0.76, 0, 0.24, 1);/* page transitions */
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);   /* playful overshoot */
}
```

Durations: micro-interactions 150–300ms, reveals 600–900ms, big transitions 700–1100ms. Slower than you think reads as premium; too fast reads as cheap.

## Reduced motion — wrap everything

```js
const reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
```
```css
@media (prefers-reduced-motion: reduce){
  *{ animation:none !important; transition-duration:.01ms !important; }
}
```
Signature motions should still deliver the *content* instantly when reduced — never leave an element stuck at `opacity:0`.

---

## Signature moments (pick one, execute fully)

### Kinetic hero type (mouse-reactive)
Letters or words respond to cursor position with smoothed (lerped) transforms. Split the headline into spans; in a `requestAnimationFrame` loop, ease each toward a target offset based on distance to the mouse.

```js
const lerp=(a,b,t)=>a+(b-a)*t;
let mx=0,my=0; addEventListener('pointermove',e=>{mx=e.clientX;my=e.clientY;});
const letters=[...document.querySelectorAll('.kin')];
function tick(){
  letters.forEach(l=>{
    const r=l.getBoundingClientRect();
    const dx=(mx-(r.left+r.width/2))/40, dy=(my-(r.top+r.height/2))/40;
    l._x=lerp(l._x||0,dx,0.08); l._y=lerp(l._y||0,dy,0.08);
    l.style.transform=`translate(${l._x}px,${l._y}px)`;
  });
  requestAnimationFrame(tick);
} tick();
```

### Scroll-driven sequence
An element transforms continuously across a scroll range. Native: use `scroll()`/`view()` timelines where supported, else compute progress from `getBoundingClientRect`. GSAP ScrollTrigger if the choreography is complex.

```js
// native progress for a pinned-feeling transform
const sec=document.querySelector('.seq');
addEventListener('scroll',()=>{
  const r=sec.getBoundingClientRect();
  const p=Math.min(1,Math.max(0,(innerHeight-r.top)/(innerHeight+r.height)));
  sec.style.setProperty('--p',p);   // drive transforms/clip via --p in CSS
},{passive:true});
```

### Horizontal scroll section
Translate a wide track by the vertical scroll progress through a tall pinned wrapper. Provide a progress bar and keyboard support. Simplify to vertical stack on mobile.

### Custom cursor + magnetic buttons
A `<div>` cursor lerping toward the pointer; interactive elements grow it and pull toward themselves.

```js
const cur=document.querySelector('.cursor'); let cx=0,cy=0,tx=0,ty=0;
addEventListener('pointermove',e=>{tx=e.clientX;ty=e.clientY;});
(function r(){cx=lerp(cx,tx,.18);cy=lerp(cy,ty,.18);
  cur.style.transform=`translate(${cx}px,${cy}px)`;requestAnimationFrame(r);})();
document.querySelectorAll('[data-magnetic]').forEach(el=>{
  el.addEventListener('pointermove',e=>{const r=el.getBoundingClientRect();
    el.style.transform=`translate(${(e.clientX-(r.left+r.width/2))*.3}px,${(e.clientY-(r.top+r.height/2))*.3}px)`;});
  el.addEventListener('pointerleave',()=>el.style.transform='');
});
```
Hide the custom cursor and disable magnetism on touch devices.

### Curtain / mask page transition
A full-screen panel wipes in (`clip-path` or `transform: scaleY`), swaps content, wipes out. For a single-page site, use it on in-page section jumps or on load.

---

## Supporting motions (use a few)

- **Reveal on enter** — IntersectionObserver adds `.in`; transition `opacity` + `translateY(24px)` with `--ease-out-expo`. Stagger children with a small per-item delay.
- **Image unmask** — reveal via `clip-path: inset(100% 0 0 0)` → `inset(0)`, or scale a covering panel away. Far more premium than a plain fade.
- **Smooth scroll** — Lenis (one CDN line) gives the buttery feel judges associate with quality. Optional but high-leverage. Pair with reduced-motion guard.
- **Marquee / ticker** — an infinite horizontal text loop adds energy (Brutalist/Maximalist). Pure CSS keyframes, duplicate the content for seamlessness.
- **Number count-up** — stats animate from 0 when in view.
- **Sticky/changing nav** — nav restyles (shrinks, inverts) past the hero.

## Loading state
A short branded loader sets the bar in the first second: a counter to 100, a logo draw-in (SVG stroke), or a mask wipe revealing the hero. Keep it under ~1.5s and never block real content for long. Fade/wipe it out into the hero so load *is* the first transition.

```css
.loader{position:fixed;inset:0;background:var(--bg);display:grid;place-items:center;z-index:99;
  transition:clip-path 1s var(--ease-in-out-quart);}
.loaded .loader{clip-path:inset(0 0 100% 0);}
```

## Performance guardrails
- Animate only `transform` and `opacity`. Never animate `width/height/top/left`.
- Use `will-change` sparingly on the few elements that animate continuously; remove after.
- Throttle scroll work; prefer `passive:true` listeners and rAF batching.
- Lazy-load offscreen imagery; don't run the kinetic loop when the hero is out of view.
