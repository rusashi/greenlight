# Specification — Chapter 2.2: A Basic HTTP Server

## Source

Greenlight, Chapter 2.2 — A Basic HTTP Server (`basic-server.pdf`).

## Starting point

Chapter 2.1's Go project skeleton on branch feat/ch02-basic-server.
Module: github.com/rusashi/greenlight.

## Required implementation

R1. Replace the Hello World program in cmd/api/main.go with an HTTP server using the Go standard library.

R2. Define the package-level constant `version = "1.0.0"`.

R3. Define `config` with fields `port int` and `env string`.
Read command-line flags with defaults `-port=4000` and `-env=development`.

R4. Define `application` with `config config` and `logger *slog.Logger`.
Create a text structured logger writing to os.Stdout.

R5. Use `http.NewServeMux()` and register the `/v1/healthcheck` route to `app.healthcheckHandler`.

R6. Construct an `http.Server` with the following settings:
- Addr: `fmt.Sprintf(":%d", cfg.port)`
- Handler: the servemux
- IdleTimeout: 1 minute
- ReadTimeout: 5 seconds
- WriteTimeout: 10 seconds
- ErrorLog: `slog.NewLogLogger(logger.Handler(), slog.LevelError)`

R7. Log startup at INFO level with the address and environment, then call `ListenAndServe()`.
If ListenAndServe returns, log the error and exit with status 1, as in the chapter.

R8. Create cmd/api/healthcheck.go with a method on `*application`:
`healthcheckHandler(w http.ResponseWriter, r *http.Request)`.
Write the following three plain-text lines in this order, each terminated by a newline:
status: available
environment: <configured environment>
version: 1.0.0

## Acceptance criteria

AC1. `go test ./...` succeeds.
AC2. `go run ./cmd/api` starts the server on port 4000 with environment development.
AC3. `curl -i http://localhost:4000/v1/healthcheck` yields HTTP 200 and the exact three lines in R8 with environment development.
AC4. `go run ./cmd/api -port=3030 -env=production` starts on port 3030, and its healthcheck reports environment production.
AC5. `go.mod` keeps module `github.com/rusashi/greenlight`.
AC6. No database, JSON responses, additional routes, external dependencies, or later-chapter functionality is introduced.

## Engineering controls (not part of book requirements)

- Stay on feat/ch02-basic-server.
- Do not change specs or documentation during implementation.
- Do not modify other repositories.
- Do not invoke external plugins or skills.
- Do not commit, merge, switch branches, or push.
- User independently verifies and reviews before committing.
