# Product Management API

## Week 3 - Spring Boot Core Assignment

### Objective

Develop a RESTful Product Management API using Spring Boot, Spring Data JPA, and MySQL while following layered architecture, clean coding standards, and proper documentation.

---

## Features

* Create Product
* Get All Products
* Get Product By ID
* Update Product
* Delete Product
* Global Exception Handling
* Layered Architecture
* MySQL Database Integration
* Spring Data JPA Repository Support
* RESTful API Development

---

## Technologies Used

* Java 17
* Spring Boot
* Spring Data JPA
* MySQL
* Maven
* REST APIs
* VS Code
* Thunder Client / Postman

---

## Project Structure

```text
ProductManagementAPI
│
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com.example.productmanagement
│   │   │       ├── controller
│   │   │       │   └── ProductController.java
│   │   │       │
│   │   │       ├── entity
│   │   │       │   └── Product.java
│   │   │       │
│   │   │       ├── repository
│   │   │       │   └── ProductRepository.java
│   │   │       │
│   │   │       ├── service
│   │   │       │   ├── ProductService.java
│   │   │       │   └── ProductServiceImpl.java
│   │   │       │
│   │   │       ├── exception
│   │   │       │   ├── ResourceNotFoundException.java
│   │   │       │   └── GlobalExceptionHandler.java
│   │   │       │
│   │   │       └── ProductmanagementApplication.java
│   │   │
│   │   └── resources
│   │       └── application.properties
│
├── pom.xml
└── README.md
```

---

## Layered Architecture

### Controller Layer

Handles incoming HTTP requests and returns responses.

### Service Layer

Contains business logic and application processing.

### Repository Layer

Performs database operations using Spring Data JPA.

### Entity Layer

Represents database tables as Java classes.

### Exception Layer

Provides centralized exception handling.

---

## Database Setup

Create the database:

```sql
CREATE DATABASE productdb;
```

Configure `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/productdb
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

server.port=8080
```

---

## API Endpoints

### Create Product

**POST** `/api/products`

Request Body:

```json
{
  "name": "Laptop",
  "category": "Electronics",
  "price": 65000
}
```

---

### Get All Products

**GET** `/api/products`

---

### Get Product By ID

**GET** `/api/products/{id}`

Example:

```http
/api/products/1
```

---

### Update Product

**PUT** `/api/products/{id}`

Request Body:

```json
{
  "name": "Gaming Laptop",
  "category": "Electronics",
  "price": 80000
}
```

---

### Delete Product

**DELETE** `/api/products/{id}`

Example:

```http
/api/products/1
```

---

## How to Run the Project

### Clone Repository

```bash
git clone <repository-url>
```

### Navigate to Project Folder

```bash
cd ProductManagementAPI
```

### Build Project

```bash
./mvnw clean compile
```

### Run Application

```bash
./mvnw spring-boot:run
```

Application starts on:

```text
http://localhost:8080
```

---

## API Testing

The APIs were successfully tested using Thunder Client/Postman.

Sample GET Request:

```http
GET http://localhost:8080/api/products
```

Sample POST Request:

```json
{
  "name": "Laptop",
  "category": "Electronics",
  "price": 65000
}
```

---

## Learning Outcomes

* Spring Boot Fundamentals
* REST API Development
* Layered Architecture
* Spring Data JPA Integration
* MySQL Database Connectivity
* Exception Handling
* Maven Build Management
* API Testing

---

## Assignment Completion Status

✔ REST APIs for Product Management

✔ Layered Architecture

✔ Spring Data JPA

✔ MySQL Integration

✔ CRUD Operations

✔ Exception Handling

✔ API Testing

✔ Clean Coding Standards

✔ Documentation
