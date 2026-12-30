# Specification — Chapter 5

**Source:** `db-setup.pdf`, sections 5.1–5.3, pages 1–19.

## R1 — Local PostgreSQL setup

If PostgreSQL is not already installed:

1. Install PostgreSQL locally with `apt`.
2. Create the `greenlight` database.
3. Create a non-superuser login role named `greenlight` with password authentication.
4. Create the `citext` extension.

Verify that TCP login works.

**Scope:** No Go changes.

## R2 — PostgreSQL driver and database pool

### Dependency

- Add `github.com/lib/pq@v1`.
- The book example uses `v1.10.9`; record the resolved version.

### Main package

Add a blank import for the PostgreSQL driver in `cmd/api/main.go`.

Extend `config.db` with:

- `dsn string`

Register the `-db-dsn` flag using `GREENLIGHT_DB_DSN` as the default.

> Never embed credentials in source code.

### Database opening

Implement `openDB(cfg config) (*sql.DB, error)`:

1. Call `sql.Open("postgres", cfg.db.dsn)`.
2. Return an error if `sql.Open` fails.
3. Create a 5-second context and defer cancellation.
4. Call `PingContext`.
5. If pinging fails, close the connection pool and return the ping error.
6. Otherwise, return the pool.

Open the pool before starting the HTTP server:

- Log the failure and exit with status `1` if opening or pinging fails.
- Defer `db.Close`.
- Log successful pool establishment.

Use an assignment for the `ListenAndServe` error where needed.

### Decoupled DSN setup

Configure a temporary exported DSN and verify child-process inheritance.

Persist the export in Bash startup configuration, then verify:

- A fresh shell loads the DSN.
- The intended runtime terminal contains the DSN.

Do not place a real DSN in Git, Codex prompts, or captured output.

### Preservation requirements

Preserve:

- Existing application fields
- Routes
- Flags
- Logger
- Timeouts
- The module path
- Previous handlers

Do not attach the database pool to the application struct.

## R3 — Connection pool configuration

Extend `config.db` with:

- `maxOpenConns int`
- `maxIdleConns int`
- `maxIdleTime time.Duration`

Register these flags:

- `-db-max-open-conns=25`
- `-db-max-idle-conns=25`
- `-db-max-idle-time=15m`

Before pinging, apply:

- `SetMaxOpenConns`
- `SetMaxIdleConns`
- `SetConnMaxIdleTime`

Leave connection lifetime unlimited.

> In Go, zero or negative `MaxIdleConns` means no idle connections.
> The book’s comment about this behavior is misleading.

## Acceptance criteria

### AC1 — Local database

Verify:

- Database identity
- Role login
- Non-superuser status
- `citext` availability
- TCP login

### AC1a — Environment configuration

Verify:

- Temporary environment inheritance
- Persistent profile loading in a fresh shell
- Runtime-terminal DSN presence
- No printed DSN value

### AC2 — Application startup

Verify:

- The application compiles.
- A valid DSN starts the pool before the server.
- The healthcheck remains JSON.
- A failed connection exits nonzero before serving.
- An explicit flag overrides the environment default.

### AC3 — Pool flags

Verify:

- Default pool flags are accepted.
- Custom pool flags are accepted.
- Code review establishes that setters are wired correctly.

Actual saturation or expiration behavior does not need to be tested in this chapter.

## Chapter boundaries

- No database query endpoints
- No migrations
- No schema changes
- No infrastructure mutations by Codex
- No secrets in the repository

## File restrictions

### R2

Only these files may change:

- `cmd/api/main.go`
- `go.mod`
- `go.sum`

### R3

Only this file may change:

- `cmd/api/main.go`
