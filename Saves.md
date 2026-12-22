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

**Importing replaces the progress already in that version.** A backup of the old data is kept on this device (see "Backup" below). If something goes wrong during the import, the game puts your previous progress back.

The game refuses files that are not Catch the Coin saves, saves from a newer version of the game, and files that are too big. Since v2.1.0 it also refuses a save with a broken record: a message names the record and nothing is changed.

## Reset data
**RESET DATA** (press twice to confirm) deletes your progress in this version. Your settings are kept.

## Backup
Before every reset or import, the game keeps **one** backup of your progress and settings on this device. To bring it back:
1. Go to Settings > Saves and press **PREVIEW BACKUP**.
2. Check the preview (level, games, Classic record) and press **CONFIRM IMPORT**.

The next reset or import replaces this backup. Changing the text in the box cancels a pending confirmation.

## Two tabs open
If you play in two tabs (or windows) at the same time, the older one shows a warning and does not save, so it can't overwrite the progress of the other. Runs played in different tabs are not merged: export your progress from the old tab if you want to keep it, then reload it.

## Damaged saves
If your progress can't be read, the game tries to load the previous copy it keeps on this device. Since v2.1.0, if only one record is broken, that record alone is recovered and all the others stay. Export important saves before clearing your browser data.

## Saved Expedition run
A suspended [[Expedition]] is kept apart from your progress: it is not in the exported file, and importing or resetting deletes it. After an update you can still resume it if the rules are compatible; otherwise it is ignored and your progress is not touched.

## Updates
Updating the game never deletes your progress. When the save format changes, the game makes an automatic backup first.

Since v2.0.0 the save also keeps your Expedition record and statistics (runs, sectors, boss fights, wins, best winning time). If you go back to an older version and then return, they are still there; only a selected King skin goes back to Classic in the older version. The same goes for the Explorer and Ascension data added in v2.1.0.
