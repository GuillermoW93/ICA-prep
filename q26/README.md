# Q26 – DestinationRule: circuit breaking (repeat)

**Domain:** Traffic Management · **Competency:** Using Resilience Features

## Task

In namespace `bookinfo`, create a DestinationRule named `reviews-circuit-breaker`.

Configure:

- `maxConnections`: `100`
- `http1MaxPendingRequests`: `10`
- `maxRequestsPerConnection`: `1`
- Retry attempts: `3`
- Host: `reviews.bookinfo.svc.cluster.local`

## Solution

- [`destinationrule.yaml`](destinationrule.yaml)

```bash
kubectl apply -f destinationrule.yaml
```
