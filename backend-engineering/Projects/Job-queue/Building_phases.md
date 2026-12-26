1. Phase 0 — Requirements and System Design
   Foundation
   Understand the system before implementation.
   
   Topics:
   - What is a job?
   - Producer-consumer architecture.
   - Queue semantics.
   - Job lifecycle.
   - At-most-once vs at-least-once delivery.
   - Worker architecture.
   - Retry policies.
   - Failure scenarios.
   Deliverable: Requirements document and architecture diagram.
2. Phase 1 — Basic Job Queue
   
   Build the simplest functional queue.
   
   Topics:
   - Go structs and interfaces.
   - Buffered channels.
   - Goroutines.
   - Worker pools.
   - Synchronization.
   - Job submission.
   - Job execution.
   Implement:
   - Job structure.
   - SubmitJob().
   - StartWorkers().
   - Worker function.
   - Job processing.
   Deliverable: Submit 100 jobs and successfully process them using 5 workers.
3. Phase 2 — Job Lifecycle Management
   
   Give jobs proper states and transitions.
   
   Topics:
   - Job IDs.
   - Pending, Running, Completed, Failed.
   - State transitions.
   - Job metadata.
   - Timestamps.
   - Result and error tracking.
   Deliverable: Track every job from submission to completion or failure.
4. Phase 3 — Persistent Storage
   
   Move beyond in-memory queues.
   
   Topics:
   - PostgreSQL.
   - SQL transactions.
   - Database indexing.
   - Connection pooling with pgx.
   - Atomic job claiming.
   - Concurrent database access.
   - Transaction isolation.
   Implement:
   - Job repository.
   - Job insertion.
   - Job retrieval.
   - Atomic claiming using appropriate row locking.
   - State persistence.
   Deliverable: Jobs survive application restarts without losing accepted work.
5. Phase 4 — Reliable Worker Execution
   
   Build reliable execution semantics.
   
   Topics:
   - Job acknowledgement.
   - Visibility timeout / lease.
   - Worker crashes.
   - Lease expiration.
   - Duplicate execution.
   - Idempotency.
   - At-least-once delivery.
   Deliverable: A job abandoned by a crashed worker can be recovered and executed again.
6. Phase 5 — Retry and Dead Letter Queue
   
   Handle failures systematically.
   
   Topics:
   - Retry policies.
   - Exponential backoff.
   - Maximum retry count.
   - Retry scheduling.
   - Permanent failures.
   - Dead Letter Queue.
   - Manual reprocessing.
   Deliverable: Failed jobs retry according to policy and eventually enter the DLQ when exhausted.
7. Phase 6 — Scheduling and Delayed Jobs
   
   Support jobs that shouldn't execute immediately.
   
   Topics:
   - Delayed execution.
   - Scheduled jobs.
   - Polling and scheduling.
   - Next execution timestamps.
   - Clock handling.
   - Recurring jobs.
   Deliverable: Schedule jobs for future execution and support recurring tasks.
8. Phase 7 — Distributed Workers
   Major milestone
   Distribute execution across multiple processes and machines.
   
   Topics:
   - Multiple worker processes.
   - Horizontal scaling.
   - Atomic job claiming.
   - Worker registration.
   - Heartbeats.
   - Worker health.
   - Lease renewal.
   - Graceful shutdown.
   Deliverable: Multiple independent worker instances process jobs from the same queue without incorrectly claiming the same job concurrently.
9. Phase 8 — Queue Management and API
   
   Expose the system to external applications.
   
   Topics:
   - REST APIs.
   - Job submission endpoint.
   - Job status endpoint.
   - Cancellation.
   - Queue inspection.
   - Pagination.
   - Authentication.
   - Input validation.
   Deliverable: An external application can interact with the queue through a documented API.
10. Phase 9 — Observability and Monitoring
    
    Make the system operationally understandable.
    
    Topics:
    - Structured logging.
    - Prometheus metrics.
    - Queue depth.
    - Job throughput.
    - Failure rate.
    - Retry rate.
    - Worker utilization.
    - Processing latency.
    - Distributed tracing.
    Deliverable: Monitoring dashboard with meaningful operational metrics.
11. Phase 10 — Performance and Optimization
    
    Optimize after correctness and reliability.
    
    Topics:
    - Database query optimization.
    - Batch job claiming.
    - Connection pooling.
    - Worker concurrency tuning.
    - Backpressure.
    - Load testing.
    - CPU and memory profiling.
    - Benchmarking.
    Deliverable: Documented performance benchmarks and optimization decisions.
12. Phase 11 — Production Readiness
    
    Prepare the system for real deployment.
    
    Topics:
    - Docker.
    - Configuration management.
    - Secrets management.
    - Graceful shutdown.
    - Database migrations.
    - Integration testing.
    - Fault injection.
    - Recovery testing.
    - Deployment.
    Deliverable: Deployable, documented distributed job queue.