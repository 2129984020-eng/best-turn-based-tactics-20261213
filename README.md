# Lanternfall Tactics

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/2129984020-eng/best-turn-based-tactics-game-20261213/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/2129984020-eng/best-turn-based-tactics-game-20261213/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

Five lantern-bearers. Three battlefields. One long night to end.
**Lanternfall Tactics** is a complete turn-based tactics campaign drawn
entirely in canvas: a deep-indigo night battlefield, amber lantern-light for
your squad, crimson for the Ashen host.

The promise is simple: **no hidden maths**. Click a hero and blue tiles show
exactly where they can move (Dijkstra over terrain cost — forests and hills
cost 2, rivers block, bridges cross). Red corners mark every foe inside
weapon range. Hover a foe and the forecast panel shows the exact damage, hit
chance, weapon-triangle advantage (sword > axe > lance > sword), the terrain
under the target, and the counterattack coming back — before you commit.

Five classes, each with a real skill on a cooldown: Bram the Knight raises a
Shield Wall, Sella the Lancer charges for bonus damage per tile moved, Ivo
the Archer fires a Piercing Shot through a whole line, Noor the Mage drops an
Ember Nova plus-blast that ignores DEF, and Pell the Cleric mends wounded
allies. Terrain matters everywhere: pine forest gives +2 DEF and −15 to be
hit, hills boost accuracy, and lantern forts heal whoever holds them.

The enemy thinks back. Raiders hunt your squishies, brutes cleave when they
can catch two heroes, cultists save their nova for clustered targets, hexers
mend the most wounded ally, and everyone scores kills, cover and focus fire
before moving. Heroes gain XP, level up, and carry their wounds and levels
through a three-map campaign — Ember Ford, the Pine Ambush, and the Ashen
Keep, where Varg the Warlord waits. Stars reward speed, score rewards style,
and defeat offers an honest retry.

Controls: mouse or touch (click hero → blue tile → red foe), or full
keyboard — arrows + Enter to play, Tab for the next hero, Q for skill, E to
end the turn, Esc to undo a move, M to mute. All sound — swords, bows, ember
magic, healing chimes, turn banners, the night itself — is synthesised live
with WebAudio. No files, no network, no library: one HTML file.

## Run it locally

```sh
node serve.ts
```

Then open http://localhost:8080 in a browser. Deterministic screenshot states
are available at `?shot=battle&seed=7`, `?shot=title&seed=7`,
`?shot=skill&seed=7` and `?shot=victory&seed=7`.

## Handing it in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` copies `game/` and `screenshots/` into the output directory
(`MAKEFUN_OUTPUT_DIR`, default `/output`) and writes `dossier.json` there
using `buildDossier` from `vendor/makefun-game.ts`. The output is
deterministic: the same input writes the same bytes every run.
