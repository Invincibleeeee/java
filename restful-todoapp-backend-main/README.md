# Todo List REST API Backend

A clean, production-ready RESTful API backend for a Todo List application built with **Java 17** and **Spring Boot 3.3.0**. This project demonstrates full CRUD operations, JPA-based data persistence with MySQL, and seamless frontend integration via CORS configuration.

## Overview

The Todo List API lets users manage their tasks through a RESTful interface. It supports creating, reading, updating, and deleting todos — all persisted to a MySQL database using Spring Data JPA.

## Technologies Used

- **Java 17** — Backend programming language
- **Spring Boot 3.3.0** — Application framework
- **Spring Data JPA** — ORM and data access layer
- **MySQL** — Relational database for persistent storage
- **H2 Database** — In-memory database option for local dev/testing
- **RESTful API** — Architectural pattern for scalable web services
- **React** — Frontend library (if integrated)

## Features

- **Full CRUD** — Create, Read, Update, and Delete todos
- **Real-time Integration** — Designed for pairing with a React frontend for live UI updates
- **JPA ORM** — Entity mapping with Hibernate for clean database interactions
- **CORS Enabled** — Pre-configured to allow frontend apps on `localhost:5173`

## Getting Started

1. **Clone the Repository**
   ```bash
   git clone https://github.com/your_username/todoappbackend.git
   ```
2. **Navigate to the Project Directory**
   ```bash
   cd todoappbackend
   ```
3. **Build and Run**
   ```bash
   ./mvnw spring-boot:run
   ```
4. The application will start at `http://localhost:8080`.

### Database Configuration

**H2 (in-memory, for quick testing):**
Uncomment the H2 datasource line in `application.properties`:
```properties
spring.datasource.url=jdbc:h2:mem:testdb
```

**MySQL (for persistent storage):**
Ensure MySQL is running locally, then edit `application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/todoappdb
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
```

## API Endpoints

| Method   | Endpoint                          | Description                         |
|----------|-----------------------------------|-------------------------------------|
| `GET`    | `/users/{username}/todos`         | Retrieve all todos for a user       |
| `GET`    | `/users/{username}/todos/{id}`    | Retrieve a single todo by ID        |
| `POST`   | `/users/{username}/todos`         | Create a new todo                   |
| `PUT`    | `/users/{username}/todos/{id}`    | Update an existing todo             |
| `DELETE` | `/users/{username}/todos/{id}`    | Delete a todo by ID                 |

## Configuration

- **Java Version**: 17
- **Spring Boot Version**: 3.3.0
- **Database**: MySQL (configured in `application.properties`)

## Author

**Kanhaiya Lal Agarwal**
