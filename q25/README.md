# Q25 – Traffic shifting 70/30

**Domain:** Traffic Management · **Competency:** Configuring Traffic Shifting

## Task

In namespace `bookinfo`, you want to split the traffic to the `reviews` service:

- 70% to `reviews-v1`
- 30% to `reviews-v2`
- Host: `reviews.bookinfo.svc.cluster.local`
- Gateway: `mesh`
- VirtualService: `reviews-canary`

## Solution

- [`virtualservice.yaml`](virtualservice.yaml)

```bash
kubectl apply -f virtualservice.yaml
```

The `reviews-v1` and `reviews-v2` services are created in the [Q7 lab setup](../q7/README.md#lab-setup).
