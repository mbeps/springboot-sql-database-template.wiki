This guide will walk you through setting up an empty Spring Boot 3 project with database connectivity, using Java 17, Gradle 8, and Lombok. I'll provide all the necessary code and configuration files.

## 1. Project Structure Setup

First, let's create the basic project structure:

```
my-spring-project/
├── build.gradle
├── settings.gradle
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── demo/
│   │   │               ├── Application.java
│   │   │               ├── controller/
│   │   │               ├── entity/
│   │   │               │   └── Product.java
│   │   │               ├── repository/
│   │   │               │   └── ProductRepository.java
│   │   │               └── service/
│   │   │                   └── ProductService.java
│   │   └── resources/
│   │       └── application.yaml
│   └── test/
│       └── java/
│           └── com/
│               └── example/
│                   └── demo/
```

## 2. Gradle Configuration

Create `settings.gradle`:

Create `build.gradle`:

## 3. Application Configuration

Create `application.yaml`:

## 4. Java Code

### Main Application Class



### Entity Example



### Repository Example





### Service Example





### Controller Example





## 5. Step-by-Step Setup Instructions

### Step 1: Set Up PostgreSQL

1. Install PostgreSQL if not already installed
2. Create a database called `mydatabase`:
   ```sql
   CREATE DATABASE mydatabase;
   ```
3. Ensure PostgreSQL is running on port 5432

### Step 2: Create Project Structure

Create all the directories and files as outlined in the project structure section. You can do this manually or use a Spring Initializer.

### Step 3: Configure Gradle

Copy the provided `build.gradle` and `settings.gradle` files to your project root.

### Step 4: Configure Application Properties

Copy the provided `application.yaml` file to `src/main/resources/`.

### Step 5: Add Java Classes

Copy the provided Java class files to their respective directories:
- `Application.java` to `src/main/java/com/example/demo/`
- `Product.java` to `src/main/java/com/example/demo/entity/`
- `ProductRepository.java` to `src/main/java/com/example/demo/repository/`
- `ProductService.java` to `src/main/java/com/example/demo/service/`
- `ProductController.java` to `src/main/java/com/example/demo/controller/`

### Step 6: Run the Application

You can run the application using Gradle:

```bash
./gradlew bootRun
```

Or from your IDE by running the `Application.java` class.

## 6. Testing the Setup

Once the application is running, you can test the API endpoints:

### Create a Product
```bash
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Test Product","description":"A test product","price":19.99}'
```

### Get All Products
```bash
curl http://localhost:8080/api/products
```

### Get Product by ID
```bash
curl http://localhost:8080/api/products/1
```

## 7. Further Customisations

### Using Other Databases

To use a different database:

1. In `build.gradle`, comment out the PostgreSQL dependency and uncomment your preferred database
2. Update the `application.yaml` with the correct JDBC URL, driver, and dialect

For MySQL:
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mydatabase
    username: root
    password: password
    driver-class-name: com.mysql.cj.jdbc.Driver
  jpa:
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
```

For H2 (in-memory database):
```yaml
spring:
  datasource:
    url: jdbc:h2:mem:testdb
    username: sa
    password: password
    driver-class-name: org.h2.Driver
  jpa:
    properties:
      hibernate:
        dialect: org.hibernate.dialect.H2Dialect
  h2:
    console:
      enabled: true
```

### Adding Database Migration Tools

For database migrations, add Flyway or Liquibase:

```gradle
// In build.gradle
dependencies {
    // For Flyway
    implementation 'org.flywaydb:flyway-core'
    
    // For Liquibase
    // implementation 'org.liquibase:liquibase-core'
}
```

Then create migration scripts in the appropriate directories.

## 8. Key Concepts

### Entity-Relationship with JPA

JPA entities represent database tables. The relationship between entities is modelled using annotations:

- `@OneToOne` - One-to-one relationship
- `@OneToMany` / `@ManyToOne` - One-to-many relationship
- `@ManyToMany` - Many-to-many relationship

### Transaction Management

Spring provides transaction management via the `@Transactional` annotation. For example:

```java
@Transactional
public Product saveProduct(Product product) {
    // This entire method will be run in a transaction
    return productRepository.save(product);
}
```

### Repository Query Methods

Spring Data JPA allows you to define query methods by name convention. For example:

```java
List<Product> findByNameContainingIgnoreCase(String name);
```

This generates a query like:
```sql
SELECT * FROM products WHERE LOWER(name) LIKE LOWER('%' || ? || '%')
```

## Conclusion

You now have a complete Spring Boot 3 application with database connectivity using PostgreSQL, Java 17, Gradle 8, and Lombok. This empty project provides the foundation for building any database-driven application. Feel free to extend it with additional entities, relationships, and business logic as needed.