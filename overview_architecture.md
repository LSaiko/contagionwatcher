# Architecture overview

Status: work in progress. This describes what is actually in the repository, plus what the
README says about the live dashboard.

## What is in this repo
- `index.html` (about 32 KB): one static HTML page with inline CSS and no `<script>` tags.
  It is a marketing/showcase page: hero, a "sample of live data" section, feature cards, a
  data-sources strip, a comparison table against VirusWatcher and raw CDC data, and a list of
  proposed improvements.
- `README.md`, `LICENSE` (MIT).

There is no backend, build system, package manifest, tests or CI in the repository. The page
makes no API calls; the data shown in it is static markup.

## Hosting today
- The showcase page is served by GitHub Pages: https://lsaiko.github.io/contagionwatcher/
- The "Open Live Dashboard" button links to `http://localhost/public`, i.e. an app on the
  author's own machine. That app's code is not in this repository, so its internals cannot be
  documented here. It is reachable only while the author's desktop is running.

## Intended data flow (from the README, not verifiable from this repo)
1. Pull weekly notifiable-disease counts from the CDC NNDSS Socrata API
   (`https://data.cdc.gov/resource/x9gk-5huc.json`, updated each Friday by MMWR week).
2. Compute period totals (7 days, 30 days, 90 days, 1 year) and trend versus the prior
   equivalent period, per disease and per state.
3. Generate a daily plain-language situation summary with Claude (Anthropic).
4. Present a ranked disease list, state lookup, choropleth map and CSV export.

## Roadmap
Move the live dashboard to a cloud server so it runs without the author's desktop, and add
its source to this repository. No work on this has started.
