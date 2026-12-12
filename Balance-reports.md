Before every release, a robot player plays about 880 simulated runs of the real game with four skill levels (beginner, average, expert, perfect). It moves like a mouse or touch player, with human-like reaction times and mistakes. A second program checks every death and tells whether the bat could have been dodged.

A release is blocked if:
- a death had no possible escape (an impossible trap);
- the same Daily Challenge plays differently at 30, 60 and 144 Hz;
- a simulated run crashes.

Warnings (they do not block a release) point at things to tune later, for example a wave that is too deadly for beginners.

The reports are in the [balance-reports](https://github.com/ChennyZEN/catch-the-coin-/tree/main/balance-reports) folder, and each GitHub release has its report attached.

## v1.8.1 at a glance
| | v1.7.2 | v1.8.0 | v1.8.1 |
| --- | --- | --- | --- |
| Beginner: median run | 61 s | 57 s | 57 s |
| Average: median run | 137 s | 98 s | 98 s |
| Expert: median stage | 27 | 27 | 27 |
| Expert deaths caused by fast bats | 49% | 35% | 35% |
| Deaths with no possible escape | 0 | 0 | 0 |
| Same Daily at 30/60/144 Hz | No | Yes | Yes |

v1.8.1 does not change the gameplay: its numbers are the same as v1.8.0. The average profile still plays about 29% shorter runs than in v1.7.2; this is noted for a future balance update.

## Limits
- The robot's skill levels are assumptions about human reflexes: comparisons between versions are more reliable than the absolute numbers.
- It plays with mouse or touch, not with the keyboard.
- It cannot tell whether the game is fun or easy to understand: feedback from real players is always welcome.

## Run it yourself
In the project folder: `npm run balance` (about 10 minutes) or `npm run balance:quick` (about 2 minutes).
