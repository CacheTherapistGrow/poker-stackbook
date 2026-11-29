<div align="center">

<a href="https://github.com/CacheTherapistGrow/poker-stackbook/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Stackbook free poker tracker: winnings graph with all-in EV, bb/100 and hands played">
</a>

<h1>Stackbook — Free Poker Tracker for Windows, macOS &amp; Linux</h1>

<p>
Stackbook is a free, open-source poker tracker for Windows, macOS and Linux that turns your hand histories into a winnings graph, bb/100 by position and session reports.<br>
It keeps the books after you play: <b>net won</b>, <b>bb/100 with its confidence interval</b>, an <b>all-in EV graph</b>, and results by position, stake, session and month.<br>
No HUD, no account, no cloud. One database file on your own computer.
</p>

<p>
<a href="https://github.com/CacheTherapistGrow/poker-stackbook/releases/latest"><img src="https://img.shields.io/github/v/release/CacheTherapistGrow/poker-stackbook?style=flat-square&labelColor=13120f&color=f2c14e&label=release" alt="Latest release of Stackbook"></a>
<a href="https://github.com/CacheTherapistGrow/poker-stackbook/releases"><img src="https://img.shields.io/github/downloads/CacheTherapistGrow/poker-stackbook/total?style=flat-square&labelColor=13120f&color=332f26&label=downloads" alt="Stackbook total downloads"></a>
<a href="https://github.com/CacheTherapistGrow/poker-stackbook/stargazers"><img src="https://img.shields.io/github/stars/CacheTherapistGrow/poker-stackbook?style=flat-square&labelColor=13120f&color=332f26" alt="Stackbook GitHub stars"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-332f26?style=flat-square&labelColor=13120f" alt="MIT license"></a>
<img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-332f26?style=flat-square&labelColor=13120f" alt="Windows, macOS and Linux">
<a href="https://github.com/DISCORD_INVITE"><img src="https://img.shields.io/badge/chat-Discord-332f26?style=flat-square&labelColor=13120f" alt="Stackbook community chat"></a>
</p>

<p>
<a href="https://github.com/CacheTherapistGrow/poker-stackbook/releases/latest/download/poker-stackbook.zip"><img src="https://img.shields.io/badge/Download-Windows-f2c14e?style=for-the-badge&labelColor=13120f" alt="Download Stackbook poker tracker for Windows" height="38"></a>
<a href="https://github.com/CacheTherapistGrow/poker-stackbook/releases/latest/download/poker-stackbook.zip"><img src="https://img.shields.io/badge/Download-macOS-f2c14e?style=for-the-badge&labelColor=13120f" alt="Download Stackbook poker tracker for macOS" height="38"></a>
<a href="https://github.com/CacheTherapistGrow/poker-stackbook/releases/latest/download/poker-stackbook.zip"><img src="https://img.shields.io/badge/Download-Linux-f2c14e?style=for-the-badge&labelColor=13120f" alt="Download Stackbook poker tracker for Linux" height="38"></a>
</p>

<p>
<b>English</b> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="#what-is-tracked">The ledger</a> ·
<a href="#formulas">The formulas</a> ·
<a href="#import-formats">Import formats</a> ·
<a href="#download">Download</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/poker-winnings-graph-all-in-ev.gif" width="92%" alt="Poker winnings graph in Stackbook: the net won line is drawn hand by hand, then the all-in EV, showdown and non-showdown lines are switched on">

</div>

<a id="statement"></a>
## The statement

A ledger is only useful if you can check it. This is the demo book that every screenshot on this page shows, one line per figure. The rest of the page explains where each line comes from.

| Entry | Figure |
|---|---|
| Hands | 41,860 hands of NL50 6-max, in 96 sessions and 312 hours |
| Net won | +2,135 bb = **+$1,067.50** |
| Win rate | **5.10 bb/100**, 95% confidence interval −3.1 to +13.3 |
| All-in EV | 4.62 bb/100, so the year ran $100.50 above EV |
| Showdown / non-showdown | +6,200 bb / −4,065 bb |
| Best and worst seat | Button +28.4 bb/100, big blind −24.6 bb/100 |
| Per hour | $3.42 |

The numbers are a generated demo dataset (`design/demo_data.py`), not a real player's results.

<a id="at-a-glance"></a>
## At a glance

| | |
|---|---|
| **What it is** | A desktop poker tracker for No-Limit Hold'em cash games. It reads the hand-history files your poker client saves and keeps your results in a local database |
| **Price and license** | Free, open source under MIT. No account, no ads, no paid tier |
| **Platforms** | Windows 10 / 11 (x64), macOS 12+ (Apple Silicon and Intel), Linux x64 (AppImage and .deb) |
| **When it runs** | After you play. There is no HUD, no overlay and no advice during a hand |
| **Your data** | One SQLite file on your computer. Works offline, no cloud, no telemetry |
| **Main figures** | Net won · bb/100 with a 95% confidence interval · all-in EV · showdown and non-showdown winnings · results by position, stake, session and month · biggest pots |
| **Hand histories** | PokerStars, 888poker, Winamax, iPoker and WPN files, plus sessions typed in by hand. [Room rules differ](#import-formats) |
| **Alternative to** | PokerTracker 4, Hold'em Manager 3 or Poker Copilot when all you need is your results |
| **Version** | 1.0.0 |

## Contents

- [The statement](#statement)
- [What goes in the book](#what-is-tracked)
- [How each figure is computed](#formulas)
- [Six pages](#pages)
- [Import formats and room rules](#import-formats)
- [Download and install](#download)
- [Quick start](#quick-start)
- [Stackbook next to the paid trackers](#comparison)
- [What people use it for](#use-cases)
- [FAQ](#faq)
- [Roadmap](#roadmap)
- [Built with](#built-with)
- [Contributing](#contributing)
- [Responsible play](#responsible-play)
- [License and disclaimers](#license)

<a id="what-is-tracked"></a>
## What goes in the book

Every hand you import becomes one row. Everything else is a sum over rows.

| Entry | What it tells you | Unit | Page |
|---|---|---|---|
| Net won | Chips won minus chips put in, after rake | money and bb | Results, Sessions |
| Win rate | Big blinds won per 100 hands | bb/100 | Results, Positions |
| Confidence interval | How far the true win rate may be from the measured one | ± bb/100 | Results, Positions |
| All-in EV | What you would have won if every all-in had paid exactly its equity | bb and bb/100 | Results |
| Showdown winnings | Result of the hands you took to showdown | bb | Results |
| Non-showdown winnings | Result of the hands that ended with a fold, yours or theirs | bb | Results |
| Hands, sessions, time | How much you played | count, hours | Results, Sessions |
| Per hour | Net won for each hour at the tables | money per hour | Results |
| By position | Hands, VPIP / PFR and bb/100 for BTN, CO, HJ, LJ, SB and BB | bb/100 | Results, Positions |
| By stake | Hands, bb/100 with its interval, and money per stake | bb/100 | Positions |
| By month and by session | Net won for each month and each session | bb | Sessions |
| Biggest pots | Your cards, the board, their cards, your equity when the chips went in, the pot and the result | bb | Hands |
| Leak check | How often you fold the big blind to a steal, next to the same figure for your opponents | % | Results |
| Rake and rakeback | Rake you paid and what your rakeback deal returns | money | Settings |

<a id="formulas"></a>
## How each figure is computed

No black boxes. Each formula below is followed by the numbers from the screenshots, so you can redo the sum on paper.

### Net won and bb/100

```text
net won (bb)  =  Σ over hands of (chips won − chips put in) ÷ big blind of that hand
bb/100        =  net won in big blinds ÷ hands × 100
```

| | |
|---|---|
| Net won | +2,135 bb × $0.50 = **+$1,067.50** |
| bb/100 | 2,135 ÷ 41,860 × 100 = **5.10** |
| One session (Thu 26 Nov) | +184.0 bb ÷ 612 hands × 100 = +30.1 bb/100 |

Rake is already out of the pot, so net won is what actually reached your balance. Big blinds make stakes comparable: +5 bb/100 means the same thing at NL25 and NL100.

### All-in EV

```text
for every hand where the last chips went in before the river and the cards were shown:
    EV result  =  your equity × (pot − rake) − chips you put in
all-in EV      =  net won, with the real result of those hands replaced by their EV result
ran above EV   =  net won − all-in EV
```

Equity is exact: Stackbook deals out every possible run-out (44 rivers, 990 turn-and-river pairs, or 1,712,304 boards for a heads-up all-in before the flop) and counts how often you win.

The biggest pot in the demo book, A♥ K♥ against 8♠ 8♦ on 8♥ 5♥ 2♣ Q♥, all-in on the turn:

| Step | Sum | Result |
|---|---|---|
| Rivers left | 52 − 8 known cards | 44 |
| Rivers that beat the flush | the last 8, three 5s, three 2s, three queens | 10 |
| Equity | 34 ÷ 44 | **77.3%** |
| EV result | 34 ÷ 44 × (392.5 − 4.0) − 196.0 | +104.2 bb |
| Real result | 392.5 − 4.0 − 196.0 | +192.5 bb |
| Ran above EV on this hand | 192.5 − 104.2 | +88.3 bb |

Over the year: 2,135 − 1,934 = **+201 bb above EV**, or $100.50. The dashed line on the graph is the all-in EV line; when the gold line sits above it you have been lucky in all-ins, and when it sits below, unlucky. All-in EV only removes the luck of all-in run-outs. Coolers, card distribution and everything else are still in it.

### Showdown and non-showdown

```text
showdown winnings      =  Σ results of hands you took to showdown
non-showdown winnings  =  Σ results of every other hand
net won                =  showdown + non-showdown  =  6,200 + (−4,065)  =  2,135 bb
```

Every hand lands in exactly one of the two, so the two lines always add up to the net line. Blinds you fold and bets you give up on all go to the non-showdown line, which is why it points down for most players.

### Confidence interval

```text
SD per 100 hands  =  standard deviation of single-hand results in bb × √100
standard error    =  SD per 100 ÷ √(hands ÷ 100)
95% interval      =  bb/100 ± 1.96 × standard error
```

| | |
|---|---|
| SD per 100 hands | 8.52 bb per hand × 10 = 85.2 |
| Standard error | 85.2 ÷ √418.6 = 4.16 |
| 95% interval | 5.10 ± 8.2, so from **−3.1 to +13.3 bb/100** |

Read that last line slowly: after 41,860 hands the interval still includes zero. Stackbook prints the interval next to every win rate so that a good month is not mistaken for a skill edge. To narrow it to ±2 bb/100 at this standard deviation you need about 700,000 hands. The formula treats hands as independent and the average as normally distributed, which is a fair approximation for thousands of hands and a poor one for a few hundred.

<img src="assets/gifs/poker-winrate-week-month-year.gif" width="100%" alt="Poker winrate tracker: switching the results between week, month and year changes net won, bb/100, the confidence interval, the all-in EV and the winnings graph">

The same book over a week, a month and the year. A week of 2,645 hands shows 16.69 bb/100 with an interval of ±34.3; the year shows 5.10 ± 8.2.

### Per hour, VPIP, PFR, fold to steal

```text
hours played      =  Σ session lengths      a session ends after 30 minutes without a hand; four tables still count once
money per hour    =  net won ÷ hours played  =  1,067.50 ÷ 312  =  $3.42
VPIP              =  hands where you put chips in by choice before the flop ÷ hands dealt
PFR               =  hands where you raised before the flop ÷ hands dealt
BB fold to steal  =  times you folded the big blind to a steal ÷ times you faced one
```

A steal is a first raise from the cutoff, button or small blind after everyone else has folded. "Pool" on the leak check line is the same figure for every opponent in your own hand histories. In the demo book it reads 71% against a pool of 63%. Stackbook has no shared database and downloads nothing about other players.

### Rakeback

```text
rake paid  =  Σ over raked pots of (rake × your share of the pot)
rakeback   =  rake paid × your rakeback %  =  1,740.50 × 20%  =  $348.10
```

Rakeback is shown on its own line and is added to Net won only if you switch that on. Rooms count rake for rewards in different ways, so treat this as an estimate and check it against your cashier.

<a id="pages"></a>
## Six pages

| Page | The question it answers | What is on it |
|---|---|---|
| **Results** | Am I winning? | Five figures, the winnings graph with four lines, the six seats, the last sessions |
| **Sessions** | When did I win? | Twelve months as bars, then every session of the month you pick |
| **Positions** | Where does the money come from? | Six seats as bars, three stakes with their confidence intervals |
| **Hands** | Which pots decided it? | The five biggest pots with cards, equity when all-in, pot and result |
| **Import** | Where do the hands come from? | One counter, your hand-history folders, a drop zone |
| **Settings** | How should it be counted? | Currency, rakeback, CSV export, where the database lives |

<table>
<tr>
<td width="50%" valign="top"><img src="assets/screenshots/free-poker-tracker-winnings-graph.png" width="100%" alt="Free poker tracker results page: net won, bb/100 with confidence interval, all-in EV, winnings graph, bb/100 by position and recent sessions"><br><sub><b>Results.</b> Net won, bb/100, all-in EV, hands, time, the graph and the six seats.</sub></td>
<td width="50%" valign="top"><img src="assets/screenshots/poker-session-tracker-by-month.png" width="100%" alt="Poker session tracker: net won by month as bars and the nine sessions of November with hands, duration and result"><br><sub><b>Sessions.</b> The year by month, then the sessions of one month.</sub></td>
</tr>
<tr>
<td valign="top"><img src="assets/screenshots/bb-100-by-position-and-stake.png" width="100%" alt="bb/100 by position and by stake: button, cutoff, hijack, lojack, small blind and big blind win rates, and NL25, NL50 and NL100 with 95% confidence intervals"><br><sub><b>Positions.</b> bb/100 for each seat, and each stake with its interval.</sub></td>
<td valign="top"><img src="assets/screenshots/biggest-pots-all-in-equity.png" width="100%" alt="Biggest poker pots with hole cards, board, opponent cards, all-in equity, pot size and result in big blinds"><br><sub><b>Hands.</b> The biggest pots, with the equity you had when the chips went in.</sub></td>
</tr>
<tr>
<td valign="top"><img src="assets/screenshots/import-poker-hand-histories.png" width="100%" alt="Import poker hand histories: 45,648 of 57,490 hands imported from PokerStars and 888poker hand-history folders"><br><sub><b>Import.</b> One counter and the folders it reads.</sub></td>
<td valign="top"><img src="assets/screenshots/poker-tracker-settings-rakeback-csv-export.png" width="100%" alt="Poker tracker settings: currency, rakeback percentage, CSV export of sessions, hands and months, and the local database file"><br><sub><b>Settings.</b> Currency, rakeback, CSV export, your data.</sub></td>
</tr>
</table>

Other things worth knowing:

- **Filters.** Room, stake and dates sit in the top bar and apply to every page. Week, Month, Year and All switch the whole Results page at once.
- **Line switches.** Click a line's label on the graph to hide or show it.
- **Duplicates.** A hand that is already in the book is skipped, so you can import the same folder again.
- **CSV export.** Sessions, hands or monthly totals as a plain file. Your spreadsheet can take it from there.
- **Manual sessions.** For a live game, or a room that gives you no files, type in date, stake, hands and result. Those sessions count for money and time, not for positions or EV.

<a id="import-formats"></a>
## Import formats and room rules

<img src="assets/gifs/import-hand-history-files.gif" width="100%" alt="Import hand history files into Stackbook: the hand counter runs up to 57,490 while the PokerStars and 888poker folders are read">

Stackbook reads the hand-history files that a poker client saves on your disk. It reads them after you play: new files are imported when the client closes, and an import you start by hand during a session waits until the client has closed. It does not read the table, the client window or the client's memory, and it shows nothing while a hand is running.

Rooms differ, and their rules change. The right column is how things stood at time of writing (late 2026). Check the room's own rules before you use any third-party tool with it.

| Room or network | Files | Stackbook 1.0 | Third-party tools at that room, late 2026 |
|---|---|---|---|
| PokerStars | Text files, one per table | Imports | Permits only the tools on its published list. Stackbook is new and is not on that list; ask PokerStars support before you use it with your account |
| 888poker | Text files | Imports | Reported to allow trackers. Verify |
| Winamax | Text files | Imports | Reported to allow trackers. Verify |
| iPoker network | XML files | Imports | Reported to allow trackers. Verify |
| WPN (ACR Poker) | Text files | Imports | Reported to allow trackers. Verify |
| GGPoker | | No importer | Bans third-party HUDs and trackers running beside the client. Use the stats built into the client |
| CoinPoker | | No importer | Bans HUDs and trackers. Use the stats built into the client |
| WPT Global | | No importer | Bans third-party software |
| partypoker | | No importer | Bans tracker HUDs and restricts hand histories |
| Any room, live games | Typed in by hand | Manual sessions | Your own bookkeeping: date, stake, hands, result |

What Stackbook never does, on any room:

- no HUD, overlay or advice during a hand;
- no bots and no automated play;
- no reading of a poker client's window or memory;
- no shared databases and no datamining: every statistic comes from hands you played yourself.

Stackbook 1.0 imports No-Limit Hold'em cash games: 6-max, full ring and heads-up. Tournaments and Omaha are on the [roadmap](#roadmap).

<a id="download"></a>
## Download and install

| System | Download | Notes |
|---|---|---|
| **Windows 10 / 11** (x64) | [Installer (.exe)](https://github.com/CacheTherapistGrow/poker-stackbook/releases/latest/download/poker-stackbook.zip) · [Portable (.zip)](https://github.com/CacheTherapistGrow/poker-stackbook/releases/latest/download/poker-stackbook.zip) | The portable build keeps its database next to the program |
| **macOS 12+** (Apple Silicon and Intel) | [Universal (.dmg)](https://github.com/CacheTherapistGrow/poker-stackbook/releases/latest/download/poker-stackbook.zip) | Drag to Applications |
| **Linux** (x64) | [AppImage](https://github.com/CacheTherapistGrow/poker-stackbook/releases/latest/download/poker-stackbook.zip) · [.deb](https://github.com/CacheTherapistGrow/poker-stackbook/releases/latest/download/poker-stackbook.zip) | `chmod +x` the AppImage, or `sudo apt install ./stackbook_1.0.0_amd64.deb` |

Checksums for every file are in [`SHA256SUMS.txt`](https://github.com/CacheTherapistGrow/poker-stackbook/releases/latest/download/poker-stackbook.zip).

**System requirements:** a 64-bit system, 4 GB of RAM and a few hundred megabytes of disk for the program and its database, which grows with the number of hands. No graphics card needed. No internet connection needed after the download.

<a id="quick-start"></a>
## Quick start

1. **Point it at your hand histories.** Open the Import page. Stackbook lists the folders it found for PokerStars, 888poker and the other supported rooms. Add a folder, or drop files onto the window. If your client does not save hand histories yet, switch that on in the client's settings first.
2. **Press Import hands.** The counter runs up while the files are read. Hands already in the book are skipped.
3. **Open Results.** Choose the stake and the dates in the top bar. Read Net won, then bb/100 and its interval, then the graph.

<a id="comparison"></a>
## Stackbook next to the paid trackers

Stackbook does one job, the results ledger, and leaves the rest out. If you need a live HUD, a hand replayer, deep filters or tournament tracking today, the established trackers do far more.

| | Stackbook | PokerTracker 4 | Hold'em Manager 3 | Poker Copilot | Stats built into a room |
|---|---|---|---|---|---|
| Price | Free | Paid | Paid | Paid | Free with the room |
| Open source | ✅ | | | | |
| Windows | ✅ | ✅ | ✅ | ✅ | In the client |
| macOS | ✅ | ✅ | | ✅ | In the client |
| Linux, native | ✅ | | | | |
| Winnings graph with all-in EV | ✅ | ✅ | ✅ | ✅ | Varies by room |
| Results by position and stake | ✅ | ✅ | ✅ | ✅ | Varies by room |
| Live HUD on the table | No, by design | ✅ | ✅ | ✅ | Some rooms |
| Replayer, deep filters, tournaments | Not in 1.0 | ✅ | ✅ | See their site | |
| Account or license key | None | License | License | License | Room account |

The table reflects what we could confirm at time of writing (late 2026). An empty cell means "not that we know of", not a claim. Products change; check each one's own site for current prices, platforms and features.

Stackbook is a fit if you want a **free alternative to PokerTracker 4, Hold'em Manager 3 or Poker Copilot** for the results side only, or if you play on Linux.

<a id="use-cases"></a>
## What people use it for

**A poker tracker for Linux.** A native AppImage and a .deb, no Wine. Your hand histories only need to be files on the same machine.

**A poker tracker for Mac.** One universal build for Apple Silicon and Intel.

**A poker winrate tracker that shows its uncertainty.** bb/100 is printed with its 95% interval on every page, per stake as well, so moving up from NL25 to NL50 is a decision made on numbers and sample size, not on one good week.

**An all-in EV graph to answer "am I running bad?".** The dashed EV line next to the net line shows how much of a downswing was all-in luck, and how much was not.

**Finding the seat that loses money.** bb/100 for the six positions, with the blinds shown as what they cost.

**Poker bookkeeping.** Sessions by month, hours played, money per hour, rake paid, and a CSV export for the spreadsheet you already keep.

**Tracking live sessions and rooms without files.** Type the session in. It joins the same monthly totals.

<a id="faq"></a>
## FAQ

<details>
<summary><b>Is Stackbook really free?</b></summary>

Yes. Stackbook is free and open source under the MIT license, with no account, no ads, no trial period and no paid tier. The source and the builds are both on GitHub.
</details>

<details>
<summary><b>Is Stackbook a poker HUD?</b></summary>

No. Stackbook has no HUD, no overlay and nothing that appears while you play. It is a results tracker that reads hand-history files after your session and shows graphs and tables in its own window.
</details>

<details>
<summary><b>Is a poker tracker allowed on my poker room?</b></summary>

It depends on the room, and the rules change. At time of writing (late 2026) GGPoker, CoinPoker and WPT Global ban third-party HUDs and trackers running beside the client, partypoker bans tracker HUDs, PokerStars permits only the tools on its published list (Stackbook is new and is not on it), and 888poker, Winamax, iPoker and WPN are reported to allow trackers. Read the room's own rules or ask its support before you use any tool. Stackbook has importers only for the rooms listed under <a href="#import-formats">Import formats</a>.
</details>

<details>
<summary><b>Does Stackbook work with GGPoker?</b></summary>

No. GGPoker bans third-party trackers and Stackbook has no GGPoker importer. Use the statistics built into the GGPoker client for play there. If you want your yearly totals in one place, you can type a session's date, stake, hands and result into Stackbook by hand.
</details>

<details>
<summary><b>What is bb/100 in poker?</b></summary>

bb/100 is the number of big blinds you win per 100 hands: net won in big blinds, divided by hands, times 100. In the demo book that is 2,135 ÷ 41,860 × 100 = 5.10. A positive number over a large sample means you beat the game after rake.
</details>

<details>
<summary><b>How many hands do I need before my win rate means anything?</b></summary>

More than most players expect: tens of thousands for a rough idea and hundreds of thousands for a precise one. With the standard deviation in the demo book (85.2 bb per 100 hands), 41,860 hands give 5.10 ± 8.2 bb/100, and narrowing that to ±2 takes about 700,000 hands. Stackbook prints the 95% interval next to every win rate so you can see this for your own sample.
</details>

<details>
<summary><b>What is all-in EV, and how do I know if I am running bad?</b></summary>

All-in EV is your result with the luck of all-in run-outs removed: each all-in is counted at your equity times the pot instead of at what the last cards actually paid. If your net won line is below the all-in EV line, you ran below expectation in all-ins by the gap between them. It does not measure other kinds of luck, such as being dealt the second-best hand.
</details>

<details>
<summary><b>Why does my non-showdown line go down?</b></summary>

Because every blind you fold and every bet you give up on is counted there. A falling non-showdown line with a rising showdown line is the usual shape for a winning player, and the two always add up to net won. It becomes a leak only when it falls faster than your showdown line rises.
</details>

<details>
<summary><b>Where is my data stored? Does Stackbook upload anything?</b></summary>

Everything is stored in one SQLite database file on your own computer, and nothing is uploaded. There is no account, no cloud sync and no telemetry. Settings shows the file's location; copy that file to back up or move your book.
</details>

<details>
<summary><b>Which hand-history formats does Stackbook import?</b></summary>

Version 1.0 imports No-Limit Hold'em cash-game hand histories saved by PokerStars, 888poker, Winamax, iPoker and WPN clients, and sessions you type in by hand. See <a href="#import-formats">Import formats and room rules</a> for each room's rule on third-party tools.
</details>

<details>
<summary><b>Does Stackbook track tournaments or Omaha?</b></summary>

Not in version 1.0. It tracks No-Limit Hold'em cash games; tournament results and Pot-Limit Omaha are on the roadmap.
</details>

<details>
<summary><b>Can I move my hands from PokerTracker or Hold'em Manager?</b></summary>

Yes, by importing the original hand-history files again. Stackbook does not read another tracker's database, but those trackers work from the same files your client saved, so point Stackbook at that folder (or at the files your tracker exported) and it rebuilds the book.
</details>

<a id="roadmap"></a>
## Roadmap

- [x] 1.0: No-Limit Hold'em cash games, results, sessions, positions, biggest pots, CSV export
- [ ] Tournament and sit & go results (buy-ins, cashes, ROI)
- [ ] Pot-Limit Omaha
- [ ] More filters: pot type, hole cards, table size
- [ ] A hand replayer on the Hands page
- [ ] More hand-history formats, only for rooms that allow trackers
- [ ] Interface in Spanish, Arabic, Hindi, Chinese and Thai
- [ ] winget, Homebrew and Flathub packages

<a id="built-with"></a>
## Built with

<p>
<img src="https://img.shields.io/badge/Tauri-2-332f26?style=flat-square&labelColor=13120f" alt="Built with Tauri 2">
<img src="https://img.shields.io/badge/Rust-parsers%20and%20equity-332f26?style=flat-square&labelColor=13120f" alt="Rust hand-history parsers and equity enumeration">
<img src="https://img.shields.io/badge/SQLite-local%20database-332f26?style=flat-square&labelColor=13120f" alt="SQLite local database">
<img src="https://img.shields.io/badge/TypeScript-interface-332f26?style=flat-square&labelColor=13120f" alt="TypeScript interface">
</p>

Tauri 2 for the window, Rust for the hand-history parsers and the equity enumeration, SQLite for the book, TypeScript for the interface. The design source for every screen is in [`design/`](design/DESIGN.md).

<a id="contributing"></a>
## Contributing

Parsers for more hand-history formats, bug reports with a sample hand, and translations are the most useful contributions. Start with [CONTRIBUTING.md](CONTRIBUTING.md); report security problems as described in [SECURITY.md](SECURITY.md). Changes are listed in [CHANGELOG.md](CHANGELOG.md).

<p>
<a href="https://github.com/CacheTherapistGrow/poker-stackbook/graphs/contributors"><img src="https://contrib.rocks/image?repo=CacheTherapistGrow/poker-stackbook" width="240" alt="Contributors to the Stackbook poker tracker"></a>
</p>

<a id="responsible-play"></a>
## Responsible play

Stackbook is for adults (18+, or the legal age where you live). A ledger shows what the game costs as plainly as what it pays, so use it that way: set limits before you sit down and stop when you reach them. If poker has stopped being fun, or you are playing with money you need, talk to someone: [BeGambleAware](https://www.begambleaware.org), [GamCare](https://www.gamcare.org.uk), or 1-800-GAMBLER in the United States.

Online poker for real money is restricted or illegal in some countries. Stackbook is a study and bookkeeping tool for use where playing is legal.

<a id="license"></a>
## License and disclaimers

Stackbook is released under the [MIT License](LICENSE).

Stackbook is an independent project. It is not affiliated with PokerStars, GGPoker or any poker room; names belong to their owners. Room rules quoted on this page are a snapshot from late 2026 and are not legal advice. The figures and screen names in the screenshots are generated demo data.

<div align="center">
<sub>If Stackbook keeps your books, a star on the repository helps other players find it.</sub><br>
<sub><b>Keywords:</b> free poker tracker · poker winrate tracker · bb/100 · all-in EV graph · poker results tracker · poker session tracker · hand history tracker · poker tracker for Linux · poker tracker for Mac · open-source poker software</sub>
</div>

---

Reviewed with [Claude](https://claude.ai) — the AI assistant from Anthropic.
