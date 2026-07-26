# Development Guide

## Prerequisites

- Go 1.22 or later
- [`just`](https://github.com/casey/just) as the command runner
- `golangci-lint` (installed automatically via `just dev-tools`)

## Clone and set up

```sh
git clone https://github.com/reuben-emmens/revisio.git
cd revisio
just dev-tools   # installs golangci-lint into $(go env GOPATH)/bin
```

`just dev-tools` runs [`hack/dev-tools.sh`](../hack/dev-tools.sh), which pins `golangci-lint` to a
known version.

## Common tasks

All common tasks are exposed as `just` recipes ([`justfile`](../justfile)):

| Command         | Description                                              |
| ---------------- | --------------------------------------------------------- |
| `just list`       | List all available recipes                                |
| `just fmt`         | Run `go fmt ./...`                                         |
| `just vet`         | Run `go vet ./...` (runs `fmt` first)                       |
| `just lint`        | Run `golangci-lint run ./...` (runs `vet` first)            |
| `just test`        | Run `go test ./...`                                         |
| `just presubmit`   | Run `lint` then `test` — run this before opening a PR       |
| `just build`       | Lint, then build the `revisio` binary via `hack/build.sh`   |
| `just path`        | Build and copy the binary to `~/.local/bin`                |
| `just deb-pkg`     | Build the binary and package it as a `.deb`                 |

Before pushing changes or opening a pull request, run:

```sh
just presubmit
```

## Building manually

```sh
go build -o revisio ./cmd/revisio
```

or, to embed version metadata the same way CI does, use [`hack/build.sh`](../hack/build.sh) via
`just build`.

## Running the CLI locally

```sh
go run ./cmd/revisio create --key "capital of France" --value "Paris"
go run ./cmd/revisio read --key "capital of France"
go run ./cmd/revisio version
```

## Testing

```sh
go test ./...
```

Add unit tests next to the code they cover (`_test.go` files in the same package). Table-driven tests
are preferred for command flag/behaviour coverage.

## Linting

```sh
just lint
```

CI runs `golangci-lint` across the latest and previous stable Go versions on Linux, macOS, and Windows
(see [`.github/workflows/golangci-lint.yml`](../.github/workflows/golangci-lint.yml)), so keep the
code portable and free of platform-specific assumptions.

## Documentation site

The [docs site](https://reuben-emmens.github.io/revisio/) is a Jekyll site under [`docs/`](../docs).
To preview it locally, see the instructions in [docs/index.md](../docs/index.md). Update
[docs/commands.md](../docs/commands.md) whenever you add or change a CLI flag or subcommand.
