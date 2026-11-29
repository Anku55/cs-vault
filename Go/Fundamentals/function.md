# Go Functions — Fundamentals to Advanced

## **1. Functions in Go**

#### 1.1 What is a function?

A function is a reusable block of code designed to perform a particular operation.

For example:

```go
func add(a int, b int) int {
    return a + b
}
```

Here:

- `func` is the keyword used to declare a function.
- `add` is the function name.
- `a` and `b` are parameters.
- `int` after the parameters is the return type.
- `return` sends the result back to the caller.

Calling the function:

```go
func main() {
    result := add(10, 20)

    fmt.Println(result) // 30
}
```

#### 1.2 Why do we need functions?

Imagine writing a program without functions.

```go
func main() {
    a := 10
    b := 20
    fmt.Println(a + b)

    x := 30
    y := 40
    fmt.Println(x + y)

    p := 50
    q := 60
    fmt.Println(p + q)
}
```

The same logic is repeated.

With functions:

```go
func add(a, b int) int {
    return a + b
}

func main() {
    fmt.Println(add(10, 20))
    fmt.Println(add(30, 40))
    fmt.Println(add(50, 60))
}
```

Advantages:

- Code reusability.
- Modularity.
- Easier testing.
- Easier debugging.
- Better separation of responsibilities.
- Easier maintenance.

In backend development, functions help separate responsibilities such as:

```
HTTP Handler
    |
    v
Service Function
    |
    v
Repository Function
    |
    v
Database Operation
```

Each layer performs a specific responsibility.

### 1.3 Function declaration syntax

General syntax:

```go
func functionName(parameters) returnType {
    // Function body
    return value
}
```

Example:

```go
func multiply(a int, b int) int {
    return a * b
}
```

#### Multiple parameters of the same type

Instead of:

```go
func add(a int, b int, c int) int {
    return a + b + c
}
```

You can write:

```go
func add(a, b, c int) int {
    return a + b + c
}
```

The type applies to all parameter names immediately before it.

#### Parameters of different types

```go
func printUser(name string, age int, active bool) {
    fmt.Println(name, age, active)
}
```

Notice that there is no return type.

That is valid.

### 1.4 Parameters vs Arguments

These two terms are related but different.

**Parameters** are variables declared in the function definition.

**Arguments** are actual values passed when calling the function.

```go
func add(a int, b int) int {
    return a + b
}

func main() {
    result := add(10, 20)
}
```

Here:

| Term       | Example    |
| ---------- | ---------- |
| Parameters | `a`, `b`   |
| Arguments  | `10`, `20` |

When the function is called, Go evaluates the arguments and passes their values into the corresponding parameters.

# 2. How Arguments Are Passed Internally

Important Go internals

Go is a **pass-by-value language**.

This means the function receives copies of argument values.

Let's understand what this actually means.

### 2.1 Passing primitive values

```go
func change(x int) {
    x = 100
}

func main() {
    a := 10

    change(a)

    fmt.Println(a) // 10
}
```

Why is `a` still 10?

Because the function receives a copy of the integer.

**Before function call**

`main()` → `a = 10`

**Function call: **`change(a)`

**main**

# **10**

Original a

**change**

# **10**

Copied x

Changing x does not change a.

### 2.2 Passing pointers

Now consider:

```go
func change(x *int) {
    *x = 100
}

func main() {
    a := 10

    change(&a)

    fmt.Println(a) // 100
}
```

What happened?

1. `&a` gives the address of `a`.
2. The pointer value is copied into parameter `x`.
3. Both the original variable and the copied pointer refer to the same memory location.
4. `*x = 100` modifies the original variable.

Important:

Go still passes the pointer by value. It copies the address, not the pointed-to integer.

### 2.3 Passing slices

This is particularly important.

```go
func modify(numbers []int) {
    numbers[0] = 100
}

func main() {
    arr := []int{10, 20, 30}

    modify(arr)

    fmt.Println(arr) // [100 20 30]
}
```

Why does this work?

Because a slice is a descriptor containing:

- A pointer to the underlying array.
- Length.
- Capacity.

The descriptor is copied, but both descriptors refer to the same backing array.

### 2.4 Passing structs

```go
type User struct {
    Name string
    Age  int
}

func update(user User) {
    user.Age = 25
}

func main() {
    user := User{
        Name: "Ankush",
        Age:  21,
    }

    update(user)

    fmt.Println(user.Age) // 21
}
```

The struct is copied.

If you want to modify the original:

```go
func update(user *User) {
    user.Age = 25
}
```

#### Summary

| Argument  | What gets copied?  | Can function modify original data?    |
| --------- | ------------------ | ------------------------------------- |
| `int`     | Integer value      | No                                    |
| `string`  | String descriptor  | Cannot modify original string bytes   |
| `struct`  | Struct value       | Not through a value copy              |
| `array`   | Entire array value | Not through a value copy              |
| `pointer` | Pointer value      | Yes, through dereferencing            |
| `slice`   | Slice descriptor   | Yes, through shared backing array     |
| `map`     | Map value          | Yes, through shared map               |
| `channel` | Channel value      | Yes, by communicating through channel |

# 3. Return Values in Go

A return value is the result that a function sends back to its caller.

Example:

```go
func square(n int) int {
    return n * n
}
```

Usage:

```go
result := square(5)

fmt.Println(result) // 25
```

### 3.1 Functions without return values

```go
func greet(name string) {
    fmt.Println("Hello", name)
}
```

No return type is specified.

You can simply call:

```
greet("Ankush")
```

### 3.2 Functions with one return value

```go
func getAge() int {
    return 21
}
```

### 3.3 Functions with multiple return values

One of Go's most important features

Unlike many programming languages, Go allows functions to return multiple values directly.

Example:

```go
func calculate(a, b int) (int, int) {
    sum := a + b
    product := a * b

    return sum, product
}
```

Calling:

```go
func main() {
    sum, product := calculate(10, 20)

    fmt.Println(sum)     // 30
    fmt.Println(product) // 200
}
```

Here:

- The first return value is `sum`.
- The second return value is `product`.

The order matters.

```go
return sum, product
```

Must correspond to:

```go
sum, product := calculate(10, 20)
```

#### Why is multiple return functionality useful?

Consider a function that divides two numbers.

In some languages, you might return a special value or throw an exception if division fails.

Go commonly uses multiple returns:

```go
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }

    return a / b, nil
}
```

Calling:

```
result, err := divide(10, 2)

if err != nil {
    fmt.Println(err)
    return
}

fmt.Println(result) // 5
```

This is one of the most important Go programming patterns.

### 3.4 Understanding the **`error`** return value

Go uses the built-in `error` interface to represent failures.

Conceptually:

```go
type error interface {
    Error() string
}
```

A function that can fail often returns:

```
(result, error)
```

Example:

```go
func findUser(id int) (string, error) {
    if id <= 0 {
        return "", errors.New("invalid user ID")
    }

    return "Ankush", nil
}
```

Usage:

```go
name, err := findUser(10)

if err != nil {
    fmt.Println("Error:", err)
    return
}

fmt.Println(name)
```

Why return `nil`?

Because `nil` indicates there was no error.

#### A very important convention

In Go, errors are generally returned explicitly and handled by callers.

You will frequently encounter:

```
value, err := someFunction()

if err != nil {
    return err
}
```

This is not unnecessary boilerplate. It makes failure paths visible.

#### Backend example

Consider a repository function:

```go
func GetUserByID(id int64) (*User, error) {
    if id <= 0 {
        return nil, errors.New("invalid user ID")
    }

    // Database operation would happen here.

    return &User{
        ID:   id,
        Name: "Ankush",
    }, nil
}
```

The caller can independently handle the result and error.

## **3.5 Ignoring return values using **`_`

Sometimes you only need one return value.

```go
func calculate(a, b int) (int, int) {
    return a + b, a * b
}
```

If you only need the sum:

```go
sum, _ := calculate(10, 20)

fmt.Println(sum)
```

The blank identifier `_` discards a value.

You can also discard the first value:

```go
_, product := calculate(10, 20)
```

Important: `_` is not a variable. It does not store anything.

### 3.6 Named return values

Go allows you to name return values in the function signature.

Example:

```go
func calculate(a, b int) (sum int, product int) {
    sum = a + b
    product = a * b

    return
}
```

Here:

- `sum` is a named return variable.
- `product` is another named return variable.
- Both are initialized to their zero values when the function begins.
- A bare `return` returns their current values.

Equivalent explicit return:

```go
func calculate(a, b int) (sum int, product int) {
    sum = a + b
    product = a * b

    return sum, product
}
```

#### When are named return values useful?

They can improve readability when return values have clear meanings.

Example:

```go
func getStats() (total int, average float64) {
    total = 100
    average = 25.0

    return
}
```

However, avoid overusing named returns, especially in long functions where they can make data flow less obvious.

### 3.7 Multiple returns and short declarations

This connects to your earlier question about `:=`.

```go
func getUser() (string, error) {
    return "Ankush", nil
}

func main() {
    name, err := getUser()
}
```

Here, both variables are newly declared.

Now:

```go
func main() {
    var err error

    name, err := getUser()

    fmt.Println(name, err)
}
```

This is valid because `name` is new in the current scope and `err` already exists in the same scope.

It follows the exact same short declaration rule you previously learned.

# 4. Function Types and First-Class Functions

Before variadic functions and closures, you need to understand one important Go concept.

**Functions are first-class values in Go.**

This means functions can be:

- Assigned to variables.
- Passed as arguments to other functions.
- Returned from other functions.
- Stored in structs and maps.
- Used as callbacks.

### 4.1 Assigning a function to a variable

```go
func add(a, b int) int {
    return a + b
}

func main() {
    operation := add

    result := operation(10, 20)

    fmt.Println(result) // 30
}
```

Here:

```go
operation := add
```

We are assigning the function itself to a variable.

Notice the difference:

```go
operation := add
```

This stores a function value.

```go
operation := add(10, 20)
```

This calls the function and stores its returned integer.

### 4.2 Function types

A function itself has a type determined by its parameter and return types.

For example:

```go
func add(a, b int) int {
    return a + b
}
```

Its function type is:

```
func(int, int) int
```

You can declare a variable with this type:

```go
var operation func(int, int) int

operation = add

fmt.Println(operation(10, 20))
```

Another example:

```go
var validator func(string) bool

validator = func(name string) bool {
    return len(name) >= 3
}

fmt.Println(validator("Go"))    // false
fmt.Println(validator("Golang")) // true
```

### 4.3 Passing functions as arguments

This is useful for callbacks and reusable logic.

```go
func calculate(a, b int, operation func(int, int) int) int {
    return operation(a, b)
}

func add(a, b int) int {
    return a + b
}

func multiply(a, b int) int {
    return a * b
}

func main() {
    fmt.Println(calculate(10, 20, add))      // 30
    fmt.Println(calculate(10, 20, multiply)) // 200
}
```

What is happening?

The `calculate` function doesn't know whether it should add, multiply or perform some other operation.

It receives the operation from the caller.

This is called passing behavior as an argument.

### 4.4 Returning functions from functions

Go also allows functions to return other functions.

```go
func getOperation() func(int, int) int {
    return func(a, b int) int {
        return a + b
    }
}

func main() {
    operation := getOperation()

    fmt.Println(operation(10, 20)) // 30
}
```

This concept is particularly important for understanding closures.

# 5. Variadic Functions

Important for APIs and reusable utilities

### 5.1 What is a variadic function?

A variadic function is a function that accepts a variable number of arguments of the same parameter type.

For example:

```go
func sum(numbers ...int) int {
    total := 0

    for _, number := range numbers {
        total += number
    }

    return total
}
```

Now you can call it with different numbers of arguments.

```go
func main() {
    fmt.Println(sum())             // 0
    fmt.Println(sum(10))           // 10
    fmt.Println(sum(10, 20))       // 30
    fmt.Println(sum(10, 20, 30))   // 60
    fmt.Println(sum(1, 2, 3, 4, 5)) // 15
}
```

The function can accept zero or more integer arguments.

#### Syntax

```go
func functionName(parameters ...Type)
```

The `...` before the type indicates a variadic parameter.

Example:

```go
func printNames(names ...string) {
    for _, name := range names {
        fmt.Println(name)
    }
}
```

Usage:

```go
printNames("Ankush", "Rahul", "Aman")
```

### 5.2 How do variadic functions work internally?

This is important.

Inside the function, the variadic parameter behaves like a slice.

Consider:

```go
func sum(numbers ...int) int {
    fmt.Printf("%T\n", numbers)

    total := 0

    for _, number := range numbers {
        total += number
    }

    return total
}
```

Output:

```
[]int
```

Why?

Because Go represents the variadic arguments inside the function as a slice of the specified type.

Conceptually:

```go
func sum(numbers ...int) int
```

can be understood as receiving a slice of integers.

The difference is at the calling site: you can provide individual arguments.

### 5.3 Passing a slice to a variadic function

Suppose you already have a slice:

```go
numbers := []int{10, 20, 30, 40}
```

You cannot directly write:

```
sum(numbers) // Compilation error
```

Because `sum` expects individual integer arguments, not one `[]int` argument.

Instead, use the `...` expansion operator:

```go
result := sum(numbers...)

fmt.Println(result) // 100
```

What does `numbers...` mean?

It expands the slice into individual arguments.

Conceptually:

```
sum(numbers...)
```

is equivalent to:

```
sum(10, 20, 30, 40)
```

This is called slice expansion.

#### Visual understanding

**Original slice**

**10**

**20**

**30**

**40**

numbers...

**Variadic arguments**

**10**

**20**

**30**

**40**

The existing slice elements are passed as the variadic arguments.

An important implementation detail: when a slice is expanded using `...`, the variadic parameter can refer to the same underlying array. It is not necessarily a new independent copy.

For example:

```go
func modify(numbers ...int) {
    numbers[0] = 999
}

func main() {
    arr := []int{10, 20, 30}

    modify(arr...)

    fmt.Println(arr) // [999 20 30]
}
```

This is possible because the expanded variadic parameter can share the original slice's backing array.

### 5.4 Fixed parameters with variadic parameters

You can combine ordinary parameters and variadic parameters.

```go
func printMessage(prefix string, messages ...string) {
    for _, message := range messages {
        fmt.Println(prefix, message)
    }
}
```

Usage:

```go
printMessage("INFO:", "Server started", "Database connected")
```

Output:

```
INFO: Server started
INFO: Database connected
```

Important rule:

**A variadic parameter must be the final parameter in a function declaration.**

Valid:

```go
func example(id int, values ...int)
```

Invalid:

```go
func example(values ...int, id int)
```

Why?

Because the compiler needs to know where the fixed arguments end and the variable number of arguments begins.

Placing the variadic parameter last removes ambiguity.

### 5.5 Variadic functions with different types

A variadic parameter has one specific element type.

For example:

```go
func printValues(values ...any) {
    for _, value := range values {
        fmt.Println(value)
    }
}
```

Usage:

```go
printValues(10, "Ankush", true, 99.99)
```

Why does this work?

Because `any` is an alias for the empty interface:

```go
type any = interface{}
```

Every Go value can be assigned to an `any` variable.

However, you lose some static type information and may need type assertions or type switches to process individual values.

Use `...any` when genuinely accepting heterogeneous values, not as a default for every utility.

### 5.6 Real-world use cases of variadic functions

#### A. Logging utilities

```go
func logMessage(level string, messages ...string) {
    for _, message := range messages {
        fmt.Printf("[%s] %s\n", level, message)
    }
}
```

Usage:

```go
logMessage("INFO", "Server started", "Port: 8080")
```

#### B. Mathematical utilities

```go
func average(numbers ...float64) float64 {
    if len(numbers) == 0 {
        return 0
    }

    total := 0.0

    for _, n := range numbers {
        total += n
    }

    return total / float64(len(numbers))
}
```

#### C. Configuration and functional options

A more advanced application is the functional options pattern.

Imagine configuring an HTTP server.

```go
type Server struct {
    Port    int
    Timeout time.Duration
}

type Option func(*Server)

func WithPort(port int) Option {
    return func(s *Server) {
        s.Port = port
    }
}

func WithTimeout(timeout time.Duration) Option {
    return func(s *Server) {
        s.Timeout = timeout
    }
}

func NewServer(options ...Option) *Server {
    server := &Server{
        Port:    8080,
        Timeout: 5 * time.Second,
    }

    for _, option := range options {
        option(server)
    }

    return server
}
```

Usage:

```go
server := NewServer(
    WithPort(9000),
    WithTimeout(10*time.Second),
)
```

Here, three concepts work together:

- Variadic functions.
- Function types.
- Closures.

You will encounter this design pattern in real Go libraries and production code.

# 6. Closures in Go

One of the most important concepts for advanced Go programming

Closures can initially be confusing because they involve functions and variables from different scopes.

Let's understand them carefully.

### 6.1 What is a closure?

A closure is a function value that can access variables from its surrounding lexical scope, even after the surrounding function has returned.

Read that definition again.

There are two important parts:

1. A function.
2. Access to variables from its surrounding scope.

Example:

```go
func outer() func() {
    message := "Hello Go"

    return func() {
        fmt.Println(message)
    }
}
```

Calling it:

```go
func main() {
    inner := outer()

    inner()
}
```

Output:

```
Hello Go
```

But wait.

The `outer()` function has already finished executing.

How can the returned function still access `message`?

That is the central idea behind closures.

### 6.2 Understanding closures step by step

Consider:

```go
func outer() func() {
    message := "Hello"

    return func() {
        fmt.Println(message)
    }
}
```

Let's execute it mentally.

**Step 1: Call outer**

```go
inner := outer()
```

Execution enters `outer()`.

**Step 2: Create a variable**

```
message := "Hello"
```

A variable named `message` is created in the lexical scope of `outer`.

**Step 3: Create an inner function**

```
func() {
    fmt.Println(message)
}
```

This function refers to `message`, which is outside its own body.

**Step 4: Return the inner function**

```go
return func() {
    fmt.Println(message)
}
```

The inner function is returned.

**Step 5: outer finishes**

The outer function returns, but the returned function still needs access to `message`.

Go ensures that the captured variable remains valid for as long as it is needed.

**Step 6: Call inner**

```
inner()
```

The inner function accesses the captured variable and prints:

```
Hello
```

**Closure execution flow**

**outer()**

Creates `message = "Hello"`

**Inner function created**

Captures access to `message`

**outer() returns**

Outer function execution ends

**inner() called later**

Prints Hello

### 6.3 Closures capture variables, not just values

This distinction is extremely important.

Consider:

```go
func counter() func() int {
    count := 0

    return func() int {
        count++
        return count
    }
}
```

Usage:

```go
func main() {
    c := counter()

    fmt.Println(c()) // 1
    fmt.Println(c()) // 2
    fmt.Println(c()) // 3
}
```

Why?

Because the closure maintains access to the same captured variable.

It doesn't simply capture the initial integer value `0` and create a fresh copy on every call.

The closure modifies the captured variable.

#### Visual representation

**Counter closure**

**Captured variable**

# **count = 3**

**Returned function **`c`

Reads and increments the same count variable

Repeated calls mutate the same captured variable.

### 6.4 Multiple closures can share the same variable

This is another interesting example.

```go
func counter() (func() int, func() int) {
    count := 0

    increment := func() int {
        count++
        return count
    }

    decrement := func() int {
        count--
        return count
    }

    return increment, decrement
}
```

Usage:

```go
func main() {
    inc, dec := counter()

    fmt.Println(inc()) // 1
    fmt.Println(inc()) // 2
    fmt.Println(dec()) // 1
    fmt.Println(inc()) // 2
}
```

Both closures capture and modify the same `count` variable.

This is an important concept: closures can share state.

### 6.5 Closures and lexical scope

Lexical scope means variable visibility is determined by where functions and blocks are written in the source code.

Example:

```go
func outer() {
    name := "Ankush"

    inner := func() {
        fmt.Println(name)
    }

    inner()
}
```

The inner function can access `name` because it is defined within the lexical scope where `name` exists.

But this is invalid:

```go
func outer() {
    name := "Ankush"
}

func inner() {
    // fmt.Println(name) // Undefined
}
```

The second function is not lexically nested inside `outer`.

Closures allow a function value to retain access to the variables from the scope where it was defined.

### 6.6 Closures vs ordinary functions

| Feature                                       | Ordinary function | Closure |
| --------------------------------------------- | ----------------- | ------- |
| Function body                                 | Yes               | Yes     |
| Can accept parameters                         | Yes               | Yes     |
| Can return values                             | Yes               | Yes     |
| Can access outer captured variables           | Not automatically | Yes     |
| Can maintain state through captured variables | Not by itself     | Yes     |
| Can be returned as a function value           | Yes               | Yes     |

Strictly speaking, a closure is still a function value. The distinguishing feature is its access to captured variables.

### 6.7 Closures and memory management

Now let's look at an important internal concept.

Consider:

```go
func createCounter() func() int {
    count := 0

    return func() int {
        count++
        return count
    }
}
```

The returned function needs `count` after `createCounter` returns.

Therefore, the compiler and runtime ensure the captured variable remains alive.

Often this means the variable escapes to heap-managed storage.

But don't assume every closure or captured variable must be heap allocated. The compiler can optimize storage when escape analysis determines that heap allocation isn't necessary.

You can inspect compiler decisions:

```
go build -gcflags="-m" .
```

The important point is that closure lifetime and captured-variable lifetime are connected.

### 6.8 Closures with loops — A classic Go problem

This is an important practical topic, especially when working with goroutines.

Consider:

```go
func main() {
    for i := 0; i < 3; i++ {
        go func() {
            fmt.Println(i)
        }()
    }

    time.Sleep(time.Second)
}
```

In Go versions before Go 1.22, loop variables declared with `:=` in a `for` loop were reused across iterations.

Closures could therefore observe a later value of `i`, rather than the value from the iteration in which they were created.

Go 1.22 changed the loop-variable semantics for modules using Go 1.22 or newer language semantics.

For a modern module, each iteration gets its own loop variable.

Still, explicitly passing the value is a clear and robust technique:

```go
func main() {
    for i := 0; i < 3; i++ {
        go func(n int) {
            fmt.Println(n)
        }(i)
    }
}
```

Here:

- `i` is evaluated when the goroutine is launched.
- Its value is passed into `n`.
- Each goroutine receives its own argument value.

This is particularly useful when writing concurrent backend code.

### 6.9 Practical use cases of closures

#### A. Counter

```go
func NewCounter() func() int {
    count := 0

    return func() int {
        count++
        return count
    }
}
```

Useful for maintaining private state.

#### B. Rate limiter configuration

Closures can capture configuration values.

```go
func NewLimiter(limit int) func() bool {
    count := 0

    return func() bool {
        if count >= limit {
            return false
        }

        count++
        return true
    }
}
```

This is a simplified example without time windows or concurrency protection.

#### C. Middleware

A common Go HTTP middleware pattern uses functions returning functions.

```go
func loggingMiddleware(
    next http.Handler,
) http.Handler {
    return http.HandlerFunc(func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        log.Println("Request:", r.URL.Path)

        next.ServeHTTP(w, r)
    })
}
```

The returned handler function can access `next` from the surrounding scope.

This is one of the most important real-world uses of closures in Go backend development.

#### D. Dependency configuration

```go
func NewHandler(service *UserService) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        user, err := service.GetUser(1)

        if err != nil {
            http.Error(w, err.Error(), http.StatusInternalServerError)
            return
        }

        fmt.Fprintln(w, user.Name)
    }
}
```

The returned handler captures access to `service`.

This allows you to inject dependencies into handlers without relying on global variables.

# 7. Recursion in Go

Important for DSA and problem solving

Recursion is a programming technique where a function calls itself to solve a smaller version of the same problem.

You already encounter recursion in:

- Tree traversal.
- Graph algorithms.
- Backtracking.
- Divide and conquer.
- Dynamic programming.
- File-system traversal.
- Expression parsing.

Let's understand it from the fundamentals to memory-level behavior.

### 7.1 What is recursion?

Consider calculating the factorial of a number.

Mathematically:

\\[ n! = n \times (n-1)! \\]

And:

\\[ 0! = 1 \\]

So:

\\[ 5! = 5 \times 4 \times 3 \times 2 \times 1 = 120 \\]

We can implement this using recursion.

```go
func factorial(n int) int {
    if n == 0 {
        return 1
    }

    return n * factorial(n-1)
}
```

Usage:

```go
fmt.Println(factorial(5)) // 120
```

The function calls itself with a smaller input.

### 7.2 Two essential components of recursion

Every recursive solution must have two important components.

#### A. Base case

The condition that stops recursion.

```go
if n == 0 {
    return 1
}
```

Without a proper base case, recursion may continue until the program runs out of stack space.

#### B. Recursive case

The part where the function calls itself with a smaller or simpler problem.

```go
return n * factorial(n-1)
```

The problem becomes smaller with each call.

**The most important rule:** Every recursive path must eventually reach a terminating condition, unless the recursion is intentionally designed to run indefinitely.

### 7.3 Understanding the call stack

This is where recursion becomes interesting.

Consider:

```go
func factorial(n int) int {
    if n == 0 {
        return 1
    }

    return n * factorial(n-1)
}
```

Calling:

```
factorial(4)
```

What actually happens?

Let's trace it.

#### Step 1: factorial(4)

```go
return 4 * factorial(3)
```

But Go cannot calculate the final result yet because it needs the result of `factorial(3)`.

So it waits.

#### Step 2: factorial(3)

```go
return 3 * factorial(2)
```

Again, it waits.

#### Step 3: factorial(2)

```go
return 2 * factorial(1)
```

Again, it waits.

#### Step 4: factorial(1)

```go
return 1 * factorial(0)
```

#### Step 5: factorial(0)

```go
return 1
```

Now recursion stops.

The pending calls can finally complete.

**Recursive calls — Going deeper**

**factorial(4)**

Waiting for factorial(3)

**factorial(3)**

Waiting for factorial(2)

**factorial(2)**

Waiting for factorial(1)

**factorial(1)**

Waiting for factorial(0)

**factorial(0)**

Returns 1 — Base case

**Returning — Unwinding**

factorial(0)

**1**

factorial(1) = 1 × 1

**1**

factorial(2) = 2 × 1

**2**

factorial(3) = 3 × 2

**6**

factorial(4) = 4 × 6

24

This process is called stack unwinding.

### 7.4 What is the call stack?

The call stack is a memory structure used to manage function calls.

Each function invocation has its own execution state.

Conceptually, a stack frame contains information such as:

- Function parameters.
- Local variables that need storage.
- Return information.
- Other compiler/runtime-required data.

When a function calls another function, another call frame is created.

When a function returns, its frame is removed.

For recursion:

```
factorial(4)
    factorial(3)
        factorial(2)
            factorial(1)
                factorial(0)
```

There are five active function invocations at the deepest point.

This is why recursion consumes stack space.

#### Important Go detail

Go goroutines have dynamically growing stacks.

This means recursion does not have the same tiny fixed-stack limitations associated with some other programming environments.

However, goroutine stacks are not unlimited.

Excessive recursion can still cause stack exhaustion and program failure.

### 7.5 Recursive function vs iterative function

Let's calculate factorial using a loop.

#### Recursive implementation

```go
func factorial(n int) int {
    if n == 0 {
        return 1
    }

    return n * factorial(n-1)
}
```

#### Iterative implementation

```go
func factorial(n int) int {
    result := 1

    for i := 1; i <= n; i++ {
        result *= i
    }

    return result
}
```

Comparison:

| Property               | Recursion                               | Iteration                         |
| ---------------------- | --------------------------------------- | --------------------------------- |
| Mechanism              | Function calls itself                   | Loop                              |
| Base condition         | Base case                               | Loop condition                    |
| Stack usage            | Usually grows with depth                | Usually constant auxiliary space  |
| Readability            | Often natural for recursive structures  | Often simpler for sequential work |
| Function call overhead | Present                                 | No repeated recursive calls       |
| Best suited for        | Trees, divide and conquer, backtracking | Repeated sequential operations    |

For factorial, iteration is generally more straightforward.

For tree traversal, recursion is often more natural.

# 8. Different Types of Recursion

Understanding these patterns is useful for DSA.

### 8.1 Direct recursion

A function directly calls itself.

```go
func printNumbers(n int) {
    if n == 0 {
        return
    }

    fmt.Println(n)

    printNumbers(n - 1)
}
```

Output:

```
5
4
3
2
1
```

### 8.2 Indirect recursion

Two or more functions call each other.

```go
func even(n int) bool {
    if n == 0 {
        return true
    }

    return odd(n - 1)
}

func odd(n int) bool {
    if n == 0 {
        return false
    }

    return even(n - 1)
}
```

Usage:

```go
fmt.Println(even(10)) // true
fmt.Println(odd(10))  // false
```

Here:

```
even() → odd() → even() → odd()
```

This is indirect recursion.

### 8.3 Tail recursion

A recursive function is tail-recursive when the recursive call is the final operation performed by that function.

Example:

```go
func factorial(n, result int) int {
    if n == 0 {
        return result
    }

    return factorial(n-1, n*result)
}
```

Usage:

```go
fmt.Println(factorial(5, 1)) // 120
```

Compare with ordinary factorial:

```go
return n * factorial(n-1)
```

Here, multiplication must happen after the recursive call returns.

In the tail-recursive version:

```go
return factorial(n-1, n*result)
```

All necessary computation is performed before the recursive call.

#### Does Go optimize tail recursion?

No. Go does not guarantee tail-call optimization.

You should not assume tail-recursive functions will use constant stack space.

If you need constant-stack behavior, use iteration.

# 9. Recursion with Arrays and Slices

Let's connect recursion to the data structures you have already studied.

### 9.1 Sum of an array using recursion

```go
func sum(arr []int, index int) int {
    if index == len(arr) {
        return 0
    }

    return arr[index] + sum(arr, index+1)
}
```

Usage:

```go
numbers := []int{10, 20, 30, 40}

fmt.Println(sum(numbers, 0)) // 100
```

Let's understand:

\\[ sum(i) = arr[i] + sum(i+1) \\]

Base case:

\\[ sum(n)=0 \\]

Time complexity:

\\[ O(n) \\]

Auxiliary stack space:

\\[ O(n) \\]

### 9.2 Reverse a slice using recursion

```go
func reverse(arr []int, left, right int) {
    if left >= right {
        return
    }

    arr[left], arr[right] = arr[right], arr[left]

    reverse(arr, left+1, right-1)
}
```

Usage:

```go
numbers := []int{10, 20, 30, 40, 50}

reverse(numbers, 0, len(numbers)-1)

fmt.Println(numbers) // [50 40 30 20 10]
```

Notice something important.

We passed the slice directly, and the original slice was modified because both refer to the same backing array.

### 9.3 Binary search using recursion

```go
func binarySearch(arr []int, left, right, target int) int {
    if left > right {
        return -1
    }

    mid := left + (right-left)/2

    if arr[mid] == target {
        return mid
    }

    if arr[mid] > target {
        return binarySearch(arr, left, mid-1, target)
    }

    return binarySearch(arr, mid+1, right, target)
}
```

Usage:

```go
numbers := []int{10, 20, 30, 40, 50}

index := binarySearch(numbers, 0, len(numbers)-1, 40)

fmt.Println(index) // 3
```

Time complexity:

\\[ O(\log n) \\]

Auxiliary stack space:

\\[ O(\log n) \\]

# 10. Recursion in Trees and Graphs

This is where recursion becomes especially useful.

### 10.1 Binary tree traversal

Consider a binary tree.

```go
type Node struct {
    Value int
    Left  *Node
    Right *Node
}
```

We can implement preorder traversal:

```go
func preorder(root *Node) {
    if root == nil {
        return
    }

    fmt.Println(root.Value)

    preorder(root.Left)
    preorder(root.Right)
}
```

The order is:

1. Visit current node.
2. Traverse left subtree.
3. Traverse right subtree.

Example tree:

**1**

**2**

**3**

Preorder traversal: 1 → 2 → 3

Recursion makes this elegant because every subtree is itself a smaller binary tree.

### 10.2 Depth-first search

DFS is another important application.

```go
func dfs(
    graph map[int][]int,
    node int,
    visited map[int]bool,
) {
    if visited[node] {
        return
    }

    visited[node] = true

    fmt.Println(node)

    for _, neighbor := range graph[node] {
        dfs(graph, neighbor, visited)
    }
}
```

Usage:

```go
graph := map[int][]int{
    1: {2, 3},
    2: {4},
    3: {5},
    4: {},
    5: {},
}

visited := make(map[int]bool)

dfs(graph, 1, visited)
```

Here recursion handles the depth-first traversal.

For very deep graphs, an iterative DFS with an explicit stack can be preferable to avoid excessive call-stack growth.

# 11. Recursion and Backtracking

Backtracking is a particularly important concept for DSA.

It is used when you need to explore different possible choices.

The general pattern is:

1. Choose an option.
2. Explore recursively.
3. Undo the choice.
4. Try another option.

Example: Generate all subsets.

```go
func subsets(nums []int) [][]int {
    result := [][]int{}
    current := []int{}

    var backtrack func(int)

    backtrack = func(index int) {
        if index == len(nums) {
            result = append(result, append([]int(nil), current...))
            return
        }

        // Exclude current element.
        backtrack(index + 1)

        // Include current element.
        current = append(current, nums[index])

        backtrack(index + 1)

        // Undo the choice.
        current = current[:len(current)-1]
    }

    backtrack(0)

    return result
}
```

Usage:

```go
fmt.Println(subsets([]int{1, 2, 3}))
```

There are:

\\[ 2^n \\]

possible subsets.

For three elements, there are eight subsets.

#### Why is copying important here?

Look at:

```
result = append(result, append([]int(nil), current...))
```

We copy `current` before storing it.

Why?

Because `current` is repeatedly modified during backtracking.

If we stored the same underlying slice repeatedly, previously stored results could be affected by later modifications.

This connects directly to your earlier understanding of slice aliasing.

**This is a great example of how Go fundamentals work together.**

# 12. Common Recursion Mistakes

| Mistake                                   | Consequence                 | Solution                          |
| ----------------------------------------- | --------------------------- | --------------------------------- |
| Missing base case                         | Infinite recursion          | Define a stopping condition       |
| Incorrect recursive argument              | Problem doesn't get smaller | Ensure progress                   |
| Incorrect return expression               | Wrong result                | Trace calls manually              |
| Excessive recursion depth                 | Stack exhaustion            | Consider iteration                |
| Recomputing overlapping subproblems       | Poor performance            | Use memoization or DP             |
| Forgetting to copy slices in backtracking | Shared-state bugs           | Clone when storing results        |
| Incorrect pointer handling                | Unexpected mutations        | Understand ownership and aliasing |
| Assuming tail-call optimization           | Unexpected stack growth     | Use loops when needed             |

# 13. Functions, Variadic Functions, Closures and Recursion — Comparison

| Concept            | Main idea                     | Typical use                    |
| ------------------ | ----------------------------- | ------------------------------ |
| Functions          | Reusable operations           | Business logic                 |
| Multiple returns   | Return multiple results       | Result and error               |
| Function values    | Treat functions as data       | Callbacks                      |
| Variadic functions | Accept variable arguments     | Logging, utilities             |
| Closures           | Capture surrounding variables | Middleware, stateful functions |
| Recursion          | Function calls itself         | Trees, DFS, backtracking       |

## 14. Practical Exercises

- [ ] Implement each exercise yourself rather than copying the examples.

### Level 1 — Functions

- [ ] Implement addition, subtraction, multiplication and division.

- [ ] Create functions with different parameter types.

- [ ] Implement functions returning multiple values.

- [ ] Implement a function returning a value and an error.

- [ ] Create a named-return function.

- [ ] Pass an array and a slice to functions and compare behavior.

- [ ] Pass a pointer to a function and modify the original value.

- [ ] Create a function that accepts another function as an argument.

- [ ] Create a function that returns another function.

### Level 2 — Variadic Functions

- [ ] Implement a variadic sum function.

- [ ] Implement a variadic product function.

- [ ] Find the maximum of variable arguments.

- [ ] Find the average of variable arguments.

- [ ] Pass an existing slice using ...

- [ ] Create a logging utility using variadic strings.

- [ ] Create a generic configuration function using variadic options.

- [ ] Implement a functional options pattern for a server.

### Level 3 — Closures

- [ ] Create a counter using a closure.

- [ ] Create a counter that can increment and decrement.

- [ ] Create two closures sharing the same variable.

- [ ] Implement a closure-based multiplier.

- [ ] Implement a configurable validator.

- [ ] Implement a simple rate limiter using a closure.

- [ ] Create an HTTP middleware using closures.

- [ ] Experiment with closures inside loops and goroutines.

- [ ] Inspect closure escape analysis using compiler flags.

### Level 4 — Recursion

- [ ] Calculate factorial recursively.

- [ ] Calculate Fibonacci recursively.

- [ ] Find the sum of an array recursively.

- [ ] Reverse an array recursively.

- [ ] Implement recursive binary search.

- [ ] Implement recursive power calculation.

- [ ] Implement GCD using recursion.

- [ ] Implement preorder, inorder and postorder traversal.

- [ ] Implement DFS recursively.

- [ ] Generate all subsets using backtracking.

- [ ] Generate permutations of an array.

- [ ] Solve the N-Queens problem.

# 15. Real-World Backend Applications

Connect these topics with your planned projects.

| Project                | Functions concepts you will use                          |
| ---------------------- | -------------------------------------------------------- |
| URL Shortener          | Multiple returns, error handling, function decomposition |
| Job Queue              | Function types, closures, callbacks                      |
| Worker Pool            | Functions, closures, goroutines                          |
| HTTP Middleware        | Closures, function types                                 |
| Configuration System   | Variadic functions, functional options                   |
| In-memory Cache        | Closures, functions, concurrency                         |
| Recursive File Scanner | Recursion                                                |
| Tree-based Scheduler   | Recursion, function composition                          |

A particularly important connection is the job queue.

Consider:

```go
type JobFunc func() error

type Job struct {
    ID string
    Run JobFunc
}
```

Now different jobs can execute different functions:

```go
job := Job{
    ID: "job-1",
    Run: func() error {
        fmt.Println("Processing job")
        return nil
    },
}
```

This is a practical example of function values being used as part of a system's design.

# 16. Official Go Documentation

Study these resources after implementing the examples.

**Go specification — Function declarations**

Parameters, signatures, return values and function types.

[Read function declarations](https://go.dev/ref/spec?utm_source=chatgpt.com#Function_declarations)

**Go specification — Return statements**

Multiple and named return values.

[Read return statements](https://go.dev/ref/spec?utm_source=chatgpt.com#Return_statements)

**Go specification — Function literals**

Function values and closures.

[Read function literals](https://go.dev/ref/spec?utm_source=chatgpt.com#Function_literals)

**Go specification — Passing arguments**

Understand how function arguments are evaluated and passed.

[Read function calls](https://go.dev/ref/spec?utm_source=chatgpt.com#Calls)

**Go Blog — Defer, Panic and Recover**

An important next step for understanding function execution and error handling.

[Read the Go blog](https://go.dev/blog/defer-panic-and-recover?utm_source=chatgpt.com)

# 17. Final Mastery Test

Before moving to pointers and structs, make sure you can answer these:

**Functions**

1. What is the difference between parameters and arguments?
2. Is Go pass-by-value or pass-by-reference?
3. How does passing a pointer allow modification of the original value?
4. Why can modifying a slice inside a function modify the caller's data?
5. How do multiple return values work?
6. Why does Go commonly return `(value, error)`?
7. What are named return values?
8. What are function types?
9. How can functions be passed as arguments and returned from functions?


**Variadic functions**
10. What does `...` mean in a function declaration?
11. How are variadic arguments represented inside a function?
12. Why do we use `numbers...` when passing an existing slice?
13. Why must a variadic parameter be the last parameter?
14. When would you use `...any`?


**Closures**
15. What exactly is a closure?
16. What does capturing a variable mean?
17. Why can a closure access a variable after the outer function returns?
18. Do closures capture variables or simply copy their initial values?
19. How can multiple closures share state?
20. How are closures used in HTTP middleware?
21. How can closure variables affect memory allocation?
22. What changed about loop-variable capture in Go 1.22?


**Recursion**
23. What is a base case?
24. What is a recursive case?
25. How does the call stack work?
26. What is stack unwinding?
27. What is the difference between direct and indirect recursion?
28. What is tail recursion?
29. Does Go optimize tail recursion?
30. When should you prefer iteration over recursion?
31. How does recursion help with tree traversal and DFS?
32. Why do we copy slices when storing results in backtracking?

## **My recommended learning order**

Don't study all four topics with equal depth at the same time.

| Priority | Topic              | What to master                                       |
| -------- | ------------------ | ---------------------------------------------------- |
| 1        | Functions          | Parameters, arguments, returns, errors               |
| 2        | Function types     | Passing and returning functions                      |
| 3        | Variadic functions | `...`, slice expansion                               |
| 4        | Closures           | Captured variables, shared state, middleware         |
| 5        | Recursion          | Call stack, base cases, tree traversal, backtracking |
