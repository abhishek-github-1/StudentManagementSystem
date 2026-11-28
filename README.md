
# Student Management System

A Java-based Student Management System developed using Spring Boot, Spring Data JPA, MySQL, and Spring Security.

## Technologies Used

- Java 21
- Spring Boot
- Spring Data JPA
- MySQL
- Spring Security
- Maven

## Prerequisites

Make sure you have installed:

- Java JDK 21 or later
- MySQL Server
- Git
- IntelliJ IDEA, Eclipse, or VS Code (optional)

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/abhishek-github-1/StudentManagementSystem.git
```

Navigate to the project directory:

```bash
cd StudentManagementSystem
```

### 2. Configure MySQL Database

Start MySQL and execute:

```sql
CREATE DATABASE studentdb;
```

### 3. Configure Application Properties

Open:

`src/main/resources/application.properties`

Configure your database credentials:

```properties
spring.application.name=StudentManagement

server.port=8090

spring.security.user.name=admin
spring.security.user.password=admin123

spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Update the username and password according to your MySQL configuration.

### 4. Build the Project

For Windows:

```bash
mvnw.cmd clean install
```

For Linux/macOS:

```bash
chmod +x mvnw
./mvnw clean install
```

### 5. Run the Application

For Windows:

```bash
mvnw.cmd spring-boot:run
```

For Linux/macOS:

```bash
./mvnw spring-boot:run
```

Alternatively:

```bash
mvn spring-boot:run
```

## Access the Application

After successfully starting the application, open:

http://localhost:8090

## Default Login Credentials

| Field | Value |
|---|---|
| Username | admin |
| Password | admin123 |

Note: Change the default credentials before deploying the application in production.

## Database Configuration

| Property | Value |
|---|---|
| Database | studentdb |
| Host | localhost |
| Port | 3306 |
| Username | root |
| Password | Configure locally |
| Hibernate DDL | update |

## Project Structure

```text
StudentManagementSystem/
│
├── .mvn/
│   └── wrapper/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/ucs067/
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## Troubleshooting

### MySQL Connection Error

- Ensure MySQL Server is running.
- Verify that the studentdb database exists.
- Check your database username and password.
- Ensure MySQL is running on port 3306.

### Port Already in Use

Change the port in application.properties:

```properties
server.port=8091
```

### Java Version Error

Check your Java installation:

```bash
java -version
```

Make sure Java 21 or later is installed.

### Maven Build Error

Try rebuilding the project:

```bash
mvn clean install
```

## Key Concepts
1. Java Programming
2. Spring Boot
3. Spring Data JPA
4. Hibernate ORM
5. MySQL Database
6. Spring Security
7. RESTful APIs
8. Maven
9. HTTP methods (GET, POST, PUT, DELETE)
10. CRUD Operations
11. Entity Management
12. Dependency Injection
13. Client Server Model

## Learning Outcomes
1. Backend Development
2. REST API Development
3. Spring Boot Configuration
4. ORM Implementation
5. Authentication and Authorization
6. Dependency Management

## Developer

Abhishek Sharma

GitHub: https://github.com/abhishek-github-1

## License

This project is developed for educational and institute practical purposes.
