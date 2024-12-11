# Customer View in Menu Page

## Overview
The `MenuPage` component is a comprehensive React-based ordering interface for a restaurant menu, providing a dynamic and interactive way for customers to browse, customize, and order menu items.

## Viewing and Filtering Menu Items
Customers can explore the menu through category filters:
- **Category Buttons**: Allow filtering items by:
  - Combos
  - Entrees
  - Sides
  - Appetizers
  - Drinks
  - All Items

```typescript
const filteredItems = selectedCategory === 'all'
  ? menuItems
  : menuItems.filter(item => item.category === selectedCategory);
```

## Menu Item Interactions
### Nutrition Information
Each menu item features a nutrition information button:
- Uses a modal dialog from `@/components/cashier/dialog`
- Triggers the `NutritionPanel` component from `@/components/menu/NutritionPanel`
- Provides detailed nutritional information for each item

### Item Types
The menu supports different item types:
1. Regular Items: Can be directly added to cart
2. Combo Meals (Bowl, Plate, Bigger Plate): Require custom configuration
   - Select a side
   - Select entrees (1-3 depending on combo type)

## Order Customization
### Combo Configuration
Combo orders involve a multi-step selection process:
- Choose a combo type (Bowl, Plate, Bigger Plate)
- Select a side dish
- Select entrees based on combo type:
  - Bowl: 1 entree
  - Plate: 2 entrees
  - Bigger Plate: 3 entrees

```typescript
const handleEntreeSelect = (entree: MenuItem) => {
  if (modalItem?.name === 'Bowl' && selectedEntrees.length < 1) {
    setSelectedEntrees([entree]);
  } else if (modalItem?.name === 'Plate' && selectedEntrees.length < 2) {
    setSelectedEntrees([...selectedEntrees, entree]);
  }
  // Similar logic for Bigger Plate
};
```

## Cart Management
### Adding and Removing Items
- Add items directly or configure combo meals
- Remove items from cart with a single click
- Cart updates dynamically

```typescript
const addToCart = (item: MenuItem) => {
  if (item.category === 'combo') {
    const comboItem = {
      ...item,
      selectedSide,
      selectedEntrees,
    };
    setCartItems([...cartItems, comboItem]);
  } else {
    setCartItems([...cartItems, item]);
  }
};

const removeFromCart = (index: number) => {
  const updatedItems = [...cartItems];
  updatedItems.splice(index, 1);
  setCartItems(updatedItems);
};
```

## Order Calculation
Automatic calculation of order totals:
- Subtotal
- Tax (8.25%)
- Tip (optional, with preset and custom amounts)

```typescript
const subtotal = cartItems?.reduce((acc, item) => acc + (Number(item?.price) || 0), 0) || 0;
const tax = Number((subtotal * TAX_RATE).toFixed(2));
const tipAmount = selectedTipPercent 
  ? Number((subtotal * (selectedTipPercent / 100)).toFixed(2)) 
  : (customTipAmount ? Number(customTipAmount) : 0);
const total = Number(subtotal) + Number(tax) + Number(tipAmount);
```

## Checkout Process
### Backend Order Submission
- Sends order details to `/api/customer-orders`
- Formats cart items for backend processing
- Handles combo meals by splitting items
- Stores order details in localStorage
- Redirects to order confirmation page

```typescript
const handleCheckout = async () => {
  const formattedItems = cartItems.flatMap(item => {
    if (item.category === 'combo') {
      // Process combo items
      const entrées = item.selectedEntrees?.map(entree => ({
        menuItemId: entree.id,
        name: entree.name.toLowerCase(),
        quantity: 1,
        price: item.price / (item.selectedEntrees?.length || 1),
        category: 'entree'
      }));

      const side = item.selectedSide ? [{
        menuItemId: item.selectedSide.id,
        name: item.selectedSide.name.toLowerCase(),
        quantity: 1,
        price: 0,
        category: 'side'
      }] : [];

      return [...(entrées || []), ...side];
    }

    // Process regular items
    return {
      menuItemId: item.id,
      name: item.name.toLowerCase(),
      quantity: 1,
      price: item.price,
      category: item.category
    };
  });

  // Submit order to backend
  const response = await fetch('/api/customer-orders', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      items: formattedItems,
      subtotal,
      tax,
      tip: tipAmount,
      total
    })
  });
};
```

## Data Sourcing
### Menu Items
- Uses `fetchMenuItems()` from `/utils/menuItems`
- Retrieves menu data asynchronously on component mount
- Populates menu items state

### Nutrition Information
- Utilizes `NutritionPanel` component from `/components/menu/NutritionPanel`
- Provides detailed nutritional facts for each menu item