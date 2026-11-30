<p align="center">
  <a href="https://revealjs.com">
  <img src="https://hakim-static.s3.amazonaws.com/reveal-js/logo/v1/reveal-black-text-sticker.png" alt="reveal.js" width="500">
  </a>
  <br><br>
  <a href="https://github.com/hakimel/reveal.js/actions"><img src="https://github.com/hakimel/reveal.js/actions/workflows/test.yml/badge.svg"></a>
  <a href="https://slides.com/"><img src="https://static.slid.es/images/slides-github-banner-320x40.png?1" alt="Slides" width="160" height="20"></a>
</p>

reveal.js is an open source HTML presentation framework. It enables anyone with a web browser to create beautiful presentations for free. Check out the live demo at [revealjs.com](https://revealjs.com/).

The framework comes with a powerful feature set including [nested slides](https://revealjs.com/vertical-slides/), [Markdown support](https://revealjs.com/markdown/), [Auto-Animate](https://revealjs.com/auto-animate/), [PDF export](https://revealjs.com/pdf-export/), [speaker notes](https://revealjs.com/speaker-view/), [LaTeX typesetting](https://revealjs.com/math/), [syntax highlighted code](https://revealjs.com/code/) and an [extensive API](https://revealjs.com/api/).

---

Want to create reveal.js presentation in a graphical editor? Try <https://slides.com>. It's made by the same people behind reveal.js.

---

### Getting started

- 🚀 [Install reveal.js](https://revealjs.com/installation)
- 👀 [View the demo presentation](https://revealjs.com/demo)
- 📖 [Read the documentation](https://revealjs.com/markup/)
- 🖌 [Try the visual editor for reveal.js at Slides.com](https://slides.com/)
- 🎬 [Watch the reveal.js video course (paid)](https://revealjs.com/course)

---

<div align="center">
  MIT licensed | Copyright © 2011-2026 Hakim El Hattab, https://hakim.se
</div>


## Lecture 1 — Course overview and motivation

`ml_cfd_intro.html` is the editable introductory deck for Machine Learning in Fluid Mechanics. Open it directly in Firefox or serve this repository locally. Sections are arranged horizontally; move vertically through the slides within each section. Title-only slides are deliberately left blank for lecture development. The figures are copied from the lecture notebook's dark SVG exports. The final review slide contains 20 flashcards drawn from Lecture 1, with answers revealed on request and Again/Hard/Good controls.

The Quarto overview links the GitHub Pages deck at:

https://andreweiner.github.io/ml-cfd-slides/ml_cfd_intro.html

Publish the original HTML and its local assets together. This deck uses classic JavaScript files and local styles, fonts, and figures so it can also be opened directly in Firefox without a development server.

The introductory deck uses its own versioned Reveal.js runtime under `public/libs/reveal/6.0.2/`; other decks retain their existing runtime.

## Lecture 2 — Introduction to machine learning

`ml_intro.html` follows the lecture script with title-only canvases for live derivations and the lecture’s dark-theme sketches. Major sections run horizontally; slides within each section run vertically. It uses the same classic Reveal.js, local editor support, and Ink setup as Lecture 1, with separate annotation storage.

The final review slide contains 20 Lecture 2 flashcards with revealable answers and Again/Hard/Good controls.

GitHub Pages URL: https://andreweiner.github.io/ml-cfd-slides/ml_intro.html

Figures are copied from `ml-cfd-lecture/notebooks/media/` into `public/media/lecture_02/`; regenerate them with that course repository’s `notebooks/lecture_02_figures.py` before refreshing the copies.

### Mobile video recovery

Safari can report zero decoded frames while playback is advancing. The player now checks time progress, coalesces pending checks, and permits only one recovery reload per video element. A rejected recovery play request restores native controls. Autoplay and looping settings are preserved. Run `node test/mobile-media-recovery.mjs` to check recovery behavior. Rebuild the player after changing the helper (`npm run build:runtime && npm run build` for CFD; `npm run build` for ML). The ML Lecture 2 vendored player in `public/libs/reveal/6.0.2/reveal.js` must also be refreshed from `dist/reveal.js`.

Course videos use `preload="auto"` with lazy `data-src` sources. Reveal loads nearby slides (desktop view distance 3, mobile 2); distant sources remain unset. The `data-lazy-loaded` video marker also lets Reveal release child sources when a slide leaves that range. Browsers control actual buffering and may retain cached data.

## Lecture 4 — Surrogate models for discrete predictions

`bubble_path_classification.html` is one lecture following the revised rising-bubble
classification manuscript in `ml-cfd-lecture`. It uses the same 960 × 700 dark
Reveal.js layout, horizontal sections, vertical work slides, editor support and
Ink controls as the introductory decks. Title-only slides remain canvases for
live derivations; the manuscript explanations and equations are retained in
speaker notes. The deck contains 38 slides, including its title and one review
slide with 20 flashcards. Its annotation store is separate from other lectures.

Figures are exact copies of the manuscript exports in `public/media/lecture_04/`.
Both themes are retained; the dark slide theme uses the dark figures. The scaled
features and model/prediction notation match the manuscript. The local Taylor
bubble animation retains its TU Hamburg / DFG SPP 1740 source credit.
`source-manifest.json` records the manuscript and figure hashes; the digitized
CSV and its notes are also included. Original simulation data are not claimed.

Open `bubble_path_classification.html` directly in Firefox, or serve this folder
locally. All player, math, Ink, review and editor dependencies are local. The deployment URL is
https://andreweiner.github.io/ml-cfd-slides/bubble_path_classification.html.

## Lecture 6 — Analysis of coherent structures

`coherent_structures.html` follows the current lecture manuscript with editable
960 × 700 canvases, vertical topic stacks, and the manuscript's sketches,
measured cylinder-wake plots and animations. The paired media and source hashes
are in `public/media/lecture_06/`.

Open the deck directly in Firefox, or serve this folder locally. The GitHub Pages URL is https://andreweiner.github.io/ml-cfd-slides/coherent_structures.html.

## Reduced-order modeling

[Lecture slides](https://andreweiner.github.io/ml-cfd-slides/reduced_order_modeling.html)
