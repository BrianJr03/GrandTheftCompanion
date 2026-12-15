# CLAUDE.md

Operating notes for Claude in this repo. Global rules in `~/.claude/CLAUDE.md` apply (American English, no em dashes, short comments, git safety, other sessions). Session history lives in `context.md` (gitignored).

Release commands (`ship-it`, `hotfix-it`, `install-release`) are global skills driven by the `## Release` block below and `.claude/release.md`. Project skills in `.claude/skills/`: `ci-install`, `sprite-label` ("4 Sprite X to NewName"), `launch-gta-v` ("launch GTA V Gamehub").

## Session-continuity protocol

- Before you start work, read `context.md` if present. It's the running
  record of what we've built, decisions we've already made, and open
  threads. Treat it like the Phase-0 handoff — don't re-explore
  decisions it already records.
- After any non-trivial change (new feature, API change, debugging
  find, bump of a constant that matters, on-device validation
  outcome), append a short entry to `context.md` under the relevant
  heading. One or two sentences is usually enough. Mention the
  commit SHA when there is one.
- `context.md` is **gitignored** on purpose. Keep it the way Brian
  would read it, not something you'd commit — informal, chronological,
  and specific to this project's quirks.
- **Keep only the last 3 session entries under `## Running thread
  (append per session)`.** When adding a new dated session entry
  that would make it 4, delete the oldest first. No exceptions, no
  approval needed, just prune and append in the same edit. The
  preamble sections above `## Running thread` stay as-is; only the
  dated entries rotate. This replaces the old "flag at ~1500 lines"
  rule — bounded by count, not line length.

## User, author, licensing (don't re-decide)

- Author line everywhere: **Brian Jr. (BrianJr03)**. Not "Brian Rowe".
- Project is **GPL-3.0-or-later**. `LICENSE` at repo root, same text in `asi/LICENSE`, attribution in `asi/NOTICE`.
- **Never** bundle Rockstar assets. GTA IV is bring-your-own-copy; the repo contains source only.

## Working habits

- **Terse, direct updates between tool calls.** One sentence per update: what changed and what's next.
- **Commit after each coherent piece of work.** Several small commits over one omnibus. When the user says "commit", "push" or "don't push yet", follow it literally.
- **Install after any UI-affecting change** so the user can look at it (`install-release`; ask debug vs release, default debug). This is a standing yes: installing a **debug** build on the Thor after a UI change needs no further ask, for the squad too. Release builds still ask.
- **Screencap the bottom display** to verify layout instead of guessing (see `.claude/release.md`, Install release), then read the PNG.
- **Pull the ASI log** when debugging: `<game dir>/ThorBridge.log` (adb-readable, the folder is on shared storage).
- **No destructive git ops without warning:** `git reset --hard`, deleted tags, etc. need an explicit nod.

## Android — behaviours expected on every change

**Strings.** Every user-visible string lives in
`app/src/main/res/values/strings.xml` (or a `string-array` for lists
like weapon / radio names). Compose composables read via
`stringResource(R.string.x)` / `stringArrayResource(R.array.x)`. Never
hard-code user-visible text in Kotlin — not even for a quick prototype.

**Localise automatically, in parallel.** Supported locales live in
`app/src/main/res/values-{fr,es,de,it,ru,ja}/strings.xml` (declared in
`app/src/main/res/xml/locales_config.xml`). Whenever a change adds or
edits a user-visible string in `values/strings.xml`, add the matching
entries to **every** locale file in the same turn — do not wait for
Brian to confirm, do not batch them up for a later session, do not
flag them as a follow-up. The six locales are independent files, so
dispatch the six Edit/Write calls in a single tool-use block to run
them in parallel. Strings that must stay English in every locale
(brand names, in-game proper nouns, format-only templates) get
`translatable="false"` on the base entry instead and need no locale
copies. Edits to strings already in flux this turn get re-translated
each time they change; that is fine, it is cheap.

**Translate before moving on.** Any turn that adds, edits, or renames
a user-visible string in `values/strings.xml` must land the matching
six-locale updates (fr/es/de/it/ru/ja) before starting the next task,
answering the next question, or wrapping the turn. No "will do next
turn", no "flagged as follow-up", no leaving the base file ahead of
the locales. The six Edit/Write calls go out in the same tool-use
block as (or immediately after) the base-file edit. This applies
even if the string change is a side effect of a bigger task (e.g.
spelling pass, rename, cleanup) — the translation duty travels with
the edit.

**Common strings — dedup checklist.** A second file,
`app/src/main/res/values/common_strings.xml`, holds the string
vocabulary used by more than one feature. Rule: a string whose
VALUE appears under two or more ids in `values/strings.xml` moves
into `common_strings.xml` under a single `common_*` id, and the
Kotlin callers switch to `R.string.common_*`. Translators localise
the word once; every call site stays in sync. Each `common_*`
entry also exists in all six locale files
(`values-{fr,es,de,it,ru,ja}/common_strings.xml`) with the
translated value — the translate-before-moving-on rule applies
here too.

**When editing `strings.xml`, before you leave the turn:**

1. If a new string duplicates an existing value (anywhere in
   `strings.xml` OR `common_strings.xml`), use the existing id
   (or lift both into `common_strings.xml`) instead of adding a
   second entry.
2. If an existing string you are editing already lives in
   `common_strings.xml`, edit `common_strings.xml`, not
   `strings.xml` — the duplicate is already dead.
3. The intentional *skip list* (strings whose values collide but
   should NOT be shared): brand/proper-noun duplicates
   (`episode_iv` vs `settings_tab_iv`, both "GTA IV";
   `ammu_title_fallback` vs `settings_section_ammu`, both
   "Ammu-Nation"), context-labels where translators may want
   different nuance (`customs_section_plate` vs `customs_plate`,
   `settings_tab_arrows_title` vs `tab_arrows_prompt_title`),
   format strings that happen to look identical
   (`ammu_ammo_counts` vs `clip_value`, both `%1$d / %2$d`), and
   the per-slot wardrobe labels keyed via Kotlin maps in
   `WardrobeModel.kt` (e.g. `wardrobe_v_comp_2` + `wardrobe_iv_comp_7`
   both "hair" — stay per-game-per-slot in case a game diverges).

**Current `common_*` inventory:**

| id | value |
| --- | --- |
| `common_cancel` | Cancel |
| `common_close` | Close |
| `common_got_it` | Got it |
| `common_retry` | Retry |
| `common_stock` | Stock |
| `common_other` | Other |
| `common_loading_catalogue` | Loading the catalogue… |
| `common_pick_section` | Pick a section |
| `common_error_line` | `%1$s` |
| `common_tab_cheats` | cheats |
| `common_tab_map` | map |
| `common_label_health` | health |
| `common_label_vehicle` | vehicle |
| `common_color_wheel` | color wheel |
| `common_hydraulics` | Hydraulics |

**Reuse before copy-paste.** If two Composables want the same layout,
pull it into a private @Composable helper (see `HudCard`, `BigValue`,
`Bar`, `WantedStars` in `MainScreen.kt`). Short, intention-named
helpers > repeated chunks of inline UI.

**Material 3 only.** Don't mix in Material 2 — the theme is
`GtcTheme` and uses `MaterialTheme` from material3 throughout.

**Compose state hygiene.** Hoist state out of composables where
reasonable; keep leaf composables stateless. Use `collectAsStateWithLifecycle`
for anything coming from a `Flow`.

**Hilt for anything injected.** `GameStateClient`, `GameStateRepository`
are singletons wired through `AppModule` + `@HiltViewModel` for
view-models. New dependencies go through Hilt, not manual wiring.

**OLED-first color.** The HUD renders on an AMOLED bottom panel —
pure `Color.Black` backgrounds everywhere, episode-accent for pop. See
`HudPalette`.

**Bottom sheets for menus, dialogs for info.** When the surface is a
menu, picker, settings panel, or anything the user has to interact
with past a single tap, use a `ModalBottomSheet`. It gives us the
full panel width, a drag handle, and scroll out of the box. Reserve
`AlertDialog` for quick info bites or a single confirm/cancel. If
you're reaching for a dialog and it has more than a title, a line
or two of body, and up to two buttons, it should have been a sheet.

**Scrollable panels: `FullScreenSheet`, not `ModalBottomSheet`.**
If the panel's content scrolls vertically (which, per "Everything
scrolls" below, is almost every panel), reach for
`ui/components/FullScreenSheet.kt`. It slides up from the bottom,
owns the full screen, has no drag gesture at all, and ships with a
close `IconButton` in its header. A draggable sheet otherwise
competes with inner scroll — a flick near the top of the content
collapses the sheet instead of scrolling. Reserve
`ModalBottomSheet` for small, non-scrolling surfaces (quick
pickers, confirmations, one-screen info) where the drag handle is
the natural dismiss. Compose `FullScreenSheet` unconditionally
with `visible = <state>` (not wrapped in `if (visible)`), so the
slide-out animation plays before the content is removed. See
`SettingsSheet.kt` for a full example.

**Everything scrolls.** The bottom panel is only ~540 × 468 dp, so
any dialog, bottom sheet, screen, settings container, Row/Column of
content, or Box that holds more than a glance of information must be
scrollable. Default to `verticalScroll(rememberScrollState())` on
Columns and `LazyColumn` for lists. Make it scrollable even if the
current content fits. Content grows (new rows, new strings, longer
translations in fr/es/de/it/ru/ja), and the worst case of adding
`verticalScroll` to a view that doesn't overflow is nothing. The
worst case of leaving it off is content silently clipped off the
bottom of the panel where Brian can't see it.

**Testing.** There are no tests right now, and that's OK. When you add
code, structure it so it *could* be tested: avoid Context-reaching
singletons, keep pure logic in plain functions, keep Composables
dumb and parameterised. If Brian asks for tests, the foundation is
already there to add JUnit / Compose UI tests cleanly.

## ASI (C++) side — recurring footguns

**Never crash the game.** Any pattern-based symbol lookup must
`refuse to install` the hook if a scan matches zero or more-than-one
times. See `patterns::find` — safe-mode default is better than a
wrong-pattern dereference.

**All game-state reads happen on the game thread.** The CGameProcess
per-frame hook calls `probes::on_frame` which reads natives and
publishes to `snapshot::`. The socket worker reads the snapshot. Never
touch game memory from a background thread.

**Build flags** (set with `-D` on the `cmake` command line):
- `THORBRIDGE_ENABLE_HOOK=ON` (default OFF) — install the per-frame
  CGameProcess detour.
- `THORBRIDGE_NATIVES_LEVEL=3` (default 3 after on-device validation) —
  1 = stats only, 2 = +weapon, 3 = +vehicle/radio.
- `THORBRIDGE_HOOK_NO_NATIVES=ON` — hook installed but on_frame is a
  no-op; use this to isolate "hook unsafe?" from "natives unsafe?".

**Natives call convention**: `void(__cdecl)(Context*)`. The `Context`
has `m_pArgs` and `m_pReturn` both pointing at `m_TemporaryData[]`
(shared scratch). Push args, invoke, read return from slot 0. This
tripped us up once — don't give the context a separate scratch buffer.

## Release notes

- File: `app/src/main/res/raw/patch_notes.md` (shown in the app). Follow the `release-notes` skill.
- Format: one `## v<version>` section per release, newest on top; append means prepend a new section, clear means replace the file with only the new release.
- Voice: short, friendly, chatty and lower-case like the existing entries, from the player's side (what they'll see or can do). No implementation details, file names, or API/permission internals beyond "Android asks for X". If in doubt, cut another sentence.
- Version: `versionName` and `versionCode` (+1 every release) in `app/build.gradle.kts`; the tag `v<versionName>` fires the release.
- Written at release time (`ship-it`), not per commit. A hotfix never edits it.
- Special rule: if a release changes `asi/` or `asi-v/`, its first bullet is a `NOTE:` telling players to grab the new `.asi` files (see `ship-it`).

## Release

- Ships from: `main`, directly. Full procedures for ship it, hotfix and install: `.claude/release.md`.
- Cut: tag push (`git tag v<version> && git push origin v<version>` fires the signed release in `.github/workflows/build.yml`).
- Version: `versionName` and `versionCode` (+1 every release) in `app/build.gradle.kts`; ask major, minor or patch.
- Hotfix: local build plus `gh release upload v<ver> <file> --clobber` (APK as `GTC-release.apk`, ASIs as `ThorBridge.asi` / `ThorBridgeV.asi`); never tags, never edits notes.
- Install: app id `jr.brian.thorhud` (debug `jr.brian.thorhud.debug`), activity `.MainActivity`, Thor serial `114202`. Release signing from `CLAUDE.local.md`.

## Release / CI / signing

- `main` is the only branch. Tag `v*` triggers a signed release build via `.github/workflows/build.yml` (also builds the ASIs on every push/PR). Leave it alone. `build-apks.yml` is for dev sideloads only (`ci-install`) and never creates a release or tag.
- Secrets: `KEYSTORE_B64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`. Set them with `gh secret set NAME --repo ... < file` (stdin redirect, **not** `--body -`, which sets the literal string `-`). Base64 the keystore with `base64 -i file | tr -d '\n' > tmp`.
- Keystore and its password file: paths in `CLAUDE.local.md` (machine-specific, not committed). Lose either and every user has to uninstall before updating.
- Release asset names: `GTC-release.apk`, `ThorBridge.asi`, `ThorBridgeV.asi`.

## Device notes (AYN Thor)

- `adb -s 114202` is Brian's Thor.
- Bottom display: `displayId=4`, physical uniqueId
  `local:4630946482288158084`, logical frame 1240×1080.
- Game folder on his install:
  `/storage/emulated/0/Download/PC Rom/GTA IV/Game/Grand Theft Auto IV/`.
  This is **not generic** — the README's install instructions use a
  `GAME_DIR=...` placeholder and tell users to `find` their own copy.
- Launcher: `gamehub.lite` (GameHub Lite). Also has `app.gamenative`
  installed but GHL is what runs GTA IV.
- Game: GTA IV: Complete Edition **1.2.0.59**, CRC32 `0x521747AC`,
  size 17425752. The ASI pattern-scans this specific build; anything
  else stays in safe mode.

## Squad

No board yet (stand-up offers to create one).
