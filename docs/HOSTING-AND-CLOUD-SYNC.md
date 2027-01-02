# Hosting and cloud-sync decisions

## What runs today

Powers Assets Prospecting Desk is a static Progressive Web App. GitHub Pages serves HTML, CSS, JavaScript and static assets. Browser IndexedDB stores all prospect records on the current browser/device. The service worker caches the app shell for offline reopening after the first successful load.

This model has no application server, no central database, no account login, no API credentials and no automatic cross-device sync. It can remain useful without setting up Cloudflare or another cloud provider.

## What is needed for multi-device sync

A cloud-sync phase requires more than hosting the static website:

1. Authentication and user identity, including account recovery.
2. An API that checks the authenticated user on every read/write.
3. A database with versioned migrations and backups.
4. Record ownership and access rules; do not make prospect data public.
5. Conflict handling when a phone and computer edit the same prospect offline.
6. Audit logging for merges, deletes, imports and permission changes.
7. A migration path from local IndexedDB and a tested export/restore fallback.
8. Rate limits, abuse protection, monitoring and a security review.

## Possible future provider layout

A possible Cloudflare-based design is:

- Pages: serve the static front end.
- Workers: authenticated API boundary; secrets remain server-side.
- D1: relational business records and activity history.
- Optional R2: only for files that the app later needs to store (for example, proposal attachments), with private access rules.

This is a proposed architecture, not an active connection or deployment. Product terms, quotas, limits and pricing must be checked again when implementation begins.

## Current account-access boundary

GitHub repository access is connected. Cloudflare account-management access is not exposed in the connected tools available to this session, so no Cloudflare resources or settings have been changed. Do not paste API tokens into chat or commit secrets to this repository.

## Safe operating rules

- Keep the app usable in local-only mode.
- Export a JSON backup before each app upgrade or migration.
- Never upload a real prospect backup into this public source repository.
- Do not ship a secret API key in browser JavaScript.
- Require explicit authentication and per-user authorisation before enabling a shared database.
