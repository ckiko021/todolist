# Todolist REST API

A simple RESTful API for managing tasks, built with Spring Boot and MySQL.

## Tech Stack

- Java 21
- Spring Boot 4
- Spring Data JPA / Hibernate
- MySQL
- Maven

## Getting Started

### Prerequisites

- Java 21+
- MySQL running locally
- Maven

### Database setup

Create the database before running the app:

```sql
CREATE DATABASE taskdb;
```

### Configuration

Set your MySQL credentials as environment variables:

```bash
export DB_USER=root
export DB_PASS=yourpassword
```

Or update `src/main/resources/application.properties` directly for local development.

### Run the app

```bash
./mvnw spring-boot:run
```

The API will start at `http://localhost:8080`.

## API Endpoints

| Method | Endpoint | Description | Status Code |
|--------|----------|-------------|-------------|
| GET | `/tasks` | Get all tasks | 200 OK |
| GET | `/tasks/{id}` | Get task by ID | 200 OK / 404 Not Found |
| POST | `/tasks` | Create a new task | 201 Created |
| PUT | `/tasks/{id}` | Update a task | 200 OK / 404 Not Found |
| DELETE | `/tasks/{id}` | Delete a task | 204 No Content / 404 Not Found |

## Request Body Example

```json
{
  "title": "Buy groceries",
  "description": "Milk, eggs, bread",
  "status": "TODO",
  "dueDate": "2026-05-10"
}
```

**Valid status values:** `TODO`, `IN_PROGRESS`, `DONE`

## Project Structure

```
src/main/java/com/simpleproject/todolist/
├── controller/      # HTTP request handling
│   └── TaskController.java
├── model/           # Data model
│   ├── Task.java
│   └── Status.java
├── repository/      # Database access
│   └── TaskRepository.java
├── service/         # Business logic
│   └── TaskService.java
└── TodolistApplication.java
```

## Testing with Postman

Import and test the endpoints manually using Postman. Make sure to:
- Set the request body to **raw > JSON** for POST and PUT requests
- Use exact enum values for status (case-sensitive)
