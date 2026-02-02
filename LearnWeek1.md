   # Aditya Dharmadhikari 
                     # Spring Boot
   

# Spring Core Concepts Notes

## 1. What is Spring?

-   **Spring Framework** is a Java framework that provides features like
    **Dependency Injection (DI)** and **Inversion of Control (IoC)**.\
-   It helps make applications **loosely coupled**, easier to test, and
    maintain.

------------------------------------------------------------------------

## 2. What is Spring Boot?

-   **Spring Boot** is built on top of the Spring Framework.\
-   It simplifies Java application development by providing:
    -   **Auto-configuration** (no need for long XML setup)\
    -   **Embedded servers** (Tomcat, Jetty, etc.)\
    -   **Production-ready features** (health checks, metrics, logging)\
-   **Short Definition:**\
    \> "Spring Boot is a framework that simplifies Spring application
    development by handling configuration automatically and providing
    production-ready tools, while still supporting Dependency Injection
    to keep applications loosely coupled."

------------------------------------------------------------------------

## 3. Tightly vs Loosely Coupled

### 🔴 Tightly Coupled Example

``` java
class PetrolEngine {
    void start() {
        System.out.println("Petrol engine starting...");
    }
}

class Car {
    private PetrolEngine engine = new PetrolEngine(); // direct dependency

    void drive() {
        engine.start();
        System.out.println("Car is running...");
    }
}

public class TightlyCoupledDemo {
    public static void main(String[] args) {
        Car car = new Car();
        car.drive();
    }
}
```

### 🟢 Loosely Coupled Example

``` java
interface Engine {
    void start();
}

class PetrolEngine implements Engine {
    public void start() {
        System.out.println("Petrol engine starting...");
    }
}

class DieselEngine implements Engine {
    public void start() {
        System.out.println("Diesel engine starting...");
    }
}

class Car {
    private Engine engine;

    public Car(Engine engine) {
        this.engine = engine;
    }

    void drive() {
        engine.start();
        System.out.println("Car is running...");
    }
}

public class LooselyCoupledDemo {
    public static void main(String[] args) {
        Engine petrol = new PetrolEngine();
        Car car1 = new Car(petrol);
        car1.drive();

        Engine diesel = new DieselEngine();
        Car car2 = new Car(diesel);
        car2.drive();
    }
}
```

✅ **Conclusion:**\
- Tightly coupled → Hard to change\
- Loosely coupled → Easy to extend/test/change

------------------------------------------------------------------------

## 4. Loosely Coupled with Spring (DI Example)

``` java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

interface Engine {
    void start();
}

@Component
class PetrolEngine implements Engine {
    public void start() {
        System.out.println("Petrol engine starting...");
    }
}

@Component
class DieselEngine implements Engine {
    public void start() {
        System.out.println("Diesel engine starting...");
    }
}

@Component
class Car {
    private Engine engine;

    @Autowired
    public Car(Engine engine) {
        this.engine = engine;
    }

    public void drive() {
        engine.start();
        System.out.println("Car is running...");
    }
}

@SpringBootApplication
public class SpringDiDemo {
    public static void main(String[] args) {
        var context = SpringApplication.run(SpringDiDemo.class, args);
        Car car = context.getBean(Car.class);
        car.drive();
    }
}
```

------------------------------------------------------------------------

## 5. What is IoC Container?

-   **IoC = Inversion of Control**\
-   Instead of you creating objects manually (`new`), the container
    creates and manages them.\
-   **IoC Container = Factory that produces and manages beans**.

### Responsibilities:

1.  Creates objects (beans)\
2.  Manages lifecycle (init → destroy)\
3.  Injects dependencies

### Types of IoC Containers:

-   **BeanFactory** (basic)\
-   **ApplicationContext** (advanced, used in Spring Boot)

✅ **Definition:**\
\> "The IoC Container in Spring is responsible for creating,
configuring, and managing beans, and injecting dependencies into them."

------------------------------------------------------------------------

## 6. IoC Analogy (Restaurant 🍴)

-   **You** → Developer\
-   **Food** → Object (Bean)\
-   **Kitchen staff** → IoC Container (creates & manages)\
-   **Waiter** → Spring (delivers correct bean)\
-   **Recipe** → Configuration/Annotations

👉 IoC Container is like a restaurant kitchen -- you order, and it
prepares & serves objects (beans) for you.

------------------------------------------------------------------------

## 7. What is a Bean?

-   A **bean** is an object managed by the Spring IoC Container.\
-   Spring creates, initializes, and injects it where needed.

### Example:

``` java
@Component
class Engine {
    void start() {
        System.out.println("Engine starting...");
    }
}

@Component
class Car {
    private Engine engine;

    @Autowired
    public Car(Engine engine) {
        this.engine = engine;
    }

    void drive() {
        engine.start();
        System.out.println("Car is running...");
    }
}
```

✅ **Definition:**

\> "A bean is an object whose lifecycle is managed by the Spring IoC
Container and can be injected into other beans."

# Spring Dependency Injection & Related Concepts

## 1. Dependency Injection (DI)

**Definition:**

> Dependency Injection is a design pattern where Spring injects the required dependencies into a class instead of the class creating them itself.

* Helps make applications **loosely coupled**.
* Types: **Constructor Injection** and **Field Injection**.

### Example:

```java
@Component
class Engine {
    public void start() {
        System.out.println("Engine started...");
    }
}

@Component
class Car {
    private Engine engine;

    @Autowired
    public Car(Engine engine) { // dependency injected by Spring
        this.engine = engine;
    }

    public void drive() {
        engine.start();
        System.out.println("Car is running...");
    }
}
```

---

## 2. @Primary

**Problem:** Multiple beans of the same type.

**Solution:** `@Primary` marks one bean as the default choice.

### Example:

```java
@Component
class PetrolEngine implements Engine {}

@Component
@Primary
class DieselEngine implements Engine {}

@Component
class Car {
    private Engine engine;

    @Autowired
    public Car(Engine engine) { // DieselEngine injected
        this.engine = engine;
    }
}
```

**Use Case:** When multiple implementations exist but you want **one as default**.

---

## 3. Separate Prod & Dev Using Environment (Profiles)

**Step 1: application properties**

```properties
# application-dev.properties
app.name=DevApp
app.db.url=jdbc:h2:mem:devdb

# application-prod.properties
app.name=ProdApp
app.db.url=jdbc:mysql://localhost/proddb
```

**Step 2: Activate profile**

```properties
spring.profiles.active=dev
```

**Step 3: Use in bean**

```java
@Configuration
public class AppConfig {
    @Value("${app.name}")
    private String appName;

    public void show() {
        System.out.println("App name: " + appName);
    }
}
```

✅ Dev app uses H2, Prod app uses MySQL.

---

## 4. Constructor vs Field Dependency

### Field Injection

```java
@Component
class Car {
    @Autowired
    private Engine engine; // injected directly into field
}
```

* Easy but **hard to test**, cannot use `final`.

### Constructor Injection

```java
@Component
class Car {
    private final Engine engine;

    @Autowired
    public Car(Engine engine) {
        this.engine = engine;
    }
}
```

* Preferred approach ✅
* Advantages:

    1. Dependencies are **immutable** (`final`)
    2. Easier **unit testing**
    3. **Required dependencies** must be provided → compile-time safety

---

## 5. Use of `final` in Field Dependency

* Marks the field **immutable** → cannot be reassigned after construction.
* Ensures **dependencies are always present**.
* Works only with **constructor injection**, not field injection.

---

## 6. How Constructor Dependency Works

1. Spring reads your class.
2. Finds constructor with `@Autowired`.
3. Resolves all required dependencies (beans).
4. Calls the constructor and injects dependencies.
5. Creates fully initialized object with all final fields set.

✅ Advantages: **Safer, immutable, easier testing, preferred over field injection**.

---

## 7. Bean Scope

**Definition:**

> Bean Scope defines how many objects of a bean Spring should create and how long they should live inside the IoC container.

### Common Bean Scopes

1. **Singleton (default)**

    * One object per Spring container, shared.

```java
@Component
public class MyService {}
```

```java
MyService s1 = context.getBean(MyService.class);
MyService s2 = context.getBean(MyService.class);
System.out.println(s1 == s2); // true
```

2. **Prototype**

    * New object every time requested.

```java
@Component
@Scope("prototype")
public class MyPrototypeBean {}
```

```java
MyPrototypeBean p1 = context.getBean(MyPrototypeBean.class);
MyPrototypeBean p2 = context.getBean(MyPrototypeBean.class);
System.out.println(p1 == p2); // false
```

3. **Request (Web only)** - One bean per HTTP request.
4. **Session (Web only)** - One bean per HTTP session.

**Annotation:** `@Scope("prototype")` or `@Scope("singleton")`

---

## 8. Singleton vs Prototype Example (Mutable Bean)

```java
@Service
public class CounterService {
    private int count = 0; // mutable state

    public int increment() {
        count++;
        return count;
    }
}

@RestController
public class CounterController {
    private final CounterService counterService;

    public CounterController(CounterService counterService) {
        this.counterService = counterService;
    }

    @GetMapping("/count")
    public String getCount() {
        return "Current count: " + counterService.increment();
    }
}
```

* Singleton → shared counter.
* Prototype → each user gets own counter object.

---

## 9. Bean Lifecycle

**Definition:**

> Sequence from creation → dependency injection → initialization → usage → destruction.

### Steps

1. Instantiation → Spring creates the object.
2. Dependency Injection → Spring injects dependencies.
3. Initialization → init methods (`@PostConstruct`) run.
4. Bean in Use → Application uses the bean.
5. Destruction → Cleanup (`@PreDestroy`).

### Example

```java
@Component
public class Engine {
    public Engine() {
        System.out.println("1. Bean Instantiated");
    }

    @PostConstruct
    public void init() {
        System.out.println("2. Bean Initialized");
    }

    public void run() {
        System.out.println("3. Bean in use...");
    }

    @PreDestroy
    public void destroy() {
        System.out.println("4. Bean Destroyed");
    }
}
```

**Output:**

```
1. Bean Instantiated
2. Bean Initialized
3. Bean in use...
4. Bean Destroyed
```

---

## Quick Interview Notes

| Concept               | Key Points                                                                                     |
| --------------------- | ---------------------------------------------------------------------------------------------- |
| DI                    | Inject dependencies instead of creating them manually                                          |
| @Primary              | Marks default bean when multiple beans exist                                                   |
| Profiles              | Separate dev/prod configurations (`application-dev.properties`, `application-prod.properties`) |
| Constructor Injection | Preferred, allows final fields, immutable, better testability                                  |
| Field Injection       | Simple, less boilerplate, but not test-friendly, cannot use final                              |
| Bean Scope            | Controls how many bean instances exist and how long they live                                  |
| Singleton             | Default, one instance per container, safe for stateless/immutable beans                        |
| Prototype             | New instance every request, used for mutable/stateful beans                                    |
| Bean Lifecycle        | Instantiation → DI → Initialization → Usage → Destruction                                      |
| Mutable vs Immutable  | Mutable objects can change (ArrayList), Immutable cannot (String)                              |



---

# 1. Spring Boot Internal Workflow

### Step-by-Step Execution

1️⃣ JVM Starts & main() Executes

```java
public static void main(String[] args) {
    SpringApplication.run(MyApp.class, args);
}
```

* JVM loads your class with the `main()` method.
* `SpringApplication.run()` triggers Spring Boot startup.

2️⃣ Spring Boot Detects Annotations

* `@SpringBootApplication` combines:

    * `@SpringBootConfiguration` → Marks class as a configuration class.
    * `@ComponentScan` → Scans the package and sub-packages for beans.
    * `@EnableAutoConfiguration` → Auto-configures beans based on dependencies.

3️⃣ SpringApplication Object Created

* Sets up ApplicationContext (IoC container).
* Sets up environment (properties, system variables).
* Registers listeners and initializers.

4️⃣ ApplicationContext Creation

* Spring creates IoC container where all beans live.

5️⃣ Environment Preparation

* Loads:

    * `application.properties` / `application.yml`
    * Command line arguments
    * Active profiles (`dev`, `prod`, etc.)

6️⃣ Bean Scanning & Registration

* User-defined beans (`@Component`, `@Service`, `@Repository`) are registered.
* Auto-configured beans (like `DataSource`, `WebServer`) are registered.
* Example: If `spring-boot-starter-web` is included, Tomcat server and `DispatcherServlet` are auto-configured.

7️⃣ ApplicationContext Refresh

* All beans are created and dependencies injected.
* Bean lifecycle callbacks executed:

    * `@PostConstruct`
    * `InitializingBean.afterPropertiesSet()`

8️⃣ Embedded Web Server Starts

* Tomcat, Jetty, or Undertow starts if it’s a web application.

9️⃣ CommandLineRunner / ApplicationRunner Execution

* Executes startup logic after all beans are initialized.

🔟 Application Fully Started

* Application ready to serve HTTP requests.

### Quick Analogy

| Step                       | Analogy with Baking Cake |
| -------------------------- | ------------------------ |
| JVM starts                 | Oven is prepared         |
| Class scanning             | Ingredients gathered     |
| IoC container created      | Mix ingredients in bowl  |
| Environment prepared       | Preheat oven             |
| Beans created & injected   | Bake cake                |
| CommandLineRunner executed | Decorate cake            |
| Application ready          | Serve cake               |

---

## 2. Spring Boot Auto-Configuration

* Auto-configuration uses `spring.factories` in `META-INF`.
* Conditional annotations:

    * `@ConditionalOnClass` → Only if class exists.
    * `@ConditionalOnBean` → Only if bean exists.
    * `@ConditionalOnMissingBean` → Only if bean does NOT exist.
    * `@ConditionalOnProperty` → Only if property is set.

**Example:**

```java
@ConditionalOnClass(DataSource.class)
@ConditionalOnMissingBean(DataSource.class)
public class DataSourceAutoConfiguration {
    @Bean
    public DataSource dataSource() { ... }
}
```

* Auto-configured beans are overridden by user-defined beans if present.

---

## 3. Environment & Profiles

* Separate `dev`, `test`, `prod` configs using `application-{profile}.properties`.
* Activate a profile:

```properties
spring.profiles.active=dev
```

* Environment includes:

    * `application.properties` / `application.yml`
    * Command-line args
    * System properties

---

# 4. Maven Tool

### What is Maven?

* Apache Maven is a build automation and dependency management tool for Java projects.
* Helps in compiling code, managing dependencies, packaging apps, running tests, and deploying.
* Uses `pom.xml` to define project dependencies, plugins, and metadata.

### Maven Project Structure

```
my-app
│ pom.xml
└─ src
   ├─ main
   │  ├─ java        # Source code
   │  └─ resources   # Config files
   └─ test
      ├─ java        # Test code
      └─ resources   # Test resources
```

### Maven Lifecycles

#### a) Default (Build) Lifecycle

1. validate → Validate project structure and POM.
2. compile → Compile source code.
3. test → Run unit tests.
4. package → Package compiled code into JAR/WAR.
5. verify → Run additional checks (integration tests).
6. install → Install package into local Maven repository (`~/.m2/repository`).
7. deploy → Deploy package to remote repository.

#### b) Clean Lifecycle

1. pre-clean → Executed before clean.
2. clean → Deletes `target` directory.
3. post-clean → Executed after clean.

#### c) Site Lifecycle

1. pre-site
2. site → Generate documentation.
3. post-site
4. site-deploy → Deploy documentation.

### Common Maven Commands

| Command              | Description                              |
| -------------------- | ---------------------------------------- |
| mvn clean            | Cleans the `target` directory.           |
| mvn compile          | Compiles source code.                    |
| mvn test             | Runs unit tests.                         |
| mvn package          | Packages compiled code into JAR/WAR.     |
| mvn install          | Installs package to local repo.          |
| mvn deploy           | Deploys package to remote repo.          |
| mvn spring-boot\:run | Runs Spring Boot application from Maven. |
| mvn dependency\:tree | Shows dependency hierarchy.              |

### Creating JAR and WAR Files

#### a) JAR File

* Default packaging for Java applications.

```xml
<packaging>jar</packaging>
```

* Command:

```bash
mvn clean package
```

* Output: `target/my-app-1.0-SNAPSHOT.jar`
* Run:

```bash
java -jar target/my-app-1.0-SNAPSHOT.jar
```

#### b) WAR File

* Used for web applications.

```xml
<packaging>war</packaging>
```

* Command:

```bash
mvn clean package
```

* Output: `target/my-app-1.0-SNAPSHOT.war`
* Deploy to Tomcat:

    1. Copy WAR to `webapps` folder.
    2. Start Tomcat (`bin/startup.sh` or `.bat`).
    3. Access: `http://localhost:8080/my-app/`

### Maven Build Flow

1. Clean → Deletes `target` folder.
2. Compile → Compiles `src/main/java`.
3. Test → Runs `src/test/java`.
4. Package → Bundles code/resources into JAR/WAR.
5. Install → Adds package to local Maven repo.
6. Deploy → Uploads package to remote repo.

---

## ✅ Summary

* **Spring Boot** automatically configures beans based on dependencies.
* **SpringApplication** manages startup lifecycle, ApplicationContext, environment, bean creation, embedded server, and startup tasks.
* **Maven** automates builds, dependencies, packaging, and deployment.
* JAR = Standalone app; WAR = Web app deployable to a server.
* Profiles allow separation of dev/test/prod configurations.
* Commands like `mvn clean compile package install spring-boot:run` manage the build and execution process.

---

*End of 1 Week*
