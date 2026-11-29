# 1. What is REST?
REST stands for **Representational State Transfer**.

It is an architectural style for designing networked applications, introduced by Roy Fielding in his doctoral dissertation.

REST is not:

- A programming language.
- A framework.
- A protocol.
- A library.
- A replacement for HTTP.

REST is a set of architectural constraints that guide how distributed systems should communicate.

HTTP is commonly used to implement REST APIs.

### Understanding the central idea
In REST, everything is organized around **resources**.

A resource is any identifiable entity that your application manages.

Examples:

| Resource | Example URI     |
| -------- | --------------- |
| User     | `/users/101`    |
| Product  | `/products/501` |
| Order    | `/orders/9001`  |
| URL      | `/urls/a8Xk29`  |
| Job      | `/jobs/2001`    |

A client interacts with resources through representations.

For example, consider a user resource:

```
/users/101
```

The server may represent it as JSON:

```
{
    "id": 101,
    "name": "Ankush",
    "email": "ankush@example.com"
}
```

The resource is the conceptual entity. JSON is one representation of that resource.

This distinction matters: a resource is not the same thing as the JSON document returned for it.

### Resource vs representation
**Resource: User 101**

Conceptual application entity

Server creates a representation

**JSON**

application/json

**XML**

application/xml

The same resource could have different representations depending on the client's request and the server's capabilities.

# 2. REST Architectural Constraints
A system is considered RESTful when it follows the REST architectural constraints.

There are six primary constraints.

## 2.1 Client-Server Architecture
The client and server have separate responsibilities.

**Client responsibilities:**

- User interface.
- User interaction.
- Sending requests.
- Displaying responses.

**Server responsibilities:**

- Business logic.
- Authentication and authorization.
- Data persistence.
- Resource management.
- Processing requests.

Example:

**Frontend — React**

UI, forms, user interactions

HTTP / JSON API

**Backend — Go**

Business logic, authentication, APIs

**Database — PostgreSQL**

Persistent application data

### Why is this useful?
You can replace the frontend without rewriting the backend.

For example:

- React frontend.
- Android application.
- iOS application.
- Third-party client.

All can communicate with the same backend API.

This separation improves maintainability and allows independent evolution of the client and server.

## 2.2 Statelessness
This is one of the most important REST constraints.

Every request must contain the information necessary for the server to understand and process it.

The server must not depend on client-specific session state retained from previous requests to interpret the current request.

Consider:

```
Request 1:
GET /profile
Authorization: Bearer token123
```

```
Request 2:
GET /orders
Authorization: Bearer token123
```

The server independently authenticates and processes each request.

It doesn't need to remember that request 1 happened before request 2.

### What does statelessness actually mean?
It does NOT mean:

- The server cannot use a database.
- The application cannot have user accounts.
- The server cannot maintain persistent data.
- Every request must use a new TCP connection.
- The server cannot use caches.
- Cookies are forbidden.

It means the server should not depend on retained conversational/session context between requests to understand the current request.

A user may have persistent data in the database:

```
User ID: 101
Name: Ankush
Subscription: Premium
```

This is resource state, not REST client-session state.

### Stateful vs stateless authentication
**Stateful session authentication**

Client sends session ID

Server looks up session in shared session store

Server retrieves session data and identifies user

**Stateless token authentication**

Client sends access token

Server verifies token and extracts claims

Server identifies user without looking up a session

There is a subtle but important point here:

A REST API can use cookies and still be stateless, provided the cookie carries the information required to process each request and the server does not rely on a retained client session.

A cookie containing an opaque session ID usually involves server-side session state.

## 2.3 Cacheability
REST responses should indicate whether they can be cached.

Caching improves:

- Performance.
- Latency.
- Server scalability.
- Network efficiency.

Example:

```
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: public, max-age=300

{
    "id": 101,
    "name": "Ankush"
}
```

This indicates that the response can be cached by shared caches for up to 300 seconds, subject to HTTP caching rules.

### Important caching headers
| Header              | Purpose                                     |
| ------------------- | ------------------------------------------- |
| `Cache-Control`     | Defines caching policy                      |
| `ETag`              | Identifies a representation version         |
| `Last-Modified`     | Indicates modification time                 |
| `If-None-Match`     | Conditional request using an ETag           |
| `If-Modified-Since` | Conditional request using modification time |
| `Expires`           | Gives an expiration date                    |

### How ETag works
Suppose the server returns:

```
HTTP/1.1 200 OK
ETag: "version-123"
Content-Type: application/json
```

The client stores the representation.

Later, the client sends:

```
GET /users/101 HTTP/1.1
If-None-Match: "version-123"
```

If the representation has not changed, the server can return:

```
HTTP/1.1 304 Not Modified
```

No response representation body is needed.

The client can reuse its cached copy.

This is called conditional request validation.

## 2.4 Uniform Interface
A uniform interface means clients interact with resources through a consistent set of conventions.

This constraint has four important parts.

**A. Resource identification**

Resources are identified using URIs.

```
/users/101
/orders/9001
/urls/a8Xk29
```

**B. Resource manipulation through representations**

The client sends a representation describing the desired operation or state.

```
PATCH /users/101
Content-Type: application/json

{
    "name": "Ankush Kumar"
}
```

**C. Self-descriptive messages**

Requests and responses contain enough information to understand their intended processing.

For example:

```
Content-Type: application/json
Accept: application/json
```

**D. Hypermedia as the Engine of Application State (HATEOAS)**

This is a frequently overlooked REST constraint.

A response can contain links that tell the client which related actions or resources are available.

Example:

```
{
    "id": 101,
    "name": "Ankush",
    "_links": {
        "self": "/users/101",
        "orders": "/users/101/orders",
        "update": "/users/101"
    }
}
```

The client can discover related resources through the links provided by the server.

Many APIs are called REST APIs even though they do not fully implement HATEOAS. Strictly speaking, HATEOAS is part of the original REST architectural constraints.

## 2.5 Layered System
A REST architecture can contain multiple intermediary layers.

For example:

Client

CDN / Reverse Proxy

Load Balancer

Go API Server

Database / Cache

The client does not necessarily know whether it is communicating directly with the origin server or through intermediary infrastructure.

Benefits:

- Security boundaries.
- Load distribution.
- Caching.
- Scalability.
- Separation of infrastructure responsibilities.

## 2.6 Code on Demand (Optional)
This constraint allows the server to send executable code to the client.

For example:

- JavaScript delivered to a browser.
- Downloadable executable scripts in appropriate environments.

It is optional in REST.

Most JSON-based backend APIs do not need to use this constraint.

### Summary of REST constraints
| Constraint        | Core idea                                                 |
| ----------------- | --------------------------------------------------------- |
| Client-Server     | Separate user interface and server responsibilities       |
| Stateless         | Each request carries the information needed to process it |
| Cacheable         | Responses specify whether they can be cached              |
| Uniform Interface | Consistent resource-oriented interaction                  |
| Layered System    | Intermediary layers are allowed                           |
| Code on Demand    | Server can optionally deliver executable code             |

# 3. Resource-Oriented API Design
REST APIs should be designed around resources rather than arbitrary actions.

Consider a URL shortener.

A less resource-oriented design:

```
POST /createShortURL
POST /deleteShortURL
POST /updateShortURL
GET  /getShortURL
```

A resource-oriented design:

```
POST   /api/v1/urls
GET    /api/v1/urls/{code}
PATCH  /api/v1/urls/{code}
DELETE /api/v1/urls/{code}
GET    /api/v1/urls
```

The HTTP method communicates the intended operation, while the URI identifies the resource.

### Use nouns rather than verbs
Prefer:

```
GET /users/101
```

Instead of:

```
GET /getUserByID/101
```

Prefer:

```
POST /orders
```

Instead of:

```
POST /createOrder
```

### Nested resources
You can represent relationships through nested routes:

```
GET /users/101/orders
GET /users/101/orders/5001
```

Use nesting when it meaningfully expresses the resource relationship. Avoid deeply nested routes that make APIs difficult to understand.

### Collection vs individual resource
| Endpoint                 | Meaning                              |
| ------------------------ | ------------------------------------ |
| `/users`                 | User collection                      |
| `/users/101`             | Specific user                        |
| `/users/101/orders`      | Orders belonging to user 101         |
| `/users/101/orders/5001` | Specific order belonging to user 101 |

### API versioning
A common approach is URI versioning:

```
/api/v1/users
/api/v2/users
```

This lets you introduce breaking changes while supporting existing clients.

Versioning should be deliberate. Not every minor implementation change needs a new API version.

# 4. Idempotency
Important for distributed systems

Idempotency is one of the most important concepts in backend engineering.

It is especially important when dealing with:

- Payment systems.
- Job queues.
- Order creation.
- Retry mechanisms.
- Distributed services.
- Network failures.

## 4.1 What is idempotency?
An operation is idempotent if performing it multiple times has the same intended effect on system state as performing it once.

Mathematically:

\\[ f(f(x)) = f(x) \\]

Suppose a user deletes a URL.

First request:

```
DELETE /api/v1/urls/a8Xk29
```

The resource is deleted.

Second request:

```
DELETE /api/v1/urls/a8Xk29
```

The resource is already deleted.

The final resource state is unchanged.

Therefore, DELETE is idempotent according to HTTP semantics.

### Important distinction
Idempotency does not mean:

- The response must always be identical.
- The request is executed only once.
- No database query happens on retries.
- No logs or metrics are generated on retries.

It means the intended effect on server state remains the same.

For example:

```
First DELETE  → 204 No Content
Second DELETE → 404 Not Found
```

These responses differ, but the operation can still be idempotent.

## 4.2 HTTP methods and idempotency
| Method  | Idempotent?    | Safe? |
| ------- | -------------- | ----- |
| GET     | Yes            | Yes   |
| HEAD    | Yes            | Yes   |
| OPTIONS | Yes            | Yes   |
| PUT     | Yes            | No    |
| DELETE  | Yes            | No    |
| POST    | Not guaranteed | No    |
| PATCH   | Not guaranteed | No    |

The method's semantics determine these properties, not merely the implementation.

For example, a badly implemented GET endpoint that deletes records violates the expected safety semantics.

## 4.3 Why is idempotency important?
Imagine a payment request.

A client sends:

```
POST /api/v1/payments
Content-Type: application/json

{
    "amount": 5000,
    "currency": "INR"
}
```

The server processes the payment.

But something goes wrong:

- The server successfully charges the customer.
- The response gets lost due to a network failure.
- The client doesn't know whether the payment succeeded.
- The client retries the request.

Without protection, the customer could be charged twice.

This is the classic problem of **ambiguous request outcome**.

The client cannot always distinguish between:

1. The server never received the request.
2. The server received but did not process it.
3. The server processed it but the response was lost.

Idempotency keys help solve this problem.

## 4.4 Idempotency Keys
An idempotency key is a unique identifier generated by the client for a logical operation.

Example:

```
POST /api/v1/payments HTTP/1.1
Idempotency-Key: 7d3e9c8a-1234-4567-8910-abcdef123456
Content-Type: application/json

{
    "amount": 5000,
    "currency": "INR"
}
```

If the client retries the same logical operation, it must reuse the same key.

The server checks whether the key has already been processed.

### Internal working
**Client sends request + idempotency key**

**Server looks up key in idempotency store**

**Key exists**

Return stored result or current operation status

**New key**

Validate and execute operation

**Persist operation result atomically**

### What should be stored?
A typical idempotency record might contain:

| Field           | Purpose                                   |
| --------------- | ----------------------------------------- |
| Key             | Unique idempotency key                    |
| User ID         | Owner of the operation                    |
| Request hash    | Detects reuse with different request data |
| Status          | In progress / completed / failed          |
| Response status | Original HTTP status                      |
| Response body   | Original response or reference to it      |
| Created at      | Creation timestamp                        |
| Expires at      | Retention deadline                        |

### Why use a request hash?
Suppose a client sends:

```
{
    "amount": 5000
}
```

With key:

```
abc123
```

Then it sends:

```
{
    "amount": 9000
}
```

Using the same key.

The server should not silently treat these as the same logical operation.

It should detect that the request differs and reject the reuse according to its API contract.

## 4.5 Implementing idempotency in Go
Let's build a simplified example using an in-memory store.

This demonstrates the basic concept, but it is not production-safe across multiple server instances or restarts.

```
package main

import (
    "encoding/json"
    "net/http"
    "sync"
)

type PaymentRequest struct {
    Amount int64 `json:"amount"`
}

type PaymentResponse struct {
    PaymentID string `json:"payment_id"`
    Amount    int64  `json:"amount"`
}

type IdempotencyRecord struct {
    RequestHash string
    Response    PaymentResponse
}

type PaymentHandler struct {
    mu      sync.Mutex
    records map[string]IdempotencyRecord
}

func NewPaymentHandler() *PaymentHandler {
    return &PaymentHandler{
        records: make(map[string]IdempotencyRecord),
    }
}

func (h *PaymentHandler) ServeHTTP(
    w http.ResponseWriter,
    r *http.Request,
) {
    key := r.Header.Get("Idempotency-Key")

    if key == "" {
        http.Error(w, "Idempotency-Key required", http.StatusBadRequest)
        return
    }

    var req PaymentRequest

    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        http.Error(w, "Invalid JSON", http.StatusBadRequest)
        return
    }

    // A production implementation should hash a canonical,
    // validated representation of the request.
    requestHash := fmt.Sprintf("%d", req.Amount)

    h.mu.Lock()
    defer h.mu.Unlock()

    if existing, ok := h.records[key]; ok {
        if existing.RequestHash != requestHash {
            http.Error(
                w,
                "Idempotency key reused with different request",
                http.StatusConflict,
            )
            return
        }

        w.Header().Set("Content-Type", "application/json")
        json.NewEncoder(w).Encode(existing.Response)
        return
    }

    // Simulated payment processing.
    response := PaymentResponse{
        PaymentID: "payment-101",
        Amount:    req.Amount,
    }

    h.records[key] = IdempotencyRecord{
        RequestHash: requestHash,
        Response:    response,
    }

    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusCreated)
    json.NewEncoder(w).Encode(response)
}
```

Add the `fmt` import to this example.

### What are the limitations?
This implementation has important limitations:

1. The map is lost when the process restarts.
2. Another server instance does not share this map.
3. The mutex is held while the operation is processed.
4. There is no operation expiration.
5. It does not model concurrent `in_progress` requests separately.
6. It doesn't provide a transaction around a real payment and the idempotency record.

For a production system, use persistent storage and appropriate transaction/locking mechanisms.

### Database-level design
A simplified SQL table:

```
CREATE TABLE idempotency_keys (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    idempotency_key VARCHAR(255) NOT NULL,
    request_hash VARCHAR(64) NOT NULL,
    status VARCHAR(20) NOT NULL,
    response_body JSONB,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP,
    UNIQUE (user_id, idempotency_key)
);
```

The unique constraint is critical.

Without it, two concurrent requests could both check for a missing key and both begin processing.

The database must enforce uniqueness atomically.

### Critical concurrency scenario
Imagine two identical requests arrive simultaneously:

```
Request A                  Request B
    |                          |
    v                          v
Check key                  Check key
    |                          |
Key absent                 Key absent
    |                          |
Process payment            Process payment
    |                          |
    v                          v
Duplicate charge possible
```

A simple check-then-insert sequence is unsafe.

You need an atomic claim of the idempotency key, usually through a unique constraint and a transaction or equivalent concurrency-control mechanism.

For an external payment provider, database transactions alone cannot atomically commit the external charge and your database record. This requires a more careful workflow, often involving the provider's own idempotency mechanism, durable operation state and reconciliation.

Key takeaway

 Idempotency is not merely checking whether a key exists. It is guaranteeing that concurrent retries cannot produce duplicate logical side effects.

# 5. Statelessness in Distributed Systems
Let's go deeper into statelessness because it has important architectural consequences.

Imagine you have one Go server:

```
Client → Server A
```

Initially, everything works.

Now your application grows and you deploy three server instances behind a load balancer.

```
                Load Balancer
                /     |     \
               /      |      \
          Server A  Server B  Server C
```

The next request may reach a different server.

If the application depends on local in-memory session state:

```
var sessions = map[string]User{}
```

A session created on Server A may not exist on Server B.

This creates a distributed-state problem.

### How stateless request handling helps
Every request contains the authentication information required to identify the caller.

The servers can independently validate the request.

This reduces the need for session affinity, also called sticky sessions.

However, stateless authentication does not eliminate all shared state.

Your application still needs shared storage for:

- Users.
- Orders.
- Payments.
- Permissions.
- Token revocation lists, if implemented.
- Business data.

### Statelessness and scalability
| Stateful local sessions                                   | Stateless token verification                             |
| --------------------------------------------------------- | -------------------------------------------------------- |
| Server may need session lookup                            | Token can be verified locally                            |
| Session sharing may be needed                             | Easier horizontal scaling                                |
| Central session store may be needed                       | No central session store required for basic verification |
| Immediate revocation is straightforward with shared store | Revocation needs additional design                       |
| Server stores session state                               | Client carries signed identity claims                    |

### Important trade-off
Statelessness is not automatically better in every situation.

A signed access token can avoid session lookups, but:

- Revocation is harder.
- Token claims can become stale.
- Large tokens increase request overhead.
- Key rotation must be managed.
- Authorization changes may not take effect until token expiration unless additional checks exist.

Choose based on security and operational requirements, not merely scalability.

# 6. Cookies
Cookies are small pieces of data that a server asks a browser to store and send back on subsequent matching requests.

They are commonly used for:

- Session management.
- Authentication.
- User preferences.
- Shopping cart identifiers.
- Tracking and analytics.

Cookies are defined by HTTP-related specifications, primarily the RFC 6265 family and its successor work.

## 6.1 Why do cookies exist?
Remember that HTTP is stateless.

Suppose a user logs in:

```
POST /login HTTP/1.1
Content-Type: application/json

{
    "username": "ankush",
    "password": "secret"
}
```

The server validates the credentials.

But how does the browser identify itself on the next request?

Cookies provide one mechanism.

The server responds:

```
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; Path=/; HttpOnly; Secure; SameSite=Lax
Content-Type: application/json

{
    "message": "Login successful"
}
```

The browser stores the cookie according to its attributes and cookie policies.

For subsequent matching requests, it sends:

```
GET /profile HTTP/1.1
Cookie: session_id=abc123
```

The server uses that identifier to retrieve the corresponding session.

## 6.2 Cookie lifecycle
**1. User logs in**

**2. Server validates credentials**

**3. Server sends Set-Cookie**

**4. Browser stores cookie**

**5. Browser sends Cookie on matching requests**

**6. Server validates cookie and identifies user**

The important distinction:

- `Set-Cookie` is sent by the server to instruct the browser to store/update a cookie.
- `Cookie` is sent by the browser to provide stored cookie values.

# 7. Cookie Structure and Attributes
A cookie is not simply a key-value pair. It has attributes that control how the browser stores and sends it.

Example:

```
Set-Cookie: session_id=abc123; Path=/; Max-Age=3600; HttpOnly; Secure; SameSite=Lax
```

Let's understand each attribute.

| Attribute    | Purpose                                                        |
| ------------ | -------------------------------------------------------------- |
| `Name=Value` | Cookie name and value                                          |
| `Expires`    | Absolute expiration time                                       |
| `Max-Age`    | Relative lifetime in seconds                                   |
| `Domain`     | Controls which hosts can receive the cookie                    |
| `Path`       | Restricts matching request paths                               |
| `Secure`     | Send only over secure connections, subject to browser behavior |
| `HttpOnly`   | Prevent JavaScript access through `document.cookie`            |
| `SameSite`   | Controls cross-site sending behavior                           |

## A. Expires
Example:

```
Set-Cookie: session_id=abc123; Expires=Sat, 28 Nov 2026 23:59:59 GMT
```

The browser stores the cookie until the specified expiration time, subject to other browser policies.

## B. Max-Age
```
Set-Cookie: session_id=abc123; Max-Age=3600
```

The cookie has a lifetime of approximately one hour.

When both `Max-Age` and `Expires` are present, `Max-Age` takes precedence in cookie processing.

## C. Session cookie
If neither `Expires` nor `Max-Age` is specified, the cookie is generally treated as a session cookie.

It is typically removed when the browser's relevant session ends, although browser session restoration behavior can affect the practical lifetime.

## D. Domain
```
Set-Cookie: session_id=abc123; Domain=example.com
```

The cookie can be sent to matching hosts under the specified domain, subject to browser rules.

Without a `Domain` attribute, a cookie is host-only. This is generally a safer default.

## E. Path
```
Set-Cookie: session_id=abc123; Path=/api
```

The cookie is sent for matching paths under `/api`.

Path is a routing/sending scope, not a robust security boundary.

## F. Secure
```
Set-Cookie: session_id=abc123; Secure
```

The browser sends the cookie only over secure connections, normally HTTPS.

This is important for authentication cookies.

## G. HttpOnly
```
Set-Cookie: session_id=abc123; HttpOnly
```

JavaScript cannot access the cookie through normal `document.cookie` APIs.

This reduces the risk of an XSS attack stealing the cookie through JavaScript.

However, HttpOnly does not prevent an XSS attack from making authenticated requests through the victim's browser.

## H. SameSite
This is particularly important for preventing CSRF attacks.

Three commonly used values:

| Value    | Behaviour                                                                          |
| -------- | ---------------------------------------------------------------------------------- |
| `Strict` | Cookie is generally withheld on cross-site requests                                |
| `Lax`    | Allows cookies in certain cross-site top-level navigations, typically safe methods |
| `None`   | Allows cross-site sending; requires `Secure` in modern browsers                    |

For many browser-based applications, `SameSite=Lax` is a reasonable starting point. The correct value depends on your frontend/backend origin arrangement and authentication flow.

# 8. Cookies vs Sessions vs JWT
These three concepts are often confused.

They are not alternatives at the same conceptual level.

- Cookie: Browser storage and transport mechanism.
- Session: Server-side or application-side representation of client session state.
- JWT: A token format containing claims, often cryptographically signed.

A cookie can contain a session identifier or a JWT.

## A. Cookie-based session authentication
The server generates a random session ID:

```
session_id = random_cryptographically_secure_value
```

The server stores:

```
Session Store

abc123 → {
    user_id: 101,
    expires_at: ...
}
```

The browser receives:

```
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Lax
```

Subsequent requests send:

```
Cookie: session_id=abc123
```

The server looks up the session and identifies the user.

**Session authentication**

Browser stores session ID

Sends cookie with request

Server looks up session in Redis/database

User identity and session state retrieved

Advantages:

- Easy session invalidation.
- Centralized logout.
- Server controls session lifetime.
- Session data is not exposed to the browser.

Disadvantages:

- Requires session storage.
- Session lookup adds a dependency.
- Distributed servers need shared session storage or another coordination strategy.

## B. JWT authentication
JWT stands for JSON Web Token.

A JWT commonly consists of three Base64URL-encoded sections:

```
HEADER.PAYLOAD.SIGNATURE
```

Example structure:

```
eyJhbGciOiJIUzI1NiJ9.
eyJzdWIiOiIxMDEiLCJleHAiOjE3...
signature
```

Conceptually:

**Header**

```
{
    "alg": "HS256",
    "typ": "JWT"
}
```

**Payload**

```
{
    "sub": "101",
    "role": "user",
    "exp": 1795900000
}
```

**Signature**

A cryptographic signature computed over the encoded header and payload.

The server verifies the signature before trusting the claims.

**JWT authentication**

Client sends JWT

Server verifies signature and claims

Identity and authorized claims extracted

The JWT payload is generally readable by anyone who possesses the token. Signing provides integrity and authenticity, not confidentiality.

Do not put passwords, secrets or sensitive personal data in a normal signed JWT payload.

### Session vs JWT
| Feature              | Session                            | JWT                               |
| -------------------- | ---------------------------------- | --------------------------------- |
| Main state location  | Server-side                        | Claims carried in token           |
| Verification         | Session lookup                     | Cryptographic validation          |
| Immediate revocation | Relatively straightforward         | Requires additional mechanism     |
| Server storage       | Usually required                   | Not required for basic validation |
| Horizontal scaling   | Shared session store needed        | Easier local verification         |
| Token size           | Usually small session ID           | Often larger                      |
| Expiration           | Controlled by session store/cookie | Embedded claims such as `exp`     |

Neither approach is universally better.

For a browser-based application, a secure session cookie is often simpler to revoke and manage.

For distributed service-to-service authentication, signed tokens can be useful.

# 9. Cookie Security: CSRF, XSS and Session Fixation
Cookies are automatically attached by browsers to matching requests.

This creates security considerations.

## A. CSRF — Cross-Site Request Forgery
Suppose you are logged into:

```
bank.example.com
```

Your browser stores an authentication cookie.

Now imagine you visit a malicious website.

That website tries to send a request to:

```
POST https://bank.example.com/transfer
```

If the browser attaches your authentication cookie and the bank does not protect the operation, the request might be accepted.

The attacker may cause an authenticated action without knowing the user's cookie value.

This is CSRF.

### Protection mechanisms
1. `SameSite` cookie policy.
2. CSRF tokens.
3. Origin/Referer validation where appropriate.
4. Requiring appropriate content types and request patterns.
5. Avoiding state-changing GET requests.

A CSRF token is usually an unpredictable value that the legitimate application requires in a request header or form field.

The attacker should not be able to obtain this token from another origin.

**Important:** `HttpOnly` does not prevent CSRF. It protects cookie confidentiality from JavaScript, not automatic browser attachment.

## B. XSS — Cross-Site Scripting
XSS happens when an attacker manages to execute malicious JavaScript in your application's origin.

For example, if user-provided HTML is rendered unsafely:

```
<script>
    // Malicious JavaScript
</script>
```

The script could attempt to read cookies accessible to JavaScript.

Protection:

- HttpOnly authentication cookies.
- Output encoding.
- Safe DOM APIs.
- Content Security Policy.
- Input validation and sanitization where appropriate.

Remember: HttpOnly reduces cookie theft but does not eliminate the consequences of XSS.

## C. Session fixation
Session fixation occurs when an attacker causes a victim to use a session identifier known to the attacker.

After successful login, the application should regenerate the session ID.

This ensures that a pre-authentication session identifier cannot simply be reused as the authenticated session identifier.

# 10. Cookies in Go
Go's `net/http` provides built-in cookie support.

## A. Setting a cookie
```
func loginHandler(w http.ResponseWriter, r *http.Request) {
    cookie := &http.Cookie{
        Name:     "session_id",
        Value:    "random-session-token",
        Path:     "/",
        HttpOnly: true,
        Secure:   true,
        SameSite: http.SameSiteLaxMode,
        MaxAge:   3600,
    }

    http.SetCookie(w, cookie)

    w.Write([]byte("Login successful"))
}
```

`http.SetCookie()` writes the appropriate `Set-Cookie` response header.

The browser decides whether and how to store it according to cookie policies.

For local development over plain HTTP, `Secure: true` can prevent the browser from sending the cookie. Use HTTPS in production and configure local development deliberately.

## B. Reading a cookie
```
func profileHandler(w http.ResponseWriter, r *http.Request) {
    cookie, err := r.Cookie("session_id")

    if err != nil {
        http.Error(w, "Unauthorized", http.StatusUnauthorized)
        return
    }

    fmt.Println("Session:", cookie.Value)

    w.Write([]byte("Profile"))
}
```

`r.Cookie()` retrieves a named cookie from the incoming request.

## C. Deleting a cookie
To instruct the browser to remove a cookie, send an expired cookie with matching scope attributes.

```
func logoutHandler(w http.ResponseWriter, r *http.Request) {
    http.SetCookie(w, &http.Cookie{
        Name:     "session_id",
        Value:    "",
        Path:     "/",
        HttpOnly: true,
        Secure:   true,
        SameSite: http.SameSiteLaxMode,
        MaxAge:   -1,
    })

    w.Write([]byte("Logged out"))
}
```

The `Path` and `Domain` scope should match the cookie you originally set.

**Important:** Deleting the browser cookie does not invalidate the corresponding server-side session. A secure logout should also revoke or delete the server-side session.

# 11. Complete Session Authentication Flow in Go
Let's connect these concepts into a practical example.

We'll demonstrate a simplified session store.

```
package main

import (
    "crypto/rand"
    "encoding/hex"
    "net/http"
    "sync"
    "time"
)

type Session struct {
    UserID    int
    ExpiresAt time.Time
}

type SessionStore struct {
    mu       sync.RWMutex
    sessions map[string]Session
}

func NewSessionStore() *SessionStore {
    return &SessionStore{
        sessions: make(map[string]Session),
    }
}

func generateSessionID() (string, error) {
    bytes := make([]byte, 32)

    if _, err := rand.Read(bytes); err != nil {
        return "", err
    }

    return hex.EncodeToString(bytes), nil
}

func (s *SessionStore) Create(userID int) (string, error) {
    id, err := generateSessionID()
    if err != nil {
        return "", err
    }

    s.mu.Lock()
    defer s.mu.Unlock()

    s.sessions[id] = Session{
        UserID:    userID,
        ExpiresAt: time.Now().Add(time.Hour),
    }

    return id, nil
}

func (s *SessionStore) Get(id string) (Session, bool) {
    s.mu.RLock()
    defer s.mu.RUnlock()

    session, ok := s.sessions[id]

    if !ok || time.Now().After(session.ExpiresAt) {
        return Session{}, false
    }

    return session, true
}

func (s *SessionStore) Delete(id string) {
    s.mu.Lock()
    defer s.mu.Unlock()

    delete(s.sessions, id)
}
```

### Login handler
```
func loginHandler(store *SessionStore) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        // In a real application, authenticate credentials here.

        sessionID, err := store.Create(101)
        if err != nil {
            http.Error(w, "Internal server error", 500)
            return
        }

        http.SetCookie(w, &http.Cookie{
            Name:     "session_id",
            Value:    sessionID,
            Path:     "/",
            HttpOnly: true,
            Secure:   true,
            SameSite: http.SameSiteLaxMode,
            MaxAge:   3600,
        })

        w.Write([]byte("Login successful"))
    }
}
```

### Authentication middleware
```
func authMiddleware(
    store *SessionStore,
    next http.Handler,
) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        cookie, err := r.Cookie("session_id")

        if err != nil {
            http.Error(w, "Unauthorized", http.StatusUnauthorized)
            return
        }

        session, ok := store.Get(cookie.Value)

        if !ok {
            http.Error(w, "Invalid session", http.StatusUnauthorized)
            return
        }

        ctx := context.WithValue(
            r.Context(),
            userIDKey{},
            session.UserID,
        )

        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

type userIDKey struct{}
```

Add the `context` import.

### Protected handler
```
func profileHandler(w http.ResponseWriter, r *http.Request) {
    userID, ok := r.Context().Value(userIDKey{}).(int)

    if !ok {
        http.Error(w, "Unauthorized", http.StatusUnauthorized)
        return
    }

    fmt.Fprintf(w, "Profile for user %d", userID)
}
```

### What does this implementation demonstrate?
1. The server creates a cryptographically random session ID.
2. It stores session data in the session store.
3. It sends the session ID using `Set-Cookie`.
4. The browser sends it back using `Cookie`.
5. Middleware retrieves the session.
6. The middleware places the authenticated user ID in the request context.
7. The protected handler accesses the user ID.

### Production limitations
This example is educational, not a complete production authentication system.

A production implementation also needs:

- Password hashing and credential verification.
- Persistent/shared session storage, such as Redis or a database.
- Session expiration cleanup.
- Session ID rotation after authentication and privilege changes.
- Session revocation.
- CSRF protection where applicable.
- HTTPS.
- Login rate limiting.
- Appropriate cookie scope and lifetime.
- Secure logout and session invalidation.

Also, `context.WithValue()` should be used only for request-scoped values, such as authenticated identity—not as a general-purpose application data store.

# 12. Important Interview-Level Questions
These are the questions you should be able to answer without looking at notes.

**Q1. Is REST the same as HTTP?**

No. REST is an architectural style. HTTP is a protocol commonly used to implement REST APIs.

**Q2. Can a REST API use cookies?**

Yes. Cookies are an HTTP mechanism. A REST API can use cookies, including stateless cookies or opaque session identifiers.

**Q3. Does statelessness mean the server cannot store user data?**

No. It means the server does not depend on retained client-session context to understand a request. Persistent business data is perfectly compatible with REST.

**Q4. Is POST idempotent?**

Not by default. However, an API can implement idempotency using idempotency keys and durable operation records.

**Q5. Is DELETE idempotent if the second request returns 404?**

Yes. The response can differ while the intended final server state remains the same.

**Q6. Is JWT always stateless?**

No. Basic JWT verification can be stateless, but applications may still maintain revocation lists, token records or other server-side state.

**Q7. Does HttpOnly prevent CSRF?**

No. HttpOnly prevents JavaScript from reading the cookie through normal browser APIs. CSRF requires separate protection.

**Q8. What happens if an idempotency key is reused with a different request body?**

The server should detect the mismatch and reject it according to the API's contract.

**Q9. Why are idempotency keys important in payment systems?**

They prevent retries of the same logical operation from creating duplicate side effects, provided the implementation handles concurrency and persistence correctly.

**Q10. What is HATEOAS?**

Hypermedia as the Engine of Application State. The server provides links in responses that help clients discover available related resources and actions.

# 13. Practice Tasks
Implement these to convert the theory into working backend knowledge.

**REST and authentication mastery**

0/20

**REST API design**

Design REST endpoints for a URL shortener.

Explain all six REST architectural constraints.

Design collection and individual resource routes.

Implement resource-oriented GET, POST, PUT, PATCH and DELETE handlers.

Add pagination and filtering through query parameters.

**Idempotency**

Explain safe and idempotent methods with examples.

Build an idempotency-key middleware or handler.

Store idempotency records in PostgreSQL.

Prevent concurrent duplicate operations using a unique constraint.

Detect reuse of the same key with a different request payload.

**Statelessness**

Explain the difference between resource state and client-session state.

Run multiple API instances behind a load balancer.

Understand why in-memory sessions create scaling problems.

Implement authentication using a signed access token.

Compare session authentication with token authentication.

**Cookies and security**

Set and read an HTTP cookie in Go.

Implement logout and session invalidation.

Configure HttpOnly, Secure, SameSite and Max-Age.

Understand CSRF and implement a CSRF protection mechanism.

Explain XSS, session fixation and cookie theft.

## 14. Official documentation
- [Roy Fielding's REST dissertation](https://ics.uci.edu/~fielding/pubs/dissertation/top.htm?utm_source=chatgpt.com)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110?utm_source=chatgpt.com)
- [RFC 6265 — HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265?utm_source=chatgpt.com)
- [RFC 9700 — OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700?utm_source=chatgpt.com)
- [Go net/http](https://pkg.go.dev/net/http?utm_source=chatgpt.com)
- [Go crypto/rand](https://pkg.go.dev/crypto/rand?utm_source=chatgpt.com)

## Final revision sheet
| Concept           | Remember                                                            |
| ----------------- | ------------------------------------------------------------------- |
| REST              | Architectural style for distributed systems                         |
| Resource          | Conceptual entity identified by URI                                 |
| Representation    | Format in which a resource is exchanged                             |
| Client-Server     | Separation of client and server responsibilities                    |
| Statelessness     | Each request carries the necessary processing context               |
| Cacheability      | Responses define caching behavior                                   |
| Uniform Interface | Consistent resource-oriented interaction                            |
| Layered System    | Intermediary infrastructure is allowed                              |
| HATEOAS           | Hypermedia links guide client navigation                            |
| Idempotency       | Repeated operations have the same intended state effect             |
| Idempotency Key   | Identifies a logical operation across retries                       |
| Cookie            | Browser-managed HTTP state mechanism                                |
| Session           | Server-side representation of session state                         |
| JWT               | Token format carrying claims                                        |
| CSRF              | Attacker causes a browser to send an unwanted authenticated request |
| HttpOnly          | Prevents ordinary JavaScript access to a cookie                     |
| SameSite          | Controls cross-site cookie sending behavior                         |
