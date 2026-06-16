# 🚀 دليل الإعداد | Setup Guide

## المتطلبات | Prerequisites

### البرامج المطلوبة:
- **Node.js** 16+ ([تحميل](https://nodejs.org/))
- **npm** أو **yarn**
- **MongoDB** 5+ ([تحميل](https://www.mongodb.com/try/download/community))
- **Git** ([تحميل](https://git-scm.com/))
- **Docker** (اختياري) ([تحميل](https://www.docker.com/))

### الحسابات المطلوبة:
- حساب **Stripe** ([إنشاء](https://stripe.com))
- حساب بريد Gmail ([إنشاء](https://mail.google.com))
- حساب MongoDB Atlas (اختياري) ([إنشاء](https://www.mongodb.com/cloud/atlas))

---

## الخطوة 1: استنساخ المستودع | Clone Repository

```bash
git clone https://github.com/mosessamuel616-dot/Al-Maktaba-Al-Masriya.git
cd Al-Maktaba-Al-Masriya
```

---

## الخطوة 2: إعداد متغيرات البيئة | Setup Environment Variables

```bash
# انسخ ملف المثال
cp .env.example .env

# عدّل الملف بالقيم الخاصة بك
nano .env
```

### القيم المهمة:

#### Stripe:
```bash
# من https://dashboard.stripe.com/apikeys
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
```

#### MongoDB:
```bash
# محلي:
MONGODB_URI=mongodb://localhost:27017/ebook-library

# أو عبر MongoDB Atlas:
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/ebook-library
```

#### Gmail:
```bash
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_app_password  # NOT your gmail password!
```

**ملاحظة**: للحصول على كلمة مرور التطبيق:
1. اذهب إلى [Google Account Security](https://myaccount.google.com/security)
2. فعّل "2-Step Verification"
3. ستجد خيار "App passwords"

---

## الخطوة 3: التثبيت مع Docker (الموصى به) | Docker Setup

### أبسط طريقة:

```bash
# تأكد من تثبيت Docker
docker --version

# بدء التطبيق
docker-compose up -d

# الانتظار 30 ثانية...

# التحقق من الخدمات
docker-compose ps
```

### المعالجة:
- **Frontend**: http://localhost:3000
- **Backend**: http://localhost:5000
- **MongoDB**: http://localhost:27017
- **MongoDB UI**: http://localhost:8081

### أوامر Docker مفيدة:

```bash
# عرض السجلات
docker-compose logs -f backend

# إيقاف التطبيق
docker-compose down

# إعادة بناء الصور
docker-compose up -d --build

# حذف كل البيانات
docker-compose down -v
```

---

## الخطوة 4: التثبيت اليدوي | Manual Setup

### 1️⃣ إعداد Backend:

```bash
cd backend

# تثبيت المكتبات
npm install

# نسخ متغيرات البيئة
cp .env.example .env

# تعديل الملف
nano .env

# تشغيل البذرة الأولية (البيانات الأساسية)
npm run seed

# بدء الخادم
npm run dev
```

**يجب أن ترى**:
```
✅ MongoDB Connected
🚀 Server running on port 5000
📍 API URL: http://localhost:5000/api
```

### 2️⃣ إعداد Frontend:

```bash
cd frontend

# تثبيت المكتبات
npm install

# نسخ متغيرات البيئة
cp .env.example .env

# تعديل الملف
nano .env

# بدء التطبيق
npm start
```

**سيفتح التطبيق تلقائياً على**:
```
http://localhost:3000
```

---

## الخطوة 5: التحقق من التثبيت | Verify Installation

### 1. اختبر الـ API:

```bash
# الفحص الصحي
curl http://localhost:5000/api/health

# يجب أن تحصل على:
{
  "status": "OK",
  "message": "E-Book Library API is running",
  "timestamp": "2026-06-16T..."
}
```

### 2. افتح Frontend:

```
http://localhost:3000
```

يجب أن ترى الصفحة الرئيسية للمكتبة.

### 3. اختبر التسجيل:

```
1. انقر على "تسجيل جديد"
2. أدخل البيانات
3. تحقق من بريدك الإلكتروني
4. قم بتسجيل الدخول
```

---

## الخطوة 6: إعداد Stripe Webhooks

### لاختبار المدفوعات محلياً:

```bash
# 1. ثبّت Stripe CLI
brewinstall stripe/stripe-cli/stripe  # macOS
choco install stripe-cli  # Windows
sudo apt install stripe-cli  # Linux

# 2. تسجيل الدخول
stripe login

# 3. بدء الاستماع
stripe listen --forward-to localhost:5000/api/payments/webhook

# سيطبع:
# Ready! Your webhook signing secret is: whsec_...

# انسخ whsec_... إلى .env
STRIPE_WEBHOOK_SECRET=whsec_...
```

---

## الخطوة 7: إعداد البيانات الأولية | Seed Data

```bash
cd backend

# إضافة فئات وكتب تجريبية
npm run seed

# ستضيف:
# ✅ 5 فئات
# ✅ 20 كتاب
# ✅ 10 مؤلفين
# ✅ حساب مسؤول اختباري
```

### بيانات الاختبار:

```
Email: admin@example.com
Password: Admin123456
```

---

## استكشاف الأخطاء | Troubleshooting

### ❌ خطأ: MongoDB Connection Error

```bash
# تحقق من MongoDB
mongod --version

# أو ابدأ MongoDB
mongod

# أو استخدم MongoDB Atlas
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/ebook-library
```

### ❌ خطأ: Port Already in Use

```bash
# غير المنفذ في .env
PORT=5001

# أو قتل العملية
lsof -i :5000
kill -9 <PID>
```

### ❌ خطأ: Email Not Sending

```bash
# تحقق من:
1. SMTP_USER و SMTP_PASSWORD صحيحة
2. السماح بتطبيقات أقل أماناً في Gmail
3. تفعيل 2FA والحصول على App Password
```

### ❌ خطأ: Stripe Error

```bash
# استخدم مفاتيح الاختبار (Test Keys)
STRIPE_SECRET_KEY=sk_test_...

# تحقق من webhook secret
STRIPE_WEBHOOK_SECRET=whsec_...
```

---

## أوامر مفيدة | Useful Commands

```bash
# Backend
npm run dev          # بدء الخادم في وضع التطوير
npm test             # تشغيل الاختبارات
npm run seed         # إضافة بيانات تجريبية
npm run build        # بناء للإنتاج

# Frontend
npm start            # بدء التطبيق
npm build            # بناء للإنتاج
npm test             # تشغيل الاختبارات

# Docker
docker-compose up -d              # بدء
docker-compose down               # إيقاف
docker-compose logs -f            # عرض السجلات
docker-compose ps                 # حالة الخدمات
```

---

## التالي | What's Next?

1. 📖 اقرأ [API Documentation](./API_DOCUMENTATION.md)
2. 🗄️ تعرّف على [Database Schema](./DATABASE_SCHEMA.md)
3. 🚀 ابدأ التطوير!
4. 📱 اختبر على الهاتف
5. 🌐 نشّر على الإنترنت

---

**تم التحديث**: 16 يونيو 2026
