# One-To-One Mapping using Hibernate (Spring Boot + JPA)

## 📌 Project Description

This project demonstrates One-To-One relationship mapping using Hibernate and Spring Boot JPA.

In this project, one entity is connected to exactly one other entity.
This type of mapping is commonly used when one record must be associated with only one record in another table.

Example: One Student has one Address.

This project is created while learning Hibernate ORM and Spring Boot backend development.

---

## 🚀 Features

- Spring Boot application
- Hibernate ORM mapping
- One-To-One relationship
- JPA annotations
- Automatic table creation
- MySQL database connection
- Data fetching using Hibernate

---

## 🛠 Technologies Used

- Java
- Spring Boot
- Hibernate
- Spring Data JPA
- MySQL
- Maven

---

## 📂 Concept Used

One-To-One Mapping

Examples:

- One Student → One Address
- One User → One Profile
- One Person → One Passport
- One Employee → One ID Card

---

## 📂 Example Mapping

### Student Entity

```java
@Entity
public class Student {

    @Id
    @GeneratedValue
    int id;

    String name;

    @OneToOne
    @JoinColumn(name = "address_id")
    Address address;

}
```

### Address Entity

```java
@Entity
public class Address {

    @Id
    @GeneratedValue
    int id;

    String city;
    String state;

}
```

---

## 📂 Project Structure

```
one-to-one-project/
│
├── entity/
│   ├── Student.java
│   ├── Address.java
│
├── repository/
│
├── controller/
│
├── application.properties
│
└── README.md
```

---

## ▶ How to Run

1. Open project in IDE

- Spring Tool Suite
- IntelliJ
- VS Code

2. Configure database

```
spring.datasource.url=jdbc:mysql://localhost:3306/dbname
spring.datasource.username=root
spring.datasource.password=****
spring.jpa.hibernate.ddl-auto=update
```

3. Run main class

```
SpringBootApplication.java
```

4. Test API using browser / Postman

```
http://localhost:8080
```

---

## 🎯 Learning Purpose

- Learn Hibernate relationships
- Learn One-To-One mapping
- Learn JPA annotations
- Practice backend development
- Prepare for Java Backend interviews

---

## 👨‍💻 Author

Ramudu Gurrapu  
Java Full Stack Developer  
GitHub: https://github.com/Ramudu193  
Email: gurrapuramudu11@gmail.com

---
