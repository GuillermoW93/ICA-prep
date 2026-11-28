# Q23 – Combining fault injection

**Domain:** Traffic Management · **Competency:** Using Fault Injection

## Task

In namespace `web`, the service `apache` is running.

Create a VirtualService named `web-vs` that meets the following requirements:

1. Inject a 5-second delay for 50% of the traffic when the source workload has the label `run=curl`.
2. Inject an HTTP `500` abort for 50% of all other requests.

## Solution

- [`fault.yaml`](fault.yaml)

```bash
kubectl apply -f fault.yaml
```
