# 📘 Hibernate & JPA Complete Notes

---

## 1. What is Hibernate?

* Hibernate is an **ORM (Object Relational Mapping) framework** for Java.
* Maps **Java classes to database tables** automatically.
* Avoids writing raw SQL by using Java objects.
* Works with multiple databases: PostgreSQL, MySQL, Oracle, etc.
* Provides **HQL (Hibernate Query Language)** and caching for performance.

---

## 2. What is JPA?

* **JPA (Java Persistence API)** is a **specification** for ORM in Java.
* Defines interfaces and annotations for mapping Java objects to database tables.
* Hibernate is the **most popular implementation** of JPA.
* Other implementations: EclipseLink, OpenJPA.

---

## 3. Difference between Hibernate and JPA

| Feature        | JPA                       | Hibernate                                  |
| -------------- | ------------------------- | ------------------------------------------ |
| Type           | Specification (interface) | Framework (implementation)                 |
| Implementation | Any JPA provider          | Actual library implementing JPA            |
| Query Language | JPQL                      | HQL + JPQL + Native SQL                    |
| Caching        | Limited standard caching  | Advanced caching available                 |
| Vendor Lock-in | No                        | Yes (if using Hibernate-specific features) |

---

## 4. Key Features of Hibernate & JPA

* **ORM** → Map classes to tables.
* **Auto DDL** → Auto-create/update tables.
* **Caching** → Improves performance.
* **HQL/JPQL** → Object-oriented query language.
* **Transaction Management** → Handle commit/rollback.
* **Annotations** → Define table/column, keys, indexes in code.

---

## 5. Hibernate Configuration (`application.properties`)

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/mydb
spring.datasource.username=postgres
spring.datasource.password=1234

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
```

**Explanation**:

| Property            | Meaning                                                    |
| ------------------- | ---------------------------------------------------------- |
| `ddl-auto=update`   | Hibernate auto-creates/updates tables from entity classes  |
| `show-sql=true`     | Prints SQL queries in console                              |
| `format_sql=true`   | Formats printed SQL to be readable                         |
| `database-platform` | Tells Hibernate which SQL dialect to use (PostgreSQL here) |

---

## 6. Primary Key, Foreign Key, Unique Constraint, Index

### ✅ Primary Key

* Unique identifier for a table row.
* Cannot be null.
* Example: `@Id`

### ✅ Foreign Key

* Links one table to another.
* Example: Orders belong to a User.
* `@ManyToOne` + `@JoinColumn`

### ✅ Unique Constraint

* Ensures no duplicates in a column.
* Example: Email must be unique.
* `@Column(unique=true)` or `@UniqueConstraint` at table level.

### ✅ Index

* Improves search, sorting, and joins.
* Example: `@Index(columnList="username")`
* Database automatically uses index in queries.

---

## 7. Example Code (User & Orders)

```java
import jakarta.persistence.*;

@Entity
@Table(
    name = "users",
    uniqueConstraints = @UniqueConstraint(name = "uk_user_email", columnNames = "email"),
    indexes = @Index(name = "idx_username", columnList = "username")
)
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String username;

    @Column(nullable = false, unique = true)
    private String email;

    @Column(nullable = false)
    private String password;

    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL, orphanRemoval = true)
    private java.util.List<Order> orders = new java.util.ArrayList<>();
}

@Entity
@Table(
    name = "orders",
    indexes = @Index(name = "idx_order_date", columnList = "orderDate")
)
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String productName;

    @Column(nullable = false)
    private Double amount;

    @Column(nullable = false)
    private java.time.LocalDate orderDate;

    @ManyToOne
    @JoinColumn(name = "user_id", nullable = false, foreignKey = @ForeignKey(name="fk_order_user"))
    private User user;
}
```

---

## 8. Usage Example

```java
User user = new User();
user.setUsername("john_doe");
user.setEmail("john@example.com");
user.setPassword("secret");

Order order = new Order();
order.setProductName("Laptop");
order.setAmount(80000.0);
order.setOrderDate(java.time.LocalDate.now());
order.setUser(user);

userRepository.save(user);
orderRepository.save(order);
```

---

## 9. Spring Boot Project Structure

```
spring-boot-hibernate-jpa/
│
├─ src/main/java/com/example/demo/
│   ├─ DemoApplication.java        # Main Spring Boot class
│   ├─ entity/
│   │   ├─ User.java               # User entity
│   │   └─ Order.java              # Order entity
│   ├─ repository/
│   │   ├─ UserRepository.java     # User repository
│   │   └─ OrderRepository.java    # Order repository
│   └─ controller/
│       ├─ UserController.java     # User REST endpoints
│       └─ OrderController.java    # Order REST endpoints
│
├─ src/main/resources/
│   └─ application.properties      # DB & Hibernate config
└─ pom.xml                         # Maven dependencies
```

---

## 10. PostgreSQL Installation Notes

1. Download PostgreSQL from [https://www.postgresql.org/download/](https://www.postgresql.org/download/)
2. Run the installer and follow instructions.
3. During installation, set a password for the `postgres` user.
4. After installation, verify:

   ```bash
   psql -U postgres
   ```
5. Create a database:

   ```sql
   CREATE DATABASE mydb;
   ```
6. PostgreSQL default port: `5432`

---

## 11. DBeaver Installation & Usage Notes

* **DBeaver** is a database management tool to connect, manage, and query databases.
* Download from [https://dbeaver.io/download/](https://dbeaver.io/download/)
* Supports PostgreSQL, MySQL, Oracle, SQL Server, etc.

### Steps to Connect PostgreSQL in DBeaver:

1. Open DBeaver → New Database Connection.
2. Select PostgreSQL.
3. Enter connection details:

    * Host: `localhost`
    * Port: `5432`
    * Database: `mydb`
    * Username: `postgres`
    * Password: Your password
4. Test connection and click Finish.
5. You can now browse tables, run SQL queries, and manage data visually.

**Use of DBeaver:**

* Create, read, update, delete database records.
* Execute SQL queries directly.
* Visualize relationships between tables.
* Manage multiple databases easily.

---

## 12. Real-World Notes

* **Indexes** → For frequently searched fields (`username`, `orderDate`).
* **Unique Constraint** → Prevent duplicates (`email`, `Aadhaar`).
* **Primary Key** → Unique row identity.
* **Foreign Key** → Maintain entity relationships.
* **Hibernate config** → Auto-generate tables, log SQL, connect to DB.
* **DBeaver** → Useful for managing and querying DB visually.
* **PostgreSQL** → Reliable open-source relational database for storing data.

# Complete, easy-to-understand guide to **Spring Data JPA repositories** 

What repository **interfaces** are, why you `extends JpaRepository`, how Spring turns method names into queries (rules & keywords), the built-in repository operations, JPQL vs native SQL (when and how to use each), return types (`List` vs `Optional`), configuration, transactions and a short working example you can copy-paste. I’ll pepper in the authoritative references so you can dig deeper. 

---

# 1) What **is** a Spring Data JPA *repository interface* and *why* use it?

* A repository interface is an interface you write (no implementation) that Spring Data JPA implements for you at runtime. It gives you ready-made CRUD operations, query generation from method names, support for JPQL / native queries via `@Query`, and integration with JPA `EntityManager`. This removes a lot of boilerplate (no DAO/DAOImpl classes to write manually). 

**Benefits**

* CRUD out-of-the-box (save, findAll, findById, delete...). ([Home][2])
* Create queries by naming methods (e.g. `findByEmailAndStatus`) — Spring parses method names into JPQL behind the scenes. ([Home][3])
* Use `@Query` for JPQL or native SQL when needed. ([Baeldung on Kotlin][4])
* Integrates with Spring transactions and boot auto-configuration (easy setup). ([Home][5])

---

# 2) How to **write** a repository — minimal example

Entity:

```java
import jakarta.persistence.*;

@Entity
@Table(name = "users")        // optional; JPQL uses entity name
public class User {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String username;
    private String email;
    private boolean active;
    // getters/setters, constructors
}
```

Repository interface (the simple form):

```java
import org.springframework.data.jpa.repository.JpaRepository;

public interface UserRepository extends JpaRepository<User, Long> {
    // derived query:
    Optional<User> findByEmail(String email);

    // derived query returning multiple:
    List<User> findByActiveTrue();

    // custom JPQL:
    @Query("select u from User u where lower(u.username) = lower(:name)")
    List<User> findByUsernameIgnoreCase(@Param("name") String name);

    // native SQL:
    @Query(value = "SELECT * FROM users WHERE email = :email", nativeQuery = true)
    User findByEmailNative(@Param("email") String email);
}
```

* `extends JpaRepository<User, Long>`: this gives you all common JPA repository methods (save, findAll, findById, delete, flush, saveAndFlush, deleteInBatch, etc.). Use `JpaRepository` when you want full JPA features; alternatives are `CrudRepository` (minimal CRUD) and `PagingAndSortingRepository` (adds sorting/paging). 

---

# 3) What `extends JpaRepository` actually gives you (built-in methods)

Key methods you’ll get without writing any code (selected, common ones):

* `S save(S entity)` — insert or update.
* `Optional<T> findById(ID id)` — fetch by id.
* `List<T> findAll()` — fetch all.
* `List<T> findAllById(Iterable<ID> ids)`
* `void deleteById(ID id)`, `void delete(T entity)`, `void deleteAll()`
* `void flush()` — flush persistence context to DB.
* `S saveAndFlush(S entity)` — save and flush immediately.
* `void deleteInBatch(Iterable<T> entities)` / `deleteAllInBatch()` (bulk deletes).


---

# 4) **Query creation from method names** — rules & patterns

Spring parses repository method names into queries. Important ideas:

### Anatomy

`<action><subject>By<Predicate><OptionalOrder>`
Example: `findDistinctTop3ByLastNameIgnoreCaseOrderByAgeDesc(String lastName)`

### Common *action* prefixes

* `find…By`, `read…By`, `get…By` — return entity or collection.
* `count…By` — returns a number.
* `exists…By` — returns boolean.
* `delete…By`, `remove…By` — delete operations.
  (You can also use `findTop`, `findFirst` plus numeric suffix to limit results.) ([Home][6])

### Predicate keywords you can use inside the `By` clause

`And`, `Or`, `Is`, `Equals`, `Between`, `LessThan`, `LessThanEqual`, `GreaterThan`, `GreaterThanEqual`, `Like`, `NotLike`, `StartingWith`, `EndingWith`, `Containing`, `In`, `NotIn`, `True`, `False`, `IsNull`, `IsNotNull`, `IgnoreCase`, `OrderBy`, `Distinct`, `Top`, `First`... and many more. Example: `findByAgeGreaterThanAndStatusIn(...)`. ([Home][6])


---

# 5) Built-in **query method types** (quick list + description)

* `find…By` — returns entities or collections.
* `get…By`, `read…By` — synonyms of `find`.
* `count…By` — counts rows matching predicate.
* `exists…By` — checks existence, returns `boolean`.
* `delete…By` / `remove…By` — deletes rows matching predicate; returns `void` or `long` (depending on method signature).
* `findTopN…By` / `findFirst…By` — limit results.
* `Distinct` — ensure distinct results.
  These are documented in the Spring Data reference (query-keywords and query-methods sections). ([Home][6])

---

# 6) **JPQL** vs **Native SQL** — differences and when to use which

### JPQL (Java Persistence Query Language)

* JPQL is object-oriented: you query entity names and properties (`select u from User u where u.email = :email`). It is portable across JPA providers and databases. Use it when you want portability and to work with entity mappings & relations easily (joins, fetches). Example:

```java
@Query("select u from User u where u.email = :email")
User findByEmailJPQL(@Param("email") String email);
```

### Native SQL

* Native queries are raw database SQL; they use table/column names and database syntax. Use native when:

    * You need DB-specific features (window functions, vendor-specific SQL, CTEs).
    * You have a very complex query that would be painful in JPQL/Criteria.
    * You need a performance-tuned SQL that the DB optimiser handles better than what JPQL generates.

```java
@Query(value = "SELECT u.* FROM users u WHERE u.email = :email", nativeQuery = true)
User findByEmailNative(@Param("email") String email);
```

**Key differences**

* JPQL is portable and queries entities; native SQL is database-specific and queries tables.
* Parameters: JPQL supports named parameters across JPA implementations; native named-parameter support can be provider-specific (Hibernate supports it), and positional parameters in native queries are 1-based (`?1`). ([Baeldung on Kotlin][4])

---

# 7) Return types: `List` vs `Optional` vs single entity vs projections

* `List<T>` — use when the query can return 0..N results. If there are no results, repository returns an empty `List`. Good for multi-row queries.
* `Optional<T>` — use when you expect *at most one* result (single row) and want to avoid `null`. Typical with `findById` or `findByEmail` if email is unique. If the query returns no results, you get `Optional.empty()`. If the query returns >1 row, you’ll get an exception — so use only for queries guaranteed unique.
* `T` (raw entity) — if you declare a single entity return and the query returns no row, you get `null` (not recommended — prefer `Optional`).
* `Stream<T>` — for streaming results; remember to close stream or mark transactional.
* DTO projections — you can have repository methods return interfaces or DTO classes (constructor expression in JPQL: `select new com.example.UserDto(u.id, u.email) from User u where ...`). Useful to avoid loading whole entity. ([Baeldung on Kotlin][4])

**Rule of thumb:** use `List` for multi-row, `Optional` for single-row lookups, DTOs for performance-sensitive projections.

---

# 8) `@Query` examples — JPQL, DTO projection, native

**JPQL (entity fields, portable):**

```java
@Query("select new com.example.dto.UserSummary(u.id, u.username, u.email) " +
       "from User u where u.active = true")
List<UserSummary> findActiveUserSummaries();
```

This uses JPQL constructor expression to populate a DTO.

**Native (raw SQL):**

```java
@Query(value = "SELECT id, username, email FROM users WHERE active = 1", nativeQuery = true)
List<Object[]> findActiveUsersNative(); // or map to DTO with SqlResultSetMapping
```

Mapping native results to DTOs requires extra care (e.g., `@SqlResultSetMapping` or use Spring/JPA provider-specific features).

**Named parameters note:** JPQL named params (`:email`) are standard; native named param support depends on provider (Hibernate supports it). Positional params in native SQL are provider-dependent and typically 1-based.

---

# 9) Configuration (Spring Boot and manual)

**Spring Boot (recommended)**
If you include `spring-boot-starter-data-jpa` and a `DataSource` on the classpath, Spring Boot auto-configures JPA and repositories for you (you usually just set `spring.datasource.*` and `spring.jpa.*` in `application.properties`). Auto-configuration will enable `@EnableJpaRepositories` equivalent behavior for you.
`application.properties` minimal example:

```
spring.datasource.url=jdbc:postgresql://localhost:5432/mydb
spring.datasource.username=app
spring.datasource.password=secret
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

**Manual Java configuration (non-Boot)** — simple example:

```java
@Configuration
@EnableTransactionManagement
@EnableJpaRepositories(basePackages = "com.example.repositories")
public class JpaConfig {
  @Bean
  public LocalContainerEntityManagerFactoryBean entityManagerFactory(DataSource ds) { ... }

  @Bean
  public PlatformTransactionManager transactionManager(EntityManagerFactory emf) {
      return new JpaTransactionManager(emf);
  }
}
```



---

# 10) Transactions: what to expect (read vs write)

* By default, the **CRUD methods** provided by Spring Data JPA’s base implementation are transactional. For read operations the framework marks them as `readOnly = true` where applicable; write operations use a plain transactional boundary. If you write custom declared query methods, they may not automatically inherit transactional semantics and you can annotate repositories/methods with `@Transactional` if you need. In practice most people annotate the **service layer** with `@Transactional` (so one service method can call several repository methods in a single transaction). ([Home][9])

---

# 11) Custom repository implementation (when you need custom code)

If you need custom behavior beyond queries, create a custom interface and implementation:

```java
public interface UserRepositoryCustom {
    void customBatchUpdateSomething();
}

public class UserRepositoryImpl implements UserRepositoryCustom {
    @PersistenceContext
    private EntityManager em;

    @Override
    public void customBatchUpdateSomething() {
       // use em.createQuery(...) or JDBC batch logic
    }
}

public interface UserRepository extends JpaRepository<User,Long>, UserRepositoryCustom {
    // derived queries...
}
```

Naming rule: `UserRepositoryImpl` (Impl suffix) will be picked up automatically. Alternatively you can set a different implementation postfix with `@EnableJpaRepositories`. Documentation covers the conventions.

---

# 12) Complete minimal working example (copy-paste)

Entity, repository, service — quick runnable snippets.

`User.java`:

```java
@Entity
public class User {
  @Id @GeneratedValue
  private Long id;
  private String username;
  private String email;
  private boolean active;
  // constructors/getters/setters
}
```

`UserRepository.java`:

```java
public interface UserRepository extends JpaRepository<User, Long> {

  // single (unique) result:
  Optional<User> findByEmail(String email);

  // multiple result:
  List<User> findByActiveTrue();

  // JPQL:
  @Query("select u from User u where lower(u.username) = lower(:name)")
  List<User> findByUsernameIgnoreCase(@Param("name") String name);

  // native:
  @Query(value = "SELECT * FROM users WHERE email = :email", nativeQuery = true)
  User findByEmailNative(@Param("email") String email);
}
```

`UserService.java`:

```java
@Service
@Transactional
public class UserService {
    private final UserRepository repo;
    public UserService(UserRepository repo){ this.repo = repo; }

    public Optional<User> findByEmail(String email) {
        return repo.findByEmail(email); // returns Optional -> safe handling
    }

    public List<User> findActiveUsers() {
        return repo.findByActiveTrue(); // returns empty list if none
    }
}
```

Controller (simple use):

```java
@RestController
@RequiredArgsConstructor
public class UserController {
   private final UserService service;

   @GetMapping("/user-by-email")
   public ResponseEntity<User> getByEmail(@RequestParam String email){
       return service.findByEmail(email)
           .map(ResponseEntity::ok)
           .orElseGet(() -> ResponseEntity.notFound().build());
   }
}
```

---

# 13) Best practices & tips

* **Prefer derived queries** for simple cases — readable and maintainable.
* **Use JPQL** for portable, entity-aware queries; **native** only when necessary. ([Baeldung on Kotlin][4])
* **Use `Optional`** for single-result lookups to avoid `null`.
* **Annotate service methods with `@Transactional`** to manage multi-repository transactions; repository-level transactions exist for CRUD but service-level is clearer and recommended. ([Home][9])
* **DTO projections** are often better than returning full entities for read-only APIs (less data fetched, fewer lazy-loading surprises).
* Watch method-name parsing edge cases (property names containing keywords like `In` or `Between`) — if ambiguous, use `@Query`.
---

# 14) Quick cheat-sheet: common method examples

* `Optional<User> findByEmail(String email)` — unique lookup.
* `List<User> findByActiveTrue()` — boolean property.
* `List<User> findByUsernameContaining(String fragment)` — SQL `LIKE %fragment%`.
* `List<User> findByAgeBetween(int low, int high)` — range.
* `long countByActiveTrue()` — count.
* `boolean existsByUsername(String username)` — exists.
* `void deleteByLastLoginBefore(LocalDate date)` — delete by condition.
* `List<User> findTop3ByOrderByCreatedDateDesc()` — top 3 newest.



---

## 1. Simple **complete example** (Entity + Repository + Service + Controller)

We’ll make a **User management** example.

### `User.java` (Entity)

```java
import jakarta.persistence.*;

@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String username;
    private String email;
    private boolean active;

    // Constructors
    public User() {}
    public User(String username, String email, boolean active) {
        this.username = username;
        this.email = email;
        this.active = active;
    }

    // Getters and Setters
    public Long getId() { return id; }
    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public boolean isActive() { return active; }
    public void setActive(boolean active) { this.active = active; }
}
```

---

### `UserRepository.java` (Repository Interface)

```java
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;
import java.util.Optional;

public interface UserRepository extends JpaRepository<User, Long> {

    // Derived query examples
    Optional<User> findByEmail(String email);      // find single user by email
    List<User> findByActiveTrue();                 // find all active users
    List<User> findByUsernameContaining(String part); // like '%part%'
}
```

---

### `UserService.java` (Service Layer)

```java
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Optional;

@Service
public class UserService {

    private final UserRepository repo;

    public UserService(UserRepository repo) {
        this.repo = repo;
    }

    // Save user (transactional write operation)
    @Transactional
    public User saveUser(User user) {
        return repo.save(user);
    }

    // Read operation (transactional readOnly = true for optimization)
    @Transactional(readOnly = true)
    public Optional<User> findByEmail(String email) {
        return repo.findByEmail(email);
    }

    @Transactional(readOnly = true)
    public List<User> findActiveUsers() {
        return repo.findByActiveTrue();
    }
}
```

---

### `UserController.java` (REST Controller)

```java
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/users")
public class UserController {

    private final UserService service;

    public UserController(UserService service) {
        this.service = service;
    }

    // POST: create user
    @PostMapping
    public ResponseEntity<User> createUser(@RequestBody User user) {
        User saved = service.saveUser(user);
        return ResponseEntity.ok(saved);
    }

    // GET: find by email
    @GetMapping("/by-email")
    public ResponseEntity<User> getByEmail(@RequestParam String email) {
        return service.findByEmail(email)
                .map(ResponseEntity::ok)
                .orElseGet(() -> ResponseEntity.notFound().build());
    }

    // GET: all active users
    @GetMapping("/active")
    public ResponseEntity<List<User>> getActiveUsers() {
        return ResponseEntity.ok(service.findActiveUsers());
    }
}
```

---

### `application.properties`

```properties
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

> With this setup, you can run the Spring Boot app and call APIs:

* `POST /users` with JSON body:

  ```json
  {
    "username": "aditya",
    "email": "aditya@test.com",
    "active": true
  }
  ```
* `GET /users/by-email?email=aditya@test.com`
* `GET /users/active`

---

## 2. **When are derived queries used?**

👉 Derived queries are used **when you want simple queries** that can be expressed directly from method names without writing JPQL/SQL.

Examples:

* `findByEmail(String email)` → `select u from User u where u.email = ?1`
* `findByActiveTrue()` → `select u from User u where u.active = true`
* `findByUsernameContaining(String part)` → `select u from User u where u.username like %?1%`

**Format**:
`<Prefix><Property><ConditionKeyword>`

* Prefix: `findBy`, `countBy`, `existsBy`, `deleteBy`
* Property: must match entity property (case-sensitive in camelCase)
* Condition: `Containing`, `GreaterThan`, `Between`, `In`, `IgnoreCase`, etc.

Example:

```java
List<User> findTop3ByActiveTrueOrderByUsernameAsc();
```

This means: **give me top 3 active users sorted by username ascending**.

---

## 3. **What is `@Transactional`?**

`@Transactional` = Spring annotation that marks a method as **transactional** → all DB operations inside either **commit together or rollback together**.

* If method executes successfully → commit.
* If it throws a runtime exception → rollback.

### Example without `@Transactional`

```java
public void registerUser(User user) {
    repo.save(user);
    sendEmail(user); // if this fails, user is still saved!
}
```

### Example with `@Transactional`

```java
@Transactional
public void registerUser(User user) {
    repo.save(user);
    sendEmail(user); // if this throws exception → user save is rolled back
}
```

* Use `@Transactional` on **write operations** (insert, update, delete).
* Use `@Transactional(readOnly = true)` for **read-only queries** → improves performance.
* Usually placed at **service layer**, not controller.

---

✅ So, in your example:

* `UserService.saveUser()` has `@Transactional` because saving must be atomic.
* `UserService.findByEmail()` has `@Transactional(readOnly = true)` because it only reads.


---

# **Spring Data JPA: Sorting and OrderBy Notes**

---

## **1. What is Sorting?**

* Sorting = arranging data in a **specific order** before sending it from DB.
* Types of sorting:

    1. **Ascending (ASC)** → small → big, A → Z, 1 → 100.
    2. **Descending (DESC)** → big → small, Z → A, 100 → 1.

**Example:**

* Sort users alphabetically by name → `Aditya, Ankit, John`.
* Sort employees by salary descending → `60000, 50000, 40000`.

**Real-time use cases:**

* E-commerce → sort products by price, rating, popularity.
* HR system → sort employees by name, salary, joining date.
* Banking → sort transactions by date or amount.

---

## **2. Sorting in Spring Data JPA**

Spring provides **two main ways** to sort data:

### **A. OrderBy in Derived Queries (Fixed Sorting)**

* Add `OrderBy` directly in the repository method name.
* Format:

```
findAllBy[Conditions]OrderBy<FieldName>Asc|Desc
```

**Examples:**

```java
List<Employee> findAllByOrderByEmployeeNameAsc();   // Sort by name ascending
List<Employee> findAllByOrderBySalaryDesc();       // Sort by salary descending
List<Employee> findByActiveTrueOrderBySalaryAsc(); // Sort filtered employees by salary ascending
```

**Rules:**

* Use **entity field name** in method name.
* Suffix `Asc` → ascending, `Desc` → descending.
* Can combine with **conditions** like `findByActiveTrue`.

---

### **B. Dynamic Sorting using `Sort` class**

* Flexible sorting at runtime.
* Client can choose **field** and **direction** dynamically.
* `Sort` class is part of Spring Data JPA.

**Repository:**

```java
List<Employee> findAll(Sort sort);
List<Employee> findByActiveTrue(Sort sort);
```

**Service Example:**

```java
import org.springframework.data.domain.Sort;

public List<Employee> getEmployeesDynamicSort(String field, String direction) {
    Sort sort = direction.equalsIgnoreCase("desc") ?
                Sort.by(field).descending() :
                Sort.by(field).ascending();
    return employeeRepository.findAll(sort);
}
```

**Controller Example:**

```java
@GetMapping("/employees/sorted")
public List<Employee> getSorted(@RequestParam String field,
                                @RequestParam(defaultValue="asc") String direction) {
    return employeeService.getEmployeesDynamicSort(field, direction);
}
```

**API Calls:**

* `GET /employees/sorted?field=salary&direction=asc` → sort by salary ascending.
* `GET /employees/sorted?field=employeeName&direction=desc` → sort by name descending.

**Why use dynamic sorting?**

* Avoid writing many fixed methods like `findAllByOrderBySalaryAsc()`, `findAllByOrderBySalaryDesc()`.
* Lets client decide **field and order** at runtime.

---

## **3. Built-in Spring Data JPA Sorting Methods**

* `findAll(Sort sort)` → sort all entities.
* `findAllBy[Condition](Sort sort)` → filter + sort.

**Example:**

```java
List<Employee> findAll(Sort.by("salary").descending()); // sort all by salary desc
List<Employee> findByActiveTrue(Sort.by("employeeName").ascending()); // active employees by name asc
```

---

## **4. Ascending vs Descending**

| Type       | Meaning     | Example                            |
| ---------- | ----------- | ---------------------------------- |
| Ascending  | Small → Big | Name: A → Z, Salary: 40000 → 60000 |
| Descending | Big → Small | Name: Z → A, Salary: 60000 → 40000 |

---

## **5. Real-time Example (Employee Management)**

### **Entity**

```java
@Entity
public class Employee {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String employeeName;
    private Double salary;
}
```

### **Repository**

```java
public interface EmployeeRepository extends JpaRepository<Employee, Long> {
    List<Employee> findAllByOrderByEmployeeNameAsc();
    List<Employee> findAllByOrderBySalaryDesc();
    List<Employee> findAll(Sort sort);
}
```

### **Service**

```java
public List<Employee> getEmployeesSortedByName() {
    return repo.findAllByOrderByEmployeeNameAsc();
}

public List<Employee> getEmployeesSortedBySalaryDesc() {
    return repo.findAllByOrderBySalaryDesc();
}

public List<Employee> getEmployeesDynamicSort(String field, String direction) {
    Sort sort = direction.equalsIgnoreCase("desc") ?
                Sort.by(field).descending() :
                Sort.by(field).ascending();
    return repo.findAll(sort);
}
```

### **Controller**

```java
@PostMapping("/employees")  // add employee
public Employee addEmployee(@RequestBody Employee emp) { return service.saveEmployee(emp); }

@GetMapping("/employees/sorted-name") // fixed sorting
public List<Employee> getByName() { return service.getEmployeesSortedByName(); }

@GetMapping("/employees/sorted-salary") // fixed sorting
public List<Employee> getBySalary() { return service.getEmployeesSortedBySalaryDesc(); }

@GetMapping("/employees/sorted") // dynamic sorting
public List<Employee> getSorted(@RequestParam String field, @RequestParam(defaultValue="asc") String direction) {
    return service.getEmployeesDynamicSort(field, direction);
}
```

---

## **6. Key Takeaways**

1. **OrderBy in method name** → simple, fixed sorting.
2. **Sort parameter** → flexible, dynamic, runtime sorting.
3. Always prefer **dynamic sorting** in APIs for real-time projects.
4. Ascending = small → big, Descending = big → small.
5. Combine sorting with **filtering** using derived queries.

---


---

# 📘 Notes: EmployeeController Example with Sorting

### 🔹 1. Controller Class

```java
@RestController
public class EmployeeController {
    
    @Autowired
    private EmployeeRepository emrepo;
```

* `@RestController` → makes this a REST controller (all methods return JSON by default).
* `@Autowired` → injects the `EmployeeRepository` to interact with the database.

---

### 🔹 2. Add Employee API

```java
@PostMapping("/add")
public ResponseEntity<Employee> addEmployee(@RequestBody @Valid Employee em) {
    try {
        if (em.getEmployeeName() == null || em.getEmployeeName().isBlank()) {
            throw new RuntimeException("Employee name is mandatory");
        }
        return new ResponseEntity<>(emrepo.save(em), HttpStatus.OK);
    } catch (Exception e) {
        System.out.println("Exception occurred: " + e.getMessage());
        throw e;  
    }
}
```

* **POST `/add`**
* Takes `Employee` object from the request body (JSON).
* Uses validation (`@Valid`) to check rules defined in `Employee` entity.
* If `employeeName` is blank → throws an exception.
* If valid → saves employee in DB and returns saved object with `200 OK`.

✅ Example request (POST):

```json
{
  "employeeName": "Aditya",
  "employeeRole": "Developer"
}
```

✅ Example response:

```json
{
  "id": 1,
  "employeeName": "Aditya",
  "employeeRole": "Developer"
}
```

---

### 🔹 3. Get Employees Sorted API

```java
@GetMapping("/get")
public List<Employee> getEmployeesSorted() {
    return emrepo.findAll(
        Sort.by(Sort.Order.asc("employeeName"))
            .and(Sort.by(Sort.Order.asc("employeeRole")))
    );
}
```

* **GET `/get`**
* Fetches all employees from DB.
* Sorts results by:

    1. `employeeName` in ascending order.
    2. If names are same, then sorts by `employeeRole` in ascending order.

✅ Example response (sorted list):

```json
[
  {
    "id": 2,
    "employeeName": "Aditya",
    "employeeRole": "Developer"
  },
  {
    "id": 3,
    "employeeName": "Aditya",
    "employeeRole": "Manager"
  },
  {
    "id": 1,
    "employeeName": "Suresh",
    "employeeRole": "Tester"
  }
]
```

Here:

* First sorted by `employeeName` → "Aditya" comes before "Suresh".
* For the same name "Aditya", sorted by `employeeRole` → "Developer" comes before "Manager".

---

### 🔹 4. Real-time Use

* **`/add`**: Add new employees.
* **`/get`**: Fetch sorted employees for dashboards/reports.
* Sorting helps present data in **alphabetical order** or **role-based order** so users can find information easily.

---

✅ **Summary of your example:**

* `POST /add` → Adds an employee with validation.
* `GET /get` → Returns all employees sorted by `employeeName` and `employeeRole`.

---



# 📘 Dynamic Sorting in Spring Data JPA

### 🔹 1. What is Dynamic Sorting?

* **Static sorting** → hardcoded in code (`Sort.by("employeeName")`).
* **Dynamic sorting** → user can **choose field** (e.g., `employeeName` or `employeeRole`) and **direction** (`asc` or `desc`) from the request.
* Very useful for **APIs and dashboards** where users want to sort data differently each time.

---

### 🔹 2. Example Controller with Dynamic Sorting

```java
@GetMapping("/get")
public List<Employee> getEmployeesSorted(
        @RequestParam(defaultValue = "employeeName") String sortBy,
        @RequestParam(defaultValue = "asc") String direction) {

    // Build Sort object dynamically
    Sort sort = direction.equalsIgnoreCase("asc")
                ? Sort.by(sortBy).ascending()
                : Sort.by(sortBy).descending();

    return emrepo.findAll(sort);
}
```

---

### 🔹 3. How it Works

1. User sends request with query params `sortBy` and `direction`.
2. Controller reads them and builds a `Sort` object.
3. Repository applies sorting to database query.

---

### 🔹 4. Example Calls

✅ Sort by **employeeName** ascending (default):

```
http://localhost:8080/get
```

✅ Sort by **employeeName** descending:

```
http://localhost:8080/get?sortBy=employeeName&direction=desc
```

✅ Sort by **employeeRole** ascending:

```
http://localhost:8080/get?sortBy=employeeRole&direction=asc
```

✅ Sort by **employeeRole** descending:

```
http://localhost:8080/get?sortBy=employeeRole&direction=desc
```

---

### 🔹 5. Multi-field Dynamic Sorting

If you want to allow **multiple fields** (like `employeeName,employeeRole`), you can split query param:

```java
@GetMapping("/get")
public List<Employee> getEmployeesSorted(
        @RequestParam(defaultValue = "employeeName") String[] sortBy,
        @RequestParam(defaultValue = "asc") String direction) {

    Sort sort = direction.equalsIgnoreCase("asc")
                ? Sort.by(sortBy).ascending()
                : Sort.by(sortBy).descending();

    return emrepo.findAll(sort);
}
```

➡ Request:

```
/get?sortBy=employeeName&sortBy=employeeRole&direction=asc
```

---

### 🔹 6. Real-time Use Cases

* **Employee Directory** → user can sort by name, role, or id.
* **E-commerce Products** → sort by price (asc/desc), rating, or category.
* **Reports** → sort by date, amount, or status dynamically.

---

✅ **In summary:**

* Dynamic sorting = let user decide sorting column & direction.
* Implement using `@RequestParam` + `Sort.by()`.
* Makes your API **flexible** and **reusable**.

---



# 📘 Complete EmployeeController Example (Static + Dynamic Sorting)

```java
@RestController
public class EmployeeController {

    @Autowired
    private EmployeeRepository emrepo;

    // ----------------- Add Employee -----------------
    @PostMapping("/add")
    public ResponseEntity<Employee> addEmployee(@RequestBody @Valid Employee em) {
        try {
            if (em.getEmployeeName() == null || em.getEmployeeName().isBlank()) {
                throw new RuntimeException("Employee name is mandatory");
            }
            return new ResponseEntity<>(emrepo.save(em), HttpStatus.OK);
        } catch (Exception e) {
            System.out.println("Exception occurred: " + e.getMessage());
            throw e;  // Re-throw to be handled globally
        }
    }

    // ----------------- Static Multi-field Sorting -----------------
    // Example: First by employeeName ASC, then by employeeRole ASC
    @GetMapping("/get-static")
    public List<Employee> getEmployeesSortedStatic() {
        return emrepo.findAll(
            Sort.by(Sort.Order.asc("employeeName"))
                .and(Sort.by(Sort.Order.asc("employeeRole")))
        );
    }

    // ----------------- Dynamic Sorting -----------------
    // User provides sort field & direction in query params
    @GetMapping("/get-dynamic")
    public List<Employee> getEmployeesSortedDynamic(
            @RequestParam(defaultValue = "employeeName") String sortBy,
            @RequestParam(defaultValue = "asc") String direction) {

        Sort sort = direction.equalsIgnoreCase("asc")
                    ? Sort.by(sortBy).ascending()
                    : Sort.by(sortBy).descending();

        return emrepo.findAll(sort);
    }
}
```

---

# 📘 How It Works

### 1. Add Employee

* **POST** `/add`
* Request body (JSON):

```json
{
  "employeeName": "Aditya",
  "employeeRole": "Developer"
}
```

---

### 2. Static Multi-field Sorting

* **GET** `/get-static`
* Always sorts by:

    1. `employeeName` ASC
    2. If names are same → `employeeRole` ASC

✅ Example response:

```json
[
  { "id": 2, "employeeName": "Aditya", "employeeRole": "Developer" },
  { "id": 3, "employeeName": "Aditya", "employeeRole": "Manager" },
  { "id": 1, "employeeName": "Suresh", "employeeRole": "Tester" }
]
```

---

### 3. Dynamic Sorting

* **GET** `/get-dynamic?sortBy=employeeRole&direction=desc`

✅ Examples:

* `/get-dynamic?sortBy=employeeName&direction=asc` → Sorted by name ascending.
* `/get-dynamic?sortBy=employeeRole&direction=desc` → Sorted by role descending.
* `/get-dynamic` (no params) → Defaults to sort by `employeeName` ascending.

---

# ✅ Summary

* **`/add`** → Add employees with validation.
* **`/get-static`** → Always sorts by `employeeName` then `employeeRole`.
* **`/get-dynamic`** → User chooses sorting field & direction via query params.

---

👉 This structure is **real project ready**:

* Use `/get-static` for fixed business rules.
* Use `/get-dynamic` to give users flexible sorting in APIs.

---

---

# 📘 EmployeeController with Dynamic Multi-field Sorting

```java
@RestController
public class EmployeeController {

    @Autowired
    private EmployeeRepository emrepo;

    // ----------------- Add Employee -----------------
    @PostMapping("/add")
    public ResponseEntity<Employee> addEmployee(@RequestBody @Valid Employee em) {
        try {
            if (em.getEmployeeName() == null || em.getEmployeeName().isBlank()) {
                throw new RuntimeException("Employee name is mandatory");
            }
            return new ResponseEntity<>(emrepo.save(em), HttpStatus.OK);
        } catch (Exception e) {
            System.out.println("Exception occurred: " + e.getMessage());
            throw e;  // Re-throw for global handling
        }
    }

    // ----------------- Static Multi-field Sorting -----------------
    @GetMapping("/get-static")
    public List<Employee> getEmployeesSortedStatic() {
        return emrepo.findAll(
            Sort.by(Sort.Order.asc("employeeName"))
                .and(Sort.by(Sort.Order.asc("employeeRole")))
        );
    }

    // ----------------- Dynamic Single-field Sorting -----------------
    @GetMapping("/get-dynamic")
    public List<Employee> getEmployeesSortedDynamic(
            @RequestParam(defaultValue = "employeeName") String sortBy,
            @RequestParam(defaultValue = "asc") String direction) {

        Sort sort = direction.equalsIgnoreCase("asc")
                    ? Sort.by(sortBy).ascending()
                    : Sort.by(sortBy).descending();

        return emrepo.findAll(sort);
    }

    // ----------------- Dynamic Multi-field Sorting -----------------
    @GetMapping("/get-dynamic-multi")
    public List<Employee> getEmployeesSortedDynamicMulti(
            @RequestParam(defaultValue = "employeeName") String[] sortBy,
            @RequestParam(defaultValue = "asc") String direction) {

        // Create Sort object
        Sort sort = Sort.unsorted();
        for (String field : sortBy) {
            sort = sort.and(direction.equalsIgnoreCase("asc")
                            ? Sort.by(field).ascending()
                            : Sort.by(field).descending());
        }

        return emrepo.findAll(sort);
    }
}
```

---

# 📘 How Dynamic Multi-field Sorting Works

### 1. URL Examples:

* `/get-dynamic-multi?sortBy=employeeName&sortBy=employeeRole&direction=asc`
  → Sort by `employeeName` ASC, then `employeeRole` ASC

* `/get-dynamic-multi?sortBy=employeeRole&sortBy=employeeName&direction=desc`
  → Sort by `employeeRole` DESC, then `employeeName` DESC

* `/get-dynamic-multi` (no params)
  → Defaults to `employeeName` ASC

---

### 2. Behavior

* The `sortBy` parameter accepts **multiple fields**.
* The `direction` parameter applies to **all fields**.
* The `for` loop dynamically builds the `Sort` object using all requested fields.
* Works for any number of entity fields (`employeeName`, `employeeRole`, `id`, etc.).

---

### 3. Real-time Use Case

* **Employee directory** → users can sort by `name`, then by `role`.
* **Reports / dashboards** → dynamic multi-field sorting gives full flexibility for API consumers.
* Supports **frontend tables with sortable columns**.

---

✅ **Summary**

* `/get-static` → fixed multi-field sorting.
* `/get-dynamic` → single-field dynamic sorting.
* `/get-dynamic-multi` → multi-field dynamic sorting with flexible query params.

---


---

## **1️⃣ What is Pagination?**

**Pagination** is the process of dividing a large set of data into **smaller chunks or pages**. Instead of loading thousands of records at once, you fetch only a limited number of records per request.

**Why use pagination?**

* **Performance:** Avoid fetching all records at once, which slows down the app.
* **User experience:** Show data in pages in UI (like Google search results).
* **Memory efficiency:** Reduces memory usage on the server.

---

## **2️⃣ How Pagination works in Spring Data JPA**

Spring Data JPA provides **`Pageable`** and **`Page`** objects to handle pagination.

* **`Pageable`**: Contains info about page number, page size, and sorting.
* **`Page<T>`**: Represents the result of a paginated query. It contains the records and metadata like total pages, total elements, etc.

---

## **3️⃣ Step-by-Step Example**

Suppose we have an **Employee** entity:

```java
@Entity
public class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String department;
    private double salary;

    // getters and setters
}
```

### **Step 1: Create a Repository**

Spring Data JPA automatically supports pagination if you extend `JpaRepository`:

```java
public interface EmployeeRepository extends JpaRepository<Employee, Long> {
    // You can also add custom queries with pagination
    Page<Employee> findByDepartment(String department, Pageable pageable);
}
```

---

### **Step 2: Create a Service**

```java
@Service
public class EmployeeService {

    @Autowired
    private EmployeeRepository employeeRepository;

    // Fetch all employees with pagination
    public Page<Employee> getEmployees(int pageNo, int pageSize, String sortBy) {
        Pageable pageable = PageRequest.of(pageNo, pageSize, Sort.by(sortBy));
        return employeeRepository.findAll(pageable);
    }

    // Fetch employees by department with pagination
    public Page<Employee> getEmployeesByDepartment(String department, int pageNo, int pageSize) {
        Pageable pageable = PageRequest.of(pageNo, pageSize);
        return employeeRepository.findByDepartment(department, pageable);
    }
}
```

---

### **Step 3: Create a Controller**

```java
@RestController
@RequestMapping("/employees")
public class EmployeeController {

    @Autowired
    private EmployeeService employeeService;

    // Get paginated employees
    @GetMapping
    public Page<Employee> getEmployees(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "5") int size,
            @RequestParam(defaultValue = "id") String sortBy) {

        return employeeService.getEmployees(page, size, sortBy);
    }

    // Get paginated employees by department
    @GetMapping("/department")
    public Page<Employee> getEmployeesByDepartment(
            @RequestParam String dept,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "5") int size) {

        return employeeService.getEmployeesByDepartment(dept, page, size);
    }
}
```

---

### **Step 4: How to Call API**

**Request Example 1:** Get page 0 with 5 employees, sorted by name

```
GET http://localhost:8080/employees?page=0&size=5&sortBy=name
```

**Request Example 2:** Get page 1 of employees in "IT" department

```
GET http://localhost:8080/employees/department?dept=IT&page=1&size=5
```

---

### **Step 5: Response Example**

```json
{
  "content": [
    {"id":1,"name":"Alice","department":"IT","salary":5000},
    {"id":2,"name":"Bob","department":"IT","salary":4500}
  ],
  "pageable": {
    "sort": {"sorted":true, "unsorted":false, "empty":false},
    "pageNumber":0,
    "pageSize":5,
    "offset":0
  },
  "totalElements":12,
  "totalPages":3,
  "last":false,
  "first":true,
  "numberOfElements":2,
  "size":5,
  "number":0,
  "sort":{"sorted":true,"unsorted":false,"empty":false}
}
```

✅ `content` → actual data
✅ `totalPages` → total number of pages
✅ `totalElements` → total number of records

---

## **4️⃣ Notes & Best Practices**

* **Page numbering starts from 0** (`page=0` is the first page).
* **Use reasonable page sizes** to avoid overloading the server.
* **Sorting:** Use `Sort.by("fieldName").ascending()` or `.descending()`.
* **Optional:** Combine pagination with filtering for dynamic queries.

---

### **5️⃣ Real-Time Use Cases**

1. **User list in admin dashboard** → fetch 10-20 users per page.
2. **E-commerce product listing** → fetch products page by page.
3. **Log viewing system** → load logs gradually instead of all at once.

---

---

## **1️⃣ Repository: How to Write Pagination Method**

### **Basic Repository**

```java
public interface EmployeeRepository extends JpaRepository<Employee, Long> {
    // No need to write custom SQL for basic pagination
}
```

> ✅ **Why?**
> Spring Data JPA already provides built-in pagination through **`findAll(Pageable pageable)`**.
> So if you just want to fetch all employees page by page, you don’t need extra methods.

---

### **Custom Pagination with Filtering**

Suppose you want to fetch employees by **role** with pagination:

```java
public interface EmployeeRepository extends JpaRepository<Employee, Long> {
    // Pagination with filter by role
    Page<Employee> findByEmployeeRole(String role, Pageable pageable);
}
```

> ✅ **Why use `Pageable`?**
> `Pageable` tells Spring Data JPA:
>
> * Which page number you want (`pageNo`)
> * How many records per page (`pageSize`)
> * Optional: Sorting info (`Sort.by("field")`)

> Spring Data JPA automatically converts this into SQL with **LIMIT** and **OFFSET**.

---

## **2️⃣ Service Layer: Prepare Pagination Request**

```java
@Service
public class EmployeeService {

    @Autowired
    private EmployeeRepository employeeRepository;

    // Basic pagination
    public Page<Employee> getEmployees(int pageNo, int pageSize) {
        Pageable pageable = PageRequest.of(pageNo, pageSize);
        return employeeRepository.findAll(pageable);
    }

    // Pagination with filter
    public Page<Employee> getEmployeesByRole(String role, int pageNo, int pageSize) {
        Pageable pageable = PageRequest.of(pageNo, pageSize);
        return employeeRepository.findByEmployeeRole(role, pageable);
    }
}
```

---

## **3️⃣ Controller: Call Pagination Method**

```java
@RestController
@RequestMapping("/employees")
public class EmployeeController {

    @Autowired
    private EmployeeService employeeService;

    // Basic pagination endpoint
    @GetMapping("/paginated")
    public Page<Employee> getPaginatedEmployees(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "5") int size) {

        return employeeService.getEmployees(page, size);
    }

    // Filter by role with pagination
    @GetMapping("/role")
    public Page<Employee> getEmployeesByRole(
            @RequestParam String role,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "5") int size) {

        return employeeService.getEmployeesByRole(role, page, size);
    }
}
```

---

## **4️⃣ How It Works (Step by Step)**

1. **User requests** `/employees/paginated?page=0&size=5`
2. Controller **calls service** → service **calls repository** with `Pageable`.
3. Repository generates SQL like:

```sql
SELECT * FROM employee LIMIT 5 OFFSET 0;
```

4. Database **returns only 5 rows**.
5. Spring wraps the result in a **Page<Employee>** object containing:

    * `content` → actual employees
    * `totalElements` → total employees
    * `totalPages` → number of pages
    * `number` → current page

---

### ✅ **Key Notes**

* `Pageable` → controls **page number, size, sorting**
* `Page<T>` → contains **data + metadata**
* Repository doesn’t need manual SQL for pagination; Spring handles it.
* Controller just passes **pageNo** and **pageSize** (and optionally filters).

---



## **1️⃣ What is Sorting in Pagination?**

**Sorting** means arranging your data in a **specific order** when fetching it from the database.

* **Ascending (`ASC`)** → smallest to largest (`A → Z`, `1 → 100`)
* **Descending (`DESC`)** → largest to smallest (`Z → A`, `100 → 1`)

When combined with pagination:

* Database returns **only the requested page**
* But the rows in that page are **already sorted**

**Example:**
You have 10 employees on a page. You want them **sorted by `employeeName` ascending**.

* Page 1 → Employees “Alice”, “Bob”, “Charlie”
* Page 2 → Employees “David”, “Eve”, “Frank”

> Without sorting, the database could return **random rows** on each page.

---

## **2️⃣ How Sorting Works in Spring Data JPA Pagination**

1. You create a **Pageable** object with sorting info:

```java
Pageable pageable = PageRequest.of(pageNo, pageSize, Sort.by("employeeName").ascending());
```

2. Repository fetches the data:

```java
Page<Employee> page = employeeRepository.findAll(pageable);
```

3. Spring Data JPA generates SQL:

```sql
SELECT * FROM employee
ORDER BY employee_name ASC
LIMIT 5 OFFSET 0;
```

* `ORDER BY employee_name ASC` → sorts by name ascending
* `LIMIT 5 OFFSET 0` → only fetches page 0 with 5 rows

4. The result is returned as a **Page<Employee>** object with metadata.

---

## **3️⃣ Sorting by Multiple Fields**

You can sort by **more than one field**:

```java
Pageable pageable = PageRequest.of(0, 5,
    Sort.by("employeeRole").ascending()
        .and(Sort.by("salary").descending())
);
Page<Employee> page = employeeRepository.findAll(pageable);
```

**SQL generated:**

```sql
SELECT * FROM employee
ORDER BY employee_role ASC, salary DESC
LIMIT 5 OFFSET 0;
```

* First, employees are sorted by role ascending
* Then, within the same role, sorted by salary descending

---

## **4️⃣ Methods Needed in Repository**

1. **Basic pagination + sorting:**

```java
Page<Employee> findAll(Pageable pageable);
```

2. **Pagination + filter + sorting:**
   Suppose you want only "Developer" employees:

```java
Page<Employee> findByEmployeeRole(String role, Pageable pageable);
```

> ✅ Spring Data JPA automatically handles pagination + sorting
>
> * You **don’t need to write SQL**
> * `Pageable` decides **page number, size, sort**
> * Repository returns a **Page<T>** object

---

## **5️⃣ Dynamic Sorting in Controller**

```java
@GetMapping("/employees")
public Page<Employee> getEmployees(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "5") int size,
        @RequestParam(defaultValue = "employeeName") String sortBy,
        @RequestParam(defaultValue = "asc") String sortDir) {

    Sort sort = sortDir.equalsIgnoreCase("asc") ? Sort.by(sortBy).ascending()
                                                : Sort.by(sortBy).descending();
    Pageable pageable = PageRequest.of(page, size, sort);
    return employeeRepository.findAll(pageable);
}
```

**Example Requests:**

* Sort by name ascending:

```
GET /employees?page=0&size=5&sortBy=employeeName&sortDir=asc
```

* Sort by salary descending:

```
GET /employees?page=0&size=5&sortBy=salary&sortDir=desc
```

---

## **6️⃣ Key Points About Sorting in Pagination**

1. Sorting is applied **before pagination** → ensures pages have **correct order**
2. `Pageable` is **both for pagination and sorting**
3. You can **sort by any entity field**
4. Multiple fields sorting is supported
5. Repository only needs **`findAll(Pageable)`** or **custom filter method with Pageable**

---

✅ **Summary Example**

```java
// Repository
Page<Employee> findByEmployeeRole(String role, Pageable pageable);

// Service
Pageable pageable = PageRequest.of(0, 5, Sort.by("employeeName").ascending());
Page<Employee> page = employeeRepository.findByEmployeeRole("Developer", pageable);

// Controller
@GetMapping("/developers")
public Page<Employee> getDevelopers(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "5") int size) {

    Pageable pageable = PageRequest.of(page, size, Sort.by("employeeName").ascending());
    return employeeRepository.findByEmployeeRole("Developer", pageable);
}
```

---

---

# **1️⃣ What is Projection in Spring Data JPA?**

**Projection** means **selecting only specific fields from a database table** instead of fetching the entire entity.

* Normally, `findAll()` returns the **full entity**, with all columns.
* Sometimes, you **don’t need all fields**, just a few — for example, just `employeeName` and `employeeRole`.
* Projection helps **improve performance** and **reduces unnecessary data transfer**.

---

## **2️⃣ Why Use Projection?**

1. **Performance:** Fetch only required columns → less data from DB.
2. **Security:** Hide sensitive fields (like salary or password).
3. **Simpler responses:** Return only what is needed for API clients.

---

## **3️⃣ Types of Projection**

Spring Data JPA supports **3 types of projection**:

### **a) Interface-based Projection**

Define an **interface** with only the fields you want:

```java
public interface EmployeeNameRole {
    String getEmployeeName();
    String getEmployeeRole();
}
```

Repository:

```java
public interface EmployeeRepository extends JpaRepository<Employee, Long> {

    List<EmployeeNameRole> findByEmployeeRole(String role);
}
```

**Usage:**

```java
List<EmployeeNameRole> developers = employeeRepository.findByEmployeeRole("Developer");
for(EmployeeNameRole dev : developers) {
    System.out.println(dev.getEmployeeName() + " - " + dev.getEmployeeRole());
}
```

> Only `employeeName` and `employeeRole` are fetched, **salary, id, etc. are ignored**.

---

### **b) Class-based (DTO) Projection**

Define a **DTO class**:

```java
public class EmployeeDTO {
    private String employeeName;
    private String employeeRole;

    public EmployeeDTO(String employeeName, String employeeRole) {
        this.employeeName = employeeName;
        this.employeeRole = employeeRole;
    }

    // getters
}
```

Repository:

```java
@Query("SELECT new com.example.EmployeeDTO(e.employeeName, e.employeeRole) FROM Employee e WHERE e.employeeRole = :role")
List<EmployeeDTO> findEmployeeDTOByRole(@Param("role") String role);
```

**Usage:**

```java
List<EmployeeDTO> developers = employeeRepository.findEmployeeDTOByRole("Developer");
```

> This uses a **JPQL query** and returns DTO objects directly.

---

### **c) Dynamic / Open Projection**

* Similar to interface projection, but Spring creates a **dynamic implementation** at runtime.
* Useful if you want **flexible fields without creating DTO**.

---

## **4️⃣ When to Use Projection?**

* API response only needs **subset of entity fields**.
* Large tables where fetching all fields is **expensive**.
* Sensitive data fields need to be **hidden**.

---

## **5️⃣ Example Scenario**

**Employee entity:**

```java
@Entity
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String employeeName;
    private String employeeRole;
    private double salary;
}
```

**Requirement:** Return only `employeeName` and `employeeRole` to API.

**Solution using interface projection:**

```java
public interface EmployeeNameRole {
    String getEmployeeName();
    String getEmployeeRole();
}

public interface EmployeeRepository extends JpaRepository<Employee, Long> {
    List<EmployeeNameRole> findAllByEmployeeRole(String role);
}
```

API:

```java
@GetMapping("/developers")
public List<EmployeeNameRole> getDevelopers() {
    return employeeRepository.findAllByEmployeeRole("Developer");
}
```

> Only the required fields are returned.

---


---

## **1️⃣ What is Interface-based Projection?**

**Interface-based Projection** is a way to fetch **only selected fields from an entity** using a **Java interface**.

* You **don’t fetch the entire entity** (all columns).
* You define an **interface with getter methods** for the fields you need.
* Spring Data JPA automatically creates an **implementation of that interface at runtime**.

---

## **2️⃣ Why Use Interface-based Projection?**

1. **Performance:** Only required columns are fetched from the database → faster queries.
2. **Security:** Sensitive fields (like salary, password) are not fetched.
3. **Clean API:** Return only required data to the client.

---

## **3️⃣ When to Use Interface-based Projection?**

* When your API or service **needs only a subset of fields**.
* When you **don’t want to fetch all fields** of an entity.
* When you want a **lightweight, runtime-generated projection** without creating DTO classes.

---

## **4️⃣ How to Write Interface-based Projection**

### **Step 1: Define your Entity**

```java
@Entity
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String employeeName;
    private String employeeRole;
    private double salary;

    // getters and setters
}
```

---

### **Step 2: Define a Projection Interface**

* Create an interface with **getter methods** for the fields you want.

```java
public interface EmployeeNameRole {
    String getEmployeeName();
    String getEmployeeRole();
}
```

> ✅ Note:
>
> * Method names should **match entity field names** (`getEmployeeName` → `employeeName`).
> * Spring Data JPA automatically maps these getters to the entity fields.

---

### **Step 3: Create Repository Method**

```java
public interface EmployeeRepository extends JpaRepository<Employee, Long> {

    // Fetch only name and role for all employees
    List<EmployeeNameRole> findAllBy();

    // Fetch only name and role for employees with a specific role
    List<EmployeeNameRole> findByEmployeeRole(String role);
}
```

---

### **Step 4: Use in Service or Controller**

```java
@RestController
@RequestMapping("/employees")
public class EmployeeController {

    @Autowired
    private EmployeeRepository employeeRepository;

    // Fetch all employees (name + role only)
    @GetMapping("/all")
    public List<EmployeeNameRole> getAllEmployees() {
        return employeeRepository.findAllBy();
    }

    // Fetch only developers (name + role only)
    @GetMapping("/developers")
    public List<EmployeeNameRole> getDevelopers() {
        return employeeRepository.findByEmployeeRole("Developer");
    }
}
```

---

### **Step 5: Example Response**

If your database has:

| id | employeeName | employeeRole | salary |
| -- | ------------ | ------------ | ------ |
| 1  | Alice        | Developer    | 5000   |
| 2  | Bob          | Manager      | 7000   |
| 3  | Charlie      | Developer    | 5500   |

**Request:**

```
GET /employees/developers
```

**Response:**

```json
[
    {"employeeName": "Alice", "employeeRole": "Developer"},
    {"employeeName": "Charlie", "employeeRole": "Developer"}
]
```

> ✅ Notice:
>
> * `id` and `salary` are **not included**
> * Only `employeeName` and `employeeRole` are returned

---

## **6️⃣ How it Works Internally**

1. You call `findByEmployeeRole("Developer")`.
2. Spring Data JPA generates **SQL selecting only the required columns**:

```sql
SELECT employee_name, employee_role 
FROM employee 
WHERE employee_role = 'Developer';
```

3. Spring Data JPA **creates a runtime implementation** of your interface.
4. Returns a **List of interface instances** with only the requested fields.

---

## **7️⃣ Advantages of Interface-based Projection**

* No extra DTO classes needed.
* Lightweight and efficient.
* Works with **nested properties** if needed.
* Easy to combine with **sorting and pagination**.

---

### ✅ **Key Notes**

* **Use it** when you need **subset of entity fields**.
* **Don’t use it** if you need **complex transformations or computed fields** → use DTO instead.
* Can be combined with **pagination**:

```java
Page<EmployeeNameRole> findByEmployeeRole(String role, Pageable pageable);
```

---

---

## **1️⃣ What is Class-based Projection (DTO)**

* **Class-based projection** means fetching specific fields from an entity **and mapping them into a custom Java class (DTO)**.
* DTO = **Data Transfer Object** → a simple class with only the fields you want to return.
* Unlike interface-based projection, here you **create a class explicitly**.

**Use case:**

* When you need **computed fields** or **constructor-based mapping**.
* When you want **more control** over the returned object.

---

## **2️⃣ Why Use Class-based Projection**

1. **Select specific fields** → avoids loading unnecessary data.
2. **Custom objects** → can include derived/computed fields.
3. **API-friendly** → return DTO objects directly to client.
4. Works well with **JPQL or native queries**.

---

## **3️⃣ When to Use DTO Projection**

* When you need **subset of entity fields** plus **extra logic** (e.g., full name = first + last).
* When interface-based projection is not enough.
* When you want **constructor-based mapping** instead of runtime interface implementation.

---

## **4️⃣ How to Write Class-based Projection (DTO)**

### **Step 1: Create a DTO Class**

```java
public class EmployeeDTO {
    private String employeeName;
    private String employeeRole;

    // Constructor matching fields to select
    public EmployeeDTO(String employeeName, String employeeRole) {
        this.employeeName = employeeName;
        this.employeeRole = employeeRole;
    }

    // Getters
    public String getEmployeeName() {
        return employeeName;
    }

    public String getEmployeeRole() {
        return employeeRole;
    }
}
```

> ✅ Important: Constructor parameters must **match the fields selected** in query.

---

### **Step 2: Write Repository Method Using JPQL**

**JPQL example:**

```java
public interface EmployeeRepository extends JpaRepository<Employee, Long> {

    @Query("SELECT new com.example.EmployeeDTO(e.employeeName, e.employeeRole) " +
           "FROM Employee e WHERE e.employeeRole = :role")
    List<EmployeeDTO> findEmployeeDTOByRole(@Param("role") String role);
}
```

**Explanation:**

* `new com.example.EmployeeDTO(...)` → tells JPA to **create DTO objects**.
* `e.employeeName, e.employeeRole` → fields to fetch.
* `FROM Employee e WHERE e.employeeRole = :role` → JPQL query.

---

### **Step 3: Use in Service/Controller**

```java
@RestController
@RequestMapping("/employees")
public class EmployeeController {

    @Autowired
    private EmployeeRepository employeeRepository;

    @GetMapping("/developers")
    public List<EmployeeDTO> getDevelopers() {
        return employeeRepository.findEmployeeDTOByRole("Developer");
    }
}
```

**Response Example:**

```json
[
    {"employeeName": "Alice", "employeeRole": "Developer"},
    {"employeeName": "Charlie", "employeeRole": "Developer"}
]
```

> Only the selected fields are returned.

---

## **5️⃣ Using Native Query (Optional)**

You can also use **native SQL** for DTO projection:

```java
@Query(value = "SELECT employee_name AS employeeName, employee_role AS employeeRole " +
               "FROM employee WHERE employee_role = :role", nativeQuery = true)
List<EmployeeDTO> findEmployeeDTOByRoleNative(@Param("role") String role);
```

> ✅ Note:
>
> * With **native queries**, ensure **column aliases match DTO constructor parameters**.
> * Constructor mapping may require **@SqlResultSetMapping** in complex cases, but for simple DTOs, JPA can map automatically.

---

## **6️⃣ Summary – Class-based Projection**

| Feature           | Class-based (DTO)                                     |
| ----------------- | ----------------------------------------------------- |
| Definition        | Fetch specific fields into a custom Java class        |
| When to use       | Need subset + computed fields or constructor mapping  |
| Query type        | JPQL or Native SQL                                    |
| Advantages        | More control, works with derived fields, API-friendly |
| Repository method | Uses `@Query("SELECT new DTO(...) FROM Entity")`      |

---

### ✅ Key Notes

1. DTO constructor **must match the selected fields**.
2. Works with **JPQL** (`FROM Entity`) or **native SQL** (`FROM table`).
3. Use when **interface projection is not enough**.
4. Can be combined with **pagination and sorting**:

```java
@Query("SELECT new com.example.EmployeeDTO(e.employeeName, e.employeeRole) " +
       "FROM Employee e")
Page<EmployeeDTO> findEmployeeDTO(Pageable pageable);
```

---


---

## **1️⃣ Basic Structure of the Query**

```java
@Query("SELECT new <fully-qualified-DTO-class>(<fields>) FROM <Entity> <alias>")
```

**Explanation:**

| Part                               | Meaning                                                 |
| ---------------------------------- | ------------------------------------------------------- |
| `new com.example.EmployeeDTO(...)` | Create a new DTO object for each row returned           |
| `e.employeeName, e.employeeRole`   | Fields from the entity to pass into the DTO constructor |
| `FROM Employee e`                  | `Employee` is the entity class, `e` is the alias        |

---

## **2️⃣ Important Rules**

1. **Fully-qualified DTO class** → include **package name**, e.g., `com.example.EmployeeDTO`.
2. **Constructor must exist** in DTO matching the fields you select.
3. **JPQL uses entity field names**, **not database column names**.

---

## **3️⃣ Example Step by Step**

### **Step 1: DTO Class**

```java
package com.example;

public class EmployeeDTO {

    private String employeeName;
    private String employeeRole;

    // Constructor must match selected fields
    public EmployeeDTO(String employeeName, String employeeRole) {
        this.employeeName = employeeName;
        this.employeeRole = employeeRole;
    }

    // Getters
    public String getEmployeeName() { return employeeName; }
    public String getEmployeeRole() { return employeeRole; }
}
```

---

### **Step 2: Repository Method**

```java
package com.example;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.List;

public interface EmployeeRepository extends JpaRepository<Employee, Long> {

    @Query("SELECT new com.example.EmployeeDTO(e.employeeName, e.employeeRole) " +
           "FROM Employee e WHERE e.employeeRole = :role")
    List<EmployeeDTO> findEmployeeDTOByRole(@Param("role") String role);
}
```

---

### **Step 3: How It Works**

1. JPA executes:

```sql
SELECT e.employee_name, e.employee_role
FROM employee e
WHERE e.employee_role = 'Developer';
```

> Only `employeeName` and `employeeRole` are fetched.

2. For each row, JPA calls:

```java
new EmployeeDTO(e.employeeName, e.employeeRole)
```

3. Returns a **List<EmployeeDTO>**.

---

### **Step 4: Controller Example**

```java
@RestController
@RequestMapping("/employees")
public class EmployeeController {

    @Autowired
    private EmployeeRepository employeeRepository;

    @GetMapping("/developers")
    public List<EmployeeDTO> getDevelopers() {
        return employeeRepository.findEmployeeDTOByRole("Developer");
    }
}
```

**Response Example:**

```json
[
    {"employeeName":"Alice","employeeRole":"Developer"},
    {"employeeName":"Charlie","employeeRole":"Developer"}
]
```

---

### ✅ **Tips for Writing the Query**

1. Always use **entity field names** in JPQL.
2. Always use **fully-qualified DTO class name**.
3. Constructor in DTO **must match the order and type** of selected fields.
4. You can add **WHERE, ORDER BY, JOIN** as needed:

```java
@Query("SELECT new com.example.EmployeeDTO(e.employeeName, e.employeeRole) " +
       "FROM Employee e WHERE e.salary > :minSalary ORDER BY e.employeeName ASC")
List<EmployeeDTO> findHighSalaryEmployees(@Param("minSalary") double minSalary);
```

---












