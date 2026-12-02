# طماطة لايف (Tomato Live)

بث من الموبايل إلى YouTube أو TikTok عبر RTMP، مع أوفرلاي أسماء (يوتيوب) وربط Chiaki لشاشة PS4.

## تحويله إلى APK (بدون جهاز كمبيوتر قوي)
1. سوّي مستودع GitHub جديد وارفع كل محتويات هذا المجلد.
2. تاب Actions > Build APK > Run workflow.
3. بعد ما يخلص، نزّل `TomatoLive-apk` من Artifacts وركّب الـ APK.
(أو افتح المجلد بـ Android Studio وسوّي Build > Build APK.)

## ملاحظات
- تيك توك: تحتاج Server URL و Stream Key من LIVE Studio (للحسابات المؤهلة). ما فيه قراءة داعمين رسمية لتيك توك.
- يوتيوب: الأسماء تحتاج OAuth token (قراءة Data API v3).
- Chiaki: لازم تنقل سورسه (GPLv3) وتوصل مخرج الفيديو بـ `engine.gameSurface()`. بدونه التطبيق يبث الكاميرا فقط.
- الأسطر المعلّمة VERIFY تعتمد على نسخة RootEncoder.
