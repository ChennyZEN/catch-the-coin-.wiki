Every released version, newest first. Each release on GitHub also has its own notes in [Releases](https://github.com/ChennyZEN/catch-the-coin-/releases).

## v2.1.0 - Expedition for everyone (22 December 2026)
- **Resume a run:** the Expedition saves itself at every card choice, right after it and before the King. START in Expedition now opens a screen with RESUME RUN, the level and NEW RUN; the card screen has SAVE AND QUIT (see [[Expedition]])
- **Explorer:** a gentler level for new players, with shorter stages, a shield at every stage and a weaker King. It has its own best score and does not give the King's rewards
- **Ascension I-V:** five harder levels, unlocked one at a time after beating the King. Each adds a curse to the previous ones and gives a title
- Cards: Light Feet and the Pact of Haste now also work at top speed (before, they did nothing from about the 79th coin). The Pact of Haste brings objects exactly 15% more often, the Pact of Greed gives exactly +50% points, the coin trail of a wave falls together with its row, and the Spare Shield also works when the King fight begins
- Hits: when several things touch you at the same instant, the result no longer depends on their order. A shield stops one hit, and a deadly hit beats a coin caught at the same instant, also the King's last one
- A and D no longer stay pressed if you release Shift or use Caps Lock while moving
- Saves: importing a save with a broken record is refused before anything is written; a broken record in your save is recovered on its own, without losing the others
- Links such as `?ref=latest` no longer switch on the test mode by accident, and test sessions never touch your real progress
- Classic, Daily, Time Attack, Zen and Practice play as in v2.0.1: the same fixed-seed runs are identical frame by frame. The balance robot (883 runs) and the Expedition robot (258 runs) found no blocks

## v2.0.1 - Polishing the King (19 December 2026)
- Three new languages: **Spanish, German and French**. The game starts in your browser's language (English if it is not one of the five) and you can change it in Settings, where the five languages now sit on one row
- At the top of the boss fight the King's name is shorter, so it never overlaps your score in the longer languages. Save warnings are translated too
- King skin: the black smoke aura around your character is gone, for a cleaner look. The red outline, crown, red eyes and cape stay; the Bat King keeps his own aura
- Boss music credits: "The Hollow Protocol" (phase 1) and "The Hollow Protocol (Corrupted)" (phase 2)
- No gameplay changes: the same fixed-seed runs are identical to v2.0.0 frame by frame, the balance robot gave identical results in all 883 runs and the Expedition robot in all 258 runs

## v2.0.0 - Roguelite and boss (19 December 2026)
- New mode **Expedition** (roguelite, key 5 in the menu): 3 sectors of 3 stages, 25 coins per stage with the Classic difficulty stage by stage, then the boss. A winning run lasts about 5-7 minutes. Own seed for every run, own record and statistics, no Dash (see [[Expedition]])
- After sectors 1 and 2 you pick 1 card out of 3, kept for the whole run: 10 gifts, 1 rare card (Last Breath) and 5 pacts with a curse (Greed, Blood, Shadow, Haste, Storm). Fixed limits keep every combination fair
- The first boss, **the Bat King**: coins are your weapon (1 point, golden coins 3), 120 points. Volley, swarm and dive attacks, each announced with name, icon and shape, and a safe window full of coins after every 2 attacks
- Phase 2 below 25%: a 3-second pause, faster attacks, double dives, and the King corrupts the interface, the coins, the background and his own music, keeping the same melody
- Boss arena: a gothic castle seen from outside, with rain, red fog and constant lightning. Two new horror tracks by ChennyZEN (made with Google Lyria 4), one per phase; phase 2 picks up at the same point of the song
- Bat King in Practice (phase 1 or 2) with a 5-step tutorial; short hints the first time you meet him in the Expedition
- Rewards: King skin (first win), 3 Expedition titles (Regicide, Pactbound, Bane of the King), achievement The King Has Fallen, 4 Codex cards (27 in total), +100 XP per win. The Wardrobe achievement now also needs the King skin; Explorer needs 14 Codex cards instead of 12. If you already had them, you keep them
- Accessibility: new Boss effects option (Full / Reduced); Reduce motion and Quality on Low also tone down flashes, tears and glitches
- Classic, Daily, Time Attack, Zen and Practice play exactly as in v1.9.4: the same fixed-seed runs replayed frame by frame are identical, and the balance robot gave identical results in all 883 runs. A new Expedition robot played 258 runs: no impossible deaths, and the same run at 30, 60 and 144 Hz
- Your saves carry over and keep the new Expedition data even if you go back to v1.9.4 and return

## v1.9.4 - Modular code (18 December 2026)
- The Dash is no longer experimental: it is on by default in Classic, Daily and Practice (not Time Attack and Zen). You can still turn it off in Settings > Graphics & accessibility, and the game remembers your choice
- Dash cooldown 1.5 s -> 5 s, so it is a move to save the run, not something to spam. The sprint is unchanged: 110 pixels in 0.09 s, no invincibility
- Players who had the old default (off) get the Dash on once; imported saves from v1.9.3 or older do the same
- Smaller DASH button on touch screens: about 45 pixels instead of 59, closer to the edge, almost transparent and without glow (never smaller than 44 pixels; fully visible with high contrast)
- Under the hood: the game code is split from one big file into 25 small files (`src/`), loaded in a fixed order. Every step was checked by replaying the same fixed-seed runs frame by frame (state, drawing and saves): identical to v1.9.3
- The balance robot gave identical results to v1.9.3 in all 883 runs (it does not use the Dash). A separate robot study measured the Dash: with 5 s, beginners last about 34% longer and average players about 14% longer

## v1.9.3 - Progression (17 December 2026)
- New "Next goals" section in Progress: next skin (total coins), next title (level), achievements and Codex, each with a progress bar
- The end-of-run summary shows your closest next goal, for example "Next: Skin Rainbow 2450/3000"
- Level titles (cosmetic): Rookie 1, Collector 5, Coin hunter 10, Dodger 15, Acrobat 20, Legend 25, Champion 35, Coin master 50. They come from your level and are not saved, so they can never be given twice; "New title" appears in the run that crosses a threshold
- New skin "Rainbow", unlocked at 3000 total coins: it changes colour every second of a run through the game's palette (red, orange, gold, green, cyan, violet, pink) and stops in pause
- The Wardrobe achievement now also needs the Rainbow skin; if you already had it, you keep it
- New SOCIAL page in Settings with a link to the author's Instagram (@fknclemmy), opened in a new tab
- Practice still gives no XP, titles or skins. No changes to rules, scoring or difficulty: the balance robot gave identical results to v1.9.2 in all 883 runs. Nothing new is written to your save

## v1.9.2 - Experimental Dash (16 December 2026)
- New option DASH (EXPERIMENTAL) in Settings > Graphics & accessibility, off by default
- With the option on, in Classic, Daily and Practice: a 110-pixel sprint in the direction you are moving (or the last direction you moved), then a 1.5-second cooldown. Keys W, Up arrow or X; a round DASH button on touch screens. Holding the key does not dash again
- No invincibility: collisions are checked along the whole dash, so you can't pass through bats. A bat passed during a dash never counts as a Perfect Dodge. Time Attack and Zen have no Dash
- A ring at the top left shows the cooldown and reads DASH when it is ready
- Two new zones after the Storm: Fire (stage 4: lava glow, rising embers) and Ice (stage 5: snow, icicles). They only change the scenery. The loop now starts again from the Cave after stage 5, so Night and Storm come back every five stages instead of every three
- Two new Codex cards (23 in total)
- New final skin "Neon", unlocked at 2000 total coins, with a soft neon glow in game
- Main menu: START is now right under the title, with record, progress, modes and the other buttons below
- Difficulty curve, waves, power-ups and hitboxes are unchanged. Because Night and Storm appear less often, long runs are a little easier: the expert robot's median run went from 571 to 725 seconds

## v1.9.1 - Practice & Perfect Dodge (15 December 2026)
- New PRACTICE screen from the main menu: choose one of the six waves and a stage (from the first stage where that wave appears in Classic, up to stage 20)
- The wave repeats with the same seed every time; NEW SEED gives another version of it. Speed and hitboxes are the same as in Classic at that stage
- In Practice only the chosen wave falls (no random bats, power-ups or Fever); one hit ends the session with a summary; Esc then EXIT for a quick exit
- Practice never changes records, XP, levels, missions, achievements, skins, Codex, stats or the Daily Challenge
- Perfect Dodge: a bat that passes completely within 6 pixels of your hitbox, without touching you, shows "PERFECT DODGE!" with a ring and its own sound. In Classic, Daily and Time Attack it replaces the "CLOSE!" text and gives exactly the same near-miss points; in Practice it gives no points and is counted at the top
- New gameplay track "Neon Overdrive" (by ChennyZEN, made with Google Lyria 4): during a run it alternates with "Enchanted Tiki 86"; both are cached for offline play
- Main menu: the four modes are in one column with smaller text, and the whole menu fits on phones (portrait and landscape) and PC; the "Catch the Coin" title no longer bounces, the coin keeps spinning
- No changes to rules, scoring or difficulty: the balance robot gave identical results to v1.9.0 in all 883 runs

## v1.9.0 - Neon Restyle (15 December 2026)
- Menus, settings, graphics & accessibility, saves, pause and game over share one neon style: dark buttons with a neon outline, same colours, spacing and titles
- New font Exo 2 (SIL Open Font License), included in the game and in the offline cache
- Selected mode, language, skin or Codex card: gold border plus a gold bar underneath (visible without colours)
- One keyboard focus style for buttons, cards, sliders and text boxes
- Neon glow on the score, stage banner, FEVER and countdown; danger warnings without glow
- Neon border around the field and a faint, still neon floor at the bottom (one colour per biome)
- Quality on Low and High contrast switch off all glows and the neon floor
- Button texts are now all in capitals
- No changes to rules, scoring or difficulty: the balance robot gave identical results to v1.8.3 in all 883 runs

## v1.8.3 - Feedback and HUD (14 December 2026)
- Coins caught within 0.3 seconds of each other add up in a single "+N (xN)" text
- Sparks and rings are drawn under the bats; a score text over a bat becomes transparent
- Last 2 seconds of Magnet, Slow-Mo and Fever: the icon ring and timer blink white and one soft sound plays (silent with sound off); a short message shows when the bonus ends
- Wave and wind warnings show a danger icon; achievement, skin and tip messages wait until the warning ends
- The current stage is always visible: centre top in Classic and Daily, under the timer in Time Attack and Zen
- The safe-path arrow of a wave is no longer hidden by the HUD icons
- With "Reduce motion" in your system, warnings and timers do not blink and texts do not float
- No changes to rules, scoring or difficulty: the balance robot gave identical results to v1.8.2 in all 883 runs

## v1.8.2 - Fair Play (13 December 2026)
- Classic and Daily only: objects start 0.18 seconds farther apart; the extra time shrinks with each coin and ends at 40 coins
- Wave warning lasts 1.8 seconds up to stage 5 (1.6 after); no new random objects during the warning up to stage 9
- Stairs keeps its wide corridor up to stage 6; the narrow path starts at stage 7
- Bat chance rises gradually from 53% at stage 6 to 60% at stage 10; bat hitbox grows from 62% at stage 5 to 70% at stage 10
- Checker appears from stage 8; up to stage 13 no random objects during its warning and rows, and rows start 0.5 seconds apart, back to 0.42 seconds at stage 14
- Time Attack and Zen unchanged; saves, scores, settings and unlocks are kept
- The same Daily date can give a different run than in older versions

## v1.8.1 - Stability First (12 December 2026)
- Saves: warning and no overwrite when another tab has newer progress; one backup before every reset or import, with PREVIEW BACKUP; failed imports are undone; damaged saves are recovered from the previous copy
- Keyboard: Enter and Space press the selected button; arrow keys work on the volume and sensitivity sliders; game keys keep working after using a slider
- Automatic pause when the game loses focus (also during the countdown); movement stops on resume
- Web app: an interrupted download no longer activates a half-downloaded version; offline music supports more kinds of requests
- No changes to rules, scoring or difficulty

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

## v1.7.1 - Your progress (28 November 2026)
- Player level and XP: every finished run earns XP (shown in the menu and on Game Over)
- 3 daily missions (easy, medium, hard) with a day streak
- History of your last 20 games, with averages and a "Copy data" button
- 10 new achievements (25 in total)
- New Progress screen

## v1.7.0 - Polish and offline play (25 November 2026)
- Near-miss bonus: pass close to a bat without touching it for points (and extra time in Time Attack)
- Fever: build the bar with coins and near-misses for double points and a stronger magnet
- Biome rules: Night limits your vision, Storm brings wind gusts
- Six hand-designed wave patterns with a guaranteed safe path and a coin trail
- New difficulty curve: a gentler start, then rising pressure and breathers after each wave
- Hit-stop and a shattering death for more impact
- 4 new achievements (15 in total) and new stats
- Saves now have a version number and an automatic backup before migrating

## v1.6.1 (23 November 2026)
- Windows version (.exe): a portable app, no installation needed

## v1.6.0 (22 November 2026)
- Installable app (PWA) with offline play, available on the GitHub Pages version
- Smoother controls: the character now accelerates and brakes softly
- Adaptive quality: fewer effects on slow devices
- New animations for the player, coins, golden coin, bats, power-ups and menus
- "Install app" button in Settings

## v1.5.0 - Skins and Customize (21 November 2026)
- Unlockable character skins with a new Customize screen (Green at 500 total coins, Pink at 1000)
- New "Wardrobe" achievement (11 achievements in total)
- Skins unlocked are shown in Stats and announced in-game

## v1.4.1 - Cleaner menu (21 November 2026)
- Cleaner main menu: the on-screen controls moved to How to Play and the credits to Settings
- New menu artwork with the player, coins, a golden coin, bats and the three power-ups
- The title now reads just "Catch the Coin"
- No gameplay changes

## v1.4.0 - Game modes, stats and achievements (19 November 2026)
- Four game modes: Classic, Daily Challenge, Time Attack and Zen (keys 1-4 in the menu)
- Statistics with a record for each mode, and 10 achievements with in-game notifications
- New How to Play, Stats and Settings screens (volumes, sound, language, reset data)
- English and Italian interface, picked from the browser

## v1.3.0 - Power-ups, combos and waves (18 November 2026)
- Power-ups: shield, magnet and slow-mo
- Rare golden coin worth 5 points, and a combo multiplier up to x5
- Zig-zag and fast bats, with a warning mark before they enter
- Stages every 25 coins with themed backgrounds (Cave, Night, Storm) and warning waves that always leave a free lane
- Difficulty scales with the coins you catch; records from older versions are not comparable

## v1.2.0 - Game feel (18 November 2026)
- Particles, "+1" popups, screen shake and a flash on death
- Smaller hitboxes and a "safe lane" rule for bat spawns
- Music and SFX volume sliders, mute key and saved settings
- 3-2-1 countdown and light animations

## v1.1.0 (16 November 2026)
- Rebalanced difficulty: faster player and falling objects, more bats
- English interface, new main menu and cover

## v1.0.0
- First public release

---
Detailed release notes (from v1.3.0) are in the [release-notes](https://github.com/ChennyZEN/catch-the-coin-/tree/main/release-notes) folder.
