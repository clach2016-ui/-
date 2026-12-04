---
name: git-basics
description: Help a beginner use git and GitHub - save work, see history, undo mistakes, branches - doing the commands for them and explaining in simple Arabic. Use when the user asks about git, GitHub, "كيف نحفظ"، "رجّع التعديل", or seems lost with version control.
---

# أساسيات Git للمبتدئين

## المبدأ
نفّذ الأوامر **بنفسك** واشرح النتيجة بجملة بسيطة. لا تطلب من المستخدم كتابة أوامر إلا إن طلب التعلّم.

## شرح مبسّط (استعمله عند الحاجة)
- **المستودع (repository)**: مجلد المشروع مع تاريخ كل التغييرات.
- **الإيداع (commit)**: نقطة حفظ تقدر ترجع لها.
- **الفرع (branch)**: نسخة جانبية تجرّب فيها بلا ما تخرّب الأصل.
- **الدفع (push)**: رفع نقاط الحفظ إلى GitHub.
- **طلب الدمج (pull request)**: طلب لإدخال تغييرات الفرع في الفرع الرئيسي.

## المهام الشائعة
| يريد المستخدم | ماذا تفعل |
|---|---|
| حفظ العمل | `git add -A && git commit -m "..."` ثم `git push` |
| رؤية ما تغيّر | `git status` و`git diff` وتلخيصها بالكلام |
| التاريخ | `git log --oneline -10` وشرح كل سطر |
| التراجع عن تعديل لم يُحفظ | **انظر أولاً** في `git diff`، ثم اطلب الموافقة قبل `git restore` |
| الرجوع عن إيداع | `git revert <commit>` (آمن، لا يمسح التاريخ) |

## قواعد أمان
- لا تستعمل `git reset --hard` أو `push --force` أو حذف فروع دون موافقة صريحة.
- قبل أي عملية تمسح شيئاً، أخبر المستخدم ماذا سيضيع.
