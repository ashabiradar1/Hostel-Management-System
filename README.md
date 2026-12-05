# Hostel Management System

## 1. Project Overview

The Hostel Management System is a web-based application developed to manage hostel student records, room details, admission dates, and fee payments.

The main purpose of this project is to simplify hostel administration by providing an easy way to add, view, update, and delete student information.

The application uses a frontend interface connected to a Spring Boot backend through REST APIs. MySQL is used to store and manage student information.

## 2. Features

- Student Registration: Add new hostel student details.
- View Students: Display all registered student records.
- Update Student Details: Modify existing student information.
- Delete Student: Remove student records from the database.
- Automatic Student ID: Generate student IDs automatically.
- Room Management: Search students based on room number.
- Fee Management: Calculate pending fees automatically.
- Pending Fees Report: Find students with pending fees.
- Admission Date Report: Search students between two admission dates.
- Input Validation: Validate student details and fee information.
- Exception Handling: Handle invalid inputs and missing student records.
- User-Friendly Interface: Simple and responsive dashboard.

## 3. Modules

### Module 1: Dashboard Module
Provides the main interface to access student registration, student details, and reports.

### Module 2: Student Registration Module
Allows the administrator to add new students by entering student name, room number, admission date, and fees paid.

### Module 3: Student Details Module
Displays all student information and provides options to update or delete student records.

### Module 4: Fee Management Module
Manages student fee information and automatically calculates pending fees.

Formula:

Pending Fees = Total Fees - Fees Paid

### Module 5: Reports Module
Generates different reports:
- Students with pending fees.
- Students based on room number.
- Students admitted within a selected date range.

### Module 6: Validation and Exception Handling Module
Validates student information, prevents negative fee values, checks room number formats, and handles errors properly.

## 4. Technologies Used

### Frontend Technologies
- HTML5 – Structure of web pages.
- CSS3 – Styling and design.
- Bootstrap 5 – Responsive user interface.
- JavaScript – Frontend functionality.
- Bootstrap Icons – Icons for the interface.
- Fetch API – Communication with the backend.

### Backend Technologies
- Java 17 – Programming language.
- Spring Boot 3.3.5 – Backend framework.
- Spring Web – Developing REST APIs.
- Spring Data JPA – Database operations.
- Hibernate – Object-relational mapping.
- Maven – Dependency management and project build.

### Database
- MySQL – Storing and managing student records.
- MySQL Connector/J – Connecting Java application with MySQL.

### Development Tools
- Eclipse IDE – Writing and executing the project.
- MySQL Workbench – Database management.
- Git – Version control.
- GitHub – Source code hosting and project management.

## 5. Project Architecture

The project follows a layered architecture.

Frontend (HTML, CSS, Bootstrap, JavaScript)
                    |
                    |
                 REST API
                    |
                    |
             HostelController
                    |
                    |
              HostelService
                    |
                    |
            HostelRepository
                    |
                    |
                  MySQL

### Architecture Explanation

- Controller Layer: Handles HTTP requests and responses.
- Service Layer: Contains business logic and fee calculations.
- Repository Layer: Performs database operations.
- Entity Layer: Represents the student database table.
- DTO Layer: Transfers student information between frontend and backend.
- Exception Layer: Handles application errors.

## 6. Database Details

Database Name: hostel_db

Table Name: HostelStudents

### Table Columns

| Column Name | Description |
|---|---|
| StudentID | Primary key and auto-generated ID |
| StudentName | Name of the student |
| RoomNumber | Assigned room number |
| AdmissionDate | Student admission date |
| FeesPaid | Amount paid by the student |
| PendingFees | Remaining fee amount |

## 7. REST API Endpoints

Base URL:

http://localhost:8080/api/v1/hostel-students

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | /api/v1/hostel-students | Add a new student |
| GET | /api/v1/hostel-students | Get all students |
| GET | /api/v1/hostel-students/{id} | Get student by ID |
| PUT | /api/v1/hostel-students/{id} | Update student |
| DELETE | /api/v1/hostel-students/{id} | Delete student |
| GET | /api/v1/hostel-students/next-id | Get next student ID |
| GET | /api/v1/hostel-students/total-fees | Get total fees |
| GET | /api/v1/hostel-students/reports/pending-fees?amount=1000 | Pending fees report |
| GET | /api/v1/hostel-students/reports/room?roomNo=101 | Room-wise report |
| GET | /api/v1/hostel-students/reports/admissions?start=2026-01-01&end=2026-12-31 | Admission date report |

## 8. Validation and Exception Handling

The application performs the following validations:

- Student name cannot be empty.
- Room number must follow the accepted format.
- Admission date is required.
- Fees paid cannot be negative.
- Admission start date must not be after the end date.
- Student ID must exist before updating or deleting a record.
- Invalid requests return appropriate error responses.

HTTP Status Codes:

- 200 – OK
- 201 – Created
- 204 – No Content
- 400 – Bad Request
- 404 – Not Found

## 9. Project Structure

hostel-management/
 
├── src/main/java/com/hostel/

│   ├── HostelApplication.java

│   ├── controller/

│   │   ├── HostelController.java

│   │   └── PageController.java

│   ├── dto/

│   │   └── HostelStudentDTO.java

│   ├── entity/

│   │   └── HostelStudent.java

│   ├── exception/

│   │   ├── GlobalExceptionHandler.java

│   │   └── ResourceNotFoundException.java

│   ├── repository/

│   │   └── HostelRepository.java

│   └── service/

│       ├── HostelService.java

│       └── HostelServiceImpl.java

├── src/main/resources/

│   ├── application.properties

│   └── static/

│       ├── index.html

│       ├── results.html

│       ├── css/style.css

│       └── js/

│           ├── app.js

│           └── results.js

├── pom.xml

└── README.md

## 10. Installation and Execution

### Requirements

- Java JDK 17
- MySQL Server
- Eclipse IDE
- Maven

### Steps to Run the Project

1. Clone or download the project from GitHub.
2. Open the project in Eclipse IDE.
3. Create a MySQL database named hostel_db.
4. Configure the MySQL username and password in application.properties.
5. Update the database connection details.
6. Run HostelApplication.java as a Spring Boot Application.
7. Wait until the application starts successfully.
8. Open the browser.
9. Enter http://localhost:8080
10. The Hostel Management System dashboard will be displayed.

## 11. Fee Calculation Example

Consider:

Total Hostel Fees = ₹50,000

Fees Paid = ₹20,000

Pending Fees = ₹50,000 - ₹20,000

Result = ₹30,000

The backend automatically calculates the pending fee amount.

## 12. Future Enhancements

- Admin login and authentication.
- Room availability management.
- Student attendance management.
- Online fee payment.
- Fee receipt generation.
- Email and SMS notifications.
- Cloud deployment.
- Dashboard reports and charts.

##live demo-




##screenshorts

Dashboard:










<img width="947" height="565" alt="Screenshot 2026-11-30 230207" src="https://github.com/user-attachments/assets/b14c6d27-6647-456c-be29-a6e12ab79dff" />







Room occupents:









<img width="965" height="476" alt="room-occupants - Copy" src="https://github.com/user-attachments/assets/f4ce05b8-5595-4888-b3fa-bea609ff4785" />








Add fees:










<img width="959" height="493" alt="5" src="https://github.com/user-attachments/assets/de3978c0-e7ae-4a4d-a90c-8523032ffe84" />













Update student:











<img width="958" height="509" alt="Screenshot 2026-11-30 231627" src="https://github.com/user-attachments/assets/e05cabfc-c9d9-4974-be32-2221219d4023" />










Delete student:










<img width="960" height="471" alt="3" src="https://github.com/user-attachments/assets/f1ffad0a-ab29-4b2d-8846-8769b5561edb" />












Report:










<img width="951" height="481" alt="2" src="https://github.com/user-attachments/assets/d42f17da-7697-4986-9886-cb654df12e4d" />

















