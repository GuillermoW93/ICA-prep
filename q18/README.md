# Q18 – PeerAuthentication: workload-level STRICT mTLS

**Domain:** Securing Workloads · **Competency:** Configuring Authentication (mTLS, JWT)

## Task

You are working in namespace `bookinfo`.

Create a PeerAuthentication with:

- Name: `reviews-mtls`
- Namespace: `bookinfo`
- Selector: workloads with label `app: reviews`
- mTLS mode: `STRICT`

## Solution

- [`peerauth.yaml`](peerauth.yaml)

```bash
kubectl apply -f peerauth.yaml
```
