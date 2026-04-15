# Agent RBAC

This guide covers the **AgentRBAC** feature — a built-in mechanism that lets the
KubeCopilot operator automatically provision least-privilege Kubernetes access for
each `KubeCopilotAgent`, without requiring you to create a kubeconfig Secret
manually.

## How It Works

When you set `spec.rbac` on a `KubeCopilotAgent`, the operator creates and
manages a complete set of RBAC resources on your behalf:

```
KubeCopilotAgent (spec.rbac: ...)
│
├── ServiceAccount          <agent-name>-sa
├── Role                    <agent-name>-role            (if spec.rbac.rules set)
├── RoleBinding             <agent-name>-role-binding    (if spec.rbac.rules set)
├── ClusterRole             <namespace>-<agent-name>-clusterrole   (if spec.rbac.clusterRules set)
├── ClusterRoleBinding      <namespace>-<agent-name>-clusterrole-binding
└── Secret (kubeconfig)     <agent-name>-kubeconfig
```

The generated kubeconfig Secret is automatically mounted into the agent pod at
`/copilot/.kube/config`, giving the agent `kubectl`/`oc` access with exactly
the permissions you defined — nothing more.

### Cleanup

- **Namespace-scoped** resources (ServiceAccount, Role, RoleBinding, kubeconfig
  Secret) use `ownerReferences` and are garbage-collected automatically when the
  `KubeCopilotAgent` is deleted.
- **Cluster-scoped** resources (ClusterRole, ClusterRoleBinding) cannot use
  `ownerReferences`, so the operator adds the finalizer
  `kubecopilot.io/rbac-cleanup` and deletes them explicitly before allowing the
  agent to be removed.

!!! note
    `spec.rbac` is **mutually exclusive** with `spec.kubeconfigSecretRef`. Use
    one or the other — the operator rejects agents with both fields set.

---

## Spec Reference

```yaml
spec:
  rbac:
    serviceAccountName: <string>       # optional — defaults to "<agent-name>-sa"
    rules:                             # optional — namespace-scoped permissions
      - apiGroups: [...]
        resources: [...]
        verbs: [...]
    clusterRules:                      # optional — cluster-scoped permissions
      - apiGroups: [...]
        resources: [...]
        verbs: [...]
```

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `serviceAccountName` | string | No | `<agent-name>-sa` | Name of the ServiceAccount to create. |
| `rules` | `[]PolicyRule` | No | — | Namespace-scoped permissions. Creates a `Role` + `RoleBinding` in the agent's namespace. |
| `clusterRules` | `[]PolicyRule` | No | — | Cluster-scoped permissions. Creates a `ClusterRole` + `ClusterRoleBinding`. |

`rules` and `clusterRules` both accept standard Kubernetes
[`rbacv1.PolicyRule`](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#role-and-clusterrole)
objects.

---

## Examples

### Read-only access to the agent's namespace

A minimal setup for an agent that only needs to inspect workloads in its own
namespace:

```yaml
apiVersion: kubecopilot.io/v1
kind: KubeCopilotAgent
metadata:
  name: readonly-agent
  namespace: kube-copilot-agent
spec:
  githubTokenSecretRef:
    name: github-token
  rbac:
    rules:
      - apiGroups: [""]
        resources: ["pods", "services", "configmaps", "events", "endpoints"]
        verbs: ["get", "list", "watch"]
      - apiGroups: ["apps"]
        resources: ["deployments", "replicasets", "statefulsets", "daemonsets"]
        verbs: ["get", "list", "watch"]
      - apiGroups: ["batch"]
        resources: ["jobs", "cronjobs"]
        verbs: ["get", "list", "watch"]
```

### Read workloads cluster-wide + list namespaces

An agent that needs read access across all namespaces (e.g. for cluster-wide
observability tasks):

```yaml
apiVersion: kubecopilot.io/v1
kind: KubeCopilotAgent
metadata:
  name: cluster-observer
  namespace: kube-copilot-agent
spec:
  githubTokenSecretRef:
    name: github-token
  rbac:
    serviceAccountName: cluster-observer-sa   # optional custom name
    clusterRules:
      - apiGroups: [""]
        resources: ["namespaces", "nodes", "pods", "services",
                    "configmaps", "events", "endpoints"]
        verbs: ["get", "list", "watch"]
      - apiGroups: ["apps"]
        resources: ["deployments", "replicasets", "statefulsets", "daemonsets"]
        verbs: ["get", "list", "watch"]
      - apiGroups: ["batch"]
        resources: ["jobs", "cronjobs"]
        verbs: ["get", "list", "watch"]
```

### Full read/write in namespace + cluster-level reads

An agent that manages workloads in its own namespace but only reads cluster
metadata:

```yaml
apiVersion: kubecopilot.io/v1
kind: KubeCopilotAgent
metadata:
  name: namespace-manager
  namespace: kube-copilot-agent
spec:
  githubTokenSecretRef:
    name: github-token
  skillsConfigMap: copilot-skills
  agentConfigMap: copilot-agent-md
  rbac:
    serviceAccountName: namespace-manager-sa
    rules:
      - apiGroups: [""]
        resources: ["pods", "services", "configmaps", "secrets",
                    "persistentvolumeclaims"]
        verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
      - apiGroups: ["apps"]
        resources: ["deployments", "statefulsets"]
        verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
    clusterRules:
      - apiGroups: [""]
        resources: ["namespaces", "nodes"]
        verbs: ["get", "list"]
      - apiGroups: ["storage.k8s.io"]
        resources: ["storageclasses"]
        verbs: ["get", "list"]
```

### Using Helm (github-copilot-agent chart)

Pass the `rbac` block via Helm values instead of writing a raw CR:

```yaml
# values.yaml
githubToken:
  existingSecret: github-token

rbac:
  serviceAccountName: my-agent-sa
  rules:
    - apiGroups: [""]
      resources: ["pods", "services", "configmaps", "events"]
      verbs: ["get", "list", "watch"]
    - apiGroups: ["apps"]
      resources: ["deployments", "replicasets"]
      verbs: ["get", "list", "watch"]
  clusterRules:
    - apiGroups: [""]
      resources: ["namespaces", "nodes"]
      verbs: ["get", "list"]
```

```bash
helm upgrade --install my-agent helm/github-copilot-agent \
  -n kube-copilot-agent \
  -f values.yaml
```

---

## Verifying Permissions

After the agent starts, verify what the generated ServiceAccount can do:

```bash
# Namespace-scoped permissions
kubectl auth can-i --list \
  --as=system:serviceaccount:kube-copilot-agent:my-agent-sa \
  -n kube-copilot-agent

# Test a specific permission
kubectl auth can-i get pods \
  --as=system:serviceaccount:kube-copilot-agent:my-agent-sa \
  -n kube-copilot-agent

# Check cluster-wide permissions
kubectl auth can-i list namespaces \
  --as=system:serviceaccount:kube-copilot-agent:my-agent-sa
```

Confirm the resources were created:

```bash
kubectl get sa,role,rolebinding \
  -n kube-copilot-agent \
  -l app.kubernetes.io/instance=my-agent

kubectl get clusterrole,clusterrolebinding \
  | grep kube-copilot-agent
```

---

## Comparing rbac vs kubeconfigSecretRef

| | `spec.rbac` | `spec.kubeconfigSecretRef` |
|---|---|---|
| **Who creates the kubeconfig?** | Operator (automatic) | You (manual) |
| **Access scope** | Same cluster only | Any cluster (external kubeconfigs supported) |
| **Permissions** | Defined inline in the CR | Whatever is in the Secret |
| **Lifecycle** | Managed by the operator | Managed by you |
| **Best for** | Least-privilege, same-cluster access | Cross-cluster agents or BYO credentials |

!!! warning
    These two fields are mutually exclusive. Setting both will cause the agent to
    enter `Error` phase with the message:
    `kubeconfigSecretRef and rbac are mutually exclusive`.
