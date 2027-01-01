# TaskFlow – Full-Stack Task & Project Management Application

A modern task management platform built to organize daily activities, manage projects, track progress, and improve productivity.

TaskFlow is a full-stack web application developed using React.js, Node.js, Express.js, and PostgreSQL. It provides users with a centralized workspace to create, manage, prioritize, and monitor their tasks.

## 1. Project Overview

TaskFlow aims to provide a simple yet powerful task management experience with an intuitive dashboard and a structured backend architecture.

Users will be able to:
- Register and securely log in.
- Create and manage personal tasks.
- Organize tasks based on status and priority.
- Set deadlines and track progress.
- Search, filter, and sort tasks.
- Monitor productivity through dashboard statistics.

**Project Type:** Full-Stack Web Application

**Development Approach:** Frontend + Backend + Database

**Current Status:** Development in Progress

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Vite | Frontend build tool |
| Tailwind CSS | UI styling |
| Node.js | JavaScript runtime for backend |
| Express.js | Backend framework and REST APIs |
| PostgreSQL | Relational database |
| JWT | Authentication |
| bcrypt | Password hashing |
| Postman | API testing |
| Git & GitHub | Version control |

## 3. Application Architecture

TaskFlow will follow a three-layer architecture.

```text
                 TASKFLOW
                    |
          +---------+---------+
          |                   |
      FRONTEND              BACKEND
          |                   |
       React.js          Node.js + Express
          |                   |
          |              REST APIs
          |                   |
          +------ HTTP -------+
                              |
                         PostgreSQL
                              |
                       Database Storage
```

### Frontend Layer
Responsible for the user interface and user interactions.

- React components
- Pages and layouts
- Forms and validation
- API communication
- Dashboard and task visualization

### Backend Layer
Responsible for application logic and data processing.

- Authentication and authorization
- REST API development
- Task management operations
- Request validation
- Error handling
- Database communication

### Database Layer
Responsible for storing application information.

- User information
- Task information
- Project information
- Task status and priority
- Creation and modification timestamps

## 4. Core Features

### A. User Authentication
- User registration.
- User login and logout.
- Secure password hashing.
- JWT-based authentication.
- Protected application routes.
- User-specific task access.

### B. Dashboard
A centralized dashboard displaying:

- Total number of tasks.
- Pending tasks.
- In-progress tasks.
- Completed tasks.
- Upcoming deadlines.
- Recent activities.

### C. Task Management (CRUD)

Users will be able to perform all four fundamental database operations:

- **Create:** Add new tasks.
- **Read:** View existing tasks.
- **Update:** Edit task details.
- **Delete:** Remove tasks.

Each task will contain:

- Task title.
- Description.
- Priority.
- Status.
- Due date.
- Creation date.
- Last updated date.

### D. Task Organization
- Pending.
- In Progress.
- Completed.
- Low, Medium and High priority.
- Task categorization.
- Deadline tracking.

### E. Search and Filtering
- Search tasks by title.
- Filter tasks by status.
- Filter tasks by priority.
- Sort tasks by creation date or deadline.

### F. User Profile
- View profile information.
- Update personal details.
- Manage account settings.

## 5. Database Design

We will initially use PostgreSQL with the following tables.

### Users Table

| Column | Description |
|---|---|
| id | Primary key |
| name | User's full name |
| email | Unique email address |
| password | Hashed password |
| created_at | Account creation timestamp |

### Tasks Table

| Column | Description |
|---|---|
| id | Primary key |
| user_id | Foreign key referencing users |
| title | Task title |
| description | Task description |
| status | Task status |
| priority | Task priority |
| due_date | Task deadline |
| created_at | Creation timestamp |
| updated_at | Last modification timestamp |

### Future Database Tables

- Projects
- Project Members
- Activity Logs

These will be introduced when we expand the application.

## 6. Backend API Structure

We will develop RESTful APIs using Express.js.

### Authentication APIs

| Method | Endpoint | Function |
|---|---|---|
| POST | /api/auth/register | Register user |
| POST | /api/auth/login | Login user |
| GET | /api/auth/me | Get current user |

### Task APIs

| Method | Endpoint | Function |
|---|---|---|
| GET | /api/tasks | Retrieve all user tasks |
| GET | /api/tasks/:id | Retrieve a specific task |
| POST | /api/tasks | Create a task |
| PUT | /api/tasks/:id | Update a task |
| DELETE | /api/tasks/:id | Delete a task |

### User APIs

| Method | Endpoint | Function |
|---|---|---|
| GET | /api/users/profile | Get user profile |
| PUT | /api/users/profile | Update user profile |

## 7. Project Folder Structure

We will maintain separate frontend and backend directories.

```text
TaskFlow/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── pages/
│       ├── layouts/
│       ├── services/
│       ├── hooks/
│       ├── context/
│       ├── utils/
│       ├── App.jsx
│       └── main.jsx
│
├── backend/
│   ├── config/
│   │   └── database.js
│   │
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── taskController.js
│   │   └── userController.js
│   │
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   └── errorMiddleware.js
│   │
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── taskRoutes.js
│   │   └── userRoutes.js
│   │
│   ├── models/
│   ├── utils/
│   ├── .env
│   ├── .env.example
│   ├── .gitignore
│   ├── package.json
│   └── server.js
│
└── README.md
```

## 8. Development Roadmap

We will develop TaskFlow in phases so that each concept is understood before moving to the next.

| Phase | Development | Status |
|---|---|---|
| 1 | Node.js fundamentals | Not Started |
| 2 | npm and JavaScript modules | Not Started |
| 3 | Express.js and backend server | Not Started |
| 4 | REST API development | Not Started |
| 5 | PostgreSQL and SQL fundamentals | Not Started |
| 6 | Backend and database integration | Not Started |
| 7 | React frontend development | Not Started |
| 8 | Frontend-backend integration | Not Started |
| 9 | Authentication and authorization | Not Started |
| 10 | Testing and debugging | Not Started |
| 11 | Deployment | Not Started |

## 9. Future Enhancements

Once the core application is working, we can introduce:

- Kanban board with drag-and-drop functionality.
- Project-based task management.
- Task collaboration and sharing.
- Notifications and deadline reminders.
- Dark and light themes.
- Productivity analytics.
- Real-time updates using Socket.IO.

These are optional extensions and won't be part of the initial MVP.

## 10. Learning Objectives

Through this project, we aim to understand:

1. How Node.js executes JavaScript outside the browser.
2. How backend servers work.
3. How Express.js handles HTTP requests and responses.
4. How REST APIs are designed and implemented.
5. How frontend applications communicate with backend servers.
6. How relational databases store and retrieve information.
7. How authentication and authorization work.
8. How to structure a maintainable full-stack application.
9. How to debug and test backend applications.
10. How to deploy a full-stack application.

## 11. Getting Started

### Prerequisites

- Node.js and npm
- Visual Studio Code
- Git
- PostgreSQL (to be installed during the database phase)

### Planned Installation

Clone the repository:

```bash
git clone <your-repository-url>
cd TaskFlow
```

Frontend setup:

```bash
cd frontend
npm install
npm run dev
```

Backend setup:

```bash
cd backend
npm install
npm run dev
```

Backend and frontend environment variables and database configuration will be documented as those features are implemented.

---

## Project Vision

TaskFlow is not just a task management application. It is a practical full-stack development project designed to demonstrate how modern web applications are structured, developed, and connected.

The focus is on building a functional, maintainable application while understanding the complete development process, from writing the first line of backend code to deploying the final product.