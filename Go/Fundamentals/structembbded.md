# Part 1 — Struct Embedding

## 1. What is struct embedding?

Struct embedding is a Go feature that allows you to include one type inside another struct without explicitly giving the embedded field a name.

It is commonly used to achieve **composition and code reuse**.

Consider two structs:

```
type Address struct {
    City    string
    State   string
    Country string
}

type User struct {
    Name    string
    Age     int
    Address Address
}
```

Here, `User` contains an `Address` field.

You access it using:

```
user.Address.City
```

This is ordinary struct composition using a named field.

Now consider:

```
type User struct {
    Name string
    Age  int
    Address
}
```

Here, `Address` is embedded.

You can access its fields directly:

```
user.City
user.State
user.Country
```

You can also access them through the embedded field:

```
user.Address.City
```

Both work.

### Complete example

```
package main

import "fmt"

type Address struct {
    City    string
    State   string
    Country string
}

type User struct {
    Name string
    Age  int
    Address
}

func main() {
    user := User{
        Name: "Rahul",
        Age:  21,
        Address: Address{
            City:    "Ropar",
            State:   "Punjab",
            Country: "India",
        },
    }

    fmt.Println(user.Name)
    fmt.Println(user.City)
    fmt.Println(user.Address.City)
}
```

Output:

```
Rahul
Ropar
Ropar
```

**Important:** Embedding does not copy the embedded struct's fields into the outer struct as independent fields. The embedded type remains a field of the outer struct. Go simply promotes certain selectors to make access more convenient.

## 2. Named field vs embedded field

Understand the difference carefully.

**Named field:**

```
type User struct {
    Name    string
    Address Address
}
```

Access:

```
user.Address.City
```

**Embedded field:**

```
type User struct {
    Name string
    Address
}
```

Access:

```
user.City
```

Comparison:

| Feature           | Named field         | Embedded field                     |
| ----------------- | ------------------- | ---------------------------------- |
| Field declaration | `Address Address`   | `Address`                          |
| Field name        | Explicitly declared | Embedded type's name               |
| Access            | `user.Address.City` | `user.City` or `user.Address.City` |
| Field promotion   | No                  | Yes                                |
| Composition       | Yes                 | Yes                                |

Both approaches are composition. Embedding additionally promotes selectors.

## 3. How does field promotion work?

Suppose you have:

```
type Engine struct {
    Horsepower int
}

type Car struct {
    Brand string
    Engine
}
```

You can access the embedded field directly:

```
car := Car{
    Brand: "BMW",
    Engine: Engine{
        Horsepower: 300,
    },
}

fmt.Println(car.Horsepower)
```

Why does `car.Horsepower` work?

Because Go promotes the fields of an embedded struct into the outer struct's selector namespace.

Conceptually:

**Struct composition**

**Car**

`Brand: "BMW"`

**Embedded Engine**

`Horsepower: 300`

`car.Horsepower` is shorthand for `car.Engine.Horsepower`.

The embedded field still exists as `car.Engine`. Promotion does not physically flatten the memory layout.

## 4. Embedding methods

Embedding becomes particularly powerful when the embedded type has methods.

Consider:

```
type Logger struct{}

func (l Logger) Log(message string) {
    fmt.Println("[LOG]:", message)
}

type UserService struct {
    Logger
}
```

Now:

```
func main() {
    service := UserService{}

    service.Log("Creating user")
}
```

Output:

```
[LOG]: Creating user
```

We didn't define `Log()` on `UserService`.

It is promoted from the embedded `Logger` type.

You can also call it explicitly:

```
service.Logger.Log("Creating user")
```

Both are valid.

### Why is this useful?

Imagine multiple backend components need logging:

```
type UserService struct {
    Logger
}

type OrderService struct {
    Logger
}

type PaymentService struct {
    Logger
}
```

Each can use the promoted logging method.

However, this is not necessarily the best production logging architecture. In many applications, explicit logger dependencies are preferable because they make dependencies and configuration easier to understand.

The purpose here is to understand the language feature.

## 5. Embedding with pointer receivers

Now let's connect embedding with the pointer-receiver concepts you previously studied.

```
type Logger struct{}

func (l *Logger) Log(message string) {
    fmt.Println("[LOG]:", message)
}

type UserService struct {
    Logger
}
```

Usage:

```
func main() {
    service := UserService{}

    service.Log("User created")
}
```

This works because `service` is addressable, so Go can take the address of its embedded `Logger` field for the method call.

Conceptually:

```
(&service.Logger).Log("User created")
```

### Embedding a pointer

You can also embed a pointer:

```
type UserService struct {
    *Logger
}
```

Initialize it:

```
service := UserService{
    Logger: &Logger{},
}

service.Log("User created")
```

The pointer is embedded instead of a Logger value.

There is an important difference:

```
service := UserService{}
service.Log("User created")
```

Here, `service.Logger` is nil.

Calling a pointer-receiver method that dereferences the receiver will panic.

If the method safely handles a nil receiver, it may work, but don't assume that every method does.

**Practical rule:** Initialize embedded pointers before using promoted methods that require a valid receiver.

## 6. Embedding and method sets

This is an important connection to interfaces.

Suppose:

```
type Logger struct{}

func (l Logger) Log() {
    fmt.Println("Logging")
}

func (l *Logger) Flush() {
    fmt.Println("Flushing")
}
```

Now embed `Logger` by value:

```
type Service struct {
    Logger
}
```

The method sets are:

| Outer type | Promoted methods   |
| ---------- | ------------------ |
| `Service`  | `Log()`            |
| `*Service` | `Log()`, `Flush()` |

Why?

When a struct embeds a type `T`:

- The method set of `T` and `*T` are promoted into the method sets of the outer `T` and `*T`, respectively, according to the embedding rules.
- More precisely, for an embedded field of type `T`, the outer `T` method set gets promoted methods with receiver `T`, and the outer `*T` method set gets methods with receiver `T` or `*T`.

If instead you embed `*Logger`:

```
type Service struct {
    *Logger
}
```

Then both `Service` and `*Service` have the promoted methods from the embedded pointer type, subject to the specification's method-set rules.

This matters when satisfying interfaces.

For example:

```
type LoggerFlusher interface {
    Log()
    Flush()
}
```

A `*Service` with embedded `Logger` satisfies `LoggerFlusher`, but a `Service` value does not.

## 7. Embedding multiple structs

Go allows you to embed multiple types.

```
type Logger struct{}

func (l Logger) Log(message string) {
    fmt.Println("[LOG]:", message)
}

type Metrics struct{}

func (m Metrics) Track(name string) {
    fmt.Println("[METRIC]:", name)
}

type UserService struct {
    Logger
    Metrics
}
```

Now:

```
service := UserService{}

service.Log("Creating user")
service.Track("user_created")
```

This is useful for combining independent capabilities.

However, avoid using embedding as a way to build a giant collection of unrelated methods. Composition should express meaningful relationships.

## 8. Name conflicts and ambiguous selectors

What happens when two embedded structs have fields or methods with the same name?

Example:

```
type A struct {
    Name string
}

type B struct {
    Name string
}

type User struct {
    A
    B
}
```

Now:

```
user := User{}

fmt.Println(user.Name) // Compile-time error: ambiguous selector
```

Why?

Both embedded types promote a field named `Name` at the same depth.

Go cannot decide which one you mean.

Use explicit selectors:

```
fmt.Println(user.A.Name)
fmt.Println(user.B.Name)
```

### Outer field takes precedence

Consider:

```
type Address struct {
    City string
}

type User struct {
    City string
    Address
}
```

Now:

```
user := User{
    City: "Delhi",
    Address: Address{
        City: "Ropar",
    },
}

fmt.Println(user.City)         // Delhi
fmt.Println(user.Address.City) // Ropar
```

The outer field wins because it is at a shallower selector depth.

This same selector-depth principle applies to promoted methods.

## 9. Embedding is not inheritance

This is probably the most important design distinction.

If you come from C++ or Java, embedding may look like inheritance.

But Go does not have traditional class inheritance.

Consider:

```
type Animal struct{}

func (a Animal) Eat() {
    fmt.Println("Eating")
}

type Dog struct {
    Animal
}

func main() {
    dog := Dog{}

    dog.Eat()
}
```

`Dog` can call `Eat()` because the method is promoted.

But this does not mean `Dog` is a subtype of `Animal`.

For example, Go does not automatically allow:

```
func Feed(a Animal) {}

dog := Dog{}

// Feed(dog) // Compile-time error
```

Why?

Because `Dog` and `Animal` are different types.

Embedding promotes selectors; it does not create an inheritance relationship or implicit assignability.

### Composition vs inheritance

| Traditional inheritance              | Go embedding                                             |
| ------------------------------------ | -------------------------------------------------------- |
| Establishes an inheritance hierarchy | Combines types                                           |
| Often creates subtype relationships  | Does not create subtyping                                |
| Inherited methods may be overridden  | Promoted selectors can be shadowed by outer declarations |
| Can couple child and parent classes  | Encourages composition                                   |
| Common in OOP languages              | Native Go feature                                        |

**Remember:** Embedding is a mechanism for composition and selector promotion, not inheritance.

# Part 2 — Exported vs Unexported Identifiers

## 10. What are exported and unexported identifiers?

Go uses capitalization to control whether an identifier is accessible outside its package.

There are two categories:

- Exported identifiers: names beginning with an uppercase Unicode letter.
- Unexported identifiers: names beginning with a lowercase Unicode letter.

This applies to:

- Types.
- Functions.
- Methods.
- Variables.
- Constants.
- Struct fields.
- Package-level declarations.

Example:

```
package user

type User struct {
    ID       int
    Name     string
    password string
}

func NewUser(name, password string) *User {
    return &User{
        Name:     name,
        password: password,
    }
}

func (u *User) GetName() string {
    return u.Name
}

func (u *User) validatePassword() bool {
    return len(u.password) >= 8
}
```

Let's classify them:

| Identifier         | Visibility |
| ------------------ | ---------- |
| `User`             | Exported   |
| `ID`               | Exported   |
| `Name`             | Exported   |
| `password`         | Unexported |
| `NewUser`          | Exported   |
| `GetName`          | Exported   |
| `validatePassword` | Unexported |

The distinction is package-level accessibility, not object-oriented public/private inheritance.

## 11. What is a package?

Before understanding visibility, you need to understand packages.

A package is a collection of Go source files grouped together under the same package declaration.

Example project:

```
myapp/
│
├── go.mod
│
├── main.go
│
└── user/
    └── user.go
```

`user/user.go`:

```
package user

type User struct {
    ID   int
    Name string
}

func NewUser(id int, name string) *User {
    return &User{
        ID:   id,
        Name: name,
    }
}
```

`main.go`:

```
package main

import (
    "fmt"
    "myapp/user"
)

func main() {
    u := user.NewUser(1, "Rahul")

    fmt.Println(u.ID)
    fmt.Println(u.Name)
}
```

Here:

- `user` is the imported package name.
- `NewUser` is exported.
- `User` is exported.
- `ID` and `Name` are exported.

The `main` package can access these identifiers.

But if you add an unexported field:

```
type User struct {
    ID       int
    Name     string
    password string
}
```

This is not allowed from `main`:

```
u := user.NewUser(1, "Rahul")

fmt.Println(u.password) // Compile-time error
```

The `password` field is unexported from package `user`.

## 12. Exported and unexported functions

Consider:

```
package calculator

func Add(a, b int) int {
    return a + b
}

func subtract(a, b int) int {
    return a - b
}
```

Another package can call:

```
calculator.Add(10, 5)
```

But cannot call:

```
calculator.subtract(10, 5)
```

The lowercase name prevents access from another package.

Why is this useful?

Because you may want to expose only the functionality that other packages need.

Internal helper functions can remain unexported.

This reduces accidental coupling and makes package APIs easier to maintain.

## 13. Exported and unexported struct fields

This is especially important for designing backend models.

Consider:

```
package account

type Account struct {
    ID      int64
    balance float64
}
```

Another package can:

```
acc := account.Account{
    ID: 1,
}
```

But it cannot initialize `balance` directly:

```
acc := account.Account{
    ID:      1,
    balance: 5000, // Compile-time error
}
```

The field is unexported.

How do you allow controlled access?

Use methods.

```
package account

type Account struct {
    ID      int64
    balance float64
}

func (a *Account) Deposit(amount float64) error {
    if amount <= 0 {
        return errors.New("invalid deposit amount")
    }

    a.balance += amount
    return nil
}

func (a Account) Balance() float64 {
    return a.balance
}
```

Now external packages can interact with the balance through methods:

```
acc := account.Account{
    ID: 1,
}

err := acc.Deposit(1000)
if err != nil {
    return
}

fmt.Println(acc.Balance())
```

They cannot directly bypass the deposit validation by assigning to `balance`.

**Encapsulation through package visibility**

**External package**

- Can call `Deposit()`
- Can call `Balance()`
- Can read exported `ID`
- Cannot directly access `balance`

**Account package**

- Owns the internal `balance` field
- Validates deposits
- Controls how balance is read and modified

This is one of the most useful applications of exported and unexported identifiers.

## 14. Can an exported struct have unexported fields?

Absolutely. This is a common Go design pattern.

Example:

```
type Server struct {
    Host     string
    Port     int
    password string
}
```

The type itself is exported, but one field is not.

This allows external packages to use `Server` while keeping selected internal details inaccessible.

You may also have a struct with all fields unexported:

```
type Cache struct {
    data map[string]string
}
```

If you provide exported constructors and methods, external packages can still use the cache:

```
func NewCache() *Cache {
    return &Cache{
        data: make(map[string]string),
    }
}

func (c *Cache) Set(key, value string) {
    c.data[key] = value
}

func (c *Cache) Get(key string) (string, bool) {
    value, ok := c.data[key]
    return value, ok
}
```

This is a clean way to hide internal implementation details.

## 15. Important: Unexported does not mean inaccessible everywhere

Suppose you have:

```
package user

type User struct {
    Name     string
    password string
}

func (u *User) SetPassword(password string) {
    u.password = password
}
```

Another file in the same `user` package can access `password`:

```
package user

func resetPassword(u *User) {
    u.password = "new-password"
}
```

This works even though it is a different file.

Why?

Because the visibility boundary is the package, not the source file.

All files belonging to the same package can access its unexported identifiers.

## 16. Package naming and imports

Let's understand how Go resolves package visibility.

Suppose your project looks like:

```
backend/
│
├── go.mod
│
├── main.go
│
├── user/
│   └── user.go
│
└── order/
    └── order.go
```

Your module name in `go.mod` might be:

```
module example.com/backend
```

Now import the user package:

```
import "example.com/backend/user"
```

Use exported identifiers:

```
u := user.NewUser("Rahul")
```

You cannot access unexported declarations from that package.

**Important distinction:** The `package` declaration groups source files, whereas the module defines a collection of packages and their import paths.

## 17. Exported identifiers and embedding

Now combine the two topics.

Suppose package `logger` contains:

```
package logger

type Logger struct {
    Prefix string
}

func (l Logger) Log(message string) {
    fmt.Println(l.Prefix, message)
}
```

Another package can embed it:

```
package service

import "example.com/backend/logger"

type UserService struct {
    logger.Logger
}
```

Usage:

```
service := UserService{
    Logger: logger.Logger{
        Prefix: "[USER]",
    },
}

service.Log("User created")
```

This works because:

- `Logger` is exported.
- `Prefix` is exported.
- `Log` is exported.

Now imagine `Logger` had an unexported field:

```
package logger

type Logger struct {
    Prefix string
    file   string
}
```

The external package can embed `Logger`, but it cannot directly access `file`.

This demonstrates how embedding and package visibility work together.

### What if the embedded type itself is unexported?

You can embed an unexported type from another package only if that type is accessible—which it isn't by its unexported name.

Within the same package, embedding unexported types is perfectly valid:

```
type internalLogger struct{}

type UserService struct {
    internalLogger
}
```

Its promoted exported methods, if any, can be accessible outside the package through the outer exported type, subject to normal selector rules. The unexported embedded field itself cannot be referred to by its name outside the package.

# Part 3 — Practical Backend Design

## 18. Designing a package with controlled visibility

Imagine you're building a job queue.

You want users of the package to:

- Create a queue.
- Submit jobs.
- Retrieve job status.

But you don't want them to directly modify internal queue storage.

A possible design:

```
package queue

import "errors"

type Job struct {
    ID     string
    Status string
}

type Queue struct {
    jobs map[string]Job
}

func NewQueue() *Queue {
    return &Queue{
        jobs: make(map[string]Job),
    }
}

func (q *Queue) Enqueue(job Job) error {
    if job.ID == "" {
        return errors.New("job ID is required")
    }

    if _, exists := q.jobs[job.ID]; exists {
        return errors.New("job already exists")
    }

    q.jobs[job.ID] = job
    return nil
}

func (q *Queue) GetJob(id string) (Job, bool) {
    job, ok := q.jobs[id]
    return job, ok
}
```

External package:

```
package main

import (
    "fmt"
    "example.com/backend/queue"
)

func main() {
    q := queue.NewQueue()

    job := queue.Job{
        ID:     "job-101",
        Status: "pending",
    }

    err := q.Enqueue(job)
    if err != nil {
        panic(err)
    }

    result, ok := q.GetJob("job-101")
    if ok {
        fmt.Println(result)
    }
}
```

Here:

| Identifier | Visibility |
| ---------- | ---------- |
| `Job`      | Exported   |
| `ID`       | Exported   |
| `Status`   | Exported   |
| `Queue`    | Exported   |
| `jobs`     | Unexported |
| `NewQueue` | Exported   |
| `Enqueue`  | Exported   |
| `GetJob`   | Exported   |

This is a useful package design because the caller can use the queue without knowing how its internal storage works.

One production consideration: this in-memory implementation is not concurrency-safe. A real job queue would need synchronization or a suitable storage/coordination mechanism.

# Part 4 — Common Mistakes

## 19. Things to avoid

| Mistake                                                        | Correct understanding                                       |
| -------------------------------------------------------------- | ----------------------------------------------------------- |
| Assuming embedding is inheritance                              | Embedding is composition with selector promotion            |
| Assuming embedded fields are physically flattened              | The embedded field remains part of the struct               |
| Embedding everything to avoid writing methods                  | Use embedding only when it expresses meaningful composition |
| Forgetting that two embedded fields can have conflicting names | Use explicit selectors                                      |
| Assuming lowercase fields are private to one struct            | They are unexported at the package level                    |
| Exporting every field                                          | Expose only the API external packages need                  |
| Assuming exported types must have exported fields              | Exported types can hide internal state                      |
| Assuming another file cannot access an unexported field        | Files in the same package can access it                     |
| Exposing mutable internal maps or slices                       | This can bypass encapsulation                               |
| Forgetting nil embedded pointers                               | Initialize them before methods that require valid receivers |

# Part 5 — Practical Exercises

These exercises will help you understand the concepts through implementation.

**Practice tracker**

0/19 completed

**Struct embedding**

Create an Address struct and embed it in User.

Create a Car struct that embeds Engine and access Horsepower directly.

Create a Logger struct with a Log() method and embed it in UserService.

Embed two different structs in one service and use their promoted methods.

Create two embedded structs with a conflicting field name and resolve the ambiguity.

Demonstrate embedding a pointer and explain what happens when it is nil.

Create an interface satisfied by a type through an embedded type's promoted methods.

**Exported and unexported identifiers**

Create a package with an exported struct and an unexported field.

Create an exported constructor that initializes unexported fields.

Add methods to read and modify internal state safely.

Create an unexported helper function and call it from another file in the same package.

Try accessing an unexported field from another package and observe the compiler error.

Create a cache package with an unexported map and exported Set() and Get() methods.

Create a queue package that hides its internal storage.

**Combined backend design**

Create a Logger package and embed its exported Logger type in a service.

Build a JobQueue struct with unexported internal state.

Expose only the operations needed by external packages.

Create a small application with separate user, queue, and main packages.

Add tests for the public behavior without accessing private implementation details.

Reset progress

## 20. Interview questions

Make sure you can answer these:

**Struct embedding**

1. What is struct embedding?
2. How is embedding different from a named struct field?
3. What is field promotion?
4. How are methods promoted?
5. What happens when two embedded structs have the same field name?
6. What happens when an outer struct defines a method with the same name as an embedded type's method?
7. Does embedding create inheritance?
8. How does embedding affect method sets and interface satisfaction?
9. What is the difference between embedding `T` and `*T`?

**Exported and unexported identifiers**

10. How does Go determine whether an identifier is exported?
11. What is the visibility boundary in Go?
12. Can an exported struct have unexported fields?
13. Can another file in the same package access unexported fields?
14. How can an external package interact with unexported fields?
15. Why is encapsulation important for backend package design?
16. What happens when you embed an unexported type from another package?

## 21. Official documentation

Read these resources in order:

1. [Go Tour — Structs](https://go.dev/tour/moretypes/2?utm_source=chatgpt.com)
2. [Go specification — Struct types](https://go.dev/ref/spec?utm_source=chatgpt.com#Struct_types)
3. [Go specification — Selectors](https://go.dev/ref/spec?utm_source=chatgpt.com#Selectors)
4. [Go specification — Method sets](https://go.dev/ref/spec?utm_source=chatgpt.com#Method_sets)
5. [Go specification — Exported identifiers](https://go.dev/ref/spec?utm_source=chatgpt.com#Exported_identifiers)
6. [Effective Go — Embedding](https://go.dev/doc/effective_go?utm_source=chatgpt.com#embedding)

# Final revision

**Struct embedding**

- Embedding combines types through composition.
- Embedded fields are accessible through promoted selectors.
- Methods can also be promoted.
- Name conflicts require explicit selectors.
- Outer declarations can shadow promoted selectors.
- Embedding does not create inheritance or subtyping.
- Embedded pointer fields need appropriate initialization.

**Exported vs unexported**

- Uppercase first letter means exported.
- Lowercase first letter means unexported.
- Visibility is controlled at the package level.
- Exported types can contain unexported fields.
- Constructors and methods can expose controlled access.
- Encapsulation protects internal implementation details.
