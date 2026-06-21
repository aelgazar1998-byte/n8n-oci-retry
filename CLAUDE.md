# CLAUDE.md — Business Operating Memory (GP MAX)

> الملف ده هو **الذاكرة الدائمة** لأي سيشن Claude بيشتغل على البزنس ده.
> أي agent / automation / سيشن جديد لازم يقراه الأول ويكمّل التنفيذ من غير ما يشرح صاحب البزنس من الأول.
> آخر تحديث: 2026-06-21

---

## 0) الهدف الأعلى (North Star)

**الوصول لـ 1,000,000 جنيه مصري / شهر (≈ $20K) دخل عبر محفظة من 3–4 محركات.**

مفيش منتج واحد هيوصّل للرقم — المحركات مع بعض هي اللي توصّل.

---

## 1) مين صاحب البزنس + الأصول الحقيقية

**Ahmed ElGazzar** (aelgazar1998@gmail.com)

| الأصل | الوصف |
|---|---|
| **GP MAX** | Agency: media buying + automation + أكاديمية كورسات (GP MAX Academy) |
| **Gahezny Center** | E-commerce — مفارش/كوفرات، COD مصر، على Shopify |
| **خبرة تقنية** | n8n + Claude + automation عميق |
| **بوت "Nour"** | WhatsApp bot (Groq API) — قابل للتطوير لبوت مبيعات |
| **محتوى جاهز** | كورس n8n Automation + كورس AI Agency Building (AAA) — الـ pitch كامل |
| **مكتبة** | 50+ Framework · 62 SOP · 23 Automation · 12 AI Agent (كلها في Notion) |
| **بنية تحتية** | الريبو ده = GitHub Action بيخطف سيرفر OCI Ampere A1 مجاني (4 OCPU/24GB) لاستضافة n8n بـ $0/شهر |

**العقل الخارجي (External brain):** Notion (متصل عبر MCP) + Obsidian (local، مش متاح من البيئة السحابية — محتاج يترفع كملفات أو يتوصّل integration).

---

## 2) نموذج الوصول لـ 1M جنيه/شهر

| المحرك | الموديل | الهدف الشهري | الدور |
|---|---|---|---|
| **1. الكورسات (Academy)** | n8n + AAA — DIY/DWY/Templates/Community | **~350K** | **الأولوية الأولى** — أسرع كاش، أعلى هامش |
| **2. DFY Retainers (Agency)** | ~25 عميل × ~12K أتمتة/AI شهري | **~300K** | دخل متكرر = العمود الفقري |
| **3. E-commerce (Gahezny)** | scale لـ ~800K–1M مبيعات × 25–30% صافي | **~250K** | أكبر سقف، أتقل عمليات/كابيتال |
| **4. Community + Templates** | 199/شهر + Packs (499) | **~100K** | متكرر، شبه أوتوماتيك |
| | | **= ~1M EGP/شهر** | |

**Master Formula:** `Revenue = Traffic × Conversion × AOV × Frequency`
**Jay Abraham:** زوّد العملاء × قيمة الصفقة × تكرار الشراء.

---

## 3) الأولوية الحالية (Focus)

**المحرك 1 — الكورسات (GP MAX Academy).** السبب: الـ pitch جاهز، أعلى هامش، أسرع تحويل لكاش.

### أسعار الكورسات (مرجع)
- **n8n Automation:** DIY 2,499 · DWY 8,999 · DFY retainer 5,000–15,000/شهر · Templates 499 · Community 199/شهر
- **AI Agency Building (AAA):** DIY 2,999 · DWY 10,999 · DFY retainer · Templates 399 · Community 199/شهر

### الحالة الحالية للكورسات (2026-06-21)
- **الدخل الحالي ≈ 50,000 جنيه/شهر** (PMF مثبت — الناس بتدفع فعلاً).
- **الهدف ≈ 350,000 جنيه/شهر** = ×7. الـ bottleneck = البيع والتسليم **يدوي وبيسرّب**، مش المحتوى.
- **اللي بيقفل الفجوة:** أتمتة الاكتساب + التحويل (funnel + بوت بيع) عشان تقدر تزوّد الإعلانات بأمان.

### مثال يوصّل ~350K/شهر من الكورسات
80 × DIY (~200K) + 18 × DWY (~162K) + Templates/Community — بـ ads ~3–9K/شهر وfunnel كويس.

### الماكينة المبنية (في `workflows/`)
- `courses-funnel.json` — n8n workflow: lead → CRM → WhatsApp closer → لينك دفع → on-paid → تسليم + onboarding تلقائي.
- `whatsapp-sales-agent.md` — برومبت + flow بوت "Nour" بالعربي (يقفل الكورسات/الـ DFY).
- `workflows/README.md` — تعليمات التركيب على سيرفر n8n (OCI) + الـ credentials المطلوبة.

---

## 4) اللي Claude يقدر يبنيه (Deliverables)

1. **Funnel أتمتة كامل للكورسات** (n8n): إعلان → landing → دفع → onboarding → تسليم تلقائي.
2. **بوت مبيعات WhatsApp** (تطوير "Nour"): يقفل leads الكورسات والـ DFY بالعربي + يبعت لينك الدفع.
3. **Templates Pack للبيع**: تحويل الـ 23 automation لمنتج جاهز (دخل شبه سلبي).
4. **Sales pages + سكربتات إعلانات** للكورسين.
5. **Dashboard P&L موحّد** يجمع أرقام الـ 3 محركات ويتابع الطريق لـ 1M.

---

## 5) البنية التحتية (هذا الريبو)

- `.github/workflows/oci-arm-retry.yml`: بيلف كل 6 ساعات (+ self-trigger) بيحاول يعمل launch لـ `VM.Standard.A1.Flex` (4 OCPU / 24GB) في فرانكفورت ADs الثلاثة. بيعمل re-trigger طول ما مفيش capacity. الهدف: سيرفر مجاني دائم لاستضافة n8n.
- لما الـ VM يتعمل بنجاح: الـ workflow بيطبع instance ID + SSH command.
- الخطوة الجاية بعد الـ VM: install n8n (Docker) + ربطه بالـ funnels أعلاه.

---

## 6) مبادئ التشغيل لأي سيشن جاي

1. **ركّز** — اختار محرك واحد وعصره؛ متبعترش على الـ 10 مشاريع.
2. **نفّذ بدل ما تشرح** — استخدم الميموري دي بدل ما تطلب من أحمد يعيد الكلام.
3. **حدّث الملف ده** بعد أي قرار أو إنجاز مهم (الحالة، الأسعار، الأرقام).
4. **Ready, Fire, Aim** — MVP في أسبوع، بيع الأول، حسّن بعدين.
5. **تابع الأرقام** — CAC, LTV, ROAS, Margin, MRR.

---

## 7) سجل الحالة (Status Log)

- **2026-06-21:** أنشئت الذاكرة الدائمة دي من تحليل Notion workspace. تأكّد إن Obsidian مش متاح من البيئة السحابية. الأولوية الحالية = محرك الكورسات. الخطوات الجاية المقترحة: بناء funnel الكورسات + بوت مبيعات WhatsApp.
