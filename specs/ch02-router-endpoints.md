# Specification — Chapter 2.3: API Endpoints and RESTful Routing

## Source and starting point
Greenlight Chapter 2.3, following the Chapter 2.2 HTTP server.
Module: github.com/rusashi/greenlight.

## Required implementation
R1. Add github.com/julienschmidt/httprouter v1.3.0 (the chapter example). Update go.mod and go.sum as required. No unrelated dependencies.
R2. Create cmd/api/routes.go with (*application).routes() http.Handler. Construct httprouter.New() and register exactly:
- GET /v1/healthcheck → app.healthcheckHandler
- POST /v1/movies → app.createMovieHandler
- GET /v1/movies/:id → app.showMovieHandler
Use router.HandlerFunc and return the router.
R3. Remove the old ServeMux setup in cmd/api/main.go and use Handler: app.routes(). Preserve existing flags, configuration, logger, version, timeouts and startup/error handling. Preserve healthcheck.go unchanged.
R4. Create cmd/api/movies.go. createMovieHandler writes `create a new movie` followed by a newline using fmt.Fprintln.
R5. showMovieHandler calls app.readIDParam(r). On error, call http.NotFound(w, r) and return. Otherwise write `show the details of movie <id>` followed by a newline using fmt.Fprintf.
R6. Create cmd/api/helpers.go with (*application).readIDParam(r *http.Request) (int64, error). Retrieve the route parameter using httprouter.ParamsFromContext(r.Context()). Parse params.ByName("id") with strconv.ParseInt using base 10 and 64 bits. Return 0 and errors.New("invalid id parameter") on parsing error or id < 1; otherwise return id, nil.
R7. Retain default httprouter method handling, including automatic OPTIONS. Do not implement future routes, persistence, JSON, middleware or test infrastructure.

## Acceptance criteria
AC1. go test ./... succeeds; [no test files] is acceptable as compilation evidence only.
AC2. Default server starts on port 4000, environment development. GET /v1/healthcheck returns 200 and the unchanged three lines: status: available; environment: development; version: 1.0.0 (each on its own line).
AC3. POST /v1/movies returns 200 and `create a new movie` plus newline.
AC4. GET /v1/movies/123 returns 200 and `show the details of movie 123` plus newline.
AC5. GET /v1/movies/abc and /v1/movies/-1 return 404. Additional boundary checks: /0 and /9223372036854775808 return 404.
AC6. POST /v1/healthcheck returns 405; OPTIONS /v1/healthcheck returns 200. Both include Allow with GET and OPTIONS.
AC7. Source review confirms only the three routes, reusable helper, unchanged healthcheck and preserved server configuration. Module path remains unchanged.
AC8. git diff --check succeeds and no unrelated source changes are introduced.

## Engineering controls (not textbook requirements)
- Stay on the prepared feature branch. Inspect status before editing; stop if existing work conflicts.
- Modify only cmd/api/main.go, cmd/api/routes.go, cmd/api/movies.go, cmd/api/helpers.go, go.mod and go.sum.
- Do not change specs, documentation, other repositories, transcripts or evidence.
- No external plugins or skills. No commit, staging, branch switch, merge, push or cleanup.
- Request approval for dependency download if needed; do not bypass sandbox controls.
- Run gofmt and go test ./...; report actual outcomes and blockers.
- Do not start a long-running server. User independently verifies runtime and reviews before committing.
