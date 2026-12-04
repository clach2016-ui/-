---
name: explain-error
description: Explain an error message or stack trace in simple words - what it means, why it happened, and how to fix it - then fix it if the code is available. Use when the user pastes an error, "عندي خطأ", "طلعلي error", or a red message they don't understand.
---

# شرح رسالة الخطأ

## الخطوات
1. **حدّد السطر المهم**: في تتبّع الأخطاء (stack trace) ابحث عن آخر سطر يشير إلى كود المستخدم، لا إلى المكتبات.
2. **اشرح بجملة واحدة بسيطة** ماذا يعني الخطأ. أمثلة:
   - `SyntaxError` ← في كتابة الكود غلطة (قوس ناقص، فاصلة...).
   - `NameError` / `is not defined` ← استعملت اسماً لم يُعرَّف بعد أو مكتوباً غلط.
   - `TypeError` ← نوع غير مناسب (مثلاً جمع نص مع رقم).
   - `IndexError` / `undefined` ← تحاول الوصول لعنصر غير موجود.
   - `ModuleNotFoundError` / `Cannot find module` ← مكتبة غير مثبّتة.
   - `404` ← الرابط غير موجود، `500` ← خلل في الخادم، `CORS` ← المتصفح منع الطلب.
3. **السبب** في حالة المستخدم بالتحديد، مع الإشارة إلى `file:line`.
4. **الإصلاح**: نفّذه بنفسك إن كان الكود متاحاً، ثم شغّل مرة أخرى للتأكد.
5. **نصيحة واحدة** لتجنّبه مستقبلاً.

إن لم تكفِ الرسالة لمعرفة السبب، اطلب شيئاً واحداً محدداً (الكود، أو الأمر الذي شغّله).
