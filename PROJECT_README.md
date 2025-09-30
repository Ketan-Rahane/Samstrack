# Samstrack - Complete Attendance Management System

A full-stack student attendance management system with React frontend and multiple backend options (Python Django & Java Spring Boot).

## 🏗️ Project Structure

```
samstrack/
├── frontend/                    # React.js Frontend
│   ├── src/
│   │   ├── components/         # React Components
│   │   ├── App.jsx            # Main App Component
│   │   └── main.jsx           # Entry Point
│   ├── package.json
│   └── README.md
├── backend/
│   ├── python-api/            # Django REST API
│   │   └── attendance_project/
│   └── java-api/              # Spring Boot API
│       └── SAMSTRACK_API/
├── SAMSTRACK_API.postman_collection.json
└── PROJECT_README.md          # This file
```

## 🚀 Quick Start

### Frontend Setup
```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

### Backend Setup (Choose One)

#### Option 1: Python Django API
```bash
cd backend/python-api/attendance_project
pip install -r requirements.txt
python manage.py runserver 0.0.0.0:8091
```

#### Option 2: Java Spring Boot API
```bash
cd backend/java-api/SAMSTRACK_API
./mvnw spring-boot:run
```

## 📋 Features

- **Admin Dashboard**: User & subject management, attendance reports
- **Faculty Portal**: Mark attendance, view records
- **Student Portal**: View personal attendance
- **Real-time Updates**: Live attendance tracking
- **Role-based Access**: Admin, Faculty, Student roles

## 🔧 Technology Stack

**Frontend:**
- React.js + Vite
- Tailwind CSS
- React Router

**Backend Options:**
- Python: Django REST Framework
- Java: Spring Boot + JPA
- Database: SQLite/PostgreSQL

## 📡 API Endpoints

Import `SAMSTRACK_API.postman_collection.json` into Postman for complete API documentation.

**Base URL:** `http://localhost:8091`

### Key Endpoints:
- `POST /user/login-user/` - User authentication
- `GET /user/get-all-user/` - Get all users
- `POST /attendance/take-attendance/` - Mark attendance
- `GET /attendance/get-all-attendance-records/` - View records

## 🔐 Default Login

**Admin:**
- Username: admin
- Password: admin123

## 📖 Documentation

- [Frontend README](README.md) - React app setup & usage
- [Backend README](BACKEND_README.md) - API documentation
- [Postman Collection](SAMSTRACK_API.postman_collection.json) - API testing

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/new-feature`)
3. Commit changes (`git commit -m 'Add new feature'`)
4. Push to branch (`git push origin feature/new-feature`)
5. Create Pull Request

## 📄 License

MIT License - see LICENSE file for details.