# Contributing to DockPal Agent

Thanks for helping improve DockPal Agent. This project is a Go-based Docker proxy and host reporter for DockPal, with direct and edge connection modes.

## Project layout

- `main.go` starts the agent, handles commands, config loading, shutdown, and health checks.
- `internal/config` loads environment-based configuration and build version data.
- `internal/server` exposes direct-mode HTTP routes.
- `internal/edge` handles edge-mode websocket communication.
- `internal/docker` wraps Docker API, compose, files, image, container, and deploy behavior.
- `internal/host` reports host information and stats.
- `internal/auth` handles request authentication.
- `internal/enroll` handles enrollment handshake behavior.
- `.github/workflows/docker.yml` builds the Docker image for pull requests, `main`, and release tags.

## Local setup

1. Install Go `1.25.x`.
2. Install Docker if your change touches Docker client behavior.
3. Clone the repository and enter it.
4. Download modules:

   ```sh
   go mod download
   ```

5. Run checks before opening a pull request:

   ```sh
   gofmt -w .
   go test ./...
   go build ./...
   ```

Do not change `go.mod` or `go.sum` unless the change needs a dependency update.

## Coding guidelines

- Keep changes small and focused.
- Use idiomatic Go and run `gofmt` on changed Go files.
- Prefer clear errors with context, using patterns like `fmt.Errorf("...: %w", err)`.
- Keep HTTP responses consistent with existing JSON helpers and avoid exposing internal errors to clients.
- Keep configuration environment-driven. Document new environment variables in README updates.
- Add or update tests for behavior changes when practical.
- Avoid broad rewrites or unrelated formatting changes.

## Documentation changes

- Keep docs concise and project-specific.
- Match existing command names, environment variables, ports, image names, and paths.
- Include security impact when documenting direct mode, edge mode, tokens, TLS, Docker socket access, or host data.

## Security-sensitive behavior

DockPal Agent can access Docker and host information. Treat these areas carefully:

- Never log or expose `DOCKPAL_TOKEN`, enrollment secrets, TLS private keys, Docker credentials, or other secrets.
- Do not weaken authentication, authorization, TLS, websocket validation, or Docker socket handling without explicit rationale.
- Preserve direct-mode TLS behavior. If using self-signed certificates or `InsecureSkipVerify`, explain why and keep scope narrow.
- Validate and constrain file, compose, container, image, and deploy inputs that may affect the host.
- Avoid leaking internal Docker errors, host paths, environment values, or network details in API responses.
- Report suspected vulnerabilities privately to maintainers instead of opening a public issue.

## Pull request checklist

Before submitting a PR:

- Describe problem, solution, and user impact.
- Note whether change affects direct mode, edge mode, Docker operations, auth, enrollment, or host reporting.
- Include test results for `go test ./...` and `go build ./...`.
- Include Docker workflow impact if image build behavior changes.
- Keep PR limited to related code and documentation.
- Link related issues or follow-up work when relevant.

The existing GitHub workflow builds Docker images for pull requests and publishes only on non-PR events. Keep workflow changes minimal and aligned with that behavior.
