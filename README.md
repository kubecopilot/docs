# KubeCopilot Documentation

Official documentation for [KubeCopilot](https://kubecopilot.io) — the pluggable, engine-agnostic AI agent platform for Kubernetes and OpenShift.

## 🌐 View Online

**[docs.kubecopilot.io](https://docs.kubecopilot.io)**

## 🛠️ Local Development

```sh
pip install -r requirements.txt
mkdocs serve
```

Then open [http://localhost:8000](http://localhost:8000).

## 📦 Build

```sh
mkdocs build --strict
```

The static site is generated in `site/`.

## 🚀 Deployment

The documentation is automatically deployed to GitHub Pages on every push to `main` via the `.github/workflows/deploy.yml` workflow.

## 📁 Structure

```
docs/
├── index.md                     # Home page
├── getting-started/
│   ├── installation.md          # Full installation guide
│   ├── quickstart.md            # Quick start (4 steps)
│   ├── usage.md                 # Using via Web UI and kubectl
│   └── configuration.md         # Skills, AGENT.md, BYOK, RBAC
├── guides/
│   └── multi-tenant.md          # Multi-tenant session architecture
├── reference/
│   ├── architecture.md          # System architecture and CRDs
│   ├── agent-server.md          # Agent server API contract
│   ├── crds.md                  # CRD reference
│   └── development.md           # Development guide
└── community/
    ├── contributing.md           # Contributing guidelines
    └── roadmap.md                # Project roadmap
```

## License

Apache 2.0 — see [LICENSE](https://github.com/kubecopilot/kubecopilot-core/blob/main/LICENSE).
