# Personal Budget API

This is a simple RESTful API built with Node.js and Express for managing personal budgets, categories, and transactions. It includes JWT-based authentication and user-specific data handling.

## Features

- User registration and login with JWT authentication
- CRUD operations for budgets, categories, and transactions
- Auth middleware to protect user-specific routes
- MongoDB/Mongoose for data persistence

## Endpoints Overview

### Auth

- `POST /auth/register` - Register a new user
- `POST /auth/login` - Login and receive JWT token
- `GET /auth/me` - Get current authenticated user

### Categories

- `GET /categories/` - Get all user categories
- `POST /categories/` - Add new category
- `DELETE /categories/:id` - Delete category by ID

### Budgets

- `GET /budgets/?month=YYYY-MM` - Get budgets for a specific month
- `POST /budgets/` - Set or update a budget
- `PUT /budgets/:id` - Update budget by ID
- `DELETE /budgets/:id` - Delete budget by ID

### Transactions

- `GET /transactions/` - Get all user transactions
- `POST /transactions/` - Add a transaction
- `PUT /transactions/:id` - Update transaction by ID
- `DELETE /transactions/:id` - Delete transaction by ID

## Technologies Used

- Node.js + Express
- MongoDB + Mongoose
- JWT for authentication
- dotenv for environment config

## Getting Started

1. Clone the repository
2. Run `npm install`
3. Create a `.env` file with your `JWT_SECRET` and MongoDB connection string
4. Run with `npm start` or `nodemon`

## Folder Structure

- `models/` - Mongoose schemas
- `routes/` - Express routes (auth, budgets, categories, transactions)
- `middleware/` - Authentication logic

## Screenshots

### 🔻 Screenshot 1 - Dashboard Example
![Registration](Screenshots/DashBoard.png)

### 🔻 Screenshot 2 - Budget Overview
![Budgets](Screenshots/Budget.png)

### 🔻 Screenshot 3 - Category Management
![Categories](Screenshots/Categories.png)

### 🔻 Screenshot 4 - Transaction History
![Transactions](Screenshots/Transaction.png)

---

**Note:** All data is scoped to the authenticated user. You must include a valid JWT token in the `Authorization: Bearer <token>` header for protected routes.
