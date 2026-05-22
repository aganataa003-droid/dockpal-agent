# DockPal Agent

## Overview

DockPal Agent is a lightweight Go service that exposes Docker host management capabilities to a DockPal server. It supports two runtime modes:

- **Direct mode**: starts a local HTTP/HTTPS API, mounted at `/agent`, listening on `:9273` by default.
- **Edge mode**: opens an outbound WebSocket connection to a DockPal edge server and executes relayed commands locally.

The agent wraps the Docker/Moby SDK for container, image, compose-style deployment, file, log, and stats operations. It also reports host metadata and runtime statistics from the OS, cgroups, `/proc`, and filesystem data.

## Technology and module

- Go module: `github.com/sdldev/dockpal-agent`
- Go version: `1.25.0`
- Main dependencies:
  - `github.com/moby/moby` SDK packages for Docker daemon access
  - `github.com/go-chi/chi/v5` for direct-mode routing and middleware
  - `github.com/gorilla/websocket` for edge transport and streaming endpoints
  - `gopkg.in/yaml.v3` for compose YAML parsing

## Project structure

```text
.
├── main.go                 # CLI entrypoint, config load, Docker client setup, mode selection
├── Dockerfile              # Multi-stage static binary build and Alpine runtime image
├── internal/
│   ├── auth/               # Bearer/query token auth middleware
│   ├── config/             # Environment-based configuration and build-time Version
│   ├── docker/             # Docker SDK wrapper and DTOs
│   ├── edge/               # Outbound WebSocket edge client and protocol messages
│   ├── enroll/             # Enrollment response with host/Docker/agent metadata
│   ├── host/               # Host info and stats collection
│   └── server/             # Direct-mode HTTP API, TLS cert handling, WebSocket streams
├── README.md
└── CLAUDE.md
```

## Runtime flow

1. `main.go` handles utility commands: `version`, `healthcheck`, and `help`.
2. Normal startup calls `config.Load()`, which reads environment variables and validates the selected mode.
3. A Docker client is created from `DOCKPAL_DOCKER_SOCKET` or Docker environment defaults.
4. The process installs signal handling for graceful shutdown on `SIGINT`/`SIGTERM`.
5. Based on `DOCKPAL_MODE`:
   - `direct`: `internal/server` starts the `/agent` API, optionally with generated self-signed TLS certificates.
   - `edge`: `internal/edge` connects to `DOCKPAL_EDGE_SERVER`, enrolls with the token, sends heartbeats, reconnects on failure, and dispatches incoming requests to Docker operations.

## Configuration

Configuration is environment-only.

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `DOCKPAL_MODE` | Yes | - | Must be `direct` or `edge`. |
| `DOCKPAL_TOKEN` | Yes | - | Shared token used for enrollment and API authorization. |
| `DOCKPAL_DIRECT_LISTEN` | Direct mode | `:9273` | Listen address for direct HTTP(S) server. |
| `DOCKPAL_DIRECT_TLS` | No | `true` | Enables TLS in direct mode. `false`, `0`, or `no` disables it for healthcheck URL selection. |
| `DOCKPAL_TLS_CERT_DIR` | No | `/opt/dockpal-agent` in server TLS helper | Directory for `cert.pem` and `key.pem`; generated if missing. |
| `DOCKPAL_EDGE_SERVER` | Edge mode | - | WebSocket server URL, for example `wss://dockpal.example.com:3012`. |
| `DOCKPAL_EDGE_RECONNECT` | No | `5s` | Edge reconnect interval parsed as a Go duration. |
| `DOCKPAL_EDGE_HEARTBEAT` | No | `30s` | Edge heartbeat interval parsed as a Go duration. |
| `DOCKPAL_DOCKER_SOCKET` | No | `/var/run/docker.sock` | Docker Unix socket path. |

`internal/config.Version` defaults to `0.1.0` and can be overridden at build time with `-ldflags`.

## Main components

### `internal/server`

Direct-mode HTTP API. Public route:

- `GET /agent/ping` checks Docker daemon reachability.

All other `/agent` routes use token auth via `Authorization: Bearer <token>`; WebSocket routes can also pass `?token=<token>`. Route groups cover:

- Enrollment: `POST /agent/enroll`
- Containers: list, inspect, start, stop, restart, remove, edit, stats, logs, stats WebSocket
- Deployments: compose deploy, streamed deploy session, compose stop/remove
- Images: list, pull, remove
- Files: list, read, write, upload, download, delete, and container file write
- Host: info and stats

Direct TLS is enabled by default. If certificate files do not exist, the server creates a self-signed ECDSA certificate.

### `internal/edge`

Outbound WebSocket client for edge mode. It sends an enrollment message containing the configured token, sends periodic heartbeat messages with the agent version, and handles `AgentRequest` messages by translating request method/path/body/query into Docker or host operations. Streaming responses are sent as chunked `AgentResponse` messages.

### `internal/docker`

Docker abstraction layer and API DTOs. It includes:

- Container lifecycle, inspection, stats, logs, and edit operations
- Image listing, pulling with optional registry auth, and removal
- Compose YAML parsing and simplified deployment using Docker containers
- Streamed deploy sessions with user-facing `DeployEvent` messages
- Container file operations using Docker exec and base64 transfer helpers

Compose deployments write files under `/opt/dockpal-agent/compose` and label containers with project/service metadata for later stop/remove operations.

### `internal/host`

Collects static host info (`hostname`, OS, CPU count, memory total, Docker version) and runtime stats (CPU, memory, disk) for API and enrollment responses.

### `internal/auth` and `internal/enroll`

Auth validates the shared token with constant-time comparison from a Bearer header or WebSocket query token. Enrollment returns host, Docker, and agent version metadata after auth succeeds.

## Usage

Build locally:

```sh
go build -o dockpal-agent .
```

Build with version metadata:

```sh
go build -ldflags="-X github.com/sdldev/dockpal-agent/internal/config.Version=dev" -o dockpal-agent .
```

Run direct mode:

```sh
DOCKPAL_MODE=direct \
DOCKPAL_TOKEN=change-me \
DOCKPAL_DIRECT_LISTEN=:9273 \
DOCKPAL_DIRECT_TLS=true \
DOCKPAL_DOCKER_SOCKET=/var/run/docker.sock \
./dockpal-agent
```

Run edge mode:

```sh
DOCKPAL_MODE=edge \
DOCKPAL_TOKEN=change-me \
DOCKPAL_EDGE_SERVER=wss://dockpal.example.com:3012 \
DOCKPAL_DOCKER_SOCKET=/var/run/docker.sock \
./dockpal-agent
```

Useful commands:

```sh
./dockpal-agent version
./dockpal-agent healthcheck
./dockpal-agent help
```

Docker image build:

```sh
docker build --build-arg VERSION=dev -t dockpal-agent:dev .
```

Validation:

```sh
go test ./...
```
