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

### Backend Architecture
The employee management system is built using a structured approach with three key components:

#### 1. Controller: `server/src/controllers/employeeController.ts`
Handles all database interactions for employee-related operations:

**Key Functions:**
- `getAllEmployees()`: Retrieves all employees from the database
  - Endpoint: GET `/api/employees`
  - Returns an array of employee objects with properties:
    - `employee_id`
    - `name`
    - `salary`
    - `position`

- `addEmployee()`: Adds a new employee to the database
  - Endpoint: PUT `/api/employees`
  - Requires all fields: `employee_id`, `name`, `salary`, `position`
  - Validates input to ensure all fields are present
  - Inserts new employee record and returns the created employee

- `updateEmployee()`: Updates an existing employee's information
  - Endpoint: POST `/api/employees`
  - Allows updating `salary` and `position`
  - Requires `employee_id` for identification
  - Returns the updated employee record

- `deleteEmployee()`: Removes an employee from the database
  - Endpoint: DELETE `/api/employees`
  - Requires `employee_id`
  - Deletes the specified employee record

#### 2. Routes: `server/src/routes/employees.ts`
Defines API endpoints for employee management:
- `GET /`: Fetch all employees
- `POST /`: Update employee information
- `PUT /`: Add a new employee
- `DELETE /`: Remove an employee

#### 3. Frontend: `client/src/app/(auth)/admin/employees/page.tsx`
Provides the user interface for managing employees:

**Key Features:**
- Fetch and display employees in a table
- Add new employees
- Update existing employee information
- Remove employees
- Modal-based interactions for CRUD operations

**State Management:**
- `Employees`: Stores the list of employees
- `loading`: Tracks data fetching status
- `error`: Captures any fetch errors
- `modalAction`: Determines current modal context ('add', 'update', 'remove')
- `selectedItem`: Tracks the currently selected employee

**Interaction Flow:**
1. `fetchEmployees()`: Loads employee data on component mount
2. `handleAddItem()`: Opens modal for adding a new employee
3. `handleUpdateItem()`: Opens modal for updating an existing employee
4. `handleRemoveItem()`: Opens modal for removing an employee
5. `handleSelectItem()`: Allows selecting/deselecting employees in the table
6. `handleSaveItem()`: Sends CRUD operations to the backend API

### Database Considerations
- Employees stored in a `employees` table
- Uses AWS S3 as the database backend
- Supports basic CRUD operations
- Normalizes employee data (lowercase names, trimmed)

### Future Enhancements
- Implement more robust input validation
- Add search and filter capabilities
- Create detailed employee profiles
- Implement role-based access control
- Add pagination for large employee lists

### Security Notes
- Ensure proper authentication for employee management routes
- Implement input sanitization
- Use prepared statements to prevent SQL injection





