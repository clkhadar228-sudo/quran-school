# المدرسة القرآنية: Firebase و GitHub Pages

## Firebase (console.firebase.google.com)
1. أنشئ مشروعاً، ثم أضف تطبيق ويب (</>) وانسخ إعداداته إلى `config.js`.
2. Authentication: فعّل Email/Password، ثم من Settings > User actions ألغِ السماح بإنشاء الحسابات. أضف المستخدمين من Users.
3. Firestore Database: أنشئ القاعدة بوضع Production، ثم الصق `firestore.rules` في تبويب Rules واضغط Publish.
4. في Firestore أنشئ مجموعة `profiles`. لكل مستخدم مستند معرّفه هو User UID:
   - المدير: `role` (string) = `admin`
   - المعلّم: `role` (string) = `teacher` و `cls` (number) = 0 أو 1 أو 2 أو 3

## GitHub
1. أنشئ مستودعاً عاماً (Public) وارفع كل الملفات (Add file > Upload files).
2. Settings > Pages > Deploy from a branch > `main` / root.
3. رابطك: `https://USERNAME.github.io/REPO/`
4. في Firebase: Authentication > Settings > Authorized domains أضف `USERNAME.github.io`.

المستودع العام لا يحمي الملفات: الحماية في `firestore.rules`. لا ترفع أبداً بيانات الطلاب أو كلمات المرور أو ملف service account.

## على الجوال
أندرويد: Chrome ثم «تثبيت التطبيق». آيفون: Safari ثم مشاركة > «إضافة إلى الشاشة الرئيسية».
