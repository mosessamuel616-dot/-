# 🗄️ نموذج البيانات | Database Schema

## Collections Overview

### 1. Users Collection
```javascript
{
  _id: ObjectId,
  firstName: String,
  lastName: String,
  email: String (unique),
  password: String (hashed),
  profileImage: String,
  phone: String,
  country: String,
  subscriptionStatus: String (free|active|expired|cancelled),
  subscriptionPlan: String (monthly|yearly),
  subscriptionStartDate: Date,
  subscriptionEndDate: Date,
  language: String (ar|en),
  theme: String (light|dark),
  purchasedBooks: [ObjectId],
  wishlistBooks: [ObjectId],
  isVerified: Boolean,
  isActive: Boolean,
  isAdmin: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

### 2. Books Collection
```javascript
{
  _id: ObjectId,
  titleAr: String,
  titleEn: String,
  descriptionAr: String,
  descriptionEn: String,
  author: ObjectId (ref: Author),
  category: ObjectId (ref: Category),
  isbn: String (unique),
  publishedDate: Date,
  pages: Number,
  language: String (Arabic|English|Bilingual),
  price: Number,
  currency: String,
  discountPercentage: Number,
  coverImage: String,
  pdfFile: String,
  epubFile: String,
  rating: Number (0-5),
  totalReviews: Number,
  downloads: Number,
  isPublished: Boolean,
  isAvailable: Boolean,
  stock: Number,
  slug: String (unique),
  keywords: [String],
  createdAt: Date,
  updatedAt: Date
}
```

### 3. Authors Collection
```javascript
{
  _id: ObjectId,
  nameAr: String,
  nameEn: String,
  bio: String,
  profileImage: String,
  email: String,
  phone: String,
  country: String,
  website: String,
  socialLinks: {
    facebook: String,
    twitter: String,
    instagram: String
  },
  bookCount: Number,
  isVerified: Boolean,
  isActive: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

### 4. Categories Collection
```javascript
{
  _id: ObjectId,
  nameAr: String,
  nameEn: String,
  descriptionAr: String,
  descriptionEn: String,
  icon: String,
  slug: String (unique),
  color: String,
  bookCount: Number,
  isActive: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

### 5. Subscriptions Collection
```javascript
{
  _id: ObjectId,
  user: ObjectId (ref: User),
  plan: String (monthly|yearly),
  price: Number,
  currency: String,
  startDate: Date,
  endDate: Date,
  status: String (active|expired|cancelled|pending),
  autoRenew: Boolean,
  paymentId: ObjectId (ref: Payment),
  stripeSubscriptionId: String,
  maxDownloads: Number,
  booksIncluded: Number,
  cancelledAt: Date,
  cancellationReason: String,
  createdAt: Date,
  updatedAt: Date
}
```

### 6. Payments Collection
```javascript
{
  _id: ObjectId,
  user: ObjectId (ref: User),
  type: String (book|subscription),
  amount: Number,
  currency: String,
  status: String (pending|completed|failed|refunded),
  paymentMethod: String (stripe|wallet),
  transactionId: String,
  stripePaymentIntentId: String,
  invoice: String,
  description: String,
  relatedBookId: ObjectId,
  relatedSubscriptionId: ObjectId,
  refundAmount: Number,
  refundReason: String,
  metadata: Object,
  createdAt: Date,
  updatedAt: Date
}
```

### 7. Reviews Collection
```javascript
{
  _id: ObjectId,
  book: ObjectId (ref: Book),
  user: ObjectId (ref: User),
  rating: Number (1-5),
  title: String,
  comment: String,
  helpful: Number,
  unhelpful: Number,
  isVerifiedPurchase: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

### 8. WishLists Collection
```javascript
{
  _id: ObjectId,
  user: ObjectId (ref: User),
  books: [ObjectId],
  name: String,
  isPublic: Boolean,
  description: String,
  createdAt: Date,
  updatedAt: Date
}
```

### 9. Downloads Collection
```javascript
{
  _id: ObjectId,
  user: ObjectId (ref: User),
  book: ObjectId (ref: Book),
  downloadDate: Date,
  fileFormat: String (pdf|epub),
  ipAddress: String,
  userAgent: String
}
```

---

## Relationships

```
User
  ├── Many Books (purchases)
  ├── Many Subscriptions
  ├── Many Payments
  ├── Many Reviews
  └── Many Downloads

Book
  ├── One Author
  ├── One Category
  └── Many Reviews

Author
  └── Many Books

Category
  └── Many Books

Subscription
  ├── One User
  └── One Payment

Payment
  ├── One User
  ├── Optional Book
  └── Optional Subscription

Review
  ├── One Book
  └── One User

WishList
  ├── One User
  └── Many Books

Download
  ├── One User
  └── One Book
```

---

## Indexes for Performance

```javascript
// Users
db.users.createIndex({ email: 1 }, { unique: true });
db.users.createIndex({ subscriptionStatus: 1 });
db.users.createIndex({ createdAt: -1 });

// Books
db.books.createIndex({ titleAr: "text", titleEn: "text", descriptionAr: "text", descriptionEn: "text" });
db.books.createIndex({ author: 1 });
db.books.createIndex({ category: 1 });
db.books.createIndex({ isPublished: 1 });
db.books.createIndex({ slug: 1 }, { unique: true });

// Authors
db.authors.createIndex({ email: 1 }, { sparse: true });

// Subscriptions
db.subscriptions.createIndex({ user: 1 });
db.subscriptions.createIndex({ status: 1 });
db.subscriptions.createIndex({ endDate: 1 });

// Payments
db.payments.createIndex({ user: 1 });
db.payments.createIndex({ status: 1 });
db.payments.createIndex({ createdAt: -1 });

// Reviews
db.reviews.createIndex({ book: 1 });
db.reviews.createIndex({ user: 1 });

// Downloads
db.downloads.createIndex({ user: 1, book: 1 });
```

---

## Data Size Estimates

| Collection | Estimated Documents | Size |
|---|---|---|
| Users | 100,000 | ~50 MB |
| Books | 10,000 | ~100 MB |
| Authors | 2,000 | ~5 MB |
| Categories | 50 | ~100 KB |
| Subscriptions | 50,000 | ~30 MB |
| Payments | 100,000 | ~50 MB |
| Reviews | 200,000 | ~100 MB |
| WishLists | 50,000 | ~50 MB |
| Downloads | 500,000 | ~150 MB |
| **TOTAL** | | **~535 MB** |

---

**آخر تحديث**: 16 يونيو 2026
