# Science Foundations — الأساس العلمي الكامل

هذا الملف هو المرجع العلمي لكل قرار تصميمي في السكل.
كل قاعدة مربوطة بمصدرها. لا تستخدم رقماً لا يوجد هنا.

---

## TIER 1 — علم مثبت بأبحاث محكّمة

### 1. George Miller — Chunking Principle (1956)
**المصدر:** "The Magical Number Seven, Plus or Minus Two" — Psychological Review, 1956
**الحقيقة:** الذاكرة العاملة (working memory) تستطيع معالجة 5-9 وحدات معلومات في آن واحد.
**التطبيق في الـ Wizard:**
عرض كل شيء مرة واحدة (فورم طويل) = تجاوز حد الذاكرة = تعب ذهني = هجران.
تقسيم الفورم إلى خطوات (chunks) = كل خطوة ≤ 5 عناصر = لا تعب = إكمال.
**القاعدة:** كل خطوة في الـ Wizard لا تحتوي على أكثر من 5 عناصر قابلة للتفاعل.

---

### 2. Bluma Zeigarnik — Zeigarnik Effect (1927)
**المصدر:** رسالة الدكتوراه، جامعة برلين، 1927. موثق في Nielsen Norman Group (Video, 2024)
**الحقيقة:** الدماغ يتذكر المهام غير المكتملة أكثر من المكتملة بمرتين تقريباً.
المهمة غير المكتملة تخلق "توتراً معرفياً" يدفع الإنسان لإنهائها.
**التطبيق في الـ Wizard:**
- Progress Bar يُظهر "أنت في الخطوة 2 من 4" → الدماغ يريد الوصول لـ 4/4
- بمجرد أن يبدأ المستخدم الخطوة الأولى، أصبح التوقف أصعب من المتابعة
**الأرقام:** Duolingo: +18% daily active users بتطبيق Zeigarnik عبر شريط التقدم. LinkedIn: +27% profile completion بنفس الأسلوب.
**القاعدة:** Progress Bar إلزامي في كل Wizard. لا اختياري.

---

### 3. Freedman & Fraser / Cialdini — Foot-in-the-Door + Commitment & Consistency (1966 / 1984)
**المصادر:**
- Freedman & Fraser (1966): Stanford experiment — ربات المنازل، اللافتة الصغيرة → اللافتة الكبيرة
- Cialdini (1984): "Influence: The Psychology of Persuasion" — Commitment & Consistency Principle
- Cialdini (1975): تجربة الطلاب — 95% حضروا لأنهم قالوا "نعم" أولاً

**الحقيقة:**
من يقول "نعم" لطلب صغير → يجد صعوبة نفسية في قول "لا" للطلب الكبير التالي.
الالتزام الأول (حتى اختيار زر واحد) يبني اتساقاً داخلياً لدى الإنسان يدفعه للمتابعة.

**التطبيق في الـ Wizard:**
- السؤال الأول = سؤال سهل جداً (اختر نوع الخدمة بزر) ← لا كتابة، لا تفكير
- السؤال الأول لا يُعطي Kontaktdaten — يعطي معلومة تقنية بسيطة
- بمجرد النقر على الخطوة الأولى، المستخدم "التزم" نفسياً

**القاعدة:** الخطوة الأولى في الـ Wizard = أسهل خطوة. دائماً. لا اسم، لا إيميل، لا هاتف في الخطوة الأولى.

---

### 4. John Sweller — Cognitive Load Theory (1988)
**المصدر:** "Cognitive Load During Problem Solving" — Cognition and Instruction, 1988
**الحقيقة:** ثلاثة أنواع من الحمل الذهني:
- **Intrinsic Load:** تعقيد الموضوع نفسه (لا يمكن تغييره)
- **Extraneous Load:** تعقيد ناتج عن التصميم السيئ ← هذا ما نقلله
- **Germane Load:** الحمل المفيد (الفهم والمعالجة)
**التطبيق:** فورم بـ 15 سؤال في صفحة = Extraneous Load عالي = هجران. Wizard بـ 4-5 خطوات = Extraneous Load منخفض.
**القاعدة:** أزل كل سؤال لا تحتاجه فعلاً.

---

## TIER 2 — أرقام من أبحاث صناعية موثوقة (ليست محكّمة لكن من مصادر معتمدة)

### 5. Multi-Step vs Single-Step Forms — Conversion Data
**المصادر:** HubSpot (2024), Formstack + Venture Harbour (2023-2024), Zuko Analytics

| المقياس | Single-Step Form | Multi-Step Form | المصدر |
|---------|-----------------|-----------------|--------|
| معدل التحويل المتوسط | 4.53% | 13.85% | Formstack + Venture Harbour 2024 |
| الفرق النسبي | baseline | +206% | Numinam / Formstack 2024 |
| استخدام المسوقين | 60% يستخدمونه | 40% فقط | HubSpot 2024 |
| الفارق الذي يذكره HubSpot | baseline | 86% أعلى | HubSpot 2024 |

**ملاحظة هامة:** هذه أرقام متوسطات. تختلف حسب الصناعة والجمهور. للـ Handwerk في ألمانيا لا يوجد دراسة محددة — الأرقام أعلاه من e-commerce وlead gen عام.

---

### 6. Form Fields & Abandonment — Baymard Institute (2024)
**المصدر:** Baymard Institute — "Checkout UX Benchmark" 2024
**الأرقام:**
- المتوسط الحالي لحقول فورم الـ checkout: 11.3 حقل
- ما يحتاجه الفورم فعلاً: 8 حقول فقط (الـ 3 الزائدة = friction بلا سبب)
- 18% من المستخدمين الأمريكيين تركوا طلباً بسبب فورم طويل/معقد
- 34% يتركون الفورم بعد البدء (Zuko Analytics)
- الفورم بـ 3 حقول: معدل تحويل حتى 25% (Reform/Arounda 2025)

**القاعدة للـ Wizard:**
- لا تطلب أكثر من 3-4 حقول في كل خطوة
- الفورم بالكامل: لا يزيد عن 8 حقول إجمالية
- الحقول الاختيارية توضع في آخر خطوة فقط

---

### 7. Nielsen Norman Group — F-Pattern Eye Tracking
**المصدر:** Nielsen Norman Group — Eye Tracking Studies (متعددة، موثقة على nngroup.com)
**الحقيقة:** العين تقرأ بنمط F:
- السطر الأول من اليسار لليمين (كامل)
- السطر الثاني من اليسار لليمين (أقصر)
- ثم تنزل للأسفل بصرياً بدون قراءة أفقية
**التطبيق على الكروت والـ Wizard:**
- العنوان الرئيسي + السطر الأول = أهم نص في الكرت
- القوائم تُقرأ أكثر من الفقرات
- الزر يجب أن يكون في مسار نزول العين (يسار أو وسط، ليس يمين فقط)

---

### 8. Analysis Paralysis — Iyengar & Lepper (2000)
**المصدر:** "When Choice is Demotivating" — Journal of Personality and Social Psychology, 2000
**الحقيقة:** تجربة مربى الفراولة — 24 نوع = 3% شراء / 6 أنواع = 30% شراء.
كلما زادت الخيارات المعروضة في لحظة واحدة، قل احتمال اتخاذ القرار.
**التطبيق:**
- كل خطوة في الـ Wizard = خيار واحد فقط للقرار
- لا تعرض كل الخدمات مرة واحدة — اعرضها ككروت منفصلة
- CTA واحد فقط لكل كرت

---

### 9. Zeigarnik + Endowed Progress Effect — Progress Bar
**المصادر:**
- Zeigarnik Effect: nngroup.com/videos/zeigarnik-effect + userpilot.com/blog/progress-bar-psychology
- Endowed Progress Effect: Nunes & Drèze (2006) — Journal of Consumer Research
**الحقيقة المركبة:**
- Zeigarnik: المهمة البادئة تخلق توتراً يريد الإنسان إنهاءه
- Endowed Progress: إعطاء المستخدم "تقدماً وهمياً" (خطوة 1 محددة مسبقاً) يزيد احتمال الإكمال
**التطبيق:** اجعل الخطوة الأولى في الـ Wizard "اختيار الخدمة" — المستخدم اختارها من الكرت أصلاً، إذن هو عملياً أكمل الخطوة 1 قبل ما يفتح الـ Wizard. اعرضها كـ "✓ Schritt 1 abgeschlossen".

---

### 10. Apple / Google — Minimum Touch Target (44×44px / 48×48dp)
**المصادر:**
- Apple Human Interface Guidelines: minimum 44×44 points
- Google Material Design: minimum 48×48 dp
**القاعدة:** كل زر وكل خيار قابل للنقر في الـ Wizard لا يقل عن 44px height على الموبايل.

---

## جدول المصطلحات — للمستخدم والـ Skill

| الاسم العامي (العربي) | الاسم الاحترافي | متى تستخدمه |
|----------------------|-----------------|-------------|
| كليك سستم | Guided Service Selection Flow | النظام كامل من اختيار الخدمة حتى الطلب |
| تنظيم الخدمات | Service Information Architecture | هيكلة الموقع والخدمات |
| أقسام الخدمات | Service Taxonomy | تصنيف الخدمات تحت أقسام |
| كروت الخدمات | Card-Based Service Navigation | عرض الخدمات ككروت |
| مسار الأسئلة | Service Request Wizard | الـ Wizard بعد اختيار الخدمة |
| فورم الطلب | Multi-Step Service Request Form | فورم خطوة بخطوة |
| اختيار الخدمة | Guided Service Selection | مساعدة الزبون يختار الخدمة |
| صفحة خدمة | Service Landing Page | صفحة تفصيلية لخدمة مهمة |
| اختبار ترتيب الخدمات | Card Sorting / Tree Testing | بحث UX لتأكيد التصنيف |

---

## ملاحظة على استخدام الأرقام

عند كتابة أي محتوى أو توصية، استخدم هذه الأرقام **بأمانة**:
- "multi-step forms convert up to 3x higher" — صحيح (Formstack/Venture Harbour)
- "86% higher according to HubSpot data" — صحيح مع ذكر المصدر
- "users complete forms 34% more often with microcopy" — صحيح (Baymard)
- لا تقل "مثبت علمياً بنسبة 100%" — لا يوجد مثل هذا الكلام في العلم
- للـ Handwerk الألماني تحديداً: الأرقام مؤشر، ليست ضمان — اذكر ذلك إذا سُئلت
