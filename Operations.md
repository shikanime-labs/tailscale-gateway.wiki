<!-- owner: Automata | zone: technical | purpose: Installing, configuring, and testing tailscale-gateway -->
# Operations

## Prerequisites

- Kubernetes cluster with permission to create cluster-scoped resources.
- Gateway API CRDs from `gateway.networking.k8s.io/v1`:
  `kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.4.0/standard-install.yaml`
- Tailscale OAuth client credentials with scopes allowing key creation.

## Install

1. Create the controller Secret in `tailscale-system`:

   ```sh
   kubectl create namespace tailscale-system
   kubectl -n tailscale-system create secret generic tailscale-gateway-controller \
     --from-literal=TAILSCALE_OAUTH_CLIENT_ID=<client-id> \
     --from-literal=TAILSCALE_OAUTH_CLIENT_SECRET=<client-secret>
   ```

2. Deploy controller, RBAC, metrics Service, and the `tailscale` GatewayClass:

   ```sh
   kubectl apply -k https://github.com/shikanime-studio/tailscale-gateway/manifests/gateway
   kubectl get gatewayclass tailscale
   ```

3. Try the demo overlay: `kubectl apply -k ./manifests/demo`.

## Expose a Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: demo
  annotations:
    tailscale.gateway.shikanime.studio/hostname: demo.example.com
spec:
  type: LoadBalancer
  loadBalancerClass: tailscale
```

## Environment Configuration

| Variable | Purpose | Default |
| --- | --- | --- |
| `TAILSCALE_OAUTH_CLIENT_ID` | OAuth client ID | required |
| `TAILSCALE_OAUTH_CLIENT_SECRET` | OAuth client secret | required |
| `TAILSCALE_TAGS` | Comma-separated device tags for generated keys | `tag:gateway` |
| `TAILSCALE_IMAGE` | Tailscale daemon image | `tailscale/tailscale:latest` |
| `METRICS_BIND_ADDRESS` | Metrics listener | `:8080` |
| `HEALTH_PROBE_BIND_ADDRESS` | Health probe listener | `:8081` |

## E2E Tests

Run the e2e suite with `go test -tags e2e ./e2e -count=1`. The suite runs
against a live cluster with Gateway API CRDs, the controller Secret, and the
controller deployed into `tailscale-system`. Deploy locally with
`skaffold run`. Rancher Desktop works. Tests use unique resource names per run
and are repeatable.
