# **Go + PostgreSQL Integration — Complete Learning Notes**

Project: pgx-demo | Database: PostgreSQL 18.6 | Driver: pgx v5.13.0 | Language: Go

These notes document the entire setup process, including what we installed, why we installed it, how the components communicate, the mistakes encountered, how we debugged them, and what you should remember when building future backend projects.

The objective was not simply to establish a database connection. It was to understand the infrastructure and configuration behind a Go backend application.

# **Part 1. What were we trying to build?**

We wanted to establish communication between a Go application and a PostgreSQL database.

Our demo project:

```plaintext
pgx-demo/
│
├── main.go
├── go.mod
└── go.sum
```

Our architecture:

**Go Application**

main.go

**pgxpool**

Connection pool and database communication

**PostgreSQL Server**

Port 5432

**demo_db**

Our application database

### **Why did we use a separate demo project?**

We deliberately avoided integrating PostgreSQL directly into your URL Shortener.

Reasons:

1. We can experiment without breaking an existing project.
2. We can understand database connectivity independently.
3. We can test connection failures without affecting business logic.
4. We can later reuse these concepts in the URL Shortener, Job Queue and other backend projects.

**Engineering principle:** Learn infrastructure components independently before integrating them into a larger application.

# **Part 2. PostgreSQL installation and verification**

## **1. What is PostgreSQL?**

PostgreSQL is an open-source relational database management system (RDBMS).

It stores structured information in tables and allows applications to interact with that information using SQL.

For example:

| id | short_code | original_url                                                      |
| -- | ---------- | ----------------------------------------------------------------- |
| 1  | abc123     | [https://example.com](https://example.com?utm_source=chatgpt.com) |
| 2  | xyz789     | [https://google.com](https://google.com?utm_source=chatgpt.com)   |

Our Go application will eventually perform operations such as:

- INSERT
- SELECT
- UPDATE
- DELETE

But before executing queries, we need a running PostgreSQL server.

## **2. Checking PostgreSQL installation**

We initially checked:

```powershell
psql --version
```

Initially, PowerShell returned:

```plaintext
psql : The term 'psql' is not recognized...
```

This did not mean PostgreSQL was absent.

It meant Windows could not locate the `psql.exe` executable using its PATH environment variable.

We verified the executable directly:

```powershell
Test-Path "C:\Program Files\PostgreSQL\18\bin\psql.exe"
```

Output:

```plaintext
True
```

Then:

```powershell
& "C:\Program Files\PostgreSQL\18\bin\psql.exe" --version
```

Output:

```plaintext
psql (PostgreSQL) 18.6
```

### **What is psql?**

`psql` is PostgreSQL's command-line client.

It allows you to communicate with a PostgreSQL server and execute SQL statements.

It is not the database server itself.

| Component         | Responsibility                                |
| ----------------- | --------------------------------------------- |
| PostgreSQL server | Stores and processes database information     |
| psql              | Command-line client                           |
| pgAdmin           | Graphical database management tool            |
| Go application    | Application that communicates with PostgreSQL |

## **3. Understanding PATH**

PATH is an environment variable maintained by Windows.

It contains directories where Windows searches for executable programs when you enter commands.

Our PostgreSQL executable was located at:

```plaintext
C:\Program Files\PostgreSQL\18\bin\psql.exe
```

We added its containing directory to:

```plaintext
System Variables → Path
```

The directory was:

```plaintext
C:\Program Files\PostgreSQL\18\bin
```

After opening a fresh PowerShell terminal:

```powershell
psql --version
```

It worked:

```plaintext
psql (PostgreSQL) 18.6
```

### **User PATH vs System PATH**

| User PATH                               | System PATH                            |
| --------------------------------------- | -------------------------------------- |
| Applies to a particular Windows user    | Applies system-wide                    |
| Only affects that user's environment    | Available to all users                 |
| Suitable for personal development tools | Suitable for system-wide installations |

Both would have worked for this setup.

### **Mistake we made**

We initially tried executing a directory directly:

```powershell
C:\Program Files\PostgreSQL\18\bin
```

PowerShell interpreted `C:\Program` as a command because of the space in the directory name.

Correct ways to work with paths:

```powershell
Test-Path "C:\Program Files\PostgreSQL\18\bin"
```

Or execute a program using:

```powershell
& "C:\Program Files\PostgreSQL\18\bin\psql.exe" --version
```

**Remember:**

- Use quotes around paths containing spaces.
- Use `&` when executing a program through a quoted path in PowerShell.
- Add executable directories to PATH, not individual executable files.

## **4. Checking whether PostgreSQL is running**

We executed:

```powershell
Get-Service *postgres*
```

Output:

```plaintext
Status   Name
------   ----
Running  postgresql-x64-18
```

This confirmed that the PostgreSQL Windows service was running.

Understanding the distinction:

- Installed means PostgreSQL files exist on the system.
- Running means its server service is active.
- Accessible means a client can successfully communicate with it.

We also discussed checking the server port:

```powershell
Test-NetConnection localhost -Port 5432
```

Port `5432` is PostgreSQL's default TCP port.

# **Part 3. Connecting to PostgreSQL using psql**

After confirming installation and service status, we connected to PostgreSQL.

Command:

```powershell
psql -U postgres -h localhost -p 5432
```

Let's understand every argument.

| Argument       | Meaning                      |
| -------------- | ---------------------------- |
| `psql`         | Launch PostgreSQL client     |
| `-U postgres`  | Connect using postgres user  |
| `-h localhost` | Connect to the local machine |
| `-p 5432`      | Connect through port 5432    |

PostgreSQL prompted:

```plaintext
Password for user postgres:
```

### **Why couldn't we see the password while typing?**

Because password input is hidden for security.

You can type the password normally and press Enter.

No characters or asterisks are displayed.

After successful authentication:

```plaintext
psql (18.6)
Type "help" for help.

postgres=#
```

This was our first successful PostgreSQL client connection.

## **Understanding the PostgreSQL prompt**

```plaintext
postgres=#
```

- `postgres` indicates the currently selected database.
- `#` indicates a superuser session.

For a non-superuser, the prompt commonly ends in `>`.

# **Part 4. Creating our demo database**

PostgreSQL supports multiple databases within a server instance.

We created a separate database for our Go application.

Command:

```sql
CREATE DATABASE demo_db;
```

Output:

```plaintext
CREATE DATABASE
```

Then we switched to it:

```sql
\c demo_db
```

Output:

```plaintext
You are now connected to database "demo_db".
```

Our prompt changed:

```plaintext
demo_db=#
```

We could verify the selected database using:

```sql
SELECT current_database();
```

Expected:

```plaintext
 current_database
------------------
 demo_db
```

### **Important: SQL commands vs psql commands**

This is something you should remember.

| Command                    | Type              | Purpose                  |
| -------------------------- | ----------------- | ------------------------ |
| `CREATE DATABASE demo_db;` | SQL               | Creates database         |
| `SELECT version();`        | SQL               | Displays server version  |
| `\c demo_db`               | psql meta-command | Changes current database |
| `\l`                       | psql meta-command | Lists databases          |
| `\q`                       | psql meta-command | Exits psql               |

The commands beginning with `\` are psql-specific commands, not ordinary SQL statements.

### **Why did we create a separate database?**

Because we wanted an isolated environment for experimentation.

Our application will connect to:

```plaintext
demo_db
```

Instead of using PostgreSQL's default administrative database:

```plaintext
postgres
```

# **Part 5. Understanding database/sql and pgx**

Before implementation, we discussed two important Go database technologies.

## **1. database/sql**

`database/sql` is a standard-library package in Go.

It provides a common abstraction for working with relational databases.

It is not itself a PostgreSQL driver.

For example:

```go
import "database/sql"
```

To use PostgreSQL through this interface, you need a compatible driver.

One option is:

```go
_ "github.com/jackc/pgx/v5/stdlib"
```

Then you can use:

```go
db, err := sql.Open("pgx", connString)
```

## **2. pgx**

pgx is a PostgreSQL-specific driver and toolkit for Go.

It provides direct PostgreSQL APIs.

Import:

```go
import "github.com/jackc/pgx/v5"
```

For connection pooling, it provides:

```go
import "github.com/jackc/pgx/v5/pgxpool"
```

## **3. Comparison**

| Feature                      | database/sql                   | pgx         |
| ---------------------------- | ------------------------------ | ----------- |
| Provider                     | Go standard library            | Third-party |
| Database compatibility       | Multiple databases via drivers | PostgreSQL  |
| PostgreSQL-specific features | Driver-dependent               | Native      |
| Connection pooling           | `sql.DB`                       | `pgxpool`   |
| Transactions                 | Supported                      | Supported   |
| Context support              | Supported                      | Supported   |

### **Why did we choose pgxpool?**

Because our learning target is Go backend development with PostgreSQL.

`pgxpool` gives us:

- Native PostgreSQL integration.
- Connection pooling.
- Context-aware operations.
- Access to PostgreSQL-specific capabilities.

Neither `database/sql` nor pgx is universally better. Both are useful in production systems.

# **Part 6. Creating our Go project**

We already had the project initialized, so we did not repeat initialization.

Our project location:

```plaintext
E:\Go-Workspace\pgx-demo
```

We verified it using:

```powershell
go env GOMOD
```

Output:

```plaintext
E:\Go-Workspace\pgx-demo\go.mod
```

This confirmed that Go was detecting the correct module.

## **1. What is go.mod?**

`go.mod` is the Go module definition file.

It identifies your project and records its direct dependencies and module requirements.

## **2. Installing pgx**

We executed:

```powershell
go get github.com/jackc/pgx/v5
```

Our installed version:

```plaintext
github.com/jackc/pgx/v5 v5.13.0
```

We also executed:

```powershell
go get github.com/jackc/pgx/v5/pgxpool
```

Important clarification: `pgxpool` is part of the pgx v5 module. It is not a separate module that needs independent installation.

## **3. Understanding dependencies**

We ran:

```powershell
go list -m all
```

This displayed our module and its dependency graph.

Some dependencies included:

- `github.com/jackc/pgpassfile`
- `github.com/jackc/pgservicefile`
- `github.com/jackc/pgx/v5`
- `github.com/jackc/puddle/v2`
- `golang.org/x/text`

We also ran:

```powershell
go mod tidy
```

### **What does go mod tidy do?**

It:

1. Examines imports in your Go source code.
2. Adds missing module requirements.
3. Downloads dependencies when needed.
4. Removes unnecessary requirements.
5. Updates `go.mod` and `go.sum`.

It does not establish a database connection.

### **One mistake we encountered**

VS Code initially displayed an import error:

```plaintext
could not import github.com/jackc/pgx/v5/pgxpool
```

But this was resolved after checking module state and running dependency synchronization.

We verified the package:

```powershell
go list github.com/jackc/pgx/v5/pgxpool
```

Output:

```plaintext
github.com/jackc/pgx/v5/pgxpool
```

This confirmed that Go could resolve the package.

**Lesson:** When Go reports an import problem, inspect module configuration and dependency resolution before changing a valid import path.

# **Part 7. Understanding environment variables**

This was one of the most important parts of our setup.

We needed to provide PostgreSQL credentials to our Go application.

Instead of hardcoding credentials in Go source code, we used an environment variable.

## **1. What is an environment variable?**

An environment variable is a named configuration value made available to a running process.

Examples:

```plaintext
DATABASE_URL
PORT
APP_ENV
JWT_SECRET
```

Our application needed:

```plaintext
DATABASE_URL
```

## **2. Understanding our connection string**

Our connection URL follows this structure:

```plaintext
postgres://username:password@host:port/database?sslmode=disable
```

Breakdown:

| Component | Example       | Meaning                       |
| --------- | ------------- | ----------------------------- |
| Scheme    | postgres      | Database protocol             |
| Username  | postgres      | Database account              |
| Password  | your password | Authentication credential     |
| Host      | localhost     | Database server address       |
| Port      | 5432          | PostgreSQL port               |
| Database  | demo_db       | Selected database             |
| SSL mode  | disable       | Local development TLS setting |

We used this command in PowerShell:

```powershell
$env:DATABASE_URL="postgres://postgres:YOUR_PASSWORD@localhost:5432/demo_db?sslmode=disable"
```

## **3. What does&#x20;**`$env:`**&#x20;mean?**

In PowerShell:

```powershell
$env:VARIABLE_NAME="value"
```

Sets an environment variable for the current PowerShell process and its child processes.

In Go:

```go
connString := os.Getenv("DATABASE_URL")
```

Reads that variable.

## **4. The terminal-session mistake**

Initially, we set `DATABASE_URL` in one PowerShell window.

Later, we ran Go from the VS Code terminal.

The Go application returned:

```plaintext
DATABASE_URL is not configured
```

Why?

Because environment variables set using `$env:` are temporary to that terminal session and inherited by its child processes.

A separate terminal session does not automatically receive changes made in another terminal.

The fix was to set the variable in the same terminal where we ran:

```powershell
go run .
```

**Remember:** Set runtime configuration in the terminal that launches the application.

## **5. Environment variable verification**

We used:

```powershell
if ($env:DATABASE_URL) {
    Write-Host "DATABASE_URL is configured"
} else {
    Write-Host "DATABASE_URL is missing"
}
```

This verified that the variable was non-empty.

It did not verify that the password was correct or that PostgreSQL was reachable.

That distinction matters.

# **Part 8. The password and URL encoding problem**

This was our most important debugging lesson.

Initially, Go returned:

```plaintext
FATAL: password authentication failed for user "postgres"
SQLSTATE 28P01
```

The cause was that we had used a placeholder password instead of our actual PostgreSQL password.

After correcting the credential, we encountered another error:

```plaintext
hostname resolving error:
lookup Ankush#@localhost
```

This indicated that special characters in the password were being interpreted as URL syntax.

## **Why does this happen?**

Our connection string follows:

```plaintext
postgres://username:password@host:port/database
```

Certain characters have special meanings in URLs.

For example:

| Character | Encoded form |
| --------- | ------------ |
| `@`       | `%40`        |
| `#`       | `%23`        |
| `%`       | `%25`        |
| `:`       | `%3A`        |
| `/`       | `%2F`        |

Suppose a password is:

```plaintext
abc@123#xyz
```

The encoded form is:

```plaintext
abc%40123%23xyz
```

If you don't encode reserved characters, the URL parser can misinterpret the username/password/host boundaries.

## **Our solution**

We used PowerShell to securely read and encode the password.

First:

```powershell
$securePassword = Read-Host "Enter PostgreSQL password" -AsSecureString
```

Then:

```powershell
$bstr = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($securePassword)

try {
    $plainPassword = [Runtime.InteropServices.Marshal]::PtrToStringBSTR($bstr)

    $encodedPassword = [uri]::EscapeDataString($plainPassword)

    $env:DATABASE_URL = "postgres://postgres:$encodedPassword@localhost:5432/demo_db?sslmode=disable"
}
finally {
    [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($bstr)
    Remove-Variable plainPassword, encodedPassword, securePassword
}
```

This allowed us to:

1. Enter the password without displaying it.
2. Encode reserved URL characters.
3. Build the connection string.
4. Set the environment variable.

This is more reliable than manually encoding a complex password.

Note: This is a practical local-development approach, not a complete production secrets-management solution. Also, the password briefly exists as plaintext in process memory.

# **Part 9. Our actual Go implementation**

This is the code we implemented successfully.

```go

package main

import (
	"context"
	"fmt"
	"log"
	"os"
	"time"

	"github.com/jackc/pgx/v5/pgxpool"
)

func main() {
	// Read database URL
	connString := os.Getenv("DATABASE_URL")

	if connString == "" {
		log.Fatal("DATABASE_URL is not configured")
	}

	// Create context with timeout
	ctx, cancel := context.WithTimeout(
		context.Background(),
		5*time.Second,
	)
	defer cancel()

	// Create connection pool
	pool, err := pgxpool.New(ctx, connString)
	if err != nil {
		log.Fatal("Failed to create connection pool:", err)
	}
	defer pool.Close()

	// Verify database connection
	err = pool.Ping(ctx)
	if err != nil {
		log.Fatal("Database connection failed:", err)
	}

	fmt.Println("Successfully connected to PostgreSQL!")
}

```

Let's understand each component.

## **1. Package declaration**

```go
package main
```

This tells Go that this is an executable application.

The `main` package contains the program entry point.

## **2. Imports**

```go
import (
    "context"
    "fmt"
    "log"
    "os"
    "time"

    "github.com/jackc/pgx/v5/pgxpool"
)
```

| Package   | Why we need it                      |
| --------- | ----------------------------------- |
| `context` | Manage deadlines and cancellation   |
| `fmt`     | Print successful connection message |
| `log`     | Report fatal errors                 |
| `os`      | Read environment variables          |
| `time`    | Define timeout duration             |
| `pgxpool` | Manage PostgreSQL connection pool   |

## **3. Read the database URL**

```go
connString := os.Getenv("DATABASE_URL")
```

This retrieves the connection string.

Why?

We separate application configuration from application logic.

Then:

```go
if connString == "" {
    log.Fatal("DATABASE_URL is not configured")
}
```

This is a configuration validation check.

If the variable is missing, the application terminates immediately.

`log.Fatal()` prints an error and calls `os.Exit(1)`.

Important: `os.Exit()` does not execute deferred functions. This is fine here because we haven't created any resources yet.

## **4. Context with timeout**

```go
ctx, cancel := context.WithTimeout(
    context.Background(),
    5*time.Second,
)
defer cancel()
```

This creates a context with a five-second deadline.

### **What is context?**

In Go, context is used to propagate:

- Cancellation signals.
- Deadlines.
- Timeouts.
- Request-scoped values.

Imagine a database operation takes too long.

We don't want our application to wait indefinitely.

A timeout allows an operation to stop after a specified duration.

### **Understanding the code**

```go
context.Background()
```

Creates a root context.

```go
context.WithTimeout(...)
```

Creates a child context with a deadline.

```go
cancel()
```

Releases resources associated with the derived context and signals cancellation.

```go
defer cancel()
```

Ensures cancellation happens when `main()` exits.

Important distinction: A context timeout is a deadline for operations that honor that context. It does not automatically impose a five-second lifetime on the entire application.

## **5. Creating a connection pool**

```go
pool, err := pgxpool.New(ctx, connString)
```

This is one of the most important lines.

It creates a connection pool that manages PostgreSQL connections.

### **What is a connection pool?**

Imagine your API receives 100 requests.

Each request might need to query PostgreSQL.

Opening a new TCP/database connection for every request is inefficient.

Instead, the application maintains reusable database connections.

A connection pool manages these connections.

**Illustrative connection pool**

100 incoming requests

**pgxpool**

Conn 1

Conn 2

Conn 3

Illustration only; actual pool size is configurable.

**PostgreSQL**

The pool:

- Manages connection creation.
- Reuses available connections.
- Limits concurrent connections.
- Provides connections to callers.
- Returns released connections to the pool.

### **Important: New() does not guarantee connectivity**

```go
pool, err := pgxpool.New(ctx, connString)
```

This initializes the pool using the supplied configuration.

It does not guarantee that PostgreSQL is reachable.

That's why we need the next step.

## **6. Ping the database**

```go
err = pool.Ping(ctx)
```

This checks actual connectivity.

Conceptually:

1. The pool obtains a connection.
2. The connection communicates with PostgreSQL.
3. PostgreSQL responds.
4. The operation returns successfully.

If the database is unavailable or authentication fails, we receive an error.

### **Why do we need both New() and Ping()?**

| Function        | Responsibility               |
| --------------- | ---------------------------- |
| `pgxpool.New()` | Initialize pool              |
| `pool.Ping()`   | Verify database connectivity |

This distinction is important in production applications.

## **7. Close the connection pool**

```go
defer pool.Close()
```

Database connections consume resources.

When the application exits, the pool should be closed.

`defer` schedules the cleanup function to execute when `main()` returns.

Remember:

- Initialize resources.
- Use resources.
- Release resources.

This is a fundamental resource-management pattern in Go.

# **Part 10. Debugging mistakes — What not to repeat**

This section is particularly important. These are the mistakes we actually encountered.

| Mistake                                    | What happened                                           | Correct approach                                    |
| ------------------------------------------ | ------------------------------------------------------- | --------------------------------------------------- |
| Executing a directory as a command         | PowerShell treated `C:\Program` as a command            | Quote paths and use `&` for executable paths        |
| Not configuring PATH                       | `psql` wasn't recognized                                | Add PostgreSQL's `bin` directory to PATH            |
| Assuming PostgreSQL wasn't installed       | CLI command failed                                      | Check executable and service independently          |
| Using different terminals                  | Go couldn't find `DATABASE_URL`                         | Set it in the terminal running Go                   |
| Leaving placeholder password               | Authentication failed                                   | Use actual credentials                              |
| Password contained URL-reserved characters | Hostname parsing failed                                 | URL-encode password                                 |
| Assuming pgxpool.New verifies connectivity | Pool initialization was confused with actual connection | Call `pool.Ping()`                                  |
| Treating go mod tidy as a connection fix   | It only manages dependencies                            | Debug module errors separately from database errors |

## **Important errors and what they mean**

### **Error 1: CommandNotFoundException**

```plaintext
psql is not recognized
```

Meaning: Windows cannot find the executable through PATH.

### **Error 2: DATABASE_URL missing**

```plaintext
DATABASE_URL is not configured
```

Meaning: Go could not find the environment variable.

Check:

```powershell
$env:DATABASE_URL
```

Avoid printing its contents in shared terminals or screenshots.

### **Error 3: Authentication failure**

```plaintext
password authentication failed
SQLSTATE 28P01
```

Meaning: PostgreSQL rejected the credentials.

Check:

- Username.
- Password.
- Database connection URL.

### **Error 4: Hostname resolving error**

```plaintext
hostname resolving error
lookup Ankush#@localhost
```

Meaning: The connection URL was parsed incorrectly, likely due to reserved characters in the password.

Use URL encoding.

### **Error 5: Connection refused**

```plaintext
connection refused
```

Meaning: PostgreSQL may not be running or listening at the specified host and port.

Check:

```powershell
Get-Service *postgres*
```

And:

```powershell
Test-NetConnection localhost -Port 5432
```

### **Error 6: Go import error**

```plaintext
could not import github.com/jackc/pgx/v5/pgxpool
```

Check:

```powershell
go env GOMOD
go mod tidy
go list github.com/jackc/pgx/v5/pgxpool
```

Don't immediately change a valid import path.

# **Part 11. Things we should improve before production**

Our current implementation is a successful connection demonstration, not yet a complete production database setup.

There are some improvements to make later.

## **1. Configure the connection pool**

Currently:

```go
pool, err := pgxpool.New(ctx, connString)
```

We are using the default pool configuration.

Later, we'll learn:

| Setting             | Purpose                           |
| ------------------- | --------------------------------- |
| `MaxConns`          | Maximum number of connections     |
| `MinConns`          | Minimum maintained connections    |
| `MaxConnLifetime`   | Maximum lifetime of a connection  |
| `MaxConnIdleTime`   | Maximum idle time                 |
| `HealthCheckPeriod` | Periodic connection health checks |

## **2. Don't use hardcoded credentials**

Avoid:

```go
connString := "postgres://postgres:password@localhost:5432/demo_db"
```

Prefer external configuration.

For local development, environment variables are sufficient.

For production, use an appropriate secrets-management solution.

## **3. Don't use the PostgreSQL superuser in production**

We used:

```plaintext
postgres
```

This is acceptable for our local demonstration.

For a real application, create a dedicated database user with only the permissions it needs.

## **4. Use appropriate TLS configuration**

We used:

```plaintext
sslmode=disable
```

This is intended for our local development setup.

For remote production connections, use an appropriate TLS configuration, such as certificate verification with `sslmode=verify-full`.

## **5. Don't use the same context for an entire server lifetime**

Our current context is created inside `main()` with a five-second timeout.

That's reasonable for a one-time connectivity demonstration.

In a real HTTP API:

- Each request should have its own request context.
- Database operations should inherit the request context.
- The server should have a separate lifecycle and shutdown context.

We'll cover this when we build the HTTP API.

# **Part 12. What we have learned vs what remains**

Let's distinguish completed work from upcoming topics.

**Completed**

8 milestones

- Install PostgreSQL 18.6
- Configure Windows PATH
- Verify PostgreSQL service
- Connect using psql
- Create demo_db
- Initialize Go module and install pgx
- Configure DATABASE_URL
- Connect Go using pgxpool and Ping

**Upcoming learning**

1. pgxpool.Config and pool configuration
2. MaxConns, MinConns and connection limits
3. Connection acquisition and release
4. Connection lifetime and idle cleanup
5. Pool statistics and monitoring
6. Exec(), Query(), QueryRow()
7. Context cancellation during queries
8. Database CRUD operations
9. HTTP API integration
10. Transactions and error handling

