---
name: install
description: Build and install ThorHUD on the Thor (serial 114202). Use after any UI-affecting change so the user can look at it, and when the user says "install", "install debug" or "install release".
---

# Install on the Thor

1. **Debug or release?** Ask, default debug. Skip the ask only if the user said "install debug" or "install release" in this message.
2. **Debug** (fast, `.debug` app id):
   ```sh
   ./gradlew :app:assembleDebug && \
   adb -s 114202 install -r app/build/outputs/apk/debug/app-debug.apk && \
   adb -s 114202 shell am start -n jr.brian.thorhud.debug/jr.brian.thorhud.MainActivity
   ```
3. **Release** (R8 + resource shrink, slower; the reason to pick it is proving the shipped build still works, since R8 can hide bugs):
   ```sh
   KEYSTORE_PATH=~/keystores/GrandTheftCompanion-release.jks \
   KEYSTORE_PASSWORD="$(cat ~/keystores/GrandTheftCompanion-release.password)" \
   ./gradlew :app:assembleRelease && \
   adb -s 114202 install -r app/build/outputs/apk/release/app-release.apk && \
   adb -s 114202 shell am start -n jr.brian.thorhud/.MainActivity
   ```
4. To check layout instead of guessing, screencap the bottom display and read the PNG:
   `adb -s 114202 exec-out screencap -d 4630946482288158084 -p > <scratchpad>/x.png`.
5. Signature mismatch: stop and ask. Never uninstall.
