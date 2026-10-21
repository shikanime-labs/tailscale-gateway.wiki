<!-- owner: Automata | zone: technical | purpose: Controller architecture and resource flow of tailscale-gateway -->
# Architecture

## What it builds

The controller watches three resource kinds and converges them onto Tailscale:

- `Gateway` (Gateway API, class `tailscale`) — the primary resource; owning
  object for generated workloads.
- `Ingress` (class `tailscale`) — translated into a `Gateway` + `HTTPRoute`
  pair, which the Gateway reconciler then manages.
- `Service` (`type: LoadBalancer`, `loadBalancerClass: tailscale`) — exposed
  via Tailscale using the
  `tailscale.gateway.shikanime.studio/hostname` annotation; synthetic Gateway
  API resources are cleaned up through a finalizer before Service deletion.

## Package layout

- `cmd/tailscale-gateway-controller` — entry point; wires reconcilers, metrics
  (`:8080`), and health probes (`:8081`).
- `internal/controller` — one reconciler per resource kind
  (`gateway_controller.go`, `ingress_controller.go`,
  `service_controller.go`). Constants fix the managed classes:
  `GatewayClassName`, `IngressClassName`, `ServiceLoadBalancerClass`.
- `internal/tailscale` — wrapper around
  `tailscale.com/client/tailscale/v2` with two operations:
  `CreateAuthKey` (non-reusable, ephemeral, preauthorized, tagged) and
  `DeleteDevice`.
- `internal/applyconfig` — server-side-apply configuration builders for the
  resources the Gateway owns (deployment, service account, RBAC, Tailscale
  pods), all carrying a Gateway `OwnerReference`.
- `internal/config` — viper-backed environment configuration.
- `internal/apiutil` — Secret and metadata helpers.
- `internal/reconcilerutil` — shared reconciler plumbing.

## Auth key flow

1. The Gateway reconciler looks for a Secret named `<gateway-name>` in the
   Gateway namespace.
2. If the Secret contains `authkey`, it is left untouched.
3. Otherwise the controller mints a Tailscale auth key via OAuth client
   credentials (scopes `all:write`), tagged from `TAILSCALE_TAGS`
   (default `tag:gateway`).

## Synthetic-resource conventions

Resources generated for `Ingress`/`Service` inputs carry the
`tailscale.gateway.shikanime.studio/source` annotation and a Gateway owner
reference, so deletion cascades from the Gateway side and finalizers remove
Tailscale devices.
