# Canopy Ecosystem Architecture

This document describes the canonical present-state architecture of the **Canopy** (`canopy-homelab`) ecosystem and how its repositories and runtime layers interconnect. Internal implementation details of the host platform live in [`canopy-homelab/nixos-core`](https://github.com/canopy-homelab/nixos-core).

---

## 1. System Overview

Canopy separates **platform infrastructure** from **user workloads** across independent Git repositories while enforcing a single security and deployment contract at runtime:

- **GitHub Primary, Self-Hosted Gitea Pull Mirror**: `canopy-homelab/.github`, `canopy-homelab/nixos-core`, and `canopy-homelab/ddns-monitor` use GitHub as primary forge with automated Gitea pull mirrors.
- **Control-Plane Isolation**: Workloads never mount `/var/run/docker.sock` or run privileged; host-level orchestration flows through `homelab-appctl.service` and `gitops_dispatcher`.

---

## 2. Repository Interconnection

| Repository | Deployed Path | Responsibility | Consumes / Exposes |
| :--- | :--- | :--- | :--- |
| **`canopy-homelab/.github`** | Hub only | Ecosystem architecture, roadmap, cross-repo plans | Coordinates milestones across repos |
| **`canopy-homelab/nixos-core`** | `~/Core` | NixOS host modules, Core Docker stack, `appctl`, `gitops_dispatcher`, `homelab.workloadGrants` | Reads `~/Workloads/deployments.yaml` and per-app `app.yaml` / `docker-compose.yml`; injects `sops-nix` env |
| **`<user>/canopy-workloads`** | `~/Workloads` | Admission registry (`deployments.yaml`) and workload stacks (`<app>/app.yaml`, `docker-compose.yml`) | Admitted and orchestrated by `appctl` / `gitops_dispatcher`; persists data in `~/var/lib/homelab/<app>/` |
| **`canopy-homelab/ddns-monitor`** | NixOS flake module *(pending cutover)* | WAN IP rotation monitor and DNS updater daemon | Designed to integrate into `nixos-core` via flake input |

---

## 3. Architectural Principles (Ecosystem Invariants)

1. **Git is the Authoritative Source of Deployment State**: Workload definitions live in `~/Workloads` and must pass clean-tree and provenance checks before deployment.
2. **One Logical API Across Dual Transports (`DEC-01`)**: `homelab-appctl.service` exposes `POST /v1/operations` and `GET /v1/health` identically over `/run/homelab/appctl.sock` and `127.0.0.1:9001`.
3. **Host Access Does Not Confer Mutation Authority (`DEC-02`)**: Mutations require an explicit Bearer token; tokenless UDS falls back strictly to `homelab-viewer`.
4. **Dedicated Service Identity & Fail-Closed Audit Guard (`DEC-03`)**: `homelab-appctl` runs under a dedicated service user with mode `0600` append-only audit logging (`/var/log/homelab/appctl/audit.jsonl`).
5. **Unified Execution, Pre-Flight & Pure-Python Environment (`DEC-04`, `DEC-05`)**: Pydantic v2 manifest validation (`core_manifest.py`), Compose AST security checks (`validate_compose_security()`), and inert pure-Python `.env` assembly.
6. **Compose Requests, Nix Grants (`ADR-0005`)**: Privileged hardware/device/cross-tenant read-only grants are declared declaratively in NixOS (`homelab.workloadGrants.<app>`) rather than granted by Compose alone.
7. **Clean State Root**: Mutable runtime data resides under `~/var/lib/homelab/<app>/`, isolated from Git repositories.

---

## 4. Boundaries

- **Process & Privilege Boundary**: `operator` (`uid=1001`) owns `~/Core` and `~/Workloads`; `homelab-appctl` executes control-plane operations; `agents` SSH user provides read-only inspection (`docker ps/logs`, `journalctl`, `appctl` viewer).
- **Network & TLS Boundary**: Traefik terminates TLS on `proxy-net` using Cloudflare DNS-01 ACME (`CF_DNS_API_TOKEN` via `sops-nix`), with Authelia/LLDAP `forwardAuth` for protected services and `public-ratelimit` middleware for public routes. Isolated workloads (such as `github_runner`) omit `proxy-net` and use default egress-only Compose bridges.
- **Container Runtime Boundary**: `socket-proxy` exposes read-only Docker metadata (`POST=0`); workload containers have zero access to the host Docker socket.
