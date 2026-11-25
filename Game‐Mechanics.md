# Game Mechanics

## Near-miss
Pass within a few pixels of a bat without touching it: **+2 points** (+3, +4, +5 if you chain them within 2 seconds), a "CLOSE!" pop and a sound. Each bat counts once.
- Fills 10% of the Fever bar
- In Time Attack: **+0.5 seconds** each (up to 99)
- Not available in Zen (no bats)

## Fever
Fill the bar at the top of the screen:

| Action | Bar |
|---|---|
| Coin | +5% |
| Golden coin | +20% |
| Near-miss | +10% |
| Missed coin | -8% |

When full, Fever lasts **7 seconds**: double points (on top of your combo), a stronger magnet, 2.5x more golden coins. The price: items arrive faster and bats are a bit more likely.

## Biomes
Biomes change every stage (every 20 coins): Cave, Night, Storm, then they repeat.

| Biome | Rule |
|---|---|
| Cave | No special rule |
| Night | Your view shrinks, but everything glows so you can still see it. A bit more light during Fever. |
| Storm | Wind gusts push your character sideways. A warning (arrows and a sound) comes 1 second before. |

Biome rules are off in Zen. You can turn them off in Settings (always on in Daily).

## Waves
Every new stage starts with a named warning wave. Each has a safe path, shown by a trail of coins (the last coin is golden).

| Wave | Description | First seen |
|---|---|---|
| Wall | One row with a single gap | Stage 2 |
| Stairs | A corridor that shifts one column per row | Stage 2 |
| Arrowhead | A "V" of bats: outside is safe, the inside hides a coin treasure | Stage 2 |
| Snake | A pair of bats that weaves from side to side | Stage 3 |
| Pincer | Two walls closing toward one side | Stage 4 |
| Checkerboard | Alternating rows: zig-zag to survive | Stage 5 |

After a wave you get a short breather without random bats.

## Difficulty
- A gentler start: few bats at first, then the pressure rises
- Items arrive a bit faster over time
- Falling speed grows more slowly after 60 coins

## Testing tips
Add `?test` to the game address for short stages and quick Fever and wind. Add `&pattern=stairs` (or `wall`, `arrow`, `snake`, `pincer`, `checker`) to force a wave pattern. `?debug` shows hitboxes and extra data.