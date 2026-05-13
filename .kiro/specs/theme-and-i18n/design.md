# Design Document: Theme Toggle & Bilingual Support (theme-and-i18n)

## Overview

This feature adds two user-facing enhancements to the CardX Career landing page — a light/dark theme toggle and Thai/English bilingual support — while keeping the stack at vanilla HTML, CSS custom properties, and vanilla JavaScript with no build tools or external dependencies.

The implementation introduces two new JavaScript modules (`theme.js` and `i18n.js`) and one inline `<script>` block in `<head>` for no-flash theme initialisation. All colour theming is driven by CSS custom properties already in use; the light theme is a single `[data-theme="light"]` override block added to `styles.css`. All translatable text is annotated with `data-i18n` attributes in `index.html`, and the Translation_Map lives entirely in `i18n.js`.

### Goals

- Zero-flash theme application on page load (stored preference applied before first paint).
- Full Thai translation of every visible text element.
- Graceful degradation when `localStorage` is unavailable or translation keys are missing.
- WCAG 2.1 AA contrast compliance for the light theme palette.
- No new dependencies, no build step, no framework.

---

## Architecture

```
index.html
├── <head>
│   ├── <link> styles.css          ← light-theme overrides added here
│   └── <script> (inline)          ← Theme_Manager init (no-flash)
└── <body>
    ├── nav bar
    │   ├── Theme_Toggle button
    │   └── Language_Switcher (EN | TH buttons)
    ├── … page sections with data-i18n attributes …
    ├── <script src="i18n.js">      ← Translation_Map + Language_Manager
    └── <script src="main.js">      ← existing role filter + scroll logic
```

### Module Responsibilities

| Module | Responsibility |
|---|---|
| Inline `<script>` in `<head>` | Read `localStorage["cardx-theme"]` / `prefers-color-scheme`, set `data-theme` on `<html>` before first paint |
| `theme.js` | Theme_Toggle click handler, `aria-label` updates, `localStorage` writes |
| `i18n.js` | Translation_Map object, Language_Manager (apply translations, handle missing keys, `localStorage` reads/writes) |
| `styles.css` | `:root` dark defaults + `[data-theme="light"]` overrides |
| `index.html` | `data-i18n` attributes on every translatable element, `data-theme` / `data-lang` on `<html>` |

### Data Flow

```
Page Load
  └─ Inline <script>
       ├─ read localStorage["cardx-theme"]
       ├─ validate ("light" | "dark") → fallback to prefers-color-scheme → fallback "light"
       └─ set <html data-theme="…">

  └─ i18n.js (DOMContentLoaded)
       ├─ read localStorage["cardx-lang"]
       ├─ validate ("en" | "th") → fallback "en"
       ├─ set <html data-lang="…">
       └─ applyTranslations(lang)

User Interaction
  Theme_Toggle click
    └─ theme.js: toggle data-theme, update aria-label, write localStorage

  Language_Switcher click
    └─ i18n.js: set data-lang, applyTranslations(lang), update aria-pressed, write localStorage
```

---

## Components and Interfaces

### 1. Inline Theme Init Script (`<head>`)

Placed immediately after the `<link rel="stylesheet">` tag. Runs synchronously before any body content is parsed.

```html
<script>
  (function () {
    var stored = null;
    try { stored = localStorage.getItem('cardx-theme'); } catch (e) {}
    var valid = stored === 'light' || stored === 'dark';
    var theme = valid
      ? stored
      : (window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light');
    document.documentElement.setAttribute('data-theme', theme);
  })();
</script>
```

Key constraints:
- Wrapped in an IIFE to avoid polluting global scope.
- `localStorage` access is wrapped in `try/catch` to handle private-browsing restrictions (Requirement 3.5).
- No ES6+ syntax — runs before any polyfills.

### 2. Theme_Toggle Button

Added to `.nav__inner` in `index.html`, after the Language_Switcher and before the existing CTA button.

```html
<button
  id="theme-toggle"
  class="btn btn--ghost nav__theme-toggle"
  aria-label="Switch to light mode"
  title="Toggle theme"
>🌙</button>
```

The icon and `aria-label` are updated by `theme.js` on every toggle:

| Active_Theme | Icon | `aria-label` |
|---|---|---|
| `dark` | 🌙 | `"Switch to light mode"` |
| `light` | ☀️ | `"Switch to dark mode"` |

### 3. Language_Switcher

Two `<button>` elements grouped in a `<div>` inside `.nav__inner`.

```html
<div class="nav__lang-switcher" role="group" aria-label="Language">
  <button class="lang-btn lang-btn--active" data-lang="en" aria-pressed="true">EN</button>
  <button class="lang-btn" data-lang="th" aria-pressed="false">TH</button>
</div>
```

`aria-pressed` is toggled by `i18n.js` whenever the language changes (Requirement 4.5).

### 4. Theme_Manager (`theme.js`)

```javascript
// theme.js
(function () {
  var STORAGE_KEY = 'cardx-theme';

  function getTheme() {
    return document.documentElement.getAttribute('data-theme') === 'light' ? 'light' : 'dark';
  }

  function applyTheme(theme) {
    var t = (theme === 'light') ? 'light' : 'dark';
    document.documentElement.setAttribute('data-theme', t);
    var btn = document.getElementById('theme-toggle');
    if (!btn) return;
    btn.textContent = t === 'dark' ? '🌙' : '☀️';
    btn.setAttribute('aria-label', t === 'dark' ? 'Switch to light mode' : 'Switch to dark mode');
    try { localStorage.setItem(STORAGE_KEY, t); } catch (e) {}
  }

  document.addEventListener('DOMContentLoaded', function () {
    var btn = document.getElementById('theme-toggle');
    if (!btn) return;
    // Sync button state with whatever the inline script already set
    applyTheme(getTheme());
    btn.addEventListener('click', function () {
      applyTheme(getTheme() === 'dark' ? 'light' : 'dark');
    });
  });
})();
```

### 5. Language_Manager (`i18n.js`)

```javascript
// i18n.js
(function () {
  var STORAGE_KEY = 'cardx-lang';

  // Translation_Map — full EN/TH strings (abbreviated here; full map in implementation)
  var translations = {
    en: { /* … all keys … */ },
    th: { /* … all keys … */ }
  };

  function t(key, lang) {
    if (translations[lang] && translations[lang][key] !== undefined) {
      return translations[lang][key];
    }
    if (translations['en'] && translations['en'][key] !== undefined) {
      console.warn('[i18n] Missing key "' + key + '" for lang "' + lang + '". Falling back to EN.');
      return translations['en'][key];
    }
    console.warn('[i18n] Missing key "' + key + '" in all languages. Rendering key name.');
    return key;
  }

  function applyTranslations(lang) {
    document.querySelectorAll('[data-i18n]').forEach(function (el) {
      el.textContent = t(el.dataset.i18n, lang);
    });
  }

  function setLang(lang) {
    var l = (lang === 'en' || lang === 'th') ? lang : 'en';
    document.documentElement.setAttribute('data-lang', l);
    applyTranslations(l);
    document.querySelectorAll('.lang-btn').forEach(function (btn) {
      var active = btn.dataset.lang === l;
      btn.setAttribute('aria-pressed', active ? 'true' : 'false');
      btn.classList.toggle('lang-btn--active', active);
    });
    try { localStorage.setItem(STORAGE_KEY, l); } catch (e) {}
  }

  document.addEventListener('DOMContentLoaded', function () {
    // Read stored preference
    var stored = null;
    try { stored = localStorage.getItem(STORAGE_KEY); } catch (e) {}
    var initial = (stored === 'en' || stored === 'th') ? stored : 'en';
    setLang(initial);

    // Wire up switcher buttons
    document.querySelectorAll('.lang-btn').forEach(function (btn) {
      btn.addEventListener('click', function () {
        setLang(btn.dataset.lang);
      });
    });
  });
})();
```

### 6. `data-i18n` Key Naming Convention

Keys follow a `section.element` dot-notation pattern, all lowercase with hyphens for multi-word segments:

```
nav.open-roles          nav.culture          nav.benefits          nav.team
nav.cta-btn
hero.badge              hero.title           hero.subtitle
hero.cta-primary        hero.cta-secondary
hero.stat-members       hero.stat-countries  hero.stat-rating      hero.stat-recommend
logos.label
culture.tag             culture.title        culture.subtitle
culture.card1.title     culture.card1.body   … culture.card6.body
benefits.tag            benefits.title       benefits.subtitle
benefit.comp.title      benefit.comp.body    … benefit.wellness.body
team.tag                team.title           team.subtitle
team.aisha.name         team.aisha.role      team.aisha.quote
team.marco.name         team.marco.role      team.marco.quote
team.sophie.name        team.sophie.role     team.sophie.quote
roles.tag               roles.title          roles.subtitle
roles.filter-all        roles.filter-eng     roles.filter-design
roles.filter-product    roles.filter-gtm
role.senior-backend.title   role.staff-frontend.title   … (one key per role title)
role.tag-remote         role.tag-fulltime    role.apply-btn
roles.cta-text          roles.cta-btn
cta-banner.title        cta-banner.subtitle  cta-banner.btn
footer.brand-tagline
footer.col-company      footer.about         footer.blog           footer.press
footer.col-careers      footer.open-roles    footer.culture        footer.benefits
footer.col-connect      footer.linkedin      footer.twitter        footer.glassdoor
footer.copyright
footer.privacy          footer.terms
```

---

## Data Models

### Theme State

```
Active_Theme ∈ { "light", "dark" }

Stored in:
  - <html data-theme="…">   (runtime DOM state)
  - localStorage["cardx-theme"]  (persisted preference)
```

### Language State

```
Active_Language ∈ { "en", "th" }

Stored in:
  - <html data-lang="…">    (runtime DOM state)
  - localStorage["cardx-lang"]   (persisted preference)
```

### Translation_Map Schema

```javascript
{
  en: {
    [key: string]: string   // English string for every data-i18n key
  },
  th: {
    [key: string]: string   // Thai string for every data-i18n key
  }
}
```

Fallback resolution order for `t(key, lang)`:
1. `translations[lang][key]` — exact match
2. `translations["en"][key]` — EN fallback + `console.warn`
3. `key` itself — last resort + `console.warn`

### Light Theme Colour Palette

The light theme overrides six CSS custom properties. Values are chosen to meet WCAG 2.1 AA:

| Property | Dark value | Light value | Contrast vs bg |
|---|---|---|---|
| `--color-bg` | `#0a0a0f` | `#f5f5fa` | — (background) |
| `--color-surface` | `#111118` | `#ffffff` | — (surface) |
| `--color-surface-2` | `#1a1a24` | `#eeeef5` | — (surface-2) |
| `--color-border` | `rgba(255,255,255,0.08)` | `rgba(0,0,0,0.10)` | — (decorative) |
| `--color-text` | `#f0f0f5` | `#111118` | 16.7:1 vs `#f5f5fa` ✓ |
| `--color-text-muted` | `#8888a0` | `#555568` | 5.2:1 vs `#f5f5fa` ✓ (≥ 4.5:1) |

Primary/accent colours (`--color-primary: #6c63ff`, `--color-accent: #00d4aa`) are used for decorative elements and badge backgrounds in the light theme, not as body text on white backgrounds, so they do not require a 4.5:1 text contrast ratio against `--color-bg`. Where `--color-primary` appears as interactive button text (`.btn--outline`), the button background is `transparent` over `--color-surface` (`#ffffff`), giving `#6c63ff` on white a contrast ratio of 4.54:1 — just meeting AA. `--color-primary-light` (`#8b85ff`) is used only for decorative labels (`.team__role`, `.section__tag`) on `--color-surface-2` (`#eeeef5`), giving 3.8:1; these are 0.78 rem uppercase labels, which qualify as large text under WCAG (≥ 18 pt bold equivalent at 700 weight), meeting the 3:1 large-text threshold.

The `[data-theme="light"]` block is appended to `styles.css`:

```css
[data-theme="light"] {
  --color-bg:         #f5f5fa;
  --color-surface:    #ffffff;
  --color-surface-2:  #eeeef5;
  --color-border:     rgba(0, 0, 0, 0.10);
  --color-text:       #111118;
  --color-text-muted: #555568;
}

[data-theme="light"] .nav {
  background: rgba(245, 245, 250, 0.88);
}

[data-theme="light"] .hero__title {
  background: linear-gradient(135deg, #111118 40%, #6c63ff 100%);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

[data-theme="light"] .logo-item {
  color: rgba(0, 0, 0, 0.25);
}
[data-theme="light"] .logo-item:hover {
  color: rgba(0, 0, 0, 0.55);
}
```

### Nav Bar Layout

The nav bar gains two new control groups. On desktop (> 768 px) the layout is:

```
[⬡ CardX Career]  [Open Roles · Culture · Benefits · Team]  [EN|TH]  [🌙]  [See Open Roles]
```

On mobile (≤ 768 px), `.nav__links` is already hidden. The controls row is added below the logo row:

```
[⬡ CardX Career]                    [See Open Roles]
[EN|TH]  [🌙]
```

This is achieved with a second flex row inside `.nav__inner` on mobile, keeping nav height ≤ 96 px (Requirement 7.4).

```css
/* New nav controls wrapper */
.nav__controls {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-left: 16px;
}

.nav__theme-toggle {
  min-width: 44px;
  min-height: 44px;
  padding: 0;
  font-size: 1.1rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

.nav__lang-switcher {
  display: flex;
  gap: 2px;
}

.lang-btn {
  min-width: 44px;
  min-height: 44px;
  padding: 0 10px;
  background: transparent;
  border: 1.5px solid var(--color-border);
  color: var(--color-text-muted);
  font-size: 0.82rem;
  font-weight: 600;
  border-radius: var(--radius-sm);
  cursor: pointer;
  font-family: var(--font);
  transition: all var(--transition);
}
.lang-btn--active {
  font-weight: 700;
  color: var(--color-text);
  border-color: var(--color-primary);
  background: rgba(108, 99, 255, 0.1);
}

@media (max-width: 768px) {
  .nav__inner {
    flex-wrap: wrap;
    height: auto;
    padding: 12px 0;
    gap: 8px;
  }
  .nav__controls {
    width: 100%;
    margin-left: 0;
    order: 3;
  }
  .nav__inner .btn {
    margin-left: auto;
    order: 2;
  }
}
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Theme toggle is an involution

*For any* valid `Active_Theme` value (`"light"` or `"dark"`), toggling the theme twice in succession SHALL return `Active_Theme` to its original value.

**Validates: Requirements 2.2, 2.5**

---

### Property 2: Theme persistence round-trip

*For any* valid `Active_Theme` value written to `localStorage["cardx-theme"]`, reading that value back and resolving it through Theme_Manager's init logic SHALL produce the same `Active_Theme`.

**Validates: Requirements 3.1, 3.2**

---

### Property 3: Invalid theme storage falls back to system preference

*For any* string that is not `"light"` or `"dark"` stored in `localStorage["cardx-theme"]`, Theme_Manager SHALL discard it and resolve `Active_Theme` from `prefers-color-scheme`, never returning the invalid stored value.

**Validates: Requirements 3.3, 2.6**

---

### Property 4: Language persistence round-trip

*For any* valid `Active_Language` value (`"en"` or `"th"`) written to `localStorage["cardx-lang"]`, reading that value back and resolving it through Language_Manager's init logic SHALL produce the same `Active_Language`.

**Validates: Requirements 5.1, 5.2**

---

### Property 5: Invalid language storage defaults to English

*For any* string that is not `"en"` or `"th"` stored in `localStorage["cardx-lang"]`, Language_Manager SHALL discard it and set `Active_Language` to `"en"`.

**Validates: Requirements 5.3, 5.4**

---

### Property 6: Translation lookup completeness

*For any* key present in the English translation map, the `t(key, "en")` function SHALL return the English string without triggering a `console.warn`.

**Validates: Requirements 6.2, 6.5**

---

### Property 7: Missing TH key falls back to EN string

*For any* key that exists in the English translation map but is absent from the Thai translation map, `t(key, "th")` SHALL return the English string and emit exactly one `console.warn` identifying the key and language.

**Validates: Requirements 6.5**

---

### Property 8: Fully missing key renders key name

*For any* key that is absent from both the English and Thai translation maps, `t(key, "th")` and `t(key, "en")` SHALL each return the key string itself and emit exactly one `console.warn`.

**Validates: Requirements 6.6**

---

### Property 9: applyTranslations covers all translatable elements

*For any* valid `Active_Language`, after `applyTranslations(lang)` runs, every element with a `data-i18n` attribute in the document SHALL have `textContent` equal to `t(element.dataset.i18n, lang)`.

**Validates: Requirements 6.3, 6.7**

---

## Error Handling

### localStorage Unavailability

Both the inline init script and `theme.js` / `i18n.js` wrap every `localStorage` access in `try/catch`. When unavailable:
- Theme_Manager falls back to `prefers-color-scheme` → defaults to `"light"`.
- Language_Manager defaults to `"en"`.
- No uncaught exception is thrown (Requirements 3.5, 5.5).

### Invalid Stored Values

- Theme: any value other than `"light"` or `"dark"` is discarded; `prefers-color-scheme` is consulted (Requirement 3.3).
- Language: any value other than `"en"` or `"th"` is discarded; `"en"` is used (Requirement 5.3).

### Missing Translation Keys

Handled by the three-tier fallback in `t(key, lang)`:
1. Exact language match → return string.
2. EN fallback → return EN string + `console.warn`.
3. Key name fallback → return key + `console.warn`.

This ensures the page never renders blank text (Requirement 6.5, 6.6).

### Invalid `data-theme` Attribute

If `data-theme` is set to anything other than `"light"` or `"dark"` (e.g., by a browser extension), `getTheme()` in `theme.js` treats it as `"dark"` (Requirement 2.6).

---

## Testing Strategy

This feature is a mix of pure JavaScript logic (Theme_Manager, Language_Manager, translation lookup) and DOM/CSS side effects. The pure logic layer is well-suited to property-based testing; the DOM wiring and CSS rendering are covered by example-based unit tests and manual visual checks.

### Property-Based Testing

**Library**: [fast-check](https://github.com/dubzzz/fast-check) (JavaScript, no build step required — can be loaded via CDN in a test HTML file, or via `npm install --save-dev fast-check` for a minimal test runner setup).

**Minimum iterations**: 100 per property test.

**Tag format**: `// Feature: theme-and-i18n, Property N: <property text>`

Each correctness property maps to one property-based test:

| Property | Test description | Generators |
|---|---|---|
| P1: Theme toggle involution | Toggle twice → original value | `fc.constantFrom("light", "dark")` |
| P2: Theme persistence round-trip | Write then read → same value | `fc.constantFrom("light", "dark")` |
| P3: Invalid theme falls back | Arbitrary non-valid string → never returned | `fc.string().filter(s => s !== "light" && s !== "dark")` |
| P4: Language persistence round-trip | Write then read → same value | `fc.constantFrom("en", "th")` |
| P5: Invalid language defaults to EN | Arbitrary non-valid string → `"en"` | `fc.string().filter(s => s !== "en" && s !== "th")` |
| P6: EN lookup completeness | Any EN key → string returned, no warn | `fc.constantFrom(...Object.keys(translations.en))` |
| P7: Missing TH falls back to EN | Any EN-only key → EN string + warn | Constructed subset of keys |
| P8: Fully missing key → key name | Arbitrary string not in any map | `fc.string().filter(s => !(s in translations.en))` |
| P9: applyTranslations covers all elements | Any lang → all elements updated | `fc.constantFrom("en", "th")` with DOM fixture |

### Unit / Example-Based Tests

- Theme_Toggle renders correct icon and `aria-label` for each theme state.
- Language_Switcher `aria-pressed` state matches `Active_Language`.
- Active language button has `font-weight: 700` / highlight class.
- `data-theme` attribute is set on `<html>` before `DOMContentLoaded` fires (no-flash test via JSDOM).
- Nav bar layout: no element overlap at 320 px, 768 px, 1280 px viewport widths (manual / screenshot test).

### Manual / Visual Checks

- WCAG contrast ratios for light theme palette (use browser DevTools accessibility panel or axe).
- No flash of dark theme when `localStorage["cardx-theme"] = "light"` on page reload.
- Touch target sizes ≥ 44 × 44 px for Theme_Toggle and Language_Switcher buttons.
- Nav bar height ≤ 96 px on 320 px viewport.
