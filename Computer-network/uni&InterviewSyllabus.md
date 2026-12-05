# **Computer Networks — Unified Roadmap for Backend Engineering & University**

**One syllabus. One learning sequence. Two clearly identified categories.**

I agree with this approach. Maintaining two separate tracks creates unnecessary duplication because most backend networking concepts are built on the same fundamentals taught in Computer Networks.

Instead, we'll follow your university syllabus in a logical learning order and add the missing backend engineering, Linux, practical and systems concepts exactly where they belong.

Every topic will have one of these labels:

-

  UNIVERSITY

  &#x20;Explicitly included in your university syllabus.


-

  ADDITIONAL

  &#x20;Not explicitly in your syllabus, but important for backend engineering, practical knowledge or interviews.


-

  BOTH

  &#x20;Your university topic expanded with additional engineering depth.



**Priority rule:** Study the UNIVERSITY topics first, but don't skip the ADDITIONAL topics that explain how the same concepts work in real backend systems.

# **Complete learning roadmap**

**Learning sequence**

1. Network fundamentals and architecture
2. Physical and Data Link Layer
3. IP addressing and Network Layer
4. Transport Layer and TCP internals
5. DNS, HTTP and Application Layer
6. Socket programming and backend communication
7. Linux and production networking
8. Distributed systems and advanced networking
9. Practical projects and interview preparation

# **1. Network Fundamentals and Architecture**

University foundation

## **1.1 Introduction to Computer Networks**

- Definition of computer networks
- Characteristics and advantages of networks
- Components of a computer network
- Client-server architecture
- Peer-to-peer architecture
- LAN, WAN, MAN and PAN
- Network devices:
  - Router
  - Switch
  - Hub
  - Bridge
  - Repeater
  - Gateway
  - Modem
  - Access Point

## **1.2 Network Topologies**

UNIVERSITY

- Star topology
- Bus topology
- Ring topology
- Mesh topology
- Hybrid topology
- Tree topology&#x20;

  ADDITIONAL
- Physical vs logical topology&#x20;

  ADDITIONAL

## **1.3 OSI Model**

UNIVERSITY

- Introduction to OSI model
- Physical Layer
- Data Link Layer
- Network Layer
- Transport Layer
- Session Layer
- Presentation Layer
- Application Layer
- Functions of all seven layers
- Protocols at each layer
- PDU at each layer
- Encapsulation and decapsulation
- Headers and trailers
- Peer-to-peer communication

## **1.4 TCP/IP Protocol Suite**

UNIVERSITY

- TCP/IP architecture
- Four-layer TCP/IP model
- Five-layer Internet model&#x20;

  ADDITIONAL
- OSI vs TCP/IP
- Mapping OSI to TCP/IP
- Protocols at each layer
- Data transmission through TCP/IP

## **1.5 Network Performance Fundamentals**

ADDITIONAL — Backend essential

- Bandwidth
- Throughput
- Goodput
- Latency
- Round Trip Time (RTT)
- Jitter
- Packet loss
- Packet delivery
- Bandwidth vs throughput
- Latency vs bandwidth
- Network congestion fundamentals

**Backend connection:** Understand why an API can be slow even when the server has sufficient CPU and memory.

# **2. Physical Layer and Transmission**

## **2.1 Analog and Digital Signals**

UNIVERSITY

- Analog signals
- Digital signals
- Periodic and non-periodic signals
- Amplitude
- Frequency
- Phase
- Wavelength
- Time period
- Bit rate
- Baud rate
- Bit rate vs baud rate
- Bandwidth and frequency
- Noise
- Attenuation
- Signal-to-Noise Ratio (SNR)
- Nyquist theorem
- Shannon capacity theorem
- Encoding and modulation fundamentals
- Multiplexing: FDM, TDM, WDM and CDM

## **2.2 Transmission Media**

UNIVERSITY

**Guided media**

- Twisted pair cable
- Coaxial cable
- Optical fiber
- Single-mode vs multimode fiber

**Unguided media**

- Radio waves
- Microwaves
- Infrared
- Satellite communication

**Additional**

- Simplex communication
- Half-duplex communication
- Full-duplex communication
- Wired vs wireless communication

## **2.3 Practical Physical Networking**

ADDITIONAL

- Ethernet cable categories
- Fiber-optic communication fundamentals
- Network interface cards (NIC)
- MAC address structure
- Link speed and duplex negotiation
- Ethernet link troubleshooting

# **3. Data Link Layer**

## **3.1 Data Link Layer Fundamentals**

UNIVERSITY

- Responsibilities of Data Link Layer
- Logical Link Control (LLC)
- Medium Access Control (MAC)
- Framing
- Frame structure
- Physical addressing
- MAC addressing
- Unicast, multicast and broadcast

## **3.2 Framing Techniques**

UNIVERSITY

- Character count
- Byte stuffing
- Bit stuffing
- Physical layer coding violations
- Frame delimiting

## **3.3 Error Detection and Correction**

UNIVERSITY

**Error detection**

- Single-bit and burst errors
- Parity check
- Two-dimensional parity
- Checksum
- Cyclic Redundancy Check (CRC)
- CRC numerical problems

**Error correction**

- Forward Error Correction (FEC)
- Hamming distance
- Minimum Hamming distance
- Hamming code
- Redundancy bit calculation
- Error detection vs correction
- Reed-Solomon codes
- BCH codes

## **3.4 Flow Control and ARQ**

UNIVERSITY

- Flow control fundamentals
- Stop-and-Wait
- Stop-and-Wait ARQ
- Sliding Window Protocol
- Go-Back-N ARQ
- Selective Repeat ARQ
- Sender and receiver windows
- Sequence numbers
- Acknowledgements and NAK
- Piggybacking
- Timeout and retransmission

## **3.5 Data Link Layer Protocols**

UNIVERSITY

- HDLC
- HDLC frame structure
- I-frame
- S-frame
- U-frame
- PPP
- PPP frame structure
- Link Control Protocol (LCP)
- Network Control Protocol (NCP)
- HDLC vs PPP

## **3.6 MAC Protocols**

UNIVERSITY

- Pure ALOHA
- Slotted ALOHA
- CSMA
- CSMA/CD
- CSMA/CA
- Polling
- Token passing
- Collision and collision domains

## **3.7 Ethernet and Switching**

UNIVERSITY

- Ethernet IEEE 802.3
- Ethernet frame structure
- MAC address
- Ethernet speed standards
- CSMA/CD in traditional Ethernet
- Full-duplex vs half-duplex Ethernet
- Switch operation
- MAC address learning
- MAC address table
- Forwarding and filtering
- Flooding
- Bridges
- Switch vs bridge vs hub

## **3.8 Switching and Network Segmentation**

ADDITIONAL — Backend and infrastructure

- Collision domain vs broadcast domain
- VLAN
- IEEE 802.1Q
- Access vs trunk ports
- Spanning Tree Protocol (STP)
- Switching loops
- Inter-VLAN routing
- Layer 2 vs Layer 3 switching

## **3.9 High-Speed Interconnects for VLSI**

UNIVERSITY

- SerDes
- LVDS
- MIPI D-PHY
- CML
- Serial vs parallel communication
- Differential signaling
- Clock and Data Recovery
- Signal integrity fundamentals

# **4. Network Layer**

University + Backend essential

This is one of the most important sections for understanding how backend servers communicate across different networks.

## **4.1 Network Layer Fundamentals**

UNIVERSITY

- Responsibilities of Network Layer
- Logical addressing
- Routing
- Forwarding
- Packet delivery
- Connectionless vs connection-oriented services
- Datagram networks
- Virtual circuit networks

## **4.2 IP Addressing — IPv4**

UNIVERSITY

- IPv4 address structure
- Network ID and Host ID
- Classful addressing
- Class A, B, C, D and E
- Public and private IP addresses
- Loopback address
- APIPA address
- Special IP addresses
- IPv4 packet header
- TTL field
- Fragmentation and reassembly
- MTU (Maximum Transmission Unit)

## **4.3 IP Addressing — IPv6**

UNIVERSITY

- IPv6 address structure
- IPv6 notation
- IPv6 address types
- IPv6 packet header
- IPv4 vs IPv6
- IPv6 transition mechanisms
- Link-local addresses
- Global unicast addresses

## **4.4 Subnetting and CIDR**



UNIVERSITY

Backend priority



- Subnet masks
- Network address
- Broadcast address
- First and last usable IP
- Number of hosts per subnet
- Number of subnets
- Classful vs classless addressing
- CIDR notation
- VLSM
- Supernetting
- Route aggregation
- Subnetting numerical problems
- Identify whether two IPs belong to the same subnet
- Longest Prefix Match problems

## **4.5 Supporting Network Protocols**

ADDITIONAL — Essential for backend

- ARP (Address Resolution Protocol)
- RARP fundamentals
- ICMP
- ICMP message types
- Ping
- Traceroute / Tracert
- DHCP
- DHCP DORA process
- NAT
- PAT
- Private vs public IP communication
- Default gateway
- Routing table
- Next-hop forwarding
- Longest Prefix Match

## **4.6 Routing Algorithms**

UNIVERSITY

**Distance Vector Routing**

- Distance Vector fundamentals
- Bellman-Ford algorithm
- Routing table updates
- Count-to-infinity problem
- Split horizon
- Poison reverse

**Link State Routing**

- Link State fundamentals
- Dijkstra's shortest path algorithm
- Link State Advertisements (LSA)
- Link State Database (LSDB)
- Shortest Path First (SPF)
- Distance Vector vs Link State

## **4.7 Routing Protocols**

UNIVERSITY

- Static routing
- Dynamic routing
- RIP
- OSPF
- BGP
- IGP vs EGP
- Autonomous Systems
- OSPF areas
- BGP path selection
- RIP vs OSPF vs BGP

## **4.8 Network-on-Chip (NoC)**

UNIVERSITY

- NoC architecture
- Routers and switches in NoC
- Processing elements
- Network interfaces
- NoC topologies
- Deterministic routing
- XY-routing
- Adaptive routing
- Static vs dynamic routing
- Packet-switched communication
- Circuit-switched communication
- Wormhole switching
- Store-and-forward switching
- Virtual channels
- Deadlock and livelock
- Latency, throughput and power

## **4.9 Additional Network Infrastructure Concepts**

ADDITIONAL — Backend and cloud networking

- Public vs private subnets
- Route tables in cloud networks
- Internet gateways
- NAT gateways
- Network ACLs
- Security groups
- VPC fundamentals
- VPC peering
- Network segmentation
- Ingress and egress traffic
- Network namespaces (introduction)

**Practical outcome:** You should be able to understand how a backend server hosted in a cloud network receives traffic from an external client.

# **5. Transport Layer**

University + Backend priority

This is arguably the most important networking unit for backend development. Study TCP internals particularly deeply.

## **5.1 Transport Layer Fundamentals**

UNIVERSITY

- Responsibilities of Transport Layer
- Services provided by Transport Layer
- Process-to-process communication
- Host-to-host vs process-to-process delivery
- Segmentation and reassembly
- Port numbers
- Well-known ports
- Registered ports
- Dynamic/private ports
- Socket addresses
- Multiplexing and demultiplexing
- Connection-oriented vs connectionless communication

## **5.2 TCP — Transmission Control Protocol**



UNIVERSITY

Very high priority



- TCP fundamentals
- Features of TCP
- TCP segment structure
- TCP header fields
- Source and destination ports
- Sequence numbers
- Acknowledgment numbers
- TCP flags:
  - SYN
  - ACK
  - FIN
  - RST
  - PSH
  - URG
  - ECE
  - CWR
- TCP checksum
- TCP state machine

## **5.3 TCP Connection Establishment and Termination**

UNIVERSITY

- Three-Way Handshake
- SYN
- SYN-ACK
- ACK
- Initial Sequence Number
- Sequence and acknowledgment number calculation
- Why three-way handshake is required
- Four-way connection termination
- FIN and RST
- Half-close connection
- TIME_WAIT
- CLOSE_WAIT
- Connection reset
- Simultaneous open
- Lost handshake packets

## **5.4 TCP Flow Control**

UNIVERSITY

- Why flow control is required
- Receiver buffer
- Advertised receive window
- Sliding Window mechanism
- TCP window size
- Zero Window
- Zero Window Probe
- Window scaling
- Stop-and-Wait vs Sliding Window

## **5.5 TCP Error Control and Reliable Data Transfer**

UNIVERSITY

- Reliable data transfer
- Sequence numbers
- Acknowledgements
- Checksum
- Timeout and retransmission
- Retransmission Timeout (RTO)
- Duplicate acknowledgements
- Fast retransmission
- Cumulative acknowledgements
- Selective Acknowledgment (SACK)
- Out-of-order packet handling
- Lost and duplicate packet handling
- Stop-and-Wait ARQ
- Go-Back-N ARQ
- Selective Repeat ARQ

## **5.6 TCP Congestion Control**

UNIVERSITY

- What is network congestion?
- Flow control vs congestion control
- Congestion window (cwnd)
- Slow Start
- Congestion Avoidance
- Additive Increase Multiplicative Decrease (AIMD)
- Fast Retransmit
- Fast Recovery
- Slow Start Threshold (ssthresh)
- TCP Tahoe
- TCP Reno

ADDITIONAL — Modern TCP

- TCP Cubic
- TCP BBR
- Explicit Congestion Notification (ECN)
- Exponential backoff
- TCP Keepalive
- Delayed ACK
- Nagle's algorithm
- TCP_NODELAY
- TCP Fast Open
- Connection pooling
- Zero-copy networking fundamentals

## **5.7 UDP — User Datagram Protocol**

UNIVERSITY

- UDP fundamentals
- UDP features
- UDP header structure
- UDP checksum
- Connectionless communication
- UDP vs TCP
- UDP applications
- UDP packet loss

## **5.8 Modern Transport Protocols**

ADDITIONAL — Backend and modern web

- QUIC fundamentals
- QUIC architecture
- QUIC vs TCP
- HTTP/3 and QUIC
- QUIC multiplexing
- Connection migration
- SCTP fundamentals
- TCP vs UDP vs QUIC vs SCTP

## **5.9 Quality of Service (QoS)**

UNIVERSITY

- QoS fundamentals
- Latency
- Bandwidth
- Throughput
- Jitter
- Packet loss
- QoS in On-Chip Communication
- Latency optimization
- Bandwidth optimization
- Throughput optimization
- FIFO scheduling
- Priority scheduling
- Weighted Fair Queuing
- Token Bucket
- Leaky Bucket

## **5.10 Additional Transport Engineering Concepts**

ADDITIONAL — Backend essential

- Connection timeout vs read timeout vs write timeout
- Dial timeout
- Request deadlines
- Socket buffer management
- TCP connection reuse
- Persistent connections
- Connection pool sizing
- Ephemeral port exhaustion
- File descriptor limits
- Connection exhaustion
- Backpressure
- Network-level retries vs application-level retries

**Practical outcome:** Understand what happens when your Go backend accepts 1,000 concurrent TCP connections and what can cause those connections to fail or become slow.

# **6. Application Layer**

University + Backend priority

## **6.1 Application Layer Fundamentals**

UNIVERSITY

- Responsibilities of Application Layer
- Services provided by Application Layer
- Client-server model
- Peer-to-peer architecture
- Request-response model
- Stateful vs stateless communication

## **6.2 DNS — Domain Name System**



UNIVERSITY

Backend priority



- Introduction to DNS
- DNS hierarchy
- Root DNS servers
- TLD DNS servers
- Authoritative DNS servers
- Recursive DNS resolvers
- DNS resolution process
- Recursive vs iterative queries
- DNS caching
- DNS TTL
- A and AAAA records
- CNAME records
- MX records
- NS records
- TXT records
- PTR records
- SOA records
- DNS over UDP and TCP
- DNS over HTTPS
- DNS over TLS

ADDITIONAL

- DNSSEC
- DNS spoofing
- DNS cache poisoning
- Reverse DNS
- DNS propagation
- Browser DNS cache
- OS DNS cache
- DNS load balancing
- Anycast DNS
- Split-horizon DNS
- Service discovery

## **6.3 HTTP — Hypertext Transfer Protocol**



UNIVERSITY

Very high priority



- HTTP fundamentals
- Request-response architecture
- HTTP request structure
- HTTP response structure
- Request line
- Request headers
- Request body
- Response body
- GET
- POST
- PUT
- PATCH
- DELETE
- HEAD
- OPTIONS
- HTTP status code classes
- Important status codes
- HTTP headers
- Content-Type
- Content-Length
- Authorization
- Host
- User-Agent
- Cookies
- Persistent connections
- Keep-Alive
- HTTP caching
- Cache-Control
- ETag

ADDITIONAL — Backend essential

- Idempotency
- Safe vs idempotent HTTP methods
- Conditional requests
- Last-Modified
- Range requests
- Chunked transfer encoding
- Content negotiation
- Compression: gzip and Brotli
- Cookie attributes
- SameSite, Secure and HttpOnly
- CORS
- HTTP pipelining
- HTTP/2 multiplexing
- HTTP/3
- HPACK and QPACK
- Head-of-line blocking
- Browser caching

## **6.4 HTTPS and TLS**

UNIVERSITY

- HTTPS fundamentals
- SSL
- TLS
- SSL vs TLS
- Encryption
- Authentication
- Integrity
- Symmetric encryption
- Asymmetric encryption
- Public and private keys
- Digital certificates
- Certificate Authorities
- Certificate chain
- TLS handshake
- TLS 1.2
- TLS 1.3
- Session keys
- Certificate verification
- Man-in-the-middle attacks

ADDITIONAL

- Public Key Infrastructure (PKI)
- Diffie-Hellman
- ECDHE
- HMAC
- Digital signatures
- Perfect Forward Secrecy
- Mutual TLS (mTLS)
- Certificate pinning
- TLS session resumption
- TLS termination
- Certificate renewal and expiration

## **6.5 FTP and Email Protocols**

UNIVERSITY

**FTP**

- FTP architecture
- Control and data connections
- Active FTP
- Passive FTP
- FTP ports
- FTP vs SFTP vs FTPS

**Email**

- SMTP
- POP3
- IMAP
- Email delivery process
- SMTP vs POP3 vs IMAP
- MIME
- Email attachments
- Common email ports

## **6.6 Network Security**

UNIVERSITY

- Network security fundamentals
- CIA triad
- Authentication vs authorization
- SSL/TLS
- Firewalls
- Packet filtering firewall
- Stateful inspection firewall
- Application-level firewall
- Proxy firewall

ADDITIONAL — Backend security

- IDS vs IPS
- VPN
- IPsec
- WireGuard
- DoS and DDoS
- IP spoofing
- DNS spoofing
- Packet sniffing
- Session hijacking
- ARP poisoning
- Network segmentation
- Zero Trust
- Rate limiting
- Network access control
- Security groups and ACLs

## **6.7 Web Services and REST**



UNIVERSITY

Backend priority



- Web Services fundamentals
- REST
- REST architectural constraints
- Resources and endpoints
- URI and URL
- HTTP methods in REST
- Statelessness
- JSON
- XML
- Serialization and deserialization
- SOAP vs REST

ADDITIONAL — Backend engineering

- API versioning
- Authentication and authorization
- Pagination
- Filtering and sorting
- Rate limiting
- Idempotency keys
- API error handling
- API Gateway
- Webhooks
- REST vs WebSockets
- REST vs gRPC
- Protocol Buffers
- Streaming RPC
- API documentation
- OpenAPI/Swagger

## **6.8 Real-Time Communication for IoT and Embedded Systems**

UNIVERSITY

**MQTT**

- MQTT architecture
- Broker
- Publisher-subscriber model
- Topics
- QoS 0, 1 and 2
- Retained messages
- Last Will and Testament

**CoAP**

- CoAP architecture
- Message types
- CoAP communication
- CoAP vs HTTP

**DDS**

- DDS architecture
- Data-centric publish-subscribe
- DDS QoS policies

**Additional**

- MQTT vs CoAP vs DDS
- IoT communication architecture
- Protocol selection for real-time systems

## **6.9 Security in VLSI Communication Systems**

UNIVERSITY

- Hardware security fundamentals
- Side-channel attacks
- Power analysis attacks
- Timing attacks
- Electromagnetic analysis
- Trusted Computing
- Hardware Root of Trust
- Trusted Platform Module (TPM)
- Secure chip-to-chip communication

## **6.10 Computer Networks in VLSI CAD and EDA**

UNIVERSITY

- Introduction to CAD and EDA tools
- Parallel simulations
- Remote FPGA programming
- Cloud-based VLSI design
- Distributed verification
- Network-based design collaboration
- Data transfer between design systems

## **6.11 IoT and Embedded VLSI Devices**

UNIVERSITY

- IoT architecture
- Sensors and actuators
- Embedded communication
- UART
- SPI
- I2C
- CAN bus
- Ethernet in embedded systems
- Wi-Fi
- Bluetooth Low Energy
- Zigbee
- LoRaWAN
- Edge computing
- Cloud communication
- Device-to-device communication
- IoT security challenges

# **7. Backend Networking and Server Architecture**

ADDITIONAL — Essential for backend engineers

Now we move from understanding protocols to understanding how backend infrastructure uses them.

## **7.1 Socket Programming**

- What is a socket?
- IP address + port + protocol
- TCP sockets
- UDP sockets
- Stream vs Datagram sockets
- Socket lifecycle
- Client-server socket architecture
- Blocking vs non-blocking sockets
- Synchronous vs asynchronous I/O
- Socket buffers
- Socket timeouts
- Socket options
- Connection pooling
- Connection reuse

## **7.2 Network Programming with Go**

ADDITIONAL — Practical implementation

- Go `net` package
- `net.Listen()`
- `net.Dial()`
- `net.DialTimeout()`
- `net.ListenPacket()`
- `net.Conn`
- `net.Listener`
- `net.PacketConn`
- `net.TCPConn`
- `net.UDPConn`
- TCP client implementation
- TCP server implementation
- UDP client implementation
- UDP server implementation
- Handling multiple clients
- Goroutines and network connections
- Context cancellation
- Connection deadlines
- Graceful connection closure
- Error handling in network applications

## **7.3 HTTP Server Internals in Go**

ADDITIONAL — Direct backend application

- How an HTTP server works internally
- Go `net/http` package
- `http.Server`
- `http.Handler`
- `http.HandlerFunc`
- `http.ServeMux`
- `http.Request`
- `http.ResponseWriter`
- Middleware
- Middleware chaining
- Request lifecycle
- Request context
- Server timeouts
- ReadTimeout
- WriteTimeout
- IdleTimeout
- MaxHeaderBytes
- Graceful shutdown
- Connection reuse
- HTTP keep-alive
- HTTP server concurrency
- Request cancellation
- HTTP client connection pooling
- Transport configuration

## **7.4 Reverse Proxy and API Gateway**

ADDITIONAL

- Forward proxy
- Reverse proxy
- How reverse proxies work
- Nginx fundamentals
- HAProxy fundamentals
- TLS termination
- Request forwarding
- Proxy headers
- `X-Forwarded-For`
- `X-Forwarded-Proto`
- Connection pooling
- Proxy buffering
- API Gateway architecture
- Authentication at gateway
- Rate limiting at gateway
- Gateway vs reverse proxy

## **7.5 Load Balancing**

ADDITIONAL

- What is load balancing?
- Layer 4 load balancing
- Layer 7 load balancing
- Round Robin
- Weighted Round Robin
- Least Connections
- IP Hash
- Consistent Hashing
- Health checks
- Active vs passive health checks
- Sticky sessions
- Failover
- Active-active architecture
- Active-passive architecture
- High availability

## **7.6 CDN and Caching Infrastructure**

ADDITIONAL

- CDN architecture
- Edge servers
- Origin servers
- Edge caching
- Cache hit and miss
- Cache invalidation
- Cache eviction policies
- Reverse proxy caching
- Redis as a caching layer
- Distributed caching
- Anycast networking
- CDN vs reverse proxy

# **8. Linux and Production Networking**

ADDITIONAL — Essential for production backend engineering

A backend engineer should understand networking from the operating system's perspective, not just from the application layer.

## **8.1 Linux Networking Fundamentals**

- Linux network interfaces
- Loopback interface
- IP configuration
- Routing tables
- ARP and neighbor tables
- Linux bridges
- Network namespaces
- Virtual network interfaces
- Socket management
- Linux TCP/IP stack overview
- Netfilter
- Connection tracking
- NAT in Linux
- Traffic shaping
- TUN/TAP interfaces
- Virtual Ethernet pairs (veth)

## **8.2 Linux Networking Commands**

- `ip addr`
- `ip link`
- `ip route`
- `ip neigh`
- `ss -tulnp`
- `netstat`
- `ping`
- `traceroute`
- `dig`
- `nslookup`
- `curl`
- `nc`
- `tcpdump`
- `nmap`
- `ethtool`
- `iptables`
- `nftables`
- `tc`

## **8.3 Linux Networking Internals**

- Blocking and non-blocking I/O
- `select()`
- `poll()`
- `epoll`
- `kqueue` (comparison)
- Reactor pattern
- Proactor pattern
- Event-driven networking
- I/O multiplexing vs multithreading
- File descriptors
- File descriptor limits
- Ephemeral ports
- Port exhaustion
- eBPF networking fundamentals
- XDP fundamentals

## **8.4 Docker Networking**

- Container networking fundamentals
- Docker bridge network
- Host network
- Port mapping
- Container-to-container communication
- Docker DNS
- Container isolation
- Network namespaces
- Custom Docker networks
- Docker networking troubleshooting

## **8.5 Cloud Networking**

- Virtual Private Cloud (VPC)
- Public and private subnets
- Cloud routing tables
- Internet gateways
- NAT gateways
- Security groups
- Network ACLs
- VPC peering
- Private connectivity
- Load balancers in cloud
- Cloud DNS
- Cloud network security

## **8.6 Kubernetes Networking**

ADDITIONAL — Learn after Docker

- Kubernetes networking model
- Pod-to-pod communication
- Pod IP addresses
- Kubernetes Services
- ClusterIP
- NodePort
- LoadBalancer
- Ingress
- CoreDNS
- Container Network Interface (CNI)
- Network policies
- Service discovery
- Service mesh fundamentals
- Envoy
- Istio

# **9. Distributed Systems Networking**

ADDITIONAL — Foundation for future System Design

Don't study this before understanding TCP, HTTP, sockets and basic backend infrastructure.

## **9.1 Service-to-Service Communication**

- Synchronous communication
- Asynchronous communication
- Request-response communication
- Message-based communication
- Inter-service communication
- Service discovery
- REST vs gRPC
- Internal APIs
- Message brokers
- Kafka fundamentals
- RabbitMQ fundamentals
- Event-driven architecture
- Publish-subscribe architecture

## **9.2 Reliability and Fault Tolerance**

- Network timeouts
- Connection timeout
- Request timeout
- Request deadlines
- Retries
- Exponential backoff
- Jitter
- Retry storms
- Circuit breaker pattern
- Bulkhead pattern
- Backpressure
- Idempotency
- At-most-once delivery
- At-least-once delivery
- Effectively-once processing
- Message ordering
- Heartbeats
- Failure detection
- Network partitions
- Fault tolerance

## **9.3 Distributed Systems Performance**

- Round Trip Time (RTT)
- Bandwidth-delay product
- Throughput vs goodput
- Packet loss
- Jitter
- Bufferbloat
- MTU
- Path MTU Discovery
- P50 latency
- P95 latency
- P99 latency
- Latency budgets
- Distributed tracing
- Correlation IDs
- NTP fundamentals
- Clock synchronization
- Network monitoring
- Network bottleneck identification

# **10. Practical Networking and Debugging**

ADDITIONAL — Must practice

This section should run alongside your theoretical learning, not only after completing everything.

## **10.1 Wireshark**

- Install Wireshark
- Understand packet capture
- Capture Ethernet frames
- Inspect MAC addresses
- Inspect IPv4 and IPv6 packets
- Inspect ARP
- Inspect ICMP
- Inspect TCP handshake
- Inspect TCP connection termination
- Inspect UDP
- Inspect DNS queries
- Inspect HTTP requests
- Inspect TLS handshake
- Use display filters
- Identify retransmissions
- Investigate packet loss

[Wireshark Lab : TCP v8.0. Sathinsha Semasinghe | by Sathinsha | Medium](https://images.openai.com/static-rsc-4/JTxVnC6oYeMAtqNaXGkwQSvLil_itYmXME8k6PlIXmI-dyLYMC4P-fzQDswGpdvfM6aIyLOk8v3C4XP282snAgBoelykAs87Hh3DbVUpOaMpUPM0XFXdzrCT4kxfPwobuMi0HUFFoWb2ZISeRmWWo1-dc4RqJanDInEeQWUIY-A?purpose=inline)

[DNS Wireshark Analizi. Merhaba bu yazımda Domain Name… | by Yusuf Talha ARABACI | Medium](https://images.openai.com/static-rsc-4/e8d-oaBjlV4f4oMJjed9F1uuvrIxgIaCwtpN9nVQPw7svteMWbKOjhDwNhDvJ5JvAig8trJ3Fy7oCdCgSAVIFaYeoY6kLuXC8JtTGW-OBi7hnba47BVE7ViCIxRFCNYCTS78n3TXq8Sn1OWWbRvjPCfwSxnV4gftcYkLeQWwYK4?purpose=inline)

[Troubleshooting Common Communication Error](https://images.openai.com/static-rsc-4/7cKcx5j_uA17eYTrWhKJwK7xSDe20S0BmWa79bxMjCLuQ0a202vbWuQAR1-MY07mEC8-R4wW5tDMpk7ATLYFj4sUf-ES-it1QjEfS8I2nRWfnyfW9lquCCskYHrfxoGel_AJtgni-vm1xxxq9ELmIdiXkYhtRAKWTnzxiA04zu4?purpose=inline)

10

## **10.2 Real-World Debugging Scenarios**

- Server reachable by IP but not by domain name
- Connection refused
- Connection timeout
- Server listening but clients cannot connect
- High latency despite high bandwidth
- Packet loss between client and server
- DNS resolution failure
- HTTPS certificate verification failure
- TIME_WAIT and CLOSE_WAIT issues
- Too many open file descriptors
- Port already in use
- API works locally but fails in production
- HTTP 502, 503 and 504
- Docker container cannot access the internet
- Backend services cannot communicate
- High API latency due to connection establishment overhead

# **11. Practical Projects**

ADDITIONAL — Engineering portfolio

Complete these projects in increasing difficulty. Go should be your primary implementation language.

[Socket.IO Deep Dive. Everything You Need To Know About… | by Eve Martin | Ably: Serious, serverless realtime infrastructure | Medium](https://images.openai.com/static-rsc-4/C49vN4GcrlHQKttHT6cpOFkVRHdA8vXiovAEbVRF6bsGpLOeYXEFERUGf_dV0GcE_K_ZsvrY0Rzb8gJ-QCG-UrqcOzwGA3ocex7PvZ8Ubpyrl6D1a5IsIfU32StPS9Xi6syr9vkTEdPbKzFvRQd1RPDmxAPhpVyB139DTU_ra7g?purpose=inline)


[Publish/subscribe architecture in MQTT protocol. | Download Scientific Diagram](https://images.openai.com/static-rsc-4/gCy0hnRzSTLlhWB1Ih8mOARGlYwd5ERl59WOSrAuz0dPSStILOJkmDap-nRDqGX30IK3xrYyxTy7NFLLCFvKrPc3AdEOl4wVLPecK3Ni09zwXxgNugiQZIiZACEYnsJKeE4PXtxpzcI6h7aVk05kwpkeYvfvQ8jj79rdtFBb7qQ?purpose=inline)


# **12. Interview Preparation**

ADDITIONAL — Interview readiness

Prepare these questions as you finish each corresponding section.

## **12.1 Fundamentals**

- Explain the OSI model.
- Explain TCP/IP architecture.
- What happens when two computers communicate?
- Switch vs router vs hub?
- MAC address vs IP address?
- What is ARP?
- What is encapsulation?
- Bandwidth vs throughput?
- What is subnetting?

## **12.2 TCP/IP**

- Explain the TCP three-way handshake.
- Why not a two-way handshake?
- Explain TCP connection termination.
- What is TIME_WAIT?
- TIME_WAIT vs CLOSE_WAIT?
- What happens when a TCP packet is lost?
- How does TCP ensure reliable delivery?
- Flow control vs congestion control?
- Why does TCP use sequence numbers?
- How does TCP handle out-of-order packets?
- TCP vs UDP?

## **12.3 DNS and HTTP**

- What happens when you enter a URL into a browser?
- Explain DNS resolution.
- How does HTTPS work?
- Explain the TLS handshake.
- HTTP/1.1 vs HTTP/2 vs HTTP/3?
- What is HTTP keep-alive?
- What is idempotency?
- What is CORS?
- REST vs WebSockets?
- What happens when an HTTP request fails?

## **12.4 Backend and Production**

- What happens internally when a server receives a request?
- What is a socket?
- How does an HTTP server handle concurrent connections?
- How does a reverse proxy work?
- How does a load balancer work?
- What happens when a backend server goes down?
- How does connection pooling work?
- How would you debug an API with high latency?
- How do Docker containers communicate?
- What happens during a network partition?

# **13. Learning Resources**

Use these resources throughout the roadmap.

[Computer Networking: A Top-Down Approach (8th Edition) James F. Kurose and Keith Ross |  9780136681557](https://images.openai.com/static-rsc-4/0wikj-6Lfn-Wnptb7r3dLR1cDPFpvUHX45Pmz8mhOZPK4p2yfvWUuL9RDJ4Ik15NnFtcREpNdRQGUGZ93dOM3XGwTbNqlWAGjR0fZmTS9W5qhznRYKj2EhdPLuRVfF6uSmK70Dui2ZKGefmXGUdYR9AHr2UKac1A7r0kjuNJxP8?purpose=inline)

**Computer Networking: A Top-Down Approach**

Primary textbook for fundamentals, TCP/IP, DNS, HTTP and networking protocols.

[Companion resources](https://gaia.cs.umass.edu/kurose_ross/?utm_source=chatgpt.com)

[Amazon.com](https://images.openai.com/static-rsc-4/uq9ZmnFJl93oDoM1xIqGq5K8beu6dEHQP92lwcKNzq41t2tiIqlsorxKJ3jMVxBqdp8RopItC-5_dwh5kgOy_Ng3ycmRl9aejc0nBCxJ2k8rBku4mIJG2zQxeKpg16PpYa8dtwhFWsZHYKkDHU-icaKGsMvhtoagxl3hy1Ecd0M?purpose=inline)

**Beej's Guide to Network Programming**

Socket programming, TCP, UDP and client-server implementation.

[Free guide](https://beej.us/guide/bgnet/?utm_source=chatgpt.com)

[Free Video: The OSI Model by Example - The Backend Engineering Show with Hussein Nasser from Hussein Nasser | Class Central](https://images.openai.com/static-rsc-4/4kvk_jEfkSKrNVqBxiyzaOB3NiFWx46ZYQLNP5hXhiGmt4e7PeMyYTjBD1ir-ufnBZIBr8eIfhH_MbMj046tV_9J0fu7ZQn9n9d1LrhpS3JbQ--xGsZdYO25vIKiw9EV2rOpySXtxzAql2HQih01r_4Jb9ZcffAyV3_vxhiwK9c?purpose=inline)

**Hussein Nasser**

Backend networking, TCP internals, databases, proxies and systems engineering.

[YouTube](https://www.youtube.com/@hnasr?utm_source=chatgpt.com)

[Golang testing terminal output with example](https://images.openai.com/static-rsc-4/7jpuO8AqVWF_hg1xA2_0LxDPBHXP88i263qW-AZW7OBJGB0CczxFIh7VYMuMgnF4RMOjSW7ASEjJtYZ9v5umfoWTNbK7m-FDQv-m9rj5XkOyzZfiRf0DD0lRB5kwTBj0kJHV8DVY1lmFS3reuHgjHFLiGlGNt1iTz_2GVGLrIdY?purpose=inline)

**Go Documentation**

Learn networking implementation using the standard library.

[net package](https://pkg.go.dev/net?utm_source=chatgpt.com)

· [net/http package](https://pkg.go.dev/net/http?utm_source=chatgpt.com)

[Wireshark Download Free - 4.6.3 | TechSpot](https://images.openai.com/static-rsc-4/J8-TMhL1lhvitAg5wF86oR-9vqbIQCcyJptnwfPbZrBi0rBKBDI2tDLsq5C7YVQ4Z8JFH409V7k340gH_qCPl6B6RpBOVRw2-t0D4VmCvcmuxi8w-lHRLExd204qcvC8JBmh0cxlErCMiznisGVZh3bjX1pAbQWRW0p6ukqrwgU?purpose=inline)

**Wireshark**

Practical packet inspection.

[Official website](https://www.wireshark.org/?utm_source=chatgpt.com)

[MDN — Présentation de la documentation JavaScript | by Julien/Sphinx | Medium](https://images.openai.com/static-rsc-4/b4SdAJgKnToDu18JAF-QrVSm6Rq1-l-CMjo-YTGK2zm8RxbJgD_D7ywHiKEuZXjNUlZ66PnXST6OFRq18wS41WM-t0XFYdPfujZUEjqrqA6xyEXBT87kGn5yzJcvVoLhhYop9S-2Gcd6DGGC3J9VTLXtmujVxlThVgWVAQgIxxU?purpose=inline)

**MDN Web Docs**

HTTP, HTTPS, web communication and browser networking.

[Documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP?utm_source=chatgpt.com)



