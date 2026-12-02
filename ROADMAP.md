# 🗺️ Canopy Ecosystem Engineering Roadmap

This document tracks the intentional trajectory of the **Canopy** (`canopy-homelab`) ecosystem across [`canopy-homelab/nixos-core`](https://github.com/canopy-homelab/nixos-core), [`canopy-homelab/ddns-monitor`](https://github.com/canopy-homelab/ddns-monitor), [`canopy-homelab/.github`](https://github.com/canopy-homelab/.github), and workload catalogs (`~/Workloads`).

For present-state system topology and invariants, see [`ARCHITECTURE.md`](ARCHITECTURE.md).

---

## Current Direction

1. **Finish P4.5 Agent & Workload Readiness**: Complete the standardized workload onboarding skill so new stacks follow identical manifest, state-isolation, and validation steps.
2. **GitHub-Primary CI/CD & Automation**: Leverage GitHub Actions and ephemeral Nix-enabled self-hosted runners (`github_runner`) for automated validation and image workflows.
3. **Directory-Backed Identity & Cloudflare DDNS**: Transition runtime secrets and RBAC to LLDAP/Authelia + `SecretProvider`, and cut over WAN IP updates to `ddns-monitor`.

---

## Near Term

- **P4.5 — Workloads Contract & Agent Readiness** *(Active Horizon)*
  - Completed: Decoupled `~/Workloads/deployments.yaml` (`nixos-core#39`), provisioned read-only `agents` SSH user (`nixos-core#40`), and implemented `homelab.workloadGrants` (`ADR-0005`).
  - Remaining: Author `.agents/skills/new-deployment` onboarding protocol ([`canopy-homelab/.github#1`](https://github.com/canopy-homelab/.github/issues/1)).
- **P4.6 — Upstream CI/CD & Image Automation** *(Planned)*
  - Upstream-triggered CI/CD workflows and image update automation for workloads.

---

## Medium Term

- **P5 — Identity, RBAC, `SecretProvider` & DDNS** *(Planned — [`nixos-core#1`](https://github.com/canopy-homelab/nixos-core/issues/1), [`ddns-monitor#1`](https://github.com/canopy-homelab/ddns-monitor/issues/1), [`ddns-monitor#2`](https://github.com/canopy-homelab/ddns-monitor/issues/2))*
  - LLDAP directory RBAC, Authelia ForwardAuth headers, user-scoped tokens, runtime `secretKeyRef` projection, and `ddns-monitor` Cloudflare MVP cutover.
- **P6 — Canopy MCP Gateway** *(Planned — [`nixos-core#2`](https://github.com/canopy-homelab/nixos-core/issues/2))*
  - Standardized JSON-RPC MCP tools wrapping `appctl` with client-side human confirmation gates.

---

## Future / Exploratory

- **Dedicated Programmatic MCP Server for Remote Agentic Operator Administration**: Introduce a standalone, programmatic MCP server enabling authenticated remote agentic operator workflows over the Canopy control plane, evolving beyond local/gateway wrapping once P5 identity/RBAC and P6 MCP foundations are proven.

---

## Completed

| Milestone | Title | Repo Scope | Summary |
| :--- | :--- | :--- | :--- |
| **P0** | Baseline Consolidation | `nixos-core` | Reconciled repo baseline, ADRs, v2 metadata scaffolding. |
| **P1** | Mail Topology Realignment | `nixos-core` | Re-homed Stalwart (`smtp.`) and isolated SnappyMail. |
| **P2** | GitOps Hardening | `nixos-core` | `deployments.yaml` registry, Compose AST validator, systemd sandboxing. |
| **P3** | Manifest Contract | `nixos-core` | Fail-closed Pydantic v2 `core_manifest.py`, two-axis provenance engine. |
| **P4** | Control Plane Daemon & Host Cutover | `nixos-core` | `homelab-appctl.service`, 3-role RBAC, audit guard, dual-account `operator` cutover, Gitea state isolation. |
| **Pre-P5 Hygiene** | Dynu Retirement & Cloudflare ACME | `nixos-core` | Retired `dynu.nix`, `ddclient.service`, and `dynu-monitor` (`0e341ea`); switched Traefik DNS-01 ACME to Cloudflare (`90f3ca9`). |

---

## Historical Plans
- [`docs/plans/p4-readiness-plan.md`](docs/plans/p4-readiness-plan.md) *(Completed — Milestone P4)*
- [`docs/plans/p4-refactor-and-decoupling-plan.md`](docs/plans/p4-refactor-and-decoupling-plan.md) *(Completed — Operator Cutover)*
- [`docs/plans/canopy-workloads-migration-plan.md`](docs/plans/canopy-workloads-migration-plan.md) *(Active Workload Cutover)*
