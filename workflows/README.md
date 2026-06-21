# GP MAX — Courses Sales Funnel (n8n)

ماكينة بيع الكورسات: من lead جاي من إعلان → تحويل تلقائي عبر بوت WhatsApp → دفع → تسليم الكورس أوتوماتيك.
الهدف: نقفل الفجوة بين الدخل الحالي (~50K/شهر) والهدف (~350K/شهر) عن طريق أتمتة الاكتساب والتحويل.

## الملفات
- `courses-funnel.json` — workflow جاهز للـ import في n8n.
- `whatsapp-sales-agent.md` — البرومبت الكامل والـ flow لبوت "نور".

## التركيب على سيرفر n8n (OCI)
1. لما الـ VM المجاني يتعمل (شوف `.github/workflows/oci-arm-retry.yml`)، نصّب n8n عبر Docker:
   ```bash
   docker run -d --restart unless-stopped --name n8n \
     -p 5678:5678 -v ~/.n8n:/home/node/.n8n n8nio/n8n
   ```
   (يفضّل خلفه reverse proxy + HTTPS — Caddy/Nginx — عشان الـ webhooks.)
2. في n8n: **Workflows → Import from File → `courses-funnel.json`**.

## الـ Credentials المطلوبة
| الخدمة | الاستخدام | الـ node |
|---|---|---|
| Groq API | موديل بوت المبيعات | Groq Chat Model |
| WhatsApp Cloud API (أو مزوّد) | إرسال الرسائل | Send WhatsApp / Welcome |
| Google Sheets (أو Postgres) | تسجيل الـ leads (CRM) | Log Lead |
| Paymob / Fawry / Stripe | لينك الدفع + webhook الدفع | Payment Paid |
| LMS / منصة الكورسات | تفعيل الوصول بعد الدفع | Grant Course Access |

## الـ Placeholders اللي تستبدلها
- `REPLACE_SHEET_ID` — ID شيت الـ Leads.
- `REPLACE_WHATSAPP_SEND_URL` — endpoint إرسال WhatsApp بتاعك.
- `REPLACE_LMS_GRANT_ACCESS_URL` — endpoint تفعيل الكورس.

## التدفّق
**Flow 1 — الاكتساب:** `POST /webhook/lead-in` (من الـ landing/إعلان) → Normalize → Log Lead → نور تبعت أول رسالة WhatsApp.
**Flow 2 — التسليم:** `POST /webhook/payment-paid` (من مزوّد الدفع) → لو `status=paid` → تفعيل الكورس + رسالة ترحيب/onboarding.

## الخطوات الجاية (بعد التشغيل)
1. ربط الـ landing page بالـ `lead-in` webhook.
2. إضافة الـ tools للـ AI Agent (`send_payment_link`, `book_call`, `escalate_to_human`) — موصوفة في `whatsapp-sales-agent.md`.
3. توصيل الأرقام بالـ Dashboard P&L الموحّد (المحرك التالي في الخطة).
4. متابعة Conversion % و AOV — ودفع العملاء ناحية DWY (هامش أعلى) لرفع متوسط البيع.

> ملاحظة: الـ workflow هيكل جاهز للتعديل — مش مفترض يشتغل من غير ما تحطّ الـ credentials والـ endpoints الحقيقية.
