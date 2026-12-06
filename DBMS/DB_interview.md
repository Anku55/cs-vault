<div align="center">

# Database Engineering & Interview Preparation

**100 Interview Questions · SQL · Internals · Backend · C++ · Distributed Systems · System Design**

A structured, single-page question bank for preparing for Software Engineer, C++ Engineer and Backend Developer interviews.

![Status](https://img.shields.io/badge/Questions-100-2563eb?style=flat-square) ![Focus](https://img.shields.io/badge/Focus-Backend%20%7C%20SDE%20%7C%20C%2B%2B-0f766e?style=flat-square) ![Level](https://img.shields.io/badge/Path-Basics%20to%20System%20Design-7c3aed?style=flat-square)

</div>

> **How to use this README:** Select any question in the index to jump to it on this page. Write your own explanation under `Solution`. Keep the answers empty until you study the topic. Mark a question complete only when you can explain it without notes and handle follow-up questions.

---

## Contents

- [Interview question bank](#interview-question-bank)
  - [Section A — DBMS Fundamentals and Data Modelling](#section-a)
  - [Section B — SQL and Query-Based Interview Questions](#section-b)
  - [Section C — Indexing, Storage and Query Optimization](#section-c)
  - [Section D — Transactions, ACID and Concurrency Control](#section-d)
  - [Section E — Database Integration, Backend Engineering and C++](#section-e)
  - [Section F — NoSQL, Distributed Databases and Caching](#section-f)
  - [Section G — Database-Centric System Design](#section-g)
- [Database-to-System-Design Gateway](#database-to-system-design-gateway)
- [Project Ladder](#project-ladder)
- [Role-Based Priorities](#role-based-priorities)
- [Study Checklist](#study-checklist)

---

## Interview Question Bank

The questions are arranged in learning order: relational foundations → SQL → internals and performance → transactions → backend integration → distributed data → system design.

### Section A — DBMS Fundamentals and Data Modelling

*Must know · 15 questions*

- [Q001](#q001) — What is a DBMS? How is it different from an RDBMS?
- [Q002](#q002) — Explain the relational model. What are relations, tuples, attributes and domains?
- [Q003](#q003) — What is the difference between a database schema and a database instance?
- [Q004](#q004) — Explain super key, candidate key, primary key, alternate key and foreign key with examples.
- [Q005](#q005) — What is the difference between a PRIMARY KEY and a UNIQUE constraint? How do they handle NULL values?
- [Q006](#q006) — What is a foreign key? Explain referential integrity and ON DELETE CASCADE, SET NULL and RESTRICT.
- [Q007](#q007) — What is the difference between a natural key and a surrogate key? When would you use each?
- [Q008](#q008) — Explain one-to-one, one-to-many and many-to-many relationships. How do you represent them in a relational database?
- [Q009](#q009) — What is a functional dependency? Explain its importance in database design.
- [Q010](#q010) — What is database normalization? Which anomalies does it prevent?
- [Q011](#q011) — Explain 1NF, 2NF, 3NF and BCNF with examples. How are they different?
- [Q012](#q012) — What is denormalization? When would you intentionally denormalize a database?
- [Q013](#q013) — What is NULL in SQL? Explain three-valued logic and the difference between NULL, zero and an empty string.
- [Q014](#q014) — What is the difference between OLTP and OLAP databases? Give practical examples.
- [Q015](#q015) — How do you choose appropriate data types for database columns, especially dates, timestamps, monetary values and identifiers?

### Section B — SQL and Query-Based Interview Questions

*Very high priority · 18 questions*

- [Q016](#q016) — Explain the logical execution order of a SQL query. How is it different from the order in which we write SQL clauses?
- [Q017](#q017) — What is the difference between WHERE and HAVING?
- [Q018](#q018) — Explain INNER JOIN, LEFT JOIN, RIGHT JOIN and FULL OUTER JOIN. When would you use each?
- [Q019](#q019) — What is the difference between a SELF JOIN and a CROSS JOIN? Give practical examples.
- [Q020](#q020) — What is the difference between a JOIN, a subquery and a correlated subquery? When would you choose one over another?
- [Q021](#q021) — What is the difference between UNION and UNION ALL?
- [Q022](#q022) — What is the difference between IN and EXISTS? Why can NOT IN produce unexpected results when NULL is present?
- [Q023](#q023) — Explain GROUP BY and aggregate functions. Can you use aggregate functions in WHERE?
- [Q024](#q024) — What are window functions in SQL? How do they differ from aggregate functions?
- [Q025](#q025) — Explain ROW_NUMBER(), RANK() and DENSE_RANK(). What happens when multiple records have the same value?
- [Q026](#q026) — Write a query to find the second-highest salary in an employee table. How would you handle duplicate salaries?
- [Q027](#q027) — Write a query to find the top three highest-paid employees in every department.
- [Q028](#q028) — How would you identify duplicate records in a table and delete duplicates while retaining one valid record?
- [Q029](#q029) — What is a Common Table Expression (CTE)? How is it different from a subquery? What are recursive CTEs?
- [Q030](#q030) — What is database pagination? Compare LIMIT/OFFSET pagination with keyset (cursor-based) pagination.
- [Q031](#q031) — Write a query to find customers who have never placed an order. Explain the alternatives using LEFT JOIN and NOT EXISTS.
- [Q032](#q032) — What is an UPSERT? How do you handle inserting a record when a record with the same unique key already exists?
- [Q033](#q033) — How would you retrieve the latest order or transaction for each user? Write a query and handle ties correctly.

### Section C — Indexing, Storage and Query Optimization

*Critical for backend and systems roles · 16 questions*

- [Q034](#q034) — What is a database index? How does it improve query performance?
- [Q035](#q035) — Explain B-Tree and Hash indexes. What are their differences and use cases?
- [Q036](#q036) — Explain how a B+ Tree index works internally. Why are B+ Trees commonly used in database indexes?
- [Q037](#q037) — What is the difference between clustered and non-clustered indexes? How does this depend on the database engine?
- [Q038](#q038) — What is a composite index? Explain the leftmost-prefix principle with an example.
- [Q039](#q039) — What is a covering index? How can it reduce database I/O?
- [Q040](#q040) — What are index cardinality and selectivity? Why do they matter?
- [Q041](#q041) — Why might a database optimizer ignore an index even when one exists?
- [Q042](#q042) — What is a SARGable query? How can applying functions or casts to indexed columns affect index usage?
- [Q043](#q043) — What is the cost of creating too many indexes? How do indexes affect INSERT, UPDATE and DELETE operations?
- [Q044](#q044) — What is EXPLAIN? How do you analyze a query execution plan using EXPLAIN ANALYZE?
- [Q045](#q045) — How does a cost-based query optimizer decide which execution plan to use? What role do table statistics play?
- [Q046](#q046) — Explain full table scans, index scans and index-only scans. When might a full table scan be faster?
- [Q047](#q047) — Suppose a query filters by user_id, filters by status and sorts by created_at. How would you design an appropriate index? Explain your column ordering.
- [Q048](#q048) — What is a database buffer pool? How does it reduce disk I/O?
- [Q049](#q049) — What is a database page? Explain page splits and index fragmentation. How can they affect performance?

### Section D — Transactions, ACID and Concurrency Control

*Extremely important · 20 questions*

- [Q050](#q050) — What is a database transaction? Explain COMMIT and ROLLBACK.
- [Q051](#q051) — Explain ACID properties with a real-world bank-transfer example.
- [Q052](#q052) — Explain dirty reads, non-repeatable reads, phantom reads, lost updates and write skew. How do these anomalies occur?
- [Q053](#q053) — Explain the four transaction isolation levels: READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ and SERIALIZABLE.
- [Q054](#q054) — What are the default isolation levels in PostgreSQL and MySQL InnoDB? Why should you not assume their behaviour is identical?
- [Q055](#q055) — What is MVCC (Multi-Version Concurrency Control)? How does it allow readers and writers to work concurrently?
- [Q056](#q056) — What are database locks? Explain row-level locking and table-level locking.
- [Q057](#q057) — Explain shared locks, exclusive locks and intention locks. When are they acquired?
- [Q058](#q058) — What is the difference between optimistic locking and pessimistic locking? When would you use each?
- [Q059](#q059) — What is a database deadlock? Explain a practical example and how a database detects and resolves it.
- [Q060](#q060) — Two users try to purchase the last available product simultaneously. How would you prevent overselling?
- [Q061](#q061) — How can a conditional UPDATE statement guarantee that stock never becomes negative? Why is checking the affected row count important?
- [Q062](#q062) — What is Write-Ahead Logging (WAL)? Explain redo logs and undo logs.
- [Q063](#q063) — What happens when a database crashes in the middle of a transaction? How does crash recovery work? What is a checkpoint?
- [Q064](#q064) — What is Two-Phase Locking (2PL)? How does it help achieve serializability?
- [Q065](#q065) — What is the difference between a phantom read and a non-repeatable read? How do isolation mechanisms handle them?
- [Q066](#q066) — What are SAVEPOINT and AUTOCOMMIT? Where would you use them?
- [Q067](#q067) — What happens when a transaction fails because of a deadlock or serialization error? How should an application retry safely, including backoff and idempotency?
- [Q068](#q068) — What is Two-Phase Commit (2PC)? Why is it needed in distributed transactions?
- [Q069](#q069) — What problems can long-running transactions create? Discuss lock contention, MVCC version retention and resource consumption.

### Section E — Database Integration, Backend Engineering and C++

*Backend and C++ focus · 12 questions*

- [Q070](#q070) — What is database connection pooling? Why is creating a new database connection for every HTTP request inefficient?
- [Q071](#q071) — What happens when all connections in a connection pool are occupied? How would you diagnose and resolve connection pool exhaustion?
- [Q072](#q072) — What are prepared statements? How do they work, and why are they useful?
- [Q073](#q073) — What is SQL injection? How do parameterized queries prevent it?
- [Q074](#q074) — What is the N+1 query problem? How would you detect and solve it?
- [Q075](#q075) — What is an ORM? Compare using an ORM with writing raw SQL. What are the limitations of ORMs?
- [Q076](#q076) — What are database migrations? How would you manage database schema changes across development, staging and production?
- [Q077](#q077) — How would you perform a zero-downtime database schema migration when millions of records already exist?
- [Q078](#q078) — C++ specific: How would you use RAII and transaction wrappers to ensure that a database transaction is committed or rolled back safely when exceptions occur?
- [Q079](#q079) — C++ specific: How should database connections, prepared statements and transaction objects be managed in a multithreaded C++ application? What thread-safety issues can arise?
- [Q080](#q080) — What is batch processing or bulk insertion? How can batching improve database throughput?
- [Q081](#q081) — What is the Transactional Outbox Pattern? How does it help maintain consistency between database writes and publishing events to a message broker?

### Section F — NoSQL, Distributed Databases and Caching

*Distributed systems foundation · 11 questions*

- [Q082](#q082) — What is the difference between SQL and NoSQL databases? When would you choose one over the other?
- [Q083](#q083) — Explain the major types of NoSQL databases: key-value, document, wide-column and graph databases. Give examples and practical use cases.
- [Q084](#q084) — In document databases, what is the difference between embedding related documents and referencing them? What are the trade-offs?
- [Q085](#q085) — Explain the CAP theorem. What do consistency, availability and partition tolerance mean in a distributed database?
- [Q086](#q086) — What is strong consistency versus eventual consistency? Give real-world examples of both.
- [Q087](#q087) — What is database replication? Explain primary-replica (leader-follower) replication and synchronous versus asynchronous replication.
- [Q088](#q088) — What is replication lag? How can it cause stale reads, and how would an application handle it?
- [Q089](#q089) — What is the difference between database partitioning and sharding? When do you need each?
- [Q090](#q090) — What is a shard key? How would you choose one, and what is a hot shard?
- [Q091](#q091) — What is database caching? Explain cache-aside, write-through and write-behind caching strategies.
- [Q092](#q092) — What is a cache stampede? What happens when Redis runs out of memory, and how would you protect the database from a sudden increase in cache misses?

### Section G — Database-Centric System Design

*System design preparation · 8 questions*

- [Q093](#q093) — Design a URL shortener like Bitly. How would you design the database schema, generate unique short codes and efficiently retrieve the original URL?
- [Q094](#q094) — Design an e-commerce inventory management system. How would you manage product stock, reservations, orders and concurrent purchases without overselling?
- [Q095](#q095) — Design a bank transaction system. How would you transfer money between two accounts while ensuring atomicity and preventing inconsistent balances?
- [Q096](#q096) — Design a payment processing system. How would you prevent duplicate payments when users retry requests, send requests from multiple devices or experience network failures?
- [Q097](#q097) — Design a social media news feed. How would you store posts, followers, likes and comments? Would you use fan-out-on-write or fan-out-on-read? How would you paginate the feed?
- [Q098](#q098) — Design a multi-tenant SaaS database. How would you store multiple customers' data? Compare a shared database/shared schema, separate schemas and separate databases.
- [Q099](#q099) — Your application has grown from 1,000 to 10 million users. How would you scale its database? Discuss indexing, query optimization, connection pools, caching, read replicas, partitioning and sharding.
- [Q100](#q100) — Design a highly available database architecture. How would you handle database crashes, backups, replication, failover and disaster recovery? Explain RPO and RTO.

---

## Questions and Solution Workspace

<a id="section-a"></a>
## Section A — DBMS Fundamentals and Data Modelling

> **Priority:** Must know

<a id="q001"></a>
### Q001. What is a DBMS? How is it different from an RDBMS?

**Solution:**

<br><br>

<a id="q002"></a>
### Q002. Explain the relational model. What are relations, tuples, attributes and domains?

**Solution:**

<br><br>

<a id="q003"></a>
### Q003. What is the difference between a database schema and a database instance?

**Solution:**

<br><br>

<a id="q004"></a>
### Q004. Explain super key, candidate key, primary key, alternate key and foreign key with examples.

**Solution:**

<br><br>

<a id="q005"></a>
### Q005. What is the difference between a PRIMARY KEY and a UNIQUE constraint? How do they handle NULL values?

**Solution:**

<br><br>

<a id="q006"></a>
### Q006. What is a foreign key? Explain referential integrity and ON DELETE CASCADE, SET NULL and RESTRICT.

**Solution:**

<br><br>

<a id="q007"></a>
### Q007. What is the difference between a natural key and a surrogate key? When would you use each?

**Solution:**

<br><br>

<a id="q008"></a>
### Q008. Explain one-to-one, one-to-many and many-to-many relationships. How do you represent them in a relational database?

**Solution:**

<br><br>

<a id="q009"></a>
### Q009. What is a functional dependency? Explain its importance in database design.

**Solution:**

<br><br>

<a id="q010"></a>
### Q010. What is database normalization? Which anomalies does it prevent?

**Solution:**

<br><br>

<a id="q011"></a>
### Q011. Explain 1NF, 2NF, 3NF and BCNF with examples. How are they different?

**Solution:**

<br><br>

<a id="q012"></a>
### Q012. What is denormalization? When would you intentionally denormalize a database?

**Solution:**

<br><br>

<a id="q013"></a>
### Q013. What is NULL in SQL? Explain three-valued logic and the difference between NULL, zero and an empty string.

**Solution:**

<br><br>

<a id="q014"></a>
### Q014. What is the difference between OLTP and OLAP databases? Give practical examples.

**Solution:**

<br><br>

<a id="q015"></a>
### Q015. How do you choose appropriate data types for database columns, especially dates, timestamps, monetary values and identifiers?

**Solution:**

<br><br>

[Back to contents](#contents) · [Back to top](#database-engineering--interview-preparation)

---

<a id="section-b"></a>
## Section B — SQL and Query-Based Interview Questions

> **Priority:** Very high priority

<a id="q016"></a>
### Q016. Explain the logical execution order of a SQL query. How is it different from the order in which we write SQL clauses?

**Solution:**

<br><br>

<a id="q017"></a>
### Q017. What is the difference between WHERE and HAVING?

**Solution:**

<br><br>

<a id="q018"></a>
### Q018. Explain INNER JOIN, LEFT JOIN, RIGHT JOIN and FULL OUTER JOIN. When would you use each?

**Solution:**

<br><br>

<a id="q019"></a>
### Q019. What is the difference between a SELF JOIN and a CROSS JOIN? Give practical examples.

**Solution:**

<br><br>

<a id="q020"></a>
### Q020. What is the difference between a JOIN, a subquery and a correlated subquery? When would you choose one over another?

**Solution:**

<br><br>

<a id="q021"></a>
### Q021. What is the difference between UNION and UNION ALL?

**Solution:**

<br><br>

<a id="q022"></a>
### Q022. What is the difference between IN and EXISTS? Why can NOT IN produce unexpected results when NULL is present?

**Solution:**

<br><br>

<a id="q023"></a>
### Q023. Explain GROUP BY and aggregate functions. Can you use aggregate functions in WHERE?

**Solution:**

<br><br>

<a id="q024"></a>
### Q024. What are window functions in SQL? How do they differ from aggregate functions?

**Solution:**

<br><br>

<a id="q025"></a>
### Q025. Explain ROW_NUMBER(), RANK() and DENSE_RANK(). What happens when multiple records have the same value?

**Solution:**

<br><br>

<a id="q026"></a>
### Q026. Write a query to find the second-highest salary in an employee table. How would you handle duplicate salaries?

**Solution:**

<br><br>

<a id="q027"></a>
### Q027. Write a query to find the top three highest-paid employees in every department.

**Solution:**

<br><br>

<a id="q028"></a>
### Q028. How would you identify duplicate records in a table and delete duplicates while retaining one valid record?

**Solution:**

<br><br>

<a id="q029"></a>
### Q029. What is a Common Table Expression (CTE)? How is it different from a subquery? What are recursive CTEs?

**Solution:**

<br><br>

<a id="q030"></a>
### Q030. What is database pagination? Compare LIMIT/OFFSET pagination with keyset (cursor-based) pagination.

**Solution:**

<br><br>

<a id="q031"></a>
### Q031. Write a query to find customers who have never placed an order. Explain the alternatives using LEFT JOIN and NOT EXISTS.

**Solution:**

<br><br>

<a id="q032"></a>
### Q032. What is an UPSERT? How do you handle inserting a record when a record with the same unique key already exists?

**Solution:**

<br><br>

<a id="q033"></a>
### Q033. How would you retrieve the latest order or transaction for each user? Write a query and handle ties correctly.

**Solution:**

<br><br>

[Back to contents](#contents) · [Back to top](#database-engineering--interview-preparation)

---

<a id="section-c"></a>
## Section C — Indexing, Storage and Query Optimization

> **Priority:** Critical for backend and systems roles

<a id="q034"></a>
### Q034. What is a database index? How does it improve query performance?

**Solution:**

<br><br>

<a id="q035"></a>
### Q035. Explain B-Tree and Hash indexes. What are their differences and use cases?

**Solution:**

<br><br>

<a id="q036"></a>
### Q036. Explain how a B+ Tree index works internally. Why are B+ Trees commonly used in database indexes?

**Solution:**

<br><br>

<a id="q037"></a>
### Q037. What is the difference between clustered and non-clustered indexes? How does this depend on the database engine?

**Solution:**

<br><br>

<a id="q038"></a>
### Q038. What is a composite index? Explain the leftmost-prefix principle with an example.

**Solution:**

<br><br>

<a id="q039"></a>
### Q039. What is a covering index? How can it reduce database I/O?

**Solution:**

<br><br>

<a id="q040"></a>
### Q040. What are index cardinality and selectivity? Why do they matter?

**Solution:**

<br><br>

<a id="q041"></a>
### Q041. Why might a database optimizer ignore an index even when one exists?

**Solution:**

<br><br>

<a id="q042"></a>
### Q042. What is a SARGable query? How can applying functions or casts to indexed columns affect index usage?

**Solution:**

<br><br>

<a id="q043"></a>
### Q043. What is the cost of creating too many indexes? How do indexes affect INSERT, UPDATE and DELETE operations?

**Solution:**

<br><br>

<a id="q044"></a>
### Q044. What is EXPLAIN? How do you analyze a query execution plan using EXPLAIN ANALYZE?

**Solution:**

<br><br>

<a id="q045"></a>
### Q045. How does a cost-based query optimizer decide which execution plan to use? What role do table statistics play?

**Solution:**

<br><br>

<a id="q046"></a>
### Q046. Explain full table scans, index scans and index-only scans. When might a full table scan be faster?

**Solution:**

<br><br>

<a id="q047"></a>
### Q047. Suppose a query filters by user_id, filters by status and sorts by created_at. How would you design an appropriate index? Explain your column ordering.

**Solution:**

<br><br>

<a id="q048"></a>
### Q048. What is a database buffer pool? How does it reduce disk I/O?

**Solution:**

<br><br>

<a id="q049"></a>
### Q049. What is a database page? Explain page splits and index fragmentation. How can they affect performance?

**Solution:**

<br><br>

[Back to contents](#contents) · [Back to top](#database-engineering--interview-preparation)

---

<a id="section-d"></a>
## Section D — Transactions, ACID and Concurrency Control

> **Priority:** Extremely important

<a id="q050"></a>
### Q050. What is a database transaction? Explain COMMIT and ROLLBACK.

**Solution:**

<br><br>

<a id="q051"></a>
### Q051. Explain ACID properties with a real-world bank-transfer example.

**Solution:**

<br><br>

<a id="q052"></a>
### Q052. Explain dirty reads, non-repeatable reads, phantom reads, lost updates and write skew. How do these anomalies occur?

**Solution:**

<br><br>

<a id="q053"></a>
### Q053. Explain the four transaction isolation levels: READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ and SERIALIZABLE.

**Solution:**

<br><br>

<a id="q054"></a>
### Q054. What are the default isolation levels in PostgreSQL and MySQL InnoDB? Why should you not assume their behaviour is identical?

**Solution:**

<br><br>

<a id="q055"></a>
### Q055. What is MVCC (Multi-Version Concurrency Control)? How does it allow readers and writers to work concurrently?

**Solution:**

<br><br>

<a id="q056"></a>
### Q056. What are database locks? Explain row-level locking and table-level locking.

**Solution:**

<br><br>

<a id="q057"></a>
### Q057. Explain shared locks, exclusive locks and intention locks. When are they acquired?

**Solution:**

<br><br>

<a id="q058"></a>
### Q058. What is the difference between optimistic locking and pessimistic locking? When would you use each?

**Solution:**

<br><br>

<a id="q059"></a>
### Q059. What is a database deadlock? Explain a practical example and how a database detects and resolves it.

**Solution:**

<br><br>

<a id="q060"></a>
### Q060. Two users try to purchase the last available product simultaneously. How would you prevent overselling?

**Solution:**

<br><br>

<a id="q061"></a>
### Q061. How can a conditional UPDATE statement guarantee that stock never becomes negative? Why is checking the affected row count important?

**Solution:**

<br><br>

<a id="q062"></a>
### Q062. What is Write-Ahead Logging (WAL)? Explain redo logs and undo logs.

**Solution:**

<br><br>

<a id="q063"></a>
### Q063. What happens when a database crashes in the middle of a transaction? How does crash recovery work? What is a checkpoint?

**Solution:**

<br><br>

<a id="q064"></a>
### Q064. What is Two-Phase Locking (2PL)? How does it help achieve serializability?

**Solution:**

<br><br>

<a id="q065"></a>
### Q065. What is the difference between a phantom read and a non-repeatable read? How do isolation mechanisms handle them?

**Solution:**

<br><br>

<a id="q066"></a>
### Q066. What are SAVEPOINT and AUTOCOMMIT? Where would you use them?

**Solution:**

<br><br>

<a id="q067"></a>
### Q067. What happens when a transaction fails because of a deadlock or serialization error? How should an application retry safely, including backoff and idempotency?

**Solution:**

<br><br>

<a id="q068"></a>
### Q068. What is Two-Phase Commit (2PC)? Why is it needed in distributed transactions?

**Solution:**

<br><br>

<a id="q069"></a>
### Q069. What problems can long-running transactions create? Discuss lock contention, MVCC version retention and resource consumption.

**Solution:**

<br><br>

[Back to contents](#contents) · [Back to top](#database-engineering--interview-preparation)

---

<a id="section-e"></a>
## Section E — Database Integration, Backend Engineering and C++

> **Priority:** Backend and C++ focus

<a id="q070"></a>
### Q070. What is database connection pooling? Why is creating a new database connection for every HTTP request inefficient?

**Solution:**

<br><br>

<a id="q071"></a>
### Q071. What happens when all connections in a connection pool are occupied? How would you diagnose and resolve connection pool exhaustion?

**Solution:**

<br><br>

<a id="q072"></a>
### Q072. What are prepared statements? How do they work, and why are they useful?

**Solution:**

<br><br>

<a id="q073"></a>
### Q073. What is SQL injection? How do parameterized queries prevent it?

**Solution:**

<br><br>

<a id="q074"></a>
### Q074. What is the N+1 query problem? How would you detect and solve it?

**Solution:**

<br><br>

<a id="q075"></a>
### Q075. What is an ORM? Compare using an ORM with writing raw SQL. What are the limitations of ORMs?

**Solution:**

<br><br>

<a id="q076"></a>
### Q076. What are database migrations? How would you manage database schema changes across development, staging and production?

**Solution:**

<br><br>

<a id="q077"></a>
### Q077. How would you perform a zero-downtime database schema migration when millions of records already exist?

**Solution:**

<br><br>

<a id="q078"></a>
### Q078. C++ specific: How would you use RAII and transaction wrappers to ensure that a database transaction is committed or rolled back safely when exceptions occur?

**Solution:**

<br><br>

<a id="q079"></a>
### Q079. C++ specific: How should database connections, prepared statements and transaction objects be managed in a multithreaded C++ application? What thread-safety issues can arise?

**Solution:**

<br><br>

<a id="q080"></a>
### Q080. What is batch processing or bulk insertion? How can batching improve database throughput?

**Solution:**

<br><br>

<a id="q081"></a>
### Q081. What is the Transactional Outbox Pattern? How does it help maintain consistency between database writes and publishing events to a message broker?

**Solution:**

<br><br>

[Back to contents](#contents) · [Back to top](#database-engineering--interview-preparation)

---

<a id="section-f"></a>
## Section F — NoSQL, Distributed Databases and Caching

> **Priority:** Distributed systems foundation

<a id="q082"></a>
### Q082. What is the difference between SQL and NoSQL databases? When would you choose one over the other?

**Solution:**

<br><br>

<a id="q083"></a>
### Q083. Explain the major types of NoSQL databases: key-value, document, wide-column and graph databases. Give examples and practical use cases.

**Solution:**

<br><br>

<a id="q084"></a>
### Q084. In document databases, what is the difference between embedding related documents and referencing them? What are the trade-offs?

**Solution:**

<br><br>

<a id="q085"></a>
### Q085. Explain the CAP theorem. What do consistency, availability and partition tolerance mean in a distributed database?

**Solution:**

<br><br>

<a id="q086"></a>
### Q086. What is strong consistency versus eventual consistency? Give real-world examples of both.

**Solution:**

<br><br>

<a id="q087"></a>
### Q087. What is database replication? Explain primary-replica (leader-follower) replication and synchronous versus asynchronous replication.

**Solution:**

<br><br>

<a id="q088"></a>
### Q088. What is replication lag? How can it cause stale reads, and how would an application handle it?

**Solution:**

<br><br>

<a id="q089"></a>
### Q089. What is the difference between database partitioning and sharding? When do you need each?

**Solution:**

<br><br>

<a id="q090"></a>
### Q090. What is a shard key? How would you choose one, and what is a hot shard?

**Solution:**

<br><br>

<a id="q091"></a>
### Q091. What is database caching? Explain cache-aside, write-through and write-behind caching strategies.

**Solution:**

<br><br>

<a id="q092"></a>
### Q092. What is a cache stampede? What happens when Redis runs out of memory, and how would you protect the database from a sudden increase in cache misses?

**Solution:**

<br><br>

[Back to contents](#contents) · [Back to top](#database-engineering--interview-preparation)

---

<a id="section-g"></a>
## Section G — Database-Centric System Design

> **Priority:** System design preparation

<a id="q093"></a>
### Q093. Design a URL shortener like Bitly. How would you design the database schema, generate unique short codes and efficiently retrieve the original URL?

**Solution:**

<br><br>

<a id="q094"></a>
### Q094. Design an e-commerce inventory management system. How would you manage product stock, reservations, orders and concurrent purchases without overselling?

**Solution:**

<br><br>

<a id="q095"></a>
### Q095. Design a bank transaction system. How would you transfer money between two accounts while ensuring atomicity and preventing inconsistent balances?

**Solution:**

<br><br>

<a id="q096"></a>
### Q096. Design a payment processing system. How would you prevent duplicate payments when users retry requests, send requests from multiple devices or experience network failures?

**Solution:**

<br><br>

<a id="q097"></a>
### Q097. Design a social media news feed. How would you store posts, followers, likes and comments? Would you use fan-out-on-write or fan-out-on-read? How would you paginate the feed?

**Solution:**

<br><br>

<a id="q098"></a>
### Q098. Design a multi-tenant SaaS database. How would you store multiple customers' data? Compare a shared database/shared schema, separate schemas and separate databases.

**Solution:**

<br><br>

<a id="q099"></a>
### Q099. Your application has grown from 1,000 to 10 million users. How would you scale its database? Discuss indexing, query optimization, connection pools, caching, read replicas, partitioning and sharding.

**Solution:**

<br><br>

<a id="q100"></a>
### Q100. Design a highly available database architecture. How would you handle database crashes, backups, replication, failover and disaster recovery? Explain RPO and RTO.

**Solution:**

<br><br>

[Back to contents](#contents) · [Back to top](#database-engineering--interview-preparation)

---

## Database-to-System-Design Gateway

Database knowledge becomes system-design knowledge when you can connect a schema and query to concurrency, application behaviour, traffic, failures and operational trade-offs. Follow this sequence rather than jumping directly from SQL syntax into large-scale architecture.

### Learning path

| Stage | Learn | You should be able to… |
|---|---|---|
| 1. Relational foundations | Tables, keys, constraints, relationships, functional dependencies, normalization | Model a domain and explain why the schema preserves data integrity. |
| 2. SQL fluency | Joins, aggregation, subqueries, CTEs, window functions, transactions in SQL, pagination | Solve practical data-retrieval and reporting problems independently. |
| 3. Storage and query execution | B+ Trees, index types, pages, buffer pools, query plans, statistics, I/O | Explain how a query is executed and diagnose a slow query. |
| 4. Transactions and concurrency | ACID, isolation anomalies, MVCC, locks, deadlocks, WAL, recovery | Predict the outcome of concurrent transactions and prevent data corruption. |
| 5. Backend integration | Drivers, connection pools, prepared statements, ORM, migrations, retries, idempotency | Build a backend that uses the database safely under load and failure. |
| 6. Distributed data | Replication, consistency, lag, partitioning, sharding, caching, outbox, messaging | Explain how data is shared, scaled and kept sufficiently consistent across services. |
| 7. System design | Requirements, access patterns, schema, APIs, bottlenecks, failure modes, scaling | Design a complete service and justify its database and architecture choices. |

### The bridge: database concepts → system-design decisions

| Database concept | System-design question it unlocks |
|---|---|
| Primary keys and unique constraints | How do we guarantee unique users, orders or payment requests? |
| Foreign keys and transactions | How do we preserve relationships and atomic business operations? |
| Composite and covering indexes | How do we support the most frequent read patterns efficiently? |
| Isolation levels and row locks | What happens when two users update the same resource simultaneously? |
| Conditional updates and optimistic locking | How do we avoid overselling inventory or overwriting newer data? |
| Connection pooling | How do we control database connections when request traffic increases? |
| Replication and read replicas | How do we scale reads, and what happens when replicas lag? |
| Partitioning and sharding | How do we distribute a dataset that no longer fits comfortably on one database node? |
| Caching and invalidation | Which reads can be served from cache, and how do we manage stale values? |
| Outbox and idempotency | How do we safely coordinate database changes with messages and external payment APIs? |
| Backups, recovery, RPO and RTO | How do we recover from data loss, corruption or infrastructure failure? |

### Supporting subjects to study alongside databases

| Subject | Topics that matter for backend and system design |
|---|---|
| Operating Systems | Processes, threads, mutexes, condition variables, deadlocks, memory and I/O |
| Computer Networks | TCP, DNS, TLS, HTTP, connection reuse, timeouts and latency |
| Concurrency | Race conditions, atomicity, synchronization, contention and thread safety |
| Backend engineering | REST APIs, request lifecycle, validation, retries, timeouts and service boundaries |
| C++ systems programming | RAII, resource ownership, exception safety, thread safety and database client lifetimes |
| Distributed systems | Partial failures, consistency, replication, leader election, retries and message delivery semantics |
| Observability | Logs, metrics, tracing, slow-query analysis and connection-pool monitoring |

### Readiness gates

Use these as checkpoints. Move to the next stage when you can complete the task without following a tutorial step by step.

- [ ] **Gate 1 — Model data:** Design normalized schemas for users, products, orders and payments; define keys and constraints.
- [ ] **Gate 2 — Query data:** Solve joins, aggregation, ranking, duplicate detection and pagination problems in SQL.
- [ ] **Gate 3 — Explain performance:** Add indexes based on query patterns and use an execution plan to explain whether they help.
- [ ] **Gate 4 — Handle concurrency:** Demonstrate a lost-update or overselling bug, then fix it with a transaction and appropriate locking or conditional update.
- [ ] **Gate 5 — Build backend integration:** Use a connection pool, parameterized queries, migrations, transaction boundaries and safe retry behaviour.
- [ ] **Gate 6 — Handle distributed data:** Explain replica lag, caching consistency, partitioning, sharding and asynchronous event delivery.
- [ ] **Gate 7 — Design a service:** Design a database-backed system from requirements through schema, APIs, bottlenecks, failure handling and scaling.

---

## Project Ladder

Build these in sequence. Each project should have a README of its own containing the problem, requirements, schema diagram, important queries, API design, concurrency decisions and trade-offs.

### 1. Banking Transaction System
**Focus:** relational modelling, ACID, transaction boundaries and concurrency.
- Model customers, accounts, transfers and ledger entries.
- Implement transfers as atomic operations; ensure both debit and credit succeed or neither does.
- Test simultaneous transfers and account updates; investigate deadlocks and isolation behaviour.
- Add transaction history, indexes and pagination.

### 2. Inventory and Order Management
**Focus:** backend correctness under concurrent requests.
- Model products, stock, reservations, orders and order items.
- Prevent negative stock and overselling with conditional updates or appropriate locking.
- Add order-state transitions, cancellation and reservation expiry.
- Measure query performance and connection-pool behaviour under concurrent load.

### 3. URL Shortener
**Focus:** read-heavy workloads and scaling decisions.
- Design unique short-code generation and URL lookup.
- Add indexes, Redis cache-aside, expiry and analytics.
- Compare offset and keyset pagination for click history.
- Discuss read replicas, cache invalidation and hot keys.

### 4. Payment Processing Service
**Focus:** reliable workflows across database and external services.
- Implement idempotency keys and a durable payment state machine.
- Handle retries, timeouts and duplicate client requests.
- Use a transactional outbox to publish events reliably.
- Explain reconciliation, auditability and failure recovery.

---

## Role-Based Priorities

| Target role | Prioritize | Be ready to demonstrate |
|---|---|---|
| Software Engineer (SDE) | SQL, schema design, indexes, transactions, query optimization | Write SQL, model entities and debug slow or incorrect queries. |
| C++ / Systems Engineer | B+ Trees, storage concepts, transactions, locking, concurrency, RAII and exception safety | Reason about concurrent access and manage database resources safely in C++. |
| Backend Developer | SQL, connection pools, isolation, migrations, ORM, caching, idempotency and outbox | Build reliable APIs that preserve data integrity under retries and concurrent traffic. |
| System Design interviews | Replication, consistency, caching, partitioning, sharding, availability and recovery | Justify architecture choices against access patterns, scale and failure scenarios. |

## Study Checklist

Use this checklist to track your progress through the preparation path.

### Core database skills
- [ ] DBMS fundamentals and relational modelling
- [ ] Normalization and schema design
- [ ] SQL joins, aggregation and subqueries
- [ ] Window functions and CTEs
- [ ] Indexes and B+ Tree fundamentals
- [ ] Query plans and optimization
- [ ] ACID and transaction isolation
- [ ] MVCC, locking and deadlocks
- [ ] WAL, checkpoints and crash recovery

### Backend and distributed-data skills
- [ ] Connection pooling and prepared statements
- [ ] ORM trade-offs and database migrations
- [ ] Idempotency and safe retry design
- [ ] Replication and replica lag
- [ ] Caching and cache invalidation
- [ ] Partitioning and sharding
- [ ] Outbox pattern and message delivery
- [ ] Backup, failover, RPO and RTO

### System-design practice
- [ ] Design an inventory service
- [ ] Design a payment service
- [ ] Design a URL shortener
- [ ] Design a news feed
- [ ] Design a multi-tenant SaaS database
- [ ] Explain a highly available database architecture

---

## Suggested Technical References

Prefer official documentation when studying engine-specific behaviour. PostgreSQL and MySQL differ in defaults and implementation details, so verify the behaviour of the engine you are using.

- [PostgreSQL Documentation](https://www.postgresql.org/docs/current/)
- [PostgreSQL — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL — Indexes](https://www.postgresql.org/docs/current/indexes.html)
- [PostgreSQL — EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [MySQL Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/)
- [MySQL — InnoDB Transaction Isolation](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
- [MySQL — Optimization and Indexes](https://dev.mysql.com/doc/refman/8.4/en/optimization-indexes.html)
- [Redis Documentation](https://redis.io/docs/latest/)
- [MongoDB — Data Modelling](https://www.mongodb.com/docs/manual/data-modeling/)

---

<div align="center">

**Learn the database. Understand the workload. Design for concurrency and failure.**

[Back to top](#database-engineering--interview-preparation)

</div>
