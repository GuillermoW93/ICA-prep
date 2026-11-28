# Q28 – Fault injection: HTTP abort (repeat)

**Domain:** Traffic Management · **Competency:** Using Fault Injection

## Task

Create a VirtualService in namespace `bookinfo` with:

- Name: `reviews-fault`
- Host: `reviews.bookinfo.svc.cluster.local`
- Gateway: `mesh`
- Inject an HTTP abort:
  - Status code: `500`
  - Percentage: 10%
- The remaining requests must be forwarded normally to:
  - Service: `reviews`
  - Port: `9080`

## Solution

- [`virtualservice.yaml`](virtualservice.yaml)

```bash
kubectl apply -f virtualservice.yaml
```
