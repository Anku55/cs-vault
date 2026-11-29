# 1. Error Handling Fundamentals

In Go, an error is represented by the built-in `error` interface.

Conceptually, its definition is:

```
type error interface {
    Error() string
}
```

Any type implementing the `Error() string` method satisfies the `error` interface.

### Basic example

```
package main

import (
    "errors"
    "fmt"
)

func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }

    return a / b, nil
}

func main() {
    result, err := divide(10, 0)

    if err != nil {
        fmt.Println("Error:", err)
        return
    }

    fmt.Println(result)
}
```

Output:

```
Error: division by zero
```

Understand these two return values:

```
return 0, errors.New("division by zero")
```

- First value: result.
- Second value: error.

When there is no error:

```
return a / b, nil
```

`nil` means no error occurred.

### Why does Go return errors explicitly?

Consider this:

```
result, err := divide(10, 2)
```

The caller must decide what to do when an error occurs.

This makes failure handling visible in the code.

The standard pattern is:

```
result, err := someFunction()

if err != nil {
    return err
}
```

Or, when returning an HTTP response:

```
result, err := someFunction()

if err != nil {
    http.Error(w, "Internal server error", http.StatusInternalServerError)
    return
}
```

**Important:** Don't ignore errors using `_` unless you have a deliberate reason to discard them.

# 2. Creating and Wrapping Errors

Go provides two commonly used functions for creating errors.

### A. `errors.New()`

Creates a simple error with a message.

```
import "errors"

var ErrNotFound = errors.New("resource not found")
```

You can return it directly:

```
func findUser(id int) error {
    if id <= 0 {
        return ErrNotFound
    }

    return nil
}
```

### B. `fmt.Errorf()`

Creates formatted errors.

```
import "fmt"

func findUser(id int) error {
    return fmt.Errorf("user with ID %d not found", id)
}
```

Output:

```
user with ID 101 not found
```

### C. Error wrapping with `%w`

This is particularly important.

Suppose a repository returns an error, and your service wants to add context without losing the original error.

```
package main

import (
    "errors"
    "fmt"
)

var ErrNotFound = errors.New("user not found")

func getUser(id int) error {
    return fmt.Errorf("getUser failed: %w", ErrNotFound)
}

func main() {
    err := getUser(101)

    fmt.Println(err)
}
```

Output:

```
getUser failed: user not found
```

Here:

- `%w` wraps the original error.
- The original error remains accessible.
- You can inspect the error chain using `errors.Is()` and `errors.As()`.

Compare `%w` with `%v`:

| Format | Behaviour                                    |
| ------ | -------------------------------------------- |
| `%w`   | Wraps an error and preserves its identity    |
| `%v`   | Formats an error as text without wrapping it |

Example:

```
fmt.Errorf("operation failed: %w", err) // Wrap
fmt.Errorf("operation failed: %v", err) // Only formats
```

Use `%w` when callers should be able to inspect the underlying error.

# 3. Custom Errors

A custom error is a user-defined type that implements the `error` interface.

Why do we need custom errors?

A simple error message is sometimes insufficient.

Imagine your URL shortener returns:

```
URL not found
```

But your application might need additional information:

- Which short code was requested?
- Which resource was missing?
- What was the underlying failure?

A custom error can carry structured information.

### Example: Custom error type

```
package main

import (
    "fmt"
)

type NotFoundError struct {
    Resource string
    ID       int
}

func (e *NotFoundError) Error() string {
    return fmt.Sprintf("%s with ID %d not found", e.Resource, e.ID)
}

func getUser(id int) error {
    return &NotFoundError{
        Resource: "User",
        ID:       id,
    }
}

func main() {
    err := getUser(101)

    if err != nil {
        fmt.Println(err)
    }
}
```

Output:

```
User with ID 101 not found
```

Let's understand the implementation.

```
type NotFoundError struct {
    Resource string
    ID       int
}
```

This stores structured error information.

```
func (e *NotFoundError) Error() string
```

This implements the `error` interface.

Because of that, a `*NotFoundError` can be returned wherever an `error` is expected.

### Custom errors with additional behaviour

You can also add methods to custom error types.

```
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return e.Field + ": " + e.Message
}

func (e *ValidationError) IsValidationError() bool {
    return true
}
```

This allows your application to work with more meaningful error information.

### When should you use custom errors?

| Situation                                | Recommended approach     |
| ---------------------------------------- | ------------------------ |
| Simple failure                           | `errors.New()`           |
| Formatted failure                        | `fmt.Errorf()`           |
| Add context to an existing error         | `fmt.Errorf()` with `%w` |
| Error needs structured information       | Custom error type        |
| Error needs to be recognized by identity | Sentinel error           |

For example, in a backend:

```
var ErrInvalidURL = errors.New("invalid URL")
var ErrURLNotFound = errors.New("URL not found")
```

These are called **sentinel errors** because they represent predefined error conditions that callers can check.

# 4. `errors.Is()` and `errors.As()`

This is one of the most important parts of Go error handling.

Both functions inspect an error and its wrapping chain, but they answer different questions.

`errors.Is()`

Checks whether an error matches a particular error value.

`errors.As()`

Checks whether an error chain contains a particular error type and extracts it.

## A. `errors.Is()`

Suppose you have a predefined error:

```
var ErrNotFound = errors.New("not found")
```

A function wraps this error:

```
func getUser() error {
    return fmt.Errorf("getUser failed: %w", ErrNotFound)
}
```

Now:

```
err := getUser()

if errors.Is(err, ErrNotFound) {
    fmt.Println("User does not exist")
}
```

Output:

```
User does not exist
```

Even though the returned error contains additional context, `errors.Is()` can identify the original error.

### How does it help?

Suppose your repository returns:

```
return fmt.Errorf("database query failed: %w", ErrNotFound)
```

Your service wraps it again:

```
return fmt.Errorf("service operation failed: %w", err)
```

Your HTTP handler can still check:

```
if errors.Is(err, ErrNotFound) {
    http.Error(w, "Not found", http.StatusNotFound)
    return
}
```

The error chain is conceptually:

**Service error**

service operation failed

**Repository error**

database query failed

**Original error**

ErrNotFound

`errors.Is()` can find the original error through the chain.

## B. `errors.As()`

Now suppose you have a custom error type:

```
type ValidationError struct {
    Field string
    Msg   string
}

func (e *ValidationError) Error() string {
    return e.Field + ": " + e.Msg
}
```

A function returns this error:

```
func validateUser() error {
    return &ValidationError{
        Field: "email",
        Msg:   "invalid email format",
    }
}
```

You want to identify the error and extract its fields.

Use `errors.As()`:

```
func main() {
    err := validateUser()

    var validationErr *ValidationError

    if errors.As(err, &validationErr) {
        fmt.Println("Field:", validationErr.Field)
        fmt.Println("Message:", validationErr.Msg)
    }
}
```

Output:

```
Field: email
Message: invalid email format
```

Notice this syntax:

```
var validationErr *ValidationError

errors.As(err, &validationErr)
```

Why `&validationErr`?

Because `errors.As()` needs a pointer to a variable into which it can store the matching error.

### Comparison: `errors.Is()` vs `errors.As()`

| Feature         | `errors.Is()`                     | `errors.As()`                          |
| --------------- | --------------------------------- | -------------------------------------- |
| Checks          | Error identity or custom matching | Error type                             |
| Main purpose    | Recognize a known error condition | Extract a particular error type        |
| Second argument | Target error value                | Pointer to target variable             |
| Typical use     | Not found, unauthorized, timeout  | ValidationError, custom database error |

### Complete practical example

```
package main

import (
    "errors"
    "fmt"
)

var ErrNotFound = errors.New("not found")

type ValidationError struct {
    Field string
}

func (e *ValidationError) Error() string {
    return "invalid field: " + e.Field
}

func getUser(id int) error {
    if id <= 0 {
        return &ValidationError{Field: "id"}
    }

    if id == 100 {
        return fmt.Errorf("database: %w", ErrNotFound)
    }

    return nil
}

func main() {
    err := getUser(100)

    if errors.Is(err, ErrNotFound) {
        fmt.Println("Handle not found")
        return
    }

    var validationErr *ValidationError

    if errors.As(err, &validationErr) {
        fmt.Println("Validation problem:", validationErr.Field)
        return
    }

    if err != nil {
        fmt.Println("Unexpected error:", err)
    }
}
```

**Remember:** `errors.Is()` is about matching an error condition. `errors.As()` is about extracting a matching error type.

# 5. `defer` in Go

`defer` schedules a function call to execute when the surrounding function returns.

Example:

```
func main() {
    defer fmt.Println("Third")

    fmt.Println("First")
    fmt.Println("Second")
}
```

Output:

```
First
Second
Third
```

The deferred call executes when `main()` returns.

### Multiple defer statements

Deferred functions execute in **LIFO order** (Last In, First Out).

```
func main() {
    defer fmt.Println("First")
    defer fmt.Println("Second")
    defer fmt.Println("Third")
}
```

Output:

```
Third
Second
First
```

Think of it like a stack.

**Defer execution order**

Functions are pushed in this order:

First

Second

Third

Executed in reverse order:

Third

Second

First

### Practical backend use case: Closing files

```
func readFile() error {
    file, err := os.Open("data.txt")

    if err != nil {
        return err
    }

    defer file.Close()

    // Read file here.

    return nil
}
```

Once the function returns, `file.Close()` executes.

You don't have to remember to close the file at every return statement.

### Common uses of defer

| Use case                     | Example                   |
| ---------------------------- | ------------------------- |
| Closing files                | `defer file.Close()`      |
| Closing database rows        | `defer rows.Close()`      |
| Releasing locks              | `defer mu.Unlock()`       |
| Closing HTTP response bodies | `defer resp.Body.Close()` |
| Cleaning up resources        | `defer cleanup()`         |

### Important: Arguments are evaluated immediately

Consider:

```
func main() {
    x := 10

    defer fmt.Println(x)

    x = 20
}
```

Output:

```
10
```

Why?

The arguments to a deferred function call are evaluated when the `defer` statement executes, not when the deferred function runs.

However, a deferred closure can observe the updated variable:

```
func main() {
    x := 10

    defer func() {
        fmt.Println(x)
    }()

    x = 20
}
```

Output:

```
20
```

### Defer and return values

Named return values can be modified by deferred functions.

```
func calculate() (result int) {
    defer func() {
        result += 10
    }()

    result = 5
    return
}
```

Output:

```
15
```

This happens because the return value is assigned before deferred functions execute, and the function returns after they finish.

# 6. `panic` in Go

A `panic` stops normal execution of the current function and begins unwinding the call stack.

Example:

```
func main() {
    fmt.Println("Start")

    panic("something went wrong")

    fmt.Println("End")
}
```

Output:

```
Start
panic: something went wrong
```

`End` never executes.

### What happens when panic occurs?

1. Normal execution stops in the current function.
2. Deferred functions in that function execute.
3. The stack begins unwinding.
4. Deferred functions in calling functions execute.
5. If the panic isn't recovered, the program terminates.

Example:

```
func first() {
    defer fmt.Println("First defer")
    second()
}

func second() {
    defer fmt.Println("Second defer")
    panic("failure")
}

func main() {
    first()
}
```

Output:

```
Second defer
First defer
panic: failure
```

Notice that deferred functions still execute during panic unwinding.

### When should you use panic?

Panic is generally for situations where normal execution cannot safely continue.

Examples:

- An unrecoverable programming invariant is violated.
- A programmer error makes continued execution unsafe.
- An initialization function cannot establish a required condition.

Do not use panic for ordinary failures such as:

- User not found.
- Invalid input.
- Database connection failure.
- URL not found.
- File not found.

Return an error instead.

```
func getUser(id int) (*User, error) {
    if id <= 0 {
        return nil, errors.New("invalid user ID")
    }

    // Continue operation.
    return nil, nil
}
```

# 7. `recover` in Go

`recover()` is used to regain control after a panic.

It is generally called inside a deferred function.

### Basic example

```
func main() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("Recovered:", r)
        }
    }()

    panic("something went wrong")

    fmt.Println("This will not execute")
}
```

Output:

```
Recovered: something went wrong
```

The program continues after the deferred function completes, but execution does not resume at the point where the panic happened.

### Understanding the flow

**Normal execution**

**panic() occurs**

**Deferred functions execute**

**recover() catches panic**

**Execution continues after the function that panicked returns**

### Important restriction

`recover()` only stops a panic when called directly by a deferred function in the same goroutine.

This works:

```
func main() {
    defer func() {
        fmt.Println(recover())
    }()

    panic("failure")
}
```

This does not recover the panic:

```
func helper() {
    recover()
}

func main() {
    defer helper()

    panic("failure")
}
```

Why? `recover()` must be called directly by the deferred function. Here, `helper()` calls it indirectly.

Also, a panic in one goroutine cannot be recovered by a deferred function in another goroutine.

# 8. Practical Backend Use Case: HTTP Panic Recovery Middleware

This is where `recover()` becomes useful in backend development.

Suppose a handler panics unexpectedly. Without recovery, the panic can terminate the server process.

You can create middleware that recovers from panics in HTTP request handling.

```
package main

import (
    "log"
    "net/http"
)

func recoveryMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if err := recover(); err != nil {
                log.Printf("Panic recovered: %v", err)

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

func main() {
    mux := http.NewServeMux()

    mux.HandleFunc("/panic", func(w http.ResponseWriter, r *http.Request) {
        panic("unexpected failure")
    })

    handler := recoveryMiddleware(mux)

    log.Fatal(http.ListenAndServe(":8080", handler))
}
```

If a request causes a panic:

- Middleware recovers from it.
- The panic is logged.
- The request receives an HTTP 500 response.
- The server can continue handling other requests.

**Important:** Recovery is not a substitute for proper error handling. It is a safety boundary for unexpected panics. In production, also consider logging stack traces, request IDs, and monitoring.

# 9. Error Handling Best Practices for Backend Development

These are the practices worth following in your projects.

| Situation                      | Recommended approach         |
| ------------------------------ | ---------------------------- |
| Expected failure               | Return an error              |
| Add context                    | `fmt.Errorf("...: %w", err)` |
| Recognize predefined failure   | `errors.Is()`                |
| Extract custom error details   | `errors.As()`                |
| Structured domain failure      | Custom error type            |
| Cleanup resources              | `defer`                      |
| Unexpected programming failure | `panic` when appropriate     |
| Protect HTTP request boundary  | `recover` middleware         |

### Example: Layered error handling

Imagine your URL shortener has three layers:

```
HTTP Handler
     |
     v
URL Service
     |
     v
URL Repository
     |
     v
Database
```

The repository detects that a URL doesn't exist:

```
return nil, ErrURLNotFound
```

The service adds context:

```
return nil, fmt.Errorf("get URL: %w", err)
```

The handler checks the error:

```
if errors.Is(err, ErrURLNotFound) {
    http.Error(w, "URL not found", http.StatusNotFound)
    return
}
```

This is a clean separation of responsibilities:

- Repository: detects the data-layer failure.
- Service: adds business-operation context.
- Handler: translates the failure into an HTTP response.

Avoid returning raw database errors to clients. Log useful internal context, but expose appropriate client-safe messages.

# 10. Common Mistakes to Avoid

1. Using `panic()` for normal application errors.
2. Ignoring errors returned by functions.
3. Using `%v` when you need to preserve the error chain; use `%w`.
4. Confusing `errors.Is()` with `errors.As()`.
5. Forgetting that `defer` runs in LIFO order.
6. Assuming `recover()` resumes execution at the panic location.
7. Calling `recover()` outside a deferred function.
8. Assuming one goroutine can recover another goroutine's panic.
9. Exposing internal database errors directly in HTTP responses.
10. Logging an error at every layer, causing duplicate logs. Decide which layer owns the logging responsibility.

# 11. Practice Tasks

Implement these before moving to the next topic.

**Practice checklist**

0/10

Write a divide function that returns an error when the denominator is zero.

Create sentinel errors ErrNotFound and ErrInvalidInput.

Wrap an error using fmt.Errorf and %w, then detect it using errors.Is.

Create a custom ValidationError containing Field and Message.

Use errors.As to extract the custom error and print its fields.

Write a function with three defer statements and verify LIFO execution.

Write a file-reading function that uses defer to close the file.

Create a panic and recover from it using a deferred function.

Build HTTP recovery middleware using net/http.

Implement error handling across Handler → Service → Repository in a small project.

## 12. Official Documentation

- [Errors package](https://pkg.go.dev/errors?utm_source=chatgpt.com)
- [fmt.Errorf documentation](https://pkg.go.dev/fmt?utm_source=chatgpt.com#Errorf)
- [Defer, Panic, and Recover](https://go.dev/blog/defer-panic-and-recover?utm_source=chatgpt.com)
- [Go specification: Handling panics](https://go.dev/ref/spec?utm_source=chatgpt.com#Handling_panics)

## Final revision sheet

| Topic          | One-line understanding                                    |
| -------------- | --------------------------------------------------------- |
| `error`        | Interface used to represent failures                      |
| `errors.New()` | Creates a simple error                                    |
| `fmt.Errorf()` | Creates formatted errors                                  |
| `%w`           | Wraps an error while preserving its chain                 |
| Custom error   | User-defined type implementing `Error() string`           |
| `errors.Is()`  | Checks for a matching error in the chain                  |
| `errors.As()`  | Finds and extracts a matching error type                  |
| `defer`        | Executes a scheduled call when the function returns       |
| `panic`        | Stops normal execution and starts stack unwinding         |
| `recover`      | Stops a panic when called directly by a deferred function |

