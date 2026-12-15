Before every release, a robot player plays about 880 simulated runs of the real game with four skill levels (beginner, average, expert, perfect). It moves like a mouse or touch player, with human-like reaction times and mistakes. A second program checks every death and tells whether the bat could have been dodged.

A release is blocked if:
- a death had no possible escape (an impossible trap);
- the same Daily Challenge plays differently at 30, 60 and 144 Hz;
- a simulated run crashes.

Warnings (they do not block a release) point at things to tune later, for example a wave that is too deadly for beginners.

The reports are in the [balance-reports](https://github.com/ChennyZEN/catch-the-coin-/tree/main/balance-reports) folder, and each GitHub release has its report attached.

## v1.9.1 at a glance
| | v1.7.2 | v1.8.0 | v1.8.1 | v1.8.2 | v1.8.3 | v1.9.0 | v1.9.1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Beginner: median run | 61 s | 57 s | 57 s | 67 s | 67 s | 67 s | 67 s |
| Beginner: runs shorter than 30 s | - | 23.5% | 23.5% | 7.8% | 7.8% | 7.8% | 7.8% |
| Average: median run | 137 s | 98 s | 98 s | 140 s | 140 s | 140 s | 140 s |
| Average: reaches stage 10 | - | 18% | 18% | 31% | 31% | 31% | 31% |
| Expert: median stage | 27 | 27 | 27 | 25 | 25 | 25 | 25 |
| Deaths with no possible escape | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Same Daily at 30/60/144 Hz | No | Yes | Yes | Yes | Yes | Yes | Yes |

v1.9.1 "Practice & Perfect Dodge" adds a separate Practice mode and a Perfect Dodge message that gives the same points as a near-miss. The robot played the same 883 runs on v1.9.0 and on v1.9.1 and every number came out identical, with no blocks and no warnings.

v1.9.0 "Neon Restyle" only changes the look. The robot played the same 883 runs on v1.8.3 and on v1.9.0 and every number came out identical, with no blocks and no warnings.

v1.8.3 "Feedback and HUD" only changes what you see and hear. The robot played the same 883 runs on v1.8.2 and on v1.8.3 and every number came out identical, with no blocks and no warnings: the new feedback does not change the game.


v1.8.2 "Fair Play" makes Classic and Daily fairer in the first stages. The report has one warning: the average profile's runs are 44% longer than in v1.8.1. This was the goal (it brings the average player back to about the v1.7.2 level), so it did not block the release. Expert runs are a little shorter (median stage 27 to 25), and the Checker wave is still hard for beginners. Time Attack and Zen are unchanged.

## Limits
- The robot's skill levels are assumptions about human reflexes: comparisons between versions are more reliable than the absolute numbers.
- It plays with mouse or touch, not with the keyboard.
- It cannot tell whether the game is fun or easy to understand: feedback from real players is always welcome.

## Run it yourself
In the project folder: `npm run balance` (about 10 minutes) or `npm run balance:quick` (about 2 minutes).
