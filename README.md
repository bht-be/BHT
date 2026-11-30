# BHT — تطبيق أندرويد (APK) عبر GitHub

## الخطوات

1. أنشئ مستودع (repository) جديد على GitHub.
2. ارفع **كل** محتويات هذا المجلد كما هي (بما فيها المجلد المخفي `.github`).
3. انتظر 3 إلى 5 دقائق، ثم افتح تبويب **Actions**.
4. افتح آخر عملية تشغيل (Build APK) وانزل إلى قسم **Artifacts**.
5. حمّل `BHT-apk`، فك الضغط، وثبّت الملف `app-debug.apk` على هاتفك.

> إذا لم تشتغل Actions تلقائياً: Actions ← Build APK ← Run workflow.

## ملاحظات مهمة

- **Firebase Auth**: أضف `localhost` في Firebase Console ← Authentication ← Settings ← Authorized domains، وإلا لن يعمل تسجيل الدخول داخل التطبيق.
- **الإشعارات**: `sw.js` يعتمد على Notification API ولا تعمل دائماً داخل WebView. لإشعارات حقيقية أضف المكتبة `@capacitor/local-notifications`.
- هذا الـ APK من نوع **debug** (للتجربة). للنشر على Play Store تحتاج APK/AAB موقّع.
- ملفات الموقع موجودة في المجلد `www/`. عند تعديل الموقع عدّل الملفات هناك وارفعها، وسيُبنى APK جديد تلقائياً.
