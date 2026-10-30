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

In both workflows the direnv step (`shikanime-studio/actions/direnv@v9`) is a
standalone step: the `run:` / `uses:` blocks that follow it belong to the next
step. #103 restored that boundary after a merge had collapsed the steps into
one.

## Dependency Updates

Renovate config is `.github/renovate.json`: `gomod` and `nix` managers
enabled, extending `config:best-practices` and
`security:openssf-scorecard`. Post-upgrade tasks run `nix fmt` with
`executionMode: branch` — the real `postUpgradeTasks` schema, after #88
replaced an invalid `nixFmt` shorthand that Renovate silently ignored.

## Contribution Templates

Issue and PR templates come from the org `.github` repository default; the
local PR template was dropped in #87 so there is a single source of truth.
