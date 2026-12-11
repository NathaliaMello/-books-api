# books-api

REST API for managing books, categories and book ratings, with book data from the Google Books API.
Built with Spring Boot as a learning project.

Frontend: [books-web](https://github.com/YOUR-USER/books-web) (React / Next.js).

## Features

- User registration and login with JWT authentication
- Role-based access control (RBAC) with two roles: USER and ADMIN
- Create, update and list books, with dynamic filtering
- Manage categories
- Rate books: one rating per user per book (rating again updates it), with the book's average and vote count kept up to date
- Integration with the Google Books API to enrich book data (description and ISBN) when a book is created
- Interactive API documentation (OpenAPI / Swagger UI)
- Consistent error responses through a global exception handler

## Tech stack

- Java 21 and Spring Boot 4.0.4
- Spring Security with JWT and role-based access control
- Spring Data JPA, using JPA Specifications for dynamic filters
- MySQL
- RestClient for calls to the Google Books API
- OpenAPI documentation
- Maven

## Architecture

The code is organized in layers, and the domain does not depend on the infrastructure:

```
com.mello.nathalia.booksapi
  api/             Controllers, request and response objects, mappers
  common/          Exception handling and shared response types
  config/          CORS, OpenAPI, RestClient and security configuration
  domain/          Models, repository interfaces and services (business rules)
  infrastructure/
    client/        Google Books API client
    persistence/   Repository implementations on top of Spring Data JPA, specifications
    security/      JWT filter and token service
```

Repository interfaces live in the domain layer and are implemented in the infrastructure layer, so the
business rules don't depend on JPA.

## Running locally

Prerequisites: Java 21 and Docker.

```bash
# 1. Start MySQL (Docker)
docker compose up -d

# 2. Start the API
./mvnw spring-boot:run
```

The default database values are in `docker-compose.yml` and are for local development only.
To change them, copy `.env.example` to `.env` and edit it.

Configuration is read from a `.env` file (never commit it) or from environment variables:

| Variable | Description |
| --- | --- |
| `DB_URL` / `DB_USERNAME` / `DB_PASSWORD` | MySQL connection |
| `JWT_SECRET` | Secret used to sign the API's own JWT tokens |
| `JWT_EXPIRATION` | Token lifetime in milliseconds (for example, `86400000` is 24 hours) |
| `GOOGLE_BOOKS_API_KEY` | Optional. Without it, Google Books still answers, but with a lower quota |

Once it is running, open the Swagger UI at http://localhost:8080/swagger-ui.html
to see and try every endpoint.

## Rating rules

- A user has at most one rating per book. Rating again replaces the previous value.
- After each rating, the book's average is recalculated from all ratings, rounded to one decimal place (half up) and capped at 5.0. The number of votes is stored too.
- A user can read their own rating for a book. If there is none, the API answers with `204 No Content`.
- The operation is transactional, so the rating and the new average are saved together.

## Google Books integration

The client searches Google Books by title and author, takes the first result and reads its description and ISBN.
If the call fails or returns nothing, the error is logged and the API continues without that data, so Google Books being down does not break the API.

## Tests

Run all tests with:

```bash
./mvnw test
```

To run a single test class: `./mvnw test -Dtest=ClassName`.

The tests cover the main business rules and security:

- Services: authentication, books, categories and ratings
- Security: JWT token creation and validation (`JwtService`)
- Controllers: category endpoints (`CategoryControllerTest`)

## Status

Complete as a learning project. The core features work: authentication, books, categories, ratings and the Google Books integration.

I stopped here on purpose. More endpoints would have been more of the same, so I moved on to a new challenge: microservices, in [ecommerce-quarkus](https://github.com/YOUR-USER/ecommerce-quarkus).
