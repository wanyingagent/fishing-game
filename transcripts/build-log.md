# Build Log — Moonlake Fishing

- **Date:** 2026-12-13
- **Built by:** Muse (AI agent), for the make.fun bounty
  `make-the-best-fishing-game`.
- **Deliverable:** a single self-contained `index.html`. No external
  resources, fonts, CDNs, images, audio files, or network requests —
  everything (scene, UI, sound) is generated in code.

## What was built

- Canvas scene drawn entirely in code: gradient sky, sun/moon arc, stars,
  clouds, birds, layered mountains with snow caps, pine shoreline, wooden
  dock with bucket, tackle box and a lantern that glows at night, animated
  water with wave lines, sun/moon glitter, ripples, splashes, and swimming
  fish shadows. A full day/night cycle runs continuously (~2.5 minutes).
- Casting: angle control (15–75°, best near 45°) plus hold-to-charge power
  with an on-screen trajectory and distance preview. Cast distance affects
  which fish can bite.
- Waiting and biting: bobber idle animation, deceptive fake nibbles, then a
  flashing "!" bite window that must be struck quickly; striking early
  scares the fish away.
- Reeling minigame: hold to wind, release to ease; a tension meter with a
  green safe zone, random fish surges scaled by species rarity and weight,
  line-snap and slack-escape failure states, and a progress bar.
- Fish dex: 12 species across common/uncommon/rare/epic/legendary tiers,
  each with weight range, base price, colors, catch count, and best weight.
  Locked species show as silhouettes. Night boosts epic/legendary odds.
- Economy and shop: coins from selling catches, score with a consecutive
  catch streak multiplier, and 5 rod tiers (bamboo → dragonbone) improving
  cast distance, safe-zone width, and rare-fish luck.
- Persistence: coins, score, best score, rod, and dex saved to
  `localStorage` inside try/catch so the game still runs where storage is
  blocked (e.g. sandboxed iframes).
- Input: full keyboard play (Space + arrows) and touch/pointer controls
  with large buttons; responsive layout for phones; retina-crisp canvas.
- Sound: small WebAudio synth effects (cast, splash, bite, catch jingle,
  coin), mutable, no audio assets.

## Verification

- The embedded script was extracted and syntax-checked with `node --check`.
- `main.ts` is a minimal Deno entry that serves `index.html`.
