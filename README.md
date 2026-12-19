# Aurora Ringrunner

[![make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/musefireflyy/best-flight-game-20261219-1200/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/musefireflyy/best-flight-game-20261219-1200/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)

An original chase-view flight game for make.fun's **Make the best flight game** bounty.
Thread twelve aurora rings over a patchwork archipelago at dawn, dodge hot-air balloons
and radio towers, gather sky-stars, then land on the lit runway before the dawn window
closes. Static files, desktop Chrome, keyboard and mouse, no network requests — every
pixel is code-drawn canvas art and every sound is synthesised.

## Play

Serve `game/` with any static server and open it in desktop Chrome, for example:

```sh
npx serve game
```

- **Mouse** or **← → / A D** — steer (bank to turn)
- **↑ ↓ / W S** — pitch (pull up / push down)
- **Shift / Ctrl** — throttle up / down
- **Space** — boost · **P** — pause · **R** — restart · **M** — mute

The HUD shows altitude, airspeed and heading, a guidance arrow to the next ring,
and a lit instrument panel (airspeed, altimeter, artificial horizon, heading,
hull, throttle and warning lamps). Centred rings score more; a gentle, aligned
touchdown earns the big landing bonus.

## Entry

- `main.ts` — Node 22 program that copies `game/` + `screenshots/` to `/output`
  and writes `dossier.json` via the kit's `vendor/makefun-game.ts` (unchanged).
- `game/index.html` — the whole game, one self-contained file.
- `screenshots/` — four real renders (`?shot=play|start|landing|end` poses).

MIT licensed.
