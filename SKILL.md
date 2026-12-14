---
name: service-ia-and-request-flow-architect
description: |
  يبني ويُنظّم منظومة خدمات الموقع كاملة: من Service Information Architecture (هيكلة وتصنيف الخدمات)
  إلى Card-Based Service Navigation (كروت الخدمات) وصولاً إلى Service Request Wizard
  (الـ Wizard الذي يبدأ بالضغط على "Anfrage stellen" في كل كرت).
  
  كل قرار تصميمي مبني على أبحاث موثوقة: Cialdini (FITD)، Zeigarnik Effect، Miller's Chunking،
  Baymard Institute، Nielsen Norman Group، Formstack/HubSpot form conversion data.
  
  يُحافظ على Brand Tokens (--vs-*) بشكل صارم عند كل تعديل.

  استخدم هذه الماهرة عند أي طلب لـ:
  - بناء كرت خدمة (Leistungskarte / service card)
  - بناء Anfrage-Wizard أو multi-step form
  - تنظيم صفحة الخدمات وهيكلتها (Service IA)
  - تعديل أي component موجود مع الحفاظ على الهوية البصرية
  - "كليك سستم"، "Guided Service Selection"، "service flow"
---

# Service IA & Request Flow Architect

يبني المنظومة كاملة: تصنيف الخدمات ← كروت العرض ← Wizard الطلب.
كل شيء مبني على علم موثق، كل شيء يحافظ على هوية العميل.

---

## المنظومة الكاملة (3 طبقات)

```
طبقة 1: SERVICE TAXONOMY
  تصنيف الخدمات: Privat vs. Gewerbe
  أي خدمة تحت أي قسم؟
        ↓
طبقة 2: CARD-BASED SERVICE NAVIGATION
  كل خدمة = كرت كامل
  (Header + Hook + Was bekommen Sie + Ablauf + FAQ + CTA)
        ↓
طبقة 3: SERVICE REQUEST WIZARD
  ينطلق بالضغط على "Anfrage stellen"
  4 خطوات → Confirmation → WhatsApp
```

---

## الخطوات (نفّذها بالترتيب)

### الخطوة 1 — تحديد الطلب

| السؤال | الجواب من السياق |
|--------|------------------|
| الطبقة المطلوبة | 1 أو 2 أو 3 أو المنظومة كاملة؟ |
| الخدمة المحددة | Wallbox / PV / Privat / Gewerbe / Notdienst |
| الجمهور | Privatkunde أو Gewerbekunde |
| المخرج المطلوب | محتوى + HTML، أو HTML فقط، أو تعديل موجود |

**للتعديلات على شيء موجود:** اقرأ `references/brand-preservation.md` أولاً قبل أي سطر CSS.

---

### الخطوة 2 — قراءة الملفات المناسبة

| المهمة | اقرأ هذا الملف |
|--------|----------------|
| بناء/تعديل كرت خدمة | `click-system-cards/SKILL.md` + card-anatomy.md |
| بناء Wizard | `references/wizard-architecture.md` |
| حفظ هوية البراند | `references/brand-preservation.md` |
| الاستشهاد بالأرقام العلمية | `references/science-foundations.md` |
| تفاصيل خدمات Example Elektro | `click-system-cards/references/example-services-brief.md` |

---

### الخطوة 3 — البحث (عند الحاجة)

ابحث عن المنافسين عند بناء محتوى جديد:
```
web_search: "[اسم الخدمة] Elektriker Ruhrgebiet Anfrage Wizard 2024 2025"
web_search: "[اسم الخدمة] service request form Handwerk best practice"
```

---

### الخطوة 4 — البناء

**لكروت الخدمات:** اتبع خطوات `click-system-cards/SKILL.md`
**للـ Wizard:** اتبع `references/wizard-architecture.md`

**قاعدة CSS إلزامية:**
```css
/* دائماً استخدم Variables — لا ألوان مباشرة */
background: var(--vs-accent);    /* ✅ */
background: #F5A623;             /* ❌ */
```

**قاعدة Wizard إلزامية:**
- Progress Bar في كل خطوة
- الخطوة 1 = مكتملة تلقائياً (الخدمة اختُيرت من الكرت)
- الخطوة الأخيرة فقط = بيانات التواصل
- Confirmation screen + WhatsApp redirect

---

### الخطوة 5 — مراجعة الجودة

**كرت الخدمة:**
- [ ] العنوان يفهمه شخص لا يعرف الكهرباء
- [ ] CSS يستخدم `--vs-*` variables فقط
- [ ] CTA مزدوج (inline + final)
- [ ] WhatsApp button بـ prefilled text
- [ ] FAQ يجيب على الاعتراضات الحقيقية
- [ ] Mobile-first: أزرار ≥44px

**الـ Wizard:**
- [ ] الخطوة 1 مكتملة تلقائياً (Foot-in-the-Door)
- [ ] Progress Bar يظهر في كل خطوة (Zeigarnik)
- [ ] لا أكثر من 5 عناصر في كل خطوة (Miller)
- [ ] بيانات التواصل في الخطوة الأخيرة فقط
- [ ] لا أكثر من 8 حقول إجمالاً (Baymard)
- [ ] Choice buttons وليس dropdowns
- [ ] Confirmation screen + WhatsApp redirect
- [ ] CSS كامل من brand-preservation.md

---

## سياق المشروع (عبّيه قبل الشغل)

```
الشركة:        [اسم الشركة] ([domain.de])
المنطقة:       [المدينة + الرمز البريدي + نصف القطر]
Netzbetreiber: [مشغّل الشبكة بالمنطقة]
القطاعان:      Privatkunde + Gewerbekunde (منفصلان)
الخدمات:       [مثلاً: PV-Anlage، Wallbox، Elektroinstallation، Notdienst]
CTA:           WhatsApp أولاً، ثم Kontaktformular
النبرة:        Sie-Form، مباشر، بدون تهريج تسويقي
```

إذا هالمعلومات مو موجودة بالمحادثة أو بذاكرة المشروع، اسأل المستخدم عنها مرة وحدة.

---

## مراجع السكل الكاملة

| الملف | متى تقرأه |
|-------|-----------|
| `references/science-foundations.md` | الأساس العلمي — قبل أي توصية أو رقم |
| `references/brand-preservation.md` | قبل أي تعديل CSS أو تصميم |
| `references/wizard-architecture.md` | عند بناء أي Wizard أو multi-step form |
| `click-system-cards/SKILL.md` | عند بناء كرت خدمة |
| `click-system-cards/references/card-anatomy.md` | هيكل كل قسم مع أمثلة |
| `click-system-cards/references/html-output-guide.md` | HTML + CSS + JSON spec |
| `click-system-cards/references/example-services-brief.md` | تفاصيل كل خدمة تقنياً |
