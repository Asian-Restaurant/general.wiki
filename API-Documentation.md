**Primary API Routes:**

1. **User Authentication**
   - **POST /auth/register**
     - **Description**: Registers a new user account.
     - **Required Parameters**: 
       - `username` (string) — User’s name.
       - `password` (string) — User’s password.
       - `email` (string) — User’s email address.
     - **Request Example**:
       ```json
       {
         "username": "newuser",
         "password": "securepassword",
         "email": "user@example.com"
       }
       ```
     - **Response Example**:
       ```json
       {
         "message": "User registered successfully."
       }
       ```

   - **POST /auth/login**
     - **Description**: Authenticates a user and issues a JWT token.
     - **Required Parameters**:
       - `username` (string) — User’s name.
       - `password` (string) — User’s password.
     - **Request Example**:
       ```json
       {
         "username": "newuser",
         "password": "securepassword"
       }
       ```
     - **Response Example**:
       ```json
       {
         "token": "jwt_token_here"
       }
       ```

2. **Reservation Routes**
   - **GET /reservations**
     - **Description**: Retrieves a list of available tables for reservation.
     - **Response Example**:
       ```json
       {
         "available_tables": [
           {"table_id": 1, "capacity": 4, "status": "available"},
           {"table_id": 2, "capacity": 2, "status": "available"}
         ]
       }
       ```

   - **POST /reservations**
     - **Description**: Books a table for a user.
     - **Required Parameters**:
       - `table_id` (number) — Table ID.
       - `date` (string, format: YYYY-MM-DD) — Reservation date.
     - **Request Example**:
       ```json
       {
         "table_id": 1,
         "date": "2024-10-25"
       }
       ```
     - **Response Example**:
       ```json
       {
         "message": "Table reserved successfully."
       }
       ```

3. **Order Routes**
   - **GET /menu**
     - **Description**: Returns the restaurant menu.
     - **Response Example**:
       ```json
       {
         "menu": [
           {"item_id": 1, "name": "Sushi", "price": 10.99},
           {"item_id": 2, "name": "Ramen", "price": 8.99}
         ]
       }
       ```

   - **POST /order**
     - **Description**: Places a new order.
     - **Required Parameters**:
       - `items` (array of objects) — List of menu item IDs and quantities.
     - **Request Example**:
       ```json
       {
         "items": [
           {"item_id": 1, "quantity": 2},
           {"item_id": 2, "quantity": 1}
         ]
       }
       ```
     - **Response Example**:
       ```json
       {
         "message": "Order placed successfully.",
         "order_id": 12345
       }
       ```