# دليل النشر والاستضافة

هذا الدليل يشرح كيفية نشر موقع مؤسسة إتقان الدمام على Cloudflare Pages و GitHub.

## 📋 المتطلبات الأساسية

- حساب GitHub (مجاني)
- حساب Cloudflare (مجاني)
- Git مثبت على جهازك
- Node.js 18+ و pnpm

## 🚀 الخطوة 1: رفع المشروع إلى GitHub

### 1.1 إنشاء مستودع جديد على GitHub

1. اذهب إلى [github.com](https://github.com)
2. انقر على **+** في الزاوية العلوية اليمنى
3. اختر **New repository**
4. أدخل البيانات التالية:
   - **Repository name**: `itqan-dammam`
   - **Description**: موقع مؤسسة إتقان الدمام للمقاولات العامة
   - **Public**: اختر هذا الخيار
5. انقر **Create repository**

### 1.2 رفع الكود إلى GitHub

```bash
# انتقل إلى مجلد المشروع
cd /home/ubuntu/itqan-dammam

# هيّئ المستودع المحلي
git init
git add .
git commit -m "Initial commit: React website for Itqan Dammam"

# أضف المستودع البعيد
git remote add origin https://github.com/YOUR_USERNAME/itqan-dammam.git

# رفع الكود
git branch -M main
git push -u origin main
```

**ملاحظة**: استبدل `YOUR_USERNAME` باسم مستخدمك على GitHub.

## 🌐 الخطوة 2: نشر على Cloudflare Pages

### 2.1 ربط GitHub مع Cloudflare Pages

1. اذهب إلى [Cloudflare Dashboard](https://dash.cloudflare.com)
2. انقر على **Pages** في القائمة الجانبية
3. انقر **Connect to Git**
4. اختر **GitHub** كمزود الخدمة
5. اتبع خطوات المصادقة

### 2.2 اختيار المستودع

1. ابحث عن `itqan-dammam` في قائمة المستودعات
2. انقر **Connect**

### 2.3 إعدادات البناء

في صفحة إعدادات البناء، أدخل:

- **Project name**: `itqan-dammam`
- **Production branch**: `main`
- **Framework preset**: `None`
- **Build command**: `pnpm build`
- **Build output directory**: `dist/public`
- **Root directory**: `/` (اتركه فارغاً)

### 2.4 المتغيرات البيئية

لا توجد متغيرات بيئية مطلوبة لهذا المشروع.

### 2.5 النشر

1. انقر **Save and Deploy**
2. انتظر انتهاء عملية البناء (عادة 2-5 دقائق)
3. ستحصل على رابط مؤقت مثل: `https://itqan-dammam.pages.dev`

## 🔗 الخطوة 3: ربط نطاق مخصص (اختياري)

### 3.1 إذا كان لديك نطاق بالفعل

1. في لوحة تحكم Cloudflare Pages
2. اذهب إلى **Custom domains**
3. انقر **Set up a custom domain**
4. أدخل اسم النطاق (مثل: `itqan-dammam.com`)
5. اتبع التعليمات لتحديث DNS

### 3.2 إذا كنت تريد شراء نطاق جديد

1. في لوحة تحكم Cloudflare
2. اذهب إلى **Domain Registration**
3. ابحث عن النطاق المطلوب
4. اتبع خطوات الشراء
5. سيتم ربطه تلقائياً مع Cloudflare Pages

## 📝 عملية التحديث المستقبلية

بعد النشر الأول، أي تحديث على الكود سيتم نشره تلقائياً:

```bash
# قم بالتعديلات المطلوبة على الكود
# ثم رفعها إلى GitHub

git add .
git commit -m "وصف التعديلات"
git push origin main
```

Cloudflare Pages ستكتشف التغييرات تلقائياً وستعيد بناء الموقع.

## 🔍 التحقق من الحالة

### عبر Cloudflare Dashboard

1. اذهب إلى **Pages** → **itqan-dammam**
2. اختر **Deployments** لرؤية سجل النشر
3. انقر على أي نشر لرؤية التفاصيل

### عبر GitHub Actions

1. اذهب إلى مستودعك على GitHub
2. اختر **Actions**
3. ستجد سجل بجميع عمليات البناء والنشر

## 🚨 استكشاف الأخطاء

### المشكلة: فشل البناء

**الحل**:
1. تحقق من سجلات البناء في Cloudflare
2. تأكد من أن `pnpm build` يعمل محلياً
3. تحقق من وجود جميع الملفات المطلوبة

### المشكلة: الموقع يحمل ببطء

**الحل**:
1. استخدم Lighthouse في Chrome DevTools
2. قلل حجم الصور
3. استخدم lazy loading للمكونات

### المشكلة: الأنماط (CSS) لا تظهر بشكل صحيح

**الحل**:
1. امسح ذاكرة التخزين المؤقت للمتصفح (Ctrl+Shift+Delete)
2. تحقق من أن Tailwind CSS مثبت بشكل صحيح
3. أعد بناء المشروع: `pnpm build`

## 📊 مراقبة الأداء

### استخدام Cloudflare Analytics

1. في لوحة تحكم Cloudflare
2. اذهب إلى **Analytics**
3. ستجد إحصائيات عن:
   - عدد الزيارات
   - أوقات التحميل
   - الأخطاء

### استخدام Google Analytics (اختياري)

يمكنك إضافة Google Analytics للحصول على تحليلات أكثر تفصيلاً.

## 🔐 الأمان

### شهادات SSL/TLS

Cloudflare توفر شهادات SSL/TLS مجانية تلقائياً.

### رؤوس الأمان

تأكد من أن Cloudflare قد فعّلت:
- HTTP Security Headers
- DDoS Protection
- WAF (Web Application Firewall)

## 📞 الدعم

إذا واجهت أي مشاكل:

1. **Cloudflare Support**: https://support.cloudflare.com
2. **GitHub Support**: https://support.github.com
3. **Vite Documentation**: https://vitejs.dev
4. **React Documentation**: https://react.dev

---

**ملاحظة**: بعد النشر الناجح، الموقع سيكون متاحاً على الإنترنت 24/7 بدون تكاليف إضافية.
