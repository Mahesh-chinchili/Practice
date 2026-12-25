# Spring & Spring Boot Questions

---
## 1. Difference between Spring and Spring Boot?
---

**Spring Boot provides auto-configuration, starter dependencies, and embedded servers. Auto-configuration automatically configures beans such as DataSource and Hibernate based on the dependencies available. Starter dependencies reduce the need to add multiple libraries individually. Embedded servers like Tomcat allow us to run applications directly without manually deploying them to an external server.**

Spring Boot reduces the amount of configuration code you need to write manually. It does this mainly through Auto-Configuration, Starter Dependencies, and Embedded Servers.

You don't need to configure everything from scratch.

#### Example 1: Creating a REST API
In traditional Spring, you need to configure things such as:
- DispatcherServlet
- Component scanning
- Web MVC configuration
- JSON message converters
- Server deployment

In Spring Boot, you can simply write:

```
@RestController
public class HelloController {

    @GetMapping("/hello")
    public String hello() {
        return "Hello World";
    }
}
```
Spring Boot automatically configures the necessary web infrastructure when the appropriate dependencies are present.

#### Example 2: Connecting to a database
Suppose you want to connect your application to MySQL.

Spring Boot lets you configure the connection in `application.properties`:

```
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=root123

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Spring Boot can automatically configure:
- DataSource
- Hibernate
- EntityManager
- Transaction management
- JPA repositories (when enabled and correctly configured)
You don't have to manually create and configure all these objects.

### What code does Spring Boot reduce?

#### Example 1: Database configuration
#### Without Spring Boot (traditional Spring)

You might manually configure a DataSource bean:
```
@Configuration
public class DatabaseConfig {

    @Bean
    public DataSource dataSource() {

        DriverManagerDataSource ds =
            new DriverManagerDataSource();

        ds.setDriverClassName("com.mysql.cj.jdbc.Driver");
        ds.setUrl("jdbc:mysql://localhost:3306/mydb");
        ds.setUsername("root");
        ds.setPassword("root123");

        return ds;
    }
}
```

#### With Spring Boot

Just add these properties:
```
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=root123
```

Spring Boot automatically creates the DataSource bean.

#### Example 2: Dependency configuration
#### Without Spring Boot

You might need to add multiple dependencies individually in your Maven pom.xml.

For example:
- Spring Web MVC
- Jackson
- Servlet API
- Logging libraries

#### With Spring Boot

Just add one starter dependency:
```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

This starter brings in the commonly needed dependencies for building web applications.

---

## 2. How does Spring Boot start an application?

---

You generally write this:

```
@SpringBootApplication
public class MyApplication {

    public static void main(String[] args) {

        SpringApplication.run(
            MyApplication.class, args
        );
    }
}
```

The @SpringBootApplication annotation combines three annotations:
1. @Configuration – marks the class as a configuration class.
2. @EnableAutoConfiguration – enables Spring Boot's auto-configuration.
3. @ComponentScan – scans for Spring components.

---
## 3. What is IoC (Inversion of Control) & DI (Dependency Injection) ?

**IoC is a principle in which the control of object creation and management is transferred from the application to the Spring container. Dependency Injection is one of the techniques used to achieve IoC, where the Spring container provides the required dependencies to an object instead of the object creating them itself.**

Normally, in Java, **we create objects ourselves** using the **new** keyword.

For example:
```
public class Student {

    Address address = new Address();

}
```

Here, the Student class is responsible for creating its Address object.

With Spring IoC, we give this responsibility to the Spring container.

```
@Component
public class Address {
}

@Component
public class Student {

    private final Address address;

    public Student(Address address) {
        this.address = address;
    }
}
```
Now Spring creates the objects and manages their lifecycle.

Let's see how it works.
#### 1. Your classes

#### Address.java
```
@Component
public class Address {
}
```

#### Student.java
```
@Component
public class Student {

    private final Address address;

    public Student(Address address) {
        this.address = address;
    }
}
```
Notice that we haven't used new Address() anywhere.

#### 2. Main class

```
@SpringBootApplication
public class MyApplication {

    public static void main(String[] args) {

        ApplicationContext context =
            SpringApplication.run(MyApplication.class, args);

        Student student = context.getBean(Student.class);
    }
}
```
Look carefully:

We are NOT doing this:
```
Student student = new Student(new Address());
```
Instead, we are asking Spring's container to give us the Student object.

### What happens internally?

When the application starts:
#### 1. Spring scans the classes
   
   Finds @Component on Student and Address.
#### 2. Spring creates Address
   
   Internally, it creates an Address object.
#### 3. Spring creates Student
   
   It sees that the Student constructor requires an Address.
#### 4. Spring injects Address into Student
   
   It passes the already-created Address object to the Student constructor.
#### 5. Both objects are managed by Spring
   
   They are stored in the Spring IoC container as beans.
This is called **Inversion of Control** because the control of object creation and management moves from our application code to the Spring container.

Conceptually, Spring does something equivalent to:

```
Address address = new Address();

Student student = new Student(address);
```

### Types of IoC containers in Spring:
1. BeanFactory
2. ApplicationContext

**BeanFactory and ApplicationContext are both IoC containers in Spring. BeanFactory provides basic functionality such as bean creation, dependency injection and lifecycle management. ApplicationContext extends BeanFactory functionality and provides additional features such as event handling, internationalization and resource loading. ApplicationContext also creates singleton beans eagerly by default, whereas BeanFactory generally creates them lazily. In real-world Spring Boot applications, ApplicationContext is commonly used.**

Both **BeanFactory and ApplicationContext are IoC containers** in Spring. Both are responsible for creating, configuring, and managing beans.

But ApplicationContext provides more features than BeanFactory.

Let's understand with examples.

#### 1. What is BeanFactory?
BeanFactory is the basic IoC container in Spring.

Its main responsibility is:
- Creating beans.
- Managing bean lifecycle.
- Injecting dependencies.
- Providing beans when requested.

#### 2. What is ApplicationContext?
ApplicationContext is an advanced IoC container that extends BeanFactory.

It provides all the basic bean management features, along with additional enterprise application features.

For example:
- Internationalization (i18n).
- Event handling.
- Resource loading.
- Automatic integration with Spring features.
- Eager initialization of singleton beans by default.
Example:
```
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

Student student =
    context.getBean(Student.class);
```

In Spring Boot, we usually get the ApplicationContext automatically when the application starts.

```
@SpringBootApplication
public class MyApplication {

    public static void main(String[] args) {

        ApplicationContext context =
            SpringApplication.run(MyApplication.class, args);

        Student student = context.getBean(Student.class);
    }
}
```

#### Understand eager vs lazy initialization

This is an important difference.

Suppose you have:
```
@Component
public class Student {

    public Student() {
        System.out.println("Student object created");
    }
}
```
With BeanFactory:

By default, the bean is created when you request it.

```
Student student =
    factory.getBean(Student.class);
```
Only then is the object created.

**With ApplicationContext:**

By default, singleton beans are created when the application context is initialized, even before you request them using `getBean()`.

This is called **eager initialization**.

You can change this behaviour using `@Lazy`.

---

**Event Handling feature in Application Context**

One part of an application can notify other parts that something has happened.

Imagine an e-commerce application.

A customer places an order. After placing the order:
- An email should be sent.
- Inventory should be updated.
- A notification should be generated.
Should the OrderService directly call all three services?

It could, but that creates tight coupling.

Spring Event Handling provides another approach.

**Step 1: Create an event**

**Step 2: Publish the event**

**Step 3: Listen to the event**

**Kafka** also handles events. But **Spring Event Handling and Apache Kafka are not the same thing**. Both follow the event-driven approach, but they work at different levels.

Let's understand the difference.

**1. Spring Event Handling**

Spring provides an event mechanism for communication between components within the same application (JVM).

Example:

An order is placed, and you want to notify the EmailService.
```
publisher.publishEvent(
    new OrderPlacedEvent("ORD101")
);
```

The EmailService listens:
```
@EventListener
public void sendEmail(OrderPlacedEvent event) {
    System.out.println("Sending email");
}
```

Here:
- OrderService publishes an event.
- EmailService receives it.
- Both are part of the same Spring application.

**2. Kafka Event Handling**

Kafka is a distributed event streaming platform.

It allows different applications or services to communicate through events, even when they run on different servers.

Here:
- Order Service publishes an event to Kafka.
- Kafka stores the event in a topic.
- Email Service consumes the event.
- Inventory Service also consumes the event.
These services can run independently on different machines.

---

**Internationalization (i18n) feature in Application Context**

Supporting multiple languages in an application.

Imagine you are developing an application used in India.
Some users prefer English, some Telugu, and some Hindi.
Instead of hardcoding messages, You maintain messages in separate property files.

---

**Resource Loading feature in Application Context**

Loading resources such as files from different locations.

Suppose your application needs to read a configuration file, image, or text file.

Spring provides the Resource abstraction to load resources from different locations.

For example:

Loading a file from the classpath
```
ApplicationContext context =
    new ClassPathXmlApplicationContext();

Resource resource =
    context.getResource("classpath:data.txt");
```

Loading a file from the filesystem
```
Resource resource =
    new FileSystemResource("C:/data/data.txt");
```

---

### DI

**Dependency Injection** is a technique used to implement **IoC**.

It means providing an object with the dependencies it needs instead of making it create those dependencies itself.

#### Types of Dependency Injection in Spring

There are three commonly discussed types:

#### 1. Constructor Injection
```
@Component
public class Student {

    private final Address address;

    public Student(Address address) {
        this.address = address;
    }
}
```

#### 2. Setter Injection
```
@Component
public class Student {

    private Address address;

    @Autowired
    public void setAddress(Address address) {
        this.address = address;
    }
}
```

#### 3. Field Injection
```
@Component
public class Student {

    @Autowired
    private Address address;
}
```

Constructor injection is generally preferred because it makes required dependencies **explicit** and supports **immutability**.

---

## 4. What is Spring Bean ?

**A Spring Bean is an object that is instantiated, configured, and managed by the Spring IoC container. Spring manages its lifecycle and provides dependency injection to connect beans with each other.**

A Spring Bean is simply an object that is created, managed, and maintained by the Spring IoC (Inversion of Control) container.

### Difference between Java Object and Spring Bean

|Java Object	       |                                         Spring Bean|
|---|---|
|Created using `new` or another mechanism	                    |Created and registered by Spring|
|Lifecycle managed by your code or another framework        |	Lifecycle managed by Spring|

**Important**: Every Spring Bean is a Java object, but every Java object is NOT a Spring Bean.

- In Spring Framework, **@Component, @Service, @Repository**, and **@Controller** are all **Spring stereotype annotations**.

All four annotations tell Spring that a class should be detected during component scanning and registered as a Spring Bean.

The main difference is their purpose and responsibility in an application.

|Annotation|	Purpose|	Layer|
|---|---|---|
|@Component|	General-purpose Spring Bean|	Any layer |
|@Service |	Handles business logic	| Service layer |
|@Repository|	Handles database operations	| DAO/Persistence layer |
|@Controller|	Handles web requests and returns views|	Presentation layer|

### Difference between @Component and @Bean

**@Component is a class-level annotation used to make a class eligible for automatic Spring component scanning. Whereas @Bean is a method-level annotation used inside a configuration class to explicitly register the object returned by that method in the Spring IoC container. We generally use @Component for our own application classes and @Bean for third-party classes or when we need custom object creation logic.**
  
The main difference between @Component and @Bean is **where and how you tell Spring to create an object and manage it as a Spring Bean**.

Both register objects in the Spring IoC container, but they work differently.

**1. @Component**

`@Component` is applied directly to a **Java class**.

It tells Spring:

"Detect this class during component scanning, create its object, and manage it as a Spring Bean."

Example:
```
import org.springframework.stereotype.Component;

@Component
public class Student {

    public void display() {
        System.out.println("Hello Student");
    }
}
```

Here:
- @Component is placed above the class.
- Spring detects the class through component scanning.
- Spring creates the Student object.
- Spring manages its lifecycle.

**2. @Bean**

`@Bean` is applied to a method inside a **configuration class**.

It tells Spring:

"The object returned by this method should be registered as a Spring Bean."

Example:
```
@Configuration
public class AppConfig {

    @Bean
    public Student student() {
        return new Student();
    }
}
```

Here:
- @Configuration identifies the configuration class.
- @Bean tells Spring to register the returned object.
- student() creates and returns the Student object.
- Spring manages the returned object.

**Real-time example**

Imagine you are developing a Spring Boot application and need to use a third-party library.

Suppose the library provides this class:
```
public class PaymentClient {

    public void makePayment() {
        System.out.println("Payment successful");
    }
}
```

You cannot modify this class to add `@Component` because it belongs to a third-party library.

What do you do?

Use `@Bean`.

```
@Configuration
public class PaymentConfig {

    @Bean
    public PaymentClient paymentClient() {
        return new PaymentClient();
    }
}
```

Now Spring manages the PaymentClient object.

You can inject it wherever needed:
```
@Service
public class PaymentService {

    private final PaymentClient paymentClient;

    public PaymentService(PaymentClient paymentClient) {
        this.paymentClient = paymentClient;
    }
}
```

### NoUniqueBeanDefinitionException

Suppose you have an interface
```
public interface PaymentService {

    void makePayment();
}
```

Notice that we haven't added `@Component` here.

Why? Because an interface cannot be instantiated directly. Spring needs a concrete implementation to create an object.

Create two implementation classes
Both classes implement the same interface.

**Implementation 1:**
```
@Component
public class GooglePayService implements PaymentService {

    @Override
    public void makePayment() {
        System.out.println("Payment through Google Pay");
    }
}
```
**Implementation 2:**
```
@Component
public class PhonePeService implements PaymentService {

    @Override
    public void makePayment() {
        System.out.println("Payment through PhonePe");
    }
}
```
Here:
- @Component tells Spring to register GooglePayService as a bean.
- @Component tells Spring to register PhonePeService as a bean.
- Both beans implement PaymentService.

Now inject the interface into another class
```
@Service
public class PaymentController {

    private final PaymentService paymentService;

    public PaymentController(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```
Now comes the problem.

Spring finds two beans:
1. GooglePayService
2. PhonePeService
   
Both implement `PaymentService`.

**Which one should Spring inject?**

Spring cannot automatically choose one. Without further configuration, it throws:

`NoUniqueBeanDefinitionException`

**How do we solve this?**

There are two commonly used approaches.

**Approach 1: @Primary**

Use `@Primary` on the implementation you want Spring to prefer by default.
```
@Component
@Primary
public class GooglePayService implements PaymentService {

    public void makePayment() {
        System.out.println("Google Pay");
    }
}
```

```
@Component
public class PhonePeService implements PaymentService {

    public void makePayment() {
        System.out.println("PhonePe");
    }
}
```
Now:

```
@Service
public class PaymentController {

    private final PaymentService paymentService;

    public PaymentController(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

Spring injects `GooglePayService` because it has `@Primary`.

**Approach 2: @Qualifier**

Use `@Qualifier` when you explicitly want a particular implementation.
```
@Service
public class PaymentController {

    private final PaymentService paymentService;

    public PaymentController(
        @Qualifier("phonePeService") PaymentService paymentService) {

        this.paymentService = paymentService;
    }
}
```

Spring injects `PhonePeService`.

Why `phonePeService`?

By default, Spring uses the class name with its first letter converted to lowercase as the bean name.
- `GooglePayService` → `googlePayService`
- `PhonePeService` → `phonePeService`

---

## 5. Bean scopes in Spring

In Spring Framework, **Bean Scope defines how many instances of a Spring Bean are created and how long those instances are available within the container or application context**.

In simple words:

Bean scope answers two questions:
1. How many objects of a bean should Spring create?
2. When should those objects be reused or created again?

Spring supports **6 bean scopes**.

**Types of Bean Scopes**

|Scope|	Meaning|
|---|---|
|Singleton|	Only one bean instance per Spring IoC container|
|Prototype|	A new bean instance every time it is requested from the container|
|Request|	One bean instance per HTTP request|
|Session|	One bean instance per HTTP session|
|Application|	One bean instance per ServletContext|
|WebSocket|	One bean instance per WebSocket session|

Let's understand each with examples.

**1. Singleton Scope**

**Default Bean scope** in Spring is **Singleton**.

Singleton means Spring creates only **one instance of a bean per Spring IoC container** and reuses that instance whenever the bean is requested.

Example:
```
@Component
@Scope("singleton")
public class StudentService {

}
```

Now suppose:
```
StudentService s1 = context.getBean(StudentService.class);
StudentService s2 = context.getBean(StudentService.class);

System.out.println(s1 == s2);
```

Output:
```
true
```

Why?

Because both variables refer to the same bean instance.

**Real-world example:**
- A shared configuration service.
- A stateless business service.

**2. Prototype Scope**

Prototype means Spring creates a **new bean instance every time the bean is requested from the container**.

Example:
```
@Component
@Scope("prototype")
public class StudentService {

}
```

Now:
```
StudentService s1 = context.getBean(StudentService.class);
StudentService s2 = context.getBean(StudentService.class);

System.out.println(s1 == s2);
```

Output:
```
false
```

Why?

Because Spring creates two different objects.

**Real-world example:**
- A separate report-generation object for each operation.
- A temporary processing object that maintains its own state.

**Important**: Spring creates prototype beans but does not manage their complete destruction lifecycle. The client is responsible for cleanup of resources after receiving them.

**3. Request Scope**

Request scope means Spring creates **one bean instance for each HTTP request**.

Example:
```
@Component
@RequestScope
public class RequestData {

}
```

Suppose two users send HTTP requests:
- User A sends request 1 → Object A created.
- User B sends request 2 → Object B created.
- 
Each HTTP request gets its own object.

**Real-world example:**
- Storing request-specific user information.
- Storing request tracking or correlation IDs.

**4. Session Scope**

Session scope means Spring creates **one bean instance for each HTTP session**.

Example:
```
@Component
@SessionScope
public class UserSession {

}
```

Suppose:
- User A logs in → Session A gets an object.
- User A sends another request in the same session → Same object is reused.
- User B logs in → Session B gets a different object.
  
**Real-world example:**
- Shopping cart information.
- User-specific session preferences.

### Important interview questions

**Q1. What is the difference between Singleton and Prototype?**

|Singleton|	Prototype|
|---|---|
|One instance per container|	New instance for each container lookup|
|Same object is reused|	Different objects are created|
|Default scope|	Must be explicitly configured|

**Q2. Does Singleton mean only one object in the entire JVM?**

No. It means one instance per Spring IoC container, not one instance across the entire JVM.

**Q3. Does Spring destroy Prototype beans automatically?**

Spring does not manage their complete destruction lifecycle. Cleanup is the client's responsibility.

**Q4. What happens if a Singleton bean injects a Prototype bean?**

This is a particularly important interview question.

Suppose:
```
@Component
@Scope("prototype")
public class Student {
}
```

And:

```
@Component
public class College {

    @Autowired
    private Student student;

}
```

Many beginners assume that every time they access `College`, Spring will create a new `Student`.

That is incorrect.

Because College is Singleton by default, Spring creates it once and injects a Prototype Student during its creation. That same Student instance remains inside College.

If you need a fresh Prototype instance each time, you need an approach such as `ObjectProvider<Student>`.
