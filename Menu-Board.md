# Non interactive multidisplay menu board

The menu board frontend layout is in the app/menu/page.sx file.

page.tsx pulls the menu items from utils/menuItems.ts. 

menuItems.ts has the function fetchMenuItem() which returns a MenuItem[] populatedItems. populatedItems has the 3 combos hardcoded in and then populates the rest of the menu items by fetching them from the backend. If an item is one of the standard menu items we already establish, then populatedItems will add the the MenuItem object with the picture, otherwise, it will have no picture.

2 API calls in menuItems.ts
1. /api/menu-items/all - fetches all the menu items
2. /api/menu-items/price?name={name}&category={category} - fetches the price of a certain item by name and category

Return value - populatedItems: MenuItem[]