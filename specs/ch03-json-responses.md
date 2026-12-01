# Specification — Chapter 3: Sending JSON Responses

Source: Greenlight Chapter 3.1–3.6, json-responses(1).pdf.
Baseline: completed Chapter 2.3; module github.com/rusashi/greenlight (verify live module and use its actual import path).

## Requirements by implementation stage

R1 (3.1, pp. 3–7): Change only healthcheck.go. Build fixed-format JSON using a raw string and fmt.Sprintf with %q for environment and version. Set Content-Type to application/json before writing bytes. Preserve status available, configured environment and version. No charset parameter. This is an intermediate learning step, not the final encoder.

R2 (3.2, pp. 8–16): Replace fixed-format JSON with map[string]string and json.Marshal. Extract (*application).writeJSON(w http.ResponseWriter, status int, data any, headers http.Header) error into helpers.go, preserving readIDParam. Marshal before modifying headers; return encoding error; append newline; copy arbitrary header values with range; set Content-Type application/json; write status then body. Follow the book's write-error handling (it does not return w.Write errors). Healthcheck delegates to helper; on encoding failure log and send generic HTTP 500 using http.Error for now. Do not replace Marshal with Encoder or iterator alternatives.

R3 (3.3, pp. 17–25): Create internal/data/movies.go, package data, exported Movie fields: ID int64, CreatedAt time.Time, Title string, Year int32, Runtime int32, Genres []string, Version int32. JSON tags: id, -, title, year,omitzero, runtime,omitzero, genres,omitzero, version. Show handler uses readIDParam, returns http.NotFound on invalid ID, constructs dummy Movie with requested ID, time.Now(), Casablanca, 102, drama/romance/war, version 1; leave Year zero. Send 200 with writeJSON, log and generic http.Error on encoding failure. Keep createMovieHandler unchanged. Use actual repository module path, not the book's module. No database.

R4 (3.4, pp. 26–32): Define type envelope map[string]any. Change writeJSON data parameter to envelope and encode with json.MarshalIndent(data, "", "\t"); keep newline and header order. Movie response becomes envelope{"movie": movie}. Healthcheck uses status at top level and system_info containing environment/version. No error-response redesign yet.

R5 (3.5, pp. 33–38): Create internal/data/runtime.go defining Runtime int32 and value-receiver MarshalJSON() ([]byte,error). Format "%d mins", quote with strconv.Quote, return byte slice and nil. Change Movie.Runtime to Runtime; preserve runtime,omitzero tag (zero omitted before marshaling). Do not implement alternative Movie.MarshalJSON approaches or JSON decoding.

R6 (3.6, pp. 39–47): Create errors.go with application methods logError(r,err), errorResponse(w,r,status,message any), serverErrorResponse(w,r,err), notFoundResponse(w,r), methodNotAllowedResponse(w,r). Log detailed errors with method and uri (r.URL.RequestURI()). errorResponse writes envelope{"error": message}; on encoding failure log and fall back to empty 500. serverErrorResponse logs internal error and returns generic lower-case message: the server encountered a problem and could not process your request. notFoundResponse returns 404 and: the requested resource could not be found. methodNotAllowedResponse returns 405 and: the <METHOD> method is not supported for this resource. Replace plain-text error calls in healthcheck/showMovie handlers. Configure router.NotFound and router.MethodNotAllowed using http.HandlerFunc adapters; preserve three existing routes and automatic Allow/OPTIONS. Create middleware.go with recoverPanic(next http.Handler) http.Handler: deferred recover in same goroutine; on panic set Connection: close, normalize error via fmt.Errorf as in book, call serverErrorResponse; otherwise delegate next.ServeHTTP. Wrap router with app.recoverPanic(router). No deliberate panic in production handlers.

## Acceptance criteria
AC1: go test ./... succeeds at each stage; no test files means compilation only.
AC2: 3.1 and 3.2 healthcheck returns 200/application/json with flat status, environment and version; 3.2 includes trailing newline.
AC3: 3.3 movie response is flat JSON with requested id, title Casablanca, numeric runtime 102, genres in book order, version 1; no year or created_at.
AC4: 3.4 healthcheck nests environment/version under system_info; movie nested under movie; tab indentation and final newline.
AC5: 3.5 runtime is JSON string "102 mins"; tags still omit zero Runtime and nil Genres, but not initialized empty Genres (source review; supplemental probe optional).
AC6: 3.6 unknown path and malformed/nonpositive IDs yield 404 JSON error; PUT healthcheck yields 405 JSON error and Allow includes GET and OPTIONS.
AC7: POST movies stays plain text; OPTIONS remains successful; custom port/env still works; main.go, module and dependency versions unchanged.
AC8: review panic middleware and error fallback; normal requests cannot establish recovery or encoding-failure behavior. Optional isolated supplemental tests can verify those separately.
AC9: gofmt and git diff --check pass; scope matches approved files; no unrelated edits.

## Engineering controls (not book requirements)
- Implement only the requested stage. Read current code and spec before edits; stop on conflicting state or wrong branch.
- Allowed files by stage: 3.1 healthcheck.go; 3.2 healthcheck.go/helpers.go; 3.3 movies.go/internal/data/movies.go; 3.4 helpers.go/healthcheck.go/movies.go; 3.5 internal/data/movies.go/runtime.go; 3.6 cmd/api/errors.go/middleware.go/routes.go/healthcheck.go/movies.go. All unqualified API files under cmd/api.
- Do not edit specs, docs, tests, go.mod, go.sum, main.go or other repositories. No new dependencies, future features, skills/plugins, Git mutations or cleanup.
- Run gofmt on changed Go files, go test ./..., git diff --check; report actual results, files changed, requirement coverage, unresolved checks and blockers. Never claim runtime acceptance from compilation alone.
- Do not start long-running server; request approval for needed sandbox access rather than bypassing controls.
