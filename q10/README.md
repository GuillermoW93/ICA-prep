# Q10 – PeerAuthentication: namespace-wide STRICT mTLS

**Domain:** Securing Workloads · **Competency:** Configuring Authentication (mTLS, JWT)

## Task

In namespace `foo`, mTLS must be enforced for all workloads.

Create a PeerAuthentication with:

- Name: `default`
- Namespace: `foo`
- Mode: `STRICT`

## Solution

- [`peerauth.yaml`](peerauth.yaml)

```bash
kubectl apply -f peerauth.yaml
```
