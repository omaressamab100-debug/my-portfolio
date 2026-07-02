# موقعي الشخصي - Portfolio

موقع Portfolio شخصي بسيط وبشكل عصري داكن.

## شكل الموقع

- Hero section متحركة مع جزيئات تفاعلية
- قسم "من أنا؟" مع إحصائيات
- قسم المهارات التقنية مع أشرطة التقدم
- قسم المشاريع
- نموذج تواصل
- تصميم متجاوب (موبايل + ديسكتوب)

## كيفية الرفع على GitHub Pages

### الخطوة 1: أنشئ Repository جديد على GitHub

1. افتح [github.com](https://github.com) و سجل دخولك
2. اضغط على الزر **New** (أو زر **+** فوق)
3. اسم الـ Repository: `my-portfolio` (أي اسم تحبه)
4. اختر **Public**
5. اضغط **Create repository**

### الخطوة 2: ارفع الملفات

#### الطريقة الأولى: رفع مباشر من المتصفح

1. في صفحة الـ Repository الجديد، اضغط **uploading an existing file**
2. اسحب كل الملفات من المجلد ده (index.html + مجلد assets) و افلتهم في الموقع
3. اضغط **Commit changes**

#### الطريقة الثانية: باستخدام Git

```bash
# افتح الترمينال في مجلد المشروع
git init
git add .
git commit -m "First commit"
git branch -M main
git remote add origin https://github.com/USERNAME/my-portfolio.git
git push -u origin main
```

استبدل `USERNAME` باسم المستخدم بتاعك على GitHub.

### الخطوة 3: فعل GitHub Pages

1. في الـ Repository، اذهب لـ **Settings** (فوق)
2. من القايمة الشمال، اختار **Pages**
3. في **Source**، اختار **Deploy from a branch**
4. في **Branch**، اختار `main` و المجلد `/ (root)`
5. اضغط **Save**

### الخطوة 4: استمتع! 🎉

بعد 2-5 دقايق، الموقع هيكون متاح على:
```
https://USERNAME.github.io/my-portfolio/
```

استبدل `USERNAME` باسم المستخدم بتاعك.

## تعديل المحتوى

عشان تعدل اسمك أو بياناتك، افتح ملف `index.html` و ابحث عن:
- `أحمد` ← غيره لاسمك
- `مطور ويب شغوف بتعلم تقنيات جديدة` ← غيره لوصفك
- `email@example.com` ← غيره لإيميلك
- `+20 123 456 7890` ← غيره لرقم تليفونك
- روابط GitHub / LinkedIn / Twitter ← غيرها لحساباتك

## التقنيات المستخدمة

- React + TypeScript + Vite
- Tailwind CSS
- تصميم داكن عصري (Dark Theme)
- Animations تفاعلية
- Glassmorphism effects
- Responsive Design
