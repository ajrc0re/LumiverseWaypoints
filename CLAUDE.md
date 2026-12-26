# Working on Waypoints

- Bump `version` in `spindle.json` with every commit (patch for fixes and small changes, minor for features), and keep `package.json` in step. Lumiverse uses the manifest version to notice updates.
- Run `bun run typecheck`, `bun test`, and `bun run build` before committing; the built `dist/` files are committed.
- Pushing a new `spindle.json` version to `main` publishes a GitHub release (`.github/workflows/release.yml`). Update the release notes with every version bump, as described below.

## Release notes

`.github/release-notes/` holds one file, named after the version in `spindle.json`: `vX.Y.Z.md`. The workflow publishes it as the release's description. If no file matches the version exactly, GitHub generates the notes instead.

With every version bump, in the same commit:

1. Rename the file to the new version, for example `git mv .github/release-notes/v1.7.2.md .github/release-notes/v1.8.0.md`.
2. Check whether the old version was released: look for its tag with `git ls-remote --tags origin`.
   - **Released:** replace the file's contents with notes for the new changes only.
   - **Not released:** keep the contents and add the new changes, so nothing unreleased is lost.
3. Update every version number and link in the file. The "Full changelog" link compares the last released tag with the new one: `https://github.com/ajrc0re/LumiverseWaypoints/compare/vOLD...vNEW`.

Write the notes for people who use Waypoints, not for developers:

- Start with one or two sentences on what matters most in the release.
- Then use only the sections that apply, in this order: `## New features`, `## Changes and fixes`, `## Upgrading`.
- Describe what people can now do or what they will notice, using the names shown in the app. Leave out code names, refactors, tests, and changes that only affect the repository.
- Under `## Upgrading`, list anything people must do, and any default or behavior that changed.
- If nothing changed for users, say so in one sentence.
- Leave out the version as a heading, because the workflow already sets the release title to "Waypoints vX.Y.Z".
