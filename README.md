المدير الذكي DXN - نسخة اتصال API

طريقة النشر على Vercel:
1) ارفع مجلد المشروع (index.html و api/chat.js و package.json) إلى مستودع GitHub جديد.
2) من Vercel اختر Add New Project ثم Import مستودع GitHub.
3) بعد النشر: Project Settings > Environment Variables.
4) أضف متغير:
   Name: OPENAI_API_KEY
   Value: مفتاح API الجديد الخاص بك
   Environment: Production (ويمكن اختيار Preview وDevelopment إذا رغبت)
5) احفظ ثم أعد Deployment.
6) افتح الموقع، اكتب سؤالًا في صندوق المحادثة، وجرب.

مهم:
- لا تضع مفتاح API داخل index.html أو في أي كود يظهر للمتصفح.
- إذا سبق أن شاركت مفتاحًا في محادثة أو صورة، ألغِه من لوحة API وأصدر مفتاحًا جديدًا.
- استهلاك API قد يكون مدفوعًا وفق حسابك واستخدامك.
- الواجهة ترسل رسالة واحدة في كل طلب؛ سجل المحادثة لا يحفظ على الخادم في هذه النسخة.
