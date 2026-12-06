# BHT — تطبيق أندرويد (APK) عبر GitHub

## الخطوات

1. أنشئ مستودع (repository) جديد على GitHub.
2. ارفع **كل** محتويات هذا المجلد كما هي (بما فيها المجلد المخفي `.github`).
3. انتظر 3 إلى 5 دقائق، ثم افتح تبويب **Actions**.
4. افتح آخر عملية تشغيل (Build APK) وانزل إلى قسم **Artifacts**.
5. حمّل `BHT-apk`، فك الضغط، وثبّت الملف `app-debug.apk` على هاتفك.

> إذا لم تشتغل Actions تلقائياً: Actions ← Build APK ← Run workflow.

## ما الجديد في هذه النسخة

- **أيقونة التطبيق:** حرف B أبيض على خلفية حمراء، مولّدة تلقائياً من المجلد `assets/` أثناء البناء. لتغيير الشعار استبدل `assets/icon-only.png` و`icon-foreground.png` (مقاس 1024×1024).
- **شاشة البداية (Splash):** `assets/splash.png`.
- **التحميل:** في `www/index.html` لم يعد الموقع يعرض الرقم 0 أو "No posts yet" قبل وصول المنشورات. تظهر دائرة تحميل صغيرة في الـ Feed وفوق المنشورات في الصفحة الرئيسية، وتظهر كلمة Loading في أول صفحة قبل قبول الشروط، وبعد 12 ثانية تظهر رسالة "Connecting… check your internet".

## ملاحظات مهمة

- **Firebase Auth**: أضف `localhost` في Firebase Console ← Authentication ← Settings ← Authorized domains، وإلا لن يعمل تسجيل الدخول داخل التطبيق.
- **الإشعارات**: `sw.js` يعتمد على Notification API ولا تعمل دائماً داخل WebView. لإشعارات حقيقية أضف المكتبة `@capacitor/local-notifications`.
- هذا الـ APK من نوع **debug** (للتجربة). للنشر على Play Store تحتاج APK/AAB موقّع.
- ملفات الموقع موجودة في المجلد `www/`. عند تعديل الموقع عدّل الملفات هناك وارفعها، وسيُبنى APK جديد تلقائياً.

## تحديث الوضع الداكن والنوتس (Dark mode + Notes)

- `www/index.html` أصبح مطابقاً لنسخة الـ HTML الأحدث (الشات الخاص، النوتس بشكل إنستغرام، دائرة تحميل الشات، الوضع الداكن في Settings).
- ما زالت ملفات التطبيق الخاصة بالـ APK موجودة: ملفات `vendor/` المحلية، شاشة البداية (Splash)، و`BHT_WEB_URL` لروابط المشاركة.
- **الوضع الداكن:** Settings ← Dark mode (On / Off / Use device settings). في الـ APK يبقى شريط الحالة (Status bar) وردياً `#FD267A` بأيقونات بيضاء، ويتغير شريط التنقل مع الوضع عبر إضافة صغيرة موجودة في `.github/native/` ويضيفها الـ workflow تلقائياً أثناء البناء.
