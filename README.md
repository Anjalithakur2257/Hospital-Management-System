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
spring.datasource.url=jdbc:mysql://localhost:3306/hospital_db
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

## API Endpoints

### Patient APIs
| Method | Endpoint | Description |
|---|---|---|
| POST | /api/patients | Add new patient |
| GET | /api/patients | Get all patients |
| GET | /api/patients/{id} | Get patient by id |
| PUT | /api/patients/{id} | Update patient |
| DELETE | /api/patients/{id} | Delete patient |

### Doctor APIs
| Method | Endpoint | Description |
|---|---|---|
| POST | /api/doctors | Add new doctor |
| GET | /api/doctors | Get all doctors |
| GET | /api/doctors/{id} | Get doctor by id |
| PUT | /api/doctors/{id} | Update doctor |
| DELETE | /api/doctors/{id} | Delete doctor |

### Appointment APIs
| Method | Endpoint | Description |
|---|---|---|
| POST | /api/appointments | Book appointment |
| GET | /api/appointments | Get all appointments |
| GET | /api/appointments/{id} | Get appointment by id |
| PUT | /api/appointments/{id} | Update appointment |
| DELETE | /api/appointments/{id} | Delete appointment |

## Testing with Postman
All APIs were tested using Postman for GET, POST, PUT and DELETE requests.

## How to Run
1. Clone this repository
2. Create MySQL database hospital_db
3. Update application.properties
4. Run HospitalManagementSystemApplication.java

## Author
Anjali Thakur
