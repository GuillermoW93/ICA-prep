# Q17 – Kubernetes Gateway API: HTTPRoute

**Domain:** Traffic Management · **Competency:** Configuring Ingress and Egress Traffic

## Task

This question builds on the Kubernetes Gateway API from [question 16](../q16/).

Create an HTTPRoute with the following specifications:

- Name: `bookinfo-route`
- Namespace: `bookinfo`
- Parent Gateway: `bookinfo-gateway`
- Hostname: `bookinfo.example.com`
- Path match: `PathPrefix` `/productpage`
- Backend service: `productpage`
- Backend port: `9080`

## Solution

- [`httproute.yaml`](httproute.yaml)

```bash
kubectl apply -f httproute.yaml
```
