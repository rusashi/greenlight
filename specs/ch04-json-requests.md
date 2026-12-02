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
