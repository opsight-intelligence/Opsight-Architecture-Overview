# Changelog

All notable changes to this repository are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses semantic versioning.

## [Unreleased]

## [0.3.0] - 2026-12-15

### Changed
- Platform map brought up to date (51 nodes, 79 links): the corporate registry joins the entity graph,
  sanctions screening and consortium exchange as the bus's fourth platform layer; the analyst console is
  described as one console read through per-customer roles, with the nightly watchlist; the fraud,
  procurement and manufacturing lines and their buyer groups match what each line sells today; the
  manufacturing engine's nightly agent and the planned defence domain are shown. Subtitle dated
  15 December 2026.
- README describes the four platform layers and the console; the light and dark preview images are
  re-rendered from the updated map.

## [0.2.2] - 2026-12-14

### Changed
- README: the platform runs three domain engines, fraud, procurement and manufacturing;
  AI governance is the OpSentry product, not an engine. The open-source list now
  includes the Homebrew tap.
- Map subtitle names the three engines and OpSentry and is dated December 2026.

### Added
- `.gitignore` for local agent-loop working files and a `.claude/harness.json`.

## [0.2.1] - 2026-11-17

### Added
- `LICENSE`: the overview and the map are published for viewing only, all rights reserved.
- `.github/CODEOWNERS` naming the maintainer as owner of every path.

## [0.2.0] - 2026-11-02

### Added
- Clickable preview image of the platform map at the top of the README, in light and dark versions
  (`images/platform-map-light.png`, `images/platform-map-dark.png`) that follow the viewer's GitHub theme.

## [0.1.0] - 2026-11-02

### Added
- `architecture.html`: interactive public map of the platform (46 nodes, 68 links) covering platform components,
  domain engines, pipeline stages, contract concepts, product lines, customer segments, data sources and the
  open-source OpSentry repositories. It is a trimmed version of the internal graph and names no private
  repository, host, vendor or client. Served by GitHub Pages from `main`.
- README section linking the map and the open-source OpSentry repositories.
- `VERSION` and this changelog; the repository now follows Git Flow with a `develop` branch.
