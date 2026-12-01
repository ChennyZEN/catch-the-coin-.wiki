# Wiki GitHub completa - v1.8.0

Per ogni pagina: su GitHub apri Wiki, entra nella pagina, Edit, cancella tutto il testo e incolla quello tra le righe `=====`. Per "Balance reports" usa New Page con quel titolo. Il titolo della pagina non va incollato: GitHub lo prende dal nome della pagina.

Ordine: Home, How-to-Play, Game-Modes, Game-Mechanics, Codex, Skins, Settings, Saves, Install as an App, Balance reports, Changelog, Roadmap, Release-Process.

---

## Home

=====
# Catch the Coin

A one-life arcade game by ChennyZEN: catch the coins, dodge the bats, and survive as the game speeds up.

- **Play in the browser:** https://chennyzen.itch.io/catch-the-coin
- **Install the web app (works offline):** https://chennyzen.github.io/catch-the-coin-/
- **Windows app (.exe, no installation):** [Releases](https://github.com/ChennyZEN/catch-the-coin-/releases)

**Current version: v1.8.0 "Foundations"** (1 December 2026)

## What's new in v1.8.0
- Full screen on PC, phones and the Windows app
- A bigger, sharper playing field that fills your screen
- Ground marks that show where a bat is about to land
- Balance tuned with a robot player and hundreds of simulated runs
- The same Daily Challenge on every screen, at any refresh rate

## Pages
- [[How to Play|How-to-Play]]
- [[Game Modes|Game-Modes]]
- [[Game Mechanics|Game-Mechanics]]
- [[Codex]]
- [[Skins]]
- [[Settings]]
- [[Saves]]
- [[Install as an App]]
- [[Balance reports]]
- [[Changelog]]
- [[Roadmap]]
- [[Release Process|Release-Process]]

## Feedback
Suggestions and bug reports are welcome in the comments on Itch.io or in [GitHub issues](https://github.com/ChennyZEN/catch-the-coin-/issues).

Source code released under the MIT license.
=====

---

## How-to-Play

=====
# How to Play

Move your character left and right at the bottom of the screen. Catch the coins, dodge the bats. In Classic you have **one life**: one bat ends the run, and the more coins you catch, the faster everything gets.

## Controls
| Action | Keyboard | Mouse / touch |
| --- | --- | --- |
| Move | Arrow keys or A / D | Move the mouse or drag your finger |
| Start / restart | Space or Enter | START button |
| Pause | P or Esc | Pause button (top right) |
| Mute | M | Settings |
| Choose a mode | 1-4 in the menu | Mode buttons |
| Full screen | F | Full screen button (top right) |
| Back | Esc | BACK button |

## What falls from the sky
| Object | Effect |
| --- | --- |
| Coin | +1 point, multiplied by your combo |
| Golden coin | +5 points |
| Bat | Ends the run (in Time Attack it costs 5 seconds) |
| Zig-zag bat | Weaves left and right as it falls |
| Fast bat | Falls much faster; a red "!" mark warns you before it drops |
| Shield | Absorbs one bat |
| Magnet | Pulls coins towards you for 6 seconds |
| Slow-mo | Slows everything down for 5 seconds |

## Tips
- **Follow the coin trail during waves:** every wave has a guaranteed safe path, and the coins show it.
- **Watch the ground:** when a bat is less than a second away, a glowing mark on the ground shows where it will land. The colour matches the bat.
- **Near-misses pay:** passing close to a bat without touching it gives bonus points and fills the Fever bar.
- **Every death can be avoided:** the balance robot checks this before every release (see [[Balance reports]]).

## Full screen
- **PC:** press F, or the full screen button in the top-right corner (menu, pause and Game Over).
- **Phones and tablets:** the game goes full screen when you press START. You can turn this off in [[Settings]] ("Auto full screen").
- **Windows app:** opens in full screen; press F to switch to a window.
- **iPhone:** Safari does not allow full screen for web pages. Use Share > Add to Home Screen (see [[Install as an App]]).

The playing field keeps the same 3:4 shape on every screen, so nobody gets an advantage from a wider display. Around it, the scenery of the current stage continues in darker colours.

## New players
The first time you open the game, a short welcome tour explains the basics. You can replay it from How to Play > WELCOME TOUR. During a run, a short tip appears the first time you meet something new.

## HUD
- Top left: score, and round icons for active power-ups, Fever and your combo. The ring around each icon empties as its time runs out; for the combo it fills up towards the next multiplier.
- Top right: speed and the pause button.
- The Fever bar fills up at the top of the screen.
=====

---

## Game-Modes

=====
# Game Modes

Choose the mode in the main menu (or press 1-4). Each mode keeps its own record.

| Mode | Rules |
| --- | --- |
| **Classic** | One life. Everything gets faster as you catch coins. |
| **Daily** | Like Classic, but with the same run for everyone on the same day. |
| **Time Attack** | 60 seconds. Each bat costs 5 seconds instead of ending the run. |
| **Zen** | 90 relaxed seconds. No bats, just coins. |

## Classic
The main mode. One bat ends the run. Every 20 coins a new stage begins, with a warning wave and a new zone. A beginner's run usually lasts about a minute; good players can go on for many minutes.

## Daily Challenge
- The objects, waves and power-ups come from a seed based on the date, so everyone plays the same run that day.
- Biome effects (Night and Storm) are always on.
- Graphics and accessibility options never change the run.
- Since v1.8.0 the run is also the same on every screen (30, 60 or 144 Hz).

## Time Attack
- You have 60 seconds.
- A bat takes away 5 seconds, then you are invulnerable for 1 second.
- Each near-miss gives you half a second back (up to 99 seconds on the clock).

## Zen
- 90 seconds, no bats.
- More golden coins, and the game speeds up at half the rate.
- Coins give half the XP of the other modes.
- Biome effects are always off.
=====

---

## Game-Mechanics

=====
# Game Mechanics

## Speed and stages
- Every coin you catch makes the objects fall a little faster and your character move a little faster (up to a limit).
- Every **20 coins** a new stage begins: a banner shows its number, and a warning wave starts.
- The game gets busier too: objects arrive more often, and more of them are bats. After stage 5 the pressure keeps rising, but more slowly.
- In the first five stages the bats' hitbox is a little smaller, so near misses by a few pixels are forgiven while you learn.

## Bats
| Bat | From stage | Behaviour |
| --- | --- | --- |
| Bat | 1 | Falls straight down |
| Zig-zag bat | 2 | Weaves left and right |
| Fast bat | 3 | Falls 1.6 times faster. A red "!" mark appears first; when the game is very fast, the warning lasts longer |

New bats never close every gap at once: there is always a safe lane.

## Waves
At the start of each stage (from stage 2), "WARNING: WAVE" and the wave's name appear, then a hand-designed pattern of bats falls in rows. Every wave has a guaranteed safe path, shown by a trail of coins. After a wave, you get a short break without bats.

| Wave | From stage |
| --- | --- |
| Wall | 2 |
| Stairs | 2 |
| Arrow | 2 |
| Snake | 4 |
| Pincer | 4 |
| Checker | 6 |

The rows get closer together in later stages.

## Combo
Catch coins without missing one:
- 5 in a row: x2
- then up to **x5** at 20 in a row

Missing a coin resets the combo.

## Near-miss
Pass close to a bat (within a few pixels) without touching it: +2 points, more if you chain near-misses quickly. Near-misses fill the Fever bar, and in Time Attack they give back half a second.

## Fever
Coins, golden coins and near-misses fill the Fever bar at the top of the screen. When it is full, Fever starts for 7 seconds: double points, a stronger magnet and more objects. Missing coins drains the bar a little.

## Power-ups
They appear after your first 5 coins.
- **Shield:** absorbs the next bat.
- **Magnet:** pulls nearby coins towards you for 6 seconds.
- **Slow-mo:** everything falls more slowly for 5 seconds.

## Zones (biomes)
The zone changes with each stage and cycles every three stages.

| Zone | Stages | Rule |
| --- | --- | --- |
| Cave | 1, 4, 7... | No special rule |
| Night | 2, 5, 8... | You only see clearly around your character; objects glow in the dark |
| Storm | 3, 6, 9... | Wind gusts push your character; arrows warn you a second before each gust |

Biome effects can be turned off in [[Settings]] (always on in the Daily, always off in Zen).

## Level, XP and missions
- Every finished run gives XP: 1 per coin, +2 per golden coin, 5 per stage reached, 1 every 2 near-misses (Zen coins give half).
- Level 1 to 2 needs 50 XP; each next level needs 25 XP more. The maximum level is 50.
- Every day you get 3 missions (easy, medium, hard) worth 30, 50 and 80 XP. Completing missions on consecutive days builds a streak.
- The Progress screen shows your level, missions, history of the last 20 games and averages.

## Achievements
27 achievements, from your first coin to level 25 and the full Codex. You can see them in Stats.
=====

---

## Codex

=====
# Codex

The Codex (How to Play > CODEX) collects 21 cards. Each card unlocks the first time you meet that thing in a run; until then it shows "???". Tap a card to read it.

| Group | Cards | Unlocks when |
| --- | --- | --- |
| Coins | Coin, Golden coin | You catch it |
| Bats | Bat, Zig-zag bat, Fast bat | It appears on screen |
| Power-ups | Shield, Magnet, Slow-mo | You catch it |
| Mechanics | Combo, Near-miss, Fever, Wind | First x2 combo, first near-miss, first Fever, first gust |
| Waves | Wall, Stairs, Arrow, Snake, Pincer, Checker | That wave starts (not in Zen) |
| Zones | Cave, Night, Storm | You reach that stage |

The first time a card unlocks during a run, a short tip appears at the top of the screen.

Two achievements are linked to the Codex: **Explorer** (half of the cards) and **Encyclopedia** (all 21).

Since v1.8.0 Snake and Pincer appear from stage 4 and Checker from stage 6, so those cards take a little longer to unlock.
=====

---

## Skins

=====
# Skins

Skins change your character's look. They never change the rules.

| Skin | How to unlock |
| --- | --- |
| Classic | Available from the start |
| Green | Catch 500 coins in total |
| Pink | Catch 1000 coins in total |

Coins from every mode count towards the total. Open **Customize** in the main menu to see your progress and choose a skin; a message appears in game when you unlock one.

Unlocking every skin gives the **Wardrobe** achievement.

More skins are planned (see [[Roadmap]]).
=====

---

## Settings

=====
# Settings

## Main settings
- **Sound** on/off (also M during a game), **music** and **SFX** volume
- **Biome effects:** Night and Storm rules on or off (always on in the Daily, always off in Zen)
- **Language:** English or Italian
- **Install app** (only on the web version, when the browser allows it; see [[Install as an App]])

## Graphics & Accessibility
| Option | Values | What it does |
| --- | --- | --- |
| Quality | Auto / High / Low | Auto lowers the effects on slow devices; High and Low force them. On Low, the area around the field is a plain colour |
| Screen shake | On / Reduced / Off | Shake and zoom on impacts. "Reduce motion" in your system turns them off anyway |
| Colorblind mode | On / Off | Zig-zag bats turn blue with a wave mark, fast bats turn orange |
| High contrast | On / Off | Darker background, outlined bats, bolder HUD text and buttons |
| Visual aids | On / Off | A glowing mark on the ground shows where a bat is about to land (on by default) |
| Auto full screen | On / Off | Phones and tablets only: full screen when you press START (on by default) |
| Sensitivity | 50% - 150% | How quickly the character follows the mouse or your finger (keyboard unchanged) |
| Vibration | On / Off | Short buzzes on phones that support it (not shown on PC) |

None of these options changes the rules: the Daily Challenge stays the same for everyone.

## Saves
Export, import and reset your progress: see [[Saves]].
=====

---

## Saves

=====
# Saves

Your progress (level, XP, stats, records, achievements, missions, history, Codex and settings) is saved in your browser. The Itch.io version, the web app and the Windows app each keep their own copy.

Use **Settings > Saves** to move it from one version to another.

## Export
Press **EXPORT PROGRESS**. The game:
- downloads a file named `catch-the-coin-save-YYYY-MM-DD.json` (where the browser allows downloads)
- shows a code starting with `CTC1:` and copies it to the clipboard when possible (otherwise select it and press Ctrl+C)

## Import
1. Open the other version of the game and go to Settings > Saves.
2. Paste the code in the box and press **IMPORT CODE**, or press **FROM FILE** and choose the exported file.
3. Check the preview (version, level, games, Classic record) and press **CONFIRM IMPORT** within 6 seconds.

The game reloads with the imported progress.

**Importing replaces the progress already in that version.** A backup of the old data is kept in the browser.

The game refuses files that are not Catch the Coin saves, saves from a newer version of the game, and files that are too big.

## Reset data
**RESET DATA** (press twice to confirm) deletes your progress in this version. Your settings are kept.

## Updates
Updating the game never deletes your progress. When the save format changes, the game makes an automatic backup first.
=====

---

## Install as an App

=====
# Install as an App

The web version on GitHub Pages can be installed as an app. It then opens in its own window (full screen on Android), works offline and updates itself.

**Link:** https://chennyzen.github.io/catch-the-coin-/

## PC (Chrome or Edge)
Open the link, then press **Install app** in Settings, or the install icon in the address bar.

## Android (Chrome)
Open the link, then press **Install app** in Settings, or menu (⋮) > Install app / Add to Home screen. The installed app opens in full screen.

## iPhone and iPad (Safari)
Open the link, tap **Share**, then **Add to Home Screen**. This is also the only way to play without the browser bar on iPhone, because Safari does not allow full screen for web pages.

## Windows app
If you prefer a classic program, download the portable `.exe` from [Releases](https://github.com/ChennyZEN/catch-the-coin-/releases) or from Itch.io. No installation needed: double-click to play. It opens in full screen; press F to switch to a window.

## Updates
The installed app checks for a new version when you open it and updates itself. The Windows app is updated by downloading the new `.exe`.

Each version (Itch.io, web app, Windows app) keeps its own progress: use [[Saves]] to move it.
=====

---

## Balance reports

=====
# Balance reports

Before every release, a robot player plays about 880 simulated runs of the real game with four skill levels (beginner, average, expert, perfect). It moves like a mouse or touch player, with human-like reaction times and mistakes. A second program checks every death and tells whether the bat could have been dodged.

A release is blocked if:
- a death had no possible escape (an impossible trap);
- the same Daily Challenge plays differently at 30, 60 and 144 Hz;
- a simulated run crashes.

Warnings (they do not block a release) point at things to tune later, for example a wave that is too deadly for beginners.

The reports are in the [balance-reports](https://github.com/ChennyZEN/catch-the-coin-/tree/main/balance-reports) folder, and each GitHub release has its report attached.

## v1.8.0 at a glance
| | v1.7.2 | v1.8.0 |
| --- | --- | --- |
| Beginner: median run | 61 s | 57 s |
| Expert: median stage | 27 | 27 |
| Expert deaths caused by fast bats | 49% | 35% |
| Deaths with no possible escape | 0 | 0 |
| Same Daily at 30/60/144 Hz | No | Yes |

## Limits
- The robot's skill levels are assumptions about human reflexes: comparisons between versions are more reliable than the absolute numbers.
- It plays with mouse or touch, not with the keyboard.
- It cannot tell whether the game is fun or easy to understand: feedback from real players is always welcome.

## Run it yourself
In the project folder: `npm run balance` (about 10 minutes) or `npm run balance:quick` (about 2 minutes).
=====

---

## Changelog

=====
# Changelog

## v1.8.0 - Foundations (1 December 2026)
- Full screen on PC, phones and the Windows app (F key, full screen button, automatic on START on touch devices)
- The playing field fills the screen, with sharper graphics; the stage scenery continues around it
- Ground marks show where a bat is about to land (Visual aids setting)
- Stage and wave titles higher and smaller; FEVER! shorter
- Balance tuned with the balance bot: slower start, smaller bat hitbox in stages 1-5, Snake and Checker one stage later, longer warning for fast bats late in the run, more items late in the run
- Fixed 240 Hz game logic: the Daily Challenge is the same on every screen
- Safe areas for phones with a notch; How to Play explains full screen on iPhone

## v1.7.2 - Welcome aboard (30 November 2026)
- Welcome tour on first launch, plus short tips the first time you meet something new
- Codex: 21 cards that unlock as you play
- New icon HUD: power-ups, Fever and combo show a circular timer
- Graphics & Accessibility settings: quality, screen shake, colorblind mode, high contrast, sensitivity, vibration
- Export and import your progress (file or code) between the Itch.io, web app and Windows versions
- 2 new achievements (27 in total)
- "Reset data" moved to Settings > Saves

## v1.7.1 - Your progress
- Player level and XP: every finished run earns XP (shown in the menu and on Game Over)
- 3 daily missions (easy, medium, hard) with a day streak
- History of your last 20 games, with averages and a "Copy data" button
- 10 new achievements (25 in total)
- New Progress screen

## v1.7.0
- Near-miss bonus: pass close to a bat without touching it for points (and extra time in Time Attack)
- Fever: build the bar with coins and near-misses for double points and a stronger magnet
- Biome rules: Night limits your vision, Storm brings wind gusts
- Six hand-designed wave patterns with a guaranteed safe path and a coin trail
- New difficulty curve: a gentler start, then rising pressure and breathers after each wave
- Hit-stop and a shattering death for more impact
- 4 new achievements (15 in total) and new stats
- Saves now have a version number and an automatic backup before migrating

## v1.6.1
- Windows version (.exe): a portable app, no installation needed

## v1.6.0
- Installable app (PWA) with offline play, available on the GitHub Pages version
- Smoother controls: the character now accelerates and brakes softly
- Adaptive quality: fewer effects on slow devices
- New animations for the player, coins, golden coin, bats, power-ups and menus
- "Install app" button in Settings

## v1.5.0
- Unlockable character skins with a new Customize screen (Green at 500 total coins, Pink at 1000)
- New "Wardrobe" achievement (11 achievements in total)
- Skins unlocked are shown in Stats and announced in-game

For older versions, see the [README](https://github.com/ChennyZEN/catch-the-coin-#version-history).
=====

---

## Roadmap

=====
# Roadmap

The goal is **version 2.0**, free on Steam and Google Play. Plans can change along the way; each version is released only when it is ready.

| Version | Focus |
| --- | --- |
| ~~1.8.0 Foundations~~ | Done: full screen, fixed-step game logic, balance bot and tuning |
| 1.8.1 Foundations 2 | Internal clean-up: code split into smaller files, one layer for input and saves, error log |
| 1.8.2 Challenge your friends | Share a result and challenge friends to beat it on the same run |
| 1.9.0 Art and audio | New graphics, more skins and new music |
| 1.9.1 PC and gamepad | Gamepad support and a better PC experience |
| 1.10 Content | More waves, zones and things to unlock |
| 1.11 Android | Android app (Google Play testing) |
| 1.12 Store-ready | Final polish, store pages and trailers |
| **2.0** | Release on Steam and Google Play |

Ideas and suggestions are welcome in [GitHub issues](https://github.com/ChennyZEN/catch-the-coin-/issues) or in the comments on Itch.io.
=====

---

## Release-Process

=====
# Release Process

How a new version is published. Everything after the tag is automatic.

## 1. Before the release
- `npm test`: all automatic tests must pass.
- `npm run balance`: the balance robot plays about 880 runs (about 10 minutes) and writes `balance-reports/vX.Y.Z.md` and `.json`. A report with a BLOCK stops the release (see [[Balance reports]]).
- `tools/check.ps1` (VS Code: Ctrl+Shift+B): checks files, version numbers, conflict markers, syntax, tests, and that the balance report exists, has no blocks and matches the current game files.
- The version number must match in `index.html` (label and `?v=`), `sw.js`, `package.json`, the README and `release-notes/vX.Y.Z.md`.

## 2. Commit and dry run
- Commit the changed files (listed one by one) and push to `main`.
- On GitHub: Actions > Release > **Run workflow**. This dry run checks everything and builds the zip and the exe without publishing anything.

## 3. Tag
```
git tag vX.Y.Z
git push origin vX.Y.Z
```

## 4. What the workflow does
**Job `release`** (Ubuntu):
1. Reads the version from `index.html` and checks that it matches the tag.
2. Checks that all files exist (with exact upper/lower case, like the Itch.io server) and that there are no conflict markers.
3. Runs the tests, checks the balance report, and runs a quick balance check on GitHub's machine.
4. Builds the game folder and `catch-the-coin-vX.Y.Z.zip`.
5. Creates the GitHub Release with the release notes, the zip and the balance report.
6. Uploads the game to Itch.io (HTML5 channel).

**Job `deploy-pages`:** publishes the web app on GitHub Pages.

**Job `exe`** (Windows): builds the portable `.exe` with Electron, adds it to the GitHub Release and uploads it to Itch.io (Windows channel).

## 5. After the release
- Itch.io devlog and description.
- Wiki update.
=====
