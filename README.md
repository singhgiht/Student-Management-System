# Student-Management-System
A **Java Spring Boot** application for managing student information. This project demonstrates how to build RESTful APIs with Spring Boot and perform CRUD operations using **MySQL** as the database.

---

## 🚀 Features

- ➕ Add new student records  
- 📋 View all student records  
- ✏️ Update existing student details  
- ❌ Delete student records  
- 🌐 RESTful API endpoints  
- 💾 MySQL database integration using Spring Data JPA

---

## 🛠 Tech Stack

- **Backend:** Java, Spring Boot, Spring Data JPA  
- **Database:** MySQL  
- **Build Tool:** Maven  
- **IDE (optional):** IntelliJ IDEA / Eclipse / VS Code

---

## ⚙️ Installation & Setup

Follow these steps to run the project locally:

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/student-management-system.git
Open the project in your preferred IDE.

Configure MySQL Database

Create a database (e.g., student_db)

Update the application.properties file:

properties
Copy code
spring.datasource.url=jdbc:mysql://localhost:3306/student_db
spring.datasource.username=your_mysql_username
spring.datasource.password=your_mysql_password
spring.jpa.hibernate.ddl-auto=update
Build and run the project

bash
Copy code
mvn spring-boot:run
Access the API

The application will run on http://localhost:8080

📌 API Endpoints
Method	Endpoint	Description
POST -	/students	- Add a new student
GET -	/students	- Get all students
GET -	/students/{id}	- Get student by ID
PUT -	/students/{id}	- Update student
DELETE - /students/{id} - 	Delete student

📖 Purpose
This project is created as a practice project to learn:

: Building REST APIs with Spring Boot

: Connecting Spring Boot applications with MySQL

: Performing CRUD operations using Spring Data JPA

🤝 Contributing
Feel free to fork this repository and submit pull requests for improvements.

