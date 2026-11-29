# Pointers in Go — Complete Guide

## 1. What is a pointer?

A pointer is a variable that stores the **memory address of another variable**.

Normally, when you declare a variable, it stores a value.

```
package main

import "fmt"

func main() {
    age := 21

    fmt.Println(age)  // 21
    fmt.Println(&age) // Memory address
}
```

Here:

- `age` stores the value `21`.
- `&age` gives the memory address of `age`.

A pointer stores that address.

```
package main

import "fmt"

func main() {
    age := 21

    var ptr *int = &age

    fmt.Println(age)  // 21
    fmt.Println(ptr)  // Address of age
    fmt.Println(*ptr) // 21
}
```

Let's understand the syntax.

| Expression | Meaning                                |
| ---------- | -------------------------------------- |
| `age`      | Value stored in the variable           |
| `&age`     | Address of the variable                |
| `ptr`      | Pointer variable containing an address |
| `*ptr`     | Value at the address stored in ptr     |
| `*int`     | Pointer type that points to an integer |

**Important:** `*` has two related but different uses:

```
var ptr *int // Declares a pointer to int
value := *ptr // Dereferences the pointer
```

## 2. Address operator (**`&`**)

The address operator returns the memory address of a variable.

```
package main

import "fmt"

func main() {
    x := 100
    y := 200

    fmt.Println(&x)
    fmt.Println(&y)
}
```

Every variable has an address during its lifetime, but you generally shouldn't depend on a specific address.

You can also assign an address to a pointer:

```
x := 100

ptr := &x

fmt.Println(ptr)
```

Go automatically infers the pointer type as `*int`.

## 3. Dereferencing operator (**`*`**)

Dereferencing means accessing or modifying the value stored at the address.

```
package main

import "fmt"

func main() {
    x := 10

    ptr := &x

    fmt.Println(*ptr) // 10

    *ptr = 50

    fmt.Println(x) // 50
}
```

What's happening?

**Memory representation (conceptual)**

**Variable **`x`

# 50

Value stored at an address

**Pointer **`ptr`

# Address of x

Stores x's address

Dereferencing ptr accesses x

`*ptr = 50` modifies the original variable, not a separate copy.

This is one of the main reasons pointers are useful.

## 4. Nil pointers

A pointer's zero value is `nil`.

```
var ptr *int

fmt.Println(ptr) // nil
```

A nil pointer does not point to a valid value.

You can check it:

```
var ptr *int

if ptr == nil {
    fmt.Println("Pointer is nil")
}
```

But this will panic:

```
var ptr *int

fmt.Println(*ptr) // Runtime panic
```

**Rule:** Always ensure a pointer is non-nil before dereferencing it, unless the surrounding logic guarantees it.

Backend example:

```
func getUserName(name *string) string {
    if name == nil {
        return "Guest"
    }

    return *name
}
```

This is useful when a field is optional.

## 5. Go is pass-by-value — even with pointers

This is a particularly important concept.

Go always passes arguments by value. It does not have pass-by-reference parameters.

Let's compare.

**Without pointers:**

```
func changeValue(x int) {
    x = 100
}

func main() {
    num := 10

    changeValue(num)

    fmt.Println(num) // 10
}
```

Why?

The function receives a copy of `num`. Modifying that copy doesn't modify the original.

**With pointers:**

```
func changeValue(x *int) {
    *x = 100
}

func main() {
    num := 10

    changeValue(&num)

    fmt.Println(num) // 100
}
```

What happens internally?

1. `&num` obtains the address of `num`.
2. That address is copied into the function's parameter `x`.
3. `*x = 100` modifies the value at that address.
4. The original `num` now contains `100`.

The pointer itself is also passed by value. The copied pointer still points to the same underlying variable.

## 6. Pointer to a struct

This is where pointers become particularly useful in backend development.

Consider a user struct:

```
type User struct {
    ID   int
    Name string
    Age  int
}
```

Create a pointer to it:

```
func main() {
    user := User{
        ID:   1,
        Name: "Rahul",
        Age:  21,
    }

    ptr := &user

    fmt.Println(ptr)
    fmt.Println((*ptr).Name)
}
```

Go provides convenient syntax:

```
fmt.Println(ptr.Name)
```

Instead of writing:

```
(*ptr).Name
```

Both access the same struct field.

**Important:** Go automatically dereferences pointers when accessing struct fields.

### Modifying a struct through a pointer

```
func updateUser(user *User) {
    user.Name = "Ankush"
    user.Age = 22
}

func main() {
    user := User{
        ID:   1,
        Name: "Rahul",
        Age:  21,
    }

    updateUser(&user)

    fmt.Println(user)
}
```

Output:

```
{1 Ankush 22}
```

This pattern is common when updating database entities, application state, and configuration objects.

## 7. Pointer receivers vs value receivers

Go methods can have either value receivers or pointer receivers.

```
type User struct {
    Name string
}
```

**Value receiver:**

```
func (u User) UpdateName(name string) {
    u.Name = name
}
```

This modifies a copy of the struct.

```
user := User{Name: "Rahul"}
user.UpdateName("Ankush")

fmt.Println(user.Name) // Rahul
```

**Pointer receiver:**

```
func (u *User) UpdateName(name string) {
    u.Name = name
}
```

This modifies the original struct.

```
user := User{Name: "Rahul"}
user.UpdateName("Ankush")

fmt.Println(user.Name) // Ankush
```

Go automatically takes the address of an addressable variable when calling a pointer-receiver method.

### When should you use pointer receivers?

| Situation                            | Recommendation                    |
| ------------------------------------ | --------------------------------- |
| Method modifies the receiver         | Pointer receiver                  |
| Struct is large                      | Usually pointer receiver          |
| Consistent method set across methods | Prefer consistency                |
| Small immutable value-like struct    | Value receiver can be appropriate |

One important rule: don't mix pointer and value receivers arbitrarily for the same type.

## 8. Pointer to a pointer (**`**T`**)

A pointer can itself have an address. This allows you to create a pointer to a pointer.

```
package main

import "fmt"

func main() {
    x := 10

    ptr := &x
    pptr := &ptr

    fmt.Println(x)      // 10
    fmt.Println(*ptr)   // 10
    fmt.Println(**pptr) // 10
}
```

Conceptually:

```
pptr ---> ptr ---> x ---> 10
```

Why does this matter?

Consider a function that needs to change which object a pointer refers to.

```
func updatePointer(ptr **int) {
    value := 100
    *ptr = &value
}

func main() {
    x := 10
    ptr := &x

    updatePointer(&ptr)

    fmt.Println(*ptr) // 100
}
```

Here, the function changes the caller's pointer itself.

You won't use `**T` frequently in ordinary Go backend code, but it is useful to understand.

## 9. Pointers and slices, maps, and arrays

This is where Go's value semantics become interesting.

Go always passes these values by value, but their internal structures behave differently.

| Type    | What gets copied when passed to a function? | Can the function affect caller-visible data? |
| ------- | ------------------------------------------- | -------------------------------------------- |
| Integer | Integer value                               | No, unless pointer is used                   |
| Struct  | Struct value                                | No, unless pointer is used                   |
| Array   | Entire array                                | No, unless pointer is used                   |
| Slice   | Slice descriptor                            | Yes, through shared backing array            |
| Map     | Map value                                   | Yes, through shared underlying map           |
| Pointer | Pointer value (address)                     | Yes, through dereferencing                   |

### Slice example

A slice contains a pointer to an underlying array, a length, and a capacity.

```
func update(nums []int) {
    nums[0] = 100
}

func main() {
    nums := []int{1, 2, 3}

    update(nums)

    fmt.Println(nums) // [100 2 3]
}
```

Why?

The slice descriptor is copied, but both descriptors refer to the same backing array.

**Important distinction:** If the function appends to the slice, it may allocate a new backing array. The caller's slice length does not automatically change.

```
func add(nums []int) {
    nums = append(nums, 4)
}

func main() {
    nums := []int{1, 2, 3}

    add(nums)

    fmt.Println(nums) // [1 2 3]
}
```

To update the caller's slice descriptor, return the new slice:

```
func add(nums []int) []int {
    return append(nums, 4)
}

func main() {
    nums := []int{1, 2, 3}
    nums = add(nums)

    fmt.Println(nums) // [1 2 3 4]
}
```

You can also use `*[]T`, but returning the updated slice is generally cleaner.

### Map example

```
func update(users map[int]string) {
    users[1] = "Ankush"
}

func main() {
    users := make(map[int]string)

    update(users)

    fmt.Println(users[1]) // Ankush
}
```

A map does not generally need a pointer when passing it to functions.

## 10. How does Go manage memory for pointers?

This is an important topic for understanding Go internals.

Consider:

```
func createUser() *User {
    user := User{
        Name: "Rahul",
    }

    return &user
}
```

The local variable `user` is declared inside the function, but we return its address.

Does this cause a dangling pointer?

**No.**

Go manages memory through garbage collection. The compiler performs escape analysis to determine whether values need to outlive their current stack frame.

If a value must remain alive after its function returns, the compiler ensures it has an appropriate lifetime, commonly by allocating it on the heap.

Conceptually:

**Function execution**

**Stack frame**

`user := User{Name: "Rahul"}`

**Heap allocation (conceptual)**

`User{Name: "Rahul"}`

Because the returned pointer keeps the value reachable after the function returns, the value must remain alive. Actual allocation decisions are compiler-dependent.

### Escape analysis

Escape analysis determines whether a variable can remain on the stack or needs to escape to the heap.

You can inspect compiler decisions using:

```
go build -gcflags="-m" .
```

You may see messages indicating that a variable escapes to the heap.

**Important:** Returning a pointer does not automatically mean every value must be heap allocated in every possible context. The compiler can optimize allocations when it proves the value doesn't need to escape.

### Garbage collection

Go has a garbage collector.

When an allocated object is no longer reachable from live program references, it becomes eligible for garbage collection.

For example:

```
func main() {
    user := &User{Name: "Rahul"}

    fmt.Println(user.Name)

    user = nil
}
```

Setting `user = nil` removes this particular reference. It does not guarantee immediate garbage collection; other references may still exist.

## 11. When should you use pointers in backend development?

Here are some common applications.

### A. Updating database entities

```
type User struct {
    ID    int
    Name  string
    Email string
}

func updateEmail(user *User, email string) {
    user.Email = email
}
```

### B. Avoiding large struct copies

```
type ServerConfig struct {
    // Imagine many configuration fields
}

func startServer(config *ServerConfig) {
    // Use the original configuration
}
```

Passing a pointer can avoid copying a large struct.

### C. Optional fields

```
type CreateUserRequest struct {
    Name  string
    Age   *int
    Email *string
}
```

Why use pointers?

- `Age == nil`: The client did not provide an age.
- `Age != nil` and `*Age == 0`: The client explicitly provided zero.

This distinction is useful when handling JSON requests and PATCH operations.

### D. Dependency injection

```
type UserService struct {
    // Dependencies can be stored here
}

type UserHandler struct {
    service *UserService
}
```

Handlers often hold pointers to services or repositories so the application can share the same service instance.

### E. Shared mutable state

```
type Counter struct {
    Value int
}

func increment(counter *Counter) {
    counter.Value++
}
```

Pointers allow different parts of your program to work with the same object. When multiple goroutines access mutable shared state, you must also handle synchronization.

## 12. Common pointer mistakes

| Mistake                                                            | Why it's wrong                                            |
| ------------------------------------------------------------------ | --------------------------------------------------------- |
| Dereferencing a nil pointer                                        | Causes a runtime panic                                    |
| Returning the address of a local variable and assuming it's unsafe | Go manages the variable's lifetime                        |
| Using pointers everywhere                                          | Adds complexity without necessarily improving performance |
| Using pointer to map unnecessarily                                 | Maps already share underlying data                        |
| Forgetting that Go passes pointers by value                        | Can lead to incorrect assumptions                         |
| Returning pointers to unnecessary temporary objects                | Can increase allocation pressure                          |
| Concurrently modifying pointed data without synchronization        | Can cause data races                                      |

A few additional rules:

- Go does not support pointer arithmetic in ordinary safe Go code.
- Go does not have a `free()` function for manual memory deallocation.
- You generally should not use `unsafe.Pointer` until you understand normal pointers, memory layout, and garbage collection.

## 13. Practical exercises

Try solving these without looking at the solutions.

**Pointer practice**

0/7 completed

**1. Write a function that swaps two integers using pointers.**

Use two pointer parameters.

**2. Write a function that increments an integer using a pointer.**

Modify the value through dereferencing.

**3. Create a Student struct and update its marks using a pointer receiver.**

Use a method with receiver \*Student.

**4. Write a function that changes the caller's pointer to point to a new integer.**

Use a pointer to a pointer.

**5. Create a function that updates a slice element. Explain why no pointer to the slice is needed.**

Think about the slice descriptor and backing array.

**6. Create a User struct with an optional Age field using \*int.**

Distinguish an omitted age from age zero.

**7. Write a function that updates a user's email and returns an error if the pointer is nil.**

Combine pointer validation with multiple return values.

## 14. Official resources

- [Go Tour — Pointers](https://go.dev/tour/moretypes/1?utm_source=chatgpt.com)
- [Go FAQ — Stack or heap allocation](https://go.dev/doc/faq?utm_source=chatgpt.com#stack_or_heap)
- [Go specification — Address operators](https://go.dev/ref/spec?utm_source=chatgpt.com#Address_operators)
- [Go GC guide](https://go.dev/doc/gc-guide?utm_source=chatgpt.com)

## What you should understand before moving ahead

You should be able to explain these concepts without referring to notes:

1. What is a pointer, and what do `&` and `*` do?
2. What is a nil pointer?
3. Why is Go still pass-by-value when using pointers?
4. Why can a function modify a struct through `*Struct`?
5. What is the difference between pointer and value receivers?
6. Why don't slices and maps usually need pointers?
7. What are escape analysis and garbage collection?
8. When should you avoid pointers?
