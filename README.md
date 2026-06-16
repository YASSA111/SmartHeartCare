Here's the complete English version of the README.md file:
# 🫀 SmartHeartCare - Heart Health Management System

[![React](https://img.shields.io/badge/React-18-blue)](https://reactjs.org/)
[![.NET](https://img.shields.io/badge/.NET-8.0-purple)](https://dotnet.microsoft.com/)
[![Flask](https://img.shields.io/badge/Flask-2.0-green)](https://flask.palletsprojects.com/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-2019-red)](https://www.microsoft.com/sql-server)

**SmartHeartCare** is a comprehensive healthcare web application designed to support heart-care management for patients and doctors. The platform combines a modern web interface, a secure backend system, medical data management, blood donation coordination, and an AI-powered cardiac chatbot. The main goal is to help users take better care of their heart health, communicate with doctors, manage medical information, and receive educational AI guidance related to heart diseases and cardiac symptoms.

---

## 📋 Project Overview

SmartHeartCare is designed for three main types of users:

- **Patients**: Can register, log in, manage profile data, book doctors, add medication reminders, request or donate blood, and use the AI cardiac chatbot.
- **Doctors**: Can register or log in, access a doctor dashboard, search patient records, view patient medical data, see blood requests, and delete fulfilled blood requests.
- **Admins**: Manage secured APIs, authentication, stored medical entities, dashboard data, and communication between the frontend and AI service.

---

## 🏗️ System Architecture

The project is divided into three main parts:

1.  **Frontend**: Built with React.js. Provides all user-facing pages, navigation, forms, dashboards, and chatbot UI.
2.  **Backend**: Built with ASP.NET Core Web API. Handles authentication, authorization, patient data, doctor data, appointments, medications, dashboards, blood requests, and AI chatbot forwarding.
3.  **AI Service**: Built with Python Flask. Connects to the external Gemini AI API. The ASP.NET backend forwards chatbot requests to the Python service, which then sends them to Gemini.

### Request Flow

For most features:

React Frontend → ASP.NET Core API → Database / Python AI Service → React Frontend


For the AI chatbot specifically:


React ChatBot Page → ASP.NET /api/AiChat → Python /api/chat → Gemini API → Python → ASP.NET → React
## ✨ Key Features

### 🔐 Authentication & User Management
- JWT-based authentication
- Patient and Doctor registration
- Role-based authorization (Patient, Doctor, Admin)
- Secure login with password validation
- Automatic role-based redirection after login

### 🩺 Patient Features
- **Profile Management**: View and update personal and medical information
- **Doctor Booking**: Browse available doctors and schedule appointments
- **Medication Reminders**: Add, view, and delete medication schedules
- **Blood Donation/Request**: Submit blood donation offers or blood requests
- **View Blood Requests**: See all submitted blood requests from other users
- **AI Chatbot**: Ask heart-related questions and receive AI-powered responses
- **Educational Resources**: Access food, exercise, and medical library pages

### 👨‍⚕️ Doctor Features
- **Doctor Dashboard**: Overview with statistics and patient management
- **Patient Search**: Search for patients by name or ID
- **Patient Records**: View complete patient profiles including:
  - Basic information
  - Appointments
  - Medications
  - Vital signs
  - Medical tests
  - Health plans
- **Blood Request Management**: View all requests and delete fulfilled ones

### 🤖 AI Chatbot (HeartBeat Bot)
- Cardiac-focused AI assistant
- Supports both English and Arabic languages
- Quick prompt buttons for common cardiac topics
- Educational responses about:
  - ECG interpretation
  - Blood pressure
  - Heart failure
  - Atrial fibrillation
  - Heart attacks (STEMI/NSTEMI)
  - Nutrition and exercise
  - Emergency symptoms
- Image upload support in frontend interface
- Structured and informative AI responses

### 🩸 Blood Request System
- Submit blood donation offers or blood needs
- Specify blood group, urgency level, location, and contact details
- View all requests on the Need Blood page
- Doctors can delete fulfilled requests to keep the list clean

### 🌐 Multilingual Support
- Full English and Arabic language support
- Language switching available on all pages

### 🌓 Dark/Light Mode
- Toggle between dark and light themes
- Persistent theme preference

---

## 🛠️ Technology Stack

### Frontend
- **React.js** - UI Library
- **React Router** - Navigation
- **Axios** - HTTP requests
- **CSS3** - Styling with dark/light mode support

### Backend
- **ASP.NET Core 8.0** - Web API Framework
- **Entity Framework Core** - ORM
- **SQL Server** - Database
- **JWT** - Authentication
- **CORS** - Cross-origin resource sharing

### AI Service
- **Python 3.x** - Programming Language
- **Flask** - Web Framework
- **Flask-CORS** - Cross-origin support
- **Google Gemini API** - AI Model
- **Requests** - HTTP client



## 📁 Project Structure


SmartHeartCare/
├── SmartHeartCare frontend/          # React Frontend
│   ├── public/
│   └── src/
│       ├── components/               # Reusable components
│       ├── pages/                    # Page components
│       │   ├── Login.js
│       │   ├── Blood.js
│       │   ├── NeedBlood.js
│       │   ├── Doctors.js
│       │   ├── Reminder.js
│       │   ├── diagnostics.js       # AI Chatbot page
│       │   ├── DoctorDashboard.js
│       │   └── register.js
│       ├── App.js                    # Main routing
│       └── index.js
│
├── SmartHeartCare backend/           # ASP.NET Core Backend
│   ├── Controllers/                  # API Controllers
│   │   ├── AuthController.cs
│   │   ├── PatientsController.cs
│   │   ├── DoctorsController.cs
│   │   ├── DashboardController.cs
│   │   ├── BloodRequestsController.cs
│   │   ├── AppointmentsController.cs
│   │   ├── MedicationsController.cs
│   │   ├── VitalsController.cs
│   │   ├── MedicalTestsController.cs
│   │   ├── HealthPlansController.cs
│   │   └── AiChatController.cs
│   ├── Services/                     # Business Logic Layer
│   ├── Domain/                       # Entities and Enums
│   ├── Persistence/                  # Database Context & Migrations
│   └── Shared/                       # DTOs and Mapping Profiles
│
└── chatbot/                          # Python AI Service
    ├── server.py                     # Flask Application
    ├── app.js                        # Gemini API key & configuration
    └── requirements.txt              # Python dependencies




## 🔌 API Endpoints

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/Auth/register` | Register new user |
| POST | `/api/Auth/login` | Login user |
| GET | `/api/Auth/me` | Get current user info |
| POST | `/api/Auth/refresh-token` | Refresh JWT token |
| POST | `/api/Auth/change-password` | Change user password |

### Patients
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/Patients` | Get all patients |
| GET | `/api/Patients/me` | Get current patient profile |
| PUT | `/api/Patients/me` | Update current patient profile |
| GET | `/api/Patients/{id}` | Get patient by ID |

### Doctors
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/Doctors` | Get all doctors |
| GET | `/api/Doctors/{id}` | Get doctor by ID |
| GET | `/api/Doctors/me` | Get current doctor profile |
| PATCH | `/api/Doctors/{id}/availability` | Update doctor availability |

### Blood Requests
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/BloodRequests` | Get all blood requests |
| POST | `/api/BloodRequests` | Create blood request/donation |
| DELETE | `/api/BloodRequests/{id}` | Delete blood request (Doctor/Admin only) |

### Dashboard
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/Dashboard/patient` | Get patient dashboard data |
| GET | `/api/Dashboard/doctor` | Get doctor dashboard data |
| GET | `/api/Dashboard/doctor/patient?query=value` | Search patient for doctor |
| GET | `/api/Dashboard/admin` | Get admin dashboard data |

### AI Chatbot
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/AiChat` | Send message to AI chatbot |
| POST | `/api/chat` | Forward to Python AI service |

---

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- .NET 8.0 SDK
- Python 3.8 or higher
- SQL Server (LocalDB or full installation)
- Google Gemini API Key

### 1. Clone the Repository
 
git clone https://github.com/yourusername/SmartHeartCare.git
cd SmartHeartCare
 

### 2. Setup Backend (ASP.NET Core)
 
cd "SmartHeartCare backend"

# Restore dependencies
dotnet restore

# Update database connection string in appsettings.json
# Run migrations
dotnet ef database update

# Run the backend
dotnet run --project "Smart Heart Care\Smart Heart Care.csproj" --launch-profile http
 
Backend will run at: `http://localhost:5163`

### 3. Setup Python AI Service
 
cd chatbot

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the service
python server.py
 
Python service will run at: `http://localhost:5000`

### 4. Setup Frontend (React)
 
cd "SmartHeartCare frontend"

# Install dependencies
npm install

# Start the development server
npm start
 
Frontend will run at: `http://localhost:3000`

### 5. Access the Application
- **Main Application**: `http://localhost:3000`
- **AI Chatbot**: `http://localhost:3000/diagnostics`
- **Backend API**: `http://localhost:5163`
- **Python AI Service**: `http://localhost:5000`

 

## 🔒 Security Features

- **JWT Authentication**: Secure token-based authentication
- **Role-Based Authorization**: Different permissions for Patients, Doctors, and Admins
- **API Key Protection**: Gemini API key is stored server-side, not exposed to the browser
- **Password Hashing**: Passwords are hashed before storage
- **Rate Limiting**: Protection against brute force attacks on authentication endpoints
- **CORS Configuration**: Restricted cross-origin requests
- **Input Validation**: All user inputs are validated on both client and server sides

---

## 📊 Database Schema

The system includes the following main entities:

- **Users**: Authentication and basic user information
- **Patients**: Patient-specific data (extends Users)
- **Doctors**: Doctor-specific data (extends Users)
- **Appointments**: Doctor-patient appointments
- **Medications**: Patient medication reminders
- **Vitals**: Patient vital signs measurements
- **MedicalTests**: Patient test records
- **HealthPlans**: Diet and exercise plans for patients
- **BloodRequests**: Blood donation offers and requests

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is for educational purposes as a graduation project.

---

 
## 🙏 Acknowledgments

- **Google Gemini API** for providing the AI model
- **ASP.NET Core** for the robust backend framework
- **React.js** for the responsive frontend
- **Flask** for the lightweight Python service

---

## 📞 Support

For support, email [your-email@example.com] or open an issue in the repository.

---

## 🎯 Future Enhancements

- [ ] Mobile application (React Native)
- [ ] Real-time notifications
- [ ] Video consultation integration
- [ ] IoT device integration (heart rate monitors, smartwatches)
- [ ] Advanced analytics and reporting
- [ ] Machine learning for risk prediction
- [ ] Patient communication system
- [ ] Prescription management
- [ ] Payment integration

---

## 📝 Conclusion

SmartHeartCare is a complete heart-health management platform that combines patient services, doctor tools, blood donation coordination, medication management, appointment booking, and AI-based cardiac assistance. The frontend provides an interactive multilingual user experience, the backend manages authentication and medical data securely, and the Python AI service connects the application to Gemini for advanced medical chatbot responses.

The system supports both patients and doctors, allowing patients to manage their health and doctors to monitor patient data and respond to urgent needs such as blood requests. This comprehensive approach makes SmartHeartCare a valuable tool for improving heart health management.
```

This README provides a complete, professional overview of the SmartHeartCare project in English, covering all aspects including installation, features, architecture, API endpoints, and more.
