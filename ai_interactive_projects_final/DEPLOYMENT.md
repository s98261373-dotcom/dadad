# 🚀 دليل الاستضافة الدائمة 24/7

## الخيار الأول: Render (الأسهل والأسرع)

### الخطوات:
1. اذهب إلى https://render.com
2. سجل دخول بـ GitHub
3. اضغط "New +" > "Web Service"
4. اختر مستودع GitHub
5. املأ البيانات:
   - **Name:** ai-projects
   - **Environment:** Python 3
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `python server.py`
6. اضغط "Create Web Service"
7. انتظر 2-3 دقائق وسيكون المشروع متاح!

---

## الخيار الثاني: Railway (سريع جداً)

### الخطوات:
1. اذهب إلى https://railway.app
2. سجل دخول بـ GitHub
3. اضغط "New Project" > "Deploy from GitHub"
4. اختر المستودع
5. Railway سيكتشف `requirements.txt` و `Procfile` تلقائياً
6. انتظر التشغيل!

---

## الخيار الثالث: Heroku (الأشهر)

### الخطوات:
1. ثبت Heroku CLI: `curl https://cli-assets.heroku.com/install.sh | sh`
2. سجل دخول: `heroku login`
3. أنشئ تطبيق: `heroku create your-app-name`
4. رفع الكود: `git push heroku main`
5. المشروع سيكون متاح على: `https://your-app-name.herokuapp.com`

---

## متغيرات البيئة المطلوبة:

```
OPENAI_API_KEY=your-key-here
```

أضفها في لوحة التحكم للخدمة المختارة.

---

## اختبر المشروع:

بعد الاستضافة، افتح الرابط وجرب:
- ⚔️ نقاش AI
- ⏰ آلة الزمن
- 📖 صانع القصص (مع الصوت!)

استمتع! 🔥
