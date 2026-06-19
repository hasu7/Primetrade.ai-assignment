# PrimeTrade Task Manager

A full-stack task management application built using the MERN stack. The application allows users to register, log in, and manage their personal tasks with authentication and role-based access.

---

## Features

### Backend
- User authentication with JWT
- User registration and login
- Password hashing using bcrypt
- Protected API routes
- Task CRUD operations
- MongoDB database integration
- Role-based authorization
- Environment variable configuration

### Frontend
- User registration and login
- Secure authentication flow
- Dashboard to manage tasks
- Create new tasks
- Edit existing tasks
- Delete tasks (Admin only)
- Responsive interface
- Axios API integration

---

## Tech Stack

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- bcrypt
- dotenv

### Frontend
- React
- Vite
- React Router
- Axios
- CSS

---

## Project Structure

```
primetrade-assignment
│
├── backend
│   ├── config
│   ├── controllers
│   ├── middleware
│   ├── models
│   ├── routes
│   ├── .env
│   ├── server.js
│   └── package.json
│
├── frontend
│   ├── src
│   │   ├── components
│   │   ├── pages
│   │   ├── routes
│   │   ├── services
│   │   └── App.jsx
│   ├── public
│   └── package.json
│
└── README.md
```

---

## API Endpoints

### Authentication

#### Register

```
POST /api/v1/auth/register
```

#### Login

```
POST /api/v1/auth/login
```

---

### Tasks

#### Get All Tasks

```
GET /api/v1/tasks
```

#### Create Task

```
POST /api/v1/tasks
```

#### Update Task

```
PUT /api/v1/tasks/:id
```

#### Delete Task

```
DELETE /api/v1/tasks/:id
```

> Note: Task deletion is restricted to authorized users based on their assigned role.

---

## Installation

### Clone the repository

```bash
git clone https://github.com/hasu7/Primetrade.ai-assignment.git
```

```bash
cd primetrade-assignment
```

---

## Backend Setup

Navigate to the backend directory

```bash
cd backend
```

Install dependencies

```bash
npm install
```

Create a `.env` file

```env
PORT=7000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_secret_key
```

Start the backend server

```bash
npm run dev
```

---

## Frontend Setup

Open another terminal

```bash
cd frontend
```

Install dependencies

```bash
npm install
```

Start the frontend

```bash
npm run dev
```

---

## Running the Application

Run both backend and frontend servers simultaneously.

Backend

```bash
npm run dev
```

Frontend

```bash
npm run dev
```

By default:

Backend

```
http://localhost:7000
```

Frontend

```
http://localhost:5173
```

---

## Screenshots

You can add screenshots of:

- Login Page
- Register Page
- Dashboard
- Task Creation
- Task Management

---

## Future Improvements

- Search and filtering
- Task categories
- Due dates
- Email notifications
- File attachments
- Pagination
- Unit and integration testing
- Docker support

---

## Author

Pankaj Kumar Jha