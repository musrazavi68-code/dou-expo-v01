# Dou Expo 2.3.1 — Multiple Exposure Studio

شاخه پایدار توسعه اندروید: `duo-shot-android-v4`

## شناسه و سازگاری هدف
- Version: 2.3.1
- Android versionCode: 26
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
Workflow رسمی در `.github/workflows/android.yml` قرار دارد و APK را فقط با کلید پایدار امضا می‌کند. قبل از اجرای موفق باید چهار GitHub Actions Secret زیر در تنظیمات مخزن ثبت شوند:
- `ANDROID_KEYSTORE_BASE64`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

راهنمای ساخت کلید با Windows یا Android/Termux و ثبت امن Secretها: [docs/ANDROID_RELEASE_SIGNING.md](docs/ANDROID_RELEASE_SIGNING.md).

پس از ثبت Secretها، از GitHub Actions، workflow با نام `Dou Expo 2.3.1 Stable Signed Android Build` را با گزینه Run workflow روی همین شاخه اجرا کنید. خروجی موفق باید artifact با نام `Dou-Expo-v2.3.1-Stable-Signed-APK` و فایل checksum داشته باشد.

## وضعیت دوربین
ماژول Native فعلاً مشخصات و قابلیت‌های Camera2 را شناسایی می‌کند؛ هنوز مالکیت کامل CameraDevice/CameraCaptureSession و اعمال واقعی کنترل دستی ISO، زمان نوردهی، فوکوس و AWB در preview/capture پیاده‌سازی نشده است. زوم فعلی از API دوربین Expo استفاده می‌کند. جزئیات در [docs/CAMERA2_NATIVE_STATUS.md](docs/CAMERA2_NATIVE_STATUS.md) ثبت شده است.

## دروازه تأیید انتشار
کامپایل موفق به‌تنهایی به معنی تأیید نصب و عملکرد واقعی نیست. قبل از انتشار نهایی باید امضای APK، شناسه بسته، versionCode، حداقل SDK، ABIها، alignment و SHA-256 بررسی شوند؛ سپس نصب، اجرا، مجوز دوربین، لمس چندگانه، حافظه و خروجی روی گوشی واقعی آزمایش شوند.

## Developer
M.Razavi
