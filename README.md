# SUFIYAN® — THE 2026 ARCHIVE

A single-page personal digital documentary of Umaiz Sufiyan's 2026 — projects, archive, numbers, postmortems and the next chapter — laid out as a neo-brutalist archive.

**Live page:** https://sufiyan-sabeel.github.io/2026-recap/

## About this repo

- **`index.html`** — the whole site in one self-contained file: inline CSS and JavaScript, base64-embedded images, no build step, nothing to install.
- **Fonts** — Instrument Serif, JetBrains Mono and Space Grotesk load from Google Fonts; everything else works offline.
- **Hosting** — GitHub Pages, served from the `main` branch root. Push to `main` and the page rebuilds.

## Sections

| # | Section | What it holds |
| --- | --- | --- |
| 01 | Timeline | The year in seven editorial chapters |
| 02 | Projects | Implemented projects, separated from concepts and research |
| 03 | Archive | The things asked — a local, privacy-first conversation archive |
| 04 | Telemetry | 2026 by the numbers, computed from the loaded archive |
| 05 | Postmortems | What did not work, and the lessons |
| 06 | Next chapter | The 2027 manifesto |
| 07 | Creator | About Umaiz, with links to GitHub, Instagram and YouTube |

## Screenshots

| Hero | Timeline |
| --- | --- |
| ![Hero](screenshots/hero.jpg) | ![Timeline](screenshots/timeline.jpg) |

| Projects | Archive |
| --- | --- |
| ![Projects](screenshots/projects.jpg) | ![Archive](screenshots/archive.jpg) |

| Telemetry | Postmortems |
| --- | --- |
| ![Telemetry](screenshots/stats.jpg) | ![Postmortems](screenshots/failures.jpg) |

| Creator | Mobile |
| --- | --- |
| ![Creator](screenshots/creator.jpg) | ![Mobile](screenshots/mobile.jpg) |

Captured at 1280×820 (mobile at 430×900) from `index.html`.

## Archive data

Section 03 reads a ChatGPT export (`conversations.json`). Pick or drop the file in the page and it is parsed in the browser and stored in IndexedDB — nothing is uploaded. The section is empty until a file is loaded.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Quality checks

A GitHub Actions workflow runs a Lighthouse audit on every push to `main`, on pull requests, on manual dispatch, and weekly.

- **Workflow:** `.github/workflows/lighthouse.yml`
- **Config:** `lighthouserc.json` — Lighthouse CI serves the repo folder itself, so the audit always measures the committed `index.html`, not the last deployed Pages build.
- **Runs:** 3 desktop passes per run; reports are uploaded as the `lighthouse-report` artifact and kept for 30 days.

Assertions that fail the job:

| Check | Threshold |
| --- | --- |
| Accessibility | score ≥ 95 |
| SEO | score ≥ 90 |
| `image-alt`, `label`, `link-name`, `button-name`, `select-name`, `html-has-lang`, `meta-viewport`, `aria-allowed-role`, `aria-valid-attr-value` | must pass |
| Performance | score ≥ 85 (warning only) |
| Best practices | score ≥ 90 (warning only) |
| `color-contrast`, `heading-order` | warning only — see [Known issue](#known-issue-contrast) |

### Known issue: contrast

The accent red `#E53935` is used as both a fill under light text (3.66:1) and as text on the light paper (3.9:1) — below the WCAG AA 4.5:1 threshold in both directions, so `color-contrast` is a warning rather than a failing assertion. Fixing it means darkening the red for fills and lightening it for text on dark, which changes the palette; it is left as a design decision.

Run it locally:

```bash
npm install --global @lhci/cli@0.14.x
lhci autorun --config=./lighthouserc.json
```

## Changelog

Release notes live in [CHANGELOG.md](CHANGELOG.md).

## License

Code and page source are under the [MIT License](LICENSE). The personal content — text, images, and the SUFIYAN® name — stays the author's own and is not granted for reuse by MIT.

## Author

Umaiz Sufiyan — [@sufiyan-sabeel](https://github.com/sufiyan-sabeel)
