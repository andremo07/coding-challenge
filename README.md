# Coding challenge

Java 17, Spring Boot 3.5, Maven.

| Task | Command |
|---|---|
| Test | `mvn test` |
| Run with in-memory H2 | `mvn spring-boot:run` |
| Run with Postgres in Docker | `docker compose up --build` |
| Stop Docker | `docker compose down` |

Health check: http://localhost:8080/actuator/health
