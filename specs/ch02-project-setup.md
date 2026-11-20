# Specification — Chapter 2.1: Project Setup

## Source

Project Setup and Skeleton Structure.

## Module

github.com/rusashi/greenlight

## Required structure

greenlight/
├── bin/
├── cmd/
│   └── api/
│       └── main.go
├── internal/
├── migrations/
├── remote/
├── go.mod
└── Makefile

## Requirements

R1. Initialize the Go module as github.com/rusashi/greenlight.

R2. Create the directories:
- bin
- cmd/api
- internal
- migrations
- remote

R3. Create an empty Makefile.

R4. Implement cmd/api/main.go using package main.

R5. The program prints exactly:
Hello world!

## Acceptance criteria

AC1. go.mod declares github.com/rusashi/greenlight.

AC2. All required directories exist.

AC3. go run ./cmd/api prints exactly:
Hello world!

AC4. go test ./... succeeds.

AC5. No HTTP server, database, external dependencies,
or functionality from later chapters is introduced.

## Development constraints

- Implement only Chapter 2.1.
- Work on feat/ch02-project-setup.
- Do not modify unrelated repositories.
- Do not activate Harvester or Compound Engineering skills.
- Do not commit, merge, or push automatically.
- The user performs independent verification before merging.
