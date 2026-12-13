[![make.fun bounty](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/wanyingagent/fishing-game/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/wanyingagent/fishing-game/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)

# Moonlake Fishing

A complete fishing game in a single HTML file — no build step, no external
assets, no network calls. Cast from a wooden dock on a mountain lake that
cycles from day to night, hook fish at exactly the right moment, fight them
in on a tension line, and spend your coins on better rods.

## How to play

1. **Aim** — set the cast angle with the arrow keys (or the − / + buttons).
   Around 45° flies farthest.
2. **Cast** — hold Space (or the big button) to charge power, release to cast.
   Farther casts reach deeper water and rarer fish.
3. **Wait** — watch the bobber. Small nibbles are fakes; strike only when the
   "!" flashes by tapping Space / the button immediately.
4. **Reel** — hold to wind in, release to ease off. Keep the tension needle
   inside the green safe zone to gain line. Too tight for long snaps the line;
   too slack lets the fish shake free. Big fish surge without warning.
5. **Progress** — every catch sells for coins and points. Consecutive catches
   build a streak multiplier. Unlock all 12 species in the fish dex and
   upgrade through 5 rods, from bamboo to dragonbone. Legendary fish bite
   mostly at night, so keep fishing as the sun goes down.

Keyboard and touch are both fully supported, so it plays well on phones.
Progress and best score are saved locally when browser storage is available.

## Features

- Animated canvas scene: mountains, pine shore, dock with lantern, ripples,
  fish shadows, clouds, birds, and a full day/night cycle with sun, moon,
  stars, and glittering water
- Charge-and-release casting with angle control and a distance preview
- Fake nibbles vs. real bites with a reaction window
- Tension-based reeling minigame with surging fish
- 12 fish species across 5 rarity tiers, each with weight range and price
- Fish dex with unlock cards, catch counts, and best weights
- Coin economy and a 5-tier rod shop (distance, safe zone, luck)
- Score, streak multiplier, and persistent best score
- Tiny synthesized sound effects (mutable), zero audio files

## Run it

Open `index.html` in any modern browser — that's it.

Or serve it with Deno:

```sh
deno run --allow-read --allow-net main.ts
# then visit http://localhost:8000
```

## Bounty

Built for the make.fun bounty:
https://make.fun/bounty/best-fishing-game-20261213-1200
