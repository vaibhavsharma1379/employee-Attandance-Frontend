# HRMS Lite — Full Stack Human Resource Management System

A lightweight, production-ready HRMS web application for managing employees and tracking daily attendance. Built as a full-stack system with a REST API backend and a modern React frontend.

---

## 🔗 Live Application

* **Frontend (Web App):https://employee-attandance-frontend-5228.vercel.app/
* **Backend API:** https://hrms-backend-wu2i.onrender.com
* **Admin Panel:** https://hrms-backend-wu2i.onrender.com/admin/(username, password) (admin,admin) 

---

## 🚀 Project Overview

HRMS Lite is a simplified internal HR tool designed for essential workforce operations.

### 👤 Employee Management

* Add new employees
* View employee list
* Delete employees
* Unique Employee ID enforcement
* Email format validation
* Duplicate prevention

### 📅 Attendance Management

* Mark daily attendance (Present / Absent)
* View employee attendance history
* One record per employee per date
* Filter by date / status / employee

### 📊 Dashboard

* Total employees count
* Today’s present count
* Today’s absent count

### 🛠 Admin Panel

* Django admin interface
* Manage employees & attendance
* Search and filters

---

## 🧱 Tech Stack

### Frontend

* React (Vite)
* Tailwind CSS
* Axios
* React Router

### Backend

* Python
* Django
* Django REST Framework
* MySQL

### DevOps & Deployment

* Docker & Docker Compose
* Gunicorn
* Render (Backend Hosting)
* Vercel (Frontend Hosting)

---

## 🏗 System Architecture

```
Browser (React UI)
        ↓
Frontend (Vercel)
        ↓ API Calls
Backend (Django + Gunicorn on Render)
        ↓
MySQL Database
```

---

## ✨ Features Implemented

### ✅ Core Requirements

* RESTful API architecture
* Employee CRUD (Add, List, Delete)
* Attendance marking & records
* Required field validations
* Proper HTTP status codes
* Meaningful error responses
* Persistent database storage

### ✅ UI / UX

* Clean professional admin layout
* Responsive dashboard
* Reusable UI components
* Loading states
* Empty states
* Error handling

### ✅ Production Readiness

* Dockerized backend
* Environment-based configuration
* Static file handling
* Health check endpoint
* Seed script for demo data
* CORS configuration

### ⭐ Bonus Features

* Attendance filtering
* Dashboard statistics API
* Demo data seeding

---

## 📁 Project Structure

```
root/
 ├── backend/
 │    ├── core/
 │    ├── hrms/
 │    ├── Dockerfile
 │    ├── docker-compose.yml
 │    ├── requirements.txt
 │    └── .env.example
 │
 ├── frontend/
 │    ├── src/
 │    ├── public/
 │    ├── index.html
 │    ├── package.json
 │    ├── tailwind.config.js
 │    └── vite.config.js
 │
 └── README.md
```

---

## 🧪 API Endpoints

### Health

```
GET /health/
```

### Employees

```
GET    /api/employees/
POST   /api/employees/
DELETE /api/employees/{id}/
```

### Attendance

```
POST /api/attendance/
GET  /api/attendance/?employee_id=EMP001
GET  /api/attendance/?date=YYYY-MM-DD&status=Present
```

### Dashboard

```
GET /api/dashboard/
```

---

## 🛠 Run Backend Locally (Docker)

### 1. Setup Environment

Create `.env`

```
DEBUG=1
SECRET_KEY=dev-secret
DB_NAME=hrms
DB_USER=hrms_user
DB_PASSWORD=hrms_pass
DB_HOST=db
DB_PORT=3306
```

### 2. Start Containers

```
docker compose up --build
```

### 3. Apply Migrations

```
docker compose exec web python manage.py migrate
```

### 4. Create Admin User

```
docker compose exec web python manage.py createsuperuser
```

### 5. Seed Demo Data (Optional)

```
docker compose exec web python manage.py seed_data
```

---

## 💻 Run Frontend Locally

### 1. Install Dependencies

```
cd frontend
npm install
```

### 2. Environment Config

Create `.env.local`

```
VITE_API_BASE_URL=http://localhost:8000
```

### 3. Start Dev Server

```
npm run dev
```

Frontend: http://localhost:5173

---

## 🚀 Deployment

### Backend (Render)

* Docker Web Service
* Managed MySQL
* Gunicorn server
* Environment variables configured

### Frontend (Vercel)

* Vite auto-detected
* Build output: `dist/`
* Environment variable:

  * `VITE_API_BASE_URL=<backend-url>`

---

## 🧾 Assumptions & Limitations

* Single admin user (no auth system)
* No payroll or leave management
* Basic attendance states only
* Designed for internal/demo usage

---

## 🔮 Future Improvements

* Authentication & role-based access
* Employee edit/update
* Attendance calendar view
* CSV export & reports
* Leave management
* Email notifications

---

## 👤 Author

Vaibhav
