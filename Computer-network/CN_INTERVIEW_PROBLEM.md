# Computer Networks — Interview Questions

> 100 questions for Software Engineer (SDE), C++ / Systems Engineer and Backend Developer interviews.

## Table of Contents

### A. Networking Fundamentals, OSI, Ethernet and IP
- [1. Explain the OSI model. What are its seven layers, their responsibilities and examples of protocols at each layer?](#question-1)
- [2. Explain the TCP/IP model. How does it differ from the OSI model? Map the OSI layers to TCP/IP.](#question-2)
- [3. What is encapsulation and decapsulation? Explain how data travels down the networking stack and back up again.](#question-3)
- [4. What is the difference between a MAC address, an IP address and a port number? Why do we need all three?](#question-4)
- [5. What is the difference between a hub, switch, router and gateway? At which layers do they primarily operate?](#question-5)
- [6. What is ARP? Explain how a machine discovers the MAC address corresponding to an IP address on its local network.](#question-6)
- [7. How does communication work between two computers on different networks? What happens to the source and destination MAC addresses at each router hop?](#question-7)
- [8. What is a VLAN? Why would an organisation divide a physical network into multiple logical networks?](#question-8)
- [9. Differentiate public IP, private IP, loopback IP and link-local IP addresses.](#question-9)
- [10. Explain unicast, broadcast, multicast and anycast communication with real-world examples.](#question-10)
- [11. What are MTU and MSS? How are they different? What happens when a packet exceeds the supported MTU?](#question-11)
- [12. What is the difference between IPv4 and IPv6? Why was IPv6 introduced, and what are its important features?](#question-12)

### B. IP Addressing, Subnetting and Routing
- [13. What is subnetting? Given an IP address and CIDR prefix, how would you calculate the network address, broadcast address and usable host range?](#question-13)
- [14. What is a default gateway? What happens when a computer has an incorrect default gateway?](#question-14)
- [15. What is a routing table? How does a router decide where to forward an incoming IP packet? Explain longest-prefix matching.](#question-15)
- [16. Differentiate static and dynamic routing. What are OSPF and BGP, and where are they used?](#question-16)
- [17. What is ICMP? How do `ping` and `traceroute` use it? Can ping fail even when a server is reachable?](#question-17)
- [18. What is NAT? Explain NAT versus PAT and how multiple devices can access the internet using one public IP address?](#question-18)
- [19. What is TCP and what is UDP? Explain their differences, advantages, disadvantages and real-world use cases.](#question-19)
- [20. Explain the TCP three-way handshake with a diagram. What happens during SYN, SYN-ACK and ACK?](#question-20)
- [21. Why does TCP use a three-way handshake instead of a two-way handshake?](#question-21)
- [22. How does TCP guarantee reliable and ordered delivery? Explain sequence numbers, acknowledgements and retransmissions.](#question-22)
- [23. What happens when a TCP packet is lost? Explain retransmission timeout, duplicate ACKs and fast retransmission.](#question-23)
- [24. What is flow control in TCP? Why does a receiver advertise a window?](#question-24)
- [25. What is congestion control? Why is it necessary even when the receiver can process data quickly?](#question-25)
- [26. What is the difference between the congestion window (cwnd) and receiver window (rwnd)?](#question-26)
- [27. Explain TCP slow start, congestion avoidance, fast retransmit and fast recovery.](#question-27)
- [28. Explain TCP connection termination. Why is a four-way termination commonly used?](#question-28)
- [29. What is TIME_WAIT in TCP? Why does it exist, and why can a connection remain in this state after closing?](#question-29)
- [30. What is the difference between FIN and RST? Under what circumstances does a connection close gracefully versus reset abruptly?](#question-30)
- [31. Is TCP message-oriented or byte-stream-oriented? Why can one `send()` call correspond to multiple `recv()` calls?](#question-31)
- [32. What are partial reads and partial writes in TCP? How should an application handle them?](#question-32)
- [33. What is Head-of-Line blocking in TCP? How can packet loss affect multiple requests sharing a connection?](#question-33)
- [34. What is the Nagle algorithm? What is delayed ACK? How can their interaction affect latency?](#question-34)
- [35. What are TCP keepalive and HTTP persistent connections? Are they the same thing?](#question-35)
- [36. What is a SYN flood attack? How can a TCP server protect itself using backlog management and SYN cookies?](#question-36)
- [37. UDP does not guarantee delivery or ordering. How would you build reliability at the application layer over UDP?](#question-37)
- [38. What happens when a TCP receiver's buffer becomes full? Explain the zero-window mechanism and its effect on the sender?](#question-38)
- [39. What is DNS? Explain the complete DNS resolution process when a user enters `google.com` into a browser.](#question-39)
- [40. What is the difference between recursive and iterative DNS queries? Explain root, TLD and authoritative DNS servers.](#question-40)
- [41. Explain important DNS record types: A, AAAA, CNAME, MX, TXT, NS and PTR.](#question-41)
- [42. What is DNS TTL? How does DNS caching work? Why might a DNS change not become visible immediately everywhere?](#question-42)
- [43. Why does DNS commonly use UDP? Under what circumstances does it use TCP? What are DoH and DoT?](#question-43)
- [44. What is DHCP? Explain the DORA process: Discover, Offer, Request and Acknowledge.](#question-44)

### E. HTTP, HTTPS and Backend Communication
- [45. What is HTTP? Explain the request-response architecture. Why is HTTP considered stateless?](#question-45)
- [46. Explain the structure of an HTTP request and response. What are the request line, headers, body and status line?](#question-46)
- [47. Explain GET, POST, PUT, PATCH, DELETE, HEAD and OPTIONS. What do safe and idempotent HTTP methods mean?](#question-47)
- [48. What is the difference between POST, PUT and PATCH? Give examples of when you would use each.](#question-48)
- [49. Explain HTTP status-code categories: 1xx, 2xx, 3xx, 4xx and 5xx. Give important examples.](#question-49)
- [50. What is the difference between 401 Unauthorized and 403 Forbidden?](#question-50)
- [51. What are HTTP headers? Explain Host, Content-Type, Accept, Authorization, Cache-Control and Content-Length.](#question-51)
- [52. What are cookies? How do cookies, server-side sessions and JWT-based authentication differ?](#question-52)
- [53. What is the difference between HTTP and HTTPS? What additional security does HTTPS provide?](#question-53)
- [54. What are persistent HTTP connections? How does HTTP keep-alive reduce the overhead of repeated requests?](#question-54)
- [55. Explain the differences between HTTP/1.1 and HTTP/2. What are binary framing, multiplexing and header compression?](#question-55)
- [56. What is HTTP/2 Head-of-Line blocking? How is it different from HTTP/1.1 and TCP-level Head-of-Line blocking?](#question-56)
- [57. What is HTTP/3? Why does it use QUIC over UDP instead of the traditional TCP transport used by HTTP/1.1 and HTTP/2?](#question-57)
- [58. Explain everything that happens from the moment a user enters a URL in a browser until the page is displayed.](#question-58)
- [59. What is CORS? Why do browsers send preflight OPTIONS requests?](#question-59)
- [60. What is the difference between WebSockets, Server-Sent Events (SSE), long polling and ordinary polling?](#question-60)
- [61. What is the difference between Content-Length and chunked transfer encoding? How would you stream a large HTTP response?](#question-61)
- [62. What is HTTP caching? Explain Cache-Control, ETag, If-None-Match and the 304 Not Modified response.](#question-62)
- [63. What is the difference between an HTTP request timeout and a TCP connection timeout?](#question-63)
- [64. What happens when an API returns a 502, 503 or 504 error? What might these errors indicate about the backend infrastructure?](#question-64)
- [65. How would you investigate an API that works locally but fails when called from a browser hosted on a different origin?](#question-65)
- [66. Explain the TLS handshake. How do a client and server establish a secure connection?](#question-66)
- [67. What is the difference between symmetric and asymmetric encryption? Why does TLS use both?](#question-67)
- [68. What is an SSL/TLS certificate? Explain certificate authorities, certificate chains, hostname validation and certificate expiration.](#question-68)
- [69. What is SNI (Server Name Indication)? Why is it useful when one server hosts multiple HTTPS websites?](#question-69)
- [70. What are the differences between TLS 1.2 and TLS 1.3?](#question-70)
- [71. What is mutual TLS (mTLS)? How is it different from ordinary TLS?](#question-71)
- [72. What is TLS termination? Why might a load balancer or reverse proxy terminate TLS?](#question-72)
- [73. An HTTPS connection fails with a certificate verification error. What could be the causes, and how would you debug them?](#question-73)
- [74. What is the difference between a stateful and stateless firewall? How does a firewall affect communication between two services?](#question-74)

### G. C++ Networking, Linux Sockets and Systems Programming
- [75. How would you implement a simple TCP echo server and client in C++? Explain the complete flow from socket creation to closing the connection.](#question-75)
- [76. Explain the socket programming functions `socket()`, `bind()`, `listen()`, `accept()` and `connect()`. What does each function do?](#question-76)
- [77. When a server calls `accept()`, does it get the same socket descriptor or a new one? Why does the server need separate listening and connected sockets?](#question-77)
- [78. What do `send()`, `recv()`, `read()` and `write()` return? How should you handle partial sends, partial reads, errors and peer disconnection?](#question-78)
- [79. TCP does not preserve message boundaries. How would you implement message framing in a TCP-based application? Explain length-prefix and delimiter-based framing.](#question-79)
- [80. What is the difference between blocking and non-blocking sockets? When would you use each?](#question-80)
- [81. What are `select()`, `poll()` and `epoll()`? Compare them and explain why `epoll` is commonly used in high-concurrency Linux servers?](#question-81)
- [82. What is the difference between level-triggered and edge-triggered I/O notification in `epoll`?](#question-82)
- [83. How would you handle thousands of simultaneous client connections in a C++ server? Compare thread-per-connection, thread pools and event-driven architecture.](#question-83)
- [84. How would you use RAII and C++ resource ownership to manage socket file descriptors safely?](#question-84)
- [85. What is the difference between `close()` and `shutdown()`? What is a TCP half-close?](#question-85)
- [86. What is network byte order? Explain big-endian versus little-endian and functions such as `htons()`, `htonl()`, `ntohs()` and `ntohl()`.](#question-86)
- [87. What causes `EADDRINUSE` when binding a socket? What are `SO_REUSEADDR` and `SO_REUSEPORT`?](#question-87)
- [88. Which Linux commands and tools would you use to debug networking problems? Explain `ping`, `traceroute`, `ss`, `dig`, `curl`, `tcpdump` and Wireshark.](#question-88)
- [89. A TCP server accepts a client connection successfully, but the client never receives a response. How would you debug the problem systematically?](#question-89)

### H. Backend Networking and System Design Foundations
- [90. What is the difference between a forward proxy, reverse proxy and API gateway? Why would a backend architecture use each of them?](#question-90)
- [91. What is the difference between Layer 4 and Layer 7 load balancing? How does each decide where to route traffic?](#question-91)
- [92. Explain load-balancing algorithms such as round robin, least connections and consistent hashing. What are health checks and sticky sessions?](#question-92)
- [93. What is connection pooling? Why should a backend application reuse outbound HTTP connections instead of creating a new TCP connection for every request?](#question-93)
- [94. What are connection timeouts, read timeouts, write timeouts and request deadlines? Why should a backend service configure them correctly?](#question-94)
- [95. What is exponential backoff with jitter? When should a client retry a failed HTTP request, and how can retries create duplicate operations?](#question-95)
- [96. What is a circuit breaker pattern? How is it different from retries and bulkheading? How does it prevent cascading failures?](#question-96)
- [97. What is a CDN? How does it reduce latency, distribute traffic and cache static content closer to users?](#question-97)
- [98. Your backend API suddenly becomes slow. How would you identify whether the bottleneck is DNS resolution, TCP connection establishment, TLS negotiation, server processing or a downstream service?](#question-98)
- [99. How would you design large file uploads and downloads in a backend application without loading the entire file into server memory? Explain streaming, backpressure, timeouts and connection handling.](#question-99)
- [100. Design reliable service-to-service communication between three backend services. Explain service discovery, load balancing, TLS, connection pooling, timeout budgets, retries, health checks and monitoring.](#question-100)

---

## Questions & Solutions

## A. Networking Fundamentals, OSI, Ethernet and IP

<a id="question-1"></a>
### 1. Explain the OSI model. What are its seven layers, their responsibilities and examples of protocols at each layer?

**Solution:**

<!-- Write your solution here -->


<a id="question-2"></a>
### 2. Explain the TCP/IP model. How does it differ from the OSI model? Map the OSI layers to TCP/IP.

**Solution:**

<!-- Write your solution here -->


<a id="question-3"></a>
### 3. What is encapsulation and decapsulation? Explain how data travels down the networking stack and back up again.

**Solution:**

<!-- Write your solution here -->


<a id="question-4"></a>
### 4. What is the difference between a MAC address, an IP address and a port number? Why do we need all three?

**Solution:**

<!-- Write your solution here -->


<a id="question-5"></a>
### 5. What is the difference between a hub, switch, router and gateway? At which layers do they primarily operate?

**Solution:**

<!-- Write your solution here -->


<a id="question-6"></a>
### 6. What is ARP? Explain how a machine discovers the MAC address corresponding to an IP address on its local network.

**Solution:**

<!-- Write your solution here -->


<a id="question-7"></a>
### 7. How does communication work between two computers on different networks? What happens to the source and destination MAC addresses at each router hop?

**Solution:**

<!-- Write your solution here -->


<a id="question-8"></a>
### 8. What is a VLAN? Why would an organisation divide a physical network into multiple logical networks?

**Solution:**

<!-- Write your solution here -->


<a id="question-9"></a>
### 9. Differentiate public IP, private IP, loopback IP and link-local IP addresses.

**Solution:**

<!-- Write your solution here -->


<a id="question-10"></a>
### 10. Explain unicast, broadcast, multicast and anycast communication with real-world examples.

**Solution:**

<!-- Write your solution here -->


<a id="question-11"></a>
### 11. What are MTU and MSS? How are they different? What happens when a packet exceeds the supported MTU?

**Solution:**

<!-- Write your solution here -->


<a id="question-12"></a>
### 12. What is the difference between IPv4 and IPv6? Why was IPv6 introduced, and what are its important features?

**Solution:**

<!-- Write your solution here -->


---

## B. IP Addressing, Subnetting and Routing

<a id="question-13"></a>
### 13. What is subnetting? Given an IP address and CIDR prefix, how would you calculate the network address, broadcast address and usable host range?

**Solution:**

<!-- Write your solution here -->


<a id="question-14"></a>
### 14. What is a default gateway? What happens when a computer has an incorrect default gateway?

**Solution:**

<!-- Write your solution here -->


<a id="question-15"></a>
### 15. What is a routing table? How does a router decide where to forward an incoming IP packet? Explain longest-prefix matching.

**Solution:**

<!-- Write your solution here -->


<a id="question-16"></a>
### 16. Differentiate static and dynamic routing. What are OSPF and BGP, and where are they used?

**Solution:**

<!-- Write your solution here -->


<a id="question-17"></a>
### 17. What is ICMP? How do `ping` and `traceroute` use it? Can ping fail even when a server is reachable?

**Solution:**

<!-- Write your solution here -->


<a id="question-18"></a>
### 18. What is NAT? Explain NAT versus PAT and how multiple devices can access the internet using one public IP address?

**Solution:**

<!-- Write your solution here -->


<a id="question-19"></a>
### 19. What is TCP and what is UDP? Explain their differences, advantages, disadvantages and real-world use cases.

**Solution:**

<!-- Write your solution here -->


<a id="question-20"></a>
### 20. Explain the TCP three-way handshake with a diagram. What happens during SYN, SYN-ACK and ACK?

**Solution:**

<!-- Write your solution here -->


<a id="question-21"></a>
### 21. Why does TCP use a three-way handshake instead of a two-way handshake?

**Solution:**

<!-- Write your solution here -->


<a id="question-22"></a>
### 22. How does TCP guarantee reliable and ordered delivery? Explain sequence numbers, acknowledgements and retransmissions.

**Solution:**

<!-- Write your solution here -->


<a id="question-23"></a>
### 23. What happens when a TCP packet is lost? Explain retransmission timeout, duplicate ACKs and fast retransmission.

**Solution:**

<!-- Write your solution here -->


<a id="question-24"></a>
### 24. What is flow control in TCP? Why does a receiver advertise a window?

**Solution:**

<!-- Write your solution here -->


<a id="question-25"></a>
### 25. What is congestion control? Why is it necessary even when the receiver can process data quickly?

**Solution:**

<!-- Write your solution here -->


<a id="question-26"></a>
### 26. What is the difference between the congestion window (cwnd) and receiver window (rwnd)?

**Solution:**

<!-- Write your solution here -->


<a id="question-27"></a>
### 27. Explain TCP slow start, congestion avoidance, fast retransmit and fast recovery.

**Solution:**

<!-- Write your solution here -->


<a id="question-28"></a>
### 28. Explain TCP connection termination. Why is a four-way termination commonly used?

**Solution:**

<!-- Write your solution here -->


<a id="question-29"></a>
### 29. What is TIME_WAIT in TCP? Why does it exist, and why can a connection remain in this state after closing?

**Solution:**

<!-- Write your solution here -->


<a id="question-30"></a>
### 30. What is the difference between FIN and RST? Under what circumstances does a connection close gracefully versus reset abruptly?

**Solution:**

<!-- Write your solution here -->


<a id="question-31"></a>
### 31. Is TCP message-oriented or byte-stream-oriented? Why can one `send()` call correspond to multiple `recv()` calls?

**Solution:**

<!-- Write your solution here -->


<a id="question-32"></a>
### 32. What are partial reads and partial writes in TCP? How should an application handle them?

**Solution:**

<!-- Write your solution here -->


<a id="question-33"></a>
### 33. What is Head-of-Line blocking in TCP? How can packet loss affect multiple requests sharing a connection?

**Solution:**

<!-- Write your solution here -->


<a id="question-34"></a>
### 34. What is the Nagle algorithm? What is delayed ACK? How can their interaction affect latency?

**Solution:**

<!-- Write your solution here -->


<a id="question-35"></a>
### 35. What are TCP keepalive and HTTP persistent connections? Are they the same thing?

**Solution:**

<!-- Write your solution here -->


<a id="question-36"></a>
### 36. What is a SYN flood attack? How can a TCP server protect itself using backlog management and SYN cookies?

**Solution:**

<!-- Write your solution here -->


<a id="question-37"></a>
### 37. UDP does not guarantee delivery or ordering. How would you build reliability at the application layer over UDP?

**Solution:**

<!-- Write your solution here -->


<a id="question-38"></a>
### 38. What happens when a TCP receiver's buffer becomes full? Explain the zero-window mechanism and its effect on the sender?

**Solution:**

<!-- Write your solution here -->


<a id="question-39"></a>
### 39. What is DNS? Explain the complete DNS resolution process when a user enters `google.com` into a browser.

**Solution:**

<!-- Write your solution here -->


<a id="question-40"></a>
### 40. What is the difference between recursive and iterative DNS queries? Explain root, TLD and authoritative DNS servers.

**Solution:**

<!-- Write your solution here -->


<a id="question-41"></a>
### 41. Explain important DNS record types: A, AAAA, CNAME, MX, TXT, NS and PTR.

**Solution:**

<!-- Write your solution here -->


<a id="question-42"></a>
### 42. What is DNS TTL? How does DNS caching work? Why might a DNS change not become visible immediately everywhere?

**Solution:**

<!-- Write your solution here -->


<a id="question-43"></a>
### 43. Why does DNS commonly use UDP? Under what circumstances does it use TCP? What are DoH and DoT?

**Solution:**

<!-- Write your solution here -->


<a id="question-44"></a>
### 44. What is DHCP? Explain the DORA process: Discover, Offer, Request and Acknowledge.

**Solution:**

<!-- Write your solution here -->


---

## E. HTTP, HTTPS and Backend Communication

<a id="question-45"></a>
### 45. What is HTTP? Explain the request-response architecture. Why is HTTP considered stateless?

**Solution:**

<!-- Write your solution here -->


<a id="question-46"></a>
### 46. Explain the structure of an HTTP request and response. What are the request line, headers, body and status line?

**Solution:**

<!-- Write your solution here -->


<a id="question-47"></a>
### 47. Explain GET, POST, PUT, PATCH, DELETE, HEAD and OPTIONS. What do safe and idempotent HTTP methods mean?

**Solution:**

<!-- Write your solution here -->


<a id="question-48"></a>
### 48. What is the difference between POST, PUT and PATCH? Give examples of when you would use each.

**Solution:**

<!-- Write your solution here -->


<a id="question-49"></a>
### 49. Explain HTTP status-code categories: 1xx, 2xx, 3xx, 4xx and 5xx. Give important examples.

**Solution:**

<!-- Write your solution here -->


<a id="question-50"></a>
### 50. What is the difference between 401 Unauthorized and 403 Forbidden?

**Solution:**

<!-- Write your solution here -->


<a id="question-51"></a>
### 51. What are HTTP headers? Explain Host, Content-Type, Accept, Authorization, Cache-Control and Content-Length.

**Solution:**

<!-- Write your solution here -->


<a id="question-52"></a>
### 52. What are cookies? How do cookies, server-side sessions and JWT-based authentication differ?

**Solution:**

<!-- Write your solution here -->


<a id="question-53"></a>
### 53. What is the difference between HTTP and HTTPS? What additional security does HTTPS provide?

**Solution:**

<!-- Write your solution here -->


<a id="question-54"></a>
### 54. What are persistent HTTP connections? How does HTTP keep-alive reduce the overhead of repeated requests?

**Solution:**

<!-- Write your solution here -->


<a id="question-55"></a>
### 55. Explain the differences between HTTP/1.1 and HTTP/2. What are binary framing, multiplexing and header compression?

**Solution:**

<!-- Write your solution here -->


<a id="question-56"></a>
### 56. What is HTTP/2 Head-of-Line blocking? How is it different from HTTP/1.1 and TCP-level Head-of-Line blocking?

**Solution:**

<!-- Write your solution here -->


<a id="question-57"></a>
### 57. What is HTTP/3? Why does it use QUIC over UDP instead of the traditional TCP transport used by HTTP/1.1 and HTTP/2?

**Solution:**

<!-- Write your solution here -->


<a id="question-58"></a>
### 58. Explain everything that happens from the moment a user enters a URL in a browser until the page is displayed.

**Solution:**

<!-- Write your solution here -->


<a id="question-59"></a>
### 59. What is CORS? Why do browsers send preflight OPTIONS requests?

**Solution:**

<!-- Write your solution here -->


<a id="question-60"></a>
### 60. What is the difference between WebSockets, Server-Sent Events (SSE), long polling and ordinary polling?

**Solution:**

<!-- Write your solution here -->


<a id="question-61"></a>
### 61. What is the difference between Content-Length and chunked transfer encoding? How would you stream a large HTTP response?

**Solution:**

<!-- Write your solution here -->


<a id="question-62"></a>
### 62. What is HTTP caching? Explain Cache-Control, ETag, If-None-Match and the 304 Not Modified response.

**Solution:**

<!-- Write your solution here -->


<a id="question-63"></a>
### 63. What is the difference between an HTTP request timeout and a TCP connection timeout?

**Solution:**

<!-- Write your solution here -->


<a id="question-64"></a>
### 64. What happens when an API returns a 502, 503 or 504 error? What might these errors indicate about the backend infrastructure?

**Solution:**

<!-- Write your solution here -->


<a id="question-65"></a>
### 65. How would you investigate an API that works locally but fails when called from a browser hosted on a different origin?

**Solution:**

<!-- Write your solution here -->


<a id="question-66"></a>
### 66. Explain the TLS handshake. How do a client and server establish a secure connection?

**Solution:**

<!-- Write your solution here -->


<a id="question-67"></a>
### 67. What is the difference between symmetric and asymmetric encryption? Why does TLS use both?

**Solution:**

<!-- Write your solution here -->


<a id="question-68"></a>
### 68. What is an SSL/TLS certificate? Explain certificate authorities, certificate chains, hostname validation and certificate expiration.

**Solution:**

<!-- Write your solution here -->


<a id="question-69"></a>
### 69. What is SNI (Server Name Indication)? Why is it useful when one server hosts multiple HTTPS websites?

**Solution:**

<!-- Write your solution here -->


<a id="question-70"></a>
### 70. What are the differences between TLS 1.2 and TLS 1.3?

**Solution:**

<!-- Write your solution here -->


<a id="question-71"></a>
### 71. What is mutual TLS (mTLS)? How is it different from ordinary TLS?

**Solution:**

<!-- Write your solution here -->


<a id="question-72"></a>
### 72. What is TLS termination? Why might a load balancer or reverse proxy terminate TLS?

**Solution:**

<!-- Write your solution here -->


<a id="question-73"></a>
### 73. An HTTPS connection fails with a certificate verification error. What could be the causes, and how would you debug them?

**Solution:**

<!-- Write your solution here -->


<a id="question-74"></a>
### 74. What is the difference between a stateful and stateless firewall? How does a firewall affect communication between two services?

**Solution:**

<!-- Write your solution here -->


---

## G. C++ Networking, Linux Sockets and Systems Programming

<a id="question-75"></a>
### 75. How would you implement a simple TCP echo server and client in C++? Explain the complete flow from socket creation to closing the connection.

**Solution:**

<!-- Write your solution here -->


<a id="question-76"></a>
### 76. Explain the socket programming functions `socket()`, `bind()`, `listen()`, `accept()` and `connect()`. What does each function do?

**Solution:**

<!-- Write your solution here -->


<a id="question-77"></a>
### 77. When a server calls `accept()`, does it get the same socket descriptor or a new one? Why does the server need separate listening and connected sockets?

**Solution:**

<!-- Write your solution here -->


<a id="question-78"></a>
### 78. What do `send()`, `recv()`, `read()` and `write()` return? How should you handle partial sends, partial reads, errors and peer disconnection?

**Solution:**

<!-- Write your solution here -->


<a id="question-79"></a>
### 79. TCP does not preserve message boundaries. How would you implement message framing in a TCP-based application? Explain length-prefix and delimiter-based framing.

**Solution:**

<!-- Write your solution here -->


<a id="question-80"></a>
### 80. What is the difference between blocking and non-blocking sockets? When would you use each?

**Solution:**

<!-- Write your solution here -->


<a id="question-81"></a>
### 81. What are `select()`, `poll()` and `epoll()`? Compare them and explain why `epoll` is commonly used in high-concurrency Linux servers?

**Solution:**

<!-- Write your solution here -->


<a id="question-82"></a>
### 82. What is the difference between level-triggered and edge-triggered I/O notification in `epoll`?

**Solution:**

<!-- Write your solution here -->


<a id="question-83"></a>
### 83. How would you handle thousands of simultaneous client connections in a C++ server? Compare thread-per-connection, thread pools and event-driven architecture.

**Solution:**

<!-- Write your solution here -->


<a id="question-84"></a>
### 84. How would you use RAII and C++ resource ownership to manage socket file descriptors safely?

**Solution:**

<!-- Write your solution here -->


<a id="question-85"></a>
### 85. What is the difference between `close()` and `shutdown()`? What is a TCP half-close?

**Solution:**

<!-- Write your solution here -->


<a id="question-86"></a>
### 86. What is network byte order? Explain big-endian versus little-endian and functions such as `htons()`, `htonl()`, `ntohs()` and `ntohl()`.

**Solution:**

<!-- Write your solution here -->


<a id="question-87"></a>
### 87. What causes `EADDRINUSE` when binding a socket? What are `SO_REUSEADDR` and `SO_REUSEPORT`?

**Solution:**

<!-- Write your solution here -->


<a id="question-88"></a>
### 88. Which Linux commands and tools would you use to debug networking problems? Explain `ping`, `traceroute`, `ss`, `dig`, `curl`, `tcpdump` and Wireshark.

**Solution:**

<!-- Write your solution here -->


<a id="question-89"></a>
### 89. A TCP server accepts a client connection successfully, but the client never receives a response. How would you debug the problem systematically?

**Solution:**

<!-- Write your solution here -->


---

## H. Backend Networking and System Design Foundations

<a id="question-90"></a>
### 90. What is the difference between a forward proxy, reverse proxy and API gateway? Why would a backend architecture use each of them?

**Solution:**

<!-- Write your solution here -->


<a id="question-91"></a>
### 91. What is the difference between Layer 4 and Layer 7 load balancing? How does each decide where to route traffic?

**Solution:**

<!-- Write your solution here -->


<a id="question-92"></a>
### 92. Explain load-balancing algorithms such as round robin, least connections and consistent hashing. What are health checks and sticky sessions?

**Solution:**

<!-- Write your solution here -->


<a id="question-93"></a>
### 93. What is connection pooling? Why should a backend application reuse outbound HTTP connections instead of creating a new TCP connection for every request?

**Solution:**

<!-- Write your solution here -->


<a id="question-94"></a>
### 94. What are connection timeouts, read timeouts, write timeouts and request deadlines? Why should a backend service configure them correctly?

**Solution:**

<!-- Write your solution here -->


<a id="question-95"></a>
### 95. What is exponential backoff with jitter? When should a client retry a failed HTTP request, and how can retries create duplicate operations?

**Solution:**

<!-- Write your solution here -->


<a id="question-96"></a>
### 96. What is a circuit breaker pattern? How is it different from retries and bulkheading? How does it prevent cascading failures?

**Solution:**

<!-- Write your solution here -->


<a id="question-97"></a>
### 97. What is a CDN? How does it reduce latency, distribute traffic and cache static content closer to users?

**Solution:**

<!-- Write your solution here -->


<a id="question-98"></a>
### 98. Your backend API suddenly becomes slow. How would you identify whether the bottleneck is DNS resolution, TCP connection establishment, TLS negotiation, server processing or a downstream service?

**Solution:**

<!-- Write your solution here -->


<a id="question-99"></a>
### 99. How would you design large file uploads and downloads in a backend application without loading the entire file into server memory? Explain streaming, backpressure, timeouts and connection handling.

**Solution:**

<!-- Write your solution here -->


<a id="question-100"></a>
### 100. Design reliable service-to-service communication between three backend services. Explain service discovery, load balancing, TLS, connection pooling, timeout budgets, retries, health checks and monitoring.

**Solution:**

<!-- Write your solution here -->


---

## Progress

- [ ] A. Networking Fundamentals, OSI, Ethernet and IP
- [ ] B. IP Addressing, Subnetting and Routing
- [ ] E. HTTP, HTTPS and Backend Communication
- [ ] G. C++ Networking, Linux Sockets and Systems Programming
- [ ] H. Backend Networking and System Design Foundations
