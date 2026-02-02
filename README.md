# MediCore – Secure Healthcare Backend Platform

## 📌 Overview
MediCore is a backend healthcare management system designed to securely handle
user authentication, appointment scheduling, and role-based access control.
The application follows a layered architecture and exposes RESTful APIs for
scalable integration.

## 🎯 Key Features
- User authentication using JWT
- Role-based access control (Admin, Doctor, Patient)
- Appointment scheduling and management
- Secure RESTful APIs
- Centralized exception handling

## 🛠️ Tech Stack
- Java
- Spring Boot
- Spring Security
- Hibernate & JPA
- MySQL
- Maven
- Postman

## 🏗️ Architecture
- Controller Layer – Handles API requests
- Service Layer – Business logic implementation
- Repository Layer – Database interaction using Spring Data JPA
- DTO Layer – Secure data transfer

## 📊 Database Design
- Users
- Roles
- Appointments

Relationships implemented using JPA annotations.

## 🔐 Security
- JWT-based authentication
- Role-based authorization using Spring Security
- Password encryption

## 🧪 API Testing
- Tested all APIs using Postman
- Validated authentication and authorization flows

## 🚀 How to Run
1. Clone the repository  
2. Configure `application.properties` with MySQL credentials  
3. Run the application using Spring Boot  
4. Test APIs using Postman

## 📌 Learning Outcome
- Implemented secure authentication mechanisms
- Gained hands-on experience with Spring Security & JWT
- Improved backend architecture design skills
