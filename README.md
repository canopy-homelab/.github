# Canopy (`canopy-homelab`)

**Canopy** is a declarative, security-hardened NixOS homelab ecosystem providing shared platform infrastructure, identity, edge TLS routing, and an operational control plane (`appctl`) for independently deployed workloads.

---

## Repository Hub Contents

- [`profile/README.md`](profile/README.md): Public organization profile rendered on GitHub and Gitea.
- [`ARCHITECTURE.md`](ARCHITECTURE.md): Canonical ecosystem architecture and cross-repository interconnection model.
- [`ROADMAP.md`](ROADMAP.md): Authoritative Canopy ecosystem roadmap (completed phases and active trajectory).
- [`docs/plans/`](docs/plans/): Detailed milestone readiness, migration, and decoupling plans.
- [`todo.txt`](todo.txt): Active ecosystem task checklist.

## Organization Repositories

- [`canopy-homelab/nixos-core`](https://github.com/canopy-homelab/nixos-core) — NixOS host foundation, Core stack, `appctl` control plane, GitOps dispatcher.
- [`canopy-homelab/ddns-monitor`](https://github.com/canopy-homelab/ddns-monitor) — WAN IP rotation monitor & Cloudflare DDNS daemon.
- `<user>/canopy-workloads` — Personal workload catalog (`~/Workloads`).
