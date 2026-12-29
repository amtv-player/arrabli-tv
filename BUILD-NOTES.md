# arrabli-tv — نسخة التلفزيون

- Repo: https://github.com/amtv-player/arrabli-tv
- Asset المنشور: `arrabli-tv.apk` (ثابت بهالاسم بكل إصدار حتى يشتغل رابط latest).
  الروابط المتحقَّق منها (HTTP 200 + حجم 25,515,445):
  https://github.com/amtv-player/arrabli-tv/releases/latest/download/arrabli-tv.apk
  https://github.com/amtv-player/arrabli-tv/releases/download/v1.0.0/arrabli-tv.apk
  ملاحظة: GitHub API لسا بيرجّع اسم قديم (arrabli-tv-1.0.0.2.apk) من الكاش، بس الرابط بيشتغل.
- **قاعدة**: قبل إرسال أي رابط، نزّله بـcurl وتأكد من 200 والحجم. ما نكتب رابط من الذاكرة، وخلّي اسم الملف ثابت بكل إصدار.
- Package: com.amtv.arrabli.tv، minSdk 21، targetSdk 33 (حتى لا يُطلب Foreground Service نوع mediaProjection)، leanback + banner.
- MainActivity: قائمة ريموت (معاينة / ابدأ الترجمة / خط / خلفية / تحميل النموذج). «معاينة» تلتقط إطار بعد ثانيتين وتعرضه مع حكم (سوداء أم لا).
- MirrorActivity: VirtualDisplay → ImageReader → رسم على SurfaceView (~11 إطار/ث) + OCR كل 1.2 ثانية على منطقة يحرّكها الريموت + ترجمة + نص عربي فوق الصورة. شريط أزرار أعلى الشاشة: ← → ▲ ▼ أكبر أصغر إيقاف.
- التوقيع: app/app.jks (نفس مفتاح arrabli، كلمة arrabli2026).
- البناء: نفس سلسلة الأدوات في /tmp/tc (JDK17 + Gradle 8.7 + AGP 8.5.2 + SDK 34).
- ملاحظة معمارية مهمة: طبقة التطبيق لا تُركّب فوق مدخل HDMI على تلفزيون أندرويد، ولهذا التطبيق يعرض صورة معكوسة داخل التطبيق مع العربي فوقها، بدل overlay فوق القناة.
