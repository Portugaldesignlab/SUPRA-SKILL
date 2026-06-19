# Craft checklist — the details judges score

Award sites win on details most builds skip. Work through this list; each item is cheap and compounds into the "this is considered" feeling.

## Cursor & pointer
- [ ] Custom cursor OR deliberately excellent native cursor states (links show intent on hover).
- [ ] Magnetic pull on primary buttons/links (desktop only).
- [ ] Cursor changes context — grows over media, shows a label ("view", "drag") where useful.
- [ ] All cursor effects disabled on touch; nothing feels broken on mobile.

## Links & hovers
- [ ] No default underline-on-hover. Use an animated underline that wipes in (`scaleX` from a corner), a text-swap (two stacked spans sliding), or a color/weight shift on a variable font.
- [ ] Hover states have an easing and a matching un-hover. Never instant snap-back.
- [ ] Focus states are visible and styled (keyboard users) — not removed.

## Typography craft
- [ ] Real hierarchy: a clear display, sub, body, label/meta scale.
- [ ] Optical alignment on big type (hang punctuation, trim trailing space).
- [ ] Variable font weight/optical-size used intentionally, ideally animated somewhere.
- [ ] Numbers use tabular figures where they align (stats, time).
- [ ] No widows on key headlines (`text-wrap: balance` / `pretty`).

## Imagery
- [ ] Consistent grade across all photos (don't mix warm/cold randomly).
- [ ] Images reveal with motion (clip-path/scale), not a flat pop-in.
- [ ] Overlay gradient wherever text sits on an image — contrast verified.
- [ ] `loading="lazy"` and explicit dimensions to prevent layout shift.

## Layout & grid
- [ ] Editorial asymmetry — not everything centered. Offsets, overhangs, a broken cell.
- [ ] Generous, intentional whitespace; sections breathe (`clamp()` vertical rhythm).
- [ ] Consistent spacing scale (a token ramp), not arbitrary pixel values.
- [ ] Max content width with comfortable gutters; full-bleed used deliberately.

## Navigation
- [ ] Nav has a considered state change past the hero (shrink/invert/hide-on-scroll-down).
- [ ] If there's a menu overlay, it opens with a real transition and traps focus.
- [ ] Smooth in-page anchoring; active section reflected if there's a nav.

## Loading & transitions
- [ ] A short branded loader (counter / logo draw / mask). Under ~1.5s.
- [ ] The loader exits as a transition into the hero (load = first moment).
- [ ] In-page state changes feel intentional, not abrupt.

## Footer & micro-details
- [ ] Footer has texture: live local time, locale, a good email hover, social links with motion.
- [ ] A back-to-top or a closing CTA with an expressive moment.
- [ ] Selection color (`::selection`) themed to the palette.
- [ ] Custom scrollbar styling that matches the aesthetic (subtle).
- [ ] Favicon / theme-color set; `<title>` and meta thoughtful.

## Accessibility & usability (Awwwards scores this)
- [ ] `prefers-reduced-motion` honored — signature motion degrades to instant, content never stuck hidden.
- [ ] Keyboard navigable end-to-end; visible focus.
- [ ] Color contrast passes for body and UI text.
- [ ] Alt text on meaningful images; aria-labels on icon-only buttons.
- [ ] Works and reads well at 360px wide; touch targets ≥ 44px.

## Performance
- [ ] Only `transform`/`opacity` animated.
- [ ] Offscreen images lazy-loaded; continuous loops paused when offscreen.
- [ ] Fonts: only needed weights, `font-display: swap`, preconnect to host.
- [ ] No layout-shift on load (reserve space for media and the loader).

## Copy & content
- [ ] A voice — opinionated, specific, human. No "We deliver quality solutions."
- [ ] Real, believable placeholder content marked `<!-- REPLACE -->`. Never lorem ipsum.
- [ ] Microcopy on buttons/labels has personality consistent with the concept.

## Final gut check
- [ ] Name the signature moment out loud. Is it executed well, or merely present?
- [ ] Would a designer screenshot this? If not, push the concept or the type harder.
- [ ] Does it look *committed* to one aesthetic, or like a blend that hedges? Commit.
