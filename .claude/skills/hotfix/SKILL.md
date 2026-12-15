---
name: hotfix
description: Swap the APK or ASI artifacts on an existing ThorHUD GitHub release in place, with no version bump, no new tag and no release-notes edit. Use when the user says "hotfix", "hotfix new", "hotfix newest" or "hotfix v<ver>".
---

# Hotfix (quiet swap on an existing release)

The release keeps its version and tag. No release-notes edit.

## 0. Which version?

Ask: **newest or a specific tag?** Default newest (`git tag -l --sort=-v:refname | head -1`). Skip the ask if the user named a tag in this message ("hotfix v0.9.0") or said "hotfix new" / "hotfix newest".

## 1. Rebuild only what changed

- **APK:**
  ```sh
  KEYSTORE_PATH=~/keystores/GrandTheftCompanion-release.jks \
  KEYSTORE_PASSWORD="$(cat ~/keystores/GrandTheftCompanion-release.password)" \
  ./gradlew :app:assembleRelease
  ```
  Upload it as `GTC-release.apk` (the release's expected name, not `app-release.apk`).
- **IV plugin:** `cmake --build asi/build`, upload `asi/build/ThorBridge.asi`.
- **V plugin:** build `asi-v/` the same way, upload `asi-v/build/ThorBridgeV.asi`.

## 2. Upload

`gh release upload v<ver> <file> --clobber` for each rebuilt artifact (`--clobber` is required). Verify the swapped file's timestamp moved and the others didn't:
```sh
gh release view v<ver> --json assets --jq '.assets[] | "\(.name) \(.size) \(.updatedAt)"'
```

## 3. Check the Thor

`adb devices | grep 114202`. If online, install the rebuilt release APK (`adb -s 114202 install -r app/build/outputs/apk/release/app-release.apk`) and launch `jr.brian.thorhud/.MainActivity` so the user can look right away. If not connected, skip silently.

## 4. Commit the source

Commit to `main` so the repo matches the shipped artifact (`fix(...): ...`, body mentions "quiet hotfix on v<ver>"), stage by explicit path, `git push origin main`. **Never** `git tag`: reusing the existing tag is the point.

## 5. context.md

Append a short entry in the running thread: the hotfix on v<ver>, what moved, no tag cut.
