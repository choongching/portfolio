---
name: case-studies-folder
description: The "Case studies" card on designby.cc, the brown file drawer (designbycc-landing/case-drawer.js, live since 2026-11-29, #120-#123), and its design tab in the motion studio (Drawer). Flat when shut and sitting on the slider's bottom line; a click slides it towards you, hover lifts a file, a click brings a file to the front with a "Coming soon" stamp. Use when CC wants to change the drawer's look, size or motion, name the case studies or give them covers, make a paper open a case study page, saves dials from the studio, wants Dribbble frames or covers, or when the drawer misbehaves (floating, cropped papers, papers behind the front, stuck hover, janky). Also the blue folder it replaced (case-folder.js, studio Folder tab only).
---

# Case studies drawer

The 3rd visible card on the home slider (after the intro and the Trustana video). Designed with
CC in the motion studio's **Drawer** tab (2026-11-27 to 29), live since #121 (2026-11-29). It
replaced the blue folder (#115, see the end). One module draws it on the site and in the studio:

| File | Role |
|---|---|
| `designbycc-landing/case-drawer.js` | **The card.** `DRAWER_DEFAULTS` (the site uses them as they are; the studio's Save rewrites them), `DRAWER_CSS`, `createDrawerCard(S, width, { touch })`, `CALM` (reduced motion), and the site mount on every `.js-a-drawer`. |
| `designbycc-landing/paper.js` | `paperTile()`: a WebGL fragment shader that paints one seamless paper tile (cached image URL) for the front. |
| `designbycc-landing/index.html` | The slide in both trees: `.c-slider-folder` (class names kept from the folder), box `--aspect-ratio: 114%` (= `ratio` 1.14), `.a-folder.js-a-drawer` inside. The desktop `--item-width` is set by `case-drawer.js` from `siteW`. |
| `designbycc-landing/styles.css` | `.a-folder` fills the box; `.c-slider-folder__box` takes clicks (`pointer-events: auto`) and is `overflow: visible` (a file rising to the front passes the box's top; the card clips itself). |
| `designbycc-landing/site.js` | Imports `case-drawer.js` **before** `main.js`, so `siteW` is on the slide before the slider measures it. |
| `docs/studio/drawer.js` | The studio's Drawer tab: looks, states, the dials (`sections`), static state frames, Dribbble covers. Imports the card from the site file. |
| `docs/studio/proto.js` | `createProtoTab()`: canvas, states, inspector, Save bar (`motion-studio` skill). `gallery(S)` rows of static frames; `compose` frames auto-laid out on `contentOf(el)`. |
| `docs/studio/write-defaults.mjs` | The panel's **Save** (⌘S): rewrites only the changed values inside `DRAWER_DEFAULTS` (in `case-drawer.js`) / `FOLDER_DEFAULTS`, in place. |
| `drawer-reach.json` (here) | `drive.mjs` steps for the studio: open, then check every tab hit-tests to its own file before and after lifting files 1 and 2 (card index `[1]`: 0, 1 = the two looks). |

`pnpm studio` → http://localhost:8080/__studio/ → **Drawer**.

## How CC hands over changes

CC tunes the dials and presses **Save** (⌘S) in the panel's bottom bar. That rewrites
`DRAWER_DEFAULTS` in `designbycc-landing/case-drawer.js`: **the live card**, so every Drawer save
ships as its own PR (as a Folder save always did). At the start of a turn, check `git status` /
`git diff` on that file: saved values are there, uncommitted. Log them in the devlog, branch, PR.
If CC says "take my changes" without saving, read their browser's localStorage `studio-drawer-1`
(Chrome, on localhost:8080) against `DRAWER_DEFAULTS` and write the difference in.

## How it works

- **Real 3D box** (`preserve-3d`): back, floor, two walls (sloped with a `clip-path`). One pose
  value `t` (0 shut, 1 open) drives the slide, the file spacing and the lens:
  `perspective = persp / t`, so a shut drawer is flat. `pose.slit` is the hover peek; `pose.fb` /
  `pose.ftip` the front's bounce; `pose.fwd` the chosen file's shadow.
- **Sits on the line** (`anchor`, `baseY` 0; CC: it looked "floating way above the rest"): the
  front's bottom edge stays on the slider's bottom line, shut or open. As the drawer comes towards
  you, `yAt(t)` lifts it by exactly what the perspective would push the bottom down:
  `y = -(bottom - vp) · z / P` (z = `slideZ·t` + the front's 0.5 px, P = `persp / t`). Opening
  grows it upward. `chooseGeometry()` uses `yAt(1)` too.
- **Size on the site:** `siteW` (736, the other cards are 589) sets the desktop slide's
  `--item-width`; phones keep the column width. Everything inside is in u = 1% of the card's width,
  so it scales. The mount rebuilds only when the box's width changes by 1 px or more.
- **Files** are SVG paths built by `roundedPath()`: ear tabs with a sloped side, round top corner
  (`earTop`), a hollow at the foot (`earFoot`). A lifted or chosen file shows its face: "Case study
  N", a picture placeholder and the **stamp**.
- **Hover a file:** `liftFor()` measures on-screen rects so a lifted file stops just under the next
  file's tab (`reach`); the back file lifts `lastLift`. Pointer events only on the SVG paths.
- **Click a file** (`choose()` / `putBack()`): it rises clear of the front's lip (past the card's
  top: `.dr-spill` lets go of the card's `overflow: hidden` while a file is out), then comes towards
  you and settles centred and larger (`chooseW`, `chooseY` 70.5, covering the front's title).
  **The drawer never moves.** Click elsewhere or Esc puts it back. A click on the chosen paper
  does nothing yet (next step: open the case study).
- **The stamp** (`.dr-stamp`, `stamp*` dials): "COMING SOON" (`stampText`), Geist Mono capitals,
  border plus an inset outline (the paper shows between the lines), tilted `stampAngle`, the site's
  orange `#f76d18`, inked unevenly by a fractal-noise SVG mask (`--stamp-ink`). It sits on the
  picture, so it shows when a paper is in front (a lifted paper's picture is behind the front).
- **Input:** mouse (`(hover: hover) and (pointer: fine)`): hover nudges the shut drawer and shows
  the "Browse case studies" bubble; click opens; hover lifts a file; click brings it out. Touch:
  tap opens, tap lifts, a second tap on the same file brings it out. Outside: a chosen file goes
  back first, the next click closes. Keyboard: `role="button"`, Enter/Space, Esc. A pointer that
  travelled more than 6 px (a slider drag) isn't a click. Scrolled out of sight, it shuts quietly.
- **Reduced motion:** `CALM`: everything 40× faster (at once), no knock, bounce, bob, swing or lean.
- **Paper texture** (`paper*` dials): six layers (blotches, fibre streaks, loose fibres, grain,
  specks, an emboss), periodic noise so it tiles. On the front as a `z-index: -1` layer:
  `multiply` on a light front, inverted `screen` on a dark one; on the cover tab as an SVG
  `<pattern>` offset by the tab's height.
- **Looks:** the site uses the **Index** look (`card`, set in the mount's `SITE`). The studio also
  has **Tab** (ink front); seven front layouts (`frontType`, Editorial on the site).

## The studio's Drawer tab

- Live frames: Index and Tab side by side (`compare`), Dribbble 4:3 boxes (`dribbble`); **⌘\\**
  hides both side panels for recording; Canvas, Preview: "Fit to 800 × 600".
- Below, static frames (Canvas, Card and page, **Every state below**): a row per look with every
  state (Closed, Open, Lifted 1 to 3, In front 1 to 3), then a **Cover** row of eight Dribbble cover
  ideas (Open; Open, close up; Lifted; In front; Closed and open; Open and in front; Three steps;
  Both looks). Covers are laid out like Figma's auto layout: `proto.js` measures what's drawn
  (`contentOf`: `.dr-front, .dr-scene svg`), scales the tallest item to `fill` (0.72) of the height
  and the row to at most `fillW` (0.84) of the width, items `gap` apart, centred; `dy` nudges.
  Tune a cover with those, never with hand-placed x and y. Layout measures only once the tab is on
  screen (`runLayouts()` in `build()` and `show()`).
- Design, **On the site**: Desktop size (`siteW`). Design, **Stamp**. Design, **Drawer**: "Keep
  the bottom on the line" (`anchor`; to compare with the old float, also set From bottom to 21).

## CC's decisions (in order; don't undo without asking)

- Shut means **fully shut**: nothing peeks. Hover nudges it out and the files' **ear tips peek
  evenly**, blank, no labels. A hover bubble "Browse case studies" grows at the pointer.
- Only the **hovered file lifts**; no constant floating; one highlight colour (`#eff5f5`), its tab
  black. Motion **fast and stiff** (open 0.4 s `power4.out`) with a **very subtle, very quick**
  knock at full open.
- Ears **low and wide**; files sit low when open. Fronts: only words already on the card ("Case
  studies", "Files 01-03"); no designby.cc on the cover tab; never invent front copy.
- **Click a file:** one smooth arc to the front, fast (out 0.22 s, front 0.38 s, back 0.32 s),
  covering the front's title. **Only the paper moves.** Every paper in front shows the same UI.
- The brown **Index** drawer went live (CC, 2026-11-28: "apply the brown folder version to the live
  site"), dark kraft `#8f7256` with the paper texture, Editorial front, "( 01 )" tabs left-aligned.
- It **sits on the slider's bottom line** shut and open; **25% larger** on desktop (`siteW` 736,
  CC's own dial); a rising paper is never cropped.
- A **"Coming soon" stamp** on every paper until the case studies exist.
- Dribbble cover: options on the canvas; Claude's pick was **Lifted**; CC hasn't chosen.

## Recipes

- **Name the case studies / covers:** the face is built in `createDrawerCard` (`.dr-face`: the
  title `Case study ${c}`, the picture box, the stamp). Take names from CC only (`write-cc-copy`);
  give each file its data (an array next to `DRAWER_DEFAULTS`). Covers go in `public/media/`, as the
  picture box's background or an `<img>` with `object-fit: cover`. Drop the stamp per file
  (`stamp: false`, or per-file data) once a case study exists.
- **A paper opens a case study page:** `slider-page-transitions` § "add a card that opens its own
  page" for the `.page-layer` and `PAGES`, then call the page transition from the click on the
  chosen paper (the `if (st.chosen)` branch of the card's click handler; on touch that's the third
  tap). Keep `preventDefault` on intercepted clicks.
- **Move or hide the card:** `slider-page-transitions` (both trees, same place).
- **Change a default by hand:** edit `DRAWER_DEFAULTS`, bump `MIGRATE` in `docs/studio/drawer.js`
  and add the key to its list, run the audit below.

## Checks

- Headless (`drive-headless`) on `?opening=0`, real input. Wheel until the card's centre is left of
  900 px, then measure in the same run (positions change as the slider eases). Read tab centres
  with an `eval` on `.dr-div[data-c="N"] .dr-tabtext`, or `move` / `tap` that selector directly;
  re-measure after every lift (a lifted file moves its tab, and a stale point hits the file in
  front). Assert `aria-expanded`, `.dr-div.on`, `.dr-div.chosen`.
- **On the line:** the front's bottom (`.dr-front` rect) equals the slides' bottoms
  (`.js-c-slider__item`), shut, hovered, open, lifted and in front; everything drawn
  (`.dr-front, .dr-scene svg`) stays inside the card box (except a file on its way out).
- **Not cropped:** shoot ~0.19 s after clicking a file (the top of its rise) and look; list the
  ancestors with `overflow` other than visible (only the slider container and slider may clip).
- iPhone: `--device iphone`; `window.scrollBy` the card to the middle in an `eval`, then `tap`.
- Reduced motion (`--reduced-motion`): fully open within 0.12 s of the click.
- `check-slider.mjs` desktop and `--mobile`, `check-close.mjs` both; after a size change, cards
  after the drawer move along (expected), never overlap. Build: no studio code ships
  (`grep -c "createProtoTab\|save-defaults" dist/assets/*.js` → 0). Then the live site after merge.

## Gotchas met

- **A `//` note mid-line in `DRAWER_DEFAULTS` swallows every value after it** (hit 5 times). Notes
  go on their own line. After any edit to the defaults run the audit (only `layerShadow`, derived
  per look, should print):
  `node -e "const s=require('fs').readFileSync('designbycc-landing/case-drawer.js','utf8');const D=eval('('+s.match(/export const DRAWER_DEFAULTS = (\{[\s\S]*?\n\});/)[1]+')');console.log([...new Set([...s.matchAll(/\bS\.(\w+)/g)].map(m=>m[1]))].filter(k=>!(k in D)))"`
- **The studio stores the whole settings object**, so a changed default never reaches a browser
  that saved before. `createDrawer` deletes a list of keys **once per `MIGRATE` version**. (A Save
  from the panel needs no bump.) In headless tests, set a migrated key by clicking its control.
- **Floating:** the old layout left `baseY` 21% below the front for the open drawer to drop into,
  so the shut drawer hung above the other cards. Fixed by `anchor` (above), not by a smaller gap.
- **A paper cropped mid-flight:** `.dr-spill` frees the card, but the slide's media box had
  `overflow: hidden`. Any new wrapper around the card must stay `overflow: visible`.
- **Stuck hover:** leaving the drawer while a file was out was ignored, so after putting it back and
  closing, the drawer came back hovered with its bubble. `pointerleave` now notes `hover: false`
  while a file is out, and a click outside clears hover.
- **A jump from a shut drawer straight to "in front"** measured the file's depth mid-open, so files
  2 and 3 landed behind the front. `change()` opens the drawer first (at once, or after `openDur`
  via `pendingChoose`), then `choose()`; any newer change kills `pendingChoose`.
- **`render()` skips the chosen file** (`chosenC`), so a fade it started earlier runs on: `choose()`
  kills tweens on its face, wash, label and path first. `render()` kills only the pose's
  `"t,slit"` (not `fwd`).
- `gsap.killTweensOf()` can miss a just-created staggered `fromTo` (the bubble): keep a handle and
  `.kill()` it. A hover lean still running at the click tilts the chosen paper: kill
  `"x,y,z,rotation,rotationX,yPercent"` in `choose()` and `putBack()`.
- Cover tab: its children are already `-H` above the front (don't offset again); the front's
  `box-shadow` doesn't follow it (give the tab its own `drop-shadow`). Never `overflow: hidden` on
  the front (`preserve-3d`, and the cover tab sits above it).
- 1 px lines drawn as a `repeating-linear-gradient` vanish when zoomed out: one element per line.
- Studio state jumps call `api.to(stateOf(id))`; every state names `chosen` (0 for none).
- Never verify by counting: shoot and LOOK. For motion, shoot at dpr 1 and time frames (60 fps).

# The blue folder (before 2026-11-29; studio Folder tab only)

`designbycc-landing/case-folder.js` (`FOLDER_DEFAULTS`, `createFolderCard`) was the live card from
#115 to #121; the site no longer loads it. The studio's **Folder** tab (`docs/studio/folder.js`)
still draws it; a Folder save writes `FOLDER_DEFAULTS` (harmless now, but say so). How it worked:
layers with their own `perspective()` aimed at one vanishing point (so a `backdrop-filter` glass
front could blur the papers), papers floating up and bobbing, the hovered one tipping and following
the mouse, a light wash on the others. CC moved away from it: "move away from the polished 3D
look". Still true for any card: the **#117 slider jump** (a focusable card scrolled the slider on
the first click; fixed engine-wide, `reveal()` only on `:focus-visible`). The full record:
`docs/devlog/2026-11.md` (`feat/case-study-folder`, `feat/case-study-card`).
