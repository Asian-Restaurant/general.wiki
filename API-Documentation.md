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
## Подробное описание маршрутов

#### 1. `/menu` - Просмотр меню
- **HTTP Метод**: GET
- **Аутентификация**: Нет
- **Описание**: Этот маршрут позволяет клиентам просматривать меню ресторана.

#### 2. `/promotions` - Просмотр акций
- **HTTP Метод**: GET
- **Аутентификация**: Нет
- **Описание**: Этот маршрут предоставляет информацию о текущих акциях.

#### 3. `/menu/categories` - Просмотр категорий меню
- **HTTP Метод**: GET
- **Аутентификация**: Нет
- **Описание**: Позволяет клиентам просматривать категории доступных блюд.

#### 4. `/menu/dish/{id}` - Просмотр деталей блюда
- **HTTP Метод**: GET
- **Аутентификация**: Нет
- **Параметры**:
  - `{id}`: ID блюда
- **Описание**: Этот маршрут предоставляет информацию о конкретном блюде по его ID.

#### 5. `/order/submit` - Подтверждение заказа
- **HTTP Метод**: POST
- **Аутентификация**: Нет
- **Описание**: Позволяет клиентам подтвердить свой заказ, отправив список блюд и контактные данные.

#### 6. `/feedback/review` - Написать отзыв
- **HTTP Метод**: POST
- **Аутентификация**: Нет
- **Описание**: Позволяет клиентам оставить отзыв о ресторане.

#### 7. `/feedback/reviews` - Просмотр отзывов
- **HTTP Метод**: GET
- **Аутентификация**: Нет
- **Описание**: Позволяет клиентам просматривать отзывы других пользователей о ресторане.

### Описание маршрутов для сотрудников

#### 1. `/orders` - Обзор всех заказов
- **HTTP Метод**: GET
- **Аутентификация**: Да
- **Описание**: Этот маршрут позволяет сотрудникам просматривать список всех заказов для отслеживания.

#### 2. `/order/dispatch/{id}` - Отправка заказа
- **HTTP Метод**: POST
- **Аутентификация**: Да
- **Параметры**:
  - `{id}`: ID заказа
- **Описание**: Позволяет сотрудникам отправить заказ клиенту.

#### 3. `/menu/dish/{id}` - Добавить блюдо
- **HTTP Метод**: POST
- **Аутентификация**: Да
- **Описание**: Сотрудники могут добавлять новое блюдо в меню, указывая его название, цену и категорию.

#### 4. `/order/update_status/{id}` - Изменить состояние заказа
- **HTTP Метод**: PUT
- **Аутентификация**: Да
- **Параметры**:
  - `{id}`: ID заказа
- **Описание**: Позволяет сотрудникам обновить статус существующего заказа.

#### 5. `/menu/update_dish/{id}` - Изменить блюдо
- **HTTP Метод**: PUT
- **Аутентификация**: Да
- **Параметры**:
  - `{id}`: ID блюда
- **Описание**: Этот маршрут позволяет сотрудникам редактировать информацию о блюде, включая название, описание и цену.

#### 6. `/menu/delete_dish/{id}` - Удалить блюдо
- **HTTP Метод**: DELETE
- **Аутентификация**: Да
- **Параметры**:
  - `{id}`: ID блюда
- **Описание**: Позволяет сотрудникам удалять блюдо из меню по его ID.


Чтобы дополнить документацию примерами запросов и ссылкой на спецификацию API, можно воспользоваться следующим шаблоном. Он подойдет для публикации на GitHub Pages или в вики вашего проекта, чтобы разработчики могли легко протестировать и понять, как использовать API.

---

## API Документация

### Описание
Этот документ предоставляет информацию о конечных точках API, их методах и примерах запросов. Полную спецификацию API можно найти в разделе документации.

### Ссылка на документацию API
Для подробной информации и интерактивного тестирования API, перейдите по ссылке на [Swagger-документацию](https://yourproject.github.io/api-docs).

---

## Примеры запросов

#### 1. Просмотр меню
**Маршрут**: `/menu`  
**Метод**: `GET`  
**Пример запроса**:
```http
GET /menu HTTP/1.1
Host: yourapi.com
```
**Описание**: Возвращает список блюд в меню.

#### 2. Подтверждение заказа
**Маршрут**: `/order/submit`  
**Метод**: `POST`  
**Пример запроса**:
```http
POST /order/submit HTTP/1.1
Host: yourapi.com
Content-Type: application/json

{
  "items": [
    {"dishId": 1, "quantity": 2},
    {"dishId": 2, "quantity": 1}
  ],
  "customerName": "Иван Иванов",
  "contactNumber": "+71234567890",
  "address": "ул. Пушкина, д. 10"
}
```
**Описание**: Подтверждает заказ с указанными блюдами и контактной информацией клиента.

#### 3. Добавление блюда (Для сотрудников)
**Маршрут**: `/menu/dish/{id}`  
**Метод**: `POST`  
**Требует аутентификации**: Да  
**Пример запроса**:
```http
POST /menu/dish HTTP/1.1
Host: yourapi.com
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "Пицца Маргарита",
  "category": "Пиццы",
  "price": 550,
  "description": "Традиционная итальянская пицца с томатами и сыром моцарелла."
}
```
**Описание**: Позволяет сотруднику добавить новое блюдо в меню.

#### 4. Изменение состояния заказа (Для сотрудников)
**Маршрут**: `/order/update_status/{id}`  
**Метод**: `PUT`  
**Требует аутентификации**: Да  
**Пример запроса**:
```http
PUT /order/update_status/123 HTTP/1.1
Host: yourapi.com
Authorization: Bearer {token}
Content-Type: application/json

{
  "status": "dispatched"
}
```
**Описание**: Обновляет статус заказа (например, "отправлен").

#### 5. Удаление блюда (Для сотрудников)
**Маршрут**: `/menu/delete_dish/{id}`  
**Метод**: `DELETE`  
**Требует аутентификации**: Да  
**Пример запроса**:
```http
DELETE /menu/delete_dish/45 HTTP/1.1
Host: yourapi.com
Authorization: Bearer {token}
```
**Описание**: Удаляет блюдо из меню по указанному ID.

Полная спецификация API, включая подробное описание всех конечных точек и полей, находится в [Swagger-документации](https://app.swaggerhub.com/apis-docs/DianaMishkova/AsianRestaurant/1.0.0#/Device/register)

