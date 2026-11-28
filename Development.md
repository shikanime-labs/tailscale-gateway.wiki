<!-- owner: Automata | zone: technical | purpose: CI pipelines, dependency automation, and PR template sourcing for tailscale-gateway -->
# Development

## CI Workflows

The repository's GitHub Actions live under `.github/workflows/`:

- `nix.yaml` — Nix-side CI. The `checks` job runs
  `nix flake check --accept-flake-config --no-pure-eval` per matrix system;
  the `packages` job builds through the `nix/integration` composite action.
  `setup-checks-jobs` and `setup-packages-jobs` generate the matrices.
- `skaffold.yaml` — cluster-side CI. `build-render` validates the base
  skaffold config and `build-render-profile` renders each profile via the
  `skaffold/integration` action; `setup-profiles-jobs` generates the profile
  matrix.
- `integration.yaml` and `release.yaml` cover integration and releases.

The skaffold ko artifact pins `main: ./cmd/tailscale-gateway-controller` with
`dir: .` (#111); the earlier `dir: ./cmd/tailscale-gateway-controller` form
broke release builds. The published image is
`ghcr.io/shikanime-labs/tailscale-gateway/controller` since the org move.

Committed workflow callers reference this repository's reusable workflows with
the self-repository `uses: $/...` syntax (zizmor self-repository finding; the
devlib generator already emits this form).

In both workflows the direnv step (`shikanime-studio/actions/direnv@v9`) is a
standalone step: the `run:` / `uses:` blocks that follow it belong to the next
step. #103 restored that boundary after a merge had collapsed the steps into
one.

## Dependency Updates

Renovate config is `.github/renovate.json`: `gomod` and `nix` managers
enabled, extending `config:best-practices` and
`security:openssf-scorecard`. Post-upgrade tasks run
`go mod tidy && go mod vendor && nix fmt` with `executionMode: branch` — the
vendored-modules refresh lives in this task (since #107), not in a devlib
shell-entry hook. The task schema is the real `postUpgradeTasks` form, after
#88 replaced an invalid `nixFmt` shorthand that Renovate silently ignored.

## Go Toolchain

The devenv shell (`languages.go.package`) and the package build
(`buildGoModule.override { go = pkgs.go_1_27; }`) are pinned to `pkgs.go_1_27`
to match the `go 1.27.3` directive in `go.mod` (#107); without the pin both
resolve the nixpkgs default and fail under `GOTOOLCHAIN=local`.

## Contribution Templates

Issue and PR templates come from the org `.github` repository default; the
local PR template was dropped in #87 so there is a single source of truth.
