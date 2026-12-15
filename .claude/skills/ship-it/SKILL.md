---
name: ship-it
description: Release ThorHUD (Grand Theft Companion). Use when the user says "ship it" or "ship". Asks the two gating questions, writes release notes, bumps the version, commits, pushes main, and tags v<new> to fire the signed release workflow.
---

# Ship it

Ask the two gating questions first, then run the whole sequence.

## 0. Ask (both, every time)

- **Major, minor or patch?** Bump that semver segment. Skip only if the user spelled it out in this same message.
- **Append or clear release notes?** Mandatory on every ship it, even if notes were already drafted or committed earlier in the session ("I already drafted v0.5.0 notes" is not a skip: clear is still a live option). Default append. Skip only if the user said *append* or *clear* in this same message.

## 1. context.md

Append a session entry under a new dated heading (see the session-continuity protocol in CLAUDE.md; keep only the last 3 dated entries).

## 2. Release notes

Follow the `release-notes` skill and the `## Release notes` block in CLAUDE.md. Prepend a new `## v<new>` section (append) or replace the file (clear), covering the user-visible changes since the last tag, in the chatty lower-case voice already there.

**ASI self-check (don't ask, answer it yourself):** does this release change anything under `asi/` or `asi-v/` since the last tag? `git diff --name-only v<prev>..HEAD -- asi asi-v`, plus uncommitted changes about to be committed. If yes, always, the FIRST bullet of the new section is a `NOTE:` telling players to download the latest `.asi` files from the release assets and drop them next to the game's exe (`ThorBridge.asi` next to `GTAIV.exe`, `ThorBridgeV.asi` next to `GTA5.exe`). The APK update alone doesn't pick up ASI changes.

## 3. Version

Check `git tag -l --sort=-v:refname` so the new version isn't already tagged. Bump `versionCode` (+1) and `versionName` (the chosen segment) in `app/build.gradle.kts`.

## 4. Commit (two kinds, in order)

1. Feature/fix commits as needed.
2. `chore: <new> / versionCode <N> + <one-line note>` with the bump and release notes.

Stage by explicit path. Don't bundle `CLAUDE.md` or other doc edits into the chore commit unless the user asked. `context.md` is gitignored.

## 5. Push and tag

```sh
git push origin main
git tag v<new> && git push origin v<new>
```

The tag fires the signed release in `.github/workflows/build.yml`. Watch it (`gh run watch`) and report the release URL or the failure.
