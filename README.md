# 🎓 University Management System

A comprehensive microservices-based university management system built with modern web technologies. This system provides a complete solution for managing academic operations including departments, courses, schedules, grades, attendance, admissions, and more.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Technologies](#technologies)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Microservices](#microservices)
- [User Roles](#user-roles)
- [API Gateway](#api-gateway)
- [Project Structure](#project-structure)
- [Development](#development)
- [Docker Support](#docker-support)
- [Contributing](#contributing)
- [License](#license)

## 🌟 Overview

This University Management System is a full-stack application designed to streamline academic administration and enhance communication between students, teachers, and administrative staff. Built with a microservices architecture, it provides scalability, maintainability, and separation of concerns.

## ✨ Features

### 👨‍💼 Administrative Features
- **Department Management**: Create and manage academic departments
- **Specialty Management**: Define and organize specialties within departments
- **Course Management**: Manage courses, subjects, and curriculum
- **Group Management**: Organize students into groups and classes
- **Room Management**: Manage classrooms and facilities
- **User Management**: Create and manage user accounts with role-based access
- **Role Management**: Define custom roles and permissions
- **Director Assignment**: Assign department directors with specific privileges
- **Master Admissions**: Manage master's program applications and admissions
- **Specialty Assignment**: Auto-assign students to specialties based on GPA and preferences
- **Bulk Notifications**: Send targeted notifications to specific user groups
- **Task Management**: Assign and track administrative tasks

### 👨‍🏫 Teacher Features
- **Personal Dashboard**: Overview of courses, groups, and upcoming sessions
- **Schedule View**: View personal teaching schedule
- **Attendance Management**: Mark and track student attendance
- **Grade Management**: Enter and manage student grades
- **Exam Management**: Create and schedule exams
- **Group Access**: View and manage assigned student groups
- **Absence Requests**: Submit and track absence requests
- **Excuse Management**: Review and approve student absence excuses
- **Messaging**: Communicate with students and staff

### 🎓 Student Features
- **Student Dashboard**: Personalized view of academic information
- **Schedule View**: View personal class schedule
- **Attendance Tracking**: Monitor personal attendance records
- **Grade Viewing**: Access grades and academic performance
- **Specialty Selection**: Request specialty preferences
- **Master Application**: Apply for master's programs
- **Notifications**: Receive important academic notifications
- **Messaging**: Communicate with teachers and administration
- **Profile Management**: Update personal information

### 📊 Analytics & Reporting
- **Department Analytics**: Track department-level metrics
- **Attendance Reports**: Generate attendance reports
- **Grade Analysis**: Analyze grade distributions
- **Schedule Optimization**: Auto-schedule classes with conflict detection

### 💬 Communication Features
- **Real-time Notifications**: SSE-based notification system
- **Messaging System**: Internal messaging between users
- **Email Integration**: Send notifications via email
- **Notification Preferences**: Customizable notification settings

## 🏗️ Architecture

This application follows a **microservices architecture** pattern:

```
┌─────────────────┐
│   Frontend      │ (React + Vite)
│   Port: 5173    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  API Gateway    │ (Express.js)
│   Port: 5000    │ (Authentication, Rate Limiting, Routing)
└────────┬────────┘
         │
         ├─────────────────┬─────────────────┬─────────────────┐
         ▼                 ▼                 ▼                 ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ Departments  │  │ Specialties  │  │   Courses    │  │    Grades    │
│  Port: 5001  │  │  Port: 5002  │  │  Port: 5008  │  │  Port: 5010  │
└──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘
                  
         ├─────────────────┬─────────────────┬─────────────────┐
         ▼                 ▼                 ▼                 ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  Schedules   │  │  Attendance  │  │ Notifications│  │   Messaging  │
│  Port: 5011  │  │  Port: 5012  │  │  Port: 5013  │  │  Port: 5014  │
└──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘

         ├─────────────────┬─────────────────┬─────────────────┐
         ▼                 ▼                 ▼                 ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  Admissions  │  │   Students   │  │     PFE      │  │    Exams     │
│  Port: 5015  │  │  Port: 5017  │  │  Port: 5018  │  │  Port: 5021  │
└──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘

         └─────────────────┬─────────────────┬─────────────────┘
                           ▼                 ▼                 
                  ┌──────────────┐  ┌──────────────┐
                  │   Subjects   │  │    Groups    │
                  │  Port: 5003  │  │  Port: 5004  │
                  └──────────────┘  └──────────────┘
```

Each microservice is independent, has its own database schema (via Supabase), and communicates through the API Gateway.

## 🛠️ Technologies

### Frontend
- **React 18** - UI framework
- **Vite** - Build tool and dev server
- **React Router v6** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **Material-UI (MUI)** - Component library
- **Axios** - HTTP client
- **React Hook Form** - Form management
- **React Hot Toast** - Toast notifications
- **Recharts** - Charts and data visualization
- **Lucide React** - Icon library
- **jsPDF** - PDF generation

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **Supabase** - Backend as a Service (PostgreSQL database)
- **JWT (jsonwebtoken & jose)** - Authentication
- **bcryptjs** - Password hashing
- **CORS** - Cross-origin resource sharing
- **express-rate-limit** - Rate limiting
- **http-proxy-middleware** - API Gateway proxying
- **mysql2** - MySQL database driver (for legacy support)
- **dotenv** - Environment variables

### DevOps
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration
- **Nodemon** - Development hot-reload

## 📦 Prerequisites

Before running this application, ensure you have:

- **Node.js** (v18 or higher)
- **npm** (v8 or higher)
- **Supabase Account** - [Sign up at supabase.com](https://supabase.com)
- **Git** - Version control
- **Docker** (optional) - For containerized deployment
- **MySQL** (optional) - If using MySQL instead of Supabase

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd University-Management-System-main
```

### 2. Install Dependencies

#### Install Frontend Dependencies
```bash
cd frontend
npm install
cd ..
```

#### Install API Gateway Dependencies
```bash
cd microservices/api-gateway
npm install
cd ../..
```

#### Install All Microservices Dependencies
```bash
# Run this script to install dependencies for all services
cd microservices

cd service-departements && npm install && cd ..
cd service-specialites && npm install && cd ..
cd service-matieres && npm install && cd ..
cd service-groupes && npm install && cd ..
cd service-salles && npm install && cd ..
cd service-profil && npm install && cd ..
cd service-roles && npm install && cd ..
cd service-courses && npm install && cd ..
cd service-grades && npm install && cd ..
cd service-schedules && npm install && cd ..
cd service-attendance && npm install && cd ..
cd service-notifications && npm install && cd ..
cd service-messaging && npm install && cd ..
cd service-admissions && npm install && cd ..
cd service-dept-analytics && npm install && cd ..
cd service-students && npm install && cd ..
cd service-pfe && npm install && cd ..
cd service-specialty-requests && npm install && cd ..
cd service-specialty-selection && npm install && cd ..
cd service-exams && npm install && cd ..

cd ..
```

## ⚙️ Configuration

### 1. Supabase Setup

1. Create a new project on [Supabase](https://supabase.com)
2. Get your project URL and API keys from Settings > API
3. Run the database migrations found in each service's `database-migration.sql` file

### 2. Environment Variables

Create a `.env` file in the root of the `microservices` directory:

```env
# Supabase Configuration
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_KEY=your-service-key

# JWT Secret
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production

# Port Configuration (optional - defaults are set)
PORT=5000
```

### 3. API Gateway Configuration

The API Gateway requires a `.env` file in `microservices/api-gateway/`:

```env
PORT=5000
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key

# Service URLs (for Docker deployment)
DEPARTEMENTS_SERVICE_URL=http://localhost:5001
SPECIALITES_SERVICE_URL=http://localhost:5002
MATIERES_SERVICE_URL=http://localhost:5003
GROUPES_SERVICE_URL=http://localhost:5004
SALLES_SERVICE_URL=http://localhost:5005
```

### 4. Frontend Configuration

Update the API Gateway URL in `frontend/src/lib/api.js` if needed:

```javascript
const API_BASE_URL = 'http://localhost:5000/api';
```

## 🏃 Running the Application

### Option 1: Using the Batch Script (Windows)

The easiest way to start all services:

```bash
START_ALL_SERVICES.bat
```

This will open separate terminal windows for each service and the frontend.

### Option 2: Manual Start

#### Start Individual Services

**Terminal 1 - API Gateway:**
```bash
cd microservices/api-gateway
npm start
```

**Terminal 2 - Services (example):**
```bash
cd microservices/service-departements
npm start
```

Repeat for each microservice you need.

**Last Terminal - Frontend:**
```bash
cd frontend
npm run dev
```

### Option 3: Using Docker Compose

```bash
cd microservices
docker-compose up --build
```

### Access the Application

- **Frontend**: http://localhost:5173
- **API Gateway**: http://localhost:5000

### Default Credentials

After setting up the database, create an admin user through the API or use SQL:

```sql
-- Run this in your Supabase SQL editor
-- Note: You'll need to hash the password first using bcrypt
INSERT INTO users (email, password_hash, role, first_name, last_name)
VALUES ('admin@university.com', '$2a$10$...', 'admin', 'Admin', 'User');
```

## 🔧 Microservices

### Core Services

| Service | Port | Description |
|---------|------|-------------|
| **API Gateway** | 5000 | Authentication, routing, rate limiting |
| **service-departements** | 5001 | Department CRUD operations |
| **service-specialites** | 5002 | Specialty management |
| **service-matieres** | 5003 | Subject/course materials |
| **service-groupes** | 5004 | Student group management |
| **service-salles** | 5005 | Classroom and room management |
| **service-profil** | 5006 | User profile management |
| **service-roles** | 5007 | Role and permission management |
| **service-courses** | 5008 | Course management and enrollment |
| **service-grades** | 5010 | Grade recording and calculation |
| **service-schedules** | 5011 | Schedule creation and management |
| **service-attendance** | 5012 | Attendance tracking |
| **service-notifications** | 5013 | Notification system (SSE) |
| **service-messaging** | 5014 | Internal messaging |
| **service-admissions** | 5015 | Master program admissions |
| **service-dept-analytics** | 5016 | Department-level analytics |
| **service-students** | 5017 | Student academic profiles |
| **service-pfe** | 5018 | Final year project management |
| **service-specialty-requests** | 5019 | Specialty selection requests |
| **service-specialty-selection** | 5020 | Auto-assignment of specialties |
| **service-exams** | 5021 | Exam scheduling and management |

## 👥 User Roles

The system supports multiple user roles with different permissions:

- **Admin** - Full system access, user management
- **Director** - Department-level management
- **Teacher** - Course and grade management
- **Student** - View grades, attendance, schedule
- **Staff** - Administrative tasks support

## 🔒 API Gateway

The API Gateway serves as the entry point for all client requests:

### Features:
- **Authentication** - JWT-based authentication
- **Authorization** - Role-based access control
- **Rate Limiting** - Prevent API abuse
- **Request Routing** - Proxy requests to appropriate microservices
- **CORS Handling** - Cross-origin resource sharing
- **Error Handling** - Centralized error responses
- **Request Logging** - Activity logging

### Authentication Flow:
1. User logs in via `/api/auth/login`
2. API Gateway validates credentials against Supabase
3. JWT token is generated and returned
4. Client includes token in Authorization header
5. Gateway validates token for subsequent requests

## 📁 Project Structure

```
University-Management-System/
├── frontend/                      # React frontend application
│   ├── src/
│   │   ├── components/           # Reusable UI components
│   │   ├── pages/                # Page components
│   │   ├── context/              # React context providers
│   │   ├── lib/                  # Utilities and API clients
│   │   ├── services/             # API service functions
│   │   ├── App.jsx               # Main app component
│   │   └── main.jsx              # Entry point
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
│
├── microservices/                 # Backend microservices
│   ├── api-gateway/              # API Gateway service
│   │   ├── server.js             # Main server file
│   │   ├── auth-controller.js    # Authentication logic
│   │   ├── auth-middleware.js    # JWT validation
│   │   ├── db.js                 # Database connection
│   │   └── package.json
│   │
│   ├── lib/                      # Shared libraries
│   │   ├── activityLogger.js     # Activity logging utility
│   │   ├── code-generator.js     # ID generation
│   │   ├── controller-helpers.js # Common controller functions
│   │   └── validation-helpers.js # Validation utilities
│   │
│   ├── service-*/                # Individual microservices
│   │   ├── controller.js         # Business logic
│   │   ├── server.js             # Service entry point
│   │   ├── db.js                 # Database client
│   │   ├── package.json          # Dependencies
│   │   └── database-migration.sql # SQL migrations
│   │
│   └── docker-compose.yml        # Docker orchestration
│
├── START_ALL_SERVICES.bat        # Windows batch script to start all services
└── README.md                     # This file
```

## 💻 Development

### Running in Development Mode

Most services support hot-reload with nodemon:

```bash
cd microservices/service-example
npm run dev
```

Frontend with hot-reload:

```bash
cd frontend
npm run dev
```

### Code Style

- Follow ESLint configuration
- Use meaningful variable names
- Comment complex logic
- Keep functions small and focused
- Use async/await for asynchronous operations

### Adding a New Microservice

1. Create a new directory in `microservices/service-[name]`
2. Initialize with `npm init`
3. Install dependencies: `express`, `@supabase/supabase-js`, `cors`, `dotenv`
4. Create `server.js`, `controller.js`, and `db.js`
5. Define routes and business logic
6. Add database migration SQL file
7. Update API Gateway routing
8. Update `START_ALL_SERVICES.bat`
9. Document the service in this README

### Database Migrations

Each service has a `database-migration.sql` file. Run these in Supabase SQL editor:

```sql
-- Example: Run this in Supabase
-- microservices/service-departements/database-migration.sql
CREATE TABLE IF NOT EXISTS departements (
  id SERIAL PRIMARY KEY,
  code VARCHAR(50) UNIQUE NOT NULL,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);
```

## 🐳 Docker Support

### Building and Running with Docker

```bash
cd microservices
docker-compose up --build
```

### Individual Service Build

```bash
cd microservices/service-departements
docker build -t service-departements .
docker run -p 5001:5001 --env-file .env service-departements
```

### Docker Compose Services

The `docker-compose.yml` defines:
- Network configuration
- Port mappings
- Environment variables
- Service dependencies
- Restart policies

## 🧪 Testing

### Frontend Testing
```bash
cd frontend
npm test
```

### Backend Testing
```bash
cd microservices/api-gateway
npm test
```

## 📝 API Documentation

### Authentication Endpoints

**POST** `/api/auth/login`
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**POST** `/api/auth/register`
```json
{
  "email": "user@example.com",
  "password": "password123",
  "first_name": "John",
  "last_name": "Doe",
  "role": "student"
}
```

### Resource Endpoints

All CRUD operations follow RESTful conventions:
- **GET** `/api/[resource]` - List all
- **GET** `/api/[resource]/:id` - Get one
- **POST** `/api/[resource]` - Create
- **PUT** `/api/[resource]/:id` - Update
- **DELETE** `/api/[resource]/:id` - Delete

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Contribution Guidelines

- Write clear commit messages
- Add tests for new features
- Update documentation
- Follow the existing code style
- Test thoroughly before submitting

## 📄 License

This project is licensed under the ISC License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Supabase for the excellent BaaS platform
- React and Vite teams for amazing development tools
- Material-UI for beautiful components
- All contributors who helped build this system

## 📞 Support

For support, please:
- Open an issue on GitHub
- Contact the development team
- Check the documentation

## 🔮 Future Enhancements

- [ ] Mobile application (React Native)
- [ ] Advanced analytics dashboards
- [ ] AI-powered schedule optimization
- [ ] Video conferencing integration
- [ ] Document management system
- [ ] Payment and fees management
- [ ] Library management integration
- [ ] Alumni portal
- [ ] Parent portal
- [ ] Multi-language support

---

**Built with ❤️ for modern educational institutions**
