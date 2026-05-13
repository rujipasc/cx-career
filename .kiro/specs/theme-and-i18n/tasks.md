# Implementation Plan: Theme Toggle & Bilingual Support (theme-and-i18n)

## Overview

Implement a light/dark theme toggle and Thai/English bilingual support for the CardX Career landing page using vanilla HTML, CSS custom properties, and vanilla JavaScript. The work is split into four main areas: CSS theme overrides and nav control styles, the no-flash inline init script and HTML structural changes, the `theme.js` and `i18n.js` modules, and the property-based test suite.

## Tasks

- [ ] 1. Add light-theme CSS overrides and nav control styles to `styles.css`
  - [ ] 1.1 Append `[data-theme="light"]` custom property override block to `styles.css`
    - Add the six CSS custom property overrides: `--color-bg: #f5f5fa`, `--color-surface: #ffffff`, `--color-surface-2: #eeeef5`, `--color-border: rgba(0,0,0,0.10)`, `--color-text: #111118`, `--color-text-muted: #555568`
    - Add `[data-theme="light"] .nav` background override (`rgba(245,245,250,0.88)`)
    - Add `[data-theme="light"] .hero__title` gradient override (dark-to-purple)
    - Add `[data-theme="light"] .logo-item` and `.logo-item:hover` colour overrides
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6_

  - [ ] 1.2 Append nav control component styles to `styles.css`
    - Add `.nav__controls` flex wrapper styles (`display: flex`, `align-items: center`, `gap: 8px`, `margin-left: 16px`)
    - Add `.nav__theme-toggle` styles (`min-width: 44px`, `min-height: 44px`, `padding: 0`, `font-size: 1.1rem`, centered flex)
    - Add `.nav__lang-switcher` styles (`display: flex`, `gap: 2px`)
    - Add `.lang-btn` styles (44×44 min touch target, transparent background, border, muted text, font-family, transition)
    - Add `.lang-btn--active` styles (`font-weight: 700`, primary border, primary tinted background, full text colour)
    - Add `@media (max-width: 768px)` overrides: `.nav__inner` flex-wrap + auto height + padding, `.nav__controls` full-width + order 3 + no left margin, `.nav__inner .btn` margin-left auto + order 2
    - _Requirements: 7.1, 7.2, 7.3, 7.4_

- [ ] 2. Update `index.html` with attributes, inline init script, nav controls, and `data-i18n` annotations
  - [ ] 2.1 Add `data-theme` and `data-lang` attributes to `<html>` and insert inline no-flash init script in `<head>`
    - Change `<html lang="en">` to `<html lang="en" data-theme="dark" data-lang="en">`
    - Insert inline IIFE `<script>` immediately after the `<link rel="stylesheet">` tag (before `</head>`) that reads `localStorage["cardx-theme"]`, validates it, falls back to `prefers-color-scheme` → `"light"`, and sets `document.documentElement.setAttribute("data-theme", theme)` — all wrapped in try/catch, no ES6+
    - _Requirements: 8.1, 8.2, 3.2, 3.3, 3.4, 3.5_

  - [ ] 2.2 Add Theme_Toggle button and Language_Switcher to `.nav__inner` in `index.html`
    - Wrap the new controls in `<div class="nav__controls">`
    - Inside `.nav__controls`, add `<div class="nav__lang-switcher" role="group" aria-label="Language">` containing two `<button class="lang-btn">` elements for EN (active, `aria-pressed="true"`) and TH (`aria-pressed="false"`)
    - Inside `.nav__controls`, add `<button id="theme-toggle" class="btn btn--ghost nav__theme-toggle" aria-label="Switch to light mode" title="Toggle theme">🌙</button>`
    - Place `.nav__controls` after `.nav__links` and before the existing CTA `<a>` tag
    - _Requirements: 2.1, 2.3, 2.4, 4.1, 4.4, 4.5, 7.1, 7.2, 7.3_

  - [ ] 2.3 Add `data-i18n` attributes to all translatable elements in `index.html`
    - Nav links: `nav.open-roles`, `nav.culture`, `nav.benefits`, `nav.team`; CTA button: `nav.cta-btn`
    - Hero: `hero.badge`, `hero.title`, `hero.subtitle`, `hero.cta-primary`, `hero.cta-secondary`
    - Hero stats labels: `hero.stat-members`, `hero.stat-countries`, `hero.stat-rating`, `hero.stat-recommend`
    - Logos: `logos.label`
    - Culture section: `culture.tag`, `culture.title`, `culture.subtitle`; each card heading and body: `culture.card1.title` … `culture.card6.title`, `culture.card1.body` … `culture.card6.body`
    - Benefits section: `benefits.tag`, `benefits.title`, `benefits.subtitle`; each benefit heading and body: `benefit.comp.title`, `benefit.comp.body`, `benefit.health.title`, `benefit.health.body`, `benefit.pto.title`, `benefit.pto.body`, `benefit.home.title`, `benefit.home.body`, `benefit.learning.title`, `benefit.learning.body`, `benefit.parental.title`, `benefit.parental.body`, `benefit.retreats.title`, `benefit.retreats.body`, `benefit.wellness.title`, `benefit.wellness.body`
    - Team section: `team.tag`, `team.title`, `team.subtitle`; per member: `team.aisha.name`, `team.aisha.role`, `team.aisha.quote`, `team.marco.name`, `team.marco.role`, `team.marco.quote`, `team.sophie.name`, `team.sophie.role`, `team.sophie.quote`
    - Roles section: `roles.tag`, `roles.title`, `roles.subtitle`; filter buttons: `roles.filter-all`, `roles.filter-eng`, `roles.filter-design`, `roles.filter-product`, `roles.filter-gtm`
    - Role card titles: `role.senior-backend.title`, `role.staff-frontend.title`, `role.eng-manager.title`, `role.ml-engineer.title`, `role.senior-designer.title`, `role.brand-designer.title`, `role.pm-growth.title`, `role.senior-pm.title`, `role.account-exec.title`, `role.head-marketing.title`
    - Role card tags: `role.tag-remote`, `role.tag-fulltime`; apply buttons: `role.apply-btn`
    - Roles CTA: `roles.cta-text`, `roles.cta-btn`
    - CTA banner: `cta-banner.title`, `cta-banner.subtitle`, `cta-banner.btn`
    - Footer: `footer.brand-tagline`; column headings: `footer.col-company`, `footer.col-careers`, `footer.col-connect`; links: `footer.about`, `footer.blog`, `footer.press`, `footer.open-roles`, `footer.culture`, `footer.benefits`, `footer.linkedin`, `footer.twitter`, `footer.glassdoor`; bottom: `footer.copyright`, `footer.privacy`, `footer.terms`
    - _Requirements: 6.1, 6.7_

  - [ ] 2.4 Add `<script>` tags for `theme.js` and `i18n.js` to `index.html`
    - Add `<script src="theme.js"></script>` before the closing `</body>` tag, before `<script src="main.js">`
    - Add `<script src="i18n.js"></script>` before `<script src="main.js">` and after `<script src="theme.js">`
    - Final script order at bottom of `<body>`: `theme.js` → `i18n.js` → `main.js`
    - _Requirements: 8.1_

- [ ] 3. Implement `theme.js` — Theme_Manager IIFE
  - [ ] 3.1 Create `theme.js` with the Theme_Manager IIFE
    - Declare `STORAGE_KEY = 'cardx-theme'`
    - Implement `getTheme()`: reads `data-theme` from `document.documentElement`; returns `"light"` if value is `"light"`, otherwise `"dark"` (handles invalid values per Requirement 2.6)
    - Implement `applyTheme(theme)`: validates input to `"light"` or `"dark"`, sets `data-theme` on `<html>`, updates `#theme-toggle` `textContent` (🌙 / ☀️) and `aria-label` (`"Switch to light mode"` / `"Switch to dark mode"`), writes to `localStorage` in try/catch
    - Wire `DOMContentLoaded`: find `#theme-toggle`, call `applyTheme(getTheme())` to sync button state with inline-script-set attribute, attach click listener that calls `applyTheme(getTheme() === 'dark' ? 'light' : 'dark')`
    - Use no ES6+ syntax (var, function declarations, no arrow functions, no template literals)
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 3.1, 3.5_

  - [ ]* 3.2 Write property test for Theme_Manager — Property 1 (toggle involution)
    - **Property 1: Theme toggle is an involution**
    - **Validates: Requirements 2.2, 2.5**
    - In `tests/theme-and-i18n.test.js`, use `fc.constantFrom("light", "dark")` to generate an initial theme; call `applyTheme` twice and assert `getTheme()` equals the original value
    - Tag: `// Feature: theme-and-i18n, Property 1: Theme toggle is an involution`

  - [ ]* 3.3 Write property test for Theme_Manager — Property 2 (persistence round-trip)
    - **Property 2: Theme persistence round-trip**
    - **Validates: Requirements 3.1, 3.2**
    - Use `fc.constantFrom("light", "dark")`; write value to mock `localStorage["cardx-theme"]`, run init resolution logic, assert resolved theme equals written value
    - Tag: `// Feature: theme-and-i18n, Property 2: Theme persistence round-trip`

  - [ ]* 3.4 Write property test for Theme_Manager — Property 3 (invalid storage falls back)
    - **Property 3: Invalid theme storage falls back to system preference**
    - **Validates: Requirements 3.3, 2.6**
    - Use `fc.string().filter(s => s !== "light" && s !== "dark")`; store arbitrary string, run init logic, assert result is never the invalid stored value (must be `"light"` or `"dark"`)
    - Tag: `// Feature: theme-and-i18n, Property 3: Invalid theme storage falls back to system preference`

- [ ] 4. Implement `i18n.js` — Language_Manager IIFE with full Translation_Map
  - [ ] 4.1 Create `i18n.js` with the complete Translation_Map (EN + TH)
    - Define the `translations` object with `en` and `th` sub-objects
    - Populate all ~60+ keys for both languages covering every `data-i18n` key added in task 2.3: nav, hero, logos, culture (6 cards × 2 fields), benefits (8 benefits × 2 fields), team (3 members × 3 fields), roles section, 5 filter buttons, 10 role card titles, shared role tags and apply button, roles CTA, CTA banner, and all footer strings
    - Thai strings must be accurate translations of the English content
    - _Requirements: 6.1, 6.2, 6.3, 6.4_

  - [ ] 4.2 Implement `t()`, `applyTranslations()`, `setLang()`, and DOMContentLoaded wiring in `i18n.js`
    - Implement `t(key, lang)` with three-tier fallback: (1) `translations[lang][key]`, (2) `translations["en"][key]` + `console.warn`, (3) `key` itself + `console.warn`
    - Implement `applyTranslations(lang)`: `querySelectorAll('[data-i18n]')`, set each element's `textContent` to `t(el.dataset.i18n, lang)`
    - Implement `setLang(lang)`: validate to `"en"` or `"th"` (default `"en"`), set `data-lang` on `<html>`, call `applyTranslations`, update `.lang-btn` `aria-pressed` and `lang-btn--active` class, write to `localStorage` in try/catch
    - Wire `DOMContentLoaded`: read `localStorage["cardx-lang"]` in try/catch, validate, call `setLang(initial)`, attach click listeners to `.lang-btn` elements
    - Use no ES6+ syntax
    - _Requirements: 4.2, 4.3, 4.4, 4.5, 5.1, 5.2, 5.3, 5.4, 5.5, 6.2, 6.3, 6.5, 6.6, 6.7_

  - [ ]* 4.3 Write property test for Language_Manager — Property 4 (language persistence round-trip)
    - **Property 4: Language persistence round-trip**
    - **Validates: Requirements 5.1, 5.2**
    - Use `fc.constantFrom("en", "th")`; write to mock `localStorage["cardx-lang"]`, run init resolution logic, assert resolved language equals written value
    - Tag: `// Feature: theme-and-i18n, Property 4: Language persistence round-trip`

  - [ ]* 4.4 Write property test for Language_Manager — Property 5 (invalid language defaults to EN)
    - **Property 5: Invalid language storage defaults to English**
    - **Validates: Requirements 5.3, 5.4**
    - Use `fc.string().filter(s => s !== "en" && s !== "th")`; store arbitrary string, run init logic, assert result is `"en"`
    - Tag: `// Feature: theme-and-i18n, Property 5: Invalid language storage defaults to English`

  - [ ]* 4.5 Write property test for `t()` — Property 6 (EN lookup completeness)
    - **Property 6: Translation lookup completeness**
    - **Validates: Requirements 6.2, 6.5**
    - Use `fc.constantFrom(...Object.keys(translations.en))`; call `t(key, "en")`, assert return value equals `translations.en[key]` and no `console.warn` was emitted
    - Tag: `// Feature: theme-and-i18n, Property 6: Translation lookup completeness`

  - [ ]* 4.6 Write property test for `t()` — Property 7 (missing TH key falls back to EN)
    - **Property 7: Missing TH key falls back to EN string**
    - **Validates: Requirements 6.5**
    - Construct a subset of keys present in EN but absent from TH; use `fc.constantFrom` over that subset; call `t(key, "th")`, assert return value equals `translations.en[key]` and exactly one `console.warn` was emitted identifying the key and language
    - Tag: `// Feature: theme-and-i18n, Property 7: Missing TH key falls back to EN string`

  - [ ]* 4.7 Write property test for `t()` — Property 8 (fully missing key renders key name)
    - **Property 8: Fully missing key renders key name**
    - **Validates: Requirements 6.6**
    - Use `fc.string().filter(s => !(s in translations.en) && !(s in (translations.th || {})))`; call `t(key, "th")` and `t(key, "en")`, assert each returns the key string itself and emits exactly one `console.warn`
    - Tag: `// Feature: theme-and-i18n, Property 8: Fully missing key renders key name`

- [ ] 5. Checkpoint — Verify core logic before DOM integration
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 6. Create `tests/theme-and-i18n.test.js` with DOM fixture and Property 9
  - [ ] 6.1 Set up test file with fast-check, JSDOM fixture, and import of extracted logic
    - Install `fast-check` and a test runner (e.g., `vitest` or `jest` with `jsdom` environment) as dev dependencies in `package.json`
    - Create `tests/theme-and-i18n.test.js`
    - Set up a minimal JSDOM document fixture with several `[data-i18n]` elements covering a representative sample of keys
    - Import or inline the `t()`, `applyTranslations()`, `setLang()`, `getTheme()`, and `applyTheme()` logic (extract pure functions from the IIFEs into a testable module, or use a test-only re-export pattern)
    - _Requirements: 6.1, 6.2, 6.3_

  - [ ]* 6.2 Write property test for `applyTranslations()` — Property 9 (covers all translatable elements)
    - **Property 9: applyTranslations covers all translatable elements**
    - **Validates: Requirements 6.3, 6.7**
    - Use `fc.constantFrom("en", "th")` with the DOM fixture; call `applyTranslations(lang)`, then assert every `[data-i18n]` element's `textContent` equals `t(element.dataset.i18n, lang)`
    - Tag: `// Feature: theme-and-i18n, Property 9: applyTranslations covers all translatable elements`

- [ ] 7. Final checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- The design uses plain JavaScript (no ES6+) throughout — no transpilation needed
- Property tests require `fast-check` as a dev dependency; install with `npm install --save-dev fast-check`
- The inline `<script>` in `<head>` (task 2.1) must use `var` and no arrow functions to avoid syntax errors in older environments
- `theme.js` and `i18n.js` are loaded as plain `<script>` tags (not modules), so all logic is wrapped in IIFEs
- The `data-i18n` key for `hero.title` covers the full `<h1>` text; the `<br>` tags will be lost when `textContent` is set — consider using `innerHTML` with sanitised strings or restructuring the title into separate `<span>` elements if line breaks must be preserved in both languages
- Checkpoints ensure incremental validation before moving to the next phase

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2"] },
    { "id": 1, "tasks": ["2.1", "2.2", "2.3", "4.1"] },
    { "id": 2, "tasks": ["2.4", "3.1", "4.2"] },
    { "id": 3, "tasks": ["3.2", "3.3", "3.4", "4.3", "4.4", "4.5", "4.6", "4.7"] },
    { "id": 4, "tasks": ["6.1"] },
    { "id": 5, "tasks": ["6.2"] }
  ]
}
```
