# ThorHUD (Grand Theft Companion)

Global rules in `~/.claude/CLAUDE.md` apply. Session history lives in `context.md` (gitignored). Release commands (`ship-it`, `hotfix-it`, `install-release`) are global skills driven by the `## Release` block below and `.claude/release.md`. Project skills in `.claude/skills/`: `strings-and-locales`, `ci-install`, `sprite-label` ("4 Sprite X to NewName"), `launch-gta-v` ("launch GTA V Gamehub").

## Session continuity

- Before starting work, read `context.md` if present: the running record of what's built, decisions made and open threads. Don't re-explore decisions it already records.
- After any non-trivial change (feature, API change, debugging find, an important constant, an on-device result), append one or two sentences under the right heading, with the commit SHA if there is one. Keep it informal and chronological; it's never committed.
- Keep only the **last 3 dated session entries** under `## Running thread (append per session)`: when adding a fourth, delete the oldest in the same edit, no approval needed. The preamble above that heading stays as is.

## Author and licensing (don't re-decide)

- Author line everywhere: **Brian Jr. (BrianJr03)**, never "Brian Rowe".
- **GPL-3.0-or-later.** `LICENSE` at the root, the same text in `asi/LICENSE`, attribution in `asi/NOTICE`.
- **Never bundle Rockstar assets.** GTA IV is bring-your-own-copy; the repo is source only.

## Working habits

- Terse updates between tool calls: one sentence on what changed and what's next.
- Commit after each coherent piece of work: several small commits over one big one. Follow "commit", "push" and "don't push yet" literally.
- **Install after any UI-affecting change** so the user can look at it (`install-release`, debug by default). A **debug** install on the Thor after a UI change is a standing yes, for the squad too. Release builds still ask.
- Verify layout with a bottom-display screencap (see `.claude/release.md`, Install release) instead of guessing.
- Debugging the game side: pull `<game dir>/ThorBridge.log` (on shared storage, adb-readable).
- No destructive git operations (`reset --hard`, deleting tags) without an explicit yes.

## Android rules

- **Strings:** every user-visible string is a resource, and every change updates all six locales (fr, es, de, it, ru, ja) in the same turn. Duplicated values live in `common_strings.xml`. The full procedure, skip list and `common_*` inventory are in the `strings-and-locales` skill; load it whenever strings change.
- **Reuse:** shared layout becomes a private helper composable (see `HudCard`, `BigValue`, `Bar`, `WantedStars` in `MainScreen.kt`).
- **Material 3 only**, through `GtcTheme`. Never mix in Material 2.
- **State:** hoist state, keep leaf composables stateless, `collectAsStateWithLifecycle` for flows.
- **Hilt** for anything injected (`GameStateClient` and `GameStateRepository` are singletons in `AppModule`; ViewModels use `@HiltViewModel`).
- **OLED first:** pure `Color.Black` backgrounds on the AMOLED bottom panel, the episode accent for emphasis (see `HudPalette`).
- **Surfaces:**
  - Scrolling panels use `ui/components/FullScreenSheet.kt` (full screen, no drag gesture, close button in the header). Compose it unconditionally with `visible = <state>` so the slide-out animation plays. Example: `SettingsSheet.kt`.
  - `ModalBottomSheet` only for small, non-scrolling menus and pickers, where dragging to dismiss is natural.
  - `AlertDialog` only for a title, a line or two and at most two buttons.
- **Everything scrolls.** The bottom panel is only about 540 × 468 dp, so any dialog, sheet, screen or container with more than a glance of content scrolls (`verticalScroll(rememberScrollState())`, `LazyColumn` for lists), even if it fits today. Translations and new rows grow; clipped content is invisible to the user.
- **Testing:** no tests yet. Keep code testable anyway: no Context-reaching singletons, pure logic in plain functions, composables dumb and parameterized.

## ASI (C++) rules

- **Never crash the game.** A pattern-based symbol lookup that matches zero or more than one time refuses to install its hook (see `patterns::find`). Safe mode beats a wrong-pattern dereference.
- **Game state is read only on the game thread.** The CGameProcess per-frame hook calls `probes::on_frame`, which reads natives and publishes to `snapshot::`; the socket worker reads the snapshot. Never touch game memory from a background thread.
- **Build flags** (`-D` on the `cmake` command line):
  - `THORBRIDGE_ENABLE_HOOK=ON` (default OFF): install the per-frame CGameProcess detour.
  - `THORBRIDGE_NATIVES_LEVEL=3` (default 3): 1 = stats only, 2 = plus weapon, 3 = plus vehicle and radio.
  - `THORBRIDGE_HOOK_NO_NATIVES=ON`: hook installed but `on_frame` does nothing, to tell "hook unsafe" from "natives unsafe".
- **Natives calling convention:** `void(__cdecl)(Context*)`. `Context.m_pArgs` and `m_pReturn` both point at `m_TemporaryData[]` (shared scratch): push args, invoke, read the return from slot 0. Don't give the context a separate scratch buffer.

## Release notes

- File: `app/src/main/res/raw/patch_notes.md` (shown in the app). Follow the `release-notes` skill.
- Format: one `## v<version>` section per release, newest on top. Append means prepend a new section; clear means replace the file with only the new release.
- Voice: short, friendly, chatty and lower-case like the existing entries, from the player's side. No implementation details, file names or API internals beyond "Android asks for X". When in doubt, cut a sentence.
- Written at release time (`ship-it`), never per commit, never in a hotfix.
- If a release changes `asi/` or `asi-v/`, its first bullet is a `NOTE:` telling players to grab the new `.asi` files (see `.claude/release.md`).

## Release

- Ships from `main`, directly (the only branch). Full procedures for ship it, hotfix and install: `.claude/release.md`.
- Cut: tag push. `v*` fires the signed release in `.github/workflows/build.yml` (which also builds the ASIs on every push and PR). Leave it alone. `build-apks.yml` is for dev sideloads only (`ci-install`) and never creates a release or tag.
- Version: `versionName` and `versionCode` (+1 every release) in `app/build.gradle.kts`; ask major, minor or patch.
- Hotfix: local build plus `gh release upload v<ver> <file> --clobber`; never tags, never edits notes.
- Release assets: `GTC-release.apk`, `ThorBridge.asi`, `ThorBridgeV.asi`.
- Signing: keystore and password file paths are in `CLAUDE.local.md`. Lose either and every user has to uninstall before updating. CI secrets: `KEYSTORE_B64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`; set them with `gh secret set NAME --repo … < file` (stdin redirect, **not** `--body -`, which stores a literal `-`). Base64 the keystore with `base64 -i file | tr -d '\n' > tmp`.
- Install: app id `jr.brian.thorhud` (debug `jr.brian.thorhud.debug`), activity `.MainActivity`, Thor serial `114202`.

## Device notes (AYN Thor)

- `adb -s 114202` is the user's Thor. Bottom display: `displayId=4`, unique id `local:4630946482288158084`, logical frame 1240×1080.
- Game folder on this device: `/storage/emulated/0/Download/PC Rom/GTA IV/Game/Grand Theft Auto IV/`. Not generic: the README uses a `GAME_DIR=...` placeholder and tells users to `find` their own copy.
- Launcher: GameHub Lite (`gamehub.lite`). `app.gamenative` is also installed, but GameHub Lite runs GTA IV.
- Game build: GTA IV Complete Edition **1.2.0.59**, CRC32 `0x521747AC`, size 17425752. The ASI pattern-scans this exact build; anything else stays in safe mode.

## Squad

No board yet (the stand-up offers to create one).
