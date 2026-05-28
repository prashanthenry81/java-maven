# Spring Boot REST API

A simple REST API built with Spring Boot 3.3 and Java 21.

## Endpoints

| Method | URL | Description |
|--------|-----|-------------|
| GET | /api/items | Get all items |
| GET | /api/items/{id} | Get item by ID |
| POST | /api/items | Create a new item |
| PUT | /api/items/{id} | Update an item |
| DELETE | /api/items/{id} | Delete an item |

## Run Locally

```bash
./mvnw spring-boot:run
```

Or build and run the JAR:

```bash
./mvnw clean package
java -jar target/api-1.0.0-SNAPSHOT.jar
```

API will be available at: http://localhost:8080

## Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit: Spring Boot REST API"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```
