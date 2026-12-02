# Sem Erros: backend

Spring Boot REST API for planning a course's assessment calendar. Staff log in, pick a course and schedule each subject's tests, exams and assignments by semester. Classrooms, courses and subjects are imported from a CSV file at startup.

Group project for Software Quality, Universidade Portucalense (2024). Frontend: [Sem-Erros-React-Public](https://github.com/hulkhongan300/Sem-Erros-React-Public).

## Stack

- Java 17, Spring Boot (Web, Data JPA), MySQL
- Controllers → services → repositories, with DTOs and mappers
- JUnit tests for each service implementation, JaCoCo coverage (configured in `pom.xml`)

## API

| Resource | Base path |
|---|---|
| Users (plus `POST /login`) | `/app/users` |
| Courses | `/app/courses` |
| Subjects | `/app/subjects` |
| Semesters | `/app/semesters` |
| Evaluations | `/app/evaluations` |
| Classrooms | `/app/classrooms` |

## Running

Needs a MySQL database called `semerros` on `localhost:3306` (see `src/main/resources/application.properties`).

```bash
./mvnw spring-boot:run   # API on http://localhost:8080
./mvnw test
```
