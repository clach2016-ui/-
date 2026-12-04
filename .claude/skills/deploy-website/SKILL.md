---
name: deploy-website
description: Put a website or app online so others can open it with a link - choose the simplest free hosting, prepare the files, and walk the user through the few clicks only they can do. Use when the user asks to publish, host, deploy, "ننشر الموقع", or "نحب نعطي رابط لصحابي".
---

# نشر الموقع على الإنترنت

## اختر أبسط طريقة
| نوع المشروع | الاستضافة المقترحة (مجانية) |
|---|---|
| صفحات ثابتة (HTML/CSS/JS) | GitHub Pages، أو Netlify / Cloudflare Pages |
| React / Vue / Next.js | Vercel أو Netlify |
| خادم Python / Node مع قاعدة بيانات | Render أو Railway أو Fly.io |

## الخطوات
1. **جهّز المشروع**: تأكد أنه يعمل محلياً، وأن الصفحة الرئيسية اسمها `index.html`
   (للمواقع الثابتة)، وأن أمر البناء (`npm run build`) ينجح.
2. **لا أسرار في الكود**: مفاتيح الـ API وكلمات السر تُوضع في متغيّرات البيئة في لوحة الاستضافة، لا في المستودع.
3. **احفظ وارفع** العمل إلى GitHub (انظر `git-basics`).
4. **ما يفعله المستخدم بنفسه** (لأنه يحتاج حسابه): اشرحه بخطوات مرقّمة قصيرة، مثلاً لـ GitHub Pages:
   Settings ← Pages ← Source: اختر الفرع ← Save، ثم انتظر دقيقة واحصل على الرابط.
5. **تحقّق** من الرابط بعد النشر: الصفحة تفتح، الصور تظهر، الروابط تعمل، والعرض جيد على الهاتف.

## انتبه
- النشر يجعل المحتوى **عاماً**؛ نبّه المستخدم قبل نشر أي معلومات شخصية.
- الروابط النسبية (`./style.css`) أسلم من المطلقة (`/style.css`) على GitHub Pages.
