# Repository Guidelines

## Project Structure & Module Organization

`main.go` wires the HTTP API, web UI, HomeKit bridge, and Somfy controller. Core application setup lives in `core/`.
Domain logic is split by concern: `somfy/` for RTS frames and device commands, `signalduino/` for serial I/O, `homekit/`
for HomeKit integration, and `web/` for templates, handlers, and static assets. Test files currently live beside the
code in `somfy/`. Treat `vendor/` as managed dependency code and avoid manual edits there. Runtime HomeKit state
defaults to `./db/`; configuration is loaded from environment variables in `core/config.go`.

## Build, Test, and Development Commands

Use Go 1.26 and the vendored module tree.

- `go build -mod=vendor -o somfy-rts-gateway` builds the local binary.
- `go test ./...` runs the unit tests across all packages.
- `go run -mod=vendor .` starts the service locally with default settings.
- `GOOS=linux GOARCH=arm GOARM=5 CGO_ENABLED=0 go build -mod=vendor -o somfy-rts-gateway` cross-compiles for Raspberry
  Pi as documented in `README.md`.
- `docker compose up` runs the containerized setup from `docker-compose.yaml`.

## Coding Style & Naming Conventions

Follow standard Go formatting: tabs for indentation, `gofmt -w` before commit, and package-local `_test.go` files for
tests. Keep package names lowercase and aligned with the existing folders (`somfy`, `core`, `web`). Exported identifiers
use `CamelCase`; unexported helpers use `camelCase`. Keep HTTP routes and environment variable names consistent with
current usage, for example `BASE_PATH`, `PORT`, and `DEVICES_CONFIG`.

## Testing Guidelines

The current automated coverage is focused on Somfy protocol logic in `somfy/device_test.go` and
`somfy/rtsFrame_test.go`. Add table-driven tests next to the code you change, especially for frame encoding, command
handling, and config parsing. Run `go test ./...` before opening a PR. If hardware-dependent behavior cannot be tested
automatically, document the manual verification steps in the PR.

## Commit & Pull Request Guidelines

Recent commits use short, imperative subjects such as `update to go 1.22 & update dependencies`. Keep commit messages
concise, specific, and scoped to one change. PRs should include a brief summary, note any config or hardware impact,
link the relevant issue if there is one, and attach screenshots when `web/` output changes.

## Security & Configuration Tips

Do not commit real device paths, HomeKit pairing data, or private config values. Prefer environment variables over
hardcoded local paths, and review changes to `start.sh`, `somfy.service`, and `docker-compose.yaml` carefully because
they control deployment defaults and device access.
