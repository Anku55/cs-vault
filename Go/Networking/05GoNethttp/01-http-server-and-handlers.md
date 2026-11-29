# 1. First understand the architecture
Consider a simple API:

```
GET    /users
GET    /users/10
POST   /users
DELETE /users/10
```

When a client sends an HTTP request, Go needs to determine:

1. Which route matches the request?
2. Which function should handle it?
3. How should the response be written?
4. How should the server manage connections and timeouts?

The `net/http` package provides abstractions for these responsibilities.

## Go HTTP server architecture
**HTTP Client**

Browser, Postman, curl, another service

HTTP request

**http.Server**

Manages connections, timeouts, TLS and request serving

**http.Handler**

Common interface for processing HTTP requests

**http.ServeMux**

Matches requests to registered routes

**Handler A**

GET /users

**Handler B**

POST /users

**Handler C**

GET /users/

**Handler D**

DELETE /users/

The central idea is:

`http.Server`** serves requests, **`http.Handler`** processes requests, and **`http.ServeMux`** selects which handler processes a request.**

Let's understand each component.

# 2. **`http.Handler`** — The foundation of Go HTTP servers
This is the most important concept in this entire topic.

## 2.1 What is **`http.Handler`**?
`http.Handler` is an interface provided by Go's `net/http` package.

Its definition is extremely simple:

```
type Handler interface {
    ServeHTTP(ResponseWriter, *Request)
}
```

It has only one method:

```
ServeHTTP(w http.ResponseWriter, r *http.Request)
```

Any type that implements this method automatically satisfies the `http.Handler` interface.

Remember the Go interface concept:

Go uses implicit interface implementation.

You do not need to explicitly declare:

```
implements http.Handler
```

You simply implement the required method.

## 2.2 Understand the two parameters
The `ServeHTTP` method accepts two arguments.

### **A. **`http.ResponseWriter`

```
w http.ResponseWriter
```

This is an interface used to construct and send the HTTP response.

Its simplified definition is:

```
type ResponseWriter interface {
    Header() Header
    Write([]byte) (int, error)
    WriteHeader(statusCode int)
}
```

It gives your handler the ability to:

- Set response headers.
- Set the HTTP status code.
- Write the response body.

Example:

```
func helloHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "text/plain")

    w.WriteHeader(http.StatusOK)

    w.Write([]byte("Hello from Go"))
}
```

Response:

```
HTTP/1.1 200 OK
Content-Type: text/plain

Hello from Go
```

Important details:

`Header()`

Returns the response header map.

```
w.Header().Set("Content-Type", "application/json")
w.Header().Set("Cache-Control", "no-store")
```

`WriteHeader()`

Sets the HTTP status code.

```
w.WriteHeader(http.StatusCreated)
```

`Write()`

Writes response body bytes.

```
w.Write([]byte(`{"message":"User created"}`))
```

### Important: Response commitment
Suppose you write:

```
func handler(w http.ResponseWriter, r *http.Request) {
    w.Write([]byte("Hello"))
    w.WriteHeader(http.StatusCreated)
}
```

This is incorrect.

Why?

The first `Write()` implicitly commits the response with status `200 OK`.

The later `WriteHeader(201)` cannot change the already-committed status.

Correct implementation:

```
func handler(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusCreated)
    w.Write([]byte("Hello"))
}
```

The general order is:

1. Set headers.
2. Write status code.
3. Write response body.

If you never explicitly call `WriteHeader`, the first `Write()` normally commits `200 OK`.

### **B. **`*http.Request`

```
r *http.Request
```

This represents the incoming HTTP request.

It contains information such as:

| Field           | Purpose                  |
| --------------- | ------------------------ |
| `r.Method`      | HTTP method              |
| `r.URL`         | Requested URL            |
| `r.Header`      | Request headers          |
| `r.Body`        | Request body             |
| `r.Host`        | Request host             |
| `r.RemoteAddr`  | Remote network address   |
| `r.Context()`   | Request-scoped context   |
| `r.PathValue()` | Extracted path parameter |

Example:

```
func handler(w http.ResponseWriter, r *http.Request) {
    fmt.Println("Method:", r.Method)
    fmt.Println("URL:", r.URL.Path)
    fmt.Println("Host:", r.Host)

    w.Write([]byte("Request received"))
}
```

If a client sends:

```
GET /users/42 HTTP/1.1
Host: localhost:8080
```

Your handler can inspect:

```
Method: GET
URL: /users/42
Host: localhost:8080
```

## 2.3 Implementing **`http.Handler`** yourself
Now let's create a custom type that implements the interface.

```
package main

import (
    "fmt"
    "net/http"
)

type HelloHandler struct{}

func (h HelloHandler) ServeHTTP(
    w http.ResponseWriter,
    r *http.Request,
) {
    fmt.Fprintln(w, "Hello from custom Handler")
}

func main() {
    handler := HelloHandler{}

    http.ListenAndServe(":8080", handler)
}
```

Notice:

```
type HelloHandler struct{}
```

We created a custom type.

Then:

```
func (h HelloHandler) ServeHTTP(
    w http.ResponseWriter,
    r *http.Request,
)
```

We implemented the required method.

Therefore, `HelloHandler` satisfies `http.Handler`.

And this works:

```
http.ListenAndServe(":8080", handler)
```

Why?

Because the second argument of `ListenAndServe` expects an `http.Handler`.

Our custom type implements that interface.

## 2.4 Why does Go use an interface instead of accepting only functions?
This is an important design decision.

Imagine Go only allowed ordinary functions as HTTP handlers.

You could process requests, but it would be less convenient to encapsulate dependencies and state in reusable handler types.

With `http.Handler`, you can create structured handlers.

Example:

```
type UserHandler struct {
    // Dependencies
    service *UserService
}

func (h *UserHandler) ServeHTTP(
    w http.ResponseWriter,
    r *http.Request,
) {
    users := h.service.GetUsers()

    json.NewEncoder(w).Encode(users)
}
```

Now the handler has access to `UserService`.

This is useful because production backend handlers often need:

- Service dependencies.
- Repository dependencies.
- Logger.
- Configuration.
- Metrics.
- Other application-level dependencies.

You can inject them through struct fields.

**Key takeaway:** `http.Handler` is an abstraction that allows functions and custom types to be used uniformly to process HTTP requests.

# 3. **`http.HandlerFunc`** — Turning a function into a Handler
Now that you understand `http.Handler`, let's understand `http.HandlerFunc`.

## 3.1 The problem
Consider this ordinary function:

```
func hello(
    w http.ResponseWriter,
    r *http.Request,
) {
    w.Write([]byte("Hello"))
}
```

This is just a function.

It does not automatically implement the `http.Handler` interface.

Why?

Because an interface requires a method named `ServeHTTP`.

Our function is named `hello`.

Therefore, this will not work:

```
http.ListenAndServe(":8080", hello)
```

The function does not satisfy `http.Handler`.

## 3.2 What is **`http.HandlerFunc`**?
Go provides a special function type:

```
type HandlerFunc func(ResponseWriter, *Request)
```

It also implements `http.Handler` through a method:

```
func (f HandlerFunc) ServeHTTP(
    w ResponseWriter,
    r *Request,
) {
    f(w, r)
}
```

This is the essential implementation.

Let's understand what is happening.

`HandlerFunc` is a function type.

Go attaches a method to that type.

That method calls the underlying function.

Therefore, a value of type `http.HandlerFunc` satisfies `http.Handler`.

## How HandlerFunc works
**Ordinary function**

`hello(w, r)`

Convert to function type

**http.HandlerFunc**

`http.HandlerFunc(hello)`

Has ServeHTTP method

**http.Handler**

Can be passed wherever an `http.Handler` is expected

## 3.3 Practical example
```
package main

import (
    "net/http"
)

func hello(
    w http.ResponseWriter,
    r *http.Request,
) {
    w.Write([]byte("Hello from HandlerFunc"))
}

func main() {
    handler := http.HandlerFunc(hello)

    http.ListenAndServe(":8080", handler)
}
```

This works because:

```
http.HandlerFunc(hello)
```

converts the function into the named function type `http.HandlerFunc`.

That type has the required `ServeHTTP` method.

## 3.4 Why is HandlerFunc so useful?
Because you can write normal functions and still use them wherever a Handler is expected.

For example:

```
func getUsers(
    w http.ResponseWriter,
    r *http.Request,
) {
    w.Write([]byte("Users"))
}

func createUser(
    w http.ResponseWriter,
    r *http.Request,
) {
    w.Write([]byte("User created"))
}
```

Both can be registered as handlers.

This is one of the reasons Go's HTTP programming model is simple and flexible.

## 3.5 Important distinction: Handler vs HandlerFunc
| `http.Handler`                                | `http.HandlerFunc`                        |
| --------------------------------------------- | ----------------------------------------- |
| Interface                                     | Named function type                       |
| Requires `ServeHTTP` method                   | Already has `ServeHTTP` method            |
| Can be implemented by structs                 | Wraps compatible functions                |
| Useful for structured handlers and middleware | Convenient for ordinary handler functions |
| General abstraction                           | Adapter for functions                     |

Remember this:

`http.HandlerFunc`** is an adapter that allows an ordinary HTTP handler function to satisfy the **`http.Handler`** interface.**

# 4. **`http.ServeMux`** — Go's HTTP Router
Now we understand how individual requests are handled.

But imagine your backend has 50 endpoints.

You cannot manually check every path in one giant handler.

You need a router.

Go provides `http.ServeMux`.

## 4.1 What is ServeMux?
`http.ServeMux` is Go's built-in HTTP request multiplexer.

It implements the `http.Handler` interface.

Its job is to match incoming HTTP requests against registered patterns and dispatch them to the corresponding handlers.

Example:

```
GET    /users
POST   /users
GET    /users/{id}
DELETE /users/{id}
GET    /products
```

The router decides which handler should execute.

## 4.2 Creating a ServeMux
```
mux := http.NewServeMux()
```

This creates a new router.

You can register routes:

```
mux.HandleFunc("GET /users", getUsers)
mux.HandleFunc("POST /users", createUser)
mux.HandleFunc("GET /products", getProducts)
```

Then pass the router to the server:

```
http.ListenAndServe(":8080", mux)
```

Notice something important:

`ServeMux` itself is an `http.Handler`.

How?

Because it implements:

```
func (mux *ServeMux) ServeHTTP(
    w http.ResponseWriter,
    r *http.Request,
)
```

Conceptually, its `ServeHTTP` method performs route matching and dispatch.

This means the server doesn't need to know about every individual endpoint.

It only needs one handler: the router.

## 4.3 How ServeMux dispatches requests
Suppose you registered:

```
mux.HandleFunc("GET /users", getUsers)
mux.HandleFunc("POST /users", createUser)
mux.HandleFunc("GET /products", getProducts)
```

Now a request arrives:

```
GET /users HTTP/1.1
```

The router:

1. Receives the request.
2. Checks registered patterns.
3. Finds `GET /users`.
4. Calls the corresponding handler.
5. The handler generates the response.

Conceptually:

```
func (mux *ServeMux) ServeHTTP(
    w http.ResponseWriter,
    r *http.Request,
) {
    handler := mux.findMatchingHandler(r)
    handler.ServeHTTP(w, r)
}
```

This is pseudocode to explain the idea, not the actual source implementation.

## 4.4 Important: Go 1.22+ ServeMux routing patterns
Go 1.22 introduced enhanced routing patterns.

You can include the HTTP method in the route.

```
mux.HandleFunc("GET /users", getUsers)
mux.HandleFunc("POST /users", createUser)
mux.HandleFunc("DELETE /users/{id}", deleteUser)
```

You can also capture path parameters.

```
mux.HandleFunc("GET /users/{id}", getUser)
```

Inside the handler:

```
func getUser(
    w http.ResponseWriter,
    r *http.Request,
) {
    id := r.PathValue("id")

    w.Write([]byte("User ID: " + id))
}
```

For:

```
GET /users/42
```

The extracted value is:

```
42
```

## 4.5 Path wildcards
Go's enhanced ServeMux supports two important wildcard forms.

### Single-segment wildcard
```
mux.HandleFunc("GET /files/{name}", handler)
```

Matches:

```
/files/report.pdf
/files/image.png
```

Does not match:

```
/files/images/logo.png
```

Because `{name}` matches only one path segment.

### Multi-segment wildcard
```
mux.HandleFunc("GET /files/{path...}", handler)
```

Matches:

```
/files/report.pdf
/files/images/logo.png
/files/a/b/c.txt
```

Inside the handler:

```
path := r.PathValue("path")
```

For:

```
/files/images/logo.png
```

The value is:

```
images/logo.png
```

### **Exact subtree matching with **`{$}`

This is useful when you need to match a collection endpoint but not its children.

```
mux.HandleFunc("GET /users/{$}", listUsers)
```

Matches:

```
/users/
```

It does not match:

```
/users/42
```

## 4.6 Specificity and route conflicts
Go's newer `ServeMux` uses specificity rules.

For example:

```
mux.HandleFunc("GET /users/{id}", getUser)
mux.HandleFunc("GET /users/admin", getAdmin)
```

For:

```
GET /users/admin
```

The literal route is more specific, so `getAdmin` is selected.

However, if two patterns overlap and neither is more specific than the other, registration can panic due to a conflicting pattern.

For example:

```
mux.HandleFunc("GET /users/{id}", handlerA)
mux.HandleFunc("GET /{resource}/admin", handlerB)
```

These patterns overlap at:

```
GET /users/admin
```

Neither is universally more specific than the other.

Therefore, the router considers them conflicting.

**Important:** `ServeMux` pattern matching is more sophisticated than simple string equality.

## 4.7 Method matching and 405 vs 404
Consider:

```
mux.HandleFunc("GET /users", getUsers)
```

Now the client sends:

```
POST /users HTTP/1.1
```

The path exists, but the method does not match.

With Go's modern `ServeMux`, the router can return:

```
HTTP/1.1 405 Method Not Allowed
Allow: GET, HEAD
```

If the path doesn't match any route, it returns:

```
HTTP/1.1 404 Not Found
```

This is useful because `404` and `405` represent different situations.

- `404`: No matching resource route.
- `405`: The route exists, but the HTTP method is unsupported.

# **5. **`Handle`** vs **`HandleFunc`

This is a very common Go interview and practical programming question.

Both methods register handlers with a `ServeMux`, but they accept different types.

## **5.1 **`Handle`

Simplified signature:

```
func (mux *ServeMux) Handle(
    pattern string,
    handler Handler,
)
```

It expects an `http.Handler`.

Example:

```
type UserHandler struct{}

func (h *UserHandler) ServeHTTP(
    w http.ResponseWriter,
    r *http.Request,
) {
    w.Write([]byte("Users"))
}

func main() {
    mux := http.NewServeMux()

    userHandler := &UserHandler{}

    mux.Handle("GET /users", userHandler)

    http.ListenAndServe(":8080", mux)
}
```

Why does this work?

Because `*UserHandler` implements `http.Handler`.

## **5.2 **`HandleFunc`

Simplified signature:

```
func (mux *ServeMux) HandleFunc(
    pattern string,
    handler func(ResponseWriter, *Request),
)
```

It expects a function with the appropriate signature.

Example:

```
func getUsers(
    w http.ResponseWriter,
    r *http.Request,
) {
    w.Write([]byte("Users"))
}

func main() {
    mux := http.NewServeMux()

    mux.HandleFunc("GET /users", getUsers)

    http.ListenAndServe(":8080", mux)
}
```

The router internally adapts the function into an `http.Handler` using `HandlerFunc`.

## 5.3 Internal relationship
Conceptually, `HandleFunc` behaves like:

```
func (mux *ServeMux) HandleFunc(
    pattern string,
    handler func(ResponseWriter, *Request),
) {
    mux.Handle(pattern, HandlerFunc(handler))
}
```

This demonstrates the connection:

```
HandleFunc
    |
    v
HandlerFunc conversion
    |
    v
Handle
    |
    v
Registered http.Handler
```

This is conceptual pseudocode illustrating the relationship.

## 5.4 Complete comparison
| Feature    | `Handle`                                             | `HandleFunc`                       |
| ---------- | ---------------------------------------------------- | ---------------------------------- |
| Accepts    | `http.Handler`                                       | Handler function                   |
| Useful for | Struct-based handlers, middleware, existing handlers | Ordinary functions                 |
| Requires   | Type implementing `ServeHTTP`                        | Correct function signature         |
| Adapter    | Usually not needed                                   | Uses `http.HandlerFunc` internally |
| Example    | `mux.Handle("/", myHandler)`                         | `mux.HandleFunc("/", myFunc)`      |

### When should you use each?
Use `HandleFunc` when your endpoint is a simple function:

```
mux.HandleFunc("GET /health", healthHandler)
```

Use `Handle` when you have a structured handler:

```
mux.Handle("GET /users", userHandler)
```

Also use `Handle` when registering middleware wrappers:

```
mux.Handle("/", loggingMiddleware(mux))
```

Here, `loggingMiddleware` returns an `http.Handler`.

# 6. Middleware — The most important practical application of Handler
Before moving to `http.Server`, understand middleware.

Middleware is one of the most powerful applications of the `http.Handler` interface.

## 6.1 What is middleware?
Middleware is code that wraps an HTTP handler to add behavior before or after the handler executes.

Common middleware:

- Logging.
- Authentication.
- Authorization.
- Request ID generation.
- Rate limiting.
- CORS.
- Panic recovery.
- Metrics.
- Request timing.

Suppose you have 20 endpoints.

You want to log every request.

You could add logging code inside all 20 handlers.

But that duplicates logic.

Instead, create one middleware.

## 6.2 Middleware function structure
A common middleware signature is:

```
func loggingMiddleware(
    next http.Handler,
) http.Handler
```

Understand this carefully.

Input:

```
next http.Handler
```

This is the next handler in the chain.

Output:

```
http.Handler
```

It returns a new handler that wraps the original one.

Example:

```
func loggingMiddleware(
    next http.Handler,
) http.Handler {

    return http.HandlerFunc(func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        start := time.Now()

        log.Println("Request:", r.Method, r.URL.Path)

        next.ServeHTTP(w, r)

        log.Println("Duration:", time.Since(start))
    })
}
```

Let's understand the execution.

```
Incoming Request
       |
       v
Logging Middleware
       |
       | Before
       v
Next Handler
       |
       | Process request
       v
Response
       |
       v
Logging Middleware
       |
       | After
       v
Return
```

The most important line:

```
next.ServeHTTP(w, r)
```

This forwards the request to the next handler.

If you forget this line, the next handler never executes.

## 6.3 Why **`http.HandlerFunc`** is used inside middleware
Look at:

```
return http.HandlerFunc(func(
    w http.ResponseWriter,
    r *http.Request,
) {
    next.ServeHTTP(w, r)
})
```

The anonymous function is converted into `http.HandlerFunc`.

That type implements `http.Handler`.

Therefore, the middleware returns a valid `http.Handler`.

This is exactly where your understanding of `Handler` and `HandlerFunc` becomes useful.

## 6.4 Multiple middleware
Suppose you have:

```
loggingMiddleware
authenticationMiddleware
recoveryMiddleware
```

You can chain them:

```
handler := loggingMiddleware(
    authenticationMiddleware(
        recoveryMiddleware(mux),
    ),
)
```

The execution order is:

```
Request
  |
  v
Logging
  |
  v
Authentication
  |
  v
Recovery
  |
  v
Router
  |
  v
Endpoint
```

The response returns through the middleware chain in reverse order.

A useful convention is to implement a helper to avoid deeply nested calls:

```
func chain(
    handler http.Handler,
    middlewares ...func(http.Handler) http.Handler,
) http.Handler {
    for i := len(middlewares) - 1; i >= 0; i-- {
        handler = middlewares[i](handler)
    }

    return handler
}
```

Usage:

```
handler := chain(
    mux,
    loggingMiddleware,
    authenticationMiddleware,
    recoveryMiddleware,
)
```

The first middleware listed is the outermost middleware.

This ordering matters. For example, recovery should generally wrap the handlers whose panics you want it to catch.

# 7. **`http.Server`** — The actual HTTP server
Now let's move to the server itself.

Until now, we have discussed how to process requests.

But who accepts network connections?

Who manages TCP connections?

Who manages timeouts?

Who performs TLS handshakes?

That is the responsibility of `http.Server` together with Go's networking and TLS implementations.

## 7.1 What is **`http.Server`**?
`http.Server` is a struct provided by `net/http`.

Simplified structure:

```
type Server struct {
    Addr              string
    Handler           Handler
    ReadTimeout       time.Duration
    ReadHeaderTimeout time.Duration
    WriteTimeout      time.Duration
    IdleTimeout       time.Duration
    MaxHeaderBytes    int
}
```

This is a simplified representation of some important fields, not the complete source definition.

The server manages:

- Network listener.
- Incoming connections.
- HTTP request processing.
- Handler execution.
- Connection lifecycle.
- Timeouts.
- TLS support through its serving methods.

## 7.2 The simplest server
```
http.ListenAndServe(":8080", nil)
```

This is a convenience function.

It creates an HTTP server internally and starts listening.

The `nil` handler means Go uses `http.DefaultServeMux`.

Equivalent in concept:

```
server := &http.Server{
    Addr:    ":8080",
    Handler: http.DefaultServeMux,
}

server.ListenAndServe()
```

The second version makes the server structure more explicit.

## 7.3 Using a custom ServeMux
```
package main

import (
    "fmt"
    "log"
    "net/http"
)

func main() {
    mux := http.NewServeMux()

    mux.HandleFunc("GET /health", func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        fmt.Fprintln(w, "OK")
    })

    server := &http.Server{
        Addr:    ":8080",
        Handler: mux,
    }

    log.Fatal(server.ListenAndServe())
}
```

The important field:

```
Handler: mux
```

Why can `mux` be assigned to `Handler`?

Because `*http.ServeMux` implements `http.Handler`.

This is another example of interface-based design.

## 7.4 Important **`http.Server`** fields
Let's understand the production-relevant fields.

| Field               | Purpose                                                         |
| ------------------- | --------------------------------------------------------------- |
| `Addr`              | TCP address to listen on                                        |
| `Handler`           | Root HTTP handler                                               |
| `ReadTimeout`       | Maximum time for reading the entire request, including body     |
| `ReadHeaderTimeout` | Maximum time to read request headers                            |
| `WriteTimeout`      | Maximum duration allowed for writing a response                 |
| `IdleTimeout`       | Maximum time to wait for the next request on an idle connection |
| `MaxHeaderBytes`    | Maximum size of request headers                                 |

### A. Addr
```
Addr: ":8080"
```

This tells the server to listen on port `8080` on the available local interfaces.

Other examples:

```
Addr: "localhost:8080"
Addr: "127.0.0.1:8080"
Addr: ":443"
```

`localhost:8080` and `:8080` do not have identical network exposure.

- `localhost:8080` binds to a loopback interface.
- `:8080` generally listens on all available local interfaces.

### B. Handler
```
Handler: mux
```

This is the root handler.

Every incoming HTTP request is dispatched through it.

If it is nil, the server uses `http.DefaultServeMux`.

For larger applications, prefer a custom mux rather than relying on the global default mux.

### C. ReadTimeout
```
ReadTimeout: 15 * time.Second
```

Controls the maximum duration for reading the entire request, including its body.

Why is this important?

Imagine a client connects but sends data extremely slowly.

Without appropriate limits, connections may remain occupied for too long.

Read timeouts help protect the server against slow clients.

### D. ReadHeaderTimeout
```
ReadHeaderTimeout: 5 * time.Second
```

This limits how long the server waits to read the request headers.

It is especially useful for reducing exposure to slow-header attacks.

It is often a good default to configure explicitly.

### E. WriteTimeout
```
WriteTimeout: 30 * time.Second
```

Controls the maximum duration before timing out response writes.

Be careful: this is not a universal per-handler execution timeout.

For example, a handler may be doing a database operation. A write timeout is not a substitute for a context deadline on that database operation.

For streaming endpoints and long-lived connections, timeout configuration needs additional consideration.

### F. IdleTimeout
```
IdleTimeout: 60 * time.Second
```

Controls how long an idle keep-alive connection can remain open waiting for another request.

This is important for connection management.

### G. MaxHeaderBytes
```
MaxHeaderBytes: 1 << 20
```

This sets the maximum size of request headers to approximately 1 MiB.

It limits header memory consumption.

It does not limit request body size.

For request bodies, use mechanisms such as:

```
r.Body = http.MaxBytesReader(w, r.Body, 1<<20)
```

# **8. **`ListenAndServe`** vs **`ListenAndServeTLS`

Go provides two common methods.

## 8.1 ListenAndServe
```
server.ListenAndServe()
```

This starts an HTTP server on the configured address.

Example:

```
server := &http.Server{
    Addr:    ":8080",
    Handler: mux,
}

err := server.ListenAndServe()
if err != nil {
    log.Fatal(err)
}
```

It listens for ordinary HTTP connections.

## 8.2 ListenAndServeTLS
```
server.ListenAndServeTLS(
    "server.crt",
    "server.key",
)
```

This starts an HTTPS server.

It loads the certificate and private key, performs TLS handshakes and serves HTTP over TLS.

Example:

```
server := &http.Server{
    Addr:    ":443",
    Handler: mux,
}

err := server.ListenAndServeTLS(
    "server.crt",
    "server.key",
)
if err != nil {
    log.Fatal(err)
}
```

In production, you might terminate TLS at a reverse proxy instead.

# 9. Graceful Shutdown — Important for production Go servers
This is something you should learn early.

Suppose your Go backend is running in production.

A deployment happens, and the old server instance needs to stop.

What happens if you simply kill the process?

Some requests may be interrupted.

Clients may receive errors.

Database operations may be interrupted.

A better approach is graceful shutdown.

## 9.1 What is graceful shutdown?
Graceful shutdown means:

1. Stop accepting new connections.
2. Allow active requests to finish.
3. Close idle connections.
4. Stop the server within a configured deadline.

Go provides:

```
server.Shutdown(ctx)
```

It gracefully shuts down the HTTP server.

## 9.2 Practical implementation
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
        log.Println("Server starting on :8080")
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
            log.Fatal(err)
        }
        return
    }

    ctx, cancel := context.WithTimeout(
        context.Background(),
        10*time.Second,
    )
    defer cancel()

    if err := server.Shutdown(ctx); err != nil {
        log.Println("Graceful shutdown failed:", err)
        server.Close()
    }

    log.Println("Server stopped")
}
```

### Understand the important parts
**Why start the server in a goroutine?**

```
go func() {
    serverErr <- server.ListenAndServe()
}()
```

`ListenAndServe()` blocks while serving requests.

We run it in a goroutine so the main goroutine can wait for OS termination signals.

**Why listen for SIGTERM?**

Container orchestrators and process managers commonly use `SIGTERM` to ask an application to stop.

**Why use a timeout context?**

```
context.WithTimeout(
    context.Background(),
    10*time.Second,
)
```

We don't want shutdown to wait indefinitely.

**Why check **`http.ErrServerClosed`**?**

When `Shutdown()` successfully shuts down the server, `ListenAndServe()` returns `http.ErrServerClosed`.

This is an expected shutdown result, not an unexpected server failure.

**Important limitation:** `Shutdown` waits for ordinary active HTTP requests to finish, but it does not automatically manage every kind of long-lived connection, such as hijacked connections. WebSockets and other hijacked connections need separate lifecycle management. Also, shutdown of your HTTP server does not automatically close your application's database pools or other dependencies.

# 10. Complete example: A structured Go HTTP server
Now let's combine everything.

We will create a small user API using:

- `http.Handler`.
- `http.HandlerFunc`.
- `http.ServeMux`.
- `Handle` and `HandleFunc`.
- Middleware.
- `http.Server`.
- Graceful shutdown.

```

package main

import (
	"context"
	"encoding/json"
	"errors"
	"log"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"
)

type User struct {
	ID   string `json:"id"`
	Name string `json:"name"`
}

type UserHandler struct{}

func (h *UserHandler) GetUsers(
	w http.ResponseWriter,
	r *http.Request,
) {
	users := []User{
		{ID: "1", Name: "Alice"},
		{ID: "2", Name: "Bob"},
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(users)
}

func (h *UserHandler) GetUser(
	w http.ResponseWriter,
	r *http.Request,
) {
	id := r.PathValue("id")

	user := User{
		ID:   id,
		Name: "Alice",
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(user)
}

func healthHandler(
	w http.ResponseWriter,
	r *http.Request,
) {
	w.Write([]byte("OK"))
}

func loggingMiddleware(
	next http.Handler,
) http.Handler {
	return http.HandlerFunc(func(
		w http.ResponseWriter,
		r *http.Request,
	) {
		start := time.Now()

		log.Printf("%s %s", r.Method, r.URL.Path)

		next.ServeHTTP(w, r)

		log.Printf("Completed in %v", time.Since(start))
	})
}

func main() {
	mux := http.NewServeMux()

	userHandler := &UserHandler{}

	// Handle: accepts an http.Handler.
	mux.Handle(
		"GET /users",
		http.HandlerFunc(userHandler.GetUsers),
	)

	// HandleFunc: accepts a handler function.
	mux.HandleFunc(
		"GET /users/{id}",
		userHandler.GetUser,
	)

	mux.HandleFunc(
		"GET /health",
		healthHandler,
	)

	// Wrap the router with middleware.
	rootHandler := loggingMiddleware(mux)

	server := &http.Server{
		Addr:              ":8080",
		Handler:           rootHandler,
		ReadHeaderTimeout: 5 * time.Second,
		IdleTimeout:       60 * time.Second,
	}

	serverErr := make(chan error, 1)

	go func() {
		log.Println("Server running on :8080")
		serverErr <- server.ListenAndServe()
	}()

	stop := make(chan os.Signal, 1)
	signal.Notify(stop, os.Interrupt, syscall.SIGTERM)
	defer signal.Stop(stop)

	select {
	case sig := <-stop:
		log.Println("Shutdown signal:", sig)

	case err := <-serverErr:
		if !errors.Is(err, http.ErrServerClosed) {
			log.Fatal(err)
		}
		return
	}

	ctx, cancel := context.WithTimeout(
		context.Background(),
		10*time.Second,
	)
	defer cancel()

	if err := server.Shutdown(ctx); err != nil {
		log.Printf("Shutdown error: %v", err)
		server.Close()
	}
}

```

Try these requests:

```
curl http://localhost:8080/health
```

```
curl http://localhost:8080/users
```

```
curl http://localhost:8080/users/42
```

Expected behavior:

| Endpoint        | Handler                |
| --------------- | ---------------------- |
| `GET /health`   | `healthHandler`        |
| `GET /users`    | `UserHandler.GetUsers` |
| `GET /users/42` | `UserHandler.GetUser`  |

Notice that we used both `Handle` and `HandleFunc`.

For the first route, we explicitly converted the method value:

```
http.HandlerFunc(userHandler.GetUsers)
```

For the second, `HandleFunc` accepts the method value directly.

Both are valid.

# 11. How should you structure handlers in a real Go backend?
For your URL shortener and job queue projects, avoid putting all business logic inside HTTP handlers.

A useful architecture is:

## Recommended backend architecture
**HTTP Layer**

ServeMux · Handler · Middleware

**Service Layer**

Business logic · Validation · Use cases

**Repository Layer**

Database operations · Persistence

**Infrastructure**

PostgreSQL · Redis · External services

Example project structure:

```
url-shortener/
│
├── cmd/
│   └── api/
│       └── main.go
│
├── internal/
│   ├── handler/
│   │   └── url_handler.go
│   │
│   ├── service/
│   │   └── url_service.go
│   │
│   ├── repository/
│   │   └── url_repository.go
│   │
│   ├── middleware/
│   │   ├── logging.go
│   │   ├── recovery.go
│   │   └── authentication.go
│   │
│   └── config/
│       └── config.go
│
└── go.mod
```

A handler should primarily:

1. Read the HTTP request.
2. Validate and parse input.
3. Call the service layer.
4. Convert the result into an HTTP response.

It should not contain complicated business logic or database implementation details.

Example:

```
type URLHandler struct {
    service *URLService
}

func (h *URLHandler) CreateURL(
    w http.ResponseWriter,
    r *http.Request,
) {
    var req CreateURLRequest

    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        http.Error(
            w,
            "Invalid JSON",
            http.StatusBadRequest,
        )
        return
    }

    result, err := h.service.Create(r.Context(), req)
    if err != nil {
        http.Error(
            w,
            "Unable to create URL",
            http.StatusInternalServerError,
        )
        return
    }

    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusCreated)
    json.NewEncoder(w).Encode(result)
}
```

This keeps HTTP concerns separate from business logic.

# 12. Common mistakes to avoid
| Mistake                                                        | Correct approach                                                |
| -------------------------------------------------------------- | --------------------------------------------------------------- |
| Passing an ordinary function directly to `ListenAndServe`      | Convert it to `http.HandlerFunc`                                |
| Thinking `HandlerFunc` and `Handler` are the same kind of type | One is a named function type; the other is an interface         |
| Thinking `ServeMux` is the HTTP server                         | It is a router that implements `Handler`                        |
| Using global `DefaultServeMux` everywhere                      | Prefer a custom mux for explicit application composition        |
| Putting all business logic in handlers                         | Delegate to service and repository layers                       |
| Writing response body before status                            | Set status and headers before writing the body                  |
| Forgetting `next.ServeHTTP(w, r)` in middleware                | Forward the request to the next handler                         |
| Ignoring timeouts                                              | Configure server and downstream-operation timeouts              |
| Using `log.Fatal` in a server goroutine                        | Return errors to the main goroutine or handle them deliberately |
| Assuming `Shutdown` kills every connection type                | Manage hijacked and long-lived connections separately           |

# 13. Interview questions and conceptual checks
Try answering these without looking at the explanations.

**Knowledge check**

0/6 answered

**1. What is the only method required to implement http.Handler?**

Handle()

ServeHTTP()

ListenAndServe()

HandlerFunc()

**2. Why does http.HandlerFunc implement http.Handler?**

It embeds ServeMux

It has a ServeHTTP method that calls the underlying function

It starts a server

It implements ResponseWriter

**3. What does http.ServeMux implement?**

http.Server

http.ResponseWriter

http.Handler

net.Listener

**4. What is the difference between Handle and HandleFunc?**

Handle accepts a Handler; HandleFunc accepts a handler function

Handle starts a server

HandleFunc only supports GET

There is no difference

**5. What is the purpose of next.ServeHTTP(w, r) in middleware?**

Closes the connection

Starts TLS

Passes the request to the next handler

Registers a route

**6. What does Server.Shutdown(ctx) do?**

Immediately kills all goroutines

Gracefully stops serving and waits for active ordinary requests until completion or context expiry

Only closes the database

Restarts the server

Check answers

#
