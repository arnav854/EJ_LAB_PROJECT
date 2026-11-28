# Student Management API

A **Spring Boot 4.1.1 (Java 21)** REST API for managing students and their enrolled courses. Built as a hands-on lab project to move from basic REST endpoints to a real database-backed, validated, and secured backend.

---

## Tech Stack

- **Java 21** & **Spring Boot 4.1.1**
- **Spring Web MVC** for REST controllers
- **Spring Data JPA (Hibernate)** + **MySQL** for persistence
- **Jakarta Validation** for request validation
- **Spring Security** for HTTP Basic authentication
- **JUnit 5 & MockMvc** for integration testing

---

## Getting Started

1. **Create the MySQL database:**
   ```sql
   CREATE DATABASE student_management_db;
   ```
2. **Check `src/main/resources/application.properties`:**
   Update the MySQL username/password if needed (defaults: `root` / `arnav`, port `8081`). Hibernate creates/updates the tables automatically (`ddl-auto=update`).
3. **Run the app and tests:**
   ```bash
   mvn spring-boot:run
   mvn test
   ```

---

## How It's Structured

- **Entities (`Student`, `Course`):** A `Student` can have multiple `Course` records (`@OneToMany` with `CascadeType.ALL` and `orphanRemoval = true`). Deleting a student automatically cleans up their courses.
- **Repositories (`StudentRepository`, `CourseRepository`):** Uses `JpaRepository` for CRUD, pagination, sorting, and derived search methods (`findByName`, `findByNameContaining`, `findByEmail`).
- **Validation & Errors (`GlobalExceptionHandler`):** `@Valid` checks that `name` is not blank and `email` is valid. On invalid input, `@RestControllerAdvice` returns a clean `400 Bad Request` JSON map of field errors.
- **Security (`SecurityConfig`):** `GET /hello` is open to everyone; all other endpoints require **HTTP Basic Auth** (`admin` / `admin123`).

---

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/hello` | Public greeting / health check |
| `GET` | `/students` | Get all students |
| `GET` | `/students/{id}` | Get a student by ID (`404` if not found) |
| `POST` | `/students` | Create a new student |
| `PUT` | `/students/{id}` | Update a student's name and email |
| `DELETE` | `/students/{id}` | Delete a student |
| `GET` | `/students/page?page=0&size=5` | Get paginated students |
| `GET` | `/students/sort/name` | Get students sorted by name |
| `GET` | `/students/search/name/{name}` | Search by exact name |
| `GET` | `/students/search/name/contains/{keyword}` | Search by partial name |
| `GET` | `/students/search/email/{email}` | Search by exact email |
| `GET` | `/courses` | Get all courses |
| `POST` | `/students/{studentId}/courses` | Add a course to a student |

---

## Quick Examples

```bash
curl http://localhost:8081/hello

like we will us postman in this for better 
```

---

## What I Learned

- **Connecting Spring Boot to MySQL with JPA:** Letting Hibernate manage tables with `@Entity` and `JpaRepository` removes a lot of boilerplate SQL.
- **Handling `One-to-Many` JSON loops:** Bidirectional relationships (`Student` ↔ `Course`) cause infinite recursion in JSON unless paired with `@JsonManagedReference` and `@JsonBackReference`.
- **Clean Error Responses:** Using `@RestControllerAdvice` with `MethodArgumentNotValidException` keeps validation error handling in one place instead of repeating checks in every controller method.
- **Querying Without Writing SQL:** Derived methods like `findByNameContaining` and Spring Data's `Pageable` / `Sort` make search and pagination straightforward.

