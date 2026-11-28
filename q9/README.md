# Q9 – Traffic mirroring

**Domain:** Traffic Management · **Competency:** Configuring Routing within a Service Mesh

## Task

You are working in namespace `bookinfo`.

Create an Istio VirtualService with the following specifications:

- Name: `reviews-mirror`
- Namespace: `bookinfo`
- Host: `reviews.bookinfo.svc.cluster.local`
- Gateway: `mesh`
- Normal traffic is routed 100% to `reviews-v1` on port `9080`.
- In addition, mirror 100% of the traffic to `reviews-v2` on port `9080`.

## Solution

- [`mirror.yaml`](mirror.yaml)

```bash
kubectl apply -f mirror.yaml
```
