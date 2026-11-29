# Android Camera2 native integration status

## Implemented in source (device validation still required)
- Expo native module registration under `modules/dou-expo-camera`.
- Camera2 discovery and capability metadata from `CameraCharacteristics`.
- Native Android `TextureView` preview backed by `CameraDevice` and `CameraCaptureSession`.
- JPEG still capture through an `ImageReader`; the native view returns a cache-file URI and image dimensions.
- Preview and still-capture requests share the same Camera2 session and apply the selected settings.
- Capability-gated manual sensor ISO and exposure time, manual lens focus distance, AWB mode, torch, zoom ratio on API 30+ and crop-region zoom on older API levels.
- Optional YUV luma edge overlay used as a basic focus-peaking approximation.
- Native zoom tick and shutter haptic feedback.
- JavaScript mounts the native Camera2 view on Android and resolves capture events; non-Android platforms continue to use `expo-camera`.
- Camera opening now marks the asynchronous open operation as pending to prevent duplicate concurrent `openCamera` requests.
- Preview transform is recalculated on surface size changes and applies sensor/display rotation, center-crop scaling, and front-camera preview mirroring.
- Still capture triggers Camera2 autofocus when supported and waits for a focused/locked AF state (with a bounded frame/time fallback) before issuing the JPEG request.
- JPEG frames are correlated with the Camera2 capture-start timestamp; late ImageReader frames after timeout or camera restart are discarded instead of being attributed to a newer shutter request.
- Camera generation tokens invalidate stale callbacks after close/reopen or camera-facing changes; window focus loss closes the camera and focus regain attempts to reopen it.
- Focus-peaking edge points are stored in a bounded primitive buffer to avoid per-frame boxed-float allocation.

## Important limitations
- Source implementation is not proof of a successful Android build or reliable operation on every physical device. CI compilation and device testing remain required.
- Manual ISO/exposure are applied together only when the camera advertises MANUAL_SENSOR. Unsupported values are clamped to the reported ranges; devices with incomplete vendor implementations may still reject requests.
- AWB modes are passed through from the UI. The caller must select a value from `awbModes`; arbitrary integers are not valid.
- The focus-peaking overlay is a lightweight luma-gradient edge detector, not a calibrated focus metric. It may be disabled automatically if the camera cannot configure the extra YUV output.
- The capture URI is stored in the application cache. The caller must copy it into persistent app storage or the media library if it needs to survive cache cleanup.
- Front-camera JPEG orientation and preview mirroring should be verified on real devices.
- Expo camera permission is requested by the JavaScript UI; the native view reports an error if permission is not already granted.

## Required validation
1. Build Debug and Release APKs in GitHub Actions; inspect Gradle output and APK verification.
2. Install and launch on at least one API 26-29 phone and one API 30+ phone.
3. Test front/back switching and front preview mirroring, permission denied/re-granted, camera contention, background/foreground, rotation, disconnect, autofocus lock/failure fallback and rapid repeated shutter taps.
4. Confirm live preview responds to ISO, exposure, focus, AWB, torch and zoom; inspect EXIF/orientation and actual captured image values where possible.
5. Test memory and thermal behavior with focus peaking off/on and with 1, 2, 5 and 9 editor layers.
6. Verify exported image dimensions by decoding the actual file, not by relying on a UI label.

## Release gate
Do not label this build production-ready until CI passes, APK signature/package/version/minSdk/ABI/alignment checks pass, installation and launch are verified, camera capture and editor regression tests pass, and real-device results are recorded. A GitHub Actions build does not prove physical-device behavior.
