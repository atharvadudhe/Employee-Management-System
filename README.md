# Employee Management System

A simple **Employee Management System** built using **Java**, **Spring Boot**, **Spring Data JPA**, and **H2 Database**. This project demonstrates basic **CRUD operations** via REST APIs (currently **POST** and **GET** implemented).

---

## **Tech Stack**

- **Java 17**: Core programming language used for object-oriented development.  
- **Spring Boot 3.5.6**: Framework for building production-ready Spring applications quickly.  
- **Spring Web**: Module used to create REST APIs.  
- **Spring Data JPA**: Simplifies database operations using JPA and repository patterns.  
- **H2 Database**: In-memory database used for testing and quick demos.  

---

## **Project Structure**
```bash
employee-management/
├─ src/
│ ├─ main/
│ │ ├─ java/com/example/employeemanagement/
│ │ │ ├─ EmployeeManagementApplication.java
│ │ │ ├─ controller/EmployeeController.java
│ │ │ ├─ model/Employee.java
│ │ │ ├─ repository/EmployeeRepository.java
│ │ │ └─ service/EmployeeService.java
│ │ └─ resources/
│ │ └─ application.properties
└─ pom.xml
```


---

## **Key Concepts Used**

### 1. **Spring Boot**
- Provides an embedded server (Tomcat by default) to run the application.  
- Simplifies project setup with auto-configuration and starter dependencies.  

### 2. **REST API**
Supports full CRUD operations:
- **POST /employees** → Create a new employee.  
- **GET /employees** → Retrieve all employees.  
- **GET /employees/{id}** → Retrieve a single employee by ID.  
- **PUT /employees/{id}** → Update an existing employee.  
- **DELETE /employees/{id}** → Delete an employee.  

### 3. **Spring Data JPA**
- Handles database operations via the `EmployeeRepository` interface.  
- Eliminates boilerplate SQL code using repository methods like `save()`, `findAll()`, `findById()`, and `deleteById()`.  

### 4. **Entity Mapping**
- The `Employee` class is annotated with `@Entity` to represent a table in the database.  
- Fields like `id`, `name`, `department`, and `salary` are mapped to table columns.  

### 5. **Service Layer**
- `EmployeeService` contains the business logic for CRUD operations.  
- Decouples the controller from the database layer for cleaner architecture.  

### 6. **Controller Layer**
- `EmployeeController` handles HTTP requests and maps them to service methods.  
- Uses `@RestController` and `@RequestMapping("/employees")`.  

### 7. **H2 Database**
- An in-memory database, ideal for demos and testing.  
- Configured in `application.properties` with URL: `jdbc:h2:mem:testdb`.  
- H2 console can be accessed at: `http://localhost:8080/h2-console`.  

---

## **How to Run**

1. Clone the repository.  
2. Navigate to the project directory:  
   ```bash
   cd employee-management
3. Run the application using Maven:
    ```bash
    mvn spring-boot:run
4. Test the APIs:
    - Test the APIs using Postman, cURL, or any REST client.