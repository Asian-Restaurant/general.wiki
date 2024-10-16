# Colours

**Domain Event - orange**
An event that occurs in the business process. Written in past tense.

**User/Actor - light yellow**
A person who executes a command through a view.

**Business Process - purple**
Processes a command according to business rules and logic. Creates one or more domain events.

**Command - blue**
A command executed by a user through a view on an aggregate that results in the creation of a domain event.

**Aggregate - yellow**
Cluster of domain objects that can be treated as a single unit.

**External System - pink**
A third-party service provider such as a payment gateway or shipping company.

**View / Read Model - light green**
A view that users interact with to carry out a task in the system.

**Question Marks / Risks - red**
Use red Post-Its for unclear topics or questions that arise during the session.

## Description

## Step 1: Collect Domain Events

This step captures the events that occur in the business process:

Customer logs into the application: Beginning interaction with the system.
Customer browses the menu: Explores available dishes.
Customer adds dishes to cart: Selecting and adding items to cart.
Customer places an order: Proceeding to the checkout process.
Order is transmitted to server: Sending order data to server for processing.
Server processes the order: Internal logic of order processing.
The application informs the customer about the order status: Updating the customer about the order status.
Customer pays for the order: Completing the purchase process.
The application sends an order confirmation: Confirmation of successful completion of the order.

## Step 2: Refine Domain Events

This step describes the customer's actions and highlights the aggregates:

The customer opens the application: Initiating an interaction.
Customer explores the menu: Analyzes the available options.
Customer adds dishes to cart: Selecting dishes to order.
Viewing the shopping cart: (highlighted in red) Checking the selected items.
Customer finalizes the order: Finalizing the selection process.
Ordering unit: Contains the actions associated with placing an order.
Aggregate “Order processing”: Contains actions related to the transfer and processing of the order.
Payment and Confirmation: Includes the process of paying and confirming an order.

## Step 3: Track causes

Order Information Entry: The customer enters data and this event is recorded as “Order Information Entered”.
Data Validation: The system validates the entered information by capturing the “Input validation completed” event.
Adding items to cart: After successful validation, the customer can add items, which is captured as a cart update event.
Sending the order to the server: After the cart is updated, the order is sent to the server for processing.
Checkout: The customer initiates the checkout process by combining offers and entering the shipping address.
Payment Method Selection: The customer selects a payment method, which is also recorded.
Payment processing: The payment is processed and upon its completion, the order is considered fulfilled.

## Step 4: Re-sorting & result

Forming groups

# Link to the Miro layout: https://miro.com/app/board/uXjVLS6ld0I=/?share_link_id=825237778788