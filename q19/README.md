# Q19 – Egress gateway with TLS origination

**Domain:** Traffic Management / Securing Workloads · **Competencies:** Configuring Ingress and Egress Traffic, Securing Edge Traffic with TLS

## Context and goal

An application in namespace `bookinfo` sends plain HTTP traffic to `http://edition.cnn.com` on **port 80**.
Make sure this traffic flows through the Istio egress gateway (`istio-egressgateway` in `istio-system`) and that the egress gateway upgrades the connection to **HTTPS (`TLS` with mode `SIMPLE`) on port 443** towards `edition.cnn.com`.

## Required resources and specifications

- **`ServiceEntry` (`bookinfo`)**: define `edition.cnn.com` as an external host (`MESH_EXTERNAL`) with DNS resolution (`DNS`) and port `80` (protocol `HTTP`, with `targetPort: 443`).
- **`Gateway` (`istio-system`)**: make `istio-egressgateway` listen on port `80` (protocol `HTTP`) for host `edition.cnn.com`.
- **`VirtualService` (`bookinfo`)**:
  - Route traffic from `mesh` on port `80` to `istio-egressgateway.istio-system.svc.cluster.local` on port `80`.
  - Route traffic from the egress gateway on port `80` to `edition.cnn.com` (on the configured service port).
- **`DestinationRule` (`bookinfo`)**: configure TLS origination for `edition.cnn.com` with `mode: SIMPLE` (and `sni: edition.cnn.com`) for the outbound traffic to port `443` / the egress route, so that the egress gateway sets up a TLS connection with `edition.cnn.com`.

## Reproduce and verify

1. Apply the manifests in `bookinfo` and `istio-system` and check for errors or warnings with `istioctl analyze -n bookinfo`.
2. From a test pod in `bookinfo`, make an HTTP call to `http://edition.cnn.com` (e.g. `curl -sI http://edition.cnn.com`).
3. Verify that the call goes through `istio-egressgateway` and returns a valid HTTP response (no `502`/`503` and no plaintext error on port 443).

## Solution

- [`serviceentry.yaml`](serviceentry.yaml)
- [`gateway.yaml`](gateway.yaml)
- [`virtualservice.yaml`](virtualservice.yaml)
- [`destinationrule.yaml`](destinationrule.yaml)

```bash
kubectl apply -f serviceentry.yaml -f gateway.yaml -f virtualservice.yaml -f destinationrule.yaml
istioctl analyze -n bookinfo
```
