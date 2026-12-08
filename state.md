# State — Sure

## Planning status

- Not deployed.
- MainFrame is reachable and healthy: Docker 29.1.3, Coolify 4.7.10, 4.1 GiB available RAM, and 122 GiB free disk (checked 2026-12-07).
- Existing `appwrite-traefik` owns ports 80/443; do not expose Sure directly or start a second public proxy.
- The `appwrite` external Docker network is available and is the established route for Coolify-hosted public applications.

## Required before production

- Confirm final domain and create its DNS record.
- Decide who may sign up and whether email delivery is needed.
- Store production secrets only in Coolify/Vaultwarden; never in the repository or workspace.
- Select and test an encrypted off-host backup destination.
