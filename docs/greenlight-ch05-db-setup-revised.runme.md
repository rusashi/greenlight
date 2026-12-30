# Greenlight — Chapter 5: Database Setup and Configuration

> Interactive Runme workbook — specification-driven, Codex-assisted development.
> Source: `db-setup.pdf`. Baseline: completed Chapter 4 on main; verify live state.

Revised edition: restores Chapter 5.2 shell-profile persistence. Save as `docs/greenlight-ch05-db-setup.runme.md`. If you already started Chapter 5, resume at the first unmet checkpoint; do not recreate the branch, database, role or overwrite an existing specification without review. Run one Bash cell at a time in VS Code Runme. Text fences are manual terminal instructions, never automatic cells. Keep Codex, credential entry and long-running servers in separate integrated terminals. Stop your server with Ctrl+C before advancing. Do not export credentials in transcripts, enable shell tracing, run Codex with database credentials, or use plugins/skills. No automatic commits, pushes, resets or cleanup. Use the local Ubuntu PostgreSQL installation path, not Docker; if an existing database is containerized or shared, stop and adapt deliberately.

## Checkpoint 5.0 — Baseline and branch

```sh
set -eu
cd "$HOME/playground/greenlight"
git status --short --branch
git log -5 --oneline --decorate
go version
go env GOMOD GOWORK
go list -m
go test ./...
ss -ltnp '( sport = :4000 or sport = :5432 )'
```

Review baseline, preserve unrelated untracked files. If chapter work already exists, inspect it rather than overwrite. Only after verifying main contains Chapter 4, create branch (skip if already on correct branch).

```sh
set -eu
cd "$HOME/playground/greenlight"
test "$(git branch --show-current)" = main
git diff --quiet
git diff --cached --quiet
git switch -c feat/ch05-db-setup
```

## Checkpoint 5.1 — Write and approve specification

```sh
set -eu
cd "$HOME/playground/greenlight"
mkdir -p specs
(set -C; cat > specs/ch05-db-setup.md <<'SPEC'
# Specification — Chapter 5
Source: db-setup.pdf, 5.1–5.3, pp. 1–19.
R1 (5.1): User installs local PostgreSQL via apt if absent; creates database greenlight, non-superuser login greenlight with password authentication, and citext extension. User verifies TCP login. No Go changes.
R2 (5.2): Add github.com/lib/pq@v1 (book example 1.10.9; record resolved version). Blank import driver in cmd/api/main.go. Extend config.db with dsn string. Register -db-dsn flag with os.Getenv("GREENLIGHT_DB_DSN") default (implement final decoupled version directly; never embed credentials). openDB(cfg config) (*sql.DB,error): sql.Open("postgres",cfg.db.dsn), return error if open fails, create 5-second context, defer cancel, PingContext, close pool and return error on ping failure, otherwise return pool. In main open pool before HTTP server, log and exit 1 on failure; defer db.Close and log successful pool establishment. Preserve existing app fields, routes, flags, logger and timeouts; use assignment for ListenAndServe error where needed.
R3 (5.3): config.db adds maxOpenConns int, maxIdleConns int, maxIdleTime time.Duration. Flags db-max-open-conns=25, db-max-idle-conns=25, db-max-idle-time=15m. Apply SetMaxOpenConns, SetMaxIdleConns, SetConnMaxIdleTime before ping; leave lifetime unlimited. Preserve R2. Zero/nonpositive max idle connections means no idle connections in Go (book comment is misleading).
R2a (5.2, user only): configure a temporary exported DSN; verify child-process inheritance; persist the export through Bash startup configuration; verify a fresh shell and the intended runtime terminal. Do not put a real DSN in Git, Codex prompts or captured output.
AC1: local database identity, role login/non-superuser and citext verified.
AC1a: temporary environment inheritance, persistent profile loading in a fresh shell, and runtime terminal DSN presence verified without printing the value.
AC2: compile, valid DSN starts pool before server, healthcheck stays JSON; failed connection exits nonzero before serving. Explicit flag overrides env default.
AC3: default and custom pool flags accepted; code review establishes setter wiring, not actual saturation/expiration behavior. No DB query endpoints or migrations in this chapter.
Controls: only main.go, go.mod, go.sum in R2; only main.go in R3. No schema or infrastructure mutations by Codex. Do not attach DB to application struct yet. Preserve module path and all previous handlers. No secrets in repo.
SPEC
)
```

```sh
set -eu
cd "$HOME/playground/greenlight"
cat specs/ch05-db-setup.md
git status --short --branch
```

Stop and approve the specification before implementation. Existing spec? Review it instead of overwriting.

## Checkpoint 5.2 — PostgreSQL provisioning (5.1)

Read-only inventory first. If already installed, skip installation; if a cluster or listener is not yours, stop. Do not start or alter an unrelated cluster.

```sh
set -eu
cd "$HOME/playground/greenlight"
command -v psql || true
command -v pg_lsclusters && pg_lsclusters || true
getent passwd postgres || true
apt-cache policy postgresql
ss -ltnp '( sport = :5432 )'
```

If absent, explicitly approve installation in an ordinary terminal (sudo may prompt; apt can start a service):

```text
sudo apt install postgresql
psql --version
pg_lsclusters
```

If the intended cluster is stopped, inspect version/name and explicitly start only that cluster using `sudo pg_ctlcluster <version> <name> start`. Do not change authentication configuration.

```text
sudo -u postgres psql -X -d postgres
```

In psql inspect `SELECT current_user;`, `\l`, `\du`. If greenlight role or database already exists, stop and verify ownership and existing data rather than recreate or reset. For a confirmed new local lab, run the following manually; choose a unique password at the interactive prompt (not the book sample).

```text
CREATE DATABASE greenlight;
CREATE ROLE greenlight WITH LOGIN;
\password greenlight
\c greenlight
CREATE EXTENSION IF NOT EXISTS citext;
\q
```

The chapter creates the database as postgres; defer ownership changes until Chapter 6's permission gate. Verify TCP login (password prompt; no credential in cell):

```text
psql -X --host=localhost --port=5432 --dbname=greenlight --username=greenlight -W
```

```text
SELECT current_database(), current_user, inet_server_addr(), inet_server_port();
SELECT rolcanlogin, rolsuper FROM pg_roles WHERE rolname=current_user;
SELECT extname FROM pg_extension WHERE extname='citext';
\dt
\q
```

Expected greenlight / greenlight, loopback address, intended port, login true, superuser false, citext present, no application tables. Record actual observations without secrets.

### DSN setup — user terminal only

Use the following in Bash in the dedicated runtime terminal. Password is read without echo and URL-encoded via Python; no literal password in history. This is the temporary configuration stage, before the persistent profile exercise below. Prefer default TLS behavior; append `?sslmode=disable` only for a confirmed isolated loopback server that does not support TLS. Never echo the DSN, use `set -x`, or run help with a real DSN (flag defaults can disclose it). Local process environments and DSN arguments are not a secret vault.

```text
set +x
read -rsp 'Local greenlight password: ' GL_PASSWORD; printf '\n'
GREENLIGHT_DB_DSN="$(printf '%s' "$GL_PASSWORD" | python3 -c 'import sys,urllib.parse; print("postgres://greenlight:"+urllib.parse.quote(sys.stdin.read(),safe="")+"@localhost:5432/greenlight")')"
unset GL_PASSWORD
export GREENLIGHT_DB_DSN
test -n "$GREENLIGHT_DB_DSN" && echo 'DSN configured (redacted)'
```

### Checkpoint 5.2a — Understand temporary environment inheritance

The preceding export affects only the current Bash process and its future children. It does not change the parent VS Code process. Go reads its inherited environment, not the profile file itself.

```mermaid
flowchart LR
    P[Persistent Bash startup file] --> B[Bash shell]
    B --> E[Exported environment]
    E -->|child inherits| G[Greenlight process]
    G --> O[os.Getenv]
    O --> C[cfg.db.dsn]
    C --> D[sql.Open]
    D --> Q[PingContext]
    Q --> PG[(PostgreSQL)]
```

Run in the same dedicated terminal where you exported the DSN (manual terminal commands, not Runme):

```text
bash -c 'test -n "${GREENLIGHT_DB_DSN:-}" && echo "PASS: child inherited DSN"'
env -u GREENLIGHT_DB_DSN bash -c 'test -z "${GREENLIGHT_DB_DSN:-}" && echo "PASS: child without inherited DSN"'
```

The second command is a negative control: a non-interactive Bash normally does not load `.bashrc` or `.profile`. If your environment configures `BASH_ENV`, investigate unexpected results without printing its contents or the DSN.

### Checkpoint 5.2b — Persist the DSN through the shell profile (book pp. 10–12)

The book puts the export directly in `~/.profile` or `~/.bashrc`. Here we preserve that mechanism, but store the export in a private file outside the repository and source it from `~/.profile`. This is a deliberate security adaptation: the credential remains plaintext on disk, readable by your account and privileged users, not an encrypted secret store. Do not use production credentials. If you prefer no persistent credential, skip this checkpoint and record that decision; repeat temporary setup for each new terminal.

Choose `~/.profile` for the login-session configuration. Bash login shells read the first existing file of `~/.bash_profile`, `~/.bash_login`, `~/.profile`; interactive non-login Bash normally reads `~/.bashrc`. Ubuntu's default profile commonly sources `.bashrc` for Bash, but custom configurations vary.

Inspect filenames and existing references without displaying values (ordinary terminal):

```text
for f in ~/.bash_profile ~/.bash_login ~/.profile ~/.bashrc; do
  if [ -f "$f" ]; then
    printf 'Exists: %s\n' "$f"
    grep -lE 'GREENLIGHT_DB_DSN|greenlight/db.env' "$f" || true
  fi
done
```

If a DSN definition already exists, stop and review it privately. Do not create competing definitions. If a higher-priority login file exists, check privately whether it sources `.profile`; otherwise choose the actual active login file instead of `.profile` below. Do not blindly modify multiple files.

**Explicit user action — write private credential file.** In the terminal with the temporary DSN already configured, run the following block. It refuses to overwrite an existing file. Do not enable tracing or run it in a recorded terminal.

```text
(
  set +x
  set -eu
  test -n "${GREENLIGHT_DB_DSN:-}"
  umask 077
  mkdir -p "$HOME/.config/greenlight"
  test ! -L "$HOME/.config/greenlight"
  chmod 700 "$HOME/.config/greenlight"
  set -C
  printf 'export GREENLIGHT_DB_DSN=%q\n' "$GREENLIGHT_DB_DSN" > "$HOME/.config/greenlight/db.env"
)
```

Expected: no printed DSN; a new private file. Inspect permissions, not contents:

```sh
stat -c '%a %n' "$HOME/.config/greenlight" "$HOME/.config/greenlight/db.env"
```

Expected directory 700, file 600. If an existing file blocked creation, do not overwrite it; review and reconcile manually.

**Explicit user action — edit startup file.** Open your chosen login file in VS Code (e.g. `code ~/.profile`). Add this block once, outside any conditional branch that would prevent it from running:

```text
# Greenlight local development database
if [ -r "$HOME/.config/greenlight/db.env" ]; then
    . "$HOME/.config/greenlight/db.env"
fi
```

Save the file. This is the equivalent of the book's persistent export: the profile executes a file containing the export each time that startup path is loaded. Do not commit either file. If you need newly opened interactive non-login terminals to load the DSN regardless of the desktop environment, add the same source block once to `~/.bashrc` **only after** checking for existing definitions. This additionally makes credentials available to programs launched from those shells; consider whether that is desirable.

### Checkpoint 5.2c — Independently verify persistence

First reload the chosen startup file in your dedicated runtime terminal (the example assumes `.profile`):

```text
source ~/.profile
test -n "${GREENLIGHT_DB_DSN:-}" && echo 'PASS: DSN present after profile reload'
```

This check alone does not establish persistence because the temporary value might already be present. Start a fresh login Bash with the DSN removed from its inherited environment:

```sh
set -eu
env -u GREENLIGHT_DB_DSN bash -lc 'test -n "${GREENLIGHT_DB_DSN:-}" && bash -c '\''test -n "${GREENLIGHT_DB_DSN:-}"'\'' && echo "PASS: login shell recreated and exported DSN"'
```

If you deliberately configured `.bashrc` too, test a fresh interactive non-login shell separately (terminal only):

```text
env -u GREENLIGHT_DB_DSN bash -ic 'test -n "${GREENLIGHT_DB_DSN:-}" && echo "PASS: interactive shell loaded DSN"'
```

Do not assume both startup modes load identical files. A failing test is a startup configuration issue to investigate, not a PostgreSQL failure. The positive login-shell test demonstrates that a fresh shell can recreate the value; it does not prove a future desktop login or every VS Code process will inherit it.

### Checkpoint 5.2d — VS Code / Runme environment boundary

Open a new integrated terminal and run this manually:

```text
if [ -n "${GREENLIGHT_DB_DSN:-}" ]; then echo 'DSN present'; else echo 'DSN absent'; fi
```

Run the following separately as a Runme cell:

```sh
if [ -n "${GREENLIGHT_DB_DSN:-}" ]; then
  echo 'Runme: DSN present'
else
  echo 'Runme: DSN absent (not a database failure)'
fi
```

If absent in the integrated terminal, load the private file explicitly (`source ~/.config/greenlight/db.env`) or start a login shell with `bash -l`. A child terminal cannot update VS Code's parent environment. Runme cells may execute in different processes; do not assume an export in one cell persists into another. The HTTP verification cells only need the running API, not its DSN. Keep the credential-bearing terminal dedicated to runtime commands. Chapter 6 can explicitly source the same private file in its dedicated migration terminal. To stop exporting the DSN in the current terminal use `unset GREENLIGHT_DB_DSN`; to stop persistence, manually remove the startup source block and decide whether to retain the private file. Neither action revokes the database password.

### Checkpoint 5.2e — Codex implementation — R2

Run in a separate terminal from the repository root. Do not pass a live DSN or inherit it into Codex. Prefer a separate terminal with no DSN; the env -u command below removes named variables from the launched process but is not a security sandbox and does not prevent a subprocess from reloading startup files. Deny requests to access home configuration or credentials.

```text
cd ~/playground/greenlight
env -u GREENLIGHT_DB_DSN -u PGPASSWORD -u PGSSLMODE -u PGSERVICE -u PGPASSFILE codex --sandbox workspace-write --ask-for-approval on-request --no-alt-screen \
  "Read specs/ch05-db-setup.md. Implement only 5.2 — R2. Use the final environment-based DSN default; never insert the textbook password.
  Inspect branch and changes first. Stay on feat/ch05-db-setup.
  Allowed writes: cmd/api/main.go, go.mod, go.sum. Preserve all other files and previous behavior.
  Do not read credentials, home configuration (including shell profiles and ~/.config/greenlight/db.env), or database connection files. Do not launch login/interactive shells or source startup files.
  Do not connect to PostgreSQL, install system tools, execute migrations, start servers,
  modify specs/docs, invoke plugins/skills, stage, commit, switch branches, merge or push.
  Request approval for any necessary dependency network access; never bypass sandbox.
  Run gofmt on changed Go files if any, go test ./..., and git diff --check.
  Report requirement coverage, changed files, actual commands and results, blockers.
  Do not claim runtime or database acceptance. Stop after this stage."
```

Review report and permission requests. Independently compile; a cache permission failure is not proof of a code defect.

```sh
set -eu
cd "$HOME/playground/greenlight"
go test ./...
git diff --check
git status --short --branch
```

## Checkpoint 5.3 — Independent connection verification

In the runtime terminal with DSN configured and port free:

```text
cd ~/playground/greenlight
go run ./cmd/api
```

Expected pool-established log followed by starting server. In a separate Runme cell:

```sh
set -eu
cd "$HOME/playground/greenlight"
curl -fsS --max-time 5 http://localhost:4000/v1/healthcheck | python3 -c 'import json,sys; d=json.load(sys.stdin); assert d["status"]=="available" and d["system_info"]=={"environment":"development","version":"1.0.0"}; print("PASS healthcheck")'
```

Stop your server with Ctrl+C. Negative control: use a non-secret invalid local DSN pointing at a verified unused port; no actual credentials are needed.

```sh
set -eu
cd "$HOME/playground/greenlight"
ss -ltnp '( sport = :1 )'
```

```sh
set -eu
cd "$HOME/playground/greenlight"
if timeout 30s env -u GREENLIGHT_DB_DSN go run ./cmd/api -db-dsn='postgres://greenlight@127.0.0.1:1/greenlight?sslmode=disable&connect_timeout=3'; then
  echo 'FAIL: unexpected successful exit'; exit 1
else
  rc=$?; test "$rc" -eq 1 || { echo "Unexpected exit $rc"; exit 1; }
fi
```

Review output: connection failure, not compiler error, no server startup. This is a fail-fast observation, not proof of exact timeout. Verify precedence in the runtime terminal after stopping the server, with the valid environment still exported and the invalid flag below. The explicit flag should override the valid environment and startup must fail. Never put a real DSN in command arguments.

```text
timeout 30s go run ./cmd/api -db-dsn='postgres://greenlight@127.0.0.1:1/greenlight?sslmode=disable&connect_timeout=3'
```

Expected: connection failure and nonzero exit; no server startup. A timeout or compilation failure does not establish precedence.

### Codex implementation — 5.3 — R3

Run in a separate terminal from the repository root. Do not pass a live DSN or inherit it into Codex. Prefer a separate terminal with no DSN; the env -u command below removes named variables from the launched process but is not a security sandbox and does not prevent a subprocess from reloading startup files. Deny requests to access home configuration or credentials.

```text
cd ~/playground/greenlight
env -u GREENLIGHT_DB_DSN -u PGPASSWORD -u PGSSLMODE -u PGSERVICE -u PGPASSFILE codex --sandbox workspace-write --ask-for-approval on-request --no-alt-screen \
  "Read specs/ch05-db-setup.md. Implement only 5.3 — R3. Add the three flags and setters. Leave connection lifetime unlimited.
  Inspect branch and changes first. Stay on feat/ch05-db-setup.
  Allowed writes: cmd/api/main.go. Preserve all other files and previous behavior.
  Do not read credentials, home configuration (including shell profiles and ~/.config/greenlight/db.env), or database connection files. Do not launch login/interactive shells or source startup files.
  Do not connect to PostgreSQL, install system tools, execute migrations, start servers,
  modify specs/docs, invoke plugins/skills, stage, commit, switch branches, merge or push.
  Request approval for any necessary dependency network access; never bypass sandbox.
  Run gofmt on changed Go files if any, go test ./..., and git diff --check.
  Report requirement coverage, changed files, actual commands and results, blockers.
  Do not claim runtime or database acceptance. Stop after this stage."
```

Review report and permission requests. Independently compile; a cache permission failure is not proof of a code defect.

```sh
set -eu
cd "$HOME/playground/greenlight"
go test ./...
git diff --check
git status --short --branch
```

## Checkpoint 5.4 — Verify flags and final behavior

```sh
set -eu
cd "$HOME/playground/greenlight"
env -u GREENLIGHT_DB_DSN go run ./cmd/api -help
git diff -- cmd/api/main.go go.mod go.sum
go list -m github.com/lib/pq
```

Expected 25/25/15m0s defaults. Review setter wiring before ping. Run in runtime terminal with DSN configured:

```text
go run ./cmd/api -db-max-open-conns=50 -db-max-idle-conns=50 -db-max-idle-time=2h30m
```

```sh
set -eu
cd "$HOME/playground/greenlight"
curl -fsS --max-time 5 http://localhost:4000/v1/healthcheck | python3 -m json.tool
curl -fsS --max-time 5 http://localhost:4000/v1/movies/123 | python3 -m json.tool
```

Stop server; repeat default startup if desired. No load test yet: flags and startup do not establish effective idle expiration, throughput, or saturation. Inspect protected files and ensure unchanged.

```sh
set -eu
cd "$HOME/playground/greenlight"
git diff -- cmd/api/routes.go cmd/api/healthcheck.go cmd/api/helpers.go cmd/api/errors.go cmd/api/middleware.go cmd/api/movies.go internal
```

## Checkpoint 5.9 — Review and Git integration

```sh
set -eu
cd "$HOME/playground/greenlight"
git status --short --branch
git diff --check
git diff
git ls-files --others --exclude-standard
```

Inspect every new file directly (untracked content is not in git diff). Confirm no DSNs, passwords or unrelated files will be staged. Only after acceptance and source review:

```sh
set -eu
cd "$HOME/playground/greenlight"
test "$(git branch --show-current)" = feat/ch05-db-setup
git add -- cmd/api/main.go go.mod go.sum specs/ch05-db-setup.md docs/greenlight-ch05-db-setup.runme.md
git diff --cached --check
git diff --cached --stat
git diff --cached
```

Stop: approve staged diff before committing.

```sh
set -eu
cd "$HOME/playground/greenlight"
test "$(git branch --show-current)" = feat/ch05-db-setup
git commit -m "Implement Greenlight Chapter 5 db setup"
```

```sh
set -eu
cd "$HOME/playground/greenlight"
git merge-base --is-ancestor main HEAD
echo "Fast-forward possible"
```

Separate approval for local merge.

```sh
set -eu
cd "$HOME/playground/greenlight"
test "$(git branch --show-current)" = feat/ch05-db-setup
git diff --quiet
git diff --cached --quiet
git switch main
git merge --ff-only feat/ch05-db-setup
git status --short --branch
git log -3 --oneline --decorate
```

No push. Git commits do not provision or roll back database state. Record observed results separately; do not mark pending checks as passed.

## Handoff to Chapter 6

Record database identity/port, role and extension acceptance, resolved pq version, startup and failure observations, pool flag review and commit hash. Leave local database intact. Keep DSN outside Git. Record fresh-login and Runme environment observations (presence only). For Chapter 6, load the private DSN file in the dedicated terminal if necessary. No movies table expected. All checks pending until run.
