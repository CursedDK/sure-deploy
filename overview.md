# Sure

## Goal

Self-host [we-promise/sure](https://github.com/we-promise/sure), a Rails personal-finance app, on MainFrame using its official `stable` GHCR image.

## Target architecture

- Coolify-managed Docker Compose application on MainFrame.
- `web`, Sidekiq `worker`, PostgreSQL 18, Redis, and scheduled local backup services.
- HTTPS routed through the existing `appwrite-traefik` on the external `appwrite` Docker network.
- Dedicated domain: `sure.makidk.net` (pending DNS confirmation).
- Privacy and terms pages are served by a small read-only Nginx sidecar at `/privacy` and `/terms`; Sure references them through its supported legal URL environment variables.
- Persistent volumes for PostgreSQL and uploads; encrypted off-host backups.

## Source

- Upstream: `we-promise/sure` (`main`; public; AGPL-3.0).
- Deployment should pin an immutable upstream image tag/digest after acceptance testing, not track `stable` indefinitely.

## Related

- [state.md](state.md)
- [tasks.md](tasks.md)
- [decisions.md](decisions.md)
- [MainFrame overview](../MainFrame/overview.md)
