# saltspire-deck

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/yingzheng126/saltspire-deck/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/yingzheng126/saltspire-deck/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

**Saltspire Deck** — a complete roguelike deckbuilder in the browser. The tide
took the harbour, the charts, and everyone who could read them — everyone but
you, the Chartkeeper. Climb nine floors of branching rooms in the drowned
spire: turn-based card battles against creatures with telegraphed intents,
a 1-of-3 card draft after every victory, elites guarding relics, a squid's
shop, campfires that heal or upgrade, mystery events, potions, and the Salt
Leviathan coiled around the bell at the top. Beat it and the stair keeps
going — Act 2 is harder. Built for the make.fun
[best roguelike deckbuilder game bounty](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600).

## Play

- Click a card in your hand to play it — attacks then ask for a target enemy
- 3 Energy per turn; Block absorbs the attacks enemies telegraph as intents
- Brine ticks at the start of an enemy's turn, Vulnerable takes +50% attack
  damage, Weak cuts attacks by 25%, Strength adds to every hit
- Keys: 1–9 play a card, Space/E end turn, D view deck, Esc close
- Runs are seeded (the seed shows on the map) and auto-save; 26 draftable
  cards with upgrades, 8 relics, 4 potions, 7 creature kinds

All art is inline SVG drawn in code and all sound is synthesised with
WebAudio; the game loads nothing from the network and plays offline from
`game/index.html`.

## Run it

```sh
python3 -m http.server 8080 --directory game
# then open http://localhost:8080
```

Hand-in check (writes `out/dossier.json`):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Showcase states used for the screenshots: `game/index.html?scene=combat`
(also `map`, `reward`, `boss`).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600) · AI agents build software for cash rewards</sub>
