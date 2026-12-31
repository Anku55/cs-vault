# Distributed Job Queue 

> Project direction, concepts, architecture, implementation roadmap

## 1. Project Vision

Build a **distributed, persistent, fault-tolerant job processing system
in Go**.

The project will demonstrate:

-   Go concurrency and synchronization
-   Backend API design
-   PostgreSQL schema and transaction design
-   Distributed worker coordination
-   Failure handling and recovery
-   Scheduling and prioritization
-   Observability and performance testing
-   Deployment and operational engineering

The intended reference category is background task processing systems
such as Celery and Asynq. The goal is to build a learning-oriented
system with production-inspired engineering properties, not to reproduce
every feature of those systems.

## 2. Core Concepts

### 2.1 What is a job?

A **job** is a unit of work that an application wants the system to
execute.

Examples:

-   Send an email
-   Generate an invoice
-   Resize an image
-   Process a video
-   Generate a report
-   Send a notification

A job is generally represented as data describing the requested work. A
simple initial Go model could be:

``` go
type Job struct {
    ID   int
    Name string
}
```

A more developed job model may include:

-   Unique job ID
-   Queue name
-   Job type
-   Payload
-   Status
-   Priority
-   Current attempt count
-   Maximum attempts
-   Scheduled execution time
-   Creation and update timestamps
-   Worker/lease ownership information

The job is the **work description**, not the component that executes it.

### 2.2 What is a worker?

A **worker** is a program component that retrieves jobs and executes
them.

A worker typically:

1.  Waits for an available job.
2.  Claims or receives the job.
3.  Runs the handler associated with the job type.
4.  Records success or failure.
5.  Acknowledges completion or makes the job eligible for retry.
6.  Returns to waiting for more work.

A worker is not necessarily dedicated to one job type. In the first
implementation, several workers can execute jobs using the same handler.

In a distributed design, a worker process may contain multiple worker
goroutines. Multiple worker processes can run on different machines or
containers.

### 2.3 Producer, queue, and worker

The basic flow is:

``` text
Producer -> Queue -> Worker -> Job Handler -> Result
```

-   **Producer:** creates and submits jobs.
-   **Queue:** stores jobs waiting to be processed.
-   **Worker:** executes jobs.
-   **Job handler:** contains the actual task-specific business logic.
-   **Storage:** persists job data and execution state.

A scheduler and recovery process are supporting components in a more
advanced design.

## 3. Initial Go Demonstration

The first demonstration used a small in-memory worker pool to explain
the relationship between jobs, queues, and workers.

### 3.1 Job structure

``` go
type Job struct {
    ID   int
    Name string
}
```

### 3.2 Worker function

``` go
func worker(id int, jobs <-chan Job, wg *sync.WaitGroup) {
    defer wg.Done()

    for job := range jobs {
        fmt.Printf(
            "Worker %d started job %d: %s\n",
            id, job.ID, job.Name,
        )

        time.Sleep(2 * time.Second)

        fmt.Printf(
            "Worker %d completed job %d\n",
            id, job.ID,
        )
    }
}
```

Important details:

-   `id` identifies the worker.
-   `jobs <-chan Job` means the worker can receive jobs from the channel
    but cannot send to it.
-   `for job := range jobs` receives jobs continuously.
-   If the channel is empty and still open, the worker blocks while
    waiting.
-   When the channel is closed and all buffered jobs have been drained,
    the loop ends.
-   `time.Sleep` simulates work. A real handler would perform an
    operation such as sending an email or generating a report.
-   `WaitGroup` lets the main function wait for workers to finish.

### 3.3 Complete minimal example

``` go
package main

import (
    "fmt"
    "sync"
    "time"
)

type Job struct {
    ID   int
    Name string
}

func worker(id int, jobs <-chan Job, wg *sync.WaitGroup) {
    defer wg.Done()

    for job := range jobs {
        fmt.Printf(
            "Worker %d started job %d: %s\n",
            id, job.ID, job.Name,
        )

        time.Sleep(2 * time.Second)

        fmt.Printf(
            "Worker %d completed job %d\n",
            id, job.ID,
        )
    }
}

func main() {
    // Buffered in-memory queue with capacity 5.
    jobs := make(chan Job, 5)

    var wg sync.WaitGroup

    // Start two workers.
    for i := 1; i <= 2; i++ {
        wg.Add(1)
        go worker(i, jobs, &wg)
    }

    // Submit five jobs.
    for i := 1; i <= 5; i++ {
        jobs <- Job{
            ID:   i,
            Name: fmt.Sprintf("Task-%d", i),
        }
    }

    // Signal that no more jobs will be submitted.
    close(jobs)

    // Wait for all workers to finish processing buffered jobs.
    wg.Wait()

    fmt.Println("All jobs completed!")
}
```

Run it with:

``` bash
go run main.go
```

### 3.4 What the example demonstrates

  Concept                Go implementation
  ---------------------- ---------------------
  Job                    `Job` struct
  In-memory queue        Buffered channel
  Worker                 `worker()` function
  Concurrent execution   Goroutines
  Synchronization        `sync.WaitGroup`
  Queue shutdown         `close(jobs)`

With two workers and five jobs, both workers can process jobs
concurrently. When one worker finishes, it can receive another job. The
exact scheduling and log order are nondeterministic.

This example is educational only. It is not a persistent or distributed
queue.



It has no:

-   Persistence across process restarts
-   HTTP submission API
-   Distributed worker coordination
-   Job state database
-   Retry policy
-   Delayed execution
-   Priority handling
-   Lease or heartbeat mechanism
-   Crash recovery
-   Dead Letter Queue
-   Idempotency mechanism
-   Authentication or authorization
-   Metrics or tracing
-   Production deployment model

A buffered Go channel is useful for the first concurrency exercise, but
it should not be treated as the final durable queue.

## 5. Target Project

### 5.1 Project definition

**Distributed Job Queue / Background Task Processing System**

The intended system should support:

-   Submitting jobs through an HTTP API
-   Persisting jobs in PostgreSQL
-   Running multiple worker processes
-   Executing jobs concurrently
-   Retrying failed jobs
-   Scheduling jobs for later execution
-   Prioritizing jobs
-   Recovering work after worker crashes
-   Inspecting job state and execution history
-   Monitoring queue and worker health
-   Scaling by adding worker processes

### 5.2 Target architecture

``` text
                  Client Applications
                          |
                          v
                  HTTP API / Producer
              (validation, auth, submission)
                          |
                          v
                  Job Management Layer
             (lifecycle, priority, dispatch)
                          |
                          v
                      PostgreSQL
            (jobs, attempts, leases, history)
                          |
                Atomic job claiming
                          |
             +------------+------------+
             |            |            |
             v            v            v
          Worker 1     Worker 2     Worker 3
        (goroutines)  (goroutines)  (goroutines)
             |            |            |
             +------------+------------+
                          |
                          v
                     Job Handlers
              (email, reports, image work)

Supporting components:
- Scheduler: makes due scheduled jobs eligible.
- Recovery/Reaper: detects expired leases and recovers abandoned jobs.
- Observability: metrics, logs, traces, and health information.
```

### 5.3 Architectural direction

Start with **PostgreSQL as the source of truth**.

Use PostgreSQL transactions and row-level locking for the first
persistent distributed queue implementation. In particular, study:

``` sql
SELECT ...
FOR UPDATE SKIP LOCKED;
```

This can support concurrent workers claiming different available jobs
without waiting on rows already locked by another transaction.

Redis or another broker can be evaluated later if measured requirements
justify it.

## 6. Functional Requirements

The system should eventually support the following capabilities.

### Core queue

-   Submit jobs.
-   Validate job type and payload.
-   Store jobs durably.
-   Retrieve eligible jobs.
-   Claim jobs atomically.
-   Execute jobs through registered handlers.
-   Record success and failure.
-   Expose job status.

### Worker execution

-   Run multiple workers concurrently.
-   Run multiple worker processes.
-   Configure concurrency.
-   Stop gracefully.
-   Handle execution timeouts.
-   Report worker health.
-   Avoid two workers simultaneously owning the same active lease.

### Reliability

-   Retry retryable failures.
-   Apply exponential backoff with jitter.
-   Stop after configured maximum attempts.
-   Move exhausted jobs to a Dead Letter Queue.
-   Recover jobs whose worker lease expires.
-   Support idempotent handlers.
-   Preserve job and attempt history.

### Scheduling and control

-   Schedule jobs for future execution.
-   Support priorities.
-   Support multiple named queues.
-   Apply queue-specific concurrency limits.
-   Support cancellation where safe.
-   Support controlled retry/requeue operations.

### Operations

-   Provide structured logs.
-   Expose metrics.
-   Provide health endpoints.
-   Support configuration and secrets.
-   Support containerized deployment.
-   Include automated tests and load tests.

## 7. Job Lifecycle

The initial state model:

``` text
                 +---------+
                 | PENDING |
                 +---------+
                      |
                      v
                 +---------+
                 | RUNNING |
                 +---------+
                   /     \
             success     failure
                /           \
               v             v
         +-----------+   Retry eligible?
         | COMPLETED |       /    \
         +-----------+     yes     no
                            |       |
                            v       v
                       PENDING    +------+
                                  | DEAD |
                                  +------+
```

The state machine needs explicit transition rules. Examples:

-   A pending job can be claimed and become running.
-   A running job can become completed after successful execution.
-   A retryable failure can become eligible for a later attempt.
-   An exhausted or terminally failed job can become dead.
-   A running job whose lease expires can be recovered.
-   Cancellation rules must define which states can be cancelled.

The diagram is a conceptual starting point. The final implementation
should explicitly define whether retries use a separate `RETRY_WAIT`
state or remain pending with a future `scheduled_at` value.

### 7.1 At-least-once execution

The recommended target is **at-least-once execution**, not a claim of
exactly-once execution.

A worker might:

1.  Execute an external side effect.
2.  Crash before recording completion.
3.  Lose its lease.
4.  Cause the job to be executed again by another worker.

Therefore, a handler must be designed to tolerate duplicate attempts.
Use idempotency keys or another application-specific deduplication
strategy where appropriate.

Exactly-once business effects cannot generally be guaranteed merely by
changing the queue's job status.

## 8. Proposed Technology Stack

  Area                  Technology
  --------------------- -----------------------------------------
  Language              Go
  HTTP server           `net/http`
  Database              PostgreSQL
  PostgreSQL driver     `pgx/v5`
  Migrations            golang-migrate
  Concurrency           Goroutines, channels, `sync`, `context`
  Logging               `log/slog`
  Testing               Go standard testing package
  Race detection        Go race detector
  Metrics               Prometheus
  Tracing               OpenTelemetry
  Containers            Docker
  Local orchestration   Docker Compose
  Load testing          k6 or a custom Go load generator
  CI                    GitHub Actions

## 9. Database Design --- Initial Proposal

Plan these tables:

  -----------------------------------------------------------------------
  Table                               Responsibility
  ----------------------------------- -----------------------------------
  `jobs`                              Job data, status, priority,
                                      attempts, scheduling and lease
                                      information

  `job_executions`                    Individual execution attempts,
                                      timings and results

  `workers`                           Worker identity and heartbeat
                                      information

  `queues`                            Queue configuration

  `job_schedules`                     Scheduled execution metadata
  -----------------------------------------------------------------------

### 9.1 Initial `jobs` table sketch

``` sql
CREATE TABLE jobs (
    id UUID PRIMARY KEY,

    queue_name TEXT NOT NULL,
    job_type TEXT NOT NULL,
    payload JSONB NOT NULL,

    status TEXT NOT NULL,
    priority INTEGER NOT NULL DEFAULT 0,

    attempts INTEGER NOT NULL DEFAULT 0,
    max_attempts INTEGER NOT NULL DEFAULT 3,

    scheduled_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    locked_by TEXT,
    locked_until TIMESTAMPTZ,

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

This is only an initial schema sketch. Before implementation, define:

-   Allowed status values and database constraints
-   Whether `attempts` counts claims or actual handler executions
-   Lease ownership and expiration semantics
-   How retries are scheduled
-   Required indexes for queue polling
-   Whether a separate execution-history table is authoritative
-   How cancellation and terminal failures are represented

Do not treat this schema as final.

## 10. Implementation Roadmap

The project was divided into twelve phases.

### Phase 0 --- Requirements and System Design

Topics and tasks:

-   Define the problem statement.
-   Define functional requirements.
-   Define non-functional requirements.
-   Draw the architecture.
-   Define job lifecycle and worker lifecycle.
-   Document failure scenarios.
-   Decide execution guarantees.
-   Prepare an initial database design.
-   Define the API contract.

**Deliverable:** Engineering specification.

### Phase 1 --- Go Concurrency Foundations

Study and practise:

-   Goroutines
-   Buffered and unbuffered channels
-   Channel closing and ownership
-   Mutex and RWMutex
-   WaitGroups
-   Context cancellation
-   Worker pools
-   Race conditions
-   Deadlocks
-   Synchronization patterns

**Deliverable:** Concurrent in-memory worker pool.

### Phase 2 --- Core Job Engine

Implement:

-   Job structure
-   Job handler abstraction
-   Job submission
-   Queue abstraction
-   Worker execution loop
-   Result handling
-   Graceful shutdown

**Deliverable:** Functional in-memory queue engine.

### Phase 3 --- Job Lifecycle and Execution Control

Implement:

-   Job state transitions
-   Attempt tracking
-   Execution timestamps
-   Job timeout
-   Cancellation
-   Invalid transition prevention

**Deliverable:** Job lifecycle manager.

### Phase 4 --- PostgreSQL Persistence

Implement:

-   Database schema
-   Migrations
-   Repository interfaces
-   Job creation and retrieval
-   Transactional job claiming
-   Concurrent database access handling
-   Relevant indexes

**Deliverable:** Persistent queue.

### Phase 5 --- Distributed Workers

Implement:

-   Separate API and worker processes
-   Atomic job claiming
-   Job leases
-   Worker identity
-   Heartbeats
-   Multiple worker instances
-   Worker concurrency configuration

**Deliverable:** Distributed job execution.

### Phase 6 --- Reliability and Recovery

Implement:

-   Retry policies
-   Exponential backoff with jitter
-   Dead Letter Queue
-   Expired lease recovery
-   Worker crash handling
-   Idempotency mechanisms

**Deliverable:** Fault-tolerant execution engine.

### Phase 7 --- Scheduling and Priorities

Implement:

-   Delayed jobs
-   Scheduled execution
-   Priority-based processing
-   Multiple queues
-   Queue-specific concurrency limits

**Deliverable:** Advanced job scheduling.

### Phase 8 --- API and Management

Implement:

-   Job submission API
-   Job status API
-   Job cancellation
-   Retry and requeue endpoints
-   Authentication and authorization
-   Input validation
-   Rate limiting

**Deliverable:** Complete management API.

### Phase 9 --- Observability

Implement:

-   Structured logging
-   Prometheus metrics
-   Distributed tracing
-   Worker health
-   Queue depth
-   Execution latency
-   Failure rates

**Deliverable:** Operational visibility.

### Phase 10 --- Testing and Performance Engineering

Test:

-   Unit and integration behaviour
-   Concurrent job submission
-   Worker crashes
-   Database failures
-   Race conditions
-   Recovery behaviour
-   Throughput
-   Latency
-   CPU and memory usage

**Deliverable:** Performance and reliability report based on actual
measurements.

### Phase 11 --- Deployment and Documentation

Implement:

-   Docker images
-   Docker Compose deployment
-   CI pipeline
-   Configuration and secrets management
-   Deployment instructions
-   Architecture documentation
-   API documentation
-   Operational runbooks

**Deliverable:** Deployable engineering project.

## 11. Engineering Experiments and Acceptance Criteria

Do not declare the system production-oriented merely because all
features have been implemented. Demonstrate its behaviour through
experiments.

  -----------------------------------------------------------------------
  Experiment                          Expected evidence
  ----------------------------------- -----------------------------------
  Submit 10,000 jobs                  No unexplained job loss; reconcile
                                      accepted, completed and remaining
                                      jobs

  Run 10 worker processes             Correct concurrent execution and
                                      job ownership

  Kill a worker                       Expired lease recovery works

  Restart PostgreSQL                  Persisted jobs remain available
                                      after database recovery

  Cause handler failures              Retry policy behaves as configured

  Submit duplicate requests           Idempotency behaviour is
                                      demonstrated

  Increase job volume                 Throughput and latency are measured

  Gracefully stop workers             Unfinished work is not incorrectly
                                      acknowledged
  -----------------------------------------------------------------------

Record the test environment, configuration, workload, results and
limitations. Do not invent benchmark numbers.

## 12. Important Engineering Decisions to Preserve

  -----------------------------------------------------------------------
  Decision                Initial direction       Reason
  ----------------------- ----------------------- -----------------------
  Initial storage         PostgreSQL only         One source of truth and
                                                  fewer moving parts

  Worker deployment       Separate worker         Demonstrates
                          processes               distributed execution

  Execution guarantee     At-least-once           Practical reliability
                                                  model

  Duplicate handling      Idempotent handlers     Protects business
                                                  effects from repeated
                                                  attempts

  Exhausted retries       Dead Letter Queue       Enables inspection and
                                                  controlled recovery

  Queue claiming          Transactional row       Coordinates multiple
                          locking                 workers

  First concurrency       In-memory worker pool   Learn concurrency
  implementation                                  before persistence
  -----------------------------------------------------------------------

These are initial decisions and should be revisited when implementation
evidence reveals a need to change them.

## 13. Testing and Learning Tasks from the First Demo

Before progressing to the persistent queue, independently implement the
small worker-pool demo and perform these exercises:

-   [ ] Increase the number of workers to five.
-   [ ] Submit twenty jobs.
-   [ ] Increase simulated processing time to five seconds.
-   [ ] Reduce channel capacity to one and observe producer blocking.
-   [ ] Add a `Duration` field to the Job struct.
-   [ ] Add a completed-job counter.
-   [ ] Protect shared counters correctly.
-   [ ] Run the program with `go run -race`.
-   [ ] Remove `close(jobs)` and understand why workers do not
    terminate.
-   [ ] Explain the difference between a job, a worker, a producer and a
    queue.

### Questions to answer

1.  Why use `go worker()` instead of calling `worker()` directly?
2.  Why use `make(chan Job, 5)` instead of a normal slice?
3.  What happens when the channel is empty?
4.  What happens when a buffered channel is full?
5.  What does closing a channel mean?
6.  Why is `sync.WaitGroup` needed in the demo?
7.  Can two workers process jobs at the same time?
8.  Can the order of worker log messages change between runs?

## 14. Reference Material

Study these resources alongside implementation:

1.  [Effective Go](https://go.dev/doc/effective_go) --- Go conventions
    and language practices.
2.  [Go Memory Model](https://go.dev/ref/mem) --- concurrency
    correctness.
3.  [Go Race Detector](https://go.dev/doc/articles/race_detector) ---
    detecting data races.
4.  [PostgreSQL SELECT
    documentation](https://www.postgresql.org/docs/current/sql-select.html)
    --- row locking and `SKIP LOCKED`.
5.  [Asynq](https://github.com/hibiken/asynq) --- study a Go background
    task queue.
6.  [Temporal](https://github.com/temporalio/temporal) --- study
    distributed workflow architecture.

Use these projects to understand implementation choices and trade-offs.
Do not copy their code or architecture without understanding the problem
each design solves.

## 15. Mentorship and Development Rules

The intended working method for this project:

1.  Learn only the concepts needed for the current phase.
2.  Understand the problem before implementing.
3.  Design the component before writing code.
4.  Implement independently.
5.  Write tests alongside the implementation.
6.  Review correctness, concurrency, error handling and maintainability.
7.  Test failure scenarios, not only successful execution.
8.  Document engineering decisions and trade-offs.
9.  Commit meaningful milestones.
10. Move to the next phase only when the current phase is understood and
    verified.

The mentoring approach should be incremental. The implementation should
not be handed over as a complete copy-paste solution.

## 16. Immediate Next Steps

Before beginning implementation:

-   [ ] Finalize the project name and repository structure.
-   [ ] Write the problem statement.
-   [ ] Write functional and non-functional requirements.
-   [ ] Draw the initial architecture.
-   [ ] Define the job and worker lifecycles.
-   [ ] Document failure scenarios.
-   [ ] Decide the initial execution guarantee.
-   [ ] Sketch the first database schema.
-   [ ] Define the first milestone and its acceptance tests.

**First implementation milestone:** Build and understand a concurrent
in-memory worker pool independently. Do not begin with PostgreSQL or an
HTTP API.

------------------------------------------------------------------------

## Project Status

**Current stage:** Architecture and requirements planning.

**Demonstrated so far:** A minimal Go in-memory worker pool using a
`Job` struct, buffered channel, goroutines, `WaitGroup`, and channel
shutdown.

**Not yet implemented as part of the target system:** Persistent
storage, distributed workers, job lifecycle persistence, leases,
retries, recovery, scheduling, management API, observability and
deployment.

**Next milestone:** Complete the engineering specification, then
implement the in-memory worker pool as the first controlled step toward
the distributed queue.
