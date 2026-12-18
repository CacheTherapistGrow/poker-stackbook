# Changelog

All notable changes to Stackbook are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## 1.1.7 — 18 December 2026

A maintenance release.

### Fixes

- Stack chart redraws without lag after big pots
- Note list keeps scroll position on refresh

## 1.1.6 — 13 December 2026

A maintenance release.

### Fixes

- Stack chart redraws without lag after big pots
- Note list keeps scroll position on refresh

## 1.1.5 — 10 December 2026

A maintenance release.

### Fixes

- Stack chart redraws without lag after big pots
- Note list keeps scroll position on refresh

## 1.1.4 — 09 December 2026

A maintenance release.

### Fixes

- Stack chart redraws after a big pot without lag
- Note list keeps scroll position on refresh

## 1.1.3 — 07 December 2026

A maintenance release.

### Fixes

- Stack chart redraws instantly after a big pot
- Note list keeps scroll position on refresh

## 1.1.2 — 06 December 2026

A maintenance release.

### Fixes

- Stack chart redraws instantly after a street change
- Note search finds partial words

## 1.1.1 — 05 December 2026

A maintenance release.

### Fixes

- Stack chart keeps zoom level when a new street lands
- Note export renders correctly on Windows 10

## [1.1.0] - 2026-12-02

### Added
- Week and month rollups under the winnings graph
- All-in EV line can be hidden for a clean profit view

### Fixed
- Import of hand histories split across monthly folders

**Windows 10/11, macOS, Linux. MIT license.**


## [1.0.0] - 2026-11-27

### Added
- Results page: net won, bb/100 with a 95% confidence interval, hands and hours, and a winnings graph with net won, all-in EV, showdown and non-showdown lines that can be switched on and off.
- Week, month, year and all-time ranges, with stake and date filters in the top bar.
- Sessions page: sessions grouped by month with a month strip, result, hands and duration per session.
- Positions page: bb/100 by position and by stake.
- Hands page: the biggest pots won and lost, with four-colour cards and all-in equity.
- Import page: folders found for supported rooms, drag-and-drop files, a progress counter; hands already in the book are skipped.
- Hand-history import for No-Limit Hold'em cash games (6-max, full ring, heads-up) from PokerStars, 888poker, Winamax, iPoker and WPN files, plus sessions typed in by hand.
- Settings: currency, rakeback, CSV export.
- One local SQLite database; no account, no cloud, no telemetry.
- Windows installer and portable zip, macOS universal DMG, Linux AppImage and .deb.

[Unreleased]: https://github.com/CacheTherapistGrow/poker-stackbook/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/CacheTherapistGrow/poker-stackbook/releases/tag/v1.0.0
