# Changelog

All notable changes to this project are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [1.0.0] — 2026-12-31

First public release: the 2026 archive goes live on GitHub Pages at https://sufiyan-sabeel.github.io/2026-recap/.

### Added

- **`index.html`** — the whole site in one self-contained file: inline CSS and JavaScript, base64-embedded images, no build step and no dependencies to install.
- **Hero** — the 2026 title card with the year counter, a profile dossier (14 documented projects, 13 other experiments, 43 logged conversations, 9 lessons) and a live countdown to 2027 in IST.
- **01 Timeline** — the year in seven editorial chapters, from the KSEEb / 10th-standard year to the developer era, with per-chapter filters (CH 01–07).
- **02 Projects** — a filterable project archive: status filters (built, in dev, experiment, research, concept, archived), sort order, and a dossier per project with architecture notes and linked conversation logs.
- **03 Archive** — the things asked, as a searchable, tag-filterable conversation list with a reader pane and favourites.
- **Archive import** — drop a ChatGPT export (`conversations.json`) to parse it in the browser; the data is stored locally in IndexedDB and never uploaded. Favourites can be exported back out.
- **04 Telemetry** — 2026 by the numbers, computed from the loaded records: monthly conversation activity chart and a project status breakdown.
- **05 Postmortems** — what did not work, with the lesson logged for each.
- **06 Next chapter** — the 2027 manifesto.
- **07 Creator** — about Umaiz, with links to GitHub, Instagram and YouTube.
- **Navigation and accessibility** — sticky section nav, `/` to search, theme toggle, skip-to-content link, reduced-motion support.
- **Docs** — `README.md` with sections, screenshots and local-run steps; MIT `LICENSE`.

### Notes

- Fonts (Instrument Serif, JetBrains Mono, Space Grotesk) load from Google Fonts; everything else runs offline.
- Archive section 03 ships with 43 partial conversation records (Nov–Dec 2026) until a full ChatGPT export is imported.
