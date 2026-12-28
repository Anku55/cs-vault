# Go Backend Engineering — URL Shortener Learning Notes

**Project:** URL Shortener  
**Language:** Go  
**Module:** `github.com/Anku55/url-shortener`  
**Primary objective:** Learn practical backend engineering through incremental implementation.

---

# 1. What We Are Building

The URL Shortener accepts a long URL, generates a unique short code, stores the mapping, and redirects users when they visit the short URL.

Example:

```text
Original URL:
https://example.com/articles/backend-engineering

Short URL:
http://localhost:8080/aB92xK

Request:
GET /aB92xK

Response:
HTTP 302 → https://example.com/articles/backend-engineering
```

This project is useful because it introduces several real backend engineering concerns:

- HTTP request handling
- API design
- Layered architecture
- Input validation
- Random identifier generation
- Storage abstraction
- Concurrency and synchronization
- Database integration
- Error handling
- Testing
- Server lifecycle
- Configuration and secrets

The objective is not merely to make the application work. It is to understand why each component exists and how to make it reliable.

# 2. Project Architecture

## 2.1 Layered architecture

We separated the application into three primary layers.

```text
                 HTTP Request
                      |
                      v
               Handler Layer
                      |
                      v
               Service Layer
                      |
                      v
               Storage Interface
                      |
              +-------+-------+
              |               |
              v               v
         MemoryStorage   PostgresStorage
```

### Handler layer

Responsibilities:

- Receive HTTP requests.
- Decode JSON.
- Call service methods.
- Convert application results into HTTP responses.
- Set status codes and response headers.

It should not contain database queries or business logic.

### Service layer

Responsibilities:

- Validate URLs.
- Generate short codes.
- Coordinate storage operations.
- Handle collision retries.
- Apply business rules.

It should not know whether data is stored in memory or PostgreSQL.

### Storage layer

Responsibilities:

- Store URL mappings.
- Retrieve URL mappings.
- Handle persistence-specific errors.
- Implement the storage contract.

Possible implementations:

- `MemoryStorage`
- `PostgresStorage`

The service should depend on an abstraction rather than a concrete database implementation.

## 2.2 Dependency direction

The important architectural principle:

**High-level business logic should not depend unnecessarily on low-level storage implementation details.**

For example:

```text
URLService
    |
    v
Storage interface
    |
    +---- MemoryStorage
    |
    +---- PostgresStorage
```

Both storage implementations satisfy the same interface.

This is useful because we can change the storage implementation without rewriting URL business logic.

## 2.3 Current project structure

```text
url-shortener/
│
├── cmd/
│   └── server/
│       └── main.go
│
├── internal/
│   ├── handler/
│   │   ├── url.go
│   │   └── url_test.go
│   │
│   ├── service/
│   │   ├── url.go
│   │   └── url_test.go
│   │
│   └── storage/
│       ├── memory.go
│       └── memory_test.go
│
├── go.mod
├── README.md
└── DEVELOPMENT.md
```

We also discussed introducing:

```text
internal/
└── domain/
    └── errors.go
```

This domain package would hold shared application-level errors.

---

# 3. Go Concepts We Used

## 3.1 Packages and modules

A Go module defines the project's module path and dependencies.

We used:

```powershell
go mod init github.com/Anku55/url-shortener
```

Important commands:

```powershell
go mod tidy
go list ./...
go test ./...
```

Understand the difference:

| Command | Purpose |
|---|---|
| `go mod init` | Creates a new module |
| `go mod tidy` | Adds/removes dependencies as needed |
| `go build ./...` | Builds packages |
| `go test ./...` | Tests all packages |
| `go run ./cmd/server` | Runs the server |

Practice:

1. Explain what `go.mod` does.
2. Explain why internal packages are used.
3. Explain why the application entry point is inside `cmd/server`.
4. Explain how Go resolves an internal package import.

## 3.2 Structs

We used structs to represent application components and HTTP payloads.

Example:

```go
type ShortenRequest struct {
    URL string `json:"url"`
}

type ShortenResponse struct {
    ShortURL string `json:"short_url"`
}
```

Important concepts:

- Struct fields
- Exported versus unexported fields
- Struct tags
- JSON serialization
- Struct initialization

Practice:

Create a struct representing a job:

```go
type Job struct {
    ID      int
    Payload string
    Status  string
}
```

Then serialize it into JSON using `encoding/json`.

## 3.3 Interfaces

The storage interface is a central architectural concept.

Initially, we used:

```go
type Storage interface {
    Set(shortCode string, originalURL string)
    Get(shortCode string) (string, bool)
    Exists(shortCode string) bool
}
```

We then discussed changing it to an error-aware contract:

```go
type Storage interface {
    Set(shortCode string, originalURL string) error
    Get(shortCode string) (string, error)
}
```

Why?

A map operation normally does not fail because of a database connection. A PostgreSQL operation can fail because of:

- Connection errors
- Query errors
- Constraint violations
- Database unavailability
- Context cancellation

Therefore, a storage interface should expose failures.

We also discussed removing `Exists()` because checking whether a code exists and then inserting it creates a race condition.

Practice:

Implement an interface:

```go
type Repository interface {
    Save(id string, value string) error
    Find(id string) (string, error)
}
```

Then implement it using a Go map.

Understand:

- Implicit interface implementation
- Method sets
- Interface values
- Dependency inversion
- Compile-time interface satisfaction

## 3.4 Error handling

Go generally uses explicit error returns.

Example:

```go
value, err := operation()

if err != nil {
    return err
}
```

We used this pattern throughout URL validation, code generation, and service operations.

Important concepts:

- Error propagation
- Error wrapping
- Sentinel errors
- `errors.Is`
- `errors.As`

### Domain errors

We discussed creating:

```go
package domain

import "errors"

var (
    ErrCodeAlreadyExists = errors.New("short code already exists")
    ErrURLNotFound       = errors.New("short code not found")
)
```

Why a domain package?

MemoryStorage and PostgresStorage may encounter different technical errors, but the application should expose consistent logical errors.

For example:

```text
PostgreSQL unique violation
             |
             v
ErrCodeAlreadyExists
             |
             v
URLService
             |
             v
HTTP 409 Conflict
```

Similarly:

```text
pgx.ErrNoRows
      |
      v
ErrURLNotFound
      |
      v
HTTP 404 Not Found
```

The handler should not need to understand PostgreSQL error codes.

**Important:** We discussed this design, but do not assume all of these translations have already been implemented.

Practice:

1. Create a sentinel error.
2. Wrap it using `fmt.Errorf("operation failed: %w", err)`.
3. Check it using `errors.Is`.
4. Use `errors.As` to inspect a typed error.
5. Explain why comparing error strings is unreliable.

---

# 4. URL Shortener Implementation

## 4.1 URL validation

We used Go's `net/url` package.

The validation logic checks:

- Whether parsing succeeds.
- Whether the scheme is HTTP or HTTPS.
- Whether the host is present.

Concept:

```go
parsedURL, err := url.Parse(originalURL)

if err != nil {
    return err
}

if parsedURL.Scheme != "http" &&
    parsedURL.Scheme != "https" {
    return fmt.Errorf("invalid scheme")
}

if parsedURL.Host == "" {
    return fmt.Errorf("url host cannot be empty")
}
```

Why validate URLs?

Without validation, users could submit malformed or unsupported values.

Practice these inputs:

```text
https://google.com
http://example.com/path
ftp://example.com
example.com
https://
not-a-url
```

For each, predict whether the validator should accept or reject it.

Further study:

- `net/url`
- URL schemes
- Hostnames
- Paths
- Query parameters
- URL parsing versus URL validation

## 4.2 Random short-code generation

We used:

```go
crypto/rand
math/big
```

The character set:

```go
const charset =
    "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
```

The generator selects a random index for each character.

Conceptually:

```go
n, err := rand.Int(
    rand.Reader,
    big.NewInt(int64(len(charset))),
)
```

Then:

```go
result[i] = charset[n.Int64()]
```

Why `crypto/rand` instead of `math/rand`?

- `crypto/rand` generates cryptographically secure random values.
- `math/rand` is intended for non-security-sensitive pseudorandom use.

For a short-code generator, unpredictable identifiers are preferable.

### Collision probability

A generated code can theoretically already exist.

If the character set contains 62 characters and the code length is 6:

\[
N = 62^6
\]

\[
N = 56,800,235,584
\]

There are approximately 56.8 billion possible codes.

However, a large code space does not eliminate collisions.

We used a retry limit:

```go
const maxRetries = 5
```

Practice:

1. Calculate the code space for lengths 5, 6, 7, and 8.
2. Explain the birthday paradox.
3. Explain why collisions become more likely as the number of stored codes increases.
4. Explain why random generation does not guarantee uniqueness.

## 4.3 Dependency injection for code generation

We made the generator injectable:

```go
type URLService struct {
    storage      Storage
    generateCode func(int) (string, error)
}
```

Constructor:

```go
func NewURLService(
    storage Storage,
    generateCode func(int) (string, error),
) *URLService {
    return &URLService{
        storage:      storage,
        generateCode: generateCode,
    }
}
```

Why?

If the service directly calls a random generator, testing collisions becomes difficult.

With dependency injection, tests can provide a predictable generator.

Example:

```text
First call  → abc123
Second call → abc123
Third call  → xyZ789
```

This makes collision behavior reproducible.

Practice:

Write a fake generator that:

- Always returns the same code.
- Returns different codes on successive calls.
- Returns an error.
- Returns a collision five times.

---

# 5. In-Memory Storage and Concurrency

This was one of our most important implementation and debugging areas.

## 5.1 Why synchronization was necessary

Our MemoryStorage uses a Go map:

```go
type MemoryStorage struct {
    mu   sync.RWMutex
    urls map[string]string
}
```

A normal Go map is not safe for concurrent reads and writes without synchronization.

If multiple goroutines access a map concurrently and at least one writes, synchronization is required.

## 5.2 RWMutex

We used:

```go
sync.RWMutex
```

It supports:

- Multiple simultaneous readers.
- Exclusive writers.

Write operation:

```go
m.mu.Lock()
defer m.mu.Unlock()

m.urls[shortCode] = originalURL
```

Read operation:

```go
m.mu.RLock()
defer m.mu.RUnlock()

value, exists := m.urls[shortCode]
```

### Lock types

| Method | Meaning |
|---|---|
| `Lock()` | Acquire exclusive lock |
| `Unlock()` | Release exclusive lock |
| `RLock()` | Acquire read lock |
| `RUnlock()` | Release read lock |

Why use `RWMutex`?

URL Shortener workloads may have many redirect requests and fewer URL creation requests. Read-heavy access can benefit from allowing multiple readers simultaneously.

However, `RWMutex` is not automatically faster than `Mutex`. Benchmarking determines which is appropriate.

## 5.3 Defer and lock safety

We used:

```go
m.mu.Lock()
defer m.mu.Unlock()
```

`defer` schedules the unlock when the function returns.

This prevents forgetting to release a lock on an early return.

Practice:

Implement a thread-safe counter using:

1. `sync.Mutex`
2. `sync.RWMutex`
3. An atomic integer

Compare their behavior.

## 5.4 Concurrent tests

We wrote tests involving multiple goroutines.

Concepts used:

- `go` keyword
- Goroutines
- `sync.WaitGroup`
- Mutexes
- Concurrent reads and writes

Example:

```go
var wg sync.WaitGroup

for i := 0; i < 50; i++ {
    wg.Add(1)

    go func(i int) {
        defer wg.Done()

        // Perform storage operation.
    }(i)
}

wg.Wait()
```

Important detail:

`WaitGroup.Add()` should be called before launching the goroutine in this pattern.

`Done()` decrements the counter.

`Wait()` blocks until the counter reaches zero.

Practice:

1. Launch 100 goroutines that write to a shared map.
2. Protect the map with `sync.RWMutex`.
3. Launch concurrent readers and writers.
4. Run the race detector.
5. Explain what happens if you remove the mutex.

---

# 6. Debugging: Go Race Detector and Windows Toolchain

We encountered a Windows-specific toolchain issue while trying to run the race detector.

## 6.1 The problem

The initial GCC installation was an old MinGW version:

```text
GCC 6.3.0
```

It could not properly support the 64-bit cgo requirements needed by the race detector.

This was not necessarily a bug in the Go code.

It was a compiler/toolchain compatibility issue.

## 6.2 The solution

We installed MSYS2 and used its UCRT64 GCC toolchain.

The relevant compiler directory was:

```text
C:\msys64\ucrt64\bin
```

We added it to the current PowerShell session's PATH:

```powershell
$env:Path = "C:\msys64\ucrt64\bin;$env:Path"
```

Then checked:

```powershell
gcc --version
where.exe gcc
```

And ran:

```powershell
go test -race ./...
```

The race-enabled tests passed.

## 6.3 What the race detector does

Run:

```powershell
go test -race ./...
```

It detects data races in the code paths exercised by the tests.

A data race occurs when multiple goroutines access the same memory concurrently, at least one access is a write, and the accesses are not properly synchronized.

Important distinction:

- A test passing normally does not prove thread safety.
- A race detector passing does not prove every possible execution is race-free.
- The detector can only inspect execution paths that actually run.

Practice:

Create a deliberately unsafe shared counter:

```go
counter := 0
```

Increment it from multiple goroutines without a mutex.

Run the race detector, inspect its report, then fix the code.

---

# 7. Testing Strategy

We created tests at multiple layers.

## 7.1 Storage tests

Examples:

```text
TestMemoryStorage_SetAndGet
TestMemoryStorageConcurrentSet
TestMemoryStorageConcurrentReadWrite
```

These test:

- Correct insertion.
- Correct retrieval.
- Concurrent access.
- Synchronization.

## 7.2 Service tests

Examples:

```text
TestShortenURL
TestGetOriginalURL
TestGetOriginalURLNotFound
TestShortenURLInvalidURL
TestShortenURLCollision
TestShortenURLMaxRetries
TestShortenURLGeneratorFailure
```

These test business logic independently of HTTP.

The fake generator makes the tests deterministic.

## 7.3 Handler tests

Examples:

```text
TestRedirect
TestRedirectNotFound
TestRedirectMethodNotAllowed
TestShortenInvalidURL
```

We used Go's `net/http/httptest` package.

Useful components:

```go
httptest.NewRequest(...)
httptest.NewRecorder()
```

This allows HTTP handlers to be tested without starting a real server.

Practice:

Add tests for:

- Invalid JSON.
- Missing URL field.
- Unsupported HTTP method.
- Successful URL creation.
- Internal storage failure.
- Unexpected request body fields.
- Multiple JSON objects in one request body.

## 7.4 Commands to remember

```powershell
go test ./...
go test -v ./...
go test -race ./...
go test ./internal/service -run TestShortenURL
go test -cover ./...
go test -count=1 ./...
```

Understand:

- `-v`: verbose test output.
- `-race`: race detection.
- `-cover`: coverage.
- `-count=1`: disables test-result caching for that run.
- `-run`: selects matching tests.

---

# 8. HTTP Backend Concepts

We used Go's standard `net/http` package.

## 8.1 HTTP methods

Our API currently supports:

| Endpoint | Method | Purpose |
|---|---|---|
| `/shorten` | POST | Create short URL |
| `/{shortCode}` | GET | Redirect to original URL |

Why POST?

Creating a new URL mapping changes server-side state.

Why GET for redirects?

The user is retrieving the resource represented by the short URL and expects redirection.

## 8.2 HTTP status codes

We used:

| Status | Meaning |
|---|---|
| 201 Created | Short URL created |
| 302 Found | Temporary redirect |
| 400 Bad Request | Invalid request |
| 404 Not Found | Short code does not exist |
| 405 Method Not Allowed | Unsupported method |

We also discussed future use of:

| Status | Potential use |
|---|---|
| 409 Conflict | Short-code collision |
| 500 Internal Server Error | Unexpected server failure |
| 503 Service Unavailable | Temporary dependency failure |

## 8.3 JSON encoding and decoding

We used:

```go
json.NewDecoder(r.Body).Decode(&req)
```

For responses:

```go
json.NewEncoder(w).Encode(response)
```

We set:

```go
w.Header().Set("Content-Type", "application/json")
```

Further topics to practice:

- JSON tags
- Decoder behavior
- Unknown fields
- Request body limits
- Trailing JSON values
- Response encoding errors

## 8.4 Redirects

We used:

```go
http.Redirect(
    w,
    r,
    originalURL,
    http.StatusFound,
)
```

Understand the distinction between:

- 301 Moved Permanently
- 302 Found
- 303 See Other
- 307 Temporary Redirect
- 308 Permanent Redirect

For a URL Shortener, the choice affects caching and whether clients preserve the original HTTP method.

---

# 9. PostgreSQL Learning — Separate Demo Project

Important: The PostgreSQL work below was practiced separately. It has not yet been connected to the URL Shortener.

## 9.1 Environment setup

We installed PostgreSQL 18.6 and used `psql`.

We created:

```sql
CREATE DATABASE demo_db;
```

We also created a Go demo using:

```text
github.com/jackc/pgx/v5
```

This helped us understand how Go applications communicate with PostgreSQL.

## 9.2 DATABASE_URL

We encountered an environment configuration issue.

The Go application needed a valid database connection string.

Conceptual format:

```text
postgres://username:password@localhost:5432/demo_db
```

We learned that:

- Environment variables must actually be set.
- A variable being referenced in Go does not mean it exists.
- Incorrect connection strings prevent connections.
- PostgreSQL tools must also be accessible through PATH when using PowerShell.

We eventually configured the connection successfully.

Practice:

1. Print whether `DATABASE_URL` is present without printing its password.
2. Parse the connection string.
3. Ping the database.
4. Handle missing configuration cleanly.

## 9.3 pgx and pgxpool

We used:

```go
github.com/jackc/pgx/v5
github.com/jackc/pgx/v5/pgxpool
```

`pgx` is a PostgreSQL driver and toolkit for Go.

`pgxpool` provides connection pooling.

Why connection pooling?

Opening a new database connection for every query is expensive.

A pool maintains reusable connections and manages concurrent acquisition.

Concept:

```text
Application
    |
    v
Connection Pool
    |
    +---- Connection 1
    |
    +---- Connection 2
    |
    +---- Connection 3
    |
    v
PostgreSQL
```

## 9.4 Pool configuration

We practiced:

```go
config, err := pgxpool.ParseConfig(databaseURL)
```

And configured:

```go
config.MaxConns = 3
config.MinConns = 1
```

We also explored:

- `MaxConnLifetime`
- `MaxConnIdleTime`

These control how long connections remain alive and how long idle connections are retained.

Important distinction:

| Setting | Purpose |
|---|---|
| MaxConns | Maximum connections in the pool |
| MinConns | Minimum connections maintained |
| MaxConnLifetime | Maximum connection lifetime |
| MaxConnIdleTime | Maximum time a connection can remain idle |

Practice:

Create a pool with a maximum of three connections. Run ten concurrent goroutines and observe how acquisition behaves.

## 9.5 Acquire and Release

We practiced acquiring connections:

```go
conn, err := pool.Acquire(ctx)
if err != nil {
    return err
}
defer conn.Release()
```

Critical rule:

**Every acquired connection must be released.**

If connections are not released, the pool can become exhausted.

This was one of the issues identified during our separate pool exercise.

## 9.6 Pool statistics

We explored:

```go
pool.Stat()
```

Useful metrics include:

- Total connections
- Acquired connections
- Idle connections
- Constructing connections
- Empty acquire count
- Canceled acquire count

These metrics help understand pool behavior under concurrency.

Practice:

1. Acquire several connections.
2. Print pool statistics.
3. Release connections.
4. Print statistics again.
5. Explain the difference.

## 9.7 Context and timeouts

We used:

```go
ctx, cancel := context.WithTimeout(
    context.Background(),
    5*time.Second,
)
defer cancel()
```

Why?

Database operations should not wait indefinitely.

A context can communicate:

- Cancellation
- Deadlines
- Request-scoped lifetime

Practice:

1. Create a context with a short timeout.
2. Use it for `pool.Ping(ctx)`.
3. Handle cancellation.
4. Explain why `defer cancel()` is important.

---

# 10. PostgreSQL Concepts Still to Master

Before integrating PostgreSQL into the URL Shortener, become comfortable with these concepts.

## 10.1 SQL operations

```sql
INSERT INTO urls (short_code, original_url)
VALUES ($1, $2);
```

```sql
SELECT original_url
FROM urls
WHERE short_code = $1;
```

Understand:

- INSERT
- SELECT
- UPDATE
- DELETE
- WHERE
- PRIMARY KEY
- UNIQUE
- NOT NULL
- DEFAULT
- INDEX

## 10.2 Parameterized queries

Use placeholders:

```sql
WHERE short_code = $1
```

Do not construct SQL queries by concatenating user input.

Parameterized queries help prevent SQL injection and handle values correctly.

## 10.3 pgx operations

Important methods to practice:

- `Exec`
- `Query`
- `QueryRow`
- `Scan`
- `Ping`
- `Acquire`
- `Release`

Understand the differences between:

| Method | Typical use |
|---|---|
| Exec | INSERT, UPDATE, DELETE |
| Query | Multiple returned rows |
| QueryRow | One returned row |
| Scan | Copy returned columns into Go variables |

## 10.4 Missing rows

With pgx, a query that returns no row can produce:

```go
pgx.ErrNoRows
```

The application should translate this into a domain-level not-found error rather than exposing database-specific details to the handler.

## 10.5 Database constraints

For URL Shortener, the short code must be unique.

A database constraint should enforce this:

```sql
short_code VARCHAR(20) NOT NULL UNIQUE
```

Why?

Application-level checks alone cannot guarantee uniqueness under concurrent requests.

The database is the final authority for enforcing the constraint.

---

# 11. Important Engineering Decision: Avoid Check-Then-Insert

Our original service logic was conceptually:

```go
if !storage.Exists(shortCode) {
    storage.Set(shortCode, originalURL)
}
```

This creates a race condition.

Consider:

```text
Request A: Exists("abc123") → false
Request B: Exists("abc123") → false

Request A: Set("abc123", URL A)
Request B: Set("abc123", URL B)
```

Both requests passed the existence check.

This is a classic check-then-act race.

The better approach:

```text
Attempt INSERT
      |
      v
Database UNIQUE constraint
      |
      +---- Success
      |
      +---- Duplicate key
                  |
                  v
             Generate another code
```

The database constraint makes uniqueness reliable even when requests execute concurrently.

This is an important backend engineering principle:

**Do not rely on a prior read to guarantee a later write. Use an atomic operation or a database constraint.**

Practice:

Explain why this pattern is unsafe:

```go
if !exists(id) {
    insert(id)
}
```

Then describe how a unique constraint solves the problem.

---

# 12. Debugging Lessons

These are the important debugging experiences from our work.

## 12.1 Compiler/toolchain issue

Problem:
- Race detector failed with the old GCC installation.

Investigation:
- Checked compiler version.
- Identified the old MinGW toolchain.
- Installed MSYS2 UCRT64 GCC.
- Updated PATH.

Lesson:

Not every build failure is caused by application code. Investigate the environment and toolchain too.

## 12.2 DATABASE_URL issue

Problem:
- Go application could not connect to PostgreSQL because the environment variable was not configured correctly.

Investigation:
- Checked the environment variable.
- Corrected the connection string.
- Verified PostgreSQL installation and PATH.
- Tested the database connection.

Lesson:

Configuration errors often appear as database errors. Validate configuration separately from connectivity.

## 12.3 Connection-pool resource handling

Problem identified during the pool experiment:
- An acquired connection was not released.

Lesson:

Connection pools are finite resources. Resource acquisition must have a corresponding release.

Correct pattern:

```go
conn, err := pool.Acquire(ctx)
if err != nil {
    return err
}
defer conn.Release()
```

## 12.4 Concurrency and shared maps

Problem:
- Concurrent map access needs synchronization.

Solution:
- `sync.RWMutex`
- Read locks for retrieval.
- Write locks for insertion.
- Race detector verification.

Lesson:

Thread safety is a property of the complete access pattern, not just an individual method.

## 12.5 Worker error handling

During the pool experiment, we also identified a concern with using `log.Fatal` inside a worker.

Why is this dangerous?

`log.Fatal` terminates the process. A worker should normally return or report its error to the coordinating goroutine instead of unexpectedly terminating the entire application.

This is especially important in concurrent programs.

---

# 13. Tools and Commands We Used

## Go

```powershell
go version
go mod init github.com/Anku55/url-shortener
go mod tidy
go build ./...
go run ./cmd/server
go test ./...
go test -v ./...
go test -race ./...
go test -cover ./...
```

## PostgreSQL

```powershell
psql --version
psql -U postgres
```

SQL:

```sql
CREATE DATABASE demo_db;
```

## Environment variables in PowerShell

Set for current session:

```powershell
$env:DATABASE_URL = "postgres://username:password@localhost:5432/demo_db"
```

Check whether set without displaying its value:

```powershell
Test-Path Env:DATABASE_URL
```

## Compiler

```powershell
gcc --version
where.exe gcc
```

## Git

```powershell
git status
git add .
git commit -m "feat: make in-memory storage thread-safe"
git push origin main
```

Remember to inspect `git status` before committing. Do not assume all changed files belong in the same commit.

---

# 14. What Has Been Implemented vs What Has Only Been Studied

| Topic | Status |
|---|---|
| Go modules and packages | Used |
| Handler/service/storage separation | Implemented |
| URL validation | Implemented |
| Random short-code generation | Implemented |
| Injectable generator | Implemented |
| In-memory storage | Implemented |
| RWMutex synchronization | Implemented |
| Concurrent storage tests | Implemented |
| Service unit tests | Implemented |
| Handler tests | Implemented |
| Race detector | Successfully run |
| PostgreSQL installation | Completed |
| PostgreSQL database creation | Completed |
| Separate pgx demo | Practiced |
| DATABASE_URL configuration | Practiced |
| pgxpool configuration | Practiced |
| Acquire/Release | Practiced |
| Pool statistics | Practiced |
| Context timeouts | Practiced |
| PostgreSQL storage in URL Shortener | Not yet integrated |
| Database migrations | Pending |
| PostgreSQL integration tests | Pending |
| Middleware | Pending |
| Graceful shutdown | Pending |
| Production configuration | Pending |

---

# 15. Practice Exercises

Use these exercises to strengthen understanding before moving to the next project milestone.

## Level 1 — Go fundamentals

- [ ] Implement a simple interface and two implementations.
- [ ] Write a function that returns a custom error.
- [ ] Wrap an error using `%w`.
- [ ] Check an error using `errors.Is`.
- [ ] Write a test using a fake dependency.
- [ ] Use `httptest` to test an HTTP handler.

## Level 2 — Concurrency

- [ ] Implement a concurrent counter using `sync.Mutex`.
- [ ] Implement the same counter using `sync.RWMutex`.
- [ ] Launch 100 goroutines.
- [ ] Use `sync.WaitGroup`.
- [ ] Create an intentionally unsafe map.
- [ ] Run `go test -race ./...`.
- [ ] Fix the data race.
- [ ] Explain why a map needs synchronization.

## Level 3 — PostgreSQL

- [ ] Create a database.
- [ ] Create a table.
- [ ] Add a primary key.
- [ ] Add a UNIQUE constraint.
- [ ] Insert a row using pgx.
- [ ] Retrieve a row using QueryRow and Scan.
- [ ] Handle `pgx.ErrNoRows`.
- [ ] Use parameterized queries.
- [ ] Create and close a connection pool.
- [ ] Practice context cancellation.
- [ ] Observe pool statistics.

## Level 4 — Backend engineering

- [ ] Explain the difference between handler and service.
- [ ] Explain dependency injection.
- [ ] Explain why storage is an interface.
- [ ] Explain why check-then-insert is unsafe.
- [ ] Explain why a database constraint is necessary.
- [ ] Map domain errors to HTTP status codes.
- [ ] Explain the purpose of middleware.
- [ ] Explain graceful shutdown.
- [ ] Explain connection pooling.

---

# 16. Questions to Test Your Understanding

Try answering these without looking at the notes.

### Go and architecture

1. Why did we separate handler, service, and storage?
2. Why does the service depend on a Storage interface?
3. What is dependency injection?
4. Why did we make the short-code generator injectable?
5. Why should storage operations return errors?

### Concurrency

6. Why are Go maps unsafe for concurrent read/write access?
7. What is the difference between Mutex and RWMutex?
8. Why do we use `defer` after acquiring a lock?
9. What does WaitGroup do?
10. What does the Go race detector identify?
11. Does a passing race-detector run prove that all possible executions are race-free?

### PostgreSQL

12. Why do we need a connection pool?
13. What happens if a connection is acquired but never released?
14. What is the difference between Exec, Query, and QueryRow?
15. Why should SQL queries be parameterized?
16. What does a UNIQUE constraint guarantee?
17. What is `pgx.ErrNoRows`?
18. Why should database errors be translated into application-level errors?

### HTTP

19. What is the difference between 404 and 500?
20. Why do we use `httptest`?
21. What is the purpose of the Content-Type header?
22. What is the difference between 302 and 301?
23. Why should handlers avoid containing business logic?

---

# 17. Recommended Revision Method

Do not just reread the notes. Reproduce the concepts.

For each topic:

1. Read the concept.
2. Close the notes.
3. Explain it in your own words.
4. Write a small implementation from scratch.
5. Write at least one test.
6. Deliberately introduce a bug.
7. Debug it.
8. Record what happened and why.

A useful practice record:

```markdown
## Topic

### What I learned

### Why it is needed

### How it works

### Code I wrote

### Bug I encountered

### How I debugged it

### What I would improve

### Questions I still have
```

---

# 18. Next Project Milestones

After revising these notes, continue the URL Shortener in this order:

1. Finalize the Storage interface and shared domain errors.
2. Update MemoryStorage to support the new error-aware contract.
3. Update URLService to use storage errors rather than check-then-insert.
4. Add PostgreSQL storage using pgxpool.
5. Create the database schema and migration.
6. Add PostgreSQL integration tests.
7. Verify uniqueness and concurrent insertion behavior.
8. Improve API validation and error responses.
9. Introduce middleware.
10. Configure a production-oriented HTTP server.
11. Implement graceful shutdown.
12. Add configuration validation and secret management.

Do not skip testing between milestones.

---

# Final Objective

By the end of this project, you should be able to explain and defend the engineering decisions behind the implementation.

You should be comfortable answering questions such as:

- Why did you use an interface for storage?
- How does your application handle concurrent requests?
- How do you guarantee short-code uniqueness?
- How do you manage PostgreSQL connections?
- How do you propagate cancellation?
- How do you handle database errors?
- How do you test handlers without starting a server?
- How does your server shut down safely?

