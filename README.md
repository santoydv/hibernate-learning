# Hibernate Student Insert (Java)

A simple Java + Hibernate project to insert a `Student` record into a database table.

---

## Features
- Uses Hibernate ORM with annotations (`@Entity`)
- Inserts one Student object into the database
- Uses `session.persist()` inside a transaction

---

## Tech Stack
- Java
- Hibernate ORM
- JDBC Driver (PostgreSQL)
- Maven

---

## Project Structure
```bash
src/
 └── main/
     ├── java/
     │   └── org/example/
     │       ├── Main.java
     │       └── Student.java
     └── resources/
         └── hibernate.cfg.xml
