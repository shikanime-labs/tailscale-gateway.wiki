<!-- owner: Automata | zone: technical | purpose: Controller architecture and resource flow of tailscale-gateway -->
# Architecture

## What It Builds

The controller watches three resource kinds and converges them onto Tailscale:

- `Gateway` — the primary resource and the owning object for generated
  workloads. It uses the Gateway API with class `tailscale`.
- `Ingress` with class `tailscale` — the Gateway reconciler translates it into
  a `Gateway` + `HTTPRoute` pair and then manages that pair.
- `Service` with `type: LoadBalancer` and `loadBalancerClass: tailscale` —
  Tailscale exposes it through the
  `tailscale.gateway.shikanime.studio/hostname` annotation. A finalizer cleans
  up the synthetic Gateway API resources before Service deletion.

## Package Layout

- `cmd/tailscale-gateway-controller` — the entry point. It wires reconcilers,
  the metrics listener on `:8080`, and the health probes on `:8081`.
- `internal/controller` — one reconciler per resource kind. The files are
  `gateway_controller.go`, `ingress_controller.go`, and
  `service_controller.go`. Constants fix the managed classes:
  `GatewayClassName`, `IngressClassName`, `ServiceLoadBalancerClass`.
- `internal/tailscale` — a wrapper around
  `tailscale.com/client/tailscale/v2` with two operations:
  `CreateAuthKey` and `DeleteDevice`. `CreateAuthKey` creates a non-reusable,
  ephemeral, preauthorized, and tagged key.
- `internal/applyconfig` — server-side-apply configuration builders for the
  resources the Gateway owns: deployment, service account, RBAC, and Tailscale
  pods. All carry a Gateway `OwnerReference`.
- `internal/config` — viper-backed environment configuration.
- `internal/apiutil` — Secret and metadata helpers.
- `internal/reconcilerutil` — shared reconciler plumbing.

## Auth Key Flow

1. The Gateway reconciler looks for a Secret named `<gateway-name>` in the
   Gateway namespace.
2. If the Secret contains `authkey`, the reconciler leaves it untouched.
3. Otherwise the controller mints a Tailscale auth key via OAuth client
   credentials with the `all:write` scope. The key takes tags from
   `TAILSCALE_TAGS`, and the default is `tag:gateway`.

## Synthetic-Resource Conventions

Resources generated for `Ingress`/`Service` inputs carry the
`tailscale.gateway.shikanime.studio/source` annotation and a Gateway owner
reference, so deletion cascades from the Gateway side and finalizers remove
Tailscale devices.
