# Greenlight — Chapter 2.2: A Basic HTTP Server

> **Interactive Runme workbook — execute one step at a time.**
> Source: `basic-server.pdf`, Chapter 2.2, *A Basic HTTP Server*.
> Starting point: Chapter 2.1 merged as commit `882b1c7`; branch `feat/ch02-basic-server` has **already been created**.

## How to use this notebook

1. Copy this file into the Greenlight repository as `docs/ch02-basic-server.runme.md` and open it with the Runme extension in VS Code.
2. Run **one shell cell at a time**. Read its expected result and inspect the output before continuing.
3. Run interactive Codex and the long-lived HTTP server in the **VS Code integrated terminal**, not inside a Runme cell; keep the instructions here as your durable record.
4. Runme may start execution in `docs/`. Each shell cell that needs the repository starts by changing to its root.
5. **Do not rerun** Chapter 2.1 Git commands. Do not commit, merge, or push automatically. All local Git changes remain under your control.
6. No Harvester/Compound Engineering plugins or skills are needed.

## Overview: what changes from Chapter 2.1?

Chapter 2.1's `Hello world!` program becomes a standard-library HTTP server with one route:

```text
GET http://localhost:4000/v1/healthcheck

status: available
environment: development
version: 1.0.0
```

The default network port is **4000** and environment is **development**. The chapter also demonstrates overriding these through `-port` and `-env` flags.

The handler lives in `cmd/api/healthcheck.go` and is a method on `*application`; that struct provides handler dependencies such as configuration and logger without introducing global configuration variables.

**Execution path:**

```text
main()
  ├─ parse flags → config{port, env}
  ├─ create slog logger
  ├─ create application{config, logger}
  ├─ register GET path /v1/healthcheck on http.ServeMux
  └─ http.Server.ListenAndServe()
          └─ healthcheckHandler → three plain-text lines
```

The route is registered by path only in the chapter (`mux.HandleFunc("/v1/healthcheck", ...)`), not with a GET-only method pattern. Don't add method restrictions at this stage.

---

## Checkpoint 2.2.0 — Confirm branch and working tree

**Read-only.** You already created `feat/ch02-basic-server`; don't create it again.

```sh
cd "$(git rev-parse --show-toplevel)"
git status --short --branch
git log -1 --oneline
```

**Expected:** branch `feat/ch02-basic-server`; latest commit `882b1c7`. The previously exported Codex transcript may still be untracked. **Do not stage it.**

**Stop here:** confirm that the active branch is correct before writing files.

---

## Checkpoint 2.2.1 — Write the Chapter 2.2 specification

**Write:** `specs/ch02-basic-server.md`. This is a specification of what the PDF asks us to build, plus explicit verification and agent boundaries.

```sh
cd "$(git rev-parse --show-toplevel)"
mkdir -p specs
cat > specs/ch02-basic-server.md <<'SPEC'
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
SPEC
```

**Stop here:** inspect the new spec before asking Codex to implement it.

---

## Checkpoint 2.2.2 — Inspect the specification

**Read-only.**

```sh
cd "$(git rev-parse --show-toplevel)"
cat specs/ch02-basic-server.md
git status --short --branch
```

**Expected:** a specification covering `main.go`, `healthcheck.go`, CLI flags, timeouts, structured logging, and two HTTP verification cases.

**Stop here:** only proceed if the spec reflects Chapter 2.2.

---

## Checkpoint 2.2.3 — Ask Codex to implement the specification

**Use the VS Code integrated terminal** from the Greenlight repository root. Codex is interactive; the command below is retained here for reference rather than intended as a Runme cell.

```text
codex --sandbox workspace-write --ask-for-approval on-request --no-alt-screen \
  "Read specs/ch02-basic-server.md and implement only Greenlight Chapter 2.2.

  Follow the specification and book's structure closely.
  Replace the Hello World application with the standard-library HTTP server.
  Create cmd/api/healthcheck.go as a method on *application.
  Keep the existing Go module path.
  Do not add external dependencies, extra routes, JSON, or future-chapter functionality.
  Do not modify docs or specs.
  Do not invoke external plugins or skills.
  Do not commit, merge, switch branches, or push.

  Run gofmt, go test ./..., and report the files changed and command results.
  Do not start a long-running server as part of the task."
```

**Stop here:** read the final Codex report and inspect any permission requests. If its Go build cache is read-only in the sandbox, do not treat that alone as a source-code failure; verify independently below.

---

## Checkpoint 2.2.4 — Independently compile and test

**Read-only with respect to Git-tracked source.**

```sh
cd "$(git rev-parse --show-toplevel)"
go test ./...
```

**Expected:** successful result for `github.com/rusashi/greenlight/cmd/api`. `[no test files]` is acceptable for this chapter.

**Stop here:** do not proceed if the Go command fails.

---

## Checkpoint 2.2.5 — Start the default HTTP server

**Use a dedicated VS Code integrated terminal**, from `~/playground/greenlight`:

```text
go run ./cmd/api
```

**Expected log:** INFO message containing `starting server`, `addr=:4000`, and `env=development`. The process stays running; that's correct.

**Keep this terminal open** and move to the Runme verification cell below. If port 4000 is already occupied, investigate the existing listener rather than killing unrelated processes.

---

## Checkpoint 2.2.6 — Request the default healthcheck

**Read-only HTTP request.** Execute while the default server is still running in the separate terminal.

```sh
cd "$(git rev-parse --show-toplevel)"
curl -i --max-time 5 http://localhost:4000/v1/healthcheck
```

**Expected:** `HTTP/1.1 200 OK`, `Content-Type: text/plain; charset=utf-8`, then exactly:

```text
status: available
environment: development
version: 1.0.0
```

HTTP headers such as `Date` can vary. **Stop here:** confirm response before proceeding.

---

## Checkpoint 2.2.7 — Stop the default server

In the separate terminal running `go run ./cmd/api`, press **Ctrl+C**. Confirm the prompt returns. Do not use `killall` or stop unrelated processes.

---

## Checkpoint 2.2.8 — Start the server with custom flags

In the **dedicated VS Code terminal**, from the repository root:

```text
go run ./cmd/api -port=3030 -env=production
```

**Expected:** INFO startup log reporting `addr=:3030` and `env=production`. Keep this process running while you make the next request.

---

## Checkpoint 2.2.9 — Verify custom port and environment

**Read-only HTTP request.**

```sh
cd "$(git rev-parse --show-toplevel)"
curl -i --max-time 5 http://localhost:3030/v1/healthcheck
```

**Expected:** HTTP 200 and:

```text
status: available
environment: production
version: 1.0.0
```

**Stop here:** verify that both the port and the response reflect the flags. Then stop the dedicated server terminal with **Ctrl+C**.

---

## Checkpoint 2.2.10 — Review changes without staging

**Read-only.**

```sh
cd "$(git rev-parse --show-toplevel)"
git status --short --branch
git diff --check
git diff -- cmd/api/main.go cmd/api/healthcheck.go
git ls-files --others --exclude-standard
```

**Note:** `git diff` doesn't show the content of new, untracked files. Inspect `cmd/api/healthcheck.go` directly or include it in a staged diff later. Ensure the Codex transcript is not accidentally added.

**Stop here:** review the output before staging anything.

---

## Checkpoint 2.2.11 — Stage only approved Chapter 2.2 files

**Changes the Git index; no commit yet.** Stage the exact source and documentation paths after reviewing them. If any expected file is missing, stop first.

```sh
cd "$(git rev-parse --show-toplevel)"
git add cmd/api/main.go cmd/api/healthcheck.go specs/ch02-basic-server.md docs/ch02-basic-server.runme.md
```

**Do not use `git add .`**; the old Codex transcript is still untracked.

---

## Checkpoint 2.2.12 — Inspect the staged diff

**Read-only.**

```sh
cd "$(git rev-parse --show-toplevel)"
git diff --cached --check
git diff --cached --stat
git diff --cached
git status --short --branch
```

**Expected:** only the two Go files, Chapter 2.2 spec, and this Runme notebook. The Codex transcript should remain `??` (untracked). If you encounter unexpected files, stop and inspect before committing.

---

## Checkpoint 2.2.13 — Commit the verified chapter

**Local Git change — execute only after staged review is approved.**

```sh
cd "$(git rev-parse --show-toplevel)"
git commit -m "Implement Greenlight Chapter 2.2 basic HTTP server"
```

Record the commit hash in the chapter log at the bottom (as a later, separate documentation change if you choose).

---

## Checkpoint 2.2.14 — Check fast-forward eligibility

**Read-only.**

```sh
cd "$(git rev-parse --show-toplevel)"
git merge-base --is-ancestor main HEAD && echo "Fast-forward merge is possible"
```

**Expected:** `Fast-forward merge is possible`.

---

## Checkpoint 2.2.15 — Merge into main (local only)

**Local branch movement — execute only after all review and verification passes.**

```sh
cd "$(git rev-parse --show-toplevel)"
git switch main && git merge --ff-only feat/ch02-basic-server
```

**Expected:** a fast-forward. No push or remote operation.

---

## Checkpoint 2.2.16 — Verify and delete the merged feature branch

First verify your state:

```sh
cd "$(git rev-parse --show-toplevel)"
git status --short --branch
git log -3 --oneline --decorate
```

If the branch is confirmed merged, remove **only the local feature branch reference**:

```sh
cd "$(git rev-parse --show-toplevel)"
git branch -d feat/ch02-basic-server
```

The untracked Codex transcript remains untouched. Do not push to GitHub unless you separately decide to.

---

## Development log

| Chapter | Branch | Status | Commit |
|---|---|---|---|
| 2.1 | `feat/ch02-project-setup` | Merged to `main` | `882b1c7` |
| 2.2 | `feat/ch02-basic-server` | Implemented and verified; awaiting commit | — |

## Learning notes

- **`config` vs `application`:** `config` represents flag values; `application` groups the configuration and logger, giving handlers access to dependencies via the receiver.
- **ServeMux vs server:** the mux dispatches incoming requests; the server binds a port, applies timeouts and calls the mux.
- **`healthcheckHandler` is a method:** `app.config.env` reads the configuration attached to the receiver, not a global environment variable.
- **Versioned URL:** `/v1/healthcheck` makes the API version visible in the path, the strategy used throughout the book.
- **`curl -i`:** displays response headers in addition to the body; this makes status code and content type verifiable.
- **Go build-cache permissions:** a Codex sandbox build-cache failure is distinct from a Go source-code failure; the independent `go test ./...` checkpoint is the authoritative local check.
