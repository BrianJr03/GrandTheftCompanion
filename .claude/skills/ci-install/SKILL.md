---
name: ci-install
description: Build ThorHUD on CI and install it. Use when the user says "trigger CI and install", "ci install", or /ci-install <branch> <debug|release>. Runs scripts/ci-apk.sh, which dispatches the build-apks workflow, downloads the APK and adb-installs it.
argument-hint: <branch> <debug|release> [--no-trigger]
---

# CI build + install

`scripts/ci-apk.sh <branch> <debug|release> [--no-trigger]` does the whole loop: push the branch if needed, dispatch `.github/workflows/build-apks.yml`, wait for the run matching the head SHA, download the artifact, `adb install -r`.

Arguments: `$ARGUMENTS`

1. Parse `<branch>` and `<debug|release>`. Missing either: explain the usage and stop.
2. If `<branch>` is `main`, confirm with the user first (the script may push it).
3. From the repo root run `scripts/ci-apk.sh <branch> <variant>`. With more than one device attached, set `ANDROID_SERIAL=114202` (the Thor). Add `--no-trigger` only if the user asked (a run is already in flight or just finished).
4. On failure (CI failed, signature mismatch, no device, missing `gh` scopes) relay the printed diagnostic verbatim and stop. Don't retry. Never `adb uninstall`, even on `INSTALL_FAILED_UPDATE_INCOMPATIBLE`.
5. On success, repeat the final Run URL, Commit and installed versionName/versionCode at the end.

## Background

- `build-apks.yml` is `workflow_dispatch` only, never creates a Release or tag, artifacts `debug-apk` / `release-apk` (7 days, short SHA in the name).
- Release signing uses the `KEYSTORE_B64` / `KEYSTORE_PASSWORD` / `KEY_ALIAS` secrets (fallback: unsigned release plus a job-summary warning). Debug signing uses the committed `app/debug.keystore`, so debug APKs always install over each other.
- On a Thor/Termux host the script uses `WIRELESS_DEBUGGING_PORT` or falls back to `termux-open`.
- Don't touch `build.yml`: it's the public pipeline (ASI builds on every push/PR, release APK and GitHub Release on `v*` tags).
