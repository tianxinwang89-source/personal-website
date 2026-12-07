# William Wang — Personal Website

A playable portfolio: a side-view pixel dorm room in Sproul Hall, UCLA, at dawn.
You wake William up, walk around the room with a small wolf companion, and each
piece of furniture opens a chapter of his story — Kaggle silver medals, the BAS
case-competition win, ESGreLab and River City Bank work, the Varney lab, road
cycling, and the Chongqing Wolves.

Inspired by the playable-portfolio idea behind danielxing.dev, but built as its
own thing: side view instead of top-down, dawn instead of night, a wolf instead
of a cat, and a "Quick view" plain resume for recruiters.

## Structure

- `index.html` — the built, self-contained site (exported from the Muse space
  `personal-website`, which is the source of truth and is optimized daily).
- This repo is a work in progress: the site is improved a little every day,
  and the export here is re-synced with each improvement.

## Run it

Open `index.html` in a browser, or serve the folder (`python3 -m http.server`).

## Deploy

Push to GitHub and enable GitHub Pages (branch: main, folder: root) — the site
is a single static file, so Pages serves it as-is.
