# Capybara Vale — an open-world orange run

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/Dang-Jiangxi/capybara-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/Dang-Jiangxi/capybara-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

A complete, original open-world browser game in one self-contained
`game/index.html` (canvas 2D, generated WebAudio sound, zero network
requests, zero external assets).

You are a capybara courier in a hand-built vale of eighteen landmarks
and many biomes — Mallow Village (spaced-out houses with gardens and
chimney smoke), Orange Grove, Steamcap Hot Spring, Marmalade Falls,
Bamboo Hollow, autumn Maplewood, Sunmeadow Farm, Willow Dock,
Lantern Market, Crystal Cave, Snowcap Shrine, Mount Pudding, Amber
Oasis, Gullwing Lighthouse, Sakura Pagoda, Windmill Hill (rotating
sails), Pearl Beach and the glowing Glowcap Forest, split by a river
that widens into a lake and a sparkling sea.

Run the fifteen-step Lantern Festival delivery route (the golden trail
points at your task) — including lantern lighting at the market,
campfire cooking in the Glowcap Forest and summit stamina training on
Mount Pudding — plus nine side quests: fishing, discovering
landmarks, befriending neighbours, photo spots, orange gathering,
golden-orange hunting, campfire cooking, lost-and-found keepsakes and
raising your max stamina to 150. Twenty animal NPCs (panda, deer, mole, owl,
goat, tortoise, cat, rabbit, frog, crane, sheep, crab, hedgehog, a
duckling and a kitten who can both follow you) offer dialogue,
orange trading, a fishing timing mini-game, photo spots, a goat
race to the shrine and a plant-water-harvest garden plot. Rewards:
coins, hearts, a stamp for every landmark, ten unlockable hats,
eight achievement badges and ten hidden golden oranges, all tracked
in the collection panel (C). Unlock the Scamper (Shift), a sail boat
and a grove cart. A stamina system governs it all: scampering and
fast rowing drain the ⚡ bar in the HUD, walking and idling refill
it, eating an orange (F) restores 38, and resting at the hot spring
or a campfire (cook a meal there with E for 2 oranges) refills it
fast; run dry and you are exhausted and slow until you recover.
Quest rewards raise max stamina from 100 to 150.

The world is densely vegetated: 3,400+ plants of sixteen kinds —
lawn and meadow grass, clover, ferns, reed beds and cattails,
seven wildflower species, wheat, bamboo shoots, moss, dry savanna
grass, snow grass, glowing mushroom grass, lily pads, and maple-leaf
and sakura-petal litter — each with its own shape and biome palette,
scattered in noise-driven density patches (never uniform) and
swaying in traveling wind-gust waves. Layered noise-mottled ground,
terraced cliffs, stepping-stone paths, fences, tea pavilions,
campfires, waterfall mist, bamboo fog, morning sun rays, dynamic
tree shadows, and ambient wildlife (hopping rabbits, grazing deer,
frogs, dragonflies, jumping fish) fill every scene, alongside
falling petals, maple leaves, snow and spores, butterflies, birds,
foreground parallax grass, animated sparkling water, minimap (M for
the full map), a day cycle with dusk lanterns, passing rain, and a
festival-night ending.

Movement is smooth and responsive: acceleration/deceleration easing,
diagonal normalization, camera lookahead, footstep puffs and body
tilt, fixed-timestep simulation, plus gamepad and touch-joystick
support alongside WASD and click-to-stroll.

## Play

Open `game/index.html` in desktop Chrome (works offline), or serve it:

```sh
node serve.ts   # then open http://localhost:8080
```

Controls: WASD / arrow keys / gamepad / touch joystick move ·
Shift scamper (drains stamina) · F eat an orange (+38 stamina) ·
E talk / interact / board boat & cart / fish / garden / photo /
cook at campfires · M map · C collection · H change hat ·
mouse click to stroll · 1–4 zoom.

## Hand in (grader entrypoint)

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22+) copies `game/` and `screenshots/` to the output
directory and writes `dossier.json` with the vendored make.fun library
(`vendor/makefun-game.ts`, unchanged from the kit).

Screenshots in `screenshots/` are real browser renders of the game
(`?shot=title|blossom|rewards|beach&seed=7` poses), first by name is the cover.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
