---
name: launch-gta-v
description: Launch GTA V through GameHub Lite on the Thor with the ThorHUD on the bottom panel, then forward the bridge socket. Use when the user says "launch GTA V Gamehub".
---

# Launch GTA V (GameHub Lite)

Replicates the `jr.brian.home/.esde.ui.FrontEndActivity` tile (captured by logcatting the real tap on 2026-10-25): HUD on the bottom panel, then GameHub Lite's game-detail activity, which resumes GTA V in Wine. The LAUNCH_GAME extras are redacted in logcat, but GameHub resumes the last-played title on the action alone.

```sh
# Bottom-panel HUD trampoline (same intent the FrontEndActivity tile fires).
adb -s 114202 shell am start -a android.intent.action.MAIN \
    -c android.intent.category.LAUNCHER \
    -n jr.brian.thorhud/.MainActivity
# Game side: GameHub Lite game-detail activity, which chains to WineActivity.
adb -s 114202 shell am start -a gamehub.lite.LAUNCH_GAME \
    -n gamehub.lite/com.xj.landscape.launcher.ui.gamedetail.GameDetailActivity
```

Then always forward the bridge socket so test harnesses on the Mac can reach the plugin:
`adb -s 114202 forward tcp:47801 tcp:47801`.

GTA IV equivalent: not captured yet (the user will capture it the same way next time they launch GTA IV from the FrontEndActivity).
