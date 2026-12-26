# Operating Systems — Interview Preparation

> A structured question bank for **Software Engineer**, **C++ / Systems**, **Backend Engineer**, and **Quant / HFT** interviews.

![Questions](https://img.shields.io/badge/Questions-100-2563eb?style=for-the-badge) ![Focus](https://img.shields.io/badge/Focus-OS%20%7C%20Linux%20%7C%20Concurrency-0f766e?style=for-the-badge) ![Quant](https://img.shields.io/badge/Advanced-Quant%20%2F%20HFT-7c3aed?style=for-the-badge)

## Contents

> Click any question to jump to its solution space below.

<details open>
<summary><strong>Core Operating Systems — Q01–Q90</strong></summary>

**A. OS Fundamentals and Kernel Architecture**
- [Q01. What is an Operating System? What problems does it solve, and what are its primary responsibilities?](#q01)
- [Q02. What is the difference between kernel space and user space? Why do we need privilege levels?](#q02)
- [Q03. What is a system call? How is it different from a normal library function?](#q03)
- [Q04. Explain the difference between an interrupt, an exception and a trap. Give practical examples.](#q04)
- [Q05. What happens internally when a program makes a system call? Explain the transition from user mode to kernel mode and back.](#q05)
- [Q06. What are monolithic, microkernel and hybrid kernel architectures? Compare their advantages and disadvantages.](#q06)
- [Q07. What is the difference between a kernel, shell and user-space service?](#q07)
- [Q08. Explain the Linux booting process, starting from BIOS/UEFI to the bootloader, kernel and initialization process.](#q08)
- [Q09. Differentiate between multiprogramming, multitasking, multiprocessing, multithreading and time-sharing.](#q09)
- [Q10. What is a timer interrupt? How does an operating system use it to implement preemptive multitasking?](#q10)

**B. Processes, Threads and Process Management**
- [Q11. What is the difference between a program and a process?](#q11)
- [Q12. Explain the different states of a process and the transitions between them.](#q12)
- [Q13. What is a Process Control Block (PCB)? What information does it contain?](#q13)
- [Q14. What is a context switch? Explain what happens internally during a context switch. Why is it expensive?](#q14)
- [Q15. Differentiate between a process and a thread. What resources are shared and what resources are private?](#q15)
- [Q16. What are user-level and kernel-level threads? Explain the many-to-one, one-to-one and many-to-many threading models.](#q16)
- [Q17. What happens when `fork()` is called in Linux? Explain the parent-child relationship, return values and Copy-on-Write.](#q17)
- [Q18. What is `exec()`? How is it different from `fork()`? What happens to the existing process when `exec()` is successful?](#q18)
- [Q19. What are zombie and orphan processes? How are they handled in Linux?](#q19)
- [Q20. What is Inter-Process Communication (IPC)? Explain pipes, named pipes, message queues, shared memory, sockets and signals. When would you use each?](#q20)
- [Q21. How can two processes communicate using shared memory? What synchronization problems can occur?](#q21)
- [Q22. What is a file descriptor in Linux? How is a file descriptor different from an open file description?](#q22)
- [Q23. What are signals in Linux? Differentiate between synchronous and asynchronous signals. What precautions should be taken inside a signal handler?](#q23)

**C. CPU Scheduling Algorithms**
- [Q24. What is CPU scheduling? Explain the objectives and criteria used to evaluate a scheduling algorithm.](#q24)
- [Q25. Differentiate between preemptive and non-preemptive scheduling. Give examples.](#q25)
- [Q26. Explain FCFS, SJF, SRTF, Round Robin and Priority Scheduling. Compare their advantages and disadvantages.](#q26)
- [Q27. What are waiting time, turnaround time and response time? How do you calculate them for a given scheduling problem?](#q27)
- [Q28. What is starvation in CPU scheduling? How does aging prevent it?](#q28)
- [Q29. What is priority inversion? Explain how priority inheritance can solve it.](#q29)
- [Q30. What is Multilevel Feedback Queue (MLFQ) scheduling? How does it decide which process gets CPU time?](#q30)
- [Q31. How does CPU scheduling work in a multicore system? Explain load balancing and processor affinity.](#q31)
- [Q32. What is real-time scheduling? Differentiate between hard and soft real-time systems. Explain Rate Monotonic and Earliest Deadline First scheduling.](#q32)

**D. Process Synchronization and Concurrency**
- [Q33. What is the difference between concurrency and parallelism?](#q33)
- [Q34. What is a race condition? What is a critical section? Explain the three requirements for a correct critical-section solution.](#q34)
- [Q35. Explain the concepts of atomicity, visibility and ordering in concurrent programming.](#q35)
- [Q36. What is a mutex? How is it different from a semaphore?](#q36)
- [Q37. What is the difference between a binary semaphore and a counting semaphore? Give practical use cases.](#q37)
- [Q38. What is a spinlock? How does it differ from a mutex? When would you prefer one over the other?](#q38)
- [Q39. What is a condition variable? Why should condition-variable waits generally be placed inside a loop rather than an `if` statement?](#q39)
- [Q40. Explain the Producer-Consumer problem. How would you implement a bounded buffer using mutexes and semaphores?](#q40)
- [Q41. Explain the Readers-Writers problem. How can you prevent starvation of readers or writers?](#q41)
- [Q42. What is the Dining Philosophers problem? Explain different strategies for preventing deadlocks in this problem.](#q42)
- [Q43. What is an atomic operation? Explain Compare-and-Swap (CAS). What is the ABA problem?](#q43)
- [Q44. Differentiate between lock-based, lock-free, wait-free and obstruction-free algorithms.](#q44)
- [Q45. What is the C++ memory model? What is a data race, and why can it cause undefined behaviour in C++?](#q45)
- [Q46. Explain acquire-release memory ordering and sequential consistency. What is the difference between `memory_order_relaxed` and `memory_order_seq_cst`?](#q46)
- [Q47. What are memory barriers and memory fences? Why can compiler and CPU instruction reordering create concurrency problems?](#q47)
- [Q48. What is false sharing? How can it affect multithreaded applications, and how would you prevent it?](#q48)
- [Q49. What are lock granularity, lock striping and sharded data structures? Why might multiple smaller locks outperform one global lock?](#q49)

**E. Deadlocks**
- [Q50. What is a deadlock? Explain the four necessary conditions for a deadlock to occur.](#q50)
- [Q51. Differentiate between deadlock, starvation and livelock.](#q51)
- [Q52. Explain deadlock prevention, avoidance, detection and recovery. How are they different?](#q52)
- [Q53. What is the Banker's Algorithm? What is a safe state, and why does it matter?](#q53)
- [Q54. What is a Resource Allocation Graph? How can it help identify a deadlock?](#q54)
- [Q55. Suppose two threads acquire two mutexes in opposite orders. How can this produce a deadlock? How would you debug and fix it in C++?](#q55)

**F. Memory Management and Virtual Memory**
- [Q56. What is virtual memory? Why do modern operating systems use virtual memory instead of allowing programs to access physical memory directly?](#q56)
- [Q57. What is an MMU (Memory Management Unit)? What role does it play in virtual-to-physical address translation?](#q57)
- [Q58. What is paging? Explain pages, frames and page tables.](#q58)
- [Q59. Why do modern operating systems use multilevel page tables instead of a single-level page table?](#q59)
- [Q60. What is a Translation Lookaside Buffer (TLB)? What happens during a TLB hit and a TLB miss?](#q60)
- [Q61. What is a page fault? Explain the steps the OS follows when a page fault occurs. Differentiate between minor and major page faults.](#q61)
- [Q62. What is demand paging? How is it different from swapping?](#q62)
- [Q63. Explain FIFO, LRU, Optimal and Clock page replacement algorithms. What is Belady's anomaly?](#q63)
- [Q64. What is internal and external fragmentation? How can an operating system reduce fragmentation?](#q64)
- [Q65. Differentiate between paging and segmentation.](#q65)
- [Q66. Explain the virtual address space of a process. What are the text, data, BSS, heap and stack segments?](#q66)
- [Q67. Differentiate between stack and heap memory. What happens when a function is called? Where are local variables, function parameters and dynamically allocated objects stored?](#q67)
- [Q68. How do dynamic memory allocation mechanisms work? In Linux, what roles do `malloc()`, `brk()` and `mmap()` play? How do C++ `new` and `delete` relate to them?](#q68)
- [Q69. Explain Copy-on-Write (COW). Why is it useful when creating a child process using `fork()`?](#q69)
- [Q70. What is memory-mapped I/O and what is memory-mapped file access using `mmap()`? Explain shared and private mappings.](#q70)
- [Q71. What is thrashing? Explain the working-set model and how an OS can reduce thrashing.](#q71)
- [Q72. Differentiate between a memory leak, memory fragmentation and memory pressure. What is the OOM Killer in Linux? How would you investigate a process consuming excessive memory?](#q72)

**G. I/O Management, File Systems and Linux Internals**
- [Q73. What is the difference between interrupt-driven I/O, polling and Direct Memory Access (DMA)?](#q73)
- [Q74. Explain blocking, non-blocking and asynchronous I/O. How do they differ in terms of thread behaviour?](#q74)
- [Q75. What is I/O multiplexing? Explain `select()`, `poll()` and `epoll()`. Why is `epoll()` useful for high-concurrency servers?](#q75)
- [Q76. What is the difference between level-triggered and edge-triggered notification in `epoll()`? What mistakes can cause an edge-triggered application to miss events?](#q76)
- [Q77. What happens internally when a process reads or writes a file? Explain the roles of the kernel, system calls, page cache and storage device.](#q77)
- [Q78. What are inodes and directory entries in Linux? How are they related to files and file descriptors?](#q78)
- [Q79. Differentiate between hard links and symbolic links. What happens if the original filename is deleted?](#q79)
- [Q80. What is a journaling file system? What is `fsync()` and why does it matter for data durability?](#q80)
- [Q81. Explain FCFS, SSTF, SCAN and C-SCAN disk scheduling algorithms. Why do traditional disk scheduling techniques have different relevance for SSDs?](#q81)
- [Q82. Compare `mmap()` with normal `read()` and `write()` operations. What are the trade-offs?](#q82)
- [Q83. What is a file descriptor leak? How can it happen in a long-running backend server? What are `close-on-exec` and `FD_CLOEXEC`?](#q83)
- [Q84. What is the Linux `/proc` filesystem? How would you inspect a running process, its memory information, open file descriptors and other runtime details?](#q84)

**H. OS Concepts Applied to Backend Engineering and System Design**
- [Q85. Suppose you are designing an HTTP server. When would you choose a process-per-request, thread-per-request, thread-pool or event-loop architecture? Explain the trade-offs.](#q85)
- [Q86. How would you decide the number of worker threads in a backend server? Should CPU-bound and I/O-bound workloads use the same thread-pool configuration?](#q86)
- [Q87. Suppose your backend server must handle 100,000 simultaneous connections. How would you manage these connections without creating 100,000 threads? Discuss non-blocking sockets, event loops, `epoll()` and backpressure.](#q87)
- [Q88. What is graceful shutdown of a server? How would you handle `SIGTERM`, stop accepting new requests, complete in-flight requests and release resources safely?](#q88)
- [Q89. A production service suddenly experiences high CPU usage, increasing memory consumption and high I/O wait. How would you investigate the problem using Linux tools such as `top`, `ps`, `vmstat`, `iostat`, `pidstat` and `perf`?](#q89)
- [Q90. How do containers isolate processes? Explain Linux namespaces and cgroups. How can CPU limits, memory limits and resource throttling affect a backend application?](#q90)

</details>

<details>
<summary><strong>Quant / HFT / Low-Latency Systems — Q91–Q100</strong></summary>

- [Q91. Explain CPU cache hierarchy (L1, L2, L3 and RAM). Why is accessing RAM significantly slower than accessing CPU cache?](#q91)
- [Q92. What is cache locality? Explain temporal and spatial locality. How can you optimize a C++ program to improve cache locality?](#q92)
- [Q93. What is false sharing? How can cache-line alignment and padding improve multithreaded performance?](#q93)
- [Q94. What is cache coherence? Explain how multiple CPU cores maintain consistency when they access and modify shared memory. What is the MESI protocol?](#q94)
- [Q95. In a latency-sensitive application, when would you choose a mutex, spinlock or atomic operation? Explain the trade-offs under contention.](#q95)
- [Q96. How would you design a lock-free Single Producer Single Consumer (SPSC) ring buffer in C++? Explain atomic operations and acquire-release memory ordering.](#q96)
- [Q97. What is CPU affinity and thread pinning? How can pinning a trading application's threads to specific CPU cores improve performance? What are the disadvantages?](#q97)
- [Q98. What is NUMA (Non-Uniform Memory Access)? Explain local and remote memory access and why NUMA awareness matters in high-performance applications.](#q98)
- [Q99. What causes latency spikes in a low-latency application? Discuss system calls, context switching, page faults, memory allocation, cache misses and scheduler interference. How would you reduce these overheads?](#q99)
- [Q100. Explain interrupt-driven networking, busy polling, NAPI and kernel-bypass networking. What are the trade-offs between CPU utilization, throughput and latency?](#q100)

</details>

---

## Core Operating Systems

### A. OS Fundamentals and Kernel Architecture

<a id="q01"></a>
#### Q01. What is an Operating System? What problems does it solve, and what are its primary responsibilities?

**Solution:**


---

<a id="q02"></a>
#### Q02. What is the difference between kernel space and user space? Why do we need privilege levels?

**Solution:**


---

<a id="q03"></a>
#### Q03. What is a system call? How is it different from a normal library function?

**Solution:**


---

<a id="q04"></a>
#### Q04. Explain the difference between an interrupt, an exception and a trap. Give practical examples.

**Solution:**


---

<a id="q05"></a>
#### Q05. What happens internally when a program makes a system call? Explain the transition from user mode to kernel mode and back.

**Solution:**


---

<a id="q06"></a>
#### Q06. What are monolithic, microkernel and hybrid kernel architectures? Compare their advantages and disadvantages.

**Solution:**


---

<a id="q07"></a>
#### Q07. What is the difference between a kernel, shell and user-space service?

**Solution:**


---

<a id="q08"></a>
#### Q08. Explain the Linux booting process, starting from BIOS/UEFI to the bootloader, kernel and initialization process.

**Solution:**


---

<a id="q09"></a>
#### Q09. Differentiate between multiprogramming, multitasking, multiprocessing, multithreading and time-sharing.

**Solution:**


---

<a id="q10"></a>
#### Q10. What is a timer interrupt? How does an operating system use it to implement preemptive multitasking?

**Solution:**


---


### B. Processes, Threads and Process Management

<a id="q11"></a>
#### Q11. What is the difference between a program and a process?

**Solution:**


---

<a id="q12"></a>
#### Q12. Explain the different states of a process and the transitions between them.

**Solution:**


---

<a id="q13"></a>
#### Q13. What is a Process Control Block (PCB)? What information does it contain?

**Solution:**


---

<a id="q14"></a>
#### Q14. What is a context switch? Explain what happens internally during a context switch. Why is it expensive?

**Solution:**


---

<a id="q15"></a>
#### Q15. Differentiate between a process and a thread. What resources are shared and what resources are private?

**Solution:**


---

<a id="q16"></a>
#### Q16. What are user-level and kernel-level threads? Explain the many-to-one, one-to-one and many-to-many threading models.

**Solution:**


---

<a id="q17"></a>
#### Q17. What happens when `fork()` is called in Linux? Explain the parent-child relationship, return values and Copy-on-Write.

**Solution:**


---

<a id="q18"></a>
#### Q18. What is `exec()`? How is it different from `fork()`? What happens to the existing process when `exec()` is successful?

**Solution:**


---

<a id="q19"></a>
#### Q19. What are zombie and orphan processes? How are they handled in Linux?

**Solution:**


---

<a id="q20"></a>
#### Q20. What is Inter-Process Communication (IPC)? Explain pipes, named pipes, message queues, shared memory, sockets and signals. When would you use each?

**Solution:**


---

<a id="q21"></a>
#### Q21. How can two processes communicate using shared memory? What synchronization problems can occur?

**Solution:**


---

<a id="q22"></a>
#### Q22. What is a file descriptor in Linux? How is a file descriptor different from an open file description?

**Solution:**


---

<a id="q23"></a>
#### Q23. What are signals in Linux? Differentiate between synchronous and asynchronous signals. What precautions should be taken inside a signal handler?

**Solution:**


---


### C. CPU Scheduling Algorithms

<a id="q24"></a>
#### Q24. What is CPU scheduling? Explain the objectives and criteria used to evaluate a scheduling algorithm.

**Solution:**


---

<a id="q25"></a>
#### Q25. Differentiate between preemptive and non-preemptive scheduling. Give examples.

**Solution:**


---

<a id="q26"></a>
#### Q26. Explain FCFS, SJF, SRTF, Round Robin and Priority Scheduling. Compare their advantages and disadvantages.

**Solution:**


---

<a id="q27"></a>
#### Q27. What are waiting time, turnaround time and response time? How do you calculate them for a given scheduling problem?

**Solution:**


---

<a id="q28"></a>
#### Q28. What is starvation in CPU scheduling? How does aging prevent it?

**Solution:**


---

<a id="q29"></a>
#### Q29. What is priority inversion? Explain how priority inheritance can solve it.

**Solution:**


---

<a id="q30"></a>
#### Q30. What is Multilevel Feedback Queue (MLFQ) scheduling? How does it decide which process gets CPU time?

**Solution:**


---

<a id="q31"></a>
#### Q31. How does CPU scheduling work in a multicore system? Explain load balancing and processor affinity.

**Solution:**


---

<a id="q32"></a>
#### Q32. What is real-time scheduling? Differentiate between hard and soft real-time systems. Explain Rate Monotonic and Earliest Deadline First scheduling.

**Solution:**


---


### D. Process Synchronization and Concurrency

<a id="q33"></a>
#### Q33. What is the difference between concurrency and parallelism?

**Solution:**


---

<a id="q34"></a>
#### Q34. What is a race condition? What is a critical section? Explain the three requirements for a correct critical-section solution.

**Solution:**


---

<a id="q35"></a>
#### Q35. Explain the concepts of atomicity, visibility and ordering in concurrent programming.

**Solution:**


---

<a id="q36"></a>
#### Q36. What is a mutex? How is it different from a semaphore?

**Solution:**


---

<a id="q37"></a>
#### Q37. What is the difference between a binary semaphore and a counting semaphore? Give practical use cases.

**Solution:**


---

<a id="q38"></a>
#### Q38. What is a spinlock? How does it differ from a mutex? When would you prefer one over the other?

**Solution:**


---

<a id="q39"></a>
#### Q39. What is a condition variable? Why should condition-variable waits generally be placed inside a loop rather than an `if` statement?

**Solution:**


---

<a id="q40"></a>
#### Q40. Explain the Producer-Consumer problem. How would you implement a bounded buffer using mutexes and semaphores?

**Solution:**


---

<a id="q41"></a>
#### Q41. Explain the Readers-Writers problem. How can you prevent starvation of readers or writers?

**Solution:**


---

<a id="q42"></a>
#### Q42. What is the Dining Philosophers problem? Explain different strategies for preventing deadlocks in this problem.

**Solution:**


---

<a id="q43"></a>
#### Q43. What is an atomic operation? Explain Compare-and-Swap (CAS). What is the ABA problem?

**Solution:**


---

<a id="q44"></a>
#### Q44. Differentiate between lock-based, lock-free, wait-free and obstruction-free algorithms.

**Solution:**


---

<a id="q45"></a>
#### Q45. What is the C++ memory model? What is a data race, and why can it cause undefined behaviour in C++?

**Solution:**


---

<a id="q46"></a>
#### Q46. Explain acquire-release memory ordering and sequential consistency. What is the difference between `memory_order_relaxed` and `memory_order_seq_cst`?

**Solution:**


---

<a id="q47"></a>
#### Q47. What are memory barriers and memory fences? Why can compiler and CPU instruction reordering create concurrency problems?

**Solution:**


---

<a id="q48"></a>
#### Q48. What is false sharing? How can it affect multithreaded applications, and how would you prevent it?

**Solution:**


---

<a id="q49"></a>
#### Q49. What are lock granularity, lock striping and sharded data structures? Why might multiple smaller locks outperform one global lock?

**Solution:**


---


### E. Deadlocks

<a id="q50"></a>
#### Q50. What is a deadlock? Explain the four necessary conditions for a deadlock to occur.

**Solution:**


---

<a id="q51"></a>
#### Q51. Differentiate between deadlock, starvation and livelock.

**Solution:**


---

<a id="q52"></a>
#### Q52. Explain deadlock prevention, avoidance, detection and recovery. How are they different?

**Solution:**


---

<a id="q53"></a>
#### Q53. What is the Banker's Algorithm? What is a safe state, and why does it matter?

**Solution:**


---

<a id="q54"></a>
#### Q54. What is a Resource Allocation Graph? How can it help identify a deadlock?

**Solution:**


---

<a id="q55"></a>
#### Q55. Suppose two threads acquire two mutexes in opposite orders. How can this produce a deadlock? How would you debug and fix it in C++?

**Solution:**


---


### F. Memory Management and Virtual Memory

<a id="q56"></a>
#### Q56. What is virtual memory? Why do modern operating systems use virtual memory instead of allowing programs to access physical memory directly?

**Solution:**


---

<a id="q57"></a>
#### Q57. What is an MMU (Memory Management Unit)? What role does it play in virtual-to-physical address translation?

**Solution:**


---

<a id="q58"></a>
#### Q58. What is paging? Explain pages, frames and page tables.

**Solution:**


---

<a id="q59"></a>
#### Q59. Why do modern operating systems use multilevel page tables instead of a single-level page table?

**Solution:**


---

<a id="q60"></a>
#### Q60. What is a Translation Lookaside Buffer (TLB)? What happens during a TLB hit and a TLB miss?

**Solution:**


---

<a id="q61"></a>
#### Q61. What is a page fault? Explain the steps the OS follows when a page fault occurs. Differentiate between minor and major page faults.

**Solution:**


---

<a id="q62"></a>
#### Q62. What is demand paging? How is it different from swapping?

**Solution:**


---

<a id="q63"></a>
#### Q63. Explain FIFO, LRU, Optimal and Clock page replacement algorithms. What is Belady's anomaly?

**Solution:**


---

<a id="q64"></a>
#### Q64. What is internal and external fragmentation? How can an operating system reduce fragmentation?

**Solution:**


---

<a id="q65"></a>
#### Q65. Differentiate between paging and segmentation.

**Solution:**


---

<a id="q66"></a>
#### Q66. Explain the virtual address space of a process. What are the text, data, BSS, heap and stack segments?

**Solution:**


---

<a id="q67"></a>
#### Q67. Differentiate between stack and heap memory. What happens when a function is called? Where are local variables, function parameters and dynamically allocated objects stored?

**Solution:**


---

<a id="q68"></a>
#### Q68. How do dynamic memory allocation mechanisms work? In Linux, what roles do `malloc()`, `brk()` and `mmap()` play? How do C++ `new` and `delete` relate to them?

**Solution:**


---

<a id="q69"></a>
#### Q69. Explain Copy-on-Write (COW). Why is it useful when creating a child process using `fork()`?

**Solution:**


---

<a id="q70"></a>
#### Q70. What is memory-mapped I/O and what is memory-mapped file access using `mmap()`? Explain shared and private mappings.

**Solution:**


---

<a id="q71"></a>
#### Q71. What is thrashing? Explain the working-set model and how an OS can reduce thrashing.

**Solution:**


---

<a id="q72"></a>
#### Q72. Differentiate between a memory leak, memory fragmentation and memory pressure. What is the OOM Killer in Linux? How would you investigate a process consuming excessive memory?

**Solution:**


---


### G. I/O Management, File Systems and Linux Internals

<a id="q73"></a>
#### Q73. What is the difference between interrupt-driven I/O, polling and Direct Memory Access (DMA)?

**Solution:**


---

<a id="q74"></a>
#### Q74. Explain blocking, non-blocking and asynchronous I/O. How do they differ in terms of thread behaviour?

**Solution:**


---

<a id="q75"></a>
#### Q75. What is I/O multiplexing? Explain `select()`, `poll()` and `epoll()`. Why is `epoll()` useful for high-concurrency servers?

**Solution:**


---

<a id="q76"></a>
#### Q76. What is the difference between level-triggered and edge-triggered notification in `epoll()`? What mistakes can cause an edge-triggered application to miss events?

**Solution:**


---

<a id="q77"></a>
#### Q77. What happens internally when a process reads or writes a file? Explain the roles of the kernel, system calls, page cache and storage device.

**Solution:**


---

<a id="q78"></a>
#### Q78. What are inodes and directory entries in Linux? How are they related to files and file descriptors?

**Solution:**


---

<a id="q79"></a>
#### Q79. Differentiate between hard links and symbolic links. What happens if the original filename is deleted?

**Solution:**


---

<a id="q80"></a>
#### Q80. What is a journaling file system? What is `fsync()` and why does it matter for data durability?

**Solution:**


---

<a id="q81"></a>
#### Q81. Explain FCFS, SSTF, SCAN and C-SCAN disk scheduling algorithms. Why do traditional disk scheduling techniques have different relevance for SSDs?

**Solution:**


---

<a id="q82"></a>
#### Q82. Compare `mmap()` with normal `read()` and `write()` operations. What are the trade-offs?

**Solution:**


---

<a id="q83"></a>
#### Q83. What is a file descriptor leak? How can it happen in a long-running backend server? What are `close-on-exec` and `FD_CLOEXEC`?

**Solution:**


---

<a id="q84"></a>
#### Q84. What is the Linux `/proc` filesystem? How would you inspect a running process, its memory information, open file descriptors and other runtime details?

**Solution:**


---


### H. OS Concepts Applied to Backend Engineering and System Design

<a id="q85"></a>
#### Q85. Suppose you are designing an HTTP server. When would you choose a process-per-request, thread-per-request, thread-pool or event-loop architecture? Explain the trade-offs.

**Solution:**


---

<a id="q86"></a>
#### Q86. How would you decide the number of worker threads in a backend server? Should CPU-bound and I/O-bound workloads use the same thread-pool configuration?

**Solution:**


---

<a id="q87"></a>
#### Q87. Suppose your backend server must handle 100,000 simultaneous connections. How would you manage these connections without creating 100,000 threads? Discuss non-blocking sockets, event loops, `epoll()` and backpressure.

**Solution:**


---

<a id="q88"></a>
#### Q88. What is graceful shutdown of a server? How would you handle `SIGTERM`, stop accepting new requests, complete in-flight requests and release resources safely?

**Solution:**


---

<a id="q89"></a>
#### Q89. A production service suddenly experiences high CPU usage, increasing memory consumption and high I/O wait. How would you investigate the problem using Linux tools such as `top`, `ps`, `vmstat`, `iostat`, `pidstat` and `perf`?

**Solution:**


---

<a id="q90"></a>
#### Q90. How do containers isolate processes? Explain Linux namespaces and cgroups. How can CPU limits, memory limits and resource throttling affect a backend application?

**Solution:**


---


---

## Quantitative Developer / HFT / Low-Latency Systems

<a id="q91"></a>
#### Q91. Explain CPU cache hierarchy (L1, L2, L3 and RAM). Why is accessing RAM significantly slower than accessing CPU cache?

**Solution:**


---

<a id="q92"></a>
#### Q92. What is cache locality? Explain temporal and spatial locality. How can you optimize a C++ program to improve cache locality?

**Solution:**


---

<a id="q93"></a>
#### Q93. What is false sharing? How can cache-line alignment and padding improve multithreaded performance?

**Solution:**


---

<a id="q94"></a>
#### Q94. What is cache coherence? Explain how multiple CPU cores maintain consistency when they access and modify shared memory. What is the MESI protocol?

**Solution:**


---

<a id="q95"></a>
#### Q95. In a latency-sensitive application, when would you choose a mutex, spinlock or atomic operation? Explain the trade-offs under contention.

**Solution:**


---

<a id="q96"></a>
#### Q96. How would you design a lock-free Single Producer Single Consumer (SPSC) ring buffer in C++? Explain atomic operations and acquire-release memory ordering.

**Solution:**


---

<a id="q97"></a>
#### Q97. What is CPU affinity and thread pinning? How can pinning a trading application's threads to specific CPU cores improve performance? What are the disadvantages?

**Solution:**


---

<a id="q98"></a>
#### Q98. What is NUMA (Non-Uniform Memory Access)? Explain local and remote memory access and why NUMA awareness matters in high-performance applications.

**Solution:**


---

<a id="q99"></a>
#### Q99. What causes latency spikes in a low-latency application? Discuss system calls, context switching, page faults, memory allocation, cache misses and scheduler interference. How would you reduce these overheads?

**Solution:**


---

<a id="q100"></a>
#### Q100. Explain interrupt-driven networking, busy polling, NAPI and kernel-bypass networking. What are the trade-offs between CPU utilization, throughput and latency?

**Solution:**


---

## How to use this README

- Select a question from the **Contents** index to jump directly to it.
- Write your explanation under **Solution** for each question.
- Try to explain the concept, its internal working, trade-offs, and a practical example before checking notes.

---

*Keep this file as your running OS interview-preparation notebook.*