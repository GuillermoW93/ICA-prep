# Q8 – Fault injection: HTTP abort

**Domain:** Traffic Management · **Competency:** Using Fault Injection

## Task

In namespace `bookinfo`, configure fault injection for the `reviews` service.

Requirements:

- VirtualService name: `reviews-fault`
- Host: `reviews.bookinfo.svc.cluster.local`
- Gateway: `mesh`
- Inject an HTTP abort with status code `500`.
- Apply this to 10% of the requests.
- Route the remaining requests normally to service `reviews` on port `9080`.

## Solution

- [`fault.yaml`](fault.yaml)

```bash
kubectl apply -f fault.yaml
```
