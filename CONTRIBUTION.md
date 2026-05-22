# Contributing

Thanks for helping improve DockPal Agent. Keep changes small, focused, and aligned with existing Go conventions.

## Development workflow

1. Create a branch from `main`.
2. Make focused changes with clear commit messages.
3. Format Go code before committing:
   ```sh
   gofmt -w .
   ```
4. Verify the repository builds and tests pass:
   ```sh
   go test ./...
   go build -o dockpal-agent .
   ```
5. For Docker image changes, verify the image builds:
   ```sh
   docker build --build-arg VERSION=dev -t dockpal-agent:dev .
   ```
6. Open a pull request against `main`.

## Project conventions

- Keep configuration environment-based in `internal/config` with validation and defaults.
- Keep direct-mode routes in `internal/server/routes.go` under `/agent`.
- Protect authenticated routes with `auth.TokenMiddleware` unless intentionally public.
- Keep Docker operations behind `internal/docker.Client`; handlers should stay thin.
- Keep edge protocol changes in `internal/edge` compatible with DockPal server expectations.
- Keep JSON DTOs in `internal/docker/types.go` stable unless coordinating API changes.
- Validate compose project names before filesystem or container-label use.
- Do not commit secrets, tokens, generated TLS certificates, or local build outputs.

## Pull request checklist

- Code is formatted with `gofmt`.
- `go test ./...` passes.
- `go build -o dockpal-agent .` passes.
- Documentation is updated when behavior or configuration changes.
