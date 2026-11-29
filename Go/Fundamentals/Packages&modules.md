## 1. Packages in Go

A **package** is a collection of Go source files in the same directory that are compiled together.

Packages help you:

- Organize code into logical units.
- Reuse functionality across different parts of an application.
- Control visibility through exported and unexported identifiers.
- Separate application responsibilities.

### Creating your first package

Consider this structure:

```
myapp/
├── main.go
└── calculator/
    └── calculator.go
```

**calculator/calculator.go**

```
package calculator

func Add(a int, b int) int {
    return a + b
}

func subtract(a int, b int) int {
    return a - b
}
```

**main.go**

```
package main

import (
    "fmt"
    "myapp/calculator"
)

func main() {
    result := calculator.Add(10, 20)

    fmt.Println(result)
}
```

Here:

- `calculator` is the package name.
- `Add()` is exported because it starts with an uppercase letter.
- `subtract()` is unexported because it starts with a lowercase letter.
- `main` is the executable package.
- `main()` is the program's entry point.



Important

 You can call `calculator.Add()` from another package, but you cannot call `calculator.subtract()` from outside the `calculator` package.



### Package declaration

Every Go source file begins with a package declaration:

```
package main
```

or:

```
package calculator
```

Files in the same directory generally belong to the same package. They can access each other's unexported identifiers.

A directory should normally contain one package. Test files can use either the same package or a separate `_test` package.

### Importing packages

Go uses `import` to use functionality from other packages.

```
import "fmt"
```

Multiple imports:

```
import (
    "fmt"
    "strings"
    "net/http"
)
```

You access exported identifiers through the package name:

```
fmt.Println("Hello")
strings.ToUpper("go")
```

You can also use import aliases:

```
import (
    "fmt"
    str "strings"
)

func main() {
    fmt.Println(str.ToUpper("hello"))
}
```

Aliases are useful when package names conflict or are unclear. Avoid using them unnecessarily.

## 2. Packages vs Directories

This distinction is important.

In Go, a directory is generally the unit used to organize packages.

```
myapp/
├── main.go
├── user/
│   └── user.go
└── database/
    └── database.go
```

This gives you three packages:

| Directory      | Package    |
| -------------- | ---------- |
| Root directory | `main`     |
| `user/`        | `user`     |
| `database/`    | `database` |

The directory name and package name are conventionally the same, but they don't have to be.

For example:

```
database/
    postgres.go
```

```
package storage
```

The import path is based on the directory, while the identifier used in code is based on the package declaration.

## 3. What is a Go Module?

A **module** is a collection of related Go packages managed together as a single unit.

A module has a root directory containing a `go.mod` file.

A module provides:

- A module path.
- Dependency management.
- Version information.
- A boundary for organizing related packages.

Think of the relationship like this:

**Module: **`github.com/username/myapp`

One Go module

**Package: **`main`

Entry point

**Package: **`handler`

**Package: **`service`

**Package: **`repository`

**Package: **`config`

A module can contain multiple packages.

For example, if your module path is:

```
github.com/ankush/url-shortener
```

Then your packages can be imported using:

```
import "github.com/ankush/url-shortener/service"
import "github.com/ankush/url-shortener/repository"
```

The module path is the prefix of the package import paths.

## 4. What is `go.mod`?

`go.mod` is the module definition file.

It tells Go:

- The module's import path.
- The Go language version used by the module.
- Which external modules it depends on.
- Any additional module configuration.

### Creating a module

Navigate to your project directory:

```
mkdir myapp
cd myapp

go mod init github.com/username/myapp
```

This creates a `go.mod` file.

Example:

```
module github.com/username/myapp

go 1.24.0
```

Explanation:

| Directive | Meaning                                           |
| --------- | ------------------------------------------------- |
| `module`  | Defines the module's import path                  |
| `go`      | Declares the Go language version/module semantics |

The version shown is illustrative. Use the Go version appropriate for your installed toolchain and project.

### Adding an external dependency

Suppose you want to use the Gin web framework.

```
go get github.com/gin-gonic/gin
```

Go downloads the dependency and updates `go.mod` and `go.sum`.

Your `go.mod` may look like:

```
module github.com/username/myapp

go 1.24.0

require github.com/gin-gonic/gin v1.10.0
```

The exact version depends on what Go resolves at the time you run the command.

### Using the dependency

```
package main

import "github.com/gin-gonic/gin"

func main() {
    router := gin.Default()

    router.GET("/", func(c *gin.Context) {
        c.JSON(200, gin.H{
            "message": "Hello Go",
        })
    })

    router.Run(":8080")
}
```

## 5. What is `go.sum`?

`go.sum` is a file that stores cryptographic checksums for downloaded module versions and their `go.mod` files.

Its purpose is to help Go verify that downloaded dependencies match the expected content.

Example:

```
github.com/gin-gonic/gin v1.10.0 h1:...
github.com/gin-gonic/gin v1.10.0/go.mod h1:...
```

The actual hashes are long strings.

### Why do we need it?

Imagine this scenario:

1. You download a third-party library.
2. You use it in your backend project.
3. Someone modifies the downloaded dependency unexpectedly.
4. Your project might now use different code than the version you originally verified.

Go uses checksums to detect unexpected content changes.

**Important distinctions:**

| `go.mod`                          | `go.sum`                                 |
| --------------------------------- | ---------------------------------------- |
| Defines module and dependencies   | Records dependency checksums             |
| Contains required module versions | Contains cryptographic hashes            |
| Used to resolve dependencies      | Used to verify downloaded module content |
| Should be committed               | Should be committed                      |

`go.sum` is not a list of all dependencies in the same sense as `go.mod`. It can contain checksums for dependencies that are not currently listed as direct requirements.



Best practice

 Commit both `go.mod` and `go.sum` to GitHub. Do not manually edit their checksum entries.



## 6. Important Go Module Commands

These are the commands you should know.

| Command                     | Purpose                                                             |
| --------------------------- | ------------------------------------------------------------------- |
| `go mod init <module-path>` | Initialize a module                                                 |
| `go get <package>`          | Add or update a dependency                                          |
| `go mod tidy`               | Add missing and remove unused module requirements; update checksums |
| `go mod download`           | Download required modules                                           |
| `go mod verify`             | Verify downloaded module content against recorded checksums         |
| `go list -m all`            | List modules in the build list                                      |
| `go list ./...`             | List packages in the current module                                 |
| `go mod graph`              | Display module dependency relationships                             |

### Understand `go mod tidy`

This is particularly important.

Suppose you imported a dependency but haven't properly recorded it in your module requirements.

Run:

```
go mod tidy
```

Go analyzes your source code and updates the module requirements and checksum file.

It can:

- Add missing dependencies.
- Remove unused dependencies.
- Update `go.mod`.
- Update `go.sum`.

You should run it before committing significant dependency changes.

## 7. Practical Project Structure

Let's connect these concepts to your URL shortener project.

A reasonable starting structure:

```
url-shortener/
│
├── cmd/
│   └── server/
│       └── main.go
│
├── internal/
│   ├── handler/
│   │   └── url_handler.go
│   │
│   ├── service/
│   │   └── url_service.go
│   │
│   ├── repository/
│   │   └── url_repository.go
│   │
│   └── config/
│       └── config.go
│
├── go.mod
├── go.sum
└── README.md
```

For this module:

```
github.com/username/url-shortener
```

Your imports could look like:

```
import (
    "github.com/username/url-shortener/internal/handler"
    "github.com/username/url-shortener/internal/service"
)
```

### What is `internal/`?

The `internal` directory has special meaning in Go.

Packages inside an `internal` directory can only be imported by code within the allowed parent directory tree.

For example:

```
url-shortener/
├── internal/
│   └── service/
└── cmd/
    └── server/
```

Code inside this module can import `internal/service`, but an unrelated external module cannot import it.

This is useful for hiding implementation details and keeping your application internals private.

### What is `cmd/`?

`cmd/` is a common convention for executable application entry points.

For example:

```
cmd/
├── server/
│   └── main.go
└── worker/
    └── main.go
```

This allows one module to contain multiple executables, such as an HTTP server and a background worker.

## 8. Common Mistakes

1. **Using **`go mod init`** inside every package:** Usually, one project has one module at its root, not one module per package.
2. **Forgetting to commit **`go.sum`**:** Other developers should be able to verify dependency checksums.
3. **Confusing module paths with package names:** Import paths are based on module path plus directory; package identifiers come from the `package` declaration.
4. **Using **`go get`** to install executable tools:** Modern Go uses `go install tool@version` for installing standalone executables.
5. **Putting all code in **`main.go`**:** Split code into packages when responsibilities become distinct.
6. **Creating too many packages:** A package should represent a meaningful responsibility, not simply one file or one struct.

## 9. Practice Tasks

Don't just read this. Implement the following.

**Implementation checklist**

0/8 completed

Create a project directory and initialize a Go module using go mod init.

Create a calculator package with Add, Subtract and Multiply functions.

Import the calculator package into main.go.

Create a user package with an exported User struct and an unexported helper function.

Add an external dependency and inspect the changes in go.mod and go.sum.

Run go mod tidy and understand what changed.

Create an internal/service package and import it from cmd/server/main.go.

Run go list ./... to inspect all packages in your module.

## 10. Official Documentation

Read these references after implementation:

- [Organizing a Go module](https://go.dev/doc/modules/layout?utm_source=chatgpt.com)
- [Go Modules Reference](https://go.dev/ref/mod?utm_source=chatgpt.com)
- [Managing dependencies](https://go.dev/doc/modules/managing-dependencies?utm_source=chatgpt.com)
- [Go Packages](https://go.dev/tour/basics/1?utm_source=chatgpt.com)

## Final revision notes

| Concept       | Remember this                                     |
| ------------- | ------------------------------------------------- |
| Package       | Collection of Go source files in a directory      |
| Module        | Collection of related packages                    |
| Import path   | Module path + package directory                   |
| `go.mod`      | Module identity, Go version and dependencies      |
| `go.sum`      | Dependency integrity checksums                    |
| `internal/`   | Restricts imports to an allowed parent tree       |
| `cmd/`        | Conventional location for executable entry points |
| `go mod tidy` | Cleans and synchronizes module dependencies       |
