# Structs and Methods in Go — Deep Dive

# Part 1 — Structs

## 1. What is a struct?

A struct is a user-defined type that groups multiple fields, potentially of different types, into one logical unit.

Consider an application that stores student information.

Without a struct:

```
package main

func main() {
    id := 101
    name := "Rahul"
    age := 21
    marks := 85.5
}
```

As the application grows, managing related variables separately becomes difficult.

Instead, create a struct:

```
type Student struct {
    ID    int
    Name  string
    Age   int
    Marks float64
}
```

Now you can represent a student as one value.

```
func main() {
    student := Student{
        ID:    101,
        Name:  "Rahul",
        Age:   21,
        Marks: 85.5,
    }
}
```

Here:

- `type` declares a new type.
- `Student` is the type name.
- `struct` specifies that the type is a structure.
- `ID`, `Name`, `Age`, and `Marks` are fields.
- Each field has a declared type.

A struct can contain fields of different types, including other structs, arrays, slices, maps, pointers, interfaces, and function values.

## 2. Declaring and initializing structs

Go offers several ways to create struct values.

**A. Zero-value initialization**

```
type User struct {
    ID    int
    Name  string
    Email string
    Age   int
}

func main() {
    var user User

    fmt.Println(user)
}
```

Output:

```
{0   0}
```

Every field receives its type's zero value.

| Field type  | Zero value |
| ----------- | ---------- |
| `int`       | `0`        |
| `float64`   | `0`        |
| `bool`      | `false`    |
| `string`    | `""`       |
| `pointer`   | `nil`      |
| `slice`     | `nil`      |
| `map`       | `nil`      |
| `interface` | `nil`      |

This is important because Go structs don't need constructors to be initialized safely.

**B. Keyed field initialization**

```
user := User{
    ID:    1,
    Name:  "Ankush",
    Email: "ankush@example.com",
    Age:   21,
}
```

This is generally the preferred style.

Advantages:

- Readable.
- Field order doesn't matter.
- You can omit fields and let them receive zero values.
- Adding fields later doesn't break existing keyed literals.

**C. Positional initialization**

```
user := User{1, "Ankush", "ankush@example.com", 21}
```

This is allowed, but it has limitations:

- You must provide values in field order.
- You must specify every field.
- Changing field order can break code.

Use keyed initialization for most application structs.

**D. Using a pointer to a struct**

```
user := &User{
    ID:   1,
    Name: "Ankush",
    Age:  21,
}
```

The variable `user` has type `*User`.

You can access fields directly:

```
fmt.Println(user.Name)
```

Go automatically dereferences the pointer for struct field access.

You don't need:

```
fmt.Println((*user).Name)
```

## 3. Struct fields and field visibility

Go does not use `public`, `private`, or `protected` keywords.

Instead, it uses capitalization.

```
type User struct {
    ID       int
    Name     string
    password string
}
```

- `ID` and `Name` begin with uppercase letters: they are exported.
- `password` begins with a lowercase letter: it is unexported.

An exported field can be accessed from another package.

An unexported field can only be accessed directly within the package where it is declared.

For example:

```
package models

type User struct {
    ID       int
    Name     string
    password string
}
```

Another package can do:

```
user := models.User{
    ID:   1,
    Name: "Rahul",
}
```

But it cannot directly access:

```
user.password
```

This is Go's package-level encapsulation model.

**Important:** Unexported does not mean private to a particular struct. It means inaccessible by its unqualified name from outside the declaring package.

## 4. Accessing and modifying struct fields

Use the dot operator.

```
type Product struct {
    Name  string
    Price float64
    Stock int
}

func main() {
    product := Product{
        Name:  "Keyboard",
        Price: 1200,
        Stock: 10,
    }

    fmt.Println(product.Name)

    product.Price = 1500
    product.Stock--

    fmt.Println(product)
}
```

Struct values are mutable when you have an addressable value.

You can also modify fields through a pointer:

```
product := &Product{
    Name:  "Keyboard",
    Price: 1200,
    Stock: 10,
}

product.Stock = 9
```

## 5. Structs are value types

This is one of the most important concepts to understand.

When you assign one struct variable to another, Go copies the struct's fields.

```
type User struct {
    Name string
    Age  int
}

func main() {
    user1 := User{
        Name: "Rahul",
        Age:  21,
    }

    user2 := user1

    user2.Name = "Ankush"

    fmt.Println(user1.Name) // Rahul
    fmt.Println(user2.Name) // Ankush
}
```

Why?

Because `user2 := user1` creates a copy of the struct value.

Conceptually:

**After **`user2 := user1`

**user1**

- Name: Rahul
- Age: 21

**user2**

- Name: Rahul
- Age: 21

Two independent struct values. Modifying one does not modify the other.

This applies to arrays too: assigning an array copies its elements.

However, there is an important detail.

### Structs containing reference-like fields

Consider:

```
type User struct {
    Name   string
    Skills []string
}

func main() {
    user1 := User{
        Name:   "Rahul",
        Skills: []string{"Go", "C++"},
    }

    user2 := user1

    user2.Skills[0] = "Python"

    fmt.Println(user1.Skills)
    fmt.Println(user2.Skills)
}
```

Output:

```
[Python C++]
[Python C++]
```

Why did modifying `user2` affect `user1`?

Because the struct itself was copied, but its slice field contains a slice descriptor pointing to a shared backing array.

The same general idea applies to maps.

```
type User struct {
    Name     string
    Metadata map[string]string
}
```

Copying this struct copies the map value, but both copies refer to the same underlying map.

**Key takeaway:** A struct assignment copies its fields. Whether the data behind those fields is shared depends on the field types.

This is especially important when designing data models and passing objects between services.

## 6. Nested structs

A struct can contain another struct.

```
type Address struct {
    City    string
    State   string
    Country string
}

type User struct {
    ID      int
    Name    string
    Address Address
}
```

Initialize it:

```
user := User{
    ID:   1,
    Name: "Rahul",
    Address: Address{
        City:    "Ropar",
        State:   "Punjab",
        Country: "India",
    },
}
```

Access nested fields:

```
fmt.Println(user.Address.City)
```

Why is this useful?

Real-world entities naturally contain smaller entities.

For example:

- User → Address.
- Order → Customer and Items.
- Employee → Department.
- Product → Category and Pricing.
- URL → Owner and Metadata.

Nested structs improve logical organization and make data models easier to understand.

## 7. Anonymous structs

Go allows you to create a struct without declaring a named type.

```
user := struct {
    Name string
    Age  int
}{
    Name: "Rahul",
    Age:  21,
}
```

This is called an anonymous struct.

Useful for:

- Temporary data.
- Small test cases.
- Grouping related values locally.
- JSON request/response structures in limited situations.

For reusable domain models, prefer named structs.

## 8. Struct tags

Struct tags are metadata attached to fields.

They are commonly used by encoding packages, validation libraries, and ORMs.

```
type User struct {
    ID    int    `json:"id"`
    Name  string `json:"name"`
    Email string `json:"email"`
}
```

Consider JSON encoding:

```
package main

import (
    "encoding/json"
    "fmt"
)

type User struct {
    ID    int    `json:"id"`
    Name  string `json:"name"`
    Email string `json:"email"`
}

func main() {
    user := User{
        ID:    1,
        Name:  "Rahul",
        Email: "rahul@example.com",
    }

    data, err := json.Marshal(user)
    if err != nil {
        panic(err)
    }

    fmt.Println(string(data))
}
```

Output:

```
{"id":1,"name":"Rahul","email":"rahul@example.com"}
```

Common JSON tags:

| Tag                      | Purpose                                  |
| ------------------------ | ---------------------------------------- |
| `json:"name"`            | Controls JSON field name                 |
| `json:"-"`               | Excludes field from JSON                 |
| `json:"email,omitempty"` | Omits empty field                        |
| `json:",string"`         | Encodes supported values as JSON strings |

Example:

```
type User struct {
    ID       int    `json:"id"`
    Name     string `json:"name"`
    Password string `json:"-"`
    Age      int    `json:"age,omitempty"`
}
```

The password will not be included in JSON output.

**Important:** Struct tags do not enforce validation or access control by themselves. They are metadata interpreted by packages that choose to read them.

## 9. Struct composition and embedding

Go does not have traditional class inheritance.

Instead, Go encourages composition.

Composition means building a type by combining other types.

For example:

```
type Address struct {
    City  string
    State string
}

type User struct {
    Name string
    Address
}
```

Here, `Address` is embedded in `User`.

You can access its fields directly:

```
user := User{
    Name: "Rahul",
    Address: Address{
        City:  "Ropar",
        State: "Punjab",
    },
}

fmt.Println(user.City)
fmt.Println(user.Address.City)
```

Both are valid.

What happened?

The fields and methods of the embedded type are promoted into the outer struct's selector namespace, subject to the language's selector rules.

### Why embedding matters

Consider a backend application:

```
type Logger struct{}

func (l Logger) Log(message string) {
    fmt.Println(message)
}

type UserService struct {
    Logger
}
```

Now:

```
service := UserService{}
service.Log("Creating user")
```

The `Log` method is promoted from `Logger`.

This is a form of composition, not inheritance.

**Important:** Embedding does not create a subtype relationship. A `UserService` is not automatically assignable to a `Logger`.

## 10. Comparable structs

Structs can be compared using `==` if all their fields are comparable.

```
type Point struct {
    X int
    Y int
}

func main() {
    p1 := Point{X: 10, Y: 20}
    p2 := Point{X: 10, Y: 20}

    fmt.Println(p1 == p2) // true
}
```

But this struct cannot be compared using `==`:

```
type User struct {
    Name   string
    Skills []string
}
```

Why?

Because slices are not comparable (except to `nil`).

This also means such a struct cannot be used directly as a map key.

A struct can be a map key when all its fields are comparable.

# Part 2 — Methods

## 11. What is a method?

A method is a function associated with a particular type through a receiver.

In Go, methods allow you to define behavior for your own types.

Consider a normal function:

```
type User struct {
    Name string
    Age  int
}

func printUser(user User) {
    fmt.Println(user.Name, user.Age)
}
```

You call it like this:

```
user := User{Name: "Rahul", Age: 21}

printUser(user)
```

Now let's turn it into a method:

```
func (u User) PrintUser() {
    fmt.Println(u.Name, u.Age)
}
```

Call it using the receiver:

```
user := User{Name: "Rahul", Age: 21}

user.PrintUser()
```

The important difference is the receiver:

```
func (u User) PrintUser()
      └──┬──┘
       Receiver
```

Here:

- `u` is the receiver variable.
- `User` is the receiver type.
- `PrintUser` is the method name.

The receiver connects the method to the `User` type.

**Think of it this way:**

- A function performs an operation.
- A method performs an operation associated with a particular type.

## 12. Method syntax in detail

General syntax:

```
func (receiver ReceiverType) MethodName(parameters) returnType {
    // Method body
}
```

Example:

```
type Rectangle struct {
    Width  float64
    Height float64
}

func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

func (r Rectangle) Perimeter() float64 {
    return 2 * (r.Width + r.Height)
}

func main() {
    rect := Rectangle{
        Width:  10,
        Height: 5,
    }

    fmt.Println(rect.Area())      // 50
    fmt.Println(rect.Perimeter()) // 30
}
```

Notice that both methods have `Rectangle` as their receiver type.

You can define multiple methods for the same type.

The receiver name is a local variable inside the method. It is conventional to use a short name, often the first letter of the type name.

For example:

```
func (r Rectangle) Area() float64
func (r Rectangle) Perimeter() float64
```

You do not need to use `this` or `self` as in some other languages.

## 13. Value receiver vs pointer receiver

This is one of the most important topics in Go methods.

There are two main receiver forms:

1. Value receiver: `(u User)`
2. Pointer receiver: `(u *User)`

Let's understand their behavior carefully.

### A. Value receiver

```
type User struct {
    Name string
    Age  int
}

func (u User) UpdateName(name string) {
    u.Name = name
}

func main() {
    user := User{
        Name: "Rahul",
        Age:  21,
    }

    user.UpdateName("Ankush")

    fmt.Println(user.Name) // Rahul
}
```

Why does the original name remain unchanged?

Because a value receiver receives a copy of the struct.

Conceptually:

```
Original user                  Receiver u
+-------------+                +-------------+
| Name Rahul  |  --- copy --->  | Name Rahul  |
| Age  21     |                | Age  21     |
+-------------+                +-------------+

u.Name = "Ankush"

Only the receiver copy changes.
```

The original `user` remains unchanged.

### B. Pointer receiver

```
func (u *User) UpdateName(name string) {
    u.Name = name
}
```

Now:

```
func main() {
    user := User{
        Name: "Rahul",
        Age:  21,
    }

    user.UpdateName("Ankush")

    fmt.Println(user.Name) // Ankush
}
```

Why?

- `user` is an addressable variable.
- Go automatically takes its address for this method call.
- The method receives a copy of the pointer.
- Both the caller and receiver point to the same struct.
- Modifying the struct through the pointer modifies the original value.

### C. Comparison

| Property                               | Value receiver                  | Pointer receiver |
| -------------------------------------- | ------------------------------- | ---------------- |
| Syntax                                 | `(u User)`                      | `(u *User)`      |
| Receiver receives                      | Struct copy                     | Pointer copy     |
| Can modify original struct fields?     | No, not directly                | Yes              |
| Can avoid copying a large struct?      | No                              | Usually          |
| Can be called on an addressable value? | Yes                             | Yes              |
| Can be called on a pointer?            | Yes, automatically dereferenced | Yes              |

### D. When should you use which?

Use a pointer receiver when:

- The method must modify the original object.
- The struct is large and copying it is undesirable.
- The type contains synchronization primitives such as `sync.Mutex`.
- The type's methods are intended to consistently operate on the same instance.

Use a value receiver when:

- The type is small.
- The type behaves like an immutable value.
- Copying the receiver is inexpensive and semantically appropriate.

A practical rule: for most mutable backend entities and service types, pointer receivers are a sensible default.

However, don't blindly use pointer receivers everywhere. Receiver choice should reflect the type's semantics.

## 14. What happens when a pointer calls a value receiver?

Consider:

```
type User struct {
    Name string
}

func (u User) PrintName() {
    fmt.Println(u.Name)
}

func main() {
    user := &User{
        Name: "Rahul",
    }

    user.PrintName()
}
```

This works.

Why?

Go automatically dereferences the pointer when calling a value-receiver method.

Conceptually:

```
user.PrintName()
```

is equivalent to:

```
(*user).PrintName()
```

Similarly, when a variable is addressable, Go can automatically take its address for a pointer-receiver method:

```
func (u *User) UpdateName(name string) {
    u.Name = name
}

user := User{Name: "Rahul"}

user.UpdateName("Ankush")
```

Conceptually, this is equivalent to:

```
(&user).UpdateName("Ankush")
```

**Important limitation:** These conveniences apply to method calls. They do not mean the method sets of `User` and `*User` are identical. That distinction matters when implementing interfaces.

## 15. Method sets — an important Go concept

Method sets determine which methods belong to a type for certain language operations, especially interface satisfaction.

Consider:

```
type User struct {
    Name string
}

func (u User) GetName() string {
    return u.Name
}

func (u *User) SetName(name string) {
    u.Name = name
}
```

There are two types to consider:

- `User`
- `*User`

Their method sets are:

| Method            | `User` method set | `*User` method set |
| ----------------- | ----------------- | ------------------ |
| `GetName()`       | Yes               | Yes                |
| `SetName(string)` | No                | Yes                |

The reason:

- Methods with value receivers belong to the method sets of both `T` and `*T`.
- Methods with pointer receivers belong to the method set of `*T`, not `T`.

This distinction is essential when working with interfaces.

### Why does this matter?

Suppose we define an interface:

```
type UserEditor interface {
    GetName() string
    SetName(string)
}
```

Now:

```
var editor UserEditor

user := User{Name: "Rahul"}

editor = &user // Valid
```

But:

```
editor = user // Compile-time error
```

Why?

Because `User` does not have `SetName` in its method set. `*User` does.

Remember this rule:

**Method-set rule**

User

Contains value-receiver methods.

\*User

Contains both value-receiver and pointer-receiver methods.

This is different from ordinary method-call convenience. A `User` variable can call a pointer-receiver method when addressable, but that does not make `User` satisfy an interface requiring that method.

## 16. Methods on non-struct types

Methods are not restricted to structs.

You can define methods on your own named types, including named types based on primitive types.

For example:

```
type Celsius float64

func (c Celsius) ToFahrenheit() float64 {
    return float64(c)*9/5 + 32
}

func main() {
    temp := Celsius(25)

    fmt.Println(temp.ToFahrenheit()) // 77
}
```

This is useful when you want to give domain-specific behavior to a primitive value.

Another example:

```
type UserID int

func (id UserID) IsValid() bool {
    return id > 0
}

func main() {
    id := UserID(10)

    fmt.Println(id.IsValid()) // true
}
```

Why is this useful?

Because domain-specific types make code more expressive.

Compare:

```
func GetUser(id int)
func GetOrder(id int)
```

with:

```
type UserID int
type OrderID int

func GetUser(id UserID)
func GetOrder(id OrderID)
```

Now the compiler can catch accidental use of an `OrderID` where a `UserID` is expected.

**Restriction:** You can define methods only on a receiver type defined in the same package, subject to Go's receiver-type rules. You cannot attach methods directly to built-in types or types defined in another package.

For example, you cannot add a method directly to `string` or `time.Time` from your own package.

## 17. Methods with return values

Methods can return values just like ordinary functions.

```
type BankAccount struct {
    AccountNumber string
    Balance       float64
}

func (b *BankAccount) Deposit(amount float64) {
    b.Balance += amount
}

func (b BankAccount) GetBalance() float64 {
    return b.Balance
}

func main() {
    account := BankAccount{
        AccountNumber: "123456",
        Balance:       1000,
    }

    account.Deposit(500)

    fmt.Println(account.GetBalance()) // 1500
}
```

A more realistic implementation should validate the deposit amount.

```
func (b *BankAccount) Deposit(amount float64) error {
    if amount <= 0 {
        return errors.New("deposit amount must be positive")
    }

    b.Balance += amount
    return nil
}
```

Now the method encapsulates a business rule.

This is a useful design principle: behavior that belongs to a particular domain type can be expressed as methods.

## 18. Methods and encapsulation

Encapsulation means controlling how data is accessed and modified.

Go achieves package-level encapsulation using exported and unexported identifiers.

Consider a bank account:

```
package bank

type Account struct {
    balance float64
}

func (a *Account) Deposit(amount float64) error {
    if amount <= 0 {
        return errors.New("amount must be positive")
    }

    a.balance += amount
    return nil
}

func (a Account) Balance() float64 {
    return a.balance
}
```

From another package, users can:

```
account := bank.Account{}

err := account.Deposit(1000)
fmt.Println(err)

fmt.Println(account.Balance())
```

But they cannot directly write:

```
account.balance = -5000
```

This prevents external packages from bypassing the validation method.

One important detail: unexported fields can still be modified by other code within the same package. Go's encapsulation boundary is the package, not the individual type.

Also, if a package exposes pointers or mutable slices/maps from its structs, callers may still be able to mutate internal state indirectly. Encapsulation requires thinking about those references too.

# Part 3 — Advanced Method Concepts

## 19. Methods and nil receivers

A pointer receiver can receive a nil pointer.

This is allowed by the language. Whether the method works depends on its implementation.

```
type User struct {
    Name string
}

func (u *User) GetName() string {
    if u == nil {
        return "Unknown"
    }

    return u.Name
}

func main() {
    var user *User

    fmt.Println(user.GetName()) // Unknown
}
```

This does not panic because the method checks whether the receiver is nil before accessing its fields.

But this method would panic:

```
func (u *User) GetName() string {
    return u.Name
}
```

Why?

Because accessing `u.Name` requires dereferencing `u`, and `u` is nil.

Nil-receiver handling can be useful for optional objects and recursive data structures, but don't use it to hide invalid application state.

## 20. Method values

A method can be assigned to a variable.

```
type Calculator struct {
    Value int
}

func (c Calculator) Add(x int) int {
    return c.Value + x
}

func main() {
    calc := Calculator{Value: 10}

    add := calc.Add

    fmt.Println(add(5)) // 15
}
```

Here:

```
add := calc.Add
```

creates a method value.

The receiver is bound to the method value.

In this example, `Add` has a value receiver, so the receiver value is copied when the method value is created.

Consider:

```
calc := Calculator{Value: 10}
add := calc.Add

calc.Value = 100

fmt.Println(add(5)) // 15
```

The method value still uses the receiver copy containing `10`.

With a pointer receiver:

```
type Counter struct {
    Value int
}

func (c *Counter) Add(x int) {
    c.Value += x
}
```

You can bind it like this:

```
counter := Counter{Value: 10}
add := counter.Add

add(5)

fmt.Println(counter.Value) // 15
```

The method value holds the receiver pointer, so it modifies the original object.

## 21. Method expressions

A method expression is different from a method value.

It produces a function where the receiver becomes an explicit first argument.

```
type User struct {
    Name string
}

func (u User) Print() {
    fmt.Println(u.Name)
}

func main() {
    printUser := User.Print

    user := User{Name: "Rahul"}

    printUser(user)
}
```

Here:

```
User.Print
```

has a function type equivalent to:

```
func(User)
```

For a pointer-receiver method:

```
func (u *User) Update(name string) {
    u.Name = name
}
```

The expression:

```
update := (*User).Update
```

has a function type equivalent to:

```
func(*User, string)
```

Method expressions are useful when you need to pass methods around as ordinary functions without binding a receiver in advance.

## 22. Method chaining

Go allows methods to return pointers or values that can be used in subsequent calls.

For example:

```
type Config struct {
    Host string
    Port int
}

func (c *Config) SetHost(host string) *Config {
    c.Host = host
    return c
}

func (c *Config) SetPort(port int) *Config {
    c.Port = port
    return c
}
```

Usage:

```
config := (&Config{}).
    SetHost("localhost").
    SetPort(8080)
```

This is called method chaining.

It can make configuration code concise, but avoid overusing it. Clear and readable code is more important than chaining every operation.

## 23. Embedded structs and method promotion

Let's revisit embedding, now from the perspective of methods.

```
type Logger struct{}

func (l Logger) Log(message string) {
    fmt.Println(message)
}

type UserService struct {
    Logger
}

func main() {
    service := UserService{}

    service.Log("User created")
}
```

The method `Log` is promoted to `UserService`.

Now consider pointer receivers:

```
type Logger struct{}

func (l *Logger) Log(message string) {
    fmt.Println(message)
}

type UserService struct {
    Logger
}
```

A `UserService` value that is addressable can call:

```
service := UserService{}
service.Log("User created")
```

Go can take the address of the embedded `Logger` field for this method call.

Embedding a pointer also changes the promoted method behavior:

```
type UserService struct {
    *Logger
}
```

Now the embedded field is a pointer. Its promoted methods can be called, but the pointer must be non-nil if the method implementation dereferences its receiver.

**Important:** Promoted methods are not overrides in the traditional object-oriented sense. If the outer type defines a method with the same name, selector resolution favors the outer type's method at the shallower embedding depth.

# Part 4 — Structs and Methods in Backend Development

Now let's connect these concepts to actual backend architecture.

## 24. Structs as domain models

A domain model represents an important concept in your application.

For a URL shortener, you might have:

```
type URL struct {
    ID          int64
    OriginalURL string
    ShortCode   string
    CreatedAt   time.Time
    ExpiresAt   *time.Time
    ClickCount  int64
}
```

This struct represents a URL record in your application.

Notice:

- `ExpiresAt` is a pointer because the URL may not have an expiry time.
- `ClickCount` tracks usage.
- `CreatedAt` records when the URL was created.

You can associate behavior with the model:

```
func (u URL) IsExpired() bool {
    if u.ExpiresAt == nil {
        return false
    }

    return time.Now().After(*u.ExpiresAt)
}
```

Another method:

```
func (u *URL) IncrementClicks() {
    u.ClickCount++
}
```

Usage:

```
url := URL{
    OriginalURL: "https://example.com",
    ShortCode:   "abc123",
}

url.IncrementClicks()

fmt.Println(url.ClickCount)
```

This is a reasonable example of combining data and behavior.

However, not all application logic should go into domain model methods. Operations that require databases, network calls, or external dependencies generally belong in services or repositories.

## 25. Structs for services

A service usually contains dependencies required to perform business operations.

For example:

```
type URLRepository struct {
    // Database dependency
}

type URLService struct {
    repo *URLRepository
}
```

The service can have methods:

```
func (s *URLService) CreateURL(originalURL string) error {
    // Validate URL
    // Generate short code
    // Store URL using repository
    return nil
}
```

A handler can depend on the service:

```
type URLHandler struct {
    service *URLService
}
```

The overall structure might look like this:

**Typical Go backend architecture**

**HTTP Handler**

Receives and validates HTTP requests

**Service**

Business logic and application operations

**Repository**

Database access and persistence

**Database**

Each component can be represented by a struct, with methods implementing its behavior.

This is one of the most common ways to organize Go backend applications.

## 26. Constructor functions

Go does not have constructors as a special language feature.

Instead, Go developers commonly use ordinary functions named `New...` to initialize structs.

Example:

```
type UserService struct {
    repo *UserRepository
}

func NewUserService(repo *UserRepository) *UserService {
    return &UserService{
        repo: repo,
    }
}
```

Usage:

```
repo := &UserRepository{}

service := NewUserService(repo)
```

Why use constructor functions?

1. They centralize initialization.
2. They make dependencies explicit.
3. They can validate configuration.
4. They can establish invariants.
5. They make testing and dependency injection easier.

For example:

```
func NewUserService(repo *UserRepository) (*UserService, error) {
    if repo == nil {
        return nil, errors.New("repository cannot be nil")
    }

    return &UserService{
        repo: repo,
    }, nil
}
```

Now invalid initialization is rejected.

### Constructor versus zero value

Go encourages types whose zero values are useful.

For example:

```
type Counter struct {
    count int
}

func (c *Counter) Increment() {
    c.count++
}
```

You can use it without a constructor:

```
var counter Counter

counter.Increment()
```

This is a good design when zero initialization creates a valid object.

For types that require dependencies, resources, or validated configuration, a constructor is more appropriate.

## 27. Structs versus classes in Go

Coming from C++ or Java, you may naturally compare structs with classes.

Go doesn't have traditional classes.

Instead, it combines:

- Structs for data.
- Methods for behavior.
- Interfaces for abstraction.
- Composition for reuse.
- Packages for encapsulation.

| Concept        | C++ / Java              | Go                              |
| -------------- | ----------------------- | ------------------------------- |
| Data structure | Class / struct          | Struct                          |
| Methods        | Class methods           | Methods on defined types        |
| Constructors   | Special constructors    | Ordinary functions              |
| Inheritance    | Class inheritance       | No traditional inheritance      |
| Interfaces     | Explicit implementation | Implicit satisfaction           |
| Encapsulation  | Access modifiers        | Exported/unexported identifiers |
| Composition    | Available               | Strongly encouraged             |

Go generally favors simple types and composition over complex inheritance hierarchies.

This is an important design philosophy to understand before building larger applications.

## 28. Structs, methods, and interfaces together

This is where Go's type system becomes particularly powerful.

Suppose you define:

```
type Storage interface {
    Save(key string, value string) error
    Get(key string) (string, error)
}
```

Now implement it using a struct:

```
type MemoryStorage struct {
    data map[string]string
}
```

Add methods:

```
func (m *MemoryStorage) Save(key string, value string) error {
    m.data[key] = value
    return nil
}

func (m *MemoryStorage) Get(key string) (string, error) {
    value, ok := m.data[key]

    if !ok {
        return "", errors.New("key not found")
    }

    return value, nil
}
```

Initialize it:

```
func NewMemoryStorage() *MemoryStorage {
    return &MemoryStorage{
        data: make(map[string]string),
    }
}
```

Now use the interface:

```
func main() {
    var storage Storage = NewMemoryStorage()

    _ = storage.Save("abc", "https://example.com")

    value, err := storage.Get("abc")
    if err != nil {
        panic(err)
    }

    fmt.Println(value)
}
```

Notice something important:

`MemoryStorage` does not explicitly declare that it implements `Storage`.

It satisfies the interface because its method set contains the required methods.

This is called implicit interface implementation.

**Why is this important for backend development?**

You can replace one implementation with another without changing the service that depends on the interface.

For example:

```
Storage interface
       |
       |------------------|
       |                  |
MemoryStorage        PostgresStorage
       |                  |
In-memory data       PostgreSQL database
```

The service can depend on `Storage` rather than a particular database implementation.

This makes your code easier to test, maintain, and extend.

## 29. A practical example: URL shortener components

Let's combine structs, methods, constructors, and interfaces into a small design.

```
package main

import (
    "errors"
    "fmt"
)

type URL struct {
    OriginalURL string
    ShortCode   string
}

type URLRepository interface {
    Save(url URL) error
    FindByCode(code string) (URL, error)
}

type MemoryURLRepository struct {
    urls map[string]URL
}

func NewMemoryURLRepository() *MemoryURLRepository {
    return &MemoryURLRepository{
        urls: make(map[string]URL),
    }
}

func (r *MemoryURLRepository) Save(url URL) error {
    if _, exists := r.urls[url.ShortCode]; exists {
        return errors.New("short code already exists")
    }

    r.urls[url.ShortCode] = url
    return nil
}

func (r *MemoryURLRepository) FindByCode(code string) (URL, error) {
    url, exists := r.urls[code]

    if !exists {
        return URL{}, errors.New("URL not found")
    }

    return url, nil
}

type URLService struct {
    repo URLRepository
}

func NewURLService(repo URLRepository) *URLService {
    return &URLService{
        repo: repo,
    }
}

func (s *URLService) Create(originalURL, shortCode string) error {
    if originalURL == "" || shortCode == "" {
        return errors.New("URL and short code are required")
    }

    url := URL{
        OriginalURL: originalURL,
        ShortCode:   shortCode,
    }

    return s.repo.Save(url)
}

func (s *URLService) Get(shortCode string) (URL, error) {
    return s.repo.FindByCode(shortCode)
}

func main() {
    repo := NewMemoryURLRepository()
    service := NewURLService(repo)

    err := service.Create(
        "https://example.com",
        "abc123",
    )

    if err != nil {
        panic(err)
    }

    url, err := service.Get("abc123")
    if err != nil {
        panic(err)
    }

    fmt.Println(url.OriginalURL)
}
```

This example demonstrates:

| Concept               | Implementation                             |
| --------------------- | ------------------------------------------ |
| Struct                | `URL`, `MemoryURLRepository`, `URLService` |
| Struct fields         | `OriginalURL`, `ShortCode`, `repo`, `urls` |
| Methods               | `Save`, `FindByCode`, `Create`, `Get`      |
| Pointer receivers     | Repository and service methods             |
| Interface             | `URLRepository`                            |
| Constructor functions | `NewMemoryURLRepository`, `NewURLService`  |
| Encapsulation         | Repository map is unexported               |
| Dependency injection  | `URLService` receives `URLRepository`      |

This is a simplified architecture, not production-ready code. A production URL shortener would also need URL validation, code generation, persistent storage, HTTP handlers, collision handling, and appropriate concurrency control.

# Part 5 — Important Design Considerations

## 30. Should every struct have methods?

No.

A struct doesn't need methods simply because it exists.

For example:

```
type CreateUserRequest struct {
    Name  string `json:"name"`
    Email string `json:"email"`
}
```

This struct may only represent incoming HTTP request data. It might not need any methods.

But:

```
type UserService struct {
    repo UserRepository
}
```

This type naturally has behavior such as:

```
func (s *UserService) CreateUser(...)
func (s *UserService) GetUser(...)
func (s *UserService) UpdateUser(...)
```

A useful guideline:

- Data-transfer objects (DTOs): often just fields and tags.
- Domain entities: fields and relevant domain behavior.
- Services: dependencies and application/business operations.
- Repositories: persistence operations.
- Configuration types: fields and possibly validation methods.

Don't add methods just to make your code look object-oriented.

## 31. Don't copy structs containing mutexes

This is a particularly important backend and concurrency consideration.

Consider:

```
type Counter struct {
    mu    sync.Mutex
    value int
}
```

A mutex should not be copied after its first use.

Therefore, methods on this type should generally use pointer receivers:

```
func (c *Counter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()

    c.value++
}

func (c *Counter) Value() int {
    c.mu.Lock()
    defer c.mu.Unlock()

    return c.value
}
```

Avoid copying the struct after use:

```
counter2 := counter1 // Incorrect design after mutex has been used
```

Use pointers or keep the struct in a single owning location.

You can also run:

```
go vet ./...
```

The `copylocks` analyzer can help identify certain accidental copies of types containing locks.

## 32. Methods do not automatically make code thread-safe

A pointer receiver does not provide concurrency safety.

For example:

```
type Counter struct {
    Value int
}

func (c *Counter) Increment() {
    c.Value++
}
```

If multiple goroutines call `Increment` simultaneously, they can race.

You need synchronization:

```
type Counter struct {
    mu    sync.Mutex
    Value int
}

func (c *Counter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()

    c.Value++
}
```

The distinction:

- Pointer receiver: controls which object is modified.
- Mutex: controls concurrent access to shared state.

These solve different problems.

# Part 6 — Common Mistakes and Interview Questions

## 33. Common mistakes

| Mistake                                                                       | Correct understanding                                                             |
| ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Assuming structs behave like reference types                                  | Struct assignment copies the struct                                               |
| Assuming all fields are deeply copied                                         | Slices, maps, pointers, and other reference-like fields may share underlying data |
| Using value receivers when mutation is required                               | Use pointer receivers                                                             |
| Using pointers everywhere                                                     | Use them when semantics or performance justify them                               |
| Assuming pointer method calls mean `T` implements the same interfaces as `*T` | Method sets determine interface satisfaction                                      |
| Treating embedding as inheritance                                             | Embedding promotes selectors; it does not create subtyping                        |
| Exporting every field                                                         | Export only what external packages should access                                  |
| Copying structs containing mutexes                                            | Avoid copying synchronization primitives after use                                |
| Assuming methods guarantee thread safety                                      | Add synchronization where shared mutable state requires it                        |

## 34. Interview questions you should be able to answer

Try explaining these without looking at your notes.

**Structs**

1. What is a struct in Go?
2. What are zero values in structs?
3. What is the difference between keyed and positional initialization?
4. Are structs value types or reference types?
5. What happens when a struct containing a slice is copied?
6. What are nested and anonymous structs?
7. What are struct tags? How does `encoding/json` use them?
8. What is struct embedding?
9. How does Go achieve encapsulation?
10. Under what conditions are structs comparable?

**Methods**

11. What is a method? How is it different from a function?
12. What is a receiver?
13. What is the difference between value and pointer receivers?
14. Why does Go automatically dereference pointers in method calls?
15. What is a method set?
16. Why can `*T` satisfy an interface when `T` does not?
17. Can you define methods on primitive types?
18. What are nil receivers?
19. What are method values and method expressions?
20. What is method promotion through embedding?
21. Why should mutex-containing structs generally not be copied?
22. Do pointer receivers make methods thread-safe?

# Part 7 — Practical Exercises

These exercises are designed to make you implement the concepts rather than just memorize syntax.

**Structs and methods practice tracker**

0/22

**Struct fundamentals**

Create a Student struct with ID, Name, Age, and Marks fields.

Create three Student values using keyed initialization.

Write a function that accepts a Student and prints its details.

Copy a Student struct and modify the copy. Observe the original.

Create an Address struct and embed it inside a User struct.

Create a struct containing a slice and map. Copy it and investigate which data is shared.

Create an anonymous struct for temporary product information.

Use JSON struct tags to marshal a struct into JSON.

**Methods and receivers**

Create a Rectangle struct with Area() and Perimeter() methods.

Create a BankAccount struct with Deposit() and Withdraw() methods.

Implement UpdateName() using a pointer receiver.

Implement a method using a value receiver and observe why the original is unchanged.

Create a named UserID type with an IsValid() method.

Create a pointer-receiver method that safely handles a nil receiver.

Create a method value and observe when the receiver is captured.

Create a method expression and call it with an explicit receiver.

**Backend and design**

Create a URL struct with IsExpired() and IncrementClicks() methods.

Create a URLRepository interface and an in-memory implementation.

Create a URLService struct that receives a repository through a constructor.

Create a UserService with a repository dependency and implement CreateUser().

Create a Counter struct protected by sync.Mutex.

Write tests for your methods using the testing package.

Reset progress

## 35. Official documentation

Use these as your primary references:

- [Go Tour — Structs](https://go.dev/tour/moretypes/2?utm_source=chatgpt.com)
- [Go Tour — Pointers to structs](https://go.dev/tour/moretypes/4?utm_source=chatgpt.com)
- [Go Tour — Methods](https://go.dev/tour/methods/1?utm_source=chatgpt.com)
- [Go Tour — Pointer receivers](https://go.dev/tour/methods/4?utm_source=chatgpt.com)
- [Go specification — Struct types](https://go.dev/ref/spec?utm_source=chatgpt.com#Struct_types)
- [Go specification — Method declarations](https://go.dev/ref/spec?utm_source=chatgpt.com#Method_declarations)
- [Go specification — Method sets](https://go.dev/ref/spec?utm_source=chatgpt.com#Method_sets)

# Final revision: What you should remember

**Structs**

- Structs group related fields into a single type.
- Struct assignment copies fields.
- Reference-like fields can still share underlying data.
- Capitalization controls whether identifiers are exported.
- Embedding provides composition and method promotion.
- Struct tags provide metadata to packages such as `encoding/json`.

**Methods**

- Methods are functions associated with receiver types.
- Value receivers operate on a copy.
- Pointer receivers can modify the original object.
- Method sets determine interface satisfaction.
- Methods can also be defined on named non-struct types.
- Go supports method values and method expressions.
- Methods and pointers do not automatically provide thread safety.

## Recommended implementation order

For your Go backend learning, I recommend this sequence:

1. Implement structs and field initialization.
2. Understand copying and nested structs.
3. Practice struct tags and JSON serialization.
4. Implement value-receiver methods.
5. Implement pointer-receiver methods.
6. Understand method sets and interface satisfaction.
7. Practice embedding and composition.
8. Build a small service using structs, methods, and interfaces.
