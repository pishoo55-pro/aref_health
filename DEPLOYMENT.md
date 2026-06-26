# 🚀 نشر منصة عارف على Vercel

دليل خطوة بخطوة لنشر منصة عارف على Vercel مع قاعدة بيانات PostgreSQL.

---

## 📋 المتطلبات قبل البدء

1. **حساب Vercel** — [vercel.com/signup](https://vercel.com/signup) (مجاني)
2. **حساب GitHub** — لرفع الكود (أو يمكن استخدام Vercel CLI مباشرة)
3. **قاعدة بيانات PostgreSQL سحابية** — يُنصح بأحد:
   - **Supabase** (مجاني، موصى به) → [supabase.com](https://supabase.com)
   - **Neon** (مجاني، Serverless Postgres) → [neon.tech](https://neon.tech)
   - **Railway** (مجاني للاستخدام الخفيف) → [railway.app](https://railway.app)

---

## 🗄️ الخطوة 1: إنشاء قاعدة بيانات PostgreSQL

### الخيار الموصى به: Supabase

1. سجّل في [supabase.com](https://supabase.com) باستخدام GitHub
2. اضغط **New Project**
3. اختر:
   - **Name**: `aref-db`
   - **Database Password**: اختر كلمة مرور قوية واحفظها
   - **Region**: `Singapore (Southeast Asia)` أو الأقرب لجمهورك
4. انتظر ~2 دقيقة حتى يجهز المشروع
5. اذهب إلى **Project Settings → Database → Connection string → URI**
6. انسخ الرابط، سيكون بالشكل:
   ```
   postgresql://postgres.xxxx:YOUR_PASSWORD@aws-0-region.pooler.supabase.com:5432/postgres
   ```
7. استبدل `[YOUR-PASSWORD]` بكلمة المرور التي اخترتها

---

## 📂 الخطوة 2: رفع المشروع إلى GitHub

### إذا لم يكن لديك مستودع بعد:

```bash
# داخل مجلد المشروع /home/z/my-project
git add .
git commit -m "جاهزية النشر على Vercel — Trust Center + Data Update Requests"

# أنشئ مستودع جديد على GitHub أولاً، ثم:
git remote add origin https://github.com/USERNAME/aref.git
git branch -M main
git push -u origin main
```

> **مهم**: تأكد أن ملف `.env` موجود في `.gitignore` (وهو كذلك بالفعل) حتى لا تُرفع بياناتك الحساسة.

---

## ⚡ الخطوة 3: استيراد المشروع إلى Vercel

1. اذهب إلى [vercel.com/new](https://vercel.com/new)
2. اختر مستودع `aref` من GitHub
3. **لا تضغط Deploy بعد!** اذهب إلى **Environment Variables** أولاً وأضف:

### متغيرات البيئة المطلوبة

| Name | Value | Environment |
|------|-------|-------------|
| `DATABASE_URL` | `postgresql://postgres.xxxx:PASSWORD@aws-0-region.pooler.supabase.com:5432/postgres` | Production + Preview |

### متغيرات اختيارية (لتجاوز الإعدادات الافتراضية)

| Name | Value | Environment |
|------|-------|-------------|
| `PRISMA_SCHEMA` | `prisma/schema.postgres.prisma` | Production + Preview (اختياري) |

4. **Build & Output Settings** (اتركها فارغة — `vercel.json` سيتكفّل بالباقي):
   - Build Command: (اتركه فارغ — سيستخدم `vercel.json`)
   - Output Directory: (اتركه فارغ)
5. اضغط **Deploy**

---

## 🔧 الخطوة 4: مراقبة البناء

سيقوم Vercel تلقائياً بـ:
1. تثبيت الـ dependencies (npm install)
2. تشغيل سكربت البناء `scripts/vercel-build.sh` الذي يقوم بـ:
   - اكتشاف PostgreSQL من `DATABASE_URL`
   - توليد الـ Prisma Client باستخدام `prisma/schema.postgres.prisma`
   - دفع الجداول إلى قاعدة البيانات (`prisma db push`)
   - بناء Next.js (`next build`)

### إذا فشل البناء، تحقق من:

- **`prisma generate` فشل**: تأكد أن `DATABASE_URL` صحيح ويبدأ بـ `postgresql://`
- **`prisma db push` فشل**: تحقق من اتصال قاعدة البيانات (الـ region، كلمة المرور)
- **`next build` فشل**: راجع الـ logs في Vercel dashboard

---

## 🌱 الخطوة 5: تهيئة البيانات الأولية (Seed)

بعد أول نشر ناجح، تحتاج إلى إضافة البيانات الأولية (الولايات، الأقسام، الباقات...). يمكنك ذلك عبر:

### الخيار 1: سكربت محلي (الأسرع)

```bash
# محلياً في /home/z/my-project، عدّل .env مؤقتاً لاستخدام DATABASE_URL الإنتاجي:
# DATABASE_URL=postgresql://postgres.xxxx:PASSWORD@aws-0-region.pooler.supabase.com:5432/postgres

npx prisma db push --schema=prisma/schema.postgres.prisma --accept-data-loss
npx tsx scripts/seed.ts  # أو: npx ts-node scripts/seed.ts
```

### الخيار 2: استيراد Excel عبر لوحة الإدارة

1. افتح `https://YOUR-PROJECT.vercel.app/admin`
2. اذهب إلى تبويب **المنشآت**
3. ارفع ملفات Excel التي لديك (شبكة الخدمات، الحزمة الإضافية)

---

## 🌐 الخطوة 6: ربط نطاق مخصص (اختياري)

1. في Vercel Dashboard → مشروعك → **Settings → Domains**
2. أضف نطاقك (مثل `aref.sd`)
3. اتبع التعليمات لتحديث DNS records عند مزوّد نطاقك
4. انتظر حتى يصبح الحالة `Valid Configuration ✓`

---

## 🔄 التحديثات اللاحقة

كلما دفعت كوداً جديداً إلى `main`، سيقوم Vercel تلقائياً بـ:
1. إعادة بناء المشروع
2. تشغيل `prisma generate`
3. تشغيل `prisma db push` (لتحديث الجداول إذا تغيّر الـ schema)
4. نشر النسخة الجديدة

### لإضافة جدول جديد أو تعديل قائم:

1. عدّل `prisma/schema.prisma` محلياً
2. شغّل `bash scripts/sync-postgres-schema.sh` لتوليد نسخة PostgreSQL
3. ارفع التغييرات إلى GitHub (`git push`)
4. Vercel سيتكفّل بالباقي

---

## 🆘 استكشاف الأخطاء

### خطأ: `PrismaClientInitializationError`
```
Can't reach database server at `aws-0-region.pooler.supabase.com:5432`
```
**الحل**: تأكد من صحة `DATABASE_URL` وقيمة الـ region وأن IP غير محظور.

### خطأ: `P1014: The underlying enum does not exist`
**الحل**: هذا يعني أن نسخة SQLite من الـ schema رُفعت بدلاً من PostgreSQL. أضف متغير البيئة:
```
PRISMA_SCHEMA=prisma/schema.postgres.prisma
```
أو تأكد أن `DATABASE_URL` يبدأ بـ `postgresql://`.

### خطأ: `Build timed out`
**الحل**: قد تكون المشكلة في كثرة الـ dependencies. في `vercel.json` جرّب زيادة `maxDuration` للدوال.

### خطأ: `429 Too Many Requests` على Supabase
**الحل**: في Supabase → Project Settings → Database → Connection Pooling، فعّل **PgBouncer** واستخدم connection string الخاصة بالـ pooler (المنفذ 6543 بدلاً من 5432).

---

## 📦 البنية التحتية بعد النشر

```
┌─────────────────────────────────────────┐
│  Vercel (Next.js 16 + Turbopack)        │
│  ├─ /app/* (SSR pages)                   │
│  ├─ /app/api/* (Serverless functions)    │
│  └─ static assets (CDN)                  │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│  Supabase PostgreSQL                    │
│  ├─ users, providers, categories...     │
│  ├─ data_update_requests (NEW)          │
│  └─ Connection pooler (PgBouncer)       │
└─────────────────────────────────────────┘
```

---

## ✅ Checklist نهائي قبل النشر

- [ ] لدي حساب Vercel
- [ ] أنشأت قاعدة بيانات PostgreSQL (Supabase/Neon/Railway)
- [ ] نسخت `DATABASE_URL` (postgresql://...)
- [ ] رفعت الكود إلى GitHub
- [ ] استوردت المشروع في Vercel
- [ ] أضفت `DATABASE_URL` في Environment Variables
- [ ] ضغطت Deploy وراقبت البناء
- [ ] فتحت الـ URL بعد النشر للتأكد أن الصفحة الرئيسية تعمل
- [ ] شغّلت سكربت seed لإضافة البيانات الأولية
- [ ] اختبرت إنشاء منشأة + طلب تحديث بيانات

🎉 مبروك! منصة عارف الآن مباشرة على الإنترنت.
