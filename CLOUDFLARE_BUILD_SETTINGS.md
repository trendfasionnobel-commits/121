# إعدادات Cloudflare Pages الصحيحة

## ⚙️ إعدادات البناء

عند إنشاء مشروع جديد على Cloudflare Pages، استخدم الإعدادات التالية **بالضبط**:

### 1. معلومات المشروع

| الحقل | القيمة |
|------|-------|
| **Project name** | `itqan-dammam` |
| **Production branch** | `main` |

### 2. إعدادات البناء

| الحقل | القيمة |
|------|-------|
| **Framework preset** | `None` |
| **Build command** | `pnpm install && pnpm build` |
| **Build output directory** | `dist/public` |
| **Root directory** | (اتركه فارغاً) |

### 3. متغيرات البيئة

**لا توجد متغيرات بيئة مطلوبة** - اتركها فارغة.

---

## 🔧 خطوات التكوين في Cloudflare

### الخطوة 1: فتح إعدادات البناء

1. اذهب إلى [Cloudflare Dashboard](https://dash.cloudflare.com)
2. اختر **Pages**
3. اختر مشروعك `itqan-dammam`
4. اذهب إلى **Settings** → **Builds & deployments**

### الخطوة 2: تحديث Build Command

```
pnpm install && pnpm build
```

**اضغط على Save**

### الخطوة 3: تحديث Build Output Directory

```
dist/public
```

**اضغط على Save**

### الخطوة 4: التحقق من Node Version

1. اذهب إلى **Settings** → **Environment**
2. تأكد من أن **Node.js version** مضبوطة على `18.x` أو أحدث
3. إذا لم تكن موجودة، أضفها:
   - **Variable name**: `NODE_VERSION`
   - **Value**: `18.17.0`

---

## ✅ التحقق من الإعدادات

بعد حفظ الإعدادات:

1. اذهب إلى **Deployments**
2. انقر على **Trigger deployment** → **Deploy latest commit**
3. انتظر انتهاء البناء (عادة 3-5 دقائق)

### علامات النجاح ✅

- ✅ البناء اكتمل بنجاح
- ✅ الموقع متاح على الرابط المؤقت
- ✅ لا توجد أخطاء في السجلات

---

## 🐛 استكشاف الأخطاء الشائعة

### المشكلة: `pnpm: command not found`

**الحل**: أضف متغير بيئة:
- **Variable name**: `NPM_FLAGS`
- **Value**: `--prefer-offline`

### المشكلة: `dist/public not found`

**الحل**: تأكد من:
1. أن `Build output directory` هو `dist/public` (بالضبط)
2. أن `Build command` يحتوي على `pnpm build`

### المشكلة: الأنماط (CSS) لا تظهر

**الحل**: امسح الذاكرة المؤقتة:
1. في Cloudflare Pages، اذهب إلى **Deployments**
2. انقر على **Trigger deployment** → **Deploy latest commit**

---

## 📋 قائمة التحقق النهائية

- [ ] تم ربط GitHub بنجاح
- [ ] تم اختيار الفرع `main`
- [ ] Build command: `pnpm install && pnpm build`
- [ ] Build output directory: `dist/public`
- [ ] لا توجد متغيرات بيئة مطلوبة
- [ ] Node.js version: 18.x أو أحدث
- [ ] البناء الأول نجح
- [ ] الموقع متاح على الإنترنت

---

## 🚀 بعد النشر الناجح

1. **ربط نطاق مخصص** (اختياري):
   - اذهب إلى **Custom domains**
   - أضف نطاقك

2. **تفعيل الميزات الإضافية** (اختياري):
   - Analytics
   - Page Rules
   - Security

3. **إعداد التحديثات التلقائية**:
   - أي push إلى GitHub سيؤدي إلى نشر تلقائي

---

**ملاحظة**: إذا استمرت المشاكل، تحقق من سجلات البناء في Cloudflare Pages للحصول على رسائل الخطأ المفصلة.
