<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Product Ecosystem Meta-Repository Agent Context Router (`tupynambalucas-dev/ecosystem`)

Layer-2 context router (Layer 1 in standalone checkouts) for `tupynambalucas-dev/ecosystem` (`projects/org/ecosystem/`), coordinating commercial SaaS, proprietary internal, OSS, and B2B client monorepos via Mani ([`mani.yaml`](./mani.yaml)).

## Verification Commands (Commands-First)

```bash
mani run overview
mani run status
mani run fetch
mani run pull
mani sync --tags commercial   # or: internal, oss, clients
```

## Portfolio Context Map & Navigation

| Tier | Repository / Unit | Context Router | Documentation | Responsibility |
| :---: | :--- | :--- | :--- | :--- |
| **Meta** | **Ecosystem Root (`.`)** | [`AGENTS.md`](./AGENTS.md) | [`README.md`](./README.md) | Portfolio Mani orchestrator ([`mani.yaml`](./mani.yaml)) & IDE workspace. |
| **SaaS** | **Omnichannel** | [`commercial/omnichannel/AGENTS.md`](./commercial/omnichannel/AGENTS.md) | [`commercial/omnichannel/README.md`](./commercial/omnichannel/README.md) | Multi-tenant messaging gateway and FSM workflow engine. |
| **SaaS** | **Elo Organico** | [`commercial/elo-organico/AGENTS.md`](./commercial/elo-organico/AGENTS.md) | [`commercial/elo-organico/README.md`](./commercial/elo-organico/README.md) | Organic product sharing and community management platform. |
| **Internal** | **Tessel** | [`internal/tessel/AGENTS.md`](./internal/tessel/AGENTS.md) | [`internal/tessel/README.md`](./internal/tessel/README.md) | Proprietary spatial social ecosystem and WebGPU/Three.js engine. |
| **Client** | **Tupijara** | [`clients/tupijara/AGENTS.md`](./clients/tupijara/AGENTS.md) | [`clients/tupijara/README.md`](./clients/tupijara/README.md) | Private B2B client Bounded Context monorepo (`sites/kaa`, `payments`). |

## Operational & Plugin Guardrails

- **Sovereign Repositories**: Managed via `mani`; Git submodules (`160000` gitlinks) are permanently forbidden.
- **Dual Plugin Consumption**: Root [`.agents/plugins.json`](./.agents/plugins.json) loads `../agent-mesh/plugins/packages` inside `org/`; child monorepos resolve `../../../agent-mesh/plugins/packages` with fallback to `@tupynambalucas-dev/agent-mesh` via `catalogs.plugins-stack`.
- **Global Invariants**: Inherited from `agent-mesh/plugins/packages/atelier/rules/AGENTS.md` (SSH-signed Conventional Commits, Zero-Emoji, Secret Hygiene, `en-US` docs, 3-layer ceiling).

## Architectural Plans & Dual-Storage Matrix

- Plans reside under `<target-repo>/.agents/plans/{pending,backlog,completed,superseded}/<slug>/` in `pt-BR` and stay mirrored in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- **Atelier**: `router-architect`, `plan-architect`.
- **GitHub & Repo**: `mani-operator`, `github-repo-architect`, `readme-architect`, `readme-auditor`, `pnpm-workspace-architect`, `community-health-architect`, `license-architect`, `github-flow-operator`, `ci-workflow-architect`, `release-please-operator`, `changelog-cliff-operator`.
- **Secrets**: `infisical-vault-operator`, `secret-rotation-operator`.
