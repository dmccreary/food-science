# TODO — Zensical migration content gaps

Found while migrating this book to build with Zensical (2026-12-01). These
are pre-existing content gaps, not Zensical/MkDocs bugs and not introduced
by the migration — documented here rather than fabricated. This file is
auto-excluded from the build via `exclude_docs: **/TODO.md`.

## Missing story images (12 stories, ~168 broken image links)

Every page under `docs/stories/` references a `cover.png` and a full set of
`panel-01.png` through `panel-12.png` that were never generated — none of
these files exist on disk. This breaks:
- the `image:` frontmatter (social-preview card) on each story page,
- `stories/index.md`'s thumbnail grid (one `cover.png` link per story), and
- each story page's own body content (`![](./cover.png)` plus 12 panel
  images per story), which renders as a visibly broken image icon on the
  live page.

This is why `mkdocs build --strict` reports 168 warnings on this repo (all
traced to this one root cause) — a genuine pre-existing content gap, not a
Zensical/MkDocs bug and not introduced by this migration. Left undocumented
before now; not fabricated here. Affected stories:

- alice-catherine-evans
- clarence-birdseye
- future-farmers
- george-washington-carver
- harold-mcgee
- herve-this
- louis-pasteur
- maria-orosa
- nadia-berenstein
- sandor-katz
- sweetness-equation
- yuan-longping

Fix: generate/add each story's `cover.png` (1200×630, matching the cover
convention used elsewhere in this book) and its 12 `panel-NN.png` images.

## Missing MicroSims index screenshot

`docs/sims/index.md`'s `image:` frontmatter points at
`sims/index-screen-image.png`, which does not exist. Social preview card for
the MicroSims list page is broken until this file is added.

## No MicroSim pages have `image:` frontmatter at all

None of the 30 individual `docs/sims/<sim-id>/index.md` pages declare an
`image:` field, so none of them have a social preview card yet (this is
true of every sim, not a regression from this migration — the book simply
never wired this up). Each sim page's listing thumbnail in
`docs/sims/index.md` (e.g. `./bacteria-cell-anatomy/bacteria-cell-anatomy.png`)
does exist and render on-page; only the `og:image`/`twitter:image` social
tags are missing. Consider adding `image:` frontmatter per sim pointing at
each sim's existing thumbnail PNG.
