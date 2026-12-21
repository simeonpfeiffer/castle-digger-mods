# Chicken Coop

A Castle Digger mod that adds a chicken coop, two regular innovations, an
ultimate innovation, and a humorous override of the "Help the Neighbouring
Village" adventure that rewards the pocket-sized stone chicken keepsake **Camila**.

## Contents

| File | Type | Purpose |
| --- | --- | --- |
| `game-data/chicken-coop-buildings.json` | `PrefabBuildings` | The Chicken Coop building, its recipe, worker slot and farmstead aura |
| `game-data/chicken-coop-innovations.json` | `Innovations` | Two regular innovations and the ultimate innovation |
| `game-data/chicken-coop-ultimate-building.json` | `UltimateBuilding` | Condition, cost and innovation hook for the ultimate |
| `game-data/chicken-coop-person.json` | `PrefabPersons` | Camila, the small chicken-shaped keepsake stone |
| `game-data/chicken-coop-adventure.json` | `PrefabAdventures` | Override variant of `farmer-request-assistance` |
| `buildings/` | image | Building sprite sheet and WebP |
| `adventures/` | image | Preview, good and bad adventure images and WebP |
| `portraits/` | image | Camila portrait and WebP |
| `chicken-coop.json` | `ModPack` | One-URL install pack pointing at the five `game-data/` files |


## Installation

Add the raw pack file in the Mods screen:

```
https://raw.githubusercontent.com/simeonpfeiffer/castle-digger-mods/refs/heads/main/chicken-coop/chicken-coop.json
```

The files can also be added separately if you want only some parts of the mod.

## Building

![Camila Person Profile](buildings/chicken-coop.gif)

- **Name:** Chicken Coop
- **Size:** 3×1
- **Cost:** 10 stone, 10 wood, 10 food
- **Build time:** 120 seconds (between the Mushroom Farm and the Farmstead)
- **Worker slots:** 1
- **Recipe:** 10 food or 1 textile in 60 seconds, costs 5 food, no other requirement
- **Vicinity aura:** +50% production value for neighbouring farmsteads


### Regular innovations

- **More Nesting Boxes** — +1 worker slot (`slots` +1).
- **More Dung (+1 Range)** — the farmstead aura reaches one tile further
  (`vicinity-aura-range` set to 2; the default is 1).

### Ultimate innovation

- **Golden Eggs** — adds a recipe that turns 200 food and 1 florin into 2 florin.
  It requires the Archive's ultimate-building feature and the two regular Chicken Coop innovations, and costs 100 florin. 
  The condition is 10,000 food at once, matching the Farmstead ultimate's scale.

## Camila

![Camila Person Profile](web/camila.png)

`special-camila` is a special person: a small keepsake that ca be assigned like an actual person.

- Skills 0.1 / 0.1 / 0.1
- `canNotLevel`, `canNotBeBuffed`, `canNotAdventureAlone`
- No hunger and no wage (`wageMultiplier: 0`)
- `reportStyle: "stone"`, so her adventure reports read like a rock's memoirs

The adventure override keeps the original id `farmer-request-assistance`, so it
replaces the existing Help-a-Neighbouring-Village quest. Its reward list is
reduced to Camila only; there is no money or resource reward.

## Images


- `adventures/preview-chicken-coop-camila-1.png` → 50×90 WebP preview
- `adventures/chicken-coop-camila-good.png` → 320×180 WebP
- `adventures/chicken-coop-camila-bad.png` → 320×180 WebP
- `portraits/special-camila.png` → 128×128 WebP portrait


