# Dou Expo 2.3.2 — Multiple Exposure Studio

شاخه پایدار توسعه اندروید: `duo-shot-android-v4`

## شناسه و سازگاری هدف
- Version: 2.3.2
- Android versionCode: 27
- Application ID: `com.mrazavi.douexpo.v2`
- Minimum Android: 8.0 / API 26
- Android ABIs هدف: `armeabi-v7a` و `arm64-v8a`

## ساختار و قابلیت‌ها
این شاخه شامل گردش کار Single Exposure و Double Exposure، لایه‌ها و blend modeها، ماسک‌ها، تنظیمات تصویر، ذخیره/بازیابی پروژه، Undo/Redo، خروجی‌گیری و رابط فارسی/انگلیسی است. جزئیات قابلیت‌های موجود و محدودیت‌های سخت‌افزار دوربین باید با آزمون دستگاه واقعی سنجیده شوند.

## ساخت محلی برای بررسی
```bash
npm install
npx expo install --check
npx expo export --platform android --output-dir dist-check
CI=1 npx expo prebuild --platform android --clean
cd android
./gradlew assembleDebug
```

## ساخت Release امضاشده
Workflow رسمی در `.github/workflows/android.yml` با نام `Dou Expo 2.3.2 Android Build and Verification` قرار دارد. این Workflow همیشه APK آزمایشی Debug را می‌سازد؛ ساخت Release امضاشده به ثبت چهار GitHub Actions Secret زیر وابسته است. اگر Secretها موجود نباشند، مرحله‌های امضای پایدار رد می‌شوند و فقط APK آزمایشی تولید می‌شود:
- `ANDROID_KEYSTORE_BASE64`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

راهنمای ساخت کلید با Windows یا Android/Termux و ثبت امن Secretها: [docs/ANDROID_RELEASE_SIGNING.md](docs/ANDROID_RELEASE_SIGNING.md).

پس از ثبت Secretها، همین Workflow را از GitHub Actions با گزینه Run workflow روی شاخه `duo-shot-android-v4` اجرا کنید. در صورت موفقیت امضا، علاوه بر Debug، باید artifact با نام `Dou-Expo-v2.3.2-Stable-Signed-APK` و فایل checksum ایجاد شود.

## پایش و آزمون خودکار
Workflow روی شاخه‌های اصلاحی و Pull Requestها اجرا می‌شود، افزایش `versionCode` نسبت به شاخه هدف را کنترل می‌کند و APK آزمایشی را روی شبیه‌ساز Android 11 / API 30 نصب و اجرا می‌کند. این تست شبیه‌ساز جای آزمون Samsung A50 واقعی را نمی‌گیرد.

## وضعیت دوربین
ماژول Native Camera2 در این شاخه پیاده‌سازی شده است: اتصال CameraDevice و CameraCaptureSession به TextureView، پیش‌نمایش زنده، ثبت JPEG با ImageReader، کنترل‌های دستی ISO/زمان نوردهی در دستگاه‌های دارای MANUAL_SENSOR، فوکوس دستی، AWB، چراغ، زوم و Focus Peaking تقریبی مبتنی بر لبه‌های روشنایی. موفقیت Build فقط کامپایل را تأیید می‌کند؛ فوکوس، AWB، زوم، بازخورد صوتی/لمسی، Focus Peaking، جهت تصویر و پایداری چرخه عمر همچنان باید روی گوشی واقعی آزمایش شوند. جزئیات و محدودیت‌ها در [docs/CAMERA2_NATIVE_STATUS.md](docs/CAMERA2_NATIVE_STATUS.md) ثبت شده است.

## دروازه تأیید انتشار
کامپایل موفق به‌تنهایی به معنی تأیید نصب و عملکرد واقعی نیست. قبل از انتشار نهایی باید امضای APK، شناسه بسته، versionCode، حداقل SDK، ABIها، alignment و SHA-256 بررسی شوند؛ سپس نصب، اجرا، مجوز دوربین، لمس چندگانه، حافظه و خروجی روی گوشی واقعی آزمایش شوند.

## Developer
M.Razavi
