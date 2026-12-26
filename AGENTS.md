# Working on Waypoints

- Bump `version` in `spindle.json` only for changes that ship to users, meaning changes to the built `dist/` files or to `spindle.json` itself. Use a patch bump for fixes and small changes and a minor bump for features, and keep `package.json` in step.
- Don't bump the version for anything else, such as edits to the README, this file, tests, or workflows. Every new version publishes a release for Illarin to import.
- Lumiverse doesn't use the version to notice updates; it compares commits on `main`. It uses the version to decide whether an open page reloads the extension, so a shipped change needs a bump to reach pages that are already open.
- Run `bun run typecheck`, `bun test`, and `bun run build` before committing; the built `dist/` files are committed.
- Pushing a new `spindle.json` version to `main` publishes a GitHub release (`.github/workflows/release.yml`). Add release notes with every version bump, as described below.

## Release notes

`.github/release-notes/` holds one file per version, named `vX.Y.Z.md`. The workflow publishes the file that matches the version in `spindle.json` as the release's description. If no file matches exactly, GitHub generates the notes instead.

With every version bump, in the same commit:

1. Create a new file named after the new version, for example `.github/release-notes/v1.8.0.md`. Leave the files for earlier versions as they are; they are kept for historical context.
2. Describe only what changed since the last released version. To find it, list the tags with `git ls-remote --tags origin`. If an earlier version has a notes file but no tag, it was never released, so include its changes in the new file too.
3. End with a "Full changelog" link that compares the last released tag with the new one: `https://github.com/ajrc0re/LumiverseWaypoints/compare/vOLD...vNEW`.

Write the notes for people who use Waypoints, not for developers:

- Start with one or two sentences on what matters most in the release.
- Then use only the sections that apply, in this order: `## New features`, `## Changes and fixes`, `## Upgrading`.
- Describe what people can now do or what they will notice, using the names shown in the app. Leave out code names, refactors, tests, and changes that only affect the repository.
- Under `## Upgrading`, list anything people must do, and any default or behavior that changed.
- If nothing changed for users, say so in one sentence.
- Leave out the version as a heading, because the workflow already sets the release title to "Waypoints vX.Y.Z".
