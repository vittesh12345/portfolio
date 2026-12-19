# Vittesh Maganti: portfolio

A one-page static site: plain HTML, CSS and a few lines of vanilla JS. No build step and no
framework. Everything is in `index.html`; the project images are in `assets/img/`.

## What's on the page

In order: a hero with an illustrated orbit scene, four headline figures, **Selected work** (one
`<article class="case">` per project), **More builds** (filterable cards), **Research**,
**Experience** (a 2023 to 2026 timeline), **Leadership and service**, **About** (education, tools,
interests) and **Get in touch**.

## Edit it

- All the words are in `index.html`.
- **Add a big project:** copy an existing `<article class="case">`, give it a new `id`. Its right
  side is either a `<figure class="fig">` with a screenshot or a `<div class="panel fig">` of key
  numbers. Cases alternate sides on their own.
- **Add a small build:** copy an `<article class="card">` inside `#list`. `data-t` holds its
  filter tags, separated by spaces: `ai`, `ml`, `web`, `hack`.
- **Timeline bars:** each `.track span` takes `--s` (start) and `--w` (width) as percentages of
  January 2023 to December 2026, so one month is about 2.08%. Add `class="now"` to a role that is
  still going.
- Colors and fonts are CSS custom properties at the top of the `<style>` block. They use
  `light-dark()`, so the page follows the visitor's light or dark setting.
- Contact is the Vanderbilt email in the last section (shown as text, with a Copy button) plus
  LinkedIn, GitHub and Devpost. There is no phone number on the page on purpose.

## Preview locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Publish

`.github/workflows/pages.yml` deploys the site to GitHub Pages on every push to `main`. Two
one-time steps:

1. This repo's default branch is currently `claude/personal-portfolio-site-j1wqmj`, and there is
   no `main`. Rename the default branch to `main` (**Settings → General → Default branch**), or
   change `branches: [main]` in the workflow to the branch you deploy from.
2. In **Settings → Pages → Build and deployment → Source**, pick **GitHub Actions**.

The site will then be at `https://vittesh12345.github.io/portfolio/`.

## Where the images come from

| File | Source |
|---|---|
| `chip-die-tilt.webp` | ORBIT-AI 3D render, `vittesh12345/chip` (`site/chip-story/img/`) |
| `vantage-console.webp` | Vantage mission console, `vittesh12345/vantage-defense` (`assets/`) |
| `odrb-fog.webp` | ODRB figure; street photo CC0 from Wikimedia Commons |
| `tempo-practice.webp` | Screenshot of Tempo in demo mode |
