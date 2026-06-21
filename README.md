# 🏥 MedicalCare - Outpatient Appointment Management Platform

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Build](https://img.shields.io/badge/build-passing-brightgreen.svg)
![Tech Stack](https://img.shields.io/badge/Tech%20Stack-React%2C%20SpringBoot%2C%20MySQL-blue)

A comprehensive, full-stack application built using **Spring Boot** and **React.js**. This platform is designed to make outpatient appointment scheduling, healthcare management, and patient-doctor communication seamless. It includes dedicated dashboards for **patients**, **doctors**, and **site administrators**, featuring secure user authentication, integrated payments, automated notifications, and AI chatbot support.

---

## ✨ Project Overview

- **🎯 Application Name:** MedicalCare - Outpatient Doctor Appointment System  
- **📄 Description:** A responsive, modern web application aimed at organizing outpatient medical appointments. Core capabilities include real-time tracking of doctor availability, patient history management, easy scheduling, and robust administrative controls.

---

## 🚀 Core Features

### 🧑‍⚕️ Patient Portal
- Secure registration, login, and OTP-based password recovery
- Search for doctors and book slots based on real-time availability
- View, track, and cancel upcoming appointments
- Submit reviews and feedback for doctors
- Integrated secure payment gateway (via Stripe)
- View and download medical history & billing records
- Receive automated Email and SMS updates

### 👨‍⚕️ Doctor Portal
- Setup and manage professional profile and schedule availability
- View and update the status of patient appointments
- Access past medical histories of booked patients
- Receive instant email notifications for appointment changes

### 🛠️ Administrator Panel
- Comprehensive user management (patients and doctors)
- Oversee all system appointments and operational statistics
- Manage platform-wide feedback and doctor availability
- Access advanced analytics via the Admin Dashboard

### 💬 Additional Modules
- **AI Chatbot:** An automated FAQ assistant for instant query resolution
- **Notifications:** Built-in Email and SMS alerting system
- **Live Updates:** Real-time synchronization of schedules and alerts

---

## 🧱 Technologies Used

| Category      | Technologies                                                                      |
|---------------|-------------------------------------------------------------------------------------|
| Frontend      | HTML5, CSS3, JavaScript, **React.js**, `react-chartjs-2`, **React ChatBotify**      |
| Backend       | **Java**, **Spring Boot**, RESTful Architecture                                     |
| Database      | **MySQL**, Spring Data JPA, Hibernate                                               |
| Security      | **Spring Security**, BCrypt Password Hashing, JWT Auth, CSRF Protection             |
| Payments      | **Stripe Integration API**                                                          |
| Notifications | **JavaMailSender** (Email), SMS API integration                                     |
| Unit Testing  | **JUnit**, **Mockito**                                                              |

---

## 📡 Core API Routes

### 🔐 Authentication & Users
- `POST /addUser` – Create a new user account
- `POST /loginUser` – Secure login and JWT generation
- `POST /forgot-password` – Request OTP for password reset
- `POST /reset-password` – Confirm new password

### 👨‍⚕️ Doctors
- `POST /doctor/addDoctor` – Register a doctor
- `GET /doctor/getDoctor/{id}` – Fetch specific doctor details
- `GET /doctor/getAllDoctors` – List all available doctors
- `PUT /doctor/updateDoctor` – Update profile details
- `DELETE /doctor/deleteDoctor/{id}` – Remove doctor from system

### 👥 Patients
- `POST /patient/addPatient` – Register a patient
- `GET /patient/getPatient/{id}` – Fetch specific patient details
- `GET /patient/getAllPatients` – List all registered patients
- `PUT /patient/updatePatient` – Update profile details
- `DELETE /patient/deletePatient/{id}` – Remove patient account

### 📅 Appointments
- `GET/POST/PUT/DELETE /appointments` – General appointment CRUD
- `GET /appointments/doctor` – Fetch appointments for a specific doctor
- `GET /appointments/patient` – Fetch appointments for a specific patient

### ⭐ Feedback
- `POST /feedback` – Submit new feedback
- `GET /feedback/doctor/{id}` – View feedback for a specific doctor
- `GET /feedback/patient/{id}` – View feedback from a specific patient

### 💳 Payments
- `POST /api/payment/create-checkout-session` – Initialize Stripe checkout
- `GET /api/payment/success` – Handle payment success callback

---

## 🔐 Security Posture

- Sensitive data hashed via **BCrypt**
- Stateless session management using **JSON Web Tokens (JWT)**
- Cross-Site Request Forgery (CSRF) mitigation strategies
- Strict Role-Based Access Control (RBAC) across endpoints
- Secure email-based OTP verification for sensitive account actions

---

## ⚙️ How to Run Locally

### 🧾 Requirements

- **Node.js** & **npm**
- **Java JDK 11** or higher
- **Maven**
- **MySQL Database Server**
- **Stripe API Keys** (for payment testing)

---

### 🔧 Installation & Execution

#### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/medicalcare-appointment-system.git
cd medicalcare-appointment-system
```

#### 2️⃣ Backend Initialization

```bash
cd backend
mvn clean install
```

Configure your database and credentials. You can update `application.properties` directly, or for better security, pass them as environment variables:

**Running with Environment Variables (PowerShell):**
```powershell
$env:DB_PASSWORD="your_db_password"
$env:STRIPE_SECRET_KEY="sk_test_..."
mvn spring-boot:run
```

**Running with Environment Variables (Mac/Linux Bash):**
```bash
DB_PASSWORD="your_db_password" STRIPE_SECRET_KEY="sk_test_..." mvn spring-boot:run
```

#### 3️⃣ Frontend Initialization

Open a new terminal window:

```bash
cd frontend
npm install
npm start
```

The application will launch on `http://localhost:3000`.

---

## 🧪 Running Tests

To execute the backend unit tests (using Mockito):

```bash
cd backend
mvn test
```

---

## 📄 License

This repository is available under the **MIT License**.  
See the [LICENSE](LICENSE) file for more details.
