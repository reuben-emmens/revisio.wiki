# revisio Wiki

Welcome to the developer wiki for **revisio**, a CLI flashcard management tool written in Go.

This wiki is for people building, testing, and contributing to `revisio` itself. If you're looking for
end-user installation and usage docs, see the [project documentation site](https://reuben-emmens.github.io/revisio/)
or the [README](https://github.com/reuben-emmens/revisio#readme).

## Pages

- [Architecture](Architecture) — how the codebase is organized and how a command flows through it.
- [Development Guide](Development-Guide) — set up a local environment, build, test, and lint.
- [Contributing](Contributing) — branch/PR workflow, coding conventions, and commit expectations.
- [Release Process](Release-Process) — how versions, release notes, and the `.deb` package are produced.

## Project at a glance

- **Language:** Go 1.22+
- **CLI framework:** [`peterbourgon/ff/v4`](https://github.com/peterbourgon/ff)
- **Build tool:** [`just`](https://github.com/casey/just) (see the `justfile` at the repo root)
- **Linter:** `golangci-lint`
- **Distribution:** Go module (`go install`) and a Debian `.deb` package
