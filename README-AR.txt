KANDA TECH - تحويل الحزمة إلى تطبيق أندرويد
============================================

محتويات الحزمة: index.html + manifest.webmanifest + sw.js + مجلد icons

الطريقة 1 (الأسهل، بدون برمجة): PWABuilder
1) ارفع محتويات هذا المجلد على استضافة مجانية بـ HTTPS (Netlify Drop أو GitHub Pages أو Cloudflare Pages).
2) افتح pwabuilder.com والصق رابط موقعك واضغط Start.
3) اختر Package for stores ثم Android ثم Generate.
4) نزّل الملف: ستجد APK للتجربة على هاتفك، وAAB للرفع على Google Play.
5) انقل ملف APK للهاتف وافتحه ووافق على التثبيت من مصدر غير معروف.

الطريقة 2 (تطبيق مستقل يعمل بدون استضافة): Capacitor + Android Studio
المتطلبات: Node.js وAndroid Studio.
  mkdir kanda-app && cd kanda-app
  npm init -y
  npm i @capacitor/core @capacitor/cli @capacitor/android
  npx cap init "KANDA TECH" com.kandatech.calculator --web-dir=www
  mkdir www   # انسخ داخله index.html وmanifest.webmanifest وsw.js ومجلد icons
  npx cap add android
  npx cap sync
  npx cap open android
ثم من Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
لأيقونة التطبيق: Right click على res > New > Image Asset واختر icons/icon-512.png.

ملاحظة: الخطوط (Rajdhani) تُحمَّل من الإنترنت؛ بدون اتصال يستخدم التطبيق خطًا بديلًا بنفس الشكل تقريبًا.
