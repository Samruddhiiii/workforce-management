# Workforce Management System

A full-stack web application for managing employees, departments, attendance, tasks, and employee documents in one place.

The system has separate dashboards for Admin and Employee roles, with role-based access and a centralized database.

## Features

### Authentication
- User registration and login.
- Session-based authentication.
- Password hashing using bcrypt.
- HTTP-only cookies.
- Role-based access control.
- Protected routes for Admin and Employees.

### Employee Management
- Add, update, and manage employee details.
- View employee profiles.
- Assign employees to departments.
- Manage employee status.
- Upload profile photos.

### Department Management
- Create and manage departments.
- View department details.
- Manage employees department-wise.

### Attendance Management
- Employee check-in and check-out.
- Attendance tracking.
- Attendance photo uploads.
- Admin approval and rejection.
- Attendance remarks and working hours.

### Task Management
- Create and assign tasks to employees.
- Set task priorities.
- Track task status (Pending, In Progress, Completed).
- Set task deadlines.
- View assigned tasks.

### Document Management
- Upload employee documents.
- Categorize documents.
- Verify submitted documents.
- Approve or reject documents.
- Add verification remarks.

### Dashboard
- Separate dashboards for Admin and Employees.
- View workforce information.
- Dashboard statistics and summaries.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Styling | CSS |
| Routing | React Router DOM |
| HTTP Client | Axios |
| Backend | Node.js, Express.js |
| Database | MySQL |
| Database Driver | mysql2 |
| Authentication | Express Session, bcryptjs |
| Session Storage | express-mysql-session |
| File Uploads | Multer |
| Other Tools | Nodemon, Git |

## Project Structure

```text
workforce-management/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── routes/
│   ├── database/
│   ├── scripts/
│   ├── uploads/
│   ├── utils/
│   ├── tests/
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── layouts/
│   │   ├── pages/
│   │   │   ├── admin/
│   │   │   └── employee/
│   │   ├── services/
│   │   ├── styles/
│   │   └── utils/
│   └── package.json
│
└── README.md
```

## Installation and Setup

### Prerequisites

- Node.js
- MySQL 8.0
- npm
- Git

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd workforce-management
```

### 2. Database Setup

Start your MySQL server and navigate to the backend directory.

```bash
cd backend
```

Import the database schema:

```bash
mysql -u root -p < database/schema.sql
```

This will create the required database and tables.

### 3. Backend Setup

Create a `.env` file inside the backend directory.

```env
NODE_ENV=development
PORT=5000

DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=workforce_management

SESSION_SECRET=your_session_secret
CLIENT_URL=http://localhost:5173
```

Install dependencies:

```bash
npm install
```

Test the database connection:

```bash
npm run test-db
```

Start the backend server:

```bash
npm run dev
```

Backend URL: `http://localhost:5000`

### 4. Frontend Setup

Open another terminal and navigate to the frontend directory.

```bash
cd frontend
```

Create a `.env` file:

```env
VITE_API_URL=http://localhost:5000/api
```

Install dependencies:

```bash
npm install
```

Start the frontend:

```bash
npm run dev
```

Frontend URL: `http://localhost:5173`

## API Endpoints

| Module | Endpoint |
|---|---|
| Authentication | `/api/auth` |
| Departments | `/api/departments` |
| Employees | `/api/employees` |
| Attendance | `/api/attendance` |
| Tasks | `/api/tasks` |
| Documents | `/api/documents` |
| Dashboard | `/api/dashboard` |
| Files | `/api/files` |

Health check: `GET /api/health`

## Database

The project uses MySQL as its relational database.

Main tables include:

- `users` – Stores user credentials and roles.
- `employees` – Stores employee information.
- `departments` – Stores department details.
- `attendance` – Stores attendance records.
- `tasks` – Stores employee tasks.
- `employee_documents` – Stores employee document details.
- `sessions` – Stores user sessions.

The database uses primary keys, foreign keys, and relational constraints to maintain data consistency.

## Security

- Password hashing with bcrypt.
- Session-based authentication.
- HTTP-only cookies.
- Role-based access control.
- CORS configuration.
- Centralized error handling.
- File upload handling using Multer.

## Testing

The backend contains API test scripts for authentication, employee management, departments, attendance, tasks, and documents.

Tests can be executed using Git Bash or another compatible shell.

