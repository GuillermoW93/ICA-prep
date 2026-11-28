# Q24 – Fault injection: delay

**Domain:** Traffic Management · **Competency:** Using Fault Injection

## Task

In namespace `httpbin`, the service `httpbin` is running.

Create a VirtualService named `httpbin-vs` that:

- Injects a 3-second delay.
- Does this for 100% of all requests.
- Applies to traffic to the service `httpbin`.

## Solution

- [`virtualservice.yaml`](virtualservice.yaml)

```bash
kubectl apply -f virtualservice.yaml
```
