# Architecture & Structure Overview

This document summarizes the architecture and structure of the `apihub_go` project based on exploration.

## High-Level Overview

`apihub_go` is a Go implementation of the FreeAPI project, designed as a comprehensive API hub. It follows a clean architecture pattern, using **Gin** for routing and **MongoDB** for persistence (specifically for the Auth module). It also serves public data APIs backed by JSON files.

## Project Structure

- **`cmd/`**: Contains the application entry point.
  - `server/main.go`: Initializes configuration, database connection, logger, and sets up the Gin router and middleware.

- **`internal/`**: Core application logic, organized by layer and feature.
  - **`domain/`**: Defines the core business entities and interfaces (e.g., `User`, `AuthService`).
  - **`handler/`**: HTTP request handlers.
    - `auth`: Handles user registration, login, token refresh.
    - `public`: Handles public data APIs (e.g., random users, jokes, stocks).
    - `kitchensink`: Utility handlers for testing HTTP features.
  - **`service/`**: Business logic implementation.
    - `auth`: Interacts directly with MongoDB for user management (hashing passwords, JWT generation).
    - `public`: Reads data from JSON files located in `data/`.
  - **`middleware/`**: Custom middleware for cross-cutting concerns (CORS, Rate Limiting, Logging, Error Handling).

- **`pkg/`**: Shared libraries and utilities.
  - `config`: Configuration loading via `.env` and environment variables.
  - `database`: MongoDB connection logic.
  - `logger`: Structured logging setup.
  - `response`: Standardized API response helpers.

- **`data/`**: Static JSON data files used by the public APIs (e.g., `books.json`, `randomuser.json`).

## Key Dependencies

- **Framework**: [Gin](https://github.com/gin-gonic/gin)
- **Database Driver**: [mongo-driver](https://go.mongodb.org/mongo-driver)
- **Authentication**: JWT (`github.com/golang-jwt/jwt/v5`) and Bcrypt (`golang.org/x/crypto/bcrypt`)
- **Documentation**: Swagger (`github.com/swaggo/swag`)
- **Configuration**: `godotenv` (`github.com/joho/godotenv`)

## Observations

1. **Authentication**: The Auth module uses MongoDB. The `AuthService` interacts directly with the `users` collection, effectively combining service and repository logic.
2. **Public APIs**: These are read-only APIs that serve data from local JSON files in the `data/` directory. Services like `RandomUserService` load this data into memory on startup.
3. **Testing**: The project emphasizes TDD, with tests located in `tests/` (though I focused on the source code structure).
