# Contributing to Stackbook

Thanks for helping make Stackbook, the free poker tracker, better. Hand-history parsers, bug reports with a sample hand, translations, docs and code are all welcome.

## Before you start
- Search [issues](https://github.com/CacheTherapistGrow/poker-stackbook/issues) and [Discussions](https://github.com/CacheTherapistGrow/poker-stackbook/discussions) first.
- For anything bigger than a small fix, open an issue so we can agree on the approach before you write code.

## What Stackbook will not become
These are not up for discussion, so please do not spend time on them:
- No HUD, no overlay on the table, no advice during a hand.
- No reading of the poker client's window or memory, no clicks or key presses sent to the client, no bots.
- No shared or downloaded databases and no datamining: every figure comes from hands the user played.
- No account, no cloud sync, no telemetry.
- No claim that Stackbook is hidden from, approved by or safe on any poker room.

## Reporting a bug
Use the **Bug report** template. The most useful things to include:
- Stackbook version and OS.
- The room, the game and the client language of the files.
- The figure that looks wrong (net won, bb/100, all-in EV, a session) and the figure you expected, with how you worked it out.
- A sample hand only with every screen name replaced. Do not attach whole hand-history folders.

## Development setup
```bash
git clone https://github.com/CacheTherapistGrow/poker-stackbook
cd stackbook
# app source lives in /app (Tauri 2 + Rust + TypeScript)
npm install
npm run tauri dev
```

## What a good pull request looks like
- One topic per PR, with a short description and a linked issue.
- **Parsers**: add fixture files with invented screen names to `tests/fixtures/` and a test for every figure the parser feeds (stakes, positions, pot, rake, all-in equity). Add the room to the room list with its rule on trackers, a source link and the date you checked it. Only rooms that allow trackers get a parser.
- **Figures**: if you change how a number is computed, update the formula in the README section "How each figure is computed" in the same PR.
- **UI** changes follow `design notes`: ledger look, SF Mono for every figure, one flat gold accent `#f2c14e`, 1px hairlines, flat fills only, no emoji. Re-render the screenshots with `re-render the screenshots`
- No new network requests without discussion. The only automatic request is the update check.
- Update `CHANGELOG.md` under **Unreleased**.

## Translations
UI strings are in `app/src/i18n/<lang>.json`. Copy `en.json`, translate it and open a PR. Keep poker terms players use in English (bb/100, all-in EV, VPIP, PFR, rakeback).

## Code of conduct
Be kind, assume good intent, keep discussions about the work. Harassment of any kind is not tolerated.

By contributing you agree that your contribution is licensed under the MIT License.
