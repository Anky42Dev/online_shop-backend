# TradeOps — Online Shop Backend

A Spring Boot backend for an online shop with customer, trader, courier and administrative workflows. The project demonstrates a layered REST service and relational persistence.

**Scope:** Backend project; no standalone web frontend is included.

## Features

- Product catalog, categories and cart operations.
- Order management and delivery-task flows.
- Trader product, order and analytics endpoints.
- Role-based account APIs and JWT authentication code.
- Database migrations, OpenAPI configuration and integration-test source.

## Tech stack

Java 21, Spring Boot, Spring Security, Spring Data JPA, PostgreSQL, Flyway, MapStruct, Maven, Docker Compose.

## Repository structure

- `src/main/java/com/tradeops/controller/` — REST controllers
- `src/main/java/com/tradeops/service/` — business logic
- `src/main/java/com/tradeops/security/` — authentication configuration
- `src/main/resources/db/migration/` — database schema migrations
- `src/test/` — test sources

## Getting started

Prepare a fresh development environment and review [security setup](SECURITY_SETUP.md) before running containers. Use a local, untracked environment configuration derived from the example; do not commit credentials.

```bash
docker compose up --build
```

For Java development, the Maven wrapper and `pom.xml` are provided.

## Security and data

Do not use production credentials or customer data to run this repository. Review the environment file, secrets, role permissions and deployment settings before exposing a demo.

## Project status

This overview describes the repository as it exists in source control. A successful build, deployment and production readiness have not been independently verified.
