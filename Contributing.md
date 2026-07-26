# Contributing

Thanks for considering a contribution to `revisio`! This page covers the workflow and conventions
used in this repository. For environment setup, see the [Development Guide](Development-Guide).

## Workflow

1. **Find or open an issue.** Check the [issue tracker](https://github.com/reuben-emmens/revisio/issues)
   first; for non-trivial changes, open an issue to discuss the approach before writing code.
2. **Branch from `main`.** Name branches after the issue, e.g. `68-create-and-deploy-github-pages`.
3. **Make focused commits.** Keep changes scoped to the issue at hand — avoid unrelated refactors in
   the same PR.
4. **Run `just presubmit`** (`lint` + `test`) before pushing.
5. **Open a pull request against `main`.** Fill out the PR template:
   - A clear description of the change.
   - The related issue (`Closes #123`).
   - How you tested the change.
   - Confirmation that docs were updated and tests pass.
6. **Address review feedback.** CI must pass (`build`, `golangci-lint`, `dependency-review`) before
   merge.

## Coding conventions

- Format code with `go fmt` (`just fmt`) and ensure `go vet`/`golangci-lint` are clean (`just lint`).
- Follow the existing command structure described in [Architecture](Architecture) when adding new
  subcommands: a `New(rootConfig)` constructor plus an `Exec(ctx, args)` method.
- Keep the CLI's public surface small and consistent — this project intentionally favours a minimal,
  predictable API over piling on features (see the project goals in the
  [README](https://github.com/reuben-emmens/revisio#readme)).
- Prefer table-driven unit tests colocated with the code under test.
- Update [docs/commands.md](../docs/commands.md) and [docs/getting-started.md](../docs/getting-started.md)
  whenever CLI behaviour changes.

## Reporting bugs / requesting features

Use the templates under [`.github/ISSUE_TEMPLATE`](../.github/ISSUE_TEMPLATE).

## Security issues

Do **not** open a public issue for security vulnerabilities. Follow the process in
[SECURITY.md](../SECURITY.md) and email `security@emmens.uk`.

## Release notes

Pull requests are labeled so that [Release Drafter](https://github.com/release-drafter/release-drafter)
can categorize them automatically — see [Release Process](Release-Process) for details. Use a
descriptive PR title, since it may be surfaced directly in release notes.
