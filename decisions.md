# Decisions — Sure

## ADR-001: Use the existing MainFrame proxy

**Status:** proposed

Coolify's default public proxy cannot independently own 80/443 because `appwrite-traefik` already does. Sure will join the external `appwrite` Docker network and receive explicit labels compatible with that proxy, matching the established MainFrame deployment pattern.

## ADR-002: Deploy the official image, not a local source build

**Status:** proposed

Use `ghcr.io/we-promise/sure` from upstream. It reduces build time and keeps application code unmodified. Production will pin an accepted immutable image digest, with upgrades tested before promotion.

## ADR-003: Treat backups and encryption as launch gates

**Status:** proposed

Sure stores financial data and encrypted provider credentials. The initial secret and encryption keys must be generated once and retained; changing them can make existing encrypted data unreadable. An encrypted off-host backup and restore test are mandatory before real financial data is imported.
