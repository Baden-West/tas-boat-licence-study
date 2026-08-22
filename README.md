# Tassie Boat Licence Study Kit

A single-page study reference for the **Tasmanian Motor Boat Licence**, condensed from the
[MAST *Tasmanian Safe Boating Handbook*](https://www.mast.tas.gov.au/) (June 2024 edition, 72 pp).

Open `index.html` in any browser — it works offline and needs no build step.
Once GitHub Pages is enabled the hosted copy lives at `https://<owner>.github.io/<repo>/`.

## What's in it

- **23 collapsible sections** covering the whole handbook, weighted toward the licence test
- **Live search** across every section, with match highlighting
- **All seven Boating Knowledge Tests** reproduced verbatim, with MAST's official answer key,
  as self-marking quizzes — each answer explains the reasoning and flags the common traps
- **70 flashcards** for the facts that slip: distances, thresholds, cardinal light characters,
  life jacket levels, the give-way pecking order
- **Hand-drawn SVG diagrams** for the visual material: the four give-way situations, all
  lateral / cardinal / isolated danger / safe water / special marks, lead marks in transit,
  and the sidelight arrangement
- Light and dark themes, a print stylesheet, and quiz answers stored locally in the browser

## Repository layout

    index.html                    the whole thing, self-contained (~173 KB)
    README.md
    .nojekyll                     stops GitHub running Jekyll over the repo
    .github/workflows/deploy.yml  publishes to GitHub Pages on every push to main

To turn the site on: **Settings -> Pages -> Source: GitHub Actions**. The workflow handles
every deploy after that.

## A note on accuracy

Every number, table cell and quiz answer was cross-checked against the source PDF. Even so,
**this is a study aid, not the legislation.** MAST notes that the handbook's contents are
subject to change without notice, and a few long schedules — the full list of named
smooth-water areas and the complete list of designated 5-knot zones — are summarised here
rather than reproduced in full.

Check [mast.tas.gov.au](https://www.mast.tas.gov.au/) for the current handbook before
relying on anything in this document.

## Licence

The underlying content is MAST's. This repository holds a personal study reformatting of it.
