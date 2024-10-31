# **AsianRestaurant: Architecture Overview**

**Project Description:**
AsianRestaurant is an integrated system designed to manage restaurant menus, orders, and reservations. It comprises three main components:
- **Backend** — Server-side application that handles data processing and requests.
- **Frontend (Web)** — User interface for browsing menus, ordering food, and making reservations.
- **Mobile Application** — Mobile version of the interface, enabling interaction with the restaurant from mobile devices.

**Component Interaction:**
- **Frontend and mobile application** interact with the **backend** through REST API endpoints for operations like user registration, adding reviews, placing orders, and booking tables.
- **Backend** processes all data and manages database transactions.

**Primary Dependencies and Technologies:**
- **Backend**: Node.js, Express, MongoDB for data storage, JWT for authentication, and Docker for containerization.
- **Frontend (Web)**: Built with React for the user interface.
- **Mobile Application**: Built with React Native for cross-platform functionality.