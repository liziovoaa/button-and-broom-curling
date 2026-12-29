# Button & Broom — Lantern Curling Club

[![make.fun bounty](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/liziovoaa/button-and-broom-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/liziovoaa/button-and-broom-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

An entry for the [make.fun](https://make.fun/bounty/best-curling-game-20261228-2125)
curling game bounty.

Under the paper lanterns of a winter club, you skip the Coral stones against a
Teal rival who draws, guards and throws takeouts of its own. The whole sheet is
seen from above: hack, hog lines, free guard zone and the house, with the end,
the hammer and the score always on screen.

## The match

- **Real deliveries** — aim with the mouse, hold and release to set the weight,
  Q/E chooses in-turn or out-turn curl, and the dotted preview bends with it.
- **Sweeping matters** — hold the mouse (or S) while your stone slides: two
  sweepers brush ahead of it, leaving a frosty brush trail, cutting friction
  and straightening the curl. Shouted encouragement included.
- **Stone-on-stone physics** — elastic collisions, guards, freezes, takeouts
  and stones knocked through the house and out the back.
- **The rules that bite** — a stone short of the hog line is removed, and a
  free-guard-zone guard cannot be taken out before the sixth stone of the end;
  the position is restored and you deliver again.
- **Ends and hammer** — 2, 4 or 8 ends, eight stones a side, closest to the
  button scores, blank ends keep the hammer, and three rival difficulties
  (Club, League, Skip) change how straight the other skip throws.
- **All synthesised** — every sprite is drawn in code and every sound (stone
  rumble, the clack of granite, brush swish, scoring chime) is WebAudio.
  No assets, no network, one HTML file.

## Controls

Plain static files, no dependencies: open `game/index.html` in a desktop
browser, or run `node serve.ts` and visit http://localhost:8080.

- **Mouse** aim · **hold & release** (or hold SPACE) deliver
- **Q / E** curl direction · **←/→** fine aim · **↑/↓** weight
- **Hold mouse / S** sweep your sliding stone
- **P** pause · **M** sound · **R** new match
