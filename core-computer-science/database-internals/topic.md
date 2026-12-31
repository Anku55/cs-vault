1. Database fundamentals and architecture
- DBMS architecture
- Relational vs non-relational databases
- Database schemas
- Tables, rows and columns
- Primary and foreign keys
- Constraints
- Normalization
- 1NF, 2NF, 3NF and BCNF
- Relationships
- Relational algebra fundamentals
- SQL execution fundamentals
2. Database storage architecture
- Database storage engines
- Disk-based storage
- Pages and blocks
- Row-oriented vs column-oriented storage
- Heap files
- Page layout
- Record organization
- Buffer pool
- Buffer management
- Disk I/O
- Page caching
- Data persistence
3. Indexing and data structures
- Why indexes are required
- B-Trees
- B+ Trees
- Hash indexes
- LSM Trees
- Clustered indexes
- Non-clustered indexes
- Primary and secondary indexes
- Composite indexes
- Covering indexes
- Index selectivity
- Index maintenance
- Index scan vs sequential scan
4. Query processing and optimization
- SQL parsing
- Query validation
- Query rewriting
- Query planning
- Query execution
- Cost-based optimization
- Query execution plans
- Join algorithms
- Nested loop join
- Hash join
- Merge join
- Statistics and cardinality estimation
- Query performance analysis
5. Transactions and ACID
- What is a transaction?
- Atomicity
- Consistency
- Isolation
- Durability
- Transaction lifecycle
- Commit and rollback
- Isolation levels
- Dirty reads
- Non-repeatable reads
- Phantom reads
- Serialization anomalies
- Serializability
6. Concurrency control
- Lock-based concurrency control
- Shared and exclusive locks
- Row-level locking
- Table-level locking
- Two-phase locking
- Deadlocks
- Optimistic concurrency control
- Pessimistic concurrency control
- Multi-Version Concurrency Control (MVCC)
- Snapshot isolation
- Conflict detection
7. Logging and crash recovery
- Write-Ahead Logging (WAL)
- Transaction logs
- Redo and undo concepts
- Checkpoints
- Crash recovery
- Log sequence numbers
- Durability
- Backup and restoration
- Point-in-time recovery
8. Database scaling and architecture
- Read replicas
- Primary-replica architecture
- Synchronous replication
- Asynchronous replication
- Horizontal partitioning
- Vertical partitioning
- Sharding
- Partition keys
- Connection pooling
- Database proxies
- Replication lag
- Failover
9. PostgreSQL internals
- PostgreSQL process architecture
- Shared buffers
- WAL architecture
- MVCC implementation
- Tuple versions
- VACUUM and autovacuum
- TOAST
- PostgreSQL indexes
- Query planner
- Checkpoints
- Background writer
- Replication architecture
What you must understand before moving forward
You should be able to:
- Explain how a database physically stores records.
- Explain how B+ Trees help retrieve data.
- Understand why indexes improve reads but introduce write costs.
- Read and interpret query execution plans.
- Explain ACID properties with practical examples.
- Understand transaction isolation and concurrency anomalies.
- Explain MVCC and row-level locking.
- Explain WAL and crash recovery.
- Understand replication and sharding.
- Identify database performance bottlenecks.
Practical work:
1. Implement a basic B+ Tree.
2. Implement a simple in-memory key-value storage engine.
3. Build a basic append-only log.
4. Experiment with transaction isolation in PostgreSQL.
5. Benchmark indexed vs non-indexed queries.
6. Analyze EXPLAIN ANALYZE output.
7. Experiment with concurrent job claiming using PostgreSQL.
Recommended resources
- Database Internals — Alex Petrov.
- Designing Data-Intensive Applications — Martin Kleppmann.
- PostgreSQL Internals Documentation.