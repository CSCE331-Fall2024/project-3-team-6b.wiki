# Documentation

This documentation covers three related files involved in creating a cashier interface:
1. `client/src/app/(auth)/cashier/page.tsx`
2. `client/src/components/cashier/Checkout.tsx` (EnhancedCheckout component)
3. `client/src/components/cashier/dialog.tsx` (Dialog components)

---

## 1. `page.tsx` (Cashier Page)

**Location:** `client/src/app/(auth)/cashier/page.tsx`  
**Purpose:**  
This file defines the main Cashier Page, a protected route that:
- Validates user authentication using NextAuth.
- Fetches menu items from the server.
- Renders a checkout interface once data is loaded.
- Allows creation and updating of orders.

**Key Points:**
- Uses `useSession` from NextAuth to check if the user is signed in.
- If not signed in, shows a "Sign In" button that redirects to Google authentication.
- On successful sign-in, fetches menu items (using `fetchMenuItems`) and shows a loading state until data is ready.
- Manages state for:
  - `orders`: Array of orders
  - `menuItems`: Array of fetched menu items
  - `activeOrder`: The currently active order (if any)
  - `isLoading`: Indicates data fetching status
- Provides handlers for:
  - `handleCreateOrder()`: Creates new orders via an API call.
  - `handleUpdateOrderStatus()`: Updates the status of existing orders.
- Once loaded, renders `EnhancedCheckout` to manage the user’s current order.

**Workflow:**
1. Check session → If no session, show sign-in button.
2. If session exists, fetch menu items.
3. Display loading spinner until data retrieval completes.
4. Render `EnhancedCheckout` with the retrieved `menuItems` and order handlers.

---

## 2. `Checkout.tsx` (EnhancedCheckout Component)

**Location:** `client/src/components/cashier/Checkout.tsx`  
**Purpose:**  
The `EnhancedCheckout` component manages the entire order-building and checkout process. It lets cashiers:
- Create and manage multiple draft orders.
- Add individual items or combo meals.
- Adjust quantities, add tips, and apply splitting of bills.
- Proceed to payment, finalize the order, and submit it to the backend.

**Key Features:**
- **Draft Orders:**  
  Multiple draft orders can be maintained, allowing the cashier to toggle between different customers or orders in progress.
  
- **Item and Combo Selection:**  
  Items are added from the provided `menuItems`. Combos require selecting entrees and a side before finalizing.
  
- **State Management:**  
  Uses various `useState` hooks to track:
  - `draftOrders`: Array of current in-progress orders.
  - `activeDraftId`: Which draft is currently being edited.
  - `selectedTipPercent` & `customTipAmount`: For managing tips.
  - `selectedSplit`: For splitting the total bill into multiple parts.
  - `isComboModalOpen` & `isPaymentModalOpen`: To control modal dialogs.
  - Other states for entree selection, payment processing, and tracking completed splits.

- **Totals Calculation:**  
  Dynamically computes subtotal, tax, and tip, and can handle splitting the bill if required.

- **Dialogs and Modals:**  
  Uses dialog components (covered below) to show combo selection and payment modals.

**Workflow:**
1. **New Draft Orders:**  
   Start a new order draft at any time.
2. **Adding Items/Combos:**  
   Click on menu items to add them. If it’s a combo, open a modal to select entrees and sides.
3. **Adjusting Order Details:**  
   Modify quantities, apply a tip (percentage or custom amount), and optionally split the bill.
4. **Payment Processing:**  
   Once the order is ready, the cashier can process the payment. On success, the completed order is cleared out, and the cashier can start fresh.

---

## 3. `dialog.tsx` (Dialog Components)

**Location:** `client/src/components/cashier/dialog.tsx`  
**Purpose:**  
This file provides a set of reusable, styled dialog components built on top of Radix UI’s Dialog primitives. These are used throughout the checkout process to:
- Prompt the user to customize combos.
- Confirm payment steps.
- Possibly display other dialogs like order details in the future.

**Components:**
- **`Dialog`**: The root dialog component controlling open/close states.
- **`DialogTrigger`**: An element (e.g., button) that opens the dialog.
- **`DialogPortal`**: Handles rendering the dialog in a portal, ensuring it appears above other elements.
- **`DialogOverlay`**: A semi-transparent overlay that appears behind the dialog content.
- **`DialogContent`**: The main content container, including positioning and styling of the dialog box.
- **`DialogHeader`, `DialogTitle`, `DialogFooter`, `DialogDescription`**: Subcomponents for structuring dialog content and headings.
- **`DialogClose`**: A button to close the dialog.

**Usage:**
- Import and use `Dialog`, `DialogContent`, and other subcomponents in pages or components that need modals.
- Wrap action elements (`DialogTrigger`) around buttons to open dialogs.
- Place relevant headings, descriptions, and action buttons inside `DialogContent` for a consistent, accessible modal experience.

---

## Summary

**`page.tsx`:**  
Hosts the cashier’s main UI, checks authentication, and renders `EnhancedCheckout`.

**`Checkout.tsx` (EnhancedCheckout):**  
Manages order creation, item selection, tipping, splitting bills, and payment processing. Integrates with `dialog.tsx` for complex interactions like combo selection and payment confirmation.

**`dialog.tsx`:**  
Provides reusable dialog components for modals, ensuring a consistent look-and-feel and user experience.

Together, these files create a fully functional cashier interface, handling everything from sign-in to final payment processing. This setup can be easily extended with more menu items, additional order features, and richer UI elements as the application grows.
