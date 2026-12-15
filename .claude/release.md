# ThorHUD-GTAIV release procedures

Read by the global `ship-it`, `hotfix-it` and `install-release` skills. Each section is this project's full procedure for that command; the skills' "Never" rules still apply.

## Ship it

Ask the two gating questions first, then run the whole sequence.

### 0. Ask (both, every time)

- **Major, minor or patch?** Bump that semver segment. Skip only if the user spelled it out in this same message.
- **Append or clear release notes?** Mandatory on every ship it, even if notes were already drafted or committed earlier in the session ("I already drafted v0.5.0 notes" is not a skip: clear is still a live option). Default append. Skip only if the user said *append* or *clear* in this same message.

### 1. context.md

Append a session entry under a new dated heading (see the session-continuity protocol in CLAUDE.md; keep only the last 3 dated entries).

### 2. Release notes

Follow the `release-notes` skill and the `## Release notes` block in CLAUDE.md. Prepend a new `## v<new>` section (append) or replace the file (clear), covering the user-visible changes since the last tag, in the chatty lower-case voice already there.

**ASI self-check (don't ask, answer it yourself):** does this release change anything under `asi/` or `asi-v/` since the last tag? `git diff --name-only v<prev>..HEAD -- asi asi-v`, plus uncommitted changes about to be committed. If yes, always, the FIRST bullet of the new section is a `NOTE:` telling players to download the latest `.asi` files from the release assets and drop them next to the game's exe (`ThorBridge.asi` next to `GTAIV.exe`, `ThorBridgeV.asi` next to `GTA5.exe`). The APK update alone doesn't pick up ASI changes.

### 3. Version

Check `git tag -l --sort=-v:refname` so the new version isn't already tagged. Bump `versionCode` (+1) and `versionName` (the chosen segment) in `app/build.gradle.kts`.

### 4. Commit (two kinds, in order)

1. Feature/fix commits as needed.
2. `chore: <new> / versionCode <N> + <one-line note>` with the bump and release notes.

Stage by explicit path. Don't bundle `CLAUDE.md` or other doc edits into the chore commit unless the user asked. `context.md` is gitignored.

### 5. Push and tag

```sh
git push origin main
git tag v<new> && git push origin v<new>
```

The tag fires the signed release in `.github/workflows/build.yml`. Watch it (`gh run watch`) and report the release URL or the failure.

## Hotfix it

The release keeps its version and tag. No release-notes edit.

### 0. Which version?

Ask: **newest or a specific tag?** Default newest (`git tag -l --sort=-v:refname | head -1`). Skip the ask if the user named a tag in this message ("hotfix v0.9.0") or said "hotfix new" / "hotfix newest".

### 1. Rebuild only what changed

- **APK:**
  ```sh
  KEYSTORE_PATH="<keystore path from CLAUDE.local.md>" \
  KEYSTORE_PASSWORD="$(cat "<password file from CLAUDE.local.md>")" \
  ./gradlew :app:assembleRelease
  ```
  Upload it as `GTC-release.apk` (the release's expected name, not `app-release.apk`).
- **IV plugin:** `cmake --build asi/build`, upload `asi/build/ThorBridge.asi`.
- **V plugin:** build `asi-v/` the same way, upload `asi-v/build/ThorBridgeV.asi`.

### 2. Upload

`gh release upload v<ver> <file> --clobber` for each rebuilt artifact (`--clobber` is required). Verify the swapped file's timestamp moved and the others didn't:
```sh
gh release view v<ver> --json assets --jq '.assets[] | "\(.name) \(.size) \(.updatedAt)"'
```

### 3. Check the Thor

`adb devices | grep 114202`. If online, install the rebuilt release APK (`adb -s 114202 install -r app/build/outputs/apk/release/app-release.apk`) and launch `jr.brian.thorhud/.MainActivity` so the user can look right away. If not connected, skip silently.

### 4. Commit the source

Commit to `main` so the repo matches the shipped artifact (`fix(...): ...`, body mentions "quiet hotfix on v<ver>"), stage by explicit path, `git push origin main`. **Never** `git tag`: reusing the existing tag is the point.

### 5. context.md

Append a short entry in the running thread: the hotfix on v<ver>, what moved, no tag cut.

## Install release

1. **Debug or release?** Ask, default debug. Skip the ask only if the user said "install debug" or "install release" in this message.
2. **Debug** (fast, `.debug` app id):
   ```sh
   ./gradlew :app:assembleDebug && \
   adb -s 114202 install -r app/build/outputs/apk/debug/app-debug.apk && \
   adb -s 114202 shell am start -n jr.brian.thorhud.debug/jr.brian.thorhud.MainActivity
   ```
3. **Release** (R8 + resource shrink, slower; the reason to pick it is proving the shipped build still works, since R8 can hide bugs):
   ```sh
   KEYSTORE_PATH="<keystore path from CLAUDE.local.md>" \
   KEYSTORE_PASSWORD="$(cat "<password file from CLAUDE.local.md>")" \
   ./gradlew :app:assembleRelease && \
   adb -s 114202 install -r app/build/outputs/apk/release/app-release.apk && \
   adb -s 114202 shell am start -n jr.brian.thorhud/.MainActivity
   ```
4. To check layout instead of guessing, screencap the bottom display and read the PNG:
   `adb -s 114202 exec-out screencap -d 4630946482288158084 -p > <scratchpad>/x.png`.
5. Signature mismatch: stop and ask. Never uninstall.
