# Secure Connect and Communication Platform

## Project Information

| Detail | Information |
|---|---|
| Project Title | Secure Connect and Communication Platform |
| Student Name | Alaysha Gupta |
| Roll Number | 2501010113 |
| Course | Web Development III |
| Assignment | Lab Assignment 4 |
| Project Type | Backend Development Project |

---

## 1. Introduction

The Secure Connect and Communication Platform is a backend application developed using Node.js and Express.js. It provides secure user authentication, private note management, role-based access control, and real-time communication.

The application integrates MongoDB for data storage, JSON Web Tokens (JWT) for authentication, bcrypt for password hashing, and Socket.IO for real-time messaging.

## 2. Problem Statement

Modern web applications require secure authentication, controlled access to user data, and reliable communication features.

This project addresses these requirements by implementing:

- Secure user registration and login.
- Password encryption using bcrypt.
- Token-based authentication.
- Private user-specific notes management.
- Role-based access control.
- Real-time messaging.
- Event-driven functionality.

## 3. Objectives

- Implement secure authentication and authorization.
- Protect application routes using JWT.
- Store user information and notes in MongoDB.
- Ensure users can access only their own notes.
- Implement CRUD operations for notes.
- Enable real-time communication using Socket.IO.
- Demonstrate role-based access control.
- Manage application configuration using environment variables.

## 4. Features

### 4.1 User Authentication
- User registration and login.
- Password hashing using bcrypt.
- JWT token generation.
- Protected profile endpoint.
- Authentication middleware.

### 4.2 Notes Management
- Create notes.
- View personal notes.
- Update existing notes.
- Delete notes.
- User-specific data protection.

### 4.3 Role-Based Access Control
- User and administrator roles.
- Restricted administrator endpoint.
- Authorization middleware.
- Protected access to user information.

### 4.4 Real-Time Communication
- Real-time messaging using Socket.IO.
- Multiple users can communicate simultaneously.
- JWT-based socket authentication.
- Connection and disconnection handling.

### 4.5 Event-Driven Functionality
- Node.js EventEmitter integration.
- User registration events.
- Note creation events.

### 4.6 Security
- Password hashing.
- JWT-based authentication.
- Protected API routes.
- Environment variable configuration.
- Centralized error handling.

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | Backend runtime environment |
| Express.js | Backend framework |
| MongoDB | Database |
| MongoDB Driver | Database connectivity |
| JavaScript | Application programming |
| bcrypt | Password hashing |
| JSON Web Token | Authentication |
| Socket.IO | Real-time communication |
| dotenv | Environment configuration |
| Postman | API testing |

## 6. Project Structure

```text
web-dev-assignment-4/
│
├── config/
│   └── db.js
│
├── events/
│   └── eventEmitter.js
│
├── middleware/
│   ├── authMiddleware.js
│   └── roleMiddleware.js
│
├── models/
│   ├── userModel.js
│   └── noteModel.js
│
├── public/
│   └── chat.html
│
├── routes/
│   ├── authRoutes.js
│   └── noteRoutes.js
│
├── socket/
│   └── chat.js
│
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
├── README.md
└── server.js
```

## 7. Prerequisites

Before running the application, ensure that the following are installed:

- Node.js (version 18 or newer).
- npm (Node Package Manager).
- MongoDB Community Server or MongoDB Atlas.
- Postman for API testing.
- Visual Studio Code (recommended).

## 8. Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/alayshagupta07/web-dev-3-assignment-4-.git
```

### Step 2: Navigate to the Project Directory

```bash
cd web-dev-assignment-4
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Configure Environment Variables

Create a `.env` file in the root directory.

Use the following configuration:

```env
PORT=3000
JWT_SECRET=your_secure_secret_key
JWT_EXPIRES_IN=1h
MONGO_URI=mongodb://127.0.0.1:27017
DB_NAME=secure_connect_db
```

Update the JWT secret with a strong private value.

Ensure MongoDB is running before starting the application.

**Important:** Never upload your actual `.env` file or private credentials to a public repository.

## 9. Running the Application

Start the backend server using:

```bash
npm start
```

Expected console output:

```text
MongoDB connected: secure_connect_db
Server running at http://localhost:3000
```

The backend API will be available at:

```text
http://localhost:3000
```

The chat interface can be accessed at:

```text
http://localhost:3000/chat.html
```

## 10. API Documentation

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| POST | `/api/auth/signup` | No | Register a user |
| POST | `/api/auth/login` | No | Authenticate a user |
| GET | `/api/auth/profile` | JWT | Get user profile |
| GET | `/api/auth/admin/users` | Admin JWT | View all users |
| POST | `/api/notes` | JWT | Create a note |
| GET | `/api/notes` | JWT | Retrieve personal notes |
| PUT | `/api/notes/:id` | JWT | Update a note |
| DELETE | `/api/notes/:id` | JWT | Delete a note |

### Authentication Header

Protected endpoints require the following HTTP header:

```text
Authorization: Bearer <your_token>
```

## 11. Sample API Requests

### User Registration

**POST** `/api/auth/signup`

```json
{
  "username": "student",
  "email": "student@example.com",
  "password": "secure123"
}
```

### User Login

**POST** `/api/auth/login`

```json
{
  "email": "student@example.com",
  "password": "secure123"
}
```

### Create a Note

**POST** `/api/notes`

```json
{
  "title": "Assignment Notes",
  "content": "Complete the backend development assignment."
}
```

### Update a Note

**PUT** `/api/notes/:id`

```json
{
  "title": "Updated Assignment Notes"
}
```

## 12. Testing

The application can be tested using Postman.

The following functionalities should be tested:

1. User registration.
2. User login and JWT generation.
3. Accessing the protected profile endpoint.
4. Creating a new note.
5. Retrieving personal notes.
6. Updating an existing note.
7. Deleting a note.
8. Testing unauthorized access.
9. Testing administrator access.
10. Testing real-time communication through multiple browser windows.
11. Testing socket authentication.
12. Verifying event-driven functionality.

## 13. Database

MongoDB is used as the database for storing application information.

The application uses the following collections:

- `users` – Stores user account information and roles.
- `notes` – Stores user-created notes.

The database connection is configured through environment variables.

## 14. Security Implementation

The application incorporates multiple security mechanisms:

- bcrypt password hashing.
- JWT-based authentication.
- Protected API endpoints.
- Role-based authorization.
- User-specific notes access.
- Environment-based secret management.
- Socket connection authentication.
- Centralized error handling.

## 15. Conclusion

The Secure Connect and Communication Platform demonstrates the implementation of important backend development concepts using Node.js, Express.js, MongoDB, and Socket.IO.

It combines secure authentication, database management, CRUD operations, role-based access control, event-driven programming, and real-time communication into a single backend application.

The project provides practical implementation of backend development and web application security concepts.

---

**Developed By: Alaysha Gupta**

**Roll Number: 2501010113**