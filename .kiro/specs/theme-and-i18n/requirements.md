# Requirements Document

## Introduction

This feature adds two user-facing enhancements to the CardX Career landing page:

1. **Theme Toggle** — A light/dark mode switch in the navigation bar that lets visitors choose their preferred visual theme. The page currently renders only in dark mode (`#0a0a0f` background). A light theme variant will be introduced, and the user's choice will be persisted across sessions via `localStorage`. On first visit, the OS-level `prefers-color-scheme` media query determines the default.

2. **Bilingual Support (Thai / English)** — All visible text content on the page will be available in both English (EN) and Thai (TH). A language switcher will be added to the navigation bar. The selected language will be persisted via `localStorage`, defaulting to English on first visit.

The implementation must remain in vanilla HTML, CSS (CSS custom properties), and vanilla JavaScript with no external frameworks or build tools.

---

## Glossary

- **Theme_Manager**: The JavaScript module responsible for reading, applying, and persisting the active colour theme (`light` or `dark`).
- **Language_Manager**: The JavaScript module responsible for reading, applying, and persisting the active language (`en` or `th`).
- **Theme_Toggle**: The button element in the navigation bar that switches between light and dark themes.
- **Language_Switcher**: The control element in the navigation bar that switches between English and Thai.
- **Active_Theme**: The currently applied colour theme, represented as a `data-theme` attribute on the `<html>` element with value `"light"` or `"dark"`.
- **Active_Language**: The currently applied language, represented as a `data-lang` attribute on the `<html>` element with value `"en"` or `"th"`.
- **Translation_Map**: A JavaScript object keyed by language code (`en`, `th`) containing all translatable string values for the page.
- **Translatable_Element**: Any DOM element that carries a `data-i18n` attribute whose value is a key in the Translation_Map.
- **localStorage**: The browser's Web Storage API used to persist user preferences across sessions.
- **prefers-color-scheme**: A CSS/JS media feature that reflects the OS-level colour theme preference of the user.
- **CSS_Custom_Properties**: CSS variables declared on `:root` (and overridden per theme) that drive all colour values on the page.

---

## Requirements

### Requirement 1: Light Theme Colour Palette

**User Story:** As a visitor, I want a light theme option, so that I can read the page comfortably in bright environments.

#### Acceptance Criteria

1. THE Theme_Manager SHALL define a light-theme colour palette by overriding CSS_Custom_Properties (`--color-bg`, `--color-surface`, `--color-surface-2`, `--color-border`, `--color-text`, `--color-text-muted`) when `[data-theme="light"]` is set on the `<html>` element.
2. WHILE `Active_Theme` is `"light"`, THE page SHALL render `--color-bg`, `--color-surface`, `--color-surface-2`, `--color-border`, `--color-text`, and `--color-text-muted` using the light-theme CSS_Custom_Properties values defined in criterion 1.
3. WHILE `Active_Theme` is `"dark"`, THE page SHALL render `--color-bg`, `--color-surface`, `--color-surface-2`, `--color-border`, `--color-text`, and `--color-text-muted` using the existing dark-theme CSS_Custom_Properties values.
4. THE light-theme colour palette SHALL meet WCAG 2.1 AA contrast ratio (minimum 4.5:1) for all body text, button text, filter button labels, and navigation link text against their respective `--color-bg` or `--color-surface` background values.
5. THE light-theme colour palette SHALL meet WCAG 2.1 AA contrast ratio (minimum 3:1) for `--color-text-muted` text (used in card descriptions, nav links, and subtitles) against its respective background value.
6. THE light-theme values for `--color-primary`, `--color-primary-light`, and `--color-accent` SHALL each meet WCAG 2.1 AA contrast ratio (minimum 4.5:1) against the light-theme `--color-bg` and `--color-surface` values where those colours are used for text or interactive labels.

---

### Requirement 2: Theme Toggle Control

**User Story:** As a visitor, I want a theme toggle button in the navigation bar, so that I can switch between light and dark mode at any time.

#### Acceptance Criteria

1. THE Theme_Toggle SHALL be rendered as a `<button>` element inside the navigation bar, present in the DOM and not hidden via `display:none` or `visibility:hidden` on all viewport widths.
2. WHEN the Theme_Toggle is activated, THE Theme_Manager SHALL switch `Active_Theme` from `"dark"` to `"light"`, or from `"light"` to `"dark"`, by updating the `data-theme` attribute on the `<html>` element in the same event handler invocation.
3. WHEN `Active_Theme` changes to a different value, THE Theme_Toggle SHALL update its visible label or icon to reflect the new state (e.g., sun icon for light, moon icon for dark) synchronously within the same interaction.
4. WHEN `Active_Theme` is `"dark"`, THE Theme_Toggle's `aria-label` attribute SHALL be set to `"Switch to light mode"`; WHEN `Active_Theme` is `"light"`, THE Theme_Toggle's `aria-label` attribute SHALL be set to `"Switch to dark mode"`.
5. WHEN `Active_Theme` changes, THE Theme_Manager SHALL apply the new theme to the page without a full page reload.
6. IF the `data-theme` attribute on the `<html>` element contains a value other than `"light"` or `"dark"`, THEN THE Theme_Manager SHALL treat it as `"dark"` and set `Active_Theme` to `"dark"`.

---

### Requirement 3: Theme Preference Persistence

**User Story:** As a returning visitor, I want my theme preference remembered, so that I do not have to re-select it on every visit.

#### Acceptance Criteria

1. WHEN the Theme_Toggle is activated, THE Theme_Manager SHALL write the new `Active_Theme` value (`"light"` or `"dark"`) to `localStorage` under the key `"cardx-theme"`.
2. WHEN the page loads and `localStorage` contains a value for `"cardx-theme"` that is exactly `"light"` or `"dark"`, THE Theme_Manager SHALL apply that stored value as `Active_Theme` before the first paint.
3. WHEN the page loads and `localStorage` contains a value for `"cardx-theme"` that is not `"light"` or `"dark"` (corrupted or tampered), THE Theme_Manager SHALL discard the stored value and fall back to reading `prefers-color-scheme` as described in criterion 4.
4. WHEN the page loads and `localStorage` does not contain a value for `"cardx-theme"`, THE Theme_Manager SHALL read the `prefers-color-scheme` media feature: if the result is `"dark"`, set `Active_Theme` to `"dark"`; if the result is `"light"` or `"no-preference"`, set `Active_Theme` to `"light"`.
5. IF `localStorage` is unavailable (e.g., private browsing restrictions), THEN THE Theme_Manager SHALL fall back to reading `prefers-color-scheme` using the same resolution logic as criterion 4, defaulting to `"light"` if `prefers-color-scheme` is also unresolvable, without throwing an uncaught exception.

---

### Requirement 4: Language Switcher Control

**User Story:** As a Thai-speaking visitor, I want a language switcher in the navigation bar, so that I can read the page in Thai.

#### Acceptance Criteria

1. THE Language_Switcher SHALL be rendered as a control inside the navigation bar that is present in the DOM and not hidden via `display:none` or `visibility:hidden`, displaying exactly two options labelled `EN` and `TH`.
2. WHEN the Language_Switcher is activated for a language option, THE Language_Manager SHALL set the `data-lang` attribute on the `<html>` element to the corresponding language code (`"en"` or `"th"`) in the same event handler invocation.
3. WHEN `Active_Language` changes, THE Language_Manager SHALL update the `textContent` of all Translatable_Elements on the page to the strings for the new Active_Language within the same event handler invocation, without a full page reload.
4. THE Language_Switcher SHALL apply a visually distinct style (font-weight ≥ 700 or a background highlight) to the label corresponding to the currently active language, and remove that style from the inactive label.
5. WHEN `Active_Language` is `"en"`, THE `EN` button SHALL have `aria-pressed="true"` and the `TH` button SHALL have `aria-pressed="false"`; WHEN `Active_Language` is `"th"`, THE `TH` button SHALL have `aria-pressed="true"` and the `EN` button SHALL have `aria-pressed="false"`.

---

### Requirement 5: Language Preference Persistence

**User Story:** As a returning visitor, I want my language preference remembered, so that the page loads in my chosen language on every visit.

#### Acceptance Criteria

1. WHEN the Language_Switcher is activated, THE Language_Manager SHALL write the newly selected `Active_Language` value (`"en"` or `"th"`) to `localStorage` under the key `"cardx-lang"`.
2. WHEN the page loads and `localStorage` contains a value for `"cardx-lang"` that is exactly `"en"` or `"th"`, THE Language_Manager SHALL apply that stored value as `Active_Language` before the first paint.
3. WHEN the page loads and `localStorage` contains a value for `"cardx-lang"` that is not `"en"` or `"th"`, THE Language_Manager SHALL discard the stored value and set `Active_Language` to `"en"`.
4. WHEN the page loads and `localStorage` does not contain a value for `"cardx-lang"`, THE Language_Manager SHALL set `Active_Language` to `"en"`.
5. IF `localStorage` is unavailable, THEN THE Language_Manager SHALL default `Active_Language` to `"en"` without throwing an uncaught exception.

---

### Requirement 6: Translation Coverage

**User Story:** As a Thai-speaking visitor, I want all visible page text available in Thai, so that I can fully understand the content without switching to English.

#### Acceptance Criteria

1. THE Translation_Map SHALL contain both English and Thai string entries for every Translatable_Element across all page sections: navigation links and CTA button, hero badge, title, subtitle, and stats labels, logos section label, all culture card headings and body text, all benefit headings and body text, all team member names, roles, and quotes, open roles section heading and subtitle, all filter button labels, all role card titles and meta tags, the CTA banner heading and subtitle, and all footer headings and link labels; AND every visible text element in the HTML SHALL carry a `data-i18n` attribute mapping it to a key in the Translation_Map.
2. WHEN `Active_Language` is `"en"`, THE Language_Manager SHALL render all Translatable_Elements using the English strings from the Translation_Map.
3. WHEN `Active_Language` is `"th"`, THE Language_Manager SHALL render all Translatable_Elements using the Thai strings from the Translation_Map.
4. THE Translation_Map SHALL be defined as a JavaScript object in a dedicated file (`i18n.js`) or in a clearly delimited, labelled section of `main.js` that contains only translation data and no DOM manipulation logic.
5. WHEN a `data-i18n` key present on a Translatable_Element does not exist in the Translation_Map for the Active_Language but does exist for `"en"`, THE Language_Manager SHALL render the English string for that key and log a `console.warn` message identifying the missing key and language.
6. WHEN a `data-i18n` key present on a Translatable_Element does not exist in the Translation_Map for either language, THE Language_Manager SHALL render the key name itself as placeholder text and log a `console.warn` message identifying the missing key.
7. WHEN `Active_Language` changes, THE Language_Manager SHALL update the `textContent` of each Translatable_Element by reading `element.dataset.i18n` and looking up the corresponding string in the Translation_Map for the new Active_Language.

---

### Requirement 7: Navigation Bar Layout with New Controls

**User Story:** As a visitor, I want the navigation bar to remain clean and usable after the new controls are added, so that the page does not feel cluttered.

#### Acceptance Criteria

1. THE navigation bar SHALL display the Theme_Toggle and Language_Switcher alongside the existing logo, navigation links, and CTA button such that no element's bounding box overlaps another element's bounding box and no element is clipped by the viewport edge on viewports 320 px wide and above.
2. IF the viewport width is 768 px or below, THEN THE Theme_Toggle and Language_Switcher SHALL remain present in the DOM and not hidden via `display:none` or `visibility:hidden`, and SHALL be reachable via keyboard Tab navigation.
3. THE Theme_Toggle and Language_Switcher SHALL each have a minimum touch target size of 44 × 44 CSS pixels.
4. IF the viewport width is 768 px or below, THEN THE Theme_Toggle and Language_Switcher SHALL be repositioned (e.g., stacked below the logo row or placed in a condensed controls row) so that the navigation bar height does not exceed 96 px and no control overflows the viewport width.

---

### Requirement 8: No-Flash Theme Initialisation

**User Story:** As a returning visitor, I want the page to load in my saved theme immediately, so that I do not see a flash of the wrong theme on page load.

#### Acceptance Criteria

1. THE Theme_Manager initialisation script SHALL be placed in the `<head>` of the HTML document as an inline `<script>` tag, positioned after the `<link>` stylesheet tag and before the closing `</head>` tag, so that `Active_Theme` is applied synchronously before the browser renders any body content.
2. IF a visitor has a stored `Active_Theme` of `"light"` in `localStorage`, THEN THE page SHALL have `data-theme="light"` set on the `<html>` element before the browser performs its first layout and paint, such that no dark-themed background colour is rendered at any point during the page load.
