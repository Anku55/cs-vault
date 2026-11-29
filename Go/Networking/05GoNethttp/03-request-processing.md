# Go Backend Deep Dive: Server Timeouts, Graceful Shutdown, Request Context, Input Validation and Error Responses

# 1. Server timeouts in Go
## 1.1 Why do server timeouts matter?
Imagine your backend accepts a connection:

```
Client ---------------- Go Server
```

The client sends a request but then stops transmitting data.

Without appropriate timeout policies, the connection may remain open and consume server resources.

Now imagine 10,000 clients doing the same thing.

Your server may experience:

- Excessive open connections.
- Memory consumption.
- Goroutine pressure.
- File descriptor exhaustion.
- Reduced capacity for legitimate traffic.

Timeouts put limits on how long different parts of HTTP communication can take.

Go provides several timeout fields in `http.Server`.

## 1.2 Important server timeout fields
```
server := &http.Server{
    Addr:              ":8080",
    Handler:           mux,
    ReadTimeout:       15 * time.Second,
    ReadHeaderTimeout: 5 * time.Second,
    WriteTimeout:      30 * time.Second,
    IdleTimeout:       60 * time.Second,
}
```

Let's understand each one deeply.

| Field               | Controls                                                |
| ------------------- | ------------------------------------------------------- |
| `ReadHeaderTimeout` | Time allowed to read request headers                    |
| `ReadTimeout`       | Time allowed to read the entire request, including body |
| `WriteTimeout`      | Deadline for writing the response                       |
| `IdleTimeout`       | Time an idle keep-alive connection can remain open      |

### A. `ReadHeaderTimeout`

```
ReadHeaderTimeout: 5 * time.Second
```

This limits how long the server waits to read the incoming request headers.

Example:

```
GET /users HTTP/1.1
Host: localhost:8080
Authorization: Bearer token
```

Suppose a client sends the headers extremely slowly.

The server shouldn't wait indefinitely.

`ReadHeaderTimeout` helps defend against slow-header attacks.

**Important:** This is a limit on reading headers, not on executing your handler.

### B. `ReadTimeout`

```
ReadTimeout: 15 * time.Second
```

This limits the time allowed to read the entire request, including the request body.

Suppose the client sends:

```
POST /api/v1/urls HTTP/1.1
Content-Type: application/json
Content-Length: 100000

{"url":"https://example.com/very-long-...
```

If the client takes too long to send the body, the server's read deadline can be exceeded.

A key detail: `ReadTimeout` is not simply a fresh 15-second timeout for each body read. It is an overall read deadline associated with the request read.

This matters when accepting large uploads.

For upload-heavy APIs, choose timeout policies carefully rather than using an unnecessarily short global `ReadTimeout`.

### C. `WriteTimeout`

```
WriteTimeout: 30 * time.Second
```

This controls the deadline for writing the response.

Imagine your handler processes a request and starts sending a large response.

If the response takes too long to write, the deadline can be exceeded.

But be careful:

`WriteTimeout`** is not a general handler execution timeout.**

Suppose:

```
func handler(w http.ResponseWriter, r *http.Request) {
    time.Sleep(60 * time.Second)
    w.Write([]byte("Done"))
}
```

A `WriteTimeout` of 30 seconds does not mean Go automatically terminates this handler after 30 seconds.

The handler may continue executing while its response deadline has already expired.

For controlling application work, use request contexts, service deadlines and downstream-operation timeouts.

Also, long-lived streaming endpoints need special treatment because a fixed write deadline may interfere with continuous streaming.

### D. `IdleTimeout`

```
IdleTimeout: 60 * time.Second
```

This controls how long a keep-alive connection can remain idle while waiting for another request.

Example:

```
Client ---------------- Server

Request 1
Response 1

Connection remains open
        |
        | Idle for 60 seconds
        |
Connection closed
```

It helps control idle connection resource consumption.

## 1.3 `MaxHeaderBytes`

This is not technically a timeout, but it is an important server resource limit.

```
MaxHeaderBytes: 1 << 20
```

This allows approximately 1 MiB of request headers.

It does not limit the request body.

For request bodies, use:

```
r.Body = http.MaxBytesReader(
    w,
    r.Body,
    1<<20,
)
```

This limits the body to approximately 1 MiB.

## 1.4 Server timeout vs handler timeout vs database timeout
These are different concepts.

| Timeout                  | Controls                                          |
| ------------------------ | ------------------------------------------------- |
| `ReadHeaderTimeout`      | Receiving headers                                 |
| `ReadTimeout`            | Reading the full request                          |
| `WriteTimeout`           | Writing the HTTP response                         |
| `IdleTimeout`            | Waiting for another request on an idle connection |
| Request context deadline | Lifetime of request-scoped work                   |
| Database timeout         | How long a database operation may run             |
| External API timeout     | How long an outbound operation may take           |

For a reliable backend, you need multiple layers of timeouts.

Example:

```
Incoming request deadline: 5 seconds
         |
         +---- Database operation: 2 seconds
         |
         +---- External API: 2 seconds
         |
         +---- Remaining time for processing/response
```

The downstream operations should not consume more time than the overall request budget.

# 2. Request context in Go
This is one of the most important concepts in Go backend engineering.

## 2.1 What is **`context.Context`**?
The `context` package provides a mechanism for carrying:

1. Cancellation signals.
2. Deadlines.
3. Request-scoped values.

A context lets one part of your application communicate with other parts about the lifetime of an operation.

For example:

```
HTTP Request
     |
     v
HTTP Handler
     |
     v
Service
     |
     v
Repository
     |
     v
Database Query
```

Suppose the client disconnects while the database query is running.

Should your application continue executing the query unnecessarily?

Usually, no.

The request context allows cancellation to propagate through the call chain.

## 2.2 The **`Context`** interface
Simplified definition:

```
type Context interface {
    Deadline() (deadline time.Time, ok bool)

    Done() <-chan struct{}

    Err() error

    Value(key any) any
}
```

Understand each method.

| Method       | Purpose                                                |
| ------------ | ------------------------------------------------------ |
| `Deadline()` | Returns the deadline, if one exists                    |
| `Done()`     | Returns a channel closed when the context is cancelled |
| `Err()`      | Explains why the context ended                         |
| `Value()`    | Retrieves request-scoped values                        |

## 2.3 Why does context use a channel?
Look at:

```
ctx.Done()
```

It returns a receive-only channel.

When the context is cancelled, the channel is closed.

This lets multiple goroutines observe cancellation.

Example:

```
func process(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            fmt.Println("Operation cancelled")
            return

        default:
            // Continue work.
        }
    }
}
```

When the context is cancelled:

```
ctx.Done()
    |
    v
Channel closes
    |
    v
Goroutine receives notification
    |
    v
Operation stops
```

A better implementation avoids an unnecessary busy loop and performs meaningful work between cancellation checks.

## 2.4 Context cancellation
You can create a cancellable context using:

```
ctx, cancel := context.WithCancel(
    context.Background(),
)
defer cancel()
```

Calling:

```
cancel()
```

signals cancellation.

Example:

```
func main() {
    ctx, cancel := context.WithCancel(
        context.Background(),
    )

    go worker(ctx)

    time.Sleep(2 * time.Second)

    cancel()

    time.Sleep(100 * time.Millisecond)
}

func worker(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            fmt.Println("Worker stopped:", ctx.Err())
            return

        case <-time.After(500 * time.Millisecond):
            fmt.Println("Working...")
        }
    }
}
```

Expected behavior:

```
Working...
Working...
Working...
Working...
Worker stopped: context canceled
```

The exact number of work iterations depends on scheduling.

**Important:** Calling `cancel()` does not forcibly terminate a goroutine.

It only sends a cancellation signal. The goroutine must observe that signal and stop cooperatively.

This is a central Go concurrency principle.

# 3. Context deadlines and timeouts
Cancellation means:

"Stop this operation."

A deadline means:

"Stop this operation no later than this time."

## 3.1 `context.WithTimeout`

Example:

```
ctx, cancel := context.WithTimeout(
    context.Background(),
    3*time.Second,
)
defer cancel()
```

This creates a context that is automatically cancelled after three seconds.

Example:

```
func expensiveOperation(ctx context.Context) error {
    select {
    case <-time.After(5 * time.Second):
        return nil

    case <-ctx.Done():
        return ctx.Err()
    }
}
```

Usage:

```
ctx, cancel := context.WithTimeout(
    context.Background(),
    2*time.Second,
)
defer cancel()

err := expensiveOperation(ctx)
if err != nil {
    fmt.Println("Operation failed:", err)
}
```

Because the operation needs five seconds but the context allows only two, it returns a context deadline error.

## 3.2 `context.WithDeadline`

You can also provide an exact deadline.

```
deadline := time.Now().Add(5 * time.Second)

ctx, cancel := context.WithDeadline(
    context.Background(),
    deadline,
)
defer cancel()
```

The difference:

| `WithTimeout`                  | `WithDeadline`                |
| ------------------------------ | ----------------------------- |
| Accepts a duration             | Accepts an absolute time      |
| Example: 5 seconds             | Example: 10:30:00             |
| Internally based on a deadline | Directly specifies a deadline |

## 3.3 `context.Background()`** vs **`context.TODO()`

Both return non-nil contexts that do not have cancellation, deadlines or values.

But they communicate different intentions.

| Function               | Intended use                                                        |
| ---------------------- | ------------------------------------------------------------------- |
| `context.Background()` | Root context for main, initialization and top-level operations      |
| `context.TODO()`       | Temporary placeholder when the correct context is not yet available |

Do not replace a request context with `context.Background()` inside normal request processing.

Bad:

```
func handler(w http.ResponseWriter, r *http.Request) {
    ctx := context.Background()

    service.Create(ctx)
}
```

This disconnects the operation from the incoming request's cancellation and deadline.

Correct:

```
func handler(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()

    service.Create(ctx)
}
```

# 4. Request context and HTTP requests
Every incoming HTTP request has a context.

You access it through:

```
ctx := r.Context()
```

For an incoming server request, this context is cancelled when:

- The client's connection closes.
- An HTTP/2 request is cancelled.
- The handler returns.

It also inherits cancellation and deadline behavior from any parent context configured for the server.

## 4.1 Example: Client disconnects
Imagine:

```
Client                   Go Server
  |                          |
  |---- GET /report -------->|
  |                          |
  |                     Processing
  |                          |
  |---- Disconnect           |
  |                          |
  |                     Context cancelled
  |                          |
  |                     Stop unnecessary work
```

The server can observe the cancellation:

```
func reportHandler(
    w http.ResponseWriter,
    r *http.Request,
) {
    ctx := r.Context()

    select {
    case <-time.After(10 * time.Second):
        w.Write([]byte("Report ready"))

    case <-ctx.Done():
        log.Println("Client disconnected")
        return
    }
}
```

The handler should stop work when the request is cancelled.

However, not every operation is automatically cancelled. The work must cooperate by observing the context or calling a context-aware API.

# 5. Context propagation across application layers
This is where context becomes especially important.

Consider a URL shortener.

A user creates a short URL:

```
POST /api/v1/urls
```

Your application executes:

```
Handler
  |
  v
URLService.Create()
  |
  v
URLRepository.Save()
  |
  v
PostgreSQL
```

Suppose the user disconnects during the database operation.

You want cancellation to propagate through every layer.

## 5.1 Pass context as the first argument
A common Go convention is:

```
func Create(
    ctx context.Context,
    input CreateURLInput,
) error
```

Context should generally be the first parameter.

Avoid storing a request context inside a long-lived service struct.

Good:

```
type URLService struct {
    repository URLRepository
}

func (s *URLService) Create(
    ctx context.Context,
    input CreateURLInput,
) error {
    return s.repository.Save(ctx, input)
}
```

Bad:

```
type URLService struct {
    ctx        context.Context
    repository URLRepository
}
```

Why?

A service is usually long-lived and shared between requests.

A request context belongs to one particular request.

Storing it in the service can accidentally mix request lifetimes and cause incorrect cancellation behavior.

## 5.2 Context in the repository layer
Define an interface:

```
type URLRepository interface {
    Save(
        ctx context.Context,
        input CreateURLInput,
    ) error
}
```

Implementation:

```
type PostgresURLRepository struct {
    db *sql.DB
}

func (r *PostgresURLRepository) Save(
    ctx context.Context,
    input CreateURLInput,
) error {

    query := `
        INSERT INTO urls (short_code, original_url)
        VALUES ($1, $2)
    `

    _, err := r.db.ExecContext(
        ctx,
        query,
        input.Code,
        input.OriginalURL,
    )

    return err
}
```

Notice:

```
r.db.ExecContext(ctx, query, ...)
```

This is essential.

`database/sql` provides context-aware methods such as:

- `QueryContext`.
- `QueryRowContext`.
- `ExecContext`.
- `BeginTx`.

When the context is cancelled or its deadline expires, the driver can attempt to cancel the database operation.

The exact cancellation behavior depends on the database driver and database system.

## 5.3 Context with external HTTP requests
Suppose your backend calls an external service.

Bad:

```
resp, err := http.Get("https://api.example.com/data")
```

This request does not inherit the incoming request's context.

Better:

```
req, err := http.NewRequestWithContext(
    ctx,
    http.MethodGet,
    "https://api.example.com/data",
    nil,
)
if err != nil {
    return err
}

resp, err := client.Do(req)
if err != nil {
    return err
}
defer resp.Body.Close()
```

Now the outbound request is tied to the parent context.

If the parent request is cancelled, the outbound HTTP request can be cancelled too.

You should also configure a reusable HTTP client with appropriate transport settings and a timeout policy.

## 5.4 Complete context propagation example
```
type CreateURLInput struct {
    Code        string
    OriginalURL string
}

type URLRepository interface {
    Save(
        ctx context.Context,
        input CreateURLInput,
    ) error
}

type URLService struct {
    repo URLRepository
}

func (s *URLService) Create(
    ctx context.Context,
    input CreateURLInput,
) error {
    return s.repo.Save(ctx, input)
}
```

Handler:

```
func (h *URLHandler) Create(
    w http.ResponseWriter,
    r *http.Request,
) {
    var input CreateURLInput

    if err := json.NewDecoder(r.Body).Decode(&input); err != nil {
        http.Error(w, "Invalid JSON", http.StatusBadRequest)
        return
    }

    err := h.service.Create(
        r.Context(),
        input,
    )

    if err != nil {
        http.Error(
            w,
            "Unable to create URL",
            http.StatusInternalServerError,
        )
        return
    }

    w.WriteHeader(http.StatusCreated)
}
```

The context flows from the incoming HTTP request through the service to the repository.

## Context propagation
**HTTP Request**

r.Context()

**Handler**

Pass ctx to service

**Service**

Pass ctx to repository

**Repository**

Use QueryContext / ExecContext

Cancellation propagates through the call chain

## 5.5 Context values
You previously used context to store:

- Request IDs.
- Authenticated user identity.

This is an appropriate use of context because these are request-scoped values needed by downstream operations.

Example:

```
type contextKey struct {
    name string
}

var userIDKey = contextKey{name: "userID"}
```

Store a value:

```
ctx := context.WithValue(
    r.Context(),
    userIDKey,
    "user-123",
)
```

Retrieve it:

```
userID, ok := r.Context().
    Value(userIDKey).
    (string)
```

Use a private key type to prevent collisions between packages.

Avoid using context values for:

- Database connections.
- Application configuration.
- Service dependencies.
- Optional function parameters.
- Large request payloads.

Those should normally be explicit dependencies or function arguments.

# 6. Request timeout middleware
Sometimes you want a maximum processing time for a particular group of handlers.

For this, Go provides:

```
http.TimeoutHandler()
```

Example:

```
handler := http.TimeoutHandler(
    mux,
    5*time.Second,
    `{"error":"request timed out"}`,
)
```

If the handler takes too long, `TimeoutHandler` returns a timeout response.

It also provides a request context that is cancelled when the timeout occurs.

However, there is an important limitation:

`TimeoutHandler`** does not forcibly terminate the handler's goroutine.**

The handler must respect context cancellation.

Also, the handler must not retain or continue using the supplied response writer after the timeout response has been sent.

It does not support `http.Hijacker` or `http.Flusher`, so it is not suitable for every streaming or upgraded-connection use case.

For most APIs, explicit context deadlines around expensive operations give you more control.

Example:

```
func reportHandler(
    w http.ResponseWriter,
    r *http.Request,
) {
    ctx, cancel := context.WithTimeout(
        r.Context(),
        3*time.Second,
    )
    defer cancel()

    result, err := generateReport(ctx)
    if err != nil {
        if errors.Is(err, context.DeadlineExceeded) {
            http.Error(
                w,
                "Report generation timed out",
                http.StatusGatewayTimeout,
            )
            return
        }

        http.Error(
            w,
            "Unable to generate report",
            http.StatusInternalServerError,
        )
        return
    }

    json.NewEncoder(w).Encode(result)
}
```

Here, the report operation must actually observe `ctx` for the timeout to stop its work.

# 7. Graceful shutdown in Go
This is essential for production applications, especially when running inside Docker, Kubernetes or another process manager.

## 7.1 What is graceful shutdown?
Imagine your API is running:

```
                    Load Balancer
                         |
             +-----------+-----------+
             |                       |
             v                       v
         Server A                Server B
```

A new version of your application is being deployed.

Server A needs to stop.

If you terminate it immediately, active requests may fail.

For example:

```
Client sends request
       |
       v
Server starts processing
       |
       v
Process is killed
       |
       v
Client receives connection error
```

Graceful shutdown avoids unnecessarily interrupting active requests.

The goal is:

1. Stop accepting new connections.
2. Close idle connections.
3. Allow active ordinary HTTP requests to finish.
4. Wait up to a configured shutdown deadline.
5. Force-close remaining connections if necessary.
6. Release application resources.

## 7.2 What is **`SIGTERM`**?
Operating systems provide signals that allow processes to receive notifications.

Two common signals:

| Signal    | Meaning                                 |
| --------- | --------------------------------------- |
| `SIGINT`  | Interrupt, commonly generated by Ctrl+C |
| `SIGTERM` | Request process termination             |

In production, process managers and container orchestrators commonly send `SIGTERM` before terminating an application.

Your Go program can listen for these signals.

```
stop := make(chan os.Signal, 1)

signal.Notify(
    stop,
    os.Interrupt,
    syscall.SIGTERM,
)

<-stop
```

The program blocks until a termination signal is received.

## 7.3 `http.Server.Shutdown()`

Go provides:

```
server.Shutdown(ctx)
```

Its behavior is important.

When called, it:

- Closes the server's listeners.
- Closes idle connections.
- Waits for active connections to become idle and close.
- Returns when shutdown completes or the supplied context expires.

Example:

```
ctx, cancel := context.WithTimeout(
    context.Background(),
    10*time.Second,
)
defer cancel()

err := server.Shutdown(ctx)
```

This gives active requests up to 10 seconds to finish.

**Important distinction:** If the shutdown context expires, `Shutdown` returns an error. It does not automatically forcibly terminate all active connections.

You can call:

```
server.Close()
```

to close active connections immediately.

`Close` is the forceful fallback, not graceful shutdown.

## 7.4 Complete graceful shutdown implementation
```
package main

import (
    "context"
    "errors"
    "log"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"
)

func main() {
    mux := http.NewServeMux()

    mux.HandleFunc("GET /health", func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        w.Write([]byte("OK"))
    })

    server := &http.Server{
        Addr:              ":8080",
        Handler:           mux,
        ReadHeaderTimeout: 5 * time.Second,
        IdleTimeout:       60 * time.Second,
    }

    serverErr := make(chan error, 1)

    go func() {
        log.Println("Server started on :8080")

        serverErr <- server.ListenAndServe()
    }()

    stop := make(chan os.Signal, 1)

    signal.Notify(
        stop,
        os.Interrupt,
        syscall.SIGTERM,
    )
    defer signal.Stop(stop)

    select {
    case sig := <-stop:
        log.Println("Received signal:", sig)

    case err := <-serverErr:
        if !errors.Is(err, http.ErrServerClosed) {
            log.Fatal("Server error:", err)
        }
        return
    }

    ctx, cancel := context.WithTimeout(
        context.Background(),
        15*time.Second,
    )
    defer cancel()

    log.Println("Starting graceful shutdown")

    if err := server.Shutdown(ctx); err != nil {
        log.Println("Graceful shutdown failed:", err)

        if closeErr := server.Close(); closeErr != nil {
            log.Println("Force close error:", closeErr)
        }
    }

    log.Println("Server stopped")
}
```

## 7.5 Why use a buffered error channel?
```
serverErr := make(chan error, 1)
```

`ListenAndServe()` runs in a goroutine and eventually returns an error.

The buffered channel allows the goroutine to send the result without blocking if the main goroutine is currently handling another event.

The `select` handles two possibilities:

- An OS termination signal.
- A server startup/runtime failure.

One subtlety: `ListenAndServe` returns `http.ErrServerClosed` after a normal server shutdown. That is expected, not an application failure.

## 7.6 Does graceful shutdown cancel request contexts?
Do not assume that `Shutdown()` immediately cancels all active request contexts.

`Shutdown()` primarily stops accepting new connections and waits for active connections to finish.

Forcing closure is a separate action.

If your request handlers need to stop because the application is shutting down, design an explicit cancellation and coordination mechanism.

Also, ordinary active HTTP requests and long-lived/hijacked connections are different.

`Shutdown()` does not automatically manage hijacked connections such as WebSockets. Track and close those separately.

## 7.7 Graceful shutdown of application dependencies
Your application may have:

- Database connections.
- Redis connections.
- Background workers.
- Job consumers.
- Message queue connections.
- Scheduled tasks.

Stopping the HTTP listener is not enough.

A sensible shutdown sequence is:

```
Receive SIGTERM
      |
      v
Mark application as not ready
      |
      v
Stop accepting new HTTP requests
      |
      v
Drain active requests
      |
      v
Stop accepting new jobs
      |
      v
Finish or safely release active jobs
      |
      v
Close database and Redis clients
      |
      v
Exit process
```

The exact order depends on your application.

For example, if an active HTTP request still needs PostgreSQL, you should not close the database pool before that request finishes.

For a job queue, stopping new job consumption and finishing in-flight jobs may require a separate shutdown deadline and worker coordination.

# 8. Input validation in Go
Now let's move to another important backend responsibility.

Your API should never assume that incoming data is valid.

A client can send:

- Malformed JSON.
- Missing fields.
- Incorrect data types.
- Empty strings.
- Invalid URLs.
- Negative numbers where only positive numbers are allowed.
- Extremely large request bodies.
- Unexpected fields.
- Values outside acceptable business constraints.

Validation protects your application from invalid input and helps maintain data integrity.

## 8.1 Parsing vs validation
These are different operations.

Suppose the client sends:

```
{
  "url": "not-a-valid-url"
}
```

This is valid JSON.

But the URL itself is invalid according to your application's requirements.

| Operation             | Responsibility                                             |
| --------------------- | ---------------------------------------------------------- |
| Parsing               | Convert JSON bytes into Go values                          |
| Structural validation | Check required fields, lengths and formats                 |
| Semantic validation   | Check whether values make sense for the business operation |
| Database constraints  | Enforce data integrity at the persistence layer            |

A valid JSON document is not necessarily a valid API request.

## 8.2 Basic JSON decoding
```
type CreateURLRequest struct {
    URL string `json:"url"`
}
```

Decode:

```
var req CreateURLRequest

err := json.NewDecoder(r.Body).Decode(&req)
if err != nil {
    http.Error(
        w,
        "Invalid JSON",
        http.StatusBadRequest,
    )
    return
}
```

But this only checks whether the input can be decoded.

It doesn't validate the URL.

## 8.3 Limit request body size
Never blindly accept an unlimited request body.

Use:

```
r.Body = http.MaxBytesReader(
    w,
    r.Body,
    1<<20,
)
```

This limits the request body to approximately 1 MiB.

Why?

An attacker could otherwise send an extremely large payload and consume excessive memory.

You can detect a body that exceeds the limit:

```
var maxBytesErr *http.MaxBytesError

if errors.As(err, &maxBytesErr) {
    // Request body was too large.
}
```

Remember:

- `MaxHeaderBytes` limits headers.
- `MaxBytesReader` limits the request body.

They protect different parts of the request.

## 8.4 Reject unknown JSON fields
By default, Go's JSON decoder ignores unknown object fields.

For example:

```
{
  "url": "https://example.com",
  "unexpected": "value"
}
```

The decoder may successfully populate the known `URL` field and ignore `unexpected`.

For strict APIs, use:

```
decoder := json.NewDecoder(r.Body)
decoder.DisallowUnknownFields()
```

Now unexpected fields cause a decoding error.

This is useful for APIs where accidental field names should not be silently accepted.

It is a deliberate API compatibility choice: strict decoding can reject clients that send additional fields.

## 8.5 Reject multiple JSON documents
Another subtle problem:

```
{"url":"https://example.com"}
{"url":"https://another.com"}
```

A single call to `Decode()` may successfully decode the first JSON object while leaving the second unread.

If your endpoint expects exactly one JSON document, explicitly check for EOF after the first decode.

```
func decodeJSON(
    w http.ResponseWriter,
    r *http.Request,
    dst any,
) error {
    r.Body = http.MaxBytesReader(
        w,
        r.Body,
        1<<20,
    )

    decoder := json.NewDecoder(r.Body)
    decoder.DisallowUnknownFields()

    if err := decoder.Decode(dst); err != nil {
        return err
    }

    var extra any

    if err := decoder.Decode(&extra); err != io.EOF {
        if err == nil {
            return errors.New("multiple JSON values")
        }

        return err
    }

    return nil
}
```

This helper ensures:

1. The body is size-limited.
2. Unknown fields are rejected.
3. Exactly one JSON document is accepted.

It does not perform business validation. That is a separate step.

## 8.6 Validate required fields
Example:

```
type CreateURLRequest struct {
    URL string `json:"url"`
}

func validateCreateURL(
    req CreateURLRequest,
) error {
    if strings.TrimSpace(req.URL) == "" {
        return errors.New("url is required")
    }

    return nil
}
```

Usage:

```
if err := validateCreateURL(req); err != nil {
    // Return a client validation error.
}
```

## 8.7 Validate URL structure
For your URL shortener, you need actual URL validation.

Go provides:

```
url.ParseRequestURI()
```

and:

```
url.Parse()
```

A simple validation example:

```
func validateURL(raw string) error {
    parsed, err := url.ParseRequestURI(raw)
    if err != nil {
        return errors.New("invalid URL")
    }

    if parsed.Scheme != "http" &&
        parsed.Scheme != "https" {
        return errors.New("only HTTP and HTTPS URLs are allowed")
    }

    if parsed.Host == "" {
        return errors.New("URL host is required")
    }

    return nil
}
```

This checks basic URL structure and allowed schemes.

However, for a URL shortener, URL parsing is not enough to protect users from malicious destinations.

If your service later fetches submitted URLs to generate previews or metadata, you must also defend against SSRF (Server-Side Request Forgery).

For example, reject access to:

- Loopback addresses.
- Private network ranges.
- Link-local addresses.
- Cloud metadata endpoints.
- Other prohibited destinations.

Also account for DNS resolution and redirects when making outbound requests. Checking only the hostname string is insufficient.

**Important:** A service that only redirects users to a submitted URL has a different risk profile from one that actively fetches that URL.

## 8.8 Validate query parameters
Consider:

```
GET /api/v1/urls?page=2&limit=20
```

Extract values:

```
pageStr := r.URL.Query().Get("page")
limitStr := r.URL.Query().Get("limit")
```

Convert:

```
page, err := strconv.Atoi(pageStr)
if err != nil {
    // Invalid page
}

limit, err := strconv.Atoi(limitStr)
if err != nil {
    // Invalid limit
}
```

Validate ranges:

```
if page < 1 {
    // Page must be positive.
}

if limit < 1 || limit > 100 {
    // Limit must be between 1 and 100.
}
```

Do not trust query parameters just because they are strings.

## 8.9 Validate path parameters
Example route:

```
mux.HandleFunc(
    "GET /api/v1/users/{id}",
    getUserHandler,
)
```

Extract:

```
id := r.PathValue("id")
```

Then validate it.

For an integer ID:

```
userID, err := strconv.ParseInt(id, 10, 64)
if err != nil || userID <= 0 {
    // Invalid user ID.
}
```

For UUIDs, use a proper UUID parser rather than writing an incomplete manual validator.

# 9. Error responses in Go
Now that we understand validation, let's discuss how an API should communicate errors.

A backend should not return arbitrary error messages for every failure.

It should have a consistent response format.

## 9.1 Why standardized error responses matter
Imagine these endpoints:

```
POST /users
POST /urls
POST /jobs
GET  /orders
```

If each endpoint returns errors differently, clients must implement different parsing logic.

Bad API design:

```
{
  "message": "Invalid request"
}
```

Another endpoint:

```
{
  "error": "Something went wrong"
}
```

Another:

```
Not found
```

Instead, establish one common format.

## 9.2 A common JSON error structure
```
type ErrorResponse struct {
    Code      string `json:"code"`
    Message   string `json:"message"`
    RequestID string `json:"request_id,omitempty"`
}
```

Example:

```
{
  "code": "VALIDATION_ERROR",
  "message": "URL is required",
  "request_id": "f0a8c2d41b7e9a563e2f8c4b1d6a9e70"
}
```

Fields:

| Field        | Purpose                                    |
| ------------ | ------------------------------------------ |
| `code`       | Machine-readable error identifier          |
| `message`    | Human-readable explanation                 |
| `request_id` | Helps correlate the error with server logs |

The client can use `code` for programmatic handling.

The user can understand `message`.

The engineering team can use `request_id` for debugging.

## 9.3 Create a reusable error writer
```
func writeError(
    w http.ResponseWriter,
    r *http.Request,
    status int,
    code string,
    message string,
) {
    response := ErrorResponse{
        Code:      code,
        Message:   message,
        RequestID: getRequestID(r),
    }

    w.Header().Set(
        "Content-Type",
        "application/json",
    )

    w.WriteHeader(status)

    if err := json.NewEncoder(w).Encode(response); err != nil {
        log.Printf("Failed to encode error response: %v", err)
    }
}
```

Now handlers can return consistent errors.

Example:

```
writeError(
    w,
    r,
    http.StatusBadRequest,
    "VALIDATION_ERROR",
    "URL is required",
)
```

## 9.4 HTTP status codes for common API errors
| Status | Meaning                | Example                                       |
| ------ | ---------------------- | --------------------------------------------- |
| 400    | Bad Request            | Malformed JSON                                |
| 401    | Unauthorized           | Missing or invalid authentication             |
| 403    | Forbidden              | Authenticated user lacks permission           |
| 404    | Not Found              | URL code doesn't exist                        |
| 405    | Method Not Allowed     | Unsupported HTTP method                       |
| 409    | Conflict               | Duplicate resource                            |
| 413    | Content Too Large      | Request body exceeds limit                    |
| 415    | Unsupported Media Type | Request is not supported JSON                 |
| 422    | Unprocessable Content  | Syntactically valid input fails validation    |
| 429    | Too Many Requests      | Rate limit exceeded                           |
| 500    | Internal Server Error  | Unexpected application failure                |
| 502    | Bad Gateway            | Upstream service returned an invalid response |
| 503    | Service Unavailable    | Service temporarily unavailable               |
| 504    | Gateway Timeout        | Upstream operation timed out                  |

### 400 vs 422
A useful convention:

**400 Bad Request**

The request is malformed or cannot be parsed.

Example:

```
{"url":
```

**422 Unprocessable Content**

The JSON is valid, but the submitted values fail application validation.

Example:

```
{
  "url": ""
}
```

There are legitimate API designs that use 400 for both parsing and validation failures. Consistency matters more than choosing one convention over another.

## 9.5 Never expose internal errors directly
Bad:

```
http.Error(
    w,
    err.Error(),
    http.StatusInternalServerError,
)
```

Imagine your database returns:

```
pq: password authentication failed for user postgres
```

Returning this to the client exposes internal implementation details.

Better:

```
log.Printf("Database error: %v", err)

writeError(
    w,
    r,
    http.StatusInternalServerError,
    "INTERNAL_ERROR",
    "An unexpected error occurred",
)
```

The client receives a safe message.

The internal logs preserve the diagnostic details.

Also avoid logging credentials, authorization headers, passwords, access tokens or other sensitive information.

# 10. Error handling with custom error types
You already learned `errors.Is`, `errors.As` and error wrapping.

Now let's apply those concepts to backend architecture.

Suppose your service can produce these errors:

```
var (
    ErrURLNotFound = errors.New("URL not found")
    ErrInvalidURL  = errors.New("invalid URL")
    ErrCodeExists  = errors.New("short code already exists")
)
```

Your service can return these errors.

Then your HTTP handler maps them to appropriate HTTP status codes.

```
func mapServiceError(
    w http.ResponseWriter,
    r *http.Request,
    err error,
) {
    switch {
    case errors.Is(err, ErrURLNotFound):
        writeError(
            w,
            r,
            http.StatusNotFound,
            "URL_NOT_FOUND",
            "URL does not exist",
        )

    case errors.Is(err, ErrInvalidURL):
        writeError(
            w,
            r,
            http.StatusUnprocessableEntity,
            "INVALID_URL",
            "The submitted URL is invalid",
        )

    case errors.Is(err, ErrCodeExists):
        writeError(
            w,
            r,
            http.StatusConflict,
            "CODE_ALREADY_EXISTS",
            "Short code already exists",
        )

    default:
        log.Printf("Unexpected service error: %v", err)

        writeError(
            w,
            r,
            http.StatusInternalServerError,
            "INTERNAL_ERROR",
            "An unexpected error occurred",
        )
    }
}
```

This is a useful architectural boundary:

- Repository returns persistence errors.
- Service returns domain-level errors.
- Handler maps domain errors to HTTP responses.

Do not make your service layer depend on `http.StatusNotFound` or other HTTP-specific constants unless the service is explicitly designed as an HTTP-only component.

The service should understand business errors, not HTTP transport details.

## 10.1 Structured validation errors
For APIs with multiple input fields, it is useful to return field-level errors.

Example:

```
{
  "code": "VALIDATION_ERROR",
  "message": "Request validation failed",
  "details": [
    {
      "field": "url",
      "message": "must be a valid HTTP or HTTPS URL"
    },
    {
      "field": "custom_code",
      "message": "must contain 4 to 20 characters"
    }
  ]
}
```

You can model this in Go:

```
type FieldError struct {
    Field   string `json:"field"`
    Message string `json:"message"`
}

type ValidationErrorResponse struct {
    Code    string       `json:"code"`
    Message string       `json:"message"`
    Details []FieldError `json:"details"`
}
```

This is much more useful than returning only:

```
Invalid request
```

For more standardized error documents, look at [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457?utm_source=chatgpt.com).

It defines a standard format using fields such as `type`, `title`, `status`, `detail` and `instance`.

# 11. Input validation + error response: Complete handler example
Let's combine what we have learned.

We will implement a URL creation endpoint.

Requirements:

- Accept JSON.
- Require `Content-Type: application/json`.
- Limit body size.
- Reject unknown fields.
- Reject multiple JSON values.
- Validate URL format.
- Return structured errors.
- Pass request context to the service.

```

package main

import (
	"encoding/json"
	"errors"
	"io"
	"net/http"
	"net/url"
	"strings"
)

type CreateURLRequest struct {
	URL string `json:"url"`
}

type ErrorResponse struct {
	Code      string `json:"code"`
	Message   string `json:"message"`
	RequestID string `json:"request_id,omitempty"`
}

func writeError(
	w http.ResponseWriter,
	status int,
	code string,
	message string,
) {
	response := ErrorResponse{
		Code:    code,
		Message: message,
	}

	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)

	_ = json.NewEncoder(w).Encode(response)
}

func decodeJSON(
	w http.ResponseWriter,
	r *http.Request,
	dst any,
) error {
	r.Body = http.MaxBytesReader(w, r.Body, 1<<20)

	decoder := json.NewDecoder(r.Body)
	decoder.DisallowUnknownFields()

	if err := decoder.Decode(dst); err != nil {
		return err
	}

	var extra any

	if err := decoder.Decode(&extra); err != io.EOF {
		if err == nil {
			return errors.New("multiple JSON values")
		}

		return err
	}

	return nil
}

func validateURL(raw string) error {
	if strings.TrimSpace(raw) == "" {
		return errors.New("URL is required")
	}

	parsed, err := url.ParseRequestURI(raw)
	if err != nil {
		return errors.New("invalid URL")
	}

	if parsed.Scheme != "http" &&
		parsed.Scheme != "https" {
		return errors.New("only HTTP and HTTPS are allowed")
	}

	if parsed.Host == "" {
		return errors.New("URL host is required")
	}

	return nil
}

func createURLHandler(
	w http.ResponseWriter,
	r *http.Request,
) {
	contentType := r.Header.Get("Content-Type")

	if !strings.HasPrefix(
		strings.ToLower(contentType),
		"application/json",
	) {
		writeError(
			w,
			http.StatusUnsupportedMediaType,
			"UNSUPPORTED_MEDIA_TYPE",
			"Content-Type must be application/json",
		)
		return
	}

	var req CreateURLRequest

	err := decodeJSON(w, r, &req)
	if err != nil {
		var maxBytesErr *http.MaxBytesError

		if errors.As(err, &maxBytesErr) {
			writeError(
				w,
				http.StatusRequestEntityTooLarge,
				"BODY_TOO_LARGE",
				"Request body exceeds the allowed size",
			)
			return
		}

		writeError(
			w,
			http.StatusBadRequest,
			"INVALID_JSON",
			"Request body contains invalid JSON",
		)
		return
	}

	if err := validateURL(req.URL); err != nil {
		writeError(
			w,
			http.StatusUnprocessableEntity,
			"VALIDATION_ERROR",
			err.Error(),
		)
		return
	}

	// In a real implementation, pass r.Context()
	// to the URL service here.

	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)

	_ = json.NewEncoder(w).Encode(map[string]string{
		"message": "URL created successfully",
		"url":     req.URL,
	})
}

```

**Production note:** The example uses a basic Content-Type check and a simplified error response. A production implementation should parse media types with `mime.ParseMediaType`, include the request ID in error responses, and call the actual service with `r.Context()`.

# 12. Production timeout strategy: Put everything together
A common mistake is to configure one timeout and assume the entire application is protected.

A better design uses a hierarchy of deadlines.

Suppose your API has a total processing budget of 5 seconds.

## Example request time budget
**Overall request budget: 5 seconds**

Illustrative application deadline

**Database**

# 2 s
Query budget

**External API**

# 1.5 s
Call budget

**Remaining time**

# 1.5 s
Validation, application logic and response overhead

These are illustrative budgets. Database and external API operations may be sequential or parallel, so the actual total depends on the execution flow.

A useful rule:

**The timeout for a downstream operation should not exceed the remaining deadline of the parent request.**

For example:

```
func callExternalService(
    parent context.Context,
) error {
    ctx, cancel := context.WithTimeout(
        parent,
        2*time.Second,
    )
    defer cancel()

    req, err := http.NewRequestWithContext(
        ctx,
        http.MethodGet,
        "https://api.example.com/data",
        nil,
    )
    if err != nil {
        return err
    }

    client := &http.Client{
        Timeout: 3 * time.Second,
    }

    resp, err := client.Do(req)
    if err != nil {
        return err
    }
    defer resp.Body.Close()

    return nil
}
```

Here the request context has a 2-second deadline, while the client has a 3-second maximum timeout. The earlier applicable deadline wins.

In a real application, create and reuse the HTTP client rather than constructing one for every request.

## 12.1 Why use both context deadlines and client timeouts?
They protect different levels.

- Request context: ties the outbound call to the incoming operation's lifetime.
- HTTP client timeout: provides a maximum duration for the entire outbound HTTP operation.
- Transport timeouts: can control connection establishment, TLS handshake, response headers and idle connections individually.

For example:

```
transport := &http.Transport{
    DialContext: (&net.Dialer{
        Timeout: 3 * time.Second,
    }).DialContext,

    TLSHandshakeTimeout:   3 * time.Second,
    ResponseHeaderTimeout: 3 * time.Second,
    IdleConnTimeout:       90 * time.Second,
}

client := &http.Client{
    Transport: transport,
    Timeout:   5 * time.Second,
}
```

The `ResponseHeaderTimeout` applies after the request has been fully written and waits for response headers. It is not a complete request timeout.

# 13. Context cancellation: Common mistakes
These mistakes are particularly important when writing concurrent Go services.

## Mistake 1: Not calling cancel
Bad:

```
ctx, cancel := context.WithTimeout(
    r.Context(),
    3*time.Second,
)

doSomething(ctx)
```

Better:

```
ctx, cancel := context.WithTimeout(
    r.Context(),
    3*time.Second,
)
defer cancel()

doSomething(ctx)
```

Calling `cancel()` releases resources associated with the derived context and its timer.

## Mistake 2: Ignoring cancellation in long-running loops
Bad:

```
func worker(ctx context.Context) {
    for {
        processNextJob()
    }
}
```

This worker has no way to stop based on its context.

Better:

```
func worker(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            return

        default:
            processNextJob()
        }
    }
}
```

For blocking operations, include the context in the blocking operation itself rather than relying only on a `default` branch.

## Mistake 3: Replacing the request context
Bad:

```
service.Create(context.Background(), input)
```

Better:

```
service.Create(r.Context(), input)
```

## Mistake 4: Assuming cancellation kills a goroutine
It does not.

A goroutine must cooperate:

```
select {
case <-ctx.Done():
    return ctx.Err()
default:
}
```

If a function calls a non-context-aware operation that blocks forever, cancelling the context will not magically interrupt that function.

## Mistake 5: Treating every context error as the same
There are two common errors:

```
context.Canceled
context.DeadlineExceeded
```

- `Canceled`: the operation was explicitly cancelled or its parent was cancelled.
- `DeadlineExceeded`: its deadline expired.

They may require different logging and response handling.

If the client disconnects, there may no longer be a client to receive an error response. Avoid doing unnecessary response-writing work after request cancellation.

# 14. A useful error-mapping strategy
Your backend should distinguish errors based on where they originate.

| Failure                     | Typical handling                                                    |
| --------------------------- | ------------------------------------------------------------------- |
| Malformed JSON              | 400                                                                 |
| Invalid business input      | 422 or 400, according to API convention                             |
| Missing authentication      | 401                                                                 |
| Permission denied           | 403                                                                 |
| Resource not found          | 404                                                                 |
| Database connection failure | 500 or 503, depending on the situation                              |
| Internal dependency timeout | 504 when acting as a gateway/proxy; otherwise API-specific handling |
| Client disconnected         | Stop processing; usually no useful response can be sent             |
| Unexpected panic            | 500 if response is not already committed                            |

One particularly important distinction:

**Do not automatically convert every **`context.DeadlineExceeded`** into HTTP 504.**

504 is primarily a gateway/proxy status indicating that a server acting as a gateway did not receive a timely upstream response.

If your own application operation times out, the appropriate status depends on the API contract and where the timeout occurred.

# 15. Recommended backend project structure
For your Go projects, these concepts can fit into a clean architecture.

```
url-shortener/
│
├── cmd/
│   └── api/
│       └── main.go
│
├── internal/
│   ├── handler/
│   │   ├── url_handler.go
│   │   └── error_response.go
│   │
│   ├── service/
│   │   ├── url_service.go
│   │   └── errors.go
│   │
│   ├── repository/
│   │   └── url_repository.go
│   │
│   ├── middleware/
│   │   ├── request_id.go
│   │   ├── logging.go
│   │   ├── recovery.go
│   │   └── authentication.go
│   │
│   ├── validation/
│   │   └── url_validation.go
│   │
│   └── config/
│       └── config.go
│
└── go.mod
```

A good division of responsibilities:

| Layer      | Responsibility                                            |
| ---------- | --------------------------------------------------------- |
| Handler    | HTTP parsing, validation entry point, response formatting |
| Middleware | Logging, authentication, request IDs, recovery            |
| Service    | Business logic and domain errors                          |
| Repository | Database operations with context propagation              |
| Validation | Input validation rules                                    |
| Main       | Dependency wiring, server lifecycle, graceful shutdown    |

Do not over-engineer this structure for a small project. Add packages when they represent meaningful responsibilities.

# 16. Practical implementation exercises
These are the tasks I recommend completing before moving to database integration.

**Backend reliability checklist**

0/15

Configure ReadHeaderTimeout, ReadTimeout, WriteTimeout and IdleTimeout.

Implement a request-level timeout using context.WithTimeout.

Pass request context from handler to service and repository.

Use ExecContext and QueryContext for database operations.

Use NewRequestWithContext for external API calls.

Implement a worker that stops when its context is cancelled.

Implement SIGTERM handling and graceful HTTP shutdown.

Add a shutdown deadline and force-close fallback.

Limit JSON request bodies using MaxBytesReader.

Reject unknown JSON fields and multiple JSON documents.

Validate required fields, URLs, path parameters and query parameters.

Create a reusable JSON error response format.

Map domain errors using errors.Is and errors.As.

Write tests using httptest for validation and error responses.

Test cancellation and shutdown behavior.

## 17. Official documentation
Keep these references in your Go notes:

- [Go context package](https://pkg.go.dev/context?utm_source=chatgpt.com)
- [Go net/http package](https://pkg.go.dev/net/http?utm_source=chatgpt.com)
- [http.Server](https://pkg.go.dev/net/http?utm_source=chatgpt.com#Server)
- [http.MaxBytesReader](https://pkg.go.dev/net/http?utm_source=chatgpt.com#MaxBytesReader)
- [http.TimeoutHandler](https://pkg.go.dev/net/http?utm_source=chatgpt.com#TimeoutHandler)
- [database/sql](https://pkg.go.dev/database/sql?utm_source=chatgpt.com)
- [Go encoding/json](https://pkg.go.dev/encoding/json?utm_source=chatgpt.com)
- [Go testing/httptest](https://pkg.go.dev/net/http/httptest?utm_source=chatgpt.com)
- [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457?utm_source=chatgpt.com)

## 18. Final mental model
| Concept             | What you should remember                                           |
| ------------------- | ------------------------------------------------------------------ |
| Server timeouts     | Protect connections and server resources                           |
| Request context     | Represents the lifetime of an incoming request                     |
| Cancellation        | Signals that work should stop                                      |
| Deadline            | Defines when work must stop                                        |
| Context propagation | Carries cancellation and deadlines through application layers      |
| Graceful shutdown   | Stops accepting new requests while allowing active work to finish  |
| Input validation    | Ensures incoming data satisfies API and business requirements      |
| Error responses     | Communicate failures consistently without leaking internal details |
