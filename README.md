# Spring Questions

## 1. Difference between Spring and Spring Boot?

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

## 3. What is IoC (Inversion of Control)?
