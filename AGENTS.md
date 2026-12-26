# Product Ecosystem Meta-Repository Agent Context Router (`tupynambalucas-dev/ecosystem`)

Layer-1 root context router for `tupynambalucas-dev/ecosystem` (`projects/org/ecosystem/`), coordinating commercial SaaS, proprietary internal, OSS, and B2B client monorepos via Mani ([`mani.yaml`](./mani.yaml)).

## Verification Commands (Commands-First)

```bash
mani run overview
mani run status
mani run fetch
mani run pull
mani sync --tags commercial   # or: internal, oss, clients
```

## Architectural Boundaries & Ubiquitous Language

- **Portfolio Taxonomy**: Coordinates independent product monorepos across four tiers: `commercial/` (paid SaaS), `internal/` (proprietary assets), `oss/` (open-source tools), and `clients/` (private B2B deliveries).
- **Sovereign Repositories**: Each child repository maintains its own Git history, branch protection, CI/CD, and release lifecycle orchestrated through [`mani.yaml`](./mani.yaml).
- **Workspace Indexing**: Managed repository directories are excluded in [`.gitignore`](./.gitignore) and explicitly un-ignored in [`.ignore`](./.ignore) and [`.rgignore`](./.rgignore) for IDE and ripgrep indexing.

## Bounded Context Navigation

| Layer | Structural Unit | Context Router | Documentation | Responsibility |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Ecosystem Root (`.`)** | [`AGENTS.md`](./AGENTS.md) | [`README.md`](./README.md) | Portfolio Mani orchestrator ([`mani.yaml`](./mani.yaml)) & IDE workspace. |
| **2** | **Omnichannel (`commercial/omnichannel`)** | [`commercial/omnichannel/AGENTS.md`](./commercial/omnichannel/AGENTS.md) | [`commercial/omnichannel/README.md`](./commercial/omnichannel/README.md) | Multi-tenant messaging gateway and FSM workflow engine. |
| **2** | **Elo Organico (`commercial/elo-organico`)** | [`commercial/elo-organico/AGENTS.md`](./commercial/elo-organico/AGENTS.md) | [`commercial/elo-organico/README.md`](./commercial/elo-organico/README.md) | Organic product sharing and community management platform. |
| **2** | **Tessel (`internal/tessel`)** | [`internal/tessel/AGENTS.md`](./internal/tessel/AGENTS.md) | [`internal/tessel/README.md`](./internal/tessel/README.md) | Proprietary spatial social ecosystem and WebGPU/Three.js engine. |
| **2** | **Tupijara (`clients/tupijara`)** | [`clients/tupijara/AGENTS.md`](./clients/tupijara/AGENTS.md) | [`clients/tupijara/README.md`](./clients/tupijara/README.md) | Private B2B client Bounded Context monorepo (`payments/`, `products/`, `shared/`). |

## Operational & Security Guardrails

- **No Git Submodules**: Managed strictly via `mani`; Git submodules (`160000` gitlinks) are permanently forbidden.
- **Dual Plugin Consumption**: Root [`.agents/plugins.json`](./.agents/plugins.json) loads `../agent-mesh/plugins/packages` inside `org/`; child monorepos resolve `../../../agent-mesh/plugins/packages` with fallback to `@tupynambalucas-dev/agent-mesh` via `catalogs.plugins-stack`.
- **Global Invariants**: Inherited from organizational governance (SSH-signed Conventional Commits, Zero-Emoji, Secret Hygiene, `en-US` docs, 3-layer ceiling).

## Architectural Plans & Dual-Storage Matrix

- Plans reside under `<target-repo>/.agents/plans/{pending,backlog,completed,superseded}/<slug>/` in `pt-BR` and stay mirrored in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- **Atelier**: `router-architect`, `plan-architect`.
- **GitHub & Repo**: `mani-operator`, `github-repo-architect`, `readme-architect`, `readme-auditor`, `pnpm-workspace-architect`, `community-health-architect`, `license-architect`, `github-flow-operator`, `ci-workflow-architect`, `release-please-operator`, `changelog-cliff-operator`.
- **Secrets**: `infisical-vault-operator`, `secret-rotation-operator`.
