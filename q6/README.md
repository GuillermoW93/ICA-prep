# Q6 – DestinationRule: load balancing with port-level settings

**Domain:** Traffic Management · **Competency:** Defining Traffic Policies with Destination Rules

## Task

In namespace `bookinfo`, create a DestinationRule with the following specifications:

- Name: `reviews-dr`
- Namespace: `bookinfo`
- Host: `reviews.bookinfo.svc.cluster.local`
- Default load balancing algorithm: `RANDOM`
- For port `9080`, override the load balancing algorithm with `LEAST_REQUEST`

## Solution

- [`destinationrule.yaml`](destinationrule.yaml)

```bash
kubectl apply -f destinationrule.yaml
```
