# FSP Hannover Studio · Beta 1.0 (GitHub Pages PWA)

حزمة جاهزة للرفع مباشرة على **GitHub Pages** لتشغيل وتثبيت التطبيق على الموبايل والتابلت (أندرويد وiOS والكمبيوتر) أوفلاين بالكامل.

## خطوات الرفع على GitHub.com (دقيقتين)
1. أنشئ Repository جديد على [github.com/new](https://github.com/new) (مثلاً باسم `fsp-hannover-studio`) واجعله **Public** (للاستخدام المجاني لـ GitHub Pages).
2. فك ضغط ملف `FSP_Hannover_Studio_GitHub_PWA.zip` وارفع كل الملفات اللي جواه (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon.svg`, `.nojekyll`) إلى الصفحة الرئيسية للـ Repository عبر **Add file → Upload files** ثم اضغط **Commit changes**.
3. افتح تبويب **Settings → Pages**، وتحت **Build and deployment** اختر:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` ومجلد `/ (root)` ثم اضغط **Save**.
4. بعد دقيقة تقريبًا هيظهرلك رابط التطبيق: `https://<username>.github.io/fsp-hannover-studio/`

## تثبيته كبرنامج على الموبايل أو التابلت (11.5 بوصة)
- افتح الرابط من **Chrome** على الأندرويد أو التابلت.
- اضغط على **تثبيت التطبيق / Install app** من قائمة المتصفح (أو من داخل **مركز التجربة → عن النسخة → تثبيت التطبيق**).
- هينزل بأيقونة مستقلة وملء الشاشة ويشتغل **أوفلاين بالكامل** بعد أول فتحة.
- تقدر كمان تستخدم نفس رابط GitHub Pages في **PWABuilder** أو **WebIntoApp** لو حابب تستخرج منه ملف `.apk`.
