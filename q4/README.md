# Q4 – Enable sidecar injection for a deployment

**Domain:** Installation, Upgrades & Configuration · **Competency:** Installing Istio in Sidecar or Ambient Mode

## Task

Namespace `fiji` is labeled `istio-injection=enabled`. The deployment `web` in [`deployment.yaml`](deployment.yaml) has the pod annotation `sidecar.istio.io/inject: "false"`, so its pods start without a sidecar.

Enable sidecar injection for the `web` deployment and verify that the proxy is connected to istiod.

## Solution

Verify that the label `istio-injection=enabled` is present on the namespace:

```console
$ kubectl get ns fiji --show-labels
NAME   STATUS   AGE   LABELS
fiji   Active   27m   istio-injection=enabled,kubernetes.io/metadata.name=fiji
```

Apply the deployment (note the annotation `sidecar.istio.io/inject: "false"`). The pod runs with a single container:

```console
$ kubectl apply -f deployment.yaml
deployment.apps/web created

$ kubectl get pods -n fiji
NAME                   READY   STATUS    RESTARTS   AGE
web-7d9c4f88bf-8wwg9   1/1     Running   0          3s
```

Edit the deployment, set the annotation to `sidecar.istio.io/inject: "true"` and restart it:

```console
$ kubectl edit deployment -n fiji web
deployment.apps/web edited

$ kubectl rollout restart deployment -n fiji web
deployment.apps/web restarted

$ kubectl get pods -n fiji
NAME                   READY   STATUS     RESTARTS   AGE
web-5444ddfbd6-gxptt   0/2     Init:0/2   0          1s
web-65874c767d-w4kr2   2/2     Running    0          7s
```

The pods now have two containers (`nginx` + `istio-proxy`). Verify the status with `istioctl proxy-status`:

```console
$ istioctl proxy-status
NAME                                                   CLUSTER        ISTIOD                      VERSION     SUBSCRIBED TYPES
istio-ingressgateway-6d4586f477-6slqd.istio-system     Kubernetes     istiod-64d454fd67-m8fpg     1.32.0      3 (CDS,LDS,EDS)
web-5444ddfbd6-gxptt.fiji                              Kubernetes     istiod-64d454fd67-m8fpg     1.32.0      4 (CDS,LDS,EDS,RDS)
```

## Notes

- Changing an annotation in the pod template already triggers a new rollout; the explicit `rollout restart` is harmless.
- Non-interactive alternative to `kubectl edit`:

  ```bash
  kubectl patch deployment web -n fiji \
    -p '{"spec":{"template":{"metadata":{"annotations":{"sidecar.istio.io/inject":"true"}}}}}'
  ```
