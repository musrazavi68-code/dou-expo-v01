# Release signing and physical-device validation

This repository currently produces a verified **Debug APK** in GitHub Actions. A stable Release APK is conditional on four repository Actions secrets. Do not commit a keystore or passwords to the repository.

## 1. Create or select the permanent upload keystore

If this app has ever been distributed with a release signing key, reuse that exact keystore and alias. Do **not** generate a replacement: Android will reject updates signed by a different key.

If this is the first release key, generate it on a trusted local machine:

```bash
keytool -genkeypair -v -keystore douexpo-release.jks -keyalg RSA -keysize 4096 -validity 10000 -alias douexpo-release
```

Store the keystore and its passwords in a secure password manager and keep an offline backup. Never upload the keystore to GitHub as a normal repository file.

Encode the keystore as one base64 line:

- Linux: `base64 -w 0 douexpo-release.jks`
- macOS: `base64 < douexpo-release.jks | tr -d '\\n'`

In GitHub, open **Settings → Secrets and variables → Actions → New repository secret** and create these four secrets:

| Secret name | Value |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | The complete one-line base64 output |
| `ANDROID_KEYSTORE_PASSWORD` | Keystore password |
| `ANDROID_KEY_ALIAS` | Alias used when generating/selecting the key |
| `ANDROID_KEY_PASSWORD` | Password for that alias |

Then run **Actions → Dou Expo 2.3.1 Android Build and Verification → Run workflow** on `duo-shot-android-v4`. A successful run should upload `Dou-Expo-v2.3.1-Stable-Signed-APK`. Verify its signer fingerprint against the expected certificate before distribution.

If an existing app has already been signed with another key, do not replace that key. Keep the existing key or plan a supported signing-key upgrade through the distribution channel.

## 2. Physical-device test protocol

CI compilation and APK signature verification do not validate Camera2 behavior. Install the signed APK on a real Android phone and record the exact model, Android version, build/run URL, and results below.

| Test | Expected result |
|---|---|
| First launch and camera permission | Preview appears after permission is granted; denial is handled without a crash |
| Rear/front switch | Correct physical camera opens; no silent fallback to the other facing |
| Preview lifecycle | Background/foreground and screen rotation recover without a frozen preview |
| Still capture | One shutter action produces one JPEG; rapid taps do not create duplicate captures |
| ISO and exposure | Values update only when supported; unsupported manual sensor controls remain safely unavailable |
| Focus | Autofocus and manual focus behave according to the camera's reported capability |
| White balance | Only reported AWB modes are selectable and requests do not crash |
| Zoom and torch | Preview and captured image respond; torch is unavailable when hardware lacks flash |
| Focus peaking | Overlay appears when enabled; preview and capture remain functional if YUV output is unsupported |
| Editor and export | Two-layer composition, masks, transforms, undo/redo, and exported dimensions are checked against the saved image |
| Stress | Repeat capture, camera switching, and editor operations; check for crashes, leaks, and thermal throttling |

For each failure, save a screen recording and Android logcat around the failure. A passing result must be observed on the actual device; emulator or CI results must not be marked as physical-device validation.

## Current gate

- CI Run 124 built and verified the Debug APK.
- Stable release signing remains pending until the four Actions secrets above are present.
- Physical Camera2 validation remains pending until the test protocol is executed on real hardware.
