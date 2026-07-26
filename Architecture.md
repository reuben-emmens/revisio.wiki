# Architecture

`revisio` is a small Go CLI built around the [`ff` (flag first) command framework](https://github.com/peterbourgon/ff).
The codebase is split into three areas with distinct responsibilities.

```
cmd/revisio/        entrypoint (main.go) — wires everything together and calls Parse/Run
pkg/                 CLI commands (one package per subcommand)
internal/            non-CLI domain code (models, version info) — not importable by other modules
```

## `cmd/revisio`

`main.go` is the process entrypoint. It constructs the root command and delegates to `pkg/rootcmd`.

## `pkg/rootcmd`

Defines `RootConfig`, the shared state passed to every subcommand: `Stdout`/`Stderr` writers, the
`--verbose` flag, the root `ff.Command`, a `client.Client`, and a `flashcard.Flashcard`. Every
subcommand package takes a `*rootcmd.RootConfig` in its `New()` constructor and appends itself to
`RootConfig.Command.Subcommands`.

## `pkg/<subcommand>`

Each subcommand (`createcmd`, `readcmd`, `versioncmd`, …) follows the same shape:

```go
type XConfig struct {
    *rootcmd.RootConfig
    Flags   *ff.FlagSet
    Command *ff.Command
    // subcommand-specific fields
}

func New(rootConfig *rootcmd.RootConfig) *XConfig { ... }
func (cfg *XConfig) Exec(ctx context.Context, args []string) error { ... }
```

- `New()` registers flags on a child `ff.FlagSet` (parented to the root flag set) and appends the
  command to the parent's `Subcommands`.
- `Exec()` implements the command's behaviour and is wired up via `Command.Exec`.

When adding a new subcommand, copy this pattern from [`createcmd`](../pkg/createcmd/createcmd.go) or
[`readcmd`](../pkg/readcmd/readcmd.go).

## `internal/models`

Domain types that back the commands:

- `flashcard` — the `Flashcard` struct (`key`/`value` pair) with getters/setters and a `Print` method.
- `client` — the `Client` interface used by commands to create/read flashcards (allows swapping the
  storage backend without touching command code).
- `csvfile` — CSV import/export support for bulk flashcard operations.

## `internal/version`

Holds `version`, `gitCommit`, and `buildDate`, which are overridden at build time via `-ldflags` (see
[`hack/build.sh`](../hack/build.sh) and the [Release Process](Release-Process) page). `versioncmd`
reads this package to implement `revisio version`.

## Adding a new command — checklist

1. Create `pkg/<name>cmd/<name>cmd.go` following the shape above.
2. Register any new flags on a `ff.FlagSet` parented to `rootConfig.Flags`.
3. Implement `Exec` using `cfg.Client` / `cfg.Flashcard` as needed; avoid new global state.
4. Wire the command into `cmd/revisio/main.go`.
5. Add unit tests alongside the new package.
6. Document the command in [docs/commands.md](../docs/commands.md).
