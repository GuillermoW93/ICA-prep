# Q7 – Traffic shifting / canary deployment

**Domain:** Traffic Management · **Competency:** Configuring Traffic Shifting

## Task

In namespace `bookinfo` there are two Kubernetes Services:

- `reviews-v1`
- `reviews-v2`

Both services point to the correct pods.

Create a VirtualService with the following requirements:

- Name: `reviews-canary`
- Namespace: `bookinfo`
- Host: `reviews.bookinfo.svc.cluster.local`
- Gateway: `mesh`
- 80% of the traffic goes to `reviews-v1`
- 20% of the traffic goes to `reviews-v2`

## Solution

- [`virtualservice.yaml`](virtualservice.yaml)

```bash
kubectl apply -f virtualservice.yaml
```

## Lab setup

```bash
kubectl create namespace bookinfo
kubectl label namespace bookinfo istio-injection=enabled
kubectl apply -f \
  https://raw.githubusercontent.com/istio/istio/release-1.28/samples/bookinfo/platform/kube/bookinfo.yaml \
  -n bookinfo

kubectl rollout status deployment --all -n bookinfo
kubectl get pods -n bookinfo
kubectl get services -n bookinfo

kubectl expose deployment reviews-v1 \
  --name=reviews-v1 \
  --port=9080 \
  --target-port=9080 \
  -n bookinfo

kubectl expose deployment reviews-v2 \
  --name=reviews-v2 \
  --port=9080 \
  --target-port=9080 \
  -n bookinfo

kubectl get endpoints -n bookinfo reviews-v1
kubectl get endpoints -n bookinfo reviews-v2
```
