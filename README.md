# OOP Backend

A Spring Boot backend written in Java as part of an object-oriented programming project. It is built with Maven and uses the Maven Wrapper, so you don't need Maven installed.

## Tech stack

- Java 23
- Spring Boot (Spring Web)
- Maven (with the included wrapper)

## Getting started

### Prerequisites

- JDK 23 or later

### Run

```bash
./mvnw spring-boot:run        # macOS / Linux
mvnw.cmd spring-boot:run      # Windows
```

### Test

```bash
./mvnw test
```

### Build

```bash
./mvnw clean package
java -jar target/OOP-Backend-0.0.1-SNAPSHOT.jar
```

## Project structure

```
src/main/java/com/kaja/oopbackend/
  OopBackendApplication.java   Spring Boot entry point
  Config.java                  Application configuration
src/test/                      Tests
```
