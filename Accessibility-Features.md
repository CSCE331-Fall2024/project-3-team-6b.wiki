# Accessibility Features

## Translations## Translations

This section documents the files and components related to the language translation functionality, including a language selector, Google Translate integration, and custom translation management via a `LanguageProvider`. These features work together to provide multilingual support throughout the application.

---

### File: `LanguageSelector.tsx`

**Location:** `client/src/components/cashier/LanguageSelector.tsx` (or a similar path depending on the project structure)

**Purpose:**  
Renders a clickable language selection component with an icon. Integrates with `GoogleTranslate` to provide a dropdown for language translation functionality.

**Key Points:**
- Uses a `Globe` icon to visually indicate language or location settings.
- Wraps `GoogleTranslate` for on-demand translation of the page’s contents.
- Styled as a small, interactive UI element, encouraging users to choose their preferred language.

**How It Works:**
1. Displays a globe icon and the embedded Google Translate dropdown.
2. Users can click on the displayed element to open the Google Translate menu and select a language.
3. The component enhances user experience by placing translation tools directly within the UI.

---

### File: `GoogleTranslate.tsx`

**Location:** `client/src/components/cashier/GoogleTranslate.tsx` (or similar)

**Purpose:**  
Embeds Google’s Translate widget into the application, enabling on-the-fly machine translation of text content.

**Key Points:**
- Loads the Google Translate script only once and initializes the `googleTranslateElement`.
- Supported languages include English, Spanish, Vietnamese, Chinese (Simplified/Traditional), Japanese, Korean, Thai, French, German, Italian, Russian, Arabic, Hindi, Filipino, and more.
- Applies custom styling to the Google Translate dropdown to blend with the app’s design.

**How It Works:**
1. Checks if Google Translate is already initialized before loading.
2. Appends the translate script if not present.
3. Once loaded, `googleTranslateElementInit` sets up the translation widget.
4. Users can select a language from the dropdown, translating the page dynamically.

---

### File: `LanguageContext.tsx` (and `LanguageProvider`)

**Location:** `client/src/context/LanguageContext.tsx` (or similar)

**Purpose:**  
Provides a custom context and provider for handling manual translations (not solely reliant on Google Translate), managing:
- The currently selected language.
- RTL (right-to-left) layout considerations.
- A `translate` function for predefined local translations.

**Key Points:**
- Maintains `currentLanguage` state, defaulting to 'en'.
- Offers a `translate` function to lookup localized strings from a `translations` object.
- Adjusts HTML `lang` and `dir` attributes to ensure semantic correctness and proper layout direction.
- Enables a consistent approach to language handling for UI labels and system messages.

**How It Works:**
1. Wrap the entire app with `LanguageProvider` to access `useLanguage` anywhere.
2. `setLanguage` updates the current language and HTML attributes.
3. Components call `translate(key)` to get localized strings.
4. If a key or language is missing, falls back to the original key.

---

### Interaction Between Components

1. **LanguageProvider**:  
   Centralizes language state and translation functions for static UI elements.

2. **GoogleTranslate**:  
   Adds a machine translation layer, allowing users to translate dynamic or user-generated content beyond the preset dictionary.

3. **LanguageSelector**:  
   Provides a user-friendly interface to trigger `GoogleTranslate`, combining both curated and machine-driven translations.

---

### Use Cases

- **Local UI Translations:**  
  Use `LanguageProvider` and `translate(key)` for predefined translations of menus, labels, and buttons.

- **Full-page Translation:**  
  Rely on `GoogleTranslate` for user-triggered, on-the-fly translation of all page content.

- **Combined Approach:**  
  Employ both methods for a comprehensive multilingual strategy—static strings via `LanguageContext` and dynamic content via Google Translate.

---

### Future Enhancements

- **Add More Languages:**  
  Extend the `translations` object for more locales.

- **Dynamic Language Switching Controls:**  
  Incorporate dropdowns or flags for user-friendly language switching.

- **Performance Optimization:**  
  Preload scripts or use caching to ensure smooth translation experiences.

---

## High Contrast

## Increase Text Size

## Screen Magnifier