# Q14 – DestinationRule: circuit breaking

**Domain:** Traffic Management · **Competency:** Using Resilience Features

## Task

You are working in namespace `bookinfo`.

Create a DestinationRule with the following specifications:

- Name: `reviews-circuit-breaker`
- Host: `reviews.bookinfo.svc.cluster.local`
- Maximum number of connections: `100`
- Maximum number of pending HTTP requests: `10`
- Maximum number of retries: `3`
- Maximum number of requests per connection: `1`

Use the correct Istio configuration for circuit breaking.

## Solution

- [`destinationrule.yaml`](destinationrule.yaml)

```bash
kubectl apply -f destinationrule.yaml
```
