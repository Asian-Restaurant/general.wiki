# Diagrams

## Use Case Diagram
![UseCaseDiagram](https://github.com/user-attachments/assets/0049c549-d5c1-4d72-8952-a35c46fed224)

### Use Case Scenarios
- **UC1: Browse Menu**: users can view the list of available dishes.

- **UC2: Place Order**: users can add dishes to their cart and place an order.

- **UC3: Make Reservation**: users can reserve a table for a specific date and time.

- **UC4: View Offers**: users can view current promotions and discounts.

- **UC5: Manage Menu**: admin can add, update, or remove dishes from the menu.

## Activity Diagrams
### Activity Diagram 1: Order Placement
![Activity Diagram 1: Order Placement](https://github.com/user-attachments/assets/0743f4e3-fb1e-4617-9c49-75b6279ff4f6)
### Activity Diagram 2: Reservation Process
![Activity Diagram 2: Reservation Process](https://github.com/user-attachments/assets/0c4481aa-31cd-468a-9c04-567edc49aac9)

## Class and Object Diagrams
### Class Diagram 1: User and Order
![Class Diagram 1: User and Order](https://github.com/user-attachments/assets/50d28e44-cff5-497b-a015-c3ad8ccfe9e7)
### Class Diagram 2: Menu and Dish
![Class Diagram 2: Menu and Dish](https://github.com/user-attachments/assets/3c705547-c6d6-4328-8b0d-c369e14062ec)
### Class Diagram 3: Payment
![Class Diagram 3: Payment](https://github.com/user-attachments/assets/a83d3c9b-ecb8-4250-afb2-38956259961b)
### Class Diagram 4: Reservation
![Class Diagram 4: Reservation](https://github.com/user-attachments/assets/ca9eaab1-6cc6-4767-a5d6-1ee7ece34a86)
### Class Diagram 5: Offer
![Class Diagram 5: Offer](https://github.com/user-attachments/assets/f576c5b5-7e83-4632-b7fb-6034005a1076)

## Sequence Diagrams
### Sequence Diagram 1: Order Placement
![Sequence Diagram 1: Order Placement](https://github.com/user-attachments/assets/d8e979e1-6a67-445a-ac1a-59aa933926b4)
### Sequence Diagram 2: Reservation Confirmation
![Sequence Diagram 2: Reservation Confirmation](https://github.com/user-attachments/assets/d448add7-ec2c-4d06-96b2-2b5390b621c0)
### Sequence Diagram 3: View Menu
![Sequence Diagram 3: View Menu](https://github.com/user-attachments/assets/a23aac24-ac82-4e00-8ebe-e89bc1d6ee4b)
### Sequence Diagram 4: View Offers
![Sequence Diagram 4: View Offers](https://github.com/user-attachments/assets/edb7dea5-144d-4d49-b92a-0af36d94e2fb)
### Sequence Diagram 5: Payment Processing
![Sequence Diagram 5: Payment Processing](https://github.com/user-attachments/assets/d38ba947-88d7-478a-b6aa-74b9641120f1)

## Component Diagram
![Component Diagram](https://github.com/user-attachments/assets/dc5f26e0-f092-487d-ab6b-c2eea1b675b4)

## Package Diagram
![Package Diagram](https://github.com/user-attachments/assets/295ce576-c0eb-4e87-b312-d94a60e3ae37)

## Deployment Diagram
![Deployment Diagram](https://github.com/user-attachments/assets/4b83cd76-92f5-4d93-9b7b-0c8635a3638c)

## Database Schema using Entity-Relationship Diagram (ERD)
![Database Schema (ERD)](https://github.com/user-attachments/assets/bc5d418a-1b0f-4894-8071-81423ae854c2)

## EER Diagram
![EER Diagram](https://github.com/user-attachments/assets/37952901-ef74-40d9-98f0-9d46eea209c5)


# Requirements Model and Use Case Registry

## Requirements Model

| **Актор**      | **User Story**                                                                                                           | **Use Case**                          |
|----------------|--------------------------------------------------------------------------------------------------------------------------|---------------------------------------|
| Клиент | US-1.1 Как клиент, я хочу просматривать меню ресторана, чтобы выбрать блюда.   | UC 1.1 Посмотреть меню    |
| Клиент | US-1.2 Как клиент, я хочу просматривать отзывы о еде и обслуживании, чтобы иметь представление о заведении.   | UC 1.2 Посмотреть отзывы  |
| Клиент | US-1.3 Как клиент, я хочу оставлять отзывы о еде и обслуживании, чтобы поделиться своим опытом. | UC 1.3 Оставить отзыв  |
| Клиент   | US-1.4 Как клиент, я хочу знать об акциях в заведениях, чтобы заказывать выгодно.       | UC 1.4 Посмотреть акции    |
| Клиент  | US-1.5 Как клиент, я хочу просматривать свою историю заказов, чтобы при необходимости повторить.   | UC 1.5 Посмотреть историю заказов     |
| Клиент | US-1.6 Как клиент, я хочу добавлять блюда в корзину, чтобы сделать заказ.  | UC 1.6 Добавить блюдо в корзину, UC 1.7 Сделать заказ  |
| Клиент | US-1.7 Как клиент, я хочу забронировать место в ресторане.  | UC 1.8 Забронировать место  |
| Администратор   | US-2.1 Как администратор, я хочу просматривать меню ресторана.   | UC 1.1 Посмотреть меню  |
| Администратор   | US-2.2 Как администратор ресторана, я хочу управлять меню (добавлять, изменять, удалять блюда), чтобы поддерживать актуальность предложения. | UC 2.1 Добавить блюдо, UC 2.2 Изменить блюдо, UC 2.3 Удалить блюдо |
| Администратор   | US-2.3 Как администратор, я хочу просматривать отзывы о еде и обслуживании.  | UC 1.2 Посмотреть отзывы  |
| Администратор   | US-2.4 Как администратор, я хочу просматривать список заказов, чтобы оценивать эффективность заведения по состояниям заказов. | UC 2.4 Посмотреть список заказов      |
| Администратор   | US-2.5 Как администратор, я хочу изменять состояние клиентского заказа, чтобы информировать клиента о его готовности. | UC 2.5 Посмотреть заказ, UC 2.6 Изменить состояние заказа       |
| Администратор   | US-2.6 Как администратор, я хочу подтверждать бронь, чтобы контролировать поток клиентов. | UC 2.7 Подтвердить бронь      |

## Use Case Registry

| **Актор**                       | **Use Case**                                    |
|---------------------------------|-------------------------------------------------|
| Пользователь                    | UC 0 Войти в систему                            |
| Пользователь                    | UC 0.1 Аутентификация                           |
| Пользователь                    | UC 0.2 Зарегистрироваться                       |
| Пользователь                    | UC 1.1 Посмотреть меню                          |
| Пользователь                    | UC 1.2 Посмотреть отзывы                        |
| Клиент                          | UC 1.3 Оставить отзыв                           |
| Клиент                          | UC 1.4 Посмотреть акции                         |
| Клиент                          | UC 1.5 Посмотреть историю заказов               |
| Клиент                          | UC 1.6 Добавить блюдо в корзину                 |
| Клиент                          | UC 1.7 Сделать заказ                            |
| Клиент                          | UC 1.8 Забронировать место                      |
| Администратор                   | UC 2.1 Добавить блюдо                           |
| Администратор                   | UC 2.2 Изменить блюдо                           |
| Администратор                   | UC 2.3 Удалить блюдо                            |
| Администратор                   | UC 2.4 Посмотреть список заказов                |
| Администратор                   | UC 2.5 Посмотреть заказ                         |
| Администратор                   | UC 2.6 Изменить состояние заказа                |
| Администратор                   | UC 2.7 Подтвердить бронь                        |