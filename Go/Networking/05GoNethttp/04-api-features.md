# **Go Backend: Pagination, Filtering, Sorting, Rate Limiting, CORS & API Versioning**

# 1. Pagination
## 1.1 What is pagination?
Pagination is the technique of dividing a large dataset into smaller chunks and returning only one chunk per request.

Suppose your database contains 100,000 URLs.

Returning all 100,000 records in one API response is inefficient because:

- It consumes more memory.
- It increases database and network load.
- It increases response time.
- It creates unnecessary work for the client.

Instead, return a limited number of records per request.

**Example: 100 records, 10 records per page**

PAGE 1

Records 1–10

1

2

3

4

5

6

7

8

9

10

PAGE 2

Records 11–20

11

12

13

14

15

16

17

18

19

20

PAGE 3

Records 21–30

21

22

23

24

25

26

27

28

29

30

Each request retrieves only a portion of the complete dataset.

## 1.2 Offset-based pagination
This is the simplest pagination strategy.

Two parameters are commonly used:

- `limit`: Maximum number of records to return.
- `offset`: Number of records to skip.

Example:

```
GET /api/v1/urls?limit=10&offset=0
GET /api/v1/urls?limit=10&offset=10
GET /api/v1/urls?limit=10&offset=20
```

SQL:

```
SELECT *
FROM urls
ORDER BY created_at DESC, id DESC
LIMIT 10 OFFSET 20;
```

The database skips the first 20 matching rows and returns the next 10.

**Formula:**

\\[ offset = (page - 1) \times limit \\]

For example, page 3 with 10 records:

\\[ offset = (3-1)\times10=20 \\]

### Go implementation
```
func listURLs(w http.ResponseWriter, r *http.Request) {
    limit := 10
    offset := 0

    if v := r.URL.Query().Get("limit"); v != "" {
        n, err := strconv.Atoi(v)
        if err != nil || n < 1 || n > 100 {
            http.Error(w, "invalid limit", http.StatusBadRequest)
            return
        }
        limit = n
    }

    if v := r.URL.Query().Get("offset"); v != "" {
        n, err := strconv.Atoi(v)
        if err != nil || n < 0 {
            http.Error(w, "invalid offset", http.StatusBadRequest)
            return
        }
        offset = n
    }

    // Pass limit and offset to repository.
    _ = limit
    _ = offset
}
```

### Advantages
- Easy to implement.
- Easy to understand.
- Supports jumping directly to a page.
- Works well for small and moderately sized datasets.

### Disadvantages
Consider this query:

```
SELECT *
FROM urls
ORDER BY created_at DESC
LIMIT 20 OFFSET 100000;
```

The database may still need to traverse and discard a large number of rows before returning the requested records.

There is another problem: data can change between requests.

Suppose page 1 is fetched, then a new record is inserted at the beginning. Page 2 might contain a duplicate record or skip one.

This is called a pagination consistency problem.

## 1.3 Cursor-based pagination
Cursor-based pagination uses a reference point rather than a row count.

Instead of saying:

> Skip the first 100 records.

You say:

> Give me the next 20 records after this particular record.

Example:

```
GET /api/v1/urls?limit=20
GET /api/v1/urls?limit=20&cursor=abc123
```

The response contains a next cursor.

```
{
  "data": [
    {
      "id": 101,
      "short_code": "abc123"
    }
  ],
  "next_cursor": "eyJpZCI6MTAxfQ"
}
```

The cursor is an opaque reference to the last record returned. The client should not need to understand its internal representation.

SQL example:

```
SELECT id, short_code, original_url, created_at
FROM urls
WHERE created_at < $1
ORDER BY created_at DESC, id DESC
LIMIT $2;
```

Here `$1` is the last record's timestamp.

For reliable ordering, use a unique tie-breaker such as `id`:

```
SELECT id, short_code, original_url, created_at
FROM urls
WHERE (created_at, id) < ($1, $2)
ORDER BY created_at DESC, id DESC
LIMIT $3;
```

This assumes the ordering is descending and the database supports row comparisons, as PostgreSQL does.

### Offset vs cursor pagination
| Feature            | Offset                    | Cursor                  |
| ------------------ | ------------------------- | ----------------------- |
| Implementation     | Simple                    | More involved           |
| Jump to page       | Easy                      | Not naturally supported |
| Large datasets     | Can become expensive      | Often more efficient    |
| Concurrent inserts | Can cause shifting        | More stable             |
| Best use           | Admin tables, small lists | Feeds, large datasets   |

**Backend recommendation:** Start with offset pagination for simple APIs. Use cursor pagination when handling large datasets, feeds, or high-volume endpoints.

# 2. Filtering
## 2.1 What is filtering?
Filtering means retrieving records that satisfy particular conditions.

Suppose your URL shortener contains:

| Short code | Status   | Clicks |
| ---------- | -------- | ------ |
| abc123     | active   | 500    |
| xyz456     | inactive | 20     |
| pqr789     | active   | 1200   |
| lmn321     | active   | 50     |

If the client wants only active URLs, it should not retrieve everything and filter it in the frontend.

It should request:

```
GET /api/v1/urls?status=active
```

The backend translates the filter into a database condition.

```
SELECT *
FROM urls
WHERE status = 'active';
```

## 2.2 Multiple filters
You can support multiple query parameters:

```
GET /api/v1/urls?status=active&min_clicks=100&max_clicks=1000
```

SQL:

```
SELECT *
FROM urls
WHERE status = $1
  AND clicks >= $2
  AND clicks <= $3;
```

Possible filters for a URL shortener:

- `status`: active or inactive.
- `created_after`: creation date lower bound.
- `created_before`: creation date upper bound.
- `min_clicks`: minimum click count.
- `max_clicks`: maximum click count.
- `domain`: original URL domain.

## 2.3 Implementing filtering in Go
A clean approach is to define a filter structure.

```
type URLFilter struct {
    Status       string
    MinClicks    int
    MaxClicks    int
}
```

Parse and validate the request:

```
func parseURLFilter(r *http.Request) (URLFilter, error) {
    q := r.URL.Query()

    filter := URLFilter{
        Status: "all",
    }

    if status := q.Get("status"); status != "" {
        if status != "active" && status != "inactive" {
            return filter, errors.New("invalid status")
        }
        filter.Status = status
    }

    if v := q.Get("min_clicks"); v != "" {
        n, err := strconv.Atoi(v)
        if err != nil || n < 0 {
            return filter, errors.New("invalid min_clicks")
        }
        filter.MinClicks = n
    }

    if v := q.Get("max_clicks"); v != "" {
        n, err := strconv.Atoi(v)
        if err != nil || n < 0 {
            return filter, errors.New("invalid max_clicks")
        }
        filter.MaxClicks = n
    }

    if filter.MaxClicks > 0 &&
        filter.MaxClicks < filter.MinClicks {
        return filter, errors.New("max_clicks must be >= min_clicks")
    }

    return filter, nil
}
```

Your repository layer receives the filter and constructs the database query.

**Important:** Never directly concatenate user-supplied values into SQL.

Unsafe:

```
query := "SELECT * FROM urls WHERE status = '" +
    status + "'"
```

Safe:

```
rows, err := db.QueryContext(
    ctx,
    `SELECT * FROM urls WHERE status = $1`,
    status,
)
```

For optional filters, use parameterized query construction or a query builder. Only SQL fragments selected from a fixed allowlist should be interpolated into the query.

# 3. Sorting
## 3.1 What is sorting?
Sorting determines the order in which records are returned.

Example:

```
GET /api/v1/urls?sort=created_at&order=desc
```

This means:

- Sort records using `created_at`.
- Return newest records first.

SQL:

```
SELECT *
FROM urls
ORDER BY created_at DESC;
```

Other examples:

```
GET /api/v1/urls?sort=clicks&order=desc
GET /api/v1/urls?sort=created_at&order=asc
```

## 3.2 Why sorting needs special attention
Unlike ordinary values, SQL column names and sort directions generally cannot be passed as query parameters.

This will not work as intended:

```
SELECT *
FROM urls
ORDER BY $1 $2;
```

You cannot parameterize a column identifier or `ASC`/`DESC` in that manner.

You need an allowlist.

### Go implementation
```
func parseSort(r *http.Request) (string, string, error) {
    q := r.URL.Query()

    sortBy := q.Get("sort")
    order := q.Get("order")

    allowedColumns := map[string]bool{
        "created_at": true,
        "clicks":     true,
        "short_code": true,
    }

    if sortBy == "" {
        sortBy = "created_at"
    }

    if !allowedColumns[sortBy] {
        return "", "", errors.New("invalid sort field")
    }

    if order == "" {
        order = "desc"
    }

    if order != "asc" && order != "desc" {
        return "", "", errors.New("invalid sort order")
    }

    return sortBy, order, nil
}
```

Then construct the SQL using validated values:

```
query := fmt.Sprintf(`
    SELECT id, short_code, clicks, created_at
    FROM urls
    ORDER BY %s %s, id DESC
    LIMIT $1 OFFSET $2
`, sortBy, strings.ToUpper(order))
```

This is safe only because `sortBy` and `order` have been restricted to known values. All actual data values should still use SQL parameters.

## 3.3 Combine pagination, filtering and sorting
A real list endpoint usually supports all three.

```
GET /api/v1/urls?status=active&sort=clicks&order=desc&limit=20&offset=0
```

Execution pipeline:

**HTTP Request**

Query parameters

**Parse & Validate**

Check types, ranges and allowed values

**Build Query**

Filters + ORDER BY + LIMIT/OFFSET

**Repository / Database**

Execute parameterized SQL

**JSON Response**

Data + pagination metadata

A useful response format:

```
{
  "data": [
    {
      "id": 101,
      "short_code": "abc123",
      "clicks": 1200
    }
  ],
  "pagination": {
    "limit": 20,
    "offset": 0,
    "total": 150,
    "has_more": true
  }
}
```

For cursor pagination, return `next_cursor` instead of relying on `offset`.

**Production considerations:**

- Add indexes for frequently filtered and sorted columns.
- Always use deterministic sorting, usually with a unique tie-breaker.
- Avoid unbounded page sizes.
- Consider the cost of `COUNT(*)` when returning total records.

# 4. Rate Limiting
## 4.1 What is rate limiting?
Rate limiting controls how many requests a client can make within a specific time period.

For example:

> A client can make a maximum of 100 requests per minute.

If the client exceeds the limit, the server rejects additional requests temporarily.

```
GET /api/v1/urls
```

**Example: 5 requests per minute**

Req 1

Req 2

Req 3

Req 4

Req 5

Req 6

The sixth request is rejected until capacity becomes available.

Rate limiting helps prevent:

- Abuse and automated attacks.
- Brute-force login attempts.
- Excessive API usage.
- Resource exhaustion.
- One client monopolizing server resources.

It is not a complete DDoS defence. Large-scale traffic attacks often need protection at the CDN, load balancer, firewall, or network layer too.

## 4.2 How does rate limiting work?
A rate limiter tracks request activity for a particular identity.

That identity could be:

- IP address.
- Authenticated user ID.
- API key.
- Organization or tenant ID.
- A combination of these.

For example:

| Client             | Limit                 |
| ------------------ | --------------------- |
| Anonymous user     | 30 requests/minute    |
| Authenticated user | 100 requests/minute   |
| Premium API client | 1,000 requests/minute |

A typical request flow:

Incoming HTTP request

Identify client

**Rate limiter**

Check request count / available tokens

**Allowed**

Continue to handler

**Rejected**

Return HTTP 429

## 4.3 Common rate-limiting algorithms
There are several ways to implement rate limiting.

**1. Fixed Window Counter**

Divide time into fixed intervals and count requests within each interval.

Example: 100 requests per minute.

- 10:00:00–10:00:59 → 100 requests.
- 10:01:00–10:01:59 → counter resets.

Problem: Boundary bursts.

A client could make 100 requests at 10:00:59 and another 100 at 10:01:00.

That means 200 requests can arrive within approximately two seconds.

**2. Sliding Window Log**

Store the timestamp of each request.

For every incoming request:

1. Remove timestamps older than the permitted time window.
2. Count the remaining timestamps.
3. Reject if the count exceeds the limit.
4. Otherwise, record the new timestamp.

It is accurate but can consume significant memory.

**3. Sliding Window Counter**

Combines the current and previous fixed-window counters using a weighted estimate.

It reduces boundary problems without storing every request timestamp.

**4. Token Bucket**

A bucket stores tokens. Each request consumes one token.

- Tokens are added at a configured refill rate.
- Requests are allowed while tokens are available.
- Requests are rejected when the bucket is empty.
- The bucket has a maximum capacity, allowing controlled bursts.

**Token bucket example**

# 8 / 10
8 tokens available

Each accepted request consumes one token. Tokens refill over time up to the bucket capacity.

Token Bucket is a useful general-purpose algorithm for API rate limiting.

## 4.4 Implementing rate limiting in Go
Go's standard library includes `golang.org/x/time/rate`, which implements a token-bucket rate limiter.

Install:

```
go get golang.org/x/time/rate
```

Create a simple global limiter:

```
var limiter = rate.NewLimiter(
    rate.Limit(5), // 5 tokens per second
    10,            // maximum burst of 10
)
```

Middleware:

```
func rateLimitMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        if !limiter.Allow() {
            w.Header().Set("Retry-After", "1")

            http.Error(
                w,
                "rate limit exceeded",
                http.StatusTooManyRequests,
            )
            return
        }

        next.ServeHTTP(w, r)
    })
}
```

Register it:

```
mux := http.NewServeMux()

mux.HandleFunc("GET /api/v1/urls", listURLs)

handler := rateLimitMiddleware(mux)
```

The `Allow()` method checks whether a token is available immediately. It does not wait for one to refill.

A 429 response means the client has exceeded a rate limit.

```
HTTP/1.1 429 Too Many Requests
Retry-After: 1
Content-Type: text/plain
```

### Important: Global vs per-client rate limiting
The example above has one global limiter.

That means all clients share the same 5 requests-per-second allowance. It is useful for demonstrating the algorithm, but usually not sufficient for a public API.

A production design generally needs a separate limiter for each client identity:

```
user_101  → 100 requests/minute
user_102  → 100 requests/minute
user_103  → 100 requests/minute
```

For a single Go server, you can maintain a map of limiters protected by a mutex.

For multiple server instances, an in-memory map is insufficient because each instance would maintain a different counter. Use a shared store such as Redis, often with an atomic Lua script or another atomic operation.

**Production considerations:**

- Avoid trusting arbitrary `X-Forwarded-For` headers. Only trust forwarding headers set by your known reverse proxy.
- Apply stricter limits to login, signup, password-reset and OTP endpoints.
- Expire inactive per-client limiter entries to prevent unbounded memory growth.
- Use different quotas for different users or API plans.
- Return `429` and, where useful, `Retry-After`.
- Consider both per-user and global limits.

# 5. CORS (Cross-Origin Resource Sharing)
## 5.1 First understand the same-origin policy
Browsers enforce a security mechanism called the Same-Origin Policy.

An origin consists of three components:

\\[ Origin = Scheme + Host + Port \\]

For example:

```
http://localhost:3000
http://localhost:8080
```

These are different origins because their ports differ.

Likewise:

```
https://example.com
http://example.com
```

These are different origins because their schemes differ.

Suppose:

- Frontend: `http://localhost:3000`
- Backend: `http://localhost:8080`

Your frontend makes a request:

```
fetch("http://localhost:8080/api/v1/urls");
```

The browser checks whether the backend permits the frontend's origin.

If permission is not granted, the browser prevents frontend JavaScript from accessing the response.

This is where CORS comes in.

## 5.2 What is CORS?
CORS stands for Cross-Origin Resource Sharing.

It is a browser-enforced mechanism that allows a server to specify which origins may access its responses.

The server communicates its CORS policy through HTTP response headers.

For example:

```
Access-Control-Allow-Origin: http://localhost:3000
```

This tells the browser that the specified origin is allowed to access the response.

**Important:** CORS is not authentication or authorization. It does not prevent non-browser clients such as `curl`, Postman or another backend from sending requests.

## 5.3 Simple CORS request
Frontend:

```
fetch("http://localhost:8080/api/v1/urls");
```

Browser sends:

```
GET /api/v1/urls HTTP/1.1
Host: localhost:8080
Origin: http://localhost:3000
```

Server responds:

```
HTTP/1.1 200 OK
Access-Control-Allow-Origin: http://localhost:3000
Content-Type: application/json
```

The browser checks the `Access-Control-Allow-Origin` header before making the response available to frontend JavaScript.

## 5.4 Preflight requests
Not all cross-origin requests are sent directly.

For certain requests, the browser first sends an `OPTIONS` request called a preflight request.

This commonly happens when:

- Using methods such as `PUT`, `PATCH` or `DELETE`.
- Sending non-safelisted request headers, such as `Authorization`.
- Sending certain non-safelisted content types, such as `application/json`.

Example frontend request:

```
fetch("http://localhost:8080/api/v1/urls", {
    method: "POST",
    headers: {
        "Content-Type": "application/json",
        "Authorization": "Bearer token"
    },
    body: JSON.stringify({
        original_url: "https://example.com"
    })
});
```

Before sending the actual POST, the browser may send:

```
OPTIONS /api/v1/urls HTTP/1.1
Origin: http://localhost:3000
Access-Control-Request-Method: POST
Access-Control-Request-Headers: authorization,content-type
```

The server must respond with permission:

```
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: http://localhost:3000
Access-Control-Allow-Methods: GET, POST, PATCH, DELETE, OPTIONS
Access-Control-Allow-Headers: Authorization, Content-Type
Access-Control-Max-Age: 600
```

After receiving a valid preflight response, the browser can send the actual POST request.

**CORS preflight flow**

**Browser / Frontend**

Wants to send POST with Authorization

**OPTIONS preflight**

Asks server which methods and headers are allowed

**Server permission response**

Allow-Origin, Allow-Methods, Allow-Headers

**Actual POST request**

Sent after successful preflight

## 5.5 Important CORS headers
| Header                             | Purpose                                          |
| ---------------------------------- | ------------------------------------------------ |
| `Access-Control-Allow-Origin`      | Allowed origin                                   |
| `Access-Control-Allow-Methods`     | Allowed HTTP methods                             |
| `Access-Control-Allow-Headers`     | Allowed request headers                          |
| `Access-Control-Expose-Headers`    | Response headers readable by frontend JavaScript |
| `Access-Control-Allow-Credentials` | Allows credentials in cross-origin requests      |
| `Access-Control-Max-Age`           | How long preflight permission can be cached      |

### CORS with credentials
Suppose your backend uses cookie-based authentication.

Frontend:

```
fetch("http://localhost:8080/api/v1/profile", {
    credentials: "include"
});
```

The backend needs:

```
Access-Control-Allow-Origin: http://localhost:3000
Access-Control-Allow-Credentials: true
```

You cannot use this combination:

```
Access-Control-Allow-Origin: *
Access-Control-Allow-Credentials: true
```

Credentialed CORS requires an explicit allowed origin, not `*`.

Cookie attributes, including `SameSite` and `Secure`, also affect whether the browser sends the cookie. CORS permission alone does not override cookie restrictions.

## 5.6 Implementing CORS in Go
A basic middleware:

```
func corsMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(
        w http.ResponseWriter,
        r *http.Request,
    ) {
        origin := r.Header.Get("Origin")

        allowedOrigins := map[string]bool{
            "http://localhost:3000": true,
        }

        if allowedOrigins[origin] {
            w.Header().Set(
                "Access-Control-Allow-Origin",
                origin,
            )

            w.Header().Add("Vary", "Origin")
        }

        w.Header().Set(
            "Access-Control-Allow-Methods",
            "GET, POST, PATCH, DELETE, OPTIONS",
        )

        w.Header().Set(
            "Access-Control-Allow-Headers",
            "Authorization, Content-Type",
        )

        if r.Method == http.MethodOptions {
            w.WriteHeader(http.StatusNoContent)
            return
        }

        next.ServeHTTP(w, r)
    })
}
```

Register it:

```
handler := corsMiddleware(mux)
```

This is a teaching example. A production implementation should:

- Validate the origin against an explicit allowlist.
- Avoid granting access to untrusted origins.
- Handle preflight requests carefully, including requested methods and headers.
- Set `Vary: Origin` when responses vary by origin.
- Add `Access-Control-Allow-Credentials: true` only when credentials are intentionally supported.
- Ensure actual requests are still authenticated and authorized.

**CORS is a browser access policy, not a security boundary for your API.** Never rely on CORS to protect sensitive endpoints.

# 6. API Versioning
## 6.1 What is API versioning?
API versioning allows you to evolve an API without breaking existing clients.

Suppose you initially provide this endpoint:

```
GET /api/v1/users/101
```

The response is:

```
{
  "id": 101,
  "name": "Ankush"
}
```

Later, you redesign the API and change its response format:

```
{
  "user": {
    "user_id": 101,
    "full_name": "Ankush"
  }
}
```

Existing frontend applications may depend on the old response structure.

Changing the response directly could break them.

Instead, introduce a new API version:

```
GET /api/v1/users/101
GET /api/v2/users/101
```

Both versions can coexist.

## 6.2 Common API versioning strategies
**1. URI path versioning**

```
/api/v1/users
/api/v2/users
```

Advantages:

- Easy to understand.
- Easy to test.
- Easy to route.
- Commonly used in REST APIs.

**2. Query parameter versioning**

```
/api/users?version=1
/api/users?version=2
```

Advantages:

\- Version is explicit in query parameters.

Disadvantages:

- Can make routing and caching less straightforward.
- Less common for public REST APIs.

**3. Custom header versioning**

```
GET /api/users
X-API-Version: 2
```

Advantages:

\- Keeps the URL clean.

Disadvantages:

- Less visible when manually testing endpoints.
- Requires header-based routing and cache considerations.

**4. Media type versioning**

```
Accept: application/vnd.example.v2+json
```

This uses content negotiation to select a representation.

It is useful in some API designs but adds complexity.

### Comparison
| Strategy   | Example                       | Complexity |
| ---------- | ----------------------------- | ---------- |
| URI        | `/api/v1/users`               | Low        |
| Query      | `?version=1`                  | Low        |
| Header     | `X-API-Version: 1`            | Medium     |
| Media type | `application/vnd.api.v1+json` | High       |

For your Go backend projects, URI versioning is a sensible default.

## 6.3 Implementing API versioning in Go
Go's `ServeMux` supports method and path patterns.

```
func main() {
    mux := http.NewServeMux()

    mux.HandleFunc(
        "GET /api/v1/users/{id}",
        getUserV1,
    )

    mux.HandleFunc(
        "GET /api/v2/users/{id}",
        getUserV2,
    )

    http.ListenAndServe(":8080", mux)
}
```

Version 1 handler:

```
func getUserV1(
    w http.ResponseWriter,
    r *http.Request,
) {
    response := map[string]any{
        "id":   r.PathValue("id"),
        "name": "Ankush",
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(response)
}
```

Version 2 handler:

```
func getUserV2(
    w http.ResponseWriter,
    r *http.Request,
) {
    response := map[string]any{
        "user": map[string]any{
            "user_id":   r.PathValue("id"),
            "full_name": "Ankush",
        },
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(response)
}
```

In a real application, avoid duplicating business logic between versions.

Use separate HTTP handlers and response DTOs, but share the underlying service layer:

```
                 HTTP Request
                      |
              API Version Router
                 /         \
              v1 Handler  v2 Handler
                 \         /
                  Service Layer
                       |
                  Repository
                       |
                    Database
```

This keeps version-specific response formats separate from business logic.

## 6.4 When should you create a new version?
Not every API change requires a new version.

| Change                                          | New major version usually needed? |
| ----------------------------------------------- | --------------------------------- |
| Add an optional response field                  | No                                |
| Add a new endpoint                              | No                                |
| Add an optional query parameter                 | No                                |
| Rename an existing field                        | Yes                               |
| Remove an existing field                        | Yes                               |
| Change field type                               | Yes                               |
| Change existing endpoint semantics incompatibly | Yes                               |

These are compatibility guidelines, not absolute rules. A change is breaking if it violates the expectations of existing clients.

## 6.5 API deprecation
Eventually, you may want to stop supporting an older API version.

A sensible process:

1. Announce that v1 will be deprecated.
2. Document the migration path to v2.
3. Give clients a reasonable migration period.
4. Monitor v1 usage.
5. Communicate the retirement date.
6. Remove v1 after the announced period.

You can communicate deprecation using headers such as:

```
Deprecation: true
Sunset: Sat, 30 Jan 2027 00:00:00 GMT
```

The `Sunset` header communicates when a resource is expected to become unavailable. The date above is only an example.

# 7. How these concepts work together
A production list endpoint for your URL shortener could look like this:

```
GET /api/v1/urls?status=active&sort=clicks&order=desc&limit=20&offset=0
Authorization: Bearer <token>
Origin: https://app.example.com
```

The backend processes it approximately as follows:

**Incoming HTTP request**

**CORS middleware**

Check browser origin and preflight policy

**Request ID + Logging + Recovery**

**Rate limiting**

Check user/API key quota

**Authentication + Authorization**

Verify identity and resource access

**Version-specific Handler**

Parse and validate query parameters

**Service → Repository**

Apply filters, sorting and pagination

**JSON Response**

This is an illustrative flow. Actual middleware ordering depends on your application; for example, CORS must handle preflight requests before authentication rejects them.

# 8. What you should implement and practise
For your Go backend preparation, I recommend this order:

| Topic          | Practical implementation        |
| -------------- | ------------------------------- |
| Pagination     | Offset and cursor pagination    |
| Filtering      | Multiple optional query filters |
| Sorting        | Allowlisted sort fields         |
| Rate limiting  | Token bucket middleware         |
| CORS           | Allowlisted frontend origins    |
| API versioning | Separate v1 and v2 handlers     |

## Practical assignment: Build a complete URL listing API
Build this endpoint in your URL shortener:

```
GET /api/v1/urls
```

It should support:

```
GET /api/v1/urls?limit=20&offset=0

GET /api/v1/urls?status=active

GET /api/v1/urls?sort=clicks&order=desc

GET /api/v1/urls?status=active&sort=clicks&order=desc&limit=20

GET /api/v1/urls?created_after=2026-01-01&limit=20
```

Requirements:

- Validate all query parameters.
- Set a maximum page size.
- Use parameterized SQL.
- Use deterministic sorting.
- Return pagination metadata.
- Add token-bucket rate limiting.
- Configure CORS for your frontend.
- Implement `/api/v2/urls` with a different response DTO.
- Write unit tests for validation and middleware.
- Write integration tests against PostgreSQL.

## 9. Official documentation
Use these as your primary references:

1. [Go net/http](https://pkg.go.dev/net/http?utm_source=chatgpt.com) — HTTP server, handlers and middleware.
2. [Go rate package](https://pkg.go.dev/golang.org/x/time/rate?utm_source=chatgpt.com) — Token-bucket rate limiting.
3. [MDN CORS guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS?utm_source=chatgpt.com) — CORS and preflight requests.
4. [HTTP 429 Too Many Requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/429?utm_source=chatgpt.com) — Rate-limit response semantics.
5. [PostgreSQL LIMIT and OFFSET](https://www.postgresql.org/docs/current/queries-limit.html?utm_source=chatgpt.com) — Database pagination.
