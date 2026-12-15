---
name: strings-and-locales
description: ThorHUD string and translation rules. Use whenever adding, editing, renaming or deduplicating a user-visible string in app/src/main/res/values/strings.xml or common_strings.xml, including side effects of bigger tasks (spelling passes, renames, cleanup).
---

# Strings and locales (ThorHUD)

## Where strings live

- Every user-visible string is in `app/src/main/res/values/strings.xml` (or a `string-array` for lists like weapon and radio names). Composables read them with `stringResource(R.string.x)` / `stringArrayResource(R.array.x)`. Never hard-code user-visible text in Kotlin, not even in a prototype.
- Strings that must stay English in every locale (brand names, in-game proper nouns, format-only templates) get `translatable="false"` on the base entry and need no locale copies.

## Translate in the same turn

- Supported locales: `app/src/main/res/values-{fr,es,de,it,ru,ja}/strings.xml` (declared in `app/src/main/res/xml/locales_config.xml`).
- Whenever a base string is added, edited or renamed, update **all six** locale files in the same turn, before the next task, answer or wrap-up. No "next turn", no follow-up flag, never leave the base file ahead of the locales.
- Send the six Edit/Write calls in one tool-use block (they're independent files). Strings that change again in the same turn get re-translated each time; that's fine.

## Shared strings (`common_strings.xml`)

`app/src/main/res/values/common_strings.xml` holds wording used by more than one feature. A value that appears under two or more ids in `strings.xml` moves there under one `common_*` id, callers switch to `R.string.common_*`, and the entry exists in all six `values-{fr,es,de,it,ru,ja}/common_strings.xml` files too.

Before leaving a turn that touched strings:

1. A new string that duplicates an existing value (in `strings.xml` or `common_strings.xml`) uses the existing id, or both are lifted into `common_strings.xml`.
2. A string that already lives in `common_strings.xml` is edited there, not in `strings.xml`.
3. **Skip list** (values that collide but stay separate):
   - brand and proper-noun duplicates: `episode_iv` vs `settings_tab_iv` (both "GTA IV"), `ammu_title_fallback` vs `settings_section_ammu` (both "Ammu-Nation");
   - context labels translators may phrase differently: `customs_section_plate` vs `customs_plate`, `settings_tab_arrows_title` vs `tab_arrows_prompt_title`;
   - format strings that only look the same: `ammu_ammo_counts` vs `clip_value` (both `%1$d / %2$d`);
   - per-slot wardrobe labels keyed through Kotlin maps in `WardrobeModel.kt` (e.g. `wardrobe_v_comp_2` and `wardrobe_iv_comp_7`, both "hair"), kept per game and slot in case a game diverges.

## Current `common_*` inventory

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

Keep this table current when a `common_*` id is added or removed. Known gap: the English value of `common_loading_catalogue` still says "catalogue" (British). Changing it to "catalog" is an app change with all six locales, so do it as its own small fix, not as a side effect.
