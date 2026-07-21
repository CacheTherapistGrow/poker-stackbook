# Security policy

## Supported versions
Only the latest release of Stackbook receives security fixes. The app checks for updates once a day (you can turn this off in Settings).

## Reporting a vulnerability
Please **do not** open a public issue. Report privately through
[GitHub Security Advisories](https://github.com/CacheTherapistGrow/poker-stackbook/security/advisories/new).
Include the version, OS, steps to reproduce and, if possible, a sample file that triggers the problem (with screen names replaced).
We aim to reply within 72 hours and to ship a fix for confirmed issues within 14 days.

## Scope
Stackbook holds your poker results and opens text and XML files written by other programs. These areas matter most:
- Crafted hand-history files that crash a parser or make it write outside Stackbook's data folder.
- Anything that lets another program or a web page read or change the local database.
- The updater: anything that could install an unsigned or tampered build.
- The CSV export: cell values that a spreadsheet could run as formulas.

## What Stackbook does not do
It has no account system, sends no telemetry and uploads nothing. It does not read the poker client's window or memory, does not send input to it and keeps no data about other players beyond the hands you played with them. The only automatic network request is the update check.
