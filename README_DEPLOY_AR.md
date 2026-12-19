# نشر بوت درع على Render

## الملفات
- `bot.py`: كود البوت (Telegram Long Polling).
- `requirements.txt`: المكتبات.
- `render.yaml`: إعداد خدمة Background Worker مع قرص دائم.
- `.env.example`: مثال محلي فقط؛ لا ترفع توكن حقيقياً.

## النشر
1. ارفع محتويات هذا المجلد إلى مستودع GitHub خاص.
2. في Render اختر New > Blueprint ثم اربط المستودع.
3. راجع الخدمة `defensive-security-bot` ثم وافق على إنشاءها.
4. أضف قيمة `BOT_TOKEN` من BotFather في Environment.
5. تأكد أن `OWNER_ID` هو معرّف مالك البوت الصحيح.
6. ابدأ النشر وراجع Logs. لا تستخدم Web Service؛ النوع المطلوب Background Worker لأن الكود يستخدم Polling.

## التخزين
إعداد Render يطلب قرصاً دائماً بحجم 1GB على المسار `/opt/render/project/src/data`.
قد يتطلب القرص وخطة العامل اشتراكاً مدفوعاً. لا تحذف القرص عند إعادة النشر.

## تنبيهات
- لا ترفع `.env` أو ترسل BOT_TOKEN لأي شخص.
- لا يحتوي هذا الأرشيف على توكن.
- المشروع يستخدم JSON محلياً؛ القرص الدائم ضروري للحفاظ على `data/users.json` والنسخ الاحتياطية.
- `index.html` المرفق منفصل عن بوت Telegram: محتواه خادم Express/Firebase وعميل API مدمجان في ملف واحد، ويحتاج فصلاً وإضافة مصادقة وحماية قبل نشره. لا تنشره كما هو على الإنترنت.
