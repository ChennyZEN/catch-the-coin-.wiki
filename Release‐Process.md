# Release Process

Releases are automated with GitHub Actions.

1. Change the version label in `index.html` (`<p class="version">vX.Y.Z</p>`).
2. Update the README version history and add `release-notes/vX.Y.Z.md`.
3. Test locally with Live Server (`?test` and `?debug` help).
4. Commit and push: