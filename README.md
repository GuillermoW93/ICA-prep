# Istio Certified Associate (ICA) Prep 2026

Hands-on practice questions with worked solutions for the **Istio Certified Associate (ICA)** exam.
Each of the 29 questions lives in its own folder (`q1` … `q29`) with a `README.md` describing the task and the manifests or command notes that solve it.

> Community study material. Not affiliated with the CNCF or the Linux Foundation. The questions are self-written practice tasks, not real exam questions.

## Contents

- [The exam](#the-exam)
- [Curriculum and practice questions](#curriculum-and-practice-questions)
- [Question index](#question-index)
- [Lab setup](#lab-setup)
- [Quick reference](#quick-reference)
- [Resources](#resources)

## The exam

| Item | Details |
|---|---|
| Format | Online, proctored, performance-based and multiple-choice |
| Duration | 2 hours |
| Istio version | v1.26 (curriculum update of 12 August 2025) |
| Price | $250, one retake included |
| Validity | 2 years |
| Prerequisites | None |

Always check the [official ICA page](https://training.linuxfoundation.org/certification/istio-certified-associate-ica/) and the [ICA important instructions](https://docs.linuxfoundation.org/tc-docs/certification/important-instructions-ica) before booking.

## Curriculum and practice questions

Domains and competencies from the [official curriculum](https://github.com/cncf/curriculum/blob/main/ICA_Curriculum.pdf), mapped to the questions in this repository.
Competencies without a dedicated question have a worked example in the [Quick reference](#quick-reference).

### Installation, Upgrades & Configuration – 20%

| Competency | Practice questions | Quick reference |
|---|---|---|
| Installing Istio with istioctl or Helm | [Q20](q20/), [Q21](q21/), [Q22](q22/) | [Install with istioctl](#install-with-istioctl), [Install with Helm](#install-with-helm) |
| Installing Istio in Sidecar or Ambient Mode | [Q4](q4/), [Q20](q20/) | [Install with Helm](#install-with-helm) |
| Customizing your Istio Installation | [Q21](q21/) | [Install with istioctl](#install-with-istioctl) |
| Upgrading Istio (Canary, In-Place) | [Q22](q22/) | [Upgrade Istio](#upgrade-istio) |

### Traffic Management – 35%

| Competency | Practice questions | Quick reference |
|---|---|---|
| Configuring Ingress and Egress Traffic | [Q3](q3/), [Q5](q5/), [Q16](q16/), [Q17](q17/), [Q19](q19/) | [Egress control](#egress-control) |
| Configuring Routing within a Service Mesh | [Q9](q9/), [Q17](q17/) | [Routing, subsets, timeouts and retries](#routing-subsets-timeouts-and-retries) |
| Defining Traffic Policies with Destination Rules | [Q6](q6/), [Q15](q15/) | [Routing, subsets, timeouts and retries](#routing-subsets-timeouts-and-retries) |
| Configuring Traffic Shifting | [Q7](q7/), [Q25](q25/), [Q27](q27/) | [Routing, subsets, timeouts and retries](#routing-subsets-timeouts-and-retries) |
| Connecting In-Mesh Workloads to External Workloads and Services | [Q13](q13/), [Q19](q19/) | [Egress control](#egress-control) |
| Using Resilience Features (circuit breaking, failover, outlier detection, timeouts, retries) | [Q14](q14/), [Q26](q26/), [Q29](q29/) | [Routing, subsets, timeouts and retries](#routing-subsets-timeouts-and-retries), [Outlier detection and locality failover](#outlier-detection-and-locality-failover) |
| Using Fault Injection | [Q8](q8/), [Q23](q23/), [Q24](q24/), [Q28](q28/) | – |

### Securing Workloads – 25%

| Competency | Practice questions | Quick reference |
|---|---|---|
| Configuring Authorization | [Q1](q1/), [Q2](q2/), [Q11](q11/), [Q20](q20/) | [Enforcing JWT](#enforcing-jwt) |
| Configuring Authentication (mTLS, JWT) | [Q10](q10/), [Q12](q12/), [Q15](q15/), [Q18](q18/) | [Enforcing JWT](#enforcing-jwt) |
| Securing Edge Traffic with TLS | [Q19](q19/) | [Ingress TLS](#ingress-tls) |

### Troubleshooting – 20%

| Competency | Practice questions | Quick reference |
|---|---|---|
| Troubleshooting Configuration | [Q19](q19/) (`istioctl analyze`) | [Troubleshooting commands](#troubleshooting-commands) |
| Troubleshooting the Mesh Control Plane | [Q22](q22/) (`istioctl x precheck`, `istioctl tag list`) | [Troubleshooting commands](#troubleshooting-commands) |
| Troubleshooting the Mesh Data Plane | [Q4](q4/), [Q22](q22/) (`istioctl proxy-status`), [Q20](q20/) (`istioctl ztunnel-config`) | [Troubleshooting commands](#troubleshooting-commands) |

## Question index

| # | Topic | Resources |
|---|---|---|
| [Q1](q1/) | Allow requests from namespace `tonga` to `/get` | AuthorizationPolicy |
| [Q2](q2/) | Allow requests from a service account principal to `/get` | AuthorizationPolicy |
| [Q3](q3/) | Restrict outbound hosts per namespace, `REGISTRY_ONLY` | Sidecar |
| [Q4](q4/) | Enable sidecar injection for a deployment | Deployment annotation, `istioctl proxy-status` |
| [Q5](q5/) | Expose a service through the ingress gateway | Service, Gateway, VirtualService |
| [Q6](q6/) | Load balancing with port-level settings | DestinationRule |
| [Q7](q7/) | Traffic shifting 80/20 (canary) | VirtualService |
| [Q8](q8/) | HTTP 500 abort for 10% of requests | VirtualService |
| [Q9](q9/) | Traffic mirroring | VirtualService |
| [Q10](q10/) | Namespace-wide STRICT mTLS | PeerAuthentication |
| [Q11](q11/) | Deny `POST` requests | AuthorizationPolicy |
| [Q12](q12/) | JWT validation | RequestAuthentication |
| [Q13](q13/) | External service `httpbin.org` | ServiceEntry |
| [Q14](q14/) | Circuit breaking | DestinationRule |
| [Q15](q15/) | `LEAST_REQUEST` and `ISTIO_MUTUAL` | DestinationRule |
| [Q16](q16/) | Kubernetes Gateway API gateway | Gateway (`gateway.networking.k8s.io`) |
| [Q17](q17/) | Kubernetes Gateway API route | HTTPRoute |
| [Q18](q18/) | Workload-level STRICT mTLS | PeerAuthentication |
| [Q19](q19/) | Egress gateway with TLS origination | ServiceEntry, Gateway, VirtualService, DestinationRule |
| [Q20](q20/) | Ambient mode: ztunnel, waypoint, L7 policy | `istioctl`, AuthorizationPolicy |
| [Q21](q21/) | Custom installation | IstioOperator |
| [Q22](q22/) | Canary upgrade with revisions and revision tags | `istioctl install --revision`, `istioctl tag` |
| [Q23](q23/) | Delay and abort depending on source labels | VirtualService |
| [Q24](q24/) | 3-second delay for all requests | VirtualService |
| [Q25](q25/) | Traffic shifting 70/30 | VirtualService |
| [Q26](q26/) | Circuit breaking (repeat) | DestinationRule |
| [Q27](q27/) | Traffic shifting 70/30 (repeat) | VirtualService |
| [Q28](q28/) | HTTP 500 abort for 10% of requests (repeat) | VirtualService |
| [Q29](q29/) | Circuit breaking (repeat) | DestinationRule |

## Lab setup

Any local Kubernetes cluster works (kind, minikube, k3d, Docker Desktop). The manifests use the stable `v1` Istio APIs, which are available in the exam version.

```bash
# Download Istio (the exam uses v1.26); the istio-*/ folder is git-ignored
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.26.3 sh -
export PATH="$PWD/istio-1.26.3/bin:$PATH"

# The demo profile includes the ingress and egress gateways (needed for Q5 and Q19)
istioctl install --set profile=demo -y

# Kubernetes Gateway API CRDs (needed for Q16, Q17 and waypoints in Q20)
kubectl get crd gateways.gateway.networking.k8s.io &> /dev/null || \
  kubectl kustomize "github.com/kubernetes-sigs/gateway-api/config/crd?ref=v1.3.0" | kubectl apply -f -

# Bookinfo sample (used by most traffic management questions)
kubectl create namespace bookinfo
kubectl label namespace bookinfo istio-injection=enabled
kubectl apply -n bookinfo -f istio-1.26.3/samples/bookinfo/platform/kube/bookinfo.yaml

# httpbin and curl samples (used by the security questions)
kubectl create namespace httpbin
kubectl label namespace httpbin istio-injection=enabled
kubectl apply -n httpbin -f istio-1.26.3/samples/httpbin/httpbin.yaml
kubectl apply -n httpbin -f istio-1.26.3/samples/curl/curl.yaml
```

Questions [Q7](q7/), [Q9](q9/), [Q25](q25/) and [Q27](q27/) route to the services `reviews-v1` and `reviews-v2`; see the [Q7 lab setup](q7/README.md#lab-setup) to create them.

## Quick reference

Worked examples for the competencies that do not have a dedicated question yet.

### Install with istioctl

```bash
istioctl profile list                                    # default, demo, minimal, ambient, ...
istioctl install --set profile=demo -y
istioctl install -f my-config.yaml -y                    # IstioOperator file, see Q21
istioctl install --set meshConfig.accessLogFile=/dev/stdout -y
istioctl manifest generate -f my-config.yaml > out.yaml  # render without installing
istioctl uninstall --purge -y
```

Customizing components with the IstioOperator API:

```yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  profile: default
  meshConfig:
    accessLogFile: /dev/stdout
  components:
    pilot:
      k8s:
        resources:
          requests:
            cpu: 500m
            memory: 2048Mi
    egressGateways:
      - name: istio-egressgateway
        enabled: true
```

### Install with Helm

```bash
helm repo add istio https://istio-release.storage.googleapis.com/charts
helm repo update

# Sidecar mode
helm install istio-base istio/base -n istio-system --create-namespace --wait
helm install istiod istio/istiod -n istio-system --wait
helm install istio-ingress istio/gateway -n istio-ingress --create-namespace --wait

# Ambient mode
helm install istio-base istio/base -n istio-system --create-namespace --wait
helm install istiod istio/istiod -n istio-system --set profile=ambient --wait
helm install istio-cni istio/cni -n istio-system --set profile=ambient --wait
helm install ztunnel istio/ztunnel -n istio-system --wait
```

### Upgrade Istio

Canary upgrade with revision tags (run with the `istioctl` binary of the **new** version, see [Q22](q22/)):

```bash
istioctl x precheck
istioctl install --set revision=1-26-3 -y                    # new control plane next to the old one
istioctl tag set prod-canary --revision 1-26-3
kubectl label namespace bookinfo istio-injection- istio.io/rev=prod-canary --overwrite
kubectl rollout restart deployment -n bookinfo
istioctl proxy-status                                        # proxies now connect to istiod-1-26-3
istioctl tag set prod-stable --revision 1-26-3 --overwrite   # promote
istioctl uninstall --revision <old-revision> -y              # remove the old control plane
```

In-place upgrade (with the new `istioctl` binary; pass the same `-f`/`--set` options as the original install):

```bash
istioctl x precheck
istioctl upgrade -f my-config.yaml -y
kubectl rollout restart deployment -n bookinfo   # sidecars pick up the new version
```

With Helm: `helm upgrade istio-base istio/base -n istio-system` and `helm upgrade istiod istio/istiod -n istio-system`.

### Routing, subsets, timeouts and retries

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
  namespace: bookinfo
spec:
  host: reviews
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
  namespace: bookinfo
spec:
  hosts:
    - reviews
  http:
    - match:                     # header-based routing
        - headers:
            end-user:
              exact: jason
      route:
        - destination:
            host: reviews
            subset: v2
    - route:                     # weighted traffic shifting
        - destination:
            host: reviews
            subset: v1
          weight: 90
        - destination:
            host: reviews
            subset: v2
          weight: 10
      timeout: 5s
      retries:
        attempts: 3
        perTryTimeout: 2s
        retryOn: 5xx,connect-failure,reset
```

### Outlier detection and locality failover

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews-outlier
  namespace: bookinfo
spec:
  host: reviews.bookinfo.svc.cluster.local
  trafficPolicy:
    outlierDetection:            # required for locality failover
      consecutive5xxErrors: 3
      interval: 10s
      baseEjectionTime: 30s
      maxEjectionPercent: 100
    loadBalancer:
      localityLbSetting:
        enabled: true
        failover:
          - from: us-east1
            to: us-west1
```

### Egress control

Block all traffic to destinations that are not in the service registry (mesh-wide; [Q3](q3/) does the same per namespace with a `Sidecar`):

```bash
istioctl install --set meshConfig.outboundTrafficPolicy.mode=REGISTRY_ONLY -y
```

Then allow each external host explicitly with a `ServiceEntry` ([Q13](q13/)) and, if required, force it through the egress gateway ([Q19](q19/)).

### Ingress TLS

The secret must be in the namespace of the ingress gateway deployment (`istio-system`):

```bash
kubectl create -n istio-system secret tls httpbin-credential \
  --key=httpbin.example.com.key --cert=httpbin.example.com.crt
```

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: httpbin-gateway
  namespace: httpbin
spec:
  selector:
    istio: ingressgateway
  servers:
    - port:
        number: 443
        name: https
        protocol: HTTPS
      tls:
        mode: SIMPLE             # MUTUAL for mTLS; the secret then also needs ca.crt
        credentialName: httpbin-credential
      hosts:
        - httpbin.example.com
    - port:
        number: 80
        name: http
        protocol: HTTP
      tls:
        httpsRedirect: true      # redirect HTTP to HTTPS
      hosts:
        - httpbin.example.com
```

With the Kubernetes Gateway API, the secret lives in the namespace of the `Gateway`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: httpbin-gateway
  namespace: httpbin
spec:
  gatewayClassName: istio
  listeners:
    - name: https
      hostname: httpbin.example.com
      port: 443
      protocol: HTTPS
      tls:
        mode: Terminate
        certificateRefs:
          - name: httpbin-credential
```

### Enforcing JWT

A `RequestAuthentication` ([Q12](q12/)) only rejects invalid tokens. To reject requests **without** a token, add an `AuthorizationPolicy`:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: require-jwt
  namespace: httpbin
spec:
  selector:
    matchLabels:
      app: httpbin
  action: ALLOW
  rules:
    - from:
        - source:
            requestPrincipals: ["*"]   # any valid token; format is <iss>/<sub>
```

### Troubleshooting commands

```bash
# Configuration
istioctl analyze -n bookinfo                     # -A for all namespaces
istioctl validate -f my-resource.yaml
istioctl x describe pod <pod> -n bookinfo        # which VirtualService/DestinationRule/policies apply
istioctl x check-inject deployment/reviews-v1 -n bookinfo

# Control plane
istioctl version
istioctl x precheck
istioctl proxy-status                            # every proxy and the istiod it is connected to
istioctl tag list
kubectl get pods -n istio-system
kubectl logs -n istio-system deploy/istiod
kubectl get mutatingwebhookconfigurations

# Data plane (sidecars)
istioctl proxy-config cluster <pod> -n bookinfo  # also: listener, route, endpoint, secret, all
istioctl proxy-config log <pod> -n bookinfo --level debug
kubectl logs <pod> -n bookinfo -c istio-proxy

# Data plane (ambient)
istioctl ztunnel-config workloads
istioctl ztunnel-config services
istioctl waypoint list -n bookinfo
istioctl waypoint status -n bookinfo
kubectl logs -n istio-system ds/ztunnel
```

Enable Envoy access logs for the whole mesh with the Telemetry API:

```yaml
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: mesh-default
  namespace: istio-system
spec:
  accessLogging:
    - providers:
        - name: envoy
```

## Resources

- [ICA certification page](https://training.linuxfoundation.org/certification/istio-certified-associate-ica/)
- [ICA program changes (August 2025)](https://training.linuxfoundation.org/istio-certified-associate-ica-program-changes/)
- [ICA curriculum (cncf/curriculum)](https://github.com/cncf/curriculum/blob/main/ICA_Curriculum.pdf)
- [LF Candidate Handbook](https://docs.linuxfoundation.org/tc-docs/certification/lf-handbook2)
- [Istio 1.26 documentation](https://istio.io/v1.26/docs/)
- [Istio traffic management tasks](https://istio.io/latest/docs/tasks/traffic-management/)
- [Istio security tasks](https://istio.io/latest/docs/tasks/security/)
- [Istio ambient mode](https://istio.io/latest/docs/ambient/)
