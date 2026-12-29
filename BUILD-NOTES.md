# arrabli-tv — نسخة التلفزيون

- Repo: https://github.com/amtv-player/arrabli-tv — المصدر الكامل في `arrabli-tv-src.zip` (مشروع أندرويد كامل).
- Asset المنشور: `arrabli-tv.apk` (ثابت بهالاسم بكل إصدار حتى يشتغل رابط latest).
  الروابط المتحقَّق منها (HTTP 200 + حجم 25,515,445):
  https://github.com/amtv-player/arrabli-tv/releases/latest/download/arrabli-tv.apk
  https://github.com/amtv-player/arrabli-tv/releases/download/v1.0.0/arrabli-tv.apk
- قاعدة: قبل إرسال أي رابط، نزّله بـcurl وتأكد من 200 والحجم. ما نكتب رابط من الذاكرة، وخلّي اسم الملف ثابت بكل إصدار.

## البناء
1. فكّ الـzip في /tmp/tv.
2. مفتاح التوقيع: `arrabli-keystore.jks` من المستودع الخاص `amtv-player/arrabli-private` (الاسم والكلمات في `KEY.txt` هناك). انسخه إلى `app/app.jks` — ملف `app/build.gradle` بيقرأ `storeFile file("app.jks")`. المفتاح ما بينرفع على مستودع عام.
3. `local.properties` فيه `sdk.dir=<Android SDK>`.
4. سلسلة الأدوات: JDK 17 (Temurin) + Gradle 8.7 + AGP 8.5.2 + compileSdk/targetSdk 34 + ML Kit text-recognition 16.0.1 + translate 17.0.3.
5. `gradle --no-daemon assembleRelease` → `app/build/outputs/apk/release/app-release.apk`.
6. ارفع الـAPK كأصل إصدار جديد باسم `arrabli-tv.apk` بالضبط.

## البنية
- Package: `com.amtv.arrabli.tv`، minSdk 21، targetSdk 33 (حتى لا يُطلب Foreground Service نوع mediaProjection)، leanback + banner.
- `MainActivity`: قائمة ريموت (معاينة / ابدأ الترجمة / خط / خلفية / تحميل النموذج). «معاينة» تلتقط إطار بعد ثانيتين وتعرضه مع حكم (سوداء أم لا).
- `MirrorActivity`: VirtualDisplay → ImageReader → رسم على SurfaceView (~11 إطار/ث) + OCR كل 1.2 ثانية على منطقة يحرّكها الريموت + ترجمة + نص عربي فوق الصورة. شريط أزرار أعلى الشاشة: ← → ▲ ▼ أكبر أصغر إيقاف.

## ملاحظة معمارية
طبقة التطبيق لا تُركّب فوق مدخل HDMI على تلفزيون أندرويد، ولهذا التطبيق يعرض صورة معكوسة داخل التطبيق مع العربي فوقها، بدل overlay فوق القناة.

## غير متحقَّق
ما انجرّب على تلفزيون أندرويد إطلاقاً: لا المعاينة ولا النسخ ولا الأداء.
