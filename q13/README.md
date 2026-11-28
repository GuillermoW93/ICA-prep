# Q13 – ServiceEntry for an external service

**Domain:** Traffic Management · **Competency:** Connecting In-Mesh Workloads to External Workloads and Services

## Task

You are working in namespaces `istio-system` and `bookinfo`.

Configure an Istio ServiceEntry that allows external access to `httpbin.org`.

Specifications:

- Name: `httpbin-external`
- Namespace: `bookinfo`
- Host: `httpbin.org`
- Location: `MESH_EXTERNAL`
- Resolution: `DNS`
- Protocol: `HTTP`
- Port: `80`

## Solution

- [`serviceentry.yaml`](serviceentry.yaml)

```bash
kubectl apply -f serviceentry.yaml
```
