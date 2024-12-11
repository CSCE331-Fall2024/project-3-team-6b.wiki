# Accessibility Features

## Translations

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

## High Contrast and Increase Text Size


## High Contrast and Increase Text Size

### Purpose
These accessibility features are designed to improve readability and user experience for individuals with visual impairments or reading difficulties.

### Implementation
- Implemented using CSS classes in the global stylesheet
- Can be toggled through the Accessibility dropdown in the navigation bar
- Provides two key accessibility options:
  1. High Contrast Mode
  2. Increased Text Size

### High Contrast Mode
- Activates by adding `high-contrast` class to the `<html>` element
- Dramatically increases color contrast across the application
- Typically involves:
  - Inverting color schemes
  - Enhancing text-to-background contrast
  - Simplifying color palettes

**Usage:**
```typescript
// Toggle high contrast mode
document.documentElement.classList.toggle('high-contrast')
```

### Increased Text Size
- Activates by adding `text-lg` class to the `<html>` element
- Globally increases font sizes across the application
- Improves readability for users with visual challenges

**Usage:**
```typescript
// Toggle increased text size
document.documentElement.classList.toggle('text-lg')
```

### Accessibility Dropdown
- Located in the Navbar component
- Provides user-friendly controls for enabling/disabling accessibility features
- Allows immediate application of accessibility settings
- Tracks current selected options for visual feedback

---

## Screen Magnifier

### Purpose
The Screen Magnifier feature enables users to zoom in on content, making it easier to read and interact with the application for those with visual impairments.

### Key Features
- Adjustable magnification level
- Smooth scaling of entire page content
- Fixed navbar to prevent displacement during magnification
- Range slider for precise control

### Technical Implementation
- Utilizes React state management for magnification controls
- Dynamically applies CSS transforms to content
- Preserves page layout while scaling

#### Magnification Mechanism
```typescript
useEffect(() => {
  if (magnifierEnabled) {
    const content = document.querySelector('main');
    
    if (content) {
      content.style.transform = `scale(${magnification})`;
      content.style.transformOrigin = 'top left';
      content.style.transition = 'transform 0.3s ease';
      content.style.marginTop = `${(1 - magnification) * -100}px`;
    }
  } else {
    const content = document.querySelector('main');
    if (content) {
      content.style.transform = 'none';
    }
  }
}, [magnifierEnabled, magnification]);
```

### Magnification Controls
- Range input slider
- Minimum magnification: 1.5x
- Maximum magnification: 4x
- Step increments: 0.5x
- Real-time preview of magnification level

### Accessibility Benefits
- Supports users with:
  - Low vision
  - Visual impairments
  - Reading difficulties
- Provides flexible viewing options
- Maintains full application functionality

### Potential Future Enhancements
- Persist magnification settings
- Add keyboard shortcuts
- Implement smoother scaling algorithms
- Support partial screen magnification


## Screen Magnifier