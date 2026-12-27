# Hospital Management System

A Spring Boot REST API project to manage patients, doctors and appointments in a hospital.

## Features
- Add, view, update and delete patients
- Add, view, update and delete doctors
- Book, view, update and cancel appointments
- REST APIs tested with Postman

## Technologies Used
- Java
- Spring Boot
- Spring Data JPA
- MySQL
- REST API
- Maven

## Modules
- Patient Module
- Doctor Module
- Appointment Module

## Project Structure
src/main/java
- controller
- model
- repository
- service

## Database Configuration
http://spring.datasource.url=jdbc:mysql://localhost:3306/hospital_db
http://spring.datasource.username=root
http://spring.datasource.password=your_password
http://spring.jpa.hibernate.ddl-auto=update
http://spring.jpa.show-sql=true

## API Endpoints
Patient APIs
- POST /api/patients
- GET /api/patients
- GET /api/patients/{id}
- PUT /api/patients/{id}
- DELETE /api/patients/{id}

Doctor APIs
- POST /api/doctors
- GET /api/doctors
- GET /api/doctors/{id}
- PUT /api/doctors/{id}
- DELETE /api/doctors/{id}

Appointment APIs
- POST /api/appointments
- GET /api/appointments
- GET /api/appointments/{id}
- PUT /api/appointments/{id}
- DELETE /api/appointments/{id}

## Testing with Postman
All APIs were tested using Postman for GET, POST, PUT and DELETE requests.

## How to Run
1. Clone this repository
2. Create MySQL database hospital_db
3. Update http://application.properties
4. Run http://HospitalManagementSystemApplication.java

## Author
Anjali Thakur
