# Android release signing and Samsung A50 validation

## 1. Stable release signing

The Android workflow already supports a persistent release keystore. It deliberately skips the stable release build until all four repository Actions secrets are present.

In GitHub, open **Settings → Secrets and variables → Actions → New repository secret** and add these exact names:

- `ANDROID_KEYSTORE_BASE64` — the existing persistent upload/release keystore encoded as one Base64 string.
- `ANDROID_KEYSTORE_PASSWORD` — keystore password.
- `ANDROID_KEY_ALIAS` — alias of the signing key.
- `ANDROID_KEY_PASSWORD` — private-key password.

Never commit the keystore or passwords, and never paste them into an issue, chat, workflow log, or source file.

### If you already have the app's established signing keystore

Use that same keystore and alias. Reusing the original signing identity is required for an in-place update without uninstalling the installed app. On Linux/macOS, encode the keystore locally with:

```sh
base64 -w 0 your-upload-keystore.jks
```

On macOS, if `-w` is unsupported:

```sh
base64 < your-upload-keystore.jks | tr -d '\\n'
```

Paste only the resulting Base64 value into the GitHub secret field. Do not send it in chat.

### If no signing keystore exists yet

Create a new persistent key locally and keep a secure offline backup:

```sh
keytool -genkeypair -v -keystore dou-expo-upload.jks -alias dou-expo-upload -keyalg RSA -keysize 2048 -validity 10000
```

Then Base64-encode that file and populate the four secrets. A newly generated key is a new signing identity: it cannot update an installation signed with a different key. In that case, back up any app data before uninstalling the old app. Do not generate a new key on every CI run.

After saving all four secrets, run **Actions → Dou Expo 2.3.1 Android Build and Verification → Run workflow** on branch `duo-shot-android-v4`. A successful run must include the **Build stable signed release APK** and **Upload stable signed release APK** steps, and publish artifact `Dou-Expo-v2.3.1-Stable-Signed-APK`. The debug artifact is not a substitute for this release artifact.

## 2. Samsung Galaxy A50 (SM-A505F, Android 11) device acceptance

A GitHub-hosted runner cannot access the physical phone. This part is only complete after the APK is installed and exercised on the actual A50. Emulator or CI success must not be reported as a physical-device pass.

Before installing an update, preserve the app's data. If Android reports **App not installed**, first check whether the existing package `com.mrazavi.douexpo.v2` was signed with a different certificate or has a higher versionCode. Do not uninstall until local app data is backed up.

Record the following on the phone:

| Test | Acceptance condition |
|---|---|
| Install / launch | APK installs, launches, and survives force-stop/relaunch |
| Camera permission | Permission prompt works; deny/regrant paths do not crash |
| Preview | Rear/front preview appears, correct orientation and aspect ratio, no stretched/cropped feed |
| Autofocus | Tap-to-focus and continuous AF settle; capture waits for AF or times out gracefully |
| Zoom | Zoom changes smoothly, remains within reported camera capability, no crash at min/max |
| White balance | AWB auto mode is stable; changing supported modes visibly updates the preview/capture |
| Capture | Repeated captures save valid images; no stale/black frame and no hung shutter |
| Lifecycle | Background/foreground, screen rotation, and camera re-entry recover the preview |
| Memory | Repeated capture/edit/undo/redo cycles do not cause OOM or progressive preview slowdown |

For an optional ADB diagnostic, connect the phone with USB debugging enabled and run:

```sh
adb devices
adb install -r Dou-Expo-v2.3.1-stable.apk
adb logcat -c
# Launch and exercise the app, then collect:
adb logcat -d -t 5000 > samsung-a50-doushot-logcat.txt
```

If `adb install -r` fails, capture the exact Package Manager error before changing or uninstalling anything. Common diagnostic codes include `INSTALL_FAILED_UPDATE_INCOMPATIBLE` (signature mismatch) and `INSTALL_FAILED_VERSION_DOWNGRADE` (installed version is newer).

### Evidence required to close the device blocker

Attach the exact APK artifact name and SHA-256, Android version/build, install result, and the test outcomes above. If a test fails, include the relevant filtered log:

```sh
adb logcat -d | grep -iE 'AndroidRuntime|FATAL EXCEPTION|Camera2|CameraDevice|CameraCaptureSession|PackageManager'
```

The A50 blocker must remain marked **pending** until this evidence is available.
