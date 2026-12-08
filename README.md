# B2 English Practice Test

[![License: MIT](https://img.shields.io/badge/License-MIT-0e5e8a.svg)](LICENSE)
![CEFR](https://img.shields.io/badge/CEFR-B2-0e5e8a)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)

A free, offline-friendly, IELTS-style practice test at CEFR **B2** level.
Listening, Reading, Writing and Speaking — all in the browser, no account, no ads, no data leaving your device.

**[▶ Open the home page](./index.html)** · **[▶ Start the test](./practice.html)** · **[Report a bug](../../issues)** · **[Contribute](./CONTRIBUTING.md)**

---

## What is this?

An **unofficial** IELTS-style mock test written for upper-intermediate learners (around band 5.5–6.5).
It reproduces the format of the four IELTS Academic papers, but it is not connected with the IELTS owners and has not been calibrated against real test papers.

| Paper | Questions | Time | Auto-marked? |
|---|---|---|---|
| Listening | 40 | ~40 min | ✅ Yes |
| Reading | 40 | 60 min | ✅ Yes |
| Writing | 2 tasks | 60 min | ❌ Model answers + checklist |
| Speaking | Parts 1–3 | 11–14 min | ❌ Self-assessment |

## Why does it exist?

Most online practice tests sit behind a paywall, a login, or an app store.
This one is a **single HTML page per paper**. You can:

- open it from disk (double-click `practice.html`);
- put it on a USB stick and use it without internet;
- host it on GitHub Pages, Netlify, or any static host;
- fork it and adapt the questions for your own class.

The Listening paper is read aloud using the browser's built-in speech synthesis, so no audio files are shipped.

## Quick start

1. Download or clone the repository.
2. Open `index.html` in a modern browser (Chrome, Edge, or Safari recommended for the best voices).
3. Click **Start the test**.
4. Use headphones and a quiet room. The recording plays once — like the real exam.
5. Click **Check answers** at the bottom of Listening and Reading to see your score and the correct answers.
6. On the **Results** tab, choose your own band for Writing and Speaking to get an overall estimate.

Your answers are saved automatically in `localStorage`, so you can close the page and come back later.

## File structure

```
.
├── index.html          # Landing page: what the project is, why, how to use it
├── practice.html       # The test itself (self-contained)
├── assets/
│   └── css/
│       └── style.css   # Shared design tokens for the landing page
├── README.md
├── CONTRIBUTING.md
└── LICENSE
```

`practice.html` is intentionally self-contained (styles inline) so it can be opened as a single file. `index.html` links to `assets/css/style.css` so the design is easy to tweak.

## How scoring works

- Listening and Reading are converted to an approximate band using the published Academic conversion tables.
- Writing and Speaking need a human or a teacher to judge them, so the Results page asks for your own estimate.
- The overall band is the average of the four papers, rounded to the nearest half band.

> Band conversions are **approximate**. This is unofficial practice material.

## Contributing

Questions, fixes, new passages and accessibility improvements are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

[MIT](./LICENSE) © the contributors.

## Disclaimer

This is unofficial practice material. It is not affiliated with, endorsed by, or connected to the IELTS owners (British Council, IDP, Cambridge Assessment English).