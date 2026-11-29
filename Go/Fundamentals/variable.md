# Core Go Fundamentals — Deep Internal to Advanced Understanding

# 1. Variables, Constants and Zero Values
## 1.1 What is a variable?
A variable is a named storage location associated with a particular type.

In Go, every variable has:

- A name.
- A type.
- A value.
- A lifetime.
- A storage location determined by compiler and runtime decisions.

Example:

```
package main

import "fmt"

func main() {
    var age int = 21

    fmt.Println(age)
}
```

Here:

| Property      | Value          |
| ------------- | -------------- |
| Variable name | `age`          |
| Type          | `int`          |
| Value         | `21`           |
| Scope         | `main()` block |

One important distinction: a variable is a language-level concept, not necessarily a permanently reserved physical memory location. The compiler can optimize its storage, keep it in a register, or eliminate it entirely.

## 1.2 Different ways to declare variables
Go provides several ways to declare variables.

### A. Declaration with explicit type
```
var age int
var name string
var salary float64
```

You can assign values later:

```
var age int
age = 21
```

You can also initialize directly:

```
var age int = 21
```

### B. Type inference
Go can infer the variable type from the initialization value.

```
var age = 21
var name = "Ankush"
var price = 99.50
```

The compiler determines the types.

Conceptually:

```
var age = 21
```

is equivalent to:

```
var age int = 21
```

For an untyped numeric constant, Go selects a suitable default type based on the context. Here, `21` defaults to `int`.

### C. Short variable declaration (**`:=`**)
This is one of the most frequently used declarations in Go.

```
age := 21
name := "Ankush"
isActive := true
```

The compiler infers the types.

**Important rules:**

- Only works inside functions.
- Cannot be used at package level.
- Must declare at least one new variable in the current scope.
- Cannot be used to redeclare a variable without introducing another new variable.

Example:

```
func main() {
    age := 21

    age = 22 // Assignment

    age, name := 23, "Ankush" // age reused, name newly declared
}
```

This is valid because `name` is new in the current scope.

But:

```
func main() {
    age := 21
    age := 22 // Compilation error
}
```

Why?

Because `:=` is a declaration, not an ordinary assignment. It requires at least one new variable.

### D. Multiple variable declarations
```
var (
    name    string = "Ankush"
    age     int    = 21
    isReady bool   = true
)
```

Useful when declaring related variables.

Another form:

```
var x, y, z int = 10, 20, 30
```

### E. Package-level variables
Variables can be declared outside functions.

```
package main

var applicationName = "GoServer"
var maxConnections = 100

func main() {
    // Access package-level variables
}
```

These variables have package scope and exist for the lifetime of the program.

**Backend use case:**

```
var (
    defaultPageSize = 20
    maxPageSize     = 100
)
```

These might represent application-level configuration defaults.

For mutable configuration, however, avoid using global variables unnecessarily. Prefer explicit configuration structures and dependency injection.

## 1.3 Variable scope
Scope determines where a variable can be accessed.

Go has several relevant scopes.

### A. Package scope
```
package main

var serverName = "API Server"

func main() {
    fmt.Println(serverName)
}
```

Accessible throughout the package, subject to declaration visibility.

### B. Function scope
```
func main() {
    age := 21
    fmt.Println(age)
}
```

Accessible only within the function's relevant lexical scope.

### C. Block scope
```
func main() {
    age := 21

    if age > 18 {
        message := "Adult"
        fmt.Println(message)
    }

    // message cannot be accessed here
}
```

Every `{}` block can introduce a new lexical scope.

### D. Shadowing
Shadowing happens when an inner scope declares a variable with the same name as a variable in an outer scope.

```
func main() {
    age := 21

    if true {
        age := 25
        fmt.Println(age) // 25
    }

    fmt.Println(age) // 21
}
```

Two different variables exist here.

This is a common source of bugs.

Consider a backend-style example:

```
func getUser() error {
    var err error

    if true {
        user, err := fetchUser()
        if err != nil {
            return err
        }

        fmt.Println(user)
    }

    return err
}
```

Here, `err` inside the `if` statement reuses the outer `err`, because `user` is a new variable and `err` already exists in the same surrounding scope.

But consider:

```
func getUser() error {
    var err error

    if true {
        user := "Ankush"
        err := validate(user)

        if err != nil {
            return err
        }
    }

    return err
}
```

This creates a new inner `err`. The outer `err` remains unchanged.

**Engineering lesson:** When working with errors, database operations and HTTP handlers, understand scope carefully. Accidental shadowing can make code behave differently from what you expect.

# 1.4 Constants in Go
A constant is a value determined at compile time.

Unlike variables, constants cannot be modified after declaration.

```
const pi = 3.14159
const maxUsers = 100
const appName = "Go Backend"
```

You cannot write:

```
const age = 21

age = 22 // Compilation error
```

### Why do constants exist?
Constants are useful for values that should not change during program execution.

Examples:

- Mathematical values.
- HTTP status codes.
- Fixed configuration identifiers.
- Default limits.
- Protocol-related values.

Example:

```
const (
    MaxRetries = 3
    DefaultPort = 8080
    MaxPageSize = 100
)
```

### A. Typed constants
```
const age int = 21
const price float64 = 99.99
```

These constants have explicitly defined types.

### B. Untyped constants
This is a particularly important Go concept.

```
const age = 21
const pi = 3.141592653589793
```

These are untyped constants.

Go constants can retain arbitrary precision until they are required to be represented by a specific type, subject to the language's constant-expression rules.

Consider:

```
const x = 10

var a int = x
var b float64 = x
var c uint64 = x
```

All three are valid.

Why?

Because `x` is untyped. The compiler can represent its value in each destination type.

Compare:

```
const x int = 10

var a float64 = x // Compilation error
```

Here `x` is explicitly typed as `int`, so Go does not implicitly convert it to `float64`.

You must write:

```
var a float64 = float64(x)
```

**Important distinction:** Go's untyped constants are not the same as dynamically typed values. They are compile-time constant values whose types are determined when required.

### C. Constant expressions
```
const (
    SecondsPerMinute = 60
    MinutesPerHour   = 60
    SecondsPerHour   = SecondsPerMinute * MinutesPerHour
)
```

All expressions must be evaluable at compile time.

This is invalid:

```
func main() {
    x := 10
    // const y = x // Invalid: x is not a constant expression
}
```

## 1.5 The **`iota`** identifier
`iota` is a special predeclared identifier used in constant declarations.

It is especially useful for defining sequences of constants.

```
const (
    Monday = iota
    Tuesday
    Wednesday
    Thursday
    Friday
)
```

Values:

| Constant  | Value |
| --------- | ----- |
| Monday    | 0     |
| Tuesday   | 1     |
| Wednesday | 2     |
| Thursday  | 3     |
| Friday    | 4     |

`iota` starts at zero and increments for each `ConstSpec` within a constant declaration.

### Practical example: User roles
```
type Role int

const (
    Guest Role = iota
    User
    Moderator
    Admin
)
```

Now:

```
fmt.Println(Guest)     // 0
fmt.Println(Admin)     // 3
```

### **Advanced: Bit flags using **`iota`

```
const (
    ReadPermission = 1 << iota
    WritePermission
    DeletePermission
    AdminPermission
)
```

Values:

| Permission | Binary | Decimal |
| ---------- | ------ | ------- |
| Read       | 0001   | 1       |
| Write      | 0010   | 2       |
| Delete     | 0100   | 4       |
| Admin      | 1000   | 8       |

Combining permissions:

```
permissions := ReadPermission | WritePermission

if permissions&ReadPermission != 0 {
    fmt.Println("Can read")
}
```

**Real-world applications:**

- Permission systems.
- Feature flags.
- Protocol flags.
- Bitmask configurations.
- Internal state representation.

One important caveat: Go does not provide enums as a separate language construct. Named types and constants are the idiomatic way to model enum-like values.

# 1.6 Zero Values in Go
This is one of the most important concepts in Go.

In many programming languages, declaring a variable without initializing it can result in an undefined or unpredictable value.

Go takes a different approach.

**Every variable gets a well-defined zero value when created.**

Example:

```
package main

import "fmt"

func main() {
    var age int
    var name string
    var price float64
    var isActive bool

    fmt.Println(age)
    fmt.Println(name)
    fmt.Println(price)
    fmt.Println(isActive)
}
```

Output:

```
0

0
false
```

Each data type has its own zero value.

## Zero-value reference table
| Type      | Zero value                            |
| --------- | ------------------------------------- |
| `int`     | `0`                                   |
| `int8`    | `0`                                   |
| `int32`   | `0`                                   |
| `int64`   | `0`                                   |
| `uint`    | `0`                                   |
| `float32` | `0.0`                                 |
| `float64` | `0.0`                                 |
| `bool`    | `false`                               |
| `string`  | `""`                                  |
| Pointer   | `nil`                                 |
| Slice     | `nil`                                 |
| Map       | `nil`                                 |
| Channel   | `nil`                                 |
| Function  | `nil`                                 |
| Interface | `nil`                                 |
| Struct    | Each field gets its own zero value    |
| Array     | Every element gets its own zero value |

### A. Zero value of strings
```
var name string

fmt.Println(name == "") // true
fmt.Println(len(name))  // 0
```

An empty string is not `nil`.

Strings cannot be assigned `nil`.

### B. Zero value of pointers
```
var ptr *int

fmt.Println(ptr) // <nil>
```

A nil pointer does not point to a valid value.

Dereferencing it causes a runtime panic:

```
fmt.Println(*ptr) // Panic
```

Initialize it first:

```
value := 100
ptr := &value

fmt.Println(*ptr) // 100
```

### C. Zero value of slices
```
var numbers []int

fmt.Println(numbers)        // []
fmt.Println(numbers == nil) // true
fmt.Println(len(numbers))   // 0
fmt.Println(cap(numbers))   // 0
```

Notice something interesting:

A nil slice is usable with certain operations.

```
numbers = append(numbers, 10)
numbers = append(numbers, 20)

fmt.Println(numbers) // [10 20]
```

Go automatically allocates the required backing array.

### D. Zero value of maps
```
var users map[string]int

fmt.Println(users == nil) // true
fmt.Println(len(users))   // 0
```

But there is a critical difference between slices and maps.

You can append to a nil slice, but you cannot insert into a nil map.

```
users["Ankush"] = 21 // Runtime panic
```

You must initialize the map:

```
users = make(map[string]int)

users["Ankush"] = 21
```

### E. Zero value of structs
```
type User struct {
    ID     int
    Name   string
    Active bool
}

func main() {
    var user User

    fmt.Printf("%+v\n", user)
}
```

Output:

```
{ID:0 Name: Active:false}
```

Every field receives its corresponding zero value.

This is particularly useful in Go because structs can be designed so that their zero values are immediately useful.

For example:

```
type Counter struct {
    value int
}

func (c *Counter) Increment() {
    c.value++
}

func main() {
    var c Counter

    c.Increment()
    c.Increment()

    fmt.Println(c.value) // 2
}
```

No explicit initialization was necessary.

## 1.7 Why zero values matter in backend engineering
Imagine creating a user configuration structure:

```
type ServerConfig struct {
    Port        int
    Debug       bool
    Environment string
}
```

You can create it without initializing every field:

```
var config ServerConfig
```

Now:

```
config.Port        // 0
config.Debug       // false
config.Environment // ""
```

This is predictable and safe at the language level.

However, zero values are not always valid business values.

For example:

- Port `0` might mean no specific port selected.
- User ID `0` might be invalid in your application.
- Empty username might be invalid.
- `false` might mean a disabled feature.

This distinction matters when designing APIs and configuration systems.

**Important engineering principle:** A zero value is a valid Go value, but it is not automatically a valid business-domain value.

# 2. Data Types and Type Conversion
Now let's understand how Go represents different kinds of information.

## 2.1 What is a data type?
A data type defines:

1. What kind of value a variable can store.
2. What operations are permitted.
3. How the compiler interprets the value.
4. Its representation and size constraints.
5. Its zero value.

For example:

```
var age int = 21
```

The type `int` tells the compiler that `age` represents an integer.

You cannot directly assign a string to it:

```
age = "twenty-one" // Compilation error
```

Go is a statically typed language.

This means the types of expressions and variables are checked by the compiler, rather than being freely changed during execution.

## 2.2 Go's type classification
**Go data type hierarchy**

**Basic Types**

Values directly representing basic data

**Boolean**

`bool`

**Numeric**

Integers, floats, complex

**String**

`string`

**Other predeclared types**

`byte`, `rune`

**Composite Types**

Types built from other types

Arrays

Slices

Structs

Maps

Pointers

Functions

Channels

Interfaces

There are also defined types, aliases, and type parameters, which we'll discuss where relevant.

## 2.3 Boolean type
The boolean type is:

```
bool
```

It has only two possible values:

```
true
false
```

Example:

```
var isLoggedIn bool = true
var isAdmin bool = false
```

Common operators:

\| Operator | Meaning |\
\|---|---|\
\| `&&` | Logical AND |\
\| `||` | Logical OR |\
\| `!` | Logical NOT |\
\| `==` | Equal |\
\| `!=` | Not equal |

Example:

```
age := 21
hasAccount := true

canAccess := age >= 18 && hasAccount

fmt.Println(canAccess) // true
```

### Short-circuit evaluation
Go evaluates logical expressions using short-circuit evaluation.

```
if user != nil && user.IsActive {
    // Safe to access user.IsActive
}
```

If `user != nil` is false, Go does not evaluate the second operand.

This is useful for preventing nil-pointer dereferences.

## 2.4 Integer types
Go has signed and unsigned integer types.

### Signed integers
| Type    | Size    | Range                                               |
| ------- | ------- | --------------------------------------------------- |
| `int8`  | 8 bits  | -128 to 127                                         |
| `int16` | 16 bits | -32,768 to 32,767                                   |
| `int32` | 32 bits | Approximately -2.147 billion to 2.147 billion       |
| `int64` | 64 bits | Approximately -9.22 quintillion to 9.22 quintillion |

### Unsigned integers
| Type     | Size    | Range                                |
| -------- | ------- | ------------------------------------ |
| `uint8`  | 8 bits  | 0 to 255                             |
| `uint16` | 16 bits | 0 to 65,535                          |
| `uint32` | 32 bits | 0 to 4,294,967,295                   |
| `uint64` | 64 bits | 0 to approximately 18.44 quintillion |

### What is **`int`**?
`int` is a machine-sized integer.

- On a 32-bit architecture: 32 bits.
- On a 64-bit architecture: 64 bits.

Similarly, `uint` is machine-sized and unsigned.

```
var a int = 100
var b int64 = 100
var c uint = 100
```

### When should you use each?
| Type     | Typical use                                                              |
| -------- | ------------------------------------------------------------------------ |
| `int`    | General-purpose integer calculations and indexing                        |
| `int64`  | Explicit 64-bit counters, timestamps and database-related numeric values |
| `uint8`  | Byte-sized values                                                        |
| `uint32` | Fixed-width protocol fields                                              |
| `uint64` | Large non-negative counters and bit operations                           |
| `int32`  | Fixed-width signed values and interoperability                           |

**Practical recommendation:** Use `int` for ordinary Go application logic unless an external format, API, protocol, or storage specification requires a specific width.

### Integer overflow
Integer types have fixed ranges.

```
var x int8 = 127

x++

fmt.Println(x) // -128
```

Go's signed integer arithmetic wraps around on overflow. It does not automatically throw an exception or panic.

For unsigned integers, arithmetic also wraps modulo \\(2^n\\).

This is important when:

- Implementing counters.
- Processing untrusted input.
- Working with financial quantities.
- Performing bit manipulation.
- Handling network packet sizes.

Don't assume arithmetic overflow will be detected automatically.

## 2.5 Floating-point types
Go provides:

```
float32
float64
```

| Type      | Size    | Precision                          |
| --------- | ------- | ---------------------------------- |
| `float32` | 32 bits | Approximately 6–9 decimal digits   |
| `float64` | 64 bits | Approximately 15–17 decimal digits |

Example:

```
var price float64 = 99.99
var temperature float32 = 36.5
```

### Internal representation
Floating-point numbers generally follow IEEE 754.

A floating-point value consists of:

- Sign bit.
- Exponent.
- Fraction/significand.

For a normal binary floating-point number, the value is conceptually represented as:

\\[ (-1)^s \times 1.f \times 2^{e-\text{bias}} \\]

The exact layout and precision depend on the width.

### Why does **`0.1 + 0.2`** sometimes not equal **`0.3`**?
```
a := 0.1
b := 0.2

fmt.Println(a + b == 0.3)
```

Floating-point numbers use binary representation.

Many decimal fractions cannot be represented exactly in binary, so rounding occurs.

For financial calculations, consider using:

- Integer minor units, such as paise or cents.
- A suitable decimal arithmetic library.

Example:

```
priceInPaise := int64(9999)
```

This represents ₹99.99 without floating-point approximation.

## 2.6 Complex numbers
Go also supports complex numbers.

```
var a complex64
var b complex128
```

A complex number contains real and imaginary components.

Example:

```
x := complex(3, 4)

fmt.Println(real(x)) // 3
fmt.Println(imag(x)) // 4
fmt.Println(abs(x))  // No built-in abs for complex
```

For magnitude, use the `cmplx` package:

```
package main

import (
    "fmt"
    "math/cmplx"
)

func main() {
    z := complex(3, 4)

    fmt.Println(cmplx.Abs(z)) // 5
}
```

Use cases:

- Signal processing.
- Scientific computing.
- Fourier transforms.
- Electrical engineering.
- Mathematical simulations.

They are less common in ordinary backend applications.

## 2.7 String type
A string represents an immutable sequence of bytes.

This definition is extremely important.

```
name := "Ankush"
```

A string is not fundamentally an array of characters.

It is a sequence of bytes, usually containing UTF-8 encoded text.

### Internal representation
Conceptually, a Go string contains:

1. A pointer to the underlying bytes.
2. A length in bytes.

A useful conceptual representation is:

```
type StringHeader struct {
    Data *byte
    Len  int
}
```

This is illustrative, not the exact public representation you should depend on.

### String immutability
Once a string is created, its bytes cannot be modified through string indexing.

```
name := "Go"

// name[0] = 'N' // Compilation error
```

You can create a new string:

```
name = "No"
```

### String length
```
name := "Go"

fmt.Println(len(name)) // 2
```

`len()` returns bytes, not Unicode characters.

Consider:

```
name := "नमस्ते"

fmt.Println(len(name))
```

The result is greater than the number of displayed Unicode characters because characters can occupy multiple UTF-8 bytes.

### Byte iteration versus rune iteration
```
text := "Go भाषा"

for i := 0; i < len(text); i++ {
    fmt.Println(text[i])
}
```

This iterates over bytes.

To iterate over Unicode code points:

```
for _, r := range text {
    fmt.Printf("%c ", r)
}
```

A `rune` represents a Unicode code point.

Important distinction: a Unicode code point is not necessarily a user-perceived character. Some visible characters consist of multiple code points.

We'll explore strings, UTF-8, bytes and runes in greater depth when studying strings and memory representation.

## 2.8 Byte and rune
These are particularly important in Go.

### Byte
```
type byte = uint8
```

A byte represents an 8-bit value.

Example:

```
var b byte = 65

fmt.Println(b)         // 65
fmt.Printf("%c\n", b) // A
```

Use cases:

- File processing.
- Network communication.
- Binary data.
- Encoding.
- Cryptography.

### Rune
```
type rune = int32
```

A rune represents a Unicode code point.

Example:

```
var r rune = 'A'

fmt.Println(r)         // 65
fmt.Printf("%c\n", r) // A
```

Consider:

```
text := "A₹"

for _, r := range text {
    fmt.Printf("%c = %U\n", r, r)
}
```

This iterates over Unicode code points, not bytes.

### Byte vs Rune
| Feature         | Byte        | Rune               |
| --------------- | ----------- | ------------------ |
| Underlying type | `uint8`     | `int32`            |
| Width           | 8 bits      | 32 bits            |
| Represents      | One byte    | Unicode code point |
| Typical use     | Binary data | Unicode text       |
| Example         | `65`        | `'₹'`              |

## 2.9 Type aliases and defined types
This is an important language-design concept.

Consider:

```
type UserID int
```

This creates a new defined type.

```
var id UserID = 100
var x int = 200
```

You cannot directly assign `x` to `id`:

```
// id = x // Compilation error

id = UserID(x)
```

Why is this useful?

Because it provides stronger type safety.

For example:

```
type UserID int64
type OrderID int64

func GetUser(id UserID) {
    fmt.Println(id)
}

func main() {
    var userID UserID = 10
    var orderID OrderID = 20

    GetUser(userID)

    // GetUser(orderID) // Compilation error
}
```

Both underlying types are `int64`, but the compiler treats the defined types as distinct.

This prevents accidentally passing an order ID where a user ID is expected.

### Type alias
```
type UserID = int64
```

This does not create a new type.

`UserID` and `int64` are identical types.

| Syntax                | Meaning                    |
| --------------------- | -------------------------- |
| `type UserID int64`   | Creates a new defined type |
| `type UserID = int64` | Creates an alias           |

**Backend application:** Use defined types for domain identifiers, strongly typed quantities and domain-specific values.

# 2.10 Type Conversion
Go does not perform implicit numeric type conversions.

You must explicitly convert values.

Example:

```
var a int = 10
var b int64 = 20

// c := a + b // Compilation error

c := int64(a) + b

fmt.Println(c)
```

### A. Integer conversion
```
var x int64 = 1000

y := int32(x)

fmt.Println(y)
```

But be careful.

```
var x int64 = 300

y := uint8(x)

fmt.Println(y) // 44
```

Why 44?

Because 300 exceeds the maximum value of `uint8` (255). Conversion truncates to the destination type's width.

Go does not automatically validate whether the original value fits.

A safe conversion should check bounds first.

```
func ToUint8(n int64) (uint8, bool) {
    if n < 0 || n > 255 {
        return 0, false
    }

    return uint8(n), true
}
```

### B. Integer to float
```
x := 10
y := float64(x)

fmt.Println(y) // 10
```

This is useful for mathematical calculations.

### C. Float to integer
```
x := 10.99
y := int(x)

fmt.Println(y) // 10
```

The fractional part is discarded. It is not rounded.

If rounding is required:

```
import "math"

x := 10.99
y := int(math.Round(x))

fmt.Println(y) // 11
```

### D. String to integer
Use `strconv`.

```
package main

import (
    "fmt"
    "strconv"
)

func main() {
    age, err := strconv.Atoi("21")

    if err != nil {
        fmt.Println("Invalid number")
        return
    }

    fmt.Println(age)
}
```

`Atoi` converts a decimal string to `int`.

### E. Integer to string
```
age := 21

str := strconv.Itoa(age)

fmt.Println(str) // "21"
```

Remember:

```
str := string(65)
```

does not convert the number 65 to the text `"65"`.

It produces the string `"A"` because 65 is interpreted as a Unicode code point.

Use `strconv.Itoa(65)` when you want `"65"`.

### F. String to float
```
price, err := strconv.ParseFloat("99.99", 64)

if err != nil {
    panic(err)
}

fmt.Println(price)
```

The second argument specifies the desired precision.

### G. Float to string
```
price := 99.99

str := strconv.FormatFloat(price, 'f', 2, 64)

fmt.Println(str) // "99.99"
```

### H. String and byte conversion
```
text := "Hello"

data := []byte(text)

fmt.Println(data)

newText := string(data)

fmt.Println(newText)
```

These conversions are common when working with:

- HTTP request bodies.
- File contents.
- JSON encoding.
- Network protocols.
- Cryptographic functions.

The conversion to `[]byte` creates a mutable byte slice with the string's contents. Do not assume it shares the immutable string's storage.

### I. String and rune conversion
```
text := "Hello"

runes := []rune(text)

fmt.Println(runes)

newText := string(runes)

fmt.Println(newText)
```

This is useful when you need to process Unicode code points.

## 2.11 Type conversion vs type assertion
These are two different concepts.

### Type conversion
Changes a value from one compatible type to another.

```
var x int = 10

y := float64(x)
```

### Type assertion
Extracts a concrete value from an interface.

```
var value any = "Hello"

str, ok := value.(string)

if ok {
    fmt.Println(str)
}
```

Output:

```
Hello
```

If the assertion fails:

```
var value any = 100

str, ok := value.(string)

fmt.Println(str, ok) // "" false
```

Without the comma-ok form, an unsuccessful assertion causes a panic.

Type assertions are important for understanding interfaces, generic programming boundaries and dynamic data handling.

## 2.12 Type conversions in backend applications
Consider an HTTP endpoint:

```
func handler(w http.ResponseWriter, r *http.Request) {
    ageString := r.URL.Query().Get("age")

    age, err := strconv.Atoi(ageString)

    if err != nil {
        http.Error(w, "Invalid age", http.StatusBadRequest)
        return
    }

    if age < 0 || age > 150 {
        http.Error(w, "Age out of range", http.StatusBadRequest)
        return
    }

    fmt.Fprintf(w, "Age: %d", age)
}
```

What happened?

1. HTTP query parameters arrive as strings.
2. We parse the string into an integer.
3. We handle parsing errors.
4. We validate business constraints.
5. We use the converted value.

This is a typical backend data-processing pipeline.

**Remember:** Parsing and validation are separate responsibilities. A successfully parsed integer is not necessarily a valid business value.

# 3. Arrays in Go
Now we move to an important topic that connects directly to memory management, data structures and performance.

## 3.1 What is an array?
An array is a fixed-length collection of elements of the same type.

Example:

```
var numbers [5]int
```

This creates an array containing five integers.

Its zero value is:

```
[0 0 0 0 0]
```

Another example:

```
numbers := [5]int{10, 20, 30, 40, 50}
```

Array characteristics:

- Fixed length.
- Homogeneous elements.
- Indexed access.
- Contiguous element storage.
- Value semantics.
- Length is part of the array's type.

The last two properties are especially important.

## 3.2 Array declaration methods
### A. Declare an empty array
```
var arr [5]int
```

### B. Initialize directly
```
arr := [5]int{10, 20, 30, 40, 50}
```

### C. Let the compiler count the elements
```
arr := [...]int{10, 20, 30}
```

The compiler determines the length.

Here, the type is `[3]int`.

### D. Initialize specific indexes
```
arr := [5]int{
    0: 100,
    2: 300,
    4: 500,
}
```

Output:

```
[100 0 300 0 500]
```

Unspecified elements receive their zero values.

## 3.3 Internal memory representation
This is where arrays become interesting.

Consider:

```
arr := [4]int{10, 20, 30, 40}
```

Conceptually, memory looks like:

**Array: **`[4]int`

# 10
Index 0

# 20
Index 1

# 30
Index 2

# 40
Index 3

Four adjacent integer elements, each with the platform's `int` size.

If `int` is 8 bytes on your architecture, the four integer elements occupy 32 bytes of element storage.

For an array of \\(n\\) elements of size \\(s\\):

\\[ \text{Element storage} = n \times s \\]

This excludes any alignment or surrounding allocation overhead.

### Why contiguous memory matters
Array indexing:

```
fmt.Println(arr[2])
```

The address of an element is conceptually calculated using:

\\[ Address(arr[i]) = BaseAddress + i \times ElementSize \\]

This makes indexed access \\(O(1)\\).

It also gives arrays good cache locality when iterating sequentially.

## 3.4 Array length is part of the type
This is one of Go's most important array rules.

```
var a [3]int
var b [5]int
```

These are different types.

- `a` has type `[3]int`.
- `b` has type `[5]int`.

Therefore:

```
// a = b // Compilation error
```

Even though both arrays contain integers, their lengths differ.

This differs from languages where array length is not part of the ordinary type distinction.

## 3.5 Arrays are value types
This is a crucial concept.

When you assign an array to another array, Go copies the entire array value.

```
func main() {
    a := [3]int{10, 20, 30}

    b := a

    b[0] = 100

    fmt.Println(a) // [10 20 30]
    fmt.Println(b) // [100 20 30]
}
```

Why did `a` not change?

Because `b := a` creates a separate array value.

Conceptually:

**Before assignment**

a

**10**

**20**

**30**

b := a copies the array elements

**a**

10

20

30

**b**

10

20

30

The arrays have independent element storage.

This behavior is known as value semantics.

### Array function parameters
Arrays are also passed by value.

```
func modify(arr [3]int) {
    arr[0] = 100
}

func main() {
    numbers := [3]int{10, 20, 30}

    modify(numbers)

    fmt.Println(numbers) // [10 20 30]
}
```

The function receives a copy.

If you want to modify the original array, pass a pointer:

```
func modify(arr *[3]int) {
    arr[0] = 100
}

func main() {
    numbers := [3]int{10, 20, 30}

    modify(&numbers)

    fmt.Println(numbers) // [100 20 30]
}
```

This distinction matters when passing large arrays to functions.

## 3.6 Array operations
### Accessing elements
```
arr := [4]int{10, 20, 30, 40}

fmt.Println(arr[0]) // 10
fmt.Println(arr[3]) // 40
```

### Updating elements
```
arr[1] = 200
```

### Iteration using traditional loops
```
for i := 0; i < len(arr); i++ {
    fmt.Println(arr[i])
}
```

### Iteration using range
```
for index, value := range arr {
    fmt.Println(index, value)
}
```

### Ignoring the index
```
for _, value := range arr {
    fmt.Println(value)
}
```

### Getting length
```
fmt.Println(len(arr))
```

For arrays, `len` is a compile-time-known constant when its argument is an array expression.

### Comparing arrays
Arrays are comparable if their element type is comparable.

```
a := [3]int{1, 2, 3}
b := [3]int{1, 2, 3}

fmt.Println(a == b) // true
```

You can compare arrays directly.

This is not possible with slices using `==`, except when comparing a slice to `nil`.

## 3.7 Multidimensional arrays
Go supports arrays whose elements are themselves arrays.

Example:

```
var matrix [3][3]int
```

Initialization:

```
matrix := [2][3]int{
    {1, 2, 3},
    {4, 5, 6},
}
```

Representation:

**2 × 3 matrix**

Row 0

**1**

**2**

**3**

Row 1

**4**

**5**

**6**

Access:

```
fmt.Println(matrix[0][1]) // 2
```

Use cases:

- Matrix operations.
- Board games.
- Grid-based algorithms.
- Image processing.
- Fixed-size lookup tables.

## 3.8 When should you use arrays?
Arrays are useful when:

1. The collection size is fixed.
2. You need value semantics.
3. You want a fixed-size data structure.
4. You are implementing low-level algorithms.
5. You need predictable element storage.

Examples:

```
var hash [256]int
var board [8][8]string
var checksum [32]byte
```

The `[32]byte` example is particularly useful in cryptography and hashing.

However, in typical Go application development, slices are considerably more common.

# 4. Slices in Go
Very important for backend development

Slices are among the most important data structures in Go.

You will use slices frequently when:

- Processing HTTP request data.
- Working with database results.
- Handling JSON arrays.
- Building queues.
- Processing logs.
- Managing batches.
- Implementing algorithms.
- Working with file and network data.

Let's understand them internally.

## 4.1 What is a slice?
A slice is a dynamically sized, flexible view into an underlying array.

Example:

```
numbers := []int{10, 20, 30, 40, 50}
```

Unlike arrays, slices do not have their length encoded in their type.

The type of this variable is:

```
[]int
```

Not `[5]int`.

A slice has three important properties:

1. Pointer to an underlying array.
2. Length.
3. Capacity.

These three properties are the foundation of slice behavior.

## 4.2 Internal representation of a slice
Conceptually, a slice descriptor looks like this:

```
type SliceHeader struct {
    Data *int
    Len  int
    Cap  int
}
```

This is a conceptual illustration. Do not use `reflect.SliceHeader` or `unsafe` as your normal way of manipulating slices.

Let's understand each field.

### A. Data pointer
Points to the first element visible through the slice.

### B. Length
The number of elements currently accessible through the slice.

```
numbers := []int{10, 20, 30}

fmt.Println(len(numbers)) // 3
```

### C. Capacity
The number of elements accessible from the slice's starting position to the end of its underlying array.

```
fmt.Println(cap(numbers))
```

For a slice literal, the capacity here is 3.

**Slice descriptor**

# Data
Pointer

# Len
Length

# Cap
Capacity

A slice is a descriptor, not the underlying array itself.

Let's explore this with an example.

```
arr := [5]int{10, 20, 30, 40, 50}

s := arr[1:4]

fmt.Println(s)       // [20 30 40]
fmt.Println(len(s))  // 3
fmt.Println(cap(s))  // 4
```

Why is capacity 4?

Because the slice starts at index 1 in the original array.

There are four elements from that starting point to the end:

```
Original array:
[10] [20] [30] [40] [50]
      ↑
      Slice starts here

Slice:
      [20] [30] [40]
      <----------->
      Length = 3

Capacity:
      [20] [30] [40] [50]
      <----------------->
      Capacity = 4
```

This is a fundamental distinction:

\\[ Length \leq Capacity \\]

## 4.3 Different ways to create slices
### A. Slice literal
```
numbers := []int{10, 20, 30}
```

Go creates the necessary underlying array and a slice referring to it.

### **B. Using **`make`

```
numbers := make([]int, 5)
```

This creates a slice with:

- Length = 5.
- Capacity = 5.
- Five zero-valued elements.

```
fmt.Println(numbers) // [0 0 0 0 0]
```

### C. Using **`make`** with length and capacity
```
numbers := make([]int, 3, 10)
```

Now:

```
fmt.Println(len(numbers)) // 3
fmt.Println(cap(numbers)) // 10
```

Conceptually:

```
Underlying array:
[0] [0] [0] [?] [?] [?] [?] [?] [?] [?]
 |---- length 3 ----|
 |----------- capacity 10 -----------|
```

The remaining capacity exists in the underlying array but is not directly accessible through the current slice indexes.

You can extend the slice using `append`.

### D. Slicing an existing array
```
arr := [5]int{10, 20, 30, 40, 50}

s := arr[1:4]
```

### E. Slicing another slice
```
numbers := []int{10, 20, 30, 40, 50}

s := numbers[1:4]
```

This does not automatically create a new independent array.

Both slices refer to the same underlying array.

## 4.4 Understanding slice expressions
General syntax:

```
slice[low:high]
```

The resulting slice includes:

- Element at `low`.
- Elements up to, but not including, `high`.

Example:

```
numbers := []int{10, 20, 30, 40, 50}

fmt.Println(numbers[1:4]) // [20 30 40]
```

The resulting length is:

\\[ high-low \\]

So:

\\[ 4-1=3 \\]

### Different slice expressions
```
numbers := []int{10, 20, 30, 40, 50}

fmt.Println(numbers[:3]) // [10 20 30]
fmt.Println(numbers[2:]) // [30 40 50]
fmt.Println(numbers[:])  // [10 20 30 40 50]
```

### Full slice expression
Go also supports:

```
slice[low:high:max]
```

This lets you explicitly restrict the capacity of the resulting slice.

Example:

```
numbers := []int{10, 20, 30, 40, 50}

s := numbers[1:3:4]

fmt.Println(s)      // [20 30]
fmt.Println(len(s)) // 2
fmt.Println(cap(s)) // 3
```

Why capacity 3?

Because:

\\[ cap = max-low \\]

\\[ 4-1=3 \\]

This is useful for controlling whether an append operation can reuse the original underlying array.

## 4.5 The most important slice concept: Shared underlying arrays
This is where many Go developers make mistakes.

Consider:

```
func main() {
    numbers := []int{10, 20, 30, 40, 50}

    a := numbers[1:4]

    a[0] = 200

    fmt.Println(numbers)
    fmt.Println(a)
}
```

Output:

```
[10 200 30 40 50]
[200 30 40]
```

Why did modifying `a` change `numbers`?

Because `a` is a view into the same underlying array.

**Shared underlying array**

**10**

**200**

**30**

**40**

**50**

numbers: indexes 0–4

a starts at index 1

**200**

**30**

**40**

a: indexes 1–3

Two different slice descriptors can refer to the same array.

This is called aliasing.

### Another example
```
numbers := []int{1, 2, 3, 4, 5}

a := numbers[:3]
b := numbers[1:4]

b[0] = 100

fmt.Println(a) // [1 100 3]
```

Because `a[1]` and `b[0]` refer to the same underlying element.

**Why does this matter?**

Suppose you have a function:

```
func process(data []int) {
    data[0] = 999
}
```

Calling it:

```
numbers := []int{10, 20, 30}

process(numbers)

fmt.Println(numbers) // [999 20 30]
```

Although a slice descriptor is passed by value, its underlying array can still be shared.

This is a very important distinction:

- The slice descriptor is copied.
- The underlying array is not automatically copied.

## 4.6 **`append()`** — How slices grow
`append` is one of the most frequently used built-in functions in Go.

Syntax:

```
newSlice := append(existingSlice, elements...)
```

Example:

```
numbers := []int{10, 20, 30}

numbers = append(numbers, 40)

fmt.Println(numbers) // [10 20 30 40]
```

Notice that we assign the result back to `numbers`.

Why?

Because `append` returns a slice descriptor representing the resulting slice. It may point to the original underlying array or to a newly allocated one.

### Case 1: Enough capacity exists
```
numbers := make([]int, 2, 5)

numbers[0] = 10
numbers[1] = 20

fmt.Println(len(numbers)) // 2
fmt.Println(cap(numbers)) // 5

numbers = append(numbers, 30)
```

Since the underlying array has enough capacity, Go can reuse it.

Conceptually:

```
Before:
[10] [20] [?] [?] [?]
 |-- length 2 --|
 |---- capacity 5 ----|

After append:
[10] [20] [30] [?] [?]
 |----- length 3 -----|
 |---- capacity 5 ----|
```

### Case 2: Capacity is insufficient
```
numbers := make([]int, 2, 2)

numbers[0] = 10
numbers[1] = 20

numbers = append(numbers, 30)
```

There is no remaining capacity.

Go must allocate a new backing array, copy the existing elements and append the new element.

Conceptually:

**Before append**

**10**

**20**

Capacity = 2, Length = 2

Append 30 — capacity exhausted

**Old array**

[10, 20]

**New array**

[10, 20, 30, ...]

New backing array allocated

The original slice is not automatically updated to refer to the new array. The returned slice is.

That's why this is correct:

```
numbers = append(numbers, 30)
```

And this is a common mistake:

```
append(numbers, 30) // Returned slice ignored
```

The operation may still modify the backing array, but the resulting slice length is lost. Never ignore the result when you intend to grow a slice.

## 4.7 How does Go decide new capacity?
This is an important internal implementation topic.

When a slice runs out of capacity, Go's runtime grows the backing storage.

However, there is no simple language guarantee that capacity always doubles.

The growth policy depends on:

- Current capacity.
- Requested new length.
- Element size.
- Runtime implementation.
- Memory allocator size classes and rounding.

The exact growth algorithm can change between Go versions.

A simplified mental model is:

```
Small capacity:
    Growth may be relatively aggressive.

Larger capacity:
    Growth becomes more gradual.

Allocation:
    Runtime may round storage to allocator size classes.
```

Do not write code that depends on an exact capacity growth sequence.

### Inspect capacity growth yourself
```
package main

import "fmt"

func main() {
    var numbers []int

    for i := 0; i < 20; i++ {
        oldCap := cap(numbers)

        numbers = append(numbers, i)

        if oldCap != cap(numbers) {
            fmt.Printf(
                "Length: %d, New Capacity: %d\n",
                len(numbers),
                cap(numbers),
            )
        }
    }
}
```

Run this on your Go installation and observe the results.

The output illustrates the growth decisions of your particular runtime.

### Amortized time complexity
Appending one element is not always \\(O(1)\\).

Sometimes it requires copying all existing elements, which costs \\(O(n)\\).

However, across many append operations, dynamic array growth gives amortized \\(O(1)\\) append complexity.

This is an important algorithmic property.

For \\(n\\) appends, the total work is typically \\(O(n)\\), so average work per append is \\(O(1)\\).

## **4.8 **`make()`** versus **`append()`

These two serve different purposes.

### `make`

Creates and initializes a slice with a specified length and optional capacity.

```
numbers := make([]int, 5, 10)
```

### `append`

Adds elements and returns the resulting slice.

```
numbers = append(numbers, 100)
```

Compare:

| Property                   | `make`              | `append`                               |
| -------------------------- | ------------------- | -------------------------------------- |
| Purpose                    | Create slice        | Add elements                           |
| Returns                    | Slice               | Slice                                  |
| Can allocate backing array | Yes                 | Yes, when required                     |
| Changes length             | Sets initial length | Increases length                       |
| Sets capacity              | Optional capacity   | Runtime determines if growth is needed |

### A common mistake
```
numbers := make([]int, 5)

numbers = append(numbers, 10)

fmt.Println(numbers)
```

Output:

```
[0 0 0 0 0 10]
```

Why?

Because `make([]int, 5)` already created five elements.

If you want an initially empty slice with room for five elements:

```
numbers := make([]int, 0, 5)

numbers = append(numbers, 10)

fmt.Println(numbers) // [10]
```

This distinction is important in production code.

## 4.9 **`copy()`** — Copying slice elements
Go provides a built-in `copy` function.

```
copy(destination, source)
```

Example:

```
source := []int{10, 20, 30}

destination := make([]int, len(source))

n := copy(destination, source)

fmt.Println(destination) // [10 20 30]
fmt.Println(n)           // 3
```

Now modifying the destination does not change the source:

```
destination[0] = 999

fmt.Println(source)      // [10 20 30]
fmt.Println(destination) // [999 20 30]
```

Why?

Because `copy` copies the elements into a different backing array.

### Important: Destination length matters
```
source := []int{10, 20, 30, 40, 50}

destination := make([]int, 3)

n := copy(destination, source)

fmt.Println(destination) // [10 20 30]
fmt.Println(n)           // 3
```

The number of copied elements is:

\\[ \min(len(destination), len(source)) \\]

### Overlapping slices
An interesting property of `copy` is that overlapping source and destination slices are handled correctly.

```
numbers := []int{1, 2, 3, 4, 5}

copy(numbers[1:], numbers[:4])

fmt.Println(numbers)
```

Output:

```
[1 1 2 3 4]
```

This is useful for shifting elements inside a slice.

### **Independent copy using **`append`

You can also create a copy like this:

```
source := []int{10, 20, 30}

destination := append([]int(nil), source...)
```

Or use:

```
destination := slices.Clone(source)
```

The `slices` package is part of the standard library.

It is often the clearest choice for cloning a slice.

## 4.10 Nil slices versus empty slices
This is extremely important when building APIs.

Consider:

```
var a []int

b := []int{}

c := make([]int, 0)
```

All three have:

```
len(...) == 0
```

But their nil status differs.

| Slice                 | Nil? | Length | Capacity |
| --------------------- | ---- | ------ | -------- |
| `var a []int`         | Yes  | 0      | 0        |
| `b := []int{}`        | No   | 0      | 0        |
| `c := make([]int, 0)` | No   | 0      | 0        |

Example:

```
fmt.Println(a == nil) // true
fmt.Println(b == nil) // false
fmt.Println(c == nil) // false
```

### Why does this matter?
Because JSON serialization can produce different results.

```
package main

import (
    "encoding/json"
    "fmt"
)

func main() {
    var a []int
    b := []int{}

    x, _ := json.Marshal(a)
    y, _ := json.Marshal(b)

    fmt.Println(string(x)) // null
    fmt.Println(string(y)) // []
}
```

In a REST API, these are semantically different responses in some client contracts.

- `null`: no slice value.
- `[]`: an explicitly empty collection.

Neither is universally correct. Choose according to the API contract.

### When to use which?
Use nil slices when:

- There is no value yet.
- You want the natural zero value.
- You are accumulating results and may have no results.

Use initialized empty slices when:

- Your API requires an empty JSON array.
- An empty collection is explicitly meaningful.
- A library or function contract requires a non-nil slice.

## 4.11 Slice capacity and memory retention
This is a subtle but important memory-management issue.

Consider:

```
func main() {
    data := make([]int, 1_000_000)

    small := data[:10]

    _ = small
}
```

The small slice still references the large underlying array.

Even though its length is only 10, the backing array may remain reachable through `small`.

The garbage collector cannot reclaim an object while it is still reachable.

### Real-world example: Reading a large file
Imagine you have a large byte buffer and want to retain only a small portion.

```
largeData := make([]byte, 10_000_000)

smallData := largeData[:100]
```

`smallData` still references the original large backing array.

If the original data is no longer needed, you can create an independent copy:

```
smallData := append([]byte(nil), largeData[:100]...)
```

Now the large backing array can become eligible for garbage collection once no other references exist.

The `slices.Clone` function is another useful option for cloning.

**Important:** Garbage collection is based on reachability, not the length of the slice.

## 4.12 Three-index slicing and append isolation
Let's revisit full slice expressions because they are useful in real systems.

```
numbers := []int{10, 20, 30, 40, 50}

a := numbers[1:3]
```

Here:

```
fmt.Println(len(a)) // 2
fmt.Println(cap(a)) // 4
```

Appending one element can reuse the existing array:

```
a = append(a, 99)

fmt.Println(numbers) // [10 20 99 40 50]
```

Why?

Because `a` had spare capacity.

Now:

```
numbers := []int{10, 20, 30, 40, 50}

a := numbers[1:3:3]

fmt.Println(len(a)) // 2
fmt.Println(cap(a)) // 2
```

Appending:

```
a = append(a, 99)

fmt.Println(numbers) // [10 20 30 40 50]
fmt.Println(a)       // [20 30 99]
```

Because `a` had no spare capacity, Go allocated new backing storage.

This technique can prevent an append from modifying elements beyond a slice's visible range in the original array.

However, remember that restricting capacity does not create an independent copy of existing elements. Modifying `a[0]` still modifies `numbers[1]`.

## 4.13 Passing slices to functions
Consider:

```
func update(numbers []int) {
    numbers[0] = 100
}

func main() {
    arr := []int{10, 20, 30}

    update(arr)

    fmt.Println(arr) // [100 20 30]
}
```

Why does it work?

The slice descriptor is copied into the function, but it still references the same underlying array.

### What if we append inside the function?
```
func add(numbers []int) {
    numbers = append(numbers, 40)
}

func main() {
    arr := []int{10, 20, 30}

    add(arr)

    fmt.Println(arr) // [10 20 30]
}
```

The caller does not see the new length.

Why?

Because the function modified its local slice descriptor.

Correct implementation:

```
func add(numbers []int) []int {
    numbers = append(numbers, 40)
    return numbers
}

func main() {
    arr := []int{10, 20, 30}

    arr = add(arr)

    fmt.Println(arr) // [10 20 30 40]
}
```

Alternatively, pass a pointer to the slice:

```
func add(numbers *[]int) {
    *numbers = append(*numbers, 40)
}
```

But returning the resulting slice is generally the cleaner, more idiomatic approach.

## 4.14 Slice iteration
### Traditional loop
```
numbers := []int{10, 20, 30}

for i := 0; i < len(numbers); i++ {
    fmt.Println(numbers[i])
}
```

### Range loop
```
for index, value := range numbers {
    fmt.Println(index, value)
}
```

### Only values
```
for _, value := range numbers {
    fmt.Println(value)
}
```

### Modifying values
Be careful:

```
for _, value := range numbers {
    value *= 2
}
```

This does not modify the original slice.

Why?

Because `value` is a copy of each element.

Correct:

```
for i := range numbers {
    numbers[i] *= 2
}
```

This modifies the actual elements.

## 4.15 Deleting elements from slices
Go does not have a dedicated built-in `delete` operation for slices.

You typically combine `append` and slicing.

Suppose you want to delete index 2.

```
numbers := []int{10, 20, 30, 40, 50}

i := 2

numbers = append(numbers[:i], numbers[i+1:]...)

fmt.Println(numbers) // [10 20 40 50]
```

Let's understand:

```
numbers[:i]
```

Gives:

```
[10 20]
```

And:

```
numbers[i+1:]
```

Gives:

```
[40 50]
```

The `...` expands the second slice into individual arguments to `append`.

### Complexity
Deleting an element while preserving order generally requires shifting subsequent elements.

Time complexity:

\\[ O(n) \\]

### Deleting without preserving order
If order does not matter:

```
func DeleteUnordered(s []int, i int) []int {
    s[i] = s[len(s)-1]
    return s[:len(s)-1]
}
```

This takes \\(O(1)\\) time, excluding other considerations.

Use it only when changing element order is acceptable.

### Important memory consideration
When deleting elements containing pointers or references, simply shortening a slice may leave old references in the backing array.

Those references can keep objects alive.

For example, for a slice of pointers:

```
s = append(s[:i], s[i+1:]...)
```

The old final element may still remain in the unused backing-array portion.

You can clear the unused slot:

```
func Delete[T any](s []T, i int) []T {
    copy(s[i:], s[i+1:])
    clear(s[len(s)-1:])
    return s[:len(s)-1]
}
```

This uses generics, available since Go 1.18.

For ordinary scalar types such as `int`, clearing is not usually relevant to garbage collection. For pointer-containing types, it can matter.

## 4.16 Inserting elements into a slice
There is no built-in insertion operation either.

One way:

```
numbers := []int{10, 20, 40, 50}

i := 2
value := 30

numbers = append(numbers, 0)

copy(numbers[i+1:], numbers[i:])

numbers[i] = value

fmt.Println(numbers) // [10 20 30 40 50]
```

Steps:

1. Increase the slice length.
2. Shift elements to the right.
3. Insert the new value.

Time complexity:

\\[ O(n) \\]

If you need frequent insertions and deletions in the middle, consider whether a different data structure would be more appropriate.

## 4.17 Slices and concurrency
This is a major backend engineering concern.

Slices are not automatically thread-safe.

Consider:

```
var numbers []int

go func() {
    numbers = append(numbers, 10)
}()

go func() {
    numbers = append(numbers, 20)
}()
```

This is unsafe.

Both goroutines can modify the same slice variable and potentially its backing array concurrently.

You may encounter data races, lost updates or other invalid behavior.

### Use a mutex
```
package main

import (
    "fmt"
    "sync"
)

func main() {
    var (
        numbers []int
        mu      sync.Mutex
        wg      sync.WaitGroup
    )

    for i := 0; i < 10; i++ {
        wg.Add(1)

        go func(n int) {
            defer wg.Done()

            mu.Lock()
            numbers = append(numbers, n)
            mu.Unlock()
        }(i)
    }

    wg.Wait()

    fmt.Println(numbers)
}
```

The mutex protects modifications to the shared slice.

Remember:

- A slice descriptor is mutable.
- Its backing array is mutable.
- Concurrent unsynchronized access can create data races.
- A slice is not made thread-safe merely because it is passed by value.

Use:

```
go run -race .
```

The race detector can help identify data races in your programs.

## 4.18 Slice performance and memory optimization
Now let's look at how you should think about slices as a backend engineer.

### A. Preallocate when the size is known
Less efficient approach:

```
var users []string

for i := 0; i < 10000; i++ {
    users = append(users, "user")
}
```

Better when you know the expected count:

```
users := make([]string, 0, 10000)

for i := 0; i < 10000; i++ {
    users = append(users, "user")
}
```

Why?

Because preallocation can reduce repeated backing-array allocations and copying.

### B. Avoid unnecessary copies
If you only need to read a slice, you can generally pass the slice directly.

```
func calculateTotal(prices []int) int {
    total := 0

    for _, price := range prices {
        total += price
    }

    return total
}
```

Passing a slice copies its descriptor, not the entire underlying array.

### C. Avoid retaining unnecessarily large arrays
If a small slice must outlive a large buffer, clone the small portion.

### D. Use the correct capacity
Do not preallocate enormous slices without reason.

Preallocation itself consumes memory for the backing array.

### E. Understand allocation behavior
The compiler and runtime decide whether allocations are placed on the stack or heap based on escape analysis and other implementation details.

Use:

```
go build -gcflags="-m" .
```

This helps inspect compiler optimization and escape-analysis decisions.

Do not assume that every slice uses heap memory or that every small slice uses stack memory.

# 4.19 Slices in real backend development
Let's connect everything to the work you will actually do.

### Example 1: Processing user IDs
```
func FilterActiveUsers(
    users []int64,
    active map[int64]bool,
) []int64 {
    result := make([]int64, 0, len(users))

    for _, id := range users {
        if active[id] {
            result = append(result, id)
        }
    }

    return result
}
```

Concepts used:

- Slice parameters.
- Preallocation.
- `append`.
- Range.
- Map lookup.
- Returning slices.

### Example 2: Pagination
```
func Paginate[T any](
    items []T,
    page int,
    pageSize int,
) []T {
    if page < 1 || pageSize < 1 {
        return []T{}
    }

    start := (page - 1) * pageSize

    if start >= len(items) {
        return []T{}
    }

    end := start + pageSize

    if end > len(items) {
        end = len(items)
    }

    return items[start:end]
}
```

Usage:

```
users := []string{
    "A", "B", "C", "D", "E", "F",
}

result := Paginate(users, 2, 2)

fmt.Println(result) // [C D]
```

This example uses generics, introduced in Go 1.18.

Notice that pagination returns a slice sharing the original backing array. If the returned data must be independently owned, clone it.

Also, production pagination should validate multiplication overflow and impose a maximum page size.

### Example 3: Batch processing
Imagine a job queue containing 10,000 jobs.

Instead of processing all jobs at once, you can divide them into batches.

```
func Batch[T any](items []T, size int) [][]T {
    if size <= 0 {
        return nil
    }

    var batches [][]T

    for i := 0; i < len(items); i += size {
        end := i + size

        if end > len(items) {
            end = len(items)
        }

        batches = append(batches, items[i:end])
    }

    return batches
}
```

Usage:

```
jobs := []string{
    "job1", "job2", "job3",
    "job4", "job5", "job6",
}

batches := Batch(jobs, 2)
```

Output:

```
[[job1 job2] [job3 job4] [job5 job6]]
```

One important consideration: these batches share the original backing array. If batches are processed concurrently and independently, consider copying them to avoid unintended mutation and ownership problems.

### Example 4: JSON response
```
type User struct {
    ID   int64  `json:"id"`
    Name string `json:"name"`
}

func getUsers() []User {
    users := make([]User, 0)

    users = append(users, User{
        ID:   1,
        Name: "Ankush",
    })

    return users
}
```

The `[]User` slice represents a collection of users and is naturally suitable for JSON array encoding.

# 5. Arrays vs Slices — Complete Comparison
This distinction should become second nature.

| Feature            | Array                       | Slice                    |
| ------------------ | --------------------------- | ------------------------ |
| Size               | Fixed                       | Dynamic length           |
| Type               | `[5]int`                    | `[]int`                  |
| Underlying storage | Own elements                | References backing array |
| Assignment         | Copies elements             | Copies descriptor        |
| Function argument  | Array copied                | Slice descriptor copied  |
| Can grow?          | No                          | Yes, using `append`      |
| Length             | Fixed                       | Can change               |
| Capacity           | Same as length              | Can exceed length        |
| Comparable         | Yes, if elements comparable | Only comparable to `nil` |
| Typical use        | Fixed-size data             | Dynamic collections      |
| Backend usage      | Specialized                 | Very common              |

### The most important conceptual difference
```
// Array
a := [3]int{1, 2, 3}
b := a

b[0] = 100

fmt.Println(a) // [1 2 3]
```

```
// Slice
a := []int{1, 2, 3}
b := a

b[0] = 100

fmt.Println(a) // [100 2 3]
```

The first copies the array. The second copies the slice descriptor, so both descriptors refer to the same underlying array.

# 6. Important Go Internals You Should Understand
Let's consolidate the underlying concepts.

## 6.1 Stack vs Heap
You will frequently hear that Go allocates variables on the stack or heap.

### Stack
The goroutine stack stores function-call frames and local data as determined by the compiler.

```
func calculate() int {
    x := 10
    y := 20

    return x + y
}
```

The compiler may keep `x` and `y` in registers, or use stack storage, depending on optimization.

### Heap
The heap is managed by Go's garbage collector.

Objects that need to outlive their current stack frame, among other cases, may be allocated on the heap.

Example:

```
func createPointer() *int {
    x := 100
    return &x
}
```

The returned pointer remains valid after the function returns. The compiler ensures the referenced value has an appropriate lifetime, commonly through heap allocation.

### Escape analysis
Go uses escape analysis to determine whether values need to outlive their current scope.

Inspect it:

```
go build -gcflags="-m" .
```

Important:

- `var` does not mean stack allocation.
- `new()` does not guarantee heap allocation.
- `make()` does not guarantee heap allocation.
- Returning a pointer does not automatically mean every related object must escape.

Allocation decisions are implementation details.

## 6.2 Value semantics vs reference-like behavior
Go is a pass-by-value language.

This is true for:

- Integers.
- Booleans.
- Arrays.
- Pointers.
- Slices.
- Maps.
- Structs.
- Interfaces.

The difference is what the copied value contains.

For example:

```
x := 10
y := x
```

`y` receives a copy of the integer.

But:

```
a := []int{10, 20}
b := a
```

`b` receives a copy of the slice descriptor. The descriptor refers to the same backing array.

This is why slices often behave as though they were reference types, even though Go passes their descriptors by value.

# 7. Common Mistakes You Must Avoid
These are worth revisiting during practice.

| Mistake                                     | Why it's wrong                                         | Correct approach                              |
| ------------------------------------------- | ------------------------------------------------------ | --------------------------------------------- |
| Using `:=` outside functions                | Short declarations are function-local                  | Use `var`                                     |
| Assuming zero-value map accepts writes      | Nil maps cannot be assigned into                       | Use `make`                                    |
| Mixing `int` and `int64`                    | Go does not implicitly convert                         | Explicit conversion                           |
| Using `string(65)` for `"65"`               | Converts code point to string                          | `strconv.Itoa(65)`                            |
| Assuming `len(string)` counts characters    | It counts bytes                                        | Use `range` or `[]rune`                       |
| Assuming arrays share storage               | Array assignment copies elements                       | Use pointers if shared modification is needed |
| Ignoring `append` result                    | The returned slice may have changed storage and length | Reassign                                      |
| Assuming slices are independent             | They can share backing arrays                          | Clone when necessary                          |
| Modifying a range variable                  | It is an element copy                                  | Modify using the index                        |
| Assuming nil and empty slices are identical | They serialize differently                             | Choose intentionally                          |
| Ignoring slice capacity                     | Append may overwrite shared backing storage            | Understand aliasing                           |
| Assuming slices are thread-safe             | Concurrent mutations can race                          | Synchronize access                            |

# 8. Practical Mastery Tasks
Now comes the most important part: actually mastering these concepts.

Since your objective is to develop strong Go backend fundamentals, don't stop after understanding the theory. Implement the following exercises.

**Core Go mastery checklist**

0/39 completed

**1. Variables and constants**

Declare variables using all three declaration styles.

Demonstrate package, function and block scope.

Create examples of variable shadowing.

Create typed and untyped constants.

Implement an enum-like user role using iota.

Create a bitmask permission system.

Demonstrate zero values for every major Go type.

**2. Data types and conversion**

Explore all signed and unsigned integer types.

Demonstrate integer overflow using int8 and uint8.

Compare float32 and float64 precision.

Demonstrate string immutability.

Count bytes versus runes in multilingual strings.

Implement safe integer conversion with bounds checking.

Convert strings to integers and floats using strconv.

Implement a strongly typed UserID and OrderID.

**3. Arrays**

Create arrays using all initialization techniques.

Demonstrate array copying and independent modification.

Pass arrays to functions by value.

Pass array pointers to functions.

Implement matrix addition and multiplication.

Compare two arrays.

Implement a fixed-size circular buffer using an array.

**4. Slices — fundamentals**

Create slices using literals and make.

Experiment with len and cap.

Create slices from arrays and other slices.

Demonstrate shared underlying arrays.

Implement append and observe capacity changes.

Use three-index slicing.

Compare nil and empty slices.

Implement independent slice copying.

**5. Slices — advanced**

Implement insertion and deletion operations.

Implement ordered and unordered deletion.

Implement a generic pagination function.

Implement generic batch processing.

Implement a bounded buffer using slices.

Demonstrate memory retention through subslices.

Use clear to release references in unused elements.

Create a concurrent slice using sync.Mutex.

Run the race detector on unsafe concurrent slice operations.

Reset checklist

# 9. Mini Projects to Test Your Understanding
After completing the exercises, build these small implementations.

| Project                       | Concepts tested                     |
| ----------------------------- | ----------------------------------- |
| Permission Manager            | Constants, iota, bitwise operations |
| Fixed-size Ring Buffer        | Arrays, pointers, indexing          |
| Dynamic Integer Collection    | Slices, append, copy                |
| Pagination Engine             | Slices, bounds checking, generics   |
| Batch Processing Utility      | Slices, capacity, subslicing        |
| Concurrent Counter Collection | Slices, mutexes, race detection     |

These are small components that can later be reused in larger backend projects.

For example, your job queue can use slices for in-memory batches, while your URL shortener can use strongly typed IDs and carefully designed configuration structures.

# 10. Recommended Documentation Structure
Since you're learning Go in depth and want to maintain technical notes, use a GitHub repository dedicated to Go learning.

I recommend this structure:

```
go-mastery/
│
├── README.md
│
├── 01-fundamentals/
│   ├── variables-constants.md
│   ├── zero-values.md
│   ├── data-types.md
│   ├── type-conversion.md
│   ├── arrays.md
│   ├── slices.md
│   │
│   └── practice/
│       ├── variables.go
│       ├── constants.go
│       ├── arrays.go
│       └── slices.go
│
├── 02-functions/
├── 03-pointers/
├── 04-structs-methods/
├── 05-interfaces/
├── 06-concurrency/
│
└── projects/
```

For each topic, document only these things:

1. Core concept.
2. Internal working.
3. Important language rules.
4. Code examples.
5. Common mistakes.
6. Performance considerations.
7. Real-world applications.
8. Questions you couldn't initially answer.

Do not copy entire tutorials into your repository. Write explanations in your own words and preserve the examples you personally implemented.

# 11. Official Go Resources
These are the resources I recommend using alongside your experiments.

[Go 1.27 - What's New, Support Lifecycle & EOL](https://images.openai.com/static-rsc-4/nSTskF2VCFMtisE6aphiw76p21kRIbLiDJvjpGcd8bcfiXl4cVSVD_i2Gq9cV8yx-nXNZgPiPzKFl10kciEqX5030-zNHhcv3iYuEUaAjVZEXDdQ6uOrY6KezXrbXh93xLTDegdwiG8rtQqOcCw7u9Bqk32ZWn0K0ImigCPmrlU?purpose=inline)

**The Go Programming Language**

Official language documentation

[Go documentation](https://go.dev/doc/?utm_source=chatgpt.com)

**Effective Go**

Understand idiomatic Go programming, naming, declarations and code organization.

[Read Effective Go](https://go.dev/doc/effective_go?utm_source=chatgpt.com)

**Go Language Specification**

The authoritative source for language rules, types, declarations, arrays and slices.

[Read Go specification](https://go.dev/ref/spec?utm_source=chatgpt.com)

**Go Blog: Go Slices**

Understand slice internals, backing arrays and slice behavior.

[Read Go Slices: usage and internals](https://go.dev/blog/slices-intro?utm_source=chatgpt.com)

**Go Slices package**

Explore standard-library operations such as Clone, Delete, Sort and Compact.

[Explore slices package](https://pkg.go.dev/slices?utm_source=chatgpt.com)

# 12. Final Mastery Test
Before moving to the next Go topic, make sure you can answer these without looking at your notes.

1. What is the difference between `var x int` and `x := 10`?
2. Why are untyped constants special in Go?
3. How does `iota` work internally from the language's perspective?
4. What are zero values, and why are nil slices appendable but nil maps not writable?
5. What is the difference between a defined type and a type alias?
6. Why does Go prohibit implicit numeric conversions?
7. Why does `string(65)` produce `"A"` rather than `"65"`?
8. Why is `len("नमस्ते")` not necessarily the number of displayed characters?
9. Why are array lengths part of their types?
10. What happens when an array is assigned to another array?
11. What exactly is stored in a slice descriptor?
12. What is the difference between slice length and capacity?
13. Why can modifying one slice modify another slice?
14. What happens internally when append exceeds capacity?
15. Why must you reassign the result of append?
16. How does Go's slice growth strategy work?
17. How do three-index slice expressions restrict capacity?
18. What is the difference between nil and empty slices in JSON?
19. How can a small subslice keep a large backing array alive?
20. Why does modifying a range variable not modify the original slice?
21. How do you safely delete pointer-containing elements from a slice?
22. Why are concurrent append operations unsafe without synchronization?
23. How does escape analysis influence allocation decisions?
24. When would you choose an array instead of a slice?
