# HTTP Fundamentals for Go Backend Development — Deep Dive

# 1. Understanding HTTP

HTTP stands for **Hypertext Transfer Protocol**.

It is an application-layer protocol used for communication between clients and servers.

A client could be:

- A browser.
- A mobile application.
- Postman.
- A frontend application.
- Another backend service.
- A command-line program using `curl`.

A server could be a Go backend, Java backend, Node.js application, or any other HTTP server.

### Basic architecture

**HTTP Client**

Browser / Postman / Frontend

HTTP Request / HTTP Response

TCP + TLS (for HTTPS)

**Go HTTP Server**

net/http

**Application Layers**

Handler → Service → Repository

**Database / Cache / Other Services**

HTTP follows a request-response model:

1. The client creates an HTTP request.
2. The request is transmitted to the server.
3. The server parses the request.
4. The server processes the requested operation.
5. The server constructs an HTTP response.
6. The response is transmitted back to the client.
7. The client interprets the response.

HTTP itself does not define how your business logic works. It defines how messages are exchanged.

## HTTP is stateless

HTTP is fundamentally a stateless protocol.

This means the protocol does not automatically remember previous requests.

Consider:

```
Request 1:
GET /users/10

Request 2:
GET /users/10/orders
```

The server does not automatically know that request 2 belongs to the same user session as request 1.

If you need to maintain identity or session state, you use mechanisms such as:

- Cookies.
- Session identifiers.
- Authentication tokens.
- JWTs.
- Server-side session storage.

A persistent HTTP connection does not make HTTP stateful. Connection reuse and application session state are different concepts.

# 2. HTTP Request-Response Lifecycle

Let's understand the lifecycle from the moment a user clicks a button until the response reaches the frontend.

Suppose the frontend wants to create a shortened URL.

It sends:

```
POST /api/v1/urls HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Accept: application/json

{
    "original_url": "https://example.com/very/long/path"
}
```

The server responds:

```
HTTP/1.1 201 Created
Content-Type: application/json

{
    "id": 101,
    "short_code": "a8Xk29",
    "short_url": "http://localhost:8080/a8Xk29"
}
```

Let's break down what happens internally.

## Stage 1: DNS resolution

The client needs to identify the server's IP address.

For example:

```
api.example.com
       |
       v
DNS resolution
       |
       v
203.0.113.10
```

DNS translates a domain name into an IP address.

If the client already has a valid cached DNS result, it may not need a new DNS lookup.

For `localhost`, the name normally resolves to a loopback address.

## Stage 2: Establishing a connection

For HTTP/1.1 or HTTP/2 over TCP, the client establishes a TCP connection.

TCP uses a three-way handshake:

**TCP three-way handshake**

**Client**

**Server**

`SYN` — Client requests a connection

`SYN-ACK` — Server acknowledges and responds

`ACK` — Client acknowledges

TCP connection established

For HTTPS, a TLS handshake then establishes encryption and authenticates the server using its certificate.

For HTTP/3, the transport is QUIC over UDP rather than TCP, and TLS 1.3 is integrated into the QUIC handshake.

## Stage 3: Client constructs the HTTP request

The client prepares several components:

- HTTP method.
- Request target.
- HTTP version.
- Headers.
- Optional request body.

For our example:

```
POST /api/v1/urls HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Accept: application/json
```

The body contains JSON.

## Stage 4: Request transmission

The client sends the request over the established connection.

The transport layer delivers bytes to the server.

Important distinction:

HTTP messages are protocol messages. TCP transmits a stream of bytes, not separate application-level HTTP messages.

With TCP, the server may receive the bytes in multiple reads. It cannot assume one `Read()` call corresponds to one complete HTTP request.

HTTP/2 and HTTP/3 use their own framing mechanisms to represent individual streams and messages.

## Stage 5: Go HTTP server receives the request

The Go server is listening on a network address.

```
http.ListenAndServe(":8080", handler)
```

At a simplified level:

1. The operating system accepts an incoming connection.
2. Go's HTTP server reads incoming bytes.
3. The HTTP protocol implementation parses the request.
4. Go constructs an `http.Request`.
5. The server finds the appropriate handler.
6. The handler receives the request and response writer.

The request is represented by:

```
func handler(w http.ResponseWriter, r *http.Request) {
    // Process request
}
```

Here:

- `w` is the response writer.
- `r` is the incoming request.

We'll inspect these objects internally later.

## Stage 6: Routing

Suppose the client requests:

```
POST /api/v1/urls
```

The server's router identifies which handler should process this request.

For example:

```
mux := http.NewServeMux()

mux.HandleFunc("POST /api/v1/urls", createURLHandler)
```

The matching handler is invoked.

## Stage 7: Request processing

The handler typically:

1. Checks the HTTP method and route.
2. Reads headers.
3. Parses query/path parameters if required.
4. Decodes the request body.
5. Validates the input.
6. Calls the service layer.
7. Calls the repository/database layer through the service.

Example:

```
HTTP Handler
     |
     v
Decode JSON
     |
     v
Validate URL
     |
     v
URL Service
     |
     v
URL Repository
     |
     v
Database
```

## Stage 8: Response construction

The server prepares:

- Status code.
- Response headers.
- Response body.

For example:

```
w.Header().Set("Content-Type", "application/json")
w.WriteHeader(http.StatusCreated)

json.NewEncoder(w).Encode(response)
```

## Stage 9: Response transmission

The HTTP server sends the response bytes through the connection.

The client receives and interprets the response.

The connection may then remain open for subsequent requests or be closed, depending on the HTTP version and connection behavior.

Important: This is a conceptual lifecycle. DNS caching, connection pooling, TLS session resumption, proxies, load balancers, HTTP/2 multiplexing and HTTP/3 can change the exact sequence.

# 3. HTTP Message Structure

Every HTTP request and response has a defined structure.

## A. HTTP Request

General HTTP/1.1 message structure:

```
METHOD /path?query=value HTTP/1.1
Host: example.com
Header-Name: Header-Value

Request Body
```

There are four main components:

| Component    | Meaning                                 |
| ------------ | --------------------------------------- |
| Request line | Method, request target and HTTP version |
| Headers      | Metadata about the request              |
| Empty line   | Separates headers from body             |
| Body         | Optional data sent to the server        |

Example:

```
POST /users?role=admin HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer token123
Accept: application/json

{
    "name": "Ankush",
    "email": "ankush@example.com"
}
```

The request line contains:

```
POST /users?role=admin HTTP/1.1
```

- `POST`: method.
- `/users?role=admin`: request target.
- `HTTP/1.1`: protocol version.

The empty line after the headers is important. It marks the end of the header section.

## B. HTTP Response

General structure:

```
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 25

{"message":"Success"}
```

Components:

| Component   | Meaning                                     |
| ----------- | ------------------------------------------- |
| Status line | HTTP version, status code and reason phrase |
| Headers     | Response metadata                           |
| Empty line  | Header/body separator                       |
| Body        | Optional response data                      |

For HTTP/2 and HTTP/3, the wire format is binary and does not use this textual request/status-line format. The same HTTP semantics still apply.

# 4. HTTP Methods

An HTTP method describes the **intended action** the client wants the server to perform on a resource.

For example, suppose your URL shortener manages this resource:

```
/api/v1/urls
```

Different methods express different operations on that resource.

| Method    | Purpose                                   | Example                   |
| --------- | ----------------------------------------- | ------------------------- |
| `GET`     | Retrieve a resource                       | Get a shortened URL       |
| `POST`    | Submit data or create a resource          | Create a shortened URL    |
| `PUT`     | Replace a resource                        | Replace URL configuration |
| `PATCH`   | Partially modify a resource               | Update URL expiration     |
| `DELETE`  | Delete a resource                         | Delete a shortened URL    |
| `HEAD`    | Retrieve headers without response content | Check resource metadata   |
| `OPTIONS` | Discover communication options            | Check supported methods   |

Let's understand the important methods beyond their basic definitions.

## A. GET

Used to retrieve a representation of a resource.

```
GET /api/v1/urls/a8Xk29 HTTP/1.1
Host: localhost:8080
Accept: application/json
```

Response:

```
HTTP/1.1 200 OK
Content-Type: application/json

{
    "short_code": "a8Xk29",
    "original_url": "https://example.com"
}
```

Go implementation:

```
func getURLHandler(w http.ResponseWriter, r *http.Request) {
    shortCode := r.PathValue("code")

    fmt.Println("Requested code:", shortCode)

    w.Write([]byte("URL details"))
}
```

Important properties:

- GET is **safe**: it is not intended to change server state.
- GET is **idempotent**: repeating the same request has the same intended effect on server state as performing it once.
- GET responses are potentially cacheable.
- GET request bodies have no generally defined semantics. Avoid using them.

Safe does not mean that absolutely nothing can change. Access logs, metrics and analytics may still be updated.

## B. POST

Used to submit data for processing or create a subordinate resource.

```
POST /api/v1/urls HTTP/1.1
Content-Type: application/json

{
    "original_url": "https://example.com"
}
```

A successful resource creation commonly returns:

```
HTTP/1.1 201 Created
Location: /api/v1/urls/a8Xk29
Content-Type: application/json
```

POST is generally not idempotent.

For example, sending the same request twice may create two different URL records.

This is why payment APIs and other operations with financial or irreversible effects often use idempotency keys.

## C. PUT

PUT is used to create or replace the state of a resource at a known target URI.

```
PUT /api/v1/urls/a8Xk29 HTTP/1.1
Content-Type: application/json

{
    "original_url": "https://new-example.com",
    "active": true
}
```

PUT is idempotent by definition of its intended effect.

Sending the same PUT request repeatedly should leave the resource in the same intended state.

## D. PATCH

PATCH is used for partial modifications.

```
PATCH /api/v1/urls/a8Xk29 HTTP/1.1
Content-Type: application/json

{
    "active": false
}
```

Unlike PUT, PATCH does not inherently mean replacing the entire resource.

PATCH is not automatically idempotent. Its behavior depends on the patch document and how the server applies it.

## E. DELETE

Used to delete a resource.

```
DELETE /api/v1/urls/a8Xk29 HTTP/1.1
```

Possible response:

```
HTTP/1.1 204 No Content
```

DELETE is idempotent in HTTP semantics: repeating the request should have the same intended effect on the resource state.

The response may differ between calls, such as the first returning `204` and a subsequent call returning `404`.

## F. HEAD

HEAD is similar to GET, except the server does not send response content.

```
HEAD /api/v1/urls/a8Xk29 HTTP/1.1
```

Useful for checking metadata without downloading the full representation.

For example, a client might check whether a file exists or inspect its content length.

## G. OPTIONS

Used to discover communication options supported by a server or resource.

```
OPTIONS /api/v1/urls HTTP/1.1
```

A response may contain:

```
HTTP/1.1 204 No Content
Allow: GET, POST, OPTIONS
```

OPTIONS is also important in browser CORS preflight requests.

### Important HTTP method properties

Two terms are especially important in backend engineering.

**Safe methods:** Methods intended not to modify server state.

- GET
- HEAD
- OPTIONS
- TRACE

**Idempotent methods:** Repeating a request has the same intended effect on server state as performing it once.

- GET
- HEAD
- PUT
- DELETE
- OPTIONS
- TRACE

POST and PATCH are not guaranteed to be idempotent.

**Safe vs idempotent**

A GET request is both safe and idempotent.

A DELETE request is not safe, but it is idempotent.

A POST request is generally neither safe nor idempotent.

These are protocol semantics, not guarantees that every server implementation behaves correctly.

### Go method registration

With modern Go `net/http`, you can register method-specific patterns:

```
mux := http.NewServeMux()

mux.HandleFunc("GET /api/v1/urls/{code}", getURLHandler)
mux.HandleFunc("POST /api/v1/urls", createURLHandler)
mux.HandleFunc("DELETE /api/v1/urls/{code}", deleteURLHandler)
```

This method-aware routing syntax was introduced in Go 1.22.

# 5. HTTP Status Codes

A status code tells the client the outcome of its request.

HTTP status codes are three-digit numbers divided into five categories.

| Category | Range   | Meaning       |
| -------- | ------- | ------------- |
| 1xx      | 100–199 | Informational |
| 2xx      | 200–299 | Success       |
| 3xx      | 300–399 | Redirection   |
| 4xx      | 400–499 | Client error  |
| 5xx      | 500–599 | Server error  |

## A. 1xx — Informational

These indicate that the request has been received and the process is continuing.

Examples:

- `100 Continue`: Client may proceed with sending the request body.
- `101 Switching Protocols`: Server agrees to switch protocols.

These are less common in ordinary application handler code.

## B. 2xx — Success

| Code | Name            | Typical use                                  |
| ---- | --------------- | -------------------------------------------- |
| 200  | OK              | Successful retrieval or operation            |
| 201  | Created         | Resource created                             |
| 202  | Accepted        | Request accepted for asynchronous processing |
| 204  | No Content      | Successful operation with no response body   |
| 206  | Partial Content | Partial representation returned              |

Important distinction:

**200 vs 201 vs 202**

Suppose a user submits a job to your job queue.

- `200 OK`: Operation succeeded and a normal response is returned.
- `201 Created`: A job resource was created.
- `202 Accepted`: Request was accepted for processing, but processing is not necessarily complete.

For a job queue, `202 Accepted` is often appropriate when the job is queued for background execution.

## C. 3xx — Redirection

| Code | Meaning            |
| ---- | ------------------ |
| 301  | Moved Permanently  |
| 302  | Found              |
| 303  | See Other          |
| 304  | Not Modified       |
| 307  | Temporary Redirect |
| 308  | Permanent Redirect |

These codes are particularly relevant to your URL shortener.

Imagine:

```
http://localhost:8080/a8Xk29
```

The server finds the original URL and responds:

```
HTTP/1.1 302 Found
Location: https://example.com
```

The browser follows the redirect.

**301 vs 302 vs 307 vs 308**

- `301`: Permanent redirect; clients and caches may remember it.
- `302`: Temporary redirect; historical user-agent behavior can change POST to GET.
- `307`: Temporary redirect; preserves the request method.
- `308`: Permanent redirect; preserves the request method.

For a URL shortener, choosing 301 or 302 depends on whether the redirect is intended to be permanent or temporary and whether you need to retain flexibility for future destination changes.

## D. 4xx — Client Errors

| Code | Meaning                | Example                                            |
| ---- | ---------------------- | -------------------------------------------------- |
| 400  | Bad Request            | Malformed JSON                                     |
| 401  | Unauthorized           | Missing or invalid authentication                  |
| 403  | Forbidden              | Authenticated user lacks permission                |
| 404  | Not Found              | URL does not exist                                 |
| 405  | Method Not Allowed     | POST sent to a GET-only route                      |
| 408  | Request Timeout        | Request was not received in time                   |
| 409  | Conflict               | Duplicate resource or state conflict               |
| 413  | Content Too Large      | Request body exceeds limit                         |
| 415  | Unsupported Media Type | Unsupported request content type                   |
| 422  | Unprocessable Content  | Syntactically valid content with invalid semantics |
| 429  | Too Many Requests      | Rate limit exceeded                                |

### 401 vs 403

This distinction matters in authentication systems.

- `401 Unauthorized`: The request lacks valid authentication credentials.
- `403 Forbidden`: The server understood the request, but refuses to authorize it.

Example:

```
No valid access token → 401

Valid user, but insufficient permissions → 403
```

## E. 5xx — Server Errors

| Code | Meaning               | Example                               |
| ---- | --------------------- | ------------------------------------- |
| 500  | Internal Server Error | Unexpected application failure        |
| 501  | Not Implemented       | Server does not support functionality |
| 502  | Bad Gateway           | Invalid upstream response             |
| 503  | Service Unavailable   | Server temporarily unavailable        |
| 504  | Gateway Timeout       | Upstream server timed out             |

### Go status constants

Use the standard library instead of hardcoding numbers:

```
w.WriteHeader(http.StatusOK)
w.WriteHeader(http.StatusCreated)
w.WriteHeader(http.StatusBadRequest)
w.WriteHeader(http.StatusNotFound)
w.WriteHeader(http.StatusInternalServerError)
```

These constants are defined in `net/http`.

### Important: Status codes do not automatically handle errors

This code:

```
if err != nil {
    w.WriteHeader(http.StatusInternalServerError)
    return
}
```

sets the status code, but it does not automatically generate a meaningful error response.

You need to construct the body yourself if you want the client to receive structured error information.

# 6. HTTP Headers

HTTP headers carry metadata about a request or response.

They are key-value fields transmitted as part of an HTTP message.

Example:

```
POST /api/v1/urls HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Accept: application/json
Authorization: Bearer abc123
User-Agent: PostmanRuntime/7.40

{"original_url":"https://example.com"}
```

Here:

- `Content-Type`: Describes the request body's media type.
- `Accept`: Describes acceptable response media types.
- `Authorization`: Carries authentication credentials.
- `User-Agent`: Identifies the client software.
- `Host`: Identifies the target host in HTTP/1.1.

## A. Request headers

Common request headers:

| Header            | Purpose                                 |
| ----------------- | --------------------------------------- |
| `Host`            | Target host in HTTP/1.1                 |
| `Authorization`   | Authentication credentials              |
| `Content-Type`    | Request body media type                 |
| `Accept`          | Acceptable response media types         |
| `Accept-Encoding` | Supported content encodings             |
| `User-Agent`      | Client identification                   |
| `Cookie`          | Sends cookies                           |
| `Origin`          | Origin of a browser request             |
| `If-None-Match`   | Conditional request using an entity tag |
| `Cache-Control`   | Request cache directives                |

## B. Response headers

Common response headers:

| Header                        | Purpose                                                |
| ----------------------------- | ------------------------------------------------------ |
| `Content-Type`                | Response body media type                               |
| `Content-Length`              | Representation/message content length where applicable |
| `Location`                    | Redirect target or newly created resource URI          |
| `Cache-Control`               | Caching policy                                         |
| `ETag`                        | Resource representation validator                      |
| `Set-Cookie`                  | Sets cookies                                           |
| `Access-Control-Allow-Origin` | CORS response policy                                   |
| `Retry-After`                 | Indicates when a retry may be appropriate              |

## C. Working with headers in Go

Read a header:

```
contentType := r.Header.Get("Content-Type")
authorization := r.Header.Get("Authorization")
```

Set a response header:

```
w.Header().Set("Content-Type", "application/json")
```

Add another value:

```
w.Header().Add("X-Debug", "enabled")
```

Remove a header:

```
w.Header().Del("X-Debug")
```

### `Set()`** vs **`Add()`

```
w.Header().Set("X-Tag", "one")
w.Header().Set("X-Tag", "two")
```

The resulting value is replaced by `two`.

But:

```
w.Header().Add("X-Tag", "one")
w.Header().Add("X-Tag", "two")
```

Adds another value.

Go represents headers using:

```
type Header map[string][]string
```

So a header name can have multiple values.

Header field names are case-insensitive under HTTP semantics. Go's standard header methods canonicalize names for normal access.

### Internal working: when are response headers sent?

This is extremely important.

Consider:

```
func handler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")

    w.WriteHeader(http.StatusCreated)

    w.Write([]byte(`{"message":"created"}`))
}
```

The sequence is:

1. Set response headers.
2. Commit the status code.
3. Write the body.

`WriteHeader()` commits the response status and headers.

If you call `Write()` before `WriteHeader()`, Go implicitly commits the response with status `200 OK`.

Example:

```
func handler(w http.ResponseWriter, r *http.Request) {
    w.Write([]byte("Hello"))

    w.WriteHeader(http.StatusCreated)
}
```

This does not produce the intended `201` response. The response has already been committed as `200`.

**Rule:** Set headers first, write the status, then write the body.

Also, after a response has been committed, changing the header map generally does not change the headers already sent to the client.

# 7. Request Body

The request body contains the actual data sent by the client.

For example:

```
POST /api/v1/users HTTP/1.1
Content-Type: application/json

{
    "name": "Ankush",
    "age": 21
}
```

The JSON document is the request body.

Other possible body formats include:

- JSON.
- XML.
- Form URL encoded.
- Multipart form data.
- Plain text.
- Binary files.

## A. How does Go represent a request body?

In Go:

```
r.Body
```

has type:

```
io.ReadCloser
```

Conceptually:

```
type ReadCloser interface {
    Reader
    Closer
}
```

This means the body can be read as a stream of bytes and closed.

Example:

```
body, err := io.ReadAll(r.Body)

if err != nil {
    http.Error(w, "Unable to read body", http.StatusBadRequest)
    return
}

fmt.Println(string(body))
```

### Why is the body a stream?

HTTP bodies can be very large.

Imagine uploading a 2 GB file.

Loading the entire body into memory immediately would be inefficient and potentially dangerous.

Instead, Go allows you to process the body incrementally.

```
buffer := make([]byte, 4096)

for {
    n, err := r.Body.Read(buffer)

    if n > 0 {
        // Process buffer[:n]
    }

    if err == io.EOF {
        break
    }

    if err != nil {
        // Handle error
        break
    }
}
```

This is streaming.

`io.ReadAll()` is convenient for small, bounded payloads, but should not be used blindly for untrusted or large bodies.

## B. Request body can only be consumed once

This is an important implementation detail.

```
body1, _ := io.ReadAll(r.Body)
body2, _ := io.ReadAll(r.Body)
```

Usually:

- `body1` contains the original bytes.
- `body2` is empty because the stream has already been consumed.

If you need to read it again, you must retain the bytes and replace the body deliberately.

```
body, err := io.ReadAll(r.Body)
if err != nil {
    return
}

r.Body = io.NopCloser(bytes.NewReader(body))
```

Avoid doing this for large payloads without considering the memory cost.

## C. Limit request body size

Never blindly accept unlimited request bodies from clients.

Use:

```
r.Body = http.MaxBytesReader(w, r.Body, 1<<20)
```

This limits the request body to 1 MiB.

Then decode or read the body and handle `*http.MaxBytesError` appropriately.

Example:

```
func handler(w http.ResponseWriter, r *http.Request) {
    r.Body = http.MaxBytesReader(w, r.Body, 1<<20)

    body, err := io.ReadAll(r.Body)
    if err != nil {
        var maxErr *http.MaxBytesError

        if errors.As(err, &maxErr) {
            http.Error(w, "Request body too large", http.StatusRequestEntityTooLarge)
            return
        }

        http.Error(w, "Unable to read body", http.StatusBadRequest)
        return
    }

    fmt.Println(string(body))
}
```

For production APIs, this is a basic but important defensive measure.

# 8. JSON Encoding and Decoding in Go

JSON stands for JavaScript Object Notation.

It is a text-based data-interchange format commonly used by REST APIs.

Example:

```
{
    "id": 101,
    "name": "Ankush",
    "active": true
}
```

JSON supports:

- Objects.
- Arrays.
- Strings.
- Numbers.
- Booleans.
- `null`.

Go uses the `encoding/json` package to encode and decode JSON.

## A. JSON encoding: Go struct to JSON

Encoding means converting a Go value into JSON representation.

```
type User struct {
    ID     int    `json:"id"`
    Name   string `json:"name"`
    Active bool   `json:"active"`
}

func main() {
    user := User{
        ID:     101,
        Name:   "Ankush",
        Active: true,
    }

    data, err := json.Marshal(user)
    if err != nil {
        log.Fatal(err)
    }

    fmt.Println(string(data))
}
```

Output:

```
{"id":101,"name":"Ankush","active":true}
```

### **Internal working of **`json.Marshal()`

At a high level:

1. The JSON encoder receives a Go value.
2. It examines the value's type.
3. It determines which fields are eligible for encoding.
4. It reads field values.
5. It applies JSON tags and encoding rules.
6. It encodes the values into JSON bytes.
7. It returns the byte slice.

The function signature:

```
func Marshal(v any) ([]byte, error)
```

Notice:

```
[]byte
```

It returns bytes, not a Go string.

Why?

Because JSON is transmitted as bytes over HTTP.

You can convert it to a string for printing:

```
fmt.Println(string(data))
```

But when sending it over the network, use the bytes directly or use an encoder.

## B. Struct tags

Struct tags control JSON field names and certain encoding behaviors.

```
type User struct {
    ID       int    `json:"id"`
    Name     string `json:"name"`
    Password string `json:"-"`
    Age      int    `json:"age,omitempty"`
}
```

| Tag                    | Meaning                                                 |
| ---------------------- | ------------------------------------------------------- |
| `json:"id"`            | Encode field as `id`                                    |
| `json:"-"`             | Ignore field                                            |
| `json:"age,omitempty"` | Omit field if it has its zero value                     |
| `json:",string"`       | Encode supported numeric/boolean values as JSON strings |

Remember that unexported struct fields are not normally encoded by `encoding/json`.

Also, `omitempty` is not a validation mechanism. It affects serialization, not whether a field is required in an incoming request.

## C. JSON decoding: JSON to Go struct

Decoding means converting JSON data into Go values.

```
type CreateUserRequest struct {
    Name  string `json:"name"`
    Email string `json:"email"`
}

func handler(w http.ResponseWriter, r *http.Request) {
    var req CreateUserRequest

    err := json.NewDecoder(r.Body).Decode(&req)
    if err != nil {
        http.Error(w, "Invalid JSON", http.StatusBadRequest)
        return
    }

    fmt.Println(req.Name)
    fmt.Println(req.Email)
}
```

### **Internal working of **`json.Decoder`

At a high level:

1. The decoder reads bytes from `r.Body`.
2. It tokenizes and parses the JSON syntax.
3. It matches JSON object keys with Go struct fields or JSON tags.
4. It converts JSON values into corresponding Go values.
5. It populates the destination.
6. It returns an error if parsing or type conversion fails.

Important: decoding into a struct does not automatically validate business rules.

For example:

```
{
    "name": "",
    "email": "not-an-email"
}
```

This can be syntactically valid JSON and decode successfully. Your application must validate the values separately.

## **D. **`json.Unmarshal()`** vs **`json.NewDecoder()`

Both decode JSON, but they work differently.

| `json.Unmarshal()`                  | `json.NewDecoder()`           |
| ----------------------------------- | ----------------------------- |
| Takes `[]byte`                      | Takes an `io.Reader`          |
| Input is already in memory          | Can read from a stream        |
| Convenient for existing byte slices | Ideal for HTTP request bodies |
| Parses the supplied byte slice      | Reads input as needed         |

Example:

```
data, _ := io.ReadAll(r.Body)

err := json.Unmarshal(data, &req)
```

Compared with:

```
err := json.NewDecoder(r.Body).Decode(&req)
```

For ordinary HTTP request handling, `json.NewDecoder()` is generally more convenient because it works directly with the request stream.

### Important advanced decoding details

**1. Always pass a pointer to the destination**

Correct:

```
var req CreateUserRequest

err := json.NewDecoder(r.Body).Decode(&req)
```

The decoder needs to populate the struct, so the destination must be addressable.

**2. Unknown JSON fields are ignored by default**

For example, if the request contains:

```
{
    "name": "Ankush",
    "unexpected_field": "value"
}
```

And your struct does not define `unexpected_field`, the standard decoder normally ignores it.

To reject unknown fields:

```
decoder := json.NewDecoder(r.Body)
decoder.DisallowUnknownFields()

err := decoder.Decode(&req)
```

**3. One **`Decode()`** call does not guarantee exactly one JSON document**

A decoder can read one JSON value and leave additional data unread.

For APIs that expect exactly one JSON document, check for a second value:

```
func decodeOneJSON(r io.Reader, dst any) error {
    decoder := json.NewDecoder(r)
    decoder.DisallowUnknownFields()

    if err := decoder.Decode(dst); err != nil {
        return err
    }

    var extra any

    if err := decoder.Decode(&extra); err != io.EOF {
        if err == nil {
            return errors.New("request must contain only one JSON value")
        }
        return err
    }

    return nil
}
```

This rejects a second JSON document and trailing non-whitespace invalid data.

**4. Missing fields receive zero values**

Suppose:

```
type User struct {
    Name string `json:"name"`
    Age  int    `json:"age"`
}
```

Incoming JSON:

```
{
    "name": "Ankush"
}
```

The resulting `Age` is `0`.

The decoder does not automatically know whether a missing age is acceptable.

If your API must distinguish between:

- Field not provided.
- Field explicitly provided as zero.

Use a pointer or a dedicated optional-field representation.

For example:

```
type UpdateUserRequest struct {
    Age *int `json:"age"`
}
```

Then:

- `nil` means missing or `null`.
- Pointer to `0` means explicitly supplied as zero.

For a full PATCH implementation, you may need to distinguish missing from explicit JSON `null` separately.

# 9. Query Parameters

Query parameters are key-value pairs included in the URL after `?`.

Example:

```
GET /api/v1/urls?limit=10&page=2&active=true
```

Here:

| Parameter | Value  |
| --------- | ------ |
| `limit`   | `10`   |
| `page`    | `2`    |
| `active`  | `true` |

They are commonly used for:

- Filtering.
- Searching.
- Pagination.
- Sorting.
- Optional configuration.

## A. Reading query parameters in Go

Go provides:

```
r.URL.Query()
```

It returns:

```
url.Values
```

This is effectively a map from parameter names to slices of values.

Example:

```
func listURLsHandler(w http.ResponseWriter, r *http.Request) {
    query := r.URL.Query()

    limit := query.Get("limit")
    page := query.Get("page")

    fmt.Println("Limit:", limit)
    fmt.Println("Page:", page)
}
```

For this request:

```
/api/v1/urls?limit=10&page=2
```

Output:

```
Limit: 10
Page: 2
```

## B. Query values are strings

This is an important detail.

```
limit := r.URL.Query().Get("limit")
```

`limit` has type `string`.

If you need an integer, convert it.

```
limit, err := strconv.Atoi(r.URL.Query().Get("limit"))

if err != nil {
    http.Error(w, "Invalid limit", http.StatusBadRequest)
    return
}
```

Then validate the range:

```
if limit < 1 || limit > 100 {
    http.Error(w, "Limit must be between 1 and 100", http.StatusBadRequest)
    return
}
```

Conversion and validation are separate operations.

## C. Multiple values for one query parameter

Consider:

```
/api/v1/urls?tag=backend&tag=go&tag=distributed-systems
```

Use:

```
tags := r.URL.Query()["tag"]
```

Result:

```
[]string{
    "backend",
    "go",
    "distributed-systems",
}
```

`Get("tag")` returns only the first value.

## D. Building query parameters

Go also lets you construct query strings.

```
params := url.Values{}

params.Set("page", "2")
params.Set("limit", "10")
params.Add("tag", "go")
params.Add("tag", "backend")

queryString := params.Encode()
```

Result:

```
limit=10&page=2&tag=go&tag=backend
```

The values are encoded safely.

### Internal working of query parsing

For a request like:

```
/api/v1/urls?search=hello%20world&page=2
```

Go parses the URL into components.

Conceptually:

```
URL
 |
 +-- Path: /api/v1/urls
 |
 +-- RawQuery: search=hello%20world&page=2
                    |
                    v
              URL.Query()
                    |
                    v
              url.Values
                    |
                    +-- search → hello world
                    +-- page   → 2
```

The query parser performs URL decoding.

Never assume query parameter values are valid just because they were successfully parsed.

# 10. Path Parameters

Path parameters are dynamic values embedded inside the URL path.

Example:

```
GET /api/v1/urls/a8Xk29
```

Here, `a8Xk29` is the path parameter representing the short code.

Path parameters are useful when identifying a specific resource.

Examples:

```
/users/101
/orders/5001
/products/phone-123
/urls/a8Xk29
```

## A. Path parameters using Go's ServeMux

Go 1.22 introduced enhanced routing patterns with wildcards.

```
mux := http.NewServeMux()

mux.HandleFunc("GET /api/v1/urls/{code}", getURLHandler)
```

Handler:

```
func getURLHandler(w http.ResponseWriter, r *http.Request) {
    code := r.PathValue("code")

    fmt.Println("Short code:", code)
}
```

For:

```
GET /api/v1/urls/a8Xk29
```

The value is:

```
a8Xk29
```

## B. Wildcard matching

Go supports:

- `{name}` — matches one path segment.
- `{name...}` — matches the remainder of the path.
- `{$}` — matches the end of the path.

Example:

```
mux.HandleFunc("GET /files/{path...}", func(w http.ResponseWriter, r *http.Request) {
    path := r.PathValue("path")
    fmt.Fprintln(w, path)
})
```

Request:

```
GET /files/images/profile/photo.png
```

The wildcard captures:

```
images/profile/photo.png
```

## C. Path parameters vs query parameters

| Path parameter                                 | Query parameter                                            |
| ---------------------------------------------- | ---------------------------------------------------------- |
| Identifies a resource or part of its hierarchy | Filters or modifies how a resource collection is retrieved |
| Usually part of the route                      | Appears after `?`                                          |
| `/users/101`                                   | `/users?page=2`                                            |
| `r.PathValue("id")`                            | `r.URL.Query().Get("page")`                                |

Example:

```
GET /api/v1/users/101/orders?page=2&limit=10
```

Here:

- `101` is the path parameter.
- `page=2` is a query parameter.
- `limit=10` is a query parameter.

A useful API design principle:

- Use path parameters to identify the resource.
- Use query parameters to filter, sort, paginate, or customize retrieval.

# 11. **`Content-Type`**, **`Accept`** and Content Negotiation

These three concepts are frequently confused. Understand the difference carefully.

## **A. **`Content-Type`

`Content-Type` tells the receiver what media type the message body contains.

For example:

```
Content-Type: application/json
```

Means the body contains JSON.

Other common media types:

| Content-Type                        | Meaning                                    |
| ----------------------------------- | ------------------------------------------ |
| `application/json`                  | JSON data                                  |
| `application/xml`                   | XML data                                   |
| `text/plain`                        | Plain text                                 |
| `text/html`                         | HTML                                       |
| `application/x-www-form-urlencoded` | URL-encoded form data                      |
| `multipart/form-data`               | Multipart form data, commonly file uploads |
| `application/octet-stream`          | Arbitrary binary data                      |

Consider this request:

```
POST /api/v1/users HTTP/1.1
Content-Type: application/json

{
    "name": "Ankush"
}
```

The client is telling the server:

> I am sending JSON data. Interpret my request body as JSON.

### Reading Content-Type in Go

```
contentType := r.Header.Get("Content-Type")
```

You can parse it:

```
mediaType, params, err := mime.ParseMediaType(contentType)

if err != nil {
    http.Error(w, "Invalid Content-Type", http.StatusBadRequest)
    return
}

fmt.Println(mediaType)
fmt.Println(params)
```

For example:

```
Content-Type: application/json; charset=utf-8
```

`mime.ParseMediaType()` gives:

```
mediaType = application/json
params = map[charset:utf-8]
```

Do not simply compare the entire header to `"application/json"` because parameters may be present.

## **B. **`Accept`

`Accept` tells the server which response media types the client can handle.

Example:

```
GET /api/v1/users/101 HTTP/1.1
Accept: application/json
```

The client is saying:

> I prefer to receive JSON.

The server can respond:

```
HTTP/1.1 200 OK
Content-Type: application/json

{
    "id": 101,
    "name": "Ankush"
}
```

### Difference between Content-Type and Accept

Request

**Content-Type: application/json**

Describes the format of the data I am sending.

Request preference

**Accept: application/json**

Describes the response format I can accept.

Response

**Content-Type: application/json**

Describes the format the server actually returned.

A simple way to remember:

- `Content-Type` = What am I sending?
- `Accept` = What do I want to receive?

## C. Content Negotiation

Content negotiation is the process through which the client and server agree on a representation format.

For example, a server might support:

- JSON.
- XML.

The client sends:

```
Accept: application/json
```

The server returns JSON.

Or the client sends:

```
Accept: application/xml
```

The server may return XML if it supports that format.

If the server cannot provide an acceptable representation, it can return:

```
HTTP/1.1 406 Not Acceptable
```

For a normal Go JSON API, you will usually standardize on JSON and return:

```
Content-Type: application/json
```

You should still understand `Accept` because it is part of HTTP's representation negotiation model.

## D. **`Content-Type`** validation in a Go API

A simple helper:

```
func requireJSON(w http.ResponseWriter, r *http.Request) bool {
    contentType := r.Header.Get("Content-Type")

    mediaType, _, err := mime.ParseMediaType(contentType)

    if err != nil || mediaType != "application/json" {
        http.Error(
            w,
            "Content-Type must be application/json",
            http.StatusUnsupportedMediaType,
        )
        return false
    }

    return true
}
```

This is useful when an endpoint expects JSON.

Remember: media type validation and JSON syntax validation are two different checks.

# 12. How Go's **`net/http`** Works Internally

Now let's go deeper into the Go implementation.

When you write:

```
http.ListenAndServe(":8080", mux)
```

you are using a high-level API that manages a considerable amount of networking work.

## A. What is **`http.Server`**?

`http.ListenAndServe()` is a convenience function.

Conceptually, it creates an HTTP server and calls its `ListenAndServe()` method.

You can explicitly create the server:

```
server := &http.Server{
    Addr:    ":8080",
    Handler: mux,
}

err := server.ListenAndServe()

if err != nil && err != http.ErrServerClosed {
    log.Fatal(err)
}
```

The `http.Server` manages:

- Listening for connections.
- Accepting connections.
- Handling HTTP requests.
- Applying timeouts.
- Managing connection state.
- Invoking handlers.

## B. How does the handler get called?

A handler implements:

```
type Handler interface {
    ServeHTTP(ResponseWriter, *Request)
}
```

This is one of the most important interfaces in Go networking.

Any type implementing `ServeHTTP()` can be used as an HTTP handler.

Example:

```
type MyHandler struct{}

func (h MyHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, "Hello from custom handler")
}
```

Usage:

```
server := &http.Server{
    Addr:    ":8080",
    Handler: MyHandler{},
}

log.Fatal(server.ListenAndServe())
```

### What does **`http.HandlerFunc`** do?

You frequently see:

```
http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, "Hello")
})
```

A normal function does not automatically implement the `Handler` interface.

Go provides an adapter:

```
type HandlerFunc func(ResponseWriter, *Request)
```

It has a method:

```
func (f HandlerFunc) ServeHTTP(w ResponseWriter, r *Request) {
    f(w, r)
}
```

This converts a compatible function into a value that implements `http.Handler`.

This is an example of the adapter pattern.

## C. What is **`http.Request`** internally?

The request object contains information about the incoming HTTP request.

A simplified view of important fields:

```
type Request struct {
    Method string
    URL    *url.URL
    Header Header
    Body   io.ReadCloser
    Host   string
    Proto  string
}
```

The actual standard library struct has additional fields.

Important fields:

| Field          | Purpose                |
| -------------- | ---------------------- |
| `r.Method`     | HTTP method            |
| `r.URL`        | Parsed URL             |
| `r.Header`     | Request headers        |
| `r.Body`       | Request body stream    |
| `r.Host`       | Request host           |
| `r.Proto`      | HTTP protocol version  |
| `r.RemoteAddr` | Remote network address |
| `r.Context()`  | Request context        |

Example:

```
func handler(w http.ResponseWriter, r *http.Request) {
    fmt.Println(r.Method)
    fmt.Println(r.URL.Path)
    fmt.Println(r.Proto)
    fmt.Println(r.RemoteAddr)
}
```

## D. What is **`http.ResponseWriter`** internally?

`ResponseWriter` is an interface used by a handler to construct an HTTP response.

Conceptually:

```
type ResponseWriter interface {
    Header() Header
    Write([]byte) (int, error)
    WriteHeader(statusCode int)
}
```

The server provides a concrete implementation of this interface.

Your handler doesn't need to know its internal concrete type.

It only needs the interface.

This is an example of interface-based abstraction.

### Important internal behavior

Consider:

```
func handler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("X-App", "URL-Shortener")

    w.WriteHeader(http.StatusCreated)

    w.Write([]byte("Created"))
}
```

Internally:

1. `Header()` exposes the mutable response header map.
2. `WriteHeader()` commits the status and headers.
3. `Write()` sends response content.
4. The HTTP server handles transmission through the connection.

This abstraction allows your handler to remain independent of the underlying network implementation.

# 13. HTTP/1.1 vs HTTP/2 vs HTTP/3

You should understand the differences because they affect connection behavior and performance.

[How Data Travels the World to Reach Your Screen: A Deep Dive into OSI, TCP/UDP, HTTP, and More](https://images.openai.com/static-rsc-4/LlqxqDKzFBj9_NJZxOG1zuZXBTsXuu8yf4nOscZIUupXFa94-4LvXd-o1EoxSUamrCbIz3Tv4PKFgKtYlkM390j9cB_aVcPMEPmHOQ0kuxOWUfUw_ZD_pPRSjlIEhH5CGBwxJZ6OFKMYyoQYqUx5i_2vEPkQ9XpFe8omsC1GlMg?purpose=inline)

**HTTP/1.1**

- Text-based message format.
- Persistent connections by default.
- Multiple requests can reuse a connection.
- Without pipelining, a client generally waits for a response before sending the next request on that connection.

[Top Strategies to Reduce Latency - ByteByteGo Newsletter](https://images.openai.com/static-rsc-4/R-E34K55T4BETlLK-oODqTIn3I4lvFFxKUUIkRZz9Cj0ygM_VdZyFwX1u_cvd3wl9BS7nyDJo5_-JLdh5reTBQFk6cPAq-0XQc74WTI8q0uYbzixS91qUD3-WHzqKvYA3792eDy1g3CEN_XRYWysSQJ-7-63t7nkPw8T5tkzFBA?purpose=inline)

**HTTP/2**

- Binary framing layer.
- Multiplexes multiple streams over one TCP connection.
- Header compression using HPACK.
- Stream prioritization mechanisms.

[http head of line blocking  - syyim](https://images.openai.com/static-rsc-4/JSEOUxtHi1X0EXOgvLHn2tydhhxlYKEGXOIRr59e0-MwQsT15fx28zKUG_dPTiXcLL03pMRSn2R3GIzNb6UcAOISHuxLVF6Rvx9JbZmJ6p5G4dvPCK7wEUr0ze-SVthiGPbwrBbCLKQ1-kF3niefi1KrcE4dndrsZwFW9zw8RzE?purpose=inline)

**HTTP/3**

- Uses QUIC over UDP.
- Integrates TLS 1.3 into QUIC.
- Independent streams reduce cross-stream head-of-line blocking.
- Header compression uses QPACK.

### What is multiplexing?

In HTTP/1.1, requests on a connection are generally processed in sequence unless pipelining is used.

HTTP/2 allows multiple independent streams to share one connection.

Conceptually:

**HTTP/1.1**

Request 1 → Response 1 → Request 2 → Response 2

**HTTP/2**

Stream 1

Request A

Stream 3

Request B

Stream 5

Request C

Frames from multiple streams can be interleaved on one connection.

One important nuance: HTTP/2 multiplexing does not eliminate TCP-level head-of-line blocking. Packet loss can delay delivery of data across the connection. QUIC's independently delivered streams improve this aspect.

### Does Go support HTTP/2?

Yes. Go's standard `net/http` supports HTTP/2 in common HTTPS configurations.

HTTP/3 support is not part of the standard `net/http` package in the same way; it generally requires an additional implementation.

You do not need to implement these protocols yourself. Understand the concepts and let the HTTP stack handle protocol framing.

# 14. Complete Go HTTP API Implementation

Now let's combine everything into one practical implementation.

We'll build a small URL creation and retrieval API.

It will demonstrate:

- Method-based routing.
- Path parameters.
- Query parameters.
- JSON request decoding.
- JSON response encoding.
- Content-Type validation.
- HTTP status codes.
- Request body limits.
- Error handling.
- Context awareness.

### Project structure

```
url-shortener/
├── main.go
├── handlers.go
├── models.go
└── go.mod
```

For simplicity, we'll keep the example in one Go package.

## A. Define the models

**models.go**

```
package main

type CreateURLRequest struct {
    OriginalURL string `json:"original_url"`
}

type URLResponse struct {
    ID          int64  `json:"id"`
    ShortCode   string `json:"short_code"`
    OriginalURL string `json:"original_url"`
}

type ErrorResponse struct {
    Error string `json:"error"`
}
```

These structs define the API's request and response representations.

Notice that the request model and response model are separate.

This is useful because the fields a client is allowed to submit should not necessarily be the fields your server returns.

## B. Create JSON helper functions

**handlers.go**

```
package main

import (
    "encoding/json"
    "net/http"
)

func writeJSON(
    w http.ResponseWriter,
    status int,
    data any,
) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)

    if err := json.NewEncoder(w).Encode(data); err != nil {
        // The response may already have been committed.
        // Log this error rather than attempting another response.
        return
    }
}

func writeError(
    w http.ResponseWriter,
    status int,
    message string,
) {
    writeJSON(w, status, ErrorResponse{
        Error: message,
    })
}
```

Why create helper functions?

Without them, every handler would repeat:

```
w.Header().Set("Content-Type", "application/json")
w.WriteHeader(http.StatusOK)
json.NewEncoder(w).Encode(data)
```

Helpers improve consistency and reduce duplication.

In a production implementation, you should also log encoding errors. If the response has already been committed, you cannot reliably replace it with a different status code.

## C. Implement request decoding

```
func decodeJSON(
    w http.ResponseWriter,
    r *http.Request,
    dst any,
) error {
    r.Body = http.MaxBytesReader(w, r.Body, 1<<20)

    decoder := json.NewDecoder(r.Body)
    decoder.DisallowUnknownFields()

    if err := decoder.Decode(dst); err != nil {
        return err
    }

    var extra any

    if err := decoder.Decode(&extra); err != io.EOF {
        if err == nil {
            return errors.New("multiple JSON values are not allowed")
        }

        return err
    }

    return nil
}
```

Add these imports:

```
import (
    "encoding/json"
    "errors"
    "io"
    "net/http"
)
```

This helper:

1. Limits the request body to 1 MiB.
2. Creates a streaming JSON decoder.
3. Rejects unknown fields.
4. Decodes the expected request.
5. Rejects a second JSON document or trailing invalid data.

## D. Implement the create endpoint

```
func createURLHandler(w http.ResponseWriter, r *http.Request) {
    mediaType, _, err := mime.ParseMediaType(
        r.Header.Get("Content-Type"),
    )

    if err != nil || mediaType != "application/json" {
        writeError(
            w,
            http.StatusUnsupportedMediaType,
            "Content-Type must be application/json",
        )
        return
    }

    var req CreateURLRequest

    if err := decodeJSON(w, r, &req); err != nil {
        var maxErr *http.MaxBytesError

        if errors.As(err, &maxErr) {
            writeError(
                w,
                http.StatusRequestEntityTooLarge,
                "Request body too large",
            )
            return
        }

        writeError(
            w,
            http.StatusBadRequest,
            "Invalid request body",
        )
        return
    }

    if req.OriginalURL == "" {
        writeError(
            w,
            http.StatusUnprocessableEntity,
            "original_url is required",
        )
        return
    }

    // Simplified demonstration; a real application would
    // validate the URL, generate a unique code and persist it.
    response := URLResponse{
        ID:          101,
        ShortCode:   "a8Xk29",
        OriginalURL: req.OriginalURL,
    }

    writeJSON(w, http.StatusCreated, response)
}
```

Add:

```
import "mime"
```

This endpoint demonstrates an important separation:

| Responsibility         | Implementation          |
| ---------------------- | ----------------------- |
| Media type validation  | `mime.ParseMediaType()` |
| Body size enforcement  | `http.MaxBytesReader()` |
| JSON parsing           | `json.NewDecoder()`     |
| Input validation       | Application logic       |
| Response serialization | `json.NewEncoder()`     |
| HTTP response status   | `http.StatusCreated`    |

The example intentionally simplifies URL validation, persistence and unique code generation. Those belong in the service and repository layers.

## E. Implement the GET endpoint

```
func getURLHandler(w http.ResponseWriter, r *http.Request) {
    code := r.PathValue("code")

    if code == "" {
        writeError(
            w,
            http.StatusBadRequest,
            "Missing short code",
        )
        return
    }

    // Simulated lookup.
    response := URLResponse{
        ID:          101,
        ShortCode:   code,
        OriginalURL: "https://example.com",
    }

    writeJSON(w, http.StatusOK, response)
}
```

## F. Implement a query-based listing endpoint

```
func listURLsHandler(w http.ResponseWriter, r *http.Request) {
    query := r.URL.Query()

    limit := 10
    page := 1

    if raw := query.Get("limit"); raw != "" {
        parsed, err := strconv.Atoi(raw)

        if err != nil || parsed < 1 || parsed > 100 {
            writeError(
                w,
                http.StatusBadRequest,
                "limit must be between 1 and 100",
            )
            return
        }

        limit = parsed
    }

    if raw := query.Get("page"); raw != "" {
        parsed, err := strconv.Atoi(raw)

        if err != nil || parsed < 1 {
            writeError(
                w,
                http.StatusBadRequest,
                "page must be a positive integer",
            )
            return
        }

        page = parsed
    }

    response := map[string]any{
        "page":  page,
        "limit": limit,
        "items": []URLResponse{},
    }

    writeJSON(w, http.StatusOK, response)
}
```

Here, the server parses and validates pagination parameters before processing the request.

## G. Register routes and start the server

**main.go**

```
package main

import (
    "log"
    "net/http"
    "time"
)

func main() {
    mux := http.NewServeMux()

    mux.HandleFunc(
        "POST /api/v1/urls",
        createURLHandler,
    )

    mux.HandleFunc(
        "GET /api/v1/urls/{code}",
        getURLHandler,
    )

    mux.HandleFunc(
        "GET /api/v1/urls",
        listURLsHandler,
    )

    server := &http.Server{
        Addr:              ":8080",
        Handler:           mux,
        ReadHeaderTimeout: 5 * time.Second,
        ReadTimeout:       15 * time.Second,
        WriteTimeout:      30 * time.Second,
        IdleTimeout:       60 * time.Second,
    }

    log.Println("Server running on :8080")

    log.Fatal(server.ListenAndServe())
}
```

The imports in `handlers.go` and `main.go` are separate. Go does not share imports between source files.

### Test using curl

Create a URL:

```
curl -i -X POST http://localhost:8080/api/v1/urls \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"original_url":"https://example.com"}'
```

Retrieve a URL:

```
curl -i http://localhost:8080/api/v1/urls/a8Xk29
```

List URLs:

```
curl -i "http://localhost:8080/api/v1/urls?page=2&limit=20"
```

The `-i` flag displays response headers along with the response body.

# 15. Advanced Internal Concepts You Should Understand

The previous implementation demonstrates API development. These additional concepts explain what happens beneath the handler layer.

## A. How HTTP/1.1 knows where the body ends

HTTP is transmitted over a byte stream in HTTP/1.1.

The server needs to determine where one message ends and the next begins.

Common mechanisms include:

**1. Content-Length**

```
Content-Length: 42
```

This indicates the number of message-body octets in the HTTP/1.1 message.

**2. Transfer-Encoding: chunked**

```
Transfer-Encoding: chunked
```

This allows the sender to transmit the body in chunks without specifying the complete length in advance.

Conceptually:

```
Chunk size
Chunk data
Chunk size
Chunk data
Zero-length chunk
```

The zero-length chunk terminates the chunked body.

This is HTTP/1.1 message framing, not JSON formatting.

**3. HTTP/2 and HTTP/3**

These protocols use binary frames and stream termination mechanisms rather than HTTP/1.1 chunked transfer coding.

Do not manually implement HTTP message framing when using Go's `net/http`. The standard library handles it.

## B. Connection reuse and keep-alive

Opening a new TCP connection for every request has overhead:

- TCP handshake.
- Potential TLS handshake.
- Resource allocation.
- Connection teardown.

HTTP persistent connections allow clients and servers to reuse connections.

Go's HTTP client also uses connection pooling.

For example:

```
client := &http.Client{
    Timeout: 10 * time.Second,
}
```

Reuse this client rather than constructing a new client for every request.

For outgoing HTTP requests, remember to close response bodies:

```
resp, err := client.Get("https://example.com")
if err != nil {
    return
}

defer resp.Body.Close()
```

Closing the body allows the transport to clean up resources and, when appropriate, reuse the connection.

## C. Request context and cancellation

Every incoming server request has a context accessible through:

```
r.Context()
```

When the client disconnects, the HTTP request is cancelled in the relevant server circumstances. The context can communicate cancellation and deadlines to downstream operations.

Example:

```
func getUserHandler(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()

    user, err := userService.GetUser(ctx, 101)
    if err != nil {
        // Handle error.
        return
    }

    writeJSON(w, http.StatusOK, user)
}
```

The service should pass the context to database and network operations.

For example, with `database/sql`:

```
row := db.QueryRowContext(
    ctx,
    "SELECT id, name FROM users WHERE id = ?",
    id,
)
```

This matters when a client disconnects or a request deadline expires. You don't want unnecessary downstream work continuing indefinitely.

## D. Timeouts are different from context cancellation

Configure server timeouts deliberately.

| Setting             | Purpose                                                         |
| ------------------- | --------------------------------------------------------------- |
| `ReadHeaderTimeout` | Maximum time to read request headers                            |
| `ReadTimeout`       | Maximum time to read the entire request                         |
| `WriteTimeout`      | Maximum time before response writing times out                  |
| `IdleTimeout`       | Maximum time to wait for the next request on an idle connection |

A timeout is a resource-protection mechanism.

It helps protect your server from slow clients and excessive resource consumption.

For APIs that accept large uploads or stream responses, choose timeout values carefully. A short global timeout may be inappropriate for long-running operations.

# 16. HTTP Security and Reliability Considerations

Understanding HTTP is not enough. You must also understand how to handle untrusted requests.

| Risk                           | Mitigation                                                |
| ------------------------------ | --------------------------------------------------------- |
| Oversized request body         | `http.MaxBytesReader()`                                   |
| Malformed JSON                 | Validate decoding errors                                  |
| Unknown JSON fields            | `DisallowUnknownFields()` when appropriate                |
| Invalid query parameters       | Parse and validate                                        |
| Path traversal                 | Validate path segments and use safe filesystem operations |
| Authentication attacks         | Proper authentication and authorization                   |
| Request flooding               | Rate limiting                                             |
| Slow clients                   | Server timeouts                                           |
| Sensitive information exposure | Do not expose internal errors or secrets                  |
| Cross-origin browser access    | Configure CORS deliberately                               |

### Important URL shortener security example

Your URL shortener accepts user-provided URLs.

A URL such as:

```
http://127.0.0.1:8080/admin
```

or:

```
http://169.254.169.254/
```

could become dangerous if your backend later fetches submitted URLs to generate previews or inspect destinations.

That creates potential Server-Side Request Forgery (SSRF).

A URL shortener that only redirects users has a different threat model from one that fetches and analyzes submitted URLs.

If you implement URL previewing or link scanning, validate schemes, resolve and check IP addresses, and defend against DNS rebinding and redirects to private/internal addresses.

# 17. Recommended Learning and Revision Checklist

Do not try to memorize all HTTP details at once. You should be able to explain and implement the following concepts.

**HTTP mastery tracker**

0/27

**HTTP fundamentals**

Explain the complete request-response lifecycle.

Explain DNS, TCP handshake and TLS handshake.

Understand HTTP statelessness.

Explain the structure of an HTTP request and response.

Differentiate HTTP/1.1, HTTP/2 and HTTP/3.

**Methods and status codes**

Understand GET, POST, PUT, PATCH and DELETE.

Explain safe and idempotent methods.

Choose appropriate status codes for API operations.

Understand redirects: 301, 302, 307 and 308.

Differentiate 401, 403, 404, 409 and 422.

**Headers and body**

Read and write HTTP headers in Go.

Understand Set versus Add.

Explain when response headers become committed.

Understand request body as an io.ReadCloser.

Implement request body size limits.

**JSON and URL parsing**

Encode structs using json.Marshal.

Decode HTTP bodies using json.Decoder.

Understand JSON struct tags.

Reject unknown fields and trailing JSON.

Parse and validate query parameters.

Extract path parameters using PathValue.

Understand Content-Type, Accept and content negotiation.

**Go HTTP internals**

Explain http.Handler and http.HandlerFunc.

Explain http.Request and http.ResponseWriter.

Understand server timeouts.

Understand connection reuse.

Use request context and cancellation.

## Official documentation and deeper reading

These are worth bookmarking:

1. [Go `net/http` package](https://pkg.go.dev/net/http?utm_source=chatgpt.com) — Server, client, handlers, request and response.
2. [Go `encoding/json`](https://pkg.go.dev/encoding/json?utm_source=chatgpt.com) — JSON encoding and decoding.
3. [Go `net/url`](https://pkg.go.dev/net/url?utm_source=chatgpt.com) — URL parsing and query parameters.
4. [Go `mime`](https://pkg.go.dev/mime?utm_source=chatgpt.com) — Media type parsing.
5. [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110?utm_source=chatgpt.com) — Methods, status codes, headers and semantics.
6. [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112?utm_source=chatgpt.com) — HTTP/1.1 message syntax and connection management.
7. [RFC 9113 — HTTP/2](https://www.rfc-editor.org/rfc/rfc9113?utm_source=chatgpt.com) — HTTP/2 framing and multiplexing.
8. [RFC 9114 — HTTP/3](https://www.rfc-editor.org/rfc/rfc9114?utm_source=chatgpt.com) — HTTP/3 over QUIC.

## Final revision sheet

| Concept           | Core understanding                               |
| ----------------- | ------------------------------------------------ |
| HTTP              | Application-layer request-response protocol      |
| Request           | Method + target + headers + optional body        |
| Response          | Status + headers + optional body                 |
| Method            | Describes intended operation                     |
| Status code       | Indicates request outcome                        |
| Header            | Message metadata                                 |
| Request body      | Incoming data represented by a stream in Go      |
| JSON encoding     | Go values → JSON bytes                           |
| JSON decoding     | JSON input → Go values                           |
| Query parameter   | Data after `?`                                   |
| Path parameter    | Dynamic value inside route path                  |
| Content-Type      | Format of the message body                       |
| Accept            | Response media types the client can handle       |
| `http.Handler`    | Interface for HTTP request handling              |
| `ResponseWriter`  | Interface for constructing a response            |
| `context.Context` | Request cancellation, deadline and scoped values |
