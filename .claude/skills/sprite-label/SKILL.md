---
name: sprite-label
description: Rename a map blip label in ThorHUD. Use when the user says "<4|5> Sprite <X> to <NewName>", e.g. "4 Sprite 59 to Little Jacob".
argument-hint: <4|5> Sprite <X> to <NewName>
---

# Sprite label

File: `app/src/main/kotlin/jr/brian/thorhud/ui/map/BlipLabels.kt`.

- `4 Sprite X to NewName` updates entry `X` in `IV_LABELS`.
- `5 Sprite X to NewName` updates entry `X` in `V_LABELS`.
- Editing an existing entry: keep its `missionStart` flag.
- `X` not in the map yet: add it in the right thematic block (story contacts, shops, vehicles, TBoGT/TLAD additions, etc.). Set `missionStart` by whether the name reads as a story contact or mission-giver, and say which you chose so the user can correct it.
- Don't touch `strings.xml`: these labels are game terminology and proper nouns and live inline in `BlipLabels.kt` by design.
