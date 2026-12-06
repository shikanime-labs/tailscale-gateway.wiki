<!-- owner: Automata | zone: technical | purpose: Index of the tailscale-gateway wiki -->
# Tailscale Gateway

Kubernetes controller that provisions Tailscale-based gateways: it reconciles
Gateway API resources, `Ingress`, and `Service` objects and drives the Tailscale
API to expose cluster workloads onto a tailnet.

- Upstream: <https://github.com/shikanime-labs/tailscale-gateway>
- Language: Go with the controller-runtime framework
- License: Apache-2.0

## Pages

- [Architecture](Architecture.md) — reconcilers, packages, and the resource flow from Gateway API objects to tailnet devices.
- [Operations](Operations.md) — installation, configuration, auth-key handling, and e2e testing.
- [Development](Development.md) — CI workflows, Renovate automation, and template sourcing.

## Contribution

Blank issues are refused and issue forms are inherited from the org
`.github` defaults. Usage questions go to
[manifests Discussions](https://github.com/shikanime-labs/manifests/discussions).
