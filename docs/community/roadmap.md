# Roadmap

See the [project roadmap](https://github.com/kubecopilot/kubecopilot-core/blob/main/ROADMAP.md) for planned features and milestones.

## Recent Additions

- **Pre-built Agent Templates** — 6 specialized templates for common Kubernetes operations ([PR #60](https://github.com/kubecopilot/kubecopilot-core/pull/60))
- **MCP Server Integration** — `KubeCopilotToolServer` CRD for MCP tool server management ([PR #63](https://github.com/kubecopilot/kubecopilot-core/pull/63))
- **CLI Tool** — `kubecopilot` CLI for agent management and interaction ([PR #62](https://github.com/kubecopilot/kubecopilot-core/pull/62))
- **Agent-to-Agent Communication** — `KubeCopilotAgentTeam` CRD for agent delegation ([PR #61](https://github.com/kubecopilot/kubecopilot-core/pull/61))
- **Multi-Tenant Sessions** — Namespace-per-tenant isolation with `KubeCopilotSession`
- **Async Notifications** — `KubeCopilotNotification` CRD for background task alerts
- **ServiceAccount-Based RBAC** — Auto-provisioned least-privilege access for agents

## Feature Requests

Have an idea? [Open an issue](https://github.com/kubecopilot/kubecopilot-core/issues/new) with the `enhancement` label.
