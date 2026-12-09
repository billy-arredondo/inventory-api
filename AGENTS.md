# Repository Guidelines

## Project Structure & Module Organization

This is a Java 25 REST API built with the JDK HTTP server, JDBC, H2, and Jackson. Production code is under `src/main/java/com/warehouse/inventory`: `api/` handles HTTP, `service/` contains validation and business rules, `repository/` owns SQL, and `model/`, `dto/`, `config/`, and `exception/` hold supporting types. The database schema is `src/main/resources/schema.sql`. Tests live in `src/test/java/com/warehouse/inventory`; `target/` and runtime `data/` are generated and should not be committed.

## Build, Test, and Development Commands

- `mvn clean package` — compile, run tests, and create the executable shaded JAR at `target/inventory-api.jar`.
- `mvn test` — run the JUnit test suite.
- `mvn -B verify` — run the CI verification lifecycle.
- `java -jar target/inventory-api.jar` — start locally on port 8080; set `SEED_DEMO_DATA=true` to load sample data. Configure the port and database through the environment variables documented in `README.md`.

Use JDK 25 and Maven 3.9 or newer. The GitHub Actions workflow runs verification for pushes to `main` and pull requests.

## Coding Style & Naming Conventions

Use four spaces for Java indentation and keep code in the existing `com.warehouse.inventory` package structure. Use `UpperCamelCase` for classes and records, `lowerCamelCase` for methods and fields, and descriptive names that reflect API or inventory concepts. Keep HTTP translation in controllers, business rules in services, and parameterized SQL in repositories. Format imports and follow nearby files; no formatter or linter is configured.

## Testing Guidelines

Tests use JUnit Jupiter. Name test classes `*Test.java` and test methods descriptively, commonly in `doesThingWhenCondition` form. Add service tests for validation and stock rules, and integration tests in `ApiIntegrationTest` when behavior crosses HTTP boundaries. Use `TestSupport` for isolated in-memory H2 databases. Run `mvn test` before submitting; CI additionally runs `mvn -B verify`.

## Commit & Pull Request Guidelines

Recent commits use short, imperative subjects, often in Spanish (for example, `Corrijo nombre del jar en Dockerfile`). Keep each commit focused and its subject concise. Pull requests should explain the behavior change, note configuration or API impacts, link a related issue when available, and include test evidence. Include request/response examples for API changes; screenshots are not usually relevant to this backend.

## Security & Configuration

Do not commit credentials, local database files, or generated artifacts. Read secrets and runtime settings from environment variables. Keep SQL parameterized and preserve the database and service checks that prevent invalid or negative stock.
