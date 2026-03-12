Java Task Management System

A simple and efficient web-based task management application built using Spring Boot, MySQL, Thymeleaf, and Bootstrap.
The application allows users to manage their daily tasks easily by adding, updating, deleting, and tracking tasks.

🚀 Features

Add new tasks

Update existing tasks

Delete tasks

View all tasks

Track tasks with due dates

Project categorization

Priority level management

Responsive user interface


🛠 Tech Stack

Backend-

Java

Spring Boot


Frontend-

Thymeleaf

HTML

CSS

Bootstrap 5

JavaScript


Database-

MySQL


Tools-

Maven

Docker

Git & GitHub


⚙️ Installation & Setup-

1️⃣ Clone the repository
git clone https://github.com/akhileshkumar4/Java-Task-Management-System.git

2️⃣ Navigate to project directory
cd Java-Task-Management-System

3️⃣ Configure MySQL

Update your application.properties

spring.datasource.url=jdbc:mysql://localhost:3306/todolist
spring.datasource.username=root
spring.datasource.password=yourpassword

4️⃣ Run the application
mvn spring-boot:run

Application will run on:

http://localhost:8080

🐳 Run with Docker

Build image

docker build -t task-manager .

Run container

docker run -p 8080:8080 task-manager

👨‍💻 Author

Akhilesh Kumar

GitHub:
https://github.com/akhileshkumar4

📄 License

This project is open source and available under the MIT License.
