# Q21 – Custom Istio installation

**Domain:** Installation, Upgrades & Configuration · **Competency:** Customizing your Istio Installation

## Task

Install Istio with the following settings:

- Profile: `minimal`
- Hub: `docker.io/istio`
- Version: `1.26.3`
- Revision: `1-26-3`

## Solution

- [`istiooperator.yaml`](istiooperator.yaml)

```bash
istioctl install -f istiooperator.yaml -y
```

The same installation with `--set` flags (produces an identical manifest):

```bash
istioctl install --set profile=minimal --set hub=docker.io/istio --set tag=1.26.3 --set revision=1-26-3 -y
```
