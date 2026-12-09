<div dir="rtl">

# 🏥 المنظومة الطبية الذكية — Smart Healthcare System

**نظام متكامل لإدارة العيادات والمجمعات الطبية** — متعدد المستأجرين، عربي بالكامل (RTL)، مدعوم بالذكاء الاصطناعي، يعمل على السحابة وبدون اتصال.

[![Production](https://img.shields.io/badge/النظام-مباشر-success)](https://smart-healthcare-system-orpin.vercel.app)
[![API](https://img.shields.io/badge/API-/api/v1-blue)](https://smart-healthcare-api-dlr5.onrender.com/api/v1)

## 🔗 رابط الدخول

> ### [https://smart-healthcare-system-orpin.vercel.app](https://smart-healthcare-system-orpin.vercel.app)

تتوفر حسابات تجريبية جاهزة (مدير، أطباء بتخصصات، استقبال، تمريض، صيدلي، مختبر، أشعة، محاسب) — تُشارك داخلياً مع فريق التقييم.

---

## 📋 نظرة عامة

منظومة سحابية متكاملة تغطي **دورة حياة المريض الكاملة** من الحجز حتى الصرف والتحصيل، مع محاسبة مالية متعددة العملات، موارد بشرية ورواتب، وذكاء اصطناعي مدمج في التوثيق السريري وخدمة العملاء — كل ذلك بعزل كامل للبيانات بين المنشآت (Multi-tenant RLS).

```
حجز موعد → تسجيل حضور (طابور) → زيارة طبيب (SOAP صوتي)
  → طلب مختبر/أشعة → نتائج → وصفة مفحوصة آلياً
  → صرف صيدلية → فاتورة → دفع → قيد محاسبي — كل ذلك في تدفق واحد مترابط
```

---

## 🧩 تقسيمات النظام الرئيسية

### 1️⃣ الاستقبال والمرضى
- **ملف مريض 360°**: بيانات، حساسية، أمراض مزمنة، أدوية حالية، تأمين، سجل زيارات/تحاليل/أشعة/وصفات/فواتير كامل في صفحة واحدة
- حماية الحذف الذكية — يمنع حذف أي مريض له عمليات مرتبطة مع عرض تفصيلها
- كشف تكرار الهاتف برسالة واضحة تدل على الملف الموجود
- **بوابة المريض**: رابط آمن مؤقت يطلع المريض على مواعيده ونتائجه ووصفاته


<p align="center"><img src="image%20readme/patient-record.png" alt="ملف المريض 360" width="820"/></p>

<p align="center"><img src="image%20readme/menu-reception.png" alt="قائمة الاستقبال" width="820"/></p>

### 2️⃣ المواعيد والطابور
- حجز مع **منع التداخل** للطبيب والمريض + فرض أوقات الدوام + مدد قابلة للضبط
- تأكيد واتساب تلقائي عند الحجز
- **شاشة طابور** عامة: أرقام أدوار حسب الوصول الفعلي، «الدور الحالي»، أسماء كاملة
- زر «إنهاء الدور» للطبيب يقدّم المريض التالي آلياً
- حالات كاملة: مجدول ← حضر ← قيد الكشف ← مكتمل / ملغي / لم يحضر

### 3️⃣ العيادة والزيارات
- مركز عمل الطبيب: SOAP، علامات حيوية، تشخيصات ICD-10، أعراض، خطط علاج
- طلبات مختبر وأشعة من داخل الزيارة — والنتائج ترجع إليها
- سجلات **append-only**: الموقَّع لا يُعدَّل، التصحيح نسخة جديدة موثقة
- إجراءات طبية، علاج طبيعي بخطط وجلسات، تقييمات سريرية بقوالب


<p align="center"><img src="image%20readme/menu-clinic.png" alt="قائمة العيادة" width="820"/></p>

### 4️⃣ سلامة الوصفات الدوائية 🛡️
محرك فحص حتمي (لا يعتمد على AI) مبني على قاعدة معرفة دوائية:
- **107 مرجعاً دوائياً** مصنفاً + **37 تداخلاً** بدرجات (طفيف/متوسط/خطير/ممنوع) + **25 تنبيهاً للأمراض المزمنة** + **12 قاعدة عمر/جنس**
- يفحص: الحساسية، التداخلات داخل الوصفة ومع أدوية المريض الحالية، العمر، الجنس (تحذيرات الحمل)، الأمراض المزمنة، تكرار العلاج
- تنبيه فوري ملوّن أثناء اختيار الدواء — **زر الحفظ يتعطل** عند الخطير/الممنوع
- التجاوز يستلزم **تبريراً مكتوباً + إقراراً بتحمّل المسؤولية** موثقاً بتوقيع الطبيب في سجل تدقيق دائم
- الصيدلية لا تصرف أبداً فوق الكمية الموصوفة

### 5️⃣ المختبر والأشعة
- كتالوج هرمي: أقسام ← فئات ← تحاليل (مرجعيات، وحدات، عينات) وأنماط أشعة (CT/MRI/X-ray/Ultrasound...)
- دورة عمل كاملة: طلب ← سحب عينة ← إدخال نتيجة ← اعتماد ← **الطلب مقفل حتى الدفع أو الإعفاء الموثق**
- حساسيات مضادات حيوية، تقارير أشعة، مخزون مختبر واستهلاك مواد


<p align="center"><img src="image%20readme/lab-management.png" alt="إدارة المختبر" width="820"/></p>

<p align="center"><img src="image%20readme/radiology-management.png" alt="إدارة الأشعة والتصوير" width="820"/></p>

<p align="center"><img src="image%20readme/menu-lab-radiology.png" alt="قائمة المختبر والأشعة" width="820"/></p>

### 6️⃣ الصيدلية والمخزون
- دليل أدوية، دفعات بتواريخ صلاحية، صرف FEFO، حركات مخزون موثقة
- أوامر شراء واستلام من موردين، حدود إعادة طلب، سجل مواد خاضعة للرقابة


<p align="center"><img src="image%20readme/pharmacy-dispensing.png" alt="صرف الوصفات" width="820"/></p>

<p align="center"><img src="image%20readme/menu-pharmacy.png" alt="قائمة الصيدلية والمخزون" width="820"/></p>

### 7️⃣ المالية والمحاسبة
- فواتير **بأرقام محسوبة خادمياً** (لا يُوثق حساب العميل أبداً) + ضريبة قيمة مضافة + خصومات
- 11 طريقة دفع: نقد، بطاقة، Moyasar، Tap، Jaib، تأمين... مع Webhooks متحققة من المزود
- **دفتر أستاذ كامل**: دليل حسابات تلقائي، قيود يومية متوازنة إلزامياً، ترحيل آلي (فاتورة/دفع/استرداد/مصروف/راتب)، عكس قيود
- تعدد عملات وأسعار صرف، مراكز تكلفة، سندات قبض/صرف، كشوف حساب
- جاهزية **ZATCA** (الفوترة الإلكترونية السعودية) مع QR/UBL للمنشآت السعودية
- تجميع فواتير، إعفاءات موثقة بتدقيق


<p align="center"><img src="image%20readme/invoicing.png" alt="إدارة الفواتير" width="820"/></p>

<p align="center"><img src="image%20readme/menu-billing.png" alt="قائمة الفواتير والتأمين" width="820"/></p>

<p align="center"><img src="image%20readme/menu-accounting.png" alt="قائمة النظام المحاسبي" width="820"/></p>

<p align="center"><img src="image%20readme/insurance-company.png" alt="إضافة شركة تأمين" width="820"/></p>

### 8️⃣ الموارد البشرية والرواتب
- موظفون بأنواع وظيفية ودرجات، حضور وانصراف بسماحيات تأخير وورديات
- إجازات بأنواع وموافقات، سلف وخصومات وإضافي
- مسيّرات رواتب آلية تحتسب الحضور والخصومات ← اعتماد ← **قيد محاسبي تلقائي**
- بوابة الموظف: كشف راتب وحضوره وطلبات إجازة برابط آمن
- تنبيهات انتهاء التراخيص والوثائق


<p align="center"><img src="image%20readme/hr-staff.png" alt="إدارة الكادر والموظفين" width="820"/></p>

<p align="center"><img src="image%20readme/license-expiry-alerts.png" alt="تنبيهات انتهاء التراخيص" width="820"/></p>

<p align="center"><img src="image%20readme/menu-hr.png" alt="قائمة الموارد البشرية" width="820"/></p>

### 9️⃣ الأمن والتدقيق
- صلاحيات دقيقة (27+) بأدوار افتراضية + منح/حرمان فردي — **الحرمان يكسب دائماً**
- قفل حساب بعد محاولات فاشلة + حظر IP تلقائي/يدوي + إدارة جلسات
- سجل تدقيق شامل: كل تعديل حساس بتفاضيل قبل/بعد، سجل طلبات خام، سجل وصول للسجلات الطبية (HIPAA/PDPL)
- نسخ احتياطي SQL كامل بترتيب مرجعي + استعادة مع نسخة أمان إلزامية


<p align="center"><img src="image%20readme/menu-system-admin.png" alt="قائمة إدارة النظام" width="820"/></p>

<p align="center"><img src="image%20readme/menu-reports.png" alt="قائمة التقارير" width="820"/></p>

---

## 🤖 دعم الذكاء الاصطناعي

### نظام ربط النماذج المرن (BYOK — مفاتيحك الخاصة)
من صفحة **«نماذج الذكاء الاصطناعي»** تربط كل وظيفة بالمزود والنموذج والمفتاح الذي تختاره — لكل منشأة على حدة:

| الوظيفة الذكية | الاستخدام |
|---|---|
| ⚡ توليد SOAP — سريع | التوثيق السريري العادي |
| 🧠 توليد SOAP — دقيق | الحالات المعقدة |
| 🎙️ تحويل الصوت لنص | تسجيل الطبيب الصوتي (Whisper) |
| 💬 وكيل حجز واتساب | الرد على المرضى بلهجتهم وحجز المواعيد |
| 🛡️ سلامة الوصفات | تحليل معزز يُضاف للفحص الحتمي |

**المزودون المدعومون**: OpenAI · Groq · Anthropic · OpenRouter · DeepSeek · أي خدمة متوافقة مع OpenAI (حتى نماذج محلية) — مع زر اختبار اتصال حي، وإخفاء المفاتيح بعد الحفظ.


<p align="center"><img src="image%20readme/ai-model-binding.png" alt="إدارة ربط نماذج الذكاء الاصطناعي" width="820"/></p>

### ضوابط الخصوصية الصارمة
- **إزالة معرفات الهوية إجبارياً**: لا يعبر الحدود نحو أي مزود خارجي سوى العمر والجنس والقوائم السريرية — لا أسماء ولا تواريخ ميلاد ولا هواتف
- النصوص الطبية تمر بمحرك `deidentify` قبل أي نداء خارجي
- الوظيفة غير المربوطة ترجع تلقائياً لمفاتيح الخادم — لا كسر أبداً

### وكيل واتساب الذكي
يفهم لهجة المريض العربية، يقترح مواعيد متاحة فعلياً من جداول الأطباء، يحجز ويؤكد — مربوط بقاعدة البيانات الحية.

---

## 🏗️ المعمارية التقنية

| المكوّن | التقنية | الاستضافة |
|---|---|---|
| `apps/api` | NestJS 10 + PostgreSQL (RLS) + JWT/Argon2id | Render |
| `apps/web` | Next.js 15 + Tailwind + TypeScript — RTL عربي متجاوب بالكامل | Vercel |
| `apps/ai` | FastAPI — Scribe / Whisper / WhatsApp agent / deidentify | Render |
| `packages/db` | PostgreSQL 16 — 36+ migration، RLS إجباري على كل جدول | Supabase |

### مبادئ صارمة
- **عزل المستأجرين**: `FORCE ROW LEVEL SECURITY` — لا استعلام خارج `withTenant()` إطلاقاً
- السجلات الطبية append-only · الحسابات تُحسب خادمياً · كل عملية مالية موثقة بتدقيق
- دعم **المزامنة دون اتصال** (offline-first) بعقد حافة وسجل عمليات
<p align="center"><img src="image%20readme/sync-management.png" alt="إدارة المزامنة" width="820"/></p>

- واجهة متجاوبة بالكامل — مُتحقق منها بالقياس الفعلي على شاشات 360px و390px

### التشغيل محلياً
```bash
npm install
cd packages/db && npm run db:dev    # PostgreSQL dev على :5433
cp .env.example .env
cd apps/api && npm run build && node dist/main.js     # :3001
cd apps/web && npm run dev                             # :3000
cd apps/ai && uvicorn main:app --reload --port 8000    # :8000
```

---

</div>

---

# 🏥 Smart Healthcare System

**A complete clinic & medical-complex management platform** — multi-tenant, fully Arabic/RTL, AI-powered, cloud-native with offline support.

## 🔗 Live System

> ### [https://smart-healthcare-system-orpin.vercel.app](https://smart-healthcare-system-orpin.vercel.app)

Demo accounts are available (manager, specialty doctors, reception, nursing, pharmacy, lab, radiology, accounting) — shared internally with the evaluation team.

## Overview

A cloud platform covering the **complete patient lifecycle** — booking, queue, encounter, labs, imaging, e-prescriptions with automated safety checking, dispensing, invoicing, payment, and double-entry accounting — plus HR/payroll and embedded AI, with strict per-tenant data isolation (PostgreSQL RLS).

```
Book → Check-in (queue) → Doctor encounter (voice SOAP)
  → Lab/imaging orders → results → AI-checked prescription
  → Pharmacy dispensing → invoice → payment → journal entry
```

## Key Capabilities

**Reception & Patients** — 360° patient files (allergies, chronic conditions, meds, insurance, full history), deletion protection for linked records, duplicate-phone detection, secure patient-portal links.

**Appointments & Queue** — overlap prevention for doctor & patient, working-hours enforcement, WhatsApp confirmations, public queue display with real arrival ordering, one-click "end turn" advancing the next patient.

**Clinical** — doctor workstation (SOAP, vitals, ICD-10, symptoms, care plans), in-encounter lab/imaging ordering with results flowing back, append-only signed records, procedures, physiotherapy plans & sessions.

**Medication Safety Engine** 🛡️ — deterministic class-level checking (107 drug references, 37 interactions, 25 chronic-condition cautions, 12 age/gender rules) against allergies, interactions, age, gender/pregnancy, chronic disease and duplicate therapy. Real-time colored alerts while prescribing; major/contraindicated findings **hard-block saving** until the physician writes a documented justification accepting full responsibility — permanently audit-logged. Pharmacy can never dispense beyond prescribed quantities.

**Laboratory & Radiology** — hierarchical catalogs (departments→categories→tests with reference ranges), specimen collection workflow, result entry/approval, antibiotic sensitivities, imaging modalities & reports — orders locked until payment or audited waiver.

**Pharmacy & Inventory** — drug catalog, expiry-tracked batches with FEFO dispensing, purchase orders & receiving, reorder levels, controlled-substance logging.

**Finance & Accounting** — server-computed invoices (VAT, discounts), 11 payment methods with provider-verified webhooks, full general ledger (auto-posted balanced journal entries, reversals), multi-currency, cost centers, receipt/payment vouchers, ZATCA e-invoicing readiness (QR/UBL).

**HR & Payroll** — employee types & grades, attendance with shifts & late tolerance, leave workflows, advances & deductions, automated payroll runs posting straight to the ledger, employee self-service portal, license-expiry alerts.

**Security & Audit** — 27+ granular permissions with role defaults and per-user grant/deny (deny always wins), account lockout + automatic IP blocking, session management, complete audit trail with before/after diffs, medical-record access logging (HIPAA/PDPL accountability), full SQL backups with mandatory safety snapshot before restore.

## 🤖 AI Support

**Flexible per-tenant model binding (BYOK)** — every AI function binds independently to any provider: OpenAI, Groq, Anthropic, OpenRouter, DeepSeek, or any OpenAI-compatible endpoint (including self-hosted), with live connection testing:

| AI Function | Purpose |
|---|---|
| Fast SOAP generation | Routine clinical documentation |
| Strong SOAP generation | Complex cases |
| Speech-to-text | Physician dictation (Whisper) |
| WhatsApp booking agent | Conversational scheduling in Arabic dialects |
| Drug-safety analysis | Deep analysis augmenting the deterministic engine |

**Privacy by design**: patient identity never crosses the boundary — only age, gender and clinical lists reach external providers; all medical text passes through a de-identification layer first. Unbound functions fall back to server keys with zero breakage.

**WhatsApp AI agent**: understands Arabic dialects, proposes real available slots from live doctor schedules, books and confirms appointments autonomously.

## Architecture

| Component | Tech | Hosting |
|---|---|---|
| `apps/api` | NestJS 10 + PostgreSQL (RLS) + JWT/Argon2id | Render |
| `apps/web` | Next.js 15 + Tailwind + TypeScript, fully responsive RTL | Vercel |
| `apps/ai` | FastAPI — Scribe / Whisper / WhatsApp / deidentify | Render |
| `packages/db` | PostgreSQL 16, 36+ migrations, enforced RLS | Supabase |

**Hard rules**: forced row-level security on every tenant table · append-only medical records · server-side money math · every financial action audit-logged · offline-first sync with edge nodes.

---

<div dir="rtl">

## الترخيص

ملكية خاصة — جميع الحقوق محفوظة © المنظومة الطبية الذكية 2026

</div>

*Proprietary — All rights reserved © Smart Healthcare System 2026*
