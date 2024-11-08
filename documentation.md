# Welcome to the RentItOut-Project Wiki!
Welcome to the RentItOut project! This wiki will provide an overview of the application's functionality, Architecture, database models, routes, libraries, and tools.


# Table of Contents
1. [Overview](https://github.com/Walaessam27/RentItOut-Project/wiki#1-overview)
2. [Architecture](https://github.com/Walaessam27/RentItOut-Project/wiki#2-architecture)
3. [Libraries](https://github.com/Walaessam27/RentItOut-Project/wiki#3-libraries)
4. [Tools](https://github.com/Walaessam27/RentItOut-Project/wiki#4-tools)

# 1. Overview
In this project, you will develop a backend API for RentItOut, a platform where users can rent out everyday items they own but don't use frequently, such as tools, sports equipment, electronics, party supplies, and more. The goal is to create a circular economy that encourages sharing and reduces the need for people to purchase items they only need occasionally.

# 2. Architecture
This project employs a RESTful API architecture with a layered structure to support modularity, security, and scalability. The architecture follows the Model-View-Controller (MVC) pattern to separate concerns, making the codebase organized and manageable as the project grows.
Layers and Components
## Server Layer (index.js)
This layer is implemented in Node.js with Express.js for handling HTTP requests and defining routes. The server is responsible for processing incoming requests, interacting with the database, and giving a response.

### Components:
Routing Layer: Maps each request URL to the appropriate controller function.
Controllers: Receive requests from routes, process the data, interact with the database through models, and send responses back.
Middleware: This is used for authentication, authorization, logging, and error handling.

## Data Access Layer (Models)
This layer handles data operations and database interactions. The project uses Sequelize ORM to define models and manage database tables in MySQL.
Models define data structures and relationships (such as User, Item, Rental).
Sequelize queries abstract direct SQL commands, making it easier to manage complex CRUD operations in the database.

## Database Layer (PostgreSQL)
PostgreSQL Database stores all persistent data, such as user information, rental items, and transaction details.
Relationships are defined between tables (e.g., Users, Items, Rentals), allowing for efficient data retrieval and management.

## Main Features 
### User Authentication:
User registration, login, and profile management use JWT for authentication.
bcryptjs is employed to hash passwords before saving them to the database.
### Item and User Management:
Users can list, view, and manage their items.
Users can only modify or delete items they own.
### External API Integration:
For features requiring external data or services, Axios are used to make HTTP requests to these APIs.
### Environment Management:
dotenv keeps sensitive data (such as JWT secrets, and database credentials) secure by loading them as environment variables.

## Error Handling and Logging
Errors are handled through custom middleware functions that standardize error responses and prevent leaking server information to the client.
Logging can be implemented using libraries.

## Additional Features
### Business Logic
* Rental Confirmation: When a rental is confirmed, the user receives an email with details. The item's owner is also notified of the confirmation.

* Item Quantity Management: When a rental is created, the system checks if there is sufficient stock available for the rental and updates the quantity accordingly.

* Security Fees: Security deposits and damage fees are tracked separately for each rental, allowing flexibility for charges like damage protection.
### Security Features
* Password Hashing: The system uses bcryptjs to hash passwords before storing them, ensuring user credentials are not stored in plain text.

* JWT Authentication: Only authenticated users with a valid JWT token can access or modify certain routes like creating and deleting items or rentals.

* Data Integrity: Items and rentals are linked via foreign keys to maintain referential integrity in the database.

## Folder Structure

***

RentItOut Project/

1.├── controllers/

│   ├── authcon.js
│   ├── itemcon.js
│   └── searchcon.js
│   └── RatingController.js
│   └── locationtroller.js

2.├── routes/

│   ├── auth.js
│   ├── items.js
│   ├── payment.js
│   ├── rental.js
│   ├── search.js
│   ├── security.js
│   ├── locationRoutes.js
│   └── RatingRoutes.js

3.├── models/

│   ├── index.js
│   ├── items.js
│   ├── payment.js
│   ├── rental.js
│   ├── review.js
│   ├── Security.js
│   └── user.js

4.├── middlewares/

│   ├── authMid.js
│   ├── authMiddleware.js
│   └── requiresAuth.js

5.├── db.js

6.├── index.js

7.├── rehashpass.js

8.├── tables.sql

9.└── .env
***

***


# 3. Libraries
## Express.js:
Express.js is used as the web application framework to handle routing, middleware, and HTTP requests. It's lightweight, fast, and well-suited for building APIs with Node.js. The middleware ecosystem simplifies handling requests and responses.
## Sequelize:
ORM for Node.js, enabling you to define database models, and relationships, and handle queries in a SQL database.
## bcryptjs:
Used for hashing user passwords to ensure that passwords are stored securely in the database.
## JSON web token (JWT):
JSON web token is used for generating and verifying JSON web tokens (JWT) for user authentication. It provides secure authentication and authorization mechanisms, essential for protecting API endpoints.
## dotenv:
Manages environment variables, allowing secure storage of sensitive data such as API keys, database credentials, and JWT secrets.
## axios:
Used for making HTTP requests, especially when calling external APIs or services.

# 4. Tools
## SQL Database (PostgreSQL):
Database for storing users, items, rentals, payments, and security-related data.
Managed using Sequelize as an ORM for handling SQL database operations within Node.js.
## Node.js:
The primary runtime environment for building the backend API.
Executes JavaScript code on the server.
## Visual Studio Code (VS Code):
The main development environment, especially with extensions for Node.js, REST client, Git, etc.
## GitHub:
Version control platform for managing project repositories, branches, and collaborative work.
## Postman:
Postman is used to test and document APIs. It facilitates API testing, debugging, and documentation and allows for easy creation and sharing of API collections for collaborative development.




