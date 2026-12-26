# Working on Waypoints

- Bump `version` in `spindle.json` with every commit (patch for fixes and small changes, minor for features), and keep `package.json` in step. Lumiverse uses the manifest version to notice updates.
- Run `bun run typecheck`, `bun test`, and `bun run build` before committing; the built `dist/` files are committed.
- Pushing a new `spindle.json` version to `main` publishes a GitHub release (`.github/workflows/release.yml`). To write its notes yourself, add `.github/release-notes/vX.Y.Z.md` in the same push; otherwise GitHub generates them.
