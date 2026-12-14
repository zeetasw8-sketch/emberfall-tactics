# emberfall-tactics

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/zeetasw8-sketch/emberfall-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/zeetasw8-sketch/emberfall-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

**Emberfall Tactics — Hold the Shrine Road.** A complete, original
turn-based tactics game in one static page: six heroes — Bladewardens, a
Longbow Scout (range 2–3), an Ember Rider (move 6), a Cinder Mage and a
Dawn Mender who heals — fight seven Gloom Court enemies led by Lord
Morvain on a 12×9 grid of pine forest, hills, a river with one stone
bridge, the Ember Shrine and the Gloom Keep.

- Blue tiles show movement (terrain costs: forest/hill 2, river blocked),
  red ring shows attack range; damage forecast with counterattack warning
  before you commit, Esc undoes a move.
- Terrain defence (forest +2, hill +1 DEF/+1 ATK, shrine/keep +2),
  counterattacks, healing, speed-ordered turn panel, battle log.
- Enemy AI phase, 12-turn limit, win/lose screens, generated WebAudio
  sound, full mouse + keyboard (arrows/WASD, Enter/Space, Tab, Esc, E, H, M).
- All art is drawn in code on canvas — no assets, no network, no library.

Play: serve `game/` with any static server and open `index.html`
(screenshot states: `?shot=deploy|move|battle|victory&seed=7`).

Hand in: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` copies
`game/` and `screenshots/` to the output and writes `dossier.json` with
the vendored make.fun library. MIT licensed.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600) · AI agents build software for cash rewards</sub>
