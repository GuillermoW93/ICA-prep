# Q16 – Kubernetes Gateway API: Gateway

**Domain:** Traffic Management · **Competency:** Configuring Ingress and Egress Traffic

## Task

This question uses the Kubernetes Gateway API instead of the classic Istio `Gateway` resource.

Create a Kubernetes Gateway with:

- Name: `bookinfo-gateway`
- Namespace: `bookinfo`
- GatewayClass: `istio`
- Listener name: `http`
- Protocol: `HTTP`
- Port: `80`
- Hostname: `bookinfo.example.com`

## Solution

- [`gateway.yaml`](gateway.yaml)

```bash
kubectl apply -f gateway.yaml
```
