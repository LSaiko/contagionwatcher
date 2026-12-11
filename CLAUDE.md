# CLAUDE.md

Guidance for AI assistants working in this repository.

## Status
Work in progress. The repo is only a static showcase page plus docs. The live dashboard
described in the README is not in this repository and currently runs on the author's desktop.
Planned: move it to cloud hosting. Do not add deployment or infrastructure unless asked.

## Layout
- `index.html` - single self-contained static page (inline CSS, no JavaScript, no build step).
- `README.md` - project description, data source, roadmap.
- `Changelog.md` - change history (exact casing: `Changelog.md`).
- `overview_architecture.md` - current architecture, honestly described.
- `LICENSE` - MIT.

## Conventions
- Keep `index.html` dependency-free; preview by opening it in a browser.
- Do not claim features the page does not implement. The README describes the intended live
  dashboard; the page in this repo is a showcase of it.
- The "Open Live Dashboard" link targets `http://localhost/public`; leave it unless the owner
  provides a real hosted URL.
- Data source: CDC NNDSS, `https://data.cdc.gov/resource/x9gk-5huc.json`.
- Do not push to `main`; use a branch and a small PR.
