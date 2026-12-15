# تطبيق: من جوامع دعاء النبي ﷺ (أندرويد)

## كيف تحصل على ملف APK (أسهل طريقتين)

### الطريقة ١: Android Studio (على الكمبيوتر)
1. ثبّت Android Studio ثم File > Open واختر هذا المجلد.
2. انتظر انتهاء مزامنة Gradle.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. الملف يظهر في: app/build/outputs/apk/debug/app-debug.apk

### الطريقة ٢: GitHub Actions (بدون تثبيت شيء)
1. أنشئ مستودعًا خاصًا على GitHub وارفع محتويات هذا المجلد كاملًا (مع المجلد المخفي .github).
2. افتح تبويب Actions > Build APK > Run workflow.
3. بعد دقائق نزّل الملف doaa-app-apk من قسم Artifacts.

ثم انقل app-debug.apk إلى الجوال وثبّته (فعّل "التثبيت من مصادر غير معروفة").

## تعديل الأدعية الأصلية
ملف app/src/main/assets/duas.js

## خط الثلث
المشروع جاهز لخط الثلث لكنه لا يحمل ملف الخط نفسه.
ضع ملف الخط في app/src/main/assets/fonts/ باسم thuluth.ttf (أو thuluth.otf) قبل البناء.
بدون الملف يعرض التطبيق خط نسخ عاديًا.

## الترقيم
الرقم المعروض هو رقم الصفحة، ويتبع موضع الدعاء ويتحدث تلقائيًا بعد كل نقل أو إضافة أو حذف.
