# Release Process

## Versioning

Build-time metadata lives in [`internal/version`](../internal/version/version.go) and is overridden
via `-ldflags` at build time:

- `version` — from `git describe --tags --abbrev=0`
- `gitCommit` — from `git rev-parse HEAD`
- `buildDate` — UTC timestamp of the build

This wiring happens in [`hack/build.sh`](../hack/build.sh), invoked by `just build`. Run
`revisio version` to inspect these values on any build.

## Continuous integration

On every push/PR to `main`:

- [`build.yml`](../.github/workflows/build.yml) — builds and runs `go test ./...` on Go 1.22.3.
- [`golangci-lint.yml`](../.github/workflows/golangci-lint.yml) — lints across `stable`/`oldstable`
  Go on Ubuntu, macOS, and Windows.
- [`dependency-review.yml`](../.github/workflows/dependency-review.yml) — scans dependency changes
  in PRs.
- [`dpkg-deb.yml`](../.github/workflows/dpkg-deb.yml) — builds the `.deb` package with `just deb-pkg`,
  uploads it as an artifact, then installs and smoke-tests it (`version`, `create`, `read`).

## Release notes

[`release-drafter.yml`](../.github/workflows/release-drafter.yml) runs on every push to `main` and
maintains a draft release using categories/labels configured in
[`.github/release-drafter.yml`](../.github/release-drafter.yml). Label PRs appropriately so changes
land in the right section of the draft.

## Debian package

`just deb-pkg` (used in CI) does the following:

1. `just build` — lint + compile `revisio`.
2. `just set-control` — renders `build/amd64/revisio_<version>/DEBIAN/control` from environment
   variables (package name, version, architecture, maintainer, description).
3. Moves the binary into the package layout and runs `dpkg-deb --build`.
4. Writes a `sha256sum` of the resulting `.deb` alongside it in `build/packages/`.

The resulting `.deb` is attached as a build artifact and, for tagged releases, published to the
[releases page](https://github.com/reuben-emmens/revisio/releases).

## Cutting a release

1. Ensure `main` is green (CI passing) and the release draft looks correct.
2. Tag the release (`git tag vX.Y.Z && git push --tags`) — this is what `git describe` picks up for
   the embedded version string.
3. Publish the drafted GitHub release; CI-built `.deb` artifacts and `go install` will then resolve
   to the new tag.
