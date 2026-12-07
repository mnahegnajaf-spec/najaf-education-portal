# مشروع تطبيق أندرويد أوفلاين — بوابة الكوادر والمدارس

هذا المشروع يغلّف ملف HTML الموحّد (`app/src/main/assets/index.html`) داخل تطبيق أندرويد يعمل **دون إنترنت بالكامل (Offline)** عبر `WebView` مع تفعيل `domStorageEnabled` لحفظ التعديلات والإضافات محلياً على جهاز المستخدم.

## خطوات بناء ملف `APK` جاهز للتثبيت

### عبر Android Studio:
1. افتح مجلد المشروع في **Android Studio**.
2. انتظر انتهاء مزامنة Gradle (`Gradle Sync`).
3. من القائمة العلوية اختر: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. بعد اكتمال البناء، ستجد ملف الـ APK في المسار:
   `app/build/outputs/apk/debug/app-debug.apk`

### عبر سطر الأوامر (CLI):
```bash
./gradlew assembleDebug
```