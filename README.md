# Mayuri Foot Fashions — Pensatori-style rebuild, in own code

Reference: https://pensatori-irrazionali.com/ (spec: `~/workspace/pensatori-spec.md`).
Theme: Mayuri Foot Fashions (A Unit Of Footwear Manufacturing), Kukatpally, Hyderabad — est. 1996.

## What this is
A rebuild of the reference layout in my own code (single `index.html`, vanilla CSS/JS, no CDN, no Google Fonts, no frameworks, no copied reference code), with Mayuri content. Same section order and geometry as the spec: loader, fixed transparent header, hero with wing collage (no visible H1, matching the reference), Collections (01) 6 rows, Trusted-by grid, Categories (02) 4 stacked sections, quote, Contact / 2026 with giant sliced MAYURI wordmark, Showcase 1–8, footer with giant MAYURI wordmark clipped at the right edge.

Photos are Mayuri's own, copied from `~/workspace/mayuri-wonder/assets/img/` (their site's product/gallery images). No reference images reused or hotlinked.

## Colours / type (chosen, documented)
- Ground #F5F5F5 (sampled from reference), ink #2b2b2b (dark charcoal, not pure black), header button #352F3F (sampled).
- Green accent #00A651 — chosen by me. The reference green hex was unverified in the probe (targeted sample missed), so this is my pick, not a claimed sample.
- Red rule #D32F2F — chosen for the green/white/red rule.
- Type: 3 voices only, system stacks — neutral grotesque sans (Helvetica Neue/Arial), thin cursive script (Snell Roundhand/Segoe Script), Georgia serif italic. Reference font names were unextractable, so these are fallbacks, not claimed matches.

## Interactive (all plain JS, no console errors expected)
Loader % (fast clear, 2.5s hard safety), hamburger overlay, smooth scroll + scroll-progress bar, hero-wing + reel parallax, Collections hover preview + click quick-view modal (big photo + Call button), Categories About expand/collapse, media strips as carousels (drag + snap + arrow buttons + keyboard), quote letter-split reveal on scroll, MAYURI slice distortion on scroll, Showcase lightbox with Next/Prev + correct captions, toast on Call (dismisses in 2.5s, ✕ works, fully hidden when off), Back to top (smooth with auto fallback). Scroll lock only while menu/modal/lightbox is open.

## Trusted-by — Dish Orbit Carousel (idea re-implemented, own code)
Scroll-driven orbit stage (320vh track, sticky stage): scroll progress maps to a continuous index; the current photo swings out on a curved arc (rotate + translate + scale + fade) while the next swings in from the opposite side, endless both ways (modulo 20). Two-weight title wipes in via clip-path as scroll progresses; the band behind the orbit morphs tint per active item (green / warm red / charcoal, palette only); beside the orbit a store card shows the active category, a real one-line description, "In store · Call for price" + Call button. Same orbit also advances via prev/next arrows, dots, drag/swipe, thumbnail-strip click, keyboard ←/→, and auto-advance every 4s (pauses on hover/focus). Reduced-motion: static carousel, no swing. Mobile: arc shrinks, card stacks below the stage.

## Honesty rules applied
- No prices anywhere: cards say "In store · Call for price".
- No sale/discount/countdown, no fake quotes, reviewer names, client logos, or testimonials.
- Trusted-by is 20 Mayuri product photos with real category names — no invented client logos. Category rows repeat the 9 real categories across the 4 use-case groups (cross-listing, not new categories); no invented features, materials, or specs.
- No cart/checkout. Ratings kept separate: Google 3.8/5 (242 reviews), Justdial 3.9 (363 ratings).
- No reference-brand leaks in `index.html` (checked by text sweep).

## View it
Open `index.html` in a browser, or serve the folder. GitHub Pages: push this folder as repo root (`mayuri_one`).

## Honest gaps
- Mobile 390px not locally verifiable — no Chromium in this VM. Probe runs on the live GitHub Pages URL after push.
- Font names, exact px sizes, durations/eases from the reference were unextractable in the probe; values here are screenshot-measured / chosen, documented above.
- Reference green/red/ink hex were unverified; only #F5F5F5, #352F3F, #4C4C4C were sampled.
