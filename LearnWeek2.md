# Aditya Dharmadhikari

# Spring Boot

# Spring Core Concepts Notes Week 2

## 🔹 Spring MVC Architecture

Spring MVC follows the **Model-View-Controller** design pattern.

* **Model** → Represents data & business logic.
* **View** → UI (HTML, JSP, Thymeleaf, etc.) shown to the user.
* **Controller** → Handles user requests, processes them, and returns responses.

### Workflow:

1. User sends a request (e.g., `/login`).
2. **DispatcherServlet** receives the request.
3. DispatcherServlet finds the correct **Controller** using HandlerMapping.
4. Controller calls the **Service Layer**.
5. Service Layer applies business logic and calls **Repository Layer**.
6. Repository interacts with **Database**.
7. Response goes back: Repository → Service → Controller → View → User.

---

## 🔹 DispatcherServlet

* Acts as the **front controller** in Spring MVC.
* Receives **all incoming requests**.
* Delegates requests to the correct **Controller**.
* Manages request flow: Controller → Service → Repository → back to View.

### If No Controller Found:

* DispatcherServlet returns **404 (Not Found)**.

---

## 🔹 Web Server

A **Web Server** is software that:

* Accepts **HTTP requests** from clients (browser, app, etc.).
* Processes the request (using app code).
* Sends back an **HTTP response**.

### In Spring Boot:

* Default embedded server is **Tomcat**.
* Others possible: Jetty, Undertow.

---

## 🔹 Layered Architecture

### 1. Presentation Layer (Controller)

* Handles HTTP requests & responses.
* Only coordinates work.
* Example:

```java
@RestController
@RequestMapping("/users")
public class UserController {
    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @PostMapping
    public User createUser(@RequestBody User user) {
        return userService.saveUser(user);
    }
}
```

### 2. Service Layer (Business Logic)

* Contains application logic & rules.
* Ensures reusability & testability.
* Example:

```java
@Service
public class UserService {
    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public User saveUser(User user) {
        if (userRepository.findById(user.getId()).isPresent()) {
            throw new RuntimeException("User already exists!");
        }
        return userRepository.save(user);
    }
}
```

### 3. Persistence Layer (Repository)

* Interacts with the database.
* Handles CRUD operations.
* Example:

```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {}
```

---

## 🔹 Why Service Layer?

* **Keeps Controller clean**.
* **Business logic is centralized** (can be reused across controllers, schedulers, other apps).
* **Easy to test** (unit tests for service without web layer).

👉 Controller = Waiter, Service = Chef, Repository = Kitchen Store.

---

## 🔹 Git & Backup Notes

### Adding Project to Git

1. **In IntelliJ** → `VCS → Enable Version Control Integration → Select Git`.
2. **Commit changes**: `Git → Commit`.
3. **Push to GitHub**: `Git → GitHub → Share Project on GitHub`.

### Using Terminal

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/username/repo-name.git
git branch -M main
git push -u origin main
```

### Backup with Git

* **Local backup**: Every commit is a snapshot inside `.git` folder.
* **Remote backup**: Push to GitHub/GitLab.
* If system crashes → `git clone https://github.com/username/repo-name.git` restores your project.

### Workflow for Daily Backup

```bash
git pull       # Get latest code
git add .      # Stage changes
git commit -m "Your message"
git push       # Upload to GitHub
```

👉 Git is your **version control + backup system**.

# Spring Boot MVC Notes

## 🔹 Presentation Layer (Controller)

The **Presentation Layer** handles HTTP requests, calls the Service Layer, and returns responses. It is the **coordinator** layer.

### @RestController

* Specialized version of `@Controller` with `@ResponseBody` built-in.
* Returns **data directly** (JSON, XML) instead of views.
* Example:

```java
@RestController
@RequestMapping("/users")
public class UserController {
    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findUserById(id);
    }
}
```

### How @RestController Works

1. Client sends request (e.g., POST JSON).
2. Spring maps JSON → `EmployeeDTO` via `@RequestBody`.
3. Controller processes the DTO.
4. Spring converts DTO → JSON response automatically.

---

# Spring Boot Annotations: @RequestBody, @ResponseBody, @PathVariable

## 🔹 1️⃣ @RequestBody

**Purpose:**

* Maps **HTTP request body** (usually JSON) to a **Java object**.
* Spring automatically converts JSON → Java object.

**When to Use:**

* Mostly in `POST` and `PUT` requests.

**Example:**

```java
@PostMapping("/employees")
public EmployeeDTO createEmployee(@RequestBody EmployeeDTO emp) {
    emp.setId(1L);
    return emp;
}
```

**Client Request (JSON):**

```json
{
  "firstName": "John",
  "lastName": "Doe",
  "employeeName": "John Doe"
}
```

✅ Spring converts this JSON → `EmployeeDTO emp` automatically.

---

## 🔹 2️⃣ @ResponseBody

**Purpose:**

* Tells Spring: **return Java object as HTTP response in JSON (or XML)**.
* Converts Java object → JSON automatically.

**When to Use:**

* With `@Controller` when returning data (not a view).
* **Not needed** if using `@RestController` (implicit).

**Example:**

```java
@GetMapping("/employees/{id}")
@ResponseBody
public EmployeeDTO getEmployee(@PathVariable Long id) {
    return employee;
}
```

* `employee` object is returned as JSON.

---

## 🔹 3️⃣ @PathVariable

**Purpose:**

* Binds **URL path variables** to method parameters.
* Extracts values from the URL itself.

**When to Use:**

* With `GET`, `PUT`, `PATCH`, `DELETE` requests where a resource is identified by ID or name.

**Example:**

```java
@GetMapping("/employees/{id}")
public EmployeeDTO getEmployee(@PathVariable Long id) {
    // id is taken from URL /employees/1 → id = 1
    return employee;
}
```

* URL: `GET /employees/1` → `id = 1`

---

## 🔹 When to Use Each

| Annotation    | When to Use                                                 | Notes                               |
| ------------- | ----------------------------------------------------------- | ----------------------------------- |
| @RequestBody  | When client sends **JSON in request body** (POST/PUT/PATCH) | Converts JSON → Java object         |
| @ResponseBody | When returning Java object as JSON                          | Implicit if using `@RestController` |
| @PathVariable | When a value is part of **URL path**                        | Example: `/employees/{id}`          |

---

## 🔹 Example Combining All Three

```java
@RestController
@RequestMapping("/employees")
public class EmployeeController {

    private EmployeeDTO employee;

    // POST: Add employee
    @PostMapping
    public EmployeeDTO createEmployee(@RequestBody EmployeeDTO emp) {
        emp.setId(1L);
        employee = emp;
        return employee;
    }

    // GET: Get employee by ID
    @GetMapping("/{id}")
    public EmployeeDTO getEmployee(@PathVariable Long id) {
        if (employee != null && employee.getId().equals(id)) {
            return employee;
        }
        return null;
    }
}
```

**Flow:**

1. Client **POST** `/employees` with JSON → `@RequestBody` fills `emp`.
2. Client **GET** `/employees/1` → `@PathVariable` gives `id = 1`.
3. Response returned as JSON automatically → `@ResponseBody` (implicit).

---

### ✅ Tip:

* Use **`@RequestBody`** when client sends JSON.
* Use **`@PathVariable`** for URL path values.
* Use **`@ResponseBody`** only with `@Controller`; unnecessary with `@RestController`.



## 🔹 DTO Class

**DTO (Data Transfer Object)** is used to **transfer data between layers**. It is **not persisted** in a database.

Example `EmployeeDTO`:

```java
import java.time.LocalDate;

public class EmployeeDTO {
    private Long id;
    private String firstName;
    private String lastName;
    private String employeeName;
    private String employeeEmail;
    private Integer employeeAge;
    private LocalDate employeeDateOfJoining;
    private boolean employeeIsActive;

    // Constructors, Getters, Setters
}
```

**Purpose:**

* Transfer data safely between layers.
* Hide sensitive fields.
* Enable input validation.

---

## 🔹 Difference Between Entity and DTO

| Feature        | Entity                 | DTO                                          |
| -------------- | ---------------------- | -------------------------------------------- |
| Purpose        | Maps to database table | Transfers data between layers / API          |
| Persistence    | Persistent             | Non-persistent                               |
| Annotations    | @Entity, @Table, @Id   | Usually none, may use validation annotations |
| Sensitive Data | May contain all fields | Contains only necessary fields               |
| Use Case       | Internal DB logic      | API response / request                       |

---

## 🔹 Simple REST Example with EmployeeDTO

**Controller with basic HTTP methods:**

```java
import org.springframework.web.bind.annotation.*;
import java.time.LocalDate;

@RestController
@RequestMapping("/employees")
public class EmployeeController {

    private EmployeeDTO employee; // single variable for simplicity

    @PostMapping
    public EmployeeDTO createEmployee(@RequestBody EmployeeDTO emp) {
        emp.setId(1L);
        employee = emp;
        return employee;
    }

    @GetMapping
    public EmployeeDTO getEmployee() {
        return employee;
    }

    @PutMapping
    public EmployeeDTO updateEmployee(@RequestBody EmployeeDTO updatedEmployee) {
        updatedEmployee.setId(employee.getId());
        employee = updatedEmployee;
        return employee;
    }

    @PatchMapping
    public EmployeeDTO patchEmployee(@RequestBody EmployeeDTO patch) {
        if (patch.getFirstName() != null) employee.setFirstName(patch.getFirstName());
        if (patch.getLastName() != null) employee.setLastName(patch.getLastName());
        if (patch.getEmployeeName() != null) employee.setEmployeeName(patch.getEmployeeName());
        if (patch.getEmployeeEmail() != null) employee.setEmployeeEmail(patch.getEmployeeEmail());
        if (patch.getEmployeeAge() != null) employee.setEmployeeAge(patch.getEmployeeAge());
        if (patch.getEmployeeDateOfJoining() != null) employee.setEmployeeDateOfJoining(patch.getEmployeeDateOfJoining());
        employee.setEmployeeIsActive(patch.isEmployeeIsActive());
        return employee;
    }

    @DeleteMapping
    public String deleteEmployee() {
        employee = null;
        return "Employee deleted!";
    }
}
```

### 🔹 How to Use

1. **POST /employees** → Add employee

```json
{
  "firstName": "John",
  "lastName": "Doe",
  "employeeName": "John Doe",
  "employeeEmail": "john.doe@example.com",
  "employeeAge": 30,
  "employeeDateOfJoining": "2025-09-23",
  "employeeIsActive": true
}
```

2. **GET /employees** → Retrieve employee
3. **PUT /employees** → Update entire employee
4. **PATCH /employees** → Update partial fields
5. **DELETE /employees** → Delete employee

### 🔹 Notes

* Currently stored **in memory**, not in database.
* Data disappears if app restarts.
* Demonstrates `@RestController` and HTTP method mapping clearly.

---

## 🔹 Mapping Explained

**Mapping in Spring Boot:**

1. URL mapping → `@PostMapping`, `@GetMapping`, etc.
2. JSON → DTO mapping → `@RequestBody EmployeeDTO emp`
3. DTO → JSON response mapping → Spring automatically converts returned DTO to JSON.

**Flow:**

```
Client JSON → @RequestBody → EmployeeDTO object → Controller logic → return EmployeeDTO → Spring converts → JSON Response to Client
```

**This shows how DTO works inside the controller without a database.**


# Spring Boot REST Example with All HTTP Mappings

## 🔹 EmployeeDTO Class

```java
import java.time.LocalDate;

public class EmployeeDTO {
    private Long id;
    private String firstName;
    private String lastName;
    private String employeeName;
    private String employeeEmail;
    private Integer employeeAge;
    private LocalDate employeeDateOfJoining;
    private boolean employeeIsActive;

    // Constructors
    public EmployeeDTO() {}

    public EmployeeDTO(Long id, String firstName, String lastName, String employeeName,
                       String employeeEmail, Integer employeeAge, LocalDate employeeDateOfJoining,
                       boolean employeeIsActive) {
        this.id = id;
        this.firstName = firstName;
        this.lastName = lastName;
        this.employeeName = employeeName;
        this.employeeEmail = employeeEmail;
        this.employeeAge = employeeAge;
        this.employeeDateOfJoining = employeeDateOfJoining;
        this.employeeIsActive = employeeIsActive;
    }

    // Getters and Setters
    // Add standard getters and setters for all fields
}
```

## 🔹 EmployeeController with All Mappings

```java
import org.springframework.web.bind.annotation.*;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;

@RestController
@RequestMapping("/employees")
public class EmployeeController {

    private List<EmployeeDTO> employees = new ArrayList<>(); // simple in-memory list
    private Long idCounter = 1L;

    // ---------------- POST: Create new employee ----------------
    @PostMapping
    public EmployeeDTO createEmployee(@RequestBody EmployeeDTO emp) {
        emp.setId(idCounter++); // assign unique ID
        employees.add(emp);
        return emp;
    }

    // ---------------- GET: Retrieve all employees ----------------
    @GetMapping
    public List<EmployeeDTO> getAllEmployees() {
        return employees;
    }

    // ---------------- GET: Retrieve single employee by ID ----------------
    @GetMapping("/{id}")
    public EmployeeDTO getEmployeeById(@PathVariable Long id) {
        return employees.stream().filter(e -> e.getId().equals(id)).findFirst().orElse(null);
    }

    // ---------------- PUT: Update entire employee ----------------
    @PutMapping("/{id}")
    public EmployeeDTO updateEmployee(@PathVariable Long id, @RequestBody EmployeeDTO updatedEmployee) {
        for (int i = 0; i < employees.size(); i++) {
            if (employees.get(i).getId().equals(id)) {
                updatedEmployee.setId(id);
                employees.set(i, updatedEmployee);
                return updatedEmployee;
            }
        }
        return null;
    }

    // ---------------- PATCH: Update partial fields ----------------
    @PatchMapping("/{id}")
    public EmployeeDTO patchEmployee(@PathVariable Long id, @RequestBody EmployeeDTO patch) {
        EmployeeDTO emp = employees.stream().filter(e -> e.getId().equals(id)).findFirst().orElse(null);
        if (emp != null) {
            if (patch.getFirstName() != null) emp.setFirstName(patch.getFirstName());
            if (patch.getLastName() != null) emp.setLastName(patch.getLastName());
            if (patch.getEmployeeName() != null) emp.setEmployeeName(patch.getEmployeeName());
            if (patch.getEmployeeEmail() != null) emp.setEmployeeEmail(patch.getEmployeeEmail());
            if (patch.getEmployeeAge() != null) emp.setEmployeeAge(patch.getEmployeeAge());
            if (patch.getEmployeeDateOfJoining() != null) emp.setEmployeeDateOfJoining(patch.getEmployeeDateOfJoining());
            emp.setEmployeeIsActive(patch.isEmployeeIsActive());
        }
        return emp;
    }

    // ---------------- DELETE: Remove employee ----------------
    @DeleteMapping("/{id}")
    public String deleteEmployee(@PathVariable Long id) {
        EmployeeDTO emp = employees.stream().filter(e -> e.getId().equals(id)).findFirst().orElse(null);
        if (emp != null) {
            employees.remove(emp);
            return "Employee deleted successfully!";
        } else {
            return "Employee not found!";
        }
    }
}
```

## 🔹 Description of HTTP Methods

| HTTP Method | Endpoint        | Description                                                                    |
| ----------- | --------------- | ------------------------------------------------------------------------------ |
| POST        | /employees      | Create a new employee. Body contains EmployeeDTO JSON.                         |
| GET         | /employees      | Retrieve all employees.                                                        |
| GET         | /employees/{id} | Retrieve a single employee by ID.                                              |
| PUT         | /employees/{id} | Update **entire employee** by ID. Body contains full EmployeeDTO.              |
| PATCH       | /employees/{id} | Update **partial fields** of employee by ID. Only non-null fields are updated. |
| DELETE      | /employees/{id} | Delete employee by ID.                                                         |



