# DARSNI - دَرِّسني
## التشغيل (Python 3.10+)
    python -m venv .venv
    source .venv/bin/activate        # ويندوز: .venv\Scripts\activate
    pip install -r requirements.txt
    cp .env.example .env             # ويندوز: copy .env.example .env
    uvicorn server:app
ثم افتح http://localhost:8000

## ملف .env
- ANTHROPIC_API_KEY: مفتاح من console.anthropic.com (يبقى في الخادم فقط)
- AI_MODEL: اسم النموذج
- ADMIN_TOKEN: كلمة سر طويلة لرفع الكتب

## ملاحظات
- لا حاجة لبرنامج OCR: تُرسل صورة الصفحة الأصلية إلى النموذج فيقرأها.
- هيكل الكتب الأربعة في seed.py. تعديله يتطلب حذف darsni.db (يحذف التقدم أيضاً).
- راجع هيكل أي كتاب جديد قبل اعتماده، فهو مستخرج آلياً.
- لا يوجد تسجيل دخول ولا تحديد لعدد الطلبات: لا تنشره على الإنترنت قبل إضافتهما.
