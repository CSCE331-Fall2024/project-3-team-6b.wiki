# Manager View

## Sales Reports

## Menu Item and Inventory Management

The frontend layout of the manager view update inventory and menu item management is in client/src/app/(auth)/admin/updating-inventory page.tsx. The pop up modal design is in the Modal.tsx in that same folder. The frontend actions in the table are connected to the backend controller which handles the SQL commands to interact with the AWS S3 database.

### update-inventory/page.tsx

fetchMenuItems() sets the setMenuItems useState hook by fetching the menu items from the /api/menu-items API endpoint.

handleAddItem(), handleUpdateItem(), handleRemoveItem() sets the respective setModalAction useState hook

handleSelectItem() takes in a MenuItem and sets the setSelectedItem useState hook.

handleSaveItem() takes in a Partial<MenuItem> and sends a stringified version of it to the /api/menu-items API endpoint with the proper method matching the action. 

handleTabClick() takes in a category: string and sets the setActiveTab useState hook

### server/src/controllers/menuController.ts

getAllMenuItems() - returns in res:Response a SQL union of the entree_side, drink_table, and appetizers tables in the form of an array of JSON objects consisting of name, price, and category.

getItemPrice() - takes in a Request req JSON object, does a SELECT SQL query for the retail_price, returns a res.json object containing price

getMenuItems() - returns all rows in res:Response of SQL union of the entree_side, drink_table, appetizers, free_items, and raw_items tables in the form of an array of JSON objects consisting of id, name, price, inventory, and category.

addMenuItem(), updateMenuItem(), removeMenuItem() - takes in a Request req JSON object and uses the information to perform the SQL commands INSERT INTO, UPDATE, and DELETE FROM respectively, returns the changed item as a JSON object

## Employee Management





