# URL Shortener —
## 28 December 2026

**Focus:** PostgreSQL integration, storage abstraction, database connection pooling, configuration management and application initialization.

**Language:** Go  
**Database:** PostgreSQL 18.6  
**Driver:** pgx v5  
**Project:** `github.com/Anku55/url-shortener`

---

# 1. Today's Development Objectives

Today's work focused on moving the URL Shortener from an in-memory application to a PostgreSQL-backed application.

We worked on these components:

1. Domain-level errors.
2. PostgreSQL storage implementation.
3. PostgreSQL integration tests.
4. Database configuration.
5. PostgreSQL connection pool initialization.
6. Application startup integration.
7. Dependency injection.
8. Compilation and test verification.

The most important architectural change was replacing the in-memory storage implementation with PostgreSQL without changing the service layer.

---

# 2. Domain Errors

**File:** `internal/domain/error.go`

We created shared application-level errors.

```go
package domain

import "errors"

var (
    ErrCodeAlreadyExists = errors.New("short code already exists")
    ErrURLNotFound       = errors.New("short code not found")
    ErrInvalidURL        = errors.New("invalid URL")
)
```

## Why do we need domain errors?

Consider two storage implementations:

- MemoryStorage
- PostgresStorage

Both can encounter the same logical problems.

For example:
- A short code already exists.
- A requested short code does not exist.

However, the underlying causes are different.

MemoryStorage might detect a duplicate through a map lookup.

PostgreSQL might detect a duplicate through a unique constraint violation.

The service should not need to know these implementation details.

Instead, both storage implementations return the same domain error.

### Example

```go
return domain.ErrCodeAlreadyExists
```

This creates a common error contract between storage and service.

## Important Go concepts

### Sentinel errors

An error declared as a package-level variable and reused throughout an application is commonly called a sentinel error.

Example:

```go
var ErrNotFound = errors.New("not found")
```

### `errors.Is()`

Used to check whether an error matches a particular error value.

```go
if errors.Is(err, domain.ErrURLNotFound) {
    // Handle missing URL
}
```

### `errors.As()`

Used to find and extract an error of a particular type.

```go
var pgErr *pgconn.PgError

if errors.As(err, &pgErr) {
    // Access PostgreSQL-specific error information
}
```

### `%w`

Used with `fmt.Errorf` to wrap an error while preserving its identity.

```go
return fmt.Errorf("database operation failed: %w", err)
```

The original error remains discoverable through `errors.Is()` and `errors.As()`.

---

# 3. PostgreSQL Storage Implementation

**File:** `internal/storage/postgres.go`

We implemented PostgreSQL storage using the pgx library.

Our storage implementation contains:

```go
type PostgresStorage struct {
    pool *pgxpool.Pool
}
```

## Why use `pgxpool.Pool`?

A database connection is an expensive resource.

Opening a fresh connection for every request is inefficient.

A connection pool maintains reusable database connections.

Instead of creating a new connection for every operation, the application borrows a connection from the pool and returns it when the operation finishes.

## Constructor

```go
func NewPostgresStorage(pool *pgxpool.Pool) *PostgresStorage {
    return &PostgresStorage{
        pool: pool,
    }
}
```

This constructor accepts an already initialized connection pool.

It does not create a new pool.

This separation is important because database initialization belongs to the application startup layer.

---

# 4. Implementing the Set Method

The responsibility of `Set()` is to store a short code and its original URL.

```go
func (p *PostgresStorage) Set(
    ctx context.Context,
    shortCode string,
    originalURL string,
) error {

    query := `
        INSERT INTO urls (short_code, original_url)
        VALUES ($1, $2);
    `

    _, err := p.pool.Exec(
        ctx,
        query,
        shortCode,
        originalURL,
    )

    if err != nil {
        var pgErr *pgconn.PgError

        if errors.As(err, &pgErr) && pgErr.Code == "23505" {
            return domain.ErrCodeAlreadyExists
        }

        return fmt.Errorf("failed to insert url: %w", err)
    }

    return nil
}
```

## Important concepts

### 4.1 Parameterized SQL

```sql
INSERT INTO urls (short_code, original_url)
VALUES ($1, $2);
```

`$1` and `$2` are PostgreSQL parameter placeholders.

The actual values are passed separately:

```go
p.pool.Exec(ctx, query, shortCode, originalURL)
```

Advantages:

- Protects against SQL injection.
- Separates SQL structure from input values.
- Avoids manually constructing SQL strings.

Never construct SQL by directly concatenating user input.

### 4.2 `Exec()`

`Exec()` executes a SQL statement when we don't need to retrieve rows.

Common operations:

- INSERT
- UPDATE
- DELETE

### 4.3 PostgreSQL SQLSTATE 23505

PostgreSQL uses standardized SQLSTATE codes to identify database errors.

`23505` means `unique_violation`.

Our `short_code` column is the primary key, so inserting an existing code produces this error.

We translate that database-specific error into:

```go
domain.ErrCodeAlreadyExists
```

This is an example of infrastructure errors being translated into application-level errors.

### 4.4 Why use `errors.As()`?

The returned PostgreSQL error is represented by a structured error type.

```go
var pgErr *pgconn.PgError

errors.As(err, &pgErr)
```

Once extracted, we can inspect:

```go
pgErr.Code
```

We should avoid checking database error messages as strings because messages can vary. SQLSTATE is a more reliable identifier.

---

# 5. Implementing the Get Method

The responsibility of `Get()` is to retrieve the original URL associated with a short code.

```go
func (p *PostgresStorage) Get(
    ctx context.Context,
    shortCode string,
) (string, error) {

    query := `
        SELECT original_url
        FROM urls
        WHERE short_code = $1;
    `

    var originalURL string

    err := p.pool.QueryRow(
        ctx,
        query,
        shortCode,
    ).Scan(&originalURL)

    if err != nil {
        if errors.Is(err, pgx.ErrNoRows) {
            return "", domain.ErrURLNotFound
        }

        return "", fmt.Errorf("failed to query url: %w", err)
    }

    return originalURL, nil
}
```

## Important concepts

### 5.1 `QueryRow()`

Used when we expect one row.

In our case, a short code is the primary key, so at most one matching row should exist.

### 5.2 `Scan()`

`Scan()` copies values from the returned database row into Go variables.

```go
var originalURL string

err := pool.QueryRow(ctx, query, shortCode).
    Scan(&originalURL)
```

We pass a pointer because Scan needs to write the retrieved value into the variable.

### 5.3 `pgx.ErrNoRows`

When a query returns no matching row, pgx returns:

```go
pgx.ErrNoRows
```

We translate it into:

```go
domain.ErrURLNotFound
```

This keeps the service independent of pgx.

---

# 6. Database Schema and Migration

**File:** `migrations/001_create_urls.sql`

Our database table:

```sql
CREATE TABLE urls (
    short_code TEXT PRIMARY KEY,
    original_url TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## Understanding the schema

| Column | Type | Purpose |
|---|---|---|
| short_code | TEXT | Unique short identifier |
| original_url | TEXT | Original destination URL |
| created_at | TIMESTAMPTZ | Record creation timestamp |

### Primary key

```sql
short_code TEXT PRIMARY KEY
```

This guarantees uniqueness of short codes.

### NOT NULL

```sql
original_url TEXT NOT NULL
```

Every URL record must have an original URL.

### TIMESTAMPTZ

Stores a timestamp with time-zone-aware semantics.

### DEFAULT NOW()

Automatically assigns the current database timestamp when a record is inserted without an explicit `created_at` value.

## Important distinction

We manually applied this migration to the test database.

Automated and versioned database migration execution has not yet been implemented.

That is a future development phase.

---

# 7. PostgreSQL Integration Testing

**File:** `internal/storage/postgres_test.go`

We tested the actual PostgreSQL storage implementation against a real PostgreSQL database.

This is different from a unit test using a mocked storage implementation.

## 7.1 Test database

We created a separate database:

```sql
CREATE DATABASE url_shortener_test;
```

We applied the migration and verified that the `urls` table existed.

We deliberately kept the test database separate from the application database.

## 7.2 Test setup function

Our tests use a helper:

```go
func setupTestDB(t *testing.T) *pgxpool.Pool
```

Its responsibilities:

1. Read `TEST_DATABASE_URL`.
2. Create a PostgreSQL connection pool.
3. Ping the database.
4. Register cleanup using `t.Cleanup()`.
5. Return the pool.

### Why `t.Cleanup()`?

```go
t.Cleanup(pool.Close)
```

This registers cleanup logic that runs when the test finishes.

It prevents database connection pools from being left open after tests.

### Why use a separate test database URL?

```text
DATABASE_URL
TEST_DATABASE_URL
```

These serve different purposes.

- `DATABASE_URL`: Application database.
- `TEST_DATABASE_URL`: Integration test database.

This separation reduces the risk of accidentally modifying application data during testing.

## 7.3 Set test cases

We tested:

- Successful insertion.
- Duplicate short-code insertion.
- Correct mapping to `domain.ErrCodeAlreadyExists`.

We used unique test codes generated with:

```go
fmt.Sprintf("test_%d", time.Now().UnixNano())
```

This reduces collisions between test executions.

We also cleaned up inserted records after testing.

## 7.4 Get test cases

We tested two scenarios:

**Existing short code**

Expected result:

- No error.
- Original URL returned correctly.

**Nonexistent short code**

Expected result:

```go
errors.Is(err, domain.ErrURLNotFound)
```

## 7.5 Database unavailable test

We also tested how storage behaves when PostgreSQL cannot be reached.

We used an intentionally unreachable endpoint:

```text
postgres://postgres:unused@127.0.0.1:1/url_shortener_test?sslmode=disable
```

We created a pool and used a timeout context.

The test verified that:

- `Set()` returns an infrastructure error.
- `Get()` returns an infrastructure error.
- These errors are not incorrectly mapped to domain-level duplicate or not-found errors.

This tests failure handling, not just successful database operations.

## Test result

The PostgreSQL integration tests passed:

```text
=== RUN   TestPostgresStorage_Set
--- PASS: TestPostgresStorage_Set

=== RUN   TestPostgresStorage_Get
=== RUN   TestPostgresStorage_Get/retrieve_an_existing_short_code
=== RUN   TestPostgresStorage_Get/retrieve_a_nonexistent_short_code
--- PASS: TestPostgresStorage_Get

=== RUN   TestPostgresStorage_DatabaseUnavailable
--- PASS: TestPostgresStorage_DatabaseUnavailable

PASS
ok github.com/Anku55/url-shortener/internal/storage
```

Full test suite also passed.

---

# 8. Environment Variables and Database Configuration

**File:** `internal/config/database.go`

We created:

```go
package config

import (
    "fmt"
    "os"
)

type DatabaseConfig struct {
    URL string
}

func LoadDatabaseConfig() (DatabaseConfig, error) {
    dbURL := os.Getenv("DATABASE_URL")

    if dbURL == "" {
        return DatabaseConfig{}, fmt.Errorf(
            "DATABASE_URL environment variable is not set",
        )
    }

    return DatabaseConfig{
        URL: dbURL,
    }, nil
}
```

## Important Go concepts

### `os.Getenv()`

Reads an environment variable.

```go
dbURL := os.Getenv("DATABASE_URL")
```

If the variable does not exist, it returns an empty string.

### Configuration struct

```go
type DatabaseConfig struct {
    URL string
}
```

Instead of passing raw configuration values throughout the application, we group related configuration into a struct.

### Why return an error?

We don't want the application to start without a required database connection string.

This is an example of fail-fast configuration validation.

## PowerShell environment setup

For PostgreSQL integration tests, we configured `TEST_DATABASE_URL` in the current PowerShell session.

The password was URL-encoded because special characters can have reserved meanings in connection strings.

The environment variable is session-scoped, so it must be configured again in a fresh terminal session.

We used a secure password prompt rather than putting the password directly into a command.

**Security note:** Never commit database passwords or connection strings containing credentials to GitHub.

---

# 9. PostgreSQL Connection Pool Initialization

**File:** `internal/storage/postgres_pool.go`

We implemented:

```go
func NewPostgresPool(
    ctx context.Context,
    databaseURL string,
) (*pgxpool.Pool, error) {

    config, err := pgxpool.ParseConfig(databaseURL)
    if err != nil {
        return nil, fmt.Errorf(
            "failed to parse database connection string: %w",
            err,
        )
    }

    pool, err := pgxpool.NewWithConfig(ctx, config)
    if err != nil {
        return nil, fmt.Errorf(
            "failed to create database connection pool: %w",
            err,
        )
    }

    if err := pool.Ping(ctx); err != nil {
        pool.Close()

        return nil, fmt.Errorf(
            "failed to ping database: %w",
            err,
        )
    }

    return pool, nil
}
```

## Understand the execution sequence

### Step 1: Parse configuration

```go
config, err := pgxpool.ParseConfig(databaseURL)
```

Parses the PostgreSQL connection string into a pool configuration.

It prepares the configuration but does not prove the database is reachable.

### Step 2: Create the pool

```go
pool, err := pgxpool.NewWithConfig(ctx, config)
```

Creates a connection pool using the parsed configuration.

### Step 3: Verify connectivity

```go
if err := pool.Ping(ctx); err != nil {
```

This verifies that the application can communicate with PostgreSQL.

An important distinction:

**Creating a pool is not the same as successfully verifying database connectivity.**

### Step 4: Close on initialization failure

```go
pool.Close()
```

If the ping fails, we close the pool before returning the error.

This avoids leaving a resource open after failed initialization.

### Step 5: Return the pool

```go
return pool, nil
```

The application receives a pool that has passed the connectivity check.

## Why pass context?

```go
NewPostgresPool(ctx, dbURL)
```

Context allows the caller to control how long initialization and connectivity verification can take.

We used a timeout context in application startup.

---

# 10. Integrating PostgreSQL into main.go

**File:** `cmd/server/main.go`

Before this change, our application used:

```go
store := storage.NewMemoryStorage()
```

This meant data was held in application memory.

After integrating PostgreSQL, we changed it to:

```go
store := storage.NewPostgresStorage(pool)
```

This is the key application startup change.

## Current main.go

```go
package main

import (
    "context"
    "log"
    "net/http"
    "time"

    "github.com/Anku55/url-shortener/internal/config"
    "github.com/Anku55/url-shortener/internal/handler"
    "github.com/Anku55/url-shortener/internal/service"
    "github.com/Anku55/url-shortener/internal/storage"
)

func main() {
    // 1. Load database configuration
    dbCfg, err := config.LoadDatabaseConfig()
    if err != nil {
        log.Fatalf(
            "failed to load database config: %v",
            err,
        )
    }

    // 2. Create a context for database initialization
    ctx, cancel := context.WithTimeout(
        context.Background(),
        5*time.Second,
    )
    defer cancel()

    // 3. Initialize PostgreSQL connection pool
    pool, err := storage.NewPostgresPool(ctx, dbCfg.URL)
    if err != nil {
        log.Fatalf(
            "failed to initialize postgres pool: %v",
            err,
        )
    }
    defer pool.Close()

    // 4. Initialize PostgreSQL storage
    store := storage.NewPostgresStorage(pool)

    // 5. Initialize service and handler
    urlService := service.NewURLService(
        store,
        service.GenerateShortCode,
    )

    urlHandler := handler.NewURLHandler(urlService)

    // 6. Register HTTP routes
    http.HandleFunc("/shorten", urlHandler.Shorten)
    http.HandleFunc("/", urlHandler.Redirect)

    // 7. Start HTTP server
    log.Println("Server running on http://localhost:8080")

    if err := http.ListenAndServe(":8080", nil); err != nil {
        log.Fatalf("HTTP server error: %v", err)
    }
}
```

## Understand the startup sequence

```text
main()
  |
  v
LoadDatabaseConfig()
  |
  v
Create initialization context
  |
  v
NewPostgresPool()
  |
  v
pool.Ping()
  |
  v
NewPostgresStorage(pool)
  |
  v
NewURLService(store)
  |
  v
NewURLHandler(urlService)
  |
  v
Register routes
  |
  v
Start HTTP server
```

## Why construct dependencies in main.go?

`main.go` acts as the application's composition root.

It knows which concrete implementations should be used.

For example:

```go
store := storage.NewPostgresStorage(pool)
```

Then it injects that implementation into the service:

```go
urlService := service.NewURLService(
    store,
    service.GenerateShortCode,
)
```

The service does not need to know that PostgreSQL exists.

It only needs an implementation of its `Storage` interface.

## Why `defer pool.Close()`?

The pool owns database connections.

When the application exits normally, the deferred call closes the pool and releases its resources.

Later, when we implement graceful shutdown, we will make sure the HTTP server finishes handling requests before the pool is closed.

## Why did we fix `err :=`?

Initially, the code used:

```go
dbCfg, err := config.LoadDatabaseConfig()
```

Later, it also used:

```go
err := http.ListenAndServe(":8080", nil)
```

This caused a Go short-variable-declaration issue because `err` was already declared in the same scope.

We corrected the final server call to:

```go
if err := http.ListenAndServe(":8080", nil); err != nil {
    log.Fatalf("HTTP server error: %v", err)
}
```

This uses a new, locally scoped `err`.

---

# 11. Verification Commands

We executed:

```powershell
go test ./...
```

This runs tests across all packages in the module.

We also executed:

```powershell
go build ./cmd/server
```

This verifies that the server application compiles successfully.

## Actual result

```text
?       github.com/Anku55/url-shortener/cmd/server       [no test files]
?       github.com/Anku55/url-shortener/internal/config  [no test files]
?       github.com/Anku55/url-shortener/internal/domain  [no test files]
ok      github.com/Anku55/url-shortener/internal/handler (cached)
ok      github.com/Anku55/url-shortener/internal/service (cached)
ok      github.com/Anku55/url-shortener/internal/storage 0.426s
```

The build command also completed without errors.

## What did we actually verify?

- All existing handler tests pass.
- All existing service tests pass.
- PostgreSQL storage integration tests pass.
- Configuration package compiles.
- Application startup compiles.
- PostgreSQL pool initialization code compiles.

**What remains unverified:** We have not yet performed an end-to-end runtime test of the complete HTTP server using the application `DATABASE_URL`.

---

# 12. Important Engineering Concepts Learned Today

| Concept | What it means |
|---|---|
| Interface-based design | Define behavior independently of implementation |
| Dependency injection | Pass dependencies into components |
| Domain errors | Represent application-level error conditions |
| Sentinel errors | Reusable package-level error values |
| Error wrapping | Preserve the original error while adding context |
| `errors.Is` | Compare error identities |
| `errors.As` | Extract errors by type |
| Parameterized SQL | Safely pass values separately from SQL |
| `pgxpool` | Manage reusable PostgreSQL connections |
| `Ping()` | Verify database connectivity |
| `context.Context` | Propagate cancellation and deadlines |
| `defer` | Schedule cleanup when a function returns |
| Integration testing | Test components against real infrastructure |
| Composition root | Central location where application dependencies are assembled |
| Fail-fast startup | Stop application initialization when required dependencies fail |

---

# 13. Practice Exercises

Do these independently to become comfortable with today's work.

## Exercise A — Domain errors

1. What is a sentinel error?
2. What is the difference between `errors.Is()` and `errors.As()`?
3. Why do we return `domain.ErrURLNotFound` instead of `pgx.ErrNoRows` from storage?
4. Why should we wrap unexpected database errors with `%w`?

## Exercise B — PostgreSQL

1. Explain SQLSTATE `23505`.
2. What happens when we insert an existing primary key?
3. What is the difference between `Exec()` and `QueryRow()`?
4. Why does `Scan()` require pointers?
5. What is the purpose of parameterized queries?
6. Why is `short_code` a primary key?

## Exercise C — Connection pooling

1. Why do we need a connection pool?
2. What is `pgxpool.ParseConfig()` responsible for?
3. Does creating a pool guarantee database connectivity?
4. Why do we call `Ping()`?
5. Why should we close the pool when ping fails?
6. What is the difference between `pool.Close()` and `pool.Ping()`?

## Exercise D — Go contexts

1. What is `context.Context`?
2. What is the difference between `context.Background()` and `context.WithTimeout()`?
3. What happens when a context deadline expires?
4. Why should database methods accept context?
5. Why should we avoid using `context.Background()` inside every database method?

## Exercise E — Application architecture

1. Why does `main.go` construct the storage implementation?
2. Why does the service depend on an interface?
3. How can we replace PostgreSQL with MemoryStorage?
4. Why should handlers not directly execute SQL?
5. What is dependency injection?
6. What is the composition root?

---

# 14. Practical Coding Challenges

Try these without looking at the existing implementation.

### Challenge 1: Implement a small PostgreSQL repository

Create a separate practice program that:

- Creates a pgxpool connection.
- Pings PostgreSQL.
- Inserts a record.
- Retrieves a record.
- Handles missing rows.
- Closes the pool.

### Challenge 2: Error translation

Write a function that accepts an error and determines whether it represents:

- Duplicate record.
- Missing record.
- Unexpected database failure.

Use `errors.Is()` and `errors.As()` appropriately.

### Challenge 3: Dependency injection

Create:

```go
type Repository interface {
    Save(string) error
}
```

Implement:

- MemoryRepository.
- A service accepting Repository.
- A constructor that injects the repository.

Verify that the same service works with both implementations.

### Challenge 4: Database initialization

Write a standalone function:

```go
func InitializeDatabase(ctx context.Context, databaseURL string) (*pgxpool.Pool, error)
```

Requirements:

- Parse the URL.
- Create the pool.
- Ping the database.
- Close the pool on failure.
- Return the pool on success.

Compare your implementation with the project's version.

---

# 15. Git Milestone

The PostgreSQL startup integration milestone is ready for a commit.

Suggested commit:

```powershell
git add cmd/server/main.go internal/config/database.go internal/storage/postgres_pool.go

git commit -m "feat: integrate PostgreSQL into application startup"

git push
```

Only commit if this milestone has not already been committed.

---

# 16. Current Project State

## Completed

- [x] Domain-level errors.
- [x] MemoryStorage implementation.
- [x] PostgreSQL storage implementation.
- [x] PostgreSQL schema.
- [x] PostgreSQL integration tests.
- [x] Duplicate-key error translation.
- [x] Missing-row error translation.
- [x] Database unavailable testing.
- [x] Database configuration loader.
- [x] PostgreSQL connection pool initialization.
- [x] Database connectivity verification.
- [x] PostgreSQL dependency injection.
- [x] Application startup integration.
- [x] Full test suite passes.
- [x] Server build passes.

## Not yet implemented

- [ ] Graceful HTTP shutdown.
- [ ] Automated database migrations.
- [ ] Complete application configuration.
- [ ] Structured logging.
- [ ] HTTP middleware.
- [ ] Health and readiness endpoints.
- [ ] Docker and deployment.
- [ ] CI/CD.

---

# 17. Tomorrow's Starting Point

**Next phase: Graceful HTTP shutdown.**

Current implementation:

```go
http.ListenAndServe(":8080", nil)
```

We will replace this with an explicitly configured HTTP server:

```go
server := &http.Server{
    Addr:    ":8080",
    Handler: nil,
}
```

Then progressively implement:

1. HTTP server configuration.
2. Server startup using `ListenAndServe()`.
3. OS signal handling using `os/signal`.
4. Shutdown context with a timeout.
5. `server.Shutdown(ctx)`.
6. Correct ordering of HTTP server and PostgreSQL pool cleanup.

The key requirement is to stop accepting new requests and allow active requests to finish before closing database connections.

---

# Final Learning Objective

Do not just memorize the code.

For every component, be able to explain:

1. What responsibility does it have?
2. Why does it exist?
3. What problem does it solve?
4. What does it depend on?
5. What happens when it fails?
6. How would you test it?

