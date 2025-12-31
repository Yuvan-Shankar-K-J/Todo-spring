# Todo Spring Boot Application

A full-stack Todo management application built with Spring Boot, featuring a RESTful API backend and a simple web frontend. This project demonstrates a clean, layered architecture following Spring Boot best practices.

## Overview

This application provides a complete solution for managing todos with both a REST API backend and a web-based frontend interface. The backend is built using Spring Boot with JPA for data persistence, while the frontend is a simple HTML/CSS/JavaScript application that communicates with the REST API.

## Features

- **Full CRUD Operations**: Create, Read, Update, and Delete todos
- **RESTful API**: Clean REST endpoints following REST conventions
- **In-Memory Database**: H2 database for easy development and testing
- **Web Console**: H2 database console for direct database access
- **Frontend Interface**: Simple, responsive web UI for managing todos
- **Cross-Origin Support**: CORS enabled for frontend-backend communication
- **Layered Architecture**: Separation of concerns with Controller, Service, and Repository layers

## Technology Stack

### Backend
- **Spring Boot 2.7.18**: Main framework for building the application
- **Spring Web**: RESTful web services support
- **Spring Data JPA**: Data persistence layer
- **H2 Database**: In-memory database for development
- **Hibernate**: JPA implementation for ORM
- **Java 8**: Programming language

### Frontend
- **HTML5**: Structure
- **CSS3**: Styling
- **JavaScript**: Client-side logic and API communication

## Project Structure

```
todo-spring/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/todo/
│   │   │       ├── TodoSpringApplication.java    # Main application class
│   │   │       ├── controller/
│   │   │       │   └── TodoController.java       # REST API endpoints
│   │   │       ├── model/
│   │   │       │   └── Todo.java                 # Entity class
│   │   │       ├── repository/
│   │   │       │   └── TodoRepository.java       # Data access layer
│   │   │       └── service/
│   │   │           └── TodoService.java          # Business logic layer
│   │   └── resources/
│   │       ├── application.properties            # Configuration
│   │       └── static/                            # Frontend files
│   │           ├── index.html
│   │           ├── script.js
│   │           └── style.css
│   └── test/                                      # Test files
└── pom.xml                                        # Maven configuration
```

## Architecture

The application follows a **layered architecture** pattern:

1. **Controller Layer** (`TodoController`): Handles HTTP requests and responses
   - Maps REST endpoints to service methods
   - Manages HTTP status codes and error handling

2. **Service Layer** (`TodoService`): Contains business logic
   - Processes todo operations
   - Validates data before persistence

3. **Repository Layer** (`TodoRepository`): Data access abstraction
   - Extends Spring Data JPA's `JpaRepository`
   - Provides CRUD operations out of the box

4. **Model Layer** (`Todo`): Entity representation
   - JPA entity with database mapping
   - Contains todo properties: id, title, description, completed

## Data Model

The `Todo` entity contains the following fields:

- `id` (Long): Auto-generated unique identifier
- `title` (String): Todo item title
- `description` (String): Detailed description of the todo
- `completed` (boolean): Completion status of the todo

## API Endpoints

All endpoints are prefixed with `/api/todos` and return JSON responses.

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| `GET` | `/api/todos` | Get all todos | - | Array of Todo objects |
| `GET` | `/api/todos/{id}` | Get a specific todo by ID | - | Todo object or 404 |
| `POST` | `/api/todos` | Create a new todo | Todo JSON | Created Todo object |
| `PUT` | `/api/todos/{id}` | Update an existing todo | Todo JSON | Updated Todo object or 404 |
| `DELETE` | `/api/todos/{id}` | Delete a todo by ID | - | 204 No Content or 404 |

### Request/Response Format

**Todo JSON Structure:**
```json
{
  "id": 1,
  "title": "Learn Spring Boot",
  "description": "Complete the tutorial",
  "completed": false
}
```

**Note:** The `id` field is auto-generated and optional in POST requests. It's required in PUT requests for updates.

## Prerequisites

- **Java 8 or higher** (JDK 1.8+)
- **Maven 3.6+** (for building and running the project)
- **Internet connection** (for downloading dependencies on first run)

## Building the Application

To build the project, run:

```bash
mvn clean install
```

This will compile the code, run tests, and create a JAR file in the `target/` directory.

## Running the Application

### Option 1: Using Maven

```bash
mvn spring-boot:run
```

### Option 2: Using the JAR file

After building, you can run the JAR directly:

```bash
java -jar target/todo-spring-0.0.1-SNAPSHOT.jar
```

The application will start on `http://localhost:8080`

### Accessing the Frontend

Once the application is running, open your browser and navigate to:
- **Web Interface**: `http://localhost:8080/` or `http://localhost:8080/index.html`

## Configuration

The application configuration is located in `src/main/resources/application.properties`:

- **Database**: H2 in-memory database
- **Port**: 8080 (configurable)
- **JPA**: Auto-creates database schema on startup
- **SQL Logging**: Enabled for debugging

### Database Configuration

- **Type**: H2 In-Memory Database
- **Schema**: Auto-created on application startup
- **Data Persistence**: Data is lost when the application stops (in-memory)
- **DDL Mode**: `create-drop` (recreates schema on each restart)

### H2 Database Console

Access the H2 database console at `http://localhost:8080/h2-console`

**Connection Details:**
- **JDBC URL**: `jdbc:h2:mem:testdb`
- **Username**: `sa`
- **Password**: (leave blank)

**Note:** The database console allows you to view and query the database directly. Since it's an in-memory database, all data is cleared when the application stops.

## Example Usage

### Create a Todo
```bash
curl -X POST http://localhost:8080/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Learn Spring Boot","description":"Complete the tutorial","completed":false}'
```

### Get All Todos
```bash
curl http://localhost:8080/api/todos
```

### Update a Todo
```bash
curl -X PUT http://localhost:8080/api/todos/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"Learn Spring Boot","description":"Complete the tutorial","completed":true}'
```

### Delete a Todo
```bash
curl -X DELETE http://localhost:8080/api/todos/1
```

## Testing

### Running Tests

To run the test suite:

```bash
mvn test
```

### Manual Testing with Postman/Insomnia

You can also use API testing tools like Postman or Insomnia to test the endpoints. Import the following collection:

1. Base URL: `http://localhost:8080`
2. All endpoints are under `/api/todos`
3. Set `Content-Type: application/json` for POST and PUT requests

## Development Notes

### Key Design Decisions

1. **Layered Architecture**: The application follows a clean separation of concerns with distinct layers for controllers, services, and repositories.

2. **JPA Repository**: Uses Spring Data JPA's `JpaRepository` interface, which provides CRUD operations without writing boilerplate code.

3. **In-Memory Database**: H2 database is used for simplicity in development. For production, you would typically use PostgreSQL, MySQL, or another persistent database.

4. **CORS Configuration**: The `@CrossOrigin(origins = "*")` annotation allows the frontend to communicate with the backend from any origin. In production, you should restrict this to specific origins.

5. **Auto-Generated IDs**: Todo IDs are auto-generated using `@GeneratedValue(strategy = GenerationType.IDENTITY)`.

### Error Handling

The API returns appropriate HTTP status codes:
- `200 OK`: Successful GET, POST, or PUT request
- `201 Created`: Resource created (implicit in POST)
- `204 No Content`: Successful DELETE request
- `404 Not Found`: Resource not found

### Data Persistence

**Important**: Since the application uses an H2 in-memory database with `create-drop` strategy:
- All data is lost when the application stops
- The database schema is recreated on each application startup
- This is suitable for development and testing, but not for production

## Production Considerations

To deploy this application in production, consider:

1. **Database**: Replace H2 with a persistent database (PostgreSQL, MySQL, etc.)
2. **Security**: Add authentication and authorization (Spring Security)
3. **CORS**: Restrict CORS to specific origins instead of `*`
4. **Validation**: Add input validation using Bean Validation
5. **Error Handling**: Implement global exception handling
6. **Logging**: Configure proper logging levels
7. **Environment Configuration**: Use profiles for different environments (dev, prod)
8. **Testing**: Add comprehensive unit and integration tests

## Troubleshooting

### Common Issues

1. **Port Already in Use**: If port 8080 is already in use, change it in `application.properties`:
   ```
   server.port=8081
   ```

2. **Database Connection Issues**: Ensure H2 dependency is included in `pom.xml`

3. **CORS Errors**: Verify that `@CrossOrigin` annotation is present in the controller

## License

This project is open source and available for educational purposes.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
