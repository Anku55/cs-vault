# 1. What is middleware?
Middleware is a function that receives an HTTP handler and returns another HTTP handler.

The common Go middleware signature is:

```
func middleware(next http.Handler) http.Handler
```

Understand each part:

| Component             | Meaning                              |
| --------------------- | ------------------------------------ |
| `middleware`          | Your middleware function             |
| `next`                | The handler that should execute next |
| `http.Handler` input  | The handler being wrapped            |
| `http.Handler` output | The new wrapped handler              |

The key idea is that middleware doesn't replace the original handler. It wraps it.

## 1.1 Visualizing middleware
Suppose you have a normal handler:

```
func helloHandler(
    w http.ResponseWriter,
    r *http.Request,
) {
    w.Write([]byte("Hello"))
}
```

Now you want logging.

Instead of modifying `helloHandler`, create:

```
func loggingMiddleware(
    next http.Handler,
) http.Handler {

    return http.HandlerFunc(func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        log.Println("Request received")

        next.ServeHTTP(w, r)

        log.Println("Request completed")
    })
}
```

The resulting execution:

## Middleware execution flow
**Incoming HTTP request**

**Logging middleware**

Before: log request details

**Original handler**

Execute business logic

**Logging middleware**

After: log completion and duration

**HTTP response**

Notice that middleware executes code both before and after the next handler.

This is possible because the middleware controls when `next.ServeHTTP()` is called.

## 1.2 Why does middleware return **`http.Handler`**?
Look at:

```
return http.HandlerFunc(func(
    w http.ResponseWriter,
    r *http.Request,
) {
    next.ServeHTTP(w, r)
})
```

An anonymous function is converted into `http.HandlerFunc`.

Since `http.HandlerFunc` implements `http.Handler`, the middleware returns a valid handler.

This is the same interface-adapter mechanism you learned previously.

## 1.3 A critical concept: Middleware is composable
Consider:

```
handler := loggingMiddleware(
    authenticationMiddleware(
        mux,
    ),
)
```

Here:

- `mux` is the original router.
- Authentication wraps the router.
- Logging wraps authentication.

Each layer receives the same request and response writer, unless it deliberately substitutes them.

This composability is what makes Go's HTTP architecture powerful.

# 2. Middleware chaining
In a real backend, you rarely have just one middleware.

You might have:

```
Request ID
    ↓
Logging
    ↓
Recovery
    ↓
Authentication
    ↓
Rate Limiting
    ↓
Router
```

We need a clean way to combine them.

## 2.1 Manual chaining
You can manually nest middleware:

```
handler := requestIDMiddleware(
    loggingMiddleware(
        recoveryMiddleware(
            authenticationMiddleware(mux),
        ),
    ),
)
```

This works, but it becomes difficult to read as middleware grows.

## 2.2 Create a reusable chain function
Let's implement a helper.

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
    requestIDMiddleware,
    loggingMiddleware,
    recoveryMiddleware,
    authenticationMiddleware,
)
```

Why are we iterating backwards?

Because the first middleware should be the outermost layer.

Suppose the list is:

```
A, B, C
```

We want:

```
A(B(C(handler)))
```

The reverse loop constructs this:

1. `C(handler)`
2. `B(C(handler))`
3. `A(B(C(handler)))`

## 2.3 Understanding execution order
For:

```
handler := chain(
    mux,
    requestIDMiddleware,
    loggingMiddleware,
    recoveryMiddleware,
)
```

The request path is:

```
Request
   |
   v
Request ID - Before
   |
   v
Logging - Before
   |
   v
Recovery - Before
   |
   v
Router
   |
   v
Endpoint handler
```

The response path returns through the middleware in reverse order:

```
Endpoint handler
   |
   v
Recovery - After
   |
   v
Logging - After
   |
   v
Request ID - After
   |
   v
Response
```

The response does not literally travel backwards through the network. The middleware call stack simply unwinds in reverse order.

## 2.4 Middleware ordering is important
Consider these two arrangements.

**Arrangement A**

```
loggingMiddleware(
    recoveryMiddleware(mux),
)
```

**Arrangement B**

```
recoveryMiddleware(
    loggingMiddleware(mux),
)
```

In arrangement A, the logger is outside recovery.

If a handler panics, recovery can convert the panic into an HTTP response, and the outer logger can continue after `next.ServeHTTP()` returns.

In arrangement B, recovery wraps the logger too. If the logger itself panics, recovery can catch that panic as well.

In practice, I would generally use recovery near the outside of the chain, with request ID established before logging.

A useful order:

```
handler := chain(
    mux,
    requestIDMiddleware,
    recoveryMiddleware,
    loggingMiddleware,
    authenticationMiddleware,
)
```

The exact order depends on what information each middleware needs and what failures it should catch.

# 3. Logging middleware
Logging is one of the most common middleware use cases.

Every HTTP request should ideally produce useful operational information:

- Request ID.
- HTTP method.
- URL path.
- Response status.
- Response size.
- Request duration.
- Client information, when appropriate.

Example log:

```
time=2026-11-28T10:00:00Z
level=INFO
request_id=abc123
method=GET
path=/api/v1/users
status=200
bytes=128
duration=2.4ms
```

## 3.1 Basic logging middleware
```
func loggingMiddleware(
    next http.Handler,
) http.Handler {

    return http.HandlerFunc(func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        start := time.Now()

        log.Printf(
            "Started %s %s",
            r.Method,
            r.URL.Path,
        )

        next.ServeHTTP(w, r)

        log.Printf(
            "Completed %s %s in %v",
            r.Method,
            r.URL.Path,
            time.Since(start),
        )
    })
}
```

This logs before and after the handler.

But there is a limitation.

**How do we know which status code the handler returned?**

The standard `http.ResponseWriter` interface does not expose a method to retrieve the final response status.

We need to wrap it.

This leads to one of the most important middleware concepts: ResponseWriter wrapping.

# 4. ResponseWriter wrapping
## 4.1 Why do we need to wrap ResponseWriter?
Remember the interface:

```
type ResponseWriter interface {
    Header() Header
    Write([]byte) (int, error)
    WriteHeader(statusCode int)
}
```

The handler receives this interface:

```
func handler(
    w http.ResponseWriter,
    r *http.Request,
)
```

Suppose we want to know:

- Which status code was written?
- How many bytes were written?
- Was the response committed?
- How many times was `WriteHeader` called?

The standard interface doesn't expose this information.

We can create our own type that implements `http.ResponseWriter` and delegates the actual work to the original writer.

This technique is called a wrapper or decorator.

## 4.2 Implementing a custom ResponseWriter
```
type responseRecorder struct {
    http.ResponseWriter

    statusCode int
    bytes      int
}
```

Notice:

```
http.ResponseWriter
```

We embedded the original interface.

This provides promoted access to its methods, such as `Header()`.

Now we override `WriteHeader` and `Write`.

```
func (rw *responseRecorder) WriteHeader(code int) {
    if rw.statusCode != 0 {
        return
    }

    rw.statusCode = code
    rw.ResponseWriter.WriteHeader(code)
}
```

And:

```
func (rw *responseRecorder) Write(
    b []byte,
) (int, error) {

    if rw.statusCode == 0 {
        rw.WriteHeader(http.StatusOK)
    }

    n, err := rw.ResponseWriter.Write(b)
    rw.bytes += n

    return n, err
}
```

Now the wrapper tracks the response status and number of bytes written.

## 4.3 Why do we use **`statusCode == 0`**?
A new response has not yet been committed.

The wrapper uses zero as its internal "not written yet" marker.

When the first `Write()` happens without an explicit status, HTTP implicitly uses `200 OK`.

Therefore:

```
if rw.statusCode == 0 {
    rw.WriteHeader(http.StatusOK)
}
```

This correctly tracks the implicit status.

## 4.4 Use the wrapper inside logging middleware
```
func loggingMiddleware(
    next http.Handler,
) http.Handler {

    return http.HandlerFunc(func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        start := time.Now()

        rw := &responseRecorder{
            ResponseWriter: w,
        }

        next.ServeHTTP(rw, r)

        status := rw.statusCode
        if status == 0 {
            status = http.StatusOK
        }

        log.Printf(
            "method=%s path=%s status=%d bytes=%d duration=%s",
            r.Method,
            r.URL.Path,
            status,
            rw.bytes,
            time.Since(start),
        )
    })
}
```

Now we can record the actual response information.

## ResponseWriter wrapper architecture
**HTTP handler**

**Custom responseRecorder**

Records status and bytes

**Original ResponseWriter**

Actually writes the HTTP response

## 4.5 Important ResponseWriter limitations
This is where many developers make mistakes.

A wrapper that implements only the three `http.ResponseWriter` methods may not preserve every capability of the original writer.

Some handlers also rely on optional interfaces and newer HTTP capabilities.

Examples include:

- `http.Flusher` — flushes buffered response data.
- `http.Hijacker` — takes over the underlying connection, traditionally used by WebSockets and other protocols.
- `http.Pusher` — HTTP/2 server push.
- `io.ReaderFrom` — optimized copying support.
- `http.ResponseController` — provides access to supported response-control operations.

If your wrapper hides these capabilities, it can break streaming, WebSockets or other specialized handlers.

For simple JSON APIs, a basic recorder may be sufficient. For general-purpose middleware, use a carefully designed wrapper that preserves the required optional interfaces, or use a well-tested middleware implementation.

Also, don't assume that `WriteHeader` is called exactly once by the application. Your wrapper should preserve the underlying writer's behavior as closely as possible.

# 5. Recovery middleware
Now let's discuss panic recovery.

## 5.1 What happens when a handler panics?
Consider:

```
func dangerousHandler(
    w http.ResponseWriter,
    r *http.Request,
) {
    panic("something went wrong")
}
```

A panic starts stack unwinding in the current goroutine.

Deferred functions execute during this process.

If the panic is not recovered, it can terminate the goroutine and may crash the entire Go process depending on where it occurs.

Go's HTTP server has internal panic handling for individual request-serving goroutines, but you should not rely on its default behavior for your API's response format, observability or application-specific recovery policy.

## 5.2 What is **`recover()`**?
Go provides:

```
recover()
```

It captures a panic in the current goroutine, provided it is called directly from a deferred function executing during that panic.

Example:

```
func safeFunction() {
    defer func() {
        if value := recover(); value != nil {
            log.Println("Recovered:", value)
        }
    }()

    panic("unexpected error")
}
```

Output:

```
Recovered: unexpected error
```

Important:

- `recover` must be called directly in a deferred function.
- It only recovers panics in the same goroutine.
- It does not recover ordinary returned errors.
- It does not resume execution at the panic location.
- It does not recover a panic from a different goroutine.

## 5.3 Recovery middleware
```
func recoveryMiddleware(
    next http.Handler,
) http.Handler {

    return http.HandlerFunc(func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        defer func() {
            if value := recover(); value != nil {
                log.Printf(
                    "Panic recovered: %v",
                    value,
                )

                http.Error(
                    w,
                    "Internal Server Error",
                    http.StatusInternalServerError,
                )
            }
        }()

        next.ServeHTTP(w, r)
    })
}
```

Now consider:

```
mux.HandleFunc("GET /panic", func(
    w http.ResponseWriter,
    r *http.Request,
) {
    panic("database connection failure")
})
```

If recovery middleware wraps the mux, the panic is recovered and the server can continue serving other requests.

## 5.4 A critical problem: What if the response was already written?
Consider this handler:

```
func handler(
    w http.ResponseWriter,
    r *http.Request,
) {
    w.Write([]byte("Partial response"))

    panic("something failed")
}
```

The response has already been committed.

The recovery middleware cannot reliably replace it with:

```
HTTP/1.1 500 Internal Server Error
```

The client may already have received part of a `200 OK` response.

Therefore, recovery middleware should not assume that it can always send a fresh 500 response.

A production implementation should distinguish whether the response has already been committed.

If it has, log the panic and allow the connection/response to terminate appropriately rather than attempting to overwrite the response.

## 5.5 Improved recovery middleware
We can use our response recorder to track whether a response has started.

```
func recoveryMiddleware(
    next http.Handler,
) http.Handler {

    return http.HandlerFunc(func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        rw := &responseRecorder{
            ResponseWriter: w,
        }

        defer func() {
            if value := recover(); value != nil {
                log.Printf(
                    "panic=%v method=%s path=%s",
                    value,
                    r.Method,
                    r.URL.Path,
                )

                if rw.statusCode == 0 {
                    http.Error(
                        rw,
                        "Internal Server Error",
                        http.StatusInternalServerError,
                    )
                }
            }
        }()

        next.ServeHTTP(rw, r)
    })
}
```

This is an illustrative version. It still inherits the optional-interface limitations of the simple recorder, and it does not guarantee that a partially written response can be repaired.

**Security note:** Never expose panic values or stack traces in public HTTP responses. Log the necessary diagnostic information internally, with appropriate protection against leaking secrets.

# 6. Request ID middleware
Request IDs are extremely useful in distributed backend systems.

Imagine your service receives 10,000 requests per minute.

One user reports:

"My URL creation request failed."

How do you find the corresponding logs?

Searching only by endpoint and timestamp may be difficult.

A request ID solves this problem.

## 6.1 What is a request ID?
A request ID is a unique identifier assigned to an individual HTTP request.

Example:

```
Request ID: 9f1a7c2e-8d6b-4c31-a7b2-123456789abc
```

It is attached to:

- The incoming request context.
- Application logs.
- The HTTP response header.
- Downstream requests, when appropriate.

Example response:

```
HTTP/1.1 200 OK
X-Request-ID: 9f1a7c2e-8d6b-4c31-a7b2-123456789abc
Content-Type: application/json
```

Now the client can provide that ID when reporting an issue.

## 6.2 Why use context?
Go's `context.Context` is designed to carry request-scoped information, cancellation signals and deadlines across API boundaries.

You can attach the request ID to the request context.

First, define a private key type:

```
type contextKey string

const requestIDKey contextKey = "requestID"
```

Why a custom type instead of a plain string?

Because context keys should avoid collisions between packages.

## 6.3 Generate a request ID
Use `crypto/rand`, not `math/rand`, when generating security-sensitive or hard-to-guess identifiers.

```
func generateRequestID() (string, error) {
    var id [16]byte

    if _, err := rand.Read(id[:]); err != nil {
        return "", err
    }

    return hex.EncodeToString(id[:]), nil
}
```

This generates 128 random bits represented as 32 hexadecimal characters.

Example:

```
f0a8c2d41b7e9a563e2f8c4b1d6a9e70
```

A UUID format is also fine if you use a suitable UUID library or implementation.

## 6.4 Implement request ID middleware
```
func requestIDMiddleware(
    next http.Handler,
) http.Handler {

    return http.HandlerFunc(func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        id, err := generateRequestID()
        if err != nil {
            http.Error(
                w,
                "Internal Server Error",
                http.StatusInternalServerError,
            )
            return
        }

        ctx := context.WithValue(
            r.Context(),
            requestIDKey,
            id,
        )

        r = r.WithContext(ctx)

        w.Header().Set("X-Request-ID", id)

        next.ServeHTTP(w, r)
    })
}
```

Let's understand the important lines.

**Step 1: Generate ID**

```
id, err := generateRequestID()
```

**Step 2: Store it in request context**

```
ctx := context.WithValue(
    r.Context(),
    requestIDKey,
    id,
)
```

**Step 3: Create a request with the updated context**

```
r = r.WithContext(ctx)
```

`WithContext` returns a shallow copy of the request with the new context.

It does not mutate the original request.

**Step 4: Set the response header**

```
w.Header().Set("X-Request-ID", id)
```

**Step 5: Forward the request**

```
next.ServeHTTP(w, r)
```

Now every downstream handler can access the request ID.

## 6.5 Retrieve request ID inside handlers
Create a helper:

```
func getRequestID(r *http.Request) string {
    id, _ := r.Context().Value(requestIDKey).(string)
    return id
}
```

Usage:

```
func getUserHandler(
    w http.ResponseWriter,
    r *http.Request,
) {
    requestID := getRequestID(r)

    log.Printf(
        "Processing request: %s",
        requestID,
    )

    w.Write([]byte("User data"))
}
```

## 6.6 Should you trust a client-provided request ID?
This is an important production consideration.

A client may send:

```
X-Request-ID: abc123
```

You have two choices:

1. Always generate your own ID.
2. Accept an incoming ID after validating it.

For a public API, generating your own internal request ID is the safer default.

For a trusted internal service environment, you may accept a validated upstream trace/request identifier, subject to your tracing and trust policy.

Never blindly trust arbitrary client input as a globally unique internal identifier.

# 7. Authentication middleware
Now we move from observability to security.

Authentication answers:

**Who is making this request?**

Authorization answers:

**Is this authenticated identity allowed to perform this operation?**

These are different responsibilities.

## 7.1 Authentication flow
Suppose your backend has:

```
GET /api/v1/profile
```

This endpoint should only be accessible to authenticated users.

A client sends:

```
GET /api/v1/profile HTTP/1.1
Authorization: Bearer eyJhbGciOi...
```

Your authentication middleware:

1. Reads the Authorization header.
2. Extracts the token.
3. Validates the token.
4. Determines the authenticated identity.
5. Adds the identity to request context.
6. Calls the next handler.

If validation fails, it returns `401 Unauthorized`.

## Authentication middleware flow
**Incoming request**

Authorization: Bearer token

**Authentication middleware**

Extract and validate credentials

**Invalid token**

401

Stop request

**Valid token**

Authenticated

Attach identity to context

**Protected handler**

## 7.2 Start with a simple token-based example
For learning, we will use a fixed token.

This is not a production authentication system. It is intended to demonstrate middleware structure.

```
type UserIdentity struct {
    UserID string
    Role   string
}
```

Define a context key:

```
const userContextKey contextKey = "user"
```

Now implement authentication:

```
func authenticationMiddleware(
    next http.Handler,
) http.Handler {

    return http.HandlerFunc(func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        authHeader := r.Header.Get("Authorization")

        if authHeader == "" {
            http.Error(
                w,
                "Missing authorization",
                http.StatusUnauthorized,
            )
            return
        }

        const prefix = "Bearer "

        if !strings.HasPrefix(authHeader, prefix) {
            http.Error(
                w,
                "Invalid authorization format",
                http.StatusUnauthorized,
            )
            return
        }

        token := strings.TrimPrefix(authHeader, prefix)

        identity, err := validateToken(token)
        if err != nil {
            http.Error(
                w,
                "Invalid or expired token",
                http.StatusUnauthorized,
            )
            return
        }

        ctx := context.WithValue(
            r.Context(),
            userContextKey,
            identity,
        )

        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

The token validation function:

```
func validateToken(token string) (UserIdentity, error) {
    if token != "secret-token" {
        return UserIdentity{}, errors.New("invalid token")
    }

    return UserIdentity{
        UserID: "user-123",
        Role:   "user",
    }, nil
}
```

Again, the fixed token is purely educational. Do not deploy this as real authentication.

## 7.3 Access authenticated identity in a handler
```
func profileHandler(
    w http.ResponseWriter,
    r *http.Request,
) {
    identity, ok := r.Context().
        Value(userContextKey).
        (UserIdentity)

    if !ok {
        http.Error(
            w,
            "Unauthorized",
            http.StatusUnauthorized,
        )
        return
    }

    fmt.Fprintf(
        w,
        "User ID: %s",
        identity.UserID,
    )
}
```

The handler does not need to extract and validate the token again.

That responsibility belongs to the authentication middleware.

## 7.4 Important: Authentication is not authorization
Suppose a user is authenticated:

```
User ID: user-123
Role: user
```

They try to delete another user's URL.

The token is valid, so authentication succeeds.

But the user may not have permission to delete that resource.

This is an authorization decision.

Example:

```
func adminOnlyMiddleware(
    next http.Handler,
) http.Handler {

    return http.HandlerFunc(func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        identity, ok := r.Context().
            Value(userContextKey).
            (UserIdentity)

        if !ok || identity.Role != "admin" {
            http.Error(
                w,
                "Forbidden",
                http.StatusForbidden,
            )
            return
        }

        next.ServeHTTP(w, r)
    })
}
```

Remember:

| Status           | Meaning                                 |
| ---------------- | --------------------------------------- |
| 401 Unauthorized | Authentication is missing or invalid    |
| 403 Forbidden    | Identity is known, but access is denied |

## 7.5 Production token validation
A production system should not use a hardcoded token.

Depending on your architecture, authentication may involve:

- Server-side sessions.
- JWT validation.
- OAuth 2.0 access tokens.
- OpenID Connect identity tokens.
- API keys for service-to-service access.

For JWT authentication, validation must include appropriate checks such as:

- Signature verification.
- An explicitly allowed algorithm.
- Issuer (`iss`).
- Audience (`aud`).
- Expiration (`exp`).
- Not-before (`nbf`), when applicable.
- Key rotation and trusted signing keys.

Do not merely decode a JWT and trust its claims.

A decoded JWT is not necessarily a valid JWT.

Also, do not confuse a JWT with encryption. A typical signed JWT is readable by anyone who has it; signing protects integrity and authenticity, not confidentiality.

# 8. Putting all middleware together
Now let's combine the concepts.

Our middleware stack will include:

1. Request ID.
2. Recovery.
3. Logging.
4. Authentication.

The router will have:

```
GET /health
GET /profile
```

`/health` will be public.

`/profile` will require authentication.

For simplicity, we'll use a demonstration token.

## 8.1 Complete implementation
```

package main

import (
	"context"
	"crypto/rand"
	"encoding/hex"
	"errors"
	"fmt"
	"log"
	"net/http"
	"strings"
	"time"
)

// --------------------------------------------------
// Context keys and identity
// --------------------------------------------------

type contextKey string

const (
	requestIDKey contextKey = "requestID"
	userKey      contextKey = "user"
)

type UserIdentity struct {
	UserID string
	Role   string
}

// --------------------------------------------------
// Request ID
// --------------------------------------------------

func generateRequestID() (string, error) {
	var id [16]byte

	if _, err := rand.Read(id[:]); err != nil {
		return "", err
	}

	return hex.EncodeToString(id[:]), nil
}

func requestIDMiddleware(
	next http.Handler,
) http.Handler {
	return http.HandlerFunc(func(
		w http.ResponseWriter,
		r *http.Request,
	) {
		id, err := generateRequestID()
		if err != nil {
			http.Error(
				w,
				"Internal Server Error",
				http.StatusInternalServerError,
			)
			return
		}

		ctx := context.WithValue(
			r.Context(),
			requestIDKey,
			id,
		)

		w.Header().Set("X-Request-ID", id)

		next.ServeHTTP(w, r.WithContext(ctx))
	})
}

// --------------------------------------------------
// ResponseWriter wrapper
// --------------------------------------------------

type responseRecorder struct {
	http.ResponseWriter
	statusCode int
	bytes      int
}

func (rw *responseRecorder) WriteHeader(code int) {
	if rw.statusCode != 0 {
		return
	}

	rw.statusCode = code
	rw.ResponseWriter.WriteHeader(code)
}

func (rw *responseRecorder) Write(
	b []byte,
) (int, error) {
	if rw.statusCode == 0 {
		rw.WriteHeader(http.StatusOK)
	}

	n, err := rw.ResponseWriter.Write(b)
	rw.bytes += n

	return n, err
}

// Allows http.ResponseController to unwrap this writer.
func (rw *responseRecorder) Unwrap() http.ResponseWriter {
	return rw.ResponseWriter
}

// --------------------------------------------------
// Logging middleware
// --------------------------------------------------

func loggingMiddleware(
	next http.Handler,
) http.Handler {
	return http.HandlerFunc(func(
		w http.ResponseWriter,
		r *http.Request,
	) {
		start := time.Now()

		rw := &responseRecorder{
			ResponseWriter: w,
		}

		next.ServeHTTP(rw, r)

		status := rw.statusCode
		if status == 0 {
			status = http.StatusOK
		}

		requestID, _ := r.Context().
			Value(requestIDKey).
			(string)

		log.Printf(
			"request_id=%s method=%s path=%s status=%d bytes=%d duration=%s",
			requestID,
			r.Method,
			r.URL.Path,
			status,
			rw.bytes,
			time.Since(start),
		)
	})
}

// --------------------------------------------------
// Recovery middleware
// --------------------------------------------------

func recoveryMiddleware(
	next http.Handler,
) http.Handler {
	return http.HandlerFunc(func(
		w http.ResponseWriter,
		r *http.Request,
	) {
		rw := &responseRecorder{
			ResponseWriter: w,
		}

		defer func() {
			if value := recover(); value != nil {
				log.Printf(
					"panic=%v request_id=%v",
					value,
					r.Context().Value(requestIDKey),
				)

				if rw.statusCode == 0 {
					http.Error(
						rw,
						"Internal Server Error",
						http.StatusInternalServerError,
					)
				}
			}
		}()

		next.ServeHTTP(rw, r)
	})
}

// --------------------------------------------------
// Authentication middleware
// --------------------------------------------------

func validateToken(
	token string,
) (UserIdentity, error) {
	if token != "secret-token" {
		return UserIdentity{}, errors.New("invalid token")
	}

	return UserIdentity{
		UserID: "user-123",
		Role:   "user",
	}, nil
}

func authenticationMiddleware(
	next http.Handler,
) http.Handler {
	return http.HandlerFunc(func(
		w http.ResponseWriter,
		r *http.Request,
	) {
		header := r.Header.Get("Authorization")

		const prefix = "Bearer "

		if !strings.HasPrefix(header, prefix) {
			http.Error(
				w,
				"Unauthorized",
				http.StatusUnauthorized,
			)
			return
		}

		token := strings.TrimPrefix(header, prefix)

		identity, err := validateToken(token)
		if err != nil {
			http.Error(
				w,
				"Unauthorized",
				http.StatusUnauthorized,
			)
			return
		}

		ctx := context.WithValue(
			r.Context(),
			userKey,
			identity,
		)

		next.ServeHTTP(w, r.WithContext(ctx))
	})
}

// --------------------------------------------------
// Middleware chaining
// --------------------------------------------------

func chain(
	handler http.Handler,
	middlewares ...func(http.Handler) http.Handler,
) http.Handler {
	for i := len(middlewares) - 1; i >= 0; i-- {
		handler = middlewares[i](handler)
	}

	return handler
}

// --------------------------------------------------
// Handlers
// --------------------------------------------------

func healthHandler(
	w http.ResponseWriter,
	r *http.Request,
) {
	fmt.Fprintln(w, "Server is healthy")
}

func profileHandler(
	w http.ResponseWriter,
	r *http.Request,
) {
	identity, ok := r.Context().
		Value(userKey).
		(UserIdentity)

	if !ok {
		http.Error(
			w,
			"Unauthorized",
			http.StatusUnauthorized,
		)
		return
	}

	fmt.Fprintf(
		w,
		"Authenticated user: %s",
		identity.UserID,
	)
}

func panicHandler(
	w http.ResponseWriter,
	r *http.Request,
) {
	panic("simulated application failure")
}

// --------------------------------------------------
// Main
// --------------------------------------------------

func main() {
	mux := http.NewServeMux()

	mux.HandleFunc(
		"GET /health",
		healthHandler,
	)

	// Authentication applies only to this route.
	mux.Handle(
		"GET /profile",
		authenticationMiddleware(
			http.HandlerFunc(profileHandler),
		),
	)

	mux.HandleFunc(
		"GET /panic",
		panicHandler,
	)

	handler := chain(
		mux,
		requestIDMiddleware,
		recoveryMiddleware,
		loggingMiddleware,
	)

	server := &http.Server{
		Addr:              ":8080",
		Handler:           handler,
		ReadHeaderTimeout: 5 * time.Second,
		IdleTimeout:       60 * time.Second,
	}

	log.Println("Server listening on :8080")

	if err := server.ListenAndServe(); err != nil &&
		!errors.Is(err, http.ErrServerClosed) {
		log.Fatal(err)
	}
}

```

This is a teaching implementation. The simple recorder is intended for ordinary HTTP responses, not a universal replacement for every optional ResponseWriter capability. Graceful shutdown is covered separately in the previous server lesson.

## 8.2 Test the endpoints
Start the server:

```
go run .
```

Health endpoint:

```
curl -i http://localhost:8080/health
```

Expected response:

```
HTTP/1.1 200 OK
X-Request-ID: <generated-id>

Server is healthy
```

Profile without authentication:

```
curl -i http://localhost:8080/profile
```

Expected:

```
HTTP/1.1 401 Unauthorized
X-Request-ID: <generated-id>

Unauthorized
```

Profile with authentication:

```
curl -i \
  -H "Authorization: Bearer secret-token" \
  http://localhost:8080/profile
```

Expected:

```
HTTP/1.1 200 OK
X-Request-ID: <generated-id>

Authenticated user: user-123
```

Test panic recovery:

```
curl -i http://localhost:8080/panic
```

Expected:

```
HTTP/1.1 500 Internal Server Error
X-Request-ID: <generated-id>

Internal Server Error
```

The server should continue running after this request.

## 8.3 Understand the final execution order
Our chain is:

```
handler := chain(
    mux,
    requestIDMiddleware,
    recoveryMiddleware,
    loggingMiddleware,
)
```

The actual structure is:

```
Request
   |
   v
Request ID Middleware
   |
   v
Recovery Middleware
   |
   v
Logging Middleware
   |
   v
ServeMux
   |
   v
Route-specific Authentication
   |
   v
Handler
```

This ordering gives us:

- A request ID available to all inner middleware.
- Recovery around logging, routing and endpoint execution.
- Logging of the final status and response size.
- Authentication only on the protected route.

One subtlety: in this particular implementation, the recovery and logging middleware each use a response wrapper. This is acceptable for the simple endpoints shown, but a production middleware stack should generally avoid redundant wrappers and should carefully preserve optional interfaces.

# 9. ResponseWriter wrapping — Advanced concepts
The basic wrapper is useful, but production middleware developers need to understand a few more details.

## 9.1 Why embedding doesn't preserve every interface
We used:

```
type responseRecorder struct {
    http.ResponseWriter
}
```

This promotes the methods of `http.ResponseWriter`.

But `http.ResponseWriter` only guarantees:

```
Header()
Write()
WriteHeader()
```

The original underlying writer might also implement:

```
http.Flusher
http.Hijacker
http.Pusher
```

Our wrapper does not automatically expose these additional interfaces.

For example:

```
flusher, ok := w.(http.Flusher)
```

If `w` is our wrapper, this assertion might fail even if the original writer supports flushing.

That can break streaming responses.

## 9.2 Understand the important optional interfaces
| Interface       | Purpose                                    | Common use                      |
| --------------- | ------------------------------------------ | ------------------------------- |
| `http.Flusher`  | Flushes buffered data to the client        | Server-Sent Events, streaming   |
| `http.Hijacker` | Takes control of the underlying connection | WebSockets                      |
| `http.Pusher`   | HTTP/2 server push                         | Specialized HTTP/2 applications |
| `io.ReaderFrom` | Optimized copying from a reader            | Efficient response streaming    |

### **A. **`http.Flusher`

Example:

```
func streamingHandler(
    w http.ResponseWriter,
    r *http.Request,
) {
    flusher, ok := w.(http.Flusher)
    if !ok {
        http.Error(
            w,
            "Streaming unsupported",
            http.StatusInternalServerError,
        )
        return
    }

    for i := 0; i < 5; i++ {
        fmt.Fprintf(w, "Event %d\n", i)

        flusher.Flush()

        time.Sleep(time.Second)
    }
}
```

The server flushes buffered output rather than waiting until the entire handler finishes.

### **B. **`http.Hijacker`

Hijacking allows a handler to take ownership of the underlying connection.

This is traditionally used when upgrading an HTTP connection to WebSocket.

It is not supported by every `ResponseWriter` implementation.

### **C. **`http.ResponseController`

Go provides `http.ResponseController` to expose several response-control operations without requiring handlers to directly assert optional interfaces.

Example:

```
controller := http.NewResponseController(w)

err := controller.Flush()
if err != nil {
    log.Println("Flush failed:", err)
}
```

It can also support operations such as setting read/write deadlines and hijacking when the underlying writer supports them.

Our wrapper implements:

```
func (rw *responseRecorder) Unwrap() http.ResponseWriter {
    return rw.ResponseWriter
}
```

This allows `http.ResponseController` to discover the underlying writer and access its supported operations.

**Important:** `Unwrap()` helps `ResponseController`, but it does not automatically make direct assertions such as `w.(http.Flusher)` succeed.

That is why general-purpose response wrappers require careful implementation.

## 9.3 When should you wrap ResponseWriter?
Use a custom wrapper when you genuinely need to observe or modify response behavior.

Common use cases:

- Access logs.
- Metrics.
- Status-code tracking.
- Response-size tracking.
- Response compression.
- Response transformation.

For ordinary middleware that only needs to inspect the request, avoid wrapping the response writer unnecessarily.

# 10. Authentication middleware — Production considerations
Our fixed-token example demonstrated the structure, but a real authentication system requires more thought.

## 10.1 Bearer token authentication
A typical request:

```
GET /api/v1/profile HTTP/1.1
Host: api.example.com
Authorization: Bearer <access-token>
```

The authentication middleware extracts the bearer token.

The authentication service validates it.

The authenticated identity is added to the request context.

The handler uses that identity.

This separation keeps authentication logic outside business handlers.

## 10.2 Authentication vs authorization
| Authentication        | Authorization                         |
| --------------------- | ------------------------------------- |
| Who are you?          | What can you access?                  |
| Validates credentials | Checks permissions                    |
| Establishes identity  | Enforces access policy                |
| Usually happens first | Happens after identity is established |

Example:

```
User: user-123
Role: standard-user
```

Authentication succeeds.

But the user tries:

```
DELETE /api/v1/admin/users/456
```

Authorization should reject the operation.

Do not assume that a valid token automatically means the user can access every resource.

## 10.3 Protecting against common security mistakes
1. Never transmit bearer tokens over unencrypted HTTP in production. Use HTTPS.
2. Never log complete Authorization headers.
3. Validate JWT signatures and claims rather than simply decoding them.
4. Check resource ownership, not just roles.
5. Use short-lived access tokens and a deliberate refresh-token strategy.
6. Do not put passwords or secrets into request context.
7. Return generic authentication errors to avoid exposing sensitive validation details.
8. Apply authentication consistently to every protected route.

For browser-based cookie authentication, also understand CSRF protection. Bearer tokens supplied explicitly in the Authorization header have different CSRF characteristics from automatically attached cookies, but they still require secure storage and protection against XSS.

# 11. Middleware design principles
These principles will help you write cleaner middleware as your projects grow.

| Principle                    | Explanation                                                  |
| ---------------------------- | ------------------------------------------------------------ |
| Single responsibility        | One middleware should solve one cross-cutting problem        |
| Small interfaces             | Accept and return `http.Handler`                             |
| Avoid business logic         | Business decisions belong in services                        |
| Use context appropriately    | Carry request-scoped identity, IDs and cancellation          |
| Avoid global mutable state   | Use dependencies and configuration explicitly                |
| Respect response commitment  | Don't overwrite an already-sent response                     |
| Preserve optional interfaces | Especially important for streaming and WebSockets            |
| Control middleware order     | Ordering changes behavior                                    |
| Avoid leaking secrets        | Never log credentials or sensitive payloads                  |
| Test independently           | Middleware should be testable without starting a real server |

## **A note on **`context.Context`

Use context for request-scoped information such as:

- Request ID.
- Authenticated identity.
- Trace metadata.

Use it for cancellation and deadlines too.

Do not use context as a general-purpose dependency container. For example, database repositories, configuration and application services should normally be injected into structs rather than retrieved from request context.

# 12. How to test middleware in Go
You do not need to start an actual server for every middleware test.

Go provides `httptest`.

Two particularly useful functions are:

```
httptest.NewRecorder()
httptest.NewRequest()
```

Example:

```
func TestRequestIDMiddleware(t *testing.T) {
    handler := requestIDMiddleware(
        http.HandlerFunc(func(
            w http.ResponseWriter,
            r *http.Request,
        ) {
            w.WriteHeader(http.StatusOK)
        }),
    )

    req := httptest.NewRequest(
        http.MethodGet,
        "/health",
        nil,
    )

    recorder := httptest.NewRecorder()

    handler.ServeHTTP(recorder, req)

    result := recorder.Result()
    defer result.Body.Close()

    requestID := result.Header.Get("X-Request-ID")

    if requestID == "" {
        t.Fatal("expected request ID")
    }

    if result.StatusCode != http.StatusOK {
        t.Fatalf(
            "expected status 200, got %d",
            result.StatusCode,
        )
    }
}
```

Other tests you should write:

| Middleware        | Test case                                                          |
| ----------------- | ------------------------------------------------------------------ |
| Request ID        | Every request gets a non-empty ID                                  |
| Request ID        | Different requests get different IDs                               |
| Logging           | Correct status and duration are recorded                           |
| Recovery          | Panic produces an internal server error if response is uncommitted |
| Authentication    | Missing token returns 401                                          |
| Authentication    | Invalid token returns 401                                          |
| Authentication    | Valid token reaches handler                                        |
| Authorization     | Insufficient permissions return 403                                |
| Response recorder | Counts actual bytes written                                        |
| Middleware chain  | Execution order is correct                                         |

Run your tests with:

```
go test ./...
```

For concurrency-sensitive code:

```
go test -race ./...
```

# 13. Practical exercises
These are worth implementing before moving to the next backend topic.

## Middleware implementation checklist
Implementation progress

0/12

Implement basic logging middleware.

Create a reusable middleware chain function.

Implement a response recorder that tracks status and bytes.

Add request ID middleware using crypto/rand.

Store and retrieve request IDs using context.

Implement panic recovery middleware.

Handle panic after response commitment correctly.

Implement bearer-token authentication middleware.

Implement an admin-only authorization middleware.

Protect only selected routes instead of the entire router.

Write unit tests using httptest.

Test the server with go test -race ./...

# 14. Official Go documentation
These are the references worth keeping in your Go notes:

- [Go `net/http` package](https://pkg.go.dev/net/http?utm_source=chatgpt.com)
- [http.Handler](https://pkg.go.dev/net/http?utm_source=chatgpt.com#Handler)
- [http.HandlerFunc](https://pkg.go.dev/net/http?utm_source=chatgpt.com#HandlerFunc)
- [http.ResponseWriter](https://pkg.go.dev/net/http?utm_source=chatgpt.com#ResponseWriter)
- [http.ResponseController](https://pkg.go.dev/net/http?utm_source=chatgpt.com#ResponseController)
- [Go `context` package](https://pkg.go.dev/context?utm_source=chatgpt.com)
- [Go `httptest` package](https://pkg.go.dev/net/http/httptest?utm_source=chatgpt.com)
- [Go `crypto/rand` package](https://pkg.go.dev/crypto/rand?utm_source=chatgpt.com)

## 15. Final mental model
Remember these six concepts:

| Concept                | Responsibility                                            |
| ---------------------- | --------------------------------------------------------- |
| Middleware             | Wraps a handler to add common functionality               |
| Chaining               | Combines multiple middleware in a defined execution order |
| Logging                | Records request and response information                  |
| Recovery               | Handles panics within the current request goroutine       |
| Request ID             | Correlates logs and downstream operations                 |
| Authentication         | Establishes the identity of the requester                 |
| ResponseWriter wrapper | Observes or modifies response-writing behavior            |

The most important architectural pattern is:

```
http.HandlerFunc(
    func(w http.ResponseWriter, r *http.Request) {
        next.ServeHTTP(w, r)
    },
)
```

Understand this pattern deeply. It is the foundation behind much of Go's middleware ecosystem.
