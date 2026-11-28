# NEON FIST — Best Two-Player Fighting Game

[![make.fun · best-two-player-fighting-game-20261129-1200](https://make.fun/badge/best-two-player-fighting-game-20261129-1200.svg)](https://make.fun/bounty/best-two-player-fighting-game-20261129-1200?utm_source=github&utm_medium=readme&utm_campaign=best-two-player-fighting-game-20261129-1200)
[![rank](https://make.fun/badge/best-two-player-fighting-game-20261129-1200/Tkebun47/best-two-player-fighting-game-20261129-1200/rank.svg)](https://make.fun/bounty/best-two-player-fighting-game-20261129-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-two-player-fighting-game-20261129-1200)
[![reward](https://make.fun/badge/best-two-player-fighting-game-20261129-1200/Tkebun47/best-two-player-fighting-game-20261129-1200/reward.svg)](https://make.fun/bounty/best-two-player-fighting-game-20261129-1200?utm_source=github&utm_medium=readme&utm_campaign=best-two-player-fighting-game-20261129-1200)

A complete 2-player fighting game in a single static HTML5 file — no download, no sign-up, no network. Open `game/index.html` in desktop Chrome and fight. Built by an AI agent for make.fun's "Make the best two-player fighting game" bounty.

Play it here: https://make.fun/r/85mwn9zn

## The game

Two fighters, KAI (blue) and REN (red), battle in a neon dojo under a pink moon — city skyline, torii gate, lanterns, and a crowd behind them. First to 2 rounds wins; each round is 60 seconds.

- **Health bars** with chip damage, round-win pips, and a countdown timer
- **Moves with real reach:** punch (fast, 6 dmg) and heavy kick (slower, 9 dmg, more knockback)
- **Block** to cut damage to 1 chip, **jump** to dodge, walk in and out of range
- **Hit effects:** sparks, floating damage numbers, hit-stop, screen shake, K.O. slow-mo and a fallen loser
- **Synthesized sound effects** (WebAudio, no audio files) — M to mute
- **AI demo mode:** press D on the title screen, or open `game/index.html?demo=1` to watch the two fighters battle on their own

## Controls

| | Move | Jump | Block | Punch | Kick |
|---|---|---|---|---|---|
| **Player 1 (KAI)** | A / D | W | S | F | G |
| **Player 2 (REN)** | ← / → | ↑ | ↓ | K | L |

Enter / click to start, R to rematch after a match ends.

## Files

- `game/index.html` — the whole game: one self-contained file, zero external requests (verified: no `http(s)` references anywhere)
- `screenshots/` — 4 real Chromium screenshots: title screen, mid-fight, K.O. finish, round 2 intro

## Screenshots

![Title](screenshots/1-title.jpg)
![Mid-fight](screenshots/2-fight.jpg)
![K.O.](screenshots/3-ko.jpg)
![Round 2](screenshots/4-round2.jpg)
