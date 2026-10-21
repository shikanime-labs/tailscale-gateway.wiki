<!-- owner: Automata | zone: technical | purpose: Index of the tailscale-gateway wiki -->
# Tailscale Gateway

Kubernetes controller that provisions Tailscale-based gateways: it reconciles
Gateway API resources, `Ingress`, and `Service` objects and drives the Tailscale
API to expose cluster workloads onto a tailnet.

- Upstream: <https://github.com/shikanime-labs/tailscale-gateway>
- Language: Go (controller-runtime)
- License: Apache-2.0

## Pages

### Design

- [Architecture](Architecture.md) — reconcilers, packages, and the resource flow from Gateway API objects to tailnet devices.

### Running

- [Operations](Operations.md) — installation, configuration, auth-key handling, and e2e testing.
