# راهنمای امضای پایدار APK اندروید — Dou Expo 2.3.2

این راهنما برای شاخه `duo-shot-android-v4` است. کلید امضا را فقط یک بار بسازید، در جای امن نگه دارید و برای تمام نسخه‌های بعدی همین برنامه از همان کلید استفاده کنید. اگر کلید گم شود یا عوض شود، نصب نسخه جدید روی نسخه قبلی معمولاً به‌عنوان به‌روزرسانی پذیرفته نمی‌شود.

## 1) ساخت keystore در Windows

در ترمینال ویندوز با JDK نصب‌شده اجرا کنید:

```powershell
keytool -genkeypair -v -storetype JKS -keystore dou-expo-release.jks -alias douexpo -keyalg RSA -keysize 2048 -validity 10000
```

رمز keystore و رمز کلید را جداگانه و در Password Manager نگه دارید. فایل JKS را در GitHub، چت، ایمیل یا فضای عمومی قرار ندهید.

تبدیل فایل به Base64 در PowerShell:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("dou-expo-release.jks")) | Set-Clipboard
```

محتوای Clipboard را مستقیماً در Secret مربوطه قرار دهید.

## 2) روش جایگزین Android با Termux

Termux را از منبع معتبر نصب و سپس اجرا کنید:

```bash
pkg update -y
pkg install openjdk-17 coreutils -y
keytool -genkeypair -v -storetype JKS -keystore dou-expo-release.jks -alias douexpo -keyalg RSA -keysize 2048 -validity 10000
base64 -w 0 dou-expo-release.jks
```

خروجی طولانی Base64 را کپی و فقط در Secret مربوط به GitHub قرار دهید. فایل keystore را از حافظه Termux حذف نکنید؛ یک نسخه پشتیبان رمزگذاری‌شده و آفلاین نگه دارید. حذف فایل محلی را فقط پس از اطمینان از وجود نسخه پشتیبان انجام دهید.

## 3) ثبت GitHub Actions Secrets

در مخزن، Settings → Secrets and variables → Actions → New repository secret را باز کنید و چهار مقدار زیر را ثبت کنید:

| نام Secret | مقدار |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | خروجی Base64 فایل JKS |
| `ANDROID_KEYSTORE_PASSWORD` | رمز keystore |
| `ANDROID_KEY_ALIAS` | مقدار alias؛ در مثال `douexpo` |
| `ANDROID_KEY_PASSWORD` | رمز کلید |

مقادیر را در چت یا فایل‌های مخزن ارسال نکنید. در صورت افشای رمز یا فایل کلید، آن را compromised فرض کنید.

## 4) اجرای ساخت

به Actions بروید و workflow با نام `Dou Expo 2.3.2 Android Build and Verification` را انتخاب کنید. شاخه `duo-shot-android-v4` را برگزینید و Run workflow را بزنید. این workflow ابتدا APK آزمایشی Debug را می‌سازد و بررسی می‌کند. اگر هر چهار Secret امضا موجود و معتبر باشند، ساخت Release امضاشده نیز انجام می‌شود؛ در غیر این صورت فقط مرحله‌های Release رد می‌شوند و Debug artifact همچنان منتشر می‌شود.

Workflow باید:
- وابستگی‌ها و پیکربندی Expo را بررسی کند؛
- امضای APK آزمایشی Debug را با apksigner اعتبارسنجی کند و checksum آن را بسازد؛
- پروژه Android را تولید کند و Release را بسازد؛
- امضای APK را با apksigner بررسی کند؛
- package، versionCode، versionName و minSdk را کنترل کند؛
- وجود ABIهای `armeabi-v7a` و `arm64-v8a` را بررسی کند؛
- zip alignment و SHA-256 را بررسی کند؛
- APK و فایل checksum را به‌صورت artifact با نام `Dou-Expo-v2.3.2-Stable-Signed-APK` منتشر کند.

اگر هر مرحله شکست خورد، APK را نسخه نهایی تلقی نکنید. گزارش همان مرحله باید بررسی شود. موفقیت Debug به معنی موفقیت امضای پایدار نیست؛ در اجرای بدون Secrets فقط artifact آزمایشی Debug در دسترس خواهد بود.

## 5) بررسی نصب خودکار و تشخیص خطای گوشی

Workflow اکنون APK را روی شبیه‌ساز Android 11 / API 30 نصب و اجرا می‌کند. این تست، سازگاری نصب عمومی را بررسی می‌کند اما جای آزمون Samsung A50 را نمی‌گیرد.

برای ثبت علت دقیق شکست نصب روی گوشی با رایانه و USB debugging:

```bash
adb install -r Dou-Expo-v2.3.2-stable.apk
```

اگر نصب ناموفق بود، متن کامل `INSTALL_FAILED_*` را نگه دارید. نمونه‌های مهم: `INSTALL_FAILED_UPDATE_INCOMPATIBLE` (امضای نسخه متفاوت)، `INSTALL_FAILED_VERSION_DOWNGRADE` (versionCode پایین‌تر)، `INSTALL_FAILED_NO_MATCHING_ABIS` (ABI ناسازگار)، `INSTALL_FAILED_OLDER_SDK` (حداقل SDK بالاتر از Android گوشی). اگر ADB در دسترس نیست، از صفحه App info نسخه قبلی و نام بسته را بررسی کنید؛ حذف نسخه قبلی ممکن است داده‌های محلی را پاک کند و فقط پس از تهیه پشتیبان انجام شود.

## 6) نصب و بررسی روی گوشی

APK را از artifact همان اجرای موفق دریافت کنید. پیش از نصب، نسخه قبلی را حذف نکنید؛ ابتدا مطمئن شوید امضای نسخه جدید با نسخه نصب‌شده یکسان است. فایل SHA256SUMS را برای بررسی سلامت دانلود استفاده کنید. نصب و اجرای واقعی، مجوز دوربین، ذخیره گالری، چرخش صفحه و ابزارهای ویرایش باید روی دستگاه آزمایش شوند.

**نکته به‌روزرسانی:** برای نصب روی نسخه موجود، هم شناسه بسته باید یکسان باشد، هم امضای APK باید با نسخه نصب‌شده تطبیق کند و `versionCode` نسخه جدید بزرگ‌تر باشد. تغییر از Debug به Release با کلید متفاوت معمولاً به‌روزرسانی درجا را رد می‌کند؛ قبل از حذف نسخه قدیمی از داده‌ها پشتیبان بگیرید.

**نکته سازگاری:** API 26 حداقل Android 8.0 است. هدف‌گیری دو ABI به‌تنهایی تضمین نمی‌کند همه دستگاه‌ها پشتیبانی شوند؛ وابستگی‌های Native و مدل گوشی نیز مؤثرند.
