---
title: Greenlight Chapter 6 — Specification-driven SQL migrations
---

# Greenlight — Chapter 6: from Chapter 5 baseline to an approved specification

**Sources:** supplied SQL Migrations PDF, Chapter 6.1–6.2 (PDF pages 1–12); the saved `greenlight-ch05-db-setup.runme.md` (especially checkpoints 5.0, 5.1, 5.9 and its Chapter 6 handoff); recovered `greenlight-ch06-sql-migrations.runme.md` (checkpoints 6.0–6.9). This workbook is a new specification-first continuation, not a replacement for either saved source.

**Starting point:** your already implemented Greenlight Chapter 5 in `$HOME/playground/greenlight`. The live branch, revision, database and migration tooling must be discovered rather than assumed.

**Primary deliverable:** `specs/ch06-sql-migrations.md`, reviewed against the actual Chapter 5 baseline and accepted by the developer. Part A ends at that approval gate. Part B gives the next bounded implementation and verification steps; it is optional and requires separate approval.

**Prerequisites:** Ubuntu, Bash, Git, Go, existing local Chapter 5 PostgreSQL, psql, Codex CLI if using agent implementation. The standalone migrate executable is a requirement to resolve, not assumed installed. No installation, database mutations, application startup, dependency changes, Git commits or remote writes are performed by merely authoring this workbook.

**Run one cell at a time in VS Code Runme. Never Run All.** Keep this workbook outside the Greenlight working tree initially so it does not create unexplained Git changes. If it is already in the repo, review and account for it first. Use a separate ordinary terminal for credentials, Codex and long-running application commands. Text fences are manual instructions. Do not echo or record DSNs/passwords. No automatic cleanup, reset, stash, commit, merge or push. No plugin/skill invocation in the local Codex session.

## Part A — Generate the specification

## 6.0 — Establish the actual Chapter 5 baseline

**Predict:** Which command establishes the committed state, which reveals untracked work, and which checks the working Go application? Can any of them tell you whether the database schema has been migrated?

```bash { name=inspect-chapter-five-baseline }
set -eu
cd "$HOME/playground/greenlight"
pwd
git rev-parse --show-toplevel
git status --short --branch --untracked-files=all
git log -5 --oneline --decorate
git rev-parse HEAD
git diff --stat
git diff --cached --stat
go version
go env GOMOD GOWORK
go list -m
go list -m github.com/lib/pq
```

**Expected:** the existing Chapter 5 implementation; the prior workbook intended integration into main but this is not proof it happened. Investigate if the branch or revision differs. If tracked or untracked changes exist, stop and inspect them; do not overwrite or silently classify them.

Full Chapter 5 candidate revision: `a40a54c04f6bf320072c7452e686c8a85b313c96` (Implement Greenlight Chapter 5 db setup).

Branch and unexplained changes: `main`, tracking `origin/main`. A read-only repository recheck reported a clean working tree and index, including untracked files.

Toolchain and module from the recheck: Go 1.27.1 (`linux/amd64`), `/home/rustam/playground/greenlight/go.mod`, no active Go workspace, module `github.com/rusashi/greenlight`, and `github.com/lib/pq v1.10.9`.

```bash { name=trace-chapter-five-contract }
set -eu
cd "$HOME/playground/greenlight"
# Locate relevant files without printing potentially sensitive source lines.
git grep -l -E 'func openDB|PingContext|SetMaxOpenConns|SetMaxIdleConns|SetConnMaxIdleTime|db-dsn|type Movie struct|func ValidateMovie' -- '*.go' || :
git ls-files -- cmd/api internal go.mod go.sum migrations specs
git status --short --branch --untracked-files=all
```

Manually inspect relevant files:

- Where is the DB connection pool created, pinged and closed?
- Where is `Movie` defined and validated? Does the application reject zero runtime, empty genres or duplicates?
- What are the existing routes and behavior that must remain protected?
- Do any migration or spec files already exist? If so, stop and inspect rather than regenerate.

Record actual paths/line references and observations. Do not copy credentials or live connection strings into the spec. A chapter description is not evidence of the local implementation.

Observed source at the candidate revision:

- `cmd/api/main.go:47–59,77–95` opens and pings the pool before HTTP starts. The three pool setters run before the five-second startup ping. Ping failure closes the pool, and successful setup registers `defer db.Close()` in `main`.
- `internal/data/movies.go:9–30` defines `Movie` and validates input. It rejects zero or negative runtime, empty genres, and duplicate genres. `cmd/api/movies.go:12–40` invokes validation before the POST handler's text response.
- `cmd/api/routes.go:9–19` registers `GET /v1/healthcheck`, `POST /v1/movies`, and `GET /v1/movies/:id`. The healthcheck returns JSON, valid POST input produces a text dump, and GET by ID returns a sample JSON movie. The handlers do not issue movie queries.
- The tracked `migrations/` directory contains only `.gitkeep`. The repository has specs through Chapter 5 and no Chapter 6 migration spec.

```bash { name=chapter-five-regression-baseline }
set -eu
cd "$HOME/playground/greenlight"
go test ./...
git diff --check
git status --short --branch --untracked-files=all
```

**Expected:** native tests finish successfully and no unexpected changes appear. If the suite reports no tests for a package, it is not an assertion of application behavior. Record pre-existing failures; stop if unresolved. A successful Go check does not establish the database schema.

Observed test result, exit status and limitations: the offline recheck of `go test ./...` exited 0. `cmd/api`, `internal/data`, and `internal/validator` all reported `[no test files]`. Both working-tree and staged diff checks exited 0. This confirms compilation and the Git checks only. HTTP behavior and database schema were not exercised. The original Runme output was not embedded in this Markdown file.

## 6.1 — Discover migration tooling and database state (read-only)

```bash { name=inventory-local-tools }
set -eu
cd "$HOME/playground/greenlight"
uname -m
command -v psql
psql --version
if command -v migrate; then
  migrate -version
else
  echo "migrate missing; record R1 as unresolved, do not install in this step"
fi
if command -v pg_lsclusters; then pg_lsclusters; fi
ss -ltn '( sport = :4000 or sport = :5432 )'
if test -d migrations; then
  find migrations -maxdepth 1 -type f -print
else
  echo "No migrations directory"
fi
```

**Predict:** Does presence of PostgreSQL on port 5432 establish that the intended database and role exist? Does presence of migration SQL files establish that they have been applied?

### Connect manually, without exposing secrets

Use the Chapter 5 local Ubuntu connection procedure in a **separate terminal**. The following assumes the original localhost/5432 database and user; confirm these are yours before connecting. If your actual Chapter 5 database is different, stop and adapt deliberately.

```text
psql -X --host=localhost --port=5432 --dbname=greenlight --username=greenlight -W -v ON_ERROR_STOP=1
```

Inside psql, inspect only:

```text
BEGIN READ ONLY;
SELECT current_database(), current_user, inet_server_addr(), inet_server_port();
SELECT rolcanlogin, rolsuper FROM pg_roles WHERE rolname=current_user;
SELECT datname, pg_get_userbyid(datdba) AS owner
FROM pg_database WHERE datname=current_database();
SELECT has_schema_privilege(current_user,'public','CREATE') AS can_create;
SELECT extname FROM pg_extension WHERE extname='citext';
SELECT to_regclass('public.movies') AS movies,
       to_regclass('public.schema_migrations') AS migration_ledger;
\dt
COMMIT;
\q
```

Expected Chapter 5 handoff (not guaranteed): database and non-superuser role greenlight, local server, citext present, no movies table and no migration ledger. If either exists, inspect its catalog/version and reconcile its origin before writing a fresh spec. If owner or schema privilege is wrong, record it as an R1 prerequisite; do not change ownership during specification discovery. See the old Chapter 6 workbook §6.3 for the developer-only approval procedure.

| Evidence | Actual observation |
|---|---|
| Database identity / local port | Developer console: connected to database `greenlight` as `greenlight` at `127.0.0.1:5432`. The console reported psql client version 16.16 (Ubuntu). The PostgreSQL server version was not queried. |
| Role non-superuser / citext | `rolcanlogin = t`, `rolsuper = f`. The extension query returned `citext`. |
| Database owner / public CREATE | Database owner is `postgres`, and the schema owner is `pg_database_owner`. The initial check returned `f` for `greenlight`. The developer granted `CREATE` as `postgres` via the local Unix socket and then verified the privilege returned `t` as `greenlight`. |
| Movies / ledger existence | Both `to_regclass` results were SQL NULL. The named relations `public.movies` and `public.schema_migrations` were absent at inspection. |
| Migrate version and driver | The initial recheck found no executable on PATH. The later implementation session verified standalone `migrate` 4.16.2 (Linux x86-64), listed the PostgreSQL driver in `migrate -help`, and demonstrated connectivity through successful migrations. |

The developer console showed `BEGIN` and the read-only query results. The final `Did not find any relation named "COMMIT".` message indicates that psql interpreted `COMMIT` as a relation pattern for the listing command. There is no successful `\dt` listing or SQL `COMMIT` acknowledgement in the transcript. The two completed `to_regclass` checks supply the evidence for the named relations.

The tooling recheck reported `x86_64` and found `psql` at `/snap/bin/psql`, whose version command could not run in that environment. The client version in the table comes from the developer console. No database connection was made for the recheck.

## 6.2 — Understand the change before planning it

| Existing Chapter 5 capability | Chapter 6 intended addition |
|---|---|
| Application opens a DB pool | Schema becomes reproducible from ordered SQL files |
| Go domain model and validation exist | SQL table maps movie fields and adds selected DB checks |
| Go application uses DSN | Standalone CLI uses the same intended DB separately |
| Git describes source history | Migration ledger records database version independently |

```mermaid
flowchart LR
  C5[Chapter 5 source and Go pool] --> S[Chapter 6 reviewed spec]
  S --> F[Numbered up/down SQL]
  F --> M[migrate CLI - developer runs]
  M --> D[(Local Greenlight database)]
  D --> H[Schema and migration ledger]
  H --> E[Independent SQL evidence]
  E --> G[Developer Git acceptance]
```

### Read the source against the requested behavior

| Requirement | Chapter / source | Intended change |
|---|---|---|
| R1 | 6.1, pp. 2–3 | Use standalone PostgreSQL-enabled migrate CLI, outside Go module |
| R2 | 6.2, pp. 4–5 | Migration 000001 creates/drops movies table |
| R3 | 6.2, p. 6 | Migration 000002 adds/removes three named CHECK constraints |
| Verification | pp. 7–10 | Apply one migration at a time; inspect schema and version; identify no-change and dirty state |
| Excluded alternatives | pp. 10–12 | Remote migration sources, programmatic startup migrations |

**Prediction:** Compare the book's prose with the actual SQL:

- What does `runtime >= 0` imply when runtime is zero?
- What does `array_length(ARRAY[]::text[], 1)` return? What does a CHECK do with UNKNOWN?
- Does a genres length check enforce uniqueness?

**Decision:** this spec preserves the printed SQL (as the earlier Chapter 6 workbook did). The expected behavior of these gaps will be characterized independently, not changed silently. Any strengthening of database rules requires a separately approved specification.

## 6.3 — Read-only Codex investigation (optional)

If you want Codex to examine the *current* Chapter 5 source rather than infer it, open a regular terminal from the repo and use a read-only sandbox. Check `codex --help` on Carbon if flags differ from your earlier workbook. Do not run in a terminal containing database credentials.

```text
cd ~/playground/greenlight
env -u GREENLIGHT_DB_DSN -u PGPASSWORD -u PGSERVICE -u PGPASSFILE codex --sandbox read-only
```

Paste manually:

```text
Investigate the current Greenlight repository for the Chapter 6 SQL migrations
specification. Read only. Do not write files, execute SQL, connect to any database,
read credentials or home configuration, alter Git, start services, install tools,
invoke plugins/skills, or access other repositories.

Use the current tracked source and only the following source summary:
Chapter 6.1 uses standalone migrate CLI. Chapter 6.2 defines two migration pairs:
000001 creates movies with bigserial id, created_at timestamp(0) with time zone
default now(), title text, year integer, runtime integer, genres text[],
version integer default 1; required non-ID fields NOT NULL.
000002 adds movies_runtime_check (runtime >= 0), movies_year_check
(year BETWEEN 1888 AND date_part('year', now())), genres_length_check
(array_length(genres, 1) BETWEEN 1 AND 5).
Down migrations reverse each pair. No application startup migration.

Return:
1. Current branch/revision and observed source paths/lines.
2. How the Movie struct and Chapter 5 pool/flags relate to the proposed schema.
3. Any existing migrations or overlapping prior work; stop if found.
4. R1/R2/R3 proposed requirements, exact allowed paths, protected behavior.
5. Expected acceptance evidence and negative controls.
6. Distinguish textbook SQL from stronger application validation and unknowns.

Do not create a spec or implement anything. Mark runtime/database assumptions
unverified; the developer will supply direct database observations.
```

Close this session, review its report and compare it with your own source observations. A Codex claim is not a database observation.

```bash { name=verify-no-investigation-writes }
set -eu
cd "$HOME/playground/greenlight"
git rev-parse HEAD
git status --short --branch --untracked-files=all
git diff
git diff --cached
```

## 6.4 — Developer decision and branch

**Stop here** if the baseline is not the reviewed Chapter 5 revision, there is unexpected work, or any existing Chapter 6 migration/spec overlaps. Resolve explicitly. If migrate is missing, you can still write the spec with R1 unresolved. If database observations are missing, the requirement remains pending and implementation/execution are blocked until resolved.

In the next cell, replace the empty value of `approved_baseline` with the full revision you reviewed in 6.0. No branch is created without the exact match and a clean tree. The branch must not already exist.

```bash { name=create-reviewed-chapter-six-branch }
set -eu
cd "$HOME/playground/greenlight"
approved_baseline="a40a54c04f6bf320072c7452e686c8a85b313c96" # Developer: paste the full reviewed Chapter 5 revision here.
test -n "$approved_baseline"
test "$(git rev-parse HEAD)" = "$approved_baseline"
test -z "$(git status --porcelain --untracked-files=all)"
git switch -c feat/ch06-sql-migrations "$approved_baseline"
git rev-parse HEAD
git status --short --branch
```

## 6.5 — Generate the draft specification

Authorize this cell to write **only** `specs/ch06-sql-migrations.md` within the new branch (and create the specs directory if absent). It will not overwrite an existing file. It records the actual current Git baseline; it does not invent observed database results.

```bash { name=generate-chapter-six-specification }
set -eu
cd "$HOME/playground/greenlight"
test "$(git branch --show-current)" = feat/ch06-sql-migrations
test -z "$(git status --porcelain --untracked-files=all)"
test ! -e specs/ch06-sql-migrations.md
test ! -L specs/ch06-sql-migrations.md
if test -d migrations; then
  test -z "$(find migrations -maxdepth 1 -name '*.sql' -print)"
fi
mkdir -p specs
baseline="$(git rev-parse HEAD)"
(
  set -C
  {
    printf '# Specification — Greenlight Chapter 6: SQL migrations\n\n'
    printf 'Chapter 5 baseline: %s\n\n' "$baseline"
    cat <<'SPEC'
Status: DRAFT — requires developer approval.
Source: SQL Migrations PDF, 6.1–6.2, pp. 1–12; Chapter 5 handoff.
Branch: feat/ch06-sql-migrations.

## Objective
Extend the completed Greenlight Chapter 5 baseline with reproducible, ordered
PostgreSQL schema migrations. Keep schema management outside the Go application.
Preserve all existing Go source, routes, validation, flags, pool behavior,
module path, and dependencies. Do not claim a database state from Git alone.

## Baseline evidence (developer completes; no unverified success)
- Reviewed source paths/lines and existing behavior:
- Baseline native test command, output/exit and limitations:
- Database identity and role (no secrets):
- Schema owner/CREATE privilege, citext:
- Existing movies/ledger state:
- PostgreSQL/migrate versions or unresolved prerequisites:
- Deviations and decisions:

## R1 — Standalone tooling and local target gate (6.1)
Developer verifies or installs a standalone golang-migrate CLI that supports
PostgreSQL, using an appropriate official release and architecture. Verify
version/driver support. Do not add migrate as a Go module/tool dependency.
Developer selects the existing Chapter 5 local database and confirms identity,
role, ownership/public CREATE privilege and absence of unexpected migrations.
Resolve permissions only by separately approved local administrative actions.
No credentials in source, spec, transcripts or Codex sessions.
Authorized: developer-only tooling/target verification; no Codex code changes.

## R2 — Movies table migration (6.2, pair 000001)
Allowed paths:
- migrations/000001_create_movies_table.up.sql
- migrations/000001_create_movies_table.down.sql

Up: CREATE TABLE IF NOT EXISTS movies with:
- id bigserial PRIMARY KEY
- created_at timestamp(0) with time zone NOT NULL DEFAULT NOW()
- title text NOT NULL
- year integer NOT NULL
- runtime integer NOT NULL
- genres text[] NOT NULL
- version integer NOT NULL DEFAULT 1

Down: DROP TABLE IF EXISTS movies; no CASCADE.
Do not add indexes, constraints beyond the specified ones, or application code.

AC2.1: exact ordered pair and correct column definitions reviewed.
AC2.2: developer applies up 1 against the confirmed fresh local target;
catalog establishes seven columns, PK, defaults and no R3 checks.
Ledger shows version 1, dirty false.
AC2.3: application baseline Go checks and protected source remain unchanged.
Down is destructive to movie rows; source review is required, actual full
rollback is not required on the existing Greenlight database.

## R3 — Named business CHECK migration (6.2, pair 000002)
Allowed paths:
- migrations/000002_add_movies_check_constraints.up.sql
- migrations/000002_add_movies_check_constraints.down.sql

Up adds exactly:
- movies_runtime_check: CHECK (runtime >= 0)
- movies_year_check: CHECK (year BETWEEN 1888 AND date_part('year', now()))
- genres_length_check: CHECK (array_length(genres, 1) BETWEEN 1 AND 5)

Down drops only these three named constraints with IF EXISTS.
Preserve migration 000001. Preserve printed predicates, including known gaps.
Runtime zero and empty non-NULL arrays are expected to pass. Duplicate genres
are not prohibited by these checks. SQL NULL genres is prohibited by NOT NULL.
Do not silently implement stronger Chapter 4 rules; changes of policy need
an independently approved spec.

AC3.1: exact ordered SQL pair reviewed; migration 1 unchanged.
AC3.2: developer applies up 1 to verified clean v1; ledger v2 clean,
catalog shows three named CHECK constraints and expected definitions.
AC3.3: repeated up reports no pending migration; v2 remains clean.
AC3.4: independent transaction-scoped insert probes establish actual behavior
according to the acceptance matrix, including named check errors.
AC3.5: no durable test rows, no unrelated schema mutations and no Go changes.
Optional goto 1 and reapply only on a confirmed disposable empty database with
no other writers and explicit approval. Full down/drop not required.

## Acceptance matrix (predicted textbook behavior)
Case                        Expected
valid positive/runtime       accepted with defaults
negative runtime             rejected / movies_runtime_check
zero runtime                 accepted (known gap)
year 1887                    rejected / movies_year_check
year 1888                    accepted
database current year        accepted
database current year + 1    rejected / movies_year_check
one genre                    accepted
five genres                  accepted
six genres                   rejected / genres_length_check
empty non-NULL array         accepted (known gap)
duplicate genres             accepted (no uniqueness rule)
SQL NULL genres              rejected / NOT NULL, SQLSTATE 23502

Use explicit disposable test IDs, transactions, and rollback; confirm no ID
collisions before inserting. No durable fixtures. A successful migration or
Go test is not proof that all of these cases behaved as predicted.
Record actual result/exit, specific constraint and limitations.

## Authority and exclusions
- Developer owns tooling installation, schema identity, SQL execution, all
  Git staging/commit/merge and final acceptance.
- Codex receives one pair at a time, with exactly those two allowed SQL paths;
  no database connections, credentials, runtime migration execution,
  application/library changes, specs/docs edits, system changes or Git writes.
- No remote migration sources, startup migrations, CRUD, schema strengthening,
  deployment, unrelated features, destructive reset or forced version repair.
- Stop on dirty ledger, unexpected catalog state, pre-existing changes,
  ambiguous requirement, or permission failure; preserve before/after evidence.
  Dirty recovery requires inspection and separate authorization. Force only
  changes ledger metadata and is not a schema repair.

## Verification gates (actual evidence remains pending)
- AC1: CLI/driver/target identity/privilege verified; no Go module change.
- AC2: pair 1 reviewed, version 1 clean and schema matches; Go baseline retained.
- AC3: pair 2 reviewed, version 2 clean, catalog matches, repeat up no change,
  probes distinguish exact failures and known gaps.
- AC4: review all four SQL paths and spec; protected paths unchanged;
  independently run native tests and prior API smoke checks where appropriate.
- Optional rollback gate: verify down of constraints, reapply, verify v2.
- Commit only after approval; record final Git revision and DB evidence separately.

## Developer approval
Reviewed baseline and evidence:
Approved scope (R1/R2/R3 or subset):
Resolved prerequisites and decisions:
Excluded/remaining uncertainties:
Decision/date:
SPEC
  } > specs/ch06-sql-migrations.md
)
git status --short --branch --untracked-files=all
```

## 6.6 — Review and accept the specification, not an implementation

```bash { name=review-generated-spec }
set -eu
cd "$HOME/playground/greenlight"
cat specs/ch06-sql-migrations.md
git status --short --branch --untracked-files=all
git diff
git diff --cached
```

**Expected:** only the draft spec is newly untracked. Normal Git diff does not display its contents, which is why we read it explicitly. Manually fill the baseline evidence and decision sections using your actual observations. No credentials or invented passes.

Check each R and AC against the chapter, the local baseline, and the agreed textbook-preservation choice. Do not approve a stage until its prerequisites are resolved.

| Gate | Decision |
|---|---|
| Actual Chapter 5 source and baseline confirmed | Revision `a40a54c04f6bf320072c7452e686c8a85b313c96`. Source review and native Go check recorded in 6.0. |
| R1 prerequisites accepted or explicitly pending | PostgreSQL driver, target identity, and schema privilege verified. Server version and installer provenance were not captured. |
| R2 schema and paths approved | Verbal approval covered the spec and implementation of pair `000001`. |
| R3 printed checks and known gaps approved | Developer authorized only pair `000002` and explicitly required the printed names, predicates, and known gaps. |
| Verification matrix approved | Developer requested verification of all AC3 criteria against the spec's matrix. Actual results are recorded below. |
| Scope / excluded behaviors explicit | Each implementation was limited to its two migration files. Later verification and the R3 replay were requested separately. |
| Developer approval / date | R2 and R3 implementation and the disposable-database R3 replay approved in the 2026-12-31 session. Final acceptance and Git integration were not recorded. |

**This is the requested deliverable checkpoint.** Stop here if you only want the spec. At this point no migration files or database changes have been authorized by the workbook's specification phase. Proceed to Part B only after separately approving implementation.

## Part B — Optional implementation handoff (one requirement at a time)

The older recovered Chapter 6 workbook contains complete manual execution details for installation, ownership decisions, application regression and integration. The following handoff keeps the critical approval boundaries and evidence visible; do not run it before approval.

### 6.7 — R1 resolve prerequisites manually

- Use the reviewed Chapter 6 workbook checkpoints 6.2–6.3 for the standalone CLI and local privilege gate. No app dependency changes.
- In a separate runtime terminal configure the session-only `GREENLIGHT_DB_DSN` using Chapter 5's credential-safe procedure. Do not echo or log it; local process arguments/environments can be visible.
- Confirm database identity, schema privilege and expected absence of movies and ledger before first execution. Stop if they already exist.
- No agent is authorized to run these DB actions.

### 6.8 — R2 only

Launch Codex in a different regular terminal without credentials:

```text
cd ~/playground/greenlight
env -u GREENLIGHT_DB_DSN -u PGPASSWORD -u PGSSLMODE -u PGSERVICE -u PGPASSFILE codex --sandbox workspace-write --ask-for-approval on-request
```

Paste after developer approval:

```text
Read the approved specs/ch06-sql-migrations.md and verify your current branch
is feat/ch06-sql-migrations. Implement only R2, migration 000001.
Allowed writes: migrations/000001_create_movies_table.up.sql and
migrations/000001_create_movies_table.down.sql (create migrations directory
if absent). No changes to other paths or behavior.
You may generate those local files with migrate create if available.
Do not connect to a database, run SQL/migrate up/down, read credentials,
install packages, change Go files/dependencies, edit spec/docs, invoke plugins
or skills, stage, commit, switch branches, merge or push. Stop on scope ambiguity.
Return actual changed paths, exact SQL, unverified assumptions and blockers.
Do not claim migration or runtime success. Stop after R2.
```

Close session. Inspect independently:

```bash { name=review-migration-one }
set -eu
cd "$HOME/playground/greenlight"
git status --short --branch --untracked-files=all
git diff
git diff --cached
cat migrations/000001_create_movies_table.up.sql migrations/000001_create_movies_table.down.sql
go test ./...
git diff --check
```

**Predict:** what is present after v1? Which R3 checks are still absent?

After developer SQL review and confirmed fresh local target, in the runtime terminal only:

```text
cd ~/playground/greenlight
migrate -path=./migrations -database="$GREENLIGHT_DB_DSN" up 1
migrate -path=./migrations -database="$GREENLIGHT_DB_DSN" version
psql -X "$GREENLIGHT_DB_DSN" -v ON_ERROR_STOP=1
```

```text
SELECT version, dirty FROM schema_migrations;
\d public.movies
\dt
\q
```

Expected v1 clean, seven columns, PK and defaults. Any mismatch stops R3. Record actual outputs separately. Git does not reveal whether this command ran.

### 6.9 — R3 only

Only after R2 acceptance, reopen a credential-free Codex session as before:

```text
Read the approved spec. Implement only R3, migration 000002; preserve pair 000001
and all existing behavior. Allowed writes exactly:
migrations/000002_add_movies_check_constraints.up.sql
migrations/000002_add_movies_check_constraints.down.sql
Use the printed three CHECK predicates and exact names. Do not fix their known
gaps or add constraints. Same restrictions as R2: no database execution, credentials,
tools installation, other file changes, spec/doc edits, plugins/skills or Git writes.
Return changed paths, SQL and limitations. Stop.
```

```bash { name=review-migration-two }
set -eu
cd "$HOME/playground/greenlight"
git status --short --branch --untracked-files=all
git diff
git diff --cached
cat migrations/000001_create_movies_table.up.sql migrations/000001_create_movies_table.down.sql
cat migrations/000002_add_movies_check_constraints.up.sql migrations/000002_add_movies_check_constraints.down.sql
git diff -- cmd internal go.mod go.sum
go test ./...
git diff --check
```

Compare migration 1 with the reviewed R2 SQL; preserve before/after copies if there is drift. R2 was untracked, so ordinary git diff alone cannot prove that it stayed unchanged.

Developer only, after rechecking DB identity and v1 clean:

```text
migrate -path=./migrations -database="$GREENLIGHT_DB_DSN" up 1
migrate -path=./migrations -database="$GREENLIGHT_DB_DSN" version
psql -X "$GREENLIGHT_DB_DSN" -v ON_ERROR_STOP=1
```

```text
SELECT version, dirty FROM schema_migrations;
SELECT conname, pg_get_constraintdef(oid)
FROM pg_constraint
WHERE conrelid='public.movies'::regclass ORDER BY conname;
\d public.movies
\q
```

Expected v2 clean; three named checks installed. Recheck target then repeat `migrate up` manually and record no-change behavior.

### 6.10 — Discriminating verification, not a smoke test

**Predict:** which input would expose the contradiction between positive runtime prose and the printed predicate? Which input tests SQL UNKNOWN rather than SQL NULL array?

Run the old Chapter 6 workbook's independent transaction/DO block in checkpoint 6.6 on a confirmed local lab with no other writers. It tests valid defaults, named negative runtime/year/genre violations, zero/empty acceptance and duplicate acceptance using explicit negative IDs; rollback prevents durable rows and explicit IDs avoid consuming sequence values. Extend the probes to include the current year boundary, five genres and SQL NULL per the approved acceptance matrix. Do not declare AC3.4 passed until all required cases are actually verified.

Inspect the live catalog and the ledger separately. If any expected rejection fails for the wrong reason, classify it as unexpected rather than a passing negative control. Preserve results. A migration might succeed yet not enforce a particular business requirement.

Run the previous Chapter 5 application startup and healthcheck procedure in a dedicated runtime terminal, and stop the server afterward. Recheck Go test output and protected paths. No Go query or persistence changes in Chapter 6.

Optional rollback only on a separately confirmed disposable empty database; no full down, drop, or force against this existing target.

## 6.11 — Independent Git review (no automatic commit)

```bash { name=review-final-scope }
set -eu
cd "$HOME/playground/greenlight"
git status --short --branch --untracked-files=all
git diff --check
git diff
git diff --cached
git ls-files --others --exclude-standard
for f in migrations/*.sql; do
  printf '\n--- %s ---\n' "$f"
  cat "$f"
done
git diff -- cmd internal go.mod go.sum
```

Record prior work, authorized changes, out-of-scope changes and uncertain origin separately. Preserve original evidence before correction. Stop on unexpected paths or failed checks; no reset/clean/stash. Require separate approval for scope expansion.

When all criteria pass and the developer accepts, stage only exact intended paths:

```bash { name=stage-reviewed-scope }
set -eu
cd "$HOME/playground/greenlight"
test "$(git branch --show-current)" = feat/ch06-sql-migrations
git add -- specs/ch06-sql-migrations.md migrations/000001_create_movies_table.up.sql migrations/000001_create_movies_table.down.sql migrations/000002_add_movies_check_constraints.up.sql migrations/000002_add_movies_check_constraints.down.sql
git diff --cached --check
git diff --cached --stat
git diff --cached
git status --short --branch --untracked-files=all
```

Review staged diff. Commit manually only if exact scope, no unresolved prerequisites and all required checks passed. Merge locally only by separate approval using the historical Chapter 5 fast-forward gate. Do not push. Git acceptance does not roll back or establish database state.

## Evidence receipt (actual, not predicted)

| Criterion | Command / evidence | Expected | Actual / exit | Verdict / limits |
|---|---|---|---|---|
| Baseline | Git revision and native Go check | Reviewed Chapter 5 | HEAD was `a40a54c04f6bf320072c7452e686c8a85b313c96`. `go test -mod=readonly ./...` exited 0 with three packages reporting `[no test files]`. | Source baseline and compilation verified. |
| Target | Local SQL and ownership queries | Correct identity and role | Connected to `greenlight` as `greenlight`. Database owner `postgres`, schema owner `pg_database_owner`, and `citext` observed. | psql client 16.16. Server version was not queried. |
| Spec | Read `specs/ch06-sql-migrations.md` and review the scoped requests | Approved requirements and gates | The file exists and was reviewed for both pairs. The developer approved the work in conversation. | The file still carries its draft header and blank approval fields. |
| R1 | `migrate -version`, `migrate -help`, privilege query | Standalone CLI and working PostgreSQL access | Version 4.16.2, PostgreSQL driver listed, and `CREATE` on `public` returned `t` after the developer grant. | Verified prerequisites. Installer provenance was not checked. |
| AC2.1 | Compare both `000001` files with R2 | Exact file names, columns, and rollback | Source comparison passed. Up defines all seven columns. Down drops `movies` with `IF EXISTS`. | Verified by source review. |
| AC2.2 | Developer `up 1`, ledger, and `\d public.movies` | Seven columns, PK, defaults, no R3 checks, clean v1 | Up exited 0. Ledger showed version 1 and `dirty = false`. The catalog showed the sequence-backed ID, `now()`, version default 1, and the ID primary key. No CHECK constraints were listed. | Earlier discovery found neither target relation. There is no separate immediate pre-apply snapshot for the first run. |
| AC2.3 / regression | Tracked-file comparison and native Go check | Preserve Go source and behavior | All tracked files matched the Chapter 5 baseline. `go test -mod=readonly ./...` exited 0 with no test files. | Compilation verified. Chapter 5 HTTP smoke checks were not rerun. |
| AC3.1 | Review both `000002` files and hash `000001` | Exact named predicates and rollback, R2 preserved | Up adds the three printed checks. Down drops those same three checks with `IF EXISTS`. Both R2 file hashes matched their pre-R3 values. | Verified by source review and checksums. |
| AC3.2 | Developer up and approved replay with catalog and ledger queries | Clean v1 before up and clean v2 after up | Original CLI reported `2/u add_movies_check_constraints` and exited 0. The replay captured clean v1 with zero CHECK constraints, then clean v2 with all three validated checks and matching definitions. | Verified by replay. The original run has no intervening v1 ledger snapshot. |
| AC3.3 | Repeat `migrate up` and query ledger before and after | No pending migrations, clean v2 | `no change`, exit 0. Both ledger reads showed version 2 and `dirty = false`. | Verified. |
| AC3.4 | Transaction-scoped insert probes | All acceptance matrix cases and exact errors | All 13 probes passed and psql exited 0. See results below. | Verified. |
| AC3.5 | Post-rollback row count, catalog, and Git comparison | Zero durable probe rows and no unrelated changes | Zero probe rows and zero movie rows. Catalog showed the expected relations and constraints. Tracked files matched the baseline. | Verified for the inspected state. |
| Final Git review | Branch, tracked diff, and untracked inventory | Only authorized Chapter 6 paths | `feat/ch06-sql-migrations` at the Chapter 5 baseline. No tracked diff. The Chapter 6 spec and four SQL files were untracked. | No staging, commit, merge, or push recorded. |

### AC3.4 probe results

| Input | Observed result |
|---|---|
| Valid positive runtime | Accepted with `created_at` and `version` defaults |
| Negative runtime | Rejected with `23514` on `movies_runtime_check` |
| Zero runtime | Accepted |
| Year 1887 | Rejected with `23514` on `movies_year_check` |
| Year 1888 | Accepted |
| Database current year | Accepted |
| Database current year + 1 | Rejected with `23514` on `movies_year_check` |
| One genre | Accepted |
| Five genres | Accepted |
| Six genres | Rejected with `23514` on `genres_length_check` |
| Empty non-NULL array | Accepted |
| Duplicate genres | Accepted |
| SQL NULL genres | Rejected with `23502` on the `genres` column |

The probes used explicit IDs checked for collisions, then rolled back. The
follow-up query returned zero probe rows and zero movie rows. The ledger still
showed version 2 and `dirty = false`.

- Full baseline revision is `a40a54c04f6bf320072c7452e686c8a85b313c96`.
- The developer approved R2 and R3 implementation and later approved replaying only `000002` on the disposable, empty database with no other writers.
- Developer evidence includes the schema grant, original migration output, v1 catalog, and R2 rollback. The R2 rollback removed both sample rows, and the subsequent query found no movies table or ID sequence and an empty ledger. The developer later reapplied R2.
- Agent evidence includes the baseline comparison, SQL file review, v2 catalog, repeat up, rollback-scoped probes, and the approved R3 replay. The replay started at clean v2 with zero rows, confirmed clean v1 with zero checks after down, and restored clean v2 with all three validated checks and zero rows.
- The initial migration attempts were blocked by missing schema `CREATE` privilege. The developer resolved it before the successful run. The original v1-to-v2 transition lacked an intervening ledger snapshot, so the clean v1 evidence comes from the replay.
- No Chapter 6 commit was recorded. The last verified database state was version 2, `dirty = false`, with all three R3 checks validated and zero movie rows.
- Final developer acceptance is pending.

**Authoring boundary:** this is a workbook to run on Carbon. The specification is generated on your machine by checkpoint 6.5, from your reviewed Git revision. It is not generated against an invented local baseline in ChatGPT. The prior source documents remain unchanged.

**Authoring checks:** 12 named Bash cells passed independent syntax checks. The specification-generation cell created a draft with the actual mock Git revision in a disposable mock repository and refused a second invocation without changing the draft. No real Greenlight repository, database, Codex session or migration was executed.
