# Q5 – Expose a service through the Istio ingress gateway

**Domain:** Traffic Management · **Competency:** Configuring Ingress and Egress Traffic

## Task

In namespace `fiji`, the `swagger` application (pods labeled `app: swagger`, listening on port `8080`) must be reachable from outside the mesh on `http://swagger.example.com`.

Create the following resources:

- **Service** `swagger`
  - Selector: `app: swagger`
  - Port `80` (name `http`) → targetPort `8080`
- **Gateway** `swagger-gateway`
  - Selector: the default ingress gateway (`app: istio-ingressgateway`)
  - Port `80`, protocol `HTTP`
  - Host: `swagger.example.com`
- **VirtualService** `swagger-vs`
  - Bound to gateway `swagger-gateway`
  - Host: `swagger.example.com`
  - Route all traffic to `swagger.fiji.svc.cluster.local` on port `80`

## Solution

- [`service.yaml`](service.yaml)
- [`gateway.yaml`](gateway.yaml)
- [`virtualservice.yaml`](virtualservice.yaml)

```bash
kubectl apply -f service.yaml -f gateway.yaml -f virtualservice.yaml
```

Test through the ingress gateway (replace `<INGRESS_IP>` with the external IP of `istio-ingressgateway`):

```bash
curl -s -H "Host: swagger.example.com" http://<INGRESS_IP>/
```
