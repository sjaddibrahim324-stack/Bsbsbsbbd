# اختبار الفارسية مع یزدان

## التشغيل على Render
1. ارفع هذا المجلد على GitHub.
2. على render.com: New > Web Service من نفس الـ repo.
3. Build Command: `npm install`  |  Start Command: `npm start`
4. من Environment ضيف:
   - `ANTHROPIC_API_KEY` (من console.anthropic.com)
   - `UPSTASH_REDIS_REST_URL` و `UPSTASH_REDIS_REST_TOKEN` (من console.upstash.com، قاعدة Redis مجانية)
   - `VAPID_PUBLIC` و `VAPID_PRIVATE` (ولّدهم مرة وحدة بالأمر `npx web-push generate-vapid-keys`)

## ملاحظات
- الاختبار يبدي ساعة عشوائية (9 أو 10 أو 11 أو 12 بالليل بتوقيت بغداد)، وما يبدي إلا إذا اكو واحد داخل.
- الخطة المجانية على Render تنام، فالسيرفر لازم يبقى شغّال وقت الاختبار.

- الصور (تنضغط تلقائياً) والفيديوهات (حد أقصى 12 ميغا، mp4 أو mov أو webm) تنحفظ بـ Redis. لما يزيد الحجم عن 150 ميغا تنحذف الأقدم (غيّره بـ `MEDIA_BUDGET_MB`).
- حد البحث اليومي: `SEARCH_CAP_PER_DAY` (الافتراضي 300).
