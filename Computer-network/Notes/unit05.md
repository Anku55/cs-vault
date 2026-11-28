# — Application Layer Fundamentals

> Computer Networks | Study Notes, Interview Preparation and Practical Labs

## Table of Contents
- [2.1 Application Layer Introduction](#21-application-layer-introduction)
- [2.2 DNS](#22-dns--domain-name-system)
- [2.3 HTTP](#23-http--hypertext-transfer-protocol)
- [2.4 HTTPS and TLS](#24-https-and-tls)
- [2.5 File Transfer Protocols](#25-file-transfer-protocols)
- [2.6 Network Security](#26-network-security)
- [2.7 Web Services and REST APIs](#27-web-services-and-rest-apis)
- [2.8 IoT Real-Time Protocols](#28-real-time-communication-protocols-for-iot-and-embedded-systems)
- [2.9 VLSI Communication Security](#29-security-in-vlsi-communication-systems)
- [2.10 Networking in VLSI CAD/EDA](#210-role-of-computer-networks-in-vlsi-cad-and-eda-tools)
- [2.11 IoT and Embedded VLSI Devices](#211-iot-applications-and-network-communication-for-embedded-vlsi-devices)
- [Practical Labs](#practical-labs)
- [Interview Questions](#interview-questions)
- [Quick Revision](#quick-revision)
- [Important Ports](#important-ports)
- [References](#references)

---

# 2.1 Application Layer Introduction

## What is the Application Layer?

The Application Layer is the topmost OSI layer. It provides network-facing services and communication rules used by end-user applications. It is not the user interface itself; it defines how software exchanges messages across a network.

Examples:
- A browser uses HTTP/HTTPS to retrieve web resources.
- An application uses DNS to resolve a domain name.
- An email client uses SMTP to send messages and IMAP/POP3 to retrieve them.
- An IoT device may publish sensor data using MQTT.

```text
+-----------------------------+
| 7. Application | HTTP, DNS  |
+-----------------------------+
| 6. Presentation | Encoding  |
+-----------------------------+
| 5. Session | Dialog control |
+-----------------------------+
| 4. Transport | TCP, UDP     |
+-----------------------------+
| 3. Network | IP, routing    |
+-----------------------------+
| 2. Data Link | Ethernet     |
+-----------------------------+
| 1. Physical | Signals       |
+-----------------------------+
```

In the TCP/IP model, application protocols cover responsibilities often associated with OSI application, presentation, and session layers.

## Services provided

| Service | Purpose | Examples |
|---|---|---|
| Web access | Retrieve resources | HTTP, HTTPS |
| Name resolution | Resolve names to records | DNS |
| Email | Send and retrieve mail | SMTP, IMAP, POP3 |
| File transfer | Transfer files | FTP, SFTP |
| Remote access | Secure remote shell | SSH |
| Messaging | Exchange events/messages | MQTT, WebSocket |
| Time synchronization | Synchronize clocks | NTP |

## Application-layer protocols

A protocol specifies message formats, field meanings, operations, error behavior, and communication rules.

| Protocol | Purpose | Common transport |
|---|---|---|
| HTTP | Web communication | TCP; HTTP/3 uses QUIC over UDP |
| DNS | Name resolution | UDP and TCP |
| SMTP | Email transfer | TCP |
| IMAP / POP3 | Mailbox access | TCP |
| FTP | File transfer | TCP |
| SSH | Secure remote access | TCP |
| MQTT | Lightweight messaging | Commonly TCP |
| CoAP | Constrained-device web transfer | Commonly UDP |

## Client-server architecture

A server offers a service; clients initiate requests.

```text
Client A ---- request ----                           >---- Server
Client B ---- request ----/       |
          <------ responses ------+
```

Examples include browsers and web servers, mobile applications and APIs, and database clients and database servers.

Advantages: centralized administration, consistent data management, and easier access control. Challenges: server bottlenecks, availability requirements, and scaling.

## Peer-to-peer architecture

In P2P systems, nodes can act as both clients and servers and exchange data directly or through coordination infrastructure.

```text
       Peer A
       /    \
   Peer B---Peer C
       \    /
       Peer D
```

Advantages include distributed resources and reduced dependence on one data-serving node. Challenges include peer discovery, churn, trust, NAT traversal, and data availability. P2P systems may still use trackers or bootstrap nodes.

## Request-response communication

1. Client creates a request.
2. Server receives and parses it.
3. Server performs the operation.
4. Server returns a response.
5. Client interprets the result.

Example:

```http
GET /users/42 HTTP/1.1
Host: api.example.com
Accept: application/json
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":42,"name":"Ankush"}
```

HTTP uses request-response. MQTT commonly uses publish-subscribe.

## Stateful vs stateless communication

| Stateless | Stateful |
|---|---|
| Each request contains context needed to process it | System retains conversational/session state |
| Easier to distribute across servers | May require session replication or affinity |
| REST-style API design | Stateful remote terminal session |

HTTP is stateless at protocol level, but applications can add state using cookies, tokens, or server-side sessions.

## Application vs transport layer

| Application layer | Transport layer |
|---|---|
| Defines application messages and semantics | Provides process-to-process delivery |
| Understands HTTP methods, DNS records | Understands ports, segments, reliability |
| HTTP, DNS, SMTP, MQTT | TCP, UDP |

HTTP defines what `GET /users` means; TCP provides a reliable ordered byte stream for HTTP/1.1 and HTTP/2.

## Protocols vs APIs

A protocol defines communication rules between systems. An API defines operations exposed by a software component. A REST API commonly uses HTTP, but APIs can also use gRPC, messaging, or custom protocols. An API may be local or remote; a protocol is about communication behavior and representation.

---

# 2.2 DNS — Domain Name System

**Interview priority: High**

## What is DNS and why is it required?

DNS is a distributed hierarchical naming system. It resolves names such as `www.example.com` into records, commonly IP addresses. It avoids requiring people and applications to memorize numeric addresses. DNS also stores mail-server information, aliases, delegations, and text data.

## Domain hierarchy and namespace

```text
                    . (Root)
                       |
             +---------+---------+
             |                   |
            com                 org       TLD
             |
          example                         second-level domain
             |
            www                            subdomain/host
```

A fully qualified domain name identifies a name within the hierarchy. The final root dot is commonly omitted in everyday writing.

## DNS server roles

- **Root servers:** Refer resolvers to the relevant TLD servers.
- **TLD servers:** Refer resolvers to authoritative servers for a domain.
- **Authoritative servers:** Return records for the zones they serve.
- **Recursive resolver:** Obtains an answer for the client, using cache or upstream queries.
- **Stub resolver:** Client-side component that asks a recursive resolver.

## DNS resolution process

```text
Client -> Recursive Resolver -> Root
                              <- .com referral
                     -> TLD (.com)
                              <- example.com NS referral
                     -> Authoritative server
                              <- A/AAAA answer
Client <- Recursive Resolver (answer cached)
```

1. Application asks the OS resolver to resolve a name.
2. Stub resolver queries a recursive resolver.
3. Resolver checks its cache.
4. On a cache miss, it follows referrals from root to TLD to authoritative server.
5. Authoritative server returns the requested record or a negative answer.
6. Resolver caches the result according to applicable TTL and returns it.

The path may be shorter because delegations and records can already be cached.

## Recursive vs iterative queries

- **Recursive:** The queried server is asked to obtain a final answer or return an error. Common from stub resolver to recursive resolver.
- **Iterative:** The server returns the best information it has, often a referral. The requester follows it. Common during resolver-to-authoritative lookup.

## DNS caching and TTL

TTL (Time To Live) is the number of seconds a record may be cached.

```text
www.example.com. 300 IN A 203.0.113.10
```

TTL = 300 seconds. Caching reduces latency and authoritative query load. A changed record may not be observed by clients with an unexpired cached answer. Lower TTLs can speed changes but increase query volume. DNS TTL is not IP packet TTL / Hop Limit.

## DNS record types

| Record | Purpose |
|---|---|
| A | Name to IPv4 address |
| AAAA | Name to IPv6 address |
| CNAME | Alias to another canonical name |
| MX | Mail exchanger for a domain |
| NS | Name servers for a zone |
| TXT | Text data; often verification and email policy |
| PTR | Reverse address-to-name mapping |
| SOA | Zone authority metadata, serial and timers |

A CNAME points to a name, not an IP. MX records can include preference values. A zone apex generally cannot be a conventional CNAME because it must also contain SOA and NS records.

## DNS over UDP and TCP

DNS commonly uses UDP port 53 for ordinary queries. TCP port 53 is also used, including for zone transfers and cases where a response requires TCP. DNS does not exclusively use UDP.

## DoH and DoT

| DoH | DoT |
|---|---|
| DNS carried over HTTPS | DNS carried over TLS |
| Commonly HTTPS port 443 | Commonly TCP port 853 |
| Uses HTTP infrastructure | Dedicated DNS-over-TLS service |
| Encrypted client-to-resolver path | Encrypted client-to-resolver path |

Encrypted DNS does not hide queries from the resolver itself.

## DNS spoofing and cache poisoning

DNS spoofing supplies false DNS information to redirect a client. Cache poisoning attempts to insert forged records into a resolver cache.

Defenses include DNSSEC validation, secure resolver software, randomized query identifiers and source ports, encrypted client-resolver transport, and monitoring. DNSSEC authenticates DNS data and protects integrity; it does not encrypt DNS records.

## Reverse DNS

Reverse DNS maps an IP address to a name using PTR records:
- IPv4: `in-addr.arpa`
- IPv6: `ip6.arpa`

PTR records are useful in diagnostics and some mail-server checks, but do not prove that a host is trustworthy.

## Practical DNS lab (Windows)

```powershell
nslookup example.com
nslookup -type=MX example.com
nslookup -type=NS example.com
nslookup -type=TXT example.com
nslookup 8.8.8.8

Resolve-DnsName example.com
Resolve-DnsName example.com -Type AAAA
Resolve-DnsName example.com -Type MX
Resolve-DnsName example.com -Type TXT
Resolve-DnsName 8.8.8.8 -Type PTR
ipconfig /flushdns
```

Wireshark:
1. Capture on the active interface.
2. Apply display filter `dns`.
3. Run `nslookup example.com`.
4. Inspect transaction ID, query name/type, flags, answer, and TTL.
5. Compare a fresh lookup with a cached lookup. A cache hit may generate no external DNS packet.

---

# 2.3 HTTP — Hypertext Transfer Protocol

**Interview priority: Very high**

## What is HTTP?

HTTP is an application-layer protocol for transferring representations of resources between clients and servers. HTTP is stateless at protocol level. HTTP/1.1 and HTTP/2 commonly use TCP; HTTP/3 uses QUIC over UDP.

## Request-response model

```text
Client                         Server
  | -------- Request ----------> |
  |                              | Process
  | <------- Response ---------- |
```

## HTTP request structure

An HTTP/1.1 request contains a request line, headers, a blank line, and an optional body.

```http
POST /api/users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Accept: application/json
Authorization: Bearer <token>

{"name":"Ankush","role":"engineering"}
```

Request line format:

```text
METHOD SP request-target SP HTTP-version
```

The request body is optional; headers carry metadata such as host, content type, accepted formats, and authentication.

## HTTP response structure

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/users/42

{"id":42,"name":"Ankush"}
```

A response contains a status line, headers, a blank line, and an optional response body.

## HTTP methods

| Method | Purpose | Safe? | Idempotent? |
|---|---|---:|---:|
| GET | Retrieve representation | Yes | Yes |
| POST | Submit data / create subordinate resource | No | Not inherently |
| PUT | Create or replace target representation | No | Yes |
| PATCH | Partially modify a resource | No | Not inherently |
| DELETE | Remove target resource association | No | Yes |
| HEAD | GET-like metadata without response content | Yes | Yes |
| OPTIONS | Discover communication options | Yes | Yes |
| TRACE | Diagnostic request loop-back | Yes by semantics | Yes |

Safe means essentially read-only by intended semantics. Idempotent means repeating the request has the same intended effect as performing it once. PUT is generally replacement; PATCH applies a partial modification. TRACE is often disabled for security reasons.

## HTTP status code classes

| Class | Meaning |
|---|---|
| 1xx | Informational |
| 2xx | Success |
| 3xx | Redirection / cache-related |
| 4xx | Client error |
| 5xx | Server or gateway error |

### Important status codes

| Code | Meaning |
|---:|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Found; commonly temporary redirect |
| 304 | Not Modified; reuse cached representation |
| 400 | Bad Request |
| 401 | Authentication is required or failed |
| 403 | Request understood but refused |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict with current resource state |
| 422 | Content understood but semantically unprocessable |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway; invalid upstream response |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

**401 vs 403:** 401 is an authentication problem; 403 is a refusal to authorize.  
**502 vs 504:** 502 means invalid upstream response; 504 means upstream response did not arrive in time.

## Important HTTP headers

| Header | Purpose |
|---|---|
| Host | Identifies target host in HTTP/1.1 |
| Content-Type | Format of message content |
| Content-Length | Content size in octets when used |
| Accept | Response formats client can process |
| Authorization | Credentials for authentication |
| User-Agent | Identifies client software |
| Cookie | Sends stored cookies |
| Set-Cookie | Instructs browser to store a cookie |
| Cache-Control | Caching directives |
| ETag | Representation validator |
| If-None-Match | Conditional request using ETag |
| Location | Redirect target or created resource URI |
| Origin | Origin associated with cross-origin request |
| Access-Control-Allow-Origin | CORS response policy |

`Content-Type` describes what is being sent; `Accept` describes what the client can accept.

## Cookies and sessions

A server can send `Set-Cookie`; the browser stores the cookie and sends it on matching future requests.

```text
Client                       Server
  | -------- Login ----------> |
  | <--- Set-Cookie: sid=... -- |
  | ---- Cookie: sid=... -----> |
  | <--------- Response ------- |
```

Cookie attributes:
- `Secure`: send only over secure transport.
- `HttpOnly`: unavailable to ordinary JavaScript cookie APIs.
- `SameSite`: controls cross-site sending behavior.
- `Domain` and `Path`: define scope.
- `Expires` / `Max-Age`: define lifetime.

Session identifiers must be unpredictable and protected. Cookie flags do not replace server-side authorization.

## Persistent connections and Keep-Alive

HTTP/1.0 commonly opened a separate TCP connection per request unless extensions were used. HTTP/1.1 made persistent connections the default unless closed. Reusing connections reduces handshake overhead.

HTTP/2 and HTTP/3 use different connection management. HTTP/1 connection-specific headers such as `Connection` are not used in HTTP/2.

## HTTP caching, Cache-Control and ETag

Caching stores a response for reuse.

| Directive | Meaning |
|---|---|
| `max-age=3600` | Fresh for 3600 seconds |
| `no-cache` | Revalidate before reuse |
| `no-store` | Do not store |
| `private` | Intended for private cache |
| `public` | May be stored by shared caches, subject to rules |
| `must-revalidate` | Revalidate once stale |

Example:

```http
HTTP/1.1 200 OK
ETag: "v17"
Cache-Control: max-age=0
```

A later request may contain `If-None-Match: "v17"`. If unchanged, the server returns `304 Not Modified`; the client reuses its cached body.

## HTTP/1.0 vs HTTP/1.1 vs HTTP/2 vs HTTP/3

| Feature | HTTP/1.0 | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|---|
| Typical transport | TCP | TCP | TCP | QUIC over UDP |
| Persistent connection | Not default | Default | Connection-based | Connection-based |
| Binary framing | No | No | Yes | Yes |
| Multiplexing | No | No | Yes | Yes |
| Header compression | None standardized | None standardized | HPACK | QPACK |
| Transport HOL blocking | TCP | TCP | TCP can block streams | QUIC avoids TCP-level cross-stream HOL |

HTTP/1.1 pipelining permits multiple outstanding requests, but responses are ordered and a slow earlier response can block later responses. Browser use has been limited.

HTTP/2 multiplexes frames from multiple streams over one TCP connection. However, TCP is an ordered byte stream: packet loss can delay delivery of later bytes across all streams on that connection.

HTTP/3 maps HTTP streams to QUIC streams. Loss on one QUIC stream need not block delivery on other streams. QUIC still provides congestion control and loss recovery.

---

# 2.4 HTTPS and TLS

## HTTPS

HTTPS is HTTP protected by TLS. It provides confidentiality, integrity, and server authentication when correctly configured and validated.

```text
HTTP application data
        |
       TLS
        |
       TCP/IP       (HTTP/1.1 and HTTP/2)
```

HTTP/3 carries HTTP over QUIC, which integrates TLS 1.3 security mechanisms.

| HTTP | HTTPS |
|---|---|
| No TLS protection by itself | Uses TLS |
| Payload can be observed on an unencrypted path | Application data encrypted in transit |
| No TLS server identity check | Certificate-based server authentication |
| Common port 80 | Common port 443 |

HTTPS does not prove a site is honest or protect a compromised endpoint.

## SSL vs TLS

SSL is the obsolete predecessor to TLS. TLS is the modern standardized protocol family. SSL versions should not be enabled. Modern deployments should use TLS 1.2 or preferably TLS 1.3 where compatible. “SSL certificate” is a colloquial term for a certificate used with TLS.

## Encryption, authentication and integrity

| Goal | Meaning | TLS mechanism |
|---|---|---|
| Confidentiality | Prevent unauthorized reading | Symmetric authenticated encryption |
| Authentication | Verify peer identity | Certificates and handshake authentication |
| Integrity | Detect modification | Authentication tags / authenticated encryption |

TLS usually authenticates the server. Mutual TLS can also authenticate clients using certificates.

## Symmetric encryption

The same secret key encrypts and decrypts data. It is fast and suitable for bulk data, but the parties must establish the shared secret securely. Examples: AES and ChaCha20.

## Asymmetric cryptography and keys

Asymmetric cryptography uses a public/private key pair. Public keys can be shared; private keys must be protected. It supports digital signatures and key establishment.

Modern TLS 1.3 commonly uses ephemeral Diffie-Hellman key agreement (such as ECDHE) to establish shared secrets and signatures to authenticate the handshake. TLS 1.3 removed RSA key transport.

## Digital certificates and Certificate Authorities

A certificate binds an identity, such as a DNS name, to a public key and is signed by a CA directly or through an intermediate CA.

A certificate may contain subject alternative names, public key, issuer, validity period, serial number, key usage, and CA signature.

## Certificate chain of trust

```text
Trusted Root CA
      | signs
Intermediate CA
      | signs
Website certificate
      |
api.example.com
```

The client checks the chain to a trusted root, hostname, validity, constraints, and applicable revocation/policy rules.

## TLS handshake

Simplified TLS 1.3 handshake:

```text
Client                                      Server
  | -------- ClientHello ------------------> |
  | <------- ServerHello ------------------- |
  | <------- EncryptedExtensions ----------- |
  | <------- Certificate ------------------- |
  | <------- CertificateVerify ------------- |
  | <------- Finished ---------------------- |
  | -------- Finished ---------------------> |
  | <==== Encrypted application data ======> |
```

1. Client sends supported versions, cipher suites, extensions, and key share.
2. Server selects parameters and sends its key share.
3. Server sends certificate and proves possession of its private key.
4. Both sides derive traffic secrets.
5. Finished messages authenticate the handshake transcript.
6. Encrypted application data flows.

This is a simplified flow; actual messages depend on version and negotiated extensions.

## Session keys

TLS derives symmetric traffic keys from handshake secrets and transcript context. Symmetric encryption is efficient for high-volume application data.

## TLS 1.2 vs TLS 1.3

| TLS 1.2 | TLS 1.3 |
|---|---|
| Older version | Newer streamlined version |
| More legacy algorithm options | Removes many obsolete algorithms and modes |
| Full handshake commonly takes more round trips | Full handshake generally needs one round trip after TCP setup |
| Several key-exchange patterns | Modern ephemeral (EC)DHE or PSK-based establishment |
| More complex cipher suite combinations | Simplified cipher suites |

TLS 1.3 0-RTT is an optional optimization with replay risks; only replay-safe operations should use it.

## Certificate validation

A client should check validity period, hostname match, trusted chain, server-authentication usage, signatures, constraints, and applicable revocation/policy requirements. Never disable certificate validation as a production workaround.

## MITM and Perfect Forward Secrecy

A Man-in-the-Middle attacker attempts to intercept or alter communication. TLS helps by authenticating the server and protecting handshake/application data. Incorrect validation, compromised endpoints, or compromised trust stores can still create risk.

Perfect Forward Secrecy (PFS) means compromise of a long-term private key does not reveal previously recorded session traffic, assuming ephemeral key agreement was used and ephemeral secrets erased. Ephemeral Diffie-Hellman is a common mechanism.

---

# 2.5 File Transfer Protocols

## FTP

FTP transfers files between a client and server. It traditionally uses separate control and data connections.

```text
FTP Client                         FTP Server
    | ===== control TCP/21 ========> |
    | <---- commands / replies ----> |
    | ===== separate data channel =>|
    |       file/listing data        |
```

### Active vs passive FTP

**Active mode**
1. Client opens control connection to server TCP 21.
2. Client tells server the client-side data port.
3. Server initiates data connection from traditional TCP port 20 to client.

**Passive mode**
1. Client opens control connection to TCP 21.
2. Client sends PASV/EPSV.
3. Server provides a data endpoint.
4. Client initiates the data connection to server.

Passive mode is generally easier through NAT/firewalls because the client initiates both connections.

### FTP ports

- TCP 21: control connection.
- TCP 20: traditional active-mode data connection.
- Passive mode: server-selected/configured data port range.

### FTP vs SFTP vs FTPS

| Protocol | Description |
|---|---|
| FTP | Traditional file transfer; no encryption by default |
| FTPS | FTP secured using TLS |
| SFTP | SSH File Transfer Protocol, a separate protocol over SSH |

SFTP is not FTP with SSL.

## Email protocols

### SMTP

Simple Mail Transfer Protocol sends and relays outgoing email. Client submission servers accept messages; mail servers relay them toward the recipient domain's mail server. DNS MX records identify mail exchangers.

### POP3

Post Office Protocol version 3 retrieves messages. Its traditional model is download-oriented, though clients can leave server copies.

### IMAP

Internet Message Access Protocol accesses and manages mailboxes stored on the server. It supports folders, flags, and synchronization across devices.

### Email delivery flow

```text
Sender mail client
       | SMTP submission
       v
Sender mail server
       | DNS MX lookup
       v
Recipient mail server
       | stores message
       v
Recipient mailbox
       | IMAP or POP3
       v
Recipient mail client
```

### SMTP vs POP3 vs IMAP

| Protocol | Main role |
|---|---|
| SMTP | Send and relay email |
| POP3 | Retrieve/download messages |
| IMAP | Access and synchronize server mailbox |

### MIME and attachments

MIME extends email formats to support content types, character sets, and attachments. Traditional MIME attachments are commonly Base64 encoded.

```text
Content-Type: multipart/mixed; boundary="b42"

--b42
Content-Type: text/plain; charset=UTF-8

Please find the report attached.

--b42
Content-Type: application/pdf
Content-Transfer-Encoding: base64
Content-Disposition: attachment; filename="report.pdf"

[encoded data]
--b42--
```

### Common email ports

| Service | Port | Use |
|---|---:|---|
| SMTP relay | 25 | Server-to-server |
| SMTP submission | 587 | Client submission, commonly STARTTLS |
| SMTP implicit TLS | 465 | Secure submission |
| POP3 | 110 | Traditional POP3 |
| POP3S | 995 | POP3 over implicit TLS |
| IMAP | 143 | Traditional IMAP |
| IMAPS | 993 | IMAP over implicit TLS |

---

# 2.6 Network Security

## Fundamentals and CIA triad

Network security protects systems, data, and services from unauthorized disclosure, modification, disruption, and misuse.

| CIA principle | Meaning | Example |
|---|---|---|
| Confidentiality | Only authorized parties read data | TLS encryption |
| Integrity | Unauthorized changes are detectable/prevented | Cryptographic authentication |
| Availability | Systems remain accessible | Redundancy and DDoS mitigation |

## Authentication vs authorization

- Authentication: Who are you?
- Authorization: What are you allowed to do?

A user may authenticate successfully but still be forbidden from accessing another user's record.

## Symmetric vs asymmetric encryption

| Symmetric | Asymmetric |
|---|---|
| Shared secret key | Public/private key pair |
| Fast bulk encryption | More computationally expensive |
| Secure key distribution is important | Supports signatures and key establishment |
| AES, ChaCha20 | RSA, ECDSA, Ed25519, ECDH |

Real systems often combine both.

## Hashing

A cryptographic hash maps arbitrary-length input to a fixed-length digest. Desired properties include preimage, second-preimage, and collision resistance. Examples include SHA-256 and SHA-3.

Hashing is not encryption and has no decryption key. For passwords, use a password KDF such as Argon2id, scrypt, bcrypt, or PBKDF2 with appropriate parameters and unique salts. Do not store raw passwords or use plain SHA-256 for password storage.

## Digital signatures

A digital signature lets a verifier check that data was signed by the holder of a private key and was not modified.

```text
Message -> Hash -> Sign with private key -> Signature
Verifier: message + signature + public key -> Verify
```

Signatures provide authenticity and integrity; they do not encrypt the message.

## Firewalls

A firewall enforces traffic policy between hosts or networks.

- **Packet-filtering firewall:** Filters using source/destination IP, protocol, and ports.
- **Stateful inspection firewall:** Tracks flow state and evaluates packets in context.
- **Application-level firewall:** Understands application protocol behavior and content.
- **Proxy firewall:** Intermediary that terminates one connection and creates another for inspection/policy.

Modern products may combine these capabilities.

## IDS vs IPS

| IDS | IPS |
|---|---|
| Detects and alerts | Detects and can block |
| Often out-of-band | Commonly inline |
| False positives create alert noise | False positives can block valid traffic |

## VPN fundamentals

A Virtual Private Network creates a protected logical connection over an untrusted network. Uses include remote access, site-to-site connectivity, and protecting traffic over public Wi-Fi. VPNs use tunneling and cryptographic protection; they do not guarantee anonymity or secure a compromised endpoint.

## Common network attacks

| Attack | Description | Defensive measures |
|---|---|---|
| DoS | Exhausts service/network resources | Filtering, rate limits, capacity |
| DDoS | Distributed sources overwhelm target | DDoS mitigation and resilient architecture |
| MITM | Intercepts or modifies communication | TLS and correct certificate validation |
| IP spoofing | Forges source IP | Ingress/egress filtering and authentication |
| DNS spoofing | Supplies false DNS data | DNSSEC validation and secure resolver |
| Packet sniffing | Captures network traffic | Encryption and segmentation |
| Session hijacking | Takes over authenticated session | TLS, secure cookies, token rotation |
| ARP poisoning | Forges local IP-to-MAC mappings | Dynamic ARP inspection and segmentation |

DoS is denial of service; DDoS uses distributed sources. Packet sniffing can expose plaintext payloads and metadata. ARP poisoning attacks address resolution on a local IPv4 network.

---

# 2.7 Web Services and REST APIs

**Backend engineering priority: Extremely high**

## Web services

A web service exposes functionality or data for network interaction, commonly through web protocols. Examples: payment, user, inventory, and authentication services.

## SOAP vs REST

SOAP is a formal messaging protocol, commonly using XML envelopes and service contracts. REST is an architectural style for distributed systems. REST APIs commonly use HTTP and JSON, but REST is not synonymous with JSON over HTTP.

| SOAP | REST |
|---|---|
| Protocol | Architectural style |
| XML envelope | JSON, XML, text, etc. |
| Formal contracts commonly used | Resource-oriented interface |
| Can use different transports | Commonly HTTP |
| Enterprise integrations | Common web/mobile APIs |

## REST constraints

1. **Client-server:** Separate client UI concerns from server data/service concerns.
2. **Stateless:** Each request contains the context needed to process it.
3. **Cacheable:** Responses specify caching behavior.
4. **Uniform interface:** Consistent resource identification and manipulation.
5. **Layered system:** Client need not know whether an intermediary is present.
6. **Code-on-demand (optional):** Server may transfer executable code.

## Resources, endpoints, URI and URL

A resource is an identifiable concept, such as a user or order. An endpoint is a network-accessible URI used to interact with a service.

```text
GET    /users          List users
GET    /users/42       Retrieve user
POST   /users          Create user
PUT    /users/42       Replace user
PATCH  /users/42       Partial update
DELETE /users/42       Delete user
```

A URI identifies a resource. A URL is a URI that also provides a way to locate it.

```text
https://api.example.com:443/v1/users/42?active=true#profile
  scheme     host       port path          query       fragment
```

The fragment is generally handled by the client and is not sent in the HTTP request target.

## HTTP methods in REST

Use GET to read, POST to create/submit, PUT to replace, PATCH to partially modify, and DELETE to remove. Use appropriate status codes; creation may return `201 Created` and a `Location` header.

## Statelessness

Each request carries the context needed to process it, including authentication credentials and request data. Statelessness helps load balancing, horizontal scaling, and failure recovery. It does not mean the server has no database or persistent data.

## JSON and XML

JSON:

```json
{"id":42,"name":"Ankush","active":true}
```

XML:

```xml
<user><id>42</id><name>Ankush</name><active>true</active></user>
```

JSON is compact and common in web APIs. XML supports namespaces and schema ecosystems and remains common in SOAP/document systems.

## Serialization and deserialization

Serialization converts an in-memory object to transferable bytes/representation. Deserialization parses bytes into an in-memory structure. Validate parsed data after decoding; valid JSON is not necessarily valid business input.

## API versioning

Common approaches:
- URI: `/v1/users`
- Header-based versioning.
- Media-type versioning.

Avoid unnecessary breaking changes, document deprecated behavior, and define migration and retirement policies.

## API authentication and authorization

Approaches include session cookies, API keys, bearer tokens, OAuth 2.0, OpenID Connect, and mutual TLS. Authentication identifies a caller; authorization controls allowed actions and resources.

Best practices:
- Validate token issuer, audience, expiry, and signature as applicable.
- Enforce authorization on every protected operation.
- Do not place secrets in URLs.
- Use TLS and least privilege.
- Rotate/revoke credentials.

## Pagination

**Offset pagination**

```http
GET /users?limit=20&offset=40
```

Simple, but large offsets can be expensive and concurrent writes can cause skipped/duplicated records.

**Cursor pagination**

```http
GET /users?limit=20&after=opaque-cursor
```

Uses a stable ordering and cursor position; often better for large or changing datasets.

Example response:

```json
{
  "data": [{"id":43,"name":"A"}],
  "next_cursor": "opaque-cursor",
  "has_more": true
}
```

## Rate limiting

Rate limiting controls request frequency to protect capacity, reduce abuse, and allocate resources fairly.

Algorithms include fixed window, sliding window, token bucket, and leaky bucket. A common response is `429 Too Many Requests`; the server may include `Retry-After`.

## Idempotency

An operation is idempotent when repeating it has the same intended effect as performing it once.

| Method | Expected semantics |
|---|---|
| GET | Safe and idempotent |
| PUT | Idempotent |
| DELETE | Idempotent |
| POST | Not inherently idempotent |
| PATCH | Depends on patch operation |

For payment/order creation, an idempotency key can prevent duplicate processing after client retries.

```http
POST /payments
Idempotency-Key: unique-request-id
Content-Type: application/json
```

The server stores the key and result under a defined scope and retention policy.

## CORS

Cross-Origin Resource Sharing is a browser-enforced mechanism using HTTP headers to control whether frontend JavaScript from one origin can access a response from another origin. An origin is scheme + host + port.

```text
Frontend: https://app.example.com
API:      https://api.example.com
```

Example response headers:

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PATCH
Access-Control-Allow-Headers: Content-Type, Authorization
```

Some requests trigger an `OPTIONS` preflight. CORS is not authentication or authorization; non-browser clients are not subject to browser CORS enforcement.

## API Gateway

An API Gateway is an entry point that routes requests to backend services. It may handle routing, TLS termination, authentication integration, rate limiting, transformations, logging, and metrics. It must itself be highly available and should not become an unmanaged bottleneck.

## WebSockets vs REST

| REST | WebSocket |
|---|---|
| Request-response | Persistent bidirectional channel |
| Client typically initiates each request | Either side can send after setup |
| Good for CRUD/resource operations | Good for live updates and interactive apps |
| Stateless request semantics common | Connection state maintained |

## gRPC and Protocol Buffers

gRPC is an RPC framework commonly using HTTP/2 and Protocol Buffers. Protobuf defines typed messages and services in `.proto` files and supports code generation.

```protobuf
syntax = "proto3";
service UserService {
  rpc GetUser (GetUserRequest) returns (User);
}
message GetUserRequest { int64 id = 1; }
message User { int64 id = 1; string name = 2; }
```

RPC styles include unary, server streaming, client streaming, and bidirectional streaming. gRPC is useful for typed service-to-service communication; browser clients may need gRPC-Web or a gateway.

## Practical Go REST API

Implement:

```text
GET    /users
GET    /users/{id}
POST   /users
PUT    /users/{id}
PATCH  /users/{id}
DELETE /users/{id}
```

Suggested structure:

```text
users-api/
├── cmd/server/main.go
├── internal/handler/user.go
├── internal/service/user.go
├── internal/repository/user.go
├── internal/model/user.go
├── go.mod
└── README.md
```

Milestones:
1. Define User model (ID, name, email).
2. Implement in-memory repository.
3. Implement GET collection and GET by ID.
4. Implement POST with JSON decoding and validation.
5. Implement PUT and PATCH with explicit semantics.
6. Implement DELETE.
7. Return consistent JSON errors and status codes.
8. Add logging, request ID, and recovery middleware.
9. Add handler/service tests.
10. Add PostgreSQL persistence using `database/sql` or `pgx`.
11. Add pagination, authentication, rate limiting, graceful shutdown.

Checks: validate method and content type; limit body size; handle malformed JSON; validate IDs and business rules; do not expose internal errors; use context cancellation; protect shared maps from concurrent access; test duplicates, missing records, invalid input, and concurrency.

---

# 2.8 Real-Time Communication Protocols for IoT and Embedded Systems

## IoT communication and real-time requirements

IoT systems connect physical devices containing sensors, actuators, processors, and network interfaces. Requirements vary: latency, timing predictability, low power, low bandwidth, reliability, security, scalability, and intermittent connectivity.

Hard real-time systems have deadlines where a miss can constitute failure. Soft real-time systems tolerate occasional misses with degraded quality.

## MQTT

MQTT is a lightweight publish-subscribe messaging protocol for constrained devices and unreliable/limited networks. It commonly runs over TCP; TLS can protect the connection.

```text
Publisher A ----\
Publisher B ----- > [ MQTT Broker ] ----> Subscriber X
Publisher C ----/                      -> Subscriber Y
```

The broker manages connections, authentication/authorization, subscriptions, routing, retained messages, QoS flows, and Last Will messages.

### Topics

Topics are hierarchical strings separated by `/`:

```text
factory/line1/temperature
home/bedroom/humidity
vehicle/42/location
```

`+` matches one level; `#` matches multiple remaining levels and is used as the final level in a subscription filter.

### MQTT QoS

| QoS | Delivery | Trade-off |
|---|---|---|
| 0 | At most once | Lowest overhead; may lose message |
| 1 | At least once | Retries; duplicates possible |
| 2 | Exactly once at MQTT protocol delivery level | More handshakes and overhead |

Protocol-level exactly-once does not automatically guarantee exactly-once business processing in every application.

### Retained messages and Last Will

A retained message stores the latest retained value for a topic so a new subscriber can receive it. It is not a complete event history.

A Last Will and Testament (LWT) is registered at connection time. If the broker detects an unexpected disconnect, it publishes the Will, e.g. marking a device offline.

## CoAP

CoAP is a compact web transfer protocol designed for constrained devices and networks. It commonly runs over UDP and supports REST-like resources, proxies, discovery, observation, and block-wise transfers.

```text
CoAP Client                 CoAP Server
    | ---- GET /temperature ---> |
    | <--- 2.05 Content -------- |
```

### CoAP message types

| Type | Meaning |
|---|---|
| CON | Confirmable; requires acknowledgment |
| NON | Non-confirmable |
| ACK | Acknowledgment |
| RST | Reset; message could not be processed / context absent |

Confirmable messages use acknowledgments and retransmission to support reliability over UDP.

### CoAP vs HTTP

| CoAP | HTTP |
|---|---|
| Designed for constrained devices | General web protocol |
| Compact binary messages | HTTP framing depends on version |
| Commonly UDP | HTTP/1.1 and HTTP/2 use TCP; HTTP/3 uses QUIC/UDP |
| Confirmable messages | Reliability generally provided by transport |
| REST-like resource model | General resource transfer |

## DDS

Data Distribution Service (DDS) is data-centric publish-subscribe middleware for distributed and real-time systems.

Key concepts:
- Domain: logical communication space.
- DomainParticipant: application participant.
- Publisher and DataWriter: publish typed data.
- Subscriber and DataReader: receive typed data.
- Topic: named typed data stream.

```text
Publisher / DataWriter -- Topic: VehicleState --> Subscriber / DataReader
```

DDS implementations commonly use DDSI-RTPS for interoperability.

### Data-centric publish-subscribe and QoS

DDS participants publish and subscribe to typed topics; middleware handles discovery, matching, delivery, and QoS.

Important QoS policies:
- Reliability: best-effort or reliable.
- Durability: availability of previously published data.
- History: retained sample count.
- Deadline: expected maximum update interval.
- Latency budget: desired delivery timing.
- Liveliness: assertion of writer activity.
- Ownership: authority for a data instance.
- Lifespan: validity duration of a sample.

Writer/reader QoS compatibility matters.

## MQTT vs CoAP vs DDS

| Feature | MQTT | CoAP | DDS |
|---|---|---|---|
| Model | Broker pub-sub | REST-like request-response/observe | Data-centric pub-sub |
| Common transport | TCP | UDP | Often UDP-based RTPS; varies |
| Focus | Telemetry/messaging | Constrained web transfer | Real-time distributed data |
| Infrastructure | Broker | Client/server or proxy | Often decentralized discovery |
| QoS | 0, 1, 2 | Confirmable/non-confirmable | Rich configurable policies |
| Use | Smart devices | Constrained sensors | Robotics/industrial systems |

---

# 2.9 Security in VLSI Communication Systems

## Security requirements

VLSI systems may need confidentiality of keys/data, integrity of firmware/configuration, availability, authenticity of chips/devices/updates, and isolation between security domains. Threats can arise during design, fabrication, provisioning, deployment, and operation.

## Hardware security

Hardware security protects chips, buses, memory, firmware, and trusted components. Attackers may have physical access or observe power, timing, and electromagnetic behavior.

## Side-channel attacks

Side-channel attacks infer secrets from unintended physical or implementation behavior rather than directly breaking the cryptographic algorithm. Sources include power consumption, execution time, electromagnetic emissions, cache behavior, and acoustic emissions.

### Power analysis

Power analysis studies device power consumption during operations.
- SPA: identifies visible patterns in traces.
- DPA: uses statistical analysis over multiple traces to infer secret-dependent behavior.

Countermeasures include constant-time/constant-power design, masking, hiding, noise, and physical protections.

### Timing attacks

Timing attacks exploit operation-duration differences to infer secrets. Defenses include constant-time algorithms and avoiding secret-dependent branches or memory access patterns.

### Electromagnetic analysis

EM analysis measures emissions to infer internal device activity. Countermeasures include shielding, layout design, filtering, masking, and reducing data-dependent emissions.

### Fault injection

Fault injection deliberately disrupts operation to induce errors or bypass checks. Techniques include voltage/clock glitching, temperature manipulation, laser, and electromagnetic injection. Defenses include monitors, redundant computation, error detection, tamper response, and control-flow checks.

## Secure boot

Secure boot verifies software authenticity and integrity during boot.

```text
Immutable Root of Trust
          | verifies
          v
Boot ROM / First-stage loader
          | verifies
          v
Next boot stage
          | verifies
          v
OS / Firmware
```

Each stage verifies the next before transferring control. Security depends on protecting the root key and verification logic.

## Hardware Root of Trust and Trusted Computing

A Hardware Root of Trust is a protected hardware foundation for key storage, measurement, verification, and attestation.

Trusted computing uses hardware/software mechanisms to measure and establish platform integrity.

## TPM

A Trusted Platform Module is a dedicated security component or firmware implementation that can provide:
- Protected cryptographic key operations.
- Platform Configuration Registers (PCRs) for measurements.
- Random number generation.
- Sealing/unsealing tied to platform state.
- Attestation support.

A TPM does not automatically make the entire computer secure; provisioning and operational policies matter.

## Hardware-based authentication

Examples include TPM-backed keys, secure elements, HSMs, device certificates, and PUFs. Security depends on enrollment, key lifecycle, revocation, and physical attack resistance.

## Secure chip-to-chip communication

Requirements can include peer authentication, confidentiality, integrity, replay protection, freshness/sequence checks, key establishment/rotation, and isolation between domains.

## Encryption in hardware communication

Cryptography may be implemented in software, dedicated logic, or accelerators. Design trade-offs include throughput, latency, power, area, key storage, side-channel resistance, fault resistance, and verification.

## Hardware Trojans

A Hardware Trojan is a malicious modification/insertion in a hardware design or IC. It may activate on a trigger to leak data, alter behavior, or deny service.

Defenses include trusted design/fabrication, provenance, formal verification, structural analysis, functional and side-channel testing, runtime monitoring, and supply-chain controls.

---

# 2.10 Role of Computer Networks in VLSI CAD and EDA Tools

## CAD and EDA introduction

CAD means Computer-Aided Design. EDA (Electronic Design Automation) tools support design, simulation, verification, and implementation of electronic systems and ICs.

Typical workflow:
- RTL design.
- Simulation.
- Formal verification.
- Logic synthesis.
- Place and route.
- Static timing analysis.
- Physical verification.
- Sign-off and tape-out preparation.

## Networks in VLSI design workflows

Networks connect engineer workstations, compute servers, storage, license servers, version control, and remote visualization.

```text
Engineer Workstations
        |
      Network
   /     |      \\
Compute Storage License
Cluster Systems Server
   |
EDA jobs -> reports/results
```

## Distributed computing

Large jobs can be distributed across compute nodes. Benefits include aggregate capacity, parallel independent jobs, improved utilization, and shorter turnaround for suitable workloads.

Challenges include scheduling, data consistency, bandwidth, storage throughput, failure recovery, license availability, and reproducibility.

## Parallel simulations

Independent test batches, configurations, or design variants can run concurrently. Dependencies and tool support determine the useful parallelism.

## Remote FPGA programming

Typical workflow:
1. Engineer generates a bitstream.
2. Bitstream is transferred to a programming host/service.
3. Device identity and permissions are checked.
4. Programming is performed.
5. Status and test results are returned.

Unauthorized bitstream changes can alter hardware behavior, so authentication and integrity matter.

## Cloud-based VLSI design

Cloud infrastructure provides elastic compute, storage, and collaboration.

Advantages: scalable capacity, reduced hardware ownership, geographic collaboration, managed infrastructure.

Challenges: IP protection, data residency/compliance, transfer cost, license management, reproducibility, secure identity/access.

## Distributed verification

Verification workloads can be split into independent tests and executed across machines. Inputs, design artifacts, logs, coverage, and results move across the network. Consistent RTL, testbench, constraints, and tool versions are essential.

## Remote access and collaboration

Remote access may use SSH, remote desktop/visualization, virtual desktops, secure portals, and job schedulers.

Collaboration uses version control, reviews, issue tracking, shared documentation, artifact storage, CI, and verification status. Large binary artifacts may require specialized artifact management.

## Data transfer and network security

EDA workflows transfer RTL, libraries, constraints, netlists, layout databases, waveforms, reports, and FPGA bitstreams. Bandwidth, latency, storage throughput, and integrity matter.

Controls include strong identity/access management, MFA, segmentation, encryption in transit/at rest, secure remote access, logging, endpoint hardening, backup/recovery, and supply-chain/license-server protection.

---

# 2.11 IoT Applications and Network Communication for Embedded VLSI Devices

## Embedded VLSI devices and IoT architecture

An embedded system is designed for a specific function inside a larger product. It may include microcontrollers/processors, memory, sensors, actuators, and communication interfaces. VLSI enables complex systems to be integrated into compact chips.

```text
Application / user layer: dashboard, alerts, APIs
Cloud / platform: storage, analytics, rules
Gateway / edge: protocol conversion and local processing
Device / perception: sensors, actuators, MCU
```

This is a conceptual model; real deployments may combine layers.

## Sensors and actuators

A sensor measures a physical property and converts it to a signal/data value. An actuator converts a control signal into physical action.

| Sensor | Measures |
|---|---|
| Temperature sensor | Temperature |
| Accelerometer | Acceleration |
| Pressure sensor | Pressure |
| Light sensor | Illumination |
| Humidity sensor | Relative humidity |

Actuators include motors, relays, valves, LEDs, and speakers.

## Embedded communication interfaces

### UART

Universal Asynchronous Receiver/Transmitter is an asynchronous serial interface. It uses a configured baud rate and commonly TX, RX, optional flow control, start/stop bits. Often point-to-point.

```text
A TX ----------------> B RX
A RX <---------------- B TX
A GND ---------------- B GND
```

UART is a hardware interface, not an Internet application protocol.

### SPI

Serial Peripheral Interface is a synchronous serial bus commonly used between a controller and peripherals.

- SCLK: clock.
- MOSI: controller-to-peripheral data.
- MISO: peripheral-to-controller data.
- CS/SS: chip select.

It can provide high-speed full-duplex transfer, but often needs more wires and chip-select signals.

### I2C

Inter-Integrated Circuit is a synchronous two-wire bus:
- SDA: data.
- SCL: clock.

Devices share the bus using addresses. Open-drain/open-collector signaling uses pull-up resistors. It is common for sensors and lower-speed peripherals.

### CAN bus

Controller Area Network is a robust serial bus common in automotive and industrial systems. It is message-oriented, uses identifier-based arbitration, supports multiple nodes, and provides error detection/fault confinement. CAN FD extends payload and data-phase capabilities.

### Ethernet in embedded systems

Ethernet provides wired LAN connectivity for high-throughput transfer, industrial networking, device management, IP communication, and gateways. Industrial Ethernet variants/extensions may be used for timing requirements.

## Wireless communication

### Wi-Fi
Wireless LAN connectivity with relatively high throughput and existing infrastructure. Trade-offs include power, coverage, interference, and configuration.

### Bluetooth Low Energy (BLE)
Low-power short-range wireless communication for wearables, beacons, sensors, and phone-to-device links. Advertising, connections, and GATT services/characteristics are common.

### Zigbee
Low-power mesh networking often used in home automation and sensor networks, built on IEEE 802.15.4 PHY/MAC technology. Interoperability depends on profiles/ecosystem.

### LoRaWAN
Low-power wide-area networking for long-range, low-data-rate IoT applications such as agriculture, metering, and remote monitoring. Not intended for high throughput or tight deterministic control loops.

## Wireless technology comparison

| Technology | Strength | Trade-off / use |
|---|---|---|
| Wi-Fi | Higher throughput and IP connectivity | Higher power; LAN coverage |
| BLE | Low power and phone ecosystem | Short range / limited throughput |
| Zigbee | Low-power mesh | Ecosystem compatibility |
| LoRaWAN | Long range and low power | Very low data rate and duty-cycle constraints |

Actual range and data rate depend on hardware, environment, configuration, spectrum, and regulations.

## Edge computing

Edge computing processes data near the device rather than sending everything to a distant cloud. Benefits include lower latency, reduced backhaul bandwidth, local operation during cloud outages, and potential privacy improvements. Examples: local anomaly detection, machine control, video filtering, and protocol translation.

## Cloud communication

Devices/gateways may send data using MQTT, HTTPS, AMQP, or vendor-specific protocols. Cloud services provide device management, storage, analytics, alerts, fleet monitoring, and remote configuration. Secure identity, credential rotation, authorization, and signed update workflows are essential.

## Device-to-device communication

Examples:
- BLE sensor to phone.
- Zigbee sensor to hub.
- CAN controller to automotive ECU.
- Ethernet device to industrial controller.

Direct communication can reduce latency but requires discovery, identity, access control, and compatibility management.

## IoT security challenges

Challenges include default credentials, insecure updates, exposed management interfaces, poor device identity, unencrypted communication, physical tampering, long lifetimes, delayed patching, insecure APIs, botnets, and privacy leakage.

Best practices:
1. Unique device identity and credentials.
2. Secure boot and signed firmware updates.
3. TLS/DTLS or suitable link-layer security.
4. Least-privilege authorization.
5. Disable unused services/debug interfaces.
6. Secure key storage.
7. Network segmentation.
8. Logging, monitoring, and vulnerability response.
9. Defined patching and end-of-life policy.

---

# Practical Labs

## DNS
- [ ] Query A, AAAA, MX, NS, TXT, and PTR using `nslookup`.
- [ ] Repeat queries with `Resolve-DnsName`.
- [ ] Compare answers from two recursive resolvers.
- [ ] Capture DNS packets in Wireshark using filter `dns`.
- [ ] Identify transaction ID, query type, answer, and TTL.
- [ ] Flush local cache and observe a fresh lookup.

## HTTP / HTTPS
- [ ] Inspect request and response headers in browser developer tools.
- [ ] Run `curl -v https://example.com`.
- [ ] Observe redirects and status codes.
- [ ] Test ETag and `If-None-Match`.
- [ ] Inspect TLS handshake packets in Wireshark.
- [ ] Compare HTTP and HTTPS on a controlled test service.

## Go REST API
- [ ] Implement all six user endpoints.
- [ ] Test success and failure cases.
- [ ] Validate JSON and body size.
- [ ] Implement pagination.
- [ ] Add logging, request ID, and recovery middleware.
- [ ] Test methods, validation, and missing records.
- [ ] Add PostgreSQL persistence.
- [ ] Add authentication, authorization, rate limiting, and graceful shutdown.

## Email / FTP
- [ ] Identify a domain's MX records.
- [ ] Explain SMTP delivery flow.
- [ ] Compare active and passive FTP in a controlled lab.
- [ ] Explain why SFTP and FTPS are different protocols.

## IoT / Embedded
- [ ] Publish/subscribe MQTT messages with a local broker.
- [ ] Test QoS 0, 1, and 2.
- [ ] Test retained messages and LWT.
- [ ] Inspect CoAP request/response with a suitable client.
- [ ] Compare UART, SPI, and I2C using a board or simulator.
- [ ] Document security controls for a sample IoT device.

---

# Interview Questions

## Application layer
1. What is the application layer and what services does it provide?
2. Application layer vs transport layer?
3. Client-server vs P2P?
4. Protocol vs API?
5. Stateful vs stateless communication?
6. Is HTTP stateless when cookies are used?

## DNS
7. Why is DNS needed?
8. Explain DNS hierarchy.
9. Root vs TLD vs authoritative vs recursive server?
10. Walk through DNS resolution.
11. Recursive vs iterative query?
12. What is TTL and how does caching work?
13. Explain A, AAAA, CNAME, MX, NS, TXT, PTR, SOA.
14. Does DNS use UDP or TCP?
15. DoH vs DoT?
16. DNS cache poisoning?
17. Reverse DNS?

## HTTP
18. Explain HTTP request/response structure.
19. GET vs POST?
20. PUT vs PATCH?
21. Safe vs idempotent?
22. Explain status code classes.
23. 401 vs 403?
24. 502 vs 503 vs 504?
25. Content-Type vs Accept?
26. Cookies and sessions?
27. Persistent connection?
28. ETag caching?
29. HTTP/1.1 vs HTTP/2 vs HTTP/3?
30. Head-of-line blocking?
31. HTTP/2 multiplexing?
32. Why does HTTP/3 use QUIC?

## HTTPS / TLS
33. What is HTTPS?
34. SSL vs TLS?
35. Symmetric vs asymmetric encryption?
36. What is a digital certificate?
37. What is a CA?
38. Explain certificate chain of trust.
39. Walk through TLS 1.3 handshake.
40. Why use symmetric encryption for application data?
41. What is PFS?
42. How does TLS help prevent MITM?
43. What does a browser validate in a certificate?

## FTP / Email
44. FTP control vs data connection?
45. Active vs passive FTP?
46. FTP vs SFTP vs FTPS?
47. SMTP's role?
48. SMTP vs POP3 vs IMAP?
49. Explain email delivery.
50. What is MIME?
51. Common email ports?

## Network security
52. Explain CIA triad.
53. Authentication vs authorization?
54. Hashing vs encryption?
55. What is a digital signature?
56. Packet filtering vs stateful firewall?
57. IDS vs IPS?
58. What is a VPN?
59. DoS vs DDoS?
60. Explain MITM, IP spoofing, DNS spoofing, ARP poisoning.
61. How does packet sniffing work?

## REST / Backend
62. What is a web service?
63. SOAP vs REST?
64. REST constraints?
65. Resource vs endpoint?
66. URI vs URL?
67. Why REST statelessness?
68. JSON vs XML?
69. Serialization vs deserialization?
70. API versioning strategies?
71. Authentication vs authorization in APIs?
72. Offset vs cursor pagination?
73. Rate limiting and token bucket?
74. Idempotency and payment retries?
75. What is CORS? Does it replace authentication?
76. What is an API Gateway?
77. REST vs WebSocket?
78. What is gRPC and why Protobuf?

## IoT / VLSI
79. Explain MQTT pub-sub architecture.
80. What is a broker?
81. MQTT QoS 0/1/2?
82. Retained messages and LWT?
83. What is CoAP?
84. CoAP message types?
85. What is DDS and its QoS?
86. MQTT vs CoAP vs DDS?
87. What are side-channel attacks?
88. Power analysis vs timing attacks?
89. What is secure boot?
90. Hardware Root of Trust?
91. What is TPM?
92. Hardware Trojan?
93. How do networks support distributed EDA?
94. Cloud VLSI security risks?
95. UART vs SPI vs I2C vs CAN?
96. Wi-Fi vs BLE vs Zigbee vs LoRaWAN?
97. What is edge computing?
98. IoT security challenges?

---

# Quick Revision

## Protocol summary

| Protocol | Core idea |
|---|---|
| DNS | Resolves names to records |
| HTTP | Transfers web representations |
| HTTPS | HTTP protected by TLS |
| FTP | Traditional file transfer |
| SMTP | Sends/relays email |
| POP3 | Retrieves/downloads email |
| IMAP | Accesses/synchronizes mailbox |
| REST | Resource-oriented architectural style |
| WebSocket | Persistent bidirectional communication |
| gRPC | RPC framework, commonly HTTP/2 + Protobuf |
| MQTT | Broker-based lightweight pub-sub |
| CoAP | Compact REST-like constrained-device protocol |
| DDS | Data-centric real-time pub-sub |

## Security mechanism summary

| Mechanism | Purpose |
|---|---|
| Encryption | Confidentiality |
| Hash | Fixed-length digest / integrity building block |
| MAC | Integrity and shared-key authentication |
| Digital signature | Public-key authenticity and integrity |
| Certificate | Binds identity to public key |
| TLS | Secure communication channel |
| Firewall | Enforces traffic policy |
| IDS | Detects and alerts |
| IPS | Detects and can block |
| VPN | Protected tunnel |
| Secure boot | Verifies software during boot |
| TPM | Hardware-backed security operations |

## Commonly confused concepts

| Concepts | Distinction |
|---|---|
| DNS TTL vs IP TTL | Cache lifetime vs packet hop limit |
| Recursive vs iterative DNS | Resolver obtains answer vs requester follows referrals |
| HTTP vs HTTPS | HTTP semantics vs HTTP protected by TLS |
| 401 vs 403 | Authentication issue vs authorization refusal |
| 502 vs 504 | Invalid upstream response vs upstream timeout |
| PUT vs PATCH | Replace vs partial modification |
| Safe vs idempotent | Read-only intent vs repeated effect equivalent |
| HTTP/2 vs HTTP/3 | TCP vs QUIC transport |
| FTP vs SFTP | Different protocols; SFTP over SSH |
| SMTP vs IMAP | Send/relay vs mailbox access |
| Hashing vs encryption | One-way digest vs reversible keyed operation |
| IDS vs IPS | Detect/alert vs detect/prevent |
| MQTT vs CoAP | Broker pub-sub vs constrained REST-like protocol |
| UART vs SPI vs I2C | Asynchronous serial vs synchronous peripheral buses |

# Important Ports

| Protocol | Port | Transport |
|---|---:|---|
| FTP control | 21 | TCP |
| FTP active data (traditional) | 20 | TCP |
| SSH / SFTP | 22 | TCP |
| SMTP relay | 25 | TCP |
| DNS | 53 | UDP and TCP |
| DHCP server | 67 | UDP |
| DHCP client | 68 | UDP |
| HTTP | 80 | TCP for HTTP/1.1 and HTTP/2 |
| POP3 | 110 | TCP |
| NTP | 123 | UDP |
| IMAP | 143 | TCP |
| SNMP | 161 | UDP |
| HTTPS | 443 | TCP for HTTP/1.1 and HTTP/2; QUIC/UDP for HTTP/3 |
| SMTP submission | 587 | TCP |
| DNS over TLS | 853 | TCP |
| IMAPS | 993 | TCP |
| POP3S | 995 | TCP |
| MQTT | 1883 | TCP by common default |
| MQTT over TLS | 8883 | TCP by common default |
| CoAP | 5683 | UDP by common default |
| CoAP over DTLS | 5684 | UDP by common default |

Ports are defaults, not guarantees; services can be configured to use other ports.

# References

1. RFC 1034 — Domain Names: Concepts and Facilities.
2. RFC 1035 — Domain Names: Implementation and Specification.
3. RFC 8484 — DNS Queries over HTTPS.
4. RFC 7858 — DNS over TLS.
5. RFC 9110 — HTTP Semantics.
6. RFC 9111 — HTTP Caching.
7. RFC 9112 — HTTP/1.1.
8. RFC 9113 — HTTP/2.
9. RFC 9114 — HTTP/3.
10. RFC 8446 — TLS 1.3.
11. RFC 959 — FTP.
12. RFC 5321 — SMTP.
13. RFC 9051 — IMAP4rev2.
14. RFC 1939 — POP3.
15. RFC 2045 — MIME.
16. RFC 7252 — CoAP.
17. OASIS MQTT Version 5.0 Specification.
18. OMG Data Distribution Service Specification.
19. NIST SP 800-193 — Platform Firmware Resiliency Guidelines.
20. NIST SP 800-57 — Recommendation for Key Management.
21. Go `net/http`: https://pkg.go.dev/net/http
22. Go `encoding/json`: https://pkg.go.dev/encoding/json
23. Wireshark User's Guide: https://www.wireshark.org/docs/

---

## Study Strategy

1. **Master first:** DNS, HTTP, HTTPS/TLS, and REST APIs.
2. **Then cover:** FTP, SMTP, POP3, IMAP, and network security.
3. **Then learn:** MQTT, CoAP, DDS, and IoT communication.
4. **Finally revise:** VLSI hardware security, EDA networking, and embedded interfaces.

For every protocol, be able to explain the problem it solves, architecture, participants, message flow, transport, important ports/fields, security considerations, use cases, and one practical experiment.

**Completion rule:** Mark a topic complete only when you can explain it without reading and answer at least one scenario-based question.
