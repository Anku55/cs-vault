# **Unit 4 — Transport Layer, TCP, UDP and Quality of Service (QoS)**


The Transport Layer is responsible for **process-to-process communication**. It allows applications running on different computers to exchange data while handling functions such as segmentation, port addressing, reliability, flow control and congestion control.

This unit is especially important for backend engineering because HTTP, databases, DNS, real-time communication and distributed systems all depend on transport-layer behaviour.

## **Complete topic list covered in this response**

**1. Transport Layer Fundamentals**

- What is the Transport Layer?
- Responsibilities and services
- Process-to-process vs host-to-host communication
- Segmentation and reassembly
- Port numbers and socket addresses
- Multiplexing and demultiplexing
- Well-known, registered and dynamic ports
- Connection-oriented vs connectionless communication

**2. Transport Layer Protocols**

- TCP and UDP
- TCP vs UDP and their use cases
- TCP segment and UDP datagram structures
- Source and destination ports
- TCP and UDP checksums

**3. TCP Internals**

- TCP features and header fields
- Sequence and acknowledgement numbers
- TCP flags: SYN, ACK, FIN, RST, PSH, URG, ECE and CWR
- Connection establishment and termination
- Four-way termination and half-close
- TIME_WAIT and CLOSE_WAIT
- TCP state transitions
- Simultaneous open and close
- RTO, duplicate ACKs and fast retransmission
- TCP Keepalive

**4. TCP Three-Way Handshake**

- SYN, SYN-ACK and ACK
- Initial Sequence Number (ISN)
- Sequence/acknowledgement calculations
- Why three-way instead of two-way
- Lost handshake packets
- Closed server ports
- TCP state transitions during connection setup

**5. Flow Control in TCP**

- Receiver buffer and advertised receive window
- Sliding Window
- TCP Window Size
- Zero Window and Zero Window Probe
- Window scaling
- Stop-and-Wait vs Sliding Window

**6. Error Control in the Transport Layer**

- Reliable data transfer
- Sequence numbers, acknowledgements and retransmission
- ARQ
- Stop-and-Wait, Go-Back-N and Selective Repeat
- Cumulative ACK and SACK
- Lost, duplicate and out-of-order packets

**7. TCP Congestion Control**

- Network congestion
- Flow control vs congestion control
- Congestion window and slow-start threshold
- Slow Start and Congestion Avoidance
- AIMD
- Fast Retransmit and Fast Recovery
- TCP Tahoe, Reno, CUBIC and BBR
- ECN
- Interaction between `cwnd` and `rwnd`

**8. UDP**

- Features and header structure
- Checksum
- Connectionless communication
- Reliability, flow and congestion control limitations
- DNS, video streaming and gaming
- QUIC over UDP

**9. Quality of Service (QoS)**

- QoS parameters: latency, bandwidth, throughput, jitter and packet loss
- Traffic classification and prioritization
- FIFO, Priority Scheduling and WFQ
- Token Bucket and Leaky Bucket
- QoS for real-time communication
- QoS in Network-on-Chip
- VLSI communication: latency, bandwidth and throughput optimization

# **1. Transport Layer Fundamentals**

## **1.1 What is the Transport Layer?**

The Transport Layer is Layer 4 of the OSI model.

Its primary responsibility is to provide communication between application processes running on different hosts.

For example, imagine:

- Your laptop runs a browser.
- A remote server runs a web application.
- Your browser sends an HTTP request.
- The server processes the request and returns a response.

The Network Layer helps deliver packets between hosts. The Transport Layer helps deliver data to the correct application process on those hosts.

[SDN and its Role in Automating & Scaling in the Data Center - Cisco](https://images.openai.com/static-rsc-4/VEE6jqSVvs1jSdt1XUDow-a5lNo7iTm5Kjk2h0ol3Fcwzpurv8KCn0bYty3AxMbY4RbuCogeJBPjAyO3mcP1ngVBcZfrnXCQITTm11LxDXYaORh0W8pFQ3BDzoVymkqU_JbO3TvxYBnAvfItztAEybo7Aj_2ySHV8D5ZJ9jtsyA?purpose=inline)

[cisco.com](https://www.cisco.com/c/en/us/solutions/collateral/enterprise/cisco-on-cisco/cs-en-08022017-sdn-thesis.html?utm_source=chatgpt.com)

### **Real-world example**

Suppose your computer has three applications running:

1. Chrome browser.
2. Spotify.
3. A database client.

All three applications may communicate with remote servers at the same time.

The Transport Layer uses port numbers to distinguish the different application communication endpoints.

```
                  Your Laptop
                       |
             +---------+---------+
             |         |         |
           Chrome   Spotify   Database
             |         |         |
           TCP       TCP/UDP     TCP
             |         |         |
             +---------+---------+
                       |
                  IP Network
                       |
                 Remote Servers
```

The Transport Layer allows multiple application conversations to share the underlying network.

## **1. Responsibilities of the Transport Layer**

The major responsibilities are:

### **A. Process-to-process delivery**

It delivers data to the correct application process using port numbers.

Example:

```
Laptop IP: 192.168.1.10
Browser port: 51000

Server IP: 203.0.113.20
Server port: 443
```

The destination port `443` identifies the server-side HTTPS service.

### **B. Segmentation and reassembly**

Large application data is divided into smaller transport-layer units.

For TCP, these units are called **segments**.

For UDP, they are called **datagrams**.

The receiving side passes the data to the application after the transport protocol has processed it.

### **C. Multiplexing and demultiplexing**

Multiplexing allows multiple application processes to send data through the transport layer.

Demultiplexing delivers received data to the correct socket or application endpoint.

### **D. Connection management**

TCP establishes and terminates connections.

UDP does not establish a transport-layer connection before sending datagrams.

### **E. Flow control**

TCP prevents a fast sender from overwhelming a slower receiver.

### **F. Error control and reliability**

TCP uses sequence numbers, acknowledgements and retransmissions to provide an ordered, reliable byte stream.

UDP does not provide built-in retransmission or ordered delivery.

### **G. Congestion control**

TCP adjusts its sending rate based on network conditions to reduce congestion and improve network stability.

## **2. Services Provided by the Transport Layer**

The Transport Layer can provide different service models depending on the protocol.

| Service                          | TCP           | UDP                        |
| -------------------------------- | ------------- | -------------------------- |
| Process-to-process communication | Yes           | Yes                        |
| Port addressing                  | Yes           | Yes                        |
| Connection establishment         | Yes           | No                         |
| Reliable delivery                | Yes           | Not built in               |
| Ordered byte stream              | Yes           | No                         |
| Flow control                     | Yes           | No built-in mechanism      |
| Congestion control               | Yes           | No built-in mechanism      |
| Message boundaries               | Not preserved | Preserved                  |
| Retransmission                   | Yes           | No built-in retransmission |

An important distinction: TCP provides a reliable byte stream, not a sequence of application messages. UDP preserves datagram boundaries.

## **3. Host-to-Host vs Process-to-Process Communication**

This is one of the most important conceptual differences in networking.

### **Host-to-host delivery**

The Network Layer delivers IP packets from one host to another host.

It uses IP addresses.

Example:

```
Source IP:      192.168.1.10
Destination IP: 203.0.113.20
```

The Network Layer identifies the destination host.

### **Process-to-process delivery**

The Transport Layer identifies the application process or socket endpoint on the destination host.

It uses port numbers.

Example:

```
Source IP:       192.168.1.10
Source port:     51000

Destination IP:  203.0.113.20
Destination port: 443
```

### **Complete delivery**

**Host-to-host and process-to-process delivery**

**Source laptop**

`192.168.1.10`

Browser process

IP addressing delivers to the destination host

**Destination server**

`203.0.113.20`

TCP destination port 443 identifies the socket endpoint

**HTTPS server process**

Listening on port `443`

**Remember:**

- IP address identifies a host or interface.
- Port number identifies a transport endpoint.
- IP + protocol + ports help identify a communication flow.

## **4. Segmentation and Reassembly**

### **What is segmentation?**

Segmentation is the process of dividing application data into smaller transport-layer units.

Suppose an application wants to send 10,000 bytes of data.

TCP may divide this data into several segments, depending on the Maximum Segment Size (MSS), available window, congestion window and other constraints.

Illustrative example:

```
Application data = 10,000 bytes

             |
             v

+----------+----------+----------+----------+
| Segment 1| Segment 2| Segment 3| Segment 4|
| 1460 B   | 1460 B   | 1460 B   | 1460 B   |
+----------+----------+----------+----------+
       ...
```

The values are illustrative; actual TCP segment sizes depend on the path MTU, TCP options and implementation.

Each TCP segment carries sequence information so the receiver can reconstruct the original byte stream.

### **What is reassembly?**

Reassembly is the receiving-side process of arranging received TCP data in sequence and making the ordered byte stream available to the application.

Example:

Segments may arrive in this order:

```
Segment 1
Segment 3
Segment 2
```

TCP uses sequence numbers to identify the byte ranges and delivers the stream in order.

### **TCP vs UDP segmentation**

| TCP                                              | UDP                                 |
| ------------------------------------------------ | ----------------------------------- |
| Divides a byte stream into segments              | Sends application data as datagrams |
| Receiver reorders bytes                          | Datagram order is not guaranteed    |
| Retransmits missing data                         | No built-in retransmission          |
| Application message boundaries are not preserved | Datagram boundaries are preserved   |

## **5. Port Numbers**

A port number is a 16-bit unsigned number used by TCP and UDP to identify transport-layer endpoints.

Since it has 16 bits:

\\[ 2^{16}=65,536 \\]

Therefore, port numbers range from:

\\[ \boxed{0\text{ to }65,535} \\]

### **Port number categories**

| Category              | Range       | Purpose                                       |
| --------------------- | ----------- | --------------------------------------------- |
| Well-known ports      | 0–1023      | Common standard services                      |
| Registered ports      | 1024–49151  | Registered application services               |
| Dynamic/private ports | 49152–65535 | Commonly used for temporary client-side ports |

These are the IANA port ranges.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.mdpi.com\&sz=32)

MDPI



### **Common port numbers**

| Port | Protocol / service                     |
| ---- | -------------------------------------- |
| 20   | FTP data (traditional active-mode use) |
| 21   | FTP control                            |
| 22   | SSH                                    |
| 23   | Telnet                                 |
| 25   | SMTP                                   |
| 53   | DNS (UDP and TCP)                      |
| 67   | DHCP server                            |
| 68   | DHCP client                            |
| 80   | HTTP                                   |
| 110  | POP3                                   |
| 123  | NTP                                    |
| 143  | IMAP                                   |
| 161  | SNMP                                   |
| 443  | HTTPS                                  |
| 3306 | MySQL default                          |
| 5432 | PostgreSQL default                     |
| 6379 | Redis default                          |

A service's default port is a convention, not a guarantee that the service is actually listening there.

### **Source port and destination port**

Suppose your browser connects to a website.

```
Source port:      52000
Destination port: 443
```

- `52000` is a temporary client-side port in this example.
- `443` is the server's HTTPS port.

The response travels in the reverse direction:

```
Source port:      443
Destination port: 52000
```

## **6. Socket Address**

A socket address identifies a communication endpoint.

For TCP or UDP, a socket endpoint is commonly represented by:

```
IP address + transport protocol + port number
```

Example:

```
TCP, 192.168.1.10, port 8080
```

In programming, a socket is an endpoint used by an application to send and receive data.

### **Example in Go**

```
listener, err := net.Listen("tcp", ":8080")
if err != nil {
    log.Fatal(err)
}
defer listener.Close()
```

This creates a TCP listening endpoint on port `8080`.

The server accepts incoming connections and handles them through sockets.

### **Socket pair / connection identification**

A TCP connection is commonly identified by a four-tuple:

```
Source IP
Source port
Destination IP
Destination port
```

The transport protocol is also relevant, so the complete flow identity includes TCP or UDP.

Example:

```
TCP:
192.168.1.10:52000
        |
        v
203.0.113.20:443
```

Multiple TCP connections can reach the same server port because their source endpoints differ.

## **7. Multiplexing and Demultiplexing**

### **Multiplexing**

Multiplexing combines data from multiple application processes and sends it through the transport layer.

Example:

```
Browser ----\
Spotify -----+---- Transport Layer ---- IP Layer
Database ----/
```

Each application communicates through its own socket.

### **Demultiplexing**

Demultiplexing examines received transport headers and delivers data to the appropriate socket.

Example:

```
                  Incoming packets
                         |
                         v
                 Transport Layer
                         |
             +-----------+-----------+
             |           |           |
           Port 443    Port 5432   Port 6379
             |           |           |
           HTTPS      PostgreSQL   Redis
```

### **How does demultiplexing work?**

For UDP, the destination IP address and destination port, together with the protocol and local socket binding, are central to identifying the receiving socket.

For TCP, a connection is identified by its local and remote endpoint information. The four-tuple distinguishes separate connections that use the same local server port.

## **8. Connection-Oriented vs Connectionless Communication**

### **Connection-oriented communication**

TCP is connection-oriented.

Before application data is exchanged, TCP establishes connection state between the endpoints using the three-way handshake.

It then provides reliable, ordered byte-stream delivery.

```
Client                       Server
  |                             |
  |-------- SYN --------------->|
  |<----- SYN + ACK ------------|
  |-------- ACK --------------->|
  |                             |
  |====== Data transfer ========|
```

### **Connectionless communication**

UDP is connectionless.

There is no transport-layer handshake before sending datagrams.

```
Client                       Server
  |                             |
  |-------- Datagram ---------->|
  |-------- Datagram ---------->|
  |-------- Datagram ---------->|
```

There is no built-in guarantee that the datagrams will arrive, arrive once, or arrive in order.

### **Comparison**

| Feature     | Connection-oriented                    | Connectionless                          |
| ----------- | -------------------------------------- | --------------------------------------- |
| Setup       | Connection establishment               | No handshake                            |
| State       | Maintains connection state             | No transport connection state required  |
| Reliability | Can provide reliable delivery          | Not built in                            |
| Ordering    | Ordered stream in TCP                  | No ordering guarantee                   |
| Example     | TCP                                    | UDP                                     |
| Typical use | Web transactions, database connections | DNS queries, real-time media, telemetry |

# **2. Transport Layer Protocols**

## **2.1 TCP — Transmission Control Protocol**

TCP is a connection-oriented transport-layer protocol that provides reliable, ordered delivery of a byte stream between application endpoints.

It is designed to provide:

- Connection establishment.
- Reliable data transfer.
- Ordered delivery.
- Error detection.
- Flow control.
- Congestion control.
- Connection termination.

### **TCP characteristics**

1. Connection-oriented.
2. Reliable byte-stream service.
3. Full-duplex communication.
4. Point-to-point communication.
5. Sequence numbering.
6. Acknowledgement-based delivery.
7. Retransmission of lost data.
8. Receiver flow control.
9. Network congestion control.

### **Real-world examples**

TCP is commonly used for:

- HTTPS.
- SSH.
- Database connections.
- Email transfer.
- File transfer.
- Many application protocols.

For example, when your backend connects to PostgreSQL, it commonly uses TCP to exchange database protocol messages reliably.

## **2.2 UDP — User Datagram Protocol**

UDP is a connectionless transport-layer protocol that sends independent datagrams.

It has a small header and does not establish a connection before transmission.

UDP provides:

- Source port.
- Destination port.
- Length.
- Checksum.

It does not provide built-in:

- Retransmission.
- Ordered delivery.
- Flow control.
- Congestion control.

Applications can implement additional mechanisms when required.

### **Real-world examples**

UDP is used by many applications and protocols, including:

- DNS.
- DHCP.
- Voice and video communication.
- Online games.
- QUIC.

## **2.3 TCP vs UDP**

| Feature              | TCP                           | UDP                                 |
| -------------------- | ----------------------------- | ----------------------------------- |
| Connection           | Connection-oriented           | Connectionless                      |
| Reliability          | Reliable byte stream          | Best-effort datagrams               |
| Ordering             | Preserved                     | Not guaranteed                      |
| Acknowledgements     | Yes                           | Not built in                        |
| Retransmission       | Yes                           | Not built in                        |
| Flow control         | Yes                           | Not built in                        |
| Congestion control   | Yes                           | Not built in                        |
| Header size          | Minimum 20 bytes              | 8 bytes                             |
| Data model           | Byte stream                   | Message/datagram                    |
| Overhead             | Higher                        | Lower                               |
| Broadcast/multicast  | Not supported as TCP delivery | Supported by IP networking with UDP |
| Typical applications | HTTPS, SSH, databases         | DNS, gaming, media, QUIC            |

## **2.4 When should you use TCP?**

Use TCP when application correctness requires reliable, ordered delivery of all bytes.

Examples:

**1. Banking transaction**

Suppose a client sends a payment request to a banking server.

Losing part of the request or silently reordering bytes could cause incorrect application behaviour.

TCP provides a reliable ordered byte stream between the endpoints. The application must still implement transaction correctness, authentication and duplicate-request protection.

**2. Database communication**

A database client needs reliable exchange of queries and responses.

TCP is commonly used by PostgreSQL and MySQL clients.

**3. File transfer**

If a file is divided into many pieces, the receiving application needs the complete data in the correct order.

TCP provides reliable ordered delivery.

## **2.5 When should you use UDP?**

Use UDP when the application benefits from datagram boundaries, low transport overhead, multicast/broadcast support, or application-specific control over delivery and retransmission.

Examples:

**1. Online gaming**

In fast-paced games, a very old position update may be less useful than a newer one.

An application may choose to send fresh state updates using UDP rather than wait for retransmission of stale data.

**2. Voice and video communication**

A delayed voice packet may be less useful than a dropped packet.

Applications can use UDP with their own mechanisms for timing, jitter buffering, loss concealment and congestion control.

**3. DNS**

Many ordinary DNS queries use UDP because a single request and response can be exchanged without setting up a TCP connection.

DNS also supports TCP, and it is required in several important cases.

## **2.6 TCP Segment Structure**

TCP data is transmitted in segments.

Each segment contains a header and optional application data.

[News - TCP vs UDP: Demystifying the Reliability vs. Efficiency Debate](https://images.openai.com/static-rsc-4/WOHUVq1Y_--QlYZuBjFvo7vlFE4yO4r96qYcZQjGi6amcpOYhEgheun3UQfqTnXizYTN3FhGCa9xu_8u11EcfFstVKGKAUAkweIRoQfuKjeOecYE1jaY1eEObzreSoPjklGDGcsuqqXrPZdeM6RkHJIhMorEmvpMiF1I1FzFdhQ?purpose=inline)

[mylinking.com](https://www.mylinking.com/news/tcp-vs-udp-demystifying-the-reliability-vs-efficiency-debate/?utm_source=chatgpt.com)

### **TCP header format**

The TCP header has a minimum size of 20 bytes and a maximum size of 60 bytes.

| Field                 | Size                                | Purpose                                |
| --------------------- | ----------------------------------- | -------------------------------------- |
| Source port           | 16 bits                             | Identifies sending port                |
| Destination port      | 16 bits                             | Identifies receiving port              |
| Sequence number       | 32 bits                             | Identifies first data byte in segment  |
| Acknowledgment number | 32 bits                             | Next byte expected from the other side |
| Data offset           | 4 bits                              | TCP header length                      |
| Reserved              | 3 bits in the classic layout        | Reserved for future use                |
| Flags                 | 9 bits in the classic modern layout | Connection and control functions       |
| Window size           | 16 bits                             | Advertised receive window              |
| Checksum              | 16 bits                             | Error detection                        |
| Urgent pointer        | 16 bits                             | Urgent-data boundary information       |
| Options               | Variable                            | Additional capabilities                |
| Data                  | Variable                            | Application bytes                      |

The TCP header's control bits include the commonly studied flags SYN, ACK, FIN, RST, PSH, URG, ECE and CWR.

The Data Offset field specifies the TCP header length in 32-bit words.

## **2.7 UDP Datagram Structure**

UDP has a simple header of 8 bytes.

[UDP Header | Structure & Functions Explained for Networking](https://images.openai.com/static-rsc-4/ZY1FhxWpFK26wljONWIB8DCxgyGKFf1arhTPmmVt7-BmpSqkd8rr0W5S7xn_ckNK8CEz2PdF_Z676lZY1D7z1DvCncorhYsNS7yfXKf7mczD2SaCUU0923whToyLyLpdaihcdz2PxFuGuT2J_tXnBfDg4hJjnOnkox6NpyJYFrc?purpose=inline)

[youstable.com](https://www.youstable.com/blog/udp-user-datagram-protocol-header/?utm_source=chatgpt.com)

| Field            | Size     | Purpose                     |
| ---------------- | -------- | --------------------------- |
| Source port      | 16 bits  | Sending application port    |
| Destination port | 16 bits  | Receiving application port  |
| Length           | 16 bits  | UDP header plus data length |
| Checksum         | 16 bits  | Error detection             |
| Data             | Variable | Application payload         |

The UDP Length field includes the 8-byte UDP header.

Therefore:

\\[ \boxed{\text{UDP length}=8+\text{payload length}} \\]

Example:

If the UDP payload is 100 bytes:

\\[ \text{UDP length}=8+100=108\text{ bytes} \\]

UDP is specified in RFC 768.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.rfc-editor.org\&sz=32)

RFC Editor



## **2.8 TCP and UDP Checksum**

A checksum is used to detect corruption in transmitted data.

### **TCP checksum**

TCP uses a 16-bit checksum calculated over:

- TCP header.
- TCP data.
- IP pseudo-header.

The pseudo-header includes selected IP-layer information such as source address, destination address, protocol and transport length.

### **UDP checksum**

UDP also uses a 16-bit checksum.

It covers:

- UDP header.
- UDP data.
- IP pseudo-header.

In IPv4, a UDP checksum of zero means that no UDP checksum was transmitted.

In IPv6, UDP checksums are normally mandatory, with narrowly defined exceptions.

### **What happens if a checksum fails?**

The receiving transport implementation discards the corrupted segment or datagram.

For TCP, missing data can eventually be retransmitted through its reliability mechanisms.

UDP does not automatically retransmit the corrupted datagram.

**Important:** A checksum detects certain transmission errors. It is not encryption, authentication or a cryptographic integrity guarantee.

# **3. TCP Internals**

TCP is the most important protocol to understand deeply in this unit. Its behaviour explains why a network application can deliver data reliably even when the underlying IP network can lose, duplicate, delay or reorder packets.

## **3.1 Features of TCP**

TCP provides the following features:

| Feature               | Explanation                                         |
| --------------------- | --------------------------------------------------- |
| Connection-oriented   | Establishes a connection before data transfer       |
| Reliable              | Uses acknowledgements and retransmissions           |
| Ordered               | Delivers bytes to the application in sequence       |
| Full-duplex           | Both endpoints can send data simultaneously         |
| Byte-stream oriented  | Treats application data as a continuous byte stream |
| Flow-controlled       | Protects the receiver from excessive incoming data  |
| Congestion-controlled | Adapts sending behaviour to network conditions      |
| Error-detecting       | Uses a checksum to detect corruption                |
| Point-to-point        | A TCP connection has two endpoints                  |

### **TCP is a byte-stream protocol**

This is a particularly important concept for backend developers.

Suppose a client sends:

```
Message 1: HELLO
Message 2: WORLD
```

TCP does not preserve those two application message boundaries.

The receiving application may read:

```
Read 1: HEL
Read 2: LOWOR
Read 3: LD
```

The bytes are still delivered in the correct order, but the application must define its own message framing.

Common application-level framing methods include:

- Fixed-length messages.
- Delimiter-based messages.
- Length-prefixed messages.
- Structured framing protocols.

For example, a Go TCP server using `bufio.Reader` may read newline-delimited messages:

```
reader := bufio.NewReader(conn)

for {
    message, err := reader.ReadString('\n')
    if err != nil {
        break
    }

    fmt.Print(message)
}
```

The newline is an application-level delimiter. TCP itself does not understand where one application message ends and another begins.

## **3.2 TCP Header Fields**

The TCP header contains the information needed to manage a connection, track bytes, acknowledge data, control the receiver window and support error detection.

[PPT - Data and Computer Communications PowerPoint Presentation, free download - ID:2393754](https://images.openai.com/static-rsc-4/tsVgeXcKyoLJFmUVgvKzUsFbcqBU8uzuCQ4i-a9fuDcvIFhlN1fWIx7LlRV4M2zEtDmtwLstzFJUBreGn2An_WI7oaetlkUyAaui2dQwP6YddTzqA-7rHiH-DICyoC7spMtddeHg6JHsEoYEY7j9WZa7jghhJnOyLMF_9xsHLqE?purpose=inline)

[slideserve.com](https://www.slideserve.com/perdy/data-and-computer-communications-powerpoint-ppt-presentation?utm_source=chatgpt.com)

### **Important fields**

**1. Source Port — 16 bits**

Identifies the sending application endpoint.

**2. Destination Port — 16 bits**

Identifies the receiving application endpoint.

**3. Sequence Number — 32 bits**

Identifies the sequence number of the first data byte carried in the segment.

When SYN is set, the sequence number field carries the Initial Sequence Number (ISN).

**4. Acknowledgment Number — 32 bits**

When ACK is set, this indicates the next sequence number expected from the other endpoint.

**5. Data Offset — 4 bits**

Specifies the length of the TCP header in 32-bit words.

Minimum header:

\\[ 5\times4=20\text{ bytes} \\]

Maximum header:

\\[ 15\times4=60\text{ bytes} \\]

**6. Control Flags**

Used for connection setup, termination, reset, acknowledgement and other functions.

**7. Window Size — 16 bits**

Carries the receiver's advertised window, which is used for flow control.

**8. Checksum — 16 bits**

Detects corruption in the TCP header and data, using the IP pseudo-header as part of the checksum calculation.

**9. Urgent Pointer — 16 bits**

Used with the URG flag to identify the urgent-data boundary in the sequence space.

**10. Options**

Carries optional TCP capabilities, such as:

- Maximum Segment Size (MSS).
- Window Scale.
- Selective Acknowledgment (SACK).
- Timestamps.

## **3.3 TCP Sequence Numbers**

TCP uses sequence numbers to identify the positions of bytes in a connection's byte stream.

The sequence number is not simply the segment number.

It represents a byte position.

### **Example**

Suppose the client starts with:

```
Initial Sequence Number = 1000
```

It sends 500 bytes.

```
Sequence number = 1001
Data length     = 500 bytes
```

The transmitted data occupies byte sequence positions:

```
1001 through 1500
```

The receiver's next expected byte is:

```
1501
```

Therefore, the receiver sends:

```
ACK = 1501
```

**TCP byte sequence example**

**Client sends 500 bytes**

Sequence = 1001

Bytes 1001–1500

**Server receives all 500 bytes**

ACK = 1501

Next expected byte

### **Why does TCP use byte-based sequence numbers?**

Because TCP provides a byte stream rather than a message-oriented service.

Byte-based sequence numbering allows TCP to:

- Detect missing byte ranges.
- Reorder received data.
- Acknowledge cumulative progress.
- Retransmit missing portions.
- Handle segments of different sizes.

### **Important rule**

A SYN consumes one sequence number, and a FIN also consumes one sequence number.

A pure ACK without data or SYN/FIN does not consume a sequence number.

## **3.4 TCP Acknowledgment Numbers**

An acknowledgement number indicates the next byte the receiver expects.

It is cumulative.

Example:

Suppose the receiver has received bytes:

```
1001–2000
```

It sends:

```
ACK = 2001
```

This means all bytes before sequence number 2001 have been received in order.

### **Example with missing data**

Suppose a receiver expects byte 2001.

It receives:

```
Segment A: 2001–2500
Segment B: 3001–3500
```

The bytes 2501–3000 are missing.

The receiver may acknowledge:

```
ACK = 2501
```

The ACK tells the sender that the next expected contiguous byte is 2501.

If the later segment arrives out of order, TCP may generate duplicate ACKs for the same next-expected byte.

## **3.5 TCP Flags**

TCP flags are control bits in the TCP header.

**Important TCP flags**

**SYN**

Synchronize sequence numbers and initiate a connection.

**ACK**

Acknowledgement field is valid.

**FIN**

Sender has finished sending data in this direction.

**RST**

Reset or abort a connection.

**PSH**

Requests prompt delivery of received data to the application.

**URG**

Urgent pointer field is meaningful.

**ECE**

Used in Explicit Congestion Notification signalling.

**CWR**

Congestion Window Reduced indication.

### **SYN**

Used to initiate a TCP connection and synchronize sequence numbers.

Example:

```
Client → Server: SYN
```

### **ACK**

Indicates that the acknowledgement field is valid.

Example:

```
Client → Server: ACK = 5001
```

### **FIN**

Indicates that the sender has no more data to send in that direction.

It is used for orderly connection termination.

### **RST**

Resets a connection.

Example: A connection attempt to a closed TCP port commonly receives a TCP RST response.

### **PSH**

Requests that received data be pushed promptly toward the receiving application rather than waiting for additional data to accumulate.

It does not create application message boundaries and does not guarantee immediate application processing.

### **URG**

Indicates that the urgent pointer is meaningful.

Urgent data is an older TCP feature and is rarely used in modern application protocols.

### **ECE and CWR**

These flags participate in TCP Explicit Congestion Notification signalling.

- ECE can indicate congestion notification to the sender.
- CWR indicates that the sender has reduced its congestion window in response.

They are associated with ECN negotiation and congestion feedback.

## **3.6 TCP Connection Establishment**

TCP establishes a connection through a three-way handshake.

The purpose is to:

- Synchronize sequence numbers.
- Confirm that both endpoints can send and receive.
- Establish connection state.
- Negotiate TCP options.

The full process is covered in Section 4.

## **3.7 TCP Connection Termination**

TCP is full-duplex. Each endpoint has an independent sending direction.

Therefore, closing a TCP connection usually requires each endpoint to close its own sending direction.

This commonly produces four TCP segments.

### **Four-way termination**

Assume the client initiates the close.

**TCP four-way termination**

**Client**

**Server**

1\. FIN

Client → Server

Client finishes sending.

2\. ACK

Server → Client

Server acknowledges the FIN.

3\. FIN

Server → Client

Server finishes its own sending direction.

4\. ACK

Client → Server

Client acknowledges the server's FIN.

The two FINs are separate because each endpoint closes its own sending direction.

In some cases, the ACK and FIN can be combined into one segment, so the termination sequence may use fewer than four packets.

## **3.8 Half-Close Connection**

A half-close occurs when one endpoint has stopped sending data but can still receive data.

Example:

A client sends a request and then closes its sending direction.

The server can still send the response.

```
Client                         Server
  |                               |
  |------------ Data ------------>|
  |------------ FIN ------------>|
  |<----------- ACK --------------|
  |                               |
  |<-------- Response Data -------|
  |<----------- FIN --------------|
  |------------ ACK ------------>|
```

This is useful in protocols where the end of a request can be signalled while the response is still being sent.

In Go, a TCP connection supports half-close operations through methods such as `CloseWrite()` on `*net.TCPConn`.

Example:

```
tcpConn, ok := conn.(*net.TCPConn)
if ok {
    err := tcpConn.CloseWrite()
    if err != nil {
        log.Println(err)
    }
}
```

This closes the local sending direction while leaving the receiving direction available.

## **3.9 TIME_WAIT State**

TIME_WAIT is a TCP state entered by the endpoint that performs the active close after it sends the final ACK in the ordinary termination sequence.

It typically lasts for 2 × MSL in the traditional TCP model, where MSL is the Maximum Segment Lifetime.

### **Why does TIME_WAIT exist?**

**1. To allow retransmission of the final ACK**

Suppose the final ACK is lost.

The remote endpoint may retransmit its FIN.

The endpoint in TIME_WAIT can acknowledge the retransmitted FIN again.

**2. To protect new connections from delayed duplicate segments**

It helps ensure that old segments from a previous connection do not interfere with a new connection using the same endpoint pair.

### **Diagram**

```
Client                       Server
  |                             |
  |------------ FIN ----------->|
  |<----------- ACK ------------|
  |<----------- FIN ------------|
  |------------ ACK ----------->|
  |                             |
  |          TIME_WAIT          |
  |                             |
  |       Connection closes     |
```

### **Interview point**

TIME_WAIT is normally associated with the active closer, not automatically with the server or client.

Either endpoint can be the active closer.

## **3.10 CLOSE_WAIT State**

CLOSE_WAIT occurs when a TCP endpoint receives a FIN from the remote endpoint and acknowledges it, but its local application has not yet closed its own sending direction.

Example:

```
Remote endpoint sends FIN
          |
          v
Local TCP acknowledges FIN
          |
          v
      CLOSE_WAIT
          |
          v
Local application closes socket
          |
          v
       LAST_ACK
```

### **Why can CLOSE_WAIT become a problem?**

If an application fails to close its connections after the peer closes its sending direction, sockets can remain in CLOSE_WAIT.

A large number of persistent CLOSE_WAIT connections can indicate an application-level resource-management problem.

For a Go backend, this may suggest that code is not closing connections or is not handling connection termination correctly.

## **3.11 TCP State Transition Diagram**

[PPT - TCP PowerPoint Presentation, free download - ID:1183668](https://images.openai.com/static-rsc-4/A50GJh8Z92flonNbBCOhcggK8uMkFUCxt8yUK2iH7OY3bcGf2M6HhmF8epLCnLShpv45mWaDLWDURwBlNwEwM81q6f2oTPz-kWpNXS0eqD9TfAI8h1ldFlbjUooroXSogwgUyl0d_v4ewAbY1rhkH2CGz4vkOG0GpROOTg_rUzo?purpose=inline)

[slideserve.com](https://www.slideserve.com/johana/tcp?utm_source=chatgpt.com)

Important states:

| State        | Meaning                                                                      |
| ------------ | ---------------------------------------------------------------------------- |
| CLOSED       | No connection state                                                          |
| LISTEN       | Server waits for incoming connection requests                                |
| SYN-SENT     | Client has sent SYN and is waiting                                           |
| SYN-RECEIVED | SYN received and SYN-ACK sent                                                |
| ESTABLISHED  | Data can be exchanged                                                        |
| FIN-WAIT-1   | Local endpoint has sent FIN                                                  |
| FIN-WAIT-2   | Local FIN acknowledged; waiting for peer FIN                                 |
| CLOSE-WAIT   | Peer FIN received; local application has not closed                          |
| CLOSING      | Both sides sent FIN before receiving the other's FIN                         |
| LAST-ACK     | Waiting for acknowledgement of local FIN                                     |
| TIME-WAIT    | Waiting to ensure delayed segments expire and final ACK can be retransmitted |

## **3.12 Simultaneous Open and Simultaneous Close**

### **Simultaneous open**

A simultaneous open occurs when both endpoints actively initiate a TCP connection at approximately the same time.

Both endpoints send SYN.

Each receives the other's SYN, responds with SYN-ACK and then completes the handshake.

This is uncommon in ordinary client-server applications but is supported by TCP.

### **Simultaneous close**

A simultaneous close occurs when both endpoints send FIN before receiving the other's FIN.

Both may enter the CLOSING state and then move through TIME_WAIT after the required acknowledgement processing.

## **3.13 TCP Retransmission Timeout (RTO)**

TCP uses a retransmission timer to recover from lost data when acknowledgements do not arrive in time.

RTO stands for Retransmission Timeout.

### **Example**

Suppose a sender transmits:

```
Sequence = 1001
Length   = 500 bytes
```

The receiver should acknowledge:

```
ACK = 1501
```

But the ACK does not arrive.

When the RTO expires, the sender retransmits the earliest unacknowledged segment.

```
Sender                         Receiver
  |                                |
  |--------- Data ---------------->|
  |                                |
  |       ACK lost / delayed       |
  |                                |
  |       RTO expires               |
  |                                |
  |--------- Retransmission ------>|
  |<-------- ACK = 1501 -----------|
```

### **How is RTO calculated?**

TCP estimates round-trip time using measurements and a smoothed estimator.

Important variables:

- `SRTT`: Smoothed Round-Trip Time.
- `RTTVAR`: Round-Trip Time Variation.
- `RTO`: Retransmission Timeout.
- `G`: Clock granularity.
- `K`: A safety multiplier, normally 4 in the standard algorithm.

The basic calculation is:

\\[ \boxed{RTO=SRTT+\max(G,4\times RTTVAR)} \\]

When the first RTT measurement \\(R\\) is obtained:

\\[ SRTT=R \\]

\\[ RTTVAR=R/2 \\]

The estimator is then updated with later measurements.

If the timer repeatedly expires, TCP backs off the RTO, normally doubling it after each timeout, subject to implementation limits.

This prevents excessive retransmission attempts from adding further load to a struggling network.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.rfc-editor.org\&sz=32)

RFC Editor+1



### **Karn's Algorithm**

A retransmitted segment creates ambiguity:

If an ACK arrives, is it acknowledging the original transmission or the retransmission?

Karn's algorithm avoids taking an RTT sample from an ambiguous retransmitted segment.

TCP implementations use this principle when estimating RTT and RTO.

## **3.14 Duplicate Acknowledgements**

A duplicate ACK is an acknowledgement that repeats the same next-expected sequence number.

It can indicate that the receiver has received later data but is still missing an earlier byte range.

### **Example**

Sender transmits:

```
Segment 1: bytes 1001–1500
Segment 2: bytes 1501–2000
Segment 3: bytes 2001–2500
Segment 4: bytes 2501–3000
```

Suppose Segment 2 is lost.

The receiver gets Segment 1 and acknowledges:

```
ACK = 1501
```

It receives Segment 3, but bytes 1501–2000 are missing.

It sends another:

```
ACK = 1501
```

It receives Segment 4 and may send another:

```
ACK = 1501
```

The sender observes duplicate ACKs.

This suggests that later data is arriving while an earlier range remains missing.

## **3.15 Fast Retransmission**

Fast retransmission allows TCP to retransmit a segment before the retransmission timeout expires.

In classic TCP fast retransmit, three duplicate ACKs are used as a loss indication.

```
Sender                         Receiver
  |                                |
  |------ Segment 1 -------------->|
  |------ Segment 2 ---X (lost)    |
  |------ Segment 3 -------------->|
  |<----- Duplicate ACK -----------|
  |------ Segment 4 -------------->|
  |<----- Duplicate ACK -----------|
  |------ Segment 5 -------------->|
  |<----- Duplicate ACK -----------|
  |                                |
  |------ Retransmit Segment 2 --->|
```

This is faster than waiting for the RTO timer.

Modern TCP loss-recovery algorithms can use more advanced information, including SACK, rather than relying only on the classic three-duplicate-ACK rule.

## **3.16 TCP Keepalive**

TCP Keepalive is a mechanism that can check whether an otherwise idle TCP connection's peer is still reachable.

An endpoint can send a keepalive probe after a configured period of inactivity.

If the peer responds, the connection is still functioning.

If repeated probes fail, the connection may be considered dead.

### **Why is it useful?**

- Detecting broken peer connections.
- Cleaning up stale connections.
- Detecting certain network failures.
- Maintaining long-lived connections.

### **Keepalive vs application heartbeat**

| TCP Keepalive                             | Application heartbeat                     |
| ----------------------------------------- | ----------------------------------------- |
| Operates at transport level               | Operates at application level             |
| Tests peer/network responsiveness         | Can test application-level responsiveness |
| Does not prove the application is healthy | Can verify application-specific health    |
| OS and socket configuration dependent     | Defined by the application protocol       |

For backend systems, an application heartbeat can be more meaningful than TCP Keepalive because a machine may respond at the TCP level even if its application is stuck.

# **4. TCP Three-Way Handshake — Complete Deep Explanation**

High interview priority

The TCP three-way handshake is the process through which two endpoints establish a TCP connection and synchronize their initial sequence numbers.

The three steps are:

1. SYN.
2. SYN-ACK.
3. ACK.

But understanding the exact sequence and acknowledgement calculations is more important than memorizing these names.

## **4.1 Before the Connection**

Suppose a client wants to connect to a web server.

```
Client:
192.168.1.10:52000

Server:
203.0.113.20:443
```

Before the connection:

- The server application is listening on port 443.
- The server TCP endpoint is in LISTEN.
- The client is not yet connected.
- No established TCP connection exists.

## **4.2 Step 1 — SYN**

The client sends a SYN segment to the server.

Suppose the client's Initial Sequence Number is:

\\[ ISN_C=1000 \\]

The segment contains:

```
SYN = 1
Sequence Number = 1000
```

The client moves into:

```
SYN-SENT
```

The server receives the SYN and creates state for the connection request.

## **4.3 Step 2 — SYN-ACK**

The server responds with a segment containing both SYN and ACK flags.

Suppose the server's Initial Sequence Number is:

\\[ ISN_S=5000 \\]

The server sends:

```
SYN = 1
ACK = 1

Sequence Number = 5000
Acknowledgment Number = 1001
```

Why is the acknowledgement number 1001?

Because the client sent SYN with sequence number 1000, and SYN consumes one sequence number.

\\[ ACK=1000+1=1001 \\]

The server acknowledges the client's SYN and sends its own ISN.

The server enters:

```
SYN-RECEIVED
```

## **4.4 Step 3 — ACK**

The client receives the server's SYN-ACK.

It sends:

```
ACK = 1

Sequence Number = 1001
Acknowledgment Number = 5001
```

Why 5001?

Because the server's SYN consumes one sequence number.

\\[ ACK=5000+1=5001 \\]

The client enters:

```
ESTABLISHED
```

When the server receives the final ACK, it also enters:

```
ESTABLISHED
```

**Complete three-way handshake**

**Client**

192.168.1.10:52000

**Server**

203.0.113.20:443

**1. SYN**

SEQ = 1000

Client → Server

**2. SYN + ACK**

SEQ = 5000

ACK = 1001

Server → Client

**3. ACK**

SEQ = 1001

ACK = 5001

Client → Server

ESTABLISHED

ESTABLISHED

## **4.5 Why Does TCP Need a Three-Way Handshake?**

The handshake has several purposes.

### **1. Synchronizing sequence numbers**

Both endpoints communicate their initial sequence numbers.

The client communicates its ISN.

The server communicates its ISN.

This allows each side to track the byte stream independently.

### **2. Confirming bidirectional communication**

The client knows that the server received its SYN because the server acknowledges it.

The server knows that the client received its SYN because the client acknowledges the server's SYN.

This confirms that both directions of the handshake are working.

### **3. Negotiating TCP options**

The SYN and SYN-ACK can carry TCP options.

Examples:

- MSS.
- Window Scale.
- SACK Permitted.
- Timestamps.

These options allow the endpoints to negotiate capabilities.

## **4.6 Why Not a Two-Way Handshake?**

Suppose only two messages were exchanged:

```
Client → Server: SYN
Server → Client: ACK
```

The client might know that the server received its SYN.

But the server would not have confirmation that the client received the server's sequence information.

The third message completes the mutual synchronization process.

It helps prevent old or delayed connection requests from being incorrectly treated as a fully established new connection.

## **4.7 What Happens if a Handshake Packet Is Lost?**

### **Case 1: SYN is lost**

```
Client ---- SYN ----X---- Server
```

The server does not receive the SYN.

The client waits for a response.

After the retransmission timer expires, it can retransmit the SYN.

### **Case 2: SYN-ACK is lost**

```
Client ---- SYN --------> Server
Client <--- SYN-ACK --X-- Server
```

The server has entered SYN-RECEIVED and is waiting for the final ACK.

The client has not received the SYN-ACK.

The client retransmits SYN after timeout.

The server can retransmit SYN-ACK in response.

### **Case 3: Final ACK is lost**

```
Client ---- SYN --------> Server
Client <--- SYN-ACK ----- Server
Client ---- ACK -----X--> Server
```

The client believes the connection is established.

The server is still in SYN-RECEIVED.

If the server retransmits SYN-ACK, the client can respond with another ACK.

Eventually, the server can receive the ACK and enter ESTABLISHED.

## **4.8 What Happens if the Server Port Is Closed?**

Suppose the client tries to connect to:

```
203.0.113.20:9999
```

But no application is listening on that TCP port.

A typical response is a TCP segment with the RST flag set.

```
Client                         Server
  |                               |
  |----------- SYN -------------->|
  |                               |
  |<----------- RST ---------------|
  |                               |
Connection refused
```

The operating system may report:

```
Connection refused
```

The exact error shown to the application depends on the OS and network conditions.

If a firewall silently drops the packet instead, the client may wait and eventually time out.

## **4.9 What Happens When a Server Is Listening?**

If the server is listening on the requested port and accepts the connection, the handshake completes and the connection enters ESTABLISHED.

A listening socket and an established socket are different:

- LISTEN: waits for connection requests.
- ESTABLISHED: represents an active TCP connection.

A server can have one listening socket and many established connections on the same destination port.

## **4.10 Handshake Calculation Practice**

Given:

```
Client ISN = 15000
Server ISN = 70000
```

Find all sequence and acknowledgement numbers.

**Step 1: Client SYN**

```
SEQ = 15000
```

**Step 2: Server SYN-ACK**

\\[ ACK=15000+1=15001 \\]

```
SEQ = 70000
ACK = 15001
```

**Step 3: Client ACK**

\\[ ACK=70000+1=70001 \\]

```
SEQ = 15001
ACK = 70001
```

Final result

| Segment        | SEQ   | ACK   |
| -------------- | ----- | ----- |
| Client SYN     | 15000 | —     |
| Server SYN-ACK | 70000 | 15001 |
| Client ACK     | 15001 | 70001 |

## **4.11 What Happens When Data Is Sent After the Handshake?**

Suppose the client now sends 500 bytes.

The next sequence number is:

```
15001
```

The client sends:

```
SEQ = 15001
Data length = 500
```

The server acknowledges:

\\[ 15001+500=15501 \\]

Therefore:

```
ACK = 15501
```

This demonstrates how sequence numbers track data bytes after connection establishment.

# **5. Flow Control in TCP**

High interview priority

## **5.1 What is Flow Control?**

Flow control is the mechanism that prevents a sender from transmitting data faster than the receiver can accept and buffer it.

The sender may have a fast network connection and a powerful CPU, while the receiver may have limited memory or be processing data slowly.

Without flow control, the receiver's buffer could overflow.

### **Real-world example**

Suppose:

- Sender can transmit at 100 MB/s.
- Receiver application can process only 10 MB/s.

If the sender continuously transmits at 100 MB/s, the receiver may not be able to keep up.

TCP uses receiver-advertised window information to regulate the amount of unacknowledged data the sender can have in flight.

## **5.2 Receiver Buffer**

A receiver buffer is memory allocated by the TCP implementation to store received but not yet consumed data.

Example:

```
Receiver TCP Buffer
+--------------------------+
| Received data            |
|                          |
| Waiting for application  |
|                          |
| Free buffer space        |
+--------------------------+
```

Suppose the buffer capacity is 10,000 bytes.

The receiver has already buffered 6,000 bytes.

Remaining free space:

\\[ 10,000-6,000=4,000\text{ bytes} \\]

The receiver may advertise a receive window of 4,000 bytes, subject to TCP's window-update and implementation rules.

## **5.3 Advertised Receive Window (rwnd)**

The advertised receive window tells the sender how much additional data the receiver is currently willing to accept.

This is a receiver-side flow-control limit.

Example:

```
Receiver advertises:

rwnd = 5000 bytes
```

The sender should not have more than 5,000 bytes of unacknowledged data outstanding relative to the receiver's advertised window.

The receive window is communicated through the TCP Window field.

## **5.4 Sliding Window Mechanism**

TCP uses a sliding-window mechanism to allow multiple bytes to be in flight without waiting for an ACK after every segment.

### **Stop-and-Wait approach**

The sender sends one segment and waits for acknowledgement before sending the next.

```
Sender                         Receiver
  |                                |
  |---------- Segment 1 ---------->|
  |<------------- ACK -------------|
  |---------- Segment 2 ---------->|
  |<------------- ACK -------------|
```

This is simple but inefficient on networks with high round-trip times.

### **Sliding Window approach**

The sender can transmit multiple segments before receiving acknowledgements, as long as the sending window permits it.

```
Sender                         Receiver
  |                                |
  |---------- Segment 1 ---------->|
  |---------- Segment 2 ---------->|
  |---------- Segment 3 ---------->|
  |<------------- ACK -------------|
  |---------- Segment 4 ---------->|
```

The sender's window slides forward as acknowledgements arrive.

[TCP Send Window, Receive Window, and How it Works | by Carson | Medium](https://images.openai.com/static-rsc-4/094U2LKIgqeqw7m9OtSZhzkE6WxLFlbN_DCQ1ZAFSo0kaok-kVV1pLELgxjwlkeUylg7VVwg0LGks5WBq4v7FZUN_5D6m5JnCl4aJJM9dGGo8oLFTYzqR1dJZqIfcEiCx_yxWi5Fvq2KoVLJpwlZlgcSS_CH3EWRIXRxzZl9Ldk?purpose=inline)

[cabulous.medium.com](https://cabulous.medium.com/tcp-send-window-receive-window-and-how-it-works-8629a4fad9ec?utm_source=chatgpt.com)

## **5.5 TCP Window Size**

The TCP Window field is 16 bits wide.

Without window scaling, the maximum value represented directly is:

\\[ 2^{16}-1=65,535\text{ bytes} \\]

That can be too small for high-bandwidth, high-latency networks.

TCP therefore supports the Window Scale option.

## **5.6 Zero Window**

A zero window occurs when the receiver advertises that it has no available receive-buffer space.

Example:

```
Receiver:

Buffer capacity = 10,000 bytes
Occupied        = 10,000 bytes
Available       = 0 bytes
```

It advertises:

```
rwnd = 0
```

The sender stops sending ordinary new data covered by that receive-window limit.

It must still be able to send window probes as specified by TCP behaviour.

### **Diagram**

```
Sender                         Receiver
  |                                |
  |---------- Data --------------->|
  |<--------- Window = 0 -----------|
  |                                |
  |     Stop normal data sending   |
  |                                |
  |<----- Window Update > 0 --------|
  |                                |
  |------ Resume sending ---------->|
```

## **5.7 Zero Window Probe**

A zero-window probe is used to check whether the receiver's advertised window has opened again.

Without probing, a sender might wait indefinitely if the receiver's window-update advertisement is lost.

The sender periodically probes the receiver.

If the receiver has available buffer space, it can advertise a nonzero window.

This allows data transfer to resume.

### **Important distinction**

A zero-window probe is related to receiver flow control, not network congestion.

## **5.8 TCP Window Scaling**

The original 16-bit Window field limits the maximum advertised window to 65,535 bytes.

Window scaling allows larger receive windows.

It uses a shift count negotiated during the TCP handshake.

\\[ \boxed{\text{Effective window}=\text{Window field}\times2^{shift}} \\]

### **Example**

Suppose:

```
Window field = 20,000
Shift        = 4
```

Then:

\\[ 20,000\times2^4 \\]

\\[ 20,000\times16 \\]

\\[ \boxed{320,000\text{ bytes}} \\]

The Window Scale option is negotiated in SYN segments, and both endpoints must support and negotiate it for scaling to be used in the connection.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.rfc-editor.org\&sz=32)

RFC Editor



## **5.9 Stop-and-Wait vs Sliding Window**

| Feature          | Stop-and-Wait           | Sliding Window                                        |
| ---------------- | ----------------------- | ----------------------------------------------------- |
| Outstanding data | One unit                | Multiple units                                        |
| Efficiency       | Lower on high-RTT links | Higher                                                |
| Buffer use       | Simple                  | Requires window management                            |
| Throughput       | Limited                 | Can fill the available path capacity more effectively |
| Complexity       | Low                     | Higher                                                |
| Example          | Basic ARQ model         | TCP flow control                                      |

## **5.10 Bandwidth-Delay Product (BDP)**

The Bandwidth-Delay Product is a very important networking concept.

It estimates the amount of data that can be in transit on a path when the path is fully utilised.

\\[ \boxed{BDP=Bandwidth\times RTT} \\]

Use consistent units.

### **Numerical example**

Suppose:

```
Bandwidth = 100 Mbps
RTT       = 50 ms
```

Convert:

\\[ 100\text{ Mbps}=100,000,000\text{ bits/s} \\]

\\[ 50\text{ ms}=0.05\text{ s} \\]

Then:

\\[ BDP=100,000,000\times0.05 \\]

\\[ BDP=5,000,000\text{ bits} \\]

Convert to bytes:

\\[ \frac{5,000,000}{8}=625,000\text{ bytes} \\]

Answer

The path needs approximately 625 KB of data in flight to fully utilise 100 Mbps at 50 ms RTT, assuming no other bottlenecks.

This explains why large TCP windows are important on high-bandwidth, high-latency paths.

# **6. Error Control in the Transport Layer**

## **6.1 What is Error Control?**

Error control is the set of mechanisms used to detect and recover from errors such as:

- Lost data.
- Corrupted data.
- Duplicate data.
- Out-of-order data.

TCP provides reliable data transfer using sequence numbers, acknowledgements, checksums and retransmission mechanisms.

UDP detects certain corruption through its checksum but does not itself recover lost datagrams.

## **6.2 Reliable Data Transfer**

Reliable data transfer means that the receiving application gets the required data correctly and in order, according to the protocol's delivery guarantees.

TCP uses several mechanisms:

1. Sequence numbers.
2. Acknowledgements.
3. Checksum.
4. Retransmission.
5. Timers.
6. Duplicate detection.
7. Reordering.

### **Example**

Sender transmits:

```
Segment 1
Segment 2
Segment 3
```

Suppose Segment 2 is lost.

TCP detects that the receiver is still expecting the byte range from Segment 2.

It can retransmit the missing data.

The receiver then reconstructs the ordered byte stream.

## **6.3 Automatic Repeat Request (ARQ)**

ARQ stands for Automatic Repeat reQuest.

It is a family of error-control mechanisms that use acknowledgements and retransmissions to recover from transmission errors or losses.

The three major ARQ protocols in this syllabus are:

- Stop-and-Wait ARQ.
- Go-Back-N ARQ.
- Selective Repeat ARQ.

These are fundamental reliability models. TCP uses cumulative acknowledgements and sliding-window loss recovery, and can use SACK; it is not simply identical to any one textbook ARQ protocol.

## **6.4 Stop-and-Wait ARQ**

In Stop-and-Wait ARQ, the sender transmits one frame and waits for its acknowledgement.

If an ACK does not arrive before the timeout, the sender retransmits.

### **Working**

```
Sender                         Receiver
  |                                |
  |---------- Frame 0 ------------>|
  |<------------- ACK 0 -----------|
  |---------- Frame 1 ------------>|
  |<------------- ACK 1 -----------|
```

### **If the frame is lost**

```
Sender                         Receiver
  |                                |
  |---------- Frame 0 -----X        |
  |                                |
  |       Timeout                  |
  |                                |
  |---------- Frame 0 ------------>|
  |<------------- ACK 0 -----------|
```

### **Sequence numbers**

Stop-and-Wait ARQ commonly uses a one-bit sequence number alternating between 0 and 1.

This helps distinguish a new frame from a retransmitted duplicate.

### **Advantages**

- Simple to implement.
- Requires little buffering.
- Easy to understand.

### **Disadvantages**

- Poor link utilisation when RTT is large.
- Sender waits after every frame.
- Throughput is limited.

## **6.5 Go-Back-N ARQ**

Go-Back-N is a sliding-window ARQ protocol.

The sender can transmit multiple frames before receiving acknowledgements.

If a frame is lost, the sender retransmits the missing frame and all subsequent unacknowledged frames in the window.

### **Example**

Suppose the sender transmits:

```
Frame 1
Frame 2
Frame 3
Frame 4
Frame 5
```

Frame 3 is lost.

The receiver gets:

```
Frame 1
Frame 2
Frame 4
Frame 5
```

Assuming the usual Go-Back-N receiver behaviour, it discards out-of-order frames and continues acknowledging the last contiguous frame received.

The sender eventually retransmits:

```
Frame 3
Frame 4
Frame 5
```

**Go-Back-N ARQ**

**Sender sends:** 1 → 2 → 3 → 4 → 5

**Receiver gets:** 1 → 2 → 4 → 5

**Frame 3 missing**

**Sender retransmits:** 3 → 4 → 5

### **Advantages**

- More efficient than Stop-and-Wait.
- Multiple frames can be in transit.
- Receiver logic is relatively simple.

### **Disadvantages**

- One lost frame can cause retransmission of many correctly received frames.
- Can waste bandwidth.

## **6.6 Selective Repeat ARQ**

Selective Repeat retransmits only the frames that are missing or corrupted.

The receiver can accept and buffer out-of-order frames.

### **Example**

Sender sends:

```
1, 2, 3, 4, 5
```

Frame 3 is lost.

Receiver gets:

```
1, 2, 4, 5
```

The receiver buffers Frames 4 and 5 and indicates that Frame 3 is missing.

The sender retransmits only:

```
3
```

After receiving Frame 3, the receiver can assemble the ordered data.

### **Advantages**

- Avoids retransmitting correctly received frames.
- Efficient when losses are limited.
- Supports out-of-order buffering.

### **Disadvantages**

- More complex receiver implementation.
- Requires buffering.
- Requires more selective acknowledgement state.

## **6.7 Stop-and-Wait vs Go-Back-N vs Selective Repeat**

| Feature                | Stop-and-Wait         | Go-Back-N                                           | Selective Repeat                |
| ---------------------- | --------------------- | --------------------------------------------------- | ------------------------------- |
| Window                 | 1                     | Multiple                                            | Multiple                        |
| Out-of-order buffering | Not needed            | Normally not used for accepted delivery             | Yes                             |
| Lost-frame recovery    | Retransmit one        | Retransmit missing and following outstanding frames | Retransmit only missing frames  |
| Efficiency             | Low on long-RTT links | Better                                              | Often more efficient under loss |
| Complexity             | Low                   | Medium                                              | High                            |

## **6.8 Cumulative Acknowledgement**

A cumulative ACK acknowledges all bytes received in order up to a particular point.

Example:

Receiver expects byte 1001.

It receives bytes:

```
1001–1500
1501–2000
2001–2500
```

It can acknowledge:

```
ACK = 2501
```

This acknowledges all bytes before 2501.

### **Why is it useful?**

- Reduces the number of individual acknowledgements needed.
- Gives the sender a clear indication of contiguous progress.
- Supports TCP's byte-stream reliability.

## **6.9 Selective Acknowledgement (SACK)**

SACK is a TCP option that allows the receiver to report non-contiguous blocks of data it has received.

Without SACK, cumulative ACKs alone tell the sender only the next missing byte.

With SACK, the receiver can additionally identify later byte ranges that have already arrived.

### **Example**

Sender transmits:

```
1001–1500
1501–2000
2001–2500
2501–3000
3001–3500
```

Suppose the second segment is lost.

Receiver gets:

```
1001–1500
2001–2500
2501–3000
3001–3500
```

The cumulative ACK is:

```
ACK = 1501
```

SACK information can indicate that the following block was received:

```
2001–3500
```

The sender now knows that the missing range is 1501–2000, while the later data is already buffered at the receiver.

It can retransmit the missing range rather than blindly retransmitting all later data.

## **6.10 Lost, Duplicate and Out-of-Order Packet Handling**

### **Lost segment**

A segment fails to reach the receiver.

TCP can detect loss using:

- Retransmission timeout.
- Duplicate ACKs.
- SACK-based loss recovery.

### **Duplicate segment**

A segment is transmitted more than once.

The receiver uses sequence numbers to recognize already received bytes and avoid delivering duplicate data to the application.

### **Out-of-order segment**

A later segment arrives before an earlier segment.

TCP can retain out-of-order data in its receive buffer, but the application receives an ordered byte stream.

### **Summary**

| Problem                        | TCP mechanism                                            |
| ------------------------------ | -------------------------------------------------------- |
| Lost data                      | Retransmission                                           |
| Corrupted segment              | Checksum detection, then recovery through retransmission |
| Duplicate data                 | Sequence numbers                                         |
| Out-of-order arrival           | Sequence numbers and reassembly                          |
| Missing acknowledgement        | Timeout or duplicate ACK-based recovery                  |
| Multiple non-contiguous losses | SACK-assisted recovery when negotiated                   |

# **7. TCP Congestion Control**

Very high interview priority

## **7.1 What is Network Congestion?**

Network congestion occurs when the amount of traffic offered to a network exceeds the capacity of its links, buffers or processing resources.

This can cause:

- Increased queueing delay.
- Packet loss.
- Retransmissions.
- Reduced throughput.
- Unstable network behaviour.

### **Real-world example**

Suppose a network link supports 100 Mbps.

But many senders collectively attempt to transmit 500 Mbps.

The link cannot deliver all the offered traffic.

Packets accumulate in router buffers.

When buffers become full, packets may be dropped.

**Network congestion**

**Sender A — 200 Mbps**

**Sender B — 200 Mbps**

**Sender C — 100 Mbps**

**Router queue**

Congestion

Traffic offered: 500 Mbps

**Output link: 100 Mbps**

Queue builds up; packets may be dropped

## **7.2 Flow Control vs Congestion Control**

This is one of the most frequently asked interview questions.

### **Flow Control**

Flow control protects the receiver.

It answers:

> Can the receiver handle the amount of data being sent?

It uses the receiver-advertised window, `rwnd`.

### **Congestion Control**

Congestion control protects the network.

It answers:

> Can the network path handle the amount of data being injected?

It uses the congestion window, `cwnd`.

### **Comparison**

| Feature      | Flow Control                   | Congestion Control              |
| ------------ | ------------------------------ | ------------------------------- |
| Protects     | Receiver                       | Network                         |
| Main concern | Receiver buffer capacity       | Network capacity and congestion |
| TCP variable | `rwnd`                         | `cwnd`                          |
| Feedback     | Receiver-advertised window     | ACKs, loss signals and ECN      |
| Purpose      | Avoid receiver buffer overflow | Avoid excessive network load    |

## **7.3 Congestion Window (cwnd)**

The congestion window is a sender-side limit on the amount of outstanding data that TCP can have in flight.

It represents the sender's estimate of how much data the network path can accommodate.

It is different from the receive window.

## **7.4 Slow Start Threshold (ssthresh)**

The Slow Start Threshold determines when TCP transitions from slow start to congestion avoidance.

- If `cwnd` is below `ssthresh`, TCP generally uses slow start.
- Once `cwnd` reaches or exceeds `ssthresh`, TCP uses congestion avoidance.

The exact response to loss and the value of `ssthresh` depend on the congestion-control algorithm and loss-recovery mechanism.

## **7.5 How&#x20;**`cwnd`**&#x20;and&#x20;**`rwnd`**&#x20;Work Together**

The amount of outstanding data TCP is allowed to send is limited by the smaller of the congestion window and the receiver window.

\\[ \boxed{\text{Effective sending window}=\min(cwnd,rwnd)} \\]

Example:

```
cwnd = 20,000 bytes
rwnd = 10,000 bytes
```

Then:

\\[ \min(20,000,10,000)=10,000 \\]

TCP is limited by the receiver's advertised window.

Another example:

```
cwnd = 5,000 bytes
rwnd = 20,000 bytes
```

Then:

\\[ \min(5,000,20,000)=5,000 \\]

TCP is limited by congestion control.

**Important:** This describes the window limit on outstanding data, not a guarantee that the sender will always transmit that amount. Application data availability, pacing, receiver state and other constraints also matter.

## **7.6 Slow Start**

Slow Start is a congestion-control algorithm used to increase the sending window rapidly when a connection begins or restarts after certain congestion events.

Despite the name, it can grow exponentially in terms of the congestion window per RTT.

A simplified textbook example starts with:

```
Initial cwnd = 1 MSS
```

Suppose each ACK increases `cwnd` by one MSS.

With one full window acknowledged per RTT, the approximate growth is:

| RTT | cwnd   |
| --- | ------ |
| 0   | 1 MSS  |
| 1   | 2 MSS  |
| 2   | 4 MSS  |
| 3   | 8 MSS  |
| 4   | 16 MSS |
| 5   | 32 MSS |

This is approximately exponential growth.

The actual initial congestion window and implementation behaviour are defined by TCP standards and modern congestion-control algorithms.

## **7.7 Congestion Avoidance**

When `cwnd` reaches the slow-start threshold, TCP generally enters congestion avoidance.

During congestion avoidance, TCP increases its congestion window much more slowly, approximately linearly: about one MSS per RTT in the classic model.

Example:

```
RTT 1: 16 MSS
RTT 2: 17 MSS
RTT 3: 18 MSS
RTT 4: 19 MSS
RTT 5: 20 MSS
```

This is intended to probe for additional available capacity without rapidly increasing the sending rate.

## **7.8 Slow Start vs Congestion Avoidance**

**Congestion window growth**

Conceptual graph: exponential-like growth in slow start followed by approximately linear growth in congestion avoidance.

## **7.9 AIMD — Additive Increase Multiplicative Decrease**

AIMD is a congestion-control principle.

It combines:

- Additive Increase: gradually increase the sending window when the network appears uncongested.
- Multiplicative Decrease: reduce the sending window significantly when congestion is detected.

### **Example**

Suppose:

```
cwnd = 20 MSS
```

After congestion is detected, a classic AIMD-style reaction may reduce the window to approximately half:

\\[ cwnd=\frac{20}{2}=10\ MSS \\]

Then the sender increases the window gradually again.

### **Why is AIMD useful?**

- It probes for available network capacity.
- It reacts to congestion.
- It supports fairness properties under appropriate conditions.
- It helps prevent persistent network overload.

## **7.10 Fast Retransmit**

Fast Retransmit uses duplicate ACKs to infer that a segment has likely been lost.

In classic TCP:

After receiving three duplicate ACKs, the sender retransmits the missing segment without waiting for the retransmission timer.

This improves recovery speed.

## **7.11 Fast Recovery**

Fast Recovery is associated with TCP congestion-control behaviour after fast retransmit.

Instead of dropping immediately into the original slow-start behaviour after every fast retransmit event, TCP Reno uses a fast-recovery mechanism.

It reduces the congestion window and then continues transmission using the recovery algorithm.

The details differ among TCP variants.

## **7.12 TCP Tahoe**

TCP Tahoe is an early congestion-control variant.

Its main characteristics include:

- Slow Start.
- Congestion Avoidance.
- Fast Retransmit.

When congestion is detected through packet loss, Tahoe reduces `ssthresh` and resets `cwnd` to a small initial value, then uses slow start.

## **7.13 TCP Reno**

TCP Reno builds on Tahoe by adding Fast Recovery.

When the sender receives three duplicate ACKs:

1. It infers a likely segment loss.
2. It performs fast retransmission.
3. It reduces the congestion window.
4. It enters fast recovery.
5. It avoids restarting slow start immediately.

In the classic Reno model, a retransmission timeout triggers a more severe response, returning to slow start.

## **7.14 TCP Tahoe vs Reno**

| Feature                      | Tahoe                               | Reno                               |
| ---------------------------- | ----------------------------------- | ---------------------------------- |
| Slow Start                   | Yes                                 | Yes                                |
| Congestion Avoidance         | Yes                                 | Yes                                |
| Fast Retransmit              | Yes                                 | Yes                                |
| Fast Recovery                | No                                  | Yes                                |
| Three duplicate ACK response | Retransmit and return to slow start | Retransmit and enter fast recovery |
| Typical response to timeout  | Return to slow start                | Return to slow start               |

## **7.15 TCP CUBIC**

TCP CUBIC is a congestion-control algorithm designed for high-bandwidth, long-distance networks.

Instead of relying only on Reno's linear window growth, CUBIC uses a cubic function of time since the last congestion event.

The idea is to:

- Grow more aggressively when far below a previous congestion point.
- Grow more cautiously near the previous maximum.
- Continue probing beyond that point.

CUBIC is widely deployed in Linux systems.

Its current specification is RFC 9438.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.rfc-editor.org\&sz=32)

RFC Editor



## **7.16 TCP BBR**

BBR stands for Bottleneck Bandwidth and Round-trip propagation time.

It is a model-based congestion-control algorithm.

Rather than relying only on packet loss as a congestion signal, BBR estimates:

- Bottleneck bandwidth.
- Minimum round-trip propagation time.

It uses these estimates to control the amount and rate of data injected into the network.

### **BBR vs traditional loss-based congestion control**

| Traditional loss-based approach             | BBR                                                |
| ------------------------------------------- | -------------------------------------------------- |
| Uses loss as an important congestion signal | Models bottleneck bandwidth and propagation delay  |
| May build large queues before loss occurs   | Attempts to operate around estimated path capacity |
| Window growth responds to ACKs and loss     | Uses a bandwidth/RTT model                         |
| Example: Reno/CUBIC                         | BBR                                                |

BBR versions and deployment behaviour differ; it should not be treated as a simple replacement formula for every TCP network.

## **7.17 ECN — Explicit Congestion Notification**

ECN allows network devices to signal congestion without necessarily dropping packets.

Normally, a router under congestion may drop packets when its queue becomes full.

With ECN enabled, a router can mark eligible packets to indicate congestion.

The receiver then informs the sender through TCP's ECN signalling.

### **Simplified working**

```
Sender
  |
  | Packet with ECN capability
  v
Congested Router
  |
  | Marks packet instead of dropping it
  v
Receiver
  |
  | Sends congestion feedback
  v
Sender reduces sending rate/window
```

### **Important TCP flags**

- ECE: ECN Echo.
- CWR: Congestion Window Reduced.

ECN is specified in RFC 3168, with later extensions and updates.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.rfc-editor.org\&sz=32)

RFC Editor



## **7.18 TCP Congestion Control — Complete Comparison**

| Algorithm | Main idea                      | Response to congestion                                                                   |
| --------- | ------------------------------ | ---------------------------------------------------------------------------------------- |
| Tahoe     | Loss-based classic TCP         | Fast retransmit, then slow start                                                         |
| Reno      | Tahoe + Fast Recovery          | Retransmit and recover without immediate full restart after classic triple duplicate ACK |
| CUBIC     | Cubic window growth            | Adjusts based on time from previous congestion event                                     |
| BBR       | Model-based                    | Estimates bandwidth and propagation RTT                                                  |
| ECN       | Explicit congestion signalling | Network marks packets to signal congestion                                               |

## **7.19 Worked Example —&#x20;**`cwnd`**&#x20;and&#x20;**`rwnd`

Given:

```
cwnd = 32 KB
rwnd = 20 KB
```

Find the maximum amount of outstanding data permitted by these two windows.

\\[ \text{Effective window}=\min(32,20) \\]

\\[ \boxed{20\text{ KB}} \\]

Now suppose:

```
cwnd = 12 KB
rwnd = 50 KB
```

Then:

\\[ \text{Effective window}=\min(12,50) \\]

\\[ \boxed{12\text{ KB}} \\]

### **Interpretation**

- In the first case, the receiver window is the bottleneck.
- In the second case, the congestion window is the bottleneck.

This is the fundamental relationship between flow control and congestion control in TCP.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.rfc-editor.org\&sz=32)

RFC Editor+1



# **8. UDP — User Datagram Protocol**

## **8.1 Introduction to UDP**

UDP is a connectionless transport-layer protocol that sends independent datagrams from one application endpoint to another.

Unlike TCP, UDP does not establish a connection before transmitting data.

It has a small header and does not provide built-in reliability, retransmission, ordering, flow control or congestion control.

UDP is specified in RFC 768.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.rfc-editor.org\&sz=32)

RFC Editor



### **UDP working**

Suppose an application wants to send three messages.

```
Sender                         Receiver
  |                                |
  |--------- Datagram 1 ---------->|
  |--------- Datagram 2 ---------->|
  |--------- Datagram 3 ---------->|
```

Each datagram is independent.

The network may deliver them in a different order, duplicate them or lose them.

UDP itself does not correct these conditions.

## **8.2 Features of UDP**

1. Connectionless communication.
2. Small header.
3. Low protocol overhead.
4. Message-oriented communication.
5. No built-in retransmission.
6. No built-in flow control.
7. No built-in congestion control.
8. Supports broadcast and multicast through IP networking.
9. Uses port numbers for process-level delivery.
10. Provides a checksum for error detection.

## **8.3 UDP Header Structure**

The UDP header is only 8 bytes.

[TCP-UDP](https://images.openai.com/static-rsc-4/Q4VCLAkVmq_Y4oG0p9g1u293v9x07-SiSycILdMLwI1p2Yruf3jzcktJ0CJ2mdNQ5ZqsGKwyoQN3jL3Jmq9ju4eHU3WAFf0p7VTMpWf-K4a_EscZPAA__tmGuRhjxhM2VuYx9DrdjCAWOosF2M2LfNBpVcec-lT-jXBWG3t6Jlk?purpose=inline)

[songhee-lee.github.io](https://songhee-lee.github.io/cs/net/2022/09/27/Net_002.html?utm_source=chatgpt.com)

| Field            | Size     | Description                 |
| ---------------- | -------- | --------------------------- |
| Source port      | 16 bits  | Sender's application port   |
| Destination port | 16 bits  | Receiver's application port |
| Length           | 16 bits  | Header and data length      |
| Checksum         | 16 bits  | Error detection             |
| Data             | Variable | Application payload         |

### **Numerical example**

Suppose an application sends a 500-byte UDP payload.

UDP header:

\\[ 8\text{ bytes} \\]

Total UDP datagram size:

\\[ 8+500=\boxed{508\text{ bytes}} \\]

This does not include the IP header or any link-layer header.

## **8.4 UDP Checksum**

UDP uses a checksum to detect corruption.

The checksum covers:

- UDP header.
- UDP data.
- IP pseudo-header.

The pseudo-header includes selected IP-layer information.

### **IPv4 vs IPv6**

| Feature       | UDP over IPv4                 | UDP over IPv6                                |
| ------------- | ----------------------------- | -------------------------------------------- |
| Checksum      | Optional in IPv4              | Normally mandatory                           |
| Zero checksum | Permitted to mean no checksum | Generally prohibited, with narrow exceptions |
| Header size   | 8 bytes                       | 8 bytes                                      |

**Important:** UDP checksum does not guarantee successful delivery. It only detects certain errors.

## **8.5 Why Doesn't UDP Provide Retransmission?**

UDP was designed as a minimal transport protocol.

Applications that require reliable delivery can implement their own mechanisms.

For example, an application can add:

- Sequence numbers.
- Acknowledgements.
- Retransmission timers.
- Duplicate detection.
- Congestion control.

This allows applications to select reliability behaviour suited to their needs.

A game may retransmit certain important state updates but discard old position updates.

A media application may prefer forward error correction or loss concealment rather than retransmitting every missing packet.

## **8.6 Why Does DNS Use UDP?**

DNS commonly uses UDP for ordinary queries because it is lightweight and does not require a transport connection to be established for each request.

Example:

```
Client                         DNS Server
  |                                |
  |--------- DNS Query ----------->|
  |                                |
  |<-------- DNS Response ---------|
```

DNS commonly uses UDP port 53.

However, DNS also uses TCP port 53.

TCP is required for zone transfers and is also used for other DNS communication situations, including responses that require TCP fallback.

**Interview answer:** DNS commonly uses UDP because typical queries and responses are compact, and connection setup overhead is unnecessary. But DNS is not UDP-only.

## **8.7 Why Does Video Streaming Use UDP?**

Real-time audio and video applications often use UDP because timeliness is important.

Consider a live video call.

Suppose a video frame is delayed by 2 seconds.

By the time it arrives, it may no longer be useful.

In some real-time applications, losing a small amount of data is preferable to waiting for retransmission.

### **Example**

```
Video frames:

Frame 1 → Delivered
Frame 2 → Lost
Frame 3 → Delivered
Frame 4 → Delivered
```

The decoder may conceal the missing frame or use later frames to recover visual continuity.

This is different from file transfer, where missing bytes must eventually be recovered.

### **Important qualification**

Not all video streaming uses UDP. Many conventional HTTP-based streaming services use TCP, while real-time media commonly uses UDP-based protocols.

## **8.8 Why Do Online Games Use UDP?**

Online games often send frequent updates:

- Player position.
- Movement direction.
- Velocity.
- Game state.
- Action events.

Suppose a player sends:

```
Position at t = 1.0 s
Position at t = 1.1 s
Position at t = 1.2 s
```

If the first update is lost, receiving the latest position may be more useful than retransmitting the old position.

The game can use application-level reliability for important events while allowing replaceable state updates to be sent without waiting.

## **8.9 QUIC and UDP Relationship**

QUIC is a modern secure transport protocol carried over UDP datagrams.

It is used by HTTP/3.

QUIC provides many transport capabilities that people commonly associate with TCP, but it is not TCP.

QUIC includes:

- Reliable delivery within streams.
- Congestion control.
- Loss detection and recovery.
- Encryption and authentication.
- Multiple streams within one connection.
- Connection migration capabilities.

### **Architecture**

```
             HTTP/3
                |
               QUIC
                |
               UDP
                |
                IP
                |
          Link Layer
```

### **Why use UDP for QUIC?**

UDP provides a widely deployed datagram transport interface.

QUIC implements its own connection management, reliability, stream handling and congestion-control mechanisms above UDP.

### **QUIC vs TCP**

| Feature              | TCP                                    | QUIC                                   |
| -------------------- | -------------------------------------- | -------------------------------------- |
| Underlying transport | Directly over IP                       | UDP                                    |
| Reliability          | Built into TCP                         | Implemented by QUIC                    |
| Encryption           | Usually supplied by TLS above TCP      | Integrated TLS 1.3 handshake           |
| Multiplexing         | Multiple TCP connections commonly used | Multiple streams within one connection |
| Connection migration | Not generally built into TCP           | Supported                              |
| Typical web use      | HTTP/1.1, HTTP/2                       | HTTP/3                                 |

QUIC is specified in RFC 9000.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.rfc-editor.org\&sz=32)

RFC Editor



# **9. Quality of Service (QoS)**

Important for networking and VLSI interviews

## **9.1 What is Quality of Service?**

Quality of Service refers to the mechanisms and policies used to manage network traffic so that applications receive appropriate service characteristics.

Different applications have different requirements.

For example:

- A file download values reliable delivery and sustained throughput.
- A video call values low latency and low jitter.
- An online game values low latency and consistent delivery.
- A database connection values reliable and ordered communication.

QoS allows network resources to be managed according to application requirements.

### **Real-world example**

Imagine an office network where:

- Employees are downloading large files.
- Managers are attending video calls.
- A server is processing database requests.
- Employees are browsing websites.

If all traffic is treated identically, large downloads can consume bandwidth and increase delay for real-time calls.

QoS mechanisms can classify traffic and prioritise delay-sensitive applications.

**Network with QoS**

**Video calls**

High priority

**Database**

Managed priority

**File downloads**

Normal priority

**Background sync**

Low priority

**QoS Scheduler**

Classification · Queuing · Scheduling · Shaping

**Network output link**

## **9.2 QoS Parameters**

Five important parameters are:

1. Latency.
2. Bandwidth.
3. Throughput.
4. Jitter.
5. Packet loss.

## **9.3 Latency**

Latency is the time required for data to travel from source to destination.

For a network communication, one-way latency measures the time from transmission at the source to reception at the destination.

Round-trip time (RTT) measures the time for a packet to travel to a destination and for a response to return.

### **Types of delay**

Network delay can be divided into four major components.

**1. Processing delay**

Time taken by a device to examine a packet and determine what to do with it.

**2. Queueing delay**

Time spent waiting in a router or switch queue.

**3. Transmission delay**

Time needed to place all packet bits onto a link.

\\[ \boxed{T\_{transmission}=\frac{L}{R}} \\]

Where:

- \\(L\\) = packet length in bits.
- \\(R\\) = link transmission rate in bits per second.

**4. Propagation delay**

Time taken for the signal to travel across the physical medium.

\\[ \boxed{T\_{propagation}=\frac{Distance}{Propagation\ speed}} \\]

### **Total nodal delay**

\\[ \boxed{T\_{total}=T\_{processing}+T\_{queueing}+T\_{transmission}+T\_{propagation}} \\]

### **Numerical example**

Suppose:

```
Packet size = 12,000 bits
Link speed  = 10 Mbps
Distance    = 1,000 km
Propagation speed = 2 × 10^8 m/s
```

Transmission delay:

\\[ \frac{12,000}{10,000,000} =0.0012\text{ seconds} \\]

\\[ =1.2\text{ ms} \\]

Propagation delay:

\\[ \frac{1,000,000}{2\times10^8} =0.005\text{ seconds} \\]

\\[ =5\text{ ms} \\]

Ignoring processing and queueing:

\\[ T\_{total}=1.2+5 \\]

\\[ \boxed{6.2\text{ ms}} \\]

## **9.4 Bandwidth**

Bandwidth is the capacity of a communication link to transmit data.

It is generally expressed in:

- bps.
- Kbps.
- Mbps.
- Gbps.
- Tbps.

Example:

A 1 Gbps link has a nominal bit-rate capacity of:

\\[ 1,000,000,000\text{ bits/s} \\]

Bandwidth represents capacity, not necessarily the amount of useful data actually delivered.

## **9.5 Throughput**

Throughput is the actual rate at which data is successfully delivered.

Example:

A link supports 1 Gbps, but due to congestion and protocol overhead, the application receives data at 600 Mbps.

Then:

```
Bandwidth = 1 Gbps
Throughput = 600 Mbps
```

Throughput is generally affected by:

- Congestion.
- Packet loss.
- Protocol overhead.
- Window size.
- RTT.
- Processing limitations.
- Application behaviour.

### **Bandwidth vs throughput**

| Bandwidth               | Throughput                  |
| ----------------------- | --------------------------- |
| Available link capacity | Actual delivered data rate  |
| Nominal maximum         | Measured performance        |
| Example: 1 Gbps link    | Example: 600 Mbps delivered |

## **9.6 Jitter**

Jitter is the variation in packet delay.

Consider four packets:

| Packet | Arrival delay |
| ------ | ------------- |
| 1      | 20 ms         |
| 2      | 21 ms         |
| 3      | 22 ms         |
| 4      | 80 ms         |

The fourth packet arrives much later than the previous packets.

This variation can cause audio or video playback interruptions.

### **Why does jitter matter?**

Real-time applications require data to arrive at reasonably consistent intervals.

High jitter can cause:

- Choppy audio.
- Video freezing.
- Uneven playback.
- Poor interactive experience.

### **Jitter buffer**

A jitter buffer temporarily stores received media packets to smooth out variations in arrival time.

```
Incoming packets
  |  |     |       |
  v  v     v       v
+----------------------+
|     Jitter Buffer    |
+----------------------+
           |
           v
     Smooth playback
```

The trade-off is that a larger jitter buffer may improve smoothness but add latency.

## **9.7 Packet Loss**

Packet loss occurs when transmitted packets fail to reach the destination.

Possible causes include:

- Buffer overflow.
- Link failure.
- Wireless interference.
- Congestion.
- Routing problems.
- Transmission errors.

### **Packet loss percentage**

\\[ \boxed{\text{Packet loss \\%}= \frac{\text{Lost packets}}{\text{Packets sent}}\times100} \\]

Example:

A sender transmits 1,000 packets.

20 packets are lost.

\\[ \frac{20}{1000}\times100 \\]

\\[ \boxed{2\\%} \\]

## **9.8 Comparison of QoS Parameters**

| Parameter   | Meaning                           | Main concern                |
| ----------- | --------------------------------- | --------------------------- |
| Latency     | Time taken for delivery           | Delay                       |
| Bandwidth   | Link capacity                     | Maximum carrying capability |
| Throughput  | Actual delivered data rate        | Performance                 |
| Jitter      | Variation in delay                | Timing consistency          |
| Packet loss | Fraction of packets not delivered | Reliability and quality     |

### **Application requirements**

| Application            | Important QoS requirement                    |
| ---------------------- | -------------------------------------------- |
| Video conference       | Low latency, low jitter, low packet loss     |
| Online gaming          | Low latency and stable delivery              |
| File transfer          | High throughput and reliable delivery        |
| Web browsing           | Responsive latency and sufficient throughput |
| Voice over IP          | Low latency, low jitter and controlled loss  |
| Database communication | Reliable delivery and acceptable latency     |

## **9.9 Traffic Classification**

Traffic classification means identifying network packets according to characteristics such as:

- Source IP address.
- Destination IP address.
- Source port.
- Destination port.
- Transport protocol.
- DSCP marking.
- Application or service category.

Example:

```
TCP destination port 443
```

This may indicate HTTPS traffic, although port numbers alone cannot reliably identify all applications.

Traffic can then be assigned to a QoS class.

### **Example policy**

| Traffic               | QoS class          |
| --------------------- | ------------------ |
| Voice                 | Real-time priority |
| Video conference      | High priority      |
| Business applications | Assured forwarding |
| File downloads        | Best effort        |
| Background backup     | Low priority       |

## **9.10 Traffic Prioritization**

Traffic prioritization determines which traffic should receive preferential treatment when network resources are limited.

Example:

Suppose a router has one outgoing link.

At the same time, it receives:

- Voice packets.
- Video packets.
- File-transfer packets.

The router may schedule voice traffic before large file-transfer packets to reduce voice delay.

However, strict priority can starve lower-priority traffic if high-priority traffic is continuously present.

A good QoS design must balance responsiveness and fairness.

## **9.11 FIFO Scheduling**

FIFO stands for First In, First Out.

Packets are transmitted in the order in which they arrive.

```
Packet A ─┐
Packet B ─┼──> FIFO Queue ──> Output
Packet C ─┘
```

### **Advantages**

- Simple.
- Low implementation complexity.
- No classification required.

### **Disadvantages**

- Does not distinguish real-time traffic.
- High-priority packets may wait behind large queues.
- Can cause poor performance for delay-sensitive applications.

## **9.12 Priority Scheduling**

Priority scheduling assigns packets to queues according to their priority.

Higher-priority packets are served before lower-priority packets.

Example:

```
         Incoming Traffic
                |
          Classification
                |
       +--------+--------+
       |        |        |
     High     Medium     Low
       |        |        |
       +--------+--------+
                |
         Priority Scheduler
                |
             Output
```

### **Advantages**

- Supports low latency for critical traffic.
- Easy to understand and configure.
- Useful for voice and control traffic.

### **Disadvantages**

- Lower-priority queues can starve.
- Poorly configured priorities can harm other applications.

## **9.13 Weighted Fair Queuing (WFQ)**

WFQ is a scheduling algorithm that attempts to allocate link capacity fairly among traffic flows according to configured weights.

Each flow receives a share of available resources.

Example:

Suppose three flows have weights:

```
Flow A = 5
Flow B = 3
Flow C = 2
```

Total weight:

\\[ 5+3+2=10 \\]

If the link capacity is 100 Mbps and all three flows are continuously backlogged, idealised weighted shares are:

Flow A:

\\[ 100\times\frac{5}{10}=50\text{ Mbps} \\]

Flow B:

\\[ 100\times\frac{3}{10}=30\text{ Mbps} \\]

Flow C:

\\[ 100\times\frac{2}{10}=20\text{ Mbps} \\]

**WFQ bandwidth allocation**

**50%**

**30%**

**20%**

Flow A: 50 Mbps

Flow B: 30 Mbps

Flow C: 20 Mbps

### **Advantages**

- More fair than strict priority scheduling.
- Supports differentiated resource allocation.
- Reduces starvation risk.
- Useful when multiple traffic classes compete for capacity.

Actual WFQ implementations may use packet sizes, flow definitions and virtual finish times rather than simply dividing bandwidth using this arithmetic example.

# **10. Traffic Shaping Algorithms**

Traffic shaping controls the rate at which packets are released into a network.

Two important algorithms are:

1. Token Bucket.
2. Leaky Bucket.

## **10.1 Token Bucket Algorithm**

Token Bucket allows traffic to be transmitted when tokens are available.

Tokens are generated at a configured rate and stored in a bucket up to a maximum capacity.

Each transmitted packet consumes tokens proportional to its size.

### **Components**

- Token generation rate.
- Bucket capacity.
- Packet size.
- Token availability.

### **Working**

1. Tokens are generated at a fixed rate.
2. Tokens accumulate up to the bucket capacity.
3. A packet arrives.
4. If sufficient tokens exist, the packet is transmitted and tokens are consumed.
5. If insufficient tokens exist, the packet may be queued or dropped, depending on the implementation.

**Token Bucket**

**Token generator**

Example: 10 tokens per second

**Token Bucket**

Stores tokens up to its capacity

**Packet transmission**

### **Numerical example**

Suppose:

```
Token generation rate = 10 tokens/second
Bucket capacity       = 20 tokens
Packet cost           = 5 tokens
```

If the bucket contains 20 tokens, the sender can immediately transmit:

\\[ 20/5=4\text{ packets} \\]

Then it must wait for additional tokens to accumulate.

### **Advantages**

- Allows controlled bursts.
- Enforces a long-term average transmission rate.
- Useful for traffic shaping and policing.
- Flexible for bursty application traffic.

## **10.2 Leaky Bucket Algorithm**

Leaky Bucket smooths traffic by releasing packets at a controlled rate.

Packets enter a queue or bucket and leave at a relatively constant rate.

If the queue becomes full, additional packets may be discarded.

### **Working**

1. Packets arrive at varying rates.
2. They enter the bucket or queue.
3. Packets leave at a configured rate.
4. Excess packets are dropped if the bucket is full.

**Leaky Bucket**

**Bursty incoming packets**

**Packet queue**

Packets wait for scheduled transmission

Constant output rate

**Smoothed outgoing traffic**

### **Advantages**

- Smooths bursty traffic.
- Controls output rate.
- Helps avoid sudden bursts entering a network.

### **Disadvantages**

- Can add queueing delay.
- May drop packets when the queue is full.
- Does not naturally preserve large bursts like a token bucket.

## **10.3 Token Bucket vs Leaky Bucket**

| Feature      | Token Bucket                                     | Leaky Bucket                       |
| ------------ | ------------------------------------------------ | ---------------------------------- |
| Main idea    | Tokens authorise transmission                    | Packets leave at a controlled rate |
| Bursts       | Allows bursts within available tokens            | Smooths bursts                     |
| Output       | Can be bursty                                    | More regular                       |
| Queue        | Not inherently required by the basic token model | Commonly uses a packet queue       |
| Main control | Average rate and burst allowance                 | Output rate                        |
| Typical use  | Traffic shaping and policing                     | Rate smoothing                     |

### **Interview question: Which is better for bursty traffic?**

Token Bucket is generally more suitable when controlled bursts should be permitted while maintaining a long-term rate limit.

Leaky Bucket is useful when traffic must be smoothed into a more regular output pattern.

# **11. QoS in Real-Time Communication**

Real-time communication includes:

- Voice over IP.
- Video conferencing.
- Online gaming.
- Live audio/video streaming.
- Interactive remote-control applications.

These applications are sensitive to timing.

## **11.1 Why is latency important?**

Suppose you are talking to someone over a video call.

If your voice takes 500 ms to reach the other person, conversations become awkward.

Low latency makes interaction feel natural.

## **11.2 Why is jitter important?**

Suppose voice packets are sent every 20 ms.

Expected arrival:

```
Packet 1: 20 ms
Packet 2: 40 ms
Packet 3: 60 ms
Packet 4: 80 ms
```

Actual arrival:

```
Packet 1: 22 ms
Packet 2: 43 ms
Packet 3: 95 ms
Packet 4: 83 ms
```

The arrival timing is irregular.

A jitter buffer can smooth packet delivery to the playback device, at the cost of additional buffering latency.

## **11.3 Why is packet loss important?**

Voice and video applications may tolerate small amounts of loss using concealment mechanisms.

However, high loss can cause:

- Missing audio.
- Distorted voice.
- Frozen video.
- Visible artefacts.
- Poor interactive experience.

## **11.4 QoS for VoIP**

VoIP stands for Voice over Internet Protocol.

A VoIP system generally needs:

- Low latency.
- Low jitter.
- Controlled packet loss.
- Sufficient bandwidth.
- Traffic prioritisation.

A common network approach is to classify voice packets and place them in a low-latency priority queue.

However, the priority queue must be configured carefully to avoid starving other traffic.

# **12. QoS in Network-on-Chip (NoC)**

The same general QoS concepts also apply inside a System-on-Chip.

But the design constraints are different.

Traditional networks focus on IP traffic, network links, packet queues and routing.

NoC QoS focuses on communication among on-chip processing elements, memory controllers and accelerators.

## **12.1 Why is QoS Required in NoC?**

Consider a chip containing:

- CPU.
- GPU.
- AI accelerator.
- Memory controller.
- Display controller.

All these components may generate traffic simultaneously.

For example:

- GPU requests large amounts of memory data.
- CPU sends control requests.
- Display controller needs timely frame data.
- AI accelerator transfers tensor data.

If all traffic is treated equally, time-sensitive traffic may experience excessive delay.

NoC QoS can allocate network resources based on traffic requirements.

## **12.2 NoC QoS Parameters**

Important metrics include:

- Latency.
- Throughput.
- Bandwidth.
- Jitter.
- Packet loss or dropped flits.
- Power consumption.
- Area overhead.

### **Example**

Suppose a chip has three traffic classes:

| Component              | Traffic requirement             |
| ---------------------- | ------------------------------- |
| Display controller     | Predictable latency             |
| CPU                    | Low latency for memory requests |
| GPU                    | High throughput                 |
| Background accelerator | Best-effort transfer            |

The NoC may use traffic classification, virtual channels, arbitration and scheduling to meet these different requirements.

## **12.3 QoS Mechanisms in NoC**

### **A. Traffic Classification**

Packets are classified based on source, destination, service type or priority.

### **B. Priority Scheduling**

Critical packets are given preferential access to router output ports.

### **C. Virtual Channels**

Separate logical queues allow traffic classes to make progress independently when resources permit.

### **D. Arbitration**

When multiple input ports request the same output port, arbitration decides which input is granted access.

Common arbitration approaches include:

- Fixed-priority arbitration.
- Round-robin arbitration.
- Weighted round-robin arbitration.

### **E. Traffic Shaping**

Injection rate can be regulated so that one processing element does not overwhelm shared NoC resources.

## **12.4 NoC Scheduling Example**

Suppose three processing elements request the same router output:

```
CPU:  High-priority request
GPU:  Bulk data request
DSP:  Medium-priority request
```

A priority scheduler may serve:

```
1. CPU
2. DSP
3. GPU
```

A weighted scheduler may instead allocate output opportunities according to configured weights.

The right choice depends on latency, fairness and throughput requirements.

# **13. Latency, Bandwidth and Throughput Optimization in VLSI Communication**

Specialized hardware and computer architecture

VLSI stands for Very Large Scale Integration.

It refers to integrating a large number of transistors into a single chip.

In modern VLSI systems, communication among on-chip components is increasingly important.

The performance of a chip depends not only on how fast its processing units compute, but also on how efficiently data moves between them.

## **13.1 Why Is On-Chip Communication Important?**

Consider a processor with:

- Multiple CPU cores.
- GPU.
- Cache hierarchy.
- Memory controllers.
- AI accelerators.

Even if each processing unit is very fast, the system can become slow when communication between components is inefficient.

This is sometimes described as the communication bottleneck.

### **Example**

Suppose an AI accelerator can perform 100 trillion operations per second.

But the interconnect cannot supply data quickly enough.

The accelerator may remain idle while waiting for input data.

Therefore, communication performance can limit computation performance.

## **13.2 Latency Optimization**

Latency optimization aims to reduce the time required for data to travel between components.

Possible approaches:

**1. Reduce hop count**

Fewer router hops can reduce accumulated router and link delay.

**2. Improve router pipeline design**

Efficient route computation, switch allocation and crossbar traversal can reduce router delay.

**3. Reduce queueing**

Better scheduling and traffic distribution can prevent excessive waiting.

**4. Use efficient routing**

A suitable routing algorithm can avoid unnecessary detours.

**5. Improve physical link design**

Shorter or better-designed links can reduce propagation and electrical delay.

## **13.3 Bandwidth Optimization**

Bandwidth optimization aims to increase the amount of data that can be transferred per unit time.

Possible approaches:

- Increase link width.
- Increase link frequency.
- Add parallel communication links.
- Use multiple network paths where supported.
- Improve router and crossbar capacity.
- Reduce contention.

### **Example**

Suppose an on-chip link has:

```
Width = 32 bits
Frequency = 500 MHz
```

Assuming one transfer per clock cycle:

\\[ Bandwidth=32\times500,000,000 \\]

\\[ =16,000,000,000\text{ bits/s} \\]

\\[ \boxed{16\text{ Gbps}} \\]

If the link width increases to 64 bits at the same frequency:

\\[ 64\times500,000,000 \\]

\\[ \boxed{32\text{ Gbps}} \\]

The theoretical raw link bandwidth doubles.

Actual usable throughput depends on protocol overhead, flow control and traffic.

## **13.4 Throughput Optimization**

Throughput optimization focuses on increasing the amount of useful data delivered through the network.

Techniques include:

- Pipelining.
- Increasing parallelism.
- Improving arbitration.
- Using virtual channels.
- Reducing bottlenecks.
- Balancing traffic across paths.
- Increasing buffer capacity when appropriate.

### **Pipelining example**

Without pipelining:

```
Packet A: [Route][Switch][Transmit]
Packet B:                       [Route][Switch][Transmit]
```

With pipelining:

```
Cycle 1: Packet A — Route
Cycle 2: Packet A — Switch | Packet B — Route
Cycle 3: Packet A — Transmit | Packet B — Switch | Packet C — Route
```

Multiple packets can occupy different pipeline stages simultaneously.

This improves throughput, although the latency of an individual packet may still include multiple stages.

## **13.5 Trade-offs in VLSI Communication**

Optimizing one metric can worsen another.

| Design change         | Possible benefit            | Possible cost                  |
| --------------------- | --------------------------- | ------------------------------ |
| Wider links           | Higher raw bandwidth        | More wires and area            |
| Higher frequency      | Higher potential throughput | More power and timing pressure |
| Larger buffers        | Less immediate backpressure | More area and leakage          |
| More virtual channels | Less head-of-line blocking  | More buffers and control logic |
| More routers          | More routing flexibility    | Area and power overhead        |
| Adaptive routing      | Better congestion avoidance | More complex logic             |
| More pipelining       | Higher throughput           | Potentially more latency       |

### **Important interview point**

The goal of NoC optimization is not simply to maximize bandwidth.

It is to achieve a suitable balance among:

- Latency.
- Throughput.
- Power.
- Area.
- Reliability.
- Fairness.

# **14. Complete Unit Revision Tables**

## **14.1 TCP vs UDP — Final Interview Comparison**

| Question            | TCP                  | UDP                   |
| ------------------- | -------------------- | --------------------- |
| Connection setup?   | Three-way handshake  | No handshake          |
| Delivery guarantee? | Reliable byte stream | No delivery guarantee |
| Data ordering?      | Yes                  | Not guaranteed        |
| Retransmission?     | Yes                  | Not built in          |
| Flow control?       | Yes                  | Not built in          |
| Congestion control? | Yes                  | Not built in          |
| Header size?        | 20–60 bytes          | 8 bytes               |
| Data model?         | Byte stream          | Datagrams             |
| Example?            | HTTPS, databases     | DNS, media, QUIC      |

## **14.2 Flow Control vs Error Control vs Congestion Control**

| Mechanism          | Problem solved                           | Main TCP mechanism            |
| ------------------ | ---------------------------------------- | ----------------------------- |
| Flow control       | Receiver cannot process data fast enough | `rwnd`                        |
| Error control      | Lost or corrupted data                   | ACK, checksum, retransmission |
| Congestion control | Network cannot handle offered traffic    | `cwnd`, congestion algorithms |

## **14.3 TCP Flags — Quick Revision**

| Flag | Purpose                                           |
| ---- | ------------------------------------------------- |
| SYN  | Start connection and synchronize sequence numbers |
| ACK  | Acknowledgement field is valid                    |
| FIN  | Finish sending direction                          |
| RST  | Reset connection                                  |
| PSH  | Request prompt delivery to application            |
| URG  | Urgent pointer is meaningful                      |
| ECE  | ECN feedback                                      |
| CWR  | Congestion Window Reduced                         |

## **14.4 TCP States — Quick Revision**

| State        | Meaning                                                      |
| ------------ | ------------------------------------------------------------ |
| LISTEN       | Waiting for connection                                       |
| SYN-SENT     | SYN sent                                                     |
| SYN-RECEIVED | SYN received, SYN-ACK sent                                   |
| ESTABLISHED  | Connection active                                            |
| FIN-WAIT-1   | Local FIN sent                                               |
| FIN-WAIT-2   | Local FIN acknowledged                                       |
| CLOSE-WAIT   | Remote FIN received                                          |
| CLOSING      | Simultaneous close processing                                |
| LAST-ACK     | Waiting for final acknowledgement                            |
| TIME-WAIT    | Waiting for delayed segments and possible FIN retransmission |
| CLOSED       | No active connection                                         |

## **14.5 QoS — Quick Revision**

| Parameter   | Meaning               | Example issue               |
| ----------- | --------------------- | --------------------------- |
| Latency     | Delivery delay        | Delayed video-call response |
| Bandwidth   | Link capacity         | 100 Mbps link               |
| Throughput  | Actual delivered rate | 80 Mbps achieved            |
| Jitter      | Variation in delay    | Uneven audio playback       |
| Packet loss | Missing packets       | Voice gaps                  |

## **14.6 Scheduling and Shaping — Quick Revision**

| Technique           | Main principle                              |
| ------------------- | ------------------------------------------- |
| FIFO                | Serve packets in arrival order              |
| Priority Scheduling | Serve higher-priority traffic first         |
| WFQ                 | Allocate resources according to weights     |
| Token Bucket        | Allow controlled bursts within a token rate |
| Leaky Bucket        | Smooth traffic to a controlled output rate  |

# **15. Numerical Problems for Practice**

These problems cover the most important calculation-oriented parts of the unit.

## **A. Sequence Number and Acknowledgement Problems**

**Problem 1**

Client ISN = 5000.

Server ISN = 9000.

Calculate the sequence and acknowledgement numbers in all three handshake segments.

**Problem 2**

A TCP sender transmits 1,200 bytes starting at sequence number 10,001.

What acknowledgement number should the receiver send if all bytes are received?

**Problem 3**

A TCP connection has:

```
Sender SEQ = 2001
Data size = 1500 bytes
```

Find the next expected sequence number.

**Problem 4**

A sender sends 1,000 bytes with sequence number 5001. The receiver gets only the first 600 bytes correctly.

What is the next expected byte?

## **B. Flow Control Problems**

**Problem 5**

Receiver buffer capacity = 20 KB.

Occupied buffer = 12 KB.

Calculate the advertised receive window.

**Problem 6**

Given:

```
cwnd = 40 KB
rwnd = 25 KB
```

Calculate the maximum outstanding data allowed by the two windows.

**Problem 7**

Given:

```
TCP Window field = 10,000
Window scale shift = 3
```

Calculate the effective receive window.

## **C. Bandwidth and Delay Problems**

**Problem 8**

Packet size = 8,000 bits.

Bandwidth = 20 Mbps.

Calculate transmission delay.

**Problem 9**

Distance = 2,000 km.

Propagation speed = \\(2\times10^8\\) m/s.

Calculate propagation delay.

**Problem 10**

Bandwidth = 200 Mbps.

RTT = 40 ms.

Calculate the bandwidth-delay product in bytes.

## **D. Congestion Control Problems**

**Problem 11**

A simplified TCP slow-start example begins with:

```
cwnd = 1 MSS
```

Assume it doubles every RTT. Calculate `cwnd` after 5 RTTs.

**Problem 12**

A Reno-style AIMD example has:

```
cwnd = 24 MSS
```

After a congestion event, assume the window is halved.

Calculate the new `cwnd`.

**Problem 13**

Given:

```
cwnd = 30 KB
rwnd = 50 KB
```

Which window limits the amount of outstanding data?

## **E. QoS Problems**

**Problem 14**

A sender transmits 2,000 packets, of which 50 are lost.

Calculate packet-loss percentage.

**Problem 15**

A 1 Gbps link delivers 750 Mbps of application data.

Calculate the throughput and utilisation relative to the nominal link rate.

**Problem 16**

A WFQ scheduler has three flows with weights 4, 3 and 3. The link capacity is 100 Mbps.

Calculate each flow's idealised bandwidth allocation when all flows are backlogged.

**Problem 17**

A Token Bucket has 30 tokens. Each packet consumes 5 tokens.

How many packets can be transmitted immediately?

## **16. Interactive Knowledge Check**

Try these questions after completing the notes.

**Transport Layer quiz**

0/12 answered

**Q1. Which layer provides process-to-process delivery?**

Network Layer

Transport Layer

Data Link Layer

Physical Layer

**Q2. A TCP sender sends 500 bytes beginning at sequence number 1001. What is the next expected ACK?**

1001

1500

1501

1502

**Q3. Which TCP flag initiates connection establishment?**

ACK

FIN

RST

SYN

**Q4. What does a zero TCP receive window mean?**

Network is disconnected

Receiver has no advertised buffer space available

Sender has no data

TCP connection is closed

**Q5. Which variable represents TCP's sender-side congestion limit?**

rwnd

cwnd

MSS

RTT

**Q6. What is the classic trigger for TCP fast retransmit?**

One duplicate ACK

Two duplicate ACKs

Three duplicate ACKs

A FIN flag

**Q7. Which ARQ scheme retransmits only missing frames?**

Stop-and-Wait

Go-Back-N

Selective Repeat

FIFO

**Q8. Which UDP characteristic is correct?**

Guaranteed ordered delivery

Built-in retransmission

Connection establishment

Preserves datagram boundaries

**Q9. Which algorithm permits controlled bursts using stored tokens?**

Leaky Bucket

Token Bucket

FIFO

Stop-and-Wait

**Q10. Which QoS parameter measures variation in packet delay?**

Bandwidth

Throughput

Jitter

Packet size

**Q11. What is the purpose of TCP TIME_WAIT?**

Increase bandwidth

Allow final ACK retransmission and protect against delayed duplicates

Perform congestion avoidance

Store application data

**Q12. QUIC is carried over which transport protocol?**

TCP

UDP

ICMP

ARP

Submit and evaluateReset

# **17. Practical Labs — Apply the Concepts**

Theory becomes much easier when you observe the protocols in actual network traffic.

I recommend these experiments using Windows, Go and Wireshark.

## **Lab 1 — Inspect TCP Connections**

Open PowerShell:

```
netstat -ano
```

This shows:

- Local addresses.
- Local ports.
- Foreign addresses.
- Foreign ports.
- Connection states.
- Process IDs.

Look for states such as:

```
LISTENING
ESTABLISHED
TIME_WAIT
CLOSE_WAIT
```

Find which applications are opening TCP connections.

## **Lab 2 — Build a TCP Echo Server in Go**

Server:

```
package main

import (
    "bufio"
    "fmt"
    "net"
)

func main() {
    listener, err := net.Listen("tcp", ":8080")
    if err != nil {
        panic(err)
    }
    defer listener.Close()

    for {
        conn, err := listener.Accept()
        if err != nil {
            continue
        }

        go handle(conn)
    }
}

func handle(conn net.Conn) {
    defer conn.Close()

    reader := bufio.NewReader(conn)

    for {
        message, err := reader.ReadString('\n')
        if err != nil {
            return
        }

        fmt.Print("Received: ", message)

        _, err = conn.Write([]byte("Echo: " + message))
        if err != nil {
            return
        }
    }
}
```

Run:

```
go run .
```

Connect using a TCP client such as `ncat`:

```
ncat 127.0.0.1 8080
```

Type:

```
Hello TCP
```

Observe how the server reads a stream and responds.

## **Lab 3 — Build a UDP Echo Server**

Server:

```
package main

import (
    "fmt"
    "net"
)

func main() {
    addr, err := net.ResolveUDPAddr("udp", ":8081")
    if err != nil {
        panic(err)
    }

    conn, err := net.ListenUDP("udp", addr)
    if err != nil {
        panic(err)
    }
    defer conn.Close()

    buffer := make([]byte, 2048)

    for {
        n, clientAddr, err := conn.ReadFromUDP(buffer)
        if err != nil {
            continue
        }

        message := buffer[:n]
        fmt.Println("Received:", string(message))

        _, err = conn.WriteToUDP(message, clientAddr)
        if err != nil {
            fmt.Println("Write error:", err)
        }
    }
}
```

This server receives independent datagrams and replies to their source addresses.

## **Lab 4 — Capture the TCP Handshake with Wireshark**

Install [Wireshark](https://www.wireshark.org/?utm_source=chatgpt.com).

Steps:

1. Start a capture on your active network interface.
2. Generate a new TCP connection.
3. Use this display filter:

```
tcp.flags.syn == 1
```

4. Find the SYN packet.
5. Find the SYN-ACK packet.
6. Find the final ACK.
7. Inspect sequence and acknowledgement numbers.

You should observe:

```
SYN
SYN-ACK
ACK
```

Also inspect:

```
tcp.flags.fin == 1
tcp.flags.reset == 1
tcp.analysis.retransmission
tcp.analysis.duplicate_ack
```

These filters help you examine connection termination, resets, retransmissions and duplicate ACKs.

## **Lab 5 — Observe TCP Window Behaviour**

In Wireshark, inspect:

- TCP Window Size.
- Calculated Window Size.
- Window Scale option.
- Zero Window announcements.
- Window updates.

Observe how the receive window changes when the receiver becomes busy or buffer space becomes available.

## **Lab 6 — Compare TCP and UDP**

Create:

- A TCP client/server.
- A UDP client/server.

Send repeated messages.

Compare:

| Behaviour          | TCP           | UDP                    |
| ------------------ | ------------- | ---------------------- |
| Handshake          | Present       | Absent                 |
| Connection state   | Maintained    | No connection required |
| Message boundaries | Not preserved | Preserved              |
| Retransmission     | Built in      | Application dependent  |
| Ordering           | Preserved     | Not guaranteed         |

# **18. Interview Questions — Must Be Able to Explain**

These are the questions I would prioritise after studying the unit.

### **Transport fundamentals**

1. What is the difference between host-to-host and process-to-process delivery?
2. Why do we need port numbers?
3. What is a socket?
4. What is multiplexing and demultiplexing?
5. What is the difference between TCP and UDP?
6. Does TCP preserve application message boundaries?

### **TCP internals**

7. Why does TCP use sequence numbers?
8. Why does TCP use cumulative acknowledgements?
9. What is the purpose of SYN and FIN?
10. What is the difference between RST and FIN?
11. What happens when a TCP port is closed?
12. Why does TCP use a three-way handshake?
13. Why is TIME_WAIT needed?
14. What causes CLOSE_WAIT?
15. What is simultaneous open?
16. What is a half-close?
17. How does TCP detect packet loss?
18. What is RTO?
19. What is fast retransmit?
20. What is TCP Keepalive?

### **Flow and error control**

21. What is the difference between flow control and congestion control?
22. What is the receiver window?
23. What happens when the receiver advertises a zero window?
24. What is window scaling?
25. What is bandwidth-delay product?
26. What is Stop-and-Wait ARQ?
27. How does Go-Back-N differ from Selective Repeat?
28. What is cumulative ACK?
29. What is SACK?
30. How does TCP handle out-of-order segments?

### **Congestion control**

31. What is `cwnd`?
32. What is `ssthresh`?
33. Explain Slow Start.
34. Explain Congestion Avoidance.
35. What is AIMD?
36. Explain Fast Recovery.
37. What is the difference between TCP Tahoe and Reno?
38. What is TCP CUBIC?
39. How does BBR differ from loss-based congestion control?
40. What is ECN?
41. How do `cwnd` and `rwnd` work together?

### **UDP and QoS**

42. Why is DNS commonly based on UDP?
43. Why do real-time applications often use UDP?
44. Does UDP guarantee delivery?
45. What is QUIC?
46. What is the difference between bandwidth and throughput?
47. What is jitter?
48. What is a jitter buffer?
49. How does WFQ work?
50. Compare Token Bucket and Leaky Bucket.
51. Why does real-time communication require QoS?
52. How can QoS be implemented in NoC?

# **19. Recommended Study Priority**

| Topic                   | Priority    | What you should be able to do                         |
| ----------------------- | ----------- | ----------------------------------------------------- |
| TCP three-way handshake | Very high   | Draw it and calculate SEQ/ACK values                  |
| TCP termination         | Very high   | Explain four-way close and TCP states                 |
| TCP sequence numbers    | Very high   | Solve byte-range and ACK questions                    |
| Flow control            | Very high   | Explain `rwnd`, zero window and window scaling        |
| Congestion control      | Very high   | Draw `cwnd` growth and compare Tahoe/Reno             |
| ARQ protocols           | High        | Explain and draw all three protocols                  |
| TCP vs UDP              | Very high   | Compare protocol properties and use cases             |
| QUIC                    | Medium      | Explain why it uses UDP                               |
| QoS parameters          | High        | Solve latency and throughput numericals               |
| WFQ and shaping         | High        | Work out bandwidth shares and token calculations      |
| NoC QoS                 | Specialized | Explain scheduling, latency and throughput trade-offs |

## **20. Official Protocol References**

For deeper study, these are the most useful standards and references:

| Topic                    | Standard / Reference                                                                                                                           |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| TCP specification        | [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293.html?utm_source=chatgpt.com)                                 |
| UDP                      | [RFC 768 — User Datagram Protocol](https://www.rfc-editor.org/info/rfc4632/?utm_source=chatgpt.com)                                            |
| TCP congestion control   | [RFC 5681 — TCP Congestion Control](https://www.rfc-editor.org/info/rfc5681/?utm_source=chatgpt.com)                                           |
| TCP retransmission timer | [RFC 6298 — Computing TCP's Retransmission Timer](https://www.rfc-editor.org/info/rfc6298/?utm_source=chatgpt.com)                             |
| TCP window scaling       | [RFC 7323 — TCP Extensions for High Performance](https://www.rfc-editor.org/rfc/rfc7323.html?utm_source=chatgpt.com)                           |
| QUIC                     | [RFC 9000 — QUIC](https://www.rfc-editor.org/rfc/rfc9000.html?utm_source=chatgpt.com)                                                          |
| TCP/UDP port registry    | [IANA Service Name and Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers?search=ports\&utm_source=chatgpt.com) |

**Final learning recommendation:** Do not study this unit as a collection of definitions. Build the mental model of one TCP connection from beginning to end:

```
Application creates data
        |
        v
Port-based multiplexing
        |
        v
TCP three-way handshake
        |
        v
Sequence numbers and ACKs
        |
        v
Segmentation and transmission
        |
        v
Flow control + congestion control
        |
        v
Loss detection and retransmission
        |
        v
Ordered data delivered to application
        |
        v
TCP connection termination
```
