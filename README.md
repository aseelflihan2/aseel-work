خط عمل أسيل — نسخة موقع مستقل

الرفع على GitHub Pages:
1. أنشئ مستودعاً جديداً على GitHub، وارفع الملف index.html في جذره.
2. من Settings ثم Pages: اختر Branch main والمجلد root، ثم Save.
3. بعد دقيقة يصبح الرابط: https://<اسم-الحساب>.github.io/<اسم-المستودع>/

ما تفعله الصفحة:
- تقرأ جدول Google Sheets المنشور للقراءة كل عشر ثوانٍ عبر رابط gviz.
- التبويبات: الطابور، الدردشة، المراجعة، الملاحظات، المزيد.
- الطابور: بطاقة لكل مهمة من تبويب State، فيها «المطلوب منك»، والمرحلة، وسلّم الثماني، والبوابة.
- الدردشة: رسائل تبويب Chat، ولكل خبير أيقونة ولون ثابت.
- المزيد: الصور، الفيديوهات، التعليمات بإصدار، الملخص، البرومبتات (تبويبات اختيارية في الجدول؛ تُقرأ إن وُجدت).
- أعلى الصفحة: «آخر تحديث» وزر «حدّث الآن».

أعمدة الجدول:
- Chat: time, author, text, kind
- State: task_id, title, channel, platform, stage, stage_name, status, waiting_on, last_update
- اختيارية: Notes (text, status)، Images (title, status)، Videos (title, status)، Instructions (text, version)، Summary (text, at)، Prompts (title, version)
