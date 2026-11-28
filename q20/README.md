# Q20 – Ambient mode: ztunnel and waypoint proxies

**Domain:** Installation, Upgrades & Configuration · **Competency:** Installing Istio in Sidecar or Ambient Mode

## Task

You have an Istio cluster in which Ambient Mesh is not enabled yet.

Explain and demonstrate how you:

1. Deploy the ztunnel component of Ambient Mesh, and what role it plays.
2. Add a namespace `bookinfo` to Ambient Mesh.
3. Verify that the workloads in `bookinfo` are actually managed by Ambient Mesh.
4. Explain the role of a waypoint proxy and when you need one.

## Solution

- [`ambient.yaml`](ambient.yaml) – full command walkthrough (shell commands, not a Kubernetes manifest). It uses the namespace `ambient-demo` with the `httpbin` and `curl` samples instead of `bookinfo`.
- [`tips.txt`](tips.txt) – exam cheat sheet for ambient mode.

### 1. ztunnel

```bash
istioctl install --set profile=ambient --skip-confirmation
```

The `ambient` profile installs istiod, the Istio CNI node agent and **ztunnel**. ztunnel is a per-node DaemonSet that handles the L4 data plane for every ambient pod on that node: it transparently captures the traffic, provides mTLS and workload identity (tunneled over HBONE on port `15008`), enforces L4 AuthorizationPolicies and reports TCP telemetry. No sidecar is injected into the pods.

### 2. Add a namespace to the mesh

```bash
kubectl label namespace bookinfo istio.io/dataplane-mode=ambient
```

No pod restart is needed.

### 3. Verify

```bash
istioctl ztunnel-config workloads
```

The workloads in the namespace show protocol `HBONE`. The pods stay at `1/1` containers (no `istio-proxy`).

### 4. Waypoint proxy

```bash
istioctl waypoint apply -n bookinfo --enroll-namespace
istioctl waypoint status -n bookinfo
```

ztunnel only understands L4. A waypoint is an optional Envoy-based proxy (deployed as a Kubernetes Gateway with GatewayClass `istio-waypoint`) that adds L7 processing for the services or workloads that use it: HTTP routing and traffic shifting, L7 AuthorizationPolicies (methods, paths, headers), fault injection, retries and L7 metrics. You need a waypoint as soon as you need any L7 feature; policies for the waypoint are attached with `targetRefs` (see the `allow-only-get` policy in [`ambient.yaml`](ambient.yaml)).
