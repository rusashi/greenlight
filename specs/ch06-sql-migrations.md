# Specification — Greenlight Chapter 6: SQL migrations

Chapter 5 baseline: a40a54c04f6bf320072c7452e686c8a85b313c96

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
