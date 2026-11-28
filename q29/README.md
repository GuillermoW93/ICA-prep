# Q29 – DestinationRule: circuit breaking (repeat)

**Domain:** Traffic Management · **Competency:** Using Resilience Features

## Task

Create a DestinationRule in namespace `bookinfo`:

- Name: `reviews-circuit-breaker`
- Host: `reviews.bookinfo.svc.cluster.local`
- `maxConnections`: `100`
- `http1MaxPendingRequests`: `10`
- `maxRequestsPerConnection`: `1`
- `maxRetries`: `3`

## Solution

- [`destinationrule.yaml`](destinationrule.yaml)

```bash
kubectl apply -f destinationrule.yaml
```
