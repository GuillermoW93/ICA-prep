# Q1 – AuthorizationPolicy: allow traffic from a namespace

**Domain:** Securing Workloads · **Competency:** Configuring Authorization

## Task

In namespace `httpbin`, create an AuthorizationPolicy with the following specifications:

- Name: `allow-tonga-get`
- Namespace: `httpbin`
- Action: `ALLOW`
- Only allow requests coming from workloads in namespace `tonga`
- Only allow requests to the path `/get`

## Solution

- [`authorizationpolicy.yaml`](authorizationpolicy.yaml)

```bash
kubectl apply -f authorizationpolicy.yaml
```

## Notes

- As soon as an `ALLOW` policy applies to a workload, every request that does not match one of its rules is denied.
- `source.namespaces` is derived from the peer's mTLS identity, so the client in `tonga` must be part of the mesh.
