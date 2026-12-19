How a new version is published. Everything after the tag is automatic.

## 1. Before the release
- `npm test`: all automatic tests must pass.
- `npm run balance`: the balance robot plays about 880 runs (about 10 minutes) and writes `balance-reports/vX.Y.Z.md` and `.json`. A report with a BLOCK stops the release (see [[Balance reports]]).
- `tools/check.ps1` (VS Code: Ctrl+Shift+B): checks files, version numbers, conflict markers, syntax, tests, and that the balance report exists, has no blocks and matches the current game files.
- `node tools/balance/expedition.js` (required since v2.0.1): the Expedition robot plays 258 runs and the boss fight; a BLOCK stops the release, and a warning appears if the median winning run leaves 5-7 minutes. Its report is saved as `balance-reports/expedition-vX.Y.Z.md`.
- `node tools/trace.js --compare <folder of the previous version>` (since v1.9.4, for changes that must not change the game): replays fixed-seed runs on both versions and checks that state, drawing and saves are identical frame by frame.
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
2. Checks that all files exist (with exact upper/lower case, like the Itch.io server), including every script that `index.html` loads from `src/`, and that there are no conflict markers.
3. Runs the tests, checks the balance report, and runs a quick balance check on GitHub's machine.
4. Builds the game folder and `catch-the-coin-vX.Y.Z.zip`.
5. Creates the GitHub Release with the release notes, the zip and the balance report.
6. Uploads the game to Itch.io (HTML5 channel).

**Job `deploy-pages`:** publishes the web app on GitHub Pages.

**Job `exe`** (Windows): builds the portable `.exe` with Electron, adds it to the GitHub Release and uploads it to Itch.io (Windows channel).

## 5. After the release
- Itch.io devlog and description.
- Wiki update.
