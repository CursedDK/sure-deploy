# Tasks — Sure

## Deployment plan

1. **Decide public boundary** — confirm `sure.makidk.net`, access policy (private/invite-only/open), and SMTP requirement.
2. **Prepare release configuration** — create a dedicated private deployment repository or Coolify Compose resource from the upstream example; pin a tested Sure image digest.
3. **Provision secrets** — generate unique `SECRET_KEY_BASE`, PostgreSQL password, and (before first boot) Rails encryption keys; add them as Coolify secrets. Set `APP_DOMAIN`, `ALLOWED_HOSTS`, `ALLOWED_ORIGINS`, and `RAILS_ASSUME_SSL=true`.
4. **Deploy isolated services** — create `web`, `worker`, PostgreSQL 18, Redis, persistent volumes, and the bundled backup service. No database or Redis port may be published publicly.
5. **Route HTTPS** — attach web to the external `appwrite` network and add the existing Traefik router/service labels for the final hostname. Issue/verify the certificate through the current proxy.
6. **Accept production** — create the administrator, set onboarding to Closed (or the agreed policy), verify `/up`, login, upload/storage, background jobs, and an HTTPS-only path.
7. **Prove recovery** — run a backup, copy it off-host, restore it into a disposable stack, then record the recovery runbook and tested image version.
8. **Operate safely** — enable GitHub-to-Coolify deployment notifications only after a staged upgrade succeeds; upgrade via a pinned version, backup first, then retain the prior digest for rollback.

## Acceptance criteria

- HTTPS hostname works with a valid certificate and HTTP redirects to HTTPS.
- PostgreSQL, Redis, uploads, and secrets remain private to Docker/Coolify.
- A real backup and disposable restore succeed.
- New signups follow the agreed access policy.
