# Cashier View

## Retrieving Items from Database
The functionality for retrieving menu items from the database is in app/(auth)/admin/cashier page.tsx.  It imports the fetchMenuItems() function from utils/menuItems and calls it to retrieve the menu items from the database.

## Creating Combos
app/(auth)/admin/cashier/page.tsx also has the handleCreateOrder() function to handle the creation of orders including combos

## Checking Out
app/components/cashier/Checkout.tsx contains the functionality for adding orders to the checkout screen, and the frontend checkout box view.  It also sends orders to the backend to update the database.
app/components/cashier/dialog.tsx contains the code for a payment completed pop up.
