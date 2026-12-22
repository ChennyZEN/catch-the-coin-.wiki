Before every release, a robot player plays about 880 simulated runs of the real game with four skill levels (beginner, average, expert, perfect). It moves like a mouse or touch player, with human-like reaction times and mistakes. A second program checks every death and tells whether the bat could have been dodged.

A release is blocked if:
- a death had no possible escape (an impossible trap);
- the same Daily Challenge plays differently at 30, 60 and 144 Hz;
- a simulated run crashes.

Warnings (they do not block a release) point at things to tune later, for example a wave that is too deadly for beginners.

The reports are in the [balance-reports](https://github.com/ChennyZEN/catch-the-coin-/tree/main/balance-reports) folder, and each GitHub release has its report attached.

## v2.1.0 at a glance
| | v1.7.2 | v1.8.0 | v1.8.1 | v1.8.2 | v1.8.3 | v1.9.0 | v1.9.1 | v1.9.2 | v1.9.3 | v1.9.4 | v2.0.0 | v2.0.1 | v2.1.0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Beginner: median run | 61 s | 57 s | 57 s | 67 s | 67 s | 67 s | 67 s | 67 s | 67 s | 67 s | 67 s | 67 s | 67 s |
| Beginner: runs shorter than 30 s | - | 23.5% | 23.5% | 7.8% | 7.8% | 7.8% | 7.8% | 7.8% | 7.8% | 7.8% | 7.8% | 7.8% | 7.8% |
| Average: median run | 137 s | 98 s | 98 s | 140 s | 140 s | 140 s | 140 s | 143 s | 143 s | 143 s | 143 s | 143 s | 143 s |
| Average: reaches stage 10 | - | 18% | 18% | 31% | 31% | 31% | 31% | 32.5% | 32.5% | 32.5% | 32.5% | 32.5% | 32.5% |
| Expert: median stage | 27 | 27 | 27 | 25 | 25 | 25 | 25 | 28 | 28 | 28 | 28 | 28 | 28 |
| Deaths with no possible escape | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Same Daily at 30/60/144 Hz | No | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |

v2.1.0 "Expedition for everyone" does not touch the other modes: the same 883 runs gave the same numbers as v2.0.1 (only the Daily sample changes, because it depends on the date). The Expedition robot played 258 runs at Standard with no blocks. A new study (`tools/balance/expedition-study.js`) plays the same 30 seeds at every level. Wins out of 30 runs:

| Level | Beginner | Average | Expert |
| --- | --- | --- | --- |
| Explorer | 11/30 | 19/30 | not tested |
| Standard | 0/30 | 9/30 | 27/30 |
| Ascension I | not tested | 3/30 | 26/30 |
| Ascension II | not tested | 2/30 | 26/30 |
| Ascension III | not tested | 3/30 | 26/30 |
| Ascension IV | not tested | 2/30 | 28/30 |
| Ascension V | not tested | 2/30 | 28/30 |

Fixing the cards did not change the wins at Standard (average 9/30 and expert 27/30 in v2.0.1 too). The expert robot reacts better than a person and hardly notices Ascension, so its real difficulty can only be judged by skilled players: feedback is welcome.

v2.0.1 "Polishing the King" adds three languages and removes the King skin's aura: the 883 runs gave identical numbers to v2.0.0 and the Expedition robot replayed all 258 runs identically (median winning run 5 min 23 s). Since v2.0.1 the Expedition robot is part of the checks before every release, with a warning if winning runs stop lasting 5-7 minutes.

v2.0.0 "Roguelite and boss" adds the Expedition and the Bat King without touching the other modes: the same 883 runs gave identical numbers to v1.9.4, with no blocks and no warnings. A second robot (`node tools/balance/expedition.js`) played 258 Expedition runs, with random card choices or always choosing pacts:

| Expedition | Reach the King | Win | Median winning run |
| --- | --- | --- | --- |
| Beginner | 0% | 0% | - |
| Average | 23% | 17% | 5 min 44 s |
| Expert | 88% | 88% | 5 min 21 s |
| Perfect | 100% | 100% | 5 min 22 s |

The King fight lasts about 1.5 minutes (phase 2 about 30 seconds). Pacts are a real risk: the expert wins 96% of the runs without pacts and 71% when always choosing them. No death without escape, and the same Expedition plays identically at 30, 60 and 144 Hz. In boss Practice the expert and average robots win about 75% of the fights in both phases. A real player also spends some seconds on the two card choices, so a win should take about 5.5-6 minutes.

v1.9.4 "Modular code" splits the game code into small files and makes the Dash official (on by default, 5-second cooldown). The robot does not use the Dash, and the same 883 runs gave identical numbers to v1.9.3, with no blocks and no warnings: the new code plays exactly like the old one. A separate study (`tools/balance/dash-study.js`, 40 runs per profile, a robot that dashes only when a bat is about to hit) measured the Dash itself:

| Median Classic run | No Dash | Dash every 1.5 s (v1.9.3) | Dash every 5 s (v1.9.4) |
| --- | --- | --- | --- |
| Beginner | 61 s | 75 s | 82 s |
| Average | 138 s | 103 s | 157 s |
| Expert | 702 s | 157 s | 352 s |

With 5 seconds the Dash helps beginners and average players without making the game trivial. The expert numbers show a limit of the study robot, which dashes even when walking away was better; a real player can choose not to.

v1.9.3 "Progression" adds titles, next goals, the Rainbow skin and a Social page, none of which change the game. The robot played the same 883 runs on v1.9.2 and on v1.9.3 and every number came out identical, with no blocks and no warnings.

v1.9.2 "Experimental Dash" adds two scenery-only zones (Fire and Ice), so Night and Storm now come back every five stages instead of every three. The robot does not use the Dash (it is off by default). Beginners are unaffected (stages 1-3 did not change) and the average profile is almost the same, but long runs are easier: the report has one warning, the expert's median run went from 571 to 725 seconds (+27%). No blocks, no deaths without escape, and the Daily is still the same at 30, 60 and 144 Hz.

v1.9.1 "Practice & Perfect Dodge" adds a separate Practice mode and a Perfect Dodge message that gives the same points as a near-miss. The robot played the same 883 runs on v1.9.0 and on v1.9.1 and every number came out identical, with no blocks and no warnings.

v1.9.0 "Neon Restyle" only changes the look. The robot played the same 883 runs on v1.8.3 and on v1.9.0 and every number came out identical, with no blocks and no warnings.

v1.8.3 "Feedback and HUD" only changes what you see and hear. The robot played the same 883 runs on v1.8.2 and on v1.8.3 and every number came out identical, with no blocks and no warnings: the new feedback does not change the game.


v1.8.2 "Fair Play" makes Classic and Daily fairer in the first stages. The report has one warning: the average profile's runs are 44% longer than in v1.8.1. This was the goal (it brings the average player back to about the v1.7.2 level), so it did not block the release. Expert runs are a little shorter (median stage 27 to 25), and the Checker wave is still hard for beginners. Time Attack and Zen are unchanged.

## Limits
- The robot's skill levels are assumptions about human reflexes: comparisons between versions are more reliable than the absolute numbers.
- It plays with mouse or touch, not with the keyboard, and it never uses the Dash (the Dash has its own study, see v1.9.4 above). The main report does not include the Expedition, which has its own robot (see v2.0.0 above).
- It cannot tell whether the game is fun or easy to understand: feedback from real players is always welcome.

## Run it yourself
In the project folder: `npm run balance` (about 10 minutes) or `npm run balance:quick` (about 2 minutes). For the Expedition: `node tools/balance/expedition.js` (about 6 minutes, `--quick` for about 1 minute).
