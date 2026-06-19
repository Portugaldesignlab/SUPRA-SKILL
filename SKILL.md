---
name: awwwards-grade
description: Build Awwwards-caliber, single-file HTML websites and landing pages — the kind of work that wins Site of the Day. Use this skill whenever the user wants a high-end, visually striking, award-level site, landing page, portfolio, product page, agency site, or one-pager, OR references Awwwards / "award-winning" / "Site of the Day" / "Linear-quality" / "Stripe-quality" / "designer portfolio" / "creative studio" aesthetics. Triggers even when the user just says "make me a beautiful site", "something that looks expensive", "not a template", or describes wanting motion, scroll effects, bold typography, or a distinctive look. Produces one self-contained .html file with embedded CSS/JS, GSAP/Lenis-grade motion built with native APIs, and the editorial polish judges reward. Do NOT use for plain functional dashboards, CRUD apps, or where the user explicitly wants minimal/utilitarian UI.
---

# Awwwards-Grade

Build the caliber of website that gets nominated on Awwwards — distinctive, intentional, motion-rich, editorial. Output is one self-contained `.html` file with embedded CSS and JS. No build step, no dependencies beyond CDN fonts and (optionally) a single motion library.

This skill exists because generic frontend output reads as *templated* — safe spacing, default system fonts, a hero with three feature cards, fade-in-on-scroll, done. Award sites are the opposite: they have a **concept**, a **signature moment**, and **craft in the details** (custom cursor, kinetic type, a transition that feels physical). The difference between "a clean site" and "Site of the Day" is intention and one thing nobody forgets.

## Workflow

1. **Find the concept first.** Before writing a line of code, decide the *one idea* the site is built around (see `references/concepts.md`). Award sites are never feature-led; they're idea-led. Examples: a portfolio organized as a single horizontal scroll-through; a product page where the product assembles as you scroll; an agency site whose whole personality lives in one typographic treatment.
2. **Pick the aesthetic direction.** Read `references/aesthetics.md` and commit to ONE of the documented directions (Editorial Brutalist, Refined Minimal, Maximalist Kinetic, Dark Luxury, Swiss Grid). Do not blend — committing is what separates award sites from "nice" ones.
3. **Read the motion playbook** in `references/motion.md`. This is the heart of award sites. Decide your signature moment and 2–3 supporting motions. Always read this.
4. **Read the craft checklist** in `references/craft.md` for the details judges actually score (custom cursor, link hovers, image reveals, loading state, accessibility). Always read this.
5. **Build one single-file HTML.** Embed everything. Use the section guidance below.
6. **Self-audit against the scoring rubric** at the bottom of this file before delivering.
7. **Save** to `/mnt/user-data/outputs/` and present it.

## The non-negotiable: a signature moment

Every site this skill produces must have ONE memorable, deliberate interaction that a person would screenshot or mention. Not three small nice-to-haves — one strong thing. Pick from:

- **Kinetic hero type** — headline that reacts to mouse, splits and reassembles, or animates in letter-by-letter with a physical easing.
- **Scroll-driven sequence** — an element (product, shape, story) that transforms continuously as the user scrolls, not just fading in.
- **Horizontal scroll section** — break the vertical convention for one section with a horizontal track.
- **Custom cursor with magnetic interactions** — buttons and links that pull toward the cursor.
- **Curtain / mask page transition** — a reveal between states that feels like a physical wipe.
- **Image-led reveal** — pictures that unmask with a clip-path or scale-from-overlay as they enter.

If the build doesn't have one of these executed well, it isn't done.

## Stack (single file, minimal deps)

- **Default: native APIs.** Build motion with the Web Animations API, IntersectionObserver, `scroll-timeline` where supported, `requestAnimationFrame`, and CSS transforms/transitions. This keeps the file truly self-contained and fast.
- **Allowed CDN libraries when the concept demands it** (load via `<script src>` from a CDN like jsDelivr/unpkg): **GSAP + ScrollTrigger** for complex scroll choreography; **Lenis** for buttery smooth-scroll. Use these only if native would be genuinely worse — and never both a framework *and* these. No React/Vue/build tooling.
- **Fonts via Google Fonts or a foundry CDN.** Type is most of the impression; choose deliberately (see `references/aesthetics.md`).
- Everything else inline: CSS in `<style>`, JS in `<script>`, icons as inline SVG, images via Unsplash/Pexels CDN URLs marked `<!-- REPLACE -->`.

## Section guidance (adapt to concept — never a fixed template)

Award sites rarely follow the standard hero→features→testimonials→footer skeleton. Use these as *materials*, arranged to serve the concept:

- **Loader / intro** — a brief, branded loading state that sets tone (a counter to 100, a mask wipe, the logo drawing in). Short. Sets the bar in the first second.
- **Hero** — the concept's thesis. Big confident type, the signature moment lives here or is foreshadowed. Avoid stock-photo-of-people heroes.
- **The work / product / story** — the substance, presented through the concept's lens (horizontal track, scroll sequence, masked grid).
- **About / manifesto** — voice and point of view. Award sites have personality in their copy, not "We deliver quality solutions."
- **Detail / proof** — selected projects, specs, numbers that animate, testimonials with real texture.
- **Contact / CTA** — a strong closing moment. Often the most expressive section: oversized type, a hover-reactive email, a final transition.
- **Footer** — refined, with the small craft (live time, locale, social links with good hovers).

## Output rules

- **Single file.** All CSS in `<style>`, all JS in `<script>`. One HTML file that opens and runs.
- **Responsive and motion-aware.** Mobile gets a thoughtfully *adapted* experience, not a broken desktop one. Heavy scroll choreography should gracefully simplify on small screens.
- **Respect `prefers-reduced-motion`.** Wrap signature motion so it degrades to instant/static for users who request it. This is both accessibility and an Awwwards usability criterion.
- **Real placeholder copy, marked.** Believable brand names and copy with a distinct voice; flag swappable content with `<!-- REPLACE -->`. Never lorem ipsum.
- **Performance.** Target a fast first paint. Lazy-load below-the-fold images, keep the loader short, don't animate layout-thrashing properties (animate `transform`/`opacity`, not `top`/`width`).
- **No emoji-as-icons, no clip art, no rainbow gradients** unless the chosen aesthetic explicitly calls for expressive color (Maximalist Kinetic).

## Scoring rubric (self-audit before delivering)

Awwwards scores Design, Usability, Creativity, and Content. Check each:

- **Design (40%)** — Is the type confident and intentional? Tight, committed palette? Is there real hierarchy and editorial asymmetry, or does it look centered-and-templated?
- **Usability (30%)** — Does it work on mobile? Keyboard-navigable? Does motion respect `prefers-reduced-motion`? Does the loader not block too long? Is contrast legible?
- **Creativity (30%)** — Is there a clear concept and ONE signature moment executed well? Would someone screenshot it? Or is it a competent-but-forgettable layout?
- **Craft details** — Custom cursor or excellent native cursor states? Link hovers with intent? Image reveals? A loading state? Live/locale touches in the footer? (See `references/craft.md`.)

If any answer is "no" or "meh", iterate before presenting. A competent, clean site is a *fail* for this skill — the target is memorable.
