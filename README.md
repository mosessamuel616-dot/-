# 📚 المكتبة المصرية الإلكترونية | Al-Maktaba Al-Masriya

**منصة احترافية لبيع وشراء الكتب الإلكترونية بنظام الاشتراك**

![License](https://img.shields.io/badge/license-MIT-green)
![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Languages](https://img.shields.io/badge/languages-AR%20%7C%20EN-yellow)

---

## 🌟 نظرة عامة | Overview

منصة تجارية إلكترونية متقدمة متخصصة في بيع الكتب الإلكترونية بنظام الاشتراك، تجمع بين بساطة الاستخدام وقوة الميزات، مشابهة لـ:
- ✨ **Amazon Kindle**
- 📖 **Scribd**  
- 📱 **Apple Books**

---

## ✨ الميزات الرئيسية | Key Features

### 👥 المستخدمون | Users:
- ✅ تسجيل دخول آمن وإنشاء حساب
- ✅ نظام الاشتراكات المرنة (شهري/سنوي)
- ✅ مكتبتي الشخصية والمفضلة
- ✅ البحث المتقدم والفلترة
- ✅ التقييمات والمراجعات
- ✅ قائمة الرغبات
- ✅ تنزيل الكتب (PDF/EPUB)
- ✅ عارض كتب مدمج

### 📚 الكتب | Books:
- ✅ عرض تفصيلي للكتاب (غلاف، ملخص، مؤلف، تاريخ النشر)
- ✅ معاينة الكتاب (عدة صفحات)
- ✅ تصنيفات منظمة
- ✅ تقييمات من المستخدمين
- ✅ توصيات مخصصة
- ✅ أحدث الإضافات

### 💳 الدفع والاشتراك | Payment & Subscriptions:
- ✅ بوابة دفع آمنة (Stripe)
- ✅ محافظ إلكترونية
- ✅ خطط اشتراك مرنة
- ✅ إدارة الاشتراك (تجديد/إلغاء)
- ✅ فواتير وسجل المشتريات
- ✅ دعم العملات (USD/EGP)

### 🎖️ لوحة المدير | Admin Dashboard:
- ✅ إدارة الكتب والفئات
- ✅ إدارة المؤلفين والناشرين
- ✅ إدارة المستخدمين
- ✅ تقارير إحصائية وتحليلات
- ✅ إدارة الاشتراكات
- ✅ إدارة المدفوعات
- ✅ رسائل البريد الإلكتروني

### 🌐 دعم اللغات | Multilingual:
- 🇸🇦 العربية (RTL)
- 🇬🇧 English (LTR)

---

## 🛠️ التكنولوجيا المستخدمة | Tech Stack

### Frontend (واجهة المستخدم):
```
⚛️ React.js 18+
📘 TypeScript
🎨 Tailwind CSS
🌐 i18n (تعدد اللغات)
📊 React Query
🏪 Zustand (State Management)
🛣️ React Router v6
```

### Backend (الخادم):
```
🟢 Node.js + Express.js
🍃 MongoDB + Mongoose
🔐 JWT Authentication
💳 Stripe Integration
📧 Nodemailer
📁 Multer (File Upload)
☁️ Cloudinary (Image Storage)
```

### DevOps & Tools:
```
🐳 Docker & Docker Compose
🧪 Jest (Testing)
📝 ESLint & Prettier
📚 Postman (API Testing)
🎨 Figma (UI/UX)
```

---

## 📁 هيكل المشروع | Project Structure

```
Al-Maktaba-Al-Masriya/
│
├── 📂 frontend/                    # تطبيق React
│   ├── public/
│   ├── src/
│   │   ├── components/             # المكونات المرة استخدام
│   │   ├── pages/                  # الصفحات الرئيسية
│   │   ├── layouts/                # تخطيطات الصفحات
│   │   ├── store/                  # Zustand State
│   │   ├── hooks/                  # Custom Hooks
│   │   ├── api/                    # API Calls
│   │   ├── i18n/                   # ملفات اللغات
│   │   ├── styles/                 # CSS & Tailwind
│   │   ├── utils/                  # دوال مساعدة
│   │   ├── types/                  # TypeScript Types
│   │   └── App.tsx
│   ├── package.json
│   └── Dockerfile
│
├── 📂 backend/                     # خادم Node.js
│   ├── src/
│   │   ├── models/                 # MongoDB Schemas
│   │   ├── controllers/            # Business Logic
│   │   ├��─ routes/                 # API Routes
│   │   ├── middleware/             # Authentication & Validation
│   │   ├── services/               # Business Services
│   │   ├── utils/                  # Helper Functions
│   │   ├── validators/             # Input Validation
│   │   ├── config/                 # Configuration
│   │   └── index.js
│   ├── tests/                      # Unit Tests
│   ├── package.json
│   ├── Dockerfile
│   └── .env.example
│
├── 📂 docs/                        # التوثيق
│   ├── API_DOCUMENTATION.md
│   ├── SETUP_GUIDE.md
│   ├── DATABASE_SCHEMA.md
│   └── DEPLOYMENT.md
│
├── docker-compose.yml              # Docker Configuration
├── .gitignore
├── .env.example
└── README.md
```

---

## 🚀 البدء السريع | Quick Start

### المتطلبات | Requirements:
- **Node.js** 16+
- **npm** أو **yarn**
- **MongoDB** (محلي أو Atlas)
- **Git**
- **Docker** (اختياري)

### التثبيت مع Docker (الأسهل):

```bash
# استنساخ المستودع
git clone https://github.com/mosessamuel616-dot/Al-Maktaba-Al-Masriya.git
cd Al-Maktaba-Al-Masriya

# نسخ ملف المتغيرات
cp .env.example .env

# تشغيل المشروع
docker-compose up -d

# سيتم فتح التطبيق على:
# Frontend: http://localhost:3000
# Backend: http://localhost:5000
# MongoDB: http://localhost:27017
```

### التثبيت اليدوي:

```bash
# Backend Setup
cd backend
npm install
cp .env.example .env
# عدّل ملف .env بالمتغيرات الخاصة بك
npm run dev

# Frontend Setup (في نافذة جديدة)
cd frontend
npm install
npm start
```

---

## 📊 نموذج البيانات | Database Schema

### Collections:

1. **Users** - بيانات المستخدمين
2. **Books** - الكتب والمحتوى
3. **Authors** - المؤلفون
4. **Categories** - الفئات والتصنيفات
5. **Subscriptions** - الاشتراكات
6. **Payments** - عمليات الدفع
7. **Reviews** - التقييمات والمراجعات
8. **WishLists** - قوائم الرغبات
9. **Downloads** - سجل التنزيلات

---

## 🔐 الأمان | Security

- ✅ **JWT Authentication** - المصادقة الآمنة
- ✅ **Password Hashing** - تشفير كلمات المرور (bcrypt)
- ✅ **HTTPS Only** - اتصالات آمنة
- ✅ **CORS Protection** - حماي�� من الطلبات غير المصرح بها
- ✅ **Rate Limiting** - تحديد معدل الطلبات
- ✅ **Input Validation** - التحقق من صحة المدخلات
- ✅ **SQL Injection Prevention** - الحماية من الثغرات
- ✅ **Helmet.js** - رؤوس الأمان HTTP
- ✅ **Stripe Webhooks** - تحقق آمن من المدفوعات

---

## 📈 خطط التسعير | Pricing Plans

### للمستخدمين:
| الخطة | السعر | الفترة | الميزات |
|------|-------|--------|--------|
| **Basic** | $5 | شهري | 10 كتب/شهر |
| **Pro** | $10 | شهري | كتب غير محدودة |
| **Premium** | $50 | سنوي | كل المميزات + أولويات |

### للمؤلفين:
| العمولة | النسبة |
|--------|-------|
| المنصة | 30% |
| المؤلف | 70% |

---

## 🔗 API Endpoints

```
🔐 Authentication
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
POST   /api/auth/refresh

📚 Books
GET    /api/books
GET    /api/books/:id
GET    /api/books/search
GET    /api/books/category/:categoryId
GET    /api/books/author/:authorId

💳 Subscriptions
GET    /api/subscriptions/plans
POST   /api/subscriptions
GET    /api/subscriptions/user
PUT    /api/subscriptions/:id
DELETE /api/subscriptions/:id

💰 Payments
POST   /api/payments
GET    /api/payments/:id
POST   /api/payments/webhook

👤 Users
GET    /api/users/profile
PUT    /api/users/profile
GET    /api/users/library
GET    /api/users/wishlist

⭐ Reviews
POST   /api/reviews
GET    /api/reviews/book/:bookId
PUT    /api/reviews/:id
DELETE /api/reviews/:id
```

---

## 📧 البريد الإلكتروني | Email Notifications

- ✉️ تأكيد التسجيل
- ✉️ إعادة تعيين كلمة المرور
- ✉️ تنبيهات الاشتراك
- ✉️ تأكيد المشتريات
- ✉️ تجديد الاشتراك قريباً
- ✉️ توصيات الكتب

---

## 🧪 الاختبار | Testing

```bash
# اختبارات الوحدة
npm test

# مع التغطية
npm run test:coverage

# اختبارات التكامل
npm run test:integration
```

---

## 📚 التوثيق | Documentation

- [📖 API Documentation](./docs/API_DOCUMENTATION.md)
- [⚙️ Setup Guide](./docs/SETUP_GUIDE.md)
- [🗄️ Database Schema](./docs/DATABASE_SCHEMA.md)
- [🚀 Deployment Guide](./docs/DEPLOYMENT.md)

---

## 🤝 المساهمة | Contributing

نرحب بمساهماتك! يرجى اتباع الخطوات التالية:

1. Fork المستودع
2. أنشئ branch جديد (`git checkout -b feature/AmazingFeature`)
3. Commit تغييراتك (`git commit -m 'Add some AmazingFeature'`)
4. Push إلى branch (`git push origin feature/AmazingFeature`)
5. افتح Pull Request

---

## 📝 الترخيص | License

هذا المشروع مرخص تحت **MIT License** - انظر ملف [LICENSE](LICENSE) للتفاصيل.

---

## 👨‍💻 المطور | Developer

**موسى صموئيل**  
📧 **البريد الإلكتروني**: mosessamuel616@example.com  
📱 **WhatsApp**: +20 1024346938  
🐙 **GitHub**: [@mosessamuel616-dot](https://github.com/mosessamuel616-dot)

---

## 🔗 الروابط المفيدة | Useful Links

- [MongoDB Documentation](https://docs.mongodb.com/)
- [Express.js Guide](https://expressjs.com/)
- [React Documentation](https://react.dev/)
- [Stripe API Docs](https://stripe.com/docs)
- [Tailwind CSS](https://tailwindcss.com/)

---

## 📊 الحالة | Status

- ✅ التخطيط والتصميم
- ✅ إعداد البنية الأساسية
- 🔄 تطوير الميزات الأساسية
- ⏳ الاختبار والتحسينات
- ⏳ النشر والتطوير المستمر

---

**آخر تحديث**: 16 يونيو 2026

---

<div align="center">

### 🌟 إذا أعجبك المشروع، لا تنسى إضافة نجمة! ⭐

</div>