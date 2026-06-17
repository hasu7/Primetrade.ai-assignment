🚀 Task Manager App (MERN)

A full-stack task management application built using the MERN stack with secure authentication, role-based access control, and complete CRUD functionality for managing tasks efficiently.

✨ Features
User authentication (Register / Login) using JWT
Secure password hashing with bcrypt
Create, read, update, and delete tasks (CRUD)
Task status tracking (Pending / Completed)
Role-based access control (Admin / User)
Protected routes for authenticated users
Admin privileges for managing all user tasks
Responsive UI for smooth user experience
🛠 Tech Stack
Frontend
React (Vite)
React Router DOM
Axios
Tailwind CSS
Backend
Node.js
Express.js
MongoDB
Mongoose
JSON Web Token (JWT)
bcrypt.js
📁 Project Structure
backend/
frontend/
README.md
⚙️ Installation & Setup
1. Clone the repository
git clone https://github.com/hasu7/Primetrade.ai-assignment.git
cd task-manager-app
2. Backend Setup
cd backend
npm install

Create .env file:

PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key

Run backend server:

npm run dev
3. Frontend Setup
cd frontend
npm install
npm run dev
🌐 API Endpoints
Authentication Routes
POST /api/v1/auth/register
POST /api/v1/auth/login
Task Routes (Protected)
GET    /api/v1/tasks
POST   /api/v1/tasks
PUT    /api/v1/tasks/:id
DELETE /api/v1/tasks/:id
🔐 Authentication Flow
Users register/login using credentials
Server returns JWT token on successful login
Token is stored in localStorage
Token is sent in request headers for protected routes
Middleware verifies token before granting access
🧠 Key Highlights
Secure authentication system using JWT
Role-based authorization (Admin/User)
RESTful API architecture
Modular backend structure
Clean separation of frontend and backend
Fully functional CRUD system
Production-ready project structure
🚀 Future Improvements
Task deadlines & reminders
Drag and drop task board (Kanban style)
Email notifications
Activity logs for users
Dark mode UI