# Q11 – AuthorizationPolicy with DENY

**Domain:** Securing Workloads · **Competency:** Configuring Authorization

## Task

In namespace `httpbin`, create an AuthorizationPolicy with:

- Name: `deny-post`
- Action: `DENY`
- Traffic with HTTP method `POST` must be denied.
- All other HTTP methods must not be affected by this policy.

## Solution

- [`authorizationpolicy.yaml`](authorizationpolicy.yaml)

```bash
kubectl apply -f authorizationpolicy.yaml
```

## Notes

- `istioctl validate` warns that a `DENY` rule that only uses HTTP attributes (such as `methods`) also denies all traffic to TCP ports in its scope. Add `ports` to the operation if the workload also serves plain TCP.
