# HTML Output Guide — مواصفات المخرج النهائي

---

## هيكل المخرج

كل خدمة تُولّد ملفين:

```
1. service-card-[name].html     ← HTML component كامل، قابل للنسخ في WordPress/Webflow
2. service-data-[name].json     ← البيانات منفصلة (للاستخدام في CMS أو إعادة التوليد)
```

---

## هيكل HTML — المواصفات الكاملة

```html
<!-- CLICK SYSTEM CARD — [SERVICE NAME] -->
<section class="vs-service-card" id="[service-id]" aria-label="[Service Name]">

  <!-- 1. HEADER -->
  <div class="vs-card-header">
    <div class="vs-card-icon" aria-hidden="true">[ICON SVG أو emoji]</div>
    <h2 class="vs-card-title">[Dienstleistungsname]</h2>
    <p class="vs-card-tagline">[Tagline]</p>
  </div>

  <!-- 2. PROBLEM HOOK (اختياري) -->
  <div class="vs-problem-hook">
    <p>[Hook text]</p>
  </div>

  <!-- 3. WAS IST DAS -->
  <div class="vs-section vs-what-is">
    <h3>Was ist das?</h3>
    <p>[Description]</p>
  </div>

  <!-- 4. WAS BEKOMMEN SIE -->
  <div class="vs-section vs-deliverables">
    <h3>Was bekommen Sie?</h3>
    <ul class="vs-checklist" role="list">
      <li><span class="vs-check" aria-hidden="true">✓</span> [item]</li>
      <!-- ... -->
    </ul>
  </div>

  <!-- CTA #1 — بعد قائمة الخدمات مباشرة -->
  <div class="vs-cta-inline">
    <a href="#vs-contact" class="vs-btn-primary" role="button">
      [CTA Text] →
    </a>
    <span class="vs-microcopy">[Microcopy]</span>
  </div>

  <!-- 5. VORAUSSETZUNGEN -->
  <div class="vs-section vs-requirements">
    <h3>Was brauchen Sie?</h3>
    <ul class="vs-bullet-list" role="list">
      <li>[item]</li>
      <!-- ... -->
    </ul>
  </div>

  <!-- 6. ABLAUF -->
  <div class="vs-section vs-process">
    <h3>So läuft es ab</h3>
    <ol class="vs-steps" role="list">
      <li class="vs-step">
        <span class="vs-step-number" aria-hidden="true">[N]</span>
        <div class="vs-step-content">
          <strong>[Step Title]</strong>
          <p>[Step Description]</p>
        </div>
      </li>
      <!-- ... -->
    </ol>
  </div>

  <!-- 7. ZEITRAHMEN + PREIS -->
  <div class="vs-section vs-meta">
    <div class="vs-meta-item">
      <span class="vs-meta-icon" aria-hidden="true">⏱</span>
      <span><strong>Dauer:</strong> [Zeit]</span>
    </div>
    <div class="vs-meta-item">
      <span class="vs-meta-icon" aria-hidden="true">💰</span>
      <span><strong>Kosten:</strong> [Preis Signal]</span>
    </div>
  </div>

  <!-- 8. TRUST SIGNALS -->
  <div class="vs-section vs-trust">
    <ul class="vs-trust-list" role="list">
      <li>✓ [Trust signal]</li>
      <!-- ... -->
    </ul>
  </div>

  <!-- 9. FAQ -->
  <div class="vs-section vs-faq">
    <h3>Häufige Fragen</h3>
    <div class="vs-faq-list">
      <details class="vs-faq-item">
        <summary class="vs-faq-question">[Frage?]</summary>
        <div class="vs-faq-answer">
          <p>[Antwort]</p>
        </div>
      </details>
      <!-- ... -->
    </div>
  </div>

  <!-- 10. CTA #2 — النهائي -->
  <div class="vs-cta-final" id="vs-contact">
    <a href="https://wa.me/49XXXXXXXXXX?text=[Vorausgefüllte Nachricht]"
       class="vs-btn-primary vs-btn-whatsapp"
       target="_blank" rel="noopener"
       role="button">
      [CTA Text] →
    </a>
    <span class="vs-microcopy">[Microcopy]</span>
  </div>

</section>
```

---

## CSS Variables — استخدم هذه المتغيرات للتوافق مع الموقع

```css
:root {
  /* الألوان الأساسية — عدّلها حسب هوية العميل */
  --vs-primary:       #1A1A2E;   /* كحلي داكن — للعناوين */
  --vs-accent:        #F5A623;   /* برتقالي/ذهبي — للأزرار والـ accent */
  --vs-accent-hover:  #D4901E;
  --vs-bg:            #FFFFFF;
  --vs-bg-alt:        #F8F9FA;   /* خلفية فاتحة للأقسام المتبادلة */
  --vs-text:          #333333;
  --vs-text-light:    #666666;
  --vs-success:       #2D9E5F;   /* للـ checkmarks */
  --vs-border:        #E5E7EB;

  /* الخطوط */
  --vs-font-title:    'Inter', 'Helvetica Neue', sans-serif;
  --vs-font-body:     'Inter', 'Helvetica Neue', sans-serif;

  /* المسافات */
  --vs-spacing-xs:    0.5rem;
  --vs-spacing-sm:    1rem;
  --vs-spacing-md:    1.5rem;
  --vs-spacing-lg:    2rem;
  --vs-spacing-xl:    3rem;

  /* الحدود */
  --vs-radius-card:   12px;
  --vs-radius-btn:    8px;
  --vs-shadow-card:   0 2px 16px rgba(0,0,0,0.08);
}
```

---

## CSS المطلوب — بلوك كامل لنسخه مباشرة

```css
/* === SERVICE CARD SYSTEM === */

.vs-service-card {
  background: var(--vs-bg);
  border-radius: var(--vs-radius-card);
  box-shadow: var(--vs-shadow-card);
  padding: var(--vs-spacing-xl) var(--vs-spacing-lg);
  max-width: 780px;
  margin: 0 auto;
  font-family: var(--vs-font-body);
  color: var(--vs-text);
}

/* --- HEADER --- */
.vs-card-header {
  text-align: center;
  padding-bottom: var(--vs-spacing-lg);
  border-bottom: 1px solid var(--vs-border);
  margin-bottom: var(--vs-spacing-lg);
}
.vs-card-icon {
  font-size: 2.5rem;
  margin-bottom: var(--vs-spacing-sm);
}
.vs-card-title {
  font-family: var(--vs-font-title);
  font-size: 2rem;
  font-weight: 700;
  color: var(--vs-primary);
  margin: 0 0 0.5rem;
}
.vs-card-tagline {
  font-size: 1.1rem;
  color: var(--vs-text-light);
  margin: 0;
}

/* --- PROBLEM HOOK --- */
.vs-problem-hook {
  background: var(--vs-bg-alt);
  border-left: 4px solid var(--vs-accent);
  padding: var(--vs-spacing-sm) var(--vs-spacing-md);
  border-radius: 0 var(--vs-radius-btn) var(--vs-radius-btn) 0;
  margin-bottom: var(--vs-spacing-lg);
}
.vs-problem-hook p {
  margin: 0;
  font-size: 0.95rem;
  color: var(--vs-text);
}

/* --- SECTIONS --- */
.vs-section {
  margin-bottom: var(--vs-spacing-lg);
}
.vs-section h3 {
  font-size: 1.15rem;
  font-weight: 600;
  color: var(--vs-primary);
  margin: 0 0 var(--vs-spacing-sm);
  padding-bottom: 0.4rem;
  border-bottom: 2px solid var(--vs-accent);
  display: inline-block;
}

/* --- CHECKLIST --- */
.vs-checklist {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  gap: 0.6rem;
}
.vs-checklist li {
  display: flex;
  gap: 0.6rem;
  align-items: flex-start;
  font-size: 0.95rem;
  line-height: 1.5;
}
.vs-check {
  color: var(--vs-success);
  font-weight: 700;
  flex-shrink: 0;
  margin-top: 0.1rem;
}

/* --- BULLET LIST --- */
.vs-bullet-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  gap: 0.5rem;
}
.vs-bullet-list li {
  padding-left: 1.2rem;
  position: relative;
  font-size: 0.95rem;
  line-height: 1.5;
}
.vs-bullet-list li::before {
  content: "•";
  position: absolute;
  left: 0;
  color: var(--vs-accent);
  font-weight: 700;
}

/* --- STEPS --- */
.vs-steps {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  gap: 1rem;
}
.vs-step {
  display: flex;
  gap: var(--vs-spacing-sm);
  align-items: flex-start;
}
.vs-step-number {
  background: var(--vs-accent);
  color: #fff;
  font-weight: 700;
  font-size: 0.85rem;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
.vs-step-content strong {
  display: block;
  font-size: 0.95rem;
  color: var(--vs-primary);
  margin-bottom: 0.2rem;
}
.vs-step-content p {
  margin: 0;
  font-size: 0.88rem;
  color: var(--vs-text-light);
  line-height: 1.5;
}

/* --- META (دة ة + سعر) --- */
.vs-meta {
  display: flex;
  gap: var(--vs-spacing-md);
  flex-wrap: wrap;
  background: var(--vs-bg-alt);
  padding: var(--vs-spacing-md);
  border-radius: var(--vs-radius-btn);
}
.vs-meta-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.95rem;
}
.vs-meta-icon { font-size: 1.1rem; }

/* --- TRUST SIGNALS --- */
.vs-trust-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem var(--vs-spacing-md);
}
.vs-trust-list li {
  font-size: 0.85rem;
  color: var(--vs-text-light);
}

/* --- FAQ --- */
.vs-faq-list {
  display: grid;
  gap: 0.5rem;
}
.vs-faq-item {
  border: 1px solid var(--vs-border);
  border-radius: var(--vs-radius-btn);
  overflow: hidden;
}
.vs-faq-question {
  padding: 0.8rem 1rem;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
  list-style: none;
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: var(--vs-primary);
}
.vs-faq-question::-webkit-details-marker { display: none; }
.vs-faq-question::after {
  content: "+";
  font-size: 1.2rem;
  color: var(--vs-accent);
  font-weight: 300;
  transition: transform 0.2s;
}
details[open] .vs-faq-question::after { transform: rotate(45deg); }
.vs-faq-answer {
  padding: 0 1rem 0.8rem;
  font-size: 0.9rem;
  color: var(--vs-text);
  line-height: 1.6;
  border-top: 1px solid var(--vs-border);
}
.vs-faq-answer p { margin: 0.5rem 0 0; }

/* --- CTA BUTTONS --- */
.vs-cta-inline,
.vs-cta-final {
  text-align: center;
  padding: var(--vs-spacing-md) 0;
}
.vs-btn-primary {
  display: inline-block;
  background: var(--vs-accent);
  color: #fff;
  font-weight: 700;
  font-size: 1rem;
  padding: 0.9rem 2rem;
  border-radius: var(--vs-radius-btn);
  text-decoration: none;
  transition: background 0.2s, transform 0.1s;
  min-width: 220px;
  min-height: 44px; /* Apple/Google minimum */
  line-height: 1.2;
}
.vs-btn-primary:hover {
  background: var(--vs-accent-hover);
  transform: translateY(-1px);
}
.vs-btn-primary:active { transform: translateY(0); }

.vs-btn-whatsapp {
  background: #25D366;
}
.vs-btn-whatsapp:hover { background: #1da851; }

.vs-microcopy {
  display: block;
  margin-top: 0.5rem;
  font-size: 0.82rem;
  color: var(--vs-text-light);
}

/* --- MOBILE RESPONSIVE --- */
@media (max-width: 600px) {
  .vs-service-card {
    padding: var(--vs-spacing-lg) var(--vs-spacing-md);
  }
  .vs-card-title { font-size: 1.5rem; }
  .vs-meta { flex-direction: column; gap: 0.5rem; }
  .vs-btn-primary {
    width: 100%;
    text-align: center;
  }
}
```

---

## JSON Schema — بنية البيانات

```json
{
  "service_id": "wallbox-installation",
  "service_name": "Wallbox Installation",
  "target_audience": "privat",
  "icon": "⚡",
  "tagline": "Laden Sie Ihr E-Auto sicher zuhause – komplett angemeldet.",
  "problem_hook": "Sie haben ein Elektroauto – aber noch keine Lademöglichkeit zuhause? Wir übernehmen alles: Planung, Montage und Anmeldung beim Netzbetreiber.",
  "description": "Eine Wallbox ist eine private Ladestation...",
  "deliverables": [
    "Kostenlose Vor-Ort-Besichtigung und technische Beratung",
    "..."
  ],
  "requirements": [
    "Eigentümer oder schriftliche Genehmigung des Vermieters",
    "..."
  ],
  "process_steps": [
    { "title": "Anfrage stellen", "description": "..." },
    { "title": "Kostenlose Vor-Ort-Besichtigung", "description": "..." }
  ],
  "duration": "In der Regel 1 Werktag",
  "price_signal": "ab 450 € inkl. Material und Anmeldung (je nach Leitungsweg)",
  "trust_signals": [
    "Eingetragener Elektrohandwerksbetrieb (Meisterbetrieb)",
    "Zugelassener Installateur bei Westnetz GmbH"
  ],
  "faq": [
    {
      "question": "Brauche ich eine Genehmigung meines Vermieters?",
      "answer": "Ja, wenn Sie zur Miete wohnen..."
    }
  ],
  "cta_text": "Kostenlose Besichtigung vereinbaren →",
  "cta_microcopy": "Antwort innerhalb von 24 Stunden · Unverbindlich",
  "whatsapp_number": "49XXXXXXXXXX",
  "whatsapp_prefill": "Hallo, ich interessiere mich für die Wallbox-Installation."
}
```

---

## WordPress Integration (Elementor / Gutenberg)

**Option 1 — Custom HTML Block:**
Kopiere den kompletten HTML-Block in einen "Custom HTML" Block in Gutenberg.
CSS in `Appearance → Customize → Additional CSS` einfügen.

**Option 2 — Elementor HTML Widget:**
HTML in "HTML Widget" einfügen, CSS in Site Settings → Custom CSS.

**Option 3 — Webflow:**
HTML in ein Embed element einfügen.
CSS in Project Settings → Custom Code → Head Code in `<style>` tags.

---

## WhatsApp CTA — Vorfülltext

URL-Format für vorausgefüllte Nachricht:
```
https://wa.me/[Nummer ohne +]?text=[URL-encoded Text]
```

Beispiele:
```
Wallbox:   ?text=Hallo%2C+ich+interessiere+mich+f%C3%BCr+die+Wallbox-Installation.
PV-Anlage: ?text=Hallo%2C+ich+m%C3%B6chte+eine+PV-Anlage+installieren+lassen.
Gewerbe:   ?text=Hallo%2C+ich+brauche+eine+Elektroinstallation+f%C3%BCr+mein+Unternehmen.
```
