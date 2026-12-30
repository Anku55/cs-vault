# URL Shortener — Notes After Phase 9

## Phase 10 — Health Checks and Readiness

### What we implemented

Created `internal/handler/health.go`.

Implemented:
- `DBPinger` interface.
- `HealthHandler` struct.
- `NewHealthHandler()`.
- `Health()` endpoint.
- `Ready()` endpoint.

### Health endpoint

`GET /health`

- Returns HTTP 200.
- Does not check database connectivity.
- Used to verify that the application process is alive.

### Readiness endpoint

`GET /ready`

- Checks database connectivity using `Ping()`.
- Uses `context.WithTimeout()` with a 2-second timeout.
- Returns HTTP 200 if database is available.
- Returns HTTP 503 if database is unavailable.
- Returns HTTP 405 for unsupported methods.

### Important engineering decision

Liveness and readiness are different.

- Liveness: Is the application running?
- Readiness: Can the application currently serve requests?

We should not make liveness dependent on PostgreSQL availability.

### Tests implemented

In `internal/handler/health_test.go`:

- `TestHealth_GET`
- `TestHealth_NonGET`
- `TestReady_DBAvailable`
- `TestReady_DBUnavailable`
- `TestReady_NonGET`
- `TestReady_ContextCancelled`
- `TestReady_PingTimeout`
- `TestHealth_DoesNotPingDatabase`
- `TestReady_PingsDatabase`

Created a fake DB pinger to simulate database failures, cancellation and timeouts.

### What to practice

- Context cancellation.
- Context deadlines.
- Interfaces for dependency injection.
- HTTP health checks.
- Unit testing with fake dependencies.
- Difference between liveness and readiness.

---

## Phase 11 — HTTP API Hardening

Objective: Make the API more robust against invalid requests, oversized payloads and unexpected input.

### Phase 11.1 — Request Body Size Limits

File: `internal/handler/url.go`

Implemented:

```go
const maxRequestBodySize = 1 << 20 // 1 MiB
```

Used:

```go
http.MaxBytesReader(w, r.Body, maxRequestBodySize)
```

Why:
- Prevent excessively large request bodies.
- Reduce unnecessary memory consumption.
- Protect the server against oversized payloads.

Used `errors.As()` to identify `*http.MaxBytesError`.

Responses:
- Oversized body: HTTP 413.
- Other decoding errors: HTTP 400.

Tests:
- `TestShorten_RequestBodyTooLarge`
- `TestShorten_RequestBodyWithinLimit`

Important boundary:
- Exactly 1 MiB is accepted.
- More than 1 MiB is rejected.

Practice:
- `io.Reader`.
- `http.MaxBytesReader`.
- Error wrapping.
- Boundary testing.

### Phase 11.2 — Strict JSON Decoding

Used:

```go
decoder := json.NewDecoder(r.Body)
```

Implemented a second Decode call after decoding the request.

```go
err = decoder.Decode(&struct{}{})

if err != io.EOF {
    // Reject additional JSON values or invalid trailing content.
}
```

Why:
- A request should contain exactly one JSON object.
- Prevent multiple JSON values from being silently accepted.
- Allow trailing whitespace because the decoder returns EOF after whitespace.

Example rejected:

```json
{"url":"https://example.com"}
{"url":"https://another.com"}
```

Test:
- `TestShorten_MultipleJSONValues`

Practice:
- `json.Decoder`.
- Difference between `json.Unmarshal()` and `json.Decoder`.
- EOF handling.
- JSON parsing errors.

### Phase 11.3 — Reject Unknown JSON Fields

Implemented:

```go
decoder.DisallowUnknownFields()
```

Why:

The API should reject fields that are not part of its request structure.

Example:

```json
{
    "url": "https://example.com",
    "admin": true
}
```

The `admin` field is not part of `ShortenRequest`, so the request is rejected.

Test:
- `TestShorten_UnknownJSONField`

Important concept:

Strict decoding protects the API contract and prevents silently ignored input.

Practice:
- Struct tags.
- JSON decoding.
- Input validation.
- API contract design.

### Phase 11.4 — Strengthen URL Validation

File: `internal/service/url.go`

Implemented `validateURL()`.

Concepts used:
- `net/url`.
- URL parsing.
- Scheme validation.
- Host validation.
- Port validation.
- Error wrapping.
- `strconv.Atoi()`.

Validation requirements:

- Only HTTP and HTTPS schemes.
- URL must contain a host.
- Malformed URLs rejected.
- Invalid ports rejected.
- Port cannot exceed 65535.

Domain error:

```go
domain.ErrInvalidURL
```

Errors are wrapped so the handler can identify them using:

```go
errors.Is(err, domain.ErrInvalidURL)
```

Tests added:
- `TestShortenURLMalformedURL`
- `TestShortenURLMissingScheme`
- `TestShortenURLUppercaseScheme`
- `TestShortenURLMissingHost`
- `TestShortenURLInvalidPort`
- `TestShortenURLPortOutOfRange`

Existing invalid URL test was also updated to verify the domain error.

Important engineering decision:

URL validation belongs in the service layer because it is business-level validation, not HTTP response formatting.

Practice:
- `net/url`.
- `url.Parse()`.
- `errors.Is()`.
- Error wrapping with `%w`.
- Port validation.
- IPv4 and IPv6 URL cases.

### Phase 11.5 — Standardized API Errors

Objective: Stop returning inconsistent plain-text errors and standardize API responses.

Created these response structures in `internal/handler/url.go`:

```go
type APIError struct {
    Code    string `json:"code"`
    Message string `json:"message"`
}

type ErrorResponse struct {
    Error APIError `json:"error"`
}
```

Example response:

```json
{
    "error": {
        "code": "INVALID_URL",
        "message": "The provided URL is invalid"
    }
}
```

Created centralized helper:

```go
writeError(
    w,
    status,
    code,
    message,
)
```

The helper:
- Creates the JSON error response.
- Sets `Content-Type: application/json`.
- Writes the HTTP status.
- Encodes the response.

### Why error structures are in handler

Domain layer:
- Contains business errors.
- Does not depend on HTTP.
- Examples: `ErrInvalidURL`, `ErrURLNotFound`, `ErrCodeAlreadyExists`.

Handler layer:
- Converts domain errors into HTTP status codes.
- Defines JSON response structures.
- Handles HTTP-specific error formatting.

This maintains separation of responsibilities.

### Shorten handler errors

| Situation | Status | Code |
|---|---:|---|
| Wrong method | 405 | METHOD_NOT_ALLOWED |
| Invalid request | 400 | INVALID_REQUEST |
| Invalid URL | 400 | INVALID_URL |
| Oversized body | 413 | REQUEST_BODY_TOO_LARGE |
| Internal error | 500 | INTERNAL_ERROR |

### Redirect handler errors

| Situation | Status | Code |
|---|---:|---|
| Wrong method | 405 | METHOD_NOT_ALLOWED |
| URL not found | 404 | URL_NOT_FOUND |
| Internal error | 500 | INTERNAL_ERROR |

### Health handler errors

| Situation | Status | Code |
|---|---:|---|
| Wrong method | 405 | METHOD_NOT_ALLOWED |
| Database unavailable | 503 | SERVICE_UNAVAILABLE |

Health and readiness handlers were updated to use the same `writeError()` helper.

### Important engineering decision

Never expose internal database errors to API clients.

Internal errors are logged using the existing structured logger and request context.

Clients receive a generic error message instead.

### Tests strengthened

In `internal/handler/url_test.go`:

- `TestShortenInvalidURL`
- `TestRedirectNotFound`
- `TestShortenInternalServerError`
- `TestRedirectInternalServerError`
- `TestRedirectMethodNotAllowed`
- `TestShortenMethodNotAllowed`
- `TestShorten_MultipleJSONValues`
- `TestShorten_RequestBodyTooLarge`
- `TestShorten_UnknownJSONField`
- `TestShorten_MalformedJSON`

In `internal/handler/health_test.go`:

- Updated non-GET tests.
- Updated database unavailable test.
- Updated context cancellation test.
- Updated ping timeout test.

Created `assertAPIErrorResponse()` to verify:
- HTTP status.
- Content-Type.
- JSON structure.
- Error code.
- Error message.

### Additional audit

Ran:

```powershell
Get-ChildItem internal/handler -Recurse -Filter *.go |
    Select-String -Pattern 'http\.Error'
```

No matches.

This confirmed there were no remaining `http.Error()` calls inside `internal/handler`.

### What to practice

- JSON response design.
- HTTP status codes.
- Error translation.
- `errors.Is()` and `errors.As()`.
- Structured logging.
- Avoiding information leakage.
- Reusable test helpers.
- Testing exact API contracts.

---

## Phase 11.6 — Rate Limiting (Not Implemented Yet)

We discussed learning rate limiting before implementation.

Objective:
Protect the API from excessive requests and resource abuse.

Topics to learn:

1. Rate limiting fundamentals.
2. Fixed Window Counter.
3. Sliding Window.
4. Token Bucket.
5. Leaky Bucket.
6. `sync.Mutex`.
7. Race conditions.
8. Concurrent access.
9. HTTP middleware.
10. HTTP 429.
11. Retry-After header.
12. Client identification.
13. RemoteAddr.
14. Reverse proxies.
15. X-Forwarded-For.

Initial engineering decisions:

- Use an in-memory token bucket.
- Make it concurrency-safe.
- Implement rate limiting as middleware.
- Return HTTP 429 when requests exceed the limit.
- Use the existing standardized JSON error format.
- Avoid Redis for the initial single-instance implementation.

Learning assignment discussed:

- Understand why fixed-window counters permit bursts at window boundaries.
- Understand token refill.
- Understand what happens when a bucket is empty.
- Understand why mutexes are needed.
- Understand why forwarded IP headers cannot automatically be trusted.
- Understand why rate limiting should happen before expensive business logic.

Status: Learning pending. No rate limiter implementation yet.

---

## Other Remaining Work Discussed

### Phase 11.7 — HTTP Security Review

Not implemented yet.

Discussed areas:
- Redirect security.
- Open redirect considerations.
- HTTP method restrictions.
- Client IP handling.
- Reverse proxy trust.
- Information leakage.
- Security-related edge cases.

### Phase 11.8 — Negative and Boundary Testing

Not fully completed.

Areas discussed:
- Empty body.
- Missing URL.
- Incorrect JSON types.
- Malformed JSON.
- Invalid URL cases.
- Empty short code.
- Invalid methods.
- Request-size boundaries.
- Rate-limit boundaries.

### Phase 11.9 — Final Verification

Full project verification was completed for the Phase 11.5 changes.

Commands:

```powershell
gofmt -w .
go test ./...
go vet ./...
gofmt -l .
```

All passed.

Also reviewed:
- Git status.
- Git diff.
- Changed files.
- Remaining `http.Error()` calls in handlers.

The user confirmed the Phase 11.5 work was committed and pushed.

---

## Important Learning Points From These Phases

1. HTTP handler should not contain business validation logic.
2. Service layer should not depend on HTTP status codes.
3. Domain errors should be translated into transport-specific errors.
4. Request bodies should have size limits.
5. JSON decoders should enforce the API contract.
6. Context cancellation must propagate through dependencies.
7. Liveness and readiness serve different purposes.
8. Internal errors should be logged, not exposed to clients.
9. Reusable test helpers reduce duplicate assertions.
10. Boundary testing is important for HTTP APIs.

## Current Position

Phase 9: Previously completed and documented.

Phase 10: Health checks and readiness completed.

Phase 11:
- 11.1 Request body limits — completed.
- 11.2 Strict JSON decoding — completed.
- 11.3 Unknown field rejection — completed.
- 11.4 URL validation — completed.
- 11.5 Standardized API errors — completed and pushed.
- 11.6 Rate limiting — learning pending.
- 11.7 HTTP security review — pending.
- 11.8 Negative and boundary testing — pending.
- 11.9 Final HTTP hardening review — pending.

**Next action:** Study rate limiting concepts independently, then implement the token bucket with incremental mentorship.

Do not start Redis caching or other future features until the HTTP hardening phase is properly closed.