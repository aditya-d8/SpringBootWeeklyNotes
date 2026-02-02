# 🧾 Spring Boot Auditing — Complete Notes

## 🌱 What is Spring Boot Auditing?

Spring Boot Auditing is a feature provided by **Spring Data JPA** that allows you to **automatically track metadata** such as:
- Who created a record
- When it was created
- Who last modified it
- When it was last modified

This is especially useful in applications where you need **traceability** and **accountability**.

---

## 🧠 Why Do We Use Auditing?

Auditing is used to automatically maintain history or metadata without writing repetitive code.

### ✅ Real-life examples:
- **Employee Management System** → Track which admin added or updated employee records.
- **eSign/Document System** → Record who uploaded, signed, or modified a document.
- **Finance/Inventory System** → Know who updated transaction or stock details.

---

## ⚙️ Key Annotations in Spring Boot Auditing

| Annotation | Description |
|-------------|-------------|
| `@EnableJpaAuditing` | Enables auditing in your Spring Boot application |
| `@EntityListeners(AuditingEntityListener.class)` | Activates auditing for a specific entity |
| `@CreatedDate` | Stores the creation timestamp |
| `@LastModifiedDate` | Stores the last modification timestamp |
| `@CreatedBy` | Stores the username of the creator |
| `@LastModifiedBy` | Stores the username of the modifier |

---

## 🧩 Step-by-Step Implementation

### 1️⃣ Enable JPA Auditing

Add `@EnableJpaAuditing` in your main application class.

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.data.jpa.repository.config.EnableJpaAuditing;

@SpringBootApplication
@EnableJpaAuditing
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

---

### 2️⃣ Implement AuditorAware

This class tells Spring who is currently logged in or performing the operation.

```java
import org.springframework.data.domain.AuditorAware;
import org.springframework.stereotype.Component;

import java.util.Optional;

@Component
public class AuditorAwareImpl implements AuditorAware<String> {

    @Override
    public Optional<String> getCurrentAuditor() {
        // Example: Fetch username from session or security context
        return Optional.of("Aditya"); // Hardcoded for demo
    }
}
```

> 🔹 In real projects, integrate this with Spring Security to fetch the logged-in user's name dynamically.

---

### 3️⃣ Create a Base Auditing Class (Best Practice)

Instead of repeating auditing fields in every entity, define a reusable superclass.

```java
import jakarta.persistence.MappedSuperclass;
import jakarta.persistence.EntityListeners;
import org.springframework.data.annotation.CreatedBy;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedBy;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

import java.time.LocalDateTime;

@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class AuditableBase {

    @CreatedBy
    private String createdBy;

    @CreatedDate
    private LocalDateTime createdDate;

    @LastModifiedBy
    private String modifiedBy;

    @LastModifiedDate
    private LocalDateTime modifiedDate;

    // Getters and Setters
    public String getCreatedBy() { return createdBy; }
    public void setCreatedBy(String createdBy) { this.createdBy = createdBy; }

    public LocalDateTime getCreatedDate() { return createdDate; }
    public void setCreatedDate(LocalDateTime createdDate) { this.createdDate = createdDate; }

    public String getModifiedBy() { return modifiedBy; }
    public void setModifiedBy(String modifiedBy) { this.modifiedBy = modifiedBy; }

    public LocalDateTime getModifiedDate() { return modifiedDate; }
    public void setModifiedDate(LocalDateTime modifiedDate) { this.modifiedDate = modifiedDate; }
}
```

> 🧠 `@MappedSuperclass` means this class is not an entity itself, but its fields are inherited by entities that extend it.

---

### 4️⃣ Use the Base Class in an Entity

Example entity: `Product`

```java
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Product extends AuditableBase {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String productName;
    private Double price;

    // Getters and Setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getProductName() { return productName; }
    public void setProductName(String productName) { this.productName = productName; }

    public Double getPrice() { return price; }
    public void setPrice(Double price) { this.price = price; }
}
```

---

### 5️⃣ Repository

```java
import org.springframework.data.jpa.repository.JpaRepository;

public interface ProductRepository extends JpaRepository<Product, Long> { }
```

---

### 6️⃣ Controller Example

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/products")
public class ProductController {

    @Autowired
    private ProductRepository productRepo;

    @PostMapping("/add")
    public Product addProduct(@RequestBody Product product) {
        return productRepo.save(product);
    }

    @GetMapping("/{id}")
    public Product getProduct(@PathVariable Long id) {
        return productRepo.findById(id).orElse(null);
    }
}
```

---

## 🧮 How It Works Internally

When you call `productRepo.save(product)`:

1. The **AuditingEntityListener** listens for persist/update events.
2. It sets:
    - `createdBy` and `createdDate` when record is created.
    - `modifiedBy` and `modifiedDate` when record is updated.
3. The `AuditorAware` implementation provides the username.

So, Spring automatically fills these fields — no need to manually set them.

---

## 🕵️ Example Output in Database

| id | product_name | price | created_by | created_date | modified_by | modified_date |
|----|---------------|--------|-------------|---------------|--------------|----------------|
| 1  | Laptop        | 55000  | Aditya      | 2025-10-04T11:45:33 | Aditya | 2025-10-04T11:45:33 |

---

## 🧱 Folder Structure Example

```
src/
 └── main/
     └── java/
         └── com/example/auditing/
             ├── MyApplication.java
             ├── AuditorAwareImpl.java
             ├── base/
             │    └── AuditableBase.java
             ├── entity/
             │    └── Product.java
             ├── repository/
             │    └── ProductRepository.java
             └── controller/
                  └── ProductController.java
```

---

## ✅ Benefits of Using Spring Boot Auditing

| Benefit | Description |
|----------|-------------|
| 🔁 **Automatic Metadata** | Automatically fills auditing fields |
| 🧩 **Reusability** | Common fields defined once in base class |
| 🧼 **Clean Code** | No duplication in each entity |
| 🧠 **Traceability** | Helps track who made what changes |
| 🔐 **Compliance** | Useful for audit trails and security review |

---

## ⚠️ Notes
- You must enable auditing via `@EnableJpaAuditing`.
- Use `@MappedSuperclass` for the base class (not `@Entity`).
- Make sure the database columns for auditing fields exist.
- `AuditorAware` should provide the current username or user ID.

---

## 🏁 Summary

| Concept | Explanation |
|----------|-------------|
| **What is it?** | Feature to track who created/modified an entity and when |
| **Annotations Used** | `@EnableJpaAuditing`, `@CreatedBy`, `@CreatedDate`, `@LastModifiedBy`, `@LastModifiedDate` |
| **Main Class** | Must have `@EnableJpaAuditing` |
| **Base Class** | Contains common auditing fields |
| **Entity** | Extends the base class |
| **AuditorAware** | Supplies the username performing the action |

---

### 💬 Example Summary in One Line:

> “Spring Boot Auditing automatically fills in *createdBy, createdDate, modifiedBy,* and *modifiedDate* fields using the `AuditorAware` implementation and `AuditingEntityListener` when entities are saved or updated.”


---

## 🌍 What is RestClient?

Think of `RestClient` as a **messenger** between your Spring Boot application and **another web server** (like a public API).

You tell it:

> “Hey, go to this URL, send this request, and bring me the response back.”

It’s like a **postman** who delivers your message (HTTP request) and brings back the reply (HTTP response).

---

## 🧩 Why we use RestClient?

When your Spring Boot app wants to **talk to another REST API**, for example:

* Get weather data from `https://api.weather.com`
* Fetch users from `https://jsonplaceholder.typicode.com/users`
* Send data to another server using POST request

You need something to make these HTTP calls easily — and that’s where `RestClient` helps.

---

## 🧠 Think of RestClient as:

| Task   | Real-life Example           | In Code               |
| ------ | --------------------------- | --------------------- |
| GET    | “Give me the list of users” | `restClient.get()`    |
| POST   | “Add a new user”            | `restClient.post()`   |
| PUT    | “Update this user info”     | `restClient.put()`    |
| DELETE | “Remove this user”          | `restClient.delete()` |

---

## ⚙️ Step-by-step Example

Let’s make a **real example** in Spring Boot using a free public API.

---

### 🪜 Step 1: Create a simple Spring Boot project

✅ **Dependencies**

* Spring Web

✅ **Spring Boot version**

* 3.2 or above (because `RestClient` works from Spring 6)

---

### 🪜 Step 2: Create a simple model class

Suppose we’re calling an API that gives user info.

**File:** `User.java`

```java
package com.example.demo.model;

public class User {
    private int id;
    private String name;
    private String username;
    private String email;

    // Getters & Setters
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

---

### 🪜 Step 3: Configure RestClient

We create one global bean for `RestClient`.

**File:** `AppConfig.java`

```java
package com.example.demo.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestClient;

@Configuration
public class AppConfig {

    @Bean
    public RestClient restClient(RestClient.Builder builder) {
        return builder
                .baseUrl("https://jsonplaceholder.typicode.com")
                .build();
    }
}
```

✅ This means every time you call an API, `RestClient` will start with this base URL.

---

### 🪜 Step 4: Create a Service class

**File:** `UserService.java`

```java
package com.example.demo.service;

import com.example.demo.model.User;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;

import java.util.Arrays;
import java.util.List;

@Service
public class UserService {

    private final RestClient restClient;

    public UserService(RestClient restClient) {
        this.restClient = restClient;
    }

    // 1️⃣ GET all users
    public List<User> getAllUsers() {
        User[] users = restClient.get()
                .uri("/users")
                .retrieve()
                .body(User[].class);
        return Arrays.asList(users);
    }

    // 2️⃣ GET user by ID
    public User getUserById(int id) {
        return restClient.get()
                .uri("/users/{id}", id)
                .retrieve()
                .body(User.class);
    }

    // 3️⃣ POST (Create new user)
    public User createUser(User user) {
        return restClient.post()
                .uri("/users")
                .body(user)
                .retrieve()
                .body(User.class);
    }
}
```

✅ Explanation:

* `.get()` → Send a GET request
* `.post()` → Send a POST request
* `.uri()` → Set the API endpoint
* `.retrieve()` → Execute the request
* `.body(Class)` → Convert JSON response to Java object

---

### 🪜 Step 5: Create a Controller

**File:** `UserController.java`

```java
package com.example.demo.controller;

import com.example.demo.model.User;
import com.example.demo.service.UserService;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    // GET all users
    @GetMapping("/users")
    public List<User> getUsers() {
        return userService.getAllUsers();
    }

    // GET one user
    @GetMapping("/users/{id}")
    public User getUser(@PathVariable int id) {
        return userService.getUserById(id);
    }

    // POST create user
    @PostMapping("/users")
    public User addUser(@RequestBody User user) {
        return userService.createUser(user);
    }
}
```

---

### 🪜 Step 6: Run and Test

Start your Spring Boot app and open in browser or Postman:

1. **GET all users**
   👉 `http://localhost:8080/api/users`

2. **GET user by ID**
   👉 `http://localhost:8080/api/users/1`

3. **POST create user**
   👉 `POST http://localhost:8080/api/users`
   With JSON body:

   ```json
   {
     "name": "Aditya",
     "username": "aditya123",
     "email": "aditya@example.com"
   }
   ```

---

## ✅ Summary (like a story)

| Step | What happens                                           | Example                                |
| ---- | ------------------------------------------------------ | -------------------------------------- |
| 1️⃣  | You create `RestClient` with a base URL                | `https://jsonplaceholder.typicode.com` |
| 2️⃣  | You call `.get()`, `.post()`, `.put()`, or `.delete()` | To perform REST operations             |
| 3️⃣  | You use `.uri()` to tell which API you want            | `/users/1`                             |
| 4️⃣  | You use `.retrieve().body()` to get the response       | Converts JSON → Java Object            |
| 5️⃣  | You handle it in your controller and return response   | REST → Frontend                        |

---

## 💡 Quick Analogy

| Real World                                               | RestClient World                            |
| -------------------------------------------------------- | ------------------------------------------- |
| You: “Postman, go to this address and get me user data.” | `restClient.get().uri("/users").retrieve()` |
| Postman: “Here is the JSON data you wanted.”             | `.body(User[].class)`                       |
| You: “Thanks, now show it on screen.”                    | Return it from controller                   |

---

This small-looking `.build()` is **very important** in Spring Boot — and it’s great that you’re asking about it because it shows you really want to understand what’s happening under the hood.

Let’s break it down in a **super simple way** 👇

---

## 💡 What does `.build()` mean?

Whenever you see something like this:

```java
RestClient client = builder
        .baseUrl("https://jsonplaceholder.typicode.com")
        .build();
```

It means:

> “Take everything I just configured using this builder, and **create the actual working RestClient object** that I can now use to make API calls.”

So `.build()` is the **final step** that **creates the real RestClient instance** from the builder.

---

## 🧩 Analogy — Think like you’re making a pizza 🍕

Let’s say you’re ordering a pizza:

1. You start with a pizza builder 🍕

   ```java
   Pizza.Builder builder = new Pizza.Builder();
   ```

2. You add your toppings one by one

   ```java
   builder.addCheese().addOlives().addOnions();
   ```

3. Finally, you **build** the pizza to get the final product:

   ```java
   Pizza myPizza = builder.build();
   ```

   👉 Now you can eat (or use) it!

---

In the same way:

* `RestClient.Builder` = your pizza maker
* `.baseUrl("...")`, `.defaultHeader("...")` = your toppings (configuration)
* `.build()` = makes the **final RestClient** object ready to use

---

## 🧱 Example — step by step

### Step 1: You start with a builder

Spring Boot automatically gives you a `RestClient.Builder` object.

```java
@Autowired
private RestClient.Builder builder;
```

### Step 2: You configure it

```java
builder.baseUrl("https://jsonplaceholder.typicode.com");
```

You can also add headers, interceptors, etc.

### Step 3: You build it

```java
RestClient restClient = builder.build();
```

Now `restClient` is a **fully configured, usable client**.

### Step 4: You use it

```java
String response = restClient.get()
        .uri("/posts")
        .retrieve()
        .body(String.class);
```

---

## ⚙️ Behind the scenes (technically)

When you call `.build()`:

* It collects all the settings you added (like base URL, headers)
* Creates an **immutable RestClient** object (which can’t be changed later)
* That `RestClient` is then ready to send real HTTP requests

---

## 🧾 Summary

| Step | Code                         | Meaning                                         |
| ---- | ---------------------------- | ----------------------------------------------- |
| 1️⃣  | `RestClient.Builder builder` | The “draft” object where you set configurations |
| 2️⃣  | `.baseUrl("https://...")`    | Add settings like URL, headers, etc.            |
| 3️⃣  | `.build()`                   | Create the final usable `RestClient`            |
| 4️⃣  | `restClient.get()...`        | Use it to call APIs                             |

---

## ✅ Quick Example to Remember

```java
RestClient client = RestClient.builder()
        .baseUrl("https://jsonplaceholder.typicode.com")
        .defaultHeader("Accept", "application/json")
        .build(); // 👈 this creates the actual client

String data = client.get()
        .uri("/users")
        .retrieve()
        .body(String.class);
```

Without `.build()`, your client is not ready to use —
you’ve only described **how** it should look, not **created** it yet.

---

Let’s go step by step and make it **super easy** to understand 💡

---

## 🌍 Situation

Right now, your `RestClient` has this line:

```java
.baseUrl("https://jsonplaceholder.typicode.com")
```

That means — by default — all your requests go to **that server**.

But what if you want to call **another server**?
For example:

* `https://api.github.com`
* `https://api.openweathermap.org`
* or some internal company API like `https://api.mycompany.in`

Then you have **2 options** 👇

---

## 🅰️ Option 1: Create multiple `RestClient` beans (Best practice for fixed APIs)

If you know in advance that your app will call multiple APIs,
you can create **different RestClients** — each with its own base URL.

### 🧱 Example

```java
@Configuration
public class AppConfig {

    @Bean
    public RestClient jsonPlaceholderClient(RestClient.Builder builder) {
        return builder
                .baseUrl("https://jsonplaceholder.typicode.com")
                .build();
    }

    @Bean
    public RestClient githubClient(RestClient.Builder builder) {
        return builder
                .baseUrl("https://api.github.com")
                .build();
    }
}
```

Now in your service, you can inject whichever one you need 👇

```java
@Service
public class ApiService {

    private final RestClient jsonClient;
    private final RestClient githubClient;

    public ApiService(RestClient jsonPlaceholderClient, RestClient githubClient) {
        this.jsonClient = jsonPlaceholderClient;
        this.githubClient = githubClient;
    }

    public void getUsersFromJsonPlaceholder() {
        var users = jsonClient.get()
                .uri("/users")
                .retrieve()
                .body(String.class);

        System.out.println("JSON Placeholder Users:");
        System.out.println(users);
    }

    public void getGitHubUser(String username) {
        var user = githubClient.get()
                .uri("/users/{username}", username)
                .retrieve()
                .body(String.class);

        System.out.println("GitHub User:");
        System.out.println(user);
    }
}
```

✅ So you can call:

```java
apiService.getUsersFromJsonPlaceholder();
apiService.getGitHubUser("octocat");
```

And they’ll hit **different servers** automatically.

---

## 🅱️ Option 2: Override the base URL dynamically (for runtime flexibility)

Sometimes you don’t know the target server in advance — it depends on user input or configuration.

In that case, you can build a new `RestClient` **on the fly** (without a fixed base URL).

### 🧱 Example

```java
@Service
public class DynamicApiService {

    private final RestClient.Builder builder;

    public DynamicApiService(RestClient.Builder builder) {
        this.builder = builder;
    }

    public String callDynamicApi(String baseUrl, String path) {
        RestClient client = builder.baseUrl(baseUrl).build();

        return client.get()
                .uri(path)
                .retrieve()
                .body(String.class);
    }
}
```

Then you can do:

```java
String jsonData = dynamicApiService.callDynamicApi(
    "https://jsonplaceholder.typicode.com",
    "/posts"
);

String githubData = dynamicApiService.callDynamicApi(
    "https://api.github.com",
    "/users/octocat"
);
```

✅ Works for any server — fully dynamic!

---

## 💡 Important Notes

| Case                                                   | Recommended Way                                                    |
| ------------------------------------------------------ | ------------------------------------------------------------------ |
| You call fixed servers (e.g., GitHub, JSONPlaceholder) | Use multiple `RestClient` beans                                    |
| You call variable servers (user input, configuration)  | Create dynamic RestClient using `RestClient.Builder`               |
| You want to set custom headers or tokens per server    | Use different `RestClient` with `.defaultHeader()` or interceptors |

---

## 🔒 Bonus: Adding headers (for secure APIs)

If a public server requires an API key or token:

```java
@Bean
public RestClient weatherApi(RestClient.Builder builder) {
    return builder
            .baseUrl("https://api.openweathermap.org")
            .defaultHeader("Authorization", "Bearer your_token_here")
            .build();
}
```

Now all calls made by `weatherApi` automatically include that header.

---

### 🧾 Summary

| Scenario               | What you do                                           | Example                            |
| ---------------------- | ----------------------------------------------------- | ---------------------------------- |
| Call 1 fixed server    | `.baseUrl("https://jsonplaceholder.typicode.com")`    | Normal use                         |
| Call 2+ known servers  | Create multiple beans                                 | `jsonClient`, `githubClient`       |
| Call any random server | Build RestClient dynamically at runtime               | `builder.baseUrl(baseUrl).build()` |
| Use authentication     | Add `.defaultHeader("Authorization", "Bearer token")` | For secure APIs                    |

---



---

### 🧠 Concept — Sending Headers with `RestClient`

When you make a request using `RestClient`, you can attach **HTTP headers** (like `Content-Type`, `Authorization`, etc.) using the `.header()` or `.headers()` methods.

You can set headers either:

1. **Globally** — for all requests (in your configuration)
2. **Per request** — when you call `.get()`, `.post()`, etc.

---

### ✅ Example — Sending headers per request

Let’s say you want to call this URL:

```
https://es-staging3.cdac.in/esign/3.3/signdoc
```

and send custom headers like:

* `Content-Type: application/xml`
* `Authorization: Basic xyz123`

---

#### Example Code:

```java
package com.example.demo.service;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;
import org.springframework.http.ResponseEntity;

@Service
public class EsignService {

    @Autowired
    private RestClient restClient;

    public String getEsignData() {
        ResponseEntity<String> response = restClient.get()
                .uri("https://es-staging3.cdac.in/esign/3.3/signdoc")
                .header("Content-Type", "application/xml")
                .header("Authorization", "Basic xyz123")
                .retrieve()
                .toEntity(String.class);

        return response.getBody();
    }
}
```

---

### 🧩 Explanation:

* `restClient.get()` → You’re making a GET request.
* `.uri("...")` → Full endpoint (can be absolute or relative to your base URL).
* `.header("key", "value")` → Adds HTTP headers.
* `.retrieve()` → Sends the request.
* `.toEntity(String.class)` → Converts the response into a `ResponseEntity<String>` object.
* `.getBody()` → Extracts only the body of the response.

---

### 🧠 Tip — Global Headers (Optional)

If you always send the same headers (like an API key or authorization), set them **once** in your configuration:

```java
@Bean
public RestClient restClient(RestClient.Builder builder) {
    return builder
            .baseUrl("https://es-staging3.cdac.in/esign/3.3")
            .defaultHeader("Authorization", "Basic xyz123")
            .defaultHeader("Content-Type", "application/xml")
            .build();
}
```

Then you can just call:

```java
restClient.get()
    .uri("/signdoc")
    .retrieve()
    .toEntity(String.class);
```

---



---

## 🧠 1️⃣ What are 4xx and 5xx errors?

When you call an API (like CDAC eSign or any public REST API), the server responds with an **HTTP status code**.
They tell you **what happened** with your request.

| Code Range | Type            | Meaning                               | Example                                            |
| ---------- | --------------- | ------------------------------------- | -------------------------------------------------- |
| **2xx**    | ✅ Success       | Everything is OK                      | 200 OK, 201 Created                                |
| **4xx**    | ❌ Client Error  | Something wrong with **your request** | 400 Bad Request, 401 Unauthorized, 404 Not Found   |
| **5xx**    | ⚠️ Server Error | Something wrong on **server side**    | 500 Internal Server Error, 503 Service Unavailable |

---

## 🧩 Example:

* `400` → maybe your XML is invalid.
* `401` → your API key or authorization header is wrong.
* `404` → wrong URL.
* `500` → CDAC server issue.
* `503` → service temporarily unavailable.

---

## 🧠 2️⃣ How to Handle Errors in RestClient

Spring Boot’s `RestClient` has a method called `.onStatus()` that lets you handle specific HTTP status codes.

---

### ✅ Example — Error Handling in RestClient

```java
package com.example.demo.service;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;
import org.springframework.http.HttpStatus;
import org.springframework.web.client.RestClientException;

@Service
public class EsignService {

    @Autowired
    private RestClient restClient;

    public String getEsignData() {
        try {
            String response = restClient.get()
                    .uri("https://es-staging3.cdac.in/esign/3.3/signdoc")
                    .header("Content-Type", "application/xml")
                    .retrieve()
                    // Handle 4xx errors
                    .onStatus(HttpStatus::is4xxClientError, (req, res) -> {
                        throw new RuntimeException("Client Error: " + res.getStatusCode());
                    })
                    // Handle 5xx errors
                    .onStatus(HttpStatus::is5xxServerError, (req, res) -> {
                        throw new RuntimeException("Server Error: " + res.getStatusCode());
                    })
                    .body(String.class);

            return response;

        } catch (RestClientException e) {
            System.err.println("Error occurred while calling API: " + e.getMessage());
            return "Failed to call API";
        } catch (Exception e) {
            e.printStackTrace();
            return "Unexpected error occurred";
        }
    }
}
```

---

### 🔍 Explanation:

* `.onStatus(HttpStatus::is4xxClientError, ...)`
  → Handles any 4xx errors (client-side problems).

* `.onStatus(HttpStatus::is5xxServerError, ...)`
  → Handles any 5xx errors (server-side problems).

* `RestClientException`
  → Catches any network-level issues (like timeouts, connection refused, etc.).

---

### 🧠 Tip — Logging the Error Body

You can even read the error response from the server like this:

```java
.onStatus(HttpStatus::is4xxClientError, (req, res) -> {
    String errorBody = res.getBody(String.class);
    throw new RuntimeException("Client Error: " + res.getStatusCode() + " - " + errorBody);
})
```

---

### ✅ Summary:

| Concept              | Meaning                                                     |
| -------------------- | ----------------------------------------------------------- |
| 2xx                  | Everything OK                                               |
| 4xx                  | Problem in your request (invalid input, unauthorized, etc.) |
| 5xx                  | Problem in server (internal error, temporary down)          |
| `.onStatus()`        | Used to handle error codes gracefully                       |
| `.retrieve().body()` | Fetch the actual data if success                            |

---


---

# 🌟 SPRING BOOT RESTCLIENT Summary — (Optional )

---

## 🔹 1. What is `RestClient`?

* `RestClient` is a **new, modern HTTP client** introduced in **Spring Framework 6 / Spring Boot 3.2**.
* It’s the **replacement for `RestTemplate`** (which is now in maintenance mode).
* It’s **synchronous**, **easy to use**, and supports a **fluent builder style** just like `WebClient`.

---

## 🔹 2. Why use RestClient?

✅ Easy to write and readable code
✅ Supports setting headers, body, query params, etc.
✅ Supports handling errors cleanly
✅ Reusable and testable (you can inject it as a Bean)
✅ Works well for simple to moderately complex REST calls

---

## 🔹 3. Real-Life Example

You want to call an **external API** like:

```
https://jsonplaceholder.typicode.com/users
```

and get the response.

### 🔸 Step 1 — Create a configuration class

```java
package com.example.demo.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestClient;

@Configuration
public class AppConfig {

    // ✅ Creates a single RestClient Bean for the whole app
    @Bean
    public RestClient restClient(RestClient.Builder builder) {
        return builder
                .baseUrl("https://jsonplaceholder.typicode.com") // sets base URL for API
                .defaultHeader("Accept", "application/json")    // optional default header
                .build();  // builds the final RestClient object
    }
}
```

🧠 **Explanation:**

* `RestClient.Builder` → used to configure the client (base URL, headers, interceptors).
* `.baseUrl()` → sets a common base URL for all API calls.
* `.defaultHeader()` → headers sent with every request.
* `.build()` → finalizes the configuration and returns a ready-to-use RestClient instance.

---

### 🔸 Step 2 — Use the RestClient in a Service

```java
package com.example.demo.service;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;

@Service
public class UserService {

    @Autowired
    private RestClient restClient;

    public String getUsers() {
        // Calling the external API using GET request
        String response = restClient.get()
                .uri("/users")               // relative to baseUrl set in AppConfig
                .retrieve()                  // prepares to send the request
                .body(String.class);         // converts response body to String

        return response;
    }
}
```

🧠 **Explanation:**

* `.get()` → starts building a GET request.
* `.uri("/users")` → endpoint relative to your base URL.
* `.retrieve()` → sends the request to the server.
* `.body(String.class)` → extracts response body as a String.

---

## 🔹 4. Using Full URL (No Base URL)

If your API doesn’t share a common base URL (e.g., CDAC eSign):

```java
String response = restClient.get()
        .uri("https://es-staging3.cdac.in/esign/3.3/signdoc")
        .header("Content-Type", "application/xml")   // set headers for this request
        .header("Authorization", "Basic xyz123")
        .retrieve()
        .body(String.class);
```

---

## 🔹 5. Sending POST Requests with Body

CDAC eSign uses POST to send XML or JSON. Example:

```java
String requestXml = "<EsignRequest>...</EsignRequest>";

String response = restClient.post()
        .uri("https://es-staging3.cdac.in/esign/3.3/signdoc")
        .header("Content-Type", "application/xml")
        .body(requestXml)     // your XML body
        .retrieve()
        .body(String.class);

System.out.println("Response: " + response);
```

🧠 **Explanation:**

* `.post()` → builds a POST request.
* `.body()` → sends data to the server (String, Object, etc.).
* `.retrieve()` → executes the call.
* `.body(String.class)` → reads server response as a String.

---

## 🔹 6. Adding Query Parameters

```java
String response = restClient.get()
        .uri(uriBuilder -> uriBuilder
            .path("/search")
            .queryParam("q", "aditya")
            .queryParam("page", 2)
            .build())
        .retrieve()
        .body(String.class);
```

---

## 🔹 7. Getting Full Response (Status + Headers + Body)

```java
import org.springframework.http.ResponseEntity;

ResponseEntity<String> response = restClient.get()
        .uri("/users/1")
        .retrieve()
        .toEntity(String.class);   // gets full ResponseEntity

System.out.println("Status: " + response.getStatusCode());
System.out.println("Headers: " + response.getHeaders());
System.out.println("Body: " + response.getBody());
```

---

## 🔹 8. Handling Errors — 4xx and 5xx

### 🧠 Status Codes

| Type            | Code Range | Meaning                                                 |
| --------------- | ---------- | ------------------------------------------------------- |
| ✅ Success       | 2xx        | Everything OK                                           |
| ❌ Client Error  | 4xx        | Problem with your request (bad XML, unauthorized, etc.) |
| ⚠️ Server Error | 5xx        | Problem on server (service down, internal error)        |

---

### ✅ Example: Error Handling with `.onStatus()`

```java
try {
    String response = restClient.get()
            .uri("https://es-staging3.cdac.in/esign/3.3/signdoc")
            .retrieve()
            // handle 4xx errors (client errors)
            .onStatus(status -> status.is4xxClientError(), (req, res) -> {
                String errorBody = res.getBody(String.class);
                throw new RuntimeException("Client Error: " + res.getStatusCode() + " - " + errorBody);
            })
            // handle 5xx errors (server errors)
            .onStatus(status -> status.is5xxServerError(), (req, res) -> {
                String errorBody = res.getBody(String.class);
                throw new RuntimeException("Server Error: " + res.getStatusCode() + " - " + errorBody);
            })
            .body(String.class);

    System.out.println(response);
} catch (Exception e) {
    System.err.println("Error calling API: " + e.getMessage());
}
```

🧠 **Explanation:**

* `.onStatus()` → lets you intercept and handle HTTP errors before reading the body.
* `is4xxClientError()` → checks if status code is between 400–499.
* `is5xxServerError()` → checks if status code is between 500–599.

---

## 🔹 9. Using `.toEntity()` vs `.body()`

| Method             | Returns                                  | When to use                           |
| ------------------ | ---------------------------------------- | ------------------------------------- |
| `.body(Class)`     | Only the response body                   | When you only care about content      |
| `.toEntity(Class)` | ResponseEntity (status + headers + body) | When you need to inspect HTTP details |

---

## 🔹 10. Reusable Clients for Multiple APIs

If you use multiple servers (e.g., CDAC + JSONPlaceholder):

```java
@Bean("cdacClient")
public RestClient cdacClient(RestClient.Builder builder) {
    return builder.baseUrl("https://es-staging3.cdac.in/esign/3.3")
            .defaultHeader("Content-Type", "application/xml")
            .build();
}

@Bean("jsonClient")
public RestClient jsonClient(RestClient.Builder builder) {
    return builder.baseUrl("https://jsonplaceholder.typicode.com")
            .build();
}
```

Then inject the specific client using `@Qualifier("cdacClient")`.

---

## 🔹 11. Commonly Used Methods Summary

| Method             | Purpose                | Example                                        |
| ------------------ | ---------------------- | ---------------------------------------------- |
| `.get()`           | Send GET request       | `restClient.get().uri("/data")`                |
| `.post()`          | Send POST request      | `restClient.post().uri("/save").body(obj)`     |
| `.put()`           | Update resource        | `restClient.put().uri("/update").body(obj)`    |
| `.delete()`        | Delete resource        | `restClient.delete().uri("/remove/1")`         |
| `.header()`        | Add single header      | `.header("Authorization", "Bearer token")`     |
| `.defaultHeader()` | Add global header      | `.defaultHeader("Accept", "application/json")` |
| `.onStatus()`      | Error handling         | `.onStatus(HttpStatus::is5xxServerError, ...)` |
| `.toEntity()`      | Get ResponseEntity     | `.retrieve().toEntity(String.class)`           |
| `.body()`          | Get response body only | `.retrieve().body(String.class)`               |

---

## 🔹 12. Common Interview Questions

| Question                                     | Simple Answer                                                                                    |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| What is RestClient?                          | A new, modern, synchronous HTTP client in Spring Framework 6 / Boot 3.2, replacing RestTemplate. |
| Difference between RestClient and WebClient? | RestClient is synchronous (blocking), WebClient is asynchronous (non-blocking).                  |
| What is `.build()` used for?                 | To create a final immutable RestClient from the builder configuration.                           |
| How do you handle errors?                    | Using `.onStatus()` for 4xx/5xx or catching `RestClientException`.                               |
| How to send headers in RestClient?           | `.header("key", "value")` or `.defaultHeader()` for all requests.                                |
| Can we send POST body?                       | Yes, use `.body(Object)` before `.retrieve()`.                                                   |

---

---

# 🔹 Project: `RestClientDemo` (Optinal for Learning )

**Purpose:** Learn how to call external APIs with RestClient in Spring Boot.

---

## 1️⃣ Project Structure

```
RestClientDemo
│
├─ src/main/java/com/example/demo
│   ├─ DemoApplication.java
│   ├─ config/RestClientConfig.java
│   ├─ service/UserService.java
│   └─ controller/UserController.java
│
└─ pom.xml
```

---

## 2️⃣ `pom.xml` Dependencies

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>RestClientDemo</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <!-- Optional: JSON processing -->
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
        </dependency>
    </dependencies>
</project>
```

---

## 3️⃣ RestClient Configuration (`RestClientConfig.java`)

```java
package com.example.demo.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestClient;

@Configuration
public class RestClientConfig {

    @Bean
    public RestClient restClient(RestClient.Builder builder) {
        return builder
                .baseUrl("https://jsonplaceholder.typicode.com") // base URL
                .defaultHeader("Accept", "application/json")    // default header
                .build();                                        // build RestClient
    }
}
```

---

## 4️⃣ Service Layer (`UserService.java`)

```java
package com.example.demo.service;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;
import org.springframework.http.ResponseEntity;

@Service
public class UserService {

    @Autowired
    private RestClient restClient;

    // GET all users
    public String getAllUsers() {
        return restClient.get()
                .uri("/users")
                .retrieve()
                .body(String.class);
    }

    // GET single user by ID
    public String getUserById(int id) {
        return restClient.get()
                .uri("/users/" + id)
                .retrieve()
                .body(String.class);
    }

    // POST: create new user
    public String createUser(String name, String username, String email) {
        String jsonBody = String.format("{\"name\":\"%s\",\"username\":\"%s\",\"email\":\"%s\"}", name, username, email);
        return restClient.post()
                .uri("/users")
                .header("Content-Type", "application/json")
                .body(jsonBody)
                .retrieve()
                .body(String.class);
    }

    // PUT: update existing user
    public String updateUser(int id, String name, String username, String email) {
        String jsonBody = String.format("{\"name\":\"%s\",\"username\":\"%s\",\"email\":\"%s\"}", name, username, email);
        return restClient.put()
                .uri("/users/" + id)
                .header("Content-Type", "application/json")
                .body(jsonBody)
                .retrieve()
                .body(String.class);
    }

    // DELETE user
    public String deleteUser(int id) {
        ResponseEntity<String> response = restClient.delete()
                .uri("/users/" + id)
                .retrieve()
                .toEntity(String.class);

        return "Status Code: " + response.getStatusCode();
    }
}
```

---

## 5️⃣ Controller Layer (`UserController.java`)

```java
package com.example.demo.controller;

import com.example.demo.service.UserService;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;
    public UserController(UserService userService) { this.userService = userService; }

    @GetMapping
    public String getAllUsers() {
        return userService.getAllUsers();
    }

    @GetMapping("/{id}")
    public String getUser(@PathVariable int id) {
        return userService.getUserById(id);
    }

    @PostMapping
    public String createUser(@RequestParam String name,
                             @RequestParam String username,
                             @RequestParam String email) {
        return userService.createUser(name, username, email);
    }

    @PutMapping("/{id}")
    public String updateUser(@PathVariable int id,
                             @RequestParam String name,
                             @RequestParam String username,
                             @RequestParam String email) {
        return userService.updateUser(id, name, username, email);
    }

    @DeleteMapping("/{id}")
    public String deleteUser(@PathVariable int id) {
        return userService.deleteUser(id);
    }
}
```

---

## 6️⃣ DemoApplication (`DemoApplication.java`)

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## 7️⃣ How to Test

* Run the application: `mvn spring-boot:run`
* Test endpoints in **Postman** or browser:

| Request          | URL                                                                                | Notes                          |
| ---------------- | ---------------------------------------------------------------------------------- | ------------------------------ |
| GET all users    | `http://localhost:8080/api/users`                                                  | Calls JSONPlaceholder `/users` |
| GET user by ID   | `http://localhost:8080/api/users/1`                                                | `/users/1`                     |
| POST create user | `http://localhost:8080/api/users?name=John&username=john123&email=john@mail.com`   | Sends JSON body                |
| PUT update user  | `http://localhost:8080/api/users/1?name=Jane&username=jane123&email=jane@mail.com` | Update existing user           |
| DELETE user      | `http://localhost:8080/api/users/1`                                                | Deletes user                   |

✅ This project shows: **GET, POST, PUT, DELETE**, **headers**, **body**, **base URL**, `.build()`, and `.retrieve()`.

---

## 8️⃣ Notes / Tips

* `.baseUrl()` → sets common server, can still use absolute URL for different API.
* `.defaultHeader()` → for global headers like `Content-Type`, `Authorization`.
* `.retrieve()` → executes the request.
* `.body(Class)` → fetch only response body.
* `.toEntity(Class)` → fetch full response (status + headers + body).
* `.onStatus()` → handle 4xx/5xx errors gracefully.



---

# 🌟 RestClient Production-Ready Mini Project

---

## 1️⃣ Project Structure

```
RestClientProdDemo
│
├─ src/main/java/com/example/demo
│   ├─ DemoApplication.java
│   ├─ config/RestClientConfig.java
│   ├─ service/UserService.java
│   └─ controller/UserController.java
│
└─ pom.xml
```

---

## 2️⃣ `pom.xml` Dependencies

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>RestClientProdDemo</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <dependencies>
        <!-- Spring Boot Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <!-- Jackson JSON processing -->
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
        </dependency>
        <!-- JAXB for XML support -->
        <dependency>
            <groupId>jakarta.xml.bind</groupId>
            <artifactId>jakarta.xml.bind-api</artifactId>
        </dependency>
    </dependencies>
</project>
```

---

## 3️⃣ RestClient Configuration (`RestClientConfig.java`)

```java
package com.example.demo.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestClient;

@Configuration
public class RestClientConfig {

    @Bean
    public RestClient restClient(RestClient.Builder builder) {
        return builder
                .baseUrl("https://jsonplaceholder.typicode.com") // default base URL
                .defaultHeader("Accept", "application/json")    // default header for all requests
                .build();
    }
}
```

---

## 4️⃣ Service Layer (`UserService.java`)

```java
package com.example.demo.service;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.client.RestClientException;

@Service
public class UserService {

    @Autowired
    private RestClient restClient;

    // ---------------- GET all users ----------------
    public String getAllUsers() {
        try {
            return restClient.get()
                    .uri("/users")
                    .retrieve()
                    .onStatus(HttpStatus::is4xxClientError, (req, res) -> {
                        String body = res.getBody(String.class);
                        throw new RuntimeException("Client Error: " + res.getStatusCode() + " " + body);
                    })
                    .onStatus(HttpStatus::is5xxServerError, (req, res) -> {
                        String body = res.getBody(String.class);
                        throw new RuntimeException("Server Error: " + res.getStatusCode() + " " + body);
                    })
                    .body(String.class);
        } catch (RestClientException e) {
            return "Network error: " + e.getMessage();
        }
    }

    // ---------------- GET user by ID ----------------
    public String getUserById(int id) {
        try {
            return restClient.get()
                    .uri("/users/" + id)
                    .retrieve()
                    .body(String.class);
        } catch (Exception e) {
            return "Error fetching user: " + e.getMessage();
        }
    }

    // ---------------- POST create user ----------------
    public String createUser(String name, String username, String email) {
        String jsonBody = String.format("{\"name\":\"%s\",\"username\":\"%s\",\"email\":\"%s\"}", name, username, email);
        try {
            return restClient.post()
                    .uri("/users")
                    .header("Content-Type", "application/json")
                    .body(jsonBody)
                    .retrieve()
                    .body(String.class);
        } catch (Exception e) {
            return "Error creating user: " + e.getMessage();
        }
    }

    // ---------------- PUT update user ----------------
    public String updateUser(int id, String name, String username, String email) {
        String jsonBody = String.format("{\"name\":\"%s\",\"username\":\"%s\",\"email\":\"%s\"}", name, username, email);
        try {
            return restClient.put()
                    .uri("/users/" + id)
                    .header("Content-Type", "application/json")
                    .body(jsonBody)
                    .retrieve()
                    .body(String.class);
        } catch (Exception e) {
            return "Error updating user: " + e.getMessage();
        }
    }

    // ---------------- DELETE user ----------------
    public String deleteUser(int id) {
        try {
            ResponseEntity<String> response = restClient.delete()
                    .uri("/users/" + id)
                    .retrieve()
                    .toEntity(String.class);

            return "Deleted user, status: " + response.getStatusCode();
        } catch (Exception e) {
            return "Error deleting user: " + e.getMessage();
        }
    }

    // ---------------- GET with Query Parameters ----------------
    public String searchUsers(String name) {
        return restClient.get()
                .uri(uriBuilder -> uriBuilder
                        .path("/users")
                        .queryParam("name", name)
                        .build())
                .retrieve()
                .body(String.class);
    }

    // ---------------- POST XML Example (CDAC style) ----------------
    public String sendXml(String xmlBody) {
        try {
            // Using HTTPBin for XML demo
            return restClient.post()
                    .uri("https://httpbin.org/post")
                    .header("Content-Type", "application/xml")
                    .body(xmlBody)
                    .retrieve()
                    .body(String.class);
        } catch (Exception e) {
            return "Error sending XML: " + e.getMessage();
        }
    }
}
```

---

## 5️⃣ Controller Layer (`UserController.java`)

```java
package com.example.demo.controller;

import com.example.demo.service.UserService;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;
    public UserController(UserService userService) { this.userService = userService; }

    @GetMapping
    public String getAllUsers() {
        return userService.getAllUsers();
    }

    @GetMapping("/{id}")
    public String getUser(@PathVariable int id) {
        return userService.getUserById(id);
    }

    @GetMapping("/search")
    public String searchUser(@RequestParam String name) {
        return userService.searchUsers(name);
    }

    @PostMapping
    public String createUser(@RequestParam String name,
                             @RequestParam String username,
                             @RequestParam String email) {
        return userService.createUser(name, username, email);
    }

    @PutMapping("/{id}")
    public String updateUser(@PathVariable int id,
                             @RequestParam String name,
                             @RequestParam String username,
                             @RequestParam String email) {
        return userService.updateUser(id, name, username, email);
    }

    @DeleteMapping("/{id}")
    public String deleteUser(@PathVariable int id) {
        return userService.deleteUser(id);
    }

    @PostMapping("/send-xml")
    public String sendXml(@RequestBody String xmlBody) {
        return userService.sendXml(xmlBody);
    }
}
```

---

## 6️⃣ DemoApplication (`DemoApplication.java`)

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## 7️⃣ How to Test

### GET Users:

```
GET http://localhost:8080/api/users
```

### GET User by ID:

```
GET http://localhost:8080/api/users/1
```

### POST Create User:

```
POST http://localhost:8080/api/users?name=John&username=john123&email=john@mail.com
```

### PUT Update User:

```
PUT http://localhost:8080/api/users/1?name=Jane&username=jane123&email=jane@mail.com
```

### DELETE User:

```
DELETE http://localhost:8080/api/users/1
```

### GET with Query Parameter:

```
GET http://localhost:8080/api/users/search?name=Leanne
```

### POST XML (CDAC style demo):

```
POST http://localhost:8080/api/users/send-xml
Body (raw XML):
<EsignRequest>
    <Name>Aditya</Name>
    <Purpose>Test XML POST</Purpose>
</EsignRequest>
```

---

## 8️⃣ Features Included (Production Ready)

✅ GET, POST, PUT, DELETE
✅ Query parameters
✅ JSON body POST/PUT
✅ XML POST (CDAC-style)
✅ Error handling for 4xx/5xx with `.onStatus()`
✅ Network exception handling (`RestClientException`)
✅ Logging possible via `System.out.println()` or Spring Boot logging
✅ Base URL + default headers configuration via `.builder()`

---

This is **complete and practical** — you can now test **real HTTP requests** and see how **RestClient works in depth**.

---









