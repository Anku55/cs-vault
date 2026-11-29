# Go Generics and Type Parameters

## 1. Why do we need Generics?

Suppose you want to write a function that returns the larger of two integers.

Without generics:
```go
func MaxInt(a, b int) int {
    if a > b {
        return a
    }
    return b
}
```

Now suppose you need the same functionality for float64.
```go
func MaxFloat(a, b float64) float64 {
    if a > b {
        return a
    }
    return b
}
```

The logic is identical, but we have to duplicate the function.

Generics solve this problem.
```go
func Max[T int | float64](a, b T) T {
    if a > b {
        return a
    }
    return b
}
```

Now:
```go
fmt.Println(Max(10, 20))
fmt.Println(Max(10.5, 20.5))
```

Output:
20
20.5

One function supports multiple types.

## 2. What are Type Parameters?

Look at this declaration:
```go
func Max[T int | float64](a, b T) T
```

Here:
- T is a type parameter.
- int | float64 is its constraint.
- a and b have type T.
- The function returns a value of type T.
A type parameter is a placeholder for a type that gets determined when the generic function is instantiated.

The general syntax:
```go
func FunctionName[T Constraint](value T) T {
    // logic
}
```

You can use any valid identifier instead of T, but T is the common convention.

### Multiple type parameters

You can define multiple type parameters.
```go
func Pair[A any, B any](first A, second B) {
    fmt.Println(first, second)
}
```

Usage:
```go
Pair[int, string](10, "Go")
Pair[float64, bool](3.14, true)
```

Each type parameter can represent a different type.

## 3. Generic Functions

A generic function can work with different types as long as those types satisfy its constraints.
Example 1: Generic print function
```go
func Print[T any](value T) {
    fmt.Println(value)
}
```

Usage:
```go
Print(100)
Print("Hello")
Print(3.14)
Print(true)
```

Here, any allows every type.
Example 2: Generic slice function
Suppose you want a function that prints all elements of a slice.

Without generics:
```go
func PrintInts(arr []int) {
    for _, value := range arr {
        fmt.Println(value)
    }
}
```

With generics:
```go
func PrintSlice[T any](arr []T) {
    for _, value := range arr {
        fmt.Println(value)
    }
}
```

Usage:
```go
PrintSlice([]int{1, 2, 3})
PrintSlice([]string{"Go", "C++", "Java"})
PrintSlice([]float64{1.2, 2.4, 3.6})
```

The function works with different slice element types.
Example 3: Generic function returning a value
```go
func First[T any](arr []T) (T, bool) {
    var zero T

    if len(arr) == 0 {
        return zero, false
    }

    return arr[0], true
}
```

Usage:
value, ok := First([]string{"Go", "C++"})

```go
if ok {
    fmt.Println(value)
}
```

Why use var zero T?

Because a generic function cannot assume that T is an integer, string, pointer, or struct.

The zero value of T is the appropriate zero value for whichever type is supplied.

## 4. Generic Types

Generics are not limited to functions. You can also create generic types.
Example: Generic Stack
A stack is a data structure that follows LIFO (Last In, First Out).

Without generics, you might create separate stacks for integers, strings, etc.

With generics:
```go
type Stack[T any] struct {
    items []T
}

func (s *Stack[T]) Push(value T) {
    s.items = append(s.items, value)
}

func (s *Stack[T]) Pop() (T, bool) {
    var zero T

    if len(s.items) == 0 {
        return zero, false
    }

    index := len(s.items) - 1
    value := s.items[index]

    s.items = s.items[:index]

    return value, true
}
```

Usage:
```go
func main() {
    var intStack Stack[int]

    intStack.Push(10)
    intStack.Push(20)

    value, ok := intStack.Pop()

    if ok {
        fmt.Println(value)
    }

    var stringStack Stack[string]

    stringStack.Push("Go")
    stringStack.Push("Backend")
}
```

Notice:
Stack[int]
Stack[string]

These are different instantiated generic types.

### Generic methods

You can define methods on generic types:
```go
func (s *Stack[T]) Push(value T) {
    s.items = append(s.items, value)
}
```

The method uses the type parameter declared by Stack[T].

You cannot introduce new independent type parameters on an ordinary method in Go. Generic methods are a language-design limitation worth remembering.

## 5. Generic Constraints

This is one of the most important concepts in Go generics.

A constraint specifies which types are permitted as type arguments and which operations are available on those types.

Consider:
```go
func Print[T any](value T) {
    fmt.Println(value)
}
```

Here, any allows all types.

But what if you want to compare two values?
```go
func Max[T any](a, b T) T {
    if a > b {
        return a
    }

    return b
}
```

This will not compile.

Why?

Because any does not guarantee that values support the > operator.

For example, structs and maps cannot generally be compared using >.

You need a more restrictive constraint.

### A. Built-in constraint: any

any is an alias for interface{}.
```go
func Print[T any](value T) {
    fmt.Println(value)
}
```

It accepts any type, but it doesn't permit arbitrary operations on that type.

For example, you cannot assume that T supports addition, ordering, or equality.

### B. Built-in constraint: comparable

comparable is a predeclared constraint that permits types supporting == and !=.

Example:
```go
func Contains[T comparable](arr []T, target T) bool {
    for _, value := range arr {
        if value == target {
            return true
        }
    }

    return false
}
```

Usage:
```go
fmt.Println(Contains([]int{1, 2, 3}, 2))
fmt.Println(Contains([]string{"Go", "Java"}, "Go"))
```

Both work.

But this does not work:
```go
Contains([][]int{{1, 2}, {3, 4}}, []int{1, 2})
```

Slices are not comparable, so they cannot satisfy this constraint.

Important nuance: Go's comparable constraint has a special satisfaction rule for some interface types, even though comparing interface values containing dynamically uncomparable values can panic at runtime. Do not assume that every comparison is automatically panic-free just because a type argument satisfies comparable.

### C. Custom constraints

You can define your own constraints using interfaces.

Example:
```go
type Number interface {
    int | int64 | float32 | float64
}
```

Now:
```go
func Add[T Number](a, b T) T {
    return a + b
}
```

Usage:
```go
fmt.Println(Add(10, 20))
fmt.Println(Add(10.5, 20.5))
```

Here, Number defines which types are allowed.

The | operator represents a union of type terms.

## 6. Type Sets and Union Constraints

An interface used as a generic constraint can define a type set.

For example:
```go
type Integer interface {
    int | int8 | int16 | int32 | int64
}
```

This constraint allows the listed integer types.
```go
func Double[T Integer](value T) T {
    return value * 2
}
```

### Using ~ (approximation)

This is an important and slightly advanced concept.

Consider:
```go
type UserID int
```

UserID is a defined type whose underlying type is int.

Now:
```go
type Integer interface {
    int | int64
}
```

Does UserID satisfy this constraint?

No. The constraint lists the specific types int and int64, not every type with an underlying int.

To support types with those underlying types, use ~.
```go
type Integer interface {
    ~int | ~int64
}
```

Now UserID satisfies the constraint.

Example:
```go
type UserID int

type Integer interface {
    ~int | ~int64
}

func Double[T Integer](value T) T {
    return value * 2
}

func main() {
    var id UserID = 10

    fmt.Println(Double(id))
}
```

Output:
20

### Difference between int and ~int

| Constraint term | Accepted types |
| --- | --- |
| int | The defined type int |
| ~int | int and defined types whose underlying type is int |

Use ~ when you want your generic function to support custom types based on built-in types.

## 7. Type Inference

Go can often determine the type arguments automatically.

Example:
```go
func Identity[T any](value T) T {
    return value
}
```

You can call:
```go
Identity[int](10)
```

Or simply:
```go
Identity(10)
```

Go infers T as int.

Similarly:
```go
Identity("Hello")
```

Go infers T as string.

### When explicit type arguments are needed

Sometimes Go cannot infer every type parameter from the function arguments.

Example:
```go
func NewValue[T any]() T {
    var value T
    return value
}
```

There are no arguments from which to infer T.

Therefore:
```go
value := NewValue[int]()
```

You must specify the type argument.

## 8. Multiple Constraints and Embedded Constraints

Constraints can combine other interfaces.
```go
type Number interface {
    ~int | ~int64 | ~float64
}

type PrintableNumber interface {
    Number
    fmt.Stringer
}
```

This means a type must satisfy both:
- The Number type set.
- The fmt.Stringer method requirement.
You can also combine method requirements and type terms:
```go
type MyConstraint interface {
    ~int | ~int64
    String() string
}
```

The accepted types must satisfy both parts of the constraint.

Important: Interfaces containing type terms such as ~int or int | int64 are non-basic interfaces. They are generally used as constraints, not as ordinary variable or field types.

## 9. Standard Library Fundamentals

This is a separate but important learning area. The Go standard library provides packages for common programming tasks without requiring external dependencies.

You should become familiar with the following packages before building backend applications.

### A. fmt — Formatting and printing

Used for printing and formatted input/output.
```go
fmt.Println("Hello")
fmt.Printf("Age: %d\n", 20)
fmt.Sprintf("User ID: %d", 101)
```

Important functions:
| Function | Purpose |
| --- | --- |
| Println() | Prints values |
| Printf() | Formatted printing |
| Sprintf() | Returns formatted string |
| Errorf() | Creates formatted error |

### B. strings — String manipulation

```go
strings.Contains("golang", "go")
strings.ToUpper("golang")
strings.ToLower("GO")
strings.TrimSpace(" hello ")
strings.Split("a,b,c", ",")
strings.Join([]string{"a", "b"}, "-")
strings.ReplaceAll("hello world", "world", "Go")
```

Useful for parsing and manipulating request data.

### C. strconv — String conversions

age, err := strconv.Atoi("21")

```go
if err != nil {
    return
}

fmt.Println(age)
```

Other useful functions:
```go
strconv.Itoa(100)
strconv.ParseInt("100", 10, 64)
strconv.ParseFloat("10.5", 64)
strconv.FormatBool(true)
```

Remember:
- strconv converts strings to primitive values and vice versa.
- strings manipulates strings.

### D. time — Date and time

```go
now := time.Now()

fmt.Println(now)
fmt.Println(now.Year())
fmt.Println(now.Month())
```

### Duration:

```go
time.Sleep(2 * time.Second)
```

### Creating a timer:

```go
timer := time.NewTimer(3 * time.Second)
defer timer.Stop()
```

<-timer.C

```go
fmt.Println("Timer finished")
```

Useful in:
- Job queues.
- Retry mechanisms.
- Timeouts.
- Scheduling.
- Logging timestamps.

### E. os — Operating system interaction

```go
os.Getenv("DATABASE_URL")
os.Setenv("APP_ENV", "development")
```

data, err := os.ReadFile("config.json")

```go
if err != nil {
    return
}

fmt.Println(string(data))
```

Creating directories:
```go
os.MkdirAll("logs", 0755)
```

Useful for environment variables, files, directories and process-related operations.

### F. io — Input and output abstractions

The io package provides interfaces and utilities for reading and writing data.

Important interfaces:
```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}
```

Example:
```go
data := strings.NewReader("Hello Go")

buffer := make([]byte, 5)
```

n, err := data.Read(buffer)

```go
if err != nil && err != io.EOF {
    return
}

fmt.Println(string(buffer[:n]))


io.Reader and io.Writer are fundamental to Go networking and file handling.
```

### G. encoding/json — JSON encoding and decoding

Extremely important for backend development.

### Encoding

```go
type User struct {
    ID   int    `json:"id"`
    Name string `json:"name"`
}

user := User{
    ID:   1,
    Name: "Ankush",
}
```

data, err := json.Marshal(user)

```go
if err != nil {
    return
}

fmt.Println(string(data))
```

### Decoding

jsonData := `{"id":1,"name":"Ankush"}`

```go
var user User

err := json.Unmarshal([]byte(jsonData), &user)

if err != nil {
    return
}

fmt.Println(user.Name)
```

Know these functions:
- json.Marshal()
- json.Unmarshal()
- json.NewEncoder()
- json.NewDecoder()
For HTTP request and response bodies, encoder and decoder are particularly useful.

### H. net/http — HTTP server and client

This is one of the most important standard library packages for Go backend development.

### Simple HTTP server

```go
package main

import (
    "fmt"
    "net/http"
```

)

```go
func homeHandler(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, "Hello Go Backend")
}

func main() {
    http.HandleFunc("/", homeHandler)

    http.ListenAndServe(":8080", nil)
}
```

### HTTP client

resp, err := http.Get("https://example.com")

```go
if err != nil {
    return
}

defer resp.Body.Close()
```

Learn:
- http.Handler
- http.HandlerFunc
- http.ResponseWriter
- http.Request
- http.NewServeMux()
- http.Server
- http.Client
- Middleware patterns.

### I. context — Request lifecycle and cancellation

Extremely important for backend and concurrent applications.
ctx, cancel := context.WithTimeout(
```go
    context.Background(),
    5*time.Second,
```

)

```go
defer cancel()
```

A context can carry:
- Cancellation signals.
- Deadlines.
- Request-scoped values.
Example:
```go
func fetchData(ctx context.Context) error {
    select {
    case <-time.After(3 * time.Second):
        fmt.Println("Data fetched")
        return nil

    case <-ctx.Done():
        return ctx.Err()
    }
}
```

This allows operations to stop when their context is cancelled or times out.

### J. sync — Synchronization primitives

Important for concurrent programming.
```go
var mu sync.Mutex
```

mu.Lock()
// Critical section
mu.Unlock()

Common components:
| Component | Purpose |
| --- | --- |
| Mutex | Mutual exclusion |
| RWMutex | Multiple readers or one writer |
| WaitGroup | Wait for goroutines |
| Once | Execute an operation once |
| Pool | Temporary object reuse |

### K. log — Logging

Basic logging:
```go
log.Println("Server started")
log.Printf("Port: %d", 8080)
log.Fatal("Server failed")
```

For backend projects, learn structured logging with the standard library's log/slog package.
```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
```

logger.Info("server started", "port", 8080)
logger.Error("database connection failed", "error", err)

## 10. Standard Library Packages: What to Prioritize?

You don't need to master every package immediately.

For Go backend development, prioritize them in this order:
| Priority | Packages | Why |
| --- | --- | --- |
| High | fmt, errors, strings, strconv | Core programming |
| High | time, os, io | System and resource handling |
| High | encoding/json | API data handling |
| High | net/http, context | Backend development |
| Medium | sync, log/slog | Concurrency and observability |
| Medium | path/filepath, bufio, bytes | Files and data processing |
| Later | reflect, unsafe, runtime | Advanced Go internals |

## 11. Practice Tasks

### Practice checklist

<text>Progress: 0/11</text>

- [ ] Write a generic function that returns the maximum of two values using a suitable constraint.
- [ ] Create a generic Stack supporting Push, Pop and Peek.
- [ ] Create a generic Contains function using comparable.
- [ ] Define a custom type UserID int and create a constraint using ~int.
- [ ] Write a generic function accepting two different type parameters.
- [ ] Convert strings to integers and floats using strconv.
- [ ] Read a JSON file and decode it into a struct.
- [ ] Build a basic HTTP server using net/http.
- [ ] Create an HTTP client with a custom timeout.
- [ ] Use context.WithTimeout to cancel a slow operation.
- [ ] Use sync.WaitGroup to coordinate multiple goroutines.

### Official documentation

- Go Generics Tutorial
- Go Specification — Type Parameters
- Go Standard Library
- Go Blog — An Introduction to Generics

### Final revision notes

| Topic | What to remember |
| --- | --- |
| Type parameter | Placeholder representing a type |
| Generic function | Function that works with multiple types |
| Generic type | Type parameterized by one or more types |
| Constraint | Defines permitted type arguments and operations |
| any | Alias for interface{} |
| comparable | Constraint for equality-comparable types |
| Union \| | Combines allowed type terms |
| ~ | Includes types with a specified underlying type |
| Type inference | Compiler determines type arguments |
| Standard library | Built-in collection of reusable Go packages |
