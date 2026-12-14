# Brand Preservation Guide — قواعد الهوية البصرية

**قاعدة ذهبية:** أي تعديل على الموقع أو الكروت أو الـ Wizard يجب أن يمر عبر هذا الملف أولاً.
لا تغيّر لوناً أو خطاً أو مسافة بدون الرجوع لهذه المتغيرات.

---

## CSS Variables — المتغيرات الثابتة

```css
:root {
  /* ============================================
     BRAND TOKENS — لا تغيّر هذه مباشرة
     غيّرها هنا فقط إذا أعطاك المستخدم تحديثاً رسمياً
     ============================================ */

  /* الألوان الرئيسية */
  --vs-primary:        #1A1A2E;   /* كحلي داكن — للعناوين والـ headers */
  --vs-primary-light:  #2A2A4E;   /* كحلي فاتح — للـ hover states */
  --vs-accent:         #F5A623;   /* ذهبي/برتقالي — الـ CTA وعناصر التمييز */
  --vs-accent-hover:   #D4901E;   /* hover للـ accent */
  --vs-accent-light:   #FDF3E0;   /* خلفية فاتحة للـ accent zones */

  /* الخلفيات */
  --vs-bg:             #FFFFFF;
  --vs-bg-alt:         #F8F9FA;   /* خلفية أقسام متبادلة */
  --vs-bg-card:        #FFFFFF;

  /* النصوص */
  --vs-text:           #1A1A2E;   /* نص رئيسي — نفس Primary لتناسق */
  --vs-text-secondary: #555566;   /* نص ثانوي */
  --vs-text-muted:     #888899;   /* microcopy وmelabels */

  /* الحالات */
  --vs-success:        #2D9E5F;   /* checkmarks وconfirmation */
  --vs-success-light:  #E8F5EE;
  --vs-warning:        #F5A623;   /* نفس الـ accent — تحذيرات خفيفة */
  --vs-error:          #D94040;   /* أخطاء الـ validation */

  /* الحدود */
  --vs-border:         #E5E7EB;
  --vs-border-strong:  #D1D5DB;
  --vs-border-accent:  #F5A623;   /* للـ highlighted cards */

  /* الظلال */
  --vs-shadow-sm:      0 1px 3px rgba(0,0,0,0.06);
  --vs-shadow-card:    0 2px 16px rgba(0,0,0,0.08);
  --vs-shadow-hover:   0 4px 24px rgba(0,0,0,0.12);

  /* الأشكال */
  --vs-radius-sm:      6px;
  --vs-radius-md:      10px;
  --vs-radius-lg:      16px;
  --vs-radius-pill:    100px;

  /* الخطوط */
  --vs-font:           'Inter', 'Helvetica Neue', -apple-system, sans-serif;
  --vs-font-size-xs:   0.75rem;   /* 12px */
  --vs-font-size-sm:   0.875rem;  /* 14px */
  --vs-font-size-base: 1rem;      /* 16px */
  --vs-font-size-md:   1.125rem;  /* 18px */
  --vs-font-size-lg:   1.5rem;    /* 24px */
  --vs-font-size-xl:   2rem;      /* 32px */

  /* المسافات */
  --vs-space-xs:       0.5rem;    /* 8px */
  --vs-space-sm:       0.75rem;   /* 12px */
  --vs-space-md:       1rem;      /* 16px */
  --vs-space-lg:       1.5rem;    /* 24px */
  --vs-space-xl:       2rem;      /* 32px */
  --vs-space-2xl:      3rem;      /* 48px */

  /* الـ z-index layers */
  --vs-z-base:         1;
  --vs-z-overlay:      100;
  --vs-z-modal:        200;
  --vs-z-toast:        300;
}
```

---

## ألوان الخدمات — كل خدمة لها header مميز

```css
/* استخدم هذه للـ Card headers فقط — ليس للـ body */
--vs-color-wallbox:   #1A1A2E;   /* كحلي — الهوية الرئيسية */
--vs-color-pv:        #1C3A1C;   /* أخضر داكن — الطاقة الشمسية */
--vs-color-privat:    #1C1C3A;   /* كحلي مزرق — المنزل */
--vs-color-gewerbe:   #2A1A1A;   /* بني داكن — التجاري */
--vs-color-notdienst: #3A1A1A;   /* أحمر داكن — الطوارئ */
```

---

## الأزرار — أنواع وقواعد

```css
/* PRIMARY — WhatsApp CTA، أهم فعل في الكرت */
.vs-btn-primary {
  background: #25D366;         /* WhatsApp Green */
  color: #fff;
  font-weight: 500;
  padding: 0.8rem 2rem;
  border-radius: var(--vs-radius-md);
  min-height: 44px;            /* Apple/Google minimum */
  min-width: 220px;
}
.vs-btn-primary:hover { opacity: 0.88; }

/* SECONDARY — Inline CTA، فعل أقل أهمية */
.vs-btn-secondary {
  background: var(--vs-accent);
  color: #fff;
  font-weight: 500;
  padding: 0.65rem 1.5rem;
  border-radius: var(--vs-radius-md);
  min-height: 44px;
}

/* GHOST — الأزرار الثانوية مثل "zurück" في الـ Wizard */
.vs-btn-ghost {
  background: transparent;
  color: var(--vs-text-secondary);
  border: 1px solid var(--vs-border);
  padding: 0.65rem 1.25rem;
  border-radius: var(--vs-radius-md);
  min-height: 44px;
}

/* WIZARD CHOICE — اختيار خطوة (Wallbox / PV / etc.) */
.vs-btn-choice {
  background: var(--vs-bg-alt);
  border: 1.5px solid var(--vs-border);
  border-radius: var(--vs-radius-md);
  padding: 1rem;
  min-height: 60px;
  text-align: left;
  cursor: pointer;
  transition: border-color 0.15s, background 0.15s;
}
.vs-btn-choice:hover,
.vs-btn-choice.selected {
  border-color: var(--vs-accent);
  background: var(--vs-accent-light);
}
```

---

## قواعد التعديل — ما يجوز وما لا يجوز

### ✅ يجوز التعديل عليه:
- **المحتوى النصي** — عناوين، أوصاف، FAQ، خطوات
- **عدد البنود** في القوائم
- **ترتيب أقسام** الكرت حسب الخدمة
- **أيقونة الخدمة** (emoji أو SVG)
- **لون header الخدمة** من جدول "ألوان الخدمات" أعلاه
- **نص الـ CTA** ونص الـ microcopy

### ❌ لا يجوز تغييره بدون موافقة المستخدم:
- **--vs-accent** (#F5A623) — هذا لون العلامة التجارية
- **--vs-primary** (#1A1A2E) — اللون الرئيسي
- **الخط** (Inter) — ثابت
- **شكل الأزرار** — radius، height، padding الأساسية
- **بنية HTML** الأساسية للكرت
- **شريط التقدم** في الـ Wizard — لا تحذفه

### ⚠️ تحتاج تنبيه قبل التعديل:
- أي تغيير في **حجم الخط الأساسي**
- أي تغيير في **المسافات الكبيرة** (--vs-space-xl وأكبر)
- إضافة لون جديد خارج الـ palette

---

## قاعدة التوارث (Inheritance Rule)

كل component جديد يُبنى على هذه الـ tokens. لا تكتب `#F5A623` مباشرة في الـ CSS — اكتب `var(--vs-accent)`.
السبب: عندما يقرر المستخدم تغيير لون الـ accent مستقبلاً، يغيّره في مكان واحد فقط وكل الموقع يتحدث.

```css
/* ❌ خطأ */
.my-button { background: #F5A623; }

/* ✅ صحيح */
.my-button { background: var(--vs-accent); }
```

---

## Wizard Color States

```css
/* حالات خطوات الـ Wizard */
.vs-step-indicator {
  /* خطوة مكتملة */
  &.completed {
    background: var(--vs-success);
    color: #fff;
  }
  /* الخطوة الحالية */
  &.active {
    background: var(--vs-accent);
    color: #fff;
    box-shadow: 0 0 0 3px var(--vs-accent-light);
  }
  /* خطوة قادمة */
  &.pending {
    background: var(--vs-bg-alt);
    color: var(--vs-text-muted);
    border: 1.5px solid var(--vs-border);
  }
}

/* Progress bar */
.vs-progress-track {
  background: var(--vs-border);
  height: 4px;
  border-radius: var(--vs-radius-pill);
}
.vs-progress-fill {
  background: var(--vs-accent);
  height: 100%;
  border-radius: var(--vs-radius-pill);
  transition: width 0.3s ease;
}
```
