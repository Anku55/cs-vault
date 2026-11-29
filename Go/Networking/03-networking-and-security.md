# 1. Understand the complete networking stack
First, understand where each technology fits.

## Networking stack
**Application Layer**

HTTP/1.1 · HTTP/2 · HTTP/3 · DNS

**Security Layer**

TLS encryption and authentication

**Transport Layer**

TCP · UDP · QUIC

**Internet Layer**

IP addressing and routing

**Link Layer**

Ethernet · Wi-Fi

Conceptual layering. TLS is commonly placed between application protocols and TCP, although its exact architectural placement depends on the protocol.

| Technology | Primary responsibility                    |
| ---------- | ----------------------------------------- |
| DNS        | Resolves domain names to IP addresses     |
| IP         | Routes packets between networks           |
| TCP        | Reliable, ordered byte-stream delivery    |
| TLS        | Encryption, authentication, integrity     |
| HTTP       | Defines requests, responses and semantics |
| HTTPS      | HTTP communication protected by TLS       |

**Important distinction:** HTTP is an application protocol. TCP is a transport protocol. TLS provides security between the application protocol and transport.

# 2. DNS — Domain Name System
## 2.1 What problem does DNS solve?
Computers communicate using IP addresses, not human-friendly domain names.

For example:

```
Domain: example.com

IPv4: 93.184.216.34
IPv6: 2606:2800:220:1:248:1893:25c8:1946
```

Remembering IP addresses for every website would be inconvenient.

DNS acts like a distributed naming system that translates domain names into IP addresses.

```
example.com
     |
     v
DNS Resolution
     |
     v
93.184.216.34
     |
     v
Connect to server
```

DNS is not simply a single database. It is a distributed, hierarchical system.

## 2.2 How DNS resolution works
Suppose you enter:

```
https://api.example.com/users
```

Your computer needs to discover the IP address associated with `api.example.com`.

A simplified resolution process looks like this:

**Your browser / operating system**

Needs the IP address for api.example.com

**DNS cache**

Browser, OS or local resolver cache

**Recursive DNS resolver**

For example, your ISP or a public DNS resolver

**Root DNS server**

Directs the resolver towards the .com servers

**TLD DNS server**

Provides information about example.com authoritative DNS

**Authoritative DNS server**

Returns the record for api.example.com

**IP address returned**

**93.184.216.34**

This is a simplified resolution path. If a result is cached, the resolver may not need to contact the root, TLD and authoritative servers again.

### Step-by-step explanation
**Step 1: Browser and OS cache**

The browser or operating system checks whether it already knows the IP address.

If the DNS record is cached and still valid, it can use the cached result.

**Step 2: Recursive resolver**

If there is no usable cached answer, the machine asks a recursive DNS resolver.

Examples:

- ISP-provided DNS resolver.
- Google Public DNS.
- Cloudflare DNS.

**Step 3: Root DNS server**

The resolver asks a root DNS server where to find the `.com` DNS servers.

The root server doesn't normally provide the final IP address. It provides a referral.

**Step 4: TLD server**

The resolver asks the `.com` server where the authoritative DNS server for `example.com` is located.

**Step 5: Authoritative DNS server**

The authoritative server returns the DNS record for `api.example.com`.

The resolver caches the answer according to its TTL and returns it to your machine.

## 2.3 Important DNS record types
DNS supports different record types depending on what information you need.

| Record | Purpose                    | Example                     |
| ------ | -------------------------- | --------------------------- |
| A      | Domain to IPv4 address     | `example.com → 1.2.3.4`     |
| AAAA   | Domain to IPv6 address     | `example.com → IPv6`        |
| CNAME  | Alias to another domain    | `www → example.com`         |
| MX     | Mail server information    | Mail routing                |
| TXT    | Arbitrary text information | Domain verification         |
| NS     | Authoritative name servers | DNS delegation              |
| PTR    | Reverse DNS lookup         | IP to hostname              |
| SRV    | Service location           | Host and port for a service |

### What is TTL?
TTL means Time To Live.

It determines how long a DNS record can be cached.

Suppose:

```
api.example.com
IP: 10.0.0.10
TTL: 300 seconds
```

A resolver can cache this result for 300 seconds.

After that, it should refresh the record before continuing to rely on it.

**Backend relevance:** DNS changes are not necessarily visible everywhere immediately because different resolvers can hold cached records until their TTL expires.

## 2.4 DNS uses UDP or TCP?
Traditionally, DNS uses UDP port 53 for ordinary queries.

However, DNS can also use TCP port 53, including for responses that need TCP fallback and for zone transfers.

Modern DNS also supports encrypted transport protocols:

- DoT — DNS over TLS.
- DoH — DNS over HTTPS.
- DoQ — DNS over QUIC.

DNS over HTTPS should not be confused with the HTTPS connection used to access your actual API.

## 2.5 Practical DNS commands
On your machine:

```
nslookup example.com
```

Or:

```
dig example.com
```

For IPv4:

```
dig A example.com
```

For IPv6:

```
dig AAAA example.com
```

To inspect DNS resolution time:

```
dig example.com
```

Look for the `Query time` field.

# 3. TCP — Transmission Control Protocol
DNS gives us the IP address. Now we need to establish communication with the server.

This is where TCP comes in.

## 3.1 What is TCP?
TCP is a connection-oriented transport-layer protocol.

It provides:

1. Reliable delivery.
2. Ordered delivery.
3. Error detection.
4. Retransmission of lost data.
5. Flow control.
6. Congestion control.
7. Full-duplex communication.

Let's understand these properties.

### 1. Reliable delivery
Suppose your client sends:

```
Hello Server
```

A network packet may get lost.

TCP detects missing data through acknowledgements and retransmits data when necessary.

This provides reliable delivery to the receiving TCP implementation.

### 2. Ordered delivery
Suppose data is transmitted in segments:

```
Segment 1: Hello
Segment 2: World
Segment 3: Backend
```

The network might deliver them in this order:

```
Segment 2
Segment 1
Segment 3
```

TCP reconstructs the ordered byte stream:

```
HelloWorldBackend
```

The application receives the bytes in the correct order.

### 3. Error detection
TCP uses checksums to detect corruption in transmitted segments.

If corruption is detected, the affected data is not accepted as valid TCP data.

### 4. Flow control
Flow control prevents a fast sender from overwhelming a slow receiver.

TCP uses a receive window to advertise how much additional data the receiver can accept.

Example:

```
Receiver buffer capacity: 64 KB
Currently available:      20 KB
```

The receiver advertises a window that reflects its available capacity.

The sender must respect that advertised window.

### 5. Congestion control
Flow control protects the receiver.

Congestion control protects the network.

Imagine sending data through a network that is already overloaded.

If every sender continues transmitting at full speed, congestion becomes worse.

TCP uses congestion-control algorithms to adjust its sending rate.

Common concepts include:

- Congestion window (`cwnd`).
- Slow start.
- Congestion avoidance.
- Fast retransmit.
- Fast recovery.

The sender's effective transmission limit is influenced by both the congestion window and receiver-advertised window.

## 3.2 TCP connection: Three-way handshake
Before TCP can transmit application data, it establishes a connection.

TCP uses a three-way handshake.

## TCP three-way handshake
**Client**

**Server**

1\. SYN

SEQ = 100

Connection request

Acknowledges SYN and sends SYN

2\. SYN-ACK

SEQ = 500, ACK = 101

3\. ACK

ACK = 501

Connection established

TCP connection established

Let's understand each step.

**Step 1: SYN**

Client sends a SYN (synchronize) segment.

```
Client → Server

SYN = 1
Sequence Number = 100
```

It means:

"I want to establish a TCP connection. My initial sequence number is 100."

**Step 2: SYN-ACK**

Server responds:

```
Server → Client

SYN = 1
ACK = 1
Sequence Number = 500
Acknowledgment Number = 101
```

It means:

"I received your connection request. My initial sequence number is 500, and I acknowledge your sequence number."

**Step 3: ACK**

Client responds:

```
Client → Server

ACK = 1
Acknowledgment Number = 501
```

Now both sides have acknowledged each other's initial sequence numbers.

The TCP connection is established.

### Why three steps?
Both sides need to:

- Confirm that the other side is reachable.
- Exchange initial sequence numbers.
- Synchronize connection state.

TCP uses sequence numbers to track bytes in the stream, not simply to number application messages.

## 3.3 TCP sequence numbers and acknowledgements
Consider:

```
Client sends 100 bytes.

Initial sequence number = 1000
```

The transmitted bytes are numbered:

```
1000 to 1099
```

The receiver acknowledges:

```
ACK = 1100
```

This means:

"I have received all bytes up to 1099 and expect byte 1100 next."

TCP acknowledgements are cumulative in this basic example.

## 3.4 TCP is a byte stream, not a message protocol
This is one of the most important TCP concepts.

Suppose your application writes:

```
conn.Write([]byte("Hello"))
conn.Write([]byte("World"))
```

You might expect the receiver to get:

```
Message 1: Hello
Message 2: World
```

But TCP does not preserve application write boundaries.

The receiver might read:

```
Read 1: Hel
Read 2: loWor
Read 3: ld
```

Or:

```
Read 1: HelloWorld
```

TCP only guarantees an ordered byte stream.

The application protocol must define message boundaries.

HTTP provides its own message-framing rules to solve this problem.

**Why this matters in Go:** If you build a custom TCP-based job queue protocol, you must implement framing yourself. For example, you could use a length-prefixed protocol.

```
[4-byte message length][message payload]
```

This allows the receiver to know exactly how many bytes belong to one message.

## 3.5 TCP connection termination
TCP generally closes a connection through a four-segment FIN/ACK exchange.

Simplified sequence:

```
Client → Server: FIN
Server → Client: ACK

Server → Client: FIN
Client → Server: ACK
```

This is a graceful shutdown.

TCP also has an abrupt termination mechanism using RST (reset).

### TIME_WAIT
After certain active-close scenarios, the endpoint that performs the active close enters `TIME_WAIT`.

It exists mainly to:

- Allow delayed packets from the old connection to expire.
- Ensure the final acknowledgement can be retransmitted if needed.

TIME_WAIT is normal. A large number of TIME_WAIT sockets can indicate connection churn, but it does not automatically mean something is broken.

# 4. TLS — Transport Layer Security
Now we understand TCP.

But TCP only provides reliable communication. It does not encrypt your data.

Consider:

```
Client → Server

Authorization: Bearer secret-token
Password: my-secret-password
```

Without encryption, someone capable of observing the network traffic could potentially read sensitive information.

This is why HTTPS uses TLS.

## 4.1 What is TLS?
TLS provides three major security properties.

| Property        | Meaning                                 |
| --------------- | --------------------------------------- |
| Confidentiality | Data is encrypted                       |
| Integrity       | Unauthorized modification is detectable |
| Authentication  | Server identity can be verified         |

TLS is the modern replacement for the older SSL protocols. SSL is deprecated.

## 4.2 HTTP vs HTTPS
HTTP:

```
Client
  |
  | Plain HTTP
  |
Network
  |
Server
```

HTTPS:

```
Client
  |
  | HTTP data
  v
TLS encryption
  |
  | Encrypted records
  v
TCP
  |
  v
Network
  |
  v
Server
```

In HTTPS, HTTP messages are protected by TLS before being transmitted over TCP.

An observer may still see some metadata, such as IP addresses, connection timing and traffic volume. TLS does not hide everything.

## 4.3 What happens during a TLS handshake?
The TLS handshake establishes the security parameters and keys needed for encrypted communication.

Let's use TLS 1.3, the modern TLS version.

Before the handshake, assume the TCP connection is already established.

## TLS 1.3 handshake
**Client**

**Server**

ClientHello

Supported versions, cipher suites, key share, SNI, ALPN

ServerHello

Chosen parameters and key share

EncryptedExtensions

Negotiated extensions

Certificate + CertificateVerify

Server identity and proof of private-key possession

Finished

Server handshake authentication

Finished

Client handshake authentication

Secure communication established

This shows the common full TLS 1.3 handshake without optional client authentication or a HelloRetryRequest.

Now let's break it down.

### Step 1: ClientHello
The client sends a `ClientHello` message.

It contains information such as:

- Supported TLS versions.
- Supported cipher suites.
- Key share.
- Server Name Indication (SNI).
- Application-Layer Protocol Negotiation (ALPN).
- Other supported extensions.

Example conceptually:

```
ClientHello

Supported TLS Versions:
    TLS 1.3
    TLS 1.2

Supported Cipher Suites:
    TLS_AES_128_GCM_SHA256
    TLS_AES_256_GCM_SHA384

Server Name:
    api.example.com

ALPN:
    h2
    http/1.1

Key Share:
    Client's ephemeral key material
```

Two important concepts appear here.

**SNI — Server Name Indication**

Imagine one server hosts:

```
api.example.com
shop.example.com
admin.example.com
```

All three domains might resolve to the same IP address.

How does the server know which domain's TLS certificate to present?

The client includes the requested hostname using SNI.

This helps the server select the correct certificate.

SNI is generally visible in a traditional TLS handshake unless an extension such as Encrypted ClientHello (ECH) is used.

**ALPN — Application-Layer Protocol Negotiation**

The client may support:

```
h2
http/1.1
```

The server selects a mutually supported application protocol.

- `h2` means HTTP/2.
- `http/1.1` means HTTP/1.1.

This happens during the TLS handshake.

### Step 2: ServerHello
The server responds with:

- Selected TLS version.
- Selected cipher suite.
- Its key share.

Both parties use their private ephemeral key material and the exchanged public key shares to derive a shared secret.

A common key exchange mechanism is ECDHE.

**Important:** The shared secret is not directly transmitted over the network.

### Step 3: Key derivation
Both parties derive cryptographic traffic keys from the shared secret using the TLS 1.3 key schedule.

TLS 1.3 uses HKDF for key derivation.

These keys are used to encrypt and authenticate subsequent TLS records.

This is symmetric encryption.

Why symmetric encryption?

Because symmetric cryptography is efficient for encrypting large amounts of data.

### Step 4: Server certificate
The server sends its certificate chain.

A certificate typically contains:

- Domain names it is valid for.
- Public key.
- Issuer information.
- Validity period.
- Digital signature from its issuer.

For example:

```
Certificate:

Domain: api.example.com
Public Key: Server public key
Issuer: Example CA
Valid From: ...
Valid Until: ...
Signature: CA signature
```

The client validates the certificate.

It checks:

1. Is the certificate valid for the requested hostname?
2. Is it within its validity period?
3. Is its signature trusted through a valid certificate chain?
4. Is the certificate chain trusted by the client's trust store?
5. Are there any other applicable validation failures?

### How does the certificate prove the server's identity?
Suppose a trusted Certificate Authority (CA) issues a certificate for:

```
api.example.com
```

The CA signs the certificate using its private key.

The client has trusted CA certificates and can validate the certificate's signature chain.

The server also sends `CertificateVerify`, proving possession of the private key corresponding to the certificate's public key.

This is important: merely receiving a certificate does not prove that the peer possesses the corresponding private key.

### Step 5: Finished messages
The client and server exchange `Finished` messages.

These authenticate the handshake transcript and confirm that both parties derived the expected cryptographic secrets.

After the handshake is complete, they can exchange application data securely.

## 4.4 Asymmetric vs symmetric encryption
You should understand the difference.

| Asymmetric cryptography                         | Symmetric cryptography        |
| ----------------------------------------------- | ----------------------------- |
| Uses public/private key pairs                   | Uses shared secret keys       |
| Useful for authentication and key establishment | Efficient for bulk encryption |
| Examples: RSA, ECDSA, Ed25519                   | Examples: AES, ChaCha20       |
| Generally more computationally expensive        | Generally faster              |

A common misconception is:

"HTTPS encrypts all data using the server's public key."

That is not how modern TLS works.

TLS 1.3 commonly uses ephemeral Diffie-Hellman key exchange to establish shared secrets. The actual application data is encrypted using symmetric authenticated encryption, such as AES-GCM or ChaCha20-Poly1305.

## 4.5 TLS 1.2 vs TLS 1.3
| Feature          | TLS 1.2                          | TLS 1.3                                                         |
| ---------------- | -------------------------------- | --------------------------------------------------------------- |
| Full handshake   | Usually 2 round trips            | Usually 1 round trip                                            |
| Cipher suites    | More legacy choices              | Smaller modern set                                              |
| Key exchange     | Supports older mechanisms        | Forward-secret ephemeral key exchange in normal full handshakes |
| RSA key exchange | Supported                        | Removed                                                         |
| 0-RTT            | Not supported                    | Supported with restrictions                                     |
| Security         | Secure when correctly configured | Improved security and simpler negotiation                       |

### What is 0-RTT?
TLS 1.3 supports an optional feature called early data or 0-RTT.

A returning client may send application data with its initial handshake flight, using previously established resumption information.

It can reduce latency.

However, 0-RTT data can be replayed under certain conditions.

Therefore, it should not be used indiscriminately for operations such as:

- Payments.
- Account deletion.
- Creating financial transactions.
- Other non-idempotent operations.

This is where your understanding of HTTP idempotency becomes useful.

## 4.6 What is certificate termination?
In production, TLS is frequently terminated at a reverse proxy or load balancer.

For example:

```
Client
  |
  | HTTPS
  v
Load Balancer
  |
  | HTTP or HTTPS
  v
Go Backend
```

The load balancer handles:

- TLS handshake.
- Certificate management.
- Encryption/decryption.
- Routing traffic to backend instances.

Your Go application might receive ordinary HTTP internally, or HTTPS if the infrastructure uses encrypted connections between services.

Internal HTTP should only be used when the network and security architecture make that appropriate.

# 5. Keep-Alive — Connection Reuse
Now imagine a browser makes these requests:

```
GET /users
GET /products
GET /orders
GET /profile
```

A naive implementation might establish a new TCP connection for every request.

That would be expensive.

Every new HTTPS connection may require:

1. DNS resolution, unless cached.
2. TCP handshake.
3. TLS handshake.
4. HTTP request.
5. HTTP response.
6. Connection termination.

Repeatedly performing these operations adds latency and resource overhead.

Keep-alive helps avoid that.

## 5.1 What is HTTP Keep-Alive?
HTTP keep-alive means that the underlying connection can remain open after an HTTP response so that additional requests can use it.

Without connection reuse:

```
Request 1
   |
TCP connection 1
   |
Response 1
   |
Close connection

Request 2
   |
TCP connection 2
   |
Response 2
   |
Close connection
```

With connection reuse:

```
TCP connection
      |
      |--- Request 1
      |--- Response 1
      |
      |--- Request 2
      |--- Response 2
      |
      |--- Request 3
      |--- Response 3
      |
   Connection closes later
```

This reduces connection setup overhead.

## 5.2 HTTP/1.0 vs HTTP/1.1 Keep-Alive
HTTP/1.0 generally used one connection per request unless keep-alive was explicitly negotiated through headers.

HTTP/1.1 made persistent connections the default.

A connection can be closed explicitly using:

```
Connection: close
```

For HTTP/1.1, the following is generally unnecessary:

```
Connection: keep-alive
```

Persistent connections are already the default.

## 5.3 Important distinction: HTTP Keep-Alive vs TCP Keepalive
These two concepts have similar names but different purposes.

| HTTP Keep-Alive                                | TCP Keepalive                                           |
| ---------------------------------------------- | ------------------------------------------------------- |
| Reuses a connection for multiple HTTP requests | Detects whether an idle TCP peer may still be reachable |
| Application-layer concept                      | Transport-layer mechanism                               |
| Avoids repeated connection establishment       | Helps detect certain dead connections                   |
| Relevant to HTTP connection management         | Relevant to TCP socket management                       |

### HTTP Keep-Alive
```
Request 1 → Response 1
Request 2 → Response 2
Request 3 → Response 3
```

One connection is reused for multiple requests.

### TCP Keepalive
Imagine:

```
Client ---------------- Server
         TCP connection
```

The connection stays idle for a long time.

TCP keepalive probes can be sent to determine whether the peer is still responsive.

If the peer doesn't respond according to the configured policy, the connection may be considered dead.

TCP keepalive is not the same as an application-level heartbeat.

## 5.4 What happens if the server closes an idle connection?
HTTP servers and proxies may close idle connections after a timeout.

For example:

```
Idle timeout = 60 seconds
```

If a connection is idle beyond that period, the server may close it.

This is normal.

The client must handle the possibility that a previously reusable connection is no longer available.

## 5.5 Keep-Alive in Go
Go's `net/http` package supports persistent connections.

### Go HTTP server
```
package main

import (
    "log"
    "net/http"
    "time"
)

func main() {
    mux := http.NewServeMux()

    mux.HandleFunc("GET /users", func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        w.Write([]byte("Users"))
    })

    server := &http.Server{
        Addr:              ":8080",
        Handler:           mux,
        ReadHeaderTimeout: 5 * time.Second,
        IdleTimeout:       60 * time.Second,
    }

    log.Fatal(server.ListenAndServe())
}
```

`IdleTimeout` controls how long an HTTP connection can remain idle while waiting for a new request.

It is not the maximum duration of an active request.

### Go HTTP client
```
package main

import (
    "net"
    "net/http"
    "time"
)

func main() {
    transport := &http.Transport{
        MaxIdleConns:        100,
        MaxIdleConnsPerHost: 10,
        MaxConnsPerHost:     20,
        IdleConnTimeout:     90 * time.Second,

        DialContext: (&net.Dialer{
            Timeout:   5 * time.Second,
            KeepAlive: 30 * time.Second,
        }).DialContext,
    }

    client := &http.Client{
        Transport: transport,
        Timeout:   10 * time.Second,
    }

    _ = client
}
```

Understand the fields:

| Field                 | Meaning                                               |
| --------------------- | ----------------------------------------------------- |
| `MaxIdleConns`        | Maximum total idle connections                        |
| `MaxIdleConnsPerHost` | Maximum idle connections per host                     |
| `MaxConnsPerHost`     | Maximum total connections per host                    |
| `IdleConnTimeout`     | Maximum idle time before an idle connection is closed |
| `DialContext.Timeout` | Connection establishment timeout                      |
| `Dialer.KeepAlive`    | TCP keepalive probe configuration                     |

For production clients, configure and reuse one `http.Client` and its transport rather than creating a new client for every request.

Also, when using a response body, close it:

```
resp, err := client.Get("https://example.com")
if err != nil {
    return
}
defer resp.Body.Close()
```

For HTTP/1.1, reading the response body to EOF and closing it allows the connection to be reused in the normal case.

**Backend insight:** Connection reuse is important for service-to-service communication. Without it, a Go backend making frequent requests to another service can waste time and resources repeatedly creating TCP and TLS connections.

# 6. HTTP/1.1 — How it works
HTTP/1.1 is a text-oriented HTTP protocol standardized in RFC 9112, with semantics defined in RFC 9110.

It uses a request-response model.

Example request:

```
GET /users/42 HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer token123
```

Example response:

```
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 27

{"id":42,"name":"Ankush"}
```

The HTTP/1.1 protocol has several important characteristics.

- Text-based message syntax.
- Persistent connections by default.
- Multiple requests can use one connection sequentially.
- Requests and responses are framed using headers, content length, chunked transfer coding, and connection semantics.

## 6.1 The major limitation: Head-of-Line Blocking
Consider one HTTP/1.1 connection.

A client sends:

```
Request 1: GET /large-file
Request 2: GET /profile
Request 3: GET /notifications
```

Suppose the server takes 5 seconds to complete the large file request.

With ordinary sequential HTTP/1.1 request-response processing on one connection, the later requests cannot receive their responses ahead of the first response.

```
One TCP connection

Request 1 ────────────────>
Request 2 ────────────────>
Request 3 ────────────────>

Response 1 <─────────────── 5 seconds

Response 2 <───────────────
Response 3 <───────────────
```

This is HTTP-level head-of-line blocking.

HTTP/1.1 supports pipelining in principle, but responses must remain in request order, and practical browser usage has largely avoided it because of this limitation and implementation complications.

## 6.2 How browsers work around HTTP/1.1 limitations
Browsers commonly open multiple TCP connections to the same origin.

Example:

```
Connection 1:
    GET /large-file

Connection 2:
    GET /profile

Connection 3:
    GET /notifications
```

Now the requests can progress independently.

But this creates overhead:

- More TCP connections.
- More TLS handshakes.
- More connection state.
- More socket and memory usage.
- More pressure on server resources.

HTTP/2 addresses this limitation with multiplexing.

# 7. HTTP/2 — Multiplexing and Binary Framing
HTTP/2 is standardized in RFC 9113.

Its primary goals include improving performance while retaining HTTP semantics.

It does not change the fundamental HTTP methods, status codes, headers or resource semantics.

Instead, it changes how HTTP messages are transmitted.

Major features:

1. Binary framing.
2. Multiplexing.
3. Stream prioritization mechanisms.
4. Header compression using HPACK.
5. One TCP connection can carry many concurrent HTTP streams.

## 7.1 Binary framing
HTTP/1.1 uses textual message syntax.

HTTP/2 uses binary frames.

Instead of transmitting the entire request as one textual block, HTTP/2 divides communication into frames.

Common frame types include:

| Frame         | Purpose                                  |
| ------------- | ---------------------------------------- |
| DATA          | Carries request or response body data    |
| HEADERS       | Carries header information               |
| SETTINGS      | Communicates connection-level settings   |
| WINDOW_UPDATE | Controls flow control                    |
| RST_STREAM    | Terminates a stream                      |
| PING          | Connection health/round-trip measurement |
| GOAWAY        | Initiates graceful connection shutdown   |
| PUSH_PROMISE  | Associated with server push              |

You don't need to manually construct these frames when using Go's standard HTTP library.

The HTTP/2 implementation handles them.

## 7.2 What is multiplexing?
Multiplexing is the most important HTTP/2 concept.

In HTTP/1.1, requests on one connection are generally processed in sequence.

In HTTP/2, multiple independent streams can share one connection.

Consider:

```
One TCP connection
        |
        +------ Stream 1: GET /users
        |
        +------ Stream 3: GET /products
        |
        +------ Stream 5: GET /orders
        |
        +------ Stream 7: GET /profile
```

Each stream has its own identity.

Frames from different streams can be interleaved on the same connection.

## HTTP/2 multiplexing
**One TCP connection**

**Stream 1**

A

A

A

**Stream 3**

B

B

**Stream 5**

C

C

C

**Stream 7**

D

D

Conceptual illustration: frames from multiple streams can be interleaved on the same connection.

Suppose:

```
Stream 1: GET /large-file
Stream 3: GET /profile
Stream 5: GET /notifications
```

The server can send frames for the profile and notifications responses while the large file response is still being transmitted.

This avoids HTTP/1.1's request-response ordering restriction.

**Important:** Multiplexing does not mean that all requests are processed by the server simultaneously. Actual processing depends on the server, application, CPU, database and resource availability.

## 7.3 HTTP/2 streams and frames
Understand the difference:

- A connection represents the underlying HTTP/2 connection.
- A stream is an independent logical exchange of request and response.
- A frame is the unit of transmission.
- Multiple frames can belong to one stream.
- Frames from multiple streams can be interleaved.

Example:

```
TCP Connection
    |
    +-- Stream 1
    |      |
    |      +-- HEADERS
    |      +-- DATA
    |      +-- DATA
    |
    +-- Stream 3
    |      |
    |      +-- HEADERS
    |      +-- DATA
    |
    +-- Stream 5
           |
           +-- HEADERS
           +-- DATA
```

This is the core design of HTTP/2.

## 7.4 HPACK — Header Compression
HTTP requests often repeat headers.

Example:

```
GET /users HTTP/1.1
Host: api.example.com
Authorization: Bearer token123
Accept: application/json
```

Another request:

```
GET /products HTTP/1.1
Host: api.example.com
Authorization: Bearer token123
Accept: application/json
```

Notice that several headers are repeated.

Sending them repeatedly creates unnecessary overhead.

HTTP/2 uses HPACK header compression.

It can reduce header size by using:

- Static tables.
- Dynamic tables.
- Huffman coding.

This is particularly useful when clients make many small API requests.

**Security note:** HPACK is not encryption. TLS provides encryption when HTTP/2 is used over HTTPS.

## 7.5 HTTP/2 flow control
HTTP/2 has flow control at two levels:

1. Stream level.
2. Connection level.

Imagine a client downloading multiple resources.

The receiver may not be able to process incoming data at the same rate as the sender transmits it.

HTTP/2 uses `WINDOW_UPDATE` frames to regulate how much DATA the sender can transmit.

This prevents a fast sender from overwhelming a slower receiver.

Remember:

- TCP flow control protects the TCP receiver.
- TCP congestion control responds to network congestion.
- HTTP/2 flow control regulates DATA transmission at the HTTP/2 stream and connection levels.

These are different mechanisms.

## 7.6 Does HTTP/2 completely eliminate Head-of-Line Blocking?
No.

This is an important interview question.

HTTP/2 solves the HTTP/1.1 application-level response-ordering limitation by multiplexing streams.

However, HTTP/2 usually runs over TCP.

TCP provides one ordered byte stream.

Suppose:

```
TCP packet 1: Stream 1 data
TCP packet 2: Stream 3 data
TCP packet 3: Stream 5 data
```

Now packet 2 gets lost.

Even if packet 3 arrives successfully, TCP cannot deliver those later bytes to the application until the missing earlier bytes have been recovered.

This can delay data belonging to multiple HTTP/2 streams.

This is called TCP-level head-of-line blocking.

The key distinction:

| HTTP/1.1                                                                   | HTTP/2                                                  |
| -------------------------------------------------------------------------- | ------------------------------------------------------- |
| HTTP-level HOL from sequential request-response processing on a connection | Avoids that HTTP-level restriction through multiplexing |
| Multiple connections commonly used to gain parallelism                     | Multiple streams share one connection                   |
| TCP-level HOL exists                                                       | TCP-level HOL still exists                              |

HTTP/3 addresses the remaining transport-level issue using QUIC.

# 8. HTTP/1.1 vs HTTP/2 — Complete comparison
[HTTP1 vs HTTP2 vs HTTP3 - A Deep Dive](https://images.openai.com/static-rsc-4/b2fVd7Yowzojx2HMFAWZdkDpB53PPvVKDCxqcq1VKa1e_2NCs40xWwYTYfZub_CgYm9D7FGuw9_z37tHRqRezNSlTz8pLbGBg9SsQjjPpupBaMN0BjdLjNvtnqHJUNxM3bQkD-lvKtKg2HjBuqPTq99GqhOufpJ3nYh9KXv_H18?purpose=inline)

**HTTP/1.1**

Sequential request-response behavior on one connection

[Top Strategies to Reduce Latency - ByteByteGo Newsletter](https://images.openai.com/static-rsc-4/R-E34K55T4BETlLK-oODqTIn3I4lvFFxKUUIkRZz9Cj0ygM_VdZyFwX1u_cvd3wl9BS7nyDJo5_-JLdh5reTBQFk6cPAq-0XQc74WTI8q0uYbzixS91qUD3-WHzqKvYA3792eDy1g3CEN_XRYWysSQJ-7-63t7nkPw8T5tkzFBA?purpose=inline)

**HTTP/2**

Multiple interleaved streams on one connection

| Feature               | HTTP/1.1                                          | HTTP/2                                                                              |
| --------------------- | ------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Protocol format       | Text-based syntax                                 | Binary framing                                                                      |
| Connection            | Persistent by default                             | Persistent                                                                          |
| Multiplexing          | No true multiplexing                              | Yes                                                                                 |
| Multiple requests     | Sequential on a single connection in common usage | Concurrent streams                                                                  |
| Header compression    | No built-in HPACK                                 | HPACK                                                                               |
| Request pipelining    | Supported but rarely used                         | Not needed                                                                          |
| Head-of-line blocking | HTTP-level and TCP-level                          | TCP-level remains                                                                   |
| Server push           | No                                                | Defined, but deprecated in browser implementations and disabled in many deployments |
| Connection usage      | Often multiple connections per origin             | Typically fewer connections                                                         |
| Flow control          | TCP-level                                         | TCP-level and HTTP/2-level                                                          |
| Transport             | TCP                                               | TCP                                                                                 |

### When should you use HTTP/2?
HTTP/2 is useful when:

- A client makes many API requests.
- Many small resources need to be transferred.
- Repeated headers create overhead.
- Multiple streams need to share a connection.
- You want better connection utilization.

However, HTTP/2 does not automatically make every API faster.

Performance still depends on:

- Server processing time.
- Database query latency.
- Payload size.
- Network conditions.
- Compression overhead.
- Connection management.
- Application architecture.

# 9. HTTP/3 — Why it was introduced
You should at least understand HTTP/3 because it completes the story.

HTTP/2 multiplexes multiple streams over TCP.

But TCP's ordered byte stream can create cross-stream blocking when a packet is lost.

HTTP/3 uses QUIC, which runs over UDP.

## Transport architecture
**HTTP/1.1 and HTTP/2**

**TLS (HTTP/2 uses TLS in common browser deployments)**

**TCP**

**HTTP/3**

**QUIC (TLS 1.3 integrated)**

**UDP**

QUIC provides:

- Independent streams.
- TLS 1.3 security.
- Connection migration.
- Reduced cross-stream head-of-line blocking.
- Faster connection establishment in some scenarios.

If a packet belonging to one QUIC stream is lost, it does not necessarily block delivery of data on unrelated streams.

However, QUIC still has congestion control, retransmission and other reliability mechanisms. It does not eliminate every form of network delay or packet-loss impact.

# 10. Complete lifecycle: What happens when you call a Go API?
Now let's connect everything.

Suppose you execute:

```
curl https://api.example.com/users/42
```

Here is the complete sequence.

## Complete HTTPS request lifecycle
1. **DNS resolution**

   `api.example.com` is resolved to an IP address.
2. **TCP connection**

   Client and server complete the TCP three-way handshake.
3. **TLS handshake**

   Client and server negotiate TLS parameters, authenticate the server and derive traffic keys.
4. **HTTP protocol negotiation**

   ALPN determines whether HTTP/1.1 or HTTP/2 is used in the TLS connection.
5. **HTTP request**

   Client sends `GET /users/42`.
6. **Go server receives request**

   The `net/http` server parses the request and routes it to the appropriate handler.
7. **Application processing**

   Handler calls service, repository and database as needed.
8. **HTTP response**

   Server sends status code, headers and response body.
9. **TLS encryption**

   The HTTP response is protected in TLS records and transmitted.
10. **Client receives response**

    TLS decrypts the data and the HTTP client processes the response.
11. **Connection reuse**

    The connection may remain open for future requests.

One critical optimization: DNS resolution, TCP establishment and TLS negotiation do not necessarily happen for every request. With caching and connection reuse, many subsequent requests skip some or all of those steps.

# 11. How this works in Go
Let's look at a practical HTTPS server.

## 11.1 Basic HTTP server
```
package main

import (
    "log"
    "net/http"
)

func main() {
    mux := http.NewServeMux()

    mux.HandleFunc("GET /users", func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        w.Header().Set("Content-Type", "application/json")
        w.Write([]byte(`{"users":["Alice","Bob"]}`))
    })

    log.Fatal(http.ListenAndServe(":8080", mux))
}
```

This starts an HTTP server.

It does not provide TLS encryption by itself.

## 11.2 HTTPS server
Go provides `ListenAndServeTLS`.

```
package main

import (
    "log"
    "net/http"
    "time"
)

func main() {
    mux := http.NewServeMux()

    mux.HandleFunc("GET /users", func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        w.Header().Set("Content-Type", "application/json")
        w.Write([]byte(`{"users":["Alice","Bob"]}`))
    })

    server := &http.Server{
        Addr:              ":443",
        Handler:           mux,
        ReadHeaderTimeout: 5 * time.Second,
        ReadTimeout:       15 * time.Second,
        WriteTimeout:      30 * time.Second,
        IdleTimeout:       60 * time.Second,
    }

    log.Fatal(server.ListenAndServeTLS(
        "server.crt",
        "server.key",
    ))
}
```

You need:

- `server.crt`: TLS certificate.
- `server.key`: corresponding private key.

The server performs TLS handshakes and handles encrypted HTTP communication.

For production, use a certificate issued by a trusted CA and protect the private key carefully.

## 11.3 HTTP/2 support in Go
Go's `net/http` package supports HTTP/2.

In the common HTTPS configuration, HTTP/2 is negotiated automatically when the client and server support it.

Example:

```
package main

import (
    "fmt"
    "net/http"
)

func main() {
    http.HandleFunc("/", func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        fmt.Fprintln(w, "Protocol:", r.Proto)
    })

    http.ListenAndServeTLS(
        ":443",
        "server.crt",
        "server.key",
        nil,
    )
}
```

If HTTP/2 is negotiated, the response might contain:

```
Protocol: HTTP/2.0
```

If HTTP/1.1 is negotiated:

```
Protocol: HTTP/1.1
```

You can also inspect the negotiated protocol from a Go client:

```
package main

import (
    "fmt"
    "net/http"
)

func main() {
    client := &http.Client{}

    resp, err := client.Get("https://example.com")
    if err != nil {
        panic(err)
    }
    defer resp.Body.Close()

    fmt.Println("Protocol:", resp.Proto)
    fmt.Println("HTTP/2:", resp.ProtoMajor == 2)
}
```

For explicit HTTP/2 configuration, Go also provides the `golang.org/x/net/http2` package. This is useful when you need more direct control over HTTP/2 configuration.

# 12. Backend engineering: Why these concepts matter
Let's connect these concepts to your planned backend projects.

## A. URL shortener
Imagine your service:

```
POST /api/v1/urls
GET  /{shortCode}
```

When a user accesses:

```
https://short.example.com/abc123
```

The request involves:

- DNS to resolve `short.example.com`.
- TCP to establish a connection.
- TLS to secure the connection.
- HTTP to send the redirect request.
- Your Go application to look up `abc123`.
- HTTP response to return a redirect, usually `301`, `302`, `307` or `308` depending on the intended behavior.

You should also consider:

- HTTP connection reuse.
- TLS certificate renewal.
- DNS TTL.
- Reverse proxies.
- Load balancers.
- Redirect caching.
- Rate limiting.

## B. Job queue
Imagine a worker communicates with your job queue service:

```
Worker → Job Queue API → Database
```

If the worker sends thousands of HTTP requests, creating a new TCP and TLS connection every time is inefficient.

Connection pooling and keep-alive become important.

HTTP/2 can help when multiple requests share a connection, but it does not replace proper queue architecture or concurrency control.

## C. Microservices
Suppose you have:

```
API Gateway
    |
    +---- User Service
    |
    +---- Payment Service
    |
    +---- Notification Service
```

Each service communicates over a network.

You need to understand:

- DNS service discovery.
- TCP connection management.
- TLS between services.
- Timeouts.
- Retries.
- Connection pooling.
- HTTP/2 multiplexing.
- Load balancing.
- Failure handling.

A network request is not guaranteed to succeed just because your code successfully called `client.Do()`.

The server may be unavailable, the connection may fail, or the request may time out.

Also, if a request times out, you might not know whether the server processed it. This is why retries and idempotency must be designed together.

# 13. Common misconceptions — Interview preparation
| Question                                          | Correct understanding                                                                                                         |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Does TCP encrypt data?                            | No. TLS provides encryption.                                                                                                  |
| Does HTTPS mean a different HTTP method?          | No. HTTPS is HTTP protected by TLS.                                                                                           |
| Does DNS always use UDP?                          | No. It can also use TCP and encrypted transports.                                                                             |
| Does TCP preserve message boundaries?             | No. TCP is a byte stream.                                                                                                     |
| Does TCP guarantee delivery?                      | It provides reliable delivery while a connection remains viable; it cannot guarantee application-level processing or success. |
| Is HTTP/1.1 keep-alive enabled by default?        | Yes, persistent connections are the default in HTTP/1.1.                                                                      |
| Is TCP keepalive the same as HTTP keep-alive?     | No.                                                                                                                           |
| Does HTTP/2 eliminate all head-of-line blocking?  | No. TCP-level HOL remains.                                                                                                    |
| Does HTTP/2 use UDP?                              | No, HTTP/2 normally uses TCP.                                                                                                 |
| Does HTTP/3 use TCP?                              | No, it uses QUIC over UDP.                                                                                                    |
| Does TLS 1.3 use only asymmetric encryption?      | No. It uses key establishment and symmetric traffic encryption.                                                               |
| Does HTTP/2 change REST API semantics?            | No. It primarily changes HTTP message transport and framing.                                                                  |
| Does every HTTP request need a new TLS handshake? | No. Connections can be reused.                                                                                                |

# 14. What you should practice
Don't just read these concepts. Run a few commands and inspect actual network behavior.

## Practical exercises
**Exercise 1 — DNS**

```
nslookup google.com
```

Then:

```
dig google.com
dig A google.com
dig AAAA google.com
```

Understand the IP address, DNS record type and query time.

**Exercise 2 — TCP**

Inspect active TCP connections:

```
netstat -ano
```

Or on Linux:

```
ss -tn
```

Understand local address, remote address and connection state.

**Exercise 3 — TLS**

Inspect a TLS certificate and handshake:

```
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

Inspect the certificate:

```
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  </dev/null 2>/dev/null | openssl x509 -text -noout
```

Observe:

- Subject.
- Issuer.
- Validity.
- Subject Alternative Names.
- Public key.
- Signature algorithm.

**Exercise 4 — HTTP versions**

Check the negotiated HTTP version:

```
curl -I --http1.1 https://example.com
```

```
curl -I --http2 https://example.com
```

For HTTP/2, check whether the server actually supports it. `curl` may otherwise report that HTTP/2 is unavailable or use a fallback depending on the invocation and build.

**Exercise 5 — Connection reuse**

Use curl with verbose output:

```
curl -v https://example.com https://example.com
```

Inspect connection-related messages. For a controlled experiment, compare repeated requests using one persistent client against independent clients.

**Exercise 6 — Packet inspection**

Install Wireshark and capture traffic.

Useful filters:

```
dns
tcp
tls
http
http2
```

Try to identify:

- DNS query and response.
- TCP SYN, SYN-ACK and ACK.
- TLS ClientHello and ServerHello.
- HTTP/2 frames, if traffic is decryptable or otherwise available for inspection.

# 15. Recommended learning order and official documentation
I recommend studying these topics in this order:

| Order | Topic      | What to master                                                 |
| ----- | ---------- | -------------------------------------------------------------- |
| 1     | DNS        | Resolution, caching, TTL, record types                         |
| 2     | TCP        | Handshake, sequence numbers, ACK, retransmission, flow control |
| 3     | TLS        | Certificates, public/private keys, TLS 1.3 handshake           |
| 4     | HTTPS      | HTTP over TLS                                                  |
| 5     | Keep-Alive | Persistent connections, pooling, timeouts                      |
| 6     | HTTP/1.1   | Message framing, persistent connections, HOL                   |
| 7     | HTTP/2     | Streams, frames, multiplexing, HPACK, flow control             |
| 8     | HTTP/3     | QUIC and transport-level HOL differences                       |

**Official resources:**

- [Go net/http documentation](https://pkg.go.dev/net/http?utm_source=chatgpt.com)
- [Go crypto/tls documentation](https://pkg.go.dev/crypto/tls?utm_source=chatgpt.com)
- [Go net package](https://pkg.go.dev/net?utm_source=chatgpt.com)
- [RFC 1034 — DNS Concepts](https://www.rfc-editor.org/rfc/rfc1034?utm_source=chatgpt.com)
- [RFC 9293 — TCP](https://www.rfc-editor.org/rfc/rfc9293?utm_source=chatgpt.com)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446?utm_source=chatgpt.com)
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112?utm_source=chatgpt.com)
- [RFC 9113 — HTTP/2](https://www.rfc-editor.org/rfc/rfc9113?utm_source=chatgpt.com)
- [RFC 9114 — HTTP/3](https://www.rfc-editor.org/rfc/rfc9114?utm_source=chatgpt.com)

## Final understanding checklist
**Your networking mastery checklist**

0/15 completed

I can explain how DNS resolves a domain into an IP address.

I understand DNS caching, TTL and common record types.

I can explain TCP's three-way handshake.

I understand sequence numbers, ACKs and retransmission.

I understand why TCP is a byte stream rather than a message protocol.

I can explain TCP flow control vs congestion control.

I understand TLS certificates and certificate validation.

I can explain the TLS 1.3 handshake and key derivation.

I understand symmetric vs asymmetric cryptography.

I can distinguish HTTP Keep-Alive from TCP Keepalive.

I understand connection pooling and timeouts in Go.

I can explain HTTP/1.1 head-of-line blocking.

I understand HTTP/2 streams, frames, multiplexing and HPACK.

I understand why HTTP/2 still experiences TCP-level head-of-line blocking.

I can explain how HTTP/3 and QUIC address that limitation.
