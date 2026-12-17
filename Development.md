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

In both workflows the direnv step (`shikanime-labs/actions/direnv@8144b45cf1aed7ee09337cbca6b7d94b4693ef5e # v9`) is a
standalone step: the `run:` / `uses:` blocks that follow it belong to the next
step. #103 restored that boundary after a merge had collapsed the steps into
one.

## Dependency Updates

Renovate config is `.github/renovate.json`: `gomod` and `nix` managers
enabled, extending `config:best-practices` and
`security:openssf-scorecard`, with `gomodTidy` as the only
`postUpdateOptions` entry.

There are no `postUpgradeTasks` (#122). The Mend-hosted app only runs
commands on its global allowlist, and the compound refresh command was
rejected there, so every renovate PR carried a failing
`renovate/artifacts` check. `go mod tidy` now runs through the
`gomodTidy` post-update option, which executes inside the manager and
needs no allowlist entry (#120); `go mod vendor` needs no task at all,
because the gomod manager runs it automatically when
`vendor/modules.txt` is present. Formatting is gated by CI's
`nix flake check` instead of a renovate task.

## Go Toolchain

The devenv shell (`languages.go.package`) and the package build
(`buildGoModule.override { go = pkgs.go_1_27; }`) are pinned to `pkgs.go_1_27`
to match the `go 1.27.3` directive in `go.mod` (#107); without the pin both
resolve the nixpkgs default and fail under `GOTOOLCHAIN=local`.

## Contribution Templates

Issue and PR templates come from the org `.github` repository default:
blank issues are refused and the issue forms are inherited from
`shikanime-labs/.github`. A repo-local
`.github/ISSUE_TEMPLATE/config.yml` was added in #126 and removed again
in #127 — a repo-local `ISSUE_TEMPLATE` folder suppresses all inherited
contents per GitHub's default-community-health precedence, so the local
file duplicated the refusal while blocking the inherited forms. The
local PR template was dropped in #87 so there is a single source of
truth.
