Major topics and subtopics
1. OS fundamentals and architecture
- What is an operating system?
- Kernel vs user space
- OS architecture
- Monolithic vs microkernel
- System calls
- Interrupts and exceptions
- Privileged and non-privileged modes
- OS services
- Kernel architecture
2. Process management
- Process definition
- Process states
- Process Control Block (PCB)
- Process creation and termination
- Process scheduling
- Context switching
- Parent and child processes
- Process isolation
- Inter-process communication
- Pipes, shared memory and message queues
- Signals
3. Thread management
- Process vs thread
- Thread lifecycle
- User-level vs kernel-level threads
- Multithreading
- Thread scheduling
- Thread pools
- Thread-local storage
- Green threads
- Goroutines and runtime scheduling
4. CPU scheduling
- FCFS
- SJF and SRTF
- Round Robin
- Priority scheduling
- Multilevel queue
- Multilevel feedback queue
- Preemptive vs non-preemptive scheduling
- Throughput
- Waiting time
- Turnaround time
- Response time
- CPU utilization
5. Synchronization and concurrency
- Race conditions
- Critical sections
- Mutual exclusion
- Mutex
- Semaphore
- Spinlocks
- Condition variables
- Monitors
- Atomic operations
- Compare-and-swap
- Deadlocks
- Starvation
- Livelocks
- Lock-free programming fundamentals
6. Memory management
- Physical vs virtual memory
- Address translation
- Paging
- Segmentation
- Page tables
- Translation Lookaside Buffer (TLB)
- Page faults
- Demand paging
- Page replacement algorithms
- FIFO, LRU and Optimal
- Memory fragmentation
- Swapping
- Copy-on-write
- Memory-mapped files
- Memory protection
7. File systems and storage I/O
- Files and directories
- File descriptors
- Inodes
- File metadata
- File allocation
- File permissions
- Hard links and symbolic links
- Journaling
- Buffering and caching
- Disk scheduling
- Filesystem caching
8. I/O management
- I/O devices and controllers
- Interrupt-driven I/O
- Polling
- DMA
- Blocking and non-blocking I/O
- Synchronous and asynchronous I/O
- I/O multiplexing
- select, poll and epoll
- Event-driven I/O
9. Linux internals
- Linux kernel architecture
- Process management in Linux
- Linux scheduling
- /proc and /sys
- System call interface
- Signals
- Linux memory management
- cgroups
- Namespaces
- Resource limits
- OOM killer
10. Containers and isolation
- Virtualization fundamentals
- Hypervisors
- Virtual machines
- Containers
- Linux namespaces
- cgroups
- Container resource limits
- Container isolation
- Container networking fundamentals
What you must understand before moving forward
You should be able to:
- Explain the difference between a process and a thread.
- Explain what happens during a context switch.
- Understand how CPU scheduling works.
- Identify and resolve common race conditions.
- Implement synchronization using mutexes and semaphores.
- Explain how virtual memory and paging work.
- Understand page faults and TLB.
- Explain file descriptors and system calls.
- Understand blocking vs non-blocking I/O.
- Explain how Linux runs and manages processes.
- Understand how containers isolate applications.
Practical work:
- Build a process monitor.
- Implement a thread pool.
- Implement producer-consumer.
- Build a bounded worker pool in Go.
- Implement a simple memory allocator.
- Build a TCP server in C/C++.
- Use Linux tools such as top, ps, strace, lsof, vmstat and perf.
Recommended resources
- Operating Systems: Three Easy Pieces — Primary textbook.
- The Linux Programming Interface — Linux system programming.