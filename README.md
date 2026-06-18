# Users API (Go + Fiber)

RESTful API for managing users with name and date of birth. Age is calculated dynamically when fetching user details.

## Tech Stack

- [GoFiber](https://gofiber.io/) — HTTP framework
- PostgreSQL + [SQLC](https://sqlc.dev/) — type-safe database access
- [Uber Zap](https://github.com/uber-go/zap) — structured logging
- [go-playground/validator](https://github.com/go-playground/validator) — request validation

## Project Structure

```
/cmd/server/main.go          # Application entry point
/config/                     # Configuration loading
/db/migrations/              # SQL migrations
/db/queries/                 # SQLC query definitions
/db/sqlc/                    # SQLC generated code
/internal/handler/           # HTTP handlers
/internal/repository/        # Database repository layer
/internal/service/           # Business logic
/internal/routes/            # Route registration
/internal/middleware/        # Request ID & logging middleware
/internal/models/            # Domain models & age calculation
/internal/logger/            # Logger setup
```

## Prerequisites

- Go 1.22+
- PostgreSQL 14+
- [SQLC](https://docs.sqlc.dev/en/latest/overview/install.html) (for regenerating DB code)

## Setup

### 1. Clone and configure

```bash
git clone <your-repo-url>
cd go-users-api
cp .env.example .env
```

### 2. Start PostgreSQL

Using Docker:

```bash
docker compose up db -d
```

Or use your own PostgreSQL instance and update `.env` accordingly.

### 3. Generate SQLC code (if needed)

```bash
cd db
sqlc generate
cd ..
```

### 4. Install dependencies and run

```bash
go mod tidy
go run ./cmd/server
```

The server starts on `http://localhost:8080`.

## Docker (full stack)

```bash
docker compose up --build
```

This starts PostgreSQL and the API together.

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/users` | Create a user |
| GET | `/users/:id` | Get user by ID (includes `age`) |
| PUT | `/users/:id` | Update a user |
| DELETE | `/users/:id` | Delete a user (204 No Content) |
| GET | `/users` | List all users (includes `age`) |

### Create User

```bash
curl -X POST http://localhost:8080/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","dob":"1990-05-10"}'
```

### Get User by ID

```bash
curl http://localhost:8080/users/1
```

Response includes dynamically calculated `age`:

```json
{
  "id": 1,
  "name": "Alice",
  "dob": "1990-05-10",
  "age": 35
}
```

### List Users

```bash
curl http://localhost:8080/users
```

Optional pagination:

```bash
curl "http://localhost:8080/users?page=1&page_size=10"
```

Paginated response:

```json
{
  "data": [...],
  "page": 1,
  "page_size": 10,
  "total": 1,
  "total_pages": 1
}
```

### Update User

```bash
curl -X PUT http://localhost:8080/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice Updated","dob":"1991-03-15"}'
```

### Delete User

```bash
curl -X DELETE http://localhost:8080/users/1
```

## Middleware

- **Request ID** — Every response includes an `X-Request-Id` header
- **Request logging** — Logs method, path, status, and duration via Zap

## Tests

Run unit tests for age calculation:

```bash
go test ./...
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| PORT | 8080 | HTTP server port |
| DB_HOST | localhost | PostgreSQL host |
| DB_PORT | 5432 | PostgreSQL port |
| DB_USER | postgres | Database user |
| DB_PASSWORD | postgres | Database password |
| DB_NAME | users_db | Database name |
| DB_SSLMODE | disable | PostgreSQL SSL mode |
