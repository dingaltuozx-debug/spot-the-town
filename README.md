# Spot the Town · 小镇找不同

A spot-the-difference game about three small-town scenes, drawn entirely
with inline SVG in one static page. No images, no libraries, no network
requests — open `game/index.html` in a desktop browser and play.

## How to play

- Three levels: Riverside Town （滨河小镇）, Neighbourhood Centre
  （邻里中心） and Old Street Morning （老街清晨）.
- Each level hides **7 differences** between the two pictures. Click
  either picture where you spot one; a red ring marks it on both.
- The bar counts found / remaining, elapsed time, misses and hints.
  Three hints per level ring one unfound difference.
- Keyboard: arrow keys move the crosshair, Enter confirms, `H` hints,
  `R` restarts, `1` / `2` / `3` switch levels.
- Finding all seven settles the level with a score from time, misses
  and hints used.

## Layout

- `game/index.html` — the whole game (markup, styles, SVG scene
  builders, difference data and logic in one file).
- `main.ts` — the entry program: copies `game/` and `screenshots/` to
  `/output` (or `MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` with
  `buildDossier` from `vendor/makefun-game.ts`.
- `vendor/makefun-game.ts` — the make.fun kit library, unchanged.
- `screenshots/` — renders of the game taken in a browser.

Run the entry program locally with:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400) [![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/dingaltuozx-debug/spot-the-town/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400) [![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/dingaltuozx-debug/spot-the-town/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
