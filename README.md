# Mayuri Foot Fashions — Pensatori-style rebuild, in own code

Reference: https://pensatori-irrazionali.com/ (spec: `~/workspace/pensatori-spec.md`).
Theme: Mayuri Foot Fashions (A Unit Of Footwear Manufacturing), Kukatpally, Hyderabad — est. 1996.

## What this is
A rebuild of the reference layout in my own code (single `index.html`, vanilla CSS/JS, no CDN, no Google Fonts, no frameworks, no copied reference code), with Mayuri content. Same section order and geometry as the spec: loader, fixed transparent header, hero with wing collage (no visible H1, matching the reference), Collections (01) 6 rows, Trusted-by orbit ring, Categories (02) 4 stacked sections, quote, Contact / 2026 with giant sliced MAYURI wordmark, Showcase 1–8, footer with giant MAYURI wordmark clipped at the right edge.

Photos are Mayuri's own, copied from `~/workspace/mayuri-wonder/assets/img/` (their site's product/gallery images). No reference images reused or hotlinked.

## Colours / type (chosen, documented)
- Ground #F5F5F5 (sampled from reference), ink #2b2b2b (dark charcoal, not pure black), header button #352F3F (sampled).
- Green accent #00A651 — chosen by me. The reference green hex was unverified in the probe (targeted sample missed), so this is my pick, not a claimed sample.
- Red rule #D32F2F — chosen for the green/white/red rule.
- Type: 3 voices only, system stacks — neutral grotesque sans (Helvetica Neue/Arial), thin cursive script (Snell Roundhand/Segoe Script), Georgia serif italic. Reference font names were unextractable, so these are fallbacks, not claimed matches.

## Interactive (all plain JS, no console errors expected)
Loader % (fast clear, 2.5s hard safety), hamburger overlay, smooth scroll + scroll-progress bar, hero-wing + reel parallax, Collections hover preview + click quick-view modal (big photo + Call button), Categories About expand/collapse, media strips as carousels (drag + snap + arrow buttons + keyboard), quote letter-split reveal on scroll, MAYURI slice distortion on scroll, Showcase lightbox with Next/Prev + correct captions, toast on Call (shows 5s so the ✕ is reachable, ✕ works, fully hidden when off; re-shows on a later Call click), Back to top (smooth with auto fallback). Scroll lock is derived from which overlays are actually open (menu / quick-view / lightbox), never a counter — see "Call scroll-lock" below.

## Trusted-by — Dish Orbit Carousel, cut-out ring (idea re-implemented, own code)
A visible ring, not a single swinging rectangle: 5 items ride an elliptical arc at once — centre large (360px, scale 1, rotate 0), neighbours at ±18° / scale .72 / opacity .88, outer items at ±32° / scale .50 / opacity .45, lifted up the arc, dimmed and slightly blurred. Each item is a transparent PNG cut-out of the shoe in its natural shape and aspect (no square crop, no circle, no stretch), floating with a soft drop-shadow that follows the shoe's outline. A faint elliptical ring line sits behind the items. Scroll (320vh track, sticky stage), arrows, dots, drag/swipe, keyboard ←/→ and auto-advance (4s, pauses on hover/focus) all move one continuous index; items swing around the arc with rAF + easeOutExpo (~600ms), endless both ways (modulo 20). Two-weight title wipes in via clip-path; the band morphs tint per active item (green / warm red / charcoal, palette only); beside the ring a store card shows the active category, a real one-line description, "In store · Call for price" + Call button. Thumbnail strip below uses the original photos. Reduced-motion: static ring, no swing, no auto-advance. Mobile 390px: centre cut-out ~70vw, neighbours peek at the edges, card stacks below.

### Orbit assets — cut-outs, made properly (`assets/img/cutout/`, 11 PNGs, 4.5 MB)
No rembg/opencv in this VM (only numpy + Pillow), so cut-outs were made with border-seeded flood-fill keying (PIL `ImageDraw.floodfill`, per-edge background reference, per-image tolerance, blur-2 pre-pass for textured backgrounds), hole-fill, ~2px feather, transparent-border trim. Two real bugs were found and fixed along the way: PIL floodfill is a no-op on mode 'L' images, and a single-seed exterior fill mislabels background regions split by the shoes as holes. Per-item quality, judged visually on the real #F5F5F5 ground:
- CLEAN (6): industrial_shoes_3, safety_shoe_1, women_footwear (tol 12 — pale shoe on white), nurse_bellies_3, gallery_6, kids_footwear_3.
- ROUGH but kept (5): work_boots_3 (scattered floor speckles; 1px opening helped only slightly), kids_footwear_1 (brown smudge behind the black shoes; black top bar cropped off), safety_shoe_2 (beige halo — tol 80 ate the sole, so tol 55 kept), nurse_bellies_2 (peach display panel remains behind the right shoe), gallery_4 (white swoosh blends into the ground; tiny green leaf specks).
- BAD — NOT shipped as cut-outs (9): safety_footwear_2, nurse_shoe_1, mens_footwear_1, industrial_shoes_2, work_boots_1, safety_footwear_3, women_footwear_3, mens_footwear_3, gallery_7. All nine are lifestyle photos (people wearing the shoes, hands holding them, worksite scenes) — no keying method can isolate a clean shoe from them. Their PNGs were deleted; in the ring each rides as its original photo on a clean white soft-edged card (no square crop). The trusted array marks these with a null cut-out field.
- Honest alternative not taken: clean white-background product shots exist in the unused assets for 3 of the 9 slots (Safety Shoes → safety_shoe.jpg, Nurse Shoes → nurse_shoe.jpg, Nurse Bellies → nurse_bellies.jpg) — swapping them in would cut the card count to 6, but that changes the trusted photos, so it was left as a decision for buddy.

## Call scroll-lock — root cause and fix (probe defect, 2026-11-26)
The cache-busting probe of commit 59cbd32 found: clicking the header Call button locked page scrolling (wheel/PageDown/End/Home dead, Back to top and hamburger dead, Escape no help, only reload restored it). The toast itself never locked scrolling; the cause was the old counter-based scroll lock (`lockCount++` on every overlay open, `--` on close). A second open with no matching close strands the count at 1 — reachable by keyboard Enter on the hamburger or on a Collections row while its overlay was already open (focus stays on the button, so Enter re-fires the click). The fix: the lock is now DERIVED from actual overlay state (`syncScrollLock()` sets `body.style.overflow` from whether #menu / #qv / #lb has class `open`), so closing the last overlay always restores scrolling; show/hideToast resync as belt-and-braces, and the toast now stays 5s (the probe could not reach its ✕ in 2.5–3s). Verified in jsdom by hammering every overlay open/close path including double-opens and Escape, then clicking Call and asserting scrolling is released.

## Media strips — why the arrows did nothing (probe defect 3, 2026-11-26)
Each strip had only 3 images (3×300px + gaps + drag pill ≈ 988px) inside a ~1172px container at 1919px, so there was nothing to scroll — arrows/drag were correctly wired but had no overflow to move. Fixed by giving every strip 6 real images (≈1972px of content), so arrows/drag/keyboard visibly move it; step is one card width (image width + 12px gap), and if a strip ever cannot scroll its arrows hide instead of sitting there dead.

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
