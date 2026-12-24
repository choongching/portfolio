# Dev log

What changed, why, and what was decided. Git holds the *titles*; this holds the reasoning: the
things that would otherwise have to be rediscovered. What's open now is in [`todo.md`](../todo.md).

Newest first, one entry per PR. When a month ends, move its entries to `docs/devlog/`:

| File | Covers |
|---|---|
| [`devlog/2026-11.md`](devlog/2026-11.md) | React removed, the opening, preloader, visibility dashboard, motion studio, Case studies drawer (#89 to #123) |
| [`devlog/2026-10.md`](devlog/2026-10.md) | The slider filled with CC's own cards, About and Penang pages, the move to designby.cc |
| [`devlog/2026-09-and-earlier.md`](devlog/2026-09-and-earlier.md) | The old React site and the first version of the slider (from #33) |

To find something across all of them: `grep -rn "<word>" docs/devlog.md docs/devlog/`.

---

## 2026-12-24 — (`docs/tidy-repo`) · Repo tidy-up: easier to read for Claude and other agents

**Why:** CC: "check and organise all the files, doc, folders, making sure that everything is easy for
you and other agents to read".

**What:**
- `CLAUDE.md` has a map of the repo.
- The devlog was one 174 KB file. It's now this month plus one archive per period in `docs/devlog/`.
  Every entry was moved as written.
- The devlog's "Where we are" block is retired: `todo.md` holds what's open and `CLAUDE.md` where things
  are. The last version is at the end of `docs/devlog/2026-11.md`.
- `research/README.md`: what each study is about and whether it shipped.
- `designbycc-landing/README.md`: what each file does.
- Corrected: comments calling the live site a "private interaction study", the fonts' location, the
  largest video's size, and `pnpm resume:pdf`, now marked "don't run".
- Removed the local `.agents/` folder (never in git), an older copy of the skills. `.claude/skills/` is
  the only set now.

**Left alone:** no tracked files deleted, and no site code changed, only comments. The unused
`run-agent-demo` video stays (CC). `/resume` and the README's
profile text are on hold (CC).

## 2026-12-24 — (`docs/todo-file`) · `todo.md`: tasks, decisions and next steps in one place

**Why:** CC asked for one file to track what's open. Open items were scattered across devlog
entries and research notes.

**What:** `todo.md` at the root, filled from the open items already on record, and imported by
`CLAUDE.md` (`@todo.md`) so every session starts with it. New rule in `CLAUDE.md`: update it as
things change. It holds only what's current; the reasoning stays here.

## 2026-12-20 — (`copy/portfolio-descriptions`) · Link preview, search description and keywords follow the new home card

**Why:** the home card changed (#125), but shared links, Google and the LinkedIn card still said
"Zero-to-one", "Lead" and "13 years".

**What:**
- Link preview image: "I design how enterprise retailers work with AI agents", the home card's line
  cut short. The homepage asks for `og-home.png?v=3`, so apps don't reuse the cached picture.
- Search and share description, JSON-LD: the same line, 12+ years, seven in B2B AI. "Zero-to-One
  Product Building" gives way to AI Agents, Agentic Workflows and Human-in-the-Loop Design.
- LinkedIn card keywords from the December resume. "AI Agents" leads, and the second keyword is the
  one the orange button covers at rest, so don't put an important one there.
- 404 title, and `llms.txt` rewritten from the December facts, without customer names.

**Left alone:** `/resume`, its PDF and the README (CC: "no need to touch the resume part"). `/resume`
shares the preview image, so its alt text and `?v=2` are out of date until that page is updated.

## 2026-12-20 — (`copy/resume-pdf-dec`) · The Dec resume is the downloadable PDF

**Why:** CC's newest resume (v1.6, 18 Dec) replaces the one built here in November.

**What:** `public/resume.pdf` is now CC's own file from the career folder (`current/senior`), used as
is. The download name doesn't change.

**Know before touching it:**
- **Don't run `pnpm resume:pdf`.** It rebuilds the PDF from `docs/resume/resume-pdf.html`, which is
  still the November text, and would overwrite this file. Retire or rewire it with `/resume`.
- `pnpm resume:check` reports 3 failures, shown to CC, who chose to use the file as is: role lines
  use a tab and a hyphen instead of `| ... –`, there's no PDF title, and the links aren't clickable.
  The rest passes (2 pages, selectable text, standard headers in order, embedded fonts).

## 2026-12-20 — (`copy/profile-refresh`) · Home card and About rewritten from CC's newest profile

**Why:** CC refined their profile (resume v1.6, LinkedIn, story brief) and wants the site written
fresh from it, not patched. The career folder is the source of truth.

**What:**
- Home card: "I'm CC Teo. I design how enterprise retailers work with AI agents that get raw product
  data enriched, checked and ready to go live." Hover keywords updated to match.
- About intro: 12+ years and the range (AI, retail, travel, streaming), then Trustana, then Commerce
  Agents. Trustana entry: both titles (Senior, then Lead) and DAM added.
- Availability: "full-time, part-time, or contract", on the status card and at the bottom of About
  only, not in the intro.
- `text-wrap: pretty` on About text, so no single word sits alone on a last line.

**Decided (CC):**
- Three levels of copy. **Headlines** say what CC designs and for whom. **Statements** (intros,
  summaries) carry years, range and "only designer when Graas acquired the company". **Details**
  (job entries, the resume) carry tools, the codebase, PIM and DAM, customer names.
- "Codebase" never leads: "right now it's not adding value".
- 12+ years everywhere, "Product Designer" as the title, "zero to one" once in body text.
- "Ready to go live", not "list": the agents do listing prep.

**Still to do:** `/resume`, meta descriptions and JSON-LD (still "13 years"), the link preview
headline, the LinkedIn card keywords, the 404 title, `llms.txt`, the README and the `write-cc-copy`
facts.
