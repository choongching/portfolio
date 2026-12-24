# To do

Tasks, decisions and next steps for designby.cc. Only what's current: the reasoning and history
live in `docs/devlog.md`. This repo is public, so nothing private goes here.

Last updated: 2026-12-24

## Now

- [ ] Review and merge the open studio PR (#124): bottom gap under the drawer in the two Live frames.
  Its devlog entry now belongs in `docs/devlog/2026-11.md`

## Next steps

**Case studies** (waiting on CC)
- [ ] Names and covers for the three papers, which are placeholders with a "Coming soon" stamp
- [ ] Decide what a paper opens: clicking one does nothing yet

**Search and AI answers**
- [ ] Bing Webmaster Tools: import from Search Console, submit the sitemap, remove the old Webflow URLs
- [ ] IndexNow on deploy
- [ ] Update the Dribbble bio and the profile links on LinkedIn, GitHub, Dribbble and Medium (CC)
- [ ] Ask ChatGPT about CC again and check that it uses designby.cc (was due early December)
- [ ] Check "Position for your name" in the visibility dashboard; the goal is #1
- [ ] Look into Search Console's "non-critical" video issues

**Site**
- [ ] Update the facts in the `write-cc-copy` skill: it still says thirteen years and quotes the old home card
- [ ] Turn off email obfuscation in Cloudflare: it rewrites the About page's mailto (CC)
- [ ] A smaller Trustana video for phones: they download the full 13 MB file today

## On hold

- `/resume`, its PDF and the README: CC will bring them up. `/resume` still has the November wording
  and an out-of-date preview image version and alt text.

## Decisions

- **Home card line (2026-12-20):** "I design how enterprise retailers work with AI agents that get
  raw product data enriched, checked and ready to go live." Other headlines follow it.
- **Copy levels (2026-12-20):** headlines say what CC designs and for whom; statements carry years and
  range; details carry tools. 12+ years, "Product Designer" as the title, no "codebase" in headlines.
- **Resume PDF (2026-12-20):** CC's own December file, used as is. Don't run `pnpm resume:pdf`: it
  would overwrite it with the November text.
- **Case studies card (2026-11-29):** the brown drawer is live; the blue folder is studio-only.
- **Run agent demo video (2026-12-24):** keep `public/media/run-agent-demo.mp4` and its poster, even
  though the site doesn't use them now.
- **Visibility dashboard (2026-11-25):** stays local, no desktop app.

## Open questions

- Preloader: it adds about 2.8 s on fast connections. Shorten it, or only on repeat visits?
