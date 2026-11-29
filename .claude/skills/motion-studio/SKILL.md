---
name: motion-studio
description: CC's motion studio (pnpm studio, localhost:8080/__studio/): a design canvas with the real site in a desktop and a phone frame, to watch and tweak the home intro (logo flies home, menu, cards come in, intro lines) and the look (the intro card's text size, line spacing, padding and width, and its round arrow; header logo size; card corners, colours, border, shadow and spacing; page colour), plus a Page tab (every object on the phone page), a Drawer tab (the live Case studies drawer: its dials save straight into the site card) and a Folder tab (the old blue folder, studio only). Use when CC wants to change the intro's timing or easing, the card style, or to extend or fix the studio.
---

# Motion studio

`pnpm studio` starts the dev server and opens http://localhost:8080/__studio/ (if `pnpm dev:site`
is already running, just open that address). Decisions and options looked at:
`research/2026-11-26-motion-studio-spike.md`.

## Files

| File | Role |
|---|---|
| `designbycc-landing/site-design.js` | **The settings** (`SITE_DESIGN`): `logo`, `menu`, `cards`, `cardsPhone`, `lines`, `intro`, `look`. Save rewrites it. Desktop sizes are at the design canvas (cards scale to the window); `…Phone` keys are real pixels. |
| `designbycc-landing/site-look.js` | `lookVars()` / `lookCss()`: the look as CSS variables. Shared by the studio, the save and `main.js`. |
| `designbycc-landing/site-design.css` | Generated from the look by Save, loaded after `styles.css`. Don't edit by hand. |
| `docs/studio/index.html`, `studio.js` | The studio. |
| `docs/studio/page.js`, `tweaks.mjs` | The Page tab and its per-object tweaks. |
| `docs/studio/drawer.js`, `proto.js` | The Drawer tab (the card itself is `designbycc-landing/case-drawer.js`, its paper shader `designbycc-landing/paper.js`) and the shared canvas/states/inspector shell both card tabs use (`case-studies-folder` skill). |
| `docs/studio/folder.js` | The Folder tab: the old blue folder (`designbycc-landing/case-folder.js`), no longer on the site. |
| `docs/studio/write-defaults.mjs` | The Drawer and Folder panels' Save: the changed values into `DRAWER_DEFAULTS` (`case-drawer.js`: **the live card**, so its own PR) / `FOLDER_DEFAULTS`, in place. |
| `docs/studio/write-site-design.mjs` | Save: checks the shape, writes the two files and the page colour on `index.html`'s `<body>`. |
| `vite.site.config.ts` → `motionStudio()` | The dev-only route: `/__studio/`, `/__studio/design`, `/__studio/save`, `/__studio/save-defaults`. |

## Tabs

- **Style** (default; layers with `look: true`) and **Motion** (the sequence), like Canva's Design
  and Animate. Style loads the frames without the opening and hides the timeline. A canvas click
  picks from `PICKS[ui.mode]`; in Style a click on any card opens **Cards** (a double-click on the
  intro card opens its text). **H** hides the selection outlines. CC found the first layout, with
  one mixed list and a long floating toolbar, hard to use ("where are they?"): keep it simple.
- **Page:** the phone page laid flat, Figma-lite (below).
- **Drawer:** the live Case studies drawer on its own canvas: two looks (Index, the one on the site; Tab) in Dribbble 4:3 frames, every state and eight cover ideas below. The `case-studies-folder` skill.
- **Folder:** the old blue folder (same skill), kept for reference.
  Tabs with their own canvas (`page`, `folder`, `drawer`) hide the frames, the timeline and Save.
  **⌘\\** (or "Hide panels") hides both side panels, for screen recording.

## Page tab (phones)

`docs/studio/page.js`, its own canvas. The phone page loads with `?studio&still&flat`: after the
intro, `main.js` calls `ResponsiveSliderEngine.flatten()` (no scroll scaling, real-phone padding)
and sets `window.__studio.flat`; the studio then sizes the iframe to the page's full height.

- The layer tree is built from the DOM: the header (logo, menu button), each visible
  `.c-slider-responsive__item`, and the objects inside it (text blocks, img, video, svg/canvas,
  `.c-intro__go`, `.a-clock`).
- Each object's tweak selector is the card's own classes plus the object's most specific class (a
  BEM `__` class first). The inspector shows how many elements it matches.
- Tweaks live in `draft.tweaks` (`{ selector: { prop: value } }`, kind "live"), are injected into
  the frames as `<style id="studio-tweaks">`, and Save writes `site-tweaks.json` and
  `site-tweaks.css` (`@media (max-width: 730px)`).
- Allowed properties are `PROPS` in `tweaks.mjs`; add one there and give it an inspector row.
- A tweak on the intro text overrides the Style tab's "Intro card text" values on phones. Prefer the
  Style values for anything that has one.

## The Folder and Drawer inspector (`proto.js`)

A SaaS-style inspector (CC, 2026-11-28: "clean up, tidy up, using SaaS UI and UX patterns", then
"standard B2B SaaS dev tools patterns" for the actions). Styles are scoped under `.pi`, so the
Style and Page tabs keep their own look.

- **Top, sticky:** Search controls (matches row labels and section titles across every tab; Esc
  clears) and **Design / Motion / Canvas** tabs. Play is in the studio's top bar (Space); speed and
  "Fit to 800 × 600" (recording size) sit under Canvas, **Preview** (CC: "not the main thing").
- **Sections** collapse; open state is remembered (`<storeKey>:ui`); the first section of each tab
  starts open. A blue count shows how many of its values differ from the defaults, and Reset shows
  only then.
- **Rows:** label left (a dot marks a changed value; double-click a slider's label for its
  default). Helpers in a tab's `sections(ctx)`: `sec({ title, tab, id }, keys, ...rows)`, `num`,
  `color`, `ease`, `toggle` (a switch), `choice(k, label, opts, pick?)` (a segmented control for up
  to 4 options, a menu for more), `swatches(items, apply, isOn, label)` (small round presets; a
  three-colour set shows as stripes), `sub(title)` (a small heading in a long section), `redraw()`
  (rebuild the panel, for sections that depend on a value, like the chosen look's colours).
- **Bottom, pinned: the Save bar.** "N unsaved" (hover: which keys) with **Discard** and **Save
  ⌘S**, shown only when something changed; otherwise "All changes saved". Save posts the changed
  keys (not `speed`) to `/__studio/save-defaults`; `write-defaults.mjs` replaces each `key: value`
  once inside the `*_DEFAULTS` literal (outside comments), refuses a different type, and the page
  reloads. The studio's own ⌘S (site design) is off in these tabs. Pass `saveTab: "drawer"` or
  `"folder"` to `createProtoTab`.
- **Static frames below the live ones** (`gallery(S)` → rows `{ title, frames }`): each frame is a
  card held in `state` (`pointer-events: none`), or with `compose: [{ w, over, state }]` several
  cards in one box, laid out like Figma's auto layout on what `contentOf(el)` returns (options
  `fill`, `fillW`, `gap`, `dy`, `place`). The Drawer uses it for every state and the Dribbble
  cover ideas (`case-studies-folder` skill). Fit still frames only the live row.

## The Style tab's Cards panel (design-tool rows)

CC, 2026-11-29: "make them clearer … keep copy labels simple … SaaS UX UI patterns". The Cards
layer reads like a design tool's inspector: **Shape & spacing** (Corners, Gap), **Fill** (Light
card, Dark card "Also text"), **Outline** (colour and width on one row), **Shadow** (preset tiles
that show their shadow; the fine controls fold under **Adjust**, which opens by itself when no
preset matches). Row types in `LAYERS` beyond `num` / `color` / `ease` / `bezier`:

- `pair`: `{ type: "pair", label, a, b }`, two compact `field()`s on one row; a field is
  `{ k, dev: "desktop" | "phone" }` (a device icon) or `{ k, pre: "X", title: "Across" }` (a letter
  with a tooltip), plus `min`, `max`, `step`, `unit`, and `scale` (100 shows 0–1 as a %). Drag the
  prefix to scrub; arrow keys step, Shift ×10.
- `stroke`: `{ type: "stroke", label, color: key, width: field }`, a swatch and a field.
- `color` takes `hint` (a small line under the label). A section takes `fold: "Adjust"` (its rows
  under a disclosure, after its `presets`).
- `keysOf(r)` lists the keys a row edits; section Reset, the changed counts and the bold labels
  use it, so a two-key row counts both. The other Style and Motion layers still use plain rows;
  give them the same treatment when CC asks (Intro card text has 15 rows in a flat list).

## How it reaches the site

- The frames load `/?studio` (plus `opening=0` / `preloader=0` when those are off).
- `main.js` reads the unsaved draft (localStorage `studio-draft`) and the playback speed
  (`studio-speed`) only when `import.meta.env.DEV` and `?studio`: never in the build.
  `opening.js` stretches its fail-safe the same way; `site-preloader.js` applies speed and page
  colour behind its localhost check (like `?tune`).
- Three kinds of change (`kindOf()` in `studio.js`): **live** (CSS variables set on the frames),
  **layout** (the intro card and the card spacing: shown live, then the frames reload without the
  opening, because desktop text has frozen line breaks and the slider engine measures cards and
  `GAP` at boot) and **motion** (a full replay).
- **No floating toolbar** (CC found it cluttered; it was removed): every control is in the panel.
- **Playback is manual.** Frames rest on the finished page (`?still`: no preloader or opening,
  GSAP at 1000× until `site:intro-done`, then normal). ▶ Play (Space) loads them playing; any
  edit while playing stops them; layout edits reload still; motion edits wait for Play.
- Card outline and shadow apply to boxed cards only (`BOX_CARDS`: text, card, project; not the
  clock or the spiral). The bare video card clips its corners on the inner, so shadows show. The outline is a `::after`
  overlay above the content (the video painted over an `outline`).
- The timeline measures `window.__studio.marks` in each frame: `reveal` (preloader gap opens),
  `intro` (loader out, intro starts), `landed` (logo home).

## Adding a control

1. Add the value to `site-design.js` with today's value, so nothing changes until CC moves it.
2. Use it in `main.js` via `D.<group>.<key>` (or in `lookVars()` for a CSS variable, then use the
   variable in `styles.css`).
3. Add a row to the layer in `LAYERS` (`studio.js`): `num` (min, max, step, unit), `ease`,
   `color` or `bezier`. If it's timed, add it to `bars()` so the timeline shows it.
4. Save's check compares against the saved file's keys, so a new key needs the file updated
   first (step 1).

## Rules

- Defaults equal what the site already does. A new token must be off by default (`none`, `0px`).
  Check the computed value on both trees before trusting the stylesheet: the phone intro's line
  spacing was 1.2, not the 32px its mobile rule says, because a later `.c-intro` rule won.
- Compare layout sizes against `main` with `offsetWidth` / `offsetHeight` and computed styles
  (stash, measure, pop). `check-slider --mobile --compare` jitters by a few px between runs: the
  phone slider scales cards by scroll position.
- After changing the site side: `pnpm build`, `check-slider.mjs` desktop and `--mobile` PASS, and
  a plain load (no `?studio`) shows the same radius and no shadow (`drive-headless`).
- The preloader and the opening keep their own editors (`preloader` skill); the studio links to
  them rather than duplicating their settings.
- CC's motion taste (`feedback_motion_taste` in memory): slower first, low bounce, no blur.
- `drive-headless` tip: only `nav` steps honour `after`; use `{ "wait": ms }` between other steps.
