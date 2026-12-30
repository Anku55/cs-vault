# Phase 9 --- PostgreSQL Integration Testing

**Project:** Go URL Shortener\
**Phase:** 9\
**Focus:** PostgreSQL integration tests, context handling, test
isolation, and verification

------------------------------------------------------------------------

## 1. Phase objective

The objective of Phase 9 was to verify that the URL Shortener's
PostgreSQL storage implementation works correctly against a **real
PostgreSQL database**, not just through mocked dependencies or in-memory
storage.

We focused on:

1.  Testing database operations.
2.  Verifying domain error mapping.
3.  Testing context cancellation and timeouts.
4.  Isolating test data.
5.  Making tests repeatable.
6.  Ensuring cleanup happens safely.
7.  Running full-project quality checks.

**Core principle:** Integration tests verify that multiple components
work together against a real external dependency. In this phase, that
dependency was PostgreSQL.

------------------------------------------------------------------------

## 2. What we tested

The storage layer has two implementations:

-   `MemoryStorage` --- stores URL mappings in memory.
-   `PostgresStorage` --- stores URL mappings in PostgreSQL.

Phase 9 concentrated on verifying the PostgreSQL implementation.

### PostgreSQL storage architecture

The storage implementation receives a connection pool through dependency
injection:

``` go
type PostgresStorage struct {
    pool *pgxpool.Pool
}

func NewPostgresStorage(pool *pgxpool.Pool) *PostgresStorage {
    return &PostgresStorage{
        pool: pool,
    }
}
```

**Why dependency injection?**

`PostgresStorage` does not create or manage its own database connection
pool.

Instead:

-   The application initializes the pool.
-   The storage layer receives the pool.
-   The application manages the pool lifecycle.
-   Tests can inject a test database pool.

This separation makes the storage implementation easier to test and
maintain.

------------------------------------------------------------------------

## 3. Database configuration for integration tests

### 3.1 Why a dedicated test database?

Initially, the migration-test database was used for integration testing.
We separated the responsibilities:

  -----------------------------------------------------------------------
  Database                            Responsibility
  ----------------------------------- -----------------------------------
  `url_shortener_migration_test`      Testing database migrations

  `url_shortener_integration_test`    Testing PostgreSQL storage
                                      integration
  -----------------------------------------------------------------------

This separation prevents integration tests from interfering with
migration experiments.

### 3.2 Configure the test database

We used a PowerShell environment variable:

``` powershell
$encodedPassword = [uri]::EscapeDataString("YOUR_REAL_PASSWORD")

$env:TEST_DATABASE_URL = "postgres://postgres:$encodedPassword@localhost:5432/url_shortener_integration_test?sslmode=disable"
```

We also configured the migration URL:

``` powershell
$env:MIGRATION_DATABASE_URL = $env:TEST_DATABASE_URL
```

**Why environment variables?**

Database credentials should not be hardcoded into source code.
Environment variables allow different database connections for
development, testing, and production.

The password was URL-encoded because special characters can break a
PostgreSQL connection URL.

> These environment variables were configured in the current PowerShell
> session. A new terminal may require configuring them again.

------------------------------------------------------------------------

## 4. Test database setup and teardown

We used a helper function:

``` go
func setupTestDB(t *testing.T) *pgxpool.Pool
```

Its responsibilities:

1.  Read `TEST_DATABASE_URL`.
2.  Fail the test if the variable is missing.
3.  Create a database connection pool.
4.  Verify connectivity using `pool.Ping`.
5.  Register cleanup using `t.Cleanup`.

Conceptually:

``` go
pool, err := pgxpool.New(ctx, databaseURL)
if err != nil {
    t.Fatal(err)
}

if err := pool.Ping(ctx); err != nil {
    pool.Close()
    t.Fatal(err)
}

t.Cleanup(pool.Close)
```

The actual implementation also used a bounded context.

### Why `t.Cleanup()`?

Go's testing package provides `t.Cleanup()` to register functions that
execute after the test finishes.

This is useful for releasing resources:

-   Database connections.
-   Temporary files.
-   Test servers.
-   Other external resources.

We used it to close the PostgreSQL connection pool.

**Important distinction:** Closing the pool releases connections. It
does not automatically delete records inserted by a test.

------------------------------------------------------------------------

## 5. PostgreSQL integration tests

### 5.1 Testing successful insertion

The `Set` method inserts a short code and its original URL.

``` sql
INSERT INTO urls (short_code, original_url)
VALUES ($1, $2);
```

The test verifies that a new URL mapping can be inserted successfully.

**Parameterized queries**

We used `$1` and `$2` instead of concatenating user input into SQL.

Benefits:

-   Prevents SQL injection through parameter values.
-   Separates SQL structure from data.
-   Makes database queries safer.

### 5.2 Testing duplicate short codes

A short code is the primary key of the `urls` table. Therefore,
duplicate short codes must not be inserted.

We tested this scenario:

1.  Insert `github` with `https://github.com`.
2.  Attempt to insert `github` with `https://google.com`.
3.  Verify that the second insertion returns
    `domain.ErrCodeAlreadyExists`.
4.  Retrieve the original record.
5.  Verify that the stored URL is still `https://github.com`.

This verifies not only duplicate detection, but also that the failed
insertion did not overwrite existing data.

### 5.3 PostgreSQL unique constraint handling

Our implementation checks PostgreSQL's error code:

``` go
if pgErr.Code == "23505" {
    return domain.ErrCodeAlreadyExists
}
```

`23505` represents a unique-constraint violation.

**Why map database errors to domain errors?**

The service layer should not need to understand PostgreSQL-specific
error codes. Storage translates them into application-level errors.

The flow is:

``` text
PostgreSQL
    |
    | SQLSTATE 23505
    v
PostgresStorage
    |
    | Translate database error
    v
domain.ErrCodeAlreadyExists
```

**Design consideration:** If the database later contains multiple unique
constraints, mapping every `23505` to `ErrCodeAlreadyExists` may become
too broad. We should identify which constraint failed.

------------------------------------------------------------------------

## 6. Testing retrieval

We tested two scenarios for `Get`.

### Existing short code

Expected behavior:

-   Retrieve the URL mapping.
-   Return the original URL.
-   Return no error.

### Missing short code

Expected behavior:

-   PostgreSQL returns `pgx.ErrNoRows`.
-   Storage maps it to `domain.ErrURLNotFound`.

Implementation concept:

``` go
if errors.Is(err, pgx.ErrNoRows) {
    return "", domain.ErrURLNotFound
}
```

**Why map `pgx.ErrNoRows`?**

The service and handler should work with domain-level errors rather than
depending on pgx internals.

------------------------------------------------------------------------

## 7. Testing database unavailability

We implemented:

``` go
TestPostgresStorage_DatabaseUnavailable
```

The test uses an intentionally unavailable connection address:

``` text
127.0.0.1:1
```

The purpose is to verify that database connectivity failures are not
incorrectly mapped to:

-   `domain.ErrCodeAlreadyExists`
-   `domain.ErrURLNotFound`

These are different failure categories.

  Error category         Meaning
  ---------------------- -------------------------------------
  Duplicate code         A short code already exists
  URL not found          Requested short code does not exist
  Database unavailable   PostgreSQL cannot be reached

**Learning:** Error classification matters. A database outage must not
be reported as a normal business-level error.

------------------------------------------------------------------------

## 8. Context cancellation and timeout

Go's `context.Context` provides cancellation and deadline propagation.
It allows database operations to stop when the caller no longer needs
the result or when an operation exceeds its time budget.

### 8.1 Context cancellation

We implemented:

``` go
TestPostgresStorage_ContextCancelled
```

The test follows this sequence:

``` go
ctx, cancel := context.WithCancel(context.Background())
cancel()
```

Then it calls `Set` and `Get` using the cancelled context.

Expected error:

``` go
context.Canceled
```

We verify errors using:

``` go
errors.Is(err, context.Canceled)
```

**Why `errors.Is()` instead of direct equality?**

Errors can be wrapped. `errors.Is()` checks whether an error matches a
target through its wrapping chain.

### 8.2 Context timeout

We implemented:

``` go
TestPostgresStorage_ContextTimeout
```

The test uses:

``` go
ctx, cancel := context.WithTimeout(context.Background(), 0)
defer cancel()
```

A zero-duration timeout means the deadline has already expired.

Expected error:

``` go
context.DeadlineExceeded
```

We verified this for both `Set` and `Get`.

### Cancellation versus timeout

  Context mechanism                               Error
  ----------------------------------------------- ----------------------------
  `context.WithCancel()` followed by `cancel()`   `context.Canceled`
  Context deadline expires                        `context.DeadlineExceeded`

**Important:** These tests verify how storage methods behave when given
already-cancelled or expired contexts. They do not simulate a slow
PostgreSQL query being cancelled halfway through execution.

------------------------------------------------------------------------

## 9. Test isolation and cleanup

This was one of the main engineering improvements in the phase.

### 9.1 The problem

Tests insert real records into PostgreSQL.

If test records remain in the database:

-   Test runs can collide with previous records.
-   Tests may depend on execution order.
-   Database state becomes difficult to understand.
-   A test can pass once and fail later.

We needed deterministic cleanup.

### 9.2 Cleanup helper

We implemented:

``` go
func cleanupURL(
    t *testing.T,
    pool *pgxpool.Pool,
    shortCode string,
) {
    t.Helper()

    t.Cleanup(func() {
        ctx, cancel := context.WithTimeout(
            context.Background(),
            5*time.Second,
        )
        defer cancel()

        _, err := pool.Exec(
            ctx,
            "DELETE FROM urls WHERE short_code = $1",
            shortCode,
        )

        if err != nil {
            t.Errorf(
                "failed to clean up test record %s: %v",
                shortCode,
                err,
            )
        }
    })
}
```

### Why use `t.Helper()`?

It tells Go that this function is a test helper. If a failure occurs
inside it, Go reports the calling test's location more clearly.

### Why use a separate cleanup context?

We used:

``` go
context.WithTimeout(context.Background(), 5*time.Second)
```

This gives cleanup its own bounded execution time.

We deliberately did not reuse the original test context because that
context might already be cancelled or expired.

If we reused an expired context, cleanup could fail immediately.

### Why use `t.Cleanup()`?

It ensures cleanup is registered immediately and runs after the test
completes, including when the test exits early through `t.Fatal()`.

### Which tests need cleanup?

  Test                   Cleanup required?   Reason
  ---------------------- ------------------- -----------------------------
  Set                    Yes                 Inserts a record
  Get existing record    Yes                 Inserts a record
  Get missing record     No                  Does not insert anything
  Database unavailable   No                  No successful insertion
  Context cancelled      No                  Operation should not insert
  Context timeout        No                  Operation should not insert

We removed unnecessary cleanup from cancellation and timeout tests.

------------------------------------------------------------------------

## 10. Repeatability testing

We ran:

``` powershell
go test -count=10 ./internal/storage
```

**Result: Passed.**

The test suite successfully ran ten times.

### Why is this important?

A test suite should not depend on leftover database records from
previous runs.

Repeated execution helps identify:

-   Duplicate-key failures.
-   Missing cleanup.
-   Shared-state dependencies.
-   Unstable tests.
-   Test-order assumptions.

Passing repeated runs gives greater confidence in test isolation. It
does not mathematically prove that tests are free of all nondeterminism,
but it is a useful validation step.

------------------------------------------------------------------------

## 11. Final project verification

After completing the integration tests, we ran the following checks.

### 11.1 All project tests

``` powershell
go test ./...
```

**Result: Passed.**

Verified packages included:

-   `internal/handler`
-   `internal/logger`
-   `internal/middleware`
-   `internal/service`
-   `internal/storage`

Packages without tests were reported normally.

### 11.2 Static analysis

``` powershell
go vet ./...
```

**Result: Passed.** No output was produced.

`go vet` checks for suspicious constructs and common programming
mistakes that may not be detected by the compiler.

### 11.3 Formatting

``` powershell
gofmt -l .
```

**Result: Passed.** No files were listed, meaning all Go files were
formatted.

### 11.4 Race detector

**Status: Deferred.**

The race detector was intentionally deferred because of an existing
environment configuration issue.

We did not treat it as a successful check, and we did not treat it as a
code failure.

Do not claim race-detector validation until it has actually run
successfully.

------------------------------------------------------------------------

## 12. Files changed in Phase 9

The final Git status showed one modified file:

``` text
internal/storage/postgres_test.go
```

No production implementation changes were needed during this phase.

The important changes were:

1.  Improved duplicate insertion test.
2.  Verified existing data remains unchanged after a duplicate
    insertion.
3.  Added context cancellation test.
4.  Added context timeout test.
5.  Added bounded cleanup helper.
6.  Removed unnecessary cleanup from tests that do not insert records.

------------------------------------------------------------------------

## 13. Important concepts to master

These are the concepts to understand rather than merely memorize.

  -----------------------------------------------------------------------
  Concept                             What you should understand
  ----------------------------------- -----------------------------------
  Integration testing                 Testing real components working
                                      together

  Test database isolation             Keeping test data separate from
                                      development data

  `pgxpool`                           Managing PostgreSQL connections
                                      efficiently

  Dependency injection                Supplying dependencies from outside
                                      a component

  Parameterized SQL                   Separating query structure from
                                      input values

  SQLSTATE `23505`                    PostgreSQL unique-constraint
                                      violation

  `pgx.ErrNoRows`                     No matching database record

  Domain errors                       Application-level error abstraction

  `context.Context`                   Cancellation and deadline
                                      propagation

  `errors.Is()`                       Checking wrapped errors

  `t.Cleanup()`                       Registering test teardown

  `t.Helper()`                        Identifying test helper functions

  Test repeatability                  Ensuring tests work across repeated
                                      executions

  `go vet`                            Static checks for suspicious Go
                                      code
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 14. Practice tasks --- do not skip these

These exercises are intended to close the gap between following an
implementation and understanding it.

### Task A --- Explain the architecture

Without looking at the code, answer:

1.  Why does `PostgresStorage` receive a pool instead of creating one?
2.  Who owns the lifecycle of the pool?
3.  Why does the storage layer translate PostgreSQL errors?
4.  Why should service code not depend on `pgx.ErrNoRows`?

### Task B --- Write tests independently

Try writing these tests from scratch:

-   Insert two different short codes successfully.
-   Retrieve a short code that does not exist.
-   Attempt duplicate insertion and verify the first URL remains
    unchanged.
-   Call `Get` using an already-cancelled context.
-   Verify cleanup removes a previously inserted test record.

### Task C --- Understand the cleanup helper

Explain:

1.  Why is `t.Cleanup()` used?
2.  Why is `context.Background()` used?
3.  Why is a five-second timeout used?
4.  Why do we not clean up a record that was never successfully
    inserted?

### Task D --- Think about production behavior

Consider these situations:

-   PostgreSQL becomes unavailable while the server is running.
-   A client disconnects while a database query is executing.
-   Two clients attempt to create the same short code concurrently.
-   A database query takes longer than the caller's deadline.

For each situation, identify which component is responsible for handling
it and what error or behavior should result.

------------------------------------------------------------------------

## 15. Commands to remember

``` powershell
# Run storage tests
go test ./internal/storage -v

# Run storage tests ten times
go test -count=10 ./internal/storage

# Run all project tests
go test ./...

# Static analysis
go vet ./...

# Check formatting
gofmt -l .

# Inspect changes
git status --short

# Inspect a file's diff without opening the pager
git --no-pager diff -- internal/storage/postgres_test.go

# Check staged changes
git diff --cached --check
```

------------------------------------------------------------------------

## 16. Phase 9 completion checklist

-   [x] Reviewed PostgreSQL storage implementation.
-   [x] Configured dedicated integration-test database.
-   [x] Verified successful PostgreSQL insertion.
-   [x] Verified retrieval of existing and missing records.
-   [x] Verified duplicate-code error mapping.
-   [x] Verified original data remains unchanged after duplicate
    insertion.
-   [x] Tested database unavailability.
-   [x] Tested context cancellation.
-   [x] Tested context timeout.
-   [x] Implemented bounded test cleanup.
-   [x] Verified repeatability with `go test -count=10`.
-   [x] Ran `go test ./...`.
-   [x] Ran `go vet ./...`.
-   [x] Verified `gofmt` formatting.
-   [ ] Reviewed final Git diff and committed/pushed Phase 9 changes.
-   [ ] Race detector --- intentionally deferred due to environment
    configuration.

**Git milestone:** The last confirmed Git status showed
`internal/storage/postgres_test.go` modified and not yet committed. The
commit and push were the next instructed steps, but their completion has
not been confirmed.

------------------------------------------------------------------------

## 17. Next phase --- Health Checks and Readiness

The next phase introduces operational health endpoints.

  Task   Focus
  ------ -------------------------------------------------------
  10.1   Understand liveness versus readiness
  10.2   Implement `GET /health`
  10.3   Implement `GET /ready`
  10.4   Add database connectivity checks with bounded context
  10.5   Define HTTP response codes and response format
  10.6   Test healthy and unavailable database states
  10.7   Full verification and commit

### Key distinction

-   **Liveness:** Is the application process alive?
-   **Readiness:** Can the application currently serve requests?

These endpoints are important when deploying backend services behind
load balancers or container orchestration systems.

------------------------------------------------------------------------

## 18. Phase 9 takeaway

You moved beyond testing a storage interface in isolation. You tested
real PostgreSQL behavior, error translation, context propagation,
cleanup, and repeatability.

These are foundational skills for building reliable backend services.
