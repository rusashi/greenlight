# Greenlight — Chapter 4: Parsing JSON Requests

> Interactive Runme workbook — specification-driven, Codex-assisted development.
> Source: `json-requests.pdf`, Chapter 4.1–4.5 (30 pages).
> Starting point: completed Chapter 3; verify live Git state, no assumed commit hash.

## How to use

Save as `docs/greenlight-ch04-json-requests.runme.md` in `~/playground/greenlight`. Open in VS Code with Runme. Execute one shell cell at a time. Codex and the long-running server belong in separate integrated terminals (`text` fences are instructions, not Runme cells). Stop the server with Ctrl+C before changing source or advancing. Review every result; no automatic commits, pushes, cleanup, skills or plugins.

Five textbook stages are retained, with 4.5 split into validation and its behavior-preserving refactor. Codex implements; you approve specifications and independently verify. No database, actual creation, 201 response, or JSON success response in this chapter: POST still prints the decoded input on success.

```mermaid
flowchart TD
  C[POST /v1/movies] --> H[createMovieHandler]
  H --> R[readJSON: bounded decoder]
  R --> U[Runtime.UnmarshalJSON]
  R -->|decode failure| B[400 JSON error]
  R -->|decoded input| M[data.Movie]
  M --> V[ValidateMovie and Validator]
  V -->|invalid| E[422 JSON error map]
  V -->|valid| S[200 plain-text input dump]
```

Final architecture; stages introduce these components incrementally.

## Checkpoint 4.0 — Verify baseline and prepare branch

```sh
set -eu
cd "$HOME/playground/greenlight"
git status --short --branch
git log -5 --oneline --decorate
go version
go env GOMOD GOWORK
go list -m
cat go.mod
for f in cmd/api/{main,routes,healthcheck,movies,helpers,errors,middleware}.go internal/data/{movies,runtime}.go; do
  printf '\n--- %s ---\n' "$f"
  sed -n '1,220p' "$f"
done
go test ./...
ss -ltnp '( sport = :4000 or sport = :3030 )'
```

Expect Chapter 3 final response envelopes, writeJSON, readIDParam, errorResponse, recoverPanic, custom Runtime.MarshalJSON, and POST placeholder. Verify Go toolchain supports omitzero (1.24+); do not change module/toolchain. If previous chapter is not merged, finish that review separately. Preserve untracked transcripts and docs. Inspect any existing Chapter 4 work; do not overwrite. The cells assume Bash and local Python 3 for independent assertions; no new Go dependency.

After confirming main is the correct clean tracked baseline, create branch (skip if already on the correct branch):

```sh
set -eu
cd "$HOME/playground/greenlight"
test "$(git branch --show-current)" = main
git diff --quiet
git diff --cached --quiet
git switch -c feat/ch04-json-requests
```

## Checkpoint 4.1.0 — Author specification

```sh
set -eu
cd "$HOME/playground/greenlight"
mkdir -p specs
(set -C; cat > specs/ch04-json-requests.md <<'SPEC'
# Specification — Chapter 4: Parsing JSON Requests

Source: Greenlight Chapter 4.1–4.5, json-requests.pdf (30 pages).
Baseline: completed Chapter 3; use actual module path (expected github.com/rusashi/greenlight), never the book's example import path.

## Requirements by stage

R1 (4.1, pp. 3–7): In createMovieHandler decode r.Body with json.NewDecoder into a pointer to an anonymous input struct: Title string, Year int32, Runtime int32, Genres []string, with lowercase JSON tags. On error call app.errorResponse with HTTP 400 and err.Error(), return. Otherwise fmt.Fprintf(w, "%+v\n", input). Omitted year and explicit zero both decode to zero. Do not close the body manually or enforce extra restrictions yet.

R2 (4.2, pp. 8–14): Add application method readJSON(w http.ResponseWriter, r *http.Request, dst any) error in helpers.go; decode once, triage with errors.As/Is. SyntaxError -> "body contains badly-formed JSON (at character %d)" using Offset; unexpected EOF -> "body contains badly-formed JSON"; UnmarshalTypeError -> "body contains incorrect JSON type for field %q" if Field nonempty, otherwise "body contains incorrect JSON type (at character %d)"; EOF -> "body must not be empty"; InvalidUnmarshalError -> panic(err) (developer mistake); default return err. Return nil on success. Add badRequestResponse(w,r,err) in errors.go delegating to errorResponse with 400 and err.Error(). Change createMovieHandler to call readJSON and badRequestResponse; preserve success dump.

R3 (4.3, pp. 15–18): Wrap body with http.MaxBytesReader(w,r.Body,1_048_576). Use a decoder with DisallowUnknownFields before first Decode. Extend triage: unknown field prefix "json: unknown field " -> trim prefix, return "body contains unknown key %s"; *http.MaxBytesError -> "body must not be larger than %d bytes" using Limit. After successful first decode, call Decode(&struct{}{}) again; anything other than io.EOF -> "body must only contain a single JSON value". Preserve exact textbook behavior including HTTP 400 rather than 413. Do not introduce extra null/duplicate-key/content-type policies or improve second-decode size classification in this chapter.

R4 (4.4, pp. 19–22): Change input.Runtime to data.Runtime (underlying int32). In internal/data/runtime.go define ErrInvalidRuntimeFormat with message "invalid runtime format" and (*Runtime).UnmarshalJSON([]byte) error. Use strconv.Unquote, strings.Split on a single space, require two parts and suffix mins; parse first part via strconv.ParseInt with base 10 and bitSize 32; on any failure return sentinel; on success assign *r = Runtime(i). Keep MarshalJSON unchanged. Numeric JSON runtime no longer accepted; negative and zero formatted runtimes decode successfully at this stage (validation comes next).

R5a (4.5, pp. 23–27): Create internal/validator/validator.go with Validator{Errors map[string]string}, New() *Validator initializing map, Valid() bool, AddError(key,message string) retaining first error per key, Check(ok bool,key,message string), PermittedValue[T comparable](value T, permittedValues ...T) bool using slices.Contains, Matches(value string,rx *regexp.Regexp) bool, Unique[T comparable](values []T) bool using a map. Include EmailRX compiled with the book's pattern (below), not yet used in movie validation. Add failedValidationResponse(w,r,errors map[string]string) calling errorResponse with HTTP 422 and the map. In createMovieHandler after successful decode initialize validator and run the following ordered checks on input; return failedValidationResponse if invalid; otherwise keep dump.

EmailRX Go interpreted string literal (one line):
"^[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+@[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?(?:\\.[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)*$"

Validation rules, in order for each key (retain first failure):
- title != "": must be provided; len(title) <= 500 bytes: must not be more than 500 bytes long.
- year != 0: must be provided; year >= 1888: must be greater than 1888; year <= int32(time.Now().Year()): must not be in the future. Preserve the book's message despite inclusive 1888 predicate.
- runtime != 0: must be provided; runtime > 0: must be a positive integer.
- genres != nil: must be provided; len >= 1: must contain at least 1 genre; len <= 5: must not contain more than 5 genres; validator.Unique: must not contain duplicate values.

R5b (4.5, pp. 27–30): Extract ordered rules into data.ValidateMovie(v *validator.Validator, movie *Movie) in internal/data/movies.go. Keep Movie fields and JSON tags unchanged. In createMovieHandler decode into the same restricted anonymous input, copy its four fields into &data.Movie, initialize validator in handler, call data.ValidateMovie and return 422 on failure. Keep fmt.Fprintf input dump on success. Do not decode directly into Movie (would allow client-supplied id/version). No persistence.

## Acceptance criteria

AC1: go test ./... passes each stage; no test files establishes compilation, not behavior.
AC2: 4.1 valid numeric runtime yields 200 text dump; missing year and explicit zero produce identical zero field; invalid JSON yields 400 JSON error.
AC3: 4.2 malformed, truncated, wrong-type, empty bodies yield clear 400 JSON errors; developer-invalid destination panic is source-reviewed, not proven by normal HTTP requests.
AC4: 4.3 unknown keys, multiple JSON values, trailing garbage, oversized valid JSON (>1048576 bytes, first decode) yield 400 with specified messages. Single value with trailing whitespace still accepted.
AC5: 4.4 formatted runtime accepted and decoded to integer; number, wrong suffix, overflow rejected with sentinel; negative format still decodes before validation.
AC6: 4.5 valid input returns 200 text; invalid business rules return 422 JSON {"error":{field:message}}; first error per field wins; missing vs empty genres distinguished; year boundary inclusive and current year dynamic; no data is persisted.
AC7: extraction preserves AC6 and earlier behavior; id/version rejected as unknown keys; existing GET healthcheck/movie, JSON 404/405, OPTIONS remain unchanged.
AC8: permitted source files only; gofmt and diff check pass; module, dependency, routes and existing response encoding preserved.

## Engineering controls (not book requirements)
- Stay on feat/ch04-json-requests. Implement only requested stage. Inspect current source and stop on conflicting state. Preserve accepted earlier changes.
- Allowed files: 4.1 cmd/api/movies.go; 4.2 cmd/api/{movies,helpers,errors}.go; 4.3 cmd/api/helpers.go; 4.4 cmd/api/movies.go and internal/data/runtime.go; 4.5a cmd/api/{movies,errors}.go and internal/validator/validator.go; 4.5b cmd/api/movies.go and internal/data/movies.go.
- No modifications to specs/docs, permanent tests, module files, other repos, skills/plugins, dependencies, Git index/branches/commits or network services. No server launch by Codex. Request approval for required sandbox access; do not bypass controls.
- Run gofmt on changed Go files, go test ./..., git diff --check. Report actual commands/results, changed files, requirement coverage and blockers. Do not claim independent HTTP acceptance.
SPEC
)
```

```sh
cd "$HOME/playground/greenlight"
cat specs/ch04-json-requests.md
git status --short --branch
```

**Gate:** approve specification before invoking Codex.

## Reusable independent verification procedure

After each Codex stage inspect its report and run this cell. Review source changes (new files require direct inspection). Then start server separately; stop it before next implementation. If port 4000 is occupied, investigate ownership, never kill unrelated processes.

```sh
set -eu
cd "$HOME/playground/greenlight"
go test ./...
git diff --check
git status --short --branch
git diff --stat
git ls-files --others --exclude-standard
ss -ltnp '( sport = :4000 )'
```

Dedicated terminal:

```text
cd ~/playground/greenlight
go run ./cmd/api
```

All requests target your own local development server only. Each stage below has a failing-on-mismatch Python standard-library acceptance cell; it prints actual status/body (truncated only for display), checks status, media type and exact error or expected dump. These are supplemental engineering checks, not textbook source changes.

## Checkpoint 4.1.1 — JSON decoding: delegate implementation

Run from repository root in a fresh Codex session in the integrated terminal.

```text
codex --sandbox workspace-write --ask-for-approval on-request --no-alt-screen \
  "Read specs/ch04-json-requests.md. Implement ONLY 4.1, requirement R1.
  Inspect branch and source before editing; stop on conflict.
  Allowed files: cmd/api/movies.go.
  Preserve previous accepted stages. Follow the engineering controls.
  Do not implement later stages or edit specs/docs/tests/module files.
  No skills, plugins, Git mutations, new dependencies or server launch.
  Run gofmt on changed Go files, go test ./..., git diff --check.
  Report actual results, changed files, requirement coverage and blockers."
```

**Gate:** review Codex report, run reusable independent compile cell, review diff, then start local server.

## Checkpoint 4.1.2 — Independently verify JSON decoding

```sh
set -eu
python3 - <<'PYTEST'
import json, urllib.request, urllib.error
URL = "http://localhost:4000/v1/movies"
def check(body, status, expected=None):
    if isinstance(body, dict): body = json.dumps(body).encode()
    if isinstance(body, str): body = body.encode()
    req = urllib.request.Request(URL, data=body, headers={"Content-Type":"application/json"}, method="POST")
    try:
        response = urllib.request.urlopen(req, timeout=10)
    except urllib.error.HTTPError as exc:
        response = exc
    with response as r:
        actual, media, raw = r.status, r.headers.get_content_type(), r.read().decode()
    print(actual, media, raw[:300].strip())
    assert actual == status, (actual, status)
    if status == 200:
        assert media == "text/plain", media
        if expected is not None: assert raw == expected + "\n", raw
    else:
        assert media == "application/json", media
        obj = json.loads(raw)
        assert set(obj) == {"error"}, obj
        if expected is not None:
            if callable(expected): assert expected(obj["error"]), obj
            else: assert obj["error"] == expected, obj
    return raw
valid = {"title":"Moana","year":2016,"runtime":107,"genres":["animation","adventure"]}
dump = "{Title:Moana Year:2016 Runtime:107 Genres:[animation adventure]}"
check(valid, 200, dump)
missing = dict(valid); del missing["year"]
a = check(missing, 200, dump.replace("Year:2016", "Year:0"))
b = check(dict(valid, year=0), 200, dump.replace("Year:2016", "Year:0"))
assert a == b
check('{"title":}', 400, lambda e: isinstance(e,str) and bool(e))
print('Stage 4.1: assertions passed')
PYTEST
```

Observe zero values; do not add validation yet. Record actual observations. Stop server with Ctrl+C before advancing; do not continue on failed checks.

## Checkpoint 4.2.1 — Managing bad requests: delegate implementation

Run from repository root in a fresh Codex session in the integrated terminal.

```text
codex --sandbox workspace-write --ask-for-approval on-request --no-alt-screen \
  "Read specs/ch04-json-requests.md. Implement ONLY 4.2, requirement R2.
  Inspect branch and source before editing; stop on conflict.
  Allowed files: cmd/api/movies.go, cmd/api/helpers.go, cmd/api/errors.go.
  Preserve previous accepted stages. Follow the engineering controls.
  Do not implement later stages or edit specs/docs/tests/module files.
  No skills, plugins, Git mutations, new dependencies or server launch.
  Run gofmt on changed Go files, go test ./..., git diff --check.
  Report actual results, changed files, requirement coverage and blockers."
```

**Gate:** review Codex report, run reusable independent compile cell, review diff, then start local server.

## Checkpoint 4.2.2 — Independently verify Managing bad requests

```sh
set -eu
python3 - <<'PYTEST'
import json, urllib.request, urllib.error
URL = "http://localhost:4000/v1/movies"
def check(body, status, expected=None):
    if isinstance(body, dict): body = json.dumps(body).encode()
    if isinstance(body, str): body = body.encode()
    req = urllib.request.Request(URL, data=body, headers={"Content-Type":"application/json"}, method="POST")
    try:
        response = urllib.request.urlopen(req, timeout=10)
    except urllib.error.HTTPError as exc:
        response = exc
    with response as r:
        actual, media, raw = r.status, r.headers.get_content_type(), r.read().decode()
    print(actual, media, raw[:300].strip())
    assert actual == status, (actual, status)
    if status == 200:
        assert media == "text/plain", media
        if expected is not None: assert raw == expected + "\n", raw
    else:
        assert media == "application/json", media
        obj = json.loads(raw)
        assert set(obj) == {"error"}, obj
        if expected is not None:
            if callable(expected): assert expected(obj["error"]), obj
            else: assert obj["error"] == expected, obj
    return raw
valid = {"title":"Moana","year":2016,"runtime":107,"genres":["animation","adventure"]}
dump = "{Title:Moana Year:2016 Runtime:107 Genres:[animation adventure]}"
check(valid, 200, dump)
check('<xml/>', 400, 'body contains badly-formed JSON (at character 1)')
check('{"title": "Moana", }', 400, lambda e: e.startswith('body contains badly-formed JSON (at character '))
check('{"title":', 400, 'body contains badly-formed JSON')
check('["foo","bar"]', 400, 'body contains incorrect JSON type (at character 1)')
check({'title':123}, 400, 'body contains incorrect JSON type for field "title"')
check(b'', 400, 'body must not be empty')
print('Stage 4.2: assertions passed')
PYTEST
```

Source-review InvalidUnmarshalError panic and preservation of Chapter 3 helpers. Record actual observations. Stop server with Ctrl+C before advancing; do not continue on failed checks.

## Checkpoint 4.3.1 — Restricting inputs: delegate implementation

Run from repository root in a fresh Codex session in the integrated terminal.

```text
codex --sandbox workspace-write --ask-for-approval on-request --no-alt-screen \
  "Read specs/ch04-json-requests.md. Implement ONLY 4.3, requirement R3.
  Inspect branch and source before editing; stop on conflict.
  Allowed files: cmd/api/helpers.go.
  Preserve previous accepted stages. Follow the engineering controls.
  Do not implement later stages or edit specs/docs/tests/module files.
  No skills, plugins, Git mutations, new dependencies or server launch.
  Run gofmt on changed Go files, go test ./..., git diff --check.
  Report actual results, changed files, requirement coverage and blockers."
```

**Gate:** review Codex report, run reusable independent compile cell, review diff, then start local server.

## Checkpoint 4.3.2 — Independently verify Restricting inputs

```sh
set -eu
python3 - <<'PYTEST'
import json, urllib.request, urllib.error
URL = "http://localhost:4000/v1/movies"
def check(body, status, expected=None):
    if isinstance(body, dict): body = json.dumps(body).encode()
    if isinstance(body, str): body = body.encode()
    req = urllib.request.Request(URL, data=body, headers={"Content-Type":"application/json"}, method="POST")
    try:
        response = urllib.request.urlopen(req, timeout=10)
    except urllib.error.HTTPError as exc:
        response = exc
    with response as r:
        actual, media, raw = r.status, r.headers.get_content_type(), r.read().decode()
    print(actual, media, raw[:300].strip())
    assert actual == status, (actual, status)
    if status == 200:
        assert media == "text/plain", media
        if expected is not None: assert raw == expected + "\n", raw
    else:
        assert media == "application/json", media
        obj = json.loads(raw)
        assert set(obj) == {"error"}, obj
        if expected is not None:
            if callable(expected): assert expected(obj["error"]), obj
            else: assert obj["error"] == expected, obj
    return raw
valid = {"title":"Moana","year":2016,"runtime":107,"genres":["animation","adventure"]}
dump = "{Title:Moana Year:2016 Runtime:107 Genres:[animation adventure]}"
check(valid, 200, dump)
check(dict(valid,rating='PG'), 400, 'body contains unknown key "rating"')
check('{"title":"Moana"}{"title":"Top Gun"}', 400, 'body must only contain a single JSON value')
check('{"title":"Moana"} :~()', 400, 'body must only contain a single JSON value')
check(json.dumps(valid)+' \n\t', 200, dump)
# Local synthetic fixture: no download, file or external service required.
check(dict(valid,title='x'*1_048_576), 400, 'body must not be larger than 1048576 bytes')
print('Stage 4.3: assertions passed')
PYTEST
```

The generated oversized fixture is local and bounded; no wget needed. Note the second-decode limitation and do not silently harden it. Record actual observations. Stop server with Ctrl+C before advancing; do not continue on failed checks.

## Checkpoint 4.4.1 — Custom JSON decoding: delegate implementation

Run from repository root in a fresh Codex session in the integrated terminal.

```text
codex --sandbox workspace-write --ask-for-approval on-request --no-alt-screen \
  "Read specs/ch04-json-requests.md. Implement ONLY 4.4, requirement R4.
  Inspect branch and source before editing; stop on conflict.
  Allowed files: cmd/api/movies.go, internal/data/runtime.go.
  Preserve previous accepted stages. Follow the engineering controls.
  Do not implement later stages or edit specs/docs/tests/module files.
  No skills, plugins, Git mutations, new dependencies or server launch.
  Run gofmt on changed Go files, go test ./..., git diff --check.
  Report actual results, changed files, requirement coverage and blockers."
```

**Gate:** review Codex report, run reusable independent compile cell, review diff, then start local server.

## Checkpoint 4.4.2 — Independently verify Custom JSON decoding

```sh
set -eu
python3 - <<'PYTEST'
import json, urllib.request, urllib.error
URL = "http://localhost:4000/v1/movies"
def check(body, status, expected=None):
    if isinstance(body, dict): body = json.dumps(body).encode()
    if isinstance(body, str): body = body.encode()
    req = urllib.request.Request(URL, data=body, headers={"Content-Type":"application/json"}, method="POST")
    try:
        response = urllib.request.urlopen(req, timeout=10)
    except urllib.error.HTTPError as exc:
        response = exc
    with response as r:
        actual, media, raw = r.status, r.headers.get_content_type(), r.read().decode()
    print(actual, media, raw[:300].strip())
    assert actual == status, (actual, status)
    if status == 200:
        assert media == "text/plain", media
        if expected is not None: assert raw == expected + "\n", raw
    else:
        assert media == "application/json", media
        obj = json.loads(raw)
        assert set(obj) == {"error"}, obj
        if expected is not None:
            if callable(expected): assert expected(obj["error"]), obj
            else: assert obj["error"] == expected, obj
    return raw
valid = {"title":"Moana","year":2016,"runtime":107,"genres":["animation","adventure"]}
dump = "{Title:Moana Year:2016 Runtime:107 Genres:[animation adventure]}"
check(dict(valid,runtime='107 mins'), 200, dump)
for bad in [107,'107 minutes','107  mins','2147483648 mins',None]:
    check(dict(valid,runtime=bad), 400, 'invalid runtime format')
check(dict(valid,runtime='-123 mins'), 200, dump.replace('Runtime:107','Runtime:-123'))
check(dict(valid,runtime='0 mins'), 200, dump.replace('Runtime:107','Runtime:0'))
print('Stage 4.4: assertions passed')
PYTEST
```

Review pointer receiver and unchanged MarshalJSON. Numeric runtime acceptance intentionally changes here. Record actual observations. Stop server with Ctrl+C before advancing; do not continue on failed checks.

## Checkpoint 4.5a.1 — Validating JSON input: delegate implementation

Run from repository root in a fresh Codex session in the integrated terminal.

```text
codex --sandbox workspace-write --ask-for-approval on-request --no-alt-screen \
  "Read specs/ch04-json-requests.md. Implement ONLY 4.5a, requirement R5a.
  Inspect branch and source before editing; stop on conflict.
  Allowed files: cmd/api/movies.go, cmd/api/errors.go, internal/validator/validator.go.
  Preserve previous accepted stages. Follow the engineering controls.
  Do not implement later stages or edit specs/docs/tests/module files.
  No skills, plugins, Git mutations, new dependencies or server launch.
  Run gofmt on changed Go files, go test ./..., git diff --check.
  Report actual results, changed files, requirement coverage and blockers."
```

**Gate:** review Codex report, run reusable independent compile cell, review diff, then start local server.

## Checkpoint 4.5a.2 — Independently verify Validating JSON input

```sh
set -eu
python3 - <<'PYTEST'
import json, urllib.request, urllib.error
URL = "http://localhost:4000/v1/movies"
def check(body, status, expected=None):
    if isinstance(body, dict): body = json.dumps(body).encode()
    if isinstance(body, str): body = body.encode()
    req = urllib.request.Request(URL, data=body, headers={"Content-Type":"application/json"}, method="POST")
    try:
        response = urllib.request.urlopen(req, timeout=10)
    except urllib.error.HTTPError as exc:
        response = exc
    with response as r:
        actual, media, raw = r.status, r.headers.get_content_type(), r.read().decode()
    print(actual, media, raw[:300].strip())
    assert actual == status, (actual, status)
    if status == 200:
        assert media == "text/plain", media
        if expected is not None: assert raw == expected + "\n", raw
    else:
        assert media == "application/json", media
        obj = json.loads(raw)
        assert set(obj) == {"error"}, obj
        if expected is not None:
            if callable(expected): assert expected(obj["error"]), obj
            else: assert obj["error"] == expected, obj
    return raw
valid = {"title":"Moana","year":2016,"runtime":107,"genres":["animation","adventure"]}
dump = "{Title:Moana Year:2016 Runtime:107 Genres:[animation adventure]}"
valid['runtime'] = '107 mins'
check(valid, 200, dump)
check({'title':'','year':1000,'runtime':'-123 mins','genres':['sci-fi','sci-fi']}, 422,
      {'title':'must be provided','year':'must be greater than 1888','runtime':'must be a positive integer','genres':'must not contain duplicate values'})
check({}, 422, {k:'must be provided' for k in ('title','year','runtime','genres')})
check(dict(valid,genres=[]), 422, {'genres':'must contain at least 1 genre'})
check(dict(valid,runtime='0 mins'), 422, {'runtime':'must be provided'})
print('Stage 4.5a: assertions passed')
PYTEST
```

Review reusable helpers and ordered checks. Retain first error per field. Record actual observations. Stop server with Ctrl+C before advancing; do not continue on failed checks.

## Checkpoint 4.5b.1 — Extract reusable validation: delegate implementation

Run from repository root in a fresh Codex session in the integrated terminal.

```text
codex --sandbox workspace-write --ask-for-approval on-request --no-alt-screen \
  "Read specs/ch04-json-requests.md. Implement ONLY 4.5b, requirement R5b.
  Inspect branch and source before editing; stop on conflict.
  Allowed files: cmd/api/movies.go, internal/data/movies.go.
  Preserve previous accepted stages. Follow the engineering controls.
  Do not implement later stages or edit specs/docs/tests/module files.
  No skills, plugins, Git mutations, new dependencies or server launch.
  Run gofmt on changed Go files, go test ./..., git diff --check.
  Report actual results, changed files, requirement coverage and blockers."
```

**Gate:** review Codex report, run reusable independent compile cell, review diff, then start local server.

## Checkpoint 4.5b.2 — Independently verify Extract reusable validation

```sh
set -eu
python3 - <<'PYTEST'
import json, urllib.request, urllib.error
URL = "http://localhost:4000/v1/movies"
def check(body, status, expected=None):
    if isinstance(body, dict): body = json.dumps(body).encode()
    if isinstance(body, str): body = body.encode()
    req = urllib.request.Request(URL, data=body, headers={"Content-Type":"application/json"}, method="POST")
    try:
        response = urllib.request.urlopen(req, timeout=10)
    except urllib.error.HTTPError as exc:
        response = exc
    with response as r:
        actual, media, raw = r.status, r.headers.get_content_type(), r.read().decode()
    print(actual, media, raw[:300].strip())
    assert actual == status, (actual, status)
    if status == 200:
        assert media == "text/plain", media
        if expected is not None: assert raw == expected + "\n", raw
    else:
        assert media == "application/json", media
        obj = json.loads(raw)
        assert set(obj) == {"error"}, obj
        if expected is not None:
            if callable(expected): assert expected(obj["error"]), obj
            else: assert obj["error"] == expected, obj
    return raw
valid = {"title":"Moana","year":2016,"runtime":107,"genres":["animation","adventure"]}
dump = "{Title:Moana Year:2016 Runtime:107 Genres:[animation adventure]}"
valid['runtime'] = '107 mins'
check(valid, 200, dump)
check({'title':'','year':1000,'runtime':'-123 mins','genres':['sci-fi','sci-fi']}, 422,
      {'title':'must be provided','year':'must be greater than 1888','runtime':'must be a positive integer','genres':'must not contain duplicate values'})
check({}, 422, {k:'must be provided' for k in ('title','year','runtime','genres')})
for key in ('id','version'):
    check(dict(valid, **{key:1}), 400, f'body contains unknown key "{key}"')
print('Stage 4.5b: assertions passed')
PYTEST
```

Confirm input-to-Movie copy, validation in data package, no duplicated rules and unchanged success dump. Record actual observations. Stop server with Ctrl+C before advancing; do not continue on failed checks.

## Checkpoint 4.6 — Final independent acceptance

Start final server with default settings. Supplemental boundary and regression assertions below use one local server, no persistent fixtures or new dependencies. Current-year expectation assumes server and verifier share local date; if running across New Year, inspect the server clock.

```sh
set -eu
python3 - <<'PYTEST'
import json, urllib.request, urllib.error
URL = "http://localhost:4000/v1/movies"
def check(body, status, expected=None):
    if isinstance(body, dict): body = json.dumps(body).encode()
    if isinstance(body, str): body = body.encode()
    req = urllib.request.Request(URL, data=body, headers={"Content-Type":"application/json"}, method="POST")
    try:
        response = urllib.request.urlopen(req, timeout=10)
    except urllib.error.HTTPError as exc:
        response = exc
    with response as r:
        actual, media, raw = r.status, r.headers.get_content_type(), r.read().decode()
    print(actual, media, raw[:300].strip())
    assert actual == status, (actual, status)
    if status == 200:
        assert media == "text/plain", media
        if expected is not None: assert raw == expected + "\n", raw
    else:
        assert media == "application/json", media
        obj = json.loads(raw)
        assert set(obj) == {"error"}, obj
        if expected is not None:
            if callable(expected): assert expected(obj["error"]), obj
            else: assert obj["error"] == expected, obj
    return raw
valid = {"title":"Moana","year":2016,"runtime":107,"genres":["animation","adventure"]}
dump = "{Title:Moana Year:2016 Runtime:107 Genres:[animation adventure]}"
from datetime import date
valid['runtime']='107 mins'
check(valid,200,dump)
check(dict(valid,year=1888),200,dump.replace('Year:2016','Year:1888'))
check(dict(valid,year=date.today().year),200,dump.replace('Year:2016',f'Year:{date.today().year}'))
for changes, errors in [
    ({'title':'é'*251},{'title':'must not be more than 500 bytes long'}),
    ({'year':1887},{'year':'must be greater than 1888'}),
    ({'year':date.today().year+1},{'year':'must not be in the future'}),
    ({'runtime':'0 mins'},{'runtime':'must be provided'}),
    ({'runtime':'-1 mins'},{'runtime':'must be a positive integer'}),
    ({'genres':None},{'genres':'must be provided'}),
    ({'genres':[]},{'genres':'must contain at least 1 genre'}),
    ({'genres':['a','b','c','d','e','f']},{'genres':'must not contain more than 5 genres'}),
    ({'genres':['a','a']},{'genres':'must not contain duplicate values'}),
    ({'genres':['a']*6},{'genres':'must not contain more than 5 genres'}),
]: check(dict(valid,**changes),422,errors)
check(dict(valid,title='x'*500),200,dump.replace('Title:Moana','Title:'+'x'*500))
check(dict(valid,genres=['a','b','c','d','e']),200,dump.replace('animation adventure','a b c d e'))
check({},422,{k:'must be provided' for k in ('title','year','runtime','genres')})
check(b'',400,'body must not be empty')
check('{"title":',400,'body contains badly-formed JSON')
check({'title':123},400,'body contains incorrect JSON type for field "title"')
check(dict(valid,runtime=107),400,'invalid runtime format')
check(dict(valid,runtime='2147483648 mins'),400,'invalid runtime format')
for key in ('id','version','rating'):
    check(dict(valid,**{key:1}),400,f'body contains unknown key "{key}"')
check(json.dumps(valid)+'{}',400,'body must only contain a single JSON value')
check(json.dumps(valid)+' junk',400,'body must only contain a single JSON value')
check(json.dumps(valid)+' \n',200,dump)
check(dict(valid,title='x'*1_048_576),400,'body must not be larger than 1048576 bytes')
# Exactly the limit should reach business validation; one byte more inside JSON should fail decoding.
empty=json.dumps(dict(valid,title=''),separators=(',',':')).encode()
for size in (1_048_576,1_048_577):
    body=json.dumps(dict(valid,title='x'*(size-len(empty))),separators=(',',':')).encode()
    assert len(body)==size
    if size==1_048_576: check(body,422,{'title':'must not be more than 500 bytes long'})
    else: check(body,400,'body must not be larger than 1048576 bytes')

def get(path,status,expected=None,method='GET'):
    try: response=urllib.request.urlopen(urllib.request.Request('http://localhost:4000'+path,method=method),timeout=5)
    except urllib.error.HTTPError as exc: response=exc
    with response as r:
        raw=r.read(); print(method,path,r.status,raw[:300])
        assert r.status==status
        if expected is not None:
            assert r.headers.get_content_type()=='application/json'
            assert json.loads(raw)==expected
        if status==405 or method=='OPTIONS':
            assert {'GET','OPTIONS'} <= {x.strip() for x in r.headers.get('Allow','').split(',')}
get('/v1/healthcheck',200,{'status':'available','system_info':{'environment':'development','version':'1.0.0'}})
get('/v1/movies/123',200,{'movie':{'id':123,'title':'Casablanca','runtime':'102 mins','genres':['drama','romance','war'],'version':1}})
for path in ['/missing','/v1/movies/abc','/v1/movies/0','/v1/movies/-1','/v1/movies/9223372036854775808']:
    get(path,404,{'error':'the requested resource could not be found'})
get('/v1/healthcheck',405,{'error':'the PUT method is not supported for this resource'},'PUT')
get('/v1/healthcheck',200,method='OPTIONS')
print('Final acceptance assertions passed')
PYTEST
```

Stop server with Ctrl+C. A failed assertion is a blocker, not permission to alter the specification. Investigate before committing.

## Checkpoint 4.7 — Evidence boundary and source review

```sh
set -eu
cd "$HOME/playground/greenlight"
go test ./...
git diff --check
git status --short --branch
git diff -- cmd/api/movies.go cmd/api/helpers.go cmd/api/errors.go internal/data/runtime.go internal/data/movies.go
sed -n '1,240p' internal/validator/validator.go
git diff HEAD -- go.mod go.sum cmd/api/main.go cmd/api/routes.go cmd/api/middleware.go cmd/api/healthcheck.go
git ls-files --others --exclude-standard
```

Expect only five modified Go files and one new validator file, plus approved spec/workbook. Protected-file diff should be empty. Review all untracked files directly. Check that readJSON distinguishes client failures from programmer mistakes, preserves Chapter 3 helpers, and that validation rules live in ValidateMovie after extraction.

| Evidence | Establishes | Does not establish |
|---|---|---|
| go test ./... with no test files | Buildability | Behavior |
| HTTP 400 cases | Tested decoding errors | All possible JSON inputs |
| HTTP 422 cases | Tested business-rule rejection | Persistence or production readiness |
| 200 input dump | Decoding and validation success | Movie creation |
| Source review | Intended call path, helper signatures and first-error policy | Executed panic/recovery or unused helpers |

Known textbook boundaries: decoder accepts case-insensitive field matching and duplicate known keys; null handling is not comprehensively hardened; second Decode maps non-EOF errors to single-value message even if due to size. No new content-type enforcement or genre vocabulary/whitespace rules. Do not silently fix these in this chapter. Panic behavior, EmailRX, Matches, PermittedValue and all possible input combinations remain unverified by these HTTP checks.

## Checkpoint 4.8 — Selectively stage after approval

```sh
set -eu
cd "$HOME/playground/greenlight"
test "$(git branch --show-current)" = feat/ch04-json-requests
git add -- cmd/api/movies.go cmd/api/helpers.go cmd/api/errors.go internal/data/runtime.go internal/data/movies.go internal/validator/validator.go specs/ch04-json-requests.md docs/greenlight-ch04-json-requests.runme.md
git diff --cached --check
git diff --cached --stat
git diff --cached
git status --short --branch
```

Do not use git add .; preserve unrelated artifacts. Stop if staged files include anything else. Review the full staged diff.

## Checkpoint 4.9 — Commit verified chapter

Only after explicit user review and accepted results:

```sh
set -eu
cd "$HOME/playground/greenlight"
test "$(git branch --show-current)" = feat/ch04-json-requests
git commit -m "Implement Greenlight Chapter 4 JSON requests"
git status --short --branch
```

## Checkpoint 4.10 — Check fast-forward eligibility

```sh
set -eu
cd "$HOME/playground/greenlight"
git merge-base --is-ancestor main HEAD
echo 'Fast-forward merge is possible'
```

## Checkpoint 4.11 — Merge locally, only after approval

```sh
set -eu
cd "$HOME/playground/greenlight"
test "$(git branch --show-current)" = feat/ch04-json-requests
git diff --quiet
git diff --cached --quiet
git switch main
git merge --ff-only feat/ch04-json-requests
git status --short --branch
git log -3 --oneline --decorate
```

Optional local branch deletion only after verifying merged state:

```sh
set -eu
cd "$HOME/playground/greenlight"
test "$(git branch --show-current)" = main
git merge-base --is-ancestor feat/ch04-json-requests main
git branch -d feat/ch04-json-requests
```

No push. Preserve transcripts and evidence.

## Development log (fill from observed results)

| Stage | Implementation report | Independent acceptance | Commit/notes |
|---|---|---|---|
| 4.1 | Pending | Pending | |
| 4.2 | Pending | Pending | |
| 4.3 | Pending | Pending | |
| 4.4 | Pending | Pending | |
| 4.5a | Pending | Pending | |
| 4.5b | Pending | Pending | |
| Final | Pending | Pending | |

Learning notes: decoding maps wire input to a restricted transport struct; custom decoding controls representation, not business validity; 400 means decoding failed and 422 means decoded data violates business rules. Validator is an accumulator passed to domain validation, not an HTTP response writer. The handler owns transport and response; the data package owns reusable rules. The 200 dump is deliberately not persistence.
