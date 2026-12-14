# Wizard Architecture — بنية الـ Service Request Wizard

**المبدأ:** يبدأ الـ Wizard بمجرد الضغط على "Anfrage stellen" في أي Service Card.
**الهدف:** تحويل الاهتمام إلى طلب مؤهل (qualified lead) بأقل احتكاك ممكن.

---

## الهيكل العام

```
[Service Card]
      ↓
 [Anfrage stellen] ← نقطة الدخول
      ↓
[Wizard — Step 1] → أسهل خطوة (Foot-in-the-Door)
[Wizard — Step 2] → تفاصيل تقنية
[Wizard — Step 3] → تفاصيل الموقع/الوقت
[Wizard — Step 4] → بيانات التواصل ← هنا فقط
      ↓
[Confirmation + WhatsApp Redirect]
```

---

## قواعد الـ Wizard المبنية على العلم

### القاعدة A — الخطوة الأولى = أسهل خطوة
**المصدر:** Foot-in-the-Door (Freedman & Fraser 1966) + Cialdini 1984
الخطوة الأولى لا تطلب اسماً أو هاتفاً.
تطلب فقط اختياراً بزر — "ما نوع عقارك؟" مثلاً.
بمجرد النقر، المستخدم التزم نفسياً بالمتابعة.

### القاعدة B — Progress Bar إلزامي
**المصدر:** Zeigarnik Effect (1927) + Endowed Progress Effect (Nunes & Drèze 2006)
يُظهر دائماً: "Schritt X von Y"
الـ Step 1 تُعرض كـ "✓ abgeschlossen" (الخدمة اختُيرت من الكرت = الخطوة 1 مكتملة).
هذا يعطي المستخدم "تقدماً مجانياً" يزيد احتمال الإكمال.

### القاعدة C — لا أكثر من 4 خطوات إجمالاً
**المصدر:** Miller's Chunking Principle (1956)
4 خطوات = 4 chunks = في حدود الذاكرة العاملة.
5+ خطوات = يبدأ الشعور بالإرهاق.

### القاعدة D — لا أكثر من 5 عناصر في كل خطوة
**المصدر:** Miller 7±2
كل خطوة: 3-5 عناصر قابلة للتفاعل أو الاختيار. ليس أكثر.

### القاعدة E — اختيارات بأزرار، ليس dropdowns
**المصدر:** Baymard Institute + Zuko Analytics
Dropdowns تزيد friction وتسبب خطأ. أزرار Choice (radio-style) أسرع وأوضح.

### القاعدة F — بيانات التواصل في الخطوة الأخيرة فقط
**المصدر:** Foot-in-the-Door + CRO best practices
اطلب الاسم والهاتف فقط بعد أن يكون المستخدم استثمر وقته في 3 خطوات.
في هذه المرحلة، احتمال الإكمال أعلى بكثير.

### القاعدة G — لا أكثر من 8 حقول إجمالاً في كل الـ Wizard
**المصدر:** Baymard Institute 2024 — متوسط ما يحتاجه فعلاً = 8 حقول
كل حقل زائد = احتمال هجران يرتفع.

---

## بنية كل خطوة حسب الخدمة

### Wallbox Installation Wizard

```
[✓] Schritt 1 — Ihre Dienstleistung (مكتملة تلقائياً)
    Wallbox Installation — Ruhrgebiet

[→] Schritt 2 — Ihre Situation
    Frage: Wo soll die Wallbox installiert werden?
    □ Garage (geschlossen)
    □ Carport (überdacht)
    □ Außenstellplatz
    □ Tiefgarage / Gemeinschaftsanlage

[→] Schritt 3 — Technische Details
    Frage 1: Sind Sie Eigentümer der Immobilie?
    ○ Ja, ich bin Eigentümer
    ○ Nein, ich bin Mieter (Vermietererlaubnis vorhanden)
    ○ Nein, ich bin Mieter (noch keine Erlaubnis)

    Frage 2: Haben Sie bereits eine PV-Anlage?
    ○ Ja → [zeige: "Überschussladen möglich" Label]
    ○ Nein
    ○ Ich plane eine

[→] Schritt 4 — Ihre Kontaktdaten
    Name: [Textfeld]
    Telefon / WhatsApp: [Telefonnummer]
    Wunschtermin (optional): [Datumsauswahl]
    Nachricht (optional): [Textarea klein]

[→] Bestätigung
    "✓ Vielen Dank, [Name]!
     Wir melden uns innerhalb von 24 Stunden.
     [WhatsApp öffnen → vorausgefüllte Nachricht]"
```

---

### PV-Anlage Wizard

```
[✓] Schritt 1 — Photovoltaik-Anlage (مكتملة)

[→] Schritt 2 — Ihr Gebäude
    Frage: Um welche Art von Gebäude handelt es sich?
    □ Einfamilienhaus
    □ Mehrfamilienhaus / Doppelhaus
    □ Gewerbeobjekt / Betrieb
    □ Sonstiges

[→] Schritt 3 — Ihre Situation
    Frage 1: Haben Sie bereits eine Idee zur Anlagengröße?
    ○ Nein, ich brauche Beratung
    ○ Bis 10 kWp (Einfamilienhaus)
    ○ 10–30 kWp (Größeres Haus / Gewerbe)
    ○ Über 30 kWp (Großanlage)

    Frage 2: Interessiert Sie ein Batteriespeicher?
    ○ Ja, auf jeden Fall
    ○ Ich bin offen, brauche Beratung
    ○ Nein, nur PV

[→] Schritt 4 — Ihre Kontaktdaten
    Name: [Textfeld]
    Telefon / WhatsApp: [Telefonnummer]
    Adresse / PLZ: [Textfeld — für Ertragsprognose]
    Nachricht (optional): [Textarea klein]

[→] Bestätigung + WhatsApp
```

---

### Elektroinstallation Privat Wizard

```
[✓] Schritt 1 — Elektroinstallation Privat (مكتملة)

[→] Schritt 2 — Was brauchen Sie?
    (Multi-Select möglich)
    ☑ Zählerschrank erneuern
    ☑ Neue Steckdosen / Schalter
    ☑ Neue Stromkreise legen
    ☑ Beleuchtung installieren
    ☑ Geräte anschließen (Küche, Waschmaschine)
    ☑ Vorbereitung für Wallbox / PV
    ☑ Ich bin nicht sicher – bitte beraten

[→] Schritt 3 — Ihre Situation
    Frage 1: Wohnsituation?
    ○ Eigentümer
    ○ Mieter mit Vermietererlaubnis
    ○ Mieter, noch keine Erlaubnis

    Frage 2: Wann soll es stattfinden?
    ○ So schnell wie möglich
    ○ In den nächsten 2–4 Wochen
    ○ Noch keine feste Planung

[→] Schritt 4 — Ihre Kontaktdaten
    Name + Telefon + PLZ (für Terminplanung)

[→] Bestätigung
```

---

## HTML Structure des Wizards

```html
<div class="vs-wizard" id="vs-anfrage-wizard"
     data-service="[service-id]"
     aria-label="Anfrage stellen">

  <!-- PROGRESS BAR -->
  <div class="vs-wizard-header">
    <div class="vs-wizard-steps" role="list">
      <div class="vs-step-indicator completed" role="listitem">
        <span class="vs-step-icon">✓</span>
        <span class="vs-step-label">Leistung</span>
      </div>
      <div class="vs-step-connector"></div>
      <div class="vs-step-indicator active" role="listitem">
        <span class="vs-step-num">2</span>
        <span class="vs-step-label">Situation</span>
      </div>
      <div class="vs-step-connector"></div>
      <div class="vs-step-indicator pending" role="listitem">
        <span class="vs-step-num">3</span>
        <span class="vs-step-label">Details</span>
      </div>
      <div class="vs-step-connector"></div>
      <div class="vs-step-indicator pending" role="listitem">
        <span class="vs-step-num">4</span>
        <span class="vs-step-label">Kontakt</span>
      </div>
    </div>
    <div class="vs-progress-track">
      <div class="vs-progress-fill" style="width: 25%"></div>
    </div>
  </div>

  <!-- STEP CONTENT (يتغير بـ JavaScript) -->
  <div class="vs-wizard-body">
    <h3 class="vs-wizard-question">[Frage]</h3>

    <!-- Choice Buttons (Step 2-3) -->
    <div class="vs-choice-grid">
      <button class="vs-btn-choice" data-value="[value]">
        <span class="vs-choice-icon">[icon]</span>
        <span class="vs-choice-label">[Label]</span>
      </button>
      <!-- ... -->
    </div>

    <!-- OR: Contact Form (Step 4) -->
    <div class="vs-contact-fields" style="display:none">
      <input type="text" class="vs-input" placeholder="Ihr Name" autocomplete="name">
      <input type="tel" class="vs-input" placeholder="Telefon / WhatsApp" autocomplete="tel">
      <input type="text" class="vs-input" placeholder="PLZ (optional)" autocomplete="postal-code">
      <textarea class="vs-textarea" placeholder="Nachricht (optional)" rows="3"></textarea>
    </div>
  </div>

  <!-- NAVIGATION -->
  <div class="vs-wizard-nav">
    <button class="vs-btn-ghost vs-btn-back" style="display:none">← Zurück</button>
    <button class="vs-btn-secondary vs-btn-next">Weiter →</button>
    <!-- Step 4: -->
    <button class="vs-btn-primary vs-btn-submit" style="display:none">
      💬 Jetzt kostenlos anfragen →
    </button>
  </div>

</div>
```

---

## Confirmation Screen

```html
<div class="vs-wizard-confirmation">
  <div class="vs-confirm-icon">✅</div>
  <h3>Vielen Dank, [Name]!</h3>
  <p>Wir melden uns innerhalb von <strong>24 Stunden</strong> bei Ihnen.</p>

  <!-- WhatsApp Redirect — bevorzugt für Handwerk -->
  <a href="https://wa.me/49XXXXXXXXXX?text=[vorausgefüllter Text]"
     class="vs-btn-primary" target="_blank" rel="noopener">
    💬 Direkt via WhatsApp bestätigen →
  </a>
  <span class="vs-microcopy">Optional – falls Sie eine schnellere Antwort wünschen</span>
</div>
```

---

## Wizard Analytics — ما يجب قياسه لاحقاً

بعد نشر الموقع، قِس هذه المقاييس في Google Analytics 4:

| الحدث | ما يخبرك |
|-------|----------|
| `wizard_start` | كم شخص فتح الـ Wizard |
| `wizard_step2_complete` | كم أكمل الخطوة 2 |
| `wizard_step3_complete` | كم أكمل الخطوة 3 |
| `wizard_step4_complete` | كم وصل لبيانات التواصل |
| `wizard_submit` | كم أرسل الطلب |
| `wizard_abandon_step` | أين يتوقف الناس |

**Conversion Funnel الهدف:**
```
100 يفتحون الـ Wizard
 80 يكملون الخطوة 2  (80%)
 65 يكملون الخطوة 3  (65%)
 50 يصلون بيانات التواصل (50%)
 40 يرسلون الطلب     (40%)
```
40% wizard completion = جيد جداً للـ Handwerk.
إذا كان أقل من 25% → راجع الخطوة التي يتوقف فيها الناس.
