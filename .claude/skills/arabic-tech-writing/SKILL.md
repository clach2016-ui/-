---
name: arabic-tech-writing
description: Write or review technical documentation in Arabic (READMEs, guides, tutorials, comments) with consistent terminology and correct right-to-left Markdown. Use when the user asks for docs in Arabic or "اكتب توثيقاً بالعربية".
---

# الكتابة التقنية بالعربية

## المبادئ
- **الوضوح قبل البلاغة**: جمل قصيرة، فعل في أول الجملة، صوت معلوم.
- **اتساق المصطلحات**: اختر ترجمة واحدة لكل مصطلح والتزم بها في المستند كله.
- **لا تترجم ما لا يُترجم**: أسماء الأوامر والدوال والملفات والمكتبات تبقى كما هي داخل `code`.

## مسرد مقترح
| English | العربية |
|---|---|
| repository | مستودع |
| branch | فرع |
| commit | إيداع (commit) |
| pull request | طلب دمج |
| dependency | اعتمادية |
| deploy | نشر |
| build | بناء |
| bug | خلل / علّة |
| function | دالة |
| variable | متغيّر |
| framework | إطار عمل |
| environment variable | متغيّر بيئة |

## مشاكل الاتجاه (RTL) في Markdown
- ضع الأوامر والكود في **كتل منفصلة** بدلاً من دمجها وسط الجملة العربية حين تكون طويلة؛ الخلط يقلب ترتيب علامات الترقيم.
- إن بدأ السطر بكلمة إنجليزية أو رقم فابدأه بكلمة عربية لتجنّب انقلاب الاتجاه.
- في ملفات HTML استخدم `dir="rtl"` و`lang="ar"` على العنصر الجذري، و`dir="ltr"` على كتل الكود.
- استخدم الأرقام نفسها (0-9 أو ٠-٩) في المستند كله.

## هيكل README مقترح
1. اسم المشروع وسطر واحد يصف فائدته.
2. المتطلبات.
3. التثبيت (أوامر قابلة للنسخ).
4. الاستخدام مع مثال.
5. المساهمة والترخيص.
