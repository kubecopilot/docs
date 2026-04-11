# Quick Start

Get up and running with KubeCopilot in four steps.

## Prerequisites

- kubectl v1.20+
- Helm v3.10+
- A Kubernetes or OpenShift cluster
- A GitHub PAT with `copilot` scope

## 1. Install the Operator

```sh
helm upgrade --install kube-copilot-agent ./helm/kube-copilot-agent \
  --namespace kube-copilot-agent \
  --create-namespace
```

## 2. Deploy an Agent

```sh
helm upgrade --install my-agent ./helm/github-copilot-agent \
  --namespace kube-copilot-agent \
  --set githubToken.value=<your-github-pat>
```

## 3. Deploy the Web UI

```sh
helm upgrade --install kube-copilot-ui ./helm/kube-copilot-ui \
  --namespace kube-copilot-agent
```

## 4. Access the UI

```sh
kubectl port-forward svc/kube-copilot-ui 8080:80 \
  -n kube-copilot-agent
# Open: http://localhost:8080
```

## Next Steps

- [Installation Guide](installation.md) — detailed Helm values, OpenShift Console Plugin, and more
- [Configuration](configuration.md) — custom skills, AGENT.md, BYOK providers
- [Usage](usage.md) — kubectl-based CRD interactions
- [Architecture](../reference/architecture.md) — CRD design and request flow
