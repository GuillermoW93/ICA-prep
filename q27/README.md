# Q27 – Traffic shifting 70/30 (repeat)

**Domain:** Traffic Management · **Competency:** Configuring Traffic Shifting

## Task

In namespace `bookinfo`, create a VirtualService with:

- Name: `reviews-canary`
- Host: `reviews.bookinfo.svc.cluster.local`
- Gateway: `mesh`
- Traffic split:
  - 70% to `reviews-v1`
  - 30% to `reviews-v2`

## Solution

- [`virtualservice.yaml`](virtualservice.yaml)

```bash
kubectl apply -f virtualservice.yaml
```
