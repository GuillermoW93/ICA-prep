# Q12 – RequestAuthentication: JWT validation

**Domain:** Securing Workloads · **Competency:** Configuring Authentication (mTLS, JWT)

## Task

You are working in namespace `httpbin`.

Create an Istio RequestAuthentication with the following specifications:

- Name: `jwt-auth`
- Namespace: `httpbin`
- JWT issuer: `https://example.com`
- JWT JWKS URI: `https://example.com/.well-known/jwks.json`

Goal: configure JWT validation for the workloads in namespace `httpbin`.

## Solution

- [`jwt.yaml`](jwt.yaml)

```bash
kubectl apply -f jwt.yaml
```

## Notes

- A RequestAuthentication on its own only rejects requests with an **invalid** token; requests **without** a token are still allowed. To require a token, combine it with an AuthorizationPolicy that matches `requestPrincipals` (see [Enforcing JWT](../README.md#enforcing-jwt) in the main README).
