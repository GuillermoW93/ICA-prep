# Q2 – AuthorizationPolicy: allow a specific service account

**Domain:** Securing Workloads · **Competency:** Configuring Authorization

## Task

In namespace `httpbin`, create an AuthorizationPolicy with the following specifications:

- Name: `allow-hello-default`
- Namespace: `httpbin`
- Action: `ALLOW`
- Only allow requests from the service account `default` in namespace `hello`
- Only allow requests to the path `/get`

## Solution

- [`authorizationpolicy-2.yaml`](authorizationpolicy-2.yaml)

```bash
kubectl apply -f authorizationpolicy-2.yaml
```

## Notes

- A principal has the format `<trust-domain>/ns/<namespace>/sa/<service-account>`, so the `default` service account in `hello` is `cluster.local/ns/hello/sa/default`.
- Principals come from the mTLS certificate of the caller, so the client must have a sidecar (or run in ambient mode).
