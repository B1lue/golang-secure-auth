# Golang Secure Auth API

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-Authentication-333333?style=flat-square)

A REST API built with Go to explore backend authentication, password protection and access control using JSON Web Tokens (JWT).

## Overview

The project provides user registration, login and a protected profile endpoint. Its modular organization separates HTTP routing, business logic, persistence, configuration and authentication middleware.

## Features

- User registration and authentication.
- Password hashing with bcrypt (not reversible encryption).
- JWT-based access control for protected routes.
- PostgreSQL persistence through GORM and automatic user model migration.
- Environment-based application configuration.
- HTTP routing and middleware with Gin.

## Tech stack

| Technology | Purpose |
| --- | --- |
| Go 1.24 | Backend development |
| Gin | HTTP routing and middleware |
| PostgreSQL | Relational data storage |
| GORM | Database access and migration |
| JWT | Token-based authentication |
| bcrypt | Password hashing |
| godotenv | Loading local environment variables |

## Project structure

```text
.
├── config/       # Application configuration
├── controllers/  # Request handling
├── middleware/   # Authentication middleware
├── models/       # Data models
├── routes/       # API routing
├── utils/        # Supporting functions
├── go.mod        # Go module dependencies
└── main.go       # Application entry point
```

## API endpoints

| Method | Endpoint | Purpose | Authentication |
| --- | --- | --- | --- |
| POST | `/api/auth/register` | Create a user account | No |
| POST | `/api/auth/login` | Authenticate a user | No |
| GET | `/api/profile` | Retrieve the authenticated user's profile | JWT |

## Getting started

Requirements: Go 1.24 or compatible newer version, PostgreSQL and Git.

Clone the repository and install dependencies:

```bash
git clone https://github.com/B1lue/golang-secure-auth.git
cd golang-secure-auth
go mod download
```

Create a PostgreSQL database and a `.env` file in the project root. Replace the example credentials and secret with your own values:

```dotenv
DATABASE_URL=postgres://user:password@localhost:5432/chatauth?sslmode=disable
JWT_SECRET=replace_with_a_long_random_secret
PORT=8080
```

Start the server:

```bash
go run .
```

The API listens on `http://localhost:8080` with this configuration. Use an HTTP client to exercise the endpoints. Send a valid JWT in the `Authorization: Bearer <token>` header for protected requests.

## Security and future improvements

This project is a learning implementation, not a production-ready identity service. Before deployment, enforce a strong secret with no insecure fallback, restrict CORS to trusted origins, enable HTTPS and appropriate database TLS, and add automated tests and rate limiting. Keep `.env` and real credentials out of version control.

Docker-based deployment and database portability are possible future improvements; the current entry point uses PostgreSQL.
