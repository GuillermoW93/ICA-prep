# Q15 – DestinationRule: load balancing and ISTIO_MUTUAL TLS

**Domain:** Traffic Management · **Competency:** Defining Traffic Policies with Destination Rules

## Task

You are working in namespace `bookinfo`.

Create a DestinationRule with the following specifications:

- Name: `reviews-load-balancer`
- Host: `reviews.bookinfo.svc.cluster.local`
- Load balancing algorithm: `LEAST_REQUEST`
- TLS mode: `ISTIO_MUTUAL`

## Solution

- [`destinationrule.yaml`](destinationrule.yaml)

```bash
kubectl apply -f destinationrule.yaml
```
