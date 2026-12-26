Building phases
1. Phase 0 — Requirements and architecture
   Foundation
   Define the engine's behavior before writing matching logic.
   
   Topics:
   - Limit orders and market orders.
   - Bid and ask sides.
   - Price-time priority (FIFO).
   - Partial fills and full fills.
   - Order lifecycle.
   - Matching-engine invariants.
   Deliverable: Requirements document and architecture diagram.
2. Phase 1 — Core order model
   
   Design the fundamental data structures.
   
   Topics:
   - Order structure.
   - Order ID and price representation.
   - Quantity and remaining quantity.
   - Buy/sell side.
   - Order status.
   - Trade structure.
   - Enumerations and type safety in C++.
   Deliverable: Order and Trade models with unit tests.
3. Phase 2 — Limit Order Book
   
   Build the data structure that maintains outstanding orders.
   
   Topics:
   - Bid and ask sides.
   - Price levels.
   - FIFO queues at each price level.
   - Best bid and best ask.
   - Order lookup by ID.
   - Insert and remove operations.
   Possible data structures:
   - std::map
   - std::list
   - std::unordered_map
   Deliverable: A working order book with insertion, cancellation and retrieval.
4. Phase 3 — Matching Engine
   Core milestone
   Implement the actual matching algorithm.
   
   Topics:
   - Price-time priority.
   - Crossing orders.
   - Full execution.
   - Partial execution.
   - Multiple price-level matching.
   - Trade generation.
   - Residual order insertion.
   Deliverable: A deterministic matching engine with comprehensive tests.
5. Phase 4 — Order Management
   
   Implement complete order lifecycle management.
   
   Topics:
   - New order.
   - Cancel order.
   - Modify order.
   - Replace order.
   - Invalid order rejection.
   - Order state transitions.
   - Cancel/modify edge cases.
   Deliverable: Complete order-management interface.
6. Phase 5 — Market Data and Execution Reports
   
   Expose what happens inside the engine.
   
   Topics:
   - Trade reports.
   - Order acknowledgements.
   - Order-book snapshots.
   - Market depth.
   - Best bid and ask.
   - Event generation.
   Deliverable: Market-data and execution-report interface.
7. Phase 6 — Performance Engineering
   Performance focus
   Start optimizing only after correctness is established.
   
   Topics:
   - Benchmarking with Google Benchmark.
   - CPU profiling.
   - Cache locality.
   - Memory allocation overhead.
   - Object pools / memory pools.
   - Branch prediction.
   - Data-oriented design.
   - Container comparisons.
   Deliverable: Benchmark suite and documented optimization results.
8. Phase 7 — Concurrency and Architecture
   
   Introduce concurrency carefully.
   
   Topics:
   - Single-writer architecture.
   - Thread ownership.
   - Producer-consumer model.
   - Lock-free queues where justified.
   - Memory ordering.
   - Atomic operations.
   - Thread synchronization.
   Deliverable: A concurrent order-ingestion and execution architecture while preserving deterministic matching.
9. Phase 8 — Reliability and Recovery
   
   Make the engine resilient.
   
   Topics:
   - Event logging.
   - Write-ahead log.
   - Deterministic replay.
   - State reconstruction.
   - Crash recovery.
   - Input validation.
   - Consistency verification.
   Deliverable: Recoverable matching engine.
10. Phase 9 — Advanced extensions
    
    Extend the engine toward exchange-grade capabilities.
    
    Topics:
    - Market orders.
    - IOC and FOK orders.
    - Stop orders.
    - Multiple instruments.
    - Self-trade prevention.
    - Risk checks.
    - Session management.
    Deliverable: Extended matching engine.