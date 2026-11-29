---
name: slider-page-transitions
description: How the designbycc-landing slider opens a card into a full page and comes back (PageTransitions in main.js), and the recipe for adding, restoring or hiding a card + its page without breaking the slider. Use when CC wants a card to open a page, adds a new write-up/content page, brings back a hidden or removed card, wants to hide cards, or when a card click / back / logo transition misbehaves.
---

# slider-page-transitions

The landing study (`designbycc-landing/`) has two layers of motion: the **slider engine**
(`SliderEngine` desktop, `ResponsiveSliderEngine` mobile) and **page transitions**
(`PageTransitions`, all in `main.js`). This skill is the working knowledge for the second, and
for the slider rules that page work keeps tripping over. Exact timings and easing curves are in
`research/2026-07-18-smlxl-landing-recreation.md` § "Card-click page transition".

## Start here (rules + map)

**Rules. Breaking any of these has broken the page before:**
1. Every card exists **twice**: `.js-c-slider` (desktop) and `.js-c-slider-responsive` (≤730px).
   Change both, in the same position.
2. Inside a slider container, slides must be **direct siblings with nothing between them** (no
   `<template>`, no wrapper divs). Comments are fine.
3. A card opens a page only when its `href` path equals a `.page-layer`'s `data-url` (both
   root-relative, e.g. `/penang/`).
4. Serve with **`pnpm dev:site`** (http://localhost:8080/). Paths are root-absolute (`/media/…`,
   `/resume`), so the repo-root static servers no longer work for the site.
5. Verify with `check-slider.mjs` (below) before and after. Counting slides is not verification.

**Where things live (search by name; line numbers drift):**

| What | Where |
|---|---|
| Slider maths (desktop) | `class SliderEngine` in `designbycc-landing/main.js`; neighbour pinning in `pinToNeighbour()` |
| Slider (mobile) | `class ResponsiveSliderEngine` (same file) |
| Card → page binding | `PageTransitions.bind()` + `layerFor()` → `pathKey()` |
| Direct visit / reload on a page address | `PageTransitions.initialLayer()` + `openInitial()` |
| Card → page motion | `PageTransitions.sliderToLayer()` (desktop), `fadeToLayer()` (mobile / history) |
| Page → home motion | `PageTransitions.fadeHome()` (logo, Esc, browser back) |
| "Close" hint beside the logo | `class CloseHint` (main.js), `.js-close-hint` inside the logo (index.html), `.b-header__hint` (styles.css) |
| Cursor hints (shared look) | `class FollowHint` (main.js): `CloseHint` and `LinkHints` (`data-cursor-hint="…"` on any link) extend it; styles `.c-close-cursor` |
| The preloader + the opening (every home visit) + the hand-off | `preloader/` (the `preloader` skill) plays first; `main.js` `start()` calls `sitePreloader.loaded()`, the opening waits on `sitePreloader.reveal`, then `main.js` waits on `window.siteOpening.done`, `animateHeaderIntro()` hands the logo to `flyHome()`; `.has-opening` set by the inline script in `index.html`. The logo's size and place: `siteLogo()` (`site-logo.js`). Force with `?opening=1` / `?opening=0`, `?preloader=0` (the checks below run with them on) |
| Logo eyes (hover the header logo after the intro) | `logo-eyes.js`, armed on `site:intro-done` |
| Transition lifecycle events | `pt:begin` / `pt:end` (`detail.layer`, null when home) dispatched by `beginChange()` / `endChange()` |
| Timings + easing curves | top of `PageTransitions` (`PT_*`, `pt-position`, `pt-scale`) and `research/2026-07-18-smlxl-landing-recreation.md` |
| Pages | `<section class="page-layer" …>` blocks near the end of `designbycc-landing/index.html`; their addresses in `PAGES` in `vite.site.config.ts` |
| Worked example of a card + own page | the PENANG clock card + `page-layer--penang` (#57, #60) |

## Current state (2026-11-29; re-check with the listing command below)

Desktop order (mobile is the same minus the spacer).

| # | Card | Ours? | Click |
|---|---|---|---|
| 1 | Intro: "Hello!" + sentence (`.c-intro`), left-aligned on desktop and phones (#71) | ✅ | **About page** (`page-layer--about`, CC's own copy, minimal) |
| 2 | Trustana montage video, bare (`--bare`) | ✅ | inert |
| (3) | ~~Pipeline bottleneck~~ **hidden** (2026-11-26, #116): parked in `<template class="js-hidden-cards">` after each slider container; was (`pipeline-bottleneck.js`) | ✅ | inert |
| 4 | Case studies drawer (`case-drawer.js`, #121, replaced the blue folder of #115): sits on the bottom line, a click slides it open, hover lifts a file, a click brings it to the front with a "Coming soon" stamp; placeholders until CC names them. Desktop width from `siteW` (736) | ✅ | inert (opens/closes the drawer; a click on the paper in front does nothing yet) |
| 5 | LinkedIn spiral (`linkedin-spiral.js`): resume keywords on a spiral; hover streams them into the centre, mouse out halts | ✅ | linkedin.com, new tab |
| 6 | Graas × Trustana news (black card) | ✅ | graas.ai, new tab |
| 7 | PENANG clock (as on main; resizing/centring it was tried and reverted 2026-10-12): hands spin on click | ✅ | **Penang page** (`page-layer--penang`) |
| 8 | Status (the old shower-thought text card): the availability sentence alone, centred; its "Status" and "Updated" labels were removed in #104 (`styles.css` keeps the card's size) | ✅ | inert |

Every card is CC's own since 2026-10-12, when the last nine SMLXL cards were removed (their page
layers are still in place, unbound). Every "Resume" link (`[data-resume]`) opens the resume
overlay (`resume-overlay.js`), not a page layer.

List it yourself: `python3 .claude/skills/slider-page-transitions/list-cards.py [--mobile]`

## Patterns already built here (copy these, don't reinvent)

- **Card → own page:** the Penang clock + `page-layer--penang` (#57, #60). Live data on a page:
  `startLocalTimes()` / `.js-local-time[data-timezone]`.
- **Card → external site in a new tab:** an href with no matching `.page-layer` isn't
  intercepted, so add `target="_blank" rel="noopener"` (LinkedIn spiral #54, Graas news #64).
- **News card variants:** `c-slider-card--light` or `--black`. Black + headline + date only (no
  `a-content-h6` body) is the Economist/Graas look. Thumbnail at the card's own
  `--aspect-ratio`.
- **Media-only card (no titles or gradient):** `c-slider-project--bare` +
  `clip-path: inset(0 round var(--border-radius))` corner guard (#55).
- **Intro card:** `.c-intro` = whole card is the link (`aria-label="About me"`); "Hello!" is a
  sibling `div` (not a span inside the `h1`; `freezeLineBreaks` only freezes leaf nodes); round
  arrow `.c-intro__go` (#59). **Line reveal on first load:** `maskIntroLines()` +
  `revealIntroLines()` in `main.js` (#66). Desktop splits on the frozen `<br>`s, mobile measures
  word `offsetTop`.
- **Per-card motion on click that keeps the page transition:** add a second click listener
  (the clock's `spin()` via a registered `--spin` angle, #57). `sliderToLayer` animates the
  real card, so it stays visible.
- **Live SVG cards:** see `swap-study-media` § "Live SVG media". Animation loops must stop when
  nobody can see them (IntersectionObserver on the card, `document.hidden`, `body.has-layer`,
  `body.has-resume`), like `pipeline-bottleneck.js` `live()` (2026-10-12).
- **Keyboard:** Tab onto a card calls `SliderEngine.reveal()` (from `focusin`, keyboard focus only: `:focus-visible`, so a click that focuses something in a card doesn't scroll, #117), which bisects
  `scrollLeft` so the card reads at full size; the browser's own focus scroll ignores the engine's
  transforms. Pages opened from the keyboard get focus, and closing returns it to the card.
- **Hover motion on a card (2026-10-12):** the LinkedIn spiral's `bindHover()` in
  `linkedin-spiral.js`. Mouse only (`pointerType === "mouse"`); rAF runs only while moving;
  `pointerleave`, window `blur` and `visibilitychange` brake it to a halt in place (CC: "halt
  after mouse out or out of focus"). Keep it cheap: decorative SVG gets `pointer-events: none`,
  and anything that turns all the time (the disc) is its own `<svg>`, rotated as a composited
  layer. Measure against `main` with `drive-headless` before calling it done.
- **Way back from a page (Close hint, 2026-10-08):** the logo is the only close target (it already
  runs `fadeHome`). While a layer is open, hovering the logo brings up a quiet mono "Close" (no
  fill) **beside the mouse cursor**: it grows from scale 0 to 1 out of the pointer tip on enter, trails the cursor with a
  frame-rate-normalised 0.2 lerp (`.c-close-cursor`, moved by `gsap.ticker`), shrinks back to 0 on
  leave. Touch has no cursor, so `.js-close-hint` sits beside the logo while a layer is open. Esc
  also closes. Hook other UI to page changes with the `pt:begin` / `pt:end` events, not by
  patching `PageTransitions`. CC's direction, in order of what was rejected: a solid pill + whole
  hero close zone (TLB style, `research/2026-10-08-close-cursor-spike.md`) was "too button
  look alike" and too broad; a hint fixed beside the logo was wrong too. Wanted: **subtle hint
  text, at the cursor, only over the logo.** The touch hint is absolutely positioned so it never
  changes the logo's width (the intro scales the logo by `offsetWidth`).
- **A card you interact with inside the slider (Case studies drawer, #121; the folder before it,
  #115):** `case-drawer.js`, the `case-studies-folder` skill. Its media box takes pointer events and
  is `overflow: visible` (`.c-slider-folder__box`: a file rising out passes the box's top; the card
  clips itself), it ignores a click after a drag (> 6 px), and it's focusable, which is why the
  engine's `focusin` reveal is keyboard-only (#117). A card whose module sets its own
  `--item-width` must be imported before `main.js` (`site.js` order), or the slider measures the old width.
- **A text page (About, 2026-10-11):** `page-layer--about`: a greeting and intro, then
  labelled sections in one layout (`.c-about__section`: mono label left, text right, stacked on
  phones), styled in `about.css` (every rule scoped under `.page-layer--about`). No page script:
  the header logo is the way back (`fadeHome`). Page code stays out of `main.js`. The measured
  drag-slider mechanics (from the reference's press cards) are in
  `research/2026-10-10-smlxl-about-page.md` if a page ever needs sliders.

## Removing or reordering cards

- **Remove:** delete the whole slide block in **both** trees. Script it: match each card by a
  unique copy string and assert it hits **exactly twice** (one per tree) before deleting (#63).
  Old markup stays in git history; name the commit in the devlog.
- **Reorder:** move whole slide blocks, both trees, same position (#65).
- Then run `check-slider.mjs` (below).

## How a card opens a page

1. **Binding is by path match.** At boot, `PageTransitions.bind()` takes every
   `.js-c-slider a[href]` and `.js-c-slider-responsive a[href]` and looks up
   `layerFor(a.href)`: on the same origin, the `.page-layer` whose `data-url` path equals the
   anchor's path (`pathKey()`: trailing slash ignored). So it works on any host (localhost,
   previews, designby.cc). Match → the click is intercepted. No match, or another origin → it's
   a normal link (external cards like LinkedIn rely on this).
2. **The page is a `.page-layer` section** near the end of `index.html`:
   ```html
   <section class="page-layer" data-url="/penang/" data-namespace="penang"
            data-bg-color="#141414" data-color="#f2f2f2">
     <div class="page-layer__hero" style="--aspect-ratio: 66.68%;"><img src="/media/…" loading="lazy" …></div>
     <div class="page-layer__content"><h1 class="a-content-h2">Title</h1>…</div>
   </section>
   ```
   Opening it pushes its path (`/penang/`); `data-namespace` names it (and maps old hash links,
   below); `data-bg-color` / `data-color` are the palette the body washes to. Layers are
   `display: none` until `.is-active`.
3. **Desktop click → `sliderToLayer(card, layer)`** (base 1.2s):
   - Step 1 (0.84s): the other cards exit sideways, fading. The clicked card slides to the
     viewport centre on `pt-position` while its scale normalises on `pt-scale`.
   - Step 2 (1.2s, starting at 0.6s, power3.inOut): the card shrinks to 0.2, the home view
     conveys up and away, the layer conveys up from below, and the palette washes
     (`colorWash`, 0.96s).
   - It animates the **real card element**, not a clone, which is why per-card effects (the
     Penang clock spin) stay visible during the expand.
4. **Mobile (≤730px), browser back/forward → `fadeToLayer`**: fade out 0.5s power3.out, then
   palette wash + fade in 0.5s power2.inOut.
5. **Coming home** (logo click, Esc, or browser back from a layer) → `fadeHome`: layer fades out, then
   the slider re-enters with a stagger (0.5s power1.inOut, i×0.05, **leftmost card first**; the
   engine stores slides rightmost-first, so `fadeHome` reverses them) and input re-attaches.
   Going home pushes `/`; a layer pushes its path; `popstate` reads `location.pathname`.
6. **Direct visits:** a direct visit, reload or shared link to `/about/` or `/penang/` opens
   that page at once (`initialLayer()` + `openInitial()`), with home built underneath so the
   logo / Esc fade home as usual. Old hash links `/#about` and `/#contact` open About and settle
   on `/about/`; `/#work` settles on `/` (also on `hashchange`).
7. **Guards:** `busy` blocks overlapping transitions; `engine.dragTravel > 5` makes a drag
   not count as a click. Intercepted clicks must always `preventDefault`, even when busy, or a
   click mid-transition falls through to real navigation.

## Recipe: add a card that opens its own page

1. Add the card slide in **both trees** (`.js-c-slider` and `.js-c-slider-responsive`), same
   position in each. Copy an existing slide's markup for the card type you want.
2. Give both anchors the same root-relative href: `href="/<slug>/"`.
3. Add one `.page-layer` with `data-url="/<slug>/"`, a `data-namespace`, and a palette.
   Media goes in `public/media/`, referenced as `/media/…`, with `loading="lazy"`
   (layer images load only when shown). Set the hero box `--aspect-ratio` to the image's native
   ratio (`height / width × 100`).
   Give the page its own address: add `<slug>` to `PAGES` in `vite.site.config.ts` (the build
   writes `dist/<slug>/index.html`, a copy of the homepage with its own canonical and og:url;
   dev and preview route it too). If it should be indexed, also add it to `public/sitemap.xml`
   and `public/llms.txt` (ask CC; `seo-sweep`).
4. Need live data on the page? Follow `startLocalTimes()` (the Penang page's `.js-local-time`).
5. Verify (see below), including a direct load and reload of `/<slug>/` on
   `pnpm preview:site`, then the devlog entry.

## Hiding / restoring cards: the rule that broke #58

**Never put any non-slide element between slides inside a slider container.**
`SliderEngine.pinToNeighbour()` positions each entering slide against
`slide.previousElementSibling`. #58 wrapped hidden slides in `<template>` inside the container;
every slide after one got a template as its "neighbour", and the slider piled up along the
bottom. (Comments are fine; elements are not.) Reverted in #62.

Safe ways to hide a card:
- **Move the slide out of the container**: one `<template class="js-hidden-cards">` *after* the
  slider container (per tree) holding the parked slides. To restore one, move its slide back
  into place in **both** trees.
- Or teach the engine to skip non-slides (use the previous `.js-c-slider__slide`, not
  `previousElementSibling`). That's an engine change, so verify the whole slider.
- Removing outright (#52) is also safe, but loses the code.

Worked example: the Pipeline card, parked since 2026-11-26 (#116); `list-cards.py` lists parked
cards apart, as hidden.

A parked card's page layer can stay in place: an unbound layer is harmless, and it's ready when
the card comes back.

## Verify: positions, not counts

**The preloader and the opening play first** (#94, #101): every home load gets the preloader (at
least 1.5 s, longer while loading), then about 6.5 s of opening before the logo lands and the
cards fly in: about 11 s in all. `check-slider.mjs` and `check-close.mjs` wait until
`.c-preloader`, `.c-opening` and `.js-b-loader` are all gone, then 2 s (they used a fixed 9 s,
which measured mid-opening after #101). For layout debugging, load `/?opening=0` to skip both (the
logo then starts where the opening plays, `siteLogo()`); `/?opening=1` forces the opening,
`?preloader=0` drops only the preloader. The mobile check reports 0 visible cards after step 1
with or without the intro (seen 2026-11-25): its scroll steps move past the cards, not a layout bug.

Serve with `pnpm dev:site` (http://localhost:8080/, the default URL of both scripts and of
`drive.mjs`). To check the production build the way Cloudflare Pages answers (/resume,
/about/ and /penang/ as real pages, real 404s, `_headers` and `_redirects`), use
`pnpm preview:site` and pass `http://localhost:8788/`. Drive anything these two scripts don't
cover (hover, phone, cost vs `main`) with `.claude/skills/drive-headless/drive.mjs`.

Counting slides and reading the console **did not catch #58**. Use the bundled script, which
steps through the whole slider and fails on overlapping cards or moved cards:

```bash
pnpm dev:site &                                   # http://localhost:8080/, in the background
S=.claude/skills/slider-page-transitions/check-slider.mjs
node $S --save /tmp/slider-before.json            # on the last good state, before your change
# …make the change…
node $S --compare /tmp/slider-before.json --shots /tmp/slider-shots   # then LOOK at the shots
node $S --mobile                                  # 390×844, mobile tree
```

- **Take the baseline from a clean `main`**: if the checkout has uncommitted work, build a
  temporary `git worktree add --detach <scratchpad>/base-main origin/main`, serve its `dist/` on
  another port and `--save` from that URL (recipe in `drive-headless`).
- Cards are matched to the baseline by **index + label** (media-only cards have no label, so
  label alone collided and reported false MOVED cards; fixed 2026-10-08).
- Exit code 1 on any overlap or moved card. A **moved** card is expected only for cards whose
  size you changed on purpose (and everything after them).
- Proven 2026-10-06: PASS on #57, FAIL (61 problems) on #58's broken layout.
- Desktop size defaults to 1505×880 (CC's real window). Headless needs no Chrome extension; a
  hidden real Chrome window freezes rAF/GSAP (`verify-motion`).
- Page Close behaviour: `node .claude/skills/slider-page-transitions/check-close.mjs [--mobile]
  [--shots dir]` drives real mouse/touch/key input (CDP `Input.dispatch*`, so hover and the
  `(hover: hover) and (pointer: fine)` gate are real) and asserts the hint and every way back.
  Update its assertions when the Close design changes.
- Also click through by hand or script: card → page (URL becomes `/<slug>/`, colour wash, hero
  loads) → logo → home (URL back to `/`, cards stagger back, scrolling works), then browser back
  and forward, and a reload on `/<slug>/`.
- The Vite dev server handles cache busting. Only a plain static server (e.g. a baseline copy
  served with `drive-headless/serve.py`) needs the no-store / hard-reload care. If CC reports a
  blank page or an error, check the server is still running first
  (`lsof -iTCP:8080 -sTCP:LISTEN`): a tab opened while it was down stays broken until reloaded.
