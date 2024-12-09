# Nutrition Info Page

This page displays detailed nutritional information for menu items, allowing customers to make informed dietary choices. It provides a dedicated dialog interface accessible from the main menu grid, offering a convenient way for users to review each item’s serving size, calories, macronutrients, and allergen warnings.

---

## Key Components

### MenuGrid Component (`MenuGrid.tsx`)

**Purpose:**  
- Renders a grid of menu items.
- Provides a nutrition info button (info icon) for each applicable item.
- Opens a dialog containing detailed nutritional information when the info button is clicked.

**How It Works:**
1. **Menu Items:**  
   The component expects an array of `MenuItem` objects. Each `MenuItem` includes details like `id`, `name`, `imageUrl`, `price`, `description`, and `available`.
   
2. **Nutritional Dialog Trigger:**  
   Each menu item, except for certain combos or items without nutritional data, includes an info button. When clicked, it opens a dialog containing the `NutritionPanel` for that item.
   
3. **Nutrition Mapping:**  
   The `nutritionIdMap` and `normalizeName` functions ensure that an item’s human-readable name or ID matches one of the predefined keys in `nutritionData`. This mapping links menu items to their respective nutritional information objects.

### NutritionPanel Component

**Location:**  
Defined inline within `MenuGrid.tsx` in the provided code snippet, or in the separate file provided at the end.

**Purpose:**  
- Displays the nutritional breakdown of a selected menu item.
- Lists serving size, calories, fats, cholesterol, sodium, carbohydrates, sugars, protein, and allergens.
- If the item’s nutrition data cannot be found, it displays a fallback message.

**Key Details:**
- **Dynamic Lookup:**  
  The component uses the normalized `itemName` to find the corresponding `NutritionInfo` entry in `nutritionData`.
  
- **Nutrient Fields:**  
  It shows all the main macronutrients, as well as micronutrient details like sodium.  
  Units are appended (e.g., "g" for grams, "mg" for milligrams, "kcal" for calories).
  
- **Allergens:**  
  If present, allergens are highlighted in a warning to alert users with dietary restrictions.

**Fallback Scenario:**
- If no nutritional info is found for the given item, a message informs users that this data is unavailable, prompting them to contact support if needed.

---

## Data Structures

### MenuItem
```typescript
interface MenuItem {
  id: string;
  name: string;
  imageUrl: string;
  price: number;
  description: string;
  available: boolean;
  category?: string;
}
