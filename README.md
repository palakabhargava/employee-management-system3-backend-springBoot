# Employee Management System Backend

A backend application for managing employee data, built with **Java and Spring Boot**.

This project was developed as a hands-on backend practice project to learn REST API development, database integration, and CRUD operations using Spring Boot.

## 🛠️ Tech Stack

- **Java 17**
- **Spring Boot**
- **Spring WebMVC**
- **Spring Data JPA**
- **Hibernate / JPA**
- **MySQL**
- **Maven**

## ✨ Features

- Employee data management
- CRUD operations
- REST-based backend development
- Database persistence using MySQL
- JPA-based data access
- Spring Boot application structure

## 🏗️ Project Structure

```text
src/
└── main/
    └── java/
        └── ...
```

The project follows a typical Spring Boot backend structure with application, controller, service, repository, and entity layers where applicable.

## 🔌 Backend

The application provides backend functionality through Spring-based web endpoints for managing employee records.

The backend communicates with MySQL through Spring Data JPA.

## 🗄️ Database

The application uses **MySQL** for persistent employee data storage.

Database configuration should be provided through the application's configuration file/environment rather than committing sensitive credentials to the repository.

## 🚀 Running Locally

### Prerequisites

- Java 17+
- Maven
- MySQL

### Clone the repository

```bash
git clone https://github.com/palakabhargava/employee-management-system3-backend-springBoot.git
cd employee-management-system3-backend-springBoot
```

### Configure MySQL

Create a MySQL database and configure the required database connection properties in the application's configuration.

### Run the application

Using Maven:

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

## 🎯 What I Learned

Through this project, I practiced:

- Java backend development
- Spring Boot application development
- REST API concepts
- CRUD operations
- Spring Data JPA
- Hibernate/JPA
- MySQL database integration
- Maven-based project management

## 📌 Project Status

Completed as a hands-on Java and Spring Boot backend learning project.
