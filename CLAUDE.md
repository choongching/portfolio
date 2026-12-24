# designby.cc: standing rules

@todo.md

## Where things are

The site is plain HTML, CSS and JavaScript with GSAP, built by Vite. Merging to `main` deploys it.

| Path | What it is |
|---|---|
| `designbycc-landing/` | **The live site** (cards, pages, opening, preloader). Start with its `README.md`. Files starting with `_` are CC's local experiments: not in git, never shipped |
| `public/` | Copied to the site root as is: media, fonts, `/resume`, `robots.txt`, `llms.txt` |
| `docs/devlog.md` | What changed and why, this month. Older months are in `docs/devlog/`: search them, don't read them whole |
| `docs/asset-guidelines.md` | Type, colour, image and video rules |
| `docs/og/`, `docs/preloader/`, `docs/studio/`, `docs/visibility/`, `docs/resume/` | Local tools, one folder each. Each has a skill (`og-thumbnail`, `preloader`, `motion-studio`, `visibility`, `resume-pdf`) |
| `research/` | Dated studies and handoffs. `research/README.md` says which ones shipped |
| `.claude/skills/` | Step-by-step procedures. Load the matching one before starting |
| `vite.site.config.ts` | Build, page addresses and the dev-only save endpoints |

`pnpm dev` runs the site at http://localhost:8080/. `pnpm preview:site` serves the production build
at :8788. The other commands are in `README.md`.

## Copy

- No em dashes in any copy. Use a colon or rephrase.
- Do not invent copy, features or numbers. If something doesn't match what you were told, stop and ask CC.

## Process

- One change = one branch = one PR = one devlog entry (`docs/devlog.md`, newest first).
- Don't stack PRs: merging the base deletes its branch and closes the PR that depends on it.
- Keep `todo.md` current: update it in the same turn whenever a task is added, started, finished or
  dropped, a decision is made, or the next steps change. Remove finished items (the devlog keeps the
  history) and refresh its "Last updated" date. The repo is public: nothing private goes in it.
- Handoff notes from Cowork live in `research/` with a dated filename (`YYYY-MM-DD-<slug>.md`).
  Add a line to `research/README.md` for each new file.

## Media

- Adapt the box to the video, never the video to the box.
- Trustana hero video: 2560x1604, 60fps, no audio. The lossless master lives in
  `~/Downloads/Screen Charm Footages/montage/`; never commit it. Re-encode from the master only,
  never from the web files. Procedure: the `rebuild-hero-video` skill.

## Landing study (`designbycc-landing/`)

- Before touching slider cards or card-to-page transitions, load the `slider-page-transitions`
  skill. Every card exists twice (desktop + mobile tree); nothing may sit between slides.
- Verify layout changes with `.claude/skills/slider-page-transitions/check-slider.mjs`, not by
  counting elements.
