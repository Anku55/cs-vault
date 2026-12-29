# Phase 6 — Graceful HTTP Server Shutdown

**Project:** Go URL Shortener  
**Phase:** 6  
**Domain:** Backend Engineering / Go / HTTP Server Lifecycle  
**Primary objective:** Implement controlled HTTP server startup, signal handling, graceful shutdown, and unexpected server failure handling.

---

# 1. Engineering Objective

A backend server should not simply start listening for HTTP requests and terminate whenever its process receives a termination signal.

It must manage its lifecycle.

Consider a URL shortener receiving requests:

- A client sends `POST /shorten`.
- The server processes the request.
- The service generates a short code.
- PostgreSQL stores the mapping.
- The server sends the response.

Now imagine the application receives a termination signal while processing a request.

An uncontrolled shutdown can interrupt active requests, leave clients with incomplete responses, and terminate the application before resources are properly released.

The objective of graceful shutdown is to allow the server to stop accepting new requests while giving existing requests an opportunity to finish within a defined time limit.

## Engineering goals

1. Explicitly configure the HTTP server.
2. Separate server execution from application lifecycle management.
3. Listen for operating-system termination signals.
4. Handle unexpected server startup/runtime errors.
5. Initiate graceful shutdown.
6. Enforce a shutdown timeout.
7. Force-close connections if graceful shutdown fails.
8. Release database resources.
9. Propagate application errors correctly.

---

# 2. Architecture and Control Flow

## 2.1 Application architecture

The application lifecycle is managed by `main()` and `run()`.

```text
                 main()
                   |
                   v
                 run()
                   |
                   v
          Load database config
                   |
                   v
          Initialize PostgreSQL pool
                   |
                   v
           Initialize application
                   |
                   v
          Create HTTP ServeMux
                   |
                   v
          Configure http.Server
                   |
                   v
          Register OS signals
                   |
                   v
        Start ListenAndServe()
             in goroutine
                   |
                   v
          Main goroutine waits
                   |
              +----+----+
              |         |
              v         v
         OS Signal   Server Error
              |         |
              +----+----+
                   |
                   v
          Initiate Shutdown()
                   |
                   v
        Shutdown with timeout
                   |
             +-----+-----+
             |           |
             v           v
          Success      Failure
             |           |
             |           v
             |       server.Close()
             |           |
             +-----+-----+
                   |
                   v
          Return application
                result
                   |
                   v
          Release DB resources
```

## 2.2 Important architectural decision: separate `main()` and `run()`

Instead of placing all application logic inside `main()`, the implementation uses:

- `main()` for process-level error handling.
- `run()` for application initialization and lifecycle management.

Conceptually:

```go
func main() {
    if err := run(); err != nil {
        log.Printf("Application exited with error: %v", err)
        os.Exit(1)
    }
}
```

### Why?

Go's `main()` function cannot return an error.

Using `run() error` provides:

- Explicit error propagation.
- Better separation of responsibilities.
- Easier testing of application initialization.
- A single place to manage application lifecycle.

One important detail: calling `os.Exit()` skips deferred functions in the calling function. In this implementation, `run()` returns first, so its deferred cleanup executes before `main()` calls `os.Exit()`.

---

# 3. Learning Topic: Go HTTP Server Internals

## 3.1 `http.Server`

Previously, a simple server can be started using:

```go
http.ListenAndServe(":8080", handler)
```

This is convenient, but it hides the server configuration.

For greater control, use an explicit server:

```go
server := &http.Server{
    Addr:         ":8080",
    Handler:      mux,
    ReadTimeout:  10 * time.Second,
    WriteTimeout: 10 * time.Second,
    IdleTimeout:  30 * time.Second,
}
```

### Important fields

| Field | Purpose |
|---|---|
| `Addr` | TCP address on which the server listens |
| `Handler` | HTTP request handler |
| `ReadTimeout` | Maximum time for reading the entire request |
| `WriteTimeout` | Maximum duration for writing the response |
| `IdleTimeout` | Maximum time to wait for the next request on an idle keep-alive connection |

These timeout values are starting configuration choices, not universal production defaults.

### Why server timeouts matter

Without appropriate timeouts, slow clients can occupy server resources for unnecessarily long periods.

However, timeout selection depends on the application.

For example:

- An API with small JSON requests may need relatively short timeouts.
- An API supporting large uploads needs different read-timeout policies.
- Long-running streaming endpoints require special consideration.

---

## 3.2 `http.NewServeMux()`

We explicitly created a router:

```go
mux := http.NewServeMux()

mux.HandleFunc("/shorten", urlHandler.Shorten)
mux.HandleFunc("/", urlHandler.Redirect)
```

Then assigned it to the HTTP server:

```go
Handler: mux,
```

### Why use an explicit multiplexer?

It separates route registration from server configuration.

The router decides which handler receives a request. The HTTP server manages connections, timeouts, and lifecycle.

This is a useful separation of responsibilities.

---

# 4. Learning Topic: Goroutines and Channels

## 4.1 Why start the HTTP server in a goroutine?

`ListenAndServe()` is blocking.

```go
server.ListenAndServe()
```

It normally remains active while the server is accepting requests.

If we execute it directly inside the main goroutine, the main goroutine cannot simultaneously wait for an OS termination signal.

Therefore, the HTTP server runs in a separate goroutine:

```go
serverErr := make(chan error, 1)

go func() {
    log.Printf("Starting server on %s", server.Addr)

    if err := server.ListenAndServe(); err != nil &&
        !errors.Is(err, http.ErrServerClosed) {
        serverErr <- err
    }
}()
```

Now the main goroutine can perform lifecycle coordination.

## 4.2 Buffered channels

We use:

```go
serverErr := make(chan error, 1)
```

This is a buffered channel with capacity one.

Why?

The server goroutine can send an error without immediately blocking if the main goroutine has not yet received it.

This is particularly useful for communicating an unexpected server failure.

### Important distinction

The channel does not make the server concurrent by itself.

The goroutine executes the server. The channel communicates its result to the main goroutine.

## 4.3 `select`

The main goroutine waits for two possible events:

```go
var serveErr error

select {
case sig := <-signalCh:
    log.Printf("Received termination signal: %v", sig)

case serveErr = <-serverErr:
    log.Printf("HTTP server failed: %v", serveErr)
}
```

`select` allows a goroutine to wait on multiple channel operations.

In this application:

- One channel communicates OS termination signals.
- Another communicates unexpected server errors.

Whichever event arrives first determines why the application begins shutdown.

### Concepts to understand deeply

- Goroutines
- Channels
- Buffered versus unbuffered channels
- Blocking and non-blocking communication
- `select`
- Channel ownership
- Goroutine lifecycle
- Race conditions

---

# 5. Learning Topic: Operating-System Signals

## 5.1 What is an OS signal?

An operating-system signal is a notification delivered to a process.

Some important signals:

| Signal | Meaning |
|---|---|
| `SIGINT` | Interrupt, commonly generated by Ctrl+C |
| `SIGTERM` | Request to terminate a process |
| `SIGKILL` | Forcefully terminate a process on supported operating systems |

`SIGKILL` cannot be caught or handled by the application.

## 5.2 Registering signals in Go

```go
signalCh := make(chan os.Signal, 1)

signal.Notify(
    signalCh,
    os.Interrupt,
    syscall.SIGTERM,
)

defer signal.Stop(signalCh)
```

### Understanding each component

`os.Interrupt`:

Handles the interrupt signal, commonly generated when the user presses Ctrl+C.

`syscall.SIGTERM`:

Registers interest in the termination signal where supported.

`signal.Notify()`:

Delivers registered signals to the specified channel instead of allowing their normal default handling.

`signal.Stop()`:

Stops signal delivery to the channel.

### Platform consideration

Signal behavior is operating-system dependent.

In particular, signal support differs between Windows and Unix-like systems. Do not assume that every Unix signal behaves identically on Windows.

---

# 6. Learning Topic: Graceful Shutdown

## 6.1 What does graceful shutdown mean?

Graceful shutdown is a controlled process of stopping an application.

For an HTTP server, the intended behavior is:

1. Stop accepting new connections.
2. Allow active requests to complete.
3. Wait for the active connections to become idle.
4. Return when shutdown completes or the deadline expires.

In Go, this is provided by:

```go
server.Shutdown(ctx)
```

## 6.2 Why not simply use `server.Close()`?

These methods have different semantics.

| `Shutdown()` | `Close()` |
|---|---|
| Graceful shutdown | Immediate connection closure |
| Stops accepting new connections | Closes active connections |
| Waits for active connections to become idle | Does not wait for handlers to finish |
| Supports a deadline through context | No context-based graceful wait |

`Shutdown()` is the normal termination mechanism.

`Close()` is a fallback when graceful shutdown cannot complete.

Important nuance: `Close()` closes active network connections, but it does not forcibly terminate Go handler goroutines. A handler that ignores cancellation may continue executing.

---

## 6.3 Context and shutdown timeout

Implementation:

```go
shutdownCtx, shutdownCancel := context.WithTimeout(
    context.Background(),
    10*time.Second,
)

shutdownErr := server.Shutdown(shutdownCtx)
shutdownCancel()
```

### Why use a context?

A graceful shutdown should not wait indefinitely.

The context provides a deadline.

If active requests do not finish within the allowed time, `Shutdown()` returns an error.

### Why call `shutdownCancel()`?

It releases resources associated with the context.

It is good practice to call the cancellation function when the operation is complete.

### Why not use `context.Background()` directly?

Because it does not impose a deadline.

For production systems, shutdown should generally have an explicit time budget.

---

# 7. Learning Topic: Error Handling and Error Wrapping

## 7.1 Understanding `http.ErrServerClosed`

When a server is intentionally shut down, `ListenAndServe()` returns:

```go
http.ErrServerClosed
```

This is expected behavior.

It should not be treated as an unexpected application failure.

Therefore:

```go
if err := server.ListenAndServe(); err != nil &&
    !errors.Is(err, http.ErrServerClosed) {
    serverErr <- err
}
```

We use:

```go
errors.Is()
```

rather than direct equality because Go supports error wrapping.

## 7.2 Error wrapping

Example:

```go
return fmt.Errorf(
    "HTTP server failed: %w",
    serveErr,
)
```

The `%w` verb wraps the original error.

This preserves the underlying error for further inspection.

### Why does this matter?

A backend application often has several architectural layers.

For example:

```text
HTTP Handler
     |
     v
Service
     |
     v
Storage
     |
     v
PostgreSQL
```

Errors should retain enough information to understand where and why something failed.

Good error wrapping provides context without losing the original error.

---

# 8. Learning Topic: Database Resource Lifecycle

Our application initializes the PostgreSQL connection pool before starting the HTTP server.

```go
pool, err := storage.NewPostgresPool(initCtx, dbCfg.URL)
if err != nil {
    return fmt.Errorf(
        "failed to initialize postgres pool: %w",
        err,
    )
}

defer pool.Close()
```

### Why defer database cleanup?

The connection pool is an application-level resource.

It should be closed when the application exits.

Because `pool.Close()` is deferred inside `run()`, it executes when `run()` returns.

This means:

```text
Application starts
       |
       v
PostgreSQL pool initialized
       |
       v
HTTP server runs
       |
       v
Shutdown initiated
       |
       v
run() returns
       |
       v
Database pool closes
```

This introduces an important backend engineering concept:

**Resource ownership and lifecycle management.**

Every long-lived resource should have a clearly defined owner and cleanup path.

Examples:

- Database connection pools
- Message broker connections
- Background workers
- File handles
- Network listeners
- Cache connections

---

# 9. Architectural Decisions and Trade-offs

## Decision 1 — Use an explicit `http.Server`

**Decision:** Use `http.Server` instead of relying only on `http.ListenAndServe()`.

**Reason:**
- Explicit timeout configuration.
- Direct lifecycle control.
- Access to `Shutdown()` and `Close()`.

**Trade-off:**

More configuration and lifecycle code must be maintained.

**Engineering principle:**

Use abstractions that expose the control required by the application.

---

## Decision 2 — Separate `main()` and `run()`

**Decision:** Place application execution inside `run() error`.

**Reason:**
- Centralized lifecycle management.
- Explicit error propagation.
- Cleaner process-level entry point.

**Trade-off:**

Introduces another function and a small amount of additional structure.

---

## Decision 3 — Run HTTP serving in a goroutine

**Decision:** Execute `ListenAndServe()` in a separate goroutine.

**Reason:**

The main goroutine must remain available to coordinate termination signals and server errors.

**Trade-off:**

Requires communication and synchronization through channels.

---

## Decision 4 — Use a buffered error channel

**Decision:**

```go
serverErr := make(chan error, 1)
```

**Reason:**

Allows the server goroutine to communicate an error without requiring the receiver to be scheduled at exactly the same moment.

**Trade-off:**

The channel is designed for a single server error. It is not a general-purpose error event stream.

---

## Decision 5 — Use a bounded graceful shutdown

**Decision:** Set a 10-second shutdown timeout.

**Reason:**

The application should not wait forever for active requests.

**Trade-off:**

Long-running requests may not complete within the configured deadline.

The timeout should eventually be chosen according to actual request characteristics and deployment termination budgets.

---

## Decision 6 — Keep forced connection closure as a fallback

**Decision:** Use `server.Close()` when graceful shutdown fails.

**Reason:**

The process should attempt to stop remaining connections instead of waiting indefinitely.

**Trade-off:**

Some client requests may be interrupted, and handler goroutines are not forcibly killed.

---

# 10. Important Design Improvement to Revisit

One detail deserves another review in the shutdown error path.

If `server.Shutdown()` fails but `server.Close()` succeeds, the application should still report that graceful shutdown timed out.

Why?

Because forced connection closure succeeding does not mean graceful shutdown succeeded.

A desirable error-handling structure is:

```go
if shutdownErr != nil {
    log.Printf("Graceful shutdown failed: %v", shutdownErr)

    if closeErr := server.Close(); closeErr != nil {
        return fmt.Errorf(
            "graceful shutdown failed: %v; forced close failed: %w",
            shutdownErr,
            closeErr,
        )
    }

    return fmt.Errorf(
        "graceful shutdown timed out: %w",
        shutdownErr,
    )
}
```

This is a follow-up code-review improvement to verify against the committed implementation.

---

# 11. Testing and Verification

We tested the application at both the HTTP level and the process lifecycle level.

## 11.1 Normal startup and shutdown

Command:

```powershell
go run ./cmd/server
```

Then press Ctrl+C.

Observed output:

```text
Starting server on :8080
Received termination signal: interrupt
Initiating graceful HTTP shutdown...
HTTP server stopped successfully
```

**What this verified:**

- Server startup.
- Signal delivery.
- Main goroutine coordination.
- Graceful shutdown path.

## 11.2 POST endpoint

Request:

```powershell
$body = @{
    url = "https://google.com"
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://localhost:8080/shorten" `
    -Method POST `
    -ContentType "application/json" `
    -Body $body
```

Observed response:

```text
short_url
---------
http://localhost:8080/j6KeGL
```

**What this verified:**

- HTTP request routing.
- Handler execution.
- Service and storage integration.
- Successful short URL generation and persistence.

## 11.3 Redirect endpoint

Request:

```powershell
curl.exe -i http://localhost:8080/j6KeGL
```

Observed response:

```http
HTTP/1.1 302 Found
Content-Type: text/html; charset=utf-8
Location: https://google.com
```

**What this verified:**

- Short-code lookup.
- PostgreSQL retrieval.
- HTTP redirect response.
- Correct `Location` header.

## 11.4 Port-conflict test

We deliberately occupied port 8080 using a temporary TCP listener.

The application then attempted to start.

Observed output:

```text
Starting server on :8080
HTTP server failed: listen tcp :8080: bind: Only one usage of each socket address ...
Initiating graceful HTTP shutdown...
Application exited with error: HTTP server failed: ...
exit status 1
```

**What this verified:**

- Listener startup error detection.
- Error communication through `serverErr`.
- Main goroutine receiving server errors.
- Shutdown initiation after startup failure.
- Error propagation through `run()`.
- Nonzero process exit.

This is an important failure-path test, not just a successful-startup test.

## 11.5 Full test suite

Command:

```powershell
go test ./...
```

Result:

```text
? github.com/Anku55/url-shortener/cmd/server [no test files]
? github.com/Anku55/url-shortener/internal/config [no test files]
? github.com/Anku55/url-shortener/internal/domain [no test files]
ok github.com/Anku55/url-shortener/internal/handler
ok github.com/Anku55/url-shortener/internal/service
ok github.com/Anku55/url-shortener/internal/storage
```

Result: PASS.

## 11.6 Race detector

Command:

```powershell
go test -race ./...
```

Observed environment error:

```text
# runtime/cgo
cc1.exe: sorry, unimplemented: 64-bit mode not compiled in
```

This is a C compiler/toolchain limitation.

It does not establish that the application has a data race, nor does it establish that the application is race-free.

**Future task:** Configure a compatible 64-bit C compiler and rerun the race detector.

## 11.7 Build verification

Command:

```powershell
go build ./cmd/server
```

Result: PASS.

---

# 12. Further Practice Tasks

These tasks are intended to deepen understanding beyond the implementation.

## Level 1 — Go concurrency fundamentals

1. Implement a program with two goroutines sending messages to a shared channel.
2. Use `select` to wait on multiple channels.
3. Demonstrate the difference between buffered and unbuffered channels.
4. Create a goroutine that exits when its context is canceled.
5. Implement a worker that sends an error to the main goroutine.
6. Demonstrate what happens when a goroutine blocks forever on a channel.
7. Use `sync.WaitGroup` to coordinate several goroutines.

## Level 2 — HTTP server lifecycle

1. Write a small HTTP server using `http.Server`.
2. Configure read, write, and idle timeouts.
3. Add a health endpoint.
4. Start the server in a goroutine.
5. Handle Ctrl+C using `signal.Notify`.
6. Implement graceful shutdown with a context deadline.
7. Test what happens when the port is already occupied.
8. Compare `Shutdown()` and `Close()` experimentally.

## Level 3 — Advanced shutdown scenarios

1. Create a handler that deliberately takes five seconds to complete.
2. Send a request to that handler.
3. Trigger shutdown while the request is running.
4. Verify whether the request finishes before shutdown returns.
5. Reduce the shutdown timeout below the handler duration.
6. Observe what happens when the timeout expires.
7. Make the handler observe `r.Context().Done()`.
8. Compare a handler that respects cancellation with one that ignores it.

## Level 4 — Production-oriented improvements

1. Implement `/healthz` and `/readyz`.
2. Separate liveness from readiness.
3. Stop accepting new work before shutting down background workers.
4. Introduce a shared application lifecycle context.
5. Implement shutdown for PostgreSQL and other external dependencies.
6. Add structured logging for lifecycle transitions.
7. Add tests for shutdown behavior.
8. Test startup failure and cleanup behavior.

---

# 13. Interview Questions

### Fundamentals

1. What is graceful shutdown?
2. Why is `ListenAndServe()` blocking?
3. Why did we execute it in a goroutine?
4. What is the difference between a goroutine and an operating-system thread?
5. What is the difference between buffered and unbuffered channels?
6. What does `select` do in Go?
7. What is `signal.Notify()`?
8. Why is `signal.Stop()` necessary?

### HTTP and networking

9. What happens internally when `ListenAndServe()` starts?
10. What happens if the requested TCP port is already occupied?
11. What is the difference between `http.Server.Shutdown()` and `http.Server.Close()`?
12. What happens to active requests during graceful shutdown?
13. Why should an HTTP server have timeouts?
14. What does `http.ErrServerClosed` mean?
15. What happens when a shutdown context expires?

### Context and resource management

16. Why use `context.WithTimeout()`?
17. What is context cancellation?
18. What is the difference between a request context and an application lifecycle context?
19. Why should database pools be closed during application shutdown?
20. Why does `defer` help with resource management?

### Architecture and design

21. Why separate `main()` and `run()`?
22. Why use an error channel for server startup failures?
23. What happens if the server fails before the main goroutine receives a signal?
24. How would you shut down multiple HTTP servers?
25. How would you coordinate HTTP shutdown with background workers?
26. How would you handle shutdown in a distributed service?
27. How would you prevent a deployment from terminating a process before its graceful shutdown finishes?

---

# 14. Production Concepts to Learn Next

The current implementation handles a single HTTP server and a PostgreSQL connection pool.

A production backend may also have:

- Background workers.
- Message queues.
- Kafka consumers.
- Redis connections.
- Scheduled jobs.
- Multiple HTTP servers.
- External API clients.

A more advanced lifecycle architecture might look like:

```text
              Application
                   |
          Lifecycle Manager
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
    HTTP Server  Workers    Consumers
       |           |           |
       v           v           v
    Requests    Jobs       Messages
       |           |           |
       +-----------+-----------+
                   |
                   v
             Shutdown Signal
                   |
                   v
          Stop accepting work
                   |
                   v
          Drain active requests
                   |
                   v
          Stop background workers
                   |
                   v
          Close external resources
                   |
                   v
              Application Exit
```

This is the direction to study when building your future job queue and event streaming engine.

---

# 15. Key Engineering Takeaways

The most important lessons from this phase:

1. An HTTP server has a lifecycle, not just a listening socket.
2. The main goroutine can coordinate application lifecycle while the server runs concurrently.
3. Channels provide a communication mechanism between concurrent components.
4. OS signals are part of application lifecycle management.
5. Graceful shutdown should have a bounded time budget.
6. Forced connection closure is different from graceful shutdown.
7. Resource cleanup must be designed explicitly.
8. Error propagation should preserve the original cause.
9. Failure-path testing is as important as successful-path testing.
10. Production readiness requires thinking about all long-lived components, not just the HTTP server.

**Central engineering principle:**
