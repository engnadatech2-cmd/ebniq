━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🚀 دليل الرفع والتشغيل — سوار اللغة العربية
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📋 الخطوة ١: Firebase (مرة واحدة فقط — ٥ دقائق)
────────────────────────────────────────
١. افتحي: console.firebase.google.com
٢. اختاري مشروع: book-app-be7de
٣. من القائمة الجانبية: Authentication
   → Sign-in method
   → Email/Password
   → اضغطي "تفعيل" ← Enable
   → حفظ ✓

٤. من القائمة: Firestore Database → Rules
   امسحي كل القواعد والصقي هذا:

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read: if request.auth.uid == userId ||
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
      allow write: if get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
    match /books/{bookId}/pages/{pageId} {
      allow read: if request.auth != null;
      allow write: if get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
    match /progress/{userId}/{document=**} {
      allow read, write: if request.auth.uid == userId;
    }
  }
}

   → Publish ✓

📋 الخطوة ٢: إنشاء حساب الأدمن (مرة واحدة)
────────────────────────────────────────
١. Authentication → Users → Add User:
   Email: admin@sawar-book.app
   Password: [اختاري كلمة سر قوية]
   → Add User ✓
   → انسخي الـ UID (الكود الطويل في العمود الأول)

٢. Firestore → Data → Start Collection:
   Collection ID: users
   Document ID: [الـ UID الذي نسختيه]
   Fields:
   + username   (string): admin
   + role       (string): admin
   + expiryDate (timestamp): 2030-12-31
   + createdAt  (timestamp): [اليوم]
   → Save ✓

📋 الخطوة ٣: وضع صور الكتاب
────────────────────────────────────────
ضعي صور صفحات الكتاب في:
[مجلد المشروع] → public → pages

أسماء الملفات:
page-001.jpg
page-002.jpg
...
page-120.jpg

📋 الخطوة ٤: بناء المشروع (Build)
────────────────────────────────────────
افتحي Terminal في مجلد المشروع واكتبي:

npm run build

ستشاهدين: ✓ built in 1.63s
مجلد dist/ أصبح جاهزاً ✓

📋 الخطوة ٥: الرفع على Cloudflare Pages (مجاناً)
────────────────────────────────────────
١. افتحي: pages.cloudflare.com
٢. اضغطي "Create a project" → "Direct Upload"
٣. Project name: sawar-book
٤. اسحبي مجلد dist/ كاملاً إلى المربع
٥. اضغطي "Deploy site" ✓
٦. رابط التطبيق جاهز: https://sawar-book.pages.dev 🎉

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ التطبيق يعمل الآن بكامل طاقته!
شاركي الرابط مع الأطفال والطلاب وادخلي بـ admin للوحة التحكم.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
