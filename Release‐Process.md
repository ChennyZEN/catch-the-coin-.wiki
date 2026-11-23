# Release Process

Releases are automated with GitHub Actions.

1. Change the version label in `index.html` (`<p class="version">vX.Y.Z</p>`).
2. Update the README version history and add `release-notes/vX.Y.Z.md`.
3. Test locally with Live Server (`?test` and `?debug` help).
4. Commit and push:
5. The workflow also publishes the game to GitHub Pages (https://chennyzen.github.io/catch-the-coin-/) and aligns the version in `sw.js`.
6. A Windows job builds the portable .exe, attaches it to the GitHub Release and pushes it to itch.io (channel `win`). It also keeps the unpacked app as a workflow artifact, for Steam.