# Go Maps — Complete Deep Dive (Fundamentals to Internals)

# 1. What is a Map in Go?

A map is a built-in data structure that stores data in **key-value pairs**.

Each key is associated with a value.

For example, suppose you want to store students and their marks.

| Key (Student) | Value (Marks) |
| ------------- | ------------- |
| Ankush        | 95            |
| Rahul         | 85            |
| Aman          | 90            |
| Priya         | 92            |

Instead of searching through an array to find a student's marks, you can directly access the value using the key.

```
package main

import "fmt"

func main() {
    marks := map[string]int{
        "Ankush": 95,
        "Rahul":  85,
        "Aman":   90,
        "Priya":  92,
    }

    fmt.Println(marks["Ankush"]) // 95
}
```

The key is `"Ankush"` and its corresponding value is `95`.

### Why use maps?

Consider a slice:

```
users := []string{
    "Ankush",
    "Rahul",
    "Aman",
    "Priya",
}
```

If you want to check whether `"Aman"` exists, you generally need to iterate through the slice.

Time complexity:

\\[ O(n) \\]

With a map:

```
users := map[string]bool{
    "Ankush": true,
    "Rahul":  true,
    "Aman":   true,
    "Priya":  true,
}

fmt.Println(users["Aman"])
```

Average lookup complexity:

\\[ O(1) \\]

This is the primary advantage of hash-based maps.

However, remember that \\(O(1)\\) is the expected or average-case lookup complexity, not a guarantee that every lookup takes constant time.

# 2. Map Declaration and Initialization

There are multiple ways to create maps in Go.

## 2.1 Using `var`

```
var users map[string]int
```

Here:

- Key type: `string`
- Value type: `int`

But there is something important.

This map is nil.

```
fmt.Println(users == nil) // true
fmt.Println(len(users))   // 0
```

A nil map is readable, but you cannot insert elements into it.

```
users["Ankush"] = 21 // Runtime panic
```

Why?

Because a nil map has no initialized map storage for insertion.

## 2.2 Using `make()`

The most common initialization method:

```
users := make(map[string]int)
```

Now the map is initialized.

```
users["Ankush"] = 21
users["Rahul"] = 22

fmt.Println(users)
```

You can also provide an initial capacity hint:

```
users := make(map[string]int, 100)
```

This tells the runtime that you expect approximately 100 entries.

Important:

- It does not limit the map to 100 elements.
- It does not establish a fixed maximum size.
- It is an allocation/growth hint, not a capacity contract.

## 2.3 Using a map literal

```
users := map[string]int{
    "Ankush": 21,
    "Rahul":  22,
    "Aman":   20,
}
```

This is convenient when you already know the initial values.

## 2.4 Nil map vs initialized empty map

This distinction is important.

```
var a map[string]int

b := map[string]int{}

c := make(map[string]int)
```

| Property | `a`     | `b`     | `c`     |
| -------- | ------- | ------- | ------- |
| Nil?     | Yes     | No      | No      |
| Length   | 0       | 0       | 0       |
| Read     | Allowed | Allowed | Allowed |
| Insert   | Panic   | Allowed | Allowed |
| Delete   | Allowed | Allowed | Allowed |

Example:

```
var users map[string]int

fmt.Println(users["Ankush"]) // 0
fmt.Println(len(users))     // 0

delete(users, "Ankush")     // Safe
```

A nil map lookup returns the zero value of its value type.

But insertion into a nil map panics.

**Remember:** If a map needs to receive entries, initialize it using `make` or a map literal.

# 3. Map Internal Implementation — How Does Go Store Maps?

Most important section for internal understanding

Now let's move beyond syntax.

You should understand how a map works internally, because this is what makes it useful for high-performance backend applications.

Go maps are hash-based data structures.

A hash table generally uses:

1. A hash function.
2. Buckets.
3. Key-value storage.
4. Collision handling.
5. Growth and reorganization.

Let's understand each.

## 3.1 What is a hash table?

Imagine you have these key-value pairs:

```
users := map[string]int{
    "Ankush": 21,
    "Rahul":  22,
    "Aman":   20,
    "Priya":  23,
}
```

How does Go find the value for `"Ankush"` quickly?

Does it check every key one by one?

No. That would be linear search.

Instead, it uses a hash function.

A hash function converts a key into a hash value.

Conceptually:

\\[ Hash("Ankush") = 837261 \\]

This is just an illustrative number, not Go's actual hash output.

The hash value is then used to determine where the entry should be stored.

## 3.2 How hash-based lookup works

Consider a simplified hash table with eight buckets.

**Simplified hash table**

Illustrative structure, not Go's exact runtime layout.

Bucket 0

**Priya**

23

Bucket 1

**—**

—

Bucket 2

**Ankush**

21

Bucket 3

**Rahul**

22

Bucket 4

**—**

—

Bucket 5

**Aman**

20

Bucket 6

**—**

—

Bucket 7

**—**

—

Suppose you want:

```
fmt.Println(users["Ankush"])
```

Conceptually:

1. Go receives the key `"Ankush"`.
2. It computes a hash for the key.
3. It determines the relevant bucket.
4. It examines candidate entries.
5. It verifies the actual key.
6. It returns the corresponding value.

This avoids scanning the entire map in the normal case.

## 3.2 Important update: Go 1.24 changed map implementation

Before going further, there is an important version-specific detail.

Historically, Go maps used a bucket-based hash table with overflow buckets. Starting with **Go 1.24, the built-in map implementation changed to Swiss Tables**. Modern Go uses this newer design by default. 

[image](https://www.google.com/s2/favicons?domain=https://go.dev\&sz=32)

The Go Programming Language+1



This means you should understand two things:

- General hash-table concepts: hash functions, collisions, lookup, insertion and deletion.
- Modern Go implementation: Swiss Tables, groups, control bytes, probing and directory-based growth.

The earlier eight-bucket diagram was a simplified conceptual illustration, not the exact modern Go implementation.

Let's understand the actual implementation.

## 3.3 Modern Go map architecture — Swiss Tables

The modern Go map has three major structural levels:

**Map**

Top-level map structure

**Directory**

Selects the appropriate table

**Table 1**

Independent hash table

**Table 2**

Independent hash table

**Each table contains groups**

Group 0

8 slots + control word

Group 1

8 slots + control word

Group 2

8 slots + control word

Group 3

8 slots + control word

Let's understand each component.

### A. Map

The top-level structure maintains information such as:

- Total number of entries.
- Hash seed.
- Directory information.
- Growth-related metadata.

You don't interact with these fields directly. They are runtime implementation details.

### B. Directory

The directory points to one or more tables.

The hash of a key helps determine which table should handle that key.

Why have multiple tables?

Because it allows the runtime to grow portions of a large map independently instead of always rebuilding the entire map.

### C. Table

A table is an independent Swiss Table.

It contains groups of slots, along with metadata for managing storage and growth.

### D. Group

A group contains:

- 8 slots.
- An 8-byte control word, with one control byte corresponding to each slot.

Each slot stores a key-value entry.

**Inside one Swiss Table group**

Conceptual illustration

Slot 0

Ankush

21

Slot 1

Rahul

22

Slot 2

Aman

20

Slot 3

Priya

23

Slot 4

—

—

Slot 5

—

—

Slot 6

—

—

Slot 7

—

—

**Control word**

H2

H2

H2

H2

E

E

E

E

H2 = occupied slot fingerprint; E = empty slot. Real control bytes also encode deleted-slot states.

A Swiss Table group uses its control word to quickly identify which slots might contain a requested key.

This is one of the major performance advantages of the design.

[image](https://www.google.com/s2/favicons?domain=https://go.dev\&sz=32)

The Go Programming Language+1

## 3.4 Hash function and hash calculation

Let's understand how the hash function participates in lookup.

A hash function takes a key and produces a hash value.

Conceptually:

\\[ H = Hash(key, seed) \\]

For example:

```
Hash("Ankush") = some 64-bit value
```

The actual value is runtime-dependent. Go uses type-specific hashing machinery and a per-map hash seed.

Two important properties:

1. The same key within the same map must produce a consistent hash for correct lookup.
2. Different keys can produce the same hash. This is called a collision.

A hash function should distribute keys sufficiently well to avoid excessive collisions.

### Why does Go use a hash seed?

Suppose an attacker sends specially constructed input designed to cause many hash collisions.

If a hash table becomes overloaded with collisions, lookup performance can degrade.

A randomized per-map seed makes it harder to predict and deliberately construct collision patterns.

It is one of the protections against hash-flooding attacks.

Important: Hash randomization is not a replacement for authentication, input validation or other security controls.

## 3.5 H1 and H2 — Splitting the hash

Modern Go's Swiss Table implementation divides the hash into two logical portions.

- **H1:** Upper 57 bits.
- **H2:** Lower 7 bits.

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1

Conceptually:

**64-bit hash**

**H1**

57 bits

**H2**

7 bits

Used for table/group selection and probing

Fingerprint

Why split the hash?

Because these portions perform different jobs.

### H1 — Where should we search?

H1 helps determine the initial group and the subsequent probe sequence.

### H2 — Which entries are worth checking?

H2 is stored in the control byte of an occupied slot.

Suppose you are searching for `"Ankush"`.

The runtime calculates its H2 fingerprint and compares it with the control bytes of the group's slots.

If the fingerprints don't match, those slots can be ruled out without comparing the full keys.

If a fingerprint matches, the runtime performs the actual key comparison.

**Important:** An H2 match does not prove that the key is equal. It only identifies a possible candidate.

This reduces unnecessary key comparisons.

## 3.6 Collision handling — Open addressing

Let's first understand the general problem.

Suppose:

```
Hash("Ankush") → Group 2
Hash("Rahul")  → Group 2
```

Both keys initially point to the same group.

This is a collision.

Modern Go's Swiss Table uses open addressing.

In open addressing, entries are stored in the table's slots, and when the initial location cannot accommodate an insertion, the runtime searches other groups according to a probe sequence.

This differs from the older chained-bucket design.

### Simplified example

Suppose a group is full.

```
Group 0: [A] [B] [C] [D] [E] [F] [G] [H]
```

The runtime follows its probing strategy to inspect another group.

```
Group 1: [I] [J] [K] [ ] [ ] [ ] [ ] [ ]
```

The new entry can be placed in an available slot in the appropriate probe sequence.

The actual Go implementation uses triangular probing, rather than simply checking the next group linearly.

### What is triangular probing?

It is a probing sequence in which the distance between successive group positions increases.

Conceptually, for successive probes, the offsets accumulate as:

\\[ 1,\ 2,\ 3,\ 4,\ldots \\]

The cumulative displacement follows triangular numbers:

\\[ 1,\ 3,\ 6,\ 10,\ldots \\]

This helps distribute searches across the table.

The exact indexing and wraparound are handled by the runtime.

## 3.7 Why are there eight slots per group?

There is a good performance reason.

The control bytes for all eight slots are stored together in an 8-byte control word.

The runtime can compare fingerprints for multiple entries efficiently.

This improves:

- Cache efficiency.
- Candidate filtering.
- Lookup performance.
- Memory access patterns.

The design is influenced by Swiss Tables originally developed for Google's Abseil library.

You don't need to implement these optimizations yourself, but understanding them gives you a better picture of modern hash-table engineering.

[image](https://www.google.com/s2/favicons?domain=https://go.dev\&sz=32)

The Go Programming Language+1

## 3.8 Why does Go not allow a table to become completely full?

Open-addressed hash tables need empty slots to guarantee that probing can terminate.

Modern Go's implementation maintains a load limit. In the current implementation, a group of eight slots is allowed an average load of at most seven slots, leaving room for an empty slot.

This is an implementation detail, not a language-level capacity guarantee.

When storage approaches its growth threshold, the runtime grows or reorganizes the table.

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1

## 3.9 How does map growth work?

Consider:

```
users := make(map[string]int)

for i := 0; i < 100000; i++ {
    users[fmt.Sprintf("user-%d", i)] = i
}
```

As more entries are inserted, the existing tables eventually need more storage.

The runtime manages growth.

Modern Go can split a table into smaller tables and update its directory.

Conceptually:

**Before growth**

**Directory**

**Table A**

Growing table

Table splitting / directory adjustment

**Updated directory**

**Table A**

**Table B**

This architecture allows the runtime to manage growth at a finer granularity.

The runtime must also preserve correct lookup and iteration behavior while tables are changing.

**Engineering takeaway:** You should not depend on the number of tables, exact growth thresholds, or internal hash layout. These are runtime implementation details.

# 4. Which Types Can Be Used as Map Keys?

This is a very important Go language rule.

The key type must be comparable.

Syntax:

```
map[KeyType]ValueType
```

Let's understand what comparable means.

A type is comparable if values of that type can be compared using `==` and `!=`.

## 4.1 Valid map key types

| Type        | Valid?                        | Example              |
| ----------- | ----------------------------- | -------------------- |
| `int`       | Yes                           | `map[int]string`     |
| `int64`     | Yes                           | `map[int64]bool`     |
| `string`    | Yes                           | `map[string]int`     |
| `bool`      | Yes                           | `map[bool]string`    |
| `float64`   | Yes                           | `map[float64]string` |
| `pointer`   | Yes                           | `map[*User]int`      |
| `array`     | Yes, if elements comparable   | `map[[3]int]string`  |
| `struct`    | Yes, if all fields comparable | `map[UserID]string`  |
| `interface` | Yes, with runtime caveats     | `map[any]string`     |

## 4.2 Invalid map key types

These cannot directly be used as map keys:

```
map[[]int]string // Invalid
map[map[string]int]string // Invalid
map[func()]string // Invalid
```

Why?

Slices, maps and functions are not comparable.

For example:

```
a := []int{1, 2, 3}
b := []int{1, 2, 3}

// fmt.Println(a == b) // Compilation error
```

Since slices cannot be compared using `==` (except against nil), they cannot be used as map keys.

## 4.3 Struct as a map key

This is particularly useful.

```
type Point struct {
    X int
    Y int
}

func main() {
    distances := map[Point]int{
        {X: 1, Y: 2}: 10,
        {X: 3, Y: 4}: 20,
    }

    fmt.Println(distances[Point{X: 1, Y: 2}])
}
```

Why does this work?

Because all fields of `Point` are comparable.

Struct equality compares corresponding fields.

This is useful for:

- Coordinate lookup.
- Composite identifiers.
- Cache keys.
- Two-dimensional grid algorithms.

## 4.4 Arrays as map keys

```
cache := map[[3]int]string{
    {1, 2, 3}: "result",
}

fmt.Println(cache[[3]int{1, 2, 3}])
```

Arrays are comparable if their element types are comparable.

## 4.5 Interface keys — An important trap

Consider:

```
m := map[any]string{}

m[10] = "integer"
m["hello"] = "string"
m[true] = "boolean"
```

This is valid.

But look at:

```
m[[]int{1, 2, 3}] = "slice"
```

This causes a runtime panic.

Why?

The static key type `any` is comparable, but the dynamic value stored inside the interface is a slice, which is not comparable.

Therefore, the key's dynamic value must also be comparable.

**Remember:** A map with an interface key type does not make arbitrary values valid keys.

## 4.6 Floating-point keys and NaN

A subtle edge case:

```
nan := math.NaN()

m := map[float64]string{
    nan: "value",
}
```

A floating-point NaN is technically comparable as a type, so it is accepted as a map key.

However:

```
fmt.Println(nan == nan) // false
```

Consequently, looking up the same NaN value does not work as you might expect.

Avoid NaN as a map key unless you have a deliberate reason and understand the consequences.

# 5. Map Operations

Now let's learn all the operations you will use in actual Go programs.

## 5.1 Insertion

Syntax:

```
mapName[key] = value
```

Example:

```
users := make(map[string]int)

users["Ankush"] = 21
users["Rahul"] = 22
users["Aman"] = 20

fmt.Println(users)
```

If the key does not exist, an entry is created.

If it already exists, its value is replaced.

## 5.2 Updating an existing value

```
users := map[string]int{
    "Ankush": 21,
}

users["Ankush"] = 22

fmt.Println(users["Ankush"]) // 22
```

A map cannot contain two distinct entries with equal keys.

A new assignment to an existing key updates its associated value.

## 5.3 Accessing values

```
users := map[string]int{
    "Ankush": 21,
    "Rahul":  22,
}

fmt.Println(users["Ankush"]) // 21
```

What happens if a key does not exist?

```
fmt.Println(users["Aman"]) // 0
```

Go returns the zero value of the map's value type.

This creates an important problem.

How do you distinguish:

- A key that does not exist.
- A key that exists and has value zero?

Use the comma-ok idiom.

## 5.4 Checking whether a key exists

```
value, ok := users["Aman"]
```

Here:

- `value` contains the value, or its zero value if absent.
- `ok` indicates whether the key exists.

Example:

```
users := map[string]int{
    "Ankush": 21,
    "Rahul":  0,
}

value, ok := users["Rahul"]

fmt.Println(value) // 0
fmt.Println(ok)    // true
```

Now:

```
value, ok = users["Aman"]

fmt.Println(value) // 0
fmt.Println(ok)    // false
```

This distinction is critical.

**Map lookup**

`value, ok := users["Rahul"]`

ok = true

**Key exists**

Value may be zero

ok = false

**Key absent**

Zero value returned

### Backend application

Suppose you're checking whether a session exists:

```
session, exists := sessions[token]

if !exists {
    http.Error(w, "Unauthorized", http.StatusUnauthorized)
    return
}

fmt.Println(session)
```

This is a very common pattern.

## 5.5 Deletion

Go provides a built-in `delete` function.

```
delete(mapName, key)
```

Example:

```
users := map[string]int{
    "Ankush": 21,
    "Rahul":  22,
    "Aman":   20,
}

delete(users, "Rahul")

fmt.Println(users)
```

Output contains only Ankush and Aman.

Important properties:

- Deleting an existing key removes its entry.
- Deleting a missing key is safe.
- Deleting from a nil map is safe.
- `delete` does not return a value.

Example:

```
var users map[string]int

delete(users, "Ankush") // Safe
```

## 5.6 Getting the number of entries

Use:

```
len(users)
```

Example:

```
users := map[string]int{
    "Ankush": 21,
    "Rahul":  22,
}

fmt.Println(len(users)) // 2
```

The runtime maintains the entry count, so `len` is an efficient operation.

## 5.7 Clearing an entire map

Go provides the built-in `clear` function.

```
users := map[string]int{
    "Ankush": 21,
    "Rahul":  22,
}

clear(users)

fmt.Println(len(users)) // 0
```

It removes all entries.

It is also safe on a nil map:

```
var users map[string]int

clear(users) // Safe
```

`clear` was introduced in Go 1.21.

Important: Clearing entries does not guarantee that the map's allocated storage is immediately returned to the operating system.

## 5.8 Updating a map using existing values

Maps are frequently used for counting.

```
frequency := make(map[string]int)

words := []string{
    "go", "java", "go", "python", "go", "java",
}

for _, word := range words {
    frequency[word]++
}

fmt.Println(frequency)
```

Output:

```
map[go:3 java:2 python:1]
```

Why does this work?

Because when a missing key is accessed, its zero value is returned.

So:

```
frequency[word]++
```

is conceptually equivalent to:

```
frequency[word] = frequency[word] + 1
```

For a missing key:

```
0 + 1 = 1
```

This is one of the most useful Go map patterns.

# 6. Map Iteration

Iteration means traversing all key-value pairs stored in a map.

Go provides the `range` keyword for this.

## 6.1 Basic iteration

```
users := map[string]int{
    "Ankush": 21,
    "Rahul":  22,
    "Aman":   20,
}

for key, value := range users {
    fmt.Println(key, value)
}
```

Possible output:

```
Ankush 21
Rahul 22
Aman 20
```

The order is not guaranteed.

Another execution might produce:

```
Rahul 22
Aman 20
Ankush 21
```

**Important: Go maps do not guarantee iteration order.**

Never write code that depends on map iteration order.

## 6.2 Iterating over keys and values

```
for key, value := range users {
    fmt.Printf("Key: %s, Value: %d\n", key, value)
}
```

## 6.3 Iterating only over keys

```
for key := range users {
    fmt.Println(key)
}
```

You don't need to write:

```
for key, _ := range users
```

The blank identifier is unnecessary when you only need keys.

## 6.4 Iterating only over values

```
for _, value := range users {
    fmt.Println(value)
}
```

The `_` discards the key.

## 6.5 Modifying values during iteration

Consider:

```
prices := map[string]int{
    "Apple":  100,
    "Mango":  80,
    "Orange": 60,
}

for key, value := range prices {
    prices[key] = value + 10
}

fmt.Println(prices)
```

This is valid.

You can update existing map entries during iteration.

## 6.6 Deleting elements during iteration

This is also permitted.

```
users := map[string]int{
    "Ankush": 21,
    "Rahul":  17,
    "Aman":   20,
    "Priya":  16,
}

for name, age := range users {
    if age < 18 {
        delete(users, name)
    }
}

fmt.Println(users)
```

This deletes users under 18.

Deleting entries during iteration is supported.

## 6.7 Inserting elements during iteration

This is where you need to be careful.

```
users := map[string]int{
    "Ankush": 21,
    "Rahul":  22,
}

for name, age := range users {
    if name == "Ankush" {
        users["Aman"] = 20
    }

    fmt.Println(name, age)
}
```

This is permitted, but whether a newly inserted entry is visited during the current iteration is unspecified.

It may be visited or skipped.

Therefore, don't depend on new entries being processed during the same iteration.

If you need deterministic processing, collect the changes separately and apply them after the iteration.

## 6.8 Why is map iteration order random?

Go deliberately does not promise a stable iteration order.

This prevents developers from accidentally relying on an internal storage layout that can change.

It also helps expose code that incorrectly assumes insertion order or sorted order.

Remember:

- Map insertion order is not preserved.
- Map iteration order is unspecified.
- Sorting map keys requires a separate operation.

## 6.9 How to iterate in sorted order

Suppose you want users alphabetically.

```
package main

import (
    "fmt"
    "sort"
)

func main() {
    users := map[string]int{
        "Rahul":  22,
        "Ankush": 21,
        "Aman":   20,
    }

    keys := make([]string, 0, len(users))

    for key := range users {
        keys = append(keys, key)
    }

    sort.Strings(keys)

    for _, key := range keys {
        fmt.Println(key, users[key])
    }
}
```

Output:

```
Aman 20
Ankush 21
Rahul 22
```

What happened?

1. We created a slice of keys.
2. We copied the map keys into the slice.
3. We sorted the slice.
4. We accessed the map using the sorted keys.

This is the standard approach when deterministic ordering is required.

For integer keys, use:

```
sort.Ints(keys)
```

For custom ordering, use `slices.SortFunc` or `sort.Slice`.

# 7. Map Memory Management

Now let's understand the relationship between maps, memory and the garbage collector.

## 7.1 Is a map a pointer?

A map value behaves like a reference to runtime-managed map storage.

Consider:

```
a := map[string]int{
    "Ankush": 21,
}

b := a

b["Ankush"] = 25

fmt.Println(a["Ankush"]) // 25
```

Why did `a` change?

Because assigning a map to another variable does not clone all its entries.

Both map values refer to the same underlying map data.

This is different from array assignment.

**Map assignment**

**a**

Same map

**b**

Same map

**Shared map storage**

Ankush → 25

Strictly speaking, you should think of a map as a runtime-managed reference-like value, not as an ordinary pointer that you can dereference or manipulate.

## 7.2 Passing maps to functions

```
func updateUser(users map[string]int) {
    users["Ankush"] = 25
}

func main() {
    users := map[string]int{
        "Ankush": 21,
    }

    updateUser(users)

    fmt.Println(users["Ankush"]) // 25
}
```

The map value is copied into the function, but both copies refer to the same underlying map.

## 7.3 What if we assign nil inside a function?

```
func reset(users map[string]int) {
    users = nil
}

func main() {
    users := map[string]int{
        "Ankush": 21,
    }

    reset(users)

    fmt.Println(users["Ankush"]) // 21
}
```

Why?

The function only changed its local copy of the map value.

The caller's map variable remains unchanged.

To change the caller's map variable itself, return the new map or pass a pointer to the map.

Usually, returning a replacement is cleaner:

```
func reset(users map[string]int) map[string]int {
    return make(map[string]int)
}
```

## 7.4 Can you take the address of a map element?

No.

This is invalid:

```
users := map[string]int{
    "Ankush": 21,
}

// ptr := &users["Ankush"] // Compilation error
```

Why?

Map elements are not addressable.

The runtime can reorganize map storage as entries are inserted or as the map grows.

Therefore, you cannot depend on a particular element having a stable address.

### How do you modify a map value?

Read, modify and write it back:

```
users["Ankush"] = users["Ankush"] + 1
```

Or store pointers as values:

```
type User struct {
    Age int
}

users := map[string]*User{
    "Ankush": {Age: 21},
}

users["Ankush"].Age++

fmt.Println(users["Ankush"].Age) // 22
```

This works because the map stores pointers, and the pointed-to struct can be modified.

# 8. Map Concurrency and Thread Safety

Critical for backend development

You will eventually build concurrent systems using goroutines.

This makes map concurrency extremely important.

## 8.1 Are Go maps thread-safe?

No.

Go's built-in maps are not safe for concurrent read/write access without synchronization.

Consider:

```
var users = make(map[string]int)

func main() {
    go func() {
        users["Ankush"] = 21
    }()

    go func() {
        users["Rahul"] = 22
    }()

    time.Sleep(time.Second)
}
```

This is unsafe.

Both goroutines can modify the map concurrently.

You may encounter:

```
fatal error: concurrent map writes
```

Or a data race.

The runtime's concurrent-map-write detection is a diagnostic mechanism, not a substitute for proper synchronization.

## 8.2 Why are concurrent writes dangerous?

Consider two goroutines attempting to insert entries.

Both may be modifying:

- Map metadata.
- Table storage.
- Entry slots.
- Growth-related structures.

Without synchronization, operations can interfere with each other.

The result can be inconsistent data or runtime failures.

## 8.3 Solution 1: Use `sync.Mutex`

A mutex ensures that only one goroutine at a time accesses the protected map.

```
package main

import (
    "fmt"
    "sync"
)

type SafeMap struct {
    mu   sync.Mutex
    data map[string]int
}

func NewSafeMap() *SafeMap {
    return &SafeMap{
        data: make(map[string]int),
    }
}

func (s *SafeMap) Set(key string, value int) {
    s.mu.Lock()
    defer s.mu.Unlock()

    s.data[key] = value
}

func (s *SafeMap) Get(key string) (int, bool) {
    s.mu.Lock()
    defer s.mu.Unlock()

    value, ok := s.data[key]
    return value, ok
}

func main() {
    users := NewSafeMap()

    users.Set("Ankush", 21)

    value, ok := users.Get("Ankush")

    fmt.Println(value, ok)
}
```

Here:

- `Lock()` acquires the mutex.
- `Unlock()` releases it.
- `defer` ensures unlocking when the function returns.

Notice that both reads and writes use the same mutex.

## 8.4 Solution 2: Use `sync.RWMutex`

If you have many reads and comparatively fewer writes, `RWMutex` can be useful.

It supports:

- Multiple simultaneous readers.
- Exclusive writers.

Example:

```
type SafeMap struct {
    mu   sync.RWMutex
    data map[string]int
}

func NewSafeMap() *SafeMap {
    return &SafeMap{
        data: make(map[string]int),
    }
}

func (s *SafeMap) Get(key string) (int, bool) {
    s.mu.RLock()
    defer s.mu.RUnlock()

    value, ok := s.data[key]
    return value, ok
}

func (s *SafeMap) Set(key string, value int) {
    s.mu.Lock()
    defer s.mu.Unlock()

    s.data[key] = value
}
```

Why `RLock()`?

Multiple goroutines can hold read locks simultaneously.

But a writer needs the exclusive lock.

This can improve concurrency in read-heavy workloads, although it isn't automatically faster than `Mutex`.

Benchmark the actual workload.

## 8.5 Solution 3: `sync.Map`

Go provides a specialized concurrent map:

```
var users sync.Map

func main() {
    users.Store("Ankush", 21)

    value, ok := users.Load("Ankush")

    if ok {
        fmt.Println(value)
    }

    users.Delete("Ankush")
}
```

Important methods:

| Method          | Purpose                       |
| --------------- | ----------------------------- |
| `Store`         | Insert or update              |
| `Load`          | Retrieve                      |
| `LoadOrStore`   | Retrieve or insert atomically |
| `LoadAndDelete` | Retrieve and delete           |
| `Delete`        | Remove                        |
| `Range`         | Iterate                       |

Example:

```
value, loaded := users.LoadOrStore("Ankush", 21)
```

If the key already exists, it returns the existing value.

Otherwise, it stores the supplied value.

### When should you use `sync.Map`**?**

It is particularly useful for specialized workloads such as:

- Entries written once and read many times.
- Concurrent operations on mostly disjoint key sets.

For ordinary application state, a regular map protected by a mutex is often easier to reason about.

Do not automatically choose `sync.Map` just because your application uses goroutines.

## 8.6 Compare the approaches

| Feature              | Map                          | Map + Mutex          | Map + RWMutex           | sync.Map                         |
| -------------------- | ---------------------------- | -------------------- | ----------------------- | -------------------------------- |
| Concurrent reads     | Safe if no concurrent writes | Yes                  | Yes                     | Yes                              |
| Concurrent writes    | No                           | Yes                  | Yes                     | Yes                              |
| Read-heavy workloads | Depends                      | Good                 | Potentially good        | Specialized                      |
| Type safety          | Yes                          | Yes                  | Yes                     | Values are `any`                 |
| Complexity           | Low                          | Low                  | Medium                  | Different API                    |
| Typical choice       | Single-goroutine access      | General shared state | Read-heavy shared state | Specialized concurrent workloads |

### Run the race detector

Whenever you work with concurrent Go code:

```
go run -race .
```

It helps detect data races.

For testing:

```
go test -race ./...
```

These tools are especially useful when developing your job queue and other concurrent backend components.

# 9. Advanced Map Patterns for Backend Development

Now let's move from individual operations to practical engineering patterns.

## 9.1 Frequency counter

One of the most common map use cases.

```
func Frequency(words []string) map[string]int {
    freq := make(map[string]int)

    for _, word := range words {
        freq[word]++
    }

    return freq
}
```

Use cases:

- Log analysis.
- Word frequency.
- Request statistics.
- Event aggregation.
- Analytics.

Complexity:

\\[ O(n) \\]

Expected time, assuming normal hash distribution.

## 9.2 Grouping data

Suppose you have users and want to group them by department.

```
type User struct {
    Name       string
    Department string
}

func GroupUsers(users []User) map[string][]User {
    result := make(map[string][]User)

    for _, user := range users {
        result[user.Department] = append(
            result[user.Department],
            user,
        )
    }

    return result
}
```

Example:

```
users := []User{
    {"Ankush", "Engineering"},
    {"Rahul", "Marketing"},
    {"Aman", "Engineering"},
}

groups := GroupUsers(users)
```

Conceptually:

```
Engineering → [Ankush, Aman]
Marketing   → [Rahul]
```

This is a very useful combination:

```
map[string][]User
```

A map whose values are slices.

## 9.3 Nested maps

Consider:

```
map[string]map[string]int
```

This means:

- Outer key: department.
- Inner key: employee.
- Value: salary.

Example:

```
salaries := map[string]map[string]int{
    "Engineering": {
        "Ankush": 50000,
        "Rahul":  60000,
    },
    "Marketing": {
        "Aman": 45000,
    },
}
```

Access:

```
fmt.Println(salaries["Engineering"]["Ankush"])
```

But be careful when inserting into a nested map.

This is invalid if the inner map hasn't been initialized:

```
salaries["HR"]["Priya"] = 40000
```

You must initialize it:

```
if salaries["HR"] == nil {
    salaries["HR"] = make(map[string]int)
}

salaries["HR"]["Priya"] = 40000
```

## 9.4 Set implementation using maps

Go doesn't have a built-in set type.

But you can implement one using:

```
map[T]struct{}
```

Why `struct{}`?

Because an empty struct has zero size and doesn't carry any useful value.

Example:

```
users := make(map[string]struct{})

users["Ankush"] = struct{}{}
users["Rahul"] = struct{}{}
users["Aman"] = struct{}{}
```

Checking membership:

```
_, exists := users["Ankush"]

fmt.Println(exists) // true
```

Removing:

```
delete(users, "Rahul")
```

### Generic Set implementation

```
type Set[T comparable] struct {
    data map[T]struct{}
}

func NewSet[T comparable]() *Set[T] {
    return &Set[T]{
        data: make(map[T]struct{}),
    }
}

func (s *Set[T]) Add(value T) {
    s.data[value] = struct{}{}
}

func (s *Set[T]) Remove(value T) {
    delete(s.data, value)
}

func (s *Set[T]) Contains(value T) bool {
    _, ok := s.data[value]
    return ok
}

func (s *Set[T]) Len() int {
    return len(s.data)
}
```

Usage:

```
func main() {
    users := NewSet[string]()

    users.Add("Ankush")
    users.Add("Rahul")

    fmt.Println(users.Contains("Ankush")) // true
    fmt.Println(users.Len())              // 2
}
```

The `comparable` constraint ensures that the type can be used as a map key.

This is a good exercise for understanding generics and maps together.

## 9.5 Cache implementation

Imagine you want to cache user information.

```
type User struct {
    ID   int64
    Name string
}

type UserCache struct {
    data map[int64]User
}

func NewUserCache() *UserCache {
    return &UserCache{
        data: make(map[int64]User),
    }
}

func (c *UserCache) Set(user User) {
    c.data[user.ID] = user
}

func (c *UserCache) Get(id int64) (User, bool) {
    user, ok := c.data[id]
    return user, ok
}

func (c *UserCache) Delete(id int64) {
    delete(c.data, id)
}
```

This is a basic in-memory cache.

But production caching also requires:

- Expiration/TTL.
- Memory limits.
- Eviction policies.
- Concurrency control.
- Cache invalidation.
- Possibly distributed storage such as Redis.

A Go map is a storage primitive, not a complete caching system.

# 10. Map Performance and Time Complexity

Now let's understand the computational cost of map operations.

| Operation | Average/expected complexity | Worst-case considerations                 |
| --------- | --------------------------- | ----------------------------------------- |
| Insert    | \\(O(1)\\)                  | Growth or extensive probing               |
| Lookup    | \\(O(1)\\)                  | Many collisions/probes                    |
| Update    | \\(O(1)\\)                  | Many collisions/probes                    |
| Delete    | \\(O(1)\\)                  | Many probes                               |
| Length    | \\(O(1)\\)                  | Runtime-maintained count                  |
| Iterate   | \\(O(n)\\)                  | Depends on storage and iteration overhead |
| Sort keys | \\(O(n\log n)\\)            | Sorting cost                              |

These are algorithmic expectations, not guaranteed execution times.

## 10.1 Why is map lookup generally O(1)?

Consider a slice:

```
users := []string{
    "Ankush",
    "Rahul",
    "Aman",
    "Priya",
}
```

Finding a user requires searching:

```
found := false

for _, user := range users {
    if user == "Aman" {
        found = true
        break
    }
}
```

In the worst case:

\\[ O(n) \\]

Now a map:

```
users := map[string]bool{
    "Ankush": true,
    "Rahul":  true,
    "Aman":   true,
    "Priya":  true,
}

_, found := users["Aman"]
```

The hash function helps locate the relevant table/group rather than scanning every entry.

Expected lookup:

\\[ O(1) \\]

## 10.2 Does O(1) mean every lookup takes the same time?

No.

Suppose a lookup involves:

- Computing the key hash.
- Selecting a table.
- Examining group metadata.
- Comparing candidate keys.
- Following additional probes if necessary.

Different keys and different map states can result in different costs.

Also, a string key containing 10,000 bytes requires more hashing work than a small integer key.

Therefore, a more precise understanding is:

**Map lookup is expected constant-time with respect to the number of stored entries under normal hash distribution, but actual cost also depends on key size, hashing, equality and memory access.**

## 10.3 Map vs Slice — When should you choose which?

Consider this example:

You have 10,000 user IDs and frequently need to check whether a particular user exists.

A slice:

```
var userIDs []int64

func Contains(ids []int64, target int64) bool {
    for _, id := range ids {
        if id == target {
            return true
        }
    }

    return false
}
```

A map:

```
var userIDs = make(map[int64]struct{})

func Contains(id int64) bool {
    _, ok := userIDs[id]
    return ok
}
```

Comparison:

| Requirement                  | Better choice |
| ---------------------------- | ------------- |
| Frequent membership checking | Map           |
| Preserve insertion order     | Slice         |
| Store unique identifiers     | Map-based set |
| Sequential iteration         | Often slice   |
| Frequent indexed access      | Slice         |
| Key-value lookup             | Map           |
| Sort elements                | Slice         |
| Fixed-size collection        | Array         |

Neither is universally faster.

For small collections, a linear scan of a slice can outperform a map due to lower overhead and better cache locality.

Choose based on workload and benchmark when performance matters.

# 11. Advanced Memory and Design Considerations

## 11.1 Preallocating maps

Suppose you know that you will insert 10,000 entries.

You can write:

```
users := make(map[int64]string, 10000)
```

Why?

It gives the runtime an estimate of the required storage.

This can reduce unnecessary growth and reorganization.

Compare:

```
users := make(map[int64]string)

for i := int64(0); i < 10000; i++ {
    users[i] = "user"
}
```

And:

```
users := make(map[int64]string, 10000)

for i := int64(0); i < 10000; i++ {
    users[i] = "user"
}
```

The second version may be more efficient when your estimate is accurate.

But don't blindly preallocate enormous maps. That can increase memory usage unnecessarily.

## 11.2 Map values and copying

Consider:

```
type User struct {
    Name string
    Age  int
}

users := map[int]User{
    1: {
        Name: "Ankush",
        Age:  21,
    },
}
```

Now:

```
user := users[1]

user.Age = 25
```

Does this modify the map?

No.

The struct value was copied into the local variable.

You must assign it back:

```
users[1] = user
```

Or use pointers as map values:

```
users := map[int]*User{
    1: {
        Name: "Ankush",
        Age:  21,
    },
}

users[1].Age = 25
```

Choose between value and pointer storage according to ownership, mutability, copying cost and memory behavior.

## 11.3 Map of pointers vs map of values

| Consideration                | `map[int]User`                   | `map[int]*User`                       |
| ---------------------------- | -------------------------------- | ------------------------------------- |
| Stores struct values         | Yes                              | No, stores pointers                   |
| Retrieve value               | Copies struct                    | Copies pointer                        |
| Modify struct through lookup | Retrieve and write back          | Directly through pointer              |
| Pointer indirection          | Less                             | More                                  |
| Nil values                   | No, unless struct has nil fields | Yes                                   |
| Object lifetime              | Managed as part of map storage   | Pointed-to objects managed separately |
| Ownership complexity         | Usually simpler                  | Requires more care                    |

Example:

```
users := map[int]User{}
```

For small, relatively immutable values, this can be a clean choice.

```
users := map[int]*User{}
```

For larger mutable objects or shared object identity, pointers may be appropriate.

However, a pointer does not automatically make access thread-safe.

## 11.4 Memory retained after deleting entries

Consider:

```
users := make(map[int][]byte)

users[1] = make([]byte, 10_000_000)

delete(users, 1)
```

After deletion, the entry is no longer reachable through the map.

The garbage collector can eventually reclaim the associated byte storage if nothing else references it.

However:

- Garbage collection is not immediate.
- The map may retain some internal allocation capacity.
- The runtime does not promise to return all map storage to the operating system immediately.

If a large map needs to be rebuilt with less retained storage, one option is to construct a new map:

```
users = make(map[int][]byte)
```

The old map storage becomes eligible for collection once nothing references it.

This can be useful in long-running backend processes.

## 11.5 Maps are not ordered collections

If your business requirement says:

- First inserted entry should appear first.
- Entries should remain in insertion order.
- Results should be sorted.

A normal map alone does not satisfy that requirement.

You can combine a map and a slice:

```
type OrderedUsers struct {
    order []string
    users map[string]int
}

func NewOrderedUsers() *OrderedUsers {
    return &OrderedUsers{
        order: make([]string, 0),
        users: make(map[string]int),
    }
}

func (o *OrderedUsers) Set(name string, age int) {
    if _, exists := o.users[name]; !exists {
        o.order = append(o.order, name)
    }

    o.users[name] = age
}

func (o *OrderedUsers) Print() {
    for _, name := range o.order {
        fmt.Println(name, o.users[name])
    }
}
```

This provides insertion-order iteration.

You now maintain two data structures:

- Slice for ordering.
- Map for efficient lookup.

This is a common data-structure design technique.

# 12. Common Mistakes in Go Maps

These are the mistakes you should learn to recognize immediately.

| Mistake                                             | Problem                              | Correct approach                        |
| --------------------------------------------------- | ------------------------------------ | --------------------------------------- |
| Writing to a nil map                                | Runtime panic                        | Initialize with `make`                  |
| Assuming missing key means key doesn't exist        | Zero value may be legitimate         | Use comma-ok                            |
| Assuming map order is fixed                         | Iteration order unspecified          | Sort keys                               |
| Using slice as key                                  | Slice isn't comparable               | Use string, array or suitable struct    |
| Concurrent map writes                               | Unsafe data race                     | Mutex or `sync.Map`                     |
| Taking address of map entry                         | Map elements aren't addressable      | Use pointer values or copy-modify-write |
| Modifying retrieved struct                          | Struct is copied                     | Assign it back                          |
| Ignoring nested map initialization                  | Nil inner map panic                  | Initialize inner map                    |
| Expecting `clear` to release all memory immediately | Runtime controls storage reclamation | Rebuild map if appropriate              |
| Assuming `sync.Map` is always faster                | Specialized workload design          | Benchmark alternatives                  |

# 13. Practical Backend Examples

Let's implement some slightly more realistic examples.

## Example 1: URL Shortener

This is directly relevant to your URL shortener project.

You need to associate a short code with a long URL.

```
package main

import "fmt"

type URLStore struct {
    urls map[string]string
}

func NewURLStore() *URLStore {
    return &URLStore{
        urls: make(map[string]string),
    }
}

func (s *URLStore) Save(shortCode, originalURL string) {
    s.urls[shortCode] = originalURL
}

func (s *URLStore) Get(shortCode string) (string, bool) {
    url, ok := s.urls[shortCode]
    return url, ok
}

func main() {
    store := NewURLStore()

    store.Save("abc123", "https://example.com/some/long/path")

    url, ok := store.Get("abc123")

    if !ok {
        fmt.Println("URL not found")
        return
    }

    fmt.Println(url)
}
```

Internal logic:

```
Short code
    |
    v
Hash lookup
    |
    v
Map entry
    |
    v
Original URL
```

This is an in-memory demonstration. A real URL shortener should use persistent storage, uniqueness guarantees and appropriate concurrency control.

## Example 2: Job Queue Metadata

Imagine your job queue maintains job information by ID.

```
type Job struct {
    ID     string
    Status string
    Retry  int
}

type JobStore struct {
    jobs map[string]Job
}

func NewJobStore() *JobStore {
    return &JobStore{
        jobs: make(map[string]Job),
    }
}

func (s *JobStore) Add(job Job) {
    s.jobs[job.ID] = job
}

func (s *JobStore) Get(id string) (Job, bool) {
    job, ok := s.jobs[id]
    return job, ok
}

func (s *JobStore) UpdateStatus(id, status string) bool {
    job, ok := s.jobs[id]

    if !ok {
        return false
    }

    job.Status = status
    s.jobs[id] = job

    return true
}
```

Here you use:

- Map lookup.
- Comma-ok.
- Struct values.
- Insert and update.
- Map encapsulation.

In a real job queue, you would also need synchronization, persistent state, scheduling and worker coordination.

## Example 3: Rate Limiter

Suppose you want to track the number of requests from each client.

```
type RateLimiter struct {
    requests map[string]int
}

func NewRateLimiter() *RateLimiter {
    return &RateLimiter{
        requests: make(map[string]int),
    }
}

func (r *RateLimiter) Allow(clientID string, limit int) bool {
    if r.requests[clientID] >= limit {
        return false
    }

    r.requests[clientID]++

    return true
}
```

Usage:

```
limiter := NewRateLimiter()

fmt.Println(limiter.Allow("client-1", 5))
fmt.Println(limiter.Allow("client-1", 5))
```

This is only a simple counter-based illustration. A production rate limiter needs a time window or token-bucket algorithm, expiration, synchronization and potentially distributed coordination.

# 14. Practical Exercises — Map Mastery

Don't just read these. Implement them yourself in separate `.go` files.

**Map learning tracker**

0/32

**Level 1 — Fundamentals**

Create a map of student names and marks.

Insert, update and delete map entries.

Find whether a particular key exists using comma-ok.

Count the number of elements in a map.

Demonstrate nil map vs initialized empty map.

Clear all entries from a map.

Iterate through keys and values.

Print map entries in sorted key order.

**Level 2 — Problem Solving**

Count the frequency of every element in an integer slice.

Find the first non-repeating character using a map.

Find duplicate elements in an array.

Find the intersection of two arrays.

Group anagrams using a map.

Find the frequency of words in a paragraph.

Implement a set using map[T]struct{}.

Group students by department.

**Level 3 — Advanced Go**

Implement a generic Set.

Implement a nested map for hierarchical data.

Build an insertion-ordered map using a slice and map.

Implement a generic frequency counter.

Implement a map-based cache.

Build a thread-safe map using sync.Mutex.

Build a read-heavy map using sync.RWMutex.

Compare map and sync.Map with benchmarks.

**Level 4 — Backend Engineering**

Build an in-memory URL store.

Build a job metadata store.

Implement a simple rate limiter.

Implement a session store.

Implement a concurrent in-memory cache.

Implement TTL-based expiration.

Write tests for concurrent map access.

Run go test -race ./... and investigate race reports.

Reset progress

# 15. What You Must Remember

Here is the condensed technical reference.

| Concept                  | What you should remember                       |
| ------------------------ | ---------------------------------------------- |
| Map                      | Key-value data structure                       |
| Initialization           | `make(map[K]V)`                                |
| Nil map                  | Readable but cannot accept insertions          |
| Key constraint           | Must be comparable                             |
| Lookup                   | `value, ok := m[key]`                          |
| Insert/update            | `m[key] = value`                               |
| Delete                   | `delete(m, key)`                               |
| Length                   | `len(m)`                                       |
| Clear                    | `clear(m)`                                     |
| Iteration                | `for k, v := range m`                          |
| Ordering                 | Unspecified                                    |
| Assignment               | Shares underlying map                          |
| Map elements             | Not addressable                                |
| Concurrency              | Requires synchronization for concurrent writes |
| Average lookup           | Expected \\(O(1)\\)                            |
| Modern implementation    | Swiss Tables (Go 1.24+)                        |
| Concurrency alternatives | Mutex, RWMutex, sync.Map                       |

# 16. Official Resources for Deeper Understanding

I recommend reading these in this order.

**1. Go specification — Map types**

Language-level rules: comparability, map indexing, assignment and iteration.

[Map types specification](https://go.dev/ref/spec?utm_source=chatgpt.com#Map_types)

**2. Go Blog — Faster Go maps with Swiss Tables**

Official explanation of the modern map implementation, groups, control words and performance.

[Read the Swiss Tables article](https://go.dev/blog/swisstable?utm_source=chatgpt.com)

**3. Go runtime source code**

Explore the actual implementation after understanding the concepts.

[Explore internal/runtime/maps](https://github.com/golang/go/tree/master/src/internal/runtime/maps?utm_source=chatgpt.com)

**4. Go memory model**

Understand synchronization and data races when maps are shared between goroutines.

[Read the Go memory model](https://go.dev/ref/mem?utm_source=chatgpt.com)

# 17. Final Understanding Check

Before moving forward, make sure you can explain these questions without referring to your notes.

1. What is a hash table, and why do we use it?
2. How does a hash function help locate a value?
3. What is a hash collision?
4. What is the difference between chaining and open addressing?
5. Why did Go move to Swiss Tables in Go 1.24?
6. What are H1 and H2?
7. What is the purpose of control bytes?
8. Why does a Swiss Table group contain eight slots?
9. How does Go handle map growth?
10. Why must map keys be comparable?
11. Why can a struct be a map key but a slice cannot?
12. Why does a missing map key return a zero value?
13. Why is comma-ok important?
14. Why is map iteration order unspecified?
15. Can you insert and delete entries during iteration?
16. Why can't you take the address of a map element?
17. What happens when you assign one map to another?
18. Why are Go maps unsafe for concurrent writes?
19. When should you use Mutex versus RWMutex versus sync.Map?
20. When would a slice be a better choice than a map?
