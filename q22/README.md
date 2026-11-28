# Q22 – Canary upgrade with revisions and revision tags

**Domain:** Installation, Upgrades & Configuration · **Competency:** Upgrading Istio (Canary, In-Place)

## Task

A control plane (the `default` revision) is already running. Perform a canary upgrade:

1. Check that the cluster is ready for an install/upgrade.
2. Install a second control plane with revision `1-26-3` next to the existing one.
3. Create a revision tag `latest` that points to revision `1-26-3`.
4. Move namespace `swagger` to the new control plane through the revision tag and restart its workloads.
5. Verify which control plane each proxy is connected to.

## Solution

[`upgrade.txt`](upgrade.txt) contains the full terminal session. The steps:

```bash
istioctl x precheck
istioctl install --revision=1-26-3 --set profile=default -y
kubectl get pods -n istio-system          # istiod and istiod-1-26-3 run side by side

istioctl tag set latest --revision 1-26-3
kubectl label namespace swagger istio-injection-
kubectl label namespace swagger istio.io/rev=latest --overwrite
kubectl rollout restart deployment -n swagger

istioctl proxy-status
istioctl tag list
```

## Notes

- `istioctl install` deploys the version of the `istioctl` binary you run; the revision name is only a label. In `upgrade.txt` the 1.32.0 client was used, so `istiod-1-26-3` also runs 1.32.0 (see the `istioctl version` output). For a real canary upgrade, run the install with the `istioctl` binary of the target version.
- A namespace must not carry both `istio-injection` and `istio.io/rev`; `istio-injection` takes precedence.
