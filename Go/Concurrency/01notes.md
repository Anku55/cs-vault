# Go Concurrency — Detailed Learning Notes
--created while building url shortner

## 1. What Is Concurrency?

Concurrency is the ability of a program to manage multiple tasks that make progress during overlapping periods of time.

A concurrent program can work on multiple tasks without necessarily executing them at exactly the same instant.

### Real-world example

Imagine a web server handling three requests:

- Request A: Fetch user details from a database.
- Request B: Process a payment.
- Request C: Send an email.

Instead of waiting for Request A to finish before starting Request B, the server can manage all three requests concurrently.

This improves resource utilization and responsiveness.

### Concurrency vs. Parallelism

| Concurrency | Parallelism |
|---|---|
| Multiple tasks make progress during overlapping periods. | Multiple tasks execute at the same instant. |
| Focuses on managing multiple tasks. | Focuses on executing multiple tasks simultaneously. |
| Can happen on a single CPU core. | Requires multiple execution resources, such as CPU cores. |
| Tasks may take turns executing. | Tasks execute at the same time. |

**Example:**

- One CPU core switching between Task A and Task B: concurrency.
- Two CPU cores executing Task A and Task B simultaneously: parallelism.

**Important:** Concurrency does not automatically mean parallel execution.

---

## 2. What Is a Goroutine?

A goroutine is a lightweight unit of execution managed by the Go runtime.

It allows a function to execute independently of the function that started it.

In Go, goroutines are started using the `go` keyword.

### Without a goroutine

```go
package main

import "fmt"

func task() {
    fmt.Println("Task is running")
}

func main() {
    task()
    fmt.Println("Main function finished")
}
```

Output:

```text
Task is running
Main function finished
```

The `main()` function waits for `task()` to finish because the function call is synchronous.

### With a goroutine

```go
package main

import "fmt"

func task() {
    fmt.Println("Task is running")
}

func main() {
    go task()

    fmt.Println("Main function finished")
}
```

Possible output:

```text
Main function finished
```

The task might not print anything because the main goroutine can finish before the new goroutine gets an opportunity to execute.

### Important properties

1. Goroutines are lightweight compared with traditional OS threads.
2. Go runtime schedules goroutines onto OS threads.
3. Multiple goroutines can execute concurrently.
4. They may execute in parallel when multiple processors are available.
5. Goroutines can share memory.
6. Starting a goroutine does not mean the caller waits for it.

### Anonymous goroutine

```go
go func() {
    fmt.Println("Anonymous goroutine")
}()
```

The final `()` executes the anonymous function.

### Passing arguments to goroutines

```go
func printNumber(n int) {
    fmt.Println(n)
}

func main() {
    go printNumber(10)
}
```

Arguments are evaluated in the calling goroutine before the new goroutine begins execution.

---

## 3. How Goroutines Execute Independently

Each goroutine has its own execution flow.

For example:

```go
package main

import (
    "fmt"
    "time"
)

func taskA() {
    for i := 1; i <= 3; i++ {
        fmt.Println("Task A:", i)
        time.Sleep(time.Second)
    }
}

func taskB() {
    for i := 1; i <= 3; i++ {
        fmt.Println("Task B:", i)
        time.Sleep(time.Second)
    }
}

func main() {
    go taskA()
    go taskB()

    time.Sleep(4 * time.Second)
}
```

Both functions can make progress independently.

Their output may be interleaved:

```text
Task A: 1
Task B: 1
Task A: 2
Task B: 2
Task A: 3
Task B: 3
```

The exact order is not guaranteed.

**Note:** `time.Sleep` is used here only to demonstrate scheduling. It is not a reliable synchronization mechanism.

---

## 4. Go Scheduler and GMP Model

Go uses a runtime scheduler to manage goroutines.

The scheduler is commonly explained using the GMP model.

| Component | Meaning | Responsibility |
|---|---|---|
| G | Goroutine | Represents the unit of execution. |
| M | Machine | Represents an OS thread. |
| P | Processor | Provides the resources required to execute Go code. |

### How they work together

- G represents a goroutine.
- M represents an operating system thread.
- P provides the scheduling context needed to execute Go code.
- A goroutine is scheduled onto an OS thread that has access to a P.

Conceptually:

```text
             Go Runtime Scheduler

        Global / Local Runnable Queues
                    |
          ---------------------
          |         |         |
          G1        G2        G3
          |         |         |
          ---------------------
                    |
                    P
                    |
                    M
                    |
                OS Thread
                    |
                 CPU Core
```

This is a simplified conceptual representation, not the complete internal scheduler implementation.

### Important points

1. Many goroutines can be managed by the Go runtime.
2. Goroutines are multiplexed over OS threads.
3. A goroutine waiting for I/O or synchronization may stop running temporarily.
4. Other runnable goroutines can use available execution resources.
5. The number of Ps is controlled by `GOMAXPROCS`.

---

## 5. Goroutine Lifecycle

A goroutine moves through different conceptual execution states.

These are useful learning categories, not a public five-state Go API.

### 1. Created

A goroutine is created when a function is started using `go`.

```go
go task()
```

### 2. Runnable

The goroutine is ready to execute but is waiting for CPU execution time.

### 3. Running

The goroutine is actively executing on an OS thread.

### 4. Waiting / Blocked

The goroutine cannot continue until some event occurs.

Common reasons:

- Waiting to receive from a channel.
- Waiting to send to a channel.
- Waiting for a mutex.
- Waiting for network or other I/O.
- Waiting for a timer.
- Waiting on a WaitGroup.

When the blocking condition is resolved, the goroutine can become runnable again.

### 5. Terminated

The goroutine finishes executing when its function returns.

```go
func task() {
    fmt.Println("Task started")
    fmt.Println("Task completed")
}

func main() {
    go task()
}
```

The goroutine terminates after `task()` returns.

### Lifecycle overview

```text
Created
   |
   v
Runnable
   |
   v
Running
   |
   +------> Waiting / Blocked
   |               |
   |               v
   |            Runnable
   |
   v
Terminated
```

A running goroutine can also become runnable again when it yields execution or is preempted by the scheduler.

---

## 6. The Main Goroutine and Program Termination

Every Go program starts with the main goroutine, which executes `main()`.

When `main()` returns, the program terminates.

It does not wait automatically for other goroutines.

### Problem

```go
package main

import (
    "fmt"
    "time"
)

func worker() {
    time.Sleep(time.Second)
    fmt.Println("Worker completed")
}

func main() {
    go worker()

    fmt.Println("Main completed")
}
```

The program may terminate before the worker prints its message.

### Solution

Use proper synchronization, such as `sync.WaitGroup`.

---

## 7. sync.WaitGroup

A WaitGroup allows one goroutine to wait until a collection of goroutines finishes executing.

It is available in the `sync` package.

### Three important methods

| Method | Meaning |
|---|---|
| `Add(n)` | Increases the WaitGroup counter by n. |
| `Done()` | Decreases the counter by 1. |
| `Wait()` | Blocks until the counter becomes zero. |

### Example

```go
package main

import (
    "fmt"
    "sync"
)

func worker(id int, wg *sync.WaitGroup) {
    defer wg.Done()

    fmt.Println("Worker", id, "started")
    fmt.Println("Worker", id, "completed")
}

func main() {
    var wg sync.WaitGroup

    for i := 1; i <= 3; i++ {
        wg.Add(1)
        go worker(i, &wg)
    }

    wg.Wait()

    fmt.Println("All workers completed")
}
```

### Execution explanation

1. A WaitGroup is created.
2. `Add(1)` increments the counter before each goroutine starts.
3. Each worker executes independently.
4. `defer wg.Done()` decreases the counter when the worker returns.
5. `wg.Wait()` blocks until the counter reaches zero.
6. The main goroutine continues after all workers finish.

### Important rules

- Call `Add()` before starting the goroutine.
- Use `defer wg.Done()` inside the worker.
- Pass a pointer to the WaitGroup.
- Do not copy a WaitGroup after it has been used.
- Do not call `Wait()` before the required positive `Add()` operations have been established.

### What WaitGroup does NOT do

A WaitGroup:

- Does not protect shared variables.
- Does not prevent race conditions.
- Does not return values from goroutines.
- Does not limit the number of concurrent goroutines.

It only coordinates completion.

---

## 8. Shared Memory in Goroutines

Goroutines can access the same memory.

Consider:

```go
package main

import (
    "fmt"
    "sync"
)

func main() {
    counter := 0

    var wg sync.WaitGroup

    for i := 0; i < 1000; i++ {
        wg.Add(1)

        go func() {
            defer wg.Done()
            counter++
        }()
    }

    wg.Wait()

    fmt.Println(counter)
}
```

We might expect:

```text
1000
```

But the result is not guaranteed.

Why?

Because multiple goroutines access and modify the same variable without synchronization.

This introduces a data race.

---

## 9. Race Conditions and Data Races

A race condition is a correctness problem in which the program's result depends on the timing or ordering of concurrent operations.

A data race is a specific kind of race involving unsynchronized access to the same memory location, where at least one access is a write.

### Why does `counter++` cause a problem?

The operation:

```go
counter++
```

is not one indivisible operation.

Conceptually, it involves:

1. Reading the current value.
2. Adding one.
3. Writing the new value.

Suppose the counter is initially 5.

```text
Goroutine A reads 5
Goroutine B reads 5

Goroutine A calculates 6
Goroutine B calculates 6

Goroutine A writes 6
Goroutine B writes 6
```

Expected value: 7

Actual value: 6

One update is lost.

This is called a lost update.

### Race condition vs. data race

| Race condition | Data race |
|---|---|
| Broad concurrency correctness problem. | Specific unsynchronized memory-access problem. |
| May involve multiple operations or resources. | Involves conflicting concurrent accesses to the same memory. |
| Can exist without a data race. | Is a particular form of concurrency bug. |

### Detecting data races

Go provides a race detector.

Run:

```bash
go run -race main.go
```

For tests:

```bash
go test -race ./...
```

The race detector reports data races that occur during the execution being tested.

It cannot guarantee that your program has no race conditions, because it only detects races exercised during that run.

### Common ways to prevent data races

1. Mutex.
2. RWMutex.
3. Atomic operations.
4. Channels.
5. Immutable data structures.
6. Copy-on-write patterns.

---

## 10. Critical Section

A critical section is a section of code that accesses shared mutable data and must be protected from unsafe concurrent access.

Example:

```go
counter++
```

If multiple goroutines execute this operation concurrently, it must be synchronized.

A critical section should generally be kept small.

Avoid holding locks while performing unnecessary network requests, database queries, or lengthy computations.

---

## 11. Mutex — Mutual Exclusion Lock

A Mutex ensures that only one goroutine at a time can enter a protected critical section.

It is provided by:

```go
import "sync"
```

### Important methods

| Method | Meaning |
|---|---|
| `Lock()` | Acquires the lock. Blocks if another goroutine holds it. |
| `Unlock()` | Releases the lock. |

### Example: Fixing the counter race

```go
package main

import (
    "fmt"
    "sync"
)

func main() {
    counter := 0

    var mu sync.Mutex
    var wg sync.WaitGroup

    for i := 0; i < 1000; i++ {
        wg.Add(1)

        go func() {
            defer wg.Done()

            mu.Lock()
            counter++
            mu.Unlock()
        }()
    }

    wg.Wait()

    fmt.Println(counter)
}
```

Expected output:

```text
1000
```

### How it works

Suppose Goroutine A acquires the lock.

```text
Goroutine A: Lock() -> enters critical section
Goroutine B: Lock() -> waits
Goroutine C: Lock() -> waits
```

After Goroutine A calls `Unlock()`, another waiting goroutine can acquire the lock.

Only one goroutine can execute the protected section at a time.

### Recommended pattern

```go
mu.Lock()
defer mu.Unlock()

// Critical section
```

`defer` ensures that the lock is released when the surrounding function returns.

For loops or long-running functions, consider a smaller helper function or an explicit scope so that the lock is released as soon as possible.

### Important Mutex rules

1. Always unlock after acquiring the lock.
2. Protect every conflicting access to the shared resource.
3. Keep the critical section small.
4. Do not copy a Mutex after it has been used.
5. Do not unlock a Mutex that is not locked.
6. A Mutex is not reentrant: a goroutine cannot safely lock the same Mutex twice without unlocking it first.

### When to use Mutex

Use Mutex when:

- Multiple goroutines modify shared state.
- You need to protect a collection or map.
- You need to perform a check-and-update operation atomically.
- Reads and writes both require exclusive access.

---

## 12. RWMutex — Read-Write Mutex

`sync.RWMutex` is a read-write lock.

It supports two types of access:

- Read access.
- Write access.

Unlike a normal Mutex, it permits multiple readers to access the protected data simultaneously.

However, a writer needs exclusive access.

### Four important methods

| Method | Meaning |
|---|---|
| `RLock()` | Acquires a read lock. |
| `RUnlock()` | Releases a read lock. |
| `Lock()` | Acquires an exclusive write lock. |
| `Unlock()` | Releases the write lock. |

### RWMutex access rules

| Current operation | New reader | New writer |
|---|---|---|
| Reader holds lock | Allowed, if no writer is pending | Must wait |
| Writer holds lock | Must wait | Must wait |
| No lock held | Allowed | Allowed |

A pending writer prevents new readers from continuously entering, helping avoid writer starvation.

### Example

```go
package main

import (
    "fmt"
    "sync"
)

type Store struct {
    mu   sync.RWMutex
    data map[string]string
}

func (s *Store) Read(key string) string {
    s.mu.RLock()
    defer s.mu.RUnlock()

    return s.data[key]
}

func (s *Store) Write(key, value string) {
    s.mu.Lock()
    defer s.mu.Unlock()

    s.data[key] = value
}

func main() {
    store := Store{
        data: make(map[string]string),
    }

    store.Write("name", "Ankush")

    fmt.Println(store.Read("name"))
}
```

### Multiple readers

```text
Reader A -> RLock()
Reader B -> RLock()
Reader C -> RLock()

All three can read concurrently.
```

### Writer arrives

```text
Reader A -> RLock()
Reader B -> RLock()

Writer -> Lock() -> waits

Reader A -> RUnlock()
Reader B -> RUnlock()

Writer -> acquires Lock()
Writer -> updates data
Writer -> Unlock()
```

### When to use RWMutex

Use it when:

- Your application has many more reads than writes.
- Reads can safely happen concurrently.
- Writes are relatively infrequent.
- You have measured that read-lock concurrency improves performance.

Examples:

- In-memory cache.
- Configuration store.
- Read-heavy metadata service.
- Shared application state.

**Important:** RWMutex is not automatically faster than Mutex. Benchmark before choosing it.

### Common RWMutex mistakes

**Mistake 1: Using RLock for writes**

```go
s.mu.RLock()
s.data["name"] = "New Name" // Incorrect
s.mu.RUnlock()
```

Use `Lock()` for modifications.

**Mistake 2: Forgetting to unlock**

```go
s.mu.RLock()
value := s.data["name"]
// Missing RUnlock()
```

Use `defer s.mu.RUnlock()`.

**Mistake 3: Attempting to upgrade a read lock**

Do not hold `RLock()` and then attempt `Lock()` on the same RWMutex.

Instead:

1. Release the read lock.
2. Acquire the write lock.
3. Recheck the condition.
4. Perform the update.

The condition must be rechecked because another goroutine could have changed the data between the two locks.

---

## 13. How to Perform Read and Write Simultaneously

This is an important distinction.

**RWMutex does not allow a reader and writer to access the same protected data simultaneously.**

It allows:

- Multiple readers at the same time.
- One writer at a time.
- Writers to exclude readers.
- Readers to exclude writers.

### Case 1: Read and write the same shared data

Suppose one goroutine reads a map while another modifies that same map.

Without synchronization, this is unsafe.

RWMutex solves the problem by preventing overlapping read and write access to the protected data.

```text
Reader A: Reading
Reader B: Reading
Writer:   Waiting

Readers finish
       |
       v
Writer: Updating
Readers: Waiting
```

### Case 2: Read old data while preparing new data

Sometimes you want readers to continue using the existing data while a writer prepares an updated version.

This can be achieved with immutable snapshots and atomic publication.

The idea:

1. Readers load the currently published snapshot.
2. A writer creates a new snapshot separately.
3. The writer publishes the new snapshot atomically.
4. Existing readers can finish using the old snapshot.
5. New readers receive the new snapshot.

### Example using atomic.Value

```go
package main

import (
    "fmt"
    "sync/atomic"
)

type Config struct {
    Price int
}

var config atomic.Value

func readConfig() {
    current := config.Load().(Config)
    fmt.Println("Current price:", current.Price)
}

func updateConfig(price int) {
    newConfig := Config{
        Price: price,
    }

    config.Store(newConfig)
}

func main() {
    config.Store(Config{Price: 100})

    readConfig()

    updateConfig(200)

    readConfig()
}
```

Output:

```text
Current price: 100
Current price: 200
```

The writer publishes a new configuration without modifying the previously published value.

**Important:** Never mutate an object after publishing it if readers may still be accessing it. Atomic publication does not automatically make mutable maps, slices, or pointers inside the stored value safe.

### Other approaches

| Technique | Purpose |
|---|---|
| RWMutex | Multiple readers, exclusive writer. |
| Mutex | Exclusive access for readers and writers. |
| Atomic snapshot | Readers use an old immutable snapshot while a new one is published. |
| Copy-on-write | Writer creates a new copy rather than modifying the existing object. |
| Sharded locks | Different partitions can be accessed independently. |
| MVCC | Database readers can use consistent versions while writes create newer versions. |

### Key takeaway

If you want true read/write overlap, redesign how data is stored and published. Simply replacing Mutex with RWMutex will not allow a reader and writer to access the same protected mutable data simultaneously.

---

## 14. Mutex vs. RWMutex vs. WaitGroup

| Feature | WaitGroup | Mutex | RWMutex |
|---|---|---|---|
| Main purpose | Wait for goroutines to finish | Protect shared data | Protect shared data with read/write distinction |
| Multiple readers | Not applicable | No concurrent access to protected section | Yes |
| Multiple writers | Not applicable | No | No |
| Reader and writer simultaneously | Not applicable | No | No |
| Prevents data races | No, not by itself | Yes, if used correctly | Yes, if used correctly |
| Common use | Task completion | Shared mutable state | Read-heavy shared state |

These tools solve different problems. They are not interchangeable.

---

## 15. Important Concepts to Remember

1. Concurrency means multiple tasks make progress during overlapping periods.
2. Parallelism means multiple tasks execute at the same instant.
3. A goroutine is a lightweight execution unit managed by the Go runtime.
4. The `go` keyword starts a goroutine.
5. The main goroutine does not automatically wait for other goroutines.
6. Go uses the GMP scheduler model.
7. Goroutines can be runnable, running, waiting, or terminated.
8. WaitGroup coordinates goroutine completion.
9. Shared mutable data requires synchronization.
10. A data race occurs when conflicting memory accesses are not synchronized.
11. `counter++` is not an atomic operation.
12. Mutex provides exclusive access.
13. RWMutex allows concurrent readers but exclusive writers.
14. RWMutex does not permit simultaneous reading and writing of the same protected data.
15. Atomic snapshots and copy-on-write can support overlapping reads and updates.
16. The race detector helps identify data races during executed code paths.

---

## 16. Commands for Practicing Concurrency

Run your Go application:

```bash
go run main.go
```

Run the race detector:

```bash
go run -race main.go
```

Run all project tests:

```bash
go test ./...
```

Run all tests with the race detector:

```bash
go test -race ./...
```

Run tests repeatedly:

```bash
go test -count=10 ./...
```

Format code:

```bash
gofmt -w .
```

---

## 17. Practice Problems

Try implementing these in increasing difficulty.

### Beginner

1. Create a goroutine that prints numbers from 1 to 10.
2. Create three goroutines that print different messages.
3. Use WaitGroup to wait for five goroutines.
4. Create ten goroutines that calculate the square of a number.
5. Print the start and completion messages of multiple goroutines.

### Intermediate

6. Create a shared counter and increment it using 1,000 goroutines.
7. Fix the counter using Mutex.
8. Create a thread-safe in-memory map using Mutex.
9. Implement a read-heavy store using RWMutex.
10. Run your programs using the race detector and identify the races.

### Advanced

11. Implement a thread-safe cache.
12. Implement a bank account with concurrent deposits and withdrawals.
13. Implement a configuration store using atomic snapshots.
14. Implement a counter using atomic operations.
15. Implement a sharded map using multiple locks.

---

## 18. Recommended Next Learning Sequence

After completing the concepts above, continue in this order:

1. **Channels** — communication between goroutines.
2. **Buffered and unbuffered channels**.
3. **Channel blocking and synchronization**.
4. **Channel closing and range**.
5. **Select statement**.
6. **Channel direction** — send-only and receive-only channels.
7. **Worker pool pattern**.
8. **Fan-in and fan-out patterns**.
9. **Context package** — cancellation, deadlines, and timeouts.
10. **Atomic operations** — `sync/atomic`.
11. **Semaphores and concurrency limits**.
12. **Deadlocks, livelocks, and starvation**.
13. **Goroutine leaks and leak prevention**.
14. **Concurrency testing and benchmarking**.

