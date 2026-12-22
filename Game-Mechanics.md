How the game works under the hood. Unless a section says otherwise, the rules are the same in every mode; the [[Game Modes|Game-Modes]] page lists what each mode changes.

## Speed and stages
- Every coin you catch makes the objects fall a little faster and your character move a little faster (up to a limit).
- Every **20 coins** a new stage begins: a banner shows its number, and a warning wave starts. The current stage is also always shown at the top of the screen.
- The game gets busier too: objects arrive more often, and more of them are bats.
- **Gentle opening (Classic and Daily):** at the start, objects fall a little farther apart (0.18 seconds more). This extra time shrinks with every coin and disappears at 40 coins.
- **Gradual pressure (Classic and Daily):** from stage 6 to stage 10 the share of bats rises step by step (from 53% to 60%) instead of jumping all at once. Stage 10 is full difficulty.
- **Bat hitbox:** in the first five stages the bats' hitbox is smaller (62% of the sprite), so near misses by a few pixels are forgiven while you learn. In Classic and Daily it then grows a little each stage and reaches its full size (70%) at stage 10. In Time Attack it switches to full size at stage 6.

## Difficulty at a glance (Classic and Daily)
| Stage | What changes |
| --- | --- |
| 1 | Gentle opening: extra time between objects, small bat hitbox, few bats |
| 2 | First waves (Wall, Stairs, Arrow) and zig-zag bats; Night zone |
| 3 | Fast bats; Storm zone |
| 4 | Snake and Pincer waves; Fire zone |
| 5 | Last stage with the long (1.8 s) wave warning; Ice zone |
| 6 | Bats become more frequent and the hitbox starts to grow, step by step |
| 7 | Stairs gets its narrow 1-lane path |
| 8 | Checker wave (with slower rows at first) |
| 10 | Full difficulty: 60% bats, full-size hitbox, random objects also during wave warnings (except Checker, until stage 13) |
| 14 | Checker reaches its normal speed |

The extra time of the gentle opening fades with every coin and is gone at 40 coins (around stage 3).

## Bats
| Bat | From stage | Behaviour |
| --- | --- | --- |
| Bat | 1 | Falls straight down |
| Zig-zag bat | 2 | Weaves left and right |
| Fast bat | 3 | Falls 1.6 times faster. A red "!" mark appears first; when the game is very fast, the warning lasts longer |

New bats never close every gap at once: there is always a safe lane.

## Waves
At the start of each stage (from stage 2), "WARNING: WAVE" and the wave's name appear, then a hand-designed pattern of bats falls in rows. Every wave has a guaranteed safe path, shown by a trail of coins. After a wave, you get a short break without bats.

**The warning (Classic and Daily):** it lasts 1.8 seconds up to stage 5 and 1.6 seconds after that. Up to stage 9, no new random objects fall during the warning, so you can read the wave and get ready (bats already on screen keep falling: keep dodging them).

| Wave | From stage (Classic, Daily) | From stage (Time Attack) |
| --- | --- | --- |
| Wall | 2 | 2 |
| Stairs | 2 | 2 |
| Arrow | 2 | 2 |
| Snake | 4 | 4 |
| Pincer | 4 | 4 |
| Checker | 8 | 6 |

The rows get closer together in later stages. Other details in Classic and Daily:
- **Stairs** keeps its wide corridor (3 lanes) up to stage 6; the narrow 1-lane path starts at stage 7.
- **Checker:** follow the coins. Up to stage 13 no random objects fall during its warning and its rows, and the rows start half a second apart; they get closer each stage and reach the normal speed (0.42 seconds) at stage 14.

## Combo
Catch coins without missing one:
- 5 in a row: x2
- then up to **x5** at 20 in a row

Missing a coin resets the combo.

## Near-miss
Pass close to a bat (within a few pixels) without touching it: +2 points, more if you chain near-misses quickly. Near-misses fill the Fever bar, and in Time Attack they give back half a second.

## Perfect Dodge
Added in v1.9.1. If a bat passes **completely** within **6 pixels** of your hitbox without touching you, you get a white "PERFECT DODGE!" text, a ring and its own sound.
- In Classic, Daily and Time Attack it replaces the "CLOSE!" text of that near-miss and gives exactly the same points: scores are not affected.
- In Practice it gives no points and is counted at the top of the screen; two bats at once show "x2".
- One per bat, and only once the bat is fully past you. A hit always wins, and it does not count while you are invulnerable (Time Attack, after a hit).
- Why 6 pixels: at top speed your character moves about 4.2 pixels per game step, so a 6-pixel window can never be skipped. The result is the same on 30, 60 and 144 Hz screens.

## Dash
Added in v1.9.2, official since v1.9.4: it is **on by default**. You can turn it off in Settings > Graphics & accessibility.
- Classic, Daily and Practice only (not Time Attack or Zen).
- Press **W**, **Up arrow** or **X** (or the round **DASH** button on touch screens) to sprint **110 pixels** in under a tenth of a second, in the direction you are moving. If you are standing still, it goes the way you last moved.
- Then you wait **5 seconds** (1.5 seconds before v1.9.4). The ring at the top left fills up and reads DASH when it is ready. The cooldown stops while the game is paused. Holding the key does not dash again.
- **No invincibility:** the game checks for bats along the whole dash, so you can't jump through them. A shield still saves you as usual.
- At the edge of the field the dash stops.
- A bat that passes you during a dash never counts as a Perfect Dodge.
- The 5-second cooldown makes it an emergency move. In a robot study (v1.9.4) that dashes only when a bat is about to hit, beginners lasted about 34% longer and average players about 14% longer; with the old 1.5 seconds, dashing all the time made runs worse. The main balance robot does not use the Dash, so its numbers stay comparable between versions.

## Fever
Coins, golden coins and near-misses fill the Fever bar at the top of the screen. When it is full, Fever starts for 7 seconds: double points, a stronger magnet and more objects. Missing coins drains the bar a little.

## Power-ups
They appear after your first 5 coins.
- **Shield:** absorbs the next bat.
- **Magnet:** pulls nearby coins towards you for 6 seconds.
- **Slow-mo:** everything falls more slowly for 5 seconds.

## Zones (biomes)
The zone changes with each stage. Since v1.9.2 there are five zones in a loop: after stage 5 it starts again from the Cave.

| Zone | Stages | Rule |
| --- | --- | --- |
| Cave | 1, 6, 11... | No special rule |
| Night | 2, 7, 12... | You only see clearly around your character; objects glow in the dark |
| Storm | 3, 8, 13... | Wind gusts push your character; arrows warn you a second before each gust |
| Fire | 4, 9, 14... | Scenery only: lava glow and rising embers |
| Ice | 5, 10, 15... | Scenery only: snow and icicles |

Biome effects can be turned off in [[Settings]] (always on in the Daily, always off in Zen). Until v1.9.1 there were only three zones (Cave, Night, Storm), repeating every three stages.

## Level, XP and missions
- Every finished run gives XP: 1 per coin, +2 per golden coin, 5 per stage reached, 1 every 2 near-misses (Zen coins give half).
- Level 1 to 2 needs 50 XP; each next level needs 25 XP more. The maximum level is 50.
- Every day you get 3 missions (easy, medium, hard) worth 30, 50 and 80 XP. Completing missions on consecutive days builds a streak.
- The Progress screen shows your level and title, your next goals, missions, history of the last 20 games and averages.

## Titles and next goals
Since v1.9.3 your level gives you a cosmetic title, shown next to it in Progress:

| Level | Title |
| --- | --- |
| 1 | Rookie |
| 5 | Collector |
| 10 | Coin hunter |
| 15 | Dodger |
| 20 | Acrobat |
| 25 | Legend |
| 35 | Champion |
| 50 | Coin master |

Titles come from your level and are not saved, so they can never be given twice and they stay the same after an import. When a run takes you past a threshold, the summary says "New title".

The **Next goals** section in Progress shows your next skin (total coins), your next title (level), your achievements and your Codex cards, each with a progress bar. At the end of a run you also see your closest next goal. Practice never counts.

## Expedition titles
Since v2.0.0 the [[Expedition]] has its own cosmetic titles, shown in Progress: **Regicide** (defeat the Bat King), **Pactbound** (win with at least 2 pacts) and **Bane of the King** (5 wins). Since v2.1.0 each Ascension level won gives one more: **Challenger**, **Defiant**, **Relentless**, **Undaunted** and **Crownbreaker**. Explorer wins give no titles. A win at Standard or above also gives +100 XP. Practice never counts.

## Achievements
28 achievements, from your first coin to level 25, the full Codex and the Bat King (The King Has Fallen, since v2.0.0). You can see them in Stats.
