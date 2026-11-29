# Interfaces in Go — Deep Dive

# Part 1 — Interfaces

## 1. What is an interface?

An interface is a type that defines a set of method signatures.

It specifies **what behavior a type must provide**, without specifying how that behavior is implemented.

Consider a simple example:

```
type Speaker interface {
    Speak()
}
```

This interface says:

Any type that implements a method named `Speak` with the required signature can satisfy `Speaker`.

Now create two structs:

```
type Dog struct {
    Name string
}

type Cat struct {
    Name string
}
```

Implement the required method for each:

```
func (d Dog) Speak() {
    fmt.Println("Woof!")
}

func (c Cat) Speak() {
    fmt.Println("Meow!")
}
```

Both `Dog` and `Cat` satisfy the `Speaker` interface.

We can write a function that accepts any `Speaker`:

```
func MakeSound(s Speaker) {
    s.Speak()
}
```

Usage:

```
func main() {
    dog := Dog{Name: "Tommy"}
    cat := Cat{Name: "Kitty"}

    MakeSound(dog)
    MakeSound(cat)
}
```

Output:

```
Woof!
Meow!
```

The function doesn't need to know whether it received a `Dog` or a `Cat`.

It only needs to know that the supplied value supports `Speak()`.

**Interface-based polymorphism**

**Speaker interface**

`Speak()`

**Dog**

Implements Speak()

**Cat**

Implements Speak()

Both types can be used wherever a Speaker is expected.

This is polymorphism: different concrete types can be used through a common interface.

## 2. Interface declaration and syntax

General syntax:

```
type InterfaceName interface {
    MethodName(parameters) returnType
}
```

Example:

```
type PaymentProcessor interface {
    Pay(amount float64) error
    Refund(transactionID string) error
}
```

A type must provide both methods with matching signatures to satisfy this interface.

These details matter:

- Method name must match.
- Parameter types must match.
- Number and order of parameters must match.
- Return types must match.

For example, this does not satisfy `PaymentProcessor`:

```
func (p Stripe) Pay(amount int) error {
    return nil
}
```

Because the interface requires `float64`, not `int`.

Go does not consider two method signatures equivalent merely because their implementations perform similar work.

## 3. Implicit interface implementation

This is one of Go's most distinctive features.

In languages such as Java, a class typically declares that it implements an interface.

For example, Java:

```
class Dog implements Speaker {
    public void speak() {
        System.out.println("Woof");
    }
}
```

Go does not require this declaration.

You simply define the required methods:

```
type Speaker interface {
    Speak()
}

type Dog struct{}

func (d Dog) Speak() {
    fmt.Println("Woof")
}
```

Now `Dog` automatically satisfies `Speaker`.

No explicit declaration is required.

This is called **implicit interface implementation**.

### Why did Go choose this design?

There are several advantages.

**1. Loose coupling**

The concrete type does not need to know about the interface.

**2. Easier testing**

You can create a fake implementation of an interface without changing production code.

**3. Independent package design**

One package can define an interface, while another package implements it, without importing the interface's package just to declare conformance.

**4. Better composition**

You can define small interfaces around the behavior a consumer needs.

This is particularly useful in Go backend applications.

## 4. One type can implement multiple interfaces

A type can satisfy many interfaces at the same time.

```
type Reader interface {
    Read() string
}

type Writer interface {
    Write(data string)
}

type File struct{}

func (f File) Read() string {
    return "file content"
}

func (f File) Write(data string) {
    fmt.Println("Writing:", data)
}
```

`File` satisfies both interfaces.

```
func main() {
    var r Reader = File{}
    var w Writer = File{}

    fmt.Println(r.Read())
    w.Write("Hello")
}
```

There is no need for the type to declare which interfaces it implements.

It satisfies each interface whose method requirements are met.

## 5. An interface can be implemented by different types

A single interface can have many implementations.

For example:

```
type NotificationSender interface {
    Send(message string) error
}
```

Implement it using email:

```
type EmailSender struct{}

func (e EmailSender) Send(message string) error {
    fmt.Println("Sending email:", message)
    return nil
}
```

Implement it using SMS:

```
type SMSSender struct{}

func (s SMSSender) Send(message string) error {
    fmt.Println("Sending SMS:", message)
    return nil
}
```

Now create a common function:

```
func Notify(sender NotificationSender, message string) error {
    return sender.Send(message)
}
```

Usage:

```
func main() {
    email := EmailSender{}
    sms := SMSSender{}

    _ = Notify(email, "Your order has shipped")
    _ = Notify(sms, "Your OTP is 123456")
}
```

The function does not need separate implementations for email and SMS.

It depends on behavior, not concrete implementation.

This is the foundation of interface-based design.

## 6. Interface method sets and pointer receivers

This connects directly to your previous topic: methods and pointer receivers.

Consider:

```
type Worker interface {
    Work()
}

type Developer struct {
    Name string
}

func (d *Developer) Work() {
    fmt.Println(d.Name, "is coding")
}
```

Now:

```
var w Worker

dev := Developer{Name: "Rahul"}

w = &dev // Valid
```

But:

```
w = dev // Compile-time error
```

Why?

Because `Work()` has a pointer receiver.

Recall the method-set rules:

| Type         | Methods included in its method set          |
| ------------ | ------------------------------------------- |
| `Developer`  | Value-receiver methods                      |
| `*Developer` | Value-receiver and pointer-receiver methods |

Therefore, `*Developer` satisfies `Worker`, but `Developer` does not.

This distinction is extremely important when passing structs into interface parameters.

### A common mistake

People often think:

"If `dev.Work()` works, then `Developer` must implement `Worker`."

Not necessarily.

Go automatically takes the address of an addressable variable for an ordinary method call:

```
dev.Work()
```

But interface satisfaction is determined by the method set, not by that method-call convenience.

## 7. Interface embedding

Interfaces can embed other interfaces.

```
type Reader interface {
    Read() error
}

type Writer interface {
    Write() error
}

type ReadWriter interface {
    Reader
    Writer
}
```

A type satisfies `ReadWriter` if it implements both methods.

Example:

```
type File struct{}

func (f File) Read() error {
    return nil
}

func (f File) Write() error {
    return nil
}
```

Now:

```
var rw ReadWriter = File{}
```

This is useful for building larger interfaces from smaller behavioral contracts.

For example, the standard library defines interfaces such as `io.ReadWriter` by combining reading and writing behavior.

# **Part 2 — Empty Interface and **`any`

## 8. What is an empty interface?

An empty interface is an interface with no methods.

```
interface{}
```

Since it requires no methods, every Go type satisfies it.

For example:

```
var value interface{}

value = 10
value = "Hello"
value = true
value = 3.14
value = []int{1, 2, 3}
```

All these assignments are valid.

Why?

An interface with no method requirements can be satisfied by any type.

This makes the empty interface useful when a function needs to accept values of different types.

Example:

```
func PrintValue(value interface{}) {
    fmt.Println(value)
}

func main() {
    PrintValue(100)
    PrintValue("Hello")
    PrintValue(true)
}
```

Output:

```
100
Hello
true
```

However, there is an important limitation:

**An empty interface doesn't tell you what operations are available on the underlying value.**

For example:

```
func PrintValue(value interface{}) {
    fmt.Println(value + 10) // Compile-time error
}
```

The compiler cannot assume that `value` is an integer. It could be a string, struct, slice, or any other type.

You need to identify the concrete type before performing type-specific operations.

We'll do that with type assertions and type switches shortly.

## 9. What is **`any`** in Go?

Go 1.18 introduced the predeclared identifier `any` as an alias for `interface{}`.

These two declarations are equivalent:

```
var a interface{}
var b any
```

Both accept values of any type.

For example:

```
func PrintValue(value any) {
    fmt.Println(value)
}
```

You can use `any` anywhere you would use `interface{}`.

### Why was **`any`** introduced?

`interface{}` is technically correct, but it can be visually confusing, particularly in code with generics.

`any` is shorter and communicates the intention more clearly.

For modern Go code, `any` is generally preferred when you genuinely need an arbitrary value.

### `any`** does not mean dynamic typing**

This distinction is important.

Go remains statically typed.

Consider:

```
var value any = 100
```

The variable `value` has the static type `any`, not `int`.

Its stored concrete value has the type `int`.

The compiler still checks operations according to the static type of the expression.

You cannot directly do this:

```
fmt.Println(value + 10) // Compile-time error
```

You must first establish that the underlying value is an integer.

## **10. Practical uses of **`any`

Although you should avoid using `any` unnecessarily, it has legitimate applications.

### A. Generic logging

```
func Log(value any) {
    fmt.Println("LOG:", value)
}
```

This can accept different values.

### B. Dynamic JSON data

Suppose you receive arbitrary JSON:

```
{
  "name": "Rahul",
  "age": 21,
  "active": true
}
```

You can decode it into a map:

```
var data map[string]any

err := json.Unmarshal(jsonData, &data)
if err != nil {
    return err
}
```

The decoded values can have different concrete types.

For example:

- `"name"` → `string`
- `"age"` → `float64` by default when decoding JSON numbers into `any`
- `"active"` → `bool`

This is useful when the JSON structure is not known in advance.

For a known API schema, however, prefer a struct.

### C. Heterogeneous collections

```
values := []any{
    10,
    "Go",
    true,
    3.14,
}
```

You can store different concrete types in the same slice.

### D. Flexible metadata

```
type Event struct {
    Name     string
    Metadata map[string]any
}
```

This is useful when event metadata has different fields depending on the event type.

For example:

```
event := Event{
    Name: "user.created",
    Metadata: map[string]any{
        "user_id": 101,
        "source":  "web",
        "verified": true,
    },
}
```

**Design warning:** Don't use `any` as a shortcut for avoiding proper data modelling. Excessive use of `any` pushes type checking from compile time to runtime.

# Part 3 — Type Assertions

## 11. What is a type assertion?

A type assertion allows you to access the concrete value stored inside an interface and establish that it has a particular type.

Syntax:

```
value := interfaceValue.(ConcreteType)
```

Example:

```
var value any = 100

number := value.(int)

fmt.Println(number)
```

Output:

```
100
```

What happened?

1. `value` has static type `any`.
2. Its underlying concrete type is `int`.
3. `value.(int)` checks whether the concrete type is `int`.
4. The concrete integer value is extracted.

Think of it as saying:

"I expect this interface to contain an integer. Check that assumption and give me the integer."

### Important: A type assertion does not convert a value

Consider:

```
var value any = 100

number := value.(int64) // Panic
```

Why?

The concrete type is `int`, not `int64`.

Even though both represent integers, Go considers them different types.

A type assertion checks type identity; it does not perform numeric conversion.

## 12. Unsafe type assertion: single-value form

Consider:

```
var value any = "Go"

text := value.(string)
fmt.Println(text)
```

This works because the concrete type is `string`.

But:

```
var value any = 100

text := value.(string)
```

This causes a runtime panic:

```
panic: interface conversion: interface {} is int, not string
```

The assertion fails because the interface contains an integer.

This is why directly using the single-value form can be dangerous when you aren't certain of the underlying type.

## 13. Safe type assertion: comma-ok form

Go provides a safer form.

```
value, ok := interfaceValue.(ConcreteType)
```

Example:

```
var data any = 100

number, ok := data.(int)

if ok {
    fmt.Println("Integer:", number)
} else {
    fmt.Println("Not an integer")
}
```

Output:

```
Integer: 100
```

Now try:

```
var data any = "Go"

number, ok := data.(int)

if ok {
    fmt.Println(number)
} else {
    fmt.Println("Not an integer")
}
```

Output:

```
Not an integer
```

No panic occurs.

When the assertion fails:

- `ok` becomes `false`.
- `number` receives the zero value of the asserted type.

| Assertion         | Result                              |
| ----------------- | ----------------------------------- |
| `value.(int)`     | Extracts integer or panics          |
| `value.(int), ok` | Extracts integer or reports failure |

For application code that handles potentially unknown values, prefer the comma-ok form.

### Example: validating dynamic input

```
func Process(value any) {
    number, ok := value.(int)

    if !ok {
        fmt.Println("Expected an integer")
        return
    }

    fmt.Println("Processing:", number*2)
}
```

## 14. Type assertions with interfaces

A type assertion can also check whether a value stored in an interface satisfies another interface.

Consider:

```
type Reader interface {
    Read() string
}

type Writer interface {
    Write(string)
}
```

Now:

```
type File struct{}

func (f File) Read() string {
    return "file content"
}

func (f File) Write(data string) {
    fmt.Println(data)
}
```

Suppose you have:

```
var r Reader = File{}
```

You can check whether the dynamic value also satisfies `Writer`:

```
w, ok := r.(Writer)

if ok {
    w.Write("Hello")
}
```

This is useful when a function receives a narrow interface but may need to use an additional capability when available.

However, avoid building APIs that constantly assert for additional behavior. If a capability is essential to the operation, put it in the interface contract instead.

# Part 4 — Type Switches

## 15. What is a type switch?

A type switch is a control structure that allows you to perform different operations depending on the concrete type stored in an interface.

When you have several possible types, writing multiple type assertions can become repetitive.

For example:

```
func PrintValue(value any) {
    switch v := value.(type) {
    case int:
        fmt.Println("Integer:", v)

    case string:
        fmt.Println("String:", v)

    case bool:
        fmt.Println("Boolean:", v)

    default:
        fmt.Println("Unknown type")
    }
}
```

Usage:

```
func main() {
    PrintValue(100)
    PrintValue("Go")
    PrintValue(true)
    PrintValue(3.14)
}
```

Output:

```
Integer: 100
String: Go
Boolean: true
Unknown type
```

### Understand the syntax

```
switch v := value.(type)
```

This is special syntax available only in a type switch.

- `value` must be an interface expression.
- `.(type)` asks Go to inspect its dynamic concrete type.
- `v` is the variable available inside the cases.
- Each `case` specifies one or more possible concrete types.

Inside a case with one specific type, `v` has that concrete type.

For example:

```
case int:
    fmt.Println(v + 10)
```

Here `v` is an `int`, so integer operations are allowed.

In the `default` branch, `v` retains the interface's static type.

## 16. Type switch with multiple types in one case

You can group types:

```
func PrintValue(value any) {
    switch v := value.(type) {
    case int, int64, float64:
        fmt.Println("Numeric value:", v)

    case string, []byte:
        fmt.Println("Text-like value:", v)

    default:
        fmt.Println("Other value:", v)
    }
}
```

One detail: when a case lists multiple types, the variable `v` has the original interface type inside that case, because it could hold any of the listed types.

Therefore, you cannot assume `v` is an `int` in that branch.

If you need type-specific operations, use separate cases or perform another assertion.

## 17. Type switch versus multiple type assertions

Consider two approaches.

**Approach A: Multiple assertions**

```
func Process(value any) {
    if number, ok := value.(int); ok {
        fmt.Println("Integer:", number)
        return
    }

    if text, ok := value.(string); ok {
        fmt.Println("String:", text)
        return
    }

    if flag, ok := value.(bool); ok {
        fmt.Println("Boolean:", flag)
        return
    }

    fmt.Println("Unknown type")
}
```

**Approach B: Type switch**

```
func Process(value any) {
    switch v := value.(type) {
    case int:
        fmt.Println("Integer:", v)

    case string:
        fmt.Println("String:", v)

    case bool:
        fmt.Println("Boolean:", v)

    default:
        fmt.Println("Unknown type")
    }
}
```

Both work.

| Situation                                             | Better choice                                         |
| ----------------------------------------------------- | ----------------------------------------------------- |
| Checking one specific type                            | Type assertion                                        |
| Handling several concrete types                       | Type switch                                           |
| Checking whether a value implements another interface | Interface type assertion                              |
| Working with known application models                 | Prefer a concrete type or interface rather than `any` |

## 18. Type switch with nil

You can also check whether an interface contains no dynamic value:

```
func Check(value any) {
    switch v := value.(type) {
    case nil:
        fmt.Println("Nil interface")

    case int:
        fmt.Println("Integer:", v)

    case string:
        fmt.Println("String:", v)

    default:
        fmt.Printf("Other type: %T\n", v)
    }
}
```

Example:

```
Check(nil)
Check(100)
Check("Go")
```

The `nil` case matches only an interface value that has no dynamic type and no dynamic value.

This brings us to one of the most important interface concepts.

# Part 5 — How Interfaces Work Internally

## 19. Interface internals: dynamic type and dynamic value

An interface is more than just a collection of methods.

Conceptually, an interface value contains two pieces of information:

1. Dynamic type — the concrete type stored inside it.
2. Dynamic value — the associated concrete value.

Consider:

```
var value any = 100
```

Conceptually:

**Interface value**

**Dynamic type**

# int

**Dynamic value**

# 100

The interface's static type is `any`, while its dynamic concrete type is `int`.

Now:

```
value = "Hello"
```

Conceptually:

```
Dynamic type  = string
Dynamic value = "Hello"
```

The interface variable can hold values of different concrete types over its lifetime.

This is how Go provides polymorphism and runtime type inspection while remaining statically typed.

## 20. Non-empty interfaces versus empty interfaces

There are two conceptual interface representations worth understanding.

**A. Empty interface**

An empty interface has no methods.

```
var value any = 100
```

In the current Go runtime implementation, an empty interface is represented conceptually by:

```
Empty interface (eface)

+-------------------+
| Type information  |
+-------------------+
| Data pointer      |
+-------------------+
```

**B. Non-empty interface**

A non-empty interface has one or more methods.

```
type Speaker interface {
    Speak()
}

var s Speaker = Dog{}
```

Its runtime representation is conceptually:

```
Non-empty interface (iface)

+-------------------+
| Interface table   |
+-------------------+
| Data pointer      |
+-------------------+
```

The interface table contains type and method information needed to invoke the interface's methods for the concrete type.

This is a conceptual description of the current Go runtime implementation, not a memory-layout guarantee of the language specification. You should not depend on these internal structures in application code.

### What happens when calling a method through an interface?

```
type Speaker interface {
    Speak()
}

type Dog struct{}

func (d Dog) Speak() {
    fmt.Println("Woof")
}

func main() {
    var s Speaker = Dog{}

    s.Speak()
}
```

Conceptually:

1. The interface stores the concrete type `Dog`.
2. It stores the associated concrete value.
3. The interface's method information identifies the implementation of `Speak`.
4. Calling `s.Speak()` invokes the corresponding `Dog.Speak()` implementation.

This is the runtime mechanism behind interface-based polymorphism.

## 21. The nil interface problem

This is one of the most frequently tested Go interview concepts.

Consider:

```
var value any

fmt.Println(value == nil) // true
```

This is a nil interface.

Conceptually:

```
Dynamic type  = nil
Dynamic value = nil
```

Now consider:

```
var ptr *int = nil

var value any = ptr

fmt.Println(value == nil) // false
```

Why is the result false?

Because the interface contains a concrete dynamic type: `*int`.

Its dynamic value is nil, but the interface itself is not nil.

Conceptually:

**Case 1 — Nil interface**

**Dynamic type**

# nil

**Dynamic value**

# nil

interface == nil → true

**Case 2 — Interface containing typed nil**

**Dynamic type**

# \*int

**Dynamic value**

# nil

interface == nil → false

### A realistic example with errors

Go's built-in `error` is an interface:

```
type error interface {
    Error() string
}
```

Consider this code:

```
type MyError struct{}

func (e *MyError) Error() string {
    return "something went wrong"
}

func getError() error {
    var err *MyError = nil
    return err
}
```

Now:

```
func main() {
    err := getError()

    fmt.Println(err == nil) // false
}
```

This surprises many developers.

The returned interface contains:

```
Dynamic type  = *MyError
Dynamic value = nil
```

Therefore, `err != nil`.

### How should you avoid this?

If no error occurred, return an actual nil interface:

```
func getError() error {
    return nil
}
```

When returning errors, avoid returning a typed nil pointer as an `error` value.

This is a very important practical rule in Go.

## 22. Interface comparability

Interface values can be compared using `==` when their dynamic values are comparable.

Consider:

```
var a any = 10
var b any = 10

fmt.Println(a == b) // true
```

Both dynamic values are integers, so comparison is valid.

But:

```
var a any = []int{1, 2}
var b any = []int{1, 2}

fmt.Println(a == b) // Runtime panic
```

Why?

Slices are not comparable (except to `nil`).

The interface values contain slice values, so comparing them with `==` panics.

You can use `reflect.DeepEqual` for certain deep-comparison use cases, but don't automatically use reflection as a replacement for a well-defined equality model.

# Part 6 — Important Standard Library Interfaces

Go's standard library uses interfaces extensively. Understanding these will help you recognize interface design in real projects.

## 23. **`error`** interface

You have already used `error` in many Go functions.

Its definition is essentially:

```
type error interface {
    Error() string
}
```

Any type with an `Error() string` method satisfies the interface.

Example:

```
type ValidationError struct {
    Field   string
    Message string
}

func (e ValidationError) Error() string {
    return e.Field + ": " + e.Message
}
```

Now:

```
func ValidateEmail(email string) error {
    if email == "" {
        return ValidationError{
            Field:   "email",
            Message: "email is required",
        }
    }

    return nil
}
```

Usage:

```
err := ValidateEmail("")

if err != nil {
    fmt.Println(err)
}
```

Output:

```
email: email is required
```

This is an example of implementing a standard library interface without explicitly declaring implementation.

## **24. **`io.Reader`** and **`io.Writer`

These are two of the most important interfaces in Go.

The `io.Reader` interface:

```
type Reader interface {
    Read(p []byte) (n int, err error)
}
```

The `io.Writer` interface:

```
type Writer interface {
    Write(p []byte) (n int, err error)
}
```

They describe behavior:

- `Reader`: reads bytes from a source.
- `Writer`: writes bytes to a destination.

The source or destination could be:

- A file.
- A network connection.
- An HTTP request body.
- An in-memory buffer.
- A compressed data stream.

For example:

```
func ReadData(r io.Reader) error {
    data, err := io.ReadAll(r)
    if err != nil {
        return err
    }

    fmt.Println(string(data))
    return nil
}
```

Now this function can work with many different reader implementations.

```
reader := strings.NewReader("Hello Go")

err := ReadData(reader)
if err != nil {
    panic(err)
}
```

Notice how powerful this is.

`ReadData` doesn't care whether the source is a file or network connection. It only needs something that satisfies `io.Reader`.

This is an excellent example of programming against an interface rather than a concrete implementation.

# Part 7 — Interfaces in Go Backend Architecture

## 25. Dependency inversion using interfaces

Suppose you are building your URL shortener.

You initially use an in-memory repository:

```
type MemoryRepository struct {
    urls map[string]string
}
```

Later, you want to use PostgreSQL.

Without an abstraction, your service may become tightly coupled to the in-memory implementation.

Instead, define an interface:

```
type URLRepository interface {
    Save(code string, originalURL string) error
    Find(code string) (string, error)
}
```

Implement it with an in-memory repository:

```
type MemoryRepository struct {
    urls map[string]string
}

func (r *MemoryRepository) Save(code, originalURL string) error {
    r.urls[code] = originalURL
    return nil
}

func (r *MemoryRepository) Find(code string) (string, error) {
    url, ok := r.urls[code]

    if !ok {
        return "", errors.New("URL not found")
    }

    return url, nil
}
```

Implement it separately with PostgreSQL:

```
type PostgresRepository struct {
    db *sql.DB
}
```

It would implement the same two methods using SQL queries.

Now your service depends on the interface:

```
type URLService struct {
    repo URLRepository
}

func NewURLService(repo URLRepository) *URLService {
    return &URLService{
        repo: repo,
    }
}
```

The service does not need to know which database implementation it receives.

**Dependency inversion**

**URLService**

Depends on URLRepository

**URLRepository interface**

**MemoryRepository**

In-memory storage

**PostgresRepository**

Persistent storage

You can change the implementation without changing the service's business logic.

This is a practical application of dependency inversion.

## 26. Interface design best practices

Go has a particularly important design philosophy: **accept interfaces, return concrete types** is a useful guideline, not an absolute rule.

Let's understand what it means.

### A. Define interfaces around consumers

Suppose a service only needs to read users:

```
type UserReader interface {
    GetUser(id int64) (User, error)
}
```

Don't force it to depend on a large interface:

```
type UserRepository interface {
    GetUser(id int64) (User, error)
    CreateUser(user User) error
    UpdateUser(user User) error
    DeleteUser(id int64) error
    ListUsers() ([]User, error)
}
```

If the service only needs `GetUser`, the larger interface introduces unnecessary dependencies.

Prefer small interfaces describing the behavior the consumer actually needs.

### B. Don't create interfaces without a reason

Avoid this:

```
type User interface {
    GetName() string
}

type UserStruct struct {
    Name string
}
```

If no abstraction or substitution is needed, a concrete struct may be enough.

Interfaces are valuable when they improve decoupling, testing, or flexibility. They are not mandatory for every struct.

### C. Prefer small interfaces

The standard library has excellent examples:

- `io.Reader`
- `io.Writer`
- `fmt.Stringer`
- `error`

These interfaces describe narrowly scoped behavior.

### D. Keep implementations independent

A concrete type does not need to import an interface package just to declare that it implements an interface.

This makes independent package design easier.

### E. Check interface implementation at compile time

Sometimes you want to explicitly verify that a type satisfies an interface.

Use:

```
var _ URLRepository = (*MemoryRepository)(nil)
```

This is a compile-time assertion.

If `MemoryRepository` stops implementing `URLRepository`, the compiler reports an error.

It doesn't create a meaningful runtime repository instance.

# Part 8 — Type Assertions and Type Switches in Real Applications

## 27. Handling dynamic JSON values

Consider a JSON payload whose structure is unknown:

```
{
  "event": "user.created",
  "payload": {
    "user_id": 101,
    "active": true
  }
}
```

You can decode it into:

```
var data map[string]any

err := json.Unmarshal(jsonBytes, &data)
if err != nil {
    return err
}
```

Now access the event:

```
event, ok := data["event"].(string)

if !ok {
    return errors.New("invalid event")
}
```

Access the payload:

```
payload, ok := data["payload"].(map[string]any)

if !ok {
    return errors.New("invalid payload")
}
```

Access the user ID:

```
userID, ok := payload["user_id"].(float64)

if !ok {
    return errors.New("invalid user ID")
}
```

Why `float64`?

By default, when decoding JSON numbers into `any`, Go uses `float64` for JSON numbers.

This is useful when working with dynamic event payloads, but it requires runtime checks.

For a stable schema, a typed struct is safer:

```
type UserCreatedEvent struct {
    Event   string `json:"event"`
    Payload struct {
        UserID int64 `json:"user_id"`
        Active bool  `json:"active"`
    } `json:"payload"`
}
```

The second approach gives you stronger compile-time type checking.

## 28. Using type switches for event processing

Suppose your application handles different events.

```
type UserCreated struct {
    UserID int64
}

type OrderPlaced struct {
    OrderID int64
}

type PaymentCompleted struct {
    PaymentID string
}
```

Create a processor:

```
func ProcessEvent(event any) {
    switch e := event.(type) {
    case UserCreated:
        fmt.Println("User created:", e.UserID)

    case OrderPlaced:
        fmt.Println("Order placed:", e.OrderID)

    case PaymentCompleted:
        fmt.Println("Payment completed:", e.PaymentID)

    default:
        fmt.Printf("Unsupported event: %T\n", e)
    }
}
```

Usage:

```
ProcessEvent(UserCreated{UserID: 101})
ProcessEvent(OrderPlaced{OrderID: 500})
ProcessEvent(PaymentCompleted{PaymentID: "PAY123"})
```

This demonstrates how type switches can support event dispatching.

For a large production event system, consider a more explicit event registry or dedicated handlers rather than allowing arbitrary `any` values everywhere.

# Part 9 — Important Differences to Memorize

## **29. Interface vs empty interface vs **`any`

| Feature                  | Normal interface                        | Empty interface / `any`         |
| ------------------------ | --------------------------------------- | ------------------------------- |
| Methods                  | One or more required methods            | No required methods             |
| Who satisfies it?        | Types implementing all required methods | Every type                      |
| Main purpose             | Abstraction and polymorphism            | Accepting arbitrary values      |
| Example                  | `io.Reader`                             | `any`                           |
| Type-specific operations | Through declared methods                | Usually require type inspection |

## 30. Type assertion vs type switch

| Feature          | Type assertion                  | Type switch                   |
| ---------------- | ------------------------------- | ----------------------------- |
| Purpose          | Check/extract a particular type | Branch based on concrete type |
| Syntax           | `v, ok := x.(int)`              | `switch v := x.(type)`        |
| Number of types  | Usually one at a time           | Multiple cases                |
| Failure handling | `ok` or panic                   | `default` case                |
| Best use         | One specific type check         | Multiple possible types       |

## 31. Function vs method vs interface

| Concept                 | Meaning                                                      |
| ----------------------- | ------------------------------------------------------------ |
| Function                | Independent block of reusable logic                          |
| Method                  | Function associated with a receiver type                     |
| Interface               | Contract describing required behavior                        |
| Implicit implementation | A type satisfies an interface by having the required methods |
| Type assertion          | Checks or extracts the concrete type inside an interface     |
| Type switch             | Selects logic based on an interface's concrete type          |

# Part 10 — Practice Exercises

Don't just read these examples. Implement them yourself.

**Interface practice tracker**

0/24 completed

**Interfaces and implementation**

Create a Shape interface with Area() and Perimeter() methods.

Implement Shape using Rectangle and Circle structs.

Write a function that accepts Shape and prints its area.

Create Reader and Writer interfaces and implement both using a File struct.

Create one struct that satisfies three different interfaces.

Create an interface embedding two smaller interfaces.

Demonstrate why a pointer-receiver method makes \*T satisfy an interface but not T.

**Empty interface and any**

Write a function that accepts any and prints its value.

Create a []any containing integers, strings, booleans, and structs.

Create a map[string]any for event metadata.

Decode arbitrary JSON into map[string]any and inspect its fields.

Explain why a known JSON schema should usually use a struct instead of any.

**Assertions and switches**

Use a safe type assertion to extract an integer from any.

Demonstrate a failing assertion with the comma-ok form.

Write a type switch that handles int, string, bool, and float64.

Use a type assertion to check whether an interface also implements another interface.

Create a type switch for UserCreated, OrderPlaced, and PaymentCompleted events.

Demonstrate the difference between a nil interface and an interface containing a typed nil pointer.

Create an error type and return it from a function.

**Backend implementation**

Create a Storage interface with Save() and Get() methods.

Implement Storage using an in-memory map.

Create a service that depends on the Storage interface.

Write a fake Storage implementation for unit testing the service.

Create a compile-time interface implementation assertion.

Reset progress

## 32. Test your understanding

**Interface concept quiz**

0/6 answered

**1. Which statement about Go interface implementation is correct?**

A type must explicitly declare implements.

A type satisfies an interface when its method set meets the requirements.

Only structs can implement interfaces.

An interface can only be implemented in its own package.

**2. What is any in Go?**

A special dynamic type.

A pointer to an interface.

An alias for interface{}.

A generic type parameter.

**3. What happens when this assertion fails: n := value.(int)?**

n becomes zero.

The program returns an error.

A runtime panic occurs.

The value is automatically converted.

**4. What is the result of the following?**

var p \*int = nil\
var x any = p\
fmt.Println(x == nil)

true

false

Compile-time error

Runtime panic

**5. Which method set includes both value and pointer receiver methods of T?**

T

\*T

Neither

Both have identical method sets

**6. Which is the best choice when a function handles several possible concrete types inside any?**

Repeated unchecked assertions

Type switch

Pointer conversion

Reflection in every case

Check answers

# Part 11 — Official Resources

Read these in this order:

1. [A Tour of Go — Interfaces](https://go.dev/tour/methods/9?utm_source=chatgpt.com)
2. [A Tour of Go — Interface values](https://go.dev/tour/methods/10?utm_source=chatgpt.com)
3. [A Tour of Go — Type assertions](https://go.dev/tour/methods/15?utm_source=chatgpt.com)
4. [A Tour of Go — Type switches](https://go.dev/tour/methods/16?utm_source=chatgpt.com)
5. [Go specification — Interface types](https://go.dev/ref/spec?utm_source=chatgpt.com#Interface_types)
6. [Go specification — Type assertions](https://go.dev/ref/spec?utm_source=chatgpt.com#Type_assertions)
7. [Go blog — The Laws of Reflection](https://go.dev/blog/laws-of-reflection?utm_source=chatgpt.com)

# Final revision checklist

Before moving to the next topic, make sure you can explain these without notes:

- What is an interface, and why do we need it?
- How does implicit interface implementation work?
- Can one type implement multiple interfaces?
- What is the difference between `T` and `*T` for interface satisfaction?
- What is an empty interface?
- What is `any`? Is it a dynamically typed variable?
- What is a type assertion?
- What is the difference between single-value and comma-ok assertions?
- What is a type switch?
- What are dynamic type and dynamic value?
- What is the typed nil problem?
- What are `io.Reader`, `io.Writer`, and `error`?
- Why should interfaces generally be small and consumer-focused?
- How do interfaces help with dependency injection and testing?

# Type Assertions and Type Switches in Go

These topics fall under **Go Interfaces → Runtime Type Inspection**.

They are not separate data types or independent OOP concepts. They are language features used to inspect the concrete type stored inside an interface value.

**Where these topics fit in your Go roadmap**

1. Structs and methods
2. Interfaces and implicit implementation
3. Empty interface and `any`
4. **Type assertions and type switches**

   Current topic
5. Reflection (`reflect` package)

Let's understand them from the fundamentals.

# 1. First understand the problem

Suppose you have an interface variable:

```
var value any = 100
```

Remember:

- `any` is an alias for `interface{}`.
- An empty interface can hold values of any type.
- Here, the concrete value is `100`.
- Its concrete type is `int`.

Now suppose you want to multiply the value by 2.

```
fmt.Println(value * 2) // Compile-time error
```

Why?

Because the compiler only knows that `value` has the static type `any`.

It cannot assume that the underlying value is an integer.

It might contain:

```
value = 100
value = "Hello"
value = true
value = 3.14
```

We need a way to inspect the actual type stored inside the interface.

This is exactly what type assertions and type switches provide.

# 2. Type assertions

A type assertion allows you to check the concrete type stored inside an interface and extract its underlying value.

**Syntax:**

```
result := interfaceValue.(ConcreteType)
```

Example:

```
package main

import "fmt"

func main() {
    var value any = 100

    number := value.(int)

    fmt.Println(number)
    fmt.Println(number * 2)
}
```

Output:

```
100
200
```

### Step-by-step execution

1. `value` is declared as `any`.
2. Integer `100` is assigned to it.
3. `value.(int)` checks whether the dynamic type is `int`.
4. The assertion succeeds.
5. The underlying integer is extracted into `number`.

Conceptually:

**Before assertion**

**Static type**

# any

**Dynamic type**

# int

`value.(int)`

## 100

Concrete integer extracted

## 3. Single-value type assertion

Consider:

```
var value any = "Go"

text := value.(string)

fmt.Println(text)
```

This works because the underlying type is `string`.

But consider:

```
var value any = 100

text := value.(string)

fmt.Println(text)
```

This causes a runtime panic.

Why?

Because the actual type is `int`, not `string`.

```
panic: interface conversion: interface {} is int, not string
```

**Important:** A type assertion is not a type conversion.

For example:

```
var value any = 100

number := value.(int64) // Panic
```

Even though `int` and `int64` both represent integers, they are different concrete types.

If you want a numeric conversion, first assert the correct type, then convert:

```
var value any = 100

number := int64(value.(int))
```

## 4. Safe type assertion — comma-ok idiom

In real applications, you often don't know which type an interface contains.

Go provides a safe form:

```
result, ok := value.(ConcreteType)
```

Example:

```
package main

import "fmt"

func main() {
    var value any = "Go"

    number, ok := value.(int)

    if !ok {
        fmt.Println("Value is not an integer")
        return
    }

    fmt.Println(number)
}
```

Output:

```
Value is not an integer
```

No panic occurs.

Understand the two variables:

| Variable | Meaning                                                              |
| -------- | -------------------------------------------------------------------- |
| `number` | Extracted value if assertion succeeds; otherwise zero value of `int` |
| `ok`     | `true` if assertion succeeds, otherwise `false`                      |

Compare both forms:

```
// Unsafe if the type is uncertain
number := value.(int)

// Safe
number, ok := value.(int)
```

**Practical recommendation:** Prefer comma-ok when the underlying type isn't guaranteed.

## 5. Type assertion can also check interfaces

Type assertions are not limited to checking concrete types. They can also check whether a value implements another interface.

Consider:

```
type Reader interface {
    Read() string
}

type Writer interface {
    Write(string)
}

type File struct{}

func (f File) Read() string {
    return "file content"
}

func (f File) Write(data string) {
    fmt.Println("Writing:", data)
}
```

Now:

```
var r Reader = File{}
```

The variable `r` has static type `Reader`.

But its concrete type is `File`.

We can check whether it also satisfies `Writer`:

```
w, ok := r.(Writer)

if ok {
    w.Write("Hello")
}
```

This works because `File` implements both interfaces.

This is useful when you receive a value through a narrow interface but want to check whether it supports an additional capability.

However, don't overuse this pattern. If your function always requires writing, accept a `Writer` in the first place.

# 6. Type switches

A type switch is useful when you want to handle multiple possible concrete types.

Suppose you have:

```
func Process(value any) {
    // Handle int, string, bool, float64
}
```

You could write multiple type assertions, but that becomes repetitive.

A type switch provides a cleaner solution.

**Syntax:**

```
switch v := value.(type) {
case int:
    // Handle integer

case string:
    // Handle string

case bool:
    // Handle boolean

default:
    // Handle other types
}
```

Notice this special syntax:

```
value.(type)
```

It is only valid inside a type switch.

### Complete example

```
package main

import "fmt"

func Process(value any) {
    switch v := value.(type) {

    case int:
        fmt.Println("Integer:", v)
        fmt.Println("Double:", v*2)

    case string:
        fmt.Println("String:", v)

    case bool:
        fmt.Println("Boolean:", v)

    case float64:
        fmt.Println("Float:", v)

    default:
        fmt.Printf("Unknown type: %T\n", v)
    }
}

func main() {
    Process(100)
    Process("Go")
    Process(true)
    Process(3.14)
    Process([]int{1, 2, 3})
}
```

Output:

```
Integer: 100
Double: 200
String: Go
Boolean: true
Float: 3.14
Unknown type: []int
```

### How does it work?

| Input     | Matched case   | Type of `v` inside case |
| --------- | -------------- | ----------------------- |
| `100`     | `case int`     | `int`                   |
| `"Go"`    | `case string`  | `string`                |
| `true`    | `case bool`    | `bool`                  |
| `3.14`    | `case float64` | `float64`               |
| `[]int{}` | `default`      | `any`                   |

The important point is that inside each single-type case, `v` has the corresponding concrete type.

Therefore, you can directly perform type-specific operations.

## 7. Multiple types in one case

You can group multiple types into one case.

```
func Process(value any) {
    switch v := value.(type) {
    case int, int64, float64:
        fmt.Println("Numeric value:", v)

    case string, []byte:
        fmt.Println("Text-like value:", v)

    default:
        fmt.Println("Other value:", v)
    }
}
```

One important detail:

When multiple types are listed in a case, `v` retains the interface type because it could hold any of the listed types.

For example:

```
case int, int64:
    fmt.Println(v + 10) // Compile-time error
```

You cannot assume `v` is an integer of one particular type.

If you need type-specific operations, use separate cases.

## 8. Type switch with nil

A type switch can also identify a nil interface.

```
func Check(value any) {
    switch v := value.(type) {
    case nil:
        fmt.Println("Nil interface")

    case int:
        fmt.Println("Integer:", v)

    case string:
        fmt.Println("String:", v)

    default:
        fmt.Printf("Other type: %T\n", v)
    }
}
```

Remember: `case nil` matches an interface with no dynamic type and no dynamic value.

An interface containing a typed nil pointer does not match this case.

# 9. Type assertion vs type switch

This is the distinction you should remember for interviews.

| Feature          | Type assertion                      | Type switch                    |
| ---------------- | ----------------------------------- | ------------------------------ |
| Purpose          | Extract/check one particular type   | Handle multiple possible types |
| Syntax           | `v, ok := x.(int)`                  | `switch v := x.(type)`         |
| Number of types  | One assertion at a time             | Multiple cases                 |
| Failure handling | `ok` or panic                       | `default` case                 |
| Common use       | Checking one expected concrete type | Dynamic value processing       |

**Simple rule:**

- One type to check → type assertion.
- Multiple possible types to handle → type switch.

# 10. Real-world Go backend applications

These concepts are useful, but you should know when they actually belong in backend code.

### A. Dynamic JSON processing

Suppose you receive arbitrary JSON:

```
{
  "name": "Rahul",
  "age": 21,
  "active": true
}
```

Decode it into a map:

```
var data map[string]any

err := json.Unmarshal(jsonBytes, &data)
if err != nil {
    return err
}
```

Now extract fields safely:

```
name, ok := data["name"].(string)
if !ok {
    return errors.New("invalid name")
}

age, ok := data["age"].(float64)
if !ok {
    return errors.New("invalid age")
}
```

Why `float64`?

When JSON numbers are decoded into `any` using the standard `encoding/json` package, they are represented as `float64` by default.

For known JSON structures, prefer structs instead of `map[string]any`.

### B. Event processing

Imagine your job queue handles different job types:

```
type EmailJob struct {
    To      string
    Subject string
}

type ImageJob struct {
    ImageURL string
}

type ReportJob struct {
    ReportID int
}
```

A type switch can dispatch the work:

```
func ProcessJob(job any) {
    switch j := job.(type) {

    case EmailJob:
        fmt.Println("Sending email to:", j.To)

    case ImageJob:
        fmt.Println("Processing image:", j.ImageURL)

    case ReportJob:
        fmt.Println("Generating report:", j.ReportID)

    default:
        fmt.Printf("Unsupported job type: %T\n", j)
    }
}
```

This is useful when processing heterogeneous values.

For a production job queue, you may eventually prefer explicit job interfaces or a registered handler system.

### C. Error handling

You will also use interface assertions when working with custom errors.

For example:

```
type ValidationError struct {
    Field string
}

func (e ValidationError) Error() string {
    return "invalid field: " + e.Field
}
```

You can inspect the concrete error type using `errors.As`, which is a standard-library operation designed for error chains.

```
var validationErr ValidationError

if errors.As(err, &validationErr) {
    fmt.Println(validationErr.Field)
}
```

This is related to type assertions, but `errors.As` is preferable for inspecting errors that may be wrapped.

# 11. How these concepts relate to reflection

You might encounter another Go topic called reflection.

Don't confuse the three:

| Concept        | Purpose                                                  |
| -------------- | -------------------------------------------------------- |
| Type assertion | Check/extract a specific concrete type from an interface |
| Type switch    | Branch based on an interface's concrete type             |
| Reflection     | Inspect types and values dynamically at runtime          |

Example:

```
fmt.Printf("%T\n", value)
```

`%T` prints the concrete type.

For deeper runtime inspection:

```
reflect.TypeOf(value)
reflect.ValueOf(value)
```

Reflection is a separate topic and is generally unnecessary for ordinary application logic.

# 12. Common mistakes

| Mistake                                        | Correct understanding                                                         |
| ---------------------------------------------- | ----------------------------------------------------------------------------- |
| Treating assertion as conversion               | Assertion checks type identity                                                |
| Using `value.(int)` when type is uncertain     | Use comma-ok                                                                  |
| Assuming `any` supports arbitrary operations   | Identify the concrete type first                                              |
| Using type switches for every function         | Prefer strongly typed parameters when possible                                |
| Assuming `case nil` matches typed nil pointers | It matches a nil interface                                                    |
| Using `float64` for every JSON number          | It is the default for numbers decoded into `any`, not every decoding strategy |
| Confusing type assertion with reflection       | They are separate mechanisms                                                  |

# 13. Practice exercises

**Type assertion and type switch practice**

0/8

**1. Create an any variable containing an integer and extract it using a type assertion.**

Use value.(int).

**2. Create a safe assertion that handles a string value when an integer is expected.**

Use the comma-ok idiom.

**3. Write a function that accepts any and handles int, string, bool and float64 using a type switch.**

Use switch v := value.(type).

**4. Create a type switch that identifies nil and a typed nil pointer.**

Compare case nil with case \*YourType.

**5. Create two interfaces Reader and Writer, then assert whether a Reader also implements Writer.**

Use r.(Writer).

**6. Decode JSON into map[string]any and safely extract a name and age.**

JSON numbers default to float64.

**7. Create three job structs and use a type switch to process them.**

EmailJob, ImageJob, ReportJob.

**8. Create a custom error and inspect it using errors.As.**

Use a pointer target for a pointer error type.

# 14. Official documentation

- [Go Tour — Type assertions](https://go.dev/tour/methods/15?utm_source=chatgpt.com)
- [Go Tour — Type switches](https://go.dev/tour/methods/16?utm_source=chatgpt.com)
- [Go specification — Type assertions](https://go.dev/ref/spec?utm_source=chatgpt.com#Type_assertions)
- [Go specification — Type switches](https://go.dev/ref/spec?utm_source=chatgpt.com#Type_switches)
- [Go blog — The Laws of Reflection](https://go.dev/blog/laws-of-reflection?utm_source=chatgpt.com)

# Final revision

**Type assertions**

```
value, ok := data.(int)
```

Checks whether an interface contains an `int` and safely extracts it.

**Type switches**

```
switch v := data.(type) {
case int:
    // Handle int
case string:
    // Handle string
default:
    // Handle other types
}
```

Handles multiple possible concrete types.

**Topic classification**

- Parent topic: Interfaces in Go.
- Subtopic: Runtime type inspection.
- Related topic: Empty interface and `any`.
- Next advanced topic: Reflection.
