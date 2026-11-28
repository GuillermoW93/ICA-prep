# Q3 – Sidecar resource: restrict outbound traffic

**Domain:** Traffic Management · **Competency:** Configuring Ingress and Egress Traffic

## Task

In namespace `fiji`, create a `Sidecar` resource with the following specifications:

- Name: `default` (no `workloadSelector`, so it applies to all workloads in the namespace)
- Namespace: `fiji`
- The sidecars may only reach services in:
  - their own namespace (`fiji`)
  - namespace `maui`
  - namespace `istio-system`
- Outbound traffic policy: `REGISTRY_ONLY` (block traffic to destinations that are not in the service registry)

## Solution

- [`sidecar.yaml`](sidecar.yaml)

```bash
kubectl apply -f sidecar.yaml
```
